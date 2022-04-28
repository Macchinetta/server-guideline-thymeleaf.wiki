# Thymeleaf 3.0.12.RELEASEの変更点について

## はじめに

Macchinetta Server Frameworkの1.8.0.RELEASEから1.8.1.RELEASEへの更新で、Macchinetta Server Frameworkが参照するSpring Boot Dependenciesのバージョンを[2.4.1](https://docs.spring.io/spring-boot/docs/2.4.1/reference/htmlsingle/#using-boot-dependency-management)から[2.6.0](https://docs.spring.io/spring-boot/docs/2.6.0/reference/htmlsingle/#using-boot-dependency-management)へ変更しました。これに伴い、org.thymeleaf.thymeleafのバージョンが3.0.11.RELEASEから3.0.12.RELEASEに変更されています。

本ページでは上記のバージョンアップに伴い、Macchinetta Server FrameworkのThymeleaf版ユーザに影響があると考えられるThymeleafの変更点について、情報提供を行います。

## Thymeleaf 3.0.12 の主な修正内容

[Thymeleaf 3.0.12 — Release Notes](https://www.thymeleaf.org/releasenotes.html#thymeleaf-3.0.12)に記載の通り、Thymeleaf側では以下の修正が取り込まれています。

### セキュリティ改善
1. static呼び出しやオブジェクト生成など、攻撃に利用される可能性のある式の実行が禁止された
2. コントローラが返すビュー名にパスまたはクエリパラメーターが含まれている場合、フラグメント式をEL式として実行しないようにした
3. リンク式の中に"javascript："が挿入できないようにした

### 既知の問題の修正

1. NumberFormatが実行に使われるJDKのバージョンによって正しい結果を返さない不具合を修正した
2. JDK11以降でのJavaDocの生成に関する不具合を修正した
3. ThymeleafViewResolverでのメモリリークを修正した

### 機能変更

1. Mvc.MethodArgumentBuilderWrapperインターフェースにencodeメソッドが追加された 
(Spring5.0.6で追加されたMvcUriComponentsBuilder.MethodArgumentBuilder.encodeメソッドの追加に対応するもの)
2. Spring WebFlow に対応した

---

## 既存実装への影響
[セキュリティ改善](https://github.com/Macchinetta/server-guideline-thymeleaf/wiki/Thymeleaf-3.0.12.RELEASE%E3%81%AE%E5%A4%89%E6%9B%B4%E7%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E6%94%B9%E5%96%84) の1および2で記述した変更点について、Macchinetta Server Frameworkのガイドラインで示している実装例の範囲には影響がありませんが、利用者側で独自に実装する範囲で影響のある実装を行うケースが考えられるため、以下に考えられる影響と、対処方法を記載します。本件に関して影響のあったユーザは下記を参考に対処することが可能です。

### static呼び出しおよびオブジェクト生成の禁止

テンプレート内のrestricted expression evaluation modeが適用される箇所において、static呼び出し`T(...)`およびオブジェクト生成`new ...`の記法が禁止されるように変更されました。これに伴い、`th:href`属性やリンク式などでJavaで定義した定数やenumを参照している場合エラーが発生するようになります。主に以下のような箇所が該当します。
- `__ ... __`
- `th:utext`
- `th:on*`
- `@{...}`
- `th:src`
- `th:href`

詳しくは[Thymeleaf#816](https://github.com/thymeleaf/thymeleaf/issues/816#issuecomment-826401631)を参照してください。

例として、以下の様に`th:href`属性で`T(...)`を使用している場合などが該当します。
```
<a th:href="@{${T(com.example.poc.app.SampleController).LINK}}">link</a>
```

#### 対処方法
上記のような実装を行っている場合、以下のような修正が考えらます。
1. 事前にController側でModelに格納する
2. `th:with`を使ってローカル変数に格納する


### Controllerからフラグメント式を返す場合のチェック追加

Controllerからフラグメント式を返す場合、式に外部パラメータが渡ると任意コードの実行が出来るようになっていました。そのため、Controllerの戻り値がフラグメント式を含む(`::`を含む)場合で、Controllerの戻り値にリクエストパラメータの値が含まれる場合にエラーとなるようにチェック処理が追加されました。
詳しくは[Thymeleaf#241](https://github.com/thymeleaf/thymeleaf-spring/issues/241)を参照してください。

例として、以下のような記述が概要します。
```
return "layout/sample :: ${T(java.lang.System).exit(0)}";
```

この修正に伴い、Controllerからフラグメント式を返す場合にリクエストパラメータの値の末尾に`%`が付与されていると必ずエラーとなります。
詳しくは[Thymeleaf#241_issuecomment-801693976](https://github.com/thymeleaf/thymeleaf-spring/issues/241#issuecomment-801693976)を参照してください。

#### 対処方法
ユーザが入力するパラメータをそのままフラグメント式に使用することを避けるようにしてください。