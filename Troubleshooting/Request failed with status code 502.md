# TerraMaster TOS 7：Request failed with status code 502 排查與修復指南
Updated @ 2026-12-22 

> 實測案例：TOS 7.0.1720（2026 年 12 月 21 日）
>
> 適用對象：原廠 TerraMaster TNAS 及 DIY NAS 的 TOS 7 用家。本文不是 TerraMaster 官方文件。

## 1. 問題描述

如果 NAS 可以開機，瀏覽器也能顯示 TOS 7 的登入頁面，但登入或載入頁面時出現以下訊息：

```text
Request failed with status code 502
```

或者瀏覽器顯示 `502 Bad Gateway`，不一定代表 NAS 系統已損毀，也不一定需要重裝 TOS。

HTTP 502 通常表示閘道或反向代理無法從後端服務取得有效回應。本案例中，TOS 的 Web 前端仍能正常回應，但負責後端 API 的 `TOSDaemon.service` 因啟動逾時而反覆重啟，導致 Nginx 無法連接後端服務。

**注意：502 有多種成因。只有確認是相同的服務啟動逾時問題後，才應使用本文的修復方法。** 此問題在 DIY NAS 上實際發生，但同類的啟動延遲並非 DIY 硬件所獨有；原廠 NAS 同樣可以參考以下診斷流程，本文並未在原廠 NAS 實測此故障。

## 2. 開始前的注意事項

- 先確保重要資料及系統設定已有可用備份。
- 若剛更新系統，先確認更新程序已完成；不要強行中斷更新、初始化或儲存池同步。
- 以下步驟需要 NAS 本機終端，或已啟用且能連接的 SSH，以及管理員/root 權限。
- 如果在 Windows 執行檢查，可使用 PowerShell；NAS 上的 Linux 指令則必須在 NAS 的終端執行。
- 第 3 至 6 節主要是唯讀診斷。第 7 節開始會修改 systemd 設定／重啟服務，請安排在不影響其他用家的時間進行。
- TOS 版本不同，服務名稱、端口及日誌位置可能不同。以下數值來自本案例，請以自己系統的實際設定為準。
- 不要刪除系統或資料磁碟分割區、重建儲存池、重新初始化 PostgreSQL，或任意修改原廠 Nginx 設定來嘗試消除 502。

## 3. 第一步：確認 Web 前端及 API 是否正常

### Windows PowerShell

將以下 `192.168.1.100` 替換成自己的 NAS 內網 IPv4 位址。

```powershell
curl.exe -i --max-time 10 http://192.168.1.100:5000/
curl.exe -i --max-time 10 http://192.168.1.100:5000/v2/Initialise/IsInitialise
curl.exe -k -i --max-time 10 https://192.168.1.100:5002/v2/Initialise/IsInitialise
```

本案例使用 HTTP 5000 及 HTTPS 5002；如果你的端口不同，請修改指令。第三條的 `-k` 只用於內網短暫測試（略過憑證驗證），不要用作日常連接方式。

| 測試結果 | 初步判斷 |
| --- | --- |
| 根目錄回傳 HTTP 200，但 API 回傳 HTTP 502 | Web 前端可以連接，優先排查其後端服務 |
| HTTP 及 HTTPS 的同一 API 都回傳 502 | 不宜單純判斷為 HTTPS 憑證問題 |
| 內網 IP 正常，但外網域名回傳 502 | 優先檢查外部反向代理（如 Nginx Proxy Manager）的轉發設定，未必是本文的問題 |
| 全部連接逾時或被拒絕 | 先檢查 IP、網絡、端口及 Web 服務；這不等同於 HTTP 502 |
| API 回傳 404 | 路徑可能因版本而異，請檢查瀏覽器開發者工具的 Network（網絡）頁面所顯示的失敗 API |

若能在終端登入 NAS，但電腦無法連接，也可以在 NAS 上執行：

```bash
ip -br addr
ss -lntp
curl -i --max-time 10 http://127.0.0.1:5000/
curl -i --max-time 10 http://127.0.0.1:5000/v2/Initialise/IsInitialise
```

若 Nginx 只綁定特定 IP，請改用 NAS 實際監聽的位址。

## 4. 第二步：檢查 TOSDaemon 及後端端口

登入 NAS 終端並取得 root 權限。若系統支援 sudo，可以使用：

