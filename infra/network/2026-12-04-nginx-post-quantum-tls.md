# Nginx 上後量子 TLS：把 OpenSSL 3.5 靜態編進去，不動系統

> 結論先說：Ubuntu 24.04 的 OpenSSL 是 3.0.13，沒有 ML-KEM。要讓 nginx 支援 `X25519MLKEM768`，最乾淨的做法不是換系統的 OpenSSL，而是**把 OpenSSL 3.5 靜態編進 nginx**，用 systemd drop-in 換掉執行檔。系統其他程式完全不受影響，要退回刪一個檔案加重啟就好。

---

## 先把傳聞和問題分開

2026 年 11 月底，社群上流傳「RSA-2048 被破解了」。查了一輪：**沒有可信來源證實**，都是二手轉述，沒有人公布被分解的金鑰或新演算法。（我讀的主要是部落格和整理文，沒有逐篇對原始論文，這點要打折。）

但這不代表可以不管。真正的風險是 **harvest now, decrypt later**：有人現在把你的加密流量全錄下來，等量子電腦夠強再解。這個風險在傳聞之前就存在，傳聞只是提醒。

要處理的是哪一塊，要分清楚：

| 項目 | 防什麼 | 現在要不要動 |
|---|---|---|
| TLS 金鑰交換（本文） | 錄下來以後再解 | **要**，瀏覽器已經支援 |
| 憑證簽章（RSA / ECDSA） | 即時偽造身分 | 不急，CA 和瀏覽器還沒普遍支援後量子簽章 |

金鑰交換改成混合式 `X25519MLKEM768`（傳統 X25519 加 NIST ML-KEM-768）。混合的意思是：兩邊都要被破，才算破，所以就算 ML-KEM 之後被發現有弱點，也不會比現在更差。

Chrome / Edge 131 以後、Firefox 132 以後預設就會送這個，**伺服器只要支援，使用者就自動受保護**，不用使用者做任何事。

---

## 為什麼 nginx 卡住

```
$ nginx -V 2>&1 | grep OpenSSL
built with OpenSSL 3.0.13 30 Jan 2024
```

OpenSSL 3.5 才有原生 ML-KEM（3.0.x 沒有）。Ubuntu 24.04 的套件停在 3.0.13，nginx 官方套件也是連到系統的 OpenSSL。設定檔裡寫 `ssl_ecdh_curve X25519MLKEM768`，nginx 會直接起不來或忽略。

常見的兩條路，都不理想：

- **換系統 OpenSSL**：影響全機的 curl、ssh、python，風險大。
- **舊的 oqs-provider 方案**（OpenSSL 3.0 加外掛）：2025 年試過，維護成本高，3.5 出來後已經沒必要。

---

## 做法：旁路編譯，靜態連結

nginx 的 `--with-openssl=<原始碼目錄>` 會把指定版本的 OpenSSL 一起編進執行檔。沿用現行 nginx 的編譯參數，只加這一個：

```bash
W=/usr/local/src/pqc-build; mkdir -p $W && cd $W
curl -fsSLO https://www.openssl.org/source/openssl-3.5.10.tar.gz
curl -fsSLO https://www.openssl.org/source/openssl-3.5.10.tar.gz.sha256
echo "$(cut -d' ' -f1 openssl-3.5.10.tar.gz.sha256)  openssl-3.5.10.tar.gz" | sha256sum -c -
curl -fsSLO https://nginx.org/download/nginx-1.30.8.tar.gz
tar xf openssl-3.5.10.tar.gz; tar xf nginx-1.30.8.tar.gz

# 沿用現行參數，確保模組相容
ARGS=$(nginx -V 2>&1 | sed -n 's/^configure arguments: //p')
cd nginx-1.30.8
eval ./configure $ARGS --with-openssl=$W/openssl-3.5.10 --with-openssl-opt="no-tests"
make -j"$(nproc)"

install -d /opt/nginx-pqc
install -m755 objs/nginx /opt/nginx-pqc/nginx     # 只複製檔案，不 make install
/opt/nginx-pqc/nginx -V 2>&1 | grep OpenSSL        # built with OpenSSL 3.5.10
```

重點：

- **不要 `make install`**，只把執行檔放到 `/opt`，不會碰到 `/usr/sbin/nginx`。
- 沿用 `nginx -V` 的完整參數，尤其是 `--with-compat`，這樣**原本編好的動態模組（例如 ModSecurity）不用重編**，直接載入。
- 另外編一份 `openssl` 客戶端當測試工具：`make -C openssl-3.5.10 apps/openssl`。系統自己的 `openssl s_client` 還是 3.0，測不了。

---

## 先在隔離埠測，再碰正式服務

用一份最小設定，跑在 8443，和正式服務完全分開：

```nginx
http {
  server {
    listen 127.0.0.1:8443 ssl;
    ssl_certificate     /etc/ssl/example/fullchain.pem;
    ssl_certificate_key /etc/ssl/example/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ecdh_curve X25519MLKEM768:X25519:secp384r1;
    location / { return 200 "ok\n"; }
  }
}
```

測三種客戶端：

```bash
S=./openssl-3.5.10/apps/openssl
echo | $S s_client -connect 127.0.0.1:8443 -groups X25519MLKEM768 -tls1_3   # 後量子
echo | $S s_client -connect 127.0.0.1:8443 -groups X25519 -tls1_3            # 傳統
echo | $S s_client -connect 127.0.0.1:8443 -tls1_2                           # 舊客戶端
```

然後用**新執行檔對正式設定檔做語法檢查**（只檢查，不啟動）：

```bash
/opt/nginx-pqc/nginx -t -c /etc/nginx/nginx.conf
```

