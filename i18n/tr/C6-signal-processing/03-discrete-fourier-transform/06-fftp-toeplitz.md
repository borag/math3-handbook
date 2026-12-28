---
title: "Toeplitz sistemleri"
source: content/C6-signal-processing/03-discrete-fourier-transform/06-fftp-toeplitz.md
source_hash: "21b0365c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Filtreleme bir matris çarpımıdır, $y = Tx$; burada $T$'nin $j$ satırı ve $k$ sütunundaki elemanı $h[j - k]$'dir. $y$'yi biliyor ve $x$'i arıyorsak bir sistem çözmemiz gerekir. Böyle sistemler, bir filtreyi geri alırken ve bir sinyali geçmişinden öngörürken (Bölüm 4) ortaya çıkar. Yok etme, $N$ bilinmeyen için $N^3$ mertebesinde işleme mal olur. Matrisin yalnızca $2N - 1$ farklı elemanı vardır ve daha iyisini yapabiliriz.

::: definition def:fftp-toeplitz (Toeplitz matrisleri ve dolaşımlı matrisler)
Bir $N \times N$ matrisin satırları ve sütunları $0$'dan $N - 1$'e kadar numaralanır. Bir **Toeplitz matrisi**nin (Toeplitz matrix) elemanları, yalnızca $j - k$'ye bağlı olan $T_{jk} = t[j - k]$ sayılarıdır. Bir **dolaşımlı matris**in (circulant matrix) elemanları, $N$ uzunluğunda bir $c$ sinyali için $C_{jk} = c[(j - k) \bmod N]$ sayılarıdır; $c$, matrisin ilk sütunudur.
:::

::: lean def:fftp-toeplitz
:::

Bir Toeplitz matrisi her köşegen boyunca sabittir. Bir dolaşımlı matriste her sütun, kendinden önceki sütunun çember üzerinde bir yer aşağı kaydırılmışıdır. $N = 3$ için şöyledir:
$$ T = \begin{pmatrix} t[0] & t[-1] & t[-2] \\ t[1] & t[0] & t[-1] \\ t[2] & t[1] & t[0] \end{pmatrix} , \qquad C = \begin{pmatrix} c[0] & c[2] & c[1] \\ c[1] & c[0] & c[2] \\ c[2] & c[1] & c[0] \end{pmatrix} . $$

::: proposition prop:fftp-toeplitz-product (Toeplitz matrisleriyle çarpımlar) {lean="none: this library has only part (a) on circulant matrices, not the product with a Toeplitz matrix"}
(a) İlk sütunu $c$ olan bir dolaşımlı matris $Cx = c \circledast x$ eşitliğini sağlar. Her $k$ için, elemanları $e^{2\pi i jk/N}$, $0 \le j < N$, olan vektör $C$'nin bir özvektörüdür ve özdeğer, $c$'nin dönüşümünün $k$ elemanıdır.

(b) $T$, elemanları $t[j - k]$ olan bir Toeplitz matrisi ve $L \ge 2N - 1$ olsun. $0 \le n < N$ ve $1 \le n < N$ yerlerinde $c[n] = t[n]$ ve $c[L - n] = t[-n]$, öbür yerlerde $0$ alın. O zaman $T$, $c$'nin dolaşımlı matrisinin sol üst $N \times N$ bloğudur ve $Tx$, $c \circledast (x, 0)$'ın ilk $N$ elemanından oluşur.
:::

İspat @exr:fftp-toeplitz-product alıştırmasıdır; (a) ayrıca @prop:fagr-circulant önermesinin bir durumudur. Demek ki özdeğerler saklanırsa $Cx$ çarpımı iki dönüşüme mal olur; $Cz = r$'nin çözümü de öyledir: özdeğerlerle çarpmak yerine onlara bölün. $Tx$ için 2'nin $L \ge 2N - 1$ olan bir kuvvetini alırız. Bir çarpım $N \log N$ mertebesinde işleme mal olur ve matrisi hiç saklamayız.

## Dolaşımlı bir ön koşullandırıcı

$T$ simetrik ve [[positive-definite|pozitif tanımlı]] olsun. Eşlenik gradyan yöntemi her adımda $T$ ile bir çarpım gerektirir. Kaç adım gerekir? @cor:cgm-kappa-bound gereğince küçük bir [[condition-number|koşul sayısı]] yeter. Toeplitz matrisleri için özdeğerleri bir fonksiyondan okuyabiliriz.

