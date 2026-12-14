# SRBMiner-Multi-rigeos-win-release

Official RigeOS Windows R-scripts wrapper repository for [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases).

## Overview

- **Upstream binary**: Byte-for-byte unmodified `SRBMiner-MULTI.exe`, `WinRing0x64.sys`, and `ReadMe.txt` from the official SRBMiner-Multi Windows release (`doktor83/SRBMiner-Multi`).
- **R-scripts v1 wrapper**: `R-config.wsf`, `R-run.wsf`, `R-stats.wsf` (queries SRBMiner-Multi's local HTTP API on `127.0.0.1`).
- **TLS & multi-pool handling**: Automatically translates `stratum+ssl://` / `stratum+tcp://` URLs into SRBMiner's `--pool` and `--tls` options, while keeping raw `host:port` endpoints working as-is.
- **Extra arguments**: All flight sheet extra arguments (`extra_args` / `user_config`) are forwarded verbatim (except overclock/fan/API flags managed by RigeOS Win Client), so new miner parameters and dual-mining options work without modifying the wrapper.
- **Explicit business parameters**: Business parameters (algorithm/coin, pool, wallet/user, worker, password, devices, etc.) come only from the flight sheet. If extra arguments contain any parameter listed in `runtime.json` `business_args` (exact name or `name=value`), R-config stops generating that group and the extra arguments win. `reserved_args` only blocks technical wiring (API/control), overclock/temperature, info-only and external-script parameters. With `worker_in_login` from newer clients, the worker is never guessed from dots in the wallet.
- **Supported coins**: `PEARL` (`PRL`), `NEB`, `QUAN` (`QTC`), `NOID`, `XMR`, `ERG`, `RVN`, `XEL`, `ZANO`, `EPIC`, `IRON`, `VRSC`, `CSD`, `QBC`, `DCR`.
- **Pool recommendation (InnovLab / failover)**: Always configure multiple failover hostnames in `pool_urls` with `stratum+ssl://`. For InnovLab Pool (`innovlab.cc`), separate **HK** and **EU** flight sheets and place **low-latency `fast-*` endpoints first, DDoS-protected endpoints after**. See ready-made sheets in [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet).

## Build & Verify

Requires [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk) (`>= 1.1.0`) and Python 3.9+.

```sh
python3 pack.py --sdk ../rigeos-win-miner-sdk --output dist
```

## Example Flight Sheet (NEB / InnovLab)

```json
{
  "name": "NEB.SRBMiner-Multi.innovlab.win.3.9.3-r1",
  "coin": "NEB",
  "items": [
    {
      "miner": "custom",
      "pool_urls": [
        "stratum+ssl://fast-hk1.innovlab.cc:4370",
        "stratum+ssl://fast-hk2.innovlab.cc:4370",
        "stratum+ssl://hk.innovlab.cc:4370"
      ],
      "miner_config": {
        "miner": "SRBMiner-Multi",
        "software_version": "3.9.3-r1",
        "install_url": "https://github.com/getrigeos/SRBMiner-Multi-rigeos-win-release/releases/download/v3.9.3-r1/SRBMiner-Multi-rigeos-win-3.9.3-r1.zip",
        "cuda": true,
        "cpu": false,
        "opencl": false,
        "template": "%WAL%.%WORKER_NAME%",
        "url": "stratum+ssl://fast-hk1.innovlab.cc:4370",
        "pass": "x"
      }
    }
  ]
}
```

---

## 中文说明

本仓库用于将 [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases) 官方 Windows 发布封装为 RigeOS Win Client R-scripts v1 矿工包。

- **官方原版二进制**：`SRBMiner-MULTI.exe`、`WinRing0x64.sys` 与 `ReadMe.txt` 均逐字节取自官方 Windows release，不做任何修改。
- **自动处理 SSL 与多池**：飞行表里填写的 `stratum+ssl://` / `stratum+tcp://` / 裸 `host:port` 会自动转换为 SRBMiner 的 `--pool` 与 `--tls` 参数。
- **完整附加参数透传**：飞行表中的附加参数（`extra_args` / `user_config`）均原样透传给矿工，仅拦截由客户端统一托管的超频、风扇与本地 API 端口参数；后续矿工升级时，用户通常只需更新飞行表中的下载链接与版本号即可继续使用。
- **业务参数在飞行表里明写**：算法/币种、矿池、钱包/用户、worker、口令、设备等业务参数只来自飞行表；额外参数里写了 `runtime.json` `business_args` 中任一参数（精确名或 `名=值`），R-config 就不再生成该组，以额外参数为准。`reserved_args` 只拦截技术接线（API/控制）、超频/温控、只打印信息和执行外部脚本的参数。新客户端下发 `worker_in_login` 时，不再按钱包里的点号猜测 worker。
- **支持币种**：`PEARL`（`PRL`）、`NEB`、`QUAN`（`QTC`）、`NOID` 及多种主流 GPU/CPU 算法。
- **矿池推荐规范**：建议在 `pool_urls` 中配置多个域名作为故障切换备用并优先使用 `stratum+ssl://`；若使用 InnovLab 矿池，请按 **HK / EU 分区域**建表，且有 `fast-*` 节点的币种保持 **`fast` 节点在前、高防节点在后**。现成飞行表见 [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet)。
- **需配合 [RigeOS Win Client](https://github.com/getrigeos/rigeos-win-client/releases) 使用。**
