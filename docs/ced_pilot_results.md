# CED-Mini INT8 零样本 pilot 试跑（2026-12-26）

> 数据：`D:\回声腕带\raw\` 中现有 9 条 pilot 录音（敲门 5、门铃 3、闹钟 1），**无背景音、无未知类、不是正式验收**。
> 环境：Windows PC，Python 3.13，sherpa-onnx 2.0.4，CED-Mini INT8（`model.int8.onnx`），CPU 2 线程；音频用 ffmpeg 解码为 16 kHz 单声道后**整段**送入。
> 耗时是 **PC 上单次推理**，不能当作 X5 CPU 耗时；模型加载约 0.11 s。正式延迟仍需在 X5 上实时流测量。

## 整段推理结果（当前映射：仅 top1 ∈ {Doorbell→门铃, Knock→敲门, Alarm clock→闹钟}）

| 文件（相对 raw/） | 时长(s) | 推理耗时 中位/范围(ms) | CED top1 | top1 分数 | 当前规则输出 | top5 |
|---|---:|---|---:|---:|---|---|
| 敲门/敲门_安静_01.mp3 | 5.14 | 9.6 / 9.3–11.2 | Knock | 0.372 | 敲门 | Knock 0.372<br>Mechanisms 0.320<br>Gears 0.221<br>Ratchet, pawl 0.163<br>Speech 0.113 |
| 敲门/敲门_安静_02.mp3 | 4.46 | 7.6 / 7.5–8.0 | Mechanisms | 0.414 | 未知 | Mechanisms 0.414<br>Gears 0.367<br>Ratchet, pawl 0.219<br>Tick 0.203<br>Tick-tock 0.194 |
| 敲门/敲门_安静_03.mp3 | 6.14 | 14.0 / 12.0–16.9 | Tick-tock | 0.554 | 未知 | Tick-tock 0.554<br>Tick 0.456<br>Speech 0.432<br>Clock 0.043<br>Bird 0.016 |
| 敲门/敲门_轻度嘈杂_04.mp3 | 2.35 | 4.8 / 4.7–5.0 | Mechanisms | 0.105 | 未知 | Mechanisms 0.105<br>Typewriter 0.073<br>Gears 0.068<br>Single-lens reflex camera 0.049<br>Clatter 0.033 |
| 敲门/敲门_重度嘈杂_05.mp3 | 6.70 | 14.0 / 11.8–15.6 | Speech | 0.822 | 未知 | Speech 0.822<br>Tick-tock 0.258<br>Tick 0.251<br>Sliding door 0.222<br>Door 0.117 |
| 门铃/门铃_安静_01.mp3 | 4.27 | 11.4 / 10.5–11.9 | Doorbell | 0.635 | 门铃 | Doorbell 0.635<br>Ding-dong 0.088<br>Speech 0.045<br>Tubular bells 0.039<br>Music 0.035 |
| 门铃/门铃_安静_02.mp3 | 4.18 | 7.1 / 7.0–7.5 | Ding-dong | 0.227 | 未知 | Ding-dong 0.227<br>Doorbell 0.189<br>Music 0.150<br>Sliding door 0.148<br>Beep, bleep 0.052 |
| 门铃/门铃_安静_03.mp3 | 7.90 | 18.1 / 13.8–19.5 | Speech | 0.790 | 未知 | Speech 0.790<br>Sliding door 0.357<br>Door 0.223<br>Ding-dong 0.062<br>Music 0.050 |
| 闹钟/闹钟_安静_01.mp3 | 5.50 | 11.9 / 10.3–12.2 | Ringtone | 0.809 | 未知 | Ringtone 0.809<br>Music 0.538<br>Telephone 0.102<br>Speech 0.074<br>Telephone bell ringing 0.024 |

## 初步观察（仅 pilot，待更多数据验证）

- 9 条整段 top1 按当前严格映射只对 2/9：门铃 1/3、敲门 1/5、闹钟 0/1。
- `门铃_安静_02` top1 是 `Ding-dong`（0.227），top2 才是 `Doorbell`（0.189）；`Ding-dong` 是 AudioSet 独立标签，可列为候选，但不要未经验证直接改映射。
- `闹钟_安静_01` top1 是 `Ringtone`（0.809），不是 `Alarm clock`；`Ringtone` 也可能混入手机铃声，是否并入需验证集决定。
- 敲门 5 条里 4 条 top1 不是 `Knock`（多为 Mechanisms / Tick-tock / Speech），说明当前零样本模型对真实家庭敲门声不稳，后续需补数据、调窗口或自训。
- 片段长度实验（0.5/1/1.5/2/3 s，取最大能量窗）多数比整段更差或更不稳定；该实验只是粗测，不能替代实时流测试。
- 下一步：在验证集上定阈值 θ；同时评估是否扩标签（至少 `Ding-dong`、`Ringtone`）或走自训分支。**不要在测试集上试到过为止。**
