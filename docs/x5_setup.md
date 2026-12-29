# RDK X5 到货检查与系统准备（第 2 周）

> 原则：**先记录、再跑项目**。每一步把输出存进 `logs/`，后面既是排错依据，也是"实机验证"证据。
> 注意：以下命令在 **X5 板端** 执行，不是在 Windows 电脑上。
> 2026-12-29：主线麦克风改为左右肩双麦 + USB 双声道采集卡（不再使用 XVF3800）。

## 0. 开箱清单

- RDK X5 8GB、官方规格 5V/5A 电源、TF 卡（或官方推荐启动介质）
- HDMI 线、键盘、网线、可传数据的 USB 线
- USB 双声道采集卡（UCA202 或 PCM2902C 板）及 USB 数据线；左右肩麦模块、隔直电容、防风罩、肩夹
- 独立供电 USB Hub 仅作备用（**先确认 X5 直连能识别**）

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
sudo apt install -y usbutils alsa-utils python3-pip python3-numpy python3-scipy
```

## 3. 插上 USB 双声道采集卡后记录

```bash
lsusb | tee logs/lsusb.txt
arecord -l | tee logs/arecord_list.txt
arecord -L | tee -a logs/arecord_list.txt
dmesg | tail -30
```

- 真正要记录：USB VID:PID、ALSA 声卡名称、声卡号与设备号、采样率、通道数、X5 上的 USB 端口、插拔时的内核日志。
- **声道数**：到货先用 `arecord -l` 确认采集卡是 2 通道输入；不要用只有立体声输出、录音实为单声道的声卡。
- **声道对应**：左声道应为左肩麦、右声道为右肩麦；若顺序相反，在程序里对调或换线，并在日志里写死。

## 4. 先测双通道录音，再测时差测向

1. 找出实际声卡与设备编号，查看硬件参数：

```bash
arecord --dump-hw-params -D hw:<card>,<device> -d 1 /dev/null 2>&1 | tee logs/arecord_hw_params.txt
```

2. 按输出参数录 30 秒测试音频（48 kHz / 16 bit / 双声道，方向实验用）：

```bash
arecord -D hw:<card>,<device> -f S16_LE -r 48000 -c 2 -d 30 /tmp/shoulder_mic_test.wav | tee logs/audio_capture_test.txt
```

3. 分别靠近左肩麦、右肩麦说话，确认两声道波形确实不同、左右顺序正确、固定时间差可重复；再确认两麦增益一致。
4. X5 上用 Python（numpy/scipy）读双声道 WAV 跑 GCC-PHAT 时差测向原型；先在电脑上验证算法，再搬到 X5。
5. 时差测向稳定后，再做分类/字幕并行和 10 分钟稳定性测试，记录到 `logs/concurrent_10min.log`。

## 5. 普通用户权限单独验收（不要一直 `sudo`）

普通用户应能做到：

- [ ] `lsusb` 能看到采集卡
- [ ] `arecord -l` 能列出声卡
- [ ] `arecord` 能录出 48 kHz / 16 bit / 双声道 WAV（日志存 `logs/audio_capture_normal_user.log`）
- [ ] Python 能读取双声道 WAV 并算出 GCC-PHAT 时差（日志存 `logs/gccphat_normal_user.log`）
- [ ] 10 分钟内无 USB 断连

## 6. 第 2 周结束应留下的文件

```
logs/
├── system_info.txt
├── lsusb.txt
├── arecord_hw_params.txt
├── audio_capture_normal_user.log
├── audio_capture_test.wav
├── gccphat_normal_user.log
└── concurrent_10min.log
```

并能回答：采集卡是否被 USB 识别 / 能否普通用户录出双声道 / 实际多少通道、采样率 / 左右声道是否对应左右肩麦 / 两麦间距与固定方式 / 佩戴后四个侧前侧后位置左右时差是否稳定。