# 日本語を使えるようにする

https://qiita.com/thorikawa/items/03b65b75fa9461b53efd

- Asset StoreからTextMesh Proを検索してインポート
- [フォントな](http://www.fontna.com/)などからフォントを選んでダウンロード
  - 日本語対応で、ttfかotfのもの
  - 公開するときはライセンスを確認すること
  - itouhiroはてなブログ. http://itouhiro.hatenablog.com/entry/20130602/font など
- 使いたいフォントのttfファイルを、UnityのProjectフォルダーにドラッグ＆ドロップ
- Font Render Modeは、最初は[Hinted Smooth]にして、設定を試しながら調整して、設定が確定したら、[Distance Field 16]にして綺麗なものにする
  - Distance Field 16は、SDFシェーダー用のテクスチャーを作成するモード。32にするとより細かい表現ができる (https://qiita.com/hinagawa/items/b606c6a2fd56d559a375) 
  - 数分間かかるので、時間のある時に。とりあえず試す分にはHinted Smoothで良い
- Font Sizeが48なら、Atlas Resolutionは2048x4096で良さそう。今回試したフォントだと2635文字のうち、2497が生成された。一覧を見て特に問題がなければこれで進める
- 保存したら、TextMesh ProのFontとして利用できるようになる

