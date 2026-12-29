---
title: Homojen problem
source: content/N24-integral-equations/08-riemann-hilbert/03-rhpr-homogeneous.md
source_hash: "90ef159d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Phi^+ = G\Phi^-$'yi çözüyoruz. Sürekli bir $h$ ile $G = e^h$ ise, $\Omega^+ - \Omega^- = h$ olur olmaz $\Phi = e^\Omega$ bir çözümdür. Bu, Bölüm 6'nın sıçrama problemidir ve onu $\Omega = Ch$ çözer. $\kappa \ne 0$ ise böyle bir $h$ yoktur. Ama 0 noktası $D$'deyse $t^{-\kappa} G(t)$'nin indeksi 0'dır ve $t^\kappa$ çarpanı dışarıdaki fonksiyona taşınabilir.

Bu kısımda 0, $D$'dedir. Bu bir kayıp değildir, çünkü eğriyi öteleyebiliriz. Ayrıca $0 < \alpha < 1$ ile $G \in C^\alpha(\Gamma)$ olduğunu ve her $t$ için $G(t) \ne 0$ olduğunu varsayıyoruz. $C^1(\Gamma)$'daki, yani bir Lipschitz koşulu sağlayan (türevi olması gerekmeyen) bir fonksiyon, her $\alpha < 1$ için $C^\alpha(\Gamma)$'dadır. Demek ki 1 üssü için sonuçlar daha küçük herhangi bir üsle geçerlidir. 1 üssünün kendisiyle yanlıştırlar, çünkü Privalov teoremi onun için yanlıştır.

## Kanonik çözüm

