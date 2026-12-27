---
title: Kesin boyut
source: content/T8-diophantine-approximation/11-metric-approximation/05-dmet-jarnik.md
source_hash: "43137996"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\tau > 2$ için $W(\tau)$ kümesinin ölçüsü $0$'dır, çünkü $\sum q^{1-\tau}$ yakınsar. En az bir $\tau > 2$ için $W(\tau)$ içinde olan bir sayıya **çok iyi yaklaşılabilir** (very well approximable) denir. Demek ki hemen hemen hiçbir sayı böyle değildir. Ama $W(\tau)$ kümeleri birbirinden farklıdır ve bunu [[hausdorff-dimension|Hausdorff boyutu]] gösterir (@fig:dmet-dimension).

::: theorem thm:dmet-jarnik-besicovitch (Jarník ve Besicovitch) {lean="none: Mathlib has dimH but not this theorem"}
$\tau \geq 2$ için, sonsuz sayıda indirgenmiş kesir için $\lvert\xi - \frac aq\rvert < q^{-\tau}$ koşulunu sağlayan $\xi \in [0, 1)$ sayılarının $W(\tau)$ kümesinin Hausdorff boyutu $\frac2\tau$'dur.
:::

**Jarník-Besicovitch teoremi** (Jarník-Besicovitch theorem) 1929 [@jarnik1929] ve 1934 [@besicovitch1934] yıllarındandır. $\tau = 2$ için küme $[0, 1)$ aralığının her irrasyonel sayısını içerir (T1, @prop:cfr-dirichlet), bu yüzden boyutu $1$'dir. Bundan sonra $\tau > 2$ olsun.

::: figure fig:dmet-dimension {fig=t8-dmet-dimension width=0.75}
$W(\tau)$ kümesinin $\frac2\tau$ boyutu. Ölçü (kesikli çizgi) $\tau = 2$'de $1$'den $0$'a düşer, ama boyut orada süreklidir. Boyut $0$'a yakınsar; bu, [[liouville-number|Liouville sayıları]] kümesinin boyutudur.
:::

