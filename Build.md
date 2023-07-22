# テンプレートから作成
## テンプレートをダウンロード
* StateTemplateをクローンなりUse this templateなりする
  * https://github.com/takexaz/StateTemplate

## テンプレートを編集
* 例としてZoomの設定を行う

### CMakeLists.txt
* StateTemplateをプロジェクト名に変更
  * Line 3 `project (ZoomState VERSION 0.1.0 LANGUAGES CXX)`

### _StateTemplate.h
* StateTemplateをプロジェクト名に変更
  * _StateTemplate.h -> _ZoomState.h
* 構造体ST_TEMPLATEを編集
  * `EVAL_EXP`は`int`,`float`共通の型
  * `char text[256] = "";`は""に囲まれた文字列を格納する
```cpp
struct ST_ZOOM {
    EVAL_EXP x, y;
    EVAL_EXP scale;
};
```

### dllmain.c
* STX構造体を編集する
```cpp
STX zoom= {
    "zoom",
    stxRegister,
    stxProcess,
    stxFree,
};
```