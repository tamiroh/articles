---
title: "GNU make を PHP で再実装して PHP 本体をビルドした"
url: "https://qiita.com/tamiroh/items/aeb36b2cc8e929478751"
created_at: "2026-12-02T23:59:01+09:00"
updated_at: "2026-12-03T00:01:22+09:00"
tags: ["PHP", "GNUmake", "Makefile"]
---

GNU make を PHP で再実装してみました。

Linux や macOS ではお馴染みの、あの `make` コマンドのことです。

https://github.com/tamiroh/phmake

```bash:インストール方法 (macOS)
brew install tamiroh/tap/phmake
```

CI で PHP 本体がビルドできることを確かめています。

PHP 以外にも……というか PHP 以外が大変だったのですが、**Linux・Git・GNU Make・FFmpeg・Lua・llama.cpp** がビルドできることを CI で確かめています。

さらに、GNU make 4.4.1 本体のテストスイートを Linux 上で走らせ、実行対象の 1,452 件すべてパスしています。

## なぜ？

GNU make が好きで、PHP が好きだからです。

## GNU make は本当に面白い

GNU make をまったく触ったことがないエンジニアは稀でしょう。

誰しも、たとえば

```makefile
up:
	docker compose up -d

down:
	docker compose down

test:
	php artisan test

migrate:
	php artisan migrate
```

みたいな、ちょっとしたタスクランナー的な使い方でしかないとしても、書いたことがあったり、誰かが書いたものを使ったりしたことがあると思います。

が、GNU make をビルドシステムとして、その奥深い機能まで触ってみた人となると急に少数派になるのではないでしょうか？

### ビルドシステムとしての GNU make

```makefile
app: main.o foo.o bar.o
	cc -o app main.o foo.o bar.o

main.o: main.c
	cc -c main.c

foo.o: foo.c
	cc -c foo.c

bar.o: bar.c
	cc -c bar.c
```

ここに書かれているのは、たとえばこういうことです。

- `app` ファイルを作るには `main.o` / `foo.o` / `bar.o` が必要で、その上で `cc -o app main.o foo.o bar.o` を実行する必要があります
- `main.o` を作るには `main.c` が必要で、その上で `cc -c main.c` を実行する必要があります

成果物とその依存を宣言し、作るためのレシピを書く。これが Makefile の本来的で基本的な考え方ということになります。

そして GNU make は、すでにある成果物より依存の方が新しければ、成果物はすでに古くなっているとみなして再度レシピを実行し、成果物の方が新しければ何もしない、という最適化をしてくれます。

### GNU make の機能をもっと使ってみよう

Makefile の基本的な思想は上記ですが、GNU make はビルドシステムを組むにあたって非常に多彩な機能を提供しています。たとえば、さっきの例をもう少し改良するとこうです。

```makefile
OBJS := main.o foo.o bar.o

app: $(OBJS)
	cc -o $@ $^

%.o: %.c
	cc -c $< -o $@
```

急に短くなりましたね。要はこういうことが起きました。

- `OBJS` 変数に依存を格納し、ターゲットから参照するようにした
- `%.o: %.c` というパターンルールを使い、複数のルールを一つにまとめた
- `$@`（ターゲット名）、`$^`（すべての依存ファイル）、`$<`（最初の依存ファイル）といった自動変数を利用し、ターゲットごとに異なるファイル名を書かずに済むようにした

### GNU make の機能をもっともっと使ってみよう

まだいけます。

```makefile
SRCS := $(wildcard *.c)
OBJS := $(SRCS:.c=.o)

app: $(OBJS)
	cc -o $@ $^

%.o: %.c
	cc -c $< -o $@
```

今度はソースファイルの一覧を自動取得するようにしました！

新出要素はここらへんです。

- `wildcard` 関数で、拡張子 `.c` のファイルを列挙
- `$(SRCS:.c=.o)` で、`SRCS` 変数に格納された `%.c` ファイルの拡張子を `.o` へ一括変更

### GNU make の機能をもっともっともっと使ってみよう

