---
title: "Pozitif tanımlı fonksiyonlar"
source: content/N8-fourier-analysis/10-pontryagin-duality/05-pont-positive-definite.md
source_hash: "d4abb9c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:pont-decay örneğinde dönüşümler pozitiftir, dolayısıyla $f$, karakterlerin pozitif ağırlıklı bir toplamı ya da integralidir. Bu kısım böyle fonksiyonları dönüşümü kullanmadan betimler.

::: definition def:pont-positive-definite (Pozitif tanımlı fonksiyon)
$G$ değişmeli bir grup olsun. Aşağıdaki koşulu sağlayan bir $\varphi \colon G \to \mathbb{C}$ fonksiyonuna **pozitif tanımlı fonksiyon** (positive definite function) denir:
$$ \sum_{j, k = 1}^{m} \varphi(x_j - x_k) \, z_j \, \overline{z_k} \ge 0 \qquad \text{şunların hepsi için: } m \ge 1 , \; x_1, \dots, x_m \in G , \; z_1, \dots, z_m \in \mathbb{C} . $$ {#eq:pont-positive-definite}
:::

::: lean def:pont-positive-definite
:::

$m = 1$ için bu, $\varphi(0) \ge 0$ verir. $x, 0$ noktalarının matrisleri Hermitseldir ve determinantları en az $0$'dır, dolayısıyla şu geçerlidir:
$$ \varphi(-x) = \overline{\varphi(x)} , \qquad |\varphi(x)| \le \varphi(0) . $$ {#eq:pont-positive-bound}
Her karakter pozitif tanımlıdır, çünkü toplam $\big| \sum_j z_j \chi(x_j) \big|^2$'dir. Pozitif tanımlı fonksiyonların toplamları ve pozitif katları pozitif tanımlıdır, noktasal limitleri de öyledir. $f \in C_c(G)$ için $f * f^*$ fonksiyonu pozitif tanımlıdır, çünkü şu geçerlidir:
$$ \sum_{j, k} (f * f^*)(x_j - x_k) \, z_j \overline{z_k} = \int_G \Big| \sum_j z_j f(x_j + y) \Big|^2 dy . $$ {#eq:pont-square}

::: proposition prop:pont-positive-measure (Pozitif ölçülerin dönüşümleri) {lean="none: Mathlib has no Fourier-Stieltjes transform of measures on a group"}
$G$ bir LCA grubu ve $\nu$, $\hat G$ üzerinde sonlu pozitif bir Radon ölçüsü olsun. O zaman
$$ \varphi(x) = \int_{\hat G} \chi(x) \, d\nu(\chi) $$ {#eq:pont-measure}
$G$ üzerinde, $\varphi(0) = \nu(\hat G)$ olan sürekli ve pozitif tanımlı bir fonksiyondur.
:::

::: proof
@eq:pont-positive-definite içindeki toplam $\int_{\hat G} \big| \sum_j z_j \chi(x_j) \big|^2 d\nu(\chi) \ge 0$'dır. $x$'teki süreklilik için $\varepsilon > 0$ olsun ve $\nu(\hat G \setminus C) < \varepsilon$ olan kompakt bir $C \subseteq \hat G$ seçin. $(\chi, y) \mapsto \chi(y)$ fonksiyonu @thm:fsp-evaluation gereğince $\hat G \times G$ üzerinde süreklidir. Tüp lemması gereğince $x$'in, $\chi \in C$ ve $y \in U$ için $|\chi(y) - \chi(x)| < \varepsilon$ olan bir $U$ komşuluğu vardır. Demek ki $U$ üzerinde $|\varphi(y) - \varphi(x)| \le \varepsilon \nu(\hat G) + 2\varepsilon$ olur.
:::

::: example ex:pont-positive (Doğru üzerinde fonksiyonlar)
1. $\cos 2\pi a x$ fonksiyonu, $\frac12(\delta_a + \delta_{-a})$ ölçüsünden, pozitif tanımlıdır. $e^{-|x|}$ de, ters çevirme gereğince, @ex:pont-decay örneğinin $\frac{2}{1 + 4\pi^2\xi^2}$ yoğunluğundan öyledir.
2. $\max(0, 1 - |x|)$ çadırı, $[0, 1]$ üzerinde $1$, başka yerlerde $0$ olan $f$ için $f * f^*$'dır, dolayısıyla @eq:pont-square hesabı gereğince pozitif tanımlıdır. Dönüşümü $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \ge 0$'dır.
3. $|x| \le 1$ için $\varphi(x) = 1$, başka yerlerde $0$ olan $\varphi$ fonksiyonu pozitif tanımlı değildir. $0, 1, 2$ noktaları için matris $\begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$'dir ve determinantı $-1$'dir.
:::

@fig:pont-positive-definite içindeki resim 2 ve 3. maddeleri karşılaştırıyor.

::: figure fig:pont-positive-definite {fig=n8-pont-positive-definite width=0.95}
Üstte: $\max(0, 1 - |x|)$ çadırı ve hiçbir yerde negatif olmayan $\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$ dönüşümü. Altta: yarı genişliği $1$ olan kutu ve $\frac{\sin 2\pi\xi}{\pi\xi}$ dönüşümü. Sıfırın altındaki parçalar gölgelidir. En küçük değer $-0.4345$'tir.
:::

## Bochner teoremi

$G = \mathbb{Z}$ için @prop:pont-positive-measure önermesinin karşıtı Herglotz teoremidir (@thm:ltwo-herglotz). Orada $c_n = \int_{\mathbb{T}} e^{-in\theta} d\mu(\theta)$'dır, dolayısıyla $\nu$, $\mu$'nün $\theta \mapsto -\theta$ altındaki görüntüsüdür. $\mathbb{R}^n$ için karşıt Bochner'indir [@bochner1932].

::: theorem thm:pont-bochner (Bochner teoremi) {lean="none: Mathlib has no Bochner theorem"}
$\varphi$, $\mathbb{R}^n$ üzerinde sürekli bir fonksiyon olsun. $\varphi$ ancak ve ancak $\mathbb{R}^n$ üzerinde şu eşitliği sağlayan sonlu pozitif bir $\nu$ Borel ölçüsü varsa pozitif tanımlıdır:
$$ \varphi(x) = \int_{\mathbb{R}^n} e^{2\pi i x \cdot \xi} \, d\nu(\xi) \qquad \text{her nokta için: } x \in \mathbb{R}^n . $$ {#eq:pont-bochner}
Bu ölçü biriciktir ve $\nu(\mathbb{R}^n) = \varphi(0)$'dır.
:::

::: proof
$\varphi$'yi bir Gauss fonksiyonuyla çarpar, ters çevirir, bir zayıf-yıldız limiti alır ve hiç kütle yitirilmediğini kontrol ederiz. Sınırları yazılmayan integraller $\mathbb{R}^n$ üzerindedir ve $\mathcal{S}$, $C_0$, $C_c$, $\mathbb{R}^n$ üzerindeki fonksiyonların uzaylarıdır. Yönlerden biri @prop:pont-positive-measure önermesidir. $\varphi$ sürekli ve pozitif tanımlı olsun. $\varphi(0) = 0$ ise $\varphi = 0$'dır, dolayısıyla $\varphi(0) = 1$ olduğunu varsayabiliriz. $\varepsilon > 0$ için $\varphi_\varepsilon(x) = \varphi(x) e^{-\pi \varepsilon |x|^2}$ olsun. Bu fonksiyon sürekli ve integrallenebilirdir.

Adım 1: $\varphi_\varepsilon$ pozitif tanımlıdır. @thm:ftr-gaussian gereğince, bir $g > 0$ fonksiyonuyla $e^{-\pi\varepsilon|x|^2} = \int g(\xi) e^{2\pi i x \cdot \xi} \, d\xi$ olur. Demek ki $\varphi_\varepsilon$ için @eq:pont-positive-definite içindeki toplam, $g(\xi)$ ile $\varphi$'nin $z_j e^{2\pi i x_j \cdot \xi}$ sayılarıyla alınan toplamının çarpımının $\xi$ üzerinden integralidir. Bu toplamlar en az $0$'dır.

Adım 2: $\hat \varphi_\varepsilon \ge 0$'dır. $Q = [0, R]^n$ olsun. İki katlı
$$ \frac{1}{R^n} \int_Q \int_Q \varphi_\varepsilon(x - y) \, e^{-2\pi i (x - y) \cdot \xi} \, dx \, dy = \int \varphi_\varepsilon(t) \, e^{-2\pi i t \cdot \xi} \prod_{j=1}^n \max\Big( 0, 1 - \frac{|t_j|}{R} \Big) \, dt $$
integrali, $z_j = c \, e^{-2\pi i x_j \cdot \xi}$ olmak üzere $\sum_{j,k} \varphi_\varepsilon(x_j - x_k) z_j \overline{z_k}$ Riemann toplamlarının bir limitidir, dolayısıyla en az $0$'dır. $R \to \infty$ iken sağ taraf, baskın yakınsaklık gereğince $\hat \varphi_\varepsilon(\xi)$'ye yakınsar.

Adım 3: $\hat\varphi_\varepsilon$ integrallenebilirdir ve $\int \hat\varphi_\varepsilon = 1$'dir. Çarpma formülü (@thm:ftr-multiplication) ve @thm:ftr-gaussian gereğince $\delta > 0$ için şu geçerlidir:
$$ \int \hat\varphi_\varepsilon(\xi) \, e^{-\pi \delta |\xi|^2} \, d\xi = \int \varphi_\varepsilon(x) \, \delta^{-n/2} e^{-\pi |x|^2 / \delta} \, dx \le 1 , $$
çünkü $|\varphi_\varepsilon| \le 1$'dir. $\delta \to 0$ alın. Monoton yakınsaklık gereğince $\int \hat\varphi_\varepsilon \le 1$ olur. Demek ki ters çevirme (@thm:ftr-inversion) sürekli $\varphi_\varepsilon$ fonksiyonuna uygulanır ve şunu verir:
$$ \varphi_\varepsilon(x) = \int e^{2\pi i x \cdot \xi} \, d\nu_\varepsilon(\xi) , \qquad d\nu_\varepsilon = \hat\varphi_\varepsilon(\xi) \, d\xi . $$ {#eq:pont-regularized}
$x = 0$'da bu, $\nu_\varepsilon(\mathbb{R}^n) = 1$ verir.

Adım 4: ölçülerin bir limiti. $j \ge 1$ olmak üzere $g \mapsto \int g \, d\nu_{1/j}$ fonksiyonelleri $C_0$'ın dualinin birim yuvarındadır ve bu yuvar zayıf-yıldız kompakttır (@thm:wtop-alaoglu). @thm:tcpt-fip gereğince $\{\nu_{1/i} : i \ge j\}$ kümelerinin kapanışlarının ortak bir $\Lambda$ noktası vardır. Demek ki sonlu sayıda $g \in C_0$ için, her bir $\Lambda g$'nin $\int g \, d\nu_{1/j}$'ye istediğimiz kadar yakın olduğu istenildiği kadar büyük $j$'ler vardır. Özel olarak $g \ge 0$ için $\Lambda g \ge 0$'dır. Riesz teoremi (@thm:rmk-riesz) gereğince, $g \in C_c$ için $\Lambda g = \int g \, d\nu$ olan pozitif bir $\nu$ ölçüsü vardır. $\nu(\mathbb{R}^n) \le 1$'dir ve bu yüzden formül $C_0$ üzerinde geçerlidir.

Adım 5: $\nu$, $\varphi$'yi temsil eder. $f \in \mathcal{S}$ ve $\check f(\xi) = \int f(x) e^{2\pi i x \cdot \xi} \, dx$ olsun; bu, $C_0$'da bir fonksiyondur. @eq:pont-regularized ve Fubini teoremi gereğince $\int f \varphi_{1/j} = \int \check f \, d\nu_{1/j}$ olur. Sol taraf $\int f \varphi$'ye yakınsar, sağ taraf ise istenildiği kadar büyük $j$'ler için $\int \check f \, d\nu$'ye istenildiği kadar yaklaşır. Demek ki
$$ \int f(x) \varphi(x) \, dx = \int \check f \, d\nu = \int f(x) \, \psi(x) \, dx , \qquad \psi(x) = \int e^{2\pi i x \cdot \xi} \, d\nu(\xi) . $$ {#eq:pont-test}
Bu, bütün $f \in \mathcal{S}$'ler için geçerlidir, dolayısıyla hemen her yerde $\varphi = \psi$'dir.

Adım 6: kütle kaçmaz. Adım 4 yalnızca $\nu(\mathbb{R}^n) \le 1$ verir. Ama $\varphi$ süreklidir, @prop:pont-positive-measure gereğince $\psi$ de öyledir. Demek ki her yerde $\varphi = \psi$'dir ve $x = 0$'da $\nu(\mathbb{R}^n) = \psi(0) = \varphi(0) = 1$ elde ederiz.

İki ölçü $\varphi$'yi temsil ederse, @eq:pont-test bunların her $f \in \mathcal{S}$ için $\check f$'ye aynı integrali verdiğini gösterir. Bu fonksiyonlar $\mathcal{S}$'nin tamamıdır ve $C_0$'da yoğundur. Demek ki ölçüler @thm:rmk-riesz gereğince çakışır.
:::

Süreklilik gereklidir. $\varphi(0) = 1$ ve $x \ne 0$ için $\varphi(x) = 0$ olsun. Birbirinden farklı noktalar için @eq:pont-positive-definite içindeki matris birim matristir, dolayısıyla $\varphi$ pozitif tanımlıdır. Sürekli değildir, dolayısıyla @prop:pont-positive-measure gereğince hiçbir ölçü onu temsil etmez.

Teorem her $G$ LCA grubu için geçerlidir. Sürekli bir fonksiyon ancak ve ancak $\hat G$ üzerinde sonlu pozitif bir $\nu$ Radon ölçüsü için @eq:pont-measure biçiminde ise pozitif tanımlıdır ve $\nu$ biriciktir. Bunu Weil [@weil1940] kitabında ispatlar, biz ispatlamayız.

## Sonlu bir grup üzerinde bir test

$\mathbb{Z}/N\mathbb{Z}$ üzerinde teorem bir hesaba dönüşür. $Z(l) = \sum_j z_j e^{2\pi i jl/N}$ olsun. @eq:fagr-inversion ters çevirme formülü şunu verir:
$$ \sum_{j, k} f(j - k) \, z_j \overline{z_k} = \frac1N \sum_{l=0}^{N-1} \hat f(l) \, |Z(l)|^2 , \qquad \hat f(l) = \sum_j f(j) e^{-2\pi i jl/N} . $$ {#eq:pont-finite-positive}
$z \mapsto Z$, $\mathbb{C}^N$'nin birebir örten bir dönüşümü olduğundan $f$ ancak ve ancak her $l$ için $\hat f(l) \ge 0$ ise pozitif tanımlıdır.

::: algorithm alg:pont-positive ($\mathbb{Z}/N\mathbb{Z}$ üzerinde pozitif tanımlılık testi)
1. girdi: $f(0), \dots, f(N - 1)$ değerleri ve bir $\eta \ge 0$ toleransı.
2. $l = 0, \dots, N - 1$ için $\hat f(l)$'yi hesaplayın. $|\operatorname{Im} \hat f(l)| > \eta$ ya da $\operatorname{Re} \hat f(l) < -\eta$ ise yanlış döndürün.
3. çıktı: doğru.
:::

```go file=examples/N8/lca/lca.go region=positive
for l := range f {
    c := at(f, l)
    if math.Abs(imag(c)) > tol || real(c) < -tol {
        return false
    }
}
return true
```

$|j|$, $0$'a uzaklık olmak üzere, $\mathbb{Z}/64\mathbb{Z}$ üzerinde $f(j) = e^{-|j|}$ için $\hat f$'nin en küçük değeri $0.4621$'dir ve test doğru döndürür. $|j| \le 8$ için $f(j) = 1$, başka yerlerde $0$ olan kutu için en küçük değer $-3.5300$'dür ve test yanlış döndürür.

::: check chk:pont-positive-definite
1. $\varphi(0) = 0$ olan pozitif tanımlı bir fonksiyonun her yerde sıfır olduğunu gösterin.
2. $\sin 2\pi x$, $\mathbb{R}$ üzerinde pozitif tanımlı mıdır?
3. $\mathbb{R}$ üzerinde pozitif tanımlı $\varphi = 1$ fonksiyonuna hangi ölçü aittir?
:::
