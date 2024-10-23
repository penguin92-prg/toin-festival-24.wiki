# 概要
ネットに転がっているとっても便利なジェネレーターたちを紹介しています
## [Favicon Generator](https://realfavicongenerator.net/)
PNG/JPGファイルをアップロードするだけで、自動的に様々なデバイスに対応したファビコンファイルを出力し、その上HTMLファイルに記述するコードも提示してくれる<br>
コード例は
```HTML
<link rel="icon" type="image/png" href="/favicon-48x48.png" sizes="48x48" />
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
<link rel="shortcut icon" href="/favicon.ico" />
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
<meta name="apple-mobile-web-app-title" content="MyWebSite" />
<link rel="manifest" href="/site.webmanifest" />
```
みたいな感じ<br>
これを`head`タグの内側に記述する
> ### ファビコンとは
> PCのブラウザでページを表示したときに、(Chromeだと)タブの左側に表示される小さいアイコンのこと<br>
> 一般的には企業ロゴやサービスのアイコンを当てはめる<br>
> 何も指定しないとブラウザで既定のアイコンになるが、既定のアイコンを使用するとサイトの信頼度が落ちるためあまり好ましくない、と思う
## [Neumorphism.io](https://neumorphism.io/)
ニューモーフィズムと呼ばれるデザインをCSSで記述するときに、パラメータをいじるだけで自動的にCSSコードを出力してくれるジェネレーター<br>
> ### ニューモーフィズム（Neumorphism）とは
> 昔流行った立体的で質感のあるリアルなデザイン「スキューモーフィズム」と、シンプルでミニマムな「フラットデザイン」や「マテリアルデザイン」を組み合わせた新しいスタイルのデザイン手法<br>
> 柔らかく軽い見た目になるため、個人的には好き<br>
> [参考: Wikipedia](https://en.wikipedia.org/wiki/Neumorphism)<br>
> [参考: FASTCODING BLOG](https://fastcoding.jp/blog/all/info/neumorphism/#:~:text=%E3%83%8B%E3%83%A5%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%95%E3%82%A3%E3%82%BA%E3%83%A0%EF%BC%88Neumorphism%EF%BC%89%E3%81%A8,%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%81%AE%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E6%89%8B%E6%B3%95%E3%81%A7%E3%81%99%E3%80%82)
## [Grassmorphism CSS Effect Generator](https://css.glass/)
グラスモーフィズムと呼ばれるデザインをCSSで記述するときに、パラメータをいじるだけで自動的にCSSコードを出力してくれるジェネレーター<br>
背景が透けるようなデザインにしたり、カード型デザインにしたりするときに使うことがある<br>
## [CSS Grid Generator](https://cssgrid-generator.netlify.app/)
CSSで`grid`デザインを指定するときに、グリッドの縦横の行数やセル結合などの操作を直感的に行い、自動でCSSコードに変換してくれるジェネレーター<br>
`grid`デザインは、`flex`デザインに代わって新しいWEBデザイン方法の1つで、要素をグリッドと呼ばれるマス目に分割し、マス目の中に要素をはめ込む形で配置していくデザイン方法<br>
慣れると`grid`が`flex`よりも使いやすいと思うはず、たぶん
## [CSS Minifier](https://www.toptal.com/developers/cssminifier)
CSSコードの無駄な空白や改行をなくし、ファイルサイズを削減してくれるジェネレーター<br>
サイト規模が大きい場合に、サイトの読み込み時間短縮の目的でファイル圧縮をするときに使う<br>
> ⚠️ 一度圧縮してしまうと、修正するときにめちゃくちゃ大変になるから、開発終了したときにやるぐらいがいいと思う、よ