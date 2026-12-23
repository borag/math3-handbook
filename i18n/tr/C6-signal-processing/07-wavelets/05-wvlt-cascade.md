---
title: "Bir filtreden bir fonksiyona"
source: content/C6-signal-processing/07-wavelets/05-wvlt-cascade.md
source_hash: "241c86c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buraya kadar ölçekleme fonksiyonu önce geldi ve filtreyi verdi. Yeni dalgacıkların kuruluşu için öbür yoldan gidiyoruz. Bir $h$ filtresi verilmiş olsun. @eq:wvlt-refinement denklemini sağlayan bir $\varphi$ arıyoruz. @eq:wvlt-refinement-hat eşitliğini tekrar tekrar kullanırsak şunu elde ederiz:
$$ \hat\varphi(\xi) = m_0\Big( \frac{2\pi\xi}{2} \Big) \, m_0\Big( \frac{2\pi\xi}{4} \Big) \cdots m_0\Big( \frac{2\pi\xi}{2^n} \Big) \, \hat\varphi\Big( \frac{\xi}{2^n} \Big) . $$ {#eq:wvlt-iterate}
$n \to \infty$ için son çarpan $\hat\varphi(0)$'a yakınsar. Demek ki filtre $\hat\varphi$'yi, bu sabit dışında, sonsuz bir çarpım olarak belirler.

::: theorem thm:wvlt-cohen (Filtreden ölçekleme fonksiyonuna) {lean="none: Cohen's condition needs the infinite product of the filter response and its convergence in L^2 of the line, which Mathlib does not have"}
$h[n]$, $N_1 \le n \le N_2$ dışında $0$ olsun, $\sum_n h[n] = \sqrt2$ olsun ve $h$ bir eşlenik ayna filtresi olsun. $|\omega| \le \frac\pi2$ için $m_0(\omega) \ne 0$ olduğunu varsayalım. O zaman
$$ \Phi(\xi) = \prod_{j=1}^\infty m_0\Big( \frac{2\pi\xi}{2^j} \Big) $$ {#eq:wvlt-product}
çarpımı her $\xi$ için yakınsar ve $[N_1, N_2]$ dışında $0$ olan bir $\varphi \in L^2(\mathbb{R})$ fonksiyonunun dönüşümüdür. Bu $\varphi$, filtresi $h$ olan bir çok çözünürlüklü analizin ölçekleme fonksiyonudur.
:::

::: proof
*Adım 1: çarpım yakınsar.* $m_0$ fonksiyonu, $m_0(0) = 1$ olan bir trigonometrik polinomdur, dolayısıyla $|m_0(\omega) - 1| \le C|\omega|$'dır. Demek ki $\sum_j |m_0(2\pi\xi/2^j) - 1|$, sınırlı bir kümedeki $\xi$'ler için düzgün yakınsar. Demek ki $\Phi$ süreklidir ve ancak çarpanlardan biri $0$ ise $\Phi(\xi) = 0$'dır. @eq:wvlt-cmf gereğince $|m_0| \le 1$'dir, dolayısıyla $|\Phi| \le 1$'dir.

*Adım 2: sonlu çarpımlar.* $|\xi| \le 2^{n - 1}$ için $\Phi_n(\xi) = \prod_{j=1}^n m_0(2\pi\xi/2^j)$, başka yerlerde $\Phi_n(\xi) = 0$ olsun. Tümevarımla şunu gösteriyoruz:
$$ \int_{\mathbb{R}} |\Phi_n(\xi)|^2 \, e^{-2\pi i k\xi} \, d\xi = \begin{cases} 1 & k = 0 , \\ 0 & k \ne 0 , \end{cases} \qquad k \in \mathbb{Z} . $$ {#eq:wvlt-finite-products}
$n = 0$ için $\Phi_0$ fonksiyonu $[-\frac12, \frac12]$'nin gösterge fonksiyonudur ve iddia açıktır. $n \ge 1$ olsun. $j < n$ olan çarpanların ve üstel fonksiyonun $\xi$'deki periyodu $2^{n - 1}$'dir. $\xi$, $2^{n - 1}$ kadar arttığında son çarpanın argümanı $\pi$ kadar artar. $2^n$ uzunluğundaki aralığı $2^{n - 1}$ uzunluğunda iki aralığa keser ve toplarız. @eq:wvlt-cmf gereğince son çarpanların toplamı $1$'dir ve geriye $n - 1$ için olan integral kalır.

*Adım 3: limit.* Adım 1 gereğince her $\xi$ için $\Phi_n(\xi) \to \Phi(\xi)$'dir. Fatou lemması ve $k = 0$ ile @eq:wvlt-finite-products, $\int |\Phi|^2 \le 1$ verir. Demek ki $\Phi$, bir $\varphi \in L^2(\mathbb{R})$ fonksiyonunun dönüşümüdür. Şimdi sıfırlar üzerindeki varsayımı kullanıyoruz. $|\eta| \le \frac12$ için bütün $2\pi\eta/2^j$ noktaları $[-\frac\pi2, \frac\pi2]$ içindedir, dolayısıyla $\Phi(\eta) \ne 0$'dır. Süreklilik gereğince, $|\eta| \le \frac12$ için $|\Phi(\eta)| \ge c$ olan bir $c > 0$ vardır. $|\xi| \le 2^{n - 1}$ için $\Phi(\xi) = \Phi_n(\xi) \, \Phi(2^{-n} \xi)$'dir ve bu nedenle şu geçerlidir:
$$ |\Phi_n(\xi)| \le \frac1c \, |\Phi(\xi)| \qquad \text{hepsi için: } \xi \text{ ve } n . $$ {#eq:wvlt-domination}
Demek ki $\frac{1}{c^2} |\Phi|^2$, bütün $|\Phi_n|^2$'ler için integrallenebilir bir sınırdır. Baskın yakınsaklık gereğince @eq:wvlt-finite-products, $\Phi$ için de geçerlidir. Plancherel teoremi gereğince $\langle \varphi, \varphi(\cdot - k) \rangle$, $k = 0$ için $1$ ve $k \ne 0$ için $0$'dır, dolayısıyla $\varphi$'nin ötelemeleri ortonormaldir.

*Adım 4: destek.* Kesilmemiş $\prod_{j=1}^n m_0(2\pi\xi/2^j)$ çarpımı, sonlu bir $\sum_q w_q \, e^{-2\pi i q\xi}$ toplamıdır. Burada $q$, $N_1 \le n_j \le N_2$ tam sayılarıyla $\sum_{j=1}^n n_j 2^{-j}$ toplamlarını dolaşır. Demek ki $q$, $(1 - 2^{-n}) N_1$ ile $(1 - 2^{-n}) N_2$ arasındadır. $u$, $[N_1, N_2]$'nin bir komşuluğunda $0$ olan, kompakt destekli pürüzsüz bir fonksiyon olsun. Çarpımın büyüklüğü en çok $1$'dir ve çarpım $\Phi$'ye yakınsar; $\hat u$ ise integrallenebilirdir. @thm:ftr-inversion ve baskın yakınsaklık gereğince
$$ \int_{\mathbb{R}} \varphi(x) \, u(x) \, dx = \int_{\mathbb{R}} \Phi(\xi) \, \hat u(-\xi) \, d\xi = \lim_{n \to \infty} \sum_q w_q \, u(q) = 0 , $$ {#eq:wvlt-support}
çünkü büyük $n$ için bütün $q$ noktaları $u = 0$ olan komşuluktadır. Demek ki $[N_1, N_2]$ dışında hemen her yerde $\varphi = 0$'dır.

*Adım 5: son.* @eq:wvlt-product eşitliğinden $\Phi(\xi) = m_0(\pi\xi) \, \Phi(\frac\xi2)$ çıkar. Bu, $\varphi$ için inceltme denklemidir. $L^2$'de sınırlı destekli bir fonksiyon $L^1$'dedir ve $\hat\varphi(0) = \Phi(0) = 1$'dir. Demek ki @prop:wvlt-refinement önermesinin 3. maddesi çok çözünürlüklü analizi verir.
:::

O zaman @eq:wvlt-psi içindeki $\psi$ dalgacığı $\varphi(2x - n)$ fonksiyonlarının sonlu bir toplamıdır, dolayısıyla onun da desteği sınırlıdır. Bir bilgisayardaki birkaç sayı $L^2(\mathbb{R})$'nin bir ortonormal tabanını verir.

$m_0$'ın sıfırları üzerindeki varsayım atılamaz.

::: example ex:wvlt-stretched (Başarısız olan bir filtre)
$h[0] = h[3] = \frac{1}{\sqrt2}$ ve öbür bütün katsayılar $0$ olsun. O zaman $m_0(\omega) = \frac12 (1 + e^{-3i\omega})$'dır ve şu geçerlidir:
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = \cos^2 \tfrac{3\omega}{2} + \sin^2 \tfrac{3\omega}{2} = 1 . $$
Demek ki $h$, toplamı $\sqrt2$ olan bir eşlenik ayna filtresidir ve bir filtre bankası olarak kusursuz çalışır. $m_0$'ı, Haar'ınkinin $3\omega$ noktasındaki değeridir. Demek ki çarpım $\Phi(\xi) = \hat{\mathbf{1}}_{[0, 1)}(3\xi)$'dir ve şu geçerlidir:
$$ \varphi = \tfrac13 \, \mathbf{1}_{[0, 3)} . $$ {#eq:wvlt-stretched}
Burada $\lVert \varphi \rVert^2 = \frac13$'tür ve ötelemeler örtüşür: $\langle \varphi, \varphi(\cdot - 1) \rangle = \frac29$ ve $\langle \varphi, \varphi(\cdot - 2) \rangle = \frac19$. Ortogonal değildirler. Teorem uygulanamaz, çünkü $m_0(\frac\pi3) = 0$'dır (@fig:wvlt-cohen).
:::

::: figure fig:wvlt-cohen {fig=c6-wvlt-cohen width=0.95}
Solda: $\frac{1}{\sqrt2}(1, 0, 0, 1)$ filtresi için (düz çizgi) ve Haar için (kesikli çizgi) $[-\pi, \pi]$ üzerinde $|m_0|^2$. Düz çizginin $\pm\frac\pi3$'te, işaretlenmiş $[-\frac\pi2, \frac\pi2]$ aralığının içinde, sıfırları vardır. Sağda: birinci filtrenin $\varphi = \frac13 \mathbf{1}_{[0, 3)}$ fonksiyonu ve ilk ötelemesi. Uzunluğu $2$ olan bir aralıkta örtüşürler.
:::

$[-\frac\pi2, \frac\pi2]$ üzerindeki koşul yeterlidir; Cohen, gerekli de olan bir koşul buldu. Toplamı $\sqrt2$ olan sonlu bir eşlenik ayna filtresi alın. $\varphi$'nin ötelemeleri ancak ve ancak şu üç özelliği olan kompakt bir $K$ kümesi varsa ortonormaldir. $K$, $0$'ın bir komşuluğunu içerir, $2\pi\mathbb{Z}$ ile ötelemeleri $\mathbb{R}$'yi örter ve yalnızca sıfır ölçülü bir kümede örtüşür ve her $\omega \in K$ ve $j \ge 1$ için $m_0(2^{-j} \omega) \ne 0$'dır. Bunu ispatsız ifade ediyoruz [@cohen1990; @daubechies1992, Bölüm 6]. Teoremde $K = [-\pi, \pi]$'dir.

## Fonksiyonu çizmek

Bu bölümün fonksiyonlarının formülleri yoktur, ama değerlerini bütün $k 2^{-n}$ noktalarında hesaplayabiliriz. İnceltme denklemi, adımı $2^{-s - 1}$ olan ızgaradaki değerleri, adımı $2^{-s}$ olan ızgaradakilerden verir. Buna **kaskat algoritması** (cascade algorithm) denir.

::: algorithm alg:wvlt-cascade (Kaskat)
1. girdi: toplamı $\sqrt2$ olan gerçek bir $h[0], \dots, h[L - 1]$ filtresi, tam sayılara ait bir $v$ listesi ve bir $n$ adım sayısı
2. $s = 0, \dots, n - 1$ için $v$ yerine $v'[k] = \sqrt2 \sum_{l=0}^{L-1} h[l] \, v[k - 2^s l]$ listesini koyun; burada $v$, aralığının dışında $0$'dır
3. çıktı: $k 2^{-n}$'deki değerin yerini tutan $v[k]$
:::

```go file=examples/C6/wavelet/wavelet.go region=cascade

// Cascade replaces the list v, which belongs to the integers, by the list
// that belongs to the points k/2^n.
func Cascade(h, v []float64, n int) []float64 {
    for s := range n {
        w := make([]float64, len(v)+(len(h)-1)<<s)
        for l, c := range h {
            for k, y := range v {
                w[k+l<<s] += math.Sqrt2 * c * y
            }
        }
        v = w
    }
    return v
}

```

Başlamanın iki yolu vardır. $v[k] = \varphi(k)$ ve $\varphi$ sürekliyse bütün değerler kesindir, çünkü 2. adım, $k 2^{-s-1}$ noktalarındaki @eq:wvlt-refinement denklemidir. $v = (1)$ ise başlangıç $\mathbf{1}_{[0, 1)}$ kutusudur ve $n$ adımdan sonra, basamaklarının uzunluğu $2^{-n}$ olan bir basamak fonksiyonu elde ederiz. O zaman listenin dönüşümü $2^n \prod_{s=0}^{n-1} m_0(2^s \omega)$'dır. @eq:wvlt-synthesis-hat gereğince, $a_0 = \delta$ ve $d_0 = d_1 = \dots = 0$'dan başlayan @eq:wvlt-up dönüş yolu, dönüşümü $2^{n/2} \prod_{s=0}^{n-1} m_0(2^s \omega)$ olan bir $a_n$ verir, dolayısıyla $v = 2^{n/2} a_n$'dir. Şimdi $h$, @thm:wvlt-cohen teoremindeki gibi olsun, dolayısıyla $\varphi$'nin ötelemeleri ortonormal olsun. O zaman $\varphi$'nin kendisinin $a_0$ ve $d_j$ katsayıları bunlardır. Demek ki $n$ adımdan sonra şu geçerlidir:
$$ v[k] = 2^{n/2} \langle \varphi_{n, k}, \varphi \rangle = \int_{\mathbb{R}} \varphi(y) \, \varphi\big( 2^{-n} (k + y) \big) \, dy . $$ {#eq:wvlt-cascade-value}
$\int \varphi = 1$ olduğundan bu, $\varphi$'nin $k 2^{-n}$ yakınındaki değerlerinin bir ortalamasıdır. $\varphi$ ayrıca sürekliyse basamaklar ona düzgün yakınsar, çünkü $\varphi$'nin desteği sınırlıdır ve bu nedenle $\varphi$ düzgün süreklidir. @ex:wvlt-stretched örneğindeki uzatılmış filtre için ötelemeler ortonormal değildir ve basamaklar $\varphi$'ye bu biçimde yakınsamaz.

::: example ex:wvlt-cascade-four (Dört katsayı için kaskat)
@eq:wvlt-four filtresi için $\varphi$, $[0, 3]$ üzerinde yaşar. Sürekliyse $\varphi(0) = \varphi(3) = 0$'dır ve @eq:wvlt-refinement, $x = 1$ ve $x = 2$'de şöyledir:
$$ \varphi(1) = \sqrt2 \, \big( h[0] \varphi(2) + h[1] \varphi(1) \big) , \qquad \varphi(2) = \sqrt2 \, \big( h[2] \varphi(2) + h[3] \varphi(1) \big) . $$
İki denklem de $\varphi(2) = (\sqrt3 - 2) \, \varphi(1)$ olduğunu söyler. @eq:wvlt-orthonormal ve $\hat\varphi(0) = 1$ gereğince $k \ne 0$ tam sayıları için $\hat\varphi(k) = 0$'dır, dolayısıyla @prop:psum-periodization-coefficients gereğince $\sum_k \varphi(x - k)$ fonksiyonu sabittir ve bir periyot üzerinden integrali $1$'dir. Demek ki $\varphi(1) + \varphi(2) = 1$'dir ve şu geçerlidir:
$$ \varphi(1) = \frac{1 + \sqrt3}{2} = 1.3660 , \qquad \varphi(2) = \frac{1 - \sqrt3}{2} = -0.3660 . $$ {#eq:wvlt-integers}
Bir adım $\varphi(\frac12) = 0.9330$, $\varphi(\frac32) = 0$ ve $\varphi(\frac52) = 0.0670$ verir. Bu değerlerden başlayınca kaskat kesindir. $v = (1)$'den başlayınca en büyük hata $6$ adımdan sonra $0.193$, $12$ adımdan sonra $0.0205$'tir. @fig:wvlt-cascade ilk altı adımı gösterir.
:::

::: figure fig:wvlt-cascade {fig=c6-wvlt-cascade width=0.95}
@eq:wvlt-four filtresi için, $\mathbf{1}_{[0, 1)}$ kutusundan başlatılan kaskatın altı adımı. Her adım basamakların uzunluğunu yarıya indirir ve integral $1$ kalır. İnce eğri, tam sayılardaki değerlerinden hesaplanan $\varphi$'dir.
:::

::: check chk:wvlt-cascade
1. Haar için @eq:wvlt-product çarpımını kutunun inceltme denkleminden hesaplayın.
2. $0 \le n \le 5$ dışında $h[n] = 0$ olan bir filtre için $\varphi$ ve $\psi$ hangi aralık üzerinde yaşar?
3. $v = (1)$'den başlayan kaskat, @ex:wvlt-stretched örneğindeki filtre için bir adımdan sonra ne verir?
:::