挙動を変えずに、もっと GNU make で遊べます。

今度は Makefile を読み込むときに見つかった `.c` ごとに、`foo.o: foo.c` や `bar.o: bar.c` といった個別のルールを生成しちゃいましょう。

```makefile
SRCS := $(wildcard *.c)
OBJS := $(SRCS:.c=.o)

app: $(OBJS)
	cc -o $@ $^

define compile_template
$(1).o: $(1).c
	cc -c $$< -o $$@
endef

$(foreach src,$(basename $(SRCS)),$(eval $(call compile_template,$(src))))
```

ウーン。

ここまで来ると実用上ではやり過ぎで、厳に慎む必要がありますが、とはいえ最初の Makefile に比べると隔世の感があります。

### とにかく GNU make は面白い

GNU make に熟練した方々であれば上記の内容はなんてことないでしょうが、Makefile の第一印象が「ただのタスクランナー」だった筆者にとって、その先を知った時の感動は今でも忘れられません。

もちろん、現代ではこういったビルドシステムは各種ツールチェーンが担当するので、GNU make をここまで使いこなすことは稀です。しかし、多くの UNIX 系 PC に標準的に入ってる `make` コマンドひとつに、これほどの表現力が秘められており、多くの人はそれを知らないというのはとても面白いと思います。

## PHP で GNU make をどうやって再実装したか

……前置きが長くなりました！

まず開発を始めるにあたって、以下のアーキテクチャを確定させました。

- `src/Console` **インフラストラクチャーレイヤー**
    - Console と名付けてますが、ここではコマンドライン引数の処理から、ファイル更新時刻の取得、レシピを実行するための子プロセスの起動まで、OS とやりとりする部分を一通りまとめています
- `src/Engine` **ドメインレイヤー**
    - GNU make の仕様を表現するレイヤーです
    - このレイヤーでは IO などの技術的詳細へ直接触れることを禁じ、必ずインターフェースを介すようにしています
- `src/Parser` **パーサーレイヤー**
    - Makefile の内容を AST に写像するレイヤーです

さきほどの

```makefile
%.o: %.c
	cc -c $< -o $@
```

で言うと、

- `src/Parser`: この行とその下のレシピをひとまとまりのルールとして読み取る
- `src/Engine`: `foo.o` を作るには `foo.c` が必要だと判断し、`$<` と `$@` を展開する
- `src/Console`: ↑で確定した `cc -c foo.c -o foo.o` を実際にプロセスとして起動する

という役割分担です。

ここまで決めたらあとは、以下のツールチェインでハーネスを固めて、GPT 6 Astra に、GNU make 本体のテストと、Linux カーネル含めた諸々のリポジトリのビルドが一通りパスするまで自走させました。

## 品質管理のためのツールチェイン

原則的には Mago を中心とし、PHPStan と PHP CS Fixer も動かしています。基本的には最も厳しいチェックになるように設定をチューニングしています。

（実のところ、モダンで厳格な PHP コードベースを試したいというのが今回の目的の半分を占めていました）

チェックしてる内容は主に以下の通りです。

### アーキテクチャルールは守られているか？

先に述べたアーキテクチャのレイヤー間の依存関係は、Mago の `guard` でチェックしています。たとえば、`src/Engine` から `src/Console` のクラスを参照すると、ここで弾かれます。

組み込み関数にも同じ仕組みを使っています。たとえば、ビルド対象が古いかどうかを判定するのは `src/Engine` の仕事ですが、そこで直接 `filemtime()` を呼ぶとエラーになります。更新時刻をどう取得するかは `src/Console` に隠蔽したいからです。

### 型に矛盾は無いか？

`mago analyze` と `phpstan analyse` の両方を動かしています。

