### 操作說明:
```
1.請先使用記事本軟體(notepad++或其他軟體)開啟[config.json]
2.依照上面的指示依序填入對應的資料
3.開啟[McHateBot]
```
### 指令說明:
```
指令列表: 以下[BotID]請輸入作為bot的MinecraftID
         以下指令皆須在指令白名單內才能輸入

/tpa <BotID>                 將您傳送至bot旁邊
/tpahere <BotID>             將bot傳送至您的所在位置
/m <BotID> <money/coin>      查詢bot目前持有金額
/m <BotID> pay ID $          將bot身上的錢轉帳給指定ID
/m <BotID> start             開始存綠寶石
/m <BotID> about             關於作者
/m <BotID> help              獲取指令幫助
/m <BotID> version           獲取當前版本號
/m <BotID> exit              關閉bot
```
### config.json:
```
注意:"雙引號"及"[]"和","缺一不可
{
  "ip": "jp.mcfallout.net",               伺服器IP:
  "port": "25565",                        port:
  "username": "Minecraft帳號",            Minecraft帳號:
  "password": "Minecraft密碼",            Minecraft密碼:
  "auth": "microsoft",                   驗證方式:還沒轉移帳號就填"mojang"
  "whitelist": ["指令白名單ID"]           指令白名單: 如需開給多人權限，請輸入["ID1","ID2","ID3"....]
}
```
### settings.json:
```
```
[回首頁](https://github.com/Forever-Hate/McHateBot/wiki)