```bash
sudo -i
```

已經是 root 則無需執行上面的指令。
如果是用安裝時候建立的 用戶名稱 (超級用戶) 登入就可以直接進行以下指令

檢查服務狀態與設定：

```bash
systemctl status TOSDaemon.service --no-pager -l
systemctl show TOSDaemon.service -p ActiveState -p SubState -p Result -p NRestarts -p TimeoutStartUSec
systemctl cat TOSDaemon.service
```

再檢查開機後的服務日誌及監聽端口：

```bash
journalctl -b -u TOSDaemon.service --no-pager -n 100
ss -lntp | grep ':5050'
```

本案例的 Nginx 後端位址是 `127.0.0.1:5050`。

重點留意：

- 服務長時間處於 `activating`、`failed` 或 `auto-restart`，而非穩定的 `active (running)`。
- 日誌反覆報告啟動逾時（timeout），並安排重新啟動。
- `NRestarts` 持續增加。可隔一段時間再執行一次 `systemctl show` 以觀察變化。
- 原本的啟動時限，例如 `TimeoutStartUSec=20s`。
- 後端端口 5050 沒有監聽，或只在反覆重啟之間短暫出現。

若名稱不存在，先找出實際服務：

```bash
systemctl list-units --type=service --all | grep -i tos
systemctl list-unit-files --type=service | grep -i tos
```

不同名稱或後端端口請勿直接套用本案例的修復指令。

## 5. 第三步：排除其他故障原因

### 5.1 Nginx

```bash
systemctl status nginx.service --no-pager -l
journalctl -b -u nginx.service --no-pager -n 80
ss -lntp | grep -E ':(5000|5002|5050)[[:space:]]'
```

如系統有 Nginx 錯誤日誌，可查看實際設定所指定的 error log；常見路徑是 `/var/log/nginx/error.log`（未必適用每個 TOS 版本）。

若 Nginx 在運作，而錯誤提及無法連接 upstream（例如 connection refused），應檢查後端是否確實存在並監聽正確位址。即使 Nginx 正常，也不能保證其代理的 API 正常。

### 5.2 PostgreSQL 及資料掛載服務

```bash
systemctl status postgresql.service --no-pager -l
systemctl status tnas-mntdata.service --no-pager -l
systemctl list-units --type=service --all | grep -i postgres
```

如果系統已有 `pg_isready`，且確認 PostgreSQL 使用本案例中的 5032 端口：

```bash
pg_isready -h 127.0.0.1 -p 5032
```

本案例得到 `127.0.0.1:5032 - accepting connections`，代表 PostgreSQL 當時可以接受連接，但這個結果本身並不證明所有資料庫功能均正常。

### 5.3 磁碟、記憶體、系統錯誤

```bash
df -h
df -i
free -h
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
journalctl -k -b --no-pager -n 100
```

確認系統及資料分割區有足夠空間、沒有 inode 用盡、資料磁碟已正確掛載，並留意 I/O errors、檔案系統錯誤及記憶體不足（OOM）等訊息。

如果 PostgreSQL 無法啟動、資料未正確掛載、磁碟有錯誤，或 TOSDaemon 日誌出現其他明確錯誤，應優先處理該問題或聯絡 TerraMaster 支援，而不是盲目增加逾時時間。

## 6. 第四步：判斷是否符合啟動逾時的案例

| 發現 | 是否適合進行第 7 節 |
| --- | --- |
| TOSDaemon 持續啟動逾時／重啟；後端端口沒有穩定監聽；未發現其他明顯故障 | 可以嘗試臨時延長啟動時限 |
| TOSDaemon 已穩定運作，但 API 仍然 502 | 不應直接套用，繼續查看代理及 API 日誌 |
| TOSDaemon 因設定、權限、程式或資料庫錯誤退出 | 應處理實際錯誤 |
| 磁碟、資料掛載或資料庫存在故障 | 先處理相關故障 |

另可使用：

```bash
systemd-analyze critical-chain TOSDaemon.service
```

這有助查看開機時的服務依賴和啟動耗時。服務尚未成功啟動時，未必能取得有效的啟動耗時；修復後可再執行作比較。

## 7. 第五步：先作臨時修復測試

> 只有確認第 6 節所述的啟動逾時情況，才進行以下操作。重啟 TOSDaemon 可能會短暫中斷 TOS 管理介面。