@prop:rhpr-index gereğince $t^{-\kappa} G(t)$ fonksiyonunun bir $h \in C^\alpha(\Gamma)$ logaritması vardır. Şunu koyarız:
$$ \Omega = Ch , \qquad \Omega(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\log \big( \tau^{-\kappa} G(\tau) \big)}{\tau - z} \, d\tau , \qquad X(z) = \begin{cases} e^{\Omega(z)} & \text{eğer } z \in D , \\ z^{-\kappa} \, e^{\Omega(z)} & \text{eğer } z \text{ şunun dışındaysa: } \Gamma . \end{cases} $$ {#eq:rhpr-canonical}
Bir başka logaritma, $k \in \mathbb{Z}$ ile $h + 2\pi i k$'dir. Onun Cauchy integrali $D$'de $\Omega + 2\pi i k$, dışarıda $\Omega$'dır. Demek ki $X$, logaritmanın seçimine bağlı değildir.

::: theorem thm:rhpr-canonical (Kanonik çözüm) {lean="none: rests on the theorem of Privalov, which is not in Mathlib"}
$0 < \alpha < 1$ olsun, $G \in C^\alpha(\Gamma)$'nın sıfırı olmasın ve $\kappa = \operatorname{wind} G$ olsun. @eq:rhpr-canonical ile verilen $X$ fonksiyonunun şu özellikleri vardır.

1. $X$, $\mathbb{C} \setminus \Gamma$ üzerinde holomorftur ve orada sıfırı yoktur. $X^+$ ve $X^-$ limitleri vardır, $C^\alpha(\Gamma)$'dadır ve sıfırları yoktur. $X$'in $D \cup \Gamma$'ya genişlemesi $\alpha$ üssüyle Hölder süreklidir ve aynısı $\Gamma$'nın yakınında dış bölge için de geçerlidir.
2. Her $t \in \Gamma$ için $X^+(t) = G(t) \, X^-(t)$'dir.
3. $z \to \infty$ için $z^\kappa X(z) \to 1$'dir.

Özellik 2'yi ve özellik 3'ü sağlayan, $\Gamma$ üzerinde olmayan noktalarda holomorf ve sıfırsız olan ve $\Gamma$'nın iki tarafında sürekli ve sıfırsız limitleri olan tek fonksiyon $X$'tir.
:::

::: proof
*Madde 1 ve 2.* @thm:plem-privalov gereğince $\Omega$, $D \cup \Gamma$ üzerinde ve $\Gamma$ ile birlikte dış bölge üzerinde $\alpha$ üssüyle Hölder süreklidir ve @thm:plem-sokhotski-plemelj gereğince $\Omega^+ - \Omega^- = h$'dir. $\Omega$ fonksiyonu sınırlıdır, çünkü $\infty$'da 0'a yakınsar. Üstel fonksiyon sınırlı kümeler üzerinde Lipschitz süreklidir, dolayısıyla $e^\Omega$ da iki tarafta Hölder süreklidir. $z^{-\kappa}$ çarpanı $\Gamma$'nın yakınında pürüzsüzdür, çünkü $0 \in D$'dir. Hiçbir çarpanın sıfırı yoktur. $\Gamma$ üzerinde
$$ X^+ = e^{\Omega^+} = e^h e^{\Omega^-} = t^{-\kappa} G(t) \cdot t^\kappa X^-(t) = G(t) \, X^-(t) . $$

*Madde 3.* Bir Cauchy integrali $\infty$'da 0'a yakınsar, dolayısıyla $z^\kappa X(z) = e^{\Omega(z)} \to 1$'dir.

*Teklik.* $Y$ böyle bir başka fonksiyon olsun. O zaman $q = \frac YX$, $\Gamma$ üzerinde olmayan noktalarda holomorftur ve iki tarafta, $q^+ = \frac{GY^-}{GX^-} = q^-$ olan sürekli limitleri vardır. Demek ki $q$'nun $\mathbb{C}$ üzerinde sürekli bir genişlemesi vardır ve @lem:plem-glue gereğince bu bir tam fonksiyondur. İki fonksiyon için madde 3 gereğince $z \to \infty$ için $q(z) \to 1$'dir. Demek ki $q$ sınırlıdır ve @thm:cif-liouville gereğince 1 sabitidir.
:::

$X$ fonksiyonuna, katsayısı $G$ olan **Riemann-Hilbert probleminin kanonik çözümü** (canonical solution of the Riemann-Hilbert problem) denir. $X$ homojen problemi çözer, çünkü $\infty$'da sonlu derecelidir. Bu bölümün bütün formüllerinde $X^+$ ve $X^-$, onun $\Gamma$ üzerindeki limitleridir.

$X$ sık sık integral almadan bulunur. Teklik gereğince yalnızca $G$'yi, payı içeriye, paydası dışarıya sıfırsız genişleyen bir $\frac{X^+}{X^-}$ oranı olarak yazmamız gerekir.

::: example ex:rhpr-rational (Çarpanları okumak)
$\Gamma$ birim çember, $G(t) = \frac{2t - 1}{t + 3}$ ve $\kappa = 1$ olsun. $t + 3$ paydasının içeride sıfırı yoktur. $2t - 1 = 2(t - \frac12)$ payının dışarıda sıfırı yoktur. Demek ki içeride $\frac{1}{z + 3}$, dışarıda $\frac{1}{2z - 1}$ olan fonksiyonun limitlerinin oranı $G$'dir. Özellik 3, $zX(z) \to 1$ ister, dolayısıyla 2 ile çarparız:
$$ X(z) = \frac{2}{z + 3} \quad \text{içeride} , \qquad X(z) = \frac{1}{z - \frac12} \quad \text{dışarıda} . $$ {#eq:rhpr-rational}
@eq:rhpr-canonical formülü aynı fonksiyonu verir. Burada $h(t) = \log \frac{2t - 1}{t(t + 3)} = \log \big( 1 - \frac{1}{2t} \big) + \log \frac{2}{t + 3}$'tür. Birinci terim, dışarıdaki, $\infty$'da limiti 0 olan bir fonksiyonun, ikincisi içerideki bir fonksiyonun sınır değeridir. Demek ki içeride $\Omega(z) = \log \frac{2}{z + 3}$ ve dışarıda $\Omega(z) = -\log \big( 1 - \frac{1}{2z} \big)$'dir.
:::

::: example ex:rhpr-exponential (Esaslı bir tekil nokta)
$\Gamma$ birim çember ve $G(t) = t^2 e^{t + 1/t}$ olsun. O zaman $\kappa = 2$ ve $h(t) = t + \frac1t$'dir. $t$ parçası içeriye, $\frac1t$ parçası dışarıya aittir, dolayısıyla içeride $\Omega(z) = z$ ve dışarıda $\Omega(z) = -\frac1z$'dir. Buradan
$$ X(z) = e^z \quad \text{içeride} , \qquad X(z) = z^{-2} e^{-1/z} \quad \text{dışarıda} . $$ {#eq:rhpr-exponential}
$z^{-2} e^{-1/z}$ fonksiyonunun 0'da bir esaslı tekil noktası vardır, ama 0 onun tanım bölgesinde değildir. Örneğin $X(\frac i2) = 0.87758 + 0.47943i$ ve $X(2i) = -0.21940 - 0.11986i$'dir. Çember üzerinde $\arg G = 2 \arg t$'dir, çünkü $t + \frac1t$ gerçektir. Demek ki $X$'in argümanı $2 \arg t$ kadar sıçrar (@fig:rhpr-canonical).
:::

::: figure fig:rhpr-canonical {fig=n24-rhpr-canonical width=0.72}
$G(t) = t^2 e^{t + 1/t}$ için kanonik çözümün argümanının sabit olduğu eğriler, $\frac\pi6$ adımlarla. Çemberin içinde argüman $\operatorname{Im} z$'dir, dolayısıyla eğriler yataydır. Çok uzakta argüman $-2 \arg z$'ye yakındır. Demek ki büyük bir çember üzerinde iki tam dönüş yapar ve 24 eğri $\infty$'a gider.
:::

## Bütün çözümler

::: theorem thm:rhpr-homogeneous (Homojen problem) {lean="none: rests on thm:rhpr-canonical and on lem:plem-glue"}
$G$ ve $X$, @thm:rhpr-canonical içindeki gibi olsun.

1. $\Phi^+ = G\Phi^-$'nin çözümleri, bir $P$ polinomuyla $\Phi = XP$ fonksiyonlarıdır. Polinomu $\Phi$ belirler.
2. $\kappa \ge 0$ ise $\infty$'da sınırlı olan çözümler, boyutu $\kappa + 1$ olan bir uzay oluşturur. Bunlar $\deg P \le \kappa$ olan $XP$ fonksiyonlarıdır. $\kappa < 0$ ise yalnızca 0 böyle bir çözümdür.
3. $\kappa \ge 1$ ise $\Phi(\infty) = 0$ olan çözümler, boyutu $\kappa$ olan bir uzay oluşturur. Bunlar $\deg P \le \kappa - 1$ olan $XP$ fonksiyonlarıdır. $\kappa \le 0$ ise yalnızca 0 böyle bir çözümdür.
:::

::: proof
Her $XP$'nin, bir çözümün dört özelliği vardır. Şimdi $\Phi$ bir çözüm olsun. $P = \frac{\Phi}{X}$ fonksiyonu $\Gamma$ üzerinde olmayan noktalarda holomorftur. $\Gamma$ üzerinde iki taraftan limitleri $\frac{\Phi^+}{X^+} = \frac{G\Phi^-}{GX^-} = \frac{\Phi^-}{X^-}$'dir. Demek ki @lem:plem-glue gereğince $P$, bir tam fonksiyona genişler. Büyük $|z|$ için $|\Phi(z)| \le M|z|^n$ ve $|X(z)| \ge \frac12 |z|^{-\kappa}$'dır, dolayısıyla $N = \max(n + \kappa, 0)$ ile $|P(z)| \le 2M |z|^N$'dir. @prop:cif-polynomial-growth gereğince $P$ bir polinomdur. Bu, madde 1'dir.

$P \ne 0$'ın derecesi $d$ ve baş katsayısı $p$ ise $z^{\kappa - d} X(z) P(z) \to p \ne 0$'dır. Demek ki $XP$, ancak ve ancak $d \le \kappa$ ise $\infty$'da sınırlıdır ve ancak ve ancak $d < \kappa$ ise limiti 0'dır. $n \ge 0$ için $\deg P \le n$ olan polinomların uzayının boyutu $n + 1$'dir. $P \mapsto XP$ dönüşümü doğrusal ve birebirdir.
:::

Bu, @ex:rhpr-three içindeki sayıları verir. $G = t$ için içeride $X = 1$, dışarıda $X = \frac1z$'dir ve $X(z)(c_0 + c_1 z)$, @eq:rhpr-first ifadesidir. $\frac{2t - 1}{t + 3}$ katsayısı için $\infty$'da sınırlı olan çözümler, bölümün girişindeki gibi, içeride $\frac{2(c_0 + c_1 z)}{z + 3}$ ve dışarıda $\frac{c_0 + c_1 z}{z - 1/2}$'dir.

Her çözüm, pürüzsüzlüğünü $X$'ten alır. Demek ki yalnızca $\Gamma$'ya kadar sürekli olduğunu varsaydığımız bir çözüm orada Hölder süreklidir.

## Hızlı Fourier dönüşümüyle

Birim çember üzerinde Cauchy integrali, Fourier katsayıları üzerinden bir toplamdır. $h(t) = \sum_k c_k t^k$ olsun. @eq:plem-circle gereğince
$$ \Omega(z) = \sum_{k \ge 0} c_k z^k \quad (|z| < 1) , \qquad \Omega(z) = -\sum_{k < 0} c_k z^k \quad (|z| > 1) . $$ {#eq:rhpr-fourier}

::: algorithm alg:rhpr-canonical (Çember üzerinde kanonik çözüm)
Girdi: `G` katsayısı ve noktaların, 2'nin bir kuvveti olan $n$ sayısı. Çıktı: indeks ve $h = \log(t^{-\kappa} G)$'nin Fourier katsayıları. Logaritma, @eq:rhpr-log-steps içindeki gibi noktadan noktaya izlenir ve sonra bir hızlı Fourier dönüşümü katsayıları verir. $X$'in değerleri @eq:rhpr-fourier eşitliğinden gelir. Bu, `examples/N24/rhp` paketinin `NewCanonical` fonksiyonudur.

```go file=examples/N24/rhp/rhp.go region=canonical
kappa := Winding(func(s float64) complex128 {
    return G(cmplx.Exp(complex(0, s)))
}, n)
h := make([]complex128, n)
last := G(1)
h[0] = cmplx.Log(last)
for j := 1; j < n; j++ {
    t := Point(j, n)
    next := cmplx.Pow(t, complex(float64(-kappa), 0)) * G(t)
    h[j] = h[j-1] + cmplx.Log(next/last)
    last = next
}
return Canonical{kappa, Fourier(h)}
```
:::

$G$ çemberin yakınında holomorf ve sıfırsızsa $c_k$ katsayıları bir geometrik dizi gibi azalır ve hata, küçük bir $n$ için bile çok küçüktür. @exr:rhpr-fft bunu ölçer.

::: check chk:rhpr-homogeneous
1. $\Gamma$ birim çember ve $G = 5$ olsun. $X$'i ve $\infty$'da sınırlı olan bütün çözümleri bulun.
2. Birim çember üzerinde $G(t) = \frac{t - 3}{2t + 1}$ için $X$'i bulun.
3. Hangi $\kappa$ için, $\infty$'da limiti sonlu ve 0'dan farklı olan, $\Gamma$ üzerinde olmayan noktalarda sıfırı olmayan ve $\Gamma$ üzerindeki limitlerinin de sıfırı olmayan bir çözüm vardır?
:::
