# CED-Mini INT8 零样本 pilot 试跑（2026-12-26）

> 边界：本次 pilot **未应用 θ 阈值、无背景音、无未知类、非实时流、无 X5 计时**；2/9 只是风险预警，不能当最终准确率或验收结果。**P1 当前标为红色风险**，进入“候选映射验证 + 自训分类器”双路线，v8 验收线不变。
> 数据：`D:\回声腕带\raw\` 中现有 9 条 pilot 录音（敲门 5、门铃 3、闹钟 1）。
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

## 人工复听清单（待 owner 填）

逐条复听这 9 条，确认文件名是否真的符合声音；含说话 / 开门 / 脚步的标为**混合样本**，不直接拿来判断模型能力。

| 文件 | top1 | 重点检查 | 人工结论（待填：可信 / 标签错 / 混合声） |
|---|---|---|---:|
| 敲门_安静_01 | Knock 0.372 | 是否只有敲门声，有无开门/脚步 | |
| 敲门_安静_02 | Mechanisms 0.414 | 实际是什么敲击材质；有无额外声音 | |
| 敲门_安静_03 | Tick-tock 0.554 | 是否像钟表滴答；有无说话声（Speech 0.432） | |
| 敲门_轻度嘈杂_04 | Mechanisms 0.105 | 嘈杂声是什么；是否仍能算干净敲门 | |
| 敲门_重度嘈杂_05 | Speech 0.822 | 是否录进说话/开门；可能已不适合当干净敲门样本 | |
| 门铃_安静_01 | Doorbell 0.635 | 确认是门铃 | |
| 门铃_安静_02 | Ding-dong 0.227 | 确认是门铃；是否就是 Ding-dong 类声音 | |
| 门铃_安静_03 | Speech 0.790 | 检查是否录进说话声；门铃是否清楚 | |
| 闹钟_安静_01 | Ringtone 0.809 | 实际是闹钟还是手机铃声？若只是手机铃声，文件名不应标“闹钟” | |

## 初步观察（仅 pilot，待更多数据验证）

- 9 条整段 top1 按当前严格映射只对 2/9：门铃 1/3、敲门 1/5、闹钟 0/1；**2/9 不能当最终准确率**，但敲门弱信号已足够预警零样本 CED 对真实家庭声音不稳。
- `门铃_安静_02` top1 是 `Ding-dong`（0.227），top2 才是 `Doorbell`（0.189）；`Ding-dong` 是 AudioSet 独立标签，可列为候选，但不要未经验证直接改映射。
- `闹钟_安静_01` top1 是 `Ringtone`（0.809），不是 `Alarm clock`；`Ringtone` 也可能混入手机铃声，是否并入需验证集决定；手机铃声已不作为未知类，避免口径冲突。
- 敲门 5 条里 4 条 top1 不是 `Knock`（多为 Mechanisms / Tick-tock / Speech），说明当前零样本模型对真实家庭敲门声不稳，后续先人工复听、补干净数据、做候选映射验证，仍不行就启动自训。
- **最大能量窗实验只代表离线截取**：现场无法预知最大能量窗；实时方案应使用固定环形缓冲区（16 kHz 单声道，先试 2 s 窗口、每 250 ms 更新一次、连续运行、同一事件只触发一次、静音约 0.5 s 记结束、触发后冷却）。不能等事件结束后再收集完整窗口。
- 下一步：先人工复听 9 条并清理混合样本；补每类 20 条干净开发集；在独立验证集上比较候选映射 A/B/C；任一已知类低于 8/10 就转自训；**不要在测试集上试到过为止。**
