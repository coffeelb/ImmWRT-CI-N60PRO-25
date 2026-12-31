# ImmWRT-CI-N60PRO-25

## 支持机型

调用共用核心 [`WRT-CORE.yml`](.github/workflows/WRT-CORE.yml)，基于 [`chasey-dev/immortalwrt-mt798x-rebase`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)（`25.12` 分支）编译，产物自动发布至 Releases：

| Workflow | 配置文件 | 目标设备 | 硬件与上游说明 |
|---|---|---|---|
| `N60PRO` | `Config/N60PRO.txt` | 磊科 NETCORE N60 Pro (MTK U-Boot layout) | `netcore_n60-pro-mtkuboot`（`mediatek/filogic`），MT7986A、Linux 6.12、MTK 闭源 `mt_wifi` + `warp` + `hnat` 硬件加速（`IMAGE_SIZE=117248k`） |

> 上游 `target/linux/mediatek/image/filogic-ext.mk` 的 `DEVICE_PACKAGES` 会自动并入 `kmod-usb3`、`automount`、`kmod-usb-ledtrig-usbport`；公共配置 `Config/GENERAL.txt` 启用 MT7986 闭源 Wi-Fi (`mt_wifi` / `warp` / `mtwifi-cfg-ucode`) 与 `luci-app-mtwifi-cfg`、`luci-app-eqos-mtk`、`luci-app-turboacc-mtk`。`v2ray-geoip` / `v2ray-geosite` 不默认写入 `GENERAL.txt`，启用或后装 `HONK` / `HonkGate` 时由依赖自动拉取。

---

## 默认信息

| 项目 | 默认值 |
|---|---|
| 管理地址 | `192.168.6.1` |
| 主机名 | `ImmortalWrt` |
| 登录密码 | 无（空密码） |
| 界面主题 / 语言 | `bootstrap` / 简体中文（`zh_Hans`） |
| 时区 | `Asia/Shanghai` |

---

## 致谢

- [`VIKINGYFY/CloseWRT-CI`](https://github.com/VIKINGYFY/CloseWRT-CI) — 本仓库 CI 框架上游
- [`chasey-dev/immortalwrt-mt798x-rebase`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase) — MT798x 25.12 闭源驱动上游源码
- [`VIKINGYFY/packages`](https://github.com/VIKINGYFY/packages) — `luci-app-wolultra`

## License

[MIT](./LICENSE)
