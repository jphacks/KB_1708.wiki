# Opencvの環境構築

## 想定環境
- opencv3
- python3.6

## インストール
brewでopencv3をインストールして，そのパスをpython環境のsite-packagesに追加する．(systemのpythonで使う人はbrewだけでOK?)

基本的に[ここ](https://qiita.com/Tama_maru/items/26a0509d2e30caa4a975)を参考にインストールしていく．

システムにopencv3をインストール
```
brew tap homebrew/science
brew install opencv3 --with-python3
```

パスを追加
```
[例なので，パスは適宜読み替えてください]
echo /usr/local/Cellar/opencv/3.3.0_3/lib/python3.6/site-packages >> ~/.pyenv/versions/3.6.3/lib/python3.6/site-packages/opencv3.pth
```

以上
