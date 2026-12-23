---
title: "Siklotomik yan kümeler ve x^n - 1'in çarpanları"
source: content/D5-coding-theory/05-finite-fields-coding/03-ffc-cyclotomic.md
source_hash: "e0cc1cf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'da, döndürme altında kapalı bir kod $x^n - 1$'in $\mathbb{F}_q$ üzerindeki bir bölenine aittir. Bu yüzden indirgenemez çarpanlara ve onların köklerine ihtiyacımız var.

Bu kısımda $n \ge 1$ ve $\gcd(n, q) = 1$'dir. Aksi hâlde kökler birbirinden farklı değildir: $q$, $p$'nin bir kuvveti ve $n = p n'$ ise $x^n - 1 = (x^{n'} - 1)^p$'dir. @exr:ffc-repeated-roots bu durumu ele alır.

## Yan kümeler

::: definition def:ffc-cyclotomic-coset (Siklotomik yan küme)
$\gcd(n, q) = 1$ olsun. $q$'nun $n$ modülünde $s$'yi içeren **siklotomik yan küme**si (cyclotomic coset) şu kümedir:
$$ K_s = \{ s, qs, q^2 s, \dots \} \subseteq \mathbb{Z}/n\mathbb{Z} . $$
:::

::: lean def:ffc-cyclotomic-coset
:::

Birçok kitap $C_s$ yazar, ama bu ciltte $C$ bir koddur. $q$ ile çarpma $\mathbb{Z}/n\mathbb{Z}$'nin bir permütasyonudur ve yan kümeler onun devirleridir. Demek ki $\mathbb{Z}/n\mathbb{Z}$'nin bir bölüntüsünü oluştururlar. Bunlar bir alt grubun yan kümeleri değildir.

::: algorithm alg:ffc-cosets (Siklotomik yan kümeler)
1. girdi: $\gcd(n, q) = 1$ olan $q$ ve $n$
2. $s = 0, \dots, n - 1$ için, $s$ işaretli değilse:
3. | $i \leftarrow s$, $K \leftarrow$ boş liste
4. | $i$ işaretli olmadığı sürece: $i$'yi işaretleyin, $i$'yi $K$'nin sonuna ekleyin, $i \leftarrow q i \bmod n$
5. | $K$'yi çıktı olarak verin
:::

::: lean alg:ffc-cosets
:::

::: example ex:ffc-cosets (2'nin 15 ve 23 modülündeki yan kümeleri)
2'nin 15 modülünde beş yan kümesi, 23 modülünde üç yan kümesi vardır: $\{0\}$, $K_1$ ve $K_5$ (@fig:ffc-cosets).
:::

::: figure fig:ffc-cosets {fig=d5-ffc-cosets width=1}
Bir çember üzerinde 15 modülündeki (solda) ve 23 modülündeki (sağda) kalanlar. Her kapalı yol 2 ile çarpmayı izler, dolayısıyla bir siklotomik yan kümedir.
:::

## $x^n - 1$'in kökleri

$q$'nun $n$ modülündeki mertebesi, $q^m \equiv 1 \pmod n$ olan en küçük $m \ge 1$'dir. $n = 1$ için 1'dir.

::: proposition prop:ffc-xn-splits (Polinomun parçalandığı yer) {lean="none: needs an element of order n in the extension field and the subfields of a finite field for the order of q modulo n; the proof is long"}
$\gcd(n, q) = 1$ olsun ve $m$, $q$'nun $n$ modülündeki mertebesi olsun. $k \ge 1$ için $x^n - 1$, ancak ve ancak $m$, $k$'yi bölüyorsa $\mathbb{F}_{q^k}$ üzerinde doğrusal çarpanların bir çarpımıdır. Bu durumda $\mathbb{F}_{q^k}$'nin, mertebesi $n$ olan bir $\alpha$ elemanı vardır ve
$$ x^n - 1 = \prod_{i=0}^{n-1} (x - \alpha^i) . $$ {#eq:ffc-xn-linear}
:::

::: proof
$m$ mertebesi ancak ve ancak $n$, $q^k - 1$'i bölüyorsa $k$'yi böler. Bu durumda $g$, $\mathbb{F}_{q^k}^\times$'in bir üreteci olsun. O zaman $\alpha = g^{(q^k - 1)/n}$'nin mertebesi $n$'dir. $\alpha$'nın $n$ kuvveti $x^n - 1$'in birbirinden farklı kökleridir, dolayısıyla @thm:pring-roots çarpımı verir.

Tersine, $x^n - 1$, $\mathbb{F}_{q^k}$ üzerinde parçalansın. $n x^{n-1}$ türevinin kökü yalnızca 0'dır, $n = 1$ için ise hiç kökü yoktur, çünkü cisimde $n \ne 0$'dır. Demek ki $x^n - 1$'in kökleri basittir (@thm:sepn-multiple-root) ve bunlardan $n$ tane vardır. Bunlar $\mathbb{F}_{q^k}^\times$'in bir alt grubunu oluşturur, dolayısıyla $n$, $q^k - 1$'i böler.
:::

## Her yan küme için bir çarpan

$\mathbb{F}_{q^m}$'de mertebesi $n$ olan bir $\alpha$ elemanını sabitleyin ve $M_s$, $\alpha^s$'nin $\mathbb{F}_q$ üzerindeki minimal polinomu olsun.

::: proposition prop:ffc-coset-degree (Derece, yan kümenin büyüklüğüdür) {lean="none: needs the minimal polynomials of the powers of an element of order n and their conjugates under the Frobenius map; the proof is long"}
$M_s$'nin kökleri, her biri bir kez olmak üzere, $i \in K_s$ olan $\alpha^i$'lerdir. Demek ki $\deg M_s = |K_s|$'dir. Bu sayı, $q$'nun $n/\gcd(n, s)$ modülündeki mertebesidir ve $m$'yi böler.
:::

::: proof
$\alpha^s$'nin $\mathbb{F}_q$ üzerindeki eşlenikleri $\alpha^{s}, \alpha^{qs}, \alpha^{q^2 s}, \dots$'dir. $\alpha$'nın mertebesi $n$ olduğu için bunların ikisi, ancak ve ancak üsleri $n$ modülünde aynıysa eşittir. Demek ki ilk iddia @eq:ffc-minpoly eşitliğidir. $K_s$'nin büyüklüğü, $s(q^d - 1) \equiv 0 \pmod n$ olan en küçük $d \ge 1$'dir. Bu denklik, $n/\gcd(n, s)$'nin $q^d - 1$'i böldüğünü söyler. $d = m$ için sağlanır, dolayısıyla en küçük $d$, $m$'yi böler.
:::

::: theorem thm:ffc-xn-factor (x^n - 1'in çarpanlara ayrılışı) {lean="none: rests on prop:ffc-coset-degree"}
$S$, $q$'nun $n$ modülündeki her siklotomik yan kümesinden birer eleman içersin. O zaman
$$ x^n - 1 = \prod_{s \in S} M_s , $$
ve $M_s$'ler $\mathbb{F}_q$ üzerinde birbirinden farklı monik indirgenemez polinomlardır. Demek ki indirgenemez çarpanların sayısı yan kümelerin sayısıdır.
:::

::: proof
Yan kümeler, $0, \dots, n - 1$ üslerinin bir bölüntüsüdür. @eq:ffc-xn-linear eşitliğindeki doğrusal çarpanları yan kümelere göre gruplayın. @prop:ffc-coset-degree gereğince bir $K_s$ yan kümesinin çarpanlarının çarpımı $M_s$'dir. Minimal polinomlar indirgenemezdir ve farklı yan kümeler ortak kökü olmayan polinomlar verir.
:::

A5, $\Phi_n$ siklotomik polinomunu bir $q$ asalı modülünde $\varphi(n)/e$ çarpana ayırdı; her çarpanın derecesi, $q$'nun $n$ modülündeki mertebesi olan $e$'dir (@thm:cycl-mod-q). Buradaki teorem her çarpanın köklerini de verir ve kodların bunlara ihtiyacı vardır.

::: example ex:ffc-xn (Üç çarpanlara ayırma)
1. 2'nin 7 modülündeki yan kümeleri $\{0\}$, $\{1, 2, 4\}$ ve $\{3, 6, 5\}$'tir. $\mathbb{F}_8$'de $\alpha^3 = \alpha + 1$ ise $M_1 = x^3 + x + 1$ ve $M_3 = x^3 + x^2 + 1$'dir. Demek ki $\mathbb{F}_2$ üzerinde $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$'dir.
2. 2'nin 23 modülündeki mertebesi 11'dir. $\mathbb{F}_2$ üzerinde $x^{23} - 1$; $x + 1$, $x^{11} + x^9 + x^7 + x^6 + x^5 + x + 1$ ve $x^{11} + x^{10} + x^6 + x^5 + x^4 + x^2 + 1$'in çarpımıdır.
3. 3'ün 11 modülündeki yan kümeleri $\{0\}$, $\{1, 3, 9, 5, 4\}$ ve $\{2, 6, 7, 10, 8\}$'dir. $\mathbb{F}_3$ üzerinde $x^{11} - 1$; $x - 1$, $x^5 + x^4 - x^3 + x^2 - 1$ ve $x^5 - x^3 + x^2 - x - 1$'in çarpımıdır.
:::

23 ve 11, iki Golay kodunun uzunluklarıdır. Bölüm 6 bu kodları, derecesi 11 ve 5 olan çarpanlardan kurar.

::: check chk:ffc-cyclotomic
1. $x^5 - 1$'in $\mathbb{F}_2$, $\mathbb{F}_4$ ve $\mathbb{F}_{11}$ üzerindeki indirgenemez çarpanlarının derecelerini bulun.
2. $q$ ile aralarında asal olan hangi $n$'ler için $q$'nun $n$ modülündeki bütün siklotomik yan kümelerinin büyüklüğü 1'dir?
:::