PHPStan は `level: max` で、[phpstan-strict-rules](https://github.com/phpstan/phpstan-strict-rules) も有効化し、さらに厳しいルールも一通りオンにしています。

引数や戻り値の型に加えて、配列のキーが本当に存在するか、メソッドが投げる例外と PHPDoc の `@throws` が合っているか、といったところまでが守備範囲です。

:::note info
**PHPStan も動かしている理由**

Mago には型推論がまだ弱い箇所があるからです。

たとえば、Makefile の `else ifeq` などを読む箇所では、`else` に続く部分をこんな正規表現で分解しています。

```php
preg_match('/^(ifdef|ifndef|ifeq|ifneq)[ \t]+(.*)$/s', $argument, $matches)
```

マッチすれば `$matches[1]` に入るのは `ifdef`、`ifndef`、`ifeq`、`ifneq` のどれかです。PHPStan は素晴らしいことに正規表現からこの 4 択まで推論してくれますが、今回使った Mago では `string` まででした。

そこで、条件式を評価するメソッドに渡す直前で型を補っています。

```php
/** @var array{non-falsy-string, 'ifdef'|'ifndef'|'ifeq'|'ifneq', string} $matches */
$frame['active'] =
    $eligible && $this->evaluate($matches[1], trim($matches[2]), $expander, $lineNumber);
```

ちなみに、この `@var` にうっかり `'while'` を混ぜると PHPStan が怒ってくれます。この正規表現からそんな値が来ないと、PHPStan は理解しているからです。
:::

### コードの書き方は揃っているか？

`mago lint` が担当する領域です。たとえば名前空間内で組み込み関数を使うときは、`use function` などで呼び出し先を明示するようにしています。

ルールは開発しながら調整しています。Mago は `else` や `isset()` をデフォルトで指摘してきますが、私はこれらを普通に書きたいので、そのあたりのルールは無効にしています。

### フォーマットは揃っているか？

`make format` を叩くと、PHP CS Fixer、`mago fmt` の順に整形が走ります。コード本体のレイアウトは主に Mago に任せていて、PHPDoc の細かい整形には PHP CS Fixer を使っています。

:::note info
**PHP CS Fixer も動かしている理由**

Mago には PHPDoc のフォーマット機能がほぼ無いからです。

たとえば `@param` を引数と同じ順に並べたり、`@param` と `@return` の間に空行を入れたり、といったところです。個人的には、PHPDoc も立派なコードの一部なので、しっかりとフォーマットを統一させたいと思っています。

ちなみに、PHPDoc の整形は Mago 側でも以前から要望があり、Mago 2.0 のトラッキング Issue にも「Format/Lint PHPDocs」という項目が立っています。ここもいずれ Mago に任せられると嬉しいですね！

- [PHPDoc 整形の Issue #467](https://github.com/carthage-software/mago/issues/467)
- [Mago 2.0 のトラッキング Issue #1931](https://github.com/carthage-software/mago/issues/1931)
:::


## せっかくならリント・フォーマット機能も付けたい

さて、ここまでは PHP を書く上で使用したリンターやフォーマッターについて述べました。

しかしこういうの、Makefile にも欲しいですよね。

GNU make を一通り実装し終わったとき、ふとそう思いました。すでに手元には Makefile のパーサーもあります。せっかくなので、主にそれを活用したリンターとフォーマッターも付けました。

今のところ `phmake --lint` では、こんな書き方を見つけてくれます。

- `.PHONY` の宣言漏れ
- レシピ内での `make` の直呼び

フォーマッターは、Prettier のように、いったん AST を作ってからテキストに戻す方式です。たとえば `OBJS:=$(SRCS:.c=.o)` は `OBJS := $(SRCS:.c=.o)` に整えます。

まだこの通り素朴ですが、ここらへんも拡充のしがいがありそうですね（将来の展望）。

## まとめ

今回はざっくり、PHP & GNU make を題材にした以下のような作業ログでした。

- **GNU make が好きで PHP も好き**
- **なので、PHP で GNU make を再実装してみた**
- **その中で、複雑な PHP アプリをモダンで厳格に統御する方法を色々試したりもした**
- **Makefile 向けのリンターとフォーマッターを作りたい気分にもなって作ってみた**

ちなみに CI では、今回再実装した `make` で PHP 本体をビルドしたあと、できあがった PHP に `6 * 7` を計算させてます。ちゃんと `42` になります。
