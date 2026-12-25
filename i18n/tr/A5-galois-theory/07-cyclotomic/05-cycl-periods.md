---
title: Gauss periyotları ve 17 kenarlı çokgen
source: content/A5-galois-theory/07-cyclotomic/05-cycl-periods.md
source_hash: "becc728d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\zeta_7)$ cisminin alt cisimleri, köklerin bir alt grup üzerinden alınan toplamlarıyla üretilmişti. Gauss bu tür toplamları her $p$ asalı için kullandı ve onlara periyot adını verdi. Periyotlar, $\mathbb{Q}(\zeta_p)$ cisminin her alt cismi için bir üreteç ve onun minimal polinomunu verir.

## Periyotlar

$p$ tek sayı olan bir asal olsun ve $\zeta = \zeta_p$ alalım. @thm:cycl-galois-group aracılığıyla $a \in (\mathbb{Z}/p\mathbb{Z})^\times$ elemanını $\sigma_a$ ile özdeşleştiririz. Bu grup $p - 1$ mertebeli devirli bir gruptur, bu yüzden $p - 1$'in her $f$ böleni için mertebesi $f$ olan tek bir $H$ alt grubu vardır.

::: definition def:cycl-gauss-period (Gauss periyodu)
$f \mid p - 1$ olsun ve $H$, $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun mertebesi $f$ olan alt grubu olsun. $p$ ile aralarında asal olan bir $a$ için, $a$ üzerinden geçen $f$ uzunluklu **Gauss periyodu** (Gauss period) şudur:
$$ \eta_a = \sum_{h \in H} \zeta^{ah} . $$
:::

::: lean def:cycl-gauss-period
:::

$\eta_a$ periyodu yalnızca $aH$ yan kümesine bağlıdır. $p$ modülünde bir $g$ üreteci ve $e = (p - 1)/f$ ile alt grup $H = \langle g^e\rangle$ olur ve yan kümeler $0 \leq i < e$ için $g^iH$ kümeleridir. Demek ki $f$ uzunluklu $e$ tane periyot vardır ve toplamları $\zeta + \zeta^2 + \dots + \zeta^{p-1} = -1$ olur. $p = 7$ ve $f = 3$ için iki periyot @sec:cycl-galois kısmındaki $\eta$ ve $\eta'$ sayılarıdır. $f = 2$ için ise periyotlar üç $2\cos(2\pi k/7)$ sayısıdır.

::: proposition prop:cycl-periods-fixed (Periyotlar alt cisimleri üretir) {lean="none: the statement needs the action of the Galois group on the Gauss periods, which is long and left to a later pass"}
$f \mid p - 1$ ve $e = (p - 1)/f$ olsun, $H$ de mertebesi $f$ olan alt grup olsun.

1. $f$ uzunluklu $e$ periyot birbirinden farklıdır ve $\sigma_b(\eta_a) = \eta_{ab}$ olur.
2. $H$'nin sabit cismi $\mathbb{Q}(\eta_1)$ cismidir ve bu cismin $\mathbb{Q}$ üzerindeki derecesi $e$'dir.
3. $\eta_1$'in minimal polinomu, $e$ tane $aH$ yan kümesi üzerinden $x - \eta_a$ çarpanlarının çarpımıdır ve tam sayı katsayılıdır.
:::

::: proof
$\zeta, \zeta^2, \dots, \zeta^{p-1}$ sayıları $\mathbb{Q}(\zeta)$ cisminin $\mathbb{Q}$ üzerinde bir tabanını oluşturur. Bunların sayısı $p - 1 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$ kadardır ve $1 = -(\zeta + \dots + \zeta^{p-1})$ olduğundan cismi gererler.

