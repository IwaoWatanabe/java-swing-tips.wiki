## Welcome to the java-swing-tips wiki!

こちらのリポジトリは寺井さんの [Java Swing Tips](https://ateraimemo.com/Swing.html) で公開されている内容のコードを、15年以上前に clone させてもらって自分の手元で再現確認しているものです。オリジナルのコードは、最近リファクタリングが始まり、もう古いJVMではコンパイルできないようになりつつありますが、こちらは古いVMでも動作する形を残しています。

また [オリジナル](https://github.com/aterai/java-swing-tips/tree/main/examples)は、テーマごとにフォルダが分かれていて、フォルダ数が1000を超えるとGitHubのWebサイトでは参照できなくなっています。(名前順で1000を超えるフォルダは WEBブラウザで一覧表示されず、気軽に参照できない）個人的にはそれは困ると考えていて、フォルダレイアウトを目下調整中です。Tipsで紹介されているテクニックを利用できる JVMバージョンごとに分割して、それでトップレベルのフォルダを減らす方向で調整しつつあります。

### フォルダ数が多くて表示されない例
<img width="355" height="110" alt="image" src="https://github.com/user-attachments/assets/e4576f94-c5bc-4656-ba7a-48b8dbb270a6" />

2026年２月現在、 master ブランチはまだその調整が完了していませんが、[gradle-build](https://github.com/IwaoWatanabe/java-swing-tips/tree/gradle-build)ブランチは、一覧化が可能となっています。

[JRE5](https://github.com/IwaoWatanabe/java-swing-tips/tree/master/tips5)、
[JRE6](https://github.com/IwaoWatanabe/java-swing-tips/tree/master/tips6)、
[JRE7](https://github.com/IwaoWatanabe/java-swing-tips/tree/master/tips7) それぞれで利用できるもののように分割しています。
また オリジナルコードは フォルダ名で機能を部活して、起動クラスを MainPanel.java に統一していますが、こちらは 起動クラスを機能名に置き換えていて src/example 以下で一覧化できるレイアウトになっています。最終的には一つのJARで、それぞれの機能が確認できる状態になることを目指してリファクタリングしています。


