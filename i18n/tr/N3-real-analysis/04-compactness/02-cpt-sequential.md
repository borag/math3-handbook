---
title: Dizisel kompaktlık
source: content/N3-real-analysis/04-compactness/02-cpt-sequential.md
source_hash: "0629fcd4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1 içinde $[a, b]$ kullanan ispatlar örtü kullanmaz. $[a, b]$ içindeki bir diziyi alırlar ve yakınsak bir alt dizi seçerler. Bu kısım, bu adımı bir tanıma dönüştürür.

$X$ içindeki bir $(x_n)$ dizisinin alt dizisi, N1'deki gibi (@def:subsequence), $n_1 < n_2 < n_3 < \cdots$ olacak biçimde bir $(x_{n_k})$ dizisidir. $x_n \to x$ ise her alt dizi de $x$'e yakınsar.

::: definition def:cpt-sequentially-compact (Dizisel kompakt küme)
Bir $X$ metrik uzayının bir $K$ alt kümesi için, $K$'nin noktalarından oluşan her dizinin $K$'nin bir noktasına yakınsayan bir alt dizisi varsa $K$'ye **dizisel kompakt** (sequentially compact) denir.
:::

::: lean def:cpt-sequentially-compact
:::

Limit $K$ içinde olmalıdır. $(0, 1]$ aralığı dizisel kompakt değildir: $1/n$ dizisi $\mathbb{R}$ içinde $0$'a yakınsar, bu yüzden her alt dizisi de $0$'a yakınsar ve $0$, $(0, 1]$ içinde değildir. Kompaktlıkta olduğu gibi, tanım yalnızca $K$'nin noktaları arasındaki uzaklıkları kullanır. Bu yüzden $K$, ancak ve ancak $K$ metrik uzayı dizisel kompakt ise $X$ içinde dizisel kompakttır.

## $\mathbb{R}^m$ içindeki kapalı sınırlı kümeler

::: proposition prop:cpt-rm-sequential ($\mathbb{R}^m$ içinde Bolzano ve Weierstrass)
$\mathbb{R}^m$ içindeki her kapalı sınırlı $K$ alt kümesi, $d_1$, $d_2$ ve $d_\infty$ metriklerinden herhangi biriyle dizisel kompakttır.
:::

::: proof
Üç metriğin yakınsak dizileri ve sınırlı kümeleri aynıdır, bu yüzden $d_\infty$ kullanırız. $(x_n)$, $K$ içinde bir dizi olsun ve koordinatları $x_n = (x_{n,1}, \dots, x_{n,m})$ olsun. $K$ sınırlı olduğundan, her $n$ ve $j$ için $|x_{n,j}| \le R$ olacak biçimde bir $R$ vardır.

@thm:bolzano-weierstrass gereğince, ilk koordinatların $(x_{n,1})$ dizisinin yakınsak bir alt dizisi vardır. Bu alt diziye geçin. Onun ikinci koordinatları yine sınırlıdır, bu yüzden onların da yakınsak bir alt dizisi vardır ve bu alt diziye geçeriz. Yakınsak bir dizinin alt dizisi yine yakınsar, bu yüzden ilk koordinatlar yakınsamaya devam eder. $m$ adımdan sonra, her koordinatı yakınsayan bir $(x_{n_k})$ alt dizisi elde ederiz. Koordinatlar sırasıyla $y_j$'ye yakınsasın. O zaman $y = (y_1, \dots, y_m)$ için $d_\infty(x_{n_k}, y) \to 0$ olur, çünkü $0$'a yakınsayan $m$ niceliğin maksimumu $0$'a yakınsar. $K$ kapalı olduğundan, @thm:mtop-closed-sequential gereğince $y \in K$ olur.
:::

::: lean prop:cpt-rm-sequential
:::

$m = 1$ ve $K = [a, b]$ için bu, N1'deki teoremin, limitlerin $a \le x_n \le b$ eşitsizliklerini koruduğu olgusuyla birlikte ifadesidir. Karşıtı her metrik uzayda geçerlidir, bunu sonraki önerme gösterir.

::: proposition prop:cpt-sequential-closed-bounded (Dizisel kompakt kümeler kapalı ve sınırlıdır)
Bir $X$ metrik uzayının her dizisel kompakt $K$ kümesi kapalı ve sınırlıdır.
:::

::: proof
$x_n \in K$ olsun ve $X$ içinde $x_n \to x$ olsun. Bir alt dizi $K$'nin bir noktasına yakınsar ve aynı zamanda $x$'e de yakınsar, bu yüzden limitler tek olduğundan $x \in K$ olur. @thm:mtop-closed-sequential gereğince $K$ kapalıdır.

$K$'nin sınırlı olmadığını varsayın ve bir $a \in X$ sabitleyin. Her $n$ için $d(x_n, a) > n$ olacak biçimde $x_n \in K$ seçin. Bir alt dizi $y$'ye yakınsasaydı, $d(x_{n_k}, a) \le d(x_{n_k}, y) + d(y, a)$ sınırlı kalırdı. Ama $d(x_{n_k}, a) > n_k \ge k$ olur. Bu yüzden hiçbir alt dizi yakınsamaz, bu bir çelişkidir.
:::

