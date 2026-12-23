---
title: "Dengeye yakınsama"
source: content/P4-stochastic-processes/02-countable-chains/07-cmc-convergence.md
source_hash: "f041ddce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ergodik teorem tek bir yol boyunca alınan ortalamalar hakkındadır. Yakınsama teoremi, $X_n$'nin büyük olan tek bir andaki dağılımı hakkındadır. P1 bunu sonlu zincirler için bağlaşımla ispatladı (@thm:markov-convergence). Aynı bağlaşım sayılabilir bir kümede de işler. Yeni olan nokta, bağlaşımdaki ikilinin buluşmak zorunda olmasıdır ve sonsuz bir kümede bunun için pozitif kalıcılık gerekir.

## Çarpım zinciri

::: lemma lem:cmc-product-chain (Çarpım zinciri) {lean="none: the proof needs that the return times of an aperiodic state contain all large times, a long number theory argument that is not in Lean yet"}
$P$, $S$ üzerinde indirgenemez ve aperiyodik olsun ve $S \times S$ üzerinde
$$ \tilde P\big((x, y), (x', y')\big) = P(x, x') \, P(y, y') $$
olsun. O zaman $\tilde P$ indirgenemez ve aperiyodiktir. $\pi$, $P$'nin bir durağan dağılımıysa, $(\pi \otimes \pi)(x, y) = \pi(x) \pi(y)$ olmak üzere, $\pi \otimes \pi$, $\tilde P$'nin bir durağan dağılımıdır.
:::

