# AIC8800 WiFi 驱动修复指南

_内核 6.17.0-14-generic 兼容性问题解决方案_

**修复日期：** 2026-02-21  
**网卡型号：** AIC8800DC (USB)  
**设备 ID：** `a69c:5721` (存储模式) → `a69c:8801` (网卡模式)

---

## 问题根源

| 问题 | 原因 |
|------|------|
| WiFi 网卡无法识别 | 内核 **6.17.0-14-generic** 与官方 AIC8800 驱动不兼容 |
| `bus is not up=0` 错误 | 驱动无法正确初始化 USB 设备通信 |
| 设备反复重置回存储模式 | 驱动初始化失败导致设备断开重连 |

---

## 修复步骤详解

### 第一步：切换 USB 模式（存储模式 → 网卡模式）

```bash
sudo usb_modeswitch -KQ -v a69c -p 5721 & sleep 3
lsusb | grep -i aic
```

**原理：**
- AIC8800 网卡插入时默认是**存储模式**（`5721`），模拟成 USB 光驱
- 需要切换为**网卡模式**（`8801`）才能被 WiFi 驱动识别
- **后台运行（`&`）是关键**，前台运行会导致命令卡住，设备无法完成切换

**验证：** `lsusb` 应显示 `ID a69c:8801 aicsemi AIC Wlan`

---

### 第二步：清理旧驱动

```bash
sudo modprobe -r aic8800_fdrv aic_load_fw aic_btusb 2>/dev/null
sudo mv /lib/modules/6.17.0-14-generic/updates/dkms/aic8800* ~/backup_aic_driver/ 2>/dev/null || true
sudo depmod -a
```

**原理：**
- 卸载之前失败的驱动模块
- 移除不兼容的 DKMS 驱动文件
- `depmod -a` 更新模块依赖数据库

---

### 第三步：下载补丁版驱动

```bash
cd ~
git clone https://github.com/Kiborgik/aic8800dc-linux-patched.git
cd aic8800dc-linux-patched
```

**原理：**
- **Kiborgik 的版本**专门修复了内核 6.2-6.17+ 的兼容性问题
- 包含对 USB 初始化、固件加载的补丁

---

### 第四步：安装固件

```bash
sudo ./install_setup.sh
```

**原理：**
- 复制 WiFi 固件到 `/lib/firmware/aic8800DC/` 或 `aic8800D80/`
- 固件是芯片运行必需的二进制文件（包括射频校准数据、MAC 地址等）

---

### 第五步：编译驱动

```bash
cd drivers/aic8800
sudo make clean
make
sudo make install
sudo depmod -a
```

**原理：**
- `make clean` 清理旧编译文件
- `make` 编译内核模块（`.ko`文件）
- `make install` 安装到 `/lib/modules/` 目录
- 针对当前内核（6.17.0-14-generic）重新编译，确保兼容性

---

### 第六步：按正确顺序加载驱动

```bash
sudo modprobe cfg80211
sleep 1
sudo modprobe aic_load_fw
sleep 2
sudo modprobe aic8800_fdrv
```

**原理：**

| 顺序 | 模块 | 作用 |
|------|------|------|
| 1 | `cfg80211` | Linux 无线核心子系统，必须先加载 |
| 2 | `aic_load_fw` | 固件加载器，负责上传固件到芯片 |
| 3 | `aic8800_fdrv` | WiFi 主驱动，依赖前两个模块 |
| 4 | `aic_btusb` | 蓝牙驱动（可选） |

**关键：** `sleep` 等待确保每个模块完全初始化

---

### 第七步：验证成功

```bash
ip link show
nmcli device
```

**成功标志：**
- 出现 `wlx8c882b002dcd`（或类似名称）的无线接口
- MAC 地址显示正常（`8c:88:2b:00:2d:cd`）
- NetworkManager 识别为 `wifi` 设备

---

## 与之前失败方案的区别

| 项目 | 失败方案（APT/DKMS） | 成功方案（Kiborgik 补丁版） |
|------|---------------------|---------------------------|
| 驱动来源 | Ubuntu 官方仓库 `aic8800-usb-dkms` | GitHub 社区补丁版 |
| 内核兼容性 | 仅测试到 6.14，6.17 不兼容 | 专门修复 6.15-6.17+ 支持 |
| USB 初始化 | `bus is not up=0` 错误 | 正常初始化 |
| 固件加载 | 失败 | 成功 |
| 结果 | 设备反复重置 | 稳定运行 |

---

## 永久化配置

### 1. 设置开机自动加载

```bash
echo -e "cfg80211\naic_load_fw\naic8800_fdrv\naic_btusb" | sudo tee /etc/modules-load.d/aic8800.conf
```

### 2. 创建 USB 自动切换规则

```bash
sudo nano /etc/udev/rules.d/50-aic8800.rules
```

内容：
```udev
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="5721", RUN+="/usr/sbin/usb_modeswitch -KQ -v a69c -p 5721", OPTIONS+="watch"
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="8801", RUN+="/bin/sleep 2"
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="8801", RUN+="/sbin/modprobe cfg80211"
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="8801", RUN+="/sbin/modprobe aic_load_fw"
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="8801", RUN+="/sbin/modprobe aic8800_fdrv"
```

### 3. 更新系统

```bash
sudo udevadm control --reload-rules
sudo update-initramfs -u
```

### 4. 重启测试

```bash
sudo reboot
```

---

## 调试技巧

```bash
# 查看驱动加载日志
dmesg | grep -i aic

# 检查固件是否加载成功
ls -la /lib/firmware/aic8800*/

# 监控 USB 设备状态变化
udevadm monitor --udev --subsystem-match=usb

# 查看无线接口详细信息
iw dev wlx8c882b002dcd info

# 检查 RF 开关状态
rfkill list
```

---

## 性能优化（可选）

```bash
# 临时关闭 WiFi 节能模式
sudo iw dev wlx8c882b002dcd set power_save off

# 永久生效，创建配置文件
echo "wifi.powersave = 2" | sudo tee /etc/NetworkManager/conf.d/default-wifi-powersave.conf
```

---

## 内核更新后的应对

下次内核升级后，如果驱动失效：

```bash
# 只需重新编译驱动模块，不用重装固件
cd ~/aic8800dc-linux-patched/drivers/aic8800
sudo make clean && sudo make && sudo make install
sudo depmod -a
sudo reboot
```

---

## 总结

**一句话：内核 6.17 与旧驱动不兼容，使用 Kiborgik 的补丁版驱动重新编译后解决！**

**核心要点：**
1. 必须先切换 USB 模式（存储→网卡）
2. 使用社区补丁版驱动，不是官方 DKMS
3. 驱动加载顺序很重要：`cfg80211` → `aic_load_fw` → `aic8800_fdrv`
4. 内核更新后只需重新编译，不用重装固件
