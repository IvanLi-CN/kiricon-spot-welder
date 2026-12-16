# 当前架构基线

当前设计基线为 `ESP32-S3FH4R2`、`FUSB302B10MPX`、外部 `UCC27624DGN` 栅极驱动器、`TLV3501AIDBVR` 过流比较器、`SN74LVC2G00DCUR` 故障锁存、`SN74LVC2G08DCUR` 驱动许可、`TPS62162DSG` 3V3 buck 和 `TPS61089RNR` 10 V gate boost。

完整 GPIO、封装脚、复位态和未使用脚只以 [pinout.md](../design/pinout.md) 为准；当前设计不保留其他 MCU 的 GPIO、模拟前端、栅极驱动或定时器接口。

迁移原因、验证要求和器件依据见 [ADR 0001](../adr/0001-esp32-s3-mcu-migration.md)、[ESP32-S3 迁移研究](esp32-s3-migration-research.md) 和 [待验证项](open-questions.md)。
