## 重要!!!此wiki以最新版本為主(每個細節都很重要，請有耐心的看完)
## 請事先準備好1隻正版帳號，並清空身上物品，站在卸盒機前面，然後下線<br>

### 操作說明:
```
1.使用記事本軟體(notepad++或其他軟體)開啟[config.json]
2.依照下面config.json設定檔的介紹完成設定
3.使用記事本軟體(notepad++或其他軟體)開啟[settings.json]
4.依照下面settings.json設定檔的介紹開啟或關閉所需的功能
5.開啟[McHateBot]主程式(windows為exe)
----------------(以下microsoft認證須看)-------------------
6.第1次啟動[McHateBot]時，會需要認證，所以開啟後前往https://www.microsoft.com/link並登入帳戶
7.依照黑窗上面的認證碼輸入至網站
8.並點選同意後即可關閉網頁
9.應該能夠看到bot已成功登入伺服器
---------(以下可能已經microsoft認證過後的須看)-------------
6.如果黑窗沒有出現上面的連結的話，恭喜你無須再認證了，可以繼續使用
```
### 指令說明:
```
指令列表: 以下[BotID]請輸入作為bot的MinecraftID
         以下指令皆須在指令白名單內才能輸入

/tpa <BotID>                 將您傳送至bot旁邊
/tpahere <BotID>             將bot傳送至您的所在位置
/m <BotID> afk               使bot去特定地點掛機(支援礦車)[支援公傳點,home點]
                             (指令傳送後10秒後會去偵測半徑5格範圍裡的礦車)
/m <BotID> about             關於作者
/m <BotID> cmd <文字或指令>   透過bot發送訊息或指令
/m <BotID> cancelpay         取消下次的轉帳(僅限跨分流)
/m <BotID> currentlog        顯示當前存綠進度
/m <BotID> <money/coin>      查詢bot目前持有金額
/m <BotID> exp               查詢bot目前獲得經驗
/m <BotID> exit              關閉bot
/m <BotID> help              獲取指令幫助
/m <BotID> pay ID $ <理由>    將bot身上的錢轉帳給指定ID
/m <BotID> <payall/payAll>   將bot身上的所有錢轉帳給自己
/m <BotID> start <地點編號> <備註> 開始存綠寶石(第一個地點請輸入1)(已開啟多點存綠)
/m <BotID> start <備註>      開始存綠寶石(未開啟多點存綠)
/m <BotID> stop              停止存綠寶石
/m <BotID> switch            強制切換宣傳文字(將會破壞下一次完整循環)
/m <BotID> throw             丟棄垃圾
/m <BotID> version           獲取當前版本號
```
### config.json:
```
注意:"雙引號"及"[]"和","缺一不可
{
  "ip": "jp.mcfallout.net",                 伺服器IP:
  "port": -1,                               port:預設為-1，表示未定義port，如需要帶入port可自行填入
  "username": "",                           Minecraft帳號:請填入任意英數字(如"auth":"offline"，則該欄為使用者名稱)
  "version":"1.20.1",                       版本:請跟隨伺服器版本進行更改
  "auth": "microsoft",                      驗證方式:請保持預設，如果該伺服器有關閉正版驗證，可填 offline
  "language": "zh-tw",                      語言:
  "whitelist": [
    "白名單玩家ID(非bot本身玩家ID，看哪個玩家能夠下指令)"
  ]                             
                                            指令白名單: 誰能夠操控此bot
                                            如需開給多人權限，請輸入["ID1","ID2","ID3"....]
}

```
### settings.json:
```
{
  "store_emerald_interval": 1.5,                                          每次存綠寶石的間隔時間(以秒為單位)

  "store_emerald_check_times": 5,                                         檢查是否有界伏盒，超過指定次數結束卸盒
   
  "enable_store_log":false,                                               是否記錄存綠結果(true:啟用 false:不啟用)
  
  "enable_auto_repair":true,                                              是否自動修復(true:啟用 false:不啟用)(空盒、雜物等狀況)

  "enable_auto_send_store_report":false,                                  是否存綠結束時，自動發送存綠結果(true:啟用 false:不啟用)

  "enable_multiple_place_store": true,                                    是否啟用多點卸盒(開:true 關:false)

  "store_place": [""],                                                    卸盒地點(支援使用home點,公傳點)
                                                                          home點格式:"分流-home點名稱" ex: "64-raid"
                                                                          公傳點格式:"公傳點" ex: "XXX_2"
  
  --------------------------------------------------------------------------------------------------------------------------------

  "enable_afk_after_store": true,                                         是否啟用卸盒後去特定地點掛機(開:true 關:false)

  "afk_place": [""],                                                      掛機地點(支援使用home點,公傳點)
                                                                          home點格式:"分流-home點名稱" ex: "64-wool"
                                                                          公傳點格式:"公傳點" ex: "XXX_2"

  --------------------------------------------------------------------------------------------------------------------------------

  "enable_pay_logs": true,                                                 是否紀錄轉帳金額(開:true 關:false)

  "transfer_interval": 15,                                                 轉帳處理時間(以秒為單位)

  -------------------------------------------------------------------------------------------------------------------------------- 
                                            
  "enable_trade_announcement": false,                                       是否啟用交易頻道宣傳(true:啟用 false:不啟用)

  "trade_announce_cycleTime": 605,                                          宣傳間隔時間(以秒為單位)

  "enable_trade_content_cycle": true,                                       是否啟用宣傳訊息循環放送(true:啟用 false:不啟用)
                                                                            使用前提:["enable_trade_announcement":true] 

  "content_skip_count": 1,                                                  第1則訊息隔幾次放送1次，如需正常循環，請設定為1
                                                                            使用前提:["enable_trade_content_cycle":true]
 
  "trade_content": [["",""],["",""]],                                       訊息內容(記得打上前綴符號 !@$%) 
                                                                            如需新增宣傳訊息，請輸入:
                                                                            [["$/warp XXXXX 專業的花店","$/warp XXXXX 賣盒裝染料"],["$/warp XXXXX 收綠寶","$/warp XXXXX 賣村"]......]
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_reply_msg": false,                                                 是否能夠回覆訊息(開:true 關:false)
                                                                             [設為false即無法接收指令]

  "forward_ID":"請填入要接收轉發訊息的minecraft玩家ID",                        訊息轉發對象的Minecraft ID
                                                                             [如"enable_reply_msg": true，則一定要設定]

  "clear_reply_id_delay_time": 600,                                          清除回覆訊息的ID(以秒為單位)

  "enable_auto_reply": true,                                                 是否啟用自動回覆(開:true 關:false)
                                                                             使用前提:["enable_reply_msg":true]
              
  "auto_reply_week": "1-7",                                                  自動回覆週次

  "auto_reply_time": "00:00-08:00",                                          自動回覆時間(可跨日)(數字須補0)
                                                                             ex 23:00-08:00

  "auto_reply_content": "",                                                  自動回覆的訊息
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_discord_bot": false,                                               是否啟用DC機器人(開:true 關:false)

  "forward_DC_ID": ["請填入要接收轉發訊息的DC使用者ID"],                       訊息轉發對象的discord數字ID(需開啟discord開發者模式獲取)
                                                                             如需開給多人DC BOT指令權限，請輸入["ID1","ID2","ID3"....]
                                                                             轉發訊息的對象為[第一個ID]

  "enable_send_msg_to_channel": false,                                       是否轉發訊息至DC頻道(開:true 關:false) (true:頻道 false:私訊)

  "directly_send_msg_to_dc": false,                                          是否直接轉發訊息至DC(不偵測轉發ID是否在線)(開:true 關:false)
                                                                             使用前提:["enable_reply_msg":true 跟 "enable_disord_bot":true]

  "channel_ID": "enable_send_msg_to_channel:true 就需要填寫",                 頻道ID(需開啟discord開發者模式獲取)
  
  "embed_thumbnail_url":"https://static.wikia.nocookie.net/minecraft_gamepedia/images/a/a9/Emerald_Ore_JE4_BE3.png",
                                                                             存綠結果的縮圖圖源，請填入能夠連到圖片的網址
                                                                             (imgur、網址結尾為圖片等等)
  
  "enable_slash_command":false,                                              是否註冊DC應用程式(/)指令(開:true 關:false)

  "bot_application_ID":"enable_slash_command:true 就需要填寫",                bot的使用者ID(需開啟discord開發者模式獲取)

  "bot_token": "enable_discord_bot:true 就需要填寫"                           DC bot的token
}

```
### DC機器人使用說明:
```
參考連結:[Discord bot設定](https://hackmd.io/NgohCUS9SPK5obC_RASDzg)
-----
1.將"enable_discord_bot"後面的 [false] 修改為 [true]

2.將參考連結內"Discord bot 建置的第5點"取得的token，填入bot_token裡面
  (將 [enable_discord_bot:true 就需要填寫] 字串覆蓋)


3.將參考連結內"取得Discord 使用者ID(需開啟開發者模式)"取得的使用者ID，填入forward_DC_ID裡面
  (將 [請填入要接收轉發訊息的DC使用者ID(enable_discord_bot:true 就需要填寫)] 字串覆蓋)
-----
如需啟用應用程式指令，請將 enable_slash_command 後面的 [false] 修改為 [true]

1.將參考連結內"取得Discord Bot Application ID(需開啟開發者模式)"取得的Application ID，填入bot_application_ID裡面
  (將 [enable_slash_command:true 就需要填寫] 字串覆蓋)
-----
如希望將訊息轉發至文字頻道(預設為私訊)，請將 enable_send_msg_to_channel 後面的 [false] 修改為 [true]

1. 將參考連結內"取得Discord文字頻道ID(需開啟開發者模式)"取得的文字頻道 ID，填入channel_ID裡面
   (將 [enable_send_msg_to_channel:true 就需要填寫] 字串覆蓋)
-----
完成設定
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

此bot為開源bot:https://github.com/Forever-Hate/McHateBot_emerald
歡迎提供意見
```
[回首頁](https://github.com/Forever-Hate/McHateBot_emerald/wiki)