不要直接修改 TOS 原廠的 service 檔案。使用 systemd 的 drop-in 設定，可單獨覆寫 `TimeoutStartSec`；測試階段先放在 `/run/systemd/system/`，一般重開機後即會消失。

以下以 120 秒作測試，並非所有故障都需要這個數值。

先確認沒有同名 drop-in 檔案；若已存在，先查看其內容並保留原設定，勿直接覆寫。

```bash
systemctl cat TOSDaemon.service
ls -l /run/systemd/system/TOSDaemon.service.d/ /etc/systemd/system/TOSDaemon.service.d/
```

首次建立時執行（目錄尚不存在時，上一條 ls 可能顯示 No such file or directory，這是正常的）：

```bash
mkdir -p /run/systemd/system/TOSDaemon.service.d
(
  set -C
  cat > /run/systemd/system/TOSDaemon.service.d/90-diagnostic-timeout.conf <<'EOF'
[Service]
TimeoutStartSec=120
EOF
)
```

如果建立檔案失敗，或系統已有同名設定，請停止檢查，不要繼續執行下一組指令。

成功建立後：

```bash
systemctl daemon-reload
systemctl show TOSDaemon.service -p TimeoutStartUSec
```

預期：

```text
TimeoutStartUSec=2min
```

若實際值不是 2 分鐘，先用 `systemctl cat` 檢查其他 drop-in 是否覆寫了這項設定。確認無誤後才執行：

```bash
systemctl restart TOSDaemon.service
```

啟動可能需要一段時間，請等待指令結束，不要連續強制重新啟動。

### 驗證臨時修復

```bash
systemctl status TOSDaemon.service --no-pager -l
systemctl show TOSDaemon.service -p ActiveState -p SubState -p Result -p NRestarts
ss -lntp | grep ':5050'
journalctl -b -u TOSDaemon.service --no-pager -n 60
```

成功的判斷條件：

- TOSDaemon 穩定處於 `active (running)`。
- 本案例中的 `127.0.0.1:5050` 已監聽。
- 觀察數分鐘，服務沒有再因啟動逾時而反覆重啟。
- 重新測試第 3 節 API，確認取得正常的 API 回應而不是 502，再用瀏覽器實際登入 TOS 7 並確認主要管理功能可用。

如果仍出現 502、服務在 120 秒後仍逾時，或日誌出現其他錯誤，**不要不斷增加逾時值或改成無限等待**。應還原臨時設定（見第 9 節），繼續排查真正的故障原因。

## 8. 第六步：驗證成功後保留設定

只有臨時測試成功、確定有需要時，才將設定寫入 `/etc/systemd/system/`，讓它一般可在重新開機後保留。先確認此路徑沒有同名的原有設定檔。

```bash
mkdir -p /etc/systemd/system/TOSDaemon.service.d
(
  set -C
  cat > /etc/systemd/system/TOSDaemon.service.d/90-diagnostic-timeout.conf <<'EOF'
[Service]
TimeoutStartSec=120
EOF
)
```

如建立失敗，請停止，保留先前可用的設定。成功建立後，只移除第 7 節由自己新建的臨時檔案：

```bash
rm /run/systemd/system/TOSDaemon.service.d/90-diagnostic-timeout.conf
systemctl daemon-reload
systemctl cat TOSDaemon.service
systemctl show TOSDaemon.service -p TimeoutStartUSec
```

如果仍顯示 `TimeoutStartUSec=2min`，並且 `systemctl cat` 顯示永久 drop-in 已生效，就已完成設定。此時不必為了讀取設定而再次重啟正常運作的服務。

確認沒有重要操作正在進行後，可安排一次正常的 NAS 重新開機（透過管理介面，或終端的 `systemctl reboot`）。

開機後再次檢查：

```bash
systemctl status TOSDaemon.service --no-pager -l
systemctl show TOSDaemon.service -p TimeoutStartUSec -p ActiveState -p SubState -p NRestarts
ss -lntp | grep ':5050'
systemd-analyze critical-chain TOSDaemon.service
```

再實際登入 TOS 管理介面，確認問題沒有重現。系統更新可能改動或清除自訂設定，亦可能已修正原問題，因此未來升級後應重新檢查，不宜假定設定永遠有效。

## 9. 如何還原設定

