## puttyのダウンロード

[PuTTYrv](https://www.ranvis.com/putty)

https://www.ranvis.com/putty

## puttyの移行

### putty 設定のエクスポート

Windowsコマンドプロンプトを起動して下記のコマンドを実行

```
 cd c:\temp
 reg export HKEY_CURRENT_USER\Software\SimonTatham\PuTTY putty.reg
```

### putty 設定のインポート

生成したregファイルをPCに移行しWindowsコマンドプロンプトを起動

regファイルがあるディレクトリまで移動し下記のコマンドを実行

```
 cd c:\temp
 reg import putty.reg
```

## セッションの設定をまとめて変更

上記のregファイルをテキストエディタで変更すると各セッションの設定をまとめて変更可能

### フォントの変更

例．秀丸でフォントをすべて「ＭＳ ゴシック」に変更


```
 &quot;Font&quot;=&quot;Terminal&quot;
     ↓
 &quot;Font&quot;=&quot;ＭＳ ゴシック&quot;
```

置換機能で

```
 ^(&quot;Font&quot;=).*$
     ↓
 \1&quot;ＭＳ ゴシック&quot;
```

### フォントサイズの変更

例．秀丸でフォントをすべて「16ポイント」に変更

ポイント数は以下の末尾2桁、16進数

```
 &quot;FontHeight&quot;=dword:00000011  ← 17ポイント
     ↓
 &quot;FontHeight&quot;=dword:00000010  ← 16ポイント
```

置換機能で

```
 ^(&quot;FontHeight&quot;=).*$
     ↓
 \1dword:00000010
```





[[ソフトウェア]]

