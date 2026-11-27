[中文](README.md) | **繁體中文** | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

# FreeBox —— 一臺免費 VPS，裝下整個自託管基地

我受夠了「搶到一臺免費 ARM 機器」和「它真的能幹活」之間的鴻溝。所有
教程都停在一步空白 Ubuntu。FreeBox 是我搶到機器後裝的那一套——就是我
自己免費機器上實跑了幾個月的系統，打包成一條命令：

- **AdGuard Home**：全網去廣告/去跟蹤的過濾 DNS
- **SubHub**：從你的 x-ui 節點自動生成代理訂閱連結，不用再手改分享連結
- **狀態頁**：指標、服務檢查、手機上能點的控制按鈕
- **Uptime Kuma**：監控 + Telegram 告警，服務掛了直接推到手機
- **每週備份**：打包、sha256 校驗、分塊、傳出機器，只留最近 4 份
- **Cloudflare 隧道**：每個服務都有域名和 HTTPS，**入站埠一個不用開**

## 快速開始

需要：一臺乾淨的 Debian/Ubuntu VPS（ARM 或 x86，多數模組 1GB 記憶體夠）、
root，可選一個託管在 Cloudflare 的域名。

```bash
git clone https://github.com/<you>/freebox.git
cd freebox
cp config.example.env config.env   # 填你自己的域名和令牌
sudo ./install.sh                  # 全部模块
# 或者只装几个：
sudo ./install.sh adguard subhub backup
```

每個模組也能單獨裝——`modules/` 下每個資料夾都有自己的 README 和安裝指令碼。

## 模組一覽

| 模組 | 你得到什麼 |
|---|---|
| `adguard` | AdGuard Home 一鍵部署 + 解除安裝 |
| `subhub` | 訂閱生成/分發：節點在 JSON 裡描述一次，得到 `/令牌` 和 `/令牌/<分组>` 兩類地址；遠端節點資料庫走 scp 拉取，失敗自動用快取 |
| `status` | 我自己在用的狀態頁（採集器 + 網頁 + 可選控制 API） |
| `monitor` | Docker 版 Uptime Kuma，只綁本機，附 Telegram 通知配置步驟 |
| `backup` | 基於 rclone 的每週備份：打包 + sha256 + 400M 分塊 + 只留最近 4 份 |
| `tunnel` | cloudflared 安裝 + ingress 模板 + 我推薦的 Access 門禁做法 |

## 為什麼是這幾件

免費機器壞掉的方式都很固定：你忘了上面跑著什麼（狀態頁）、它半夜悄悄
死了（監控）、備份把磁碟塞滿（輪換）、一次證書續期讓所有 HTTPS 站點
同時掛掉（證書鏈，見下）、節點一變訂閱連結全爛（SubHub）。FreeBox 不是
六個工具拼一桌，是真金白銀踩坑踩出來的疤。

## 已經替你交過的學費

- **證書**：有些 ACME 部署只裝葉子證書。續期後瀏覽器看著正常、嚴格校驗
  全掛。要用完整證書鏈。
- **cron 與時區**：改完系統時區，cron 可能還按舊時區派活，直到重啟它。
  判斷任務跑沒跑看產物檔案，別隻看 crontab 在不在。
- **備份**：超過 1G 的整包別直傳 Google Drive，會被掐斷。分塊（備份
  模組預設 400M）、逐塊核對大小、再留第二個目的地。
- **Web 配置目錄**：備份檔案絕不能放在被通配 include 的目錄裡
  （比如 `sites-enabled/`），刪掉的服務會從自己的備份裡「復活」。
- **小記憶體機器**：一次只裝一個，裝完查一次 `free -h`。希望不是記憶體
  管理策略。

## 安全說明

- 服務儘量只綁 `127.0.0.1`，隧道才是門。
- SubHub 的令牌就是密碼。狀態頁的控制 API 必須放在認證後面。管理類
  入口建議套 Cloudflare Access。
- `config.env`、令牌、節點資料庫都已 gitignore，別手賤提交。

## 許可證

MIT。拿去用，把你的機器跑起來，壞了回來告訴我。
