---
title: "Perron yöntemi"
source: content/G6-riemann-surfaces/09-uniformization/03-unfm-perron.md
source_hash: "efb99344"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Poisson modifikasyonu bir alt harmonik fonksiyonu yükseltir ve onu bir disk üzerinde harmonik yapar. Perron'un fikri, her diskte bu adıma izin veren bütün bir ailenin üst zarfını almaktır. Zarf artık daha fazla yükseltilemez ve harmoniktir.

## Teorem

::: definition def:unfm-perron-family (Perron ailesi)
$W$, bir Riemann yüzeyinin bağlantılı bir açık alt kümesi olsun. $W$ üzerindeki alt harmonik fonksiyonlardan oluşan, boş olmayan bir $\mathcal{F}$ kümesine, şu koşulları sağlıyorsa **Riemann yüzeyi üzerinde Perron ailesi** (Perron family on a Riemann surface) denir:

1. $u, v \in \mathcal{F}$ ise $\max(u, v) \in \mathcal{F}$'dir;
2. $u \in \mathcal{F}$ ve $B \subset W$ kapalı bir koordinat diski ise $u_B \in \mathcal{F}$'dir.

*Zarfı*, $x$'teki değeri $\sup_{u \in \mathcal{F}} u(x) \in (- \infty, \infty]$ olan $\sup \mathcal{F}$ fonksiyonudur.
:::

::: lean def:unfm-perron-family
:::

::: theorem thm:unfm-perron (Perron yöntemi) {lean="none: the proof needs the Poisson modification and the principle of Harnack, which Mathlib does not have"}
$\mathcal{F}$, $W$ üzerinde bir Perron ailesi olsun. O zaman $\sup \mathcal{F}$ zarfı ya $W$ üzerinde harmoniktir ya da $W$'nin her noktasında $\infty$'dur.
:::

::: proof
$s = \sup \mathcal{F}$, $B \subset W$ kapalı bir koordinat diski ve $x_0 \in \operatorname{int} B$ olsun. $v_n(x_0) \to s(x_0)$ olan $v_n \in \mathcal{F}$ seçin ve şunu koyun:
$$ w_n = \big( \max(v_1, \dots, v_n) \big)_B . $$
@prop:unfm-poisson-modification gereğince $w_n \in \mathcal{F}$, $v_n \leq w_n \leq s$ ve $w_1 \leq w_2 \leq \cdots$'dir ve $w_n$, $\operatorname{int} B$ üzerinde harmoniktir. Harnack ilkesi (@thm:harm-harnack-principle) gereğince $w = \lim w_n$, $\operatorname{int} B$ üzerinde harmoniktir ya da orada $\infty$'dur. $w \leq s$ ve $w(x_0) = s(x_0)$'dır.

$s(x_0) = \infty$ ise $\operatorname{int} B$ üzerinde $w = \infty$'dur, $s$ de öyledir. Şimdi $s(x_0) < \infty$ olsun. O zaman $w$ harmoniktir. $\operatorname{int} B$ üzerinde $w = s$ olduğunu gösterelim. $x_1 \in \operatorname{int} B$ olsun ve $v_n'(x_1) \to s(x_1)$ olan $v_n' \in \mathcal{F}$ seçin. Şunu koyun:
$$ w_n' = \big( \max(v_1, \dots, v_n, v_1', \dots, v_n') \big)_B , \qquad w' = \lim w_n' . $$
Önceki gibi $w_n \leq w_n' \leq s$'dir, dolayısıyla $w \leq w' \leq s$ ve $w'(x_1) = s(x_1)$'dir. $x_0$'da üçü de eşit ve sonludur. Demek ki $w'$ harmoniktir ve $w' - w \geq 0$, $x_0$'daki değeri $0$ olan bir harmonik fonksiyondur. @prop:unfm-maximum gereğince $\operatorname{int} B$ üzerinde $0$'dır, dolayısıyla $w(x_1) = w'(x_1) = s(x_1)$'dir.

Demek ki $\operatorname{int} B$ üzerinde $s$ fonksiyonu ya harmoniktir ya da her yerde $\infty$'dur. $\operatorname{int} B$ kümeleri $W$'yi örter. Demek ki $\{ s = \infty \}$ ve $\{ s < \infty \}$ açıktır ve $W$ bağlantılı olduğundan bunlardan biri boştur.
:::

