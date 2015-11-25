### iOS and WebKit version table

以下の表は iOS Version, WebKit Version に該当するタグと Changeset の略歴です。

| iOS Version    | iOS beta<br />Release date | WebKit<br />Version | WebKit<br />[Changeset](http://trac.webkit.org/search?q=Versioning) |
|----------------|------------|-----------|-----------------------------------------|
| iOS 9.2 beta 4 | 2015-11-18 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOS 9.2 beta 3 | 2015-11-10 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOS 9.2 beta 1 | 2015-10-30 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOs 9.1        | 2015-10-21 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOS 9.1 beta 5 | 2015-10-12 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOS 9 GM Seed  | 2015-09-09 | [601.1.46](https://trac.webkit.org/browser/branches/safari-601.1.46-branch/Source/WebCore/ChangeLog) | |
| iOS 9 beta 5   | 2015-08-06 | 601.1.46  | [2015-08-01](http://trac.webkit.org/changeset/187716) |
| iOS 9 beta 4   | 2015-07-22 | 601.1.39  | [2015-06-30](http://trac.webkit.org/changeset/186171) |
| iOS 9 beta 3   | 2015-07-09 | 601.1.37  |  |
| iOS 9 beta 2   | 2015-06-23 | 601.1.?   |  |
| iOS 8.4        | 2015-07-01 | [600.1.4](https://trac.webkit.org/export/191341/branches/safari-600.1.4-branch/Source/WebCore/ChangeLog)   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.3        | 2015-04-08 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.2        | 2015-03-10 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.1        | 2014-10-20 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.0        | 2014-09-17 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 GM Seed  | 2014-09-09 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 6   | 2014-08-20 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 5   | 2014-08-05 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 4   | 2014-07-22 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 3   | 2014-07-07 | 538.43.0  | [2014-06-26](http://trac.webkit.org/changeset/170473) |
| iOS 8 beta 2   | 2014-06-18 | 538.39.2  | [2014-06-09](http://trac.webkit.org/changeset/169722) |
| iOS 8 beta 1   | 2014-06-04 | 538.34.9  | [2014-05-19](http://trac.webkit.org/changeset/169083) |
| iOS 7.1.1      | 2014-04-23 | 537.51.2  | [2013-07-18](http://trac.webkit.org/changeset/152851) |
| iOS 7 beta 6   | 2013-08-15 | 537.51.1  | [2013-07-15](http://trac.webkit.org/changeset/152697) |
| iOS 6.1.3      | 2013-03-20 | 536.26.0  | [2012-07-01](http://trac.webkit.org/changeset/121654) |


Mobile Safari は iOS のメジャーバージョンアップ(iOS 6 → iOS 7)のタイミングで機能追加が行われます。
マイナーバージョンアップ(iOS 7.0 → iOS 7.1)では機能は追加されません。

新しい Mobile Safari に実装される機能は、WebKit Changeset を watch することで予想できます。


## iOS 9 beta release schedule

iOS 9 は WWDC2015(2015-06-08) に発表されました。  
iOS 9 に搭載される WebKit は b5 時点の 600.1.46 が搭載されました。  
何らかの理由により b6 はスキップされてしまったものと思われます

```
   6/1  7  14  21  28  7/5  12  19  26 8/2  9  16  23  30  9/6  13
----|-----------------------------------------------------------|-------
                 ^       ^       ^       ^                    ^
                 b2      b3      b4      b5                   GM
         ^                                 ^                      ^
        WWDC                              branch               iOS 9.0 release
```


## iOS 8 beta release schedule

iOS 8 は WWDC2014(2014-06-02) で発表され 2014-09-17 にリリースされました。  
iOS 8 に搭載された WebKit は b4 時点の 600.1.4 です。

```
   6/1  8  15  22  29  7/6  13  20  27 8/3 10  17  24  31  9/7  14
----|-----------------------------------------------------------|-------
    ^       ^           ^       ^       ^       ^           ^
    b1      b2          b3      b4      b5      b6          GM
     ^                                ^                           ^
    WWDC                            branch                     iOS 8.0 release
```