1. Farklı yan kümelerin periyotları, ayrık taban vektörü kümeleri üzerindeki toplamlardır, bu yüzden farklıdır. Ayrıca $\sigma_b(\eta_a) = \sum_h \zeta^{bah} = \eta_{ab}$ olur.
2. Madde 1'den $\sigma_b(\eta_1) = \eta_b$ olur ve bu, ancak ve ancak $bH = H$, yani $b \in H$ ise $\eta_1$'e eşittir. Demek ki $H$, $\mathbb{Q}(\eta_1)$ cismini sabit bırakan bütün $\sigma$'ların grubudur. @thm:ftgt-fundamental gereğince $\mathbb{Q}(\eta_1)$, $H$'nin sabit cismidir ve derecesi $[G : H] = e$'dir.
3. $\eta_1$'in $G$ altındaki yörüngesi $e$ periyodun kümesidir, bu yüzden @prop:ftgt-orbit-minpoly önermesi minimal polinomu verir. Katsayıları rasyoneldir ve $\mathbb{Z}[\zeta]$ içindedir. $\mathbb{Z}[\zeta]$'nin bir elemanı yukarıdaki tabanda tam sayı koordinatlara sahiptir. Rasyonel bir $r$ sayısının koordinatları $-r, \dots, -r$ olur, bu yüzden $r \in \mathbb{Z}$ bulunur.
:::

Bu önerme bir algoritmadır. Bir $g$ üreteci seçin, her yan küme üzerinde $\zeta$ kuvvetlerini sayısal olarak toplayın ve $\prod (x - \eta_a)$ çarpımının katsayılarını en yakın tam sayıya yuvarlayın.

::: algorithm alg:cycl-periods (Gauss periyotları ve polinomları)
1. $g \gets$ $p$ modülünde bir üreteç ve $e \gets (p - 1)/f$
2. $j = 0, \dots, e - 1$ için: $\theta_j \gets \sum_{k=0}^{f-1} \exp(2\pi i\, g^{j + ek}/p)$
3. $\prod_j (x - \theta_j)$ çarpımını açın ve her katsayıyı en yakın tam sayıya yuvarlayın
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=periods
// Periods returns the Gauss periods of length f for the prime p, where f
// divides p - 1. With g a generator mod p and e = (p-1)/f, the i-th period
// is the sum of zeta^(g^(i + e k)) for k = 0, ..., f-1, with zeta the root
// exp(2 pi i/p). The e periods are the sums over the cosets of the
// subgroup of order f.
func Periods(p, f int) []complex128 {
    e := (p - 1) / f
    g := PrimitiveRootMod(p)
    pow := make([]int, p-1) // pow[k] = g^k mod p
    pow[0] = 1
    for k := 1; k < p-1; k++ {
        pow[k] = pow[k-1] * g % p
    }
    eta := make([]complex128, e)
    for i := 0; i < e; i++ {
        for k := 0; k < f; k++ {
            a := float64(pow[i+e*k])
            eta[i] += cmplx.Exp(complex(0, 2*math.Pi*a/float64(p)))
        }
    }
    return eta
}

