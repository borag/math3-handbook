---
title: "Zayıf topoloji"
source: content/N7-functional-analysis/07-weak-topologies/02-wtop-weak.md
source_hash: "9e4629c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $X$ normlu uzayının norm topolojisi her $f \in X^*$ fonksiyonelini sürekli yapar. Daha küçük birçok topoloji de aynısını yapar ve bunların en küçüğü zayıf topolojidir. Bu topolojide bir dizi, her fonksiyonel onun boyunca yakınsadığında yakınsar.

::: definition def:wtop-weak (Zayıf topoloji)
$X$ bir normlu uzay olsun. Bütün $f \in X^*$ fonksiyonellerinin ailesinin $X$ üzerindeki başlangıç topolojisine (@def:tmap-initial), $X$ üzerindeki **zayıf topoloji** (weak topology) denir. Bu, her $f \in X^*$'ın sürekli olduğu, $X$ üzerindeki en küçük topolojidir. Bir küme zayıf topolojide açık, kapalı ya da kompakt ise ona sırasıyla **zayıf açık** (weakly open), **zayıf kapalı** (weakly closed) ya da **zayıf kompakt** (weakly compact) denir. Bir $(x_n)$ dizisi zayıf topolojide $x \in X$'e yakınsıyorsa ona $x$'e **zayıf yakınsak** (weakly convergent) denir ve $x_n \rightharpoonup x$ yazılır.
:::

::: lean def:wtop-weak
:::

