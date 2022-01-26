# class `Dispy(MCommand)`

## 概要 - About
Discord API上で動作する，Discordボット用のコマンドクラス．
ユーザーからのコマンド入力を受け取り，コマンド内容に応じた動作を振る舞う．

## 属性 - attribute
```py
msg:discord.Message = None
Datas:List[DData] = []
```
* `msg:discord.Message`ユーザから送信されたメッセージ情報．
* `Datas:List[DData]`ボットが所属しているサーバー情報．

## メゾット(ユーザが実行可能)
```py
def SetMsg(self,newmsg:discord.Message):
def Search(self,SId:int) -> DData:
def AddNewData(self,newSName:str,newSId:int,newSChannelId:int) -> bool:
def SetNewData(self,TargetSId:int,newSChId:int) -> bool:
def LoadDataListFromJSON(self,path:str) -> bool:
def Save(self,path:str) -> bool:
def InitializeCollect(self,client:discord.Client) -> bool:
```
* `SetMsg(self,newmsg:discord.Message)`はメッセージ情報を登録します．
* `Search(self,SId:int)`はサーバIDからデータを検索します．合致したサーバ情報を返します．
* `AddNewData(self,newSName:str,newSId:int,newSChannelId:int)`は新たにサーバ情報を新規追加します．
* `SetNewData(self,TargetSId:int,newSChId:int)`は指定したサーバIDの出力チャンネルを指定したチャンネルIDに設定します．
* `LoadDataListFromJSON(self,path:str)`はJSONファイルからサーバ情報を取得し，データリストに格納します．
* `Save(self,path:str)`はデータをJSON形式で保存します．
* `InitializeCollect(self,client:discord.Client)`は初期化用にボットが所属しているサーバを取得し，規定のチャンネルに出力させます．規定では先頭にある「テキストチャンネル」に設定されます．


## イベント(ユーザによる実行は不可．定義のみが可能)
```py
none
```

## 使用方法 - How To Use
### ダイジェスト - Overview
```py
import discord
from Dispy import MDispy
CommandDevice:MDispy = MDispy()
```
### 解説
* `Dispy.py`をプロジェクトに追加します．
* このクラスを利用するには`discord`をインポートする必要があります．
* `main`ファイルに以下のコードように記述し本コンソールクラスモジュールをインポートします．
```py
from Dispy import MDispy
```
* インスタンス化を行います．
```py
CommandDevice:MDispy = MDispy()
```
* -必要に応じて，discordのイベントに組み込みます．
```py
@client.event
async def on_message(message):
  CommandDevice.Execute(message.content)
```