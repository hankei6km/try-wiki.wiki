Github のウィキ機能を試すためのリポジトリのWiki

## 目次

この章に記述してある内容にとくに意味はないです.

1. [🦈 さめ Git](🦈-さめ-Git)
1. [📌-主な特徴](📌-主な特徴)
1. [❔-FAQ](❔-FAQ)

## メモ

- ファイル名に `-` とブランクを使った場合. どちらの文字も、リンクとしては `-` タイトルとしてはブランクとして扱われる. 
- ファイル名(タイトル)に絵文字は使えた.
- ファイル名を変更した場合、ページ上部表記はi `1 revision`  となる(新規ページ扱い?)
- ディレクトリを作成し、その中に `.md` を作成してもウィキ上ではフラットに扱われる. [階層メモ](階層メモ) は `.wiki` リポジトリでは `sub/階層メモ.md` に作成されている.
- フッターは `_Footer.md` ファイルを作成. [ウィキにフッタやサイドバーを作成する - GitHub Docs # フッタまたはサイドバーをローカルで作成](https://docs.github.com/ja/free-pro-team@latest/github/building-a-strong-community/creating-a-footer-or-sidebar-for-your-wiki#%E3%83%95%E3%83%83%E3%82%BF%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B5%E3%82%A4%E3%83%89%E3%83%90%E3%83%BC%E3%82%92%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%A7%E4%BD%9C%E6%88%90)
- ウィキのライセンスはどのように扱われる? ➡ とりあえず 「[What license does the contents of a wiki have? - How to use Git and GitHub - GitHub Support Community](https://github.community/t/what-license-does-the-contents-of-a-wiki-have/2683)」 にあるようにフッターページに表記.
- ブランチを切ってもウィキ上では確認できない?('topic/behavior-branch-in-wiki'を切ってある)
- 本体リポジトリ? の issue をコミットから閉じようとしても出来ない(`close hankei6km/try-wiki#1` でも閉じなかった). この辺は変更されるかも「[How to fork a wiki, and send a PR? - How to use Git and GitHub - GitHub Support Community](https://github.community/t/how-to-fork-a-wiki-and-send-a-pr/2006)」 
- `og:image` 等について. https://github.com/hankei6km/try-wiki/wiki のソースを確認するとヘッダに記載はあるが、https://cards-dev.twitter.com/validator で試すと `ERROR: Fetching the page failed because it's denied by robots.txt.` となる(issues ページなどではエラーとならない). ~~`wiki/robots.txt` が `40x` とならなずにリダイレクトされるからか?(他のディレクトリでは `robots.txt` は `40x` となる).~~ `https://github.com/robots.txt` で `Disallow: /*/wiki*` されている.



## 参考

- [ウィキでプロジェクトを文書化する - GitHub Docs](https://docs.github.com/ja/free-pro-team@latest/github/building-a-strong-community/documenting-your-project-with-wikis)
- [Githubのwikiを使ってみよう！ - Qiita](https://qiita.com/developer-kikikaikai/items/cf7394a6ebaedca63c2b)
- [GitHubのWikiに画像を貼付ける際にちょっと迷ったのでメモ。 - Qiita](https://qiita.com/jollyjoester/items/55a863d6b53f8ffd2d48)
- [What license does the contents of a wiki have? - How to use Git and GitHub - GitHub Support Community](https://github.community/t/what-license-does-the-contents-of-a-wiki-have/2683) 
- [How to fork a wiki, and send a PR? - How to use Git and GitHub - GitHub Support Community](https://github.community/t/how-to-fork-a-wiki-and-send-a-pr/2006)
