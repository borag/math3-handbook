---
title: Yaklaşım sabiti
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/02-dcfr-constant.md
source_hash: "d7f05c8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hurwitz teoremine göre her irrasyonel $\xi$ için $\lvert\xi - p/q\rvert < \frac{1}{\sqrt5\,q^2}$ koşulunu sağlayan sonsuz çoklukta kesir vardır (@prop:cfr-hurwitz). Birçok sayı için daha büyük bir sabit mümkündür. En iyi sabit bir limittir ve onu kısmi bölümler verir.

$\lVert x\rVert$ ifadesinin, $x$'in en yakın tam sayıya uzaklığı olduğunu hatırlayın. $q \geq 1$ için en iyi pay $\lvert\xi - p/q\rvert = \lVert q\xi\rVert/q$ verir, bu yüzden $q\lVert q\xi\rVert$, hatanın $1/q^2$ birimiyle ölçülen büyüklüğüdür.

::: definition def:dcfr-constant (Yaklaşım sabiti)
Bir $\xi$ gerçek sayısının yaklaşım sabiti $k(\xi) = \liminf_{q \to \infty} q\lVert q\xi\rVert$ sayısıdır.
:::

$\xi$ rasyonel ise $k(\xi) = 0$ olur, çünkü paydanın her $q$ katı için $\lVert q\xi\rVert = 0$ olur. İrrasyonel $\xi$ ve her $c > k(\xi)$ için $\lVert q\xi\rVert < c/q$ koşulunu sağlayan sonsuz çoklukta $q$ vardır. $c < k(\xi)$ için ise bunlardan sonlu sayıda vardır. Demek ki $1/k(\xi)$, $\sqrt5$ yerine yazılabilecek en iyi sabittir. @fig:dcfr-constant iki örnek gösteriyor.

::: figure fig:dcfr-constant {fig=t8-dcfr-constant width=0.95}
$\xi = \frac{1+\sqrt5}{2}$ (solda) ve $\xi = \sqrt2$ (sağda) için $q\lVert q\xi\rVert$ sayıları. Koyu noktalar yakınsayanların paydalarına aittir. Bu noktalar $1/\sqrt5 = 0.447\ldots$ ve $1/\sqrt8 = 0.353\ldots$ kesikli doğrularına yaklaşır.
:::

Şekilde en küçük değerler yakınsayanlara aittir. Önce bunu ispatlayalım.

::: proposition prop:dcfr-constant (Kısmi bölümlerden sabit) {lean="none: Mathlib has no approximation constant"}
$\xi$ irrasyonel olsun; yakınsayanları $p_n/q_n$, tam bölümleri $x_n$ olsun. O zaman
$$ \frac{1}{k(\xi)} = \limsup_{n\to\infty}\Bigl(x_{n+1} + \frac{q_{n-1}}{q_n}\Bigr) = \limsup_{n\to\infty}\bigl([a_{n+1}; a_{n+2}, \dots] + [0; a_n, a_{n-1}, \dots, a_1]\bigr), $$
burada $1/0$, $\infty$ demektir.
:::

::: proof
Alt limit bütün $q$ sayıları üzerinden alınır. Önce $q_n$ paydalarının yeterli olduğunu gösterelim. $n \geq 1$ ve $q_n \leq q < q_{n+1}$ olsun, $p$ de $q\xi$ sayısına en yakın tam sayı olsun.

$p/q \neq p_n/q_n$ ise @thm:cfr-best-approximation gereğince $\lvert q\xi - p\rvert > \lvert q_n\xi - p_n\rvert$ olur. $p/q = p_n/q_n$ ise $j \geq 1$ olmak üzere $q = jq_n$ ve $p = jp_n$ olur, bu yüzden $\lvert q\xi - p\rvert \geq \lvert q_n\xi - p_n\rvert$ olur. Her iki durumda da $q\lVert q\xi\rVert \geq q_n\lvert q_n\xi - p_n\rvert \geq q_n\lVert q_n\xi\rVert$ olur. Demek ki bütün $q$ sayıları üzerinden alınan alt limit, $q_n$ sayıları üzerinden alınan alt limittir. @thm:cfr-error gereğince $n \geq 1$ için $\lvert q_n\xi - p_n\rvert < 1/q_{n+1} \leq 1/2$ olur. Demek ki $p_n$, $q_n\xi$ sayısına en yakın tam sayıdır ve aynı teoremdeki kesin hata şunu verir:
$$ q_n\lVert q_n\xi\rVert = \frac{q_n}{x_{n+1}q_n + q_{n-1}} = \frac{1}{x_{n+1} + q_{n-1}/q_n} . $$ {#eq:dcfr-local}
Bu sayıların alt limiti, $1$ bölü paydaların üst limitidir. Son olarak $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1]$ olur (@exr:cfr-reverse).
:::

$n + 1$ yerinden başlayarak birinci toplanan kısmi bölümler listesini ileriye doğru, ikincisi ise geriye doğru okur.

::: corollary cor:dcfr-bounded (Sınırlı kısmi bölümler) {lean="none: Mathlib has no approximation constant"}
$\xi$ irrasyonel ve $A = \limsup a_n$ olsun. O zaman $A \leq 1/k(\xi) \leq A + 2$ olur. Demek ki $k(\xi) > 0$ olması, ancak ve ancak $\xi$'nin kısmi bölümleri sınırlı ise doğrudur.
:::

::: proof
$a_{n+1} < x_{n+1} < a_{n+1} + 1$ ve $0 \leq q_{n-1}/q_n \leq 1$ olur. @prop:dcfr-constant içindeki üst limitleri alın.
:::

::: corollary cor:dcfr-same-constant (Denk sayılar) {lean="none: Mathlib has no approximation constant"}
Denk irrasyonel sayıların yaklaşım sabitleri aynıdır.
:::