İspat kısadır, çünkü ailenin birçok üyesi vardır. İkinci dizi gereklidir: $w_n$ fonksiyonları yalnızca $x_0$ noktası için seçilmişti ve $w = s$ öteki noktalarda da gösterilmelidir.

Bu, *Perron yöntemidir*. Verilen bir özelliği olan bir harmonik fonksiyon bulmak için, bu özelliğin daha zayıf bir biçimini taşıyan alt harmonik fonksiyonları alın. Bunların bir Perron ailesi oluşturduğunu kontrol edin, onları bir noktada sınırlayın ve zarfı sınırda inceleyin.

## Bir yüzeyin parçaları üzerinde potansiyeller

Yöntemi önce bir sınır değer problemi için kullanıyoruz. $X$ kompakt olmayan bir Riemann yüzeyi olsun ve $D$, görüntüsü $R > r$ ile $\{ |z| \leq R \}$'yi içeren bir haritanın $\{ |z| \leq r \}$ kapalı koordinat diski olsun. $\partial D$ üzerinde $1$, uzakta $0$ olan bir harmonik fonksiyon arıyoruz. Uzaktaki sınır uysal olmalıdır, bu yüzden onu iyi seçeriz.

::: lemma lem:unfm-domains (Sınırı iyi olan bölgeler) {lean="none: the proof builds an exhaustion of the surface by domains bounded by coordinate discs, a covering construction that Mathlib does not have"}
$X$ kompakt olmayan bir Riemann yüzeyi ve $K \subset X$ kompakt olsun. Kapanışı kompakt olan bağlantılı bir $\Omega \supseteq K$ açık kümesi ve $\Omega$ ile kesişmeyen $B_1, \dots, B_k$ kapalı koordinat diskleri vardır, öyle ki $\varnothing \neq \partial \Omega \subseteq \partial B_1 \cup \dots \cup \partial B_k$'dir.
:::

::: proof
$K$'yi sonlu sayıda kapalı koordinat diskiyle örtün ve bunları yollarla birleştirin. Bu, bağlantılı ve kompakt bir $K' \supseteq K$ kümesi verir. Sonlu sayıda kapalı koordinat diskinin içleri $K'$'yi örter. $V$ bunların birleşimi olsun; $V$, kapanışı kompakt olan bir açık kümedir. $\partial V$ kümesi kompakttır ve $K'$ ile kesişmez, dolayısıyla içleri $\partial V$'yi örten sonlu sayıda $B_i \subset X \setminus K'$ kapalı koordinat diski vardır. $\Omega$, $O = V \setminus (B_1 \cup \dots \cup B_k)$ açık kümesinin $K'$'yi içeren bileşeni olsun.

Kapanışı kompakttır. $X$ bağlantılı olduğundan ve kompakt olmadığından $\Omega \neq X$'in bir sınır noktası vardır. $x \in \partial \Omega$ olsun. $\Omega$'nın hiçbir noktası $\operatorname{int} B_i$ açık kümesinde değildir, dolayısıyla her $i$ için $x \notin \operatorname{int} B_i$'dir. Demek ki $x \notin \partial V$ ve $x \in V$'dir. $x \in O$ ise $O$'nun $x$'i içeren bileşeni açıktır ve $\Omega$ ile kesişir, dolayısıyla $\Omega$'dır; bu ise $x \notin \Omega$ olduğundan yanlıştır. Demek ki bir $i$ için $x \in B_i \setminus \operatorname{int} B_i$'dir.
:::

