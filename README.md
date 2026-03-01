# rust_helloworld

Rust で書かれた Linux カーネルモジュール (.ko) のサンプルです。

## 前提条件

Linux カーネルが **Rust サポート付き** でビルドされている必要があります。
カーネルの `.config` で以下が有効になっていることを確認してください。

```
CONFIG_RUST=y
```

### CONFIG_RUST が有効か確認する方法

```bash
# 方法1: 現在のカーネルの設定を確認
zcat /proc/config.gz 2>/dev/null | grep CONFIG_RUST

# 方法2: /boot の config ファイルを確認
grep CONFIG_RUST /boot/config-$(uname -r)

# 方法3: カーネルソースの .config を確認
grep CONFIG_RUST /lib/modules/$(uname -r)/build/.config
```

いずれかで `CONFIG_RUST=y` と表示されれば有効です。

## ビルド

```bash
make
```

## 使い方

```bash
# モジュールをロード
sudo insmod rust_helloworld.ko

# ログを確認
dmesg | tail

# モジュールをアンロード
sudo rmmod rust_helloworld
```