::: proof
$x$, $x'$, $y$ ve $y'$'yü sabitleyin. $\{n \ge 1 : P^n(x', x') > 0\}$ kümesi toplama altında kapalıdır ve en büyük ortak böleni $1$'dir. @lem:markov-aperiodic-power gereğince, bir $n_0$ için, her $n \ge n_0$'ı içerir. $P^r(x, x') > 0$ olan bir $r$ seçin. O zaman $n \ge n_0$ için $P^{r+n}(x, x') \ge P^r(x, x') P^n(x', x') > 0$'dır. Dolayısıyla bütün büyük $m$'ler için $P^m(x, x') > 0$'dır ve aynı biçimde bütün büyük $m$'ler için $P^m(y, y') > 0$'dır. $\tilde P^m((x, y), (x', y')) = P^m(x, x') P^m(y, y')$ olduğundan bu, bütün büyük $m$'ler için pozitiftir. Demek ki $\tilde P$ indirgenemezdir ve bir duruma dönüş zamanları bütün büyük $m$'leri kapsar, dolayısıyla aperiyodiktir. Son olarak
$$ \sum_{x, y} \pi(x) \pi(y) P(x, x') P(y, y') = \pi(x') \pi(y') . $$
:::

$\tilde P$ altında iki koordinat, matrisi $P$ olan bağımsız zincirlerdir. Lemma aperiyodiklik olmadan geçersizdir. Uzunluğu çift sayı olan bir döngü üzerinde $\pm 1$ adım atan yürüyüş için, uzaklıkları tek sayı olan yerlerden başlayan iki kopyanın uzaklığı hep tek sayı kalır ve kopyalar hiç buluşmaz.

## Yakınsama teoremi

::: theorem thm:cmc-convergence (Dengeye yakınsama) {lean="none: the convergence theorem needs recurrence theory and coupling for chains, which Mathlib does not have"}
$P$ indirgenemez, aperiyodik ve pozitif kalıcı olsun ve durağan dağılımı $\pi$ olsun. O zaman her $\mu$ başlangıç dağılımı için
$$ d_{TV}(\mu P^n, \pi) \to 0 \quad \text{şu durumda: } n \to \infty . $$ {#eq:cmc-convergence}
Özel olarak bütün $x, y \in S$ için $P^n(x, y) \to \pi(y)$'dir.
:::

::: proof
$(X_n, Y_n)$, matrisi @lem:cmc-product-chain lemmasındaki $\tilde P$ ve başlangıç dağılımı $\mu \otimes \pi$ olan zincir olsun. O zaman $X$, $\mu$'den başlayan, matrisi $P$ olan bir zincirdir ve $Y$, $\pi$'den başlayan, matrisi $P$ olan bir zincirdir, dolayısıyla her $n$ için $Y_n$'nin dağılımı $\pi$'dir. Lemma gereğince $\tilde P$ indirgenemezdir ve bir durağan dağılımı vardır, dolayısıyla @thm:cmc-positive-recurrence gereğince pozitif kalıcıdır. $T$, $X_n = Y_n$ olan ilk $n$ anı olsun. Bu, sabit tutulan bir $b$ için $(b, b)$ durumuna ulaşma zamanından büyük değildir ve o ulaşma zamanı @prop:cmc-recurrent-closed gereğince hemen hemen kesin olarak sonludur. Dolayısıyla hemen hemen kesin olarak $T < \infty$'dur.

$n < T$ için $Z_n = X_n$ ve $n \ge T$ için $Z_n = Y_n$ olsun. İkilinin $T$'deki güçlü Markov özelliği (@thm:mkv-strong-markov) gereğince $(X_{T+k})_{k \ge 0}$ ve $(Y_{T+k})_{k \ge 0}$ süreçleri, $\mathcal{F}_T$ verildiğinde, aynı $X_T = Y_T$ durumundan başlayan, matrisi $P$ olan zincirlerdir. Dolayısıyla $T$ anında $X$'ten $Y$'ye geçmek dağılımı değiştirmez ve $Z$, $\mu$'den başlayan, matrisi $P$ olan bir zincirdir. Özel olarak $Z_n$'nin dağılımı $\mu P^n$'dir. $\{T \le n\}$ üzerinde $Z_n = Y_n$ olduğundan bağlaşım eşitsizliği (@lem:coupling-inequality) şunu verir:
$$ d_{TV}(\mu P^n, \pi) \le \mathbb{P}(Z_n \ne Y_n) \le \mathbb{P}(T > n) \to 0 . $$
$\mu = \delta_x$ ile $|P^n(x, y) - \pi(y)| \le d_{TV}(\delta_x P^n, \pi)$'dir.
:::

Bu, bir adım fazlasıyla P1'in ispatıdır: sonlu bir kümede ikili, çarpım zinciri sonlu olduğu için buluşur; burada ise çarpım zinciri pozitif kalıcı olduğu için buluşur. Bu tür bağlaşım genellikle Doeblin'e atfedilir [@doeblin1938]. @fig:cmc-coupling içindeki resim onu yansıtılmış yürüyüş için çalıştırır. Teorem hiçbir hız vermez. P1, sonlu bir kümede $C \alpha^n$ hızını buldu. Sayılabilir bir kümede hız $T$'nin kuyruğuna bağlıdır ve onu bu kitabın Bölüm 4'ü inceler.

::: figure fig:cmc-coupling {fig=p4-cmc-coupling width=1.0}
$p = 0.4$ olan yansıtılmış yürüyüş için ispatın bağlaşımı, numpy tohumu $4$ ile. $X$ kopyası $0$'dan, $Y$ kopyası $8$'den başlar. $T = 33$ anında $1$ durumunda ilk kez buluşana kadar bağımsız hareket ederler. $T$'den sonra $Z$ yolu $Y$'yi izler; burada $Y$, $X$ ile birlikte hareket eder.
:::

Pozitif kalıcı olmayan bir zincir için, @thm:cmc-positive-recurrence teoreminin ispatının geçici zincirlerle ilgili kısmı $P^n(x, y) \to 0$ verir. Aynı limit sıfır kalıcı zincirler için de geçerlidir. Bunu burada ispatlamıyoruz ve [@norris1997, Teorem 1.8.5] kaynağına yönlendiriyoruz. @thm:cmc-convergence teoreminin ispatı buraya taşınmaz, çünkü iki sıfır kalıcı zincirin çarpımı geçici olabilir (@exr:cmc-product-walks). @prop:cmc-null-fraction, $P^k(x, y)$'nin $k < n$ üzerinden ortalamalarının $0$'a yakınsadığını söyleyen daha zayıf ifadeyi verir.

::: example ex:cmc-rain-forecast (Bugünün havası ne kadar ileriye etki eder?)
P1, her iki durumlu zincir için $P^n$'yi kapalı bir biçimde buldu; yağmur zinciri için, $\lambda = 1 - a - b \approx 0.3748$ ile,
$$ P^n(x, 1) = \pi(1) + \lambda^n \big(\mathbf{1}_{\{x = 1\}} - \pi(1)\big) . $$
Demek ki yağışlı bir günden üç gün sonra yağmur olasılığı $P^3(1, 1) \approx 0.2424$, kuru bir günden sonra ise $P^3(0, 1) \approx 0.1898$'dir. Yedi gün sonra bunlar $0.2011$ ve $0.2001$'dir ve farkları $\lambda^7 \approx 0.00104$'tür. Bir hafta sonrası için bugünün havası, uzun vadeli $\pi(1) \approx 0.2003$ oranının ötesinde hemen hemen hiçbir şey söylemez. Burada $d_{TV}(\delta_x P^n, \pi) = |P^n(x, 1) - \pi(1)|$'dir ve bu, $\lambda^n$ gibi azalır.
:::

## Periyodik zincirler

Periyodik bir zincir yakınsamaz, ama periyodunun katları boyunca yakınsar. P1, indirgenemez bir zincirin bütün durumlarının periyodunun aynı olduğunu gösterdi (@prop:markov-period-class).

::: proposition prop:cmc-cyclic (Döngüsel sınıflar) {lean="none: the proof rests on the convergence to equilibrium for Markov chains, which is not in Lean yet"}
$P$ indirgenemez olsun ve periyodu $d$ olsun. O zaman $S$, şu özellikteki $C_0, \ldots, C_{d-1}$ kümelerinin ayrık birleşimidir: $C_d = C_0$ olmak üzere, $P(y, z) > 0$ ancak bir $r$ için $y \in C_r$ ve $z \in C_{r+1}$ olduğunda olabilir. $P$ pozitif kalıcıysa ve durağan dağılımı $\pi$ ise her $r$ için $\pi(C_r) = 1/d$'dir ve $y \in C_r$ ve $z \in C_s$ için
$$ P^{nd + j}(y, z) \to d \, \pi(z) \quad \text{şu durumda: } n \to \infty , $$ {#eq:cmc-cyclic}
burada $j \in \{0, \ldots, d - 1\}$ ve $d$ modülüne göre $j \equiv s - r$'dir. Zamanın $d$ modülüne göre öteki kalanları için $P^n(y, z) = 0$'dır.
:::

::: proof
Bir $x$ durumunu sabitleyin ve $C_r$, $d$ modülüne göre $n \equiv r$ olan en az bir $n$ için $P^n(x, y) > 0$ olan $y$ durumlarının kümesi olsun. İndirgenemezlik gereğince her $y$ bir $C_r$'dedir. $P^n(x, y) > 0$ ve $P^{n'}(x, y) > 0$ olsun ve $P^m(y, x) > 0$ olan bir $m$ seçin. O zaman $n + m$ ve $n' + m$, $x$'e dönüş zamanlarıdır, dolayısıyla $d$ ikisini de böler ve $d$ modülüne göre $n \equiv n'$'dür. Demek ki $C_r$ kümeleri ayrıktır. $y \in C_r$ ve $P(y, z) > 0$ ise $z \in C_{r+1}$'dir. Dolayısıyla $C_r$'den başlayan, uzunluğu $\ell$ olan bir yol $C_{r + \ell}$'de biter; bu, son iddiayı ispatlar.

$C_r$ üzerinde $P^d$ matrisi bir geçiş matrisidir, çünkü $y \in C_r$ için $P^d(y, \cdot)$, $C_r$ üzerinde yaşar. Bu matris $C_r$ üzerinde indirgenemezdir, çünkü $P$'nin $y \in C_r$'den $z \in C_r$'ye bir yolunun uzunluğu $d$'ye bölünür. $y$'ye dönüş zamanları, $P$'nin dönüş zamanlarının $d$'ye bölünmüşleridir ve bunların en büyük ortak böleni $1$'dir. Dolayısıyla $P^d$, $C_r$ üzerinde aperiyodiktir. $z \in C_{r+1}$ için $z$'ye bir adımda yalnızca $C_r$'nin durumlarından gidilir, dolayısıyla $\pi(z) = \sum_y \pi(y) P(y, z)$'yi $z \in C_{r+1}$ üzerinden toplamak $\pi(C_{r+1}) = \pi(C_r)$ verir. Dolayısıyla $\pi(C_r) = 1/d$'dir. Aynı biçimde $\pi P^d = \pi$, $C_r$'ye kısıtlanır ve $d \, \pi$, $P^d$'nin $C_r$ üzerinde bir durağan dağılımıdır. @thm:cmc-positive-recurrence ve @thm:cmc-convergence gereğince $w, z \in C_s$ için $P^{nd}(w, z) \to d \, \pi(z)$'dir. $y \in C_r$ için
$$ P^{nd + j}(y, z) = \sum_{w \in C_s} P^j(y, w) \, P^{nd}(w, z) \to d \, \pi(z) , $$
baskın yakınsaklık gereğince geçerlidir, çünkü $\sum_{w \in C_s} P^j(y, w) = 1$'dir.
:::

$C_r$ kümelerine zincirin döngüsel sınıfları deriz. @fig:cmc-cyclic içindeki resim, $\{0, \ldots, 5\}$ üzerinde, $C_0 = \{0, 1\}$, $C_1 = \{2, 3\}$ ve $C_2 = \{4, 5\}$ ile, periyodu $3$ olan bir zinciri gösterir. Geçişleri $P(0, 2) = P(0, 3) = \frac12$, $P(1, 2) = 1$, $P(2, 4) = \frac13$, $P(2, 5) = \frac23$, $P(3, 4) = 1$, $P(4, 0) = P(4, 1) = \frac12$ ve $P(5, 0) = 1$'dir. Durağan dağılımı $\pi = \frac{1}{42}(10, 4, 9, 5, 8, 6)$'dır, dolayısıyla her sınıfın kütlesi $\frac{14}{42} = \frac13$'tür. $P^{3n}(0, 0)$ değerleri $3 \pi(0) = \frac57$'ye yakınsar, ortalamalar ise, @eq:cmc-cesaro sonucunun söylediği gibi, $\pi(0) = \frac{5}{21}$'e yakınsar.

::: figure fig:cmc-cyclic {fig=p4-cmc-cyclic width=1.0 panels=2}
Periyodu $3$ olan bir zincir. (a) Çizgesi: $C_3 = C_0$ olmak üzere, her geçiş $C_r$'den $C_{r+1}$'e gider. (b) $n \le 36$ için $P^n(0, 0)$ değerleri (noktalar), $3$, $n$'yi bölmedikçe $0$'dır ve $3$'ün katlarında $3 \pi(0) = \frac57$'ye (kesikli) yakınsar. Birikimli ortalamaları (eğri) $\pi(0) = \frac{5}{21}$'e (noktalı) yakınsar.
:::

::: check chk:cmc-convergence
1. Yağmur zinciri için $|P^n(0, 1) - \pi(1)| < 10^{-3}$ olan en küçük $n$ kaçtır?
2. @thm:cmc-convergence teoreminin ispatı aperiyodikliği nerede, pozitif kalıcılığı nerede kullanır?
3. @fig:cmc-cyclic içindeki zincir için $P^{3n+1}(0, 4)$'ün ve $P^{3n+2}(0, 4)$'ün limitlerini bulun.
:::