如果臨時測試失敗，或日後確定不再需要本次修改，只移除按照本文建立的 `90-diagnostic-timeout.conf`，不要刪除整個 drop-in 目錄或其他自訂設定。

臨時設定（只執行存在且由自己建立的項目）：

```bash
rm /run/systemd/system/TOSDaemon.service.d/90-diagnostic-timeout.conf
```

永久設定（只執行存在且由自己建立的項目）：

```bash
rm /etc/systemd/system/TOSDaemon.service.d/90-diagnostic-timeout.conf
```

然後：

```bash
systemctl daemon-reload
systemctl show TOSDaemon.service -p TimeoutStartUSec
```

此時應回到移除這個 drop-in 後的有效設定。若需立即重新測試原設定，再於合適時間執行：

```bash
systemctl restart TOSDaemon.service
```

請注意，如果原本的逾時問題尚未解決，還原後可能再次出現 502。應保留能透過 SSH 或本機終端登入的途徑。

## 10. 實際案例紀錄

本案例發生於 2026 年 12 月 21 日，一台使用 TOS 7.0.1720 的 DIY NAS。以下是已確認的重點：

| 項目 | 排查結果 |
| --- | --- |
| TOS Web 前端 | HTTP 5000 根目錄回傳 200 OK |
| 初始化 API | `/v2/Initialise/IsInitialise`，HTTP 5000 和 HTTPS 5002 均回傳 502 |
| Nginx | 前端正常回應，後端代理目標為 127.0.0.1:5050 |
| TOSDaemon | 啟動逾時、反覆重啟，當時 NRestarts 曾達 85 |
| PostgreSQL | 127.0.0.1:5032 可接受連接 |
| 磁碟及記憶體初步檢查 | 未發現明顯異常 |
| 原本啟動時限 | 20 秒 |
| 修復後實際 TOSDaemon 啟動耗時 | 22.694 秒 |
| 臨時延長時限 | 120 秒 |
| 修復結果 | TOSDaemon 正常運作、5050 開始監聽、TOS 網頁可成功登入 |
| 再開機結果 | 寫入永久 drop-in 後，重新開機成功 |

修復後的實際 `systemd-analyze critical-chain TOSDaemon.service` 輸出節錄：

```text
TOSDaemon.service +22.694s
└─tnas-mntdata.service @19.154s +35.799s
  └─postgresql.service @19.138s +5ms
    └─postgresql@13-main.service @16.071s +3.049s
      └─basic.target @15.974s
```

這裏的 `+22.694s` 是 TOSDaemon 在成功啟動的開機過程中所記錄的服務啟動耗時，並非 NAS 整體開機時間。

由於實際耗時超過原本 20 秒的限制，所以即使只超出約 2.7 秒，也足以使服務反覆啟動失敗。將時限延長至 120 秒後，服務可完成啟動，無需為這次故障重裝 TOS。

本案例確認了服務啟動時限不足是造成 502 的直接原因；至於為何該環境的 TOSDaemon 啟動需要較長時間，尚未進一步確認。因此，延長時限是經實測有效的處理方法，而非證明底層啟動延遲已獲永久修正。

## 11. 結論

遇到 TOS 7 的 502 錯誤時，可按以下次序排查：

1. 測試內網 IP、Web 前端及 API，確認故障發生在哪一層。
2. 檢查 Nginx、TOSDaemon、後端端口及相關日誌。
3. 排除資料庫、磁碟、資料掛載及系統資源問題。
4. 只有在確認 TOSDaemon 反覆啟動逾時的情況下，才用臨時 drop-in 延長時限。
5. 驗證成功後才保留永久設定，並在重新開機後再次確認服務正常。

這個方法並非針對 DIY NAS 硬件本身，而是針對 TOS 後端服務的啟動逾時情況。其他 TOS 7 用家若出現相同症狀，亦可依此方式定位問題。

## 12. 參考資料

- [MDN — HTTP 502 Bad Gateway](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/502)
- [systemd.service — TimeoutStartSec](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd.unit — Drop-in configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

## 致謝

本指南由 NAS 用家的實際測試及故障排查紀錄整理而成。特別感謝 **ChatGPT（OpenAI）** 參與本次 TOS 7 故障排查、分析服務日誌、協助制定修復方案，以及整理本指南。

本指南所述修復成果基於上述實際案例，其他硬件及 TOS 版本的結果可能有所不同。

