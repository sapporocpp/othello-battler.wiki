# Cloud9 の tips

## プロジェクトを作る際のポイント

- 1. clone元にこのリポジトリーを設定
- 2. C++プロジェクトで作成

## cmake-3.x の導入方法

```zsh
sudo add-apt-repository ppa:george-edison55/cmake-3.x
sudo apt update
sudo apt install cmake
cmake --version
```

## g++-5.1 の導入方法

```zsh
add-apt-repository ppa:ubuntu-toolchain-r/test
apt install g++-5
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 99
g++ --version
```

## Ninja の導入方法

```zsh
sudo apt install ninja-build
ninja --version
```

## サンプルの g++-5.1 と ninja と cmake でのビルドと動作テスト方法

### ビルド場所とビルド設定の作成

```zsh
mkdir build
cd build
cmake .. -G Ninja
```

### ビルド

```zsh
ninja
```

### 動作テスト

```zsh
bin/othello-runner bin/othello_sample bin/othello_sample
```

サンプルAI同士での対戦が行われ、結果が表示されます。
