---
title: "Nörlund ortalamaları ve tutarlılık"
source: content/N23-special-functions-asymptotics-approximation/03-summability/08-smby-norlund.md
source_hash: "9966b099"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ters sırada ağırlıklar

$(C, k)$ ortalamalarının @eq:smby-cesaro-partial eşitliğindeki $A_{n-j}^{k-1}$ ağırlıkları, tersten okunan sabit bir dizidir. Bu, başka dizilerle de yapılabilir.

::: definition def:smby-norlund (Nörlund ortalaması) {lean="none: Mathlib has no summability methods for divergent series"}
$p_0 > 0$, $n \ge 1$ için $p_n \ge 0$ ve $P_n = p_0 + \dots + p_n$ olsun. Şuna $(s_n)$'nin $p = (p_n)$ ağırlıklarıyla **Nörlund ortalaması** (Nörlund mean) denir:
$$ t_n = \frac{1}{P_n} \sum_{k=0}^{n} p_{n-k} \, s_k . $$ {#eq:smby-norlund}
:::

$k > 0$ için $p_n = A_n^{k-1}$ ağırlıkları, @eq:smby-convolution gereğince $P_n = A_n^k$ verir ve Nörlund ortalamaları $(C, k)$ ortalamalarıdır. Buna $0 < k < 1$ mertebeleri de dâhildir. $-1 < k < 0$ için bazı ağırlıklar negatiftir ve tanım uygulanamaz. $p_n = 1$ ile bilinen Cesàro ortalamalarını elde ederiz.

::: theorem thm:smby-norlund-regular (Düzenli Nörlund ortalamaları) {lean="none: Mathlib has no summability methods for divergent series"}
$p$ ağırlıklı Nörlund yöntemi ancak ve ancak $\frac{p_n}{P_n} \to 0$ ise düzenlidir.
:::

::: proof
Matris, $k \le n$ için $a_{nk} = \frac{p_{n-k}}{P_n}$'dir. Elemanları $\ge 0$'dır ve her satırın toplamı 1'dir. Demek ki @thm:smby-silverman-toeplitz teoreminin 1. ve 3. koşulları her zaman sağlanır ve yöntem ancak ve ancak her sütun 0'a yakınsıyorsa düzenlidir. 0 numaralı sütun $\frac{p_n}{P_n}$'dir. Demek ki koşul gereklidir. Koşul sağlanıyorsa her $k$ ve $n \ge k$ için şu geçerlidir:
$$ 0 \le \frac{p_{n-k}}{P_n} \le \frac{p_{n-k}}{P_{n-k}} \to 0 , $$
çünkü $P_n \ge P_{n-k}$'dir.
:::

$p_n = 2^n$ için $\frac{p_n}{P_n} \to \frac12$'dir ve yöntem düzenli değildir. Her $n$ için $s_0$'a fazla ağırlık verir. $p_n = \frac{1}{n + 1}$ için yöntem düzenlidir, çünkü $P_n \to \infty$'dur.

## İki Nörlund yöntemi tutarlıdır

Bir Nörlund yönteminin bir seriye $s$ toplamını, bir başkasının $s'$ toplamını verdiğini varsayın. $s$ ile $s'$ farklı olabilir mi? İki yöntemden hiçbiri ötekini kapsamak zorunda değildir. Fikir, ikisini de kapsayan üçüncü bir yöntem bulmaktır.

::: theorem thm:smby-norlund-consistent (Düzenli Nörlund yöntemleri tutarlıdır) {lean="none: Mathlib has no summability methods for divergent series"}
$p$ ve $q$ ağırlıklı Nörlund yöntemleri düzenli olsun. Bir $(s_n)$ dizisini $s$'ye ve $s'$'ye topluyorlarsa $s = s'$'dür.
:::

::: proof
$r_n = \sum_{j=0}^{n} p_{n-j} q_j$ olsun ve $t_n^p$, $t_n^q$ ve $t_n^r$ üç Nörlund ortalaması olsun. $r_0 = p_0 q_0 > 0$ ve $r_n \ge 0$'dır. $r_0, \dots, r_n$'nin toplamı şudur:
$$ R_n = \sum_{j=0}^{n} p_{n-j} Q_j = \sum_{j=0}^{n} q_{n-j} P_j , $$
çünkü her biri, $i + l \le n$ üzerinden $p_i q_l$'nin toplamıdır. Aynı biçimde
$$ \sum_{k=0}^{n} r_{n-k} s_k = \sum_{j=0}^{n} p_{n-j} \sum_{k=0}^{j} q_{j-k} s_k = \sum_{j=0}^{n} p_{n-j} \, Q_j \, t_j^q . $$
Demek ki
$$ t_n^r = \sum_{j=0}^{n} \gamma_{nj} \, t_j^q , \qquad \gamma_{nj} = \frac{p_{n-j} Q_j}{R_n} . $$ {#eq:smby-norlund-third}
$\gamma_{nj}$ sayıları $\ge 0$'dır ve $j$ üzerinden toplamları 1'dir. Sabit $j$ için $R_n \ge q_0 P_n \ge q_0 P_{n-j}$ eşitsizliğini kullanır ve şunu elde ederiz:
$$ 0 \le \gamma_{nj} \le \frac{Q_j}{q_0} \cdot \frac{p_{n-j}}{P_{n-j}} \to 0 , \qquad n \to \infty , $$
çünkü $p$'nin yöntemi düzenlidir. Demek ki $(\gamma_{nj})$ düzenli bir matristir ve $t_n^r \to s'$ olur. $p$ ile $q$'nun yerlerini değiştirirsek $t_n^r$ sayıları değişmez ve aynı akıl yürütme $t_n^r \to s$ verir. Demek ki $s = s'$'dür.
:::

$r$'nin yönteminin düzenli olduğunu bilmemize gerek kalmadı. (İki düzenli matrisin çarpımı olarak düzenlidir, bakınız @exr:smby-product.)

::: example ex:smby-two-values (Farklı sonuç veren iki düzenli matris)
$A$, $t_n = s_{2n}$'nin matrisi, $B$ de $t_n = s_{2n+1}$'in matrisi olsun. İkisi de düzenlidir, çünkü yakınsak bir dizinin alt dizisinin limiti aynıdır. $1 - 1 + 1 - \cdots$ serisinin $1, 0, 1, 0, \dots$ kısmi toplamları için $A$'nın yöntemi 1, $B$'nin yöntemi 0 verir. Cesàro ortalamaları da $\frac12$ verir. Demek ki düzenlilik bir toplamı tek yapmaz. @sec:smby-opening kısmındaki sorunun cevabı şudur: iki düzenli yöntem farklı sonuç verebilir, ama iki düzenli Nörlund yöntemi veremez.
:::

$A$ ve $B$'nin yöntemleri kararlı değildir. İlk terimi atılınca seri, kısmi toplamları $-1, 0, -1, 0, \dots$ olan $-1 + 1 - 1 + \cdots$ olur. $A$'nın yöntemi ona $-1$ toplamını verir; doğrusu ise $1 - 1 = 0$ olurdu.

## Yöntemlerin haritası

@fig:smby-map kapsamaları bir araya getirir. Bir yöntemden ötekine giden bir ok, ikincinin birincinin topladığı her seriyi aynı toplamla topladığı anlamına gelir. Resimdeki yöntemler için bu, bölümde ya da alıştırmalarda ispatlanır.

| Ok | Neden |
| --- | --- |
| yakınsaklıktan $(C, k)$'ye ve $(C, k)$'den $(C, l)$'ye, $0 < k < l$ | @thm:smby-cesaro-inclusion |
| $(C, l)$'den Abel'e | @thm:smby-cesaro-abel |
| yakınsaklıktan $(E, q)$'ya | @thm:smby-silverman-toeplitz |
| $(E, q)$'dan $(E, r)$'ye, $0 < q < r$ | @exr:smby-euler-composition |
| $(E, r)$'den Borel'e | @exr:smby-euler-borel |

::: figure fig:smby-map {fig=n23-smby-map width=0.9}
$0 < k < l$ ve $0 < q < r$ ile yöntemler arasındaki kapsamalar. Bir sıradaki her yöntem, solundaki bir yöntemin topladığı bütün serileri aynı toplamla toplar. Üst sırada Cesàro ve Abel yöntemleri, alt sırada Euler ve Borel yöntemleri vardır. Abel ile Borel arasında ok yoktur.
:::

Son ikisi arasında hiçbir yönde ok yoktur. $\sum (-2)^n$ serisinin Borel toplamı $\frac13$'tür ve Abel toplamı yoktur (@ex:smby-borel-powers). Sonraki örnek öbür yöndedir.

::: example ex:smby-cesaro-not-borel (Cesàro için olan ve Borel için olmayan bir dizi)
Bir $j \ge 1$ için $4^j \le n \le 4^j + j 2^j$ ise $s_n = 1$, bütün öbür $n$'ler için $s_n = 0$ olsun. $4^J \le N < 4^{J+1}$ ile $s_0, \dots, s_N$ arasında en çok $\sum_{j \le J} (j 2^j + 1) \le 2J \, 2^J + J$ tane bir vardır. $4^J$'ye bölününce bu 0'a yakınsar. Demek ki dizi 0'a $(C, 1)$ toplanabilirdir; Abel yöntemiyle de 0'a toplanabilirdir.

Şimdi $E(T) = e^{-T} S(T)$'ye, yani $s_n$'lerin Poisson ağırlıklarıyla ortalamasına bakın. $T$ parametreli Poisson dağılımının ortalaması $T$, varyansı $T$'dir. Chebyshev eşitsizliği gereğince $|n - T| \ge d$ olan $n$'lerin ağırlığı en çok $\frac{T}{d^2}$'dir. $T$, $j$ numaralı bloğun orta yarısında, yani uçlarından en az $\frac14 j 2^j$ uzaklıkta olsun. O zaman $T \le 2 \cdot 4^j$ olduğundan $1 - E(T) \le \frac{16 T}{j^2 4^j} \to 0$ olur. $T = 2 \cdot 4^j$ yakınında bütün bloklara uzaklık, bir $c > 0$ sabitiyle $c \, 4^j$'den büyüktür ve $E(T) \to 0$'dır. Demek ki $E(T)$'nin limiti yoktur.

İntegral biçimi $I(T) = e^{-T} \int_0^T e^t E(t) \, dt$'dir. $e^{t - T}$ ağırlığı $t = T$ yakınında yoğunlaşır ve yukarıdaki bölgelerin uzunlukları sonsuza ıraksar. Demek ki $I(T)$ de tekrar tekrar 1'e ve 0'a yaklaşır ve seri Borel toplanabilir değildir.
:::

::: check chk:smby-norlund
1. $p_0 = p_1 = 1$ ve $n \ge 2$ için $p_n = 0$ olsun. Bunlar hangi ortalamalardır ve $1 - 1 + 1 - 1 + \cdots$ serisine hangi toplamı verirler? $(C, 1)$ ile karşılaştırın.
2. $p_n = n!$ olan Nörlund yöntemi düzenli midir?
3. $p_n = q_n = 1$ için $r_n$ ve $R_n$'yi bulun ve $r$'ye hangi yöntemin karşılık geldiğini söyleyin.
:::