::: proof
*Üst yarı.* $s > \frac2\tau$ olsun. Her $Q$ için $W(\tau)$ kümesi, $q \geq Q$ ve $0 \leq a \leq q$ olan $\frac aq$ kesirlerinin çevresindeki $2q^{-\tau}$ uzunluğundaki aralıklarla örtülür. Her $q$ için bunlar en çok $2q$ aralıktır. Böylece şu elde edilir:
$$ \sum_{q\geq Q}2q\,(2q^{-\tau})^s \leq 2^{1+s}\sum_{q\geq Q}q^{1-\tau s} \to 0 \quad \text{şu durumda: } Q \to \infty , $$ {#eq:dmet-upper}
çünkü $\tau s > 2$. Uzunluklar $0$'a yakınsar, bu yüzden $s$ boyutlu ölçü $0$'dır ve boyut en çok $s$'dir.

*Alt yarı.* Aşağıda kapalı bir $E \subseteq W(\tau)$ kümesi ve $\mu(E) = 1$ olan bir $\mu$ ölçüsü kuruyoruz; bunlar, küçük $d$ uzunluğundaki her kapalı $U$ aralığı için $\mu(U) \leq 32\,h(d)$ olacak biçimdedir. Burada $h(d) = d^{2/\tau}\log\frac1d$'dir (@prop:dmet-mass). $0 < s < \frac2\tau$ olsun. O zaman bir $b$ sabiti ve bütün $d \leq 1$ için $h(d) \leq bd^s$ olur. Çapı $d > 0$ olan kapalı bir küme, $d$ uzunluğunda kapalı bir aralığın içindedir ve bir noktanın kütlesi $0$'dır. Demek ki küçük çaplı bütün kapalı $U$ kümeleri için $\mu(U) \leq 32b(\operatorname{diam}U)^s$ olur. Kütle dağılımı ilkesi gereğince (N6, @thm:haus-mass-distribution) $E$ kümesinin boyutu en az $s$'dir, $W(\tau)$ kümesinin boyutu da öyledir.
:::

::: example ex:dmet-cover (4 üssü)
$\tau = 4$ olsun, yani $\frac2\tau = \frac12$. Paydaları $10$ ile $100$ arasında olan indirgenmiş kesirler ve $2q^{-4}$ uzunluğundaki aralıklar $\sum\varphi(q)(2q^{-4})^{1/2} = 2.01\ldots$ verir. $100$ ile $1000$ arasındaki paydalar $1.98\ldots$ verir. Daha geç başlamak toplamı küçük yapmaz. $s = 0.6$ için iki toplam $0.56\ldots$ ve $0.22\ldots$ olur ve toplamlar $0$'a doğru gider.
:::

## İyi yaklaşılabilir sayılardan bir Cantor kümesi

Hızla büyüyen bir $n_1 < n_2 < \dots$ tam sayı dizisi kullanıyoruz. Her $k$ için şöyle tanımlayalım:
$$ \rho_k = (2n_k)^{-\tau}, \qquad g_k = \frac1{8n_k^2} . $$ {#eq:dmet-cantor-sizes}
$n_k < q \leq 2n_k$ olan indirgenmiş bir $\frac aq$ kesri için $J(\frac aq)$, uzunluğu $\rho_k$ ve merkezi $\frac aq$ olan kapalı aralık olsun. Bu merkezlerden herhangi ikisi arasındaki uzaklık en az $\frac1{4n_k^2}$'dir. $n_k$, $\rho_k \leq g_k$ olacak kadar büyükse, $J(\frac aq)$ aralıkları arasındaki boşluklar en az $g_k$ olur.

::: lemma lem:dmet-cantor (Bir aralığın içinde birçok aralık) {lean="none: Mathlib has no count of fractions in a short interval"}
$I \subseteq [0, 1]$, uzunluğu $\ell > 0$ olan kapalı bir aralık olsun. $n_k$, $\ell$ ve $\tau$'ya bağlı olarak büyükse, $I$ aralığı $n_k < q \leq 2n_k$ olan $J(\frac aq)$ aralıklarından en az $\frac12\ell n_k^2$ tanesini içerir.
:::

::: proof
$n_k$ yerine $n$ yazalım. $\frac aq$'nun, merkezi $I$ ile aynı ve uzunluğu $\ell - \rho_k$ olan $I'$ aralığında bulunması yeterlidir. @lem:dmet-count gereğince $qI'$ aralığı, $q$ ile aralarında asal olan en az $(\ell - \rho_k)\varphi(q) - 5q^{1/4}$ tam sayı içerir. Bunu $n < q \leq 2n$ üzerinden toplayalım. Toplam en az $(\ell - \rho_k)(\Phi(2n) - \Phi(n)) - 10n^{5/4}$ olur. Burada $\Phi(2n) - \Phi(n)$ farkının $n^2$'ye bölümü $\frac9{\pi^2} > \frac12$ değerine, $\rho_k$ ise $0$'a yakınsar.
:::

*Küme.* $E_0 = [0, 1]$ ve $\rho_0 = 1$ olsun. $E_{k-1}$, uzunluğu $\rho_{k-1}$ olan ayrık aralıkların sonlu bir birleşimi olduğunda, $n_k$'yi şu üç şey sağlanacak kadar büyük seçelim.

1. $n_k > e^\tau$ ve $\rho_k \leq g_k$, ayrıca $k \geq 2$ için $n_k > 2n_{k-1}$.
2. $E_{k-1}$ kümesinin her aralığı, $J(\frac aq)$ aralıklarından en az $m_k = \lceil\frac12\rho_{k-1}n_k^2\rceil$ tanesini içerir.
3. $\log\frac1{\rho_k} \geq 8/\rho_{k-1}$.

$E_{k-1}$ kümesinin her aralığında bunlardan tam olarak $m_k$ tanesini seçelim ve $E_k$ bunların birleşimi olsun. $E = \bigcap E_k$ kümesi kapalıdır. @fig:dmet-cantor ilk düzeyleri gösterir. $\xi \in E$ ise, her $k \geq 1$ için $n_k < q \leq 2n_k$ ve $\lvert\xi - \frac aq\rvert \leq \frac12\rho_k < q^{-\tau}$ olan indirgenmiş bir kesir vardır. Demek ki $E \subseteq W(\tau)$.

::: figure fig:dmet-cantor {fig=t8-dmet-cantor width=0.95}
$\tau = \frac52$ için, küçük $n_1 = 3$, $n_2 = 30$ ve $n_3 = 550$ değerleriyle üç düzey. İkinci ve üçüncü satır, üstteki satırın bir aralığını büyütülmüş olarak gösterir. Burada aralıkların yalnızca $m_k$ tanesi değil, hepsi tutulmuştur. Üçüncü satırda aralıklar çizgilerden daha incedir.
:::

*Ölçü.* $E_k$ kümesinin $m_1\cdots m_k$ aralığının her birine, eşit biçimde yayılmış $1/(m_1\cdots m_k)$ kütlesini verelim. Bu kütlelerin $F_k$ dağılım fonksiyonları $\lvert F_{k+1} - F_k\rvert \leq 1/(m_1\cdots m_k)$ eşitsizliğini sağlar ve sürekli, artan bir fonksiyona düzgün yakınsar. Bu kısımda $\mu$, bu fonksiyona ait olan ölçüdür (N6, @thm:omeas-stieltjes). $\mu$, $E_k$ kümesinin her aralığına $1/(m_1\cdots m_k)$ kütlesini verir ve $\mu(E) = 1$'dir.

::: proposition prop:dmet-mass (Bir aralığın kütlesi) {lean="none: this is about the Cantor set of the text"}
$U$, uzunluğu $d$ olan kapalı bir aralık ve $0 < d < \rho_1$ ise, $h(d) = d^{2/\tau}\log\frac1d$ olmak üzere $\mu(U) \leq 32\,h(d)$ olur.
:::

::: proof
*Kurulumun bir aralığı.* Seçim 2 ve 3 gereğince ve $\rho_k^{2/\tau} = (2n_k)^{-2}$ olduğundan, $E_k$ kümesinin bir $J$ aralığı şunu sağlar:
$$ \mu(J) \leq \frac1{m_k} \leq \frac2{\rho_{k-1}n_k^2} = \frac8{\rho_{k-1}}\,\rho_k^{2/\tau} \leq h(\rho_k) . $$ {#eq:dmet-mass-interval}
*$d$'nin yeri.* $\rho_k \leq d < \rho_{k-1}$ olacak biçimde $k \geq 2$ seçelim. $d < \rho_{k-1} \leq g_{k-1}$ olduğundan $U$ aralığı, $E_{k-1}$ kümesinin en çok bir aralığıyla kesişir. Üç durum vardır.

1. $\rho_k \leq d < g_k$. O zaman $U$, $E_k$ kümesinin en çok bir aralığıyla kesişir. Demek ki $\mu(U) \leq h(\rho_k)$. $h$'nin türevi, $\log\frac1d > \frac\tau2$ olan yerde pozitiftir. Bu, söz konusu bölgenin tamamında geçerlidir, çünkü $\log\frac1d > \log\frac1{g_k} > 2\log n_k > 2\tau$. Demek ki $h(\rho_k) \leq h(d)$.
2. $g_k \leq d < \frac1{32}\rho_{k-1}$. O zaman $U$, $E_k$ kümesinin en çok $1 + \frac d{g_k} \leq \frac{2d}{g_k} = 16dn_k^2$ aralığıyla kesişir. Bunların her biri, içinde bulunduğu $E_{k-1}$ aralığının kütlesinin $\frac1{m_k}$ kadarını taşır. Böylece şu elde edilir:
$$ \mu(U) \leq h(\rho_{k-1})\frac{16dn_k^2}{m_k} \leq h(\rho_{k-1})\frac{32d}{\rho_{k-1}} . $$ {#eq:dmet-mass-middle}
$x = \frac{32d}{\rho_{k-1}} < 1$ ve $x \leq x^{2/\tau}$ ile sağ taraf en çok $(32d)^{2/\tau}\log\frac1{\rho_{k-1}} \leq 32\,h(d)$ olur.
3. $\frac1{32}\rho_{k-1} \leq d < \rho_{k-1}$. O zaman $\mu(U) \leq h(\rho_{k-1}) \leq (32d)^{2/\tau}\log\frac1{\rho_{k-1}} \leq 32\,h(d)$.
:::

Böylece @thm:dmet-jarnik-besicovitch için verilen ispat tamamlanır. İspat boyuttan fazlasını verir: @exr:dmet-exact-order, $h$'deki logaritmayı kullanır.

## Ölçüden boyuta

$W(\psi)$ üzerine olan iki teorem, yani ölçüsü hakkındaki ve boyutu hakkındaki teorem, birbirinden farklı görünür. Beresnevich ve Velani birincinin ikinciyi verdiğini buldu [@beresnevichvelani2006]. $s > 0$ için $\mathcal{H}^s$, $s$ boyutlu Hausdorff ölçüsü olsun (N6, @def:haus-measure).

::: theorem thm:dmet-mass-transference (Beresnevich ve Velani, ispatsız) {lean="none: the proof is not in Mathlib"}
$x_i$, $[0, 1]$ aralığının noktaları olsun, $r_i > 0$ sayıları $0$'a yakınsasın ve $0 < s < 1$ olsun. $[0, 1]$ aralığının hemen hemen her noktasının, $x_i$ çevresindeki $r_i^s$ yarıçaplı aralıkların sonsuz tanesinde bulunduğunu varsayalım. $L$, $[0, 1]$ aralığının, $x_i$ çevresindeki $r_i$ yarıçaplı aralıkların sonsuz tanesinde bulunan noktalarının kümesi olsun. O zaman $\mathcal{H}^s(L) = \infty$ olur.
:::

Bu, doğru üzerindeki **kütle aktarım ilkesi**dir (mass transference principle). $r = q^{-\tau}$ ve $s = \frac2\tau$ ile, daha uzun aralıkların yarıçapı $q^{-2}$ olur ve Dirichlet teoremi varsayımı sağlar. Demek ki $\tau > 2$ için $\mathcal{H}^{2/\tau}(W(\tau)) = \infty$ olur ve @thm:dmet-jarnik-besicovitch teoreminin alt yarısı tek satırda çıkar. Bunu kullanmıyoruz.

::: check chk:dmet-jarnik
1. $W(3)$ ve $W(200)$ kümelerinin boyutunu bulun.
2. Alt yarının ispatı $\tau = 2$ için neden işlemez?
3. Kurulumdaki seçim 3 neden mümkündür?
:::