::: lean prop:cpt-sequential-closed-bounded
:::

## İki araç

Bu bölümdeki ispatlar, alt dizilerle ilgili iki olguyu tekrar tekrar kullanır. Birincisi, alt dizilerin limitlerini yuvarlar aracılığıyla tanımlar.

::: lemma lem:cpt-cluster (Alt dizilerin limitleri)
$(x_n)$, $X$ içinde bir dizi olsun ve $x \in X$ olsun. $(x_n)$'nin bir alt dizisi, ancak ve ancak her $B(x, r)$ yuvarı sonsuz sayıda $n$ indisi için $x_n$'yi içeriyorsa $x$'e yakınsar.
:::

::: proof
$x_{n_k} \to x$ ise her $B(x, r)$ yuvarı yeterince büyük her $k$ için $x_{n_k}$'yi içerir ve bunlar sonsuz sayıda indistir. Tersine, $x_{n_1} \in B(x, 1)$ olacak biçimde $n_1$ seçin. $n_k$ verildiğinde, $B(x, 1/(k + 1))$ yuvarı sonsuz sayıda $n$ için $x_n$ içerir, dolayısıyla bir $n_{k+1} > n_k$ için de içerir. O zaman $d(x_{n_k}, x) < 1/k$ olur, yani $x_{n_k} \to x$.
:::

::: lean lem:cpt-cluster
:::

İkinci araç, dizisel kompaktlığı tamlıkla bağlar.

::: proposition prop:cpt-sequential-complete (Dizisel kompakt uzaylar tamdır)
Her dizisel kompakt metrik uzay tamdır. Özellikle, bir metrik uzayın her dizisel kompakt kümesi alt uzay metriğiyle tamdır.
:::

::: proof
$(x_n)$, dizisel kompakt $K$ uzayında bir Cauchy dizisi olsun. Bir alt dizi bir $x \in K$ noktasına yakınsar. @prop:cmpl-cauchy-bounded önermesinin 3. maddesi gereğince, bütün dizi $x$'e yakınsar.
:::

::: lean prop:cpt-sequential-complete
:::

## Yakınsak alt dizisi olmayan sınırlı diziler

$\ell^1$, $\ell^2$ ve $\ell^\infty$ içinde $e^{(n)}$, $n$'inci yerinde $1$, başka yerlerde $0$ olan dizi olsun. $m \ne n$ için uzaklıklar $d_1(e^{(m)}, e^{(n)}) = 2$, $d_2(e^{(m)}, e^{(n)}) = \sqrt 2$ ve $d_\infty(e^{(m)}, e^{(n)}) = 1$ olur. Üç uzayın her birinde dizi sınırlıdır, çünkü $0$ merkezli kapalı birim yuvarın içindedir.

$(e^{(n)})$ dizisinin hiçbir alt dizisi yakınsamaz. Yakınsak bir alt dizi, @prop:cmpl-cauchy-bounded gereğince bir Cauchy dizisi olurdu ve terimleri birbirine $\tfrac12$'den daha yakın olurdu, oysa öyle değildir. Bu yüzden $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzaylarının kapalı birim yuvarları kapalıdır, sınırlıdır ve dizisel kompakt değildir. @prop:cpt-rm-sequential önermesinin ispatı burada işlemez, çünkü her koordinat için bir kez alt diziye geçer. Sonsuz sayıda koordinat varsa süreç hiç bitmez. @sec:cpt-products, koordinatlar daha sıkı sınırlandığında köşegen yönteminin süreci yine de bitirebildiğini gösterir.

Düzgün uzaklıkla $C[0, 1]$ içinde benzer bir dizi vardır. $f_n$, $[2^{-n-1}, 2^{-n}]$ aralığının dışında $0$ olan, orta noktasına kadar doğrusal olarak $1$'e yükselen ve sonra yine $0$'a inen çadır fonksiyonu olsun. Aralıklar çakışmaz, bu yüzden $m \ne n$ için $d_\infty(f_m, f_n) = 1$ olur ve $(f_n)$'nin hiçbir alt dizisi yakınsamaz. Dolayısıyla $C[0, 1]$ uzayının kapalı birim yuvarı da dizisel kompakt değildir.

::: check chk:cpt-sequential
1. $\mathbb{Z}$'nin dizisel kompakt olmadığını gösterin. $\mathbb{Z}$ içindeki hangi dizilerin yakınsak bir alt dizisi vardır?
2. Düzlemde $x_n = (\cos n, \sin n)$ olsun. $(x_n)$'nin neden yakınsak bir alt dizisi vardır ve limiti neden birim çember üzerindedir?
3. $\ell^2$ içinde, terimlerinin ikişer ikişer uzaklıkları en az $\delta > 0$ olan bir dizinin yakınsak alt dizisi olmadığını gösterin.
:::
