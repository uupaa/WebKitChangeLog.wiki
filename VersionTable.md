### iOS and WebKit version table

以下の表は iOS Version, WebKit Version に該当するタグと Changeset の略歴です。

| iOS Version    | iOS beta<br />Release date | WebKit<br />Version | WebKit<br />[Changeset](http://trac.webkit.org/search?q=Versioning) |
|----------------|------------|-----------|-----------------------------------------|
| iOS 9.0 beta 5 | 2015-08-xx | 601.1.xx  |                                                       |
| iOS 9.0 beta 4 | 2015-07-22 | 601.1.39  | [2015-06-30](http://trac.webkit.org/changeset/186171) |
| iOS 9.0 beta 3 | 2015-07-09 | 601.1.37  |  |
| iOS 8.4        | 2015-07-01 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.4 beta 4 | 2015-06-09 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.4 beta 3 | 2015-05-12 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.4 beta 2 | 2015-04-27 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.4 beta 1 | 2015-04-15 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.3        | 2015-04-08 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.3 beta 2 | 2015-02-24 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.2        | 2015-03-10 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.2 beta 5 | 2015-02-03 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.1        | 2014-10-20 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8.0        | 2014-09-17 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 GM Seed  | 2014-09-09 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 6   | 2014-08-20 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 5   | 2014-08-05 | 600.1.4   | [2014-08-01](http://trac.webkit.org/changeset/171922) |
| iOS 8 beta 3   | 2014-07-07 | 538.43.0  | [2014-06-26](http://trac.webkit.org/changeset/170473) |
| iOS 8 beta 2   | 2014-06-18 | 538.39.2  | [2014-06-09](http://trac.webkit.org/changeset/169722) |
| iOS 8 beta 1   | 2014-06-04 | 538.34.9  | [2014-05-19](http://trac.webkit.org/changeset/169083) |
| iOS 7.1.1      | 2014-04-23 | 537.51.2  | [2013-07-18](http://trac.webkit.org/changeset/152851) |
| iOS 7 beta 6   | 2013-08-15 | 537.51.1  | [2013-07-15](http://trac.webkit.org/changeset/152697) |
| iOS 6.1.3      | 2013-03-20 | 536.26.0  | [2012-07-01](http://trac.webkit.org/changeset/121654) |


Mobile Safari は iOS のメジャーバージョンアップ(iOS 6 → iOS 7)のタイミングで機能追加が行われ、
マイナーバージョンアップ(iOS 7.0 → iOS 7.1)のタイミングでは、機能追加はほぼ行われません。

iOS デバイスに搭載される Mobile Safari (WebKit)のバージョンは、デバイスが発売される2ヶ月前の物(≒ WWDCの2ヶ月後)になります。

このような状況にあるため、新しく発売される iPhone にどのような機能が実装されるかは、WebKit Changeset を watch することである程度の予測を立てる事ができます。



## iOS 8 に向けたブランチ作成時期
iOS 8 は、WWDC2014(2014-06-02) で発表され、一般向けには 2014-09-17 にリリースされました。iOS 8 搭載デバイス(iPhone 6, 6 plus) は 2015-09-19 にリリースされています。

iOS 8 に搭載された WebKit の version は 2014-08-01 時点の 600.1.4 になっています。  

```
2014-06-02                           2014-09-17
 WWDC2014                           iOS 8 release
----|-------------------------------------|-------
                      ^
             iOS 8 WebKit branch
             2014-08-01(600.1.4)
```

## iOS 9 に向けたブランチ作成時期
iOS 9 は、WWDC2015(2015-06-08) に発表され、一般向けには 2015-09 にリリースされると予想されています。

iOS 9 に搭載された WebKit の version は 2015-08-xx 時点の物になると予想されています。  

```
2015-06-08                           2015-09
 WWDC2015                           iOS 9 release
----|-------------------------------------|-------
                      ^
             iOS 9 WebKit branch
             2015-08-xx(60x.x.x)
```