::: proof
@thm:dcfr-serret gereğince $\xi$'nin $a_i$ kısmi bölümleri ile $\eta$'nın $b_i$ kısmi bölümleri, sabit $m, k \geq 1$ sayılarıyla, bütün $i \geq 0$ için $a_{m+i} = b_{k+i}$ eşitliğini sağlar. @prop:dcfr-constant içindeki toplamları $m + i$ ve $k + i$ yerlerinde karşılaştırın. Birinci toplananlar eşittir. İkinci toplananlar, ilk $i$ elemanı ortak olan iki $[0; c_1, c_2, \dots]$ sayısıdır. $p_j/q_j$, ortak $[0; c_1, \dots, c_i]$ kısmının yakınsayanları olsun. Bu iki sayının her biri, en az bir $t \in [1, \infty]$ için $\frac{p_it + p_{i-1}}{q_it + q_{i-1}}$ sayısıdır (@thm:cfr-recurrence). Demek ki her ikisi de $\frac{p_i + p_{i-1}}{q_i + q_{i-1}}$ ile $\frac{p_i}{q_i}$ arasındadır ve @prop:cfr-determinant gereğince aralarındaki fark en çok $\frac1{q_i(q_i + q_{i-1})}$ olur. Bu, $i \to \infty$ iken $0$'a yakınsar, çünkü $q_i$ en az $F_{i+1}$ Fibonacci sayısı kadardır. Demek ki üst limitler aynıdır.
:::

## Karesel sayılar

Bir karesel irrasyonelin açılımı periyodiktir (@thm:cfr-lagrange-periodic). O zaman üst limit, periyottaki her yer için bir tane olmak üzere sonlu sayıda limit üzerinden alınır.

::: proposition prop:dcfr-period (Periyodik bir açılımın sabiti) {lean="none: Mathlib has no periodic continued fractions"}
$\xi$'nin kısmi bölümleri bir yerden sonra $c_1, \dots, c_l$ periyoduna sahip olsun. $1 \leq i \leq l$ için $M_i$, satırları $(c, 1)$ ve $(1, 0)$ olan matrislerin $c = c_i, c_{i+1}, \dots, c_l, c_1, \dots, c_{i-1}$ için çarpımı olsun. Bütün $M_i$ matrislerinin izi aynı $t$ sayısıdır. $s_i$, $M_i$'nin sol alt elemanı olsun ve $D = t^2 - 4(-1)^l$ diyelim. O zaman $1/k(\xi) = \sqrt D/\min(s_1, \dots, s_l)$ olur.
:::

::: proof
@cor:dcfr-same-constant gereğince $\xi$'nin açılımının saf periyodik olduğunu varsayabiliriz. $z_i = [\overline{c_i; c_{i+1}, \dots, c_{i-1}}]$ olsun, $z_i'$ de onun eşleniği olsun. @prop:dcfr-constant içinde $n + 1$, periyodun $c_i$'de olduğu yerleri dolaşsın. O zaman $x_{n+1} = z_i$ olur ve $[0; a_n, \dots, a_1]$, açılımı $0$ ve ardından gelen ters çevrilmiş periyot olan sayıya yakınsar. Galois teoremine göre (@prop:cfr-galois) bu sayı $-z_i'$ sayısıdır. Demek ki $1/k(\xi)$, $z_i - z_i'$ sayılarının en büyüğüdür.

$M_i$'nin satırları $(p, p')$ ve $(s, s')$ olsun. O zaman @eq:dcfr-matrix gereğince $z_i = \frac{pz_i + p'}{sz_i + s'}$ olur, bu yüzden $z_i$ ve $z_i'$, $sX^2 + (s' - p)X - p' = 0$ denkleminin kökleridir. Diskriminant $(s'-p)^2 + 4p's = (p + s')^2 - 4(ps' - p's) = D$ olur, bu yüzden $z_i - z_i' = \sqrt D/s$ olur. $M_i$ matrisleri birbirinin eşleniğidir, çünkü $c_i$'nin $C$ matrisiyle $M_{i+1} = C^{-1}M_iC$ olur. Demek ki izleri aynıdır ve en büyük fark en küçük $s$'ye aittir.
:::

::: example ex:dcfr-constants (Dört sabit)
$1$ periyodu için matriste $t = 1$ ve $s = 1$ olur, bu yüzden $D = 5$ ve $1/k = \sqrt5$ olur. Bu, $\varphi$ altın oranıdır. $2$ periyodu için $t = 2$, $s = 1$ ve $1/k = \sqrt8$ buluruz. Demek ki $k(\sqrt2) = 1/\sqrt8$ olur ve $\frac{3+\sqrt2}{7}$ sayısının sabiti de aynıdır.

$2, 1$ periyodu için iki çarpımın satırları $(3, 2), (1, 1)$ ve $(3, 1), (2, 1)$ olur. Demek ki $t = 4$, $D = 12$, en küçük $s$ sayısı $1$ ve $1/k = \sqrt{12}$ olur. $2, 2, 1, 1$ periyodu için $t = 15$ ve $D = 221$ olur, sol alt elemanlar da $5, 5, 7, 7$ olur. Demek ki $1/k = \sqrt{221}/5 = 2.9732\ldots$ olur.
:::

::: check chk:dcfr-constant
1. $\xi = [0; 5, 1, 1, 1, \dots]$ için $k(\xi)$ sayısını hesaplayın.
2. $\xi$'nin kısmi bölümleri, $a_{10} = 100$ dışında, $1$'dir. $k(\xi)$ kaçtır?
3. $e = [2; 1, 2, 1, 1, 4, 1, 1, 6, \dots]$ sayısı için neden $k(\xi) = 0$ olur?
:::
