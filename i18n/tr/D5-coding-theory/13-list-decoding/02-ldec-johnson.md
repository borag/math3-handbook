---
title: "Johnson sınırı"
source: content/D5-coding-theory/13-list-decoding/02-ldec-johnson.md
source_hash: "98efd3ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortak bir $y$ kelimesine yakın olan kod kelimeleri birbirine de yakındır. Aralarında bir $d$ uzaklığını korumaları gerekiyorsa sayıları çok olamaz (@fig:ldec-ball).

$A$'nın $q \ge 2$ harfi olsun ve @eq:cbd-theta eşitliğindeki gibi $\theta = 1 - 1/q$ olsun. $0 \le \delta \le \theta$ için şöyle yazın:
$$ J_q(\delta) = \theta \Bigl( 1 - \sqrt{1 - \frac{\delta}{\theta}} \Bigr) . $$ {#eq:ldec-johnson-radius}
$\delta > \theta$ için karekök yoktur. Orada Plotkin sınırı (@thm:cbd-plotkin) zaten kodun tamamında en çok $d/(d - \theta n)$ kod kelimesi verir.

::: figure fig:ldec-ball {fig=d5-ldec-ball width=0.62}
$y$ etrafındaki yuvarın yarıçapı en küçük uzaklığın yarısından büyüktür. Birbirinden uzak olan birkaç kod kelimesi içerir. Küçük çemberlerin yarıçapı $d/2$'dir.
:::

::: theorem thm:ldec-johnson (Johnson sınırı) {lean="none: needs the embedding of the words in a real space and a bound for the sum of the inner products; the proof is long"}
$C \subseteq A^n$ olsun ve $C$'nin farklı herhangi iki kelimesinin uzaklığının, $1 \le d \le \theta n$ olmak üzere, en az $d$ olduğunu varsayalım. $e \ge 0$, $e/n < J_q(d/n)$ olan bir tam sayı olsun. O zaman her $y \in A^n$ için
$$ |C \cap B(y, e)| \le \frac{d}{d - 2e + e^2/(\theta n)} \le qdn . $$ {#eq:ldec-johnson}
:::

Buna **Johnson sınırı** (Johnson bound) denir.

::: proof
*Vektör olarak kelimeler.* Her $a \in A$ harfine, $a$ yerinde $1 - 1/q$, öteki yerlerde $-1/q$ bileşeni olan $u_a \in \mathbb{R}^q$ vektörünü verin. O zaman $u_a \cdot u_a = \theta$'dır ve $a \ne b$ için $u_a \cdot u_b = -1/q = \theta - 1$'dir. $x \in A^n$'nin $n$ harfinin vektörlerini birbiri ardına yazın. Bu, şu eşitliği sağlayan bir $\varphi(x) \in \mathbb{R}^{qn}$ vektörü verir:
$$ \varphi(x) \cdot \varphi(z) = \theta n - d(x, z) . $$ {#eq:ldec-inner}

*İki kestirim.* $c_1, \dots, c_M$, $M \ge 1$ olmak üzere, $B(y, e)$'deki kod kelimeleri olsun ve $S = \sum_i \varphi(c_i)$ olsun. $i = j$ olan $M$ çarpım $\theta n$'dir, ötekiler en çok $\theta n - d$'dir. Demek ki
$$ S \cdot S \le M^2 (\theta n - d) + Md , \qquad S \cdot \varphi(y) = \sum_i \bigl( \theta n - d(c_i, y) \bigr) \ge M(\theta n - e) . $$
$e < n J_q(d/n) \le \theta n$ olduğu için son sayı pozitiftir.

*Cauchy-Schwarz.* @thm:cauchy-schwarz gereğince $(S \cdot \varphi(y))^2 \le (S \cdot S)(\varphi(y) \cdot \varphi(y))$'dir ve $\varphi(y) \cdot \varphi(y) = \theta n$'dir. $M$ ile böler ve $M (\theta n - e)^2 \le \theta n \bigl( M(\theta n - d) + d \bigr)$ elde ederiz. Bu, şununla aynıdır:
$$ M (\theta n d - 2 \theta n e + e^2) \le \theta n d . $$ {#eq:ldec-johnson-count}

*İşaret.* $e < n J_q(d/n)$ koşulu $\theta n - e > \sqrt{\theta n (\theta n - d)}$ olduğunu söyler. İki taraf da en az 0'dır, dolayısıyla $(\theta n - e)^2 > \theta n(\theta n - d)$'dir. Demek ki @eq:ldec-johnson-count eşitsizliğindeki parantez pozitiftir ve bölme, @eq:ldec-johnson içindeki birinci eşitsizliği verir.

*İkinci eşitsizlik.* $q\theta = q - 1$ olduğu için parantezin $q$ katı bir tam sayıdır. Pozitiftir, dolayısıyla en az 1'dir. O zaman $M \le q \theta n d = (q - 1)nd \le qdn$'dir.
:::

@eq:ldec-johnson-count eşitsizliğindeki parantez, büyük kökünün üstünde de pozitiftir. Orada $e > \theta n$'dir ve ispat işlemez.

::: example ex:ldec-johnson (İki kod)
$\operatorname{RS}_5[5, 2]$ için $d = 4 = \theta n$'dir, dolayısıyla $J_5(4/5) = 4/5$'tir ve bütün $e \le 3$ değerlerine izin vardır. Sınır $e = 2$ için 4, $e = 3$ için 16'dır. $5^5$ kelimenin hepsi üzerinde bir arama, sırasıyla en çok 2 ve en çok 10 kod kelimesi bulur. $\operatorname{RS}_{32}[32, 4]$ ve $e = 22$ için sınır 47'dir.
:::

## Yarıçap ne kadar büyüktür

::: proposition prop:ldec-johnson-range (Uzaklığın yarısı ile tamamı arasında)
$0 < \delta \le \theta$ olsun. O zaman $\delta/2 < J_q(\delta) \le \delta$'dır ve $J_q(\delta) = \delta$ yalnızca $\delta = \theta$ için olur.
:::

::: proof
$s = \delta/\theta$ yazın; böylece $0 < s \le 1$'dir. $1 - s < (1 - s/2)^2$'den $\sqrt{1 - s} < 1 - s/2$ elde ederiz. $0 \le 1 - s < 1$ olduğu için $\sqrt{1 - s} \ge 1 - s$'dir ve eşitlik yalnızca $s = 1$ için geçerlidir. Demek ki $s/2 < 1 - \sqrt{1 - s} \le s$'dir. $\theta$ ile çarpın.
:::

::: lean prop:ldec-johnson-range
:::

Demek ki en çok $qdn$ kod kelimelik bir liste her zaman uzaklığın yarısından çok hatayı kapsar (@fig:ldec-johnson).

::: figure fig:ldec-johnson {fig=d5-ldec-johnson width=0.62}
İkili kodlar için Johnson sınırının $J_2(\delta)$ göreli yarıçapı. $\delta/2$ ile $\delta$ arasındadır.
:::

::: proposition prop:ldec-rs-johnson (Reed-Solomon kodları için yarıçap) {lean="none: rests on thm:ldec-johnson"}
1. $0 \le \delta \le \theta$ ise $1 - \sqrt{1 - \delta} \le J_q(\delta)$'dır.
2. $k \ge 2$ olsun. Her $e < n - \sqrt{n(k - 1)}$ için, yarıçapı $e$ olan her yuvar, $d = n - k + 1$ olmak üzere, $\operatorname{RS}_q[n, k]$'nin en çok $qdn$ kod kelimesini içerir.
:::

::: proof
1\. madde için, $\tau \ge \delta$, $\tau > 0$ olmak üzere $g(\tau) = \tau - \sqrt{\tau^2 - \tau\delta}$ olsun. O zaman $g(\theta) = J_q(\delta)$ ve $g(1) = 1 - \sqrt{1 - \delta}$'dır. $\tau > \delta$ için türev $g'(\tau) = 1 - (2\tau - \delta)/(2\sqrt{\tau^2 - \tau\delta})$'dır. Bu en çok 0'dır, çünkü $(2\tau - \delta)^2 = 4(\tau^2 - \tau\delta) + \delta^2$'dir. Demek ki $g$ artmaz ve $g(1) \le g(\theta)$'dır.

2\. madde için $\delta = d/n = 1 - (k - 1)/n$ olsun. $k \ge 2$ ve $n \le q$ olduğu için $\delta \le 1 - 1/n \le \theta$'dır. Ayrıca $n(1 - \sqrt{1 - \delta}) = n - \sqrt{n(k - 1)}$'dir. Demek ki 1\. madde gereğince $e/n < 1 - \sqrt{1 - \delta} \le J_q(\delta)$'dır ve @thm:ldec-johnson uygulanır.
:::

$1 - \sqrt{1 - \delta}$ biçimi $q$'ya bağlı değildir. Oranı $R = k/n$ olan bir Reed-Solomon kodu için $1 - \sqrt{R}$'den biraz büyüktür. $k = 1$ için kod kelimeleri sabit kelimelerdir. Bunların en çok $n/(n - e)$ tanesinin $y$'ye uzaklığı, $e < n$ olmak üzere, en çok $e$'dir, çünkü her biri $y$'nin $n - e$ harfine ihtiyaç duyar.

## Elias-Bassalygo sınırı

Bir kod büyükse en az bir yuvar çok sayıda kod kelimesi içerir ve @thm:ldec-johnson gereğince bu olamaz. Demek ki Bölüm 4'teki @prop:cbd-elias önermesini ispatlayabiliriz.

::: proposition prop:ldec-elias-bassalygo (Elias-Bassalygo sınırı, ispatlı) {lean="none: rests on thm:ldec-johnson"}
$q \ge 2$ ve $0 < \delta < \theta$ olsun. O zaman, @eq:cbd-alpha eşitliğindeki $\alpha_q(\delta)$ ile, $\alpha_q(\delta) \le 1 - h_q(J_q(\delta))$'dır.
:::

::: proof
$d = \lceil \delta n \rceil$ olsun ve $n$, $d \le \theta n$ olacak kadar büyük olsun. $C \subseteq A^n$ için $|C| = A_q(n, d)$ ve en küçük uzaklık en az $d$ olsun. $0 < \rho < J_q(\delta)$ olan bir $\rho$ alın ve $e = \lfloor \rho n \rfloor$ yazın. $J_q$ arttığı için $e/n \le \rho < J_q(\delta) \le J_q(d/n)$'dir.

Bir $y$ kelimesi ile $B(y, e)$'deki bir kod kelimesinden oluşan ikilileri sayın. Her kod kelimesi $V_q(n, e)$ yuvardadır. @thm:ldec-johnson gereğince her yuvar en çok $qdn \le qn^2$ kod kelimesi içerir. Demek ki
$$ |C| \, V_q(n, e) \le q^n \cdot q n^2 . $$ {#eq:ldec-average}
$e/n \le \theta$'dır, dolayısıyla @thm:chan-ball-entropy $V_q(n, e) \ge q^{h_q(e/n) n}/(n + 1)$ verir. O zaman
$$ \frac{1}{n} \log_q |C| \le 1 - h_q\Bigl( \frac{e}{n} \Bigr) + \frac{1}{n} \log_q \bigl( q n^2 (n + 1) \bigr) . $$
$n \to \infty$ iken $e/n \to \rho$ olur ve son terim 0'a yakınsar. $h_q$ sürekli olduğu için $\alpha_q(\delta) \le 1 - h_q(\rho)$'dur. Bu, her $\rho < J_q(\delta)$ için geçerlidir. $\rho \to J_q(\delta)$ alın.
:::

@prop:ldec-johnson-range gereğince $J_q(\delta)$ sayısı $\delta/2$'den büyüktür, dolayısıyla bu sınır, $0 < \delta < \theta$ olan uzun kodlar için Hamming sınırından iyidir.

::: check chk:ldec-johnson
1. $J_2(3/8)$'i hesaplayın. Uzunluğu 16 olan ve $d = 6$ olan bir ikili kod için @thm:ldec-johnson hangi $e$'lere izin verir ve bunların en büyüğü için sınır nedir? Teorem $d \le \theta n$ gerektirir.
2. @thm:ldec-johnson teoreminin ispatı, $C$'nin kelimelerinin farklı olduğunu nerede kullanır?
3. $\operatorname{RS}_{64}[64, 4]$ için hangi $e$ sayıları @prop:ldec-rs-johnson önermesinin koşulunu sağlar?
:::