$t$, $t[-k] = t[k]$ ve $\sum_k \lvert t[k] \rvert < \infty$ olan gerçek bir sinyal, yani N7'nin [[wiener-algebra|Wiener cebiri]]nin çift bir elemanı olsun. Bunun $\hat t(\omega) = \sum_k t[k]\, e^{-ik\omega}$ dönüşümü gerçek ve süreklidir. $m$ ve $M$ bunun minimumu ve maksimumu, $T_N$ de elemanları $t[j - k]$ olan $N \times N$ Toeplitz matrisi olsun. Kesilmiş sinyal olarak alınan bir $x \in \mathbb{C}^N$ vektörü için şu geçerlidir:
$$ x^* T_N\, x = \sum_{j,k} \overline{x[j]}\, t[j - k]\, x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat t(\omega)\, \lvert \hat x(\omega) \rvert^2 \, d\omega . $$ {#eq:fftp-toeplitz-form}
Bunu görmek için $\hat t$'nin düzgün yakınsayan serisini yerine koyun ve $\frac{1}{2\pi} \int e^{-i\ell\omega} \, d\omega$'nın $\ell = 0$ için 1, öbür tam sayılar için 0 olduğunu kullanın. $\hat t = 1$ için formül, $\lvert \hat x \rvert^2$'nin ortalamasının $\lVert x \rVert^2$ olduğunu söyler. Demek ki integral $m \lVert x \rVert^2$ ile $M \lVert x \rVert^2$ arasındadır. Demek ki @thm:man-courant-fischer gereğince $T_N$'nin bütün özdeğerleri $[m, M]$ içindedir. $\hat t > 0$ ise her $T_N$ pozitif tanımlıdır ve koşul sayısı en çok $\frac Mm$'dir.

Bu büyük olabilir. Strang 1986'da [[preconditioner|ön koşullandırıcı]] olarak, ortadaki köşegenleri $T_N$'ninkilerle aynı olan dolaşımlı matrisi önerdi. Bunun ilk sütunu şudur:
$$ c_N[n] = \begin{cases} t[n] & \text{eğer } 0 \le n \le \frac N2 , \\ t[N - n] & \text{eğer } \frac N2 < n < N . \end{cases} $$ {#eq:fftp-strang}
@alg:pcd-pcg içinde kullanılan, $T$'ye yakın bir $C$ dolaşımlı matrisine **dolaşımlı ön koşullandırıcı** (circulant preconditioner) denir. O zaman her adım $T$ için $L \ge 2N - 1$ uzunluğunda iki, $C$ için $N$ uzunluğunda iki dönüşüme ve birkaç toplama mal olur. Sonraki teorem, Strang'ın matrisinin ne kadar yakın olduğunu söyler.

::: theorem thm:fftp-circulant-preconditioner (Strang'ın ön koşullandırıcısı) {lean="none: Mathlib has no clustering of the eigenvalues of a product of a Toeplitz matrix and the inverse of a circulant one, nor the Wielandt or Weyl bounds in this form"}
$t$ gerçek olsun; $t[-k] = t[k]$, $\sum_k \lvert t[k] \rvert < \infty$ ve her $\omega$ için $\hat t(\omega) > 0$ olsun. $m$ ve $M$, $\hat t$'nin minimumu ve maksimumu olsun. $0 < \varepsilon \le \frac12$ olsun ve $K$'yi şu geçerli olacak kadar büyük seçin:
$$ \sum_{\lvert k \rvert > K} \lvert t[k] \rvert \le \varepsilon m . $$ {#eq:fftp-tail}
O zaman her $N > 2K$ için şunlar geçerlidir:

(a) İlk sütunu @eq:fftp-strang ile verilen $C_N$ dolaşımlı matrisi simetrik ve pozitif tanımlıdır, özdeğerleri $[\frac m2, 2M]$ içindedir.

(b) $C_N^{-1} T_N$'nin bütün özdeğerleri $[\frac{m}{2M}, \frac{2M}{m}]$ içindedir ve bunlardan en çok $2K$ tanesi $[1 - \varepsilon, 1 + \varepsilon]$ dışındadır.

$K$ sayısı $t$'ye ve $\varepsilon$'a bağlıdır, ama $N$'ye bağlı değildir.
:::

::: proof
$m > 0$ olduğundan ve seri yakınsadığından böyle bir $K$ vardır.

(a) Tanım gereği $1 \le n < N$ için $c_N[N - n] = c_N[n]$'dir, dolayısıyla $C_N$ simetriktir. @prop:fftp-toeplitz-product gereğince özdeğerleri $\lambda_j = \sum_n c_N[n]\, e^{-2\pi i jn/N}$'dir. $n > \frac N2$ yerine $n - N$ koyun. O zaman $\lambda_j$, $-\frac N2 < k \le \frac N2$ olan $k$ tam sayıları üzerinden $t[k]\, e^{-2\pi i jk/N}$'lerin toplamı olur. $\hat t(\frac{2\pi j}{N})$'den eksik kalan terimler için $\lvert k \rvert \ge \frac N2 > K$'dir. Demek ki $\lvert \lambda_j - \hat t(\frac{2\pi j}{N}) \rvert \le \varepsilon m \le \frac m2$ ve $\frac m2 \le \lambda_j \le M + \frac m2 \le 2M$'dir.

(b) $d = \lvert j - k \rvert$ olsun. $d \le \frac N2$ ise $T_N$ ile $C_N$'nin elemanları aynıdır. $d > \frac N2$ için $T_N - C_N$ farkının elemanı $t[d] - t[N - d]$'dir. $N > 2K$ olduğundan $N - K > \frac N2$'dir. $T_N - C_N = E + F$ olarak ayırın; burada $F$, $d \ge N - K$ olan elemanları, $E$ ise $\frac N2 < d < N - K$ olanları içerir.

*$F$'nin rankı küçüktür.* $d \ge N - K$ olan bir eleman ilk $K$ satırdan birinde ya da son $K$ satırdan birindedir. Demek ki $F$'nin rankı en çok $2K$'dir.

*$E$ küçüktür.* $j > \frac N2$ ve $N - 1 - j > \frac N2$ birlikte geçerli olamayacağından, bir $j$ satırında $d > \frac N2$ olan elemanların ya hepsi köşegenin solunda ya da hepsi sağındadır. Demek ki $E$'nin bir satırdaki elemanlarının büyüklüklerinin toplamı en çok şudur:
$$ \sum_{N/2 < d < N - K} \big( \lvert t[d] \rvert + \lvert t[N - d] \rvert \big) \le \sum_{k > K} \lvert t[k] \rvert \le \frac{\varepsilon m}{2} , $$
çünkü $d$ ve $N - d$ sayıları $K$'den büyük, birbirinden farklı tam sayılardır. Simetrik bir matrisin bir özdeğeri, satırlardaki büyüklük toplamlarının en büyüğünü aşmaz: özvektörün en büyük elemanının bulunduğu satıra bakın. Demek ki $\lVert E \rVert_2 \le \frac{\varepsilon m}{2}$'dir.

*Sayma.* $R = C_N^{-1/2}$, tersin pozitif karekökü olsun; $\lVert R \rVert_2 \le (\frac m2)^{-1/2}$'dir. $C_N^{-1} T_N = R (R T_N R) R^{-1}$ matrisinin özdeğerleri, $E' = RER$ ve $F' = RFR$ olmak üzere $S = R T_N R = I + E' + F'$ simetrik matrisininkilerdir. O zaman $\lVert E' \rVert_2 \le \frac2m \cdot \frac{\varepsilon m}{2} = \varepsilon$'dur ve $F'$'nün rankı en çok $2K$'dir.

$V$, $S$'nin, özdeğerleri $\lvert \lambda - 1 \rvert > \varepsilon$ koşulunu sağlayan özvektörlerinin gerdiği uzay olsun. $v \ne 0$ olan $v \in V$ için $\lVert (S - I) v \rVert > \varepsilon \lVert v \rVert$'dir. $F'v = 0$ olan $v$ için $\lVert (S - I) v \rVert = \lVert E'v \rVert \le \varepsilon \lVert v \rVert$'dir. Demek ki $V$, $F'$'nün çekirdeğiyle yalnızca $0$'da kesişir ve $\dim V \le \operatorname{rank} F' \le 2K$'dir.

Son olarak, $S$'nin özdeğerleri $\frac{x^* T_N x}{x^* C_N x}$'in değerleridir. $\lVert x \rVert = 1$ için pay $[m, M]$ içinde, payda $[\frac m2, 2M]$ içindedir.
:::

Şimdi @prop:cgm-cluster önermesindeki akıl yürütme adımları sınırlar. $r \le 2K$ olmak üzere $\lambda'_1, \dots, \lambda'_r$, $[1 - \varepsilon, 1 + \varepsilon]$ dışındaki özdeğerler olsun ve şu polinomu alın:
$$ q(\lambda) = (1 - \lambda)^s \prod_{i=1}^{r} \Big( 1 - \frac{\lambda}{\lambda'_i} \Big) , \qquad q(0) = 1 . $$
Bu polinom dıştaki özdeğerlerde $0$'dır. Öbürlerinde $\lvert 1 - \lambda \rvert \le \varepsilon$ ve (b) gereğince $\lvert 1 - \lambda/\lambda'_i \rvert \le \frac{4M}{m}$'dir. Demek ki @eq:cgm-minmax ve @prop:pcd-pcg gereğince $2K + s$ adım sonraki hata, $\lVert e \rVert_{T_N}$ normunda, ilk hatanın en çok
$$ \Big( \frac{4M}{m} \Big)^{2K} \varepsilon^s $$ {#eq:fftp-steps}
katıdır. Sabit tutulan bir doğruluk için adım sayısı $N$'ye bağlı değildir. O zaman çözümün bütünü $N \log N$ mertebesinde işleme mal olur.

::: example ex:fftp-toeplitz-system ($0.9^{\lvert j-k \rvert}$ elemanları)
$\rho = 0.9$ ile $t[k] = \rho^{\lvert k \rvert}$ olsun. İki geometrik seri $\hat t(\omega) = \frac{1 - \rho^2}{1 - 2\rho \cos \omega + \rho^2}$ verir; minimumu $m = \frac{1 - \rho}{1 + \rho} = \frac{1}{19}$, maksimumu $M = 19$'dur. Demek ki koşul sayısı her $N$ için $361$'in altındadır. $N = 1024$ için $360.7$'dir.

Strang'ın matrisi ve $\varepsilon = 0.01$ ile, $N = 256$ için de $N = 1024$ için de tam olarak 2 özdeğer $[0.99, 1.01]$ dışındadır. Bunlar $\frac{10}{19} = 0.5263$'e ve $10$'a yakındır. İspat burada cömerttir: @eq:fftp-tail $K = 100$ gerektirir ve dolayısıyla teorem 200'e izin verir.

$b = (1, \dots, 1)$ ile $T_N x = b$'yi, artık $b$'nin $10^{-10}$ katı olana kadar çözüyoruz. Çözüm iki uçta $\frac{10}{19}$, bunların arasında $\frac{1}{19}$'dur.

| $N$ | 64 | 256 | 1024 |
| --- | --- | --- | --- |
| ön koşullandırıcı olmadan adımlar | 40 | 92 | 144 |
| Strang'ın matrisiyle adımlar | 3 | 3 | 2 |

Birinci satır, makinenizin yuvarlamasına göre biraz değişebilir. Rastgele sayılardan oluşan bir sağ taraf ve $N = 1024$ için sayılar yaklaşık $201$ ve $3$'tür. @fig:fftp-eigenvalues özdeğerleri önce ve sonra gösterir.
:::

::: figure fig:fftp-eigenvalues {fig=c6-fftp-eigenvalues width=1}
$t[k] = 0.9^{\lvert k \rvert}$ için özdeğerler, her biri logaritmik bir eksen üzerinde bir işaret olarak. Her $N$ için üst satır (içi boş çemberler) $T_N$'ye, alt satır (dolu noktalar) $C_N^{-1} T_N$'ye aittir. İki dolu nokta 1'den (noktalı doğru) ayrı, $0.526$'da ve $10$'da durur ve yerleri $N$ ile değişmez.
:::

Teorem, çemberin bütünü üzerinde $\hat t > 0$ olmasını gerektirir. $\hat t$'nin bir sıfırı varsa $T_N$'nin koşul sayıları $N$ ile büyür ve $C_N$ tekil olabilir. $t$'nin azalması da önemlidir: @eq:fftp-strang $T_N$'nin köşelerini atar ve bunlar küçük olmalıdır.

::: remark rem:fftp-other-preconditioners (Başka bir seçim)
T. F. Chan, Frobenius normunda $T_N$'ye en yakın olan dolaşımlı matrisi önerdi [@chan1988]. Bunun ilk sütunu $\frac{(N - n)\, t[n] + n\, t[n - N]}{N}$'dir ve $T_N$ pozitif tanımlı olduğunda bu matris de pozitif tanımlıdır.
:::

::: check chk:fftp-toeplitz
1. Her dolaşımlı matris bir Toeplitz matrisi midir? İki dolaşımlı matrisin çarpımı dolaşımlı mıdır?
2. $t[0] = 2$, $t[\pm 1] = -1$ ve öbür bütün $t[k] = 0$ olsun. $\hat t$'yi bulun. @thm:fftp-circulant-preconditioner teoreminin hangi varsayımı bozulur ve $N \ge 3$ için $C_N \cdot (1, \dots, 1)$ nedir?
3. $t$ teoremdeki gibi ve $\lvert k \rvert > K$ için $t[k] = 0$ olsun. $N > 2K$ için $C_N^{-1} T_N$'nin kaç özdeğeri 1'den farklı olabilir?
:::
