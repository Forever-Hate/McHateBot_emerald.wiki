## 重要!!!此wiki以最新版本為主
## 請事先準備好1隻正版帳號，並清空身上物品，站在卸盒機前面，然後下線<br>
## 之後開啟[McHateBot] 輸入/m [BotID] start 即可開始卸盒
## 重要!!!重要!!!重要!!!一定要看完此wiki
### 操作說明:
```
1.請先使用記事本軟體(notepad++或其他軟體)開啟[config.json]
2.依照上面的指示依序填入對應的資料(如不會填寫，下面有詳細介紹，記得要存檔)
3.開啟[McHateBot]
----------------(以下microsoft認證須看)-------------------
4.第1次啟動[McHateBot]時，會需要認證，所以開啟後前往https://www.microsoft.com/link並登入帳戶
5.依照黑窗上面的認證碼輸入至網站
6.並點選同意後即可關閉網頁
7.重啟McHateBot即可使用
---------(以下可能已經microsoft認證過後的須看)-------------
4.如果黑窗沒有出現上面的連結的話，恭喜你無須再認證了，可以繼續使用
```
### 指令說明:
```
指令列表: 以下[BotID]請輸入作為bot的MinecraftID
         以下指令皆須在指令白名單內才能輸入

/tpa <BotID>                 將您傳送至bot旁邊
/tpahere <BotID>             將bot傳送至您的所在位置
/m <BotID> <money/coin>      查詢bot目前持有金額
/m <BotID> pay ID $          將bot身上的錢轉帳給指定ID
/m <BotID> <payall/payAll>   將bot身上的所有錢轉帳給自己
/m <BotID> cancelpay         取消下次的轉帳(僅限跨分流)
/m <BotID> start             開始存綠寶石
/m <BotID> stop              暫停存綠寶石
/m <BotID> throw             丟棄垃圾
/m <BotID> cmd <文字或指令>   透過bot發送訊息或指令
/m <BotID> afk               使bot去特定公傳點掛機(支援礦車)[建議設置發車站]
                             (指令傳送後10秒後會去偵測半徑5格範圍裡的礦車)
/m <BotID> switch            強制切換宣傳文字(將會破壞下一次完整循環)
/m <BotID> about             關於作者
/m <BotID> help              獲取指令幫助
/m <BotID> version           獲取當前版本號
/m <BotID> exit              關閉bot
```
### config.json:
```
注意:"雙引號"及"[]"和","缺一不可
{
  "ip": "jp.mcfallout.net",                  伺服器IP:
  "port": "25565",                           port:
  "username": "Minecraft帳號",               Minecraft帳號:請覆蓋(Minecraft帳號)字樣，並填入您的電子郵件
  "password": "Minecraft密碼",               Minecraft密碼:請覆蓋(Minecraft密碼)字樣，並填入您的密碼
  "auth": "microsoft",                      驗證方式:還沒轉移帳號就填"mojang"
  "whitelist": ["指令白名單ID"]              指令白名單:能夠發送指令的ID 
                                            如需開給多人權限，請輸入["ID1","ID2","ID3"....]
}
如格式已經跑掉，請複製以下文字並覆蓋config.json裡的所有內容後，重新輸入(請連大括號一起複製)
{
  "ip": "jp.mcfallout.net",                 
  "port": "25565",                          
  "username": "Minecraft帳號",               
  "password": "Minecraft密碼",               
  "auth": "microsoft",                      
  "whitelist": ["指令白名單ID"]             
}
```
### settings.json:
```
{
  "forward_ID":"XXX",                            訊息轉發的Minecraft ID
                                                 [如需使用回覆訊息，一定要設定]

  "forward_DC_ID:"XXX",                          當轉發ID不在線上時會發的DC_ID
                                                 (請輸入DC數字ID)[不是#後面的數字] 不知道的下面有說明
                                                 [如需使用DC bot，一定要設定]

  "waiting_for_tp_delayTime": 10000,             等待TP的毫秒數(1000 = 1秒)

  "waiting_for_transfer_delayTime": 10000,       等待轉帳的毫秒數(1000 = 1秒)

  "store_emerald_cycle_delayTime": 3000,         存綠寶石的循環時間(1000 = 1秒)

  "store_emerald_check_times": 10,               檢查是否有界伏盒，超過指定次數結束卸盒

  "enable_multiple_place_store": true,           是否啟用多點卸盒(開:true 關:false)

  "store_place": [""],                           卸盒地點(請直接輸入公傳名稱ID,ID_2,ID_3...)
                                                 如需新增地點，請輸入["公傳1","公傳2","公傳3"....]
                                                 (卸完盒自動前往下一地點，無法前往時，將會下一地點，以此類推...)
       
  "enable_payall_logs": true,                    是否紀錄轉帳全部金額的紀錄(開:true 關:false)

  "enable_pay_logs": true,                       是否紀錄轉帳金額的紀錄(開:true 關:false)

  "enable_trade_announcement": true,             是否啟用交易頻宣傳(開:true 關:false)

  "trade_announce_cycleTime": "605000",          宣傳間隔時間(1000 = 1秒)

  "enable_trade_content_cycle": true,            是否啟用宣傳文字循環放送(開:true 關:false)
                                                 使用前提:[開啟"enable_trade_announcement"] 

  "content_skip_count": "1",                     第1則訊息隔幾次放送1次，如需正常循環，請設定為"1"
                                                 使用前提:[開啟"enable_trade_content_cycle"] 

  "trade_content": [["",""],["",""]],            訊息內容(記得打上[$]) 
                                                 如需新增宣傳訊息，請輸入[["1-1","1-2"],["2-1","2-2"]......]
                                                 如果不需要使用另一群組，請直接刪除即可，空白的訊息也是
                                                 ex [["1-1","1-2"],["2-1","2-2"]] ---> [["1-1","1-2"]]
                                                    [["1-1",""]] ---> [["1-1"]]
                                                 還是看不懂DC #訊息發送說明 有更詳細的解說

  "enable_afk_after_store": false,               是否啟用卸盒後去特定地點掛機(開:true 關:false)

  "afk_place": [""],                             掛機地點(請直接輸入公傳名稱)["ID1","ID2","ID3"...]
                                                 如需新增地點，請輸入["公傳1","公傳2","公傳3"....]
                                                 (第1地點無法前往時，將會前往第2地點，以此類推...)

  "enable_reply_msg": true,                      是否能夠回覆訊息(開:true 關:false)
                                                 [關掉就能夠成為司令塔，對其他bot發送指令]

  "clear_reply_id_delay_time": 600000,           多久清除私訊回覆的ID(1000 = 1秒)

  "enable_discord_bot": true,                    是否啟用DC機器人(開:true 關:false)
  
  "directly_send_msg_to_dc": false,              是否直接轉發訊息至DC(開:true 關:false)
                                                 使用前提:[開啟"enable_reply_msg"跟"enable_disord_bot"]
  
  "bot_token": ""                                DC bot的token
}
如格式已經跑掉，請複製以下文字並覆蓋settings.json裡的所有內容後，重新輸入(請連大括號一起複製)
{
  "forward_ID": "XXX",
  "forward_DC_ID": "XXX",
  "waiting_for_tp_delayTime": 10000,
  "waiting_for_transfer_delayTime": 10000,
  "store_emerald_cycle_delayTime": 2500,
  "store_emerald_check_times": 10,
  "enable_multiple_place_store": true,
  "store_place": [""],
  "enable_payall_logs": true,
  "enable_pay_logs": true,
  "enable_trade_announcement": false,
  "trade_announce_cycleTime": 605000,
  "enable_trade_content_cycle": true,
  "content_skip_count": 1,
  "trade_content": [["",""],["",""]],
  "enable_afk_after_store": false,
  "afk_place": [""],
  "enable_reply_msg": true,
  "clear_reply_id_delay_time": 600000,
  "enable_discord_bot": true,
  "directly_send_msg_to_dc": false,
  "bot_token": ""
}
```
### DC機器人使用說明:
```
一.建立機器人:
  1.首先進入此網站https://discord.com/developers/applications
  2.登入後，按下右上角的[New Application]建立新的應用
  3.輸入想要的名稱後，按下建立
  4.左方欄位點選[bot]後，點選[新增bot]
  5.完成

二.取得機器人的token:
  1.建立bot完成後，點選畫面token下方的複製即可取得

三.取得DC用戶的數字ID:
  1.請先開啟DC開發者模式(使用者設定-->應用程式設定-->進階-->開啟開發者模式)
  2.對著自己按右鍵，點選[複製ID]，即可取得DC數字ID

四.邀請bot至伺服器:
  1.建立完bot後，切換至OAuth2--->URL Generator
  2.在SCOPES選單中，勾選bot
  3.複製下面的網址至網頁
  4.將bot邀請至指定伺服器
  5.完成

五.使用:
  1.將"enable_discord_bot"設定為true
  2.將取得的token填入"bot_token"
  3.將要轉發的DC_ID填入
  4.記得要將bot邀請至1個伺服器中
  5.開啟[McHateBot]
```
### 常見問題:
```
Q:我常常不小心點擊黑窗，結果我的機器人就卡住了，怎麼辦?
A:如果您是使用windows，那您有可能開啟到黑窗的快速編輯功能，請依照下面的指示解決:
  1.對著黑窗最上面按右鍵->點選[內容]
  2.將編輯選項內的[快速編輯模式]與[插入模式]取消勾選
  3.關閉視窗後即可解決您的問題

Q:我照著指示認證帳號，但是黑窗還是一直叫我認證帳號，怎麼辦?
A:那您可以確認一下帳號是否為成人帳戶，很大的機率不是成人帳戶
  可行的解決方法是:[尋找一個成人帳戶，將您的帳號加入到此成人帳戶的家庭]
  通常都可以解決您的問題，如果還是無法解決您的問題，歡迎開一個issue
  或私訊我的DC來為您解決問題

```

### 免責聲明:
```
此bot不能使用在任何商業用途上，否則未來將不再繼續更新。
此bot並無任何病毒及後門，如有疑慮，可自行編譯其原始碼。
有任何bug或建議，歡迎使用github issue
或私訊DC:I-love-minecraft#2437

此bot為開源bot:https://github.com/Forever-Hate/McHateBot
歡迎提供意見
```
[回首頁](https://github.com/Forever-Hate/McHateBot/wiki)