# 2.スキン作成
## make_BACalendarのダウンロード
1. ダウンロード先  
https://github.com/hatotank/make_BACalendar
1. 遷移後「Code」から「Download ZIP」にてファイル群をダウンロード  
![Skin_Creation_01](https://github.com/hatotank/make_BACalendar/assets/34410544/6825f96c-c7d6-4314-a78b-44814c217081)
1. ダウンロード後、「make_BACalendar-main.zip」ファイルを解凍  
例として「C:\Users\hatotank\Downloads\make_BACalendar-main」にて以下説明  
**※個人のパス読み替えてください。**  
![Skin_Creation_02](https://github.com/hatotank/make_BACalendar/assets/34410544/5b0b6a56-500a-4b74-901e-969f391ee851)

## PowerShellの起動
1. スタートボタンから「powershell」と入力し「Windows PowerShell」を起動  
![Skin_Creation_03](https://github.com/hatotank/make_BACalendar/assets/34410544/88c8f8b5-13e4-4656-a539-4906711264e8)

## PowerShellコマンドの実行
以下のコマンドを入力  
1. カレントフォルダを変更(**<u>ユーザー名の箇所は書き換えてください</u>**)  
「**cd C:\Users\\ユーザー名\Downloads\make_BACalendar-main\tool**」  
![Skin_Creation_04](https://github.com/hatotank/make_BACalendar/assets/34410544/74344da3-187f-40f0-9cf5-b4f075c20356)
1. PowerShell 実行ポリシーを設定(一時的に何もブロックしないようにします)  
「**Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass**」  
![Skin_Creation_05](https://github.com/hatotank/make_BACalendar/assets/34410544/ea4991a3-3ff1-4031-aa96-1208e204fdeb)  
※Windowsの標準設定だとスクリプトが実行できないようになっているため
1. 実行ポリシー変更時に確認が出るので「Y」を入力しエンターキー押下  
「**Y**」  
![Skin_Creation_06](https://github.com/hatotank/make_BACalendar/assets/34410544/1623dd07-95fc-427c-8b8b-bdf99ed250fa)  
↓(エンターキー押下後)
![Skin_Creation_07](https://github.com/hatotank/make_BACalendar/assets/34410544/a0ba4e2c-a8d5-4ecf-b426-8ad47b612727)
1. メインスクリプトの実行、「.\Main.ps1」を入力し、エンターキー押下
「**.\Main.ps1**」  
※仮にエラーが出た場合は再度「.\Main.ps1」の処理を行う  
![Skin_Creation_08](https://github.com/hatotank/make_BACalendar/assets/34410544/39fe0c3f-020f-4289-a225-824b33c142d5)  
↓(エンターキー押下後の開始直後)  
![Skin_Creation_09](https://github.com/hatotank/make_BACalendar/assets/34410544/a2e64eef-18f4-415d-ba70-36a25f821dd2)
1. 処理が終了したら「exit」にてPowerShellを終了  
「exit」  
![Skin_Creation_10](https://github.com/hatotank/make_BACalendar/assets/34410544/9bac4c6c-1304-41fe-a4ad-7b99490834f3)

**[3.スキン設定へ](https://github.com/hatotank/make_BACalendar/wiki/Skin_Settings)**

---

以下環境にて確認
- Windows 11 22H2 (OS Build 22621.2428)
  - PowerShell 5.1.22621.2428
- Windows 10 22H2 (OS Build 19045.3448)
  - PowerShell 5.1.19041.3031
