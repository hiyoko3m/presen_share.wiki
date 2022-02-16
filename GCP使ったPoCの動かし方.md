## Chrome拡張のインストール

### コードを用意

1. `git clone https://github.com/hiyoko3m/presen_share.git`
2. `git checkout poc_on_gcp`

### Google Chrome拡張を読み込む

* Chromeの「パッケージ化されていない拡張機能を読み込む」から、コードのあるディレクトリを選択して読み込む

## バックエンドのURLの設定

* Chrome拡張のアイコンを右クリック→オプションを選択し、出てくる画面にバックエンドのURLを入力してupdateボタンを押す
* バックエンドのURLは、サーバを手元で動かしている（gcp/page_sync_backendで`make run`）場合はデフォルトの`http://localhost:8000`のままでよい
* GCP上のサーバを使う場合は、別途伝えるURLを使う

## ホストの人

![DRY_原則](https://user-images.githubusercontent.com/54930418/154259259-03b8368b-316d-48d6-85d4-3c852734d49d.png)


![DRY_原則](https://user-images.githubusercontent.com/54930418/154259110-2a3440fb-90b1-4b7e-9a7c-7bc47ac9a0b6.png)

* Google Slideを開いたタブで、Chrome拡張のアイコンを左クリック→部屋作成
* 表示される部屋IDをクライアントの人に伝える
* 接続開始ボタンを押す
* プレゼン投影モード（全画面モード）にする

## クライアントの人

クライアントの方にも上記のバックエンドURLの設定が必要（同じPCなら不要）。忘れやすいので注意。

* どのタブを開いてもいいので、Chrome拡張のアイコンを左クリック
* ホストから伝えられた部屋IDを、クライアントブロックの部屋ID入力欄に入力
* 前へボタン、次へボタンでホストのプレゼンがページ送りされる