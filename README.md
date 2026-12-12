# LIVE STAND SYSTEM

展示台用の動画ループ再生システムです。Raspberry Pi Zero W と 440×1920 の縦長ディスプレイで、電源を入れると `video.mp4` を繰り返し再生します。

[TOLDOTECHNIK/Raspberry-Pi-Video-Looper](https://github.com/TOLDOTECHNIK/Raspberry-Pi-Video-Looper) をもとに作っています。

## 特長

- Buildroot 2021.11 で作る軽量 Linux（Linux 5.10）
- 起動画面（進捗バー付き）から、そのまま全画面ループ再生（omxplayer）
- PC に USB でつなぐと USB メモリとして見え、動画を差し替えられる
- ネットワーク機能なし

## 起動時の動作

起動するたびに USB の接続先を調べ、次のどちらかのモードで動きます。PC の検出は最大1秒待ちます。

| 接続先 | モード | 動作 |
| --- | --- | --- |
| PC | USB ストレージモード | 動画領域（`LSS_VIDEO`）を PC から USB メモリとして読み書きできる。再生はしない |
| USB 電源 | 再生モード | 動画領域を読み取り専用でマウントし、`video.mp4` をループ再生する |

### 進捗バー

| バー | タイミング |
| --- | --- |
| 10% | 起動画面の表示開始 |
| 80% | 動画領域のマウント完了 |
| 100% | `video.mp4` を確認し、再生の準備が整った |

100% になった直後に再生を始めます。最初のフレームが出るまでは 100% の起動画面がそのまま残り、黒い画面は挟みません。

### 画面に出るメッセージ

| メッセージ | 意味 |
| --- | --- |
| `USB STORAGE MODE` | PC に接続中（正常） |
| `STARTING VIDEO` | 再生を開始中（正常） |
| `VIDEO NOT FOUND` | 動画領域に `video.mp4` がない |
| `VIDEO FAILED` | 再生に失敗した（動画の形式が合わないなど） |
| `VIDEO MOUNT FAILED` / `ERROR VIDEO PARTITION` | 動画領域を読めない |

## 動画の入れ替え

1. Pi Zero の USB データ用ポートと PC を USB ケーブルでつなぐ
2. PC に `LSS_VIDEO` ドライブが出たら、`video.mp4` を新しい動画に置き換える
3. ドライブを安全に取り外し、PC からケーブルを抜く
4. 通常の USB 電源につなぐと、新しい動画が再生される

動画のファイル名は `video.mp4` 固定です。形式と解像度は、最初に入れた動画に合わせてください。同じ説明が動画領域の `Readme.txt` にも入っています。

## SD カードの構成

| # | ラベル | 形式 | サイズ | 中身 |
| --- | --- | --- | --- | --- |
| 1 | （なし） | FAT | 64MB | ファームウェア、カーネル、`config.txt` |
| 2 | （なし） | ext4 | 160MB | Linux 本体 |
| 3 | `LSS_VIDEO` | FAT32 | 3GB | `video.mp4`、`Readme.txt` |

イメージ全体は約 3.5GB です。4GB 以上の SD カードに書き込めます。

## イメージのビルド

### GitHub Actions（推奨）

1. GitHub の Actions タブで「Build LSS Pi Zero image (experimental)」を開き、Run workflow を押す
2. 完了したら、成果物 `lss-pi-zero-image` の `sdcard.img.xz` をダウンロードする（保存期間は7日）
3. Raspberry Pi Imager などで SD カードに書き込む（圧縮されたままで書き込めます）

### 手元でビルドする場合

Ubuntu 22.04 で、`.github/workflows/build-lss.yml` の「Install dependencies」と同じパッケージを入れてから実行します。

```bash
git clone https://github.com/y-nakao0202/Raspberry-Pi-Video-Looper
git clone --depth 1 --branch 2021.11 https://github.com/buildroot/buildroot.git
cp -a Raspberry-Pi-Video-Looper/board/tt_rpi buildroot/board/
cp Raspberry-Pi-Video-Looper/configs/rpi0w_tt_defconfig buildroot/configs/
chmod 755 buildroot/board/tt_rpi/rootfs-overlay/etc/init.d/S*
make -C buildroot rpi0w_tt_defconfig
make -C buildroot
```

完成したイメージは `buildroot/output/images/sdcard.img` です。起動スクリプトは git 上で実行権限なしになっているため、`chmod` の行を省くと起動時に動きません。

## カスタマイズ

- **起動ロゴ:** `board/tt_rpi/psplash-logo.png`（透過 PNG）を差し替えてビルドします。背景やバーの色は `board/tt_rpi/patches/psplash/` のパッチで決めています。
- **画面の解像度:** `board/tt_rpi/post-image.sh` の `hdmi_timings` と、`S91omxplayer` の `--win 0,0,440,1920` を合わせて変更します。

## シリアルコンソール

UART（ttyAMA0、115200bps）にログインできます。USB シリアル変換器は 3.3V のものを使ってください。配線は [`_assets/USB-serial-wiring.png`](_assets/USB-serial-wiring.png) を参照してください。

root のパスワードは `root` です。

## 主なファイル

| ファイル | 役割 |
| --- | --- |
| `configs/rpi0w_tt_defconfig` | Buildroot の設定（Pi Zero W 用） |
| `board/tt_rpi/post-image.sh` | `config.txt` と `cmdline.txt` を作り、SD イメージを組み立てる |
| `board/tt_rpi/genimage0.cfg` | SD カードのパーティション構成 |
| `board/tt_rpi/Readme.txt` | 動画領域に入る利用者向けの説明 |
| `board/tt_rpi/rootfs-overlay/etc/init.d/S02psplash` | 起動画面の表示 |
| `board/tt_rpi/rootfs-overlay/etc/init.d/S90usb-storage` | USB ストレージモードと再生モードの判定 |
| `board/tt_rpi/rootfs-overlay/etc/init.d/S91omxplayer` | 動画のループ再生 |
| `.github/workflows/build-lss.yml` | イメージをビルドする GitHub Actions |

`configs/rpi4_tt_defconfig` と `board/tt_rpi/genimage4.cfg` は元リポジトリの Raspberry Pi 4 用設定です。LSS では使っていません。