$f \in X^*$ ve $V$, $\mathbb{R}$ içinde açık olmak üzere $f^{-1}(V)$ kümeleri bir alt taban oluşturur, dolayısıyla bu kümelerin sonlu kesişimleri bir taban oluşturur. Demek ki bir $x_0$ noktasının zayıf bir komşuluğu, $f_1, \dots, f_n \in X^*$ ve $\varepsilon > 0$ olmak üzere şu biçimde bir küme içerir:
$$ U(x_0; f_1, \dots, f_n; \varepsilon) = \{ x \in X : |f_i(x) - f_i(x_0)| < \varepsilon \text{ şu değerler için: } i = 1, \dots, n \} $$ {#eq:wtop-basic}
Böyle her küme zayıf açıktır ve bunlar $x_0$'ın zayıf komşuluklarının bir tabanını oluşturur. Buradan bir dizinin ya da daha genel olarak bir ağın (@def:fil-net), ancak ve ancak her $f \in X^*$ için $f(x_\alpha) \to f(x)$ ise $x$'e zayıf yakınsadığı çıkar. Özel olarak $x_n \rightharpoonup x$, her $f \in X^*$ için $f(x_n) \to f(x)$ demektir.

Her $f \in X^*$ norma göre süreklidir, dolayısıyla her zayıf açık küme normda açıktır. Demek ki zayıf topoloji norm topolojisinden daha kabadır ve normda yakınsama zayıf yakınsamayı verir. Zayıf topoloji Hausdorff'tur. $x \ne y$ ise @cor:hahn-separates-points, $f(x) \ne f(y)$ olan bir $f \in X^*$ verir. $\varepsilon = \frac12 |f(x) - f(y)|$ ile $U(x; f; \varepsilon)$ ve $U(y; f; \varepsilon)$ kümeleri ayrıktır. Demek ki zayıf limit tektir.

$\ell^2$ içinde birim vektörler, @prop:wtop-orthonormal gereğince $e_n \rightharpoonup 0$ koşulunu sağlar ve normda yakınsamaz. @ex:wtop-sin örneğinde $L^2[0, 2\pi]$ içinde $\sin(n x) \rightharpoonup 0$ olur. @eq:wtop-sums-c0 içindeki $s_n$ toplamları için $f(s_n)$ her $f$ için yakınsaktır, ama bunların $c_0$ içinde zayıf limiti yoktur.

::: proposition prop:wtop-bounded (Zayıf yakınsak diziler sınırlıdır)
$X$ bir normlu uzay olsun ve $X$ içinde $x_n \rightharpoonup x$ olsun.

1. $(x_n)$ dizisi sınırlıdır.
2. $f_n, f \in X^*$ ve $\lVert f_n - f \rVert \to 0$ ise $f_n(x_n) \to f(x)$ olur.
:::

::: proof
Her yakınsak $f(x_n)$ sayı dizisi sınırlı olduğundan $\{ x_n \}$ kümesi zayıf sınırlıdır. Demek ki @prop:omap-weakly-bounded gereğince sınırlıdır. $M = \sup_n \lVert x_n \rVert$ olsun. O zaman şu geçerlidir:
$$ |f_n(x_n) - f(x)| \le |f_n(x_n) - f(x_n)| + |f(x_n) - f(x)| \le M \lVert f_n - f \rVert + |f(x_n) - f(x)| , $$
ve iki terim de $0$'a yakınsar.
:::

::: lean prop:wtop-bounded
:::

2\. madde $(f_n)$'nin normda yakınsamasını gerektirir. $\ell^2$ içinde $e_n \rightharpoonup 0$'dır ve $f_n(x) = \langle e_n, x \rangle$ fonksiyonelleri @prop:wtop-orthonormal gereğince her noktada $0$'a yakınsar. Ama her $n$ için $f_n(e_n) = 1$'dir.

## Sonlu ve sonsuz boyut

::: proposition prop:wtop-finite-dim (Sonlu boyut)
$X$ sonlu boyutlu bir normlu uzay ise $X$'in zayıf topolojisi onun norm topolojisidir.
:::

::: proof
$u_1, \dots, u_m$, $X$'in bir tabanı ve $f_i$, $x = \sum_i f_i(x) u_i$ olan koordinat fonksiyonelleri olsun. Bunlar doğrusaldır, dolayısıyla @cor:nsp-finite-dim gereğince sınırlıdır ve $f_i \in X^*$ olur. $C = \sum_i \lVert u_i \rVert$ olsun. O zaman $\lVert x - x_0 \rVert \le C \max_i |f_i(x) - f_i(x_0)|$ olur. Demek ki $x_0$ çevresindeki $\varepsilon$ yarıçaplı norm yuvarı, @eq:wtop-basic içindeki $U(x_0; f_1, \dots, f_m; \varepsilon/C)$ kümesini içerir. Buradan, normda açık olan her kümenin zayıf açık olduğu çıkar. Karşıtı her normlu uzayda geçerlidir.
:::

::: lean prop:wtop-finite-dim
:::

Sonsuz boyutta iki topoloji farklıdır ve zayıf komşuluklar büyüktür. $U = U(0; f_1, \dots, f_n; \varepsilon)$ olsun. $X$'ten $\mathbb{R}^n$'ye $Q x = (f_1(x), \dots, f_n(x))$ dönüşümü doğrusaldır. $\dim X > n$ ise $N$ çekirdeği $\{0\}$ değildir ve $N \subseteq U$ olur. Demek ki $U$, $0$'dan geçen bir doğru içerir ve sınırlı değildir. @fig:wtop-neighbourhood içindeki resim, $\mathbb{R}^3$ üzerindeki iki fonksiyonel için $U$'yu çizer.

::: figure fig:wtop-neighbourhood {fig=n7-wtop-neighbourhood width=0.55}
İki bağımsız $f_1$ ve $f_2$ fonksiyoneli için $\mathbb{R}^3$ içinde $|f_1(x)| < \varepsilon$, $|f_2(x)| < \varepsilon$ kümesi. Bu, $f_1 = f_2 = 0$ doğrusu çevresinde sonsuz bir prizmadır. Sonsuz boyutlu bir uzayda $0$'ın her temel zayıf komşuluğu böyle bir doğru içerir.
:::

::: proposition prop:wtop-sphere-dense (Küre yuvarda zayıf yoğundur)
$X$ sonsuz boyutlu bir normlu uzay ve $S = \{ x \in X : \lVert x \rVert = 1 \}$ olsun. $S$'nin zayıf kapanışı $\overline{B}_X$'tir. Özel olarak $B_X$ açık birim yuvarı zayıf açık değildir.
:::

::: lean prop:wtop-sphere-dense
:::

@exr:wtop-sphere-l2, temel komşuluklardaki doğrularla ispatı ister. Alıştırma ayrıca $\ell^2$ içinde, $S$'de olup yuvarın noktalarına zayıf yakınsayan diziler bulur.

Demek ki sonsuz boyutlu bir uzayın zayıf topolojisi norm topolojisinden kesin olarak daha kabadır. Diziler için fark kaybolabilir. Schur, $\ell^1$ içinde zayıf yakınsak bir dizinin normda yakınsadığını ispatladı [@albiackalton2016, Bölüm 2]. Demek ki $\ell^1$ içinde iki topoloji, farklı topolojiler olsalar da, aynı yakınsak dizilere sahiptir. Diziler zayıf topolojiyi betimlemez ve bu bölümün ispatları ağları kullanır.

::: check chk:wtop-weak
1. $X$ içinde $x_n \rightharpoonup x$ ve $y_n \rightharpoonup y$ ve $t \in \mathbb{R}$ olsun. $x_n + t y_n \rightharpoonup x + t y$ olduğunu gösterin.
2. $X = \ell^2$, $f_1(x) = x_1$ ve $f_2(x) = x_2$ olsun. $U(0; f_1, f_2; \varepsilon)$'nin, normu $100$ olan sıfırdan farklı bir vektörünü verin.
3. $\ell^2$ içinde $\sqrt{n} \, e_n$ zayıf yakınsar mı?
:::