::: lemma lem:unfm-potential (Bir diskin potansiyeli) {lean="none: the proof uses the method of Perron and the exhaustion by good domains, which Mathlib does not have"}
$X$, $D$ ve $R$ yukarıdaki gibi olsun ve $\Omega$, $\{ |z| \leq R \}$'yi içeren bir kompakt küme için @lem:unfm-domains içindeki gibi olsun. $\bar{\Omega} \setminus \operatorname{int} D$ üzerinde, $\Omega \setminus D$'de harmonik, $\partial D$ üzerinde $1$ ve $\partial \Omega$ üzerinde $0$ olan yalnız bir sürekli $\omega_\Omega$ fonksiyonu vardır. $\Omega \setminus D$ üzerinde değerleri $0$ ile $1$ arasındadır. $\Omega'$ böyle ikinci bir küme ve $\Omega \subseteq \Omega'$ ise $\Omega \setminus D$ üzerinde $\omega_\Omega \leq \omega_{\Omega'}$'dür.
:::

::: proof
$W = \Omega \setminus D$ kümesi bağlantılıdır, çünkü bir yolun $\{ |z| < R \}$ içindeki bir parçası $r < |z| < R$ halkasının içine taşınabilir. $\mathcal{F}$, $W$ üzerinde $v \leq 1$ olan ve her $y \in \partial \Omega$ için $\limsup_{x \to y} v(x) \leq 0$'ı sağlayan alt harmonik $v$'lerin kümesi olsun. $0$'ı içerir. @prop:unfm-max-subharmonic ve @prop:unfm-poisson-modification gereğince bir Perron ailesidir, çünkü kompakt $B$ kümesinin dışında $v_B = v$'dir ve $v_B \leq 1_B = 1$'dir. Demek ki $\omega = \sup \mathcal{F}$, $W$ üzerinde harmoniktir ve $0 \leq \omega \leq 1$'dir.

*$\partial D$'de.* Şu fonksiyon
$$ v(z) = \max \Big( 0, \; 1 - \frac{\log(|z|/r)}{\log(R/r)} \Big) \text{ şu değerler için: } |z| < R , \qquad v = 0 \text{ başka yerde} , $$ {#eq:unfm-inner-barrier}
$W$ üzerinde süreklidir. Yerel test gereğince alt harmoniktir, çünkü $|z| = R$ olan noktalarda değeri $0$'dır ve yakında negatif değildir. Demek ki $v \in \mathcal{F}$ ve $v \leq \omega \leq 1$'dir; $x$, $\partial D$'ye yaklaşırken $\omega(x) \to 1$ olur.

*$\partial \Omega$'da.* $y \in \partial \Omega$, $\partial B_i$ üzerinde olsun; burada bir $\zeta$ haritasında $B_i = \{ |\zeta| \leq \rho \}$'dur. $\rho$'ya yakın $\rho' > \rho$ için $\{ |\zeta| \leq \rho' \}$ diski haritanın içindedir ve $D$ ile kesişmez. $A = \Omega \cap \{ \rho < |\zeta| < \rho' \}$ üzerinde $b = \log(|\zeta|/\rho) / \log(\rho'/\rho)$ fonksiyonu harmonik ve pozitiftir. $A$'nın bir sınır noktası ya $\partial \Omega$'dadır ya da $\Omega$'dadır ve $|\zeta| = \rho'$'dür; orada $b = 1$'dir. Demek ki $v \in \mathcal{F}$ için karşılaştırma ilkesi $A$ üzerinde $v \leq b$ verir. O zaman $A$ üzerinde $0 \leq \omega \leq b$'dir ve $x \to y$ iken $\omega(x) \to 0$ olur.

Biriciklik ve $\omega_\Omega \leq \omega_{\Omega'}$, $W$ üzerindeki karşılaştırma ilkesinden çıkar. $\omega$ fonksiyonu sabit değildir, dolayısıyla @prop:unfm-maximum gereğince $W$ üzerinde $0$ ve $1$ değerlerini almaz.
:::

@fig:unfm-perron, aileyi düzlemdeki bir $\Omega$ diski için gösterir; orada $\omega_\Omega$ bir logaritmanın bir katıdır.

::: figure fig:unfm-perron {fig=g6-unfm-perron width=0.85}
$\Omega = \mathbb{D}$ ve $D = \{ |z| \leq \frac{1}{5} \}$ için gerçek eksen üzerinde Perron yöntemi. Kesikli üç eğri ailenin üyeleridir: $R = 0.35$, $0.5$ ve $0.7$ ile @eq:unfm-inner-barrier fonksiyonları. Düz çizgili eğri $\omega_\Omega = - \log |z| / \log 5$ zarfıdır.
:::

Şimdi $\Omega$'yı büyütelim. @def:rsurf-riemann-surface gereğince $X$'in sayılabilir bir tabanı vardır, dolayısıyla $X$, $K_1 \subset K_2 \subset \cdots$ kompakt kümelerinin birleşimidir (@lem:pou-compact-exhaustion). @lem:unfm-domains lemmasını önce $K_1 \cup \{ |z| \leq R \}$'ye, sonra sırayla $K_{n + 1} \cup \bar{\Omega}_n$'ye uygulayın. Bu, $\bar{\Omega}_n \subset \Omega_{n + 1}$ ve $\bigcup \Omega_n = X$ olan $\Omega_1 \subset \Omega_2 \subset \cdots$ kümelerini verir. Böyle bir *tüketimi* sabit tutalım. @lem:unfm-potential gereğince $\omega_{\Omega_n}$ fonksiyonları artar ve en çok $1$'dir. Koordinat disklerinde Harnack ilkesi gereğince limitleri
$$ \omega = \lim_{n \to \infty} \omega_{\Omega_n} $$ {#eq:unfm-omega}
$X \setminus D$ üzerinde harmoniktir ve $0 < \omega \leq 1$'dir. $\omega_{\Omega_1} \leq \omega \leq 1$ olduğundan $\omega$, $\partial D$ üzerindeki değeri $1$ olmak üzere $X \setminus \operatorname{int} D$ üzerinde süreklidir. Sürekli fonksiyonlardan oluşan ve limiti sürekli olan artan bir dizi, kompakt kümeler üzerinde düzgün yakınsar (@prop:nsp-dini). Demek ki @eq:unfm-omega içindeki yakınsama, $X \setminus \operatorname{int} D$'nin kompakt alt kümeleri üzerinde düzgündür.

@thm:unfm-perron teoreminin ve karşılaştırma ilkesinin ispatları $X$'in sayılabilir tabanını kullanmaz. Demek ki Perron yöntemi, @exr:rsurf-rado alıştırmasının istediği harmonik fonksiyonu verir. $\mathcal{F}$, $X \setminus D$ üzerinde $v \leq r$ olan ve her $y \in \partial D$ için $\limsup_{x \to y} v(x) \leq \operatorname{Re} z(y)$'yi sağlayan alt harmonik $v$'lerin kümesi olsun. Bu, $-r$'yi içeren bir Perron ailesidir, dolayısıyla $u$ zarfı harmoniktir ve $|u| \leq r$'dir. $C \log(R/r) \geq R + r$ olan bir $C$ alın. O zaman $|z| < R$ için $\max(-r, \operatorname{Re} z - C \log(|z|/r))$, dışarıya $-r$ ile sürdürülünce, $\mathcal{F}$'dedir. $r < |z| < R$ halkası üzerindeki karşılaştırma ilkesi gereğince her $v \in \mathcal{F}$ orada en çok $\operatorname{Re} z + C \log(|z|/r)$'dir. Demek ki $u$'nun $\partial D$ üzerindeki sınır değerleri $\operatorname{Re} z$'dir ve $u$ sabit değildir.

## Bir ızgara üzerinde Perron yöntemi

Yöntem bir algoritma olarak da işler. Sınırlı bir düzlem bölgesinin üzerine karelerden oluşan bir ızgara koyun ve dış noktalarda $0$ değerini alın. Kutbu bir $c$ ızgara noktasında olan Green fonksiyonu için, $c$ dışındaki her iç noktadaki değeri dört komşunun ortalaması olan bir $g$ fonksiyonu istiyoruz. $- \log |z|$ gibi bir kutbun çevresinde, kapalı bir eğriden geçen akı $2 \pi$'dir, dolayısıyla ızgara üzerinde dört $g(c) - g(\text{komşu})$ farkının toplamı $2 \pi$ olmalıdır. Yani $g(c)$, komşularının ortalaması artı $\frac{\pi}{2}$'dir.

::: algorithm alg:unfm-discrete-perron (Green fonksiyonu için ayrık Perron yöntemi) {lean="none: the proof that the grid iteration converges to the Green function needs a discrete maximum principle, which Mathlib does not have"}
Girdi: bir $n$ çift sayısı, $[-1, 1]^2$ karesinin hangi noktalarının bölgede olduğunu söyleyen bir test ve bir tolerans. Bölge $0$'ı içerir. Bir ızgara noktası, bölgedeyse ve karenin kenarında değilse iç noktadır. Çıktı: adımı $2/n$ olan ızgaranın noktalarında, $0$ kutuplu Green fonksiyonunun yaklaşık değerleri ve taramaların sayısı.

1. Her noktada $0$ değeriyle başlayın.
2. İç noktaları sırayla ziyaret edin. Her değerin yerine dört komşu değerin ortalamasını, merkezde buna $\frac{\pi}{2}$ ekleyerek koyun.
3. Hiçbir değer toleranstan fazla yükselmeyinceye kadar adım 2'yi yineleyin.
:::

```go file=examples/G6/uniformize/uniformize.go region=perron
// Green works on the grid of (n+1) x (n+1) points of the square [-1, 1]^2,
// with the pole at the centre; n must be even. A point is inner if inside
// says so and it is not on the edge of the square. Green returns the values
// and the number of sweeps. No value changes by more than tol in the last one.
func Green(n int, inside func(x, y float64) bool, tol float64) ([][]float64, int) {
    h := 2 / float64(n)
    v := make([][]float64, n+1)
    var inner [][2]int
    for i := range v {
        v[i] = make([]float64, n+1)
        for j := range v[i] {
            if 0 < i && i < n && 0 < j && j < n && inside(float64(i)*h-1, float64(j)*h-1) {
                inner = append(inner, [2]int{i, j})
            }
        }
    }
    for sweep := 1; ; sweep++ {
        move := 0.0
        for _, p := range inner {
            i, j := p[0], p[1]
            m := (v[i-1][j] + v[i+1][j] + v[i][j-1] + v[i][j+1]) / 4
            if i == n/2 && j == n/2 {
                m += math.Pi / 2
            }
            move = max(move, m-v[i][j])
            v[i][j] = m
        }
        if move <= tol {
            return v, sweep
        }
    }
}
```

Bir $v$ ızgara fonksiyonuna, her iç noktada en çok adım 2'nin yeni değeri kadarsa alçak diyelim. $0$ fonksiyonu alçaktır. Bir adım, alçak bir fonksiyonun yalnız bir değerini yükseltir ve yeni fonksiyon yine alçaktır, çünkü öteki ortalamalar düşmez. $g$ için olan denklemlerin bir çözümü vardır. Çünkü $\frac{\pi}{2}$ terimleri çıkarılırsa bir çözüm maksimumunu ve minimumunu dış noktalarda alır, dolayısıyla $0$'dır. Bu özelliği olan bir kare doğrusal sistem her zaman çözülebilir. $g$ çözümü de en küçük değerini bir dış noktada alır, çünkü bir iç noktada en az komşularının ortalaması kadardır. Demek ki $g \geq 0$'dır. Bir adımdan önce $v \leq g$ ise adımdan sonra da $v \leq g$'dir, çünkü $v$'nin ortalaması en çok $g$'ninki kadardır. Demek ki değerler yükselir ve sınırlıdır; denklemlerin bir çözümüne yakınsarlar ve bu çözüm $g$'dir. Bu, yukarıdaki ispatın ayrık bir kopyasıdır.

Küçük bir adım için $g$ limiti Green fonksiyonuna yakındır, ama bir hata sınırı ispatlamadık. Birim disk için $- \log |z|$ ile karşılaştırırız. Eksen üzerinde $|z| = \frac{1}{2}$'de değer $\log 2 = 0.6931$ olmalıdır. Testler $n = 20$, $40$ ve $80$ için $0.0256$, $0.0147$ ve $0.0081$ hatalarını bulur. $n = 200$ ve $10^{-7}$ toleransı için program $28\,594$ tarama gerektirir ve hata $0.0032$'dir. Bu çalıştırmalarda hata, kabaca ızgaranın adımı gibi azalır. Çember ızgara noktalarının arasından geçer, dolayısıyla sıfır sınır değeri, en çok bir adım uzaklıktaki yanlış bir yerde koyulmuş olur.

::: check chk:unfm-perron
1. $\mathcal{F}$, $\mathbb{D}$ üzerindeki, en çok $5$ olan bütün alt harmonik fonksiyonların kümesi olsun. $\sup \mathcal{F}$ nedir?
2. $W$ üzerindeki bütün alt harmonik fonksiyonların kümesi bir Perron ailesi midir? Zarfı nedir?
3. $\mathbb{C}$'de $\Omega = \{ |z| < \rho \}$ ve $D = \{ |z| \leq r \}$ için $\omega_\Omega$'yı ve $\rho \to \infty$ iken limitini bulun.
:::
