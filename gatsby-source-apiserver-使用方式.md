gatsby-source-apiserver 會建立一個 `electionsJson.json` 的檔案
由於目前為止(2020/4/9) backend 送回來的資料都與 `gatsby-transformer-json` 的格式不同
所以必須調整 elections.json 的內容，才能夠正確的 build pages

在 elections.json 內，將
```
data: {
  all: {
    // etc
```
這一層給刪掉，保留
```
[
  {
    "name": "2018 Townshipmayor Election",
    // etc
```