// PeriodPolynomial returns the coefficients, constant term first, of the
// product of x - eta over the periods eta of length f for p. The Galois
// group permutes the periods, so the coefficients are integers; the
// function rounds the floating values to the nearest integer.
func PeriodPolynomial(p, f int) []int64 {
    c := []complex128{1}
    for _, eta := range Periods(p, f) {
        d := make([]complex128, len(c)+1)
        for i, a := range c {
            d[i+1] += a     // x times a x^i
            d[i] -= eta * a // -eta times a x^i
        }
        c = d
    }
    out := make([]int64, len(c))
    for i, a := range c {
        out[i] = int64(math.Round(real(a)))
    }
    return out
}
```

`TestPeriods` testi, $p = 5$ için $x^2 + x - 1$ polinomunu, $p = 7$ için $x^2 + x + 2$ ve $x^3 + x^2 - 2x - 1$ polinomlarını, $p = 13$ için $x^2 + x - 3$ polinomunu bulur. Kübik polinom @prop:rcc-heptagon önermesindeki polinomdur.

## 17 asalı

$p = 17$ için grup 16 mertebeli devirlidir ve 3 ile üretilir. Alt grupları bir zincir oluşturur: 16, 8, 4, 2 ve 1 mertebelerinin her birinden bir tane vardır ve her biri bir öncekinde 2 indeksine sahiptir. Sabit cisimleri, $\mathbb{Q}$'dan $\mathbb{Q}(\zeta_{17})$'ye uzanan ikinci dereceden adımlardan oluşan bir zincir verir (@fig:cycl-zeta17-chain).

::: figure fig:cycl-zeta17-chain {fig=a5-cycl-zeta17-chain width=0.95}
$(\mathbb{Z}/17\mathbb{Z})^\times$ grubunun alt grupları (solda) ve $\mathbb{Q}(\zeta_{17})$ cisminin alt cisimleri (sağda). Her alt grup elemanlarıyla, her cisim bir üreteçle gösterilmiştir: 8, 4 ve 2 uzunluklu $\eta_0$, $\xi_0$ ve $\lambda_0 = 2\cos(2\pi/17)$ periyotları. Her adımın indeksi 2, derecesi 2'dir.
:::

Periyotları uzunluğa göre adlandırın ve $g = 3$ üreteciyle $g^jH$ yan kümelerine göre numaralandırın. Böylece bu kısımda $\eta_0$, @def:cycl-gauss-period tanımında $\eta_1$ diye yazılan, 1 üzerinden geçen periyottur ve $\eta_1$, 3 üzerinden geçen periyottur. Mertebesi 8 olan alt grup, karelerin kümesi olan $\{1, 2, 4, 8, 9, 13, 15, 16\}$'dır. Periyotları, karelerin üzerindeki toplam olan $\eta_0$ ile diğer sekiz eleman üzerindeki toplam olan $\eta_1$'dir. Mertebesi 4 olan alt grup $\{1, 4, 13, 16\}$ kümesidir ve dört periyodu şunlardır:
$$ \xi_0 = \zeta + \zeta^4 + \zeta^{13} + \zeta^{16}, \quad \xi_1 = \zeta^3 + \zeta^5 + \zeta^{12} + \zeta^{14}, \quad \xi_2 = \zeta^2 + \zeta^8 + \zeta^9 + \zeta^{15}, \quad \xi_3 = \zeta^6 + \zeta^7 + \zeta^{10} + \zeta^{11} . $$
Mertebesi 2 olan alt grup $\{1, 16\}$ kümesidir ve periyotları $\zeta^a + \zeta^{-a} = 2\cos(2\pi a/17)$ sayılarıdır. $\lambda_0 = \zeta + \zeta^{16}$ ve $\lambda_4 = \zeta^4 + \zeta^{13}$ yazın. @fig:cycl-periods-17 içindeki resim kökleri bu gruplamalara göre renklendirir.

::: figure fig:cycl-periods-17 {fig=a5-cycl-periods-17 width=0.95}
$\zeta = e^{2\pi i/17}$ için on altı $\zeta^a$ kökü, onları içeren periyotlara göre renklendirilmiş. Solda: 8 uzunluklu iki periyot, kareler ve diğerleri. Ortada: 4 uzunluklu dört periyot. Sağda: 2 uzunluklu sekiz periyot, yani $\zeta^a, \zeta^{-a}$ çiftleri. Her gruplama bir öncekini inceltir.
:::

::: proposition prop:cycl-periods-17 (17 asalının periyotları ve ikinci dereceden adımlar) {lean="none: the statement is a computation with the Gauss periods of 17, which is left to a later pass"}
Yukarıdaki adlarla:

1. $\eta_0$ ve $\eta_1$, $x^2 + x - 4$ polinomunun kökleridir;
2. $\xi_0$ ve $\xi_2$, $x^2 - \eta_0x - 1$ polinomunun kökleridir; $\xi_1$ ve $\xi_3$ ise $x^2 - \eta_1x - 1$ polinomunun kökleridir;
3. $\lambda_0$ ve $\lambda_4$, $x^2 - \xi_0x + \xi_1$ polinomunun kökleridir;
4. $\zeta$, $x^2 - \lambda_0x + 1$ polinomunun bir köküdür.
:::

::: proof
Her maddede iki kökün toplamını ve çarpımını hesaplarız.

1. $\eta_0 + \eta_1 = -1$ olur. $\eta_0\eta_1$ çarpımı, $a$ bir kare ve $b$ kare olmayan $\zeta^{a + b}$ terimlerinin 64 terimlik bir toplamıdır. $-1 = 4^2$ bir kare olduğundan $a + b \neq 0$ olur. $(a, b)$ ikilisini bir $s$ karesiyle çarpmak, $\zeta^c$ teriminin sayısının $c$ ve $sc$ için aynı olduğunu gösterir. $c = 1$ için ikililer $(4, 14)$, $(8, 10)$, $(13, 5)$ ve $(15, 3)$'tür, yani her $c$ karesi 4 kez görünür. Diğer 32 terim kare olmayan sekiz eleman üzerine eşit dağılır. Böylece $\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$ olur.
2. İki yan küme karelerin tamamını oluşturduğundan $\xi_0 + \xi_2 = \eta_0$ olur. $\xi_0$'ın bir üssü ile $\xi_2$'nin bir üssünün 16 toplamı, 17 modülünde $1, 2, \dots, 16$ değerlerinin her biridir ve her biri bir kez görünür. Dolayısıyla $\xi_0\xi_2 = -1$ olur. $\xi_0, \xi_2, \eta_0$ elemanlarını $\xi_1, \xi_3, \eta_1$ elemanlarına gönderen $\sigma_3$'ü uygulamak, ikinci dereceden polinomların ikincisini verir.
3. $\lambda_0 + \lambda_4 = \xi_0$ olur ve $\lambda_0\lambda_4 = (\zeta + \zeta^{-1})(\zeta^4 + \zeta^{-4}) = \zeta^5 + \zeta^{-3} + \zeta^3 + \zeta^{-5} = \xi_1$ bulunur.
4. $\zeta + \zeta^{-1} = \lambda_0$ ve $\zeta\zeta^{-1} = 1$ olur.
:::

$\eta_0 \approx 1.562$, $\xi_0 \approx 2.050$, $\xi_1 \approx 0.344$ ve $\lambda_0 \approx 1.865$ sayısal değerleri, her ikinci dereceden polinomun hangi kökünün hangisi olduğuna karar verir.

::: example ex:cycl-gauss-formula (Gauss formülü nereden geliyor)
İkinci dereceden denklemleri sırayla çözün. Madde 1 $\eta_0 = (-1 + \sqrt{17})/2$ ve $\eta_1 = (-1 - \sqrt{17})/2$ verir. Sonra $\eta_0^2 + 4 = (34 - 2\sqrt{17})/4$ olur ve madde 2 şunu verir:
$$ \xi_0 = \frac{-1 + \sqrt{17} + s}{4}, \qquad \xi_1 = \frac{-1 - \sqrt{17} + t}{4}, \qquad s = \sqrt{34 - 2\sqrt{17}}, \quad t = \sqrt{34 + 2\sqrt{17}} . $$
Madde 3 $16\cos(2\pi/17) = 8\lambda_0 = 4\xi_0 + 2\sqrt{4\xi_0^2 - 16\xi_1}$ verir. Açarsak,
$$ 4\xi_0^2 - 16\xi_1 = 17 + 3\sqrt{17} + \frac{(\sqrt{17} - 1)s}{2} - 4t . $$
$st = \sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$ olduğundan $(\sqrt{17} + 1)s = 4t$ olduğunu kontrol edebilirsiniz. Bu, son iki terimi $-s - 2t$ yapar ve
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
Bu, @ex:rcc-gauss-17 örneğindeki formüldür. `TestPeriods` testi $\lambda_0$ değerini ve $\xi_0$ değerini sayısal olarak kontrol eder. @fig:cycl-17-gon içindeki resim ise dört ikinci dereceden polinomu bir çizime dönüştürür.
:::

::: figure fig:cycl-17-gon {fig=a5-cycl-17-gon width=0.95}
İkinci dereceden polinomlardan 17 kenarlı çokgen. Solda: çapı $(0, 1)$ noktasından $(s, c)$ noktasına giden çember, yatay ekseni $x^2 - sx + c$ polinomunun köklerinde keser. Bu tür dört çember sırasıyla $\eta_0, \eta_1$, sonra $\xi_0$, sonra $\xi_1$, sonra $\lambda_0 = 2\cos(2\pi/17)$ değerlerini verir. Sağda: $\lambda_0/2$ noktasındaki dik, birim çemberi $\zeta$ köşesinde keser ve aynı uzunluktaki yaylar diğer köşeleri verir.
:::

## Hangi çokgenler çizilebilir

17 kenarlı çokgen çizilebilir, çünkü $\mathbb{Q}(\zeta_{17})$ cisminin grubunun mertebesi 16, yani 2'nin bir kuvvetidir. Aynısı her $n$ için geçerlidir.

::: theorem thm:cycl-gauss-wantzel (Gauss-Wantzel teoremi) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$n \geq 3$ olsun. Düzgün $n$ kenarlı çokgen, ancak ve ancak $\varphi(n)$ sayısı 2'nin bir kuvveti ise cetvel ve pergelle çizilebilir. Bu koşul, ancak ve ancak $k \geq 0$ ve $p_1, \dots, p_r$ birbirinden farklı Fermat asalları olmak üzere $n = 2^kp_1 \cdots p_r$ ise sağlanır.
:::

::: proof
@sec:rcc-polygons gereğince $n$ kenarlı çokgen, ancak ve ancak $\zeta_n$ çizilebilir bir sayı olduğunda çizilebilir. $\zeta_n$ sayısının minimal polinomu $\Phi_n$'dir (@thm:cycl-irreducible) ve parçalanma cismi derecesi $\varphi(n)$ olan $\mathbb{Q}(\zeta_n)$ cismidir. @thm:ftgt-constructible-2group gereğince $\zeta_n$, ancak ve ancak $\varphi(n)$ sayısı 2'nin bir kuvveti olduğunda çizilebilir. Koşulun ikinci biçimi @exr:rcc-phi-power-two alıştırmasıdır.
:::

Bölüm 3, bir yönü (@thm:rcc-polygon-necessary) dereceleri sayarak ispatladı. Diğer yön gruba ihtiyaç duyar. $\varphi(n) = 2^k$ olduğunda $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunun, @prop:jh-p-group-series önermesinin verdiği gibi, her biri bir öncekinde 2 indeksine sahip bir alt grup zinciri vardır. Bunların sabit cisimleri ikinci dereceden adımlardan oluşan bir kuledir. $n = 17$ için adımlar @prop:cycl-periods-17 önermesindeki adımlardır. Bilinen yalnızca beş Fermat asalı vardır: 3, 5, 17, 257 ve 65\,537.

::: check chk:cycl-periods
1. $p = 13$ için 3 uzunluklu periyotları listeleyin. Kaç tane vardır ve her birinin $\mathbb{Q}$ üzerindeki derecesi kaçtır?
2. Düzgün 51 kenarlı çokgen çizilebilir mi? 63 kenarlı çokgen? 1020 kenarlı çokgen?
3. @prop:cycl-periods-17 önermesinin 1. ve 2. maddelerini kullanarak $\xi_0\xi_1\xi_2\xi_3 = 1$ olduğunu kontrol edin.
:::
