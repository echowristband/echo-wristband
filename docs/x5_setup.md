# RDK X5 到货检查与系统准备（第 2 周）

> 原则：**先记录、再跑项目**。每一步把输出存进 `logs/`，后面既是排错依据，也是"实机验证"证据。
> 注意：以下命令在 **X5 板端** 执行，不是在 Windows 电脑上。

## 0. 开箱清单

- RDK X5 8GB、官方规格 5V/5A 电源、TF 卡（或官方推荐启动介质）
- HDMI 线、键盘、网线、可传数据的 USB 线
- XVF3800 所需 USB 转接线；独立供电 USB Hub 仅作备用（**先确认 X5 直连能识别**）

## 1. 先记录系统，不运行项目代码

```bash
mkdir -p logs
{
  uname -a
  cat /etc/os-release
  free -h
  df -h
  python3 --version
  lsusb
} | tee logs/system_info.txt
```

## 2. 安装基础工具

```bash
sudo apt update
sudo apt install -y usbutils alsa-utils python3-pip libusb-1.0-0
```

## 3. 插上 XVF3800 后记录

```bash
lsusb | tee logs/lsusb.txt
lsusb -d 2886:001a | tee -a logs/lsusb.txt   # 预计看到 XVF3800；以实际 VID:PID 为准
arecord -l | tee logs/arecord_list.txt
arecord -L | tee -a logs/arecord_list.txt
```

- 预计看到 `2886:001A`，但**不要把它当成唯一通过条件**：固件或工作模式变化时，设备 ID、卡号、接口名可能不同。
- 真正要记录：USB VID:PID、ALSA 声卡名称、采样率、通道数、固件版本 / 档位、X5 上的 USB 端口、插拔时的内核日志（`dmesg | tail -30`）。
- **固件/通道**：XVF3800 不同固件可能是 16 kHz 6 通道或 48 kHz 2 通道（以实物和官方文档为准）；到货先用 `arecord -l` 确认，6 通道要用 `amixer` 打开采集通道。
- **DoA 读取**：官方 host_control 预编译工具多面向 x86_64；X5 是 aarch64，优先准备 python_control（pyusb）方案，并**先在电脑上**同时验证能读到 `DOA_VALUE`、`AEC_AZIMUTH_VALUES` 和 VAD，对照实际站位选最稳定的字段，不凭字段名预设哪个对；没有 VAD 时不要用旧 DoA 触发振动。X5 上再配 udev 规则（idVendor 2886）。参考：https://wiki.seeedstudio.com/respeaker_xvf3800_python_sdk/
- 姿态预实验可以先用电脑接 XVF3800 读 DoA，不必等 X5；X5 到货后再复测。

## 4. 先测音频，再测 DoA，最后并行

1. 找出实际声卡与设备编号，查看硬件参数：

```bash
arecord --dump-hw-params -D hw:<card>,<device> -d 1 /dev/null 2>&1 | tee logs/arecord_hw_params.txt
```

2. 按输出参数录 30 秒测试音频：

```bash
arecord -D hw:<card>,<device> -d 30 /tmp/xvf3800_test.wav
```

3. 单独运行 DoA 读取程序，再单独运行 VAD 读取程序。
4. 两者各自稳定后，才做 10 分钟并行测试，记录到 `logs/concurrent_10min.log`。

## 5. 普通用户权限单独验收（不要一直 `sudo python3`）

普通用户应能做到：

- [ ] `lsusb` 能看到设备
- [ ] `arecord -l` 能列出声卡
- [ ] Python 能读取 DoA 和 VAD（日志存 `logs/doa_vad_normal_user.log`）
- [ ] 普通用户能录音
- [ ] 10 分钟内无 USB 断连

需要 pyusb / libusb 时再配 udev 规则；规则按**实际看到的 VID:PID** 写，不要提前照抄别人的固定规则。

## 6. 第 2 周结束应留下的文件

```
logs/
├── system_info.txt
├── lsusb.txt
├── arecord_hw_params.txt
├── doa_vad_normal_user.log
├── audio_capture_test.wav
└── concurrent_10min.log
```

并能回答：设备是否被 USB 识别 / DoA 与 VAD 能否被普通用户读取 / 录音实际多少通道 / DoA 与录音是否互相抢占 / 胸前固定后四个侧前侧后位置是否仍明显左右抖动。