這一步同時驗證動態模組在新執行檔下能載入。

---

## 部署：systemd drop-in，不動套件的檔案

```ini
# /etc/systemd/system/nginx.service.d/pqc.conf
[Service]
ExecStart=
ExecStart=/opt/nginx-pqc/nginx -c /etc/nginx/nginx.conf
```

第一行 `ExecStart=` 是清空原本的設定，再指定新的。設定檔只改 `ssl_ecdh_curve`，**舊的曲線全部保留在後面**，沒有支援後量子的客戶端會自動退回：

```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:secp384r1;
```

### 一次做對：備份、基準、驗證、失敗自動還原

部署腳本的邏輯：

1. **備份** `/etc/nginx` 和原本的執行檔。
2. **記基準**：對每個網域各送一個正常請求和一個攻擊字串，記下回應狀態碼。
3. 改設定、放 drop-in、`systemctl restart nginx`。
4. **驗證**，任何一項失敗就自動還原：
   - nginx 是 active、443 有監聽
   - 後量子、傳統 X25519、secp384r1、TLS 1.2 都能連
   - 所有網域的狀態碼**和基準逐一相同**
5. 還原動作：刪 drop-in、還原 `/etc/nginx`、重啟、確認回到舊版。

第 4 步的「攻擊字串狀態碼不變」很重要。它同時驗證兩件事：服務沒壞、WAF 還在擋。我們 15 個網域裡有 6 個回 403，部署前後一模一樣。

先動備援機，驗證完再動有 VIP 的那台，兩台用同一份腳本。

---

## 踩到的坑

### 1. 驗證判斷式寫錯，反而觸發了自動還原

第一次部署被自動還原了。不是 nginx 有問題，是我的測試寫錯：

```
# 後量子曲線
Negotiated TLS1.3 group: X25519MLKEM768

# 傳統曲線，OpenSSL 3.5 的 s_client 不印上面那行，改印
Peer Temp Key: X25519, 253 bits
```

我用 `grep "Negotiated TLS1.3 group"` 去判斷傳統曲線，永遠是 0，腳本判定失敗而還原。好處是這也驗證了還原機制確實有用：binary、設定、systemd 全部回到原狀。判斷式要同時涵蓋兩種輸出格式：

```bash
grep -E "Cipher is TLS|Temp Key|group:" | grep -ciE "x25519"
```

### 2. 舊設定其實只開了一條曲線

原本全域設定是 `ssl_ecdh_curve secp384r1;`，只有 P-384。只支援 X25519 的客戶端原本其實是**連不上**的，瀏覽器沒事是因為它們會同時送多條曲線。新設定把 X25519 補上，順便修掉。

### 3. 有些 server 區塊自己覆蓋了全域設定

用 `nginx -T | grep ssl_ecdh_curve` 查全部生效的位置，我們有兩處：全域一處、某個 server 區塊另有一行 `X25519:prime256v1`。只改全域的話，那個區塊還是舊的。**改完要逐個檢查，不是只改一個地方。**

### 4. 自己人測了別台機器，結論差點下錯

驗證時有人用 hosts 檔把網域指到備援機測，看到後量子成功，就說「現在所有人連上來都是後量子」。但那時 VIP 所在的機器還沒換。正式路徑要用**實際會連的位址**測：

```bash
# 對 VIP 測，不是對單台
echo | ./openssl s_client -connect 192.168.1.45:443 -servername app.example.com \
  -groups X25519MLKEM768:X25519:secp384r1 -tls1_3
```

---

## 這個做法的代價

- **nginx 的安全更新要自己重編**。drop-in 讓服務一直跑 `/opt` 的版本，`apt upgrade` 換掉的是 `/usr/sbin/nginx`，不會影響執行中的服務，也就不會自動更新。要有人記得：小版本出來就重跑編譯腳本（約 5 分鐘）。
- 動態模組要隨 nginx 小版本重編，這點跟換 OpenSSL 無關，本來就是。
- 等 Ubuntu 或 nginx 官方套件內建 OpenSSL 3.5 以上，再改回套件，把 drop-in 刪掉就好。

---

## 怎麼從使用者端確認

命令列只能證明伺服器端可以協商。要確認真實瀏覽器：

1. Chrome / Edge 131+，打開網站，按 F12 → **Security**。
2. **Connection** 區塊應該寫：`TLS 1.3`，**Key exchange: X25519MLKEM768**。

如果沒看到，先確認瀏覽器版本，再清掉舊連線（`chrome://net-internals/#sockets` → Flush socket pools）。

---

## 檢查清單

- [ ] `nginx -V` 確認現行編譯參數，保留 `--with-compat`
- [ ] 下載 OpenSSL 3.5.x，**驗證 SHA256**
- [ ] 旁路編譯，執行檔放 `/opt`，不 `make install`
- [ ] 8443 隔離測試：後量子、傳統、TLS 1.2 三種客戶端
- [ ] 用新執行檔對正式設定做 `-t`
- [ ] `nginx -T | grep ssl_ecdh_curve`，**所有生效位置都要改**
- [ ] 部署腳本：備份、基準、驗證、失敗自動還原
- [ ] 先備援、再 VIP
- [ ] 對 **VIP** 實測，不是對單台
- [ ] 瀏覽器 DevTools 確認 Key exchange
- [ ] 記下：之後 nginx 更新要自己重編

---

## 沒處理的

- **憑證簽章**還是 RSA。後量子簽章（ML-DSA）要等 CA 發得出來、瀏覽器信得過，目前沒有可以上的路。
- 這篇只做了 TLS 金鑰交換，**沒有**處理 SSH、VPN、內部服務之間的連線；OpenSSH 近期版本有支援混合金鑰交換，值得之後另外看。
