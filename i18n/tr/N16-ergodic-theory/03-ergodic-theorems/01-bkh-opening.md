---
title: "Ortalama oturur mu?"
source: content/N16-ergodic-theory/03-ergodic-theorems/01-bkh-opening.md
source_hash: "ed2ac85c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1)$ üzerinde $Tx = 2x \bmod 1$ olsun ve $f$, $[\frac12, 1)$ kümesinin gösterge fonksiyonu olsun. $x$'in $n + 1$ numaralı ikili basamağı $f(T^n x)$'tir. Demek ki ilk $N$ basamak arasında $1$ basamağının oranı, $f$'nin yörüngenin ilk $N$ noktası üzerindeki ortalamasıdır.

::: definition def:bkh-averages (Yörüngeler boyunca toplamlar ve ortalamalar)
$f : X \to \mathbb{C}$, bir sistem üzerinde ölçülebilir bir fonksiyon olsun. $N \ge 1$ için
$$ S_N f(x) = \sum_{n=0}^{N-1} f(T^n x) , \qquad A_N f(x) = \frac1N S_N f(x) , $$ {#eq:bkh-average}
ve $S_0 f = 0$ olsun. $A_N f(x)$ sayısı, $f$'nin $x$'in yörüngesinin ilk $N$ noktası üzerindeki [[birkhoff-average|zaman ortalaması]]dır.
:::

İlk $M + N$ nokta, önce $M$ nokta ve sonra $N$ nokta daha demektir; dolayısıyla
$$ S_{M+N} f = S_M f + (S_N f) \circ T^M . $$ {#eq:bkh-cocycle}

@fig:bkh-opening içindeki dördüncü sayının $n$ numaralı basamağı, bir $j \ge 0$ için $4^j \le n < 2 \cdot 4^j$ ise $1$, değilse $0$'dır. Tablo, dört sayı için $A_N f(x)$ oranlarını listeler.

| Sayı | $N = 10$ | $N = 100$ | $N = 1000$ | $N = 10^4$ |
| --- | --- | --- | --- | --- |
| $\frac13$ | $0.5$ | $0.5$ | $0.5$ | $0.5$ |
| $\frac17$ | $0.3$ | $0.33$ | $0.333$ | $0.3333$ |
| $\sqrt2 - 1$ | $0.4$ | $0.53$ | $0.493$ | $0.5031$ |
| bloklu sayı | $0.5$ | $0.58$ | $0.341$ | $0.5461$ |

Tablo üçüncü satırın bir limiti olup olmadığını söyleyemez, çünkü bir limit ilk $10^4$ basamağa bağlı değildir. Son satır için elle karar verebiliriz.

::: example ex:bkh-blocks (Limiti olmayan bir sayı)
Dördüncü sayının ilk $4^{j+1} - 1$ basamağı arasında $1 + 4 + \dots + 4^j = \frac{4^{j+1} - 1}{3}$ tane bir vardır, dolayısıyla oran $\frac13$'tür. İlk $2 \cdot 4^j - 1$ basamak arasındaki birler de aynı birlerdir ve oran $\frac{4^{j+1} - 1}{3 (2 \cdot 4^j - 1)}$ olur. Bu, $\frac23$'e yakınsar. Demek ki $f$'nin ortalamalarının bu noktada limiti yoktur.
:::

Yalnızca $10, 10^2, 10^3, \dots$ yerlerindeki basamakları değiştirirsek ortalamaların yine limiti olmaz. Demek ki bunun gibi sayılamaz çoklukta sayı vardır. Her noktada geçerli olan bir teorem, ikiye katlama dönüşümü için bile olanaksızdır. Limiti hemen hemen her noktada ya da $L^2$ içinde ararız.

Limit ne olabilir? $f$'nin sınırlı olduğunu ve hemen hemen her $x$ için $A_N f(x) \to f^*(x)$ olduğunu varsayalım. @eq:bkh-average gereğince
$$ A_N f(Tx) - A_N f(x) = \frac{f(T^N x) - f(x)}{N} \to 0 , $$
dolayısıyla $f^*(Tx) = f^*(x)$ olur: limit değişmezdir. $A$, $T^{-1}A = A$ olan bir küme olsun. O zaman $1_A \cdot (f \circ T^n) = (1_A f) \circ T^n$ olur ve @prop:mps-integral gereğince her $A_N f$'nin $A$ üzerindeki integrali $f$'ninkiyle aynıdır. Baskın yakınsaklıktan $\int_A f^* \, d\mu = \int_A f \, d\mu$ olur. Bu iki özellik geriye tek bir aday bırakır.

::: definition def:bkh-invariant-algebra (Değişmez kümeler)
Bir sistemin **değişmez σ-cebir**i (invariant σ-algebra) $\mathcal{I} = \{ A \in \mathcal{B} : T^{-1}A = A \}$ ailesidir.
:::

Bu aile $X$'i, tümleyenleri ve sayılabilir birleşimleri içerir, dolayısıyla bir σ-cebirdir. Limitin adayı, $(X, \mathcal{B}, \mu)$ olasılık uzayı üzerindeki $\mathbb{E}[f \mid \mathcal{I}]$ [[conditional-expectation-sigma-algebra|koşullu beklenen değeri]]dir. Birçok fonksiyon $f \circ T = f$ eşitliğini yalnızca hemen her yerde sağlar. Sonraki lemma bunun bir fark yaratmadığını söyler.

::: lemma lem:bkh-invariant (Değişmezlik ve sıfır ölçülü kümeler)
1. Ölçülebilir bir $g : X \to \mathbb{C}$, her noktada $g \circ T = g$ eşitliğini ancak ve ancak $\mathcal{I}$-ölçülebilir ise sağlar.
2. Hemen her yerde $g \circ T = g$ ise, $\mathcal{I}$-ölçülebilir bir $g^*$ için hemen her yerde $g = g^*$ olur.
3. $f$ integrallenebilir ise hemen her yerde $\mathbb{E}[f \circ T \mid \mathcal{I}] = \mathbb{E}[f \mid \mathcal{I}]$ olur.
4. Sistem ancak ve ancak her integrallenebilir $f$ için hemen her yerde $\mathbb{E}[f \mid \mathcal{I}] = \int f \, d\mu$ ise ergodiktir.
:::

::: proof
1. $g \circ T = g$ ise her $E$ Borel kümesi için $T^{-1}\{ g \in E \} = \{ g \in E \}$ olur. Tersine, $g$ fonksiyonu $\mathcal{I}$-ölçülebilir olsun ve $x \in X$ olsun. $A = \{ y : g(y) = g(x) \}$ kümesi $\mathcal{I}$'dedir ve $x$'i içerir. Dolayısıyla $x \in T^{-1}A$ ve $g(Tx) = g(x)$ olur.
2. Gerçek ve sanal kısımları alın; böylece $g$ gerçektir. $g^*(x)$, $\limsup_n g(T^n x)$ sonlu olduğunda bu üst limit, diğer yerlerde $g^*(x) = 0$ olsun. O zaman her noktada $g^* \circ T = g^*$ olur. $T$, $\mu$'yü koruduğundan, bütün $n \ge 0$ için $g \circ T^{n+1} = g \circ T^n$ olan noktaların kümesinin ölçüsü $1$'dir. Bu küme üzerinde $g^* = g$'dir.
3. İki taraf da $\mathcal{I}$-ölçülebilirdir. $A \in \mathcal{I}$ için $\int_A f \circ T \, d\mu = \int (1_A f) \circ T \, d\mu = \int_A f \, d\mu$ olur.
4. Ergodik bir sistemde $\mathbb{E}[f \mid \mathcal{I}]$ değişmezdir, dolayısıyla @thm:mps-ergodic-forms gereğince hemen her yerde sabittir ve integrali $\int f \, d\mu$'dür. Tersine, $A \in \mathcal{I}$ ise hemen her yerde $1_A = \mathbb{E}[1_A \mid \mathcal{I}] = \mu(A)$ olur. Demek ki $\mu(A)$, $0$ ya da $1$'dir.
:::

İkiye katlama dönüşümü ergodiktir (@prop:mps-doubling). Demek ki $1$ basamağının oranının adayı $\int f \, dm = \frac12$ sabitidir; $\frac17$ sayısı ve @ex:bkh-blocks örneğindeki sayı istisnadır. Bölüm bunu üç adımda ispatlar. @sec:bkh-mean $L^2$ içinde yakınsaklığı ispatlar. @sec:bkh-maximal en büyük ortalamayı sınırlar ve @sec:bkh-pointwise bu sınırdan hemen hemen her noktadaki limiti elde eder.

::: check chk:bkh-opening
1. $\frac15$ için $1$ basamağının oranının limiti nedir?
2. Birim dönüşüm için $\mathcal{I}$'yi ve $\mathbb{E}[f \mid \mathcal{I}]$'yi bulun.
3. $T$, $m$ ile $[0, 1]$ üzerindeki $x \mapsto 1 - x$ dönüşümü olsun. $f(x) = x^2$ için $\mathbb{E}[f \mid \mathcal{I}]$'yi bulun.
:::
