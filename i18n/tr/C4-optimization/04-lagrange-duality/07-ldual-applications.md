---
title: Dual aracılığıyla çözülen iki problem
source: content/C4-optimization/04-lagrange-duality/07-ldual-applications.md
source_hash: "cf9faffd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda dual problemi çözmek primal problemi çözmekten daha kolaydır ve dual, cevap hakkında daha çok şey söyler. İlk problem, noktaları iki sınıfa ayıran bir yöntem olan, C. Cortes ve V. Vapnik'in [@cortes1995] destek vektör makinesidir. İkinci problem, E. T. Jaynes'in [@jaynes1957] en büyük entropili dağılımıdır.

## Destek vektör makinesi

$a_1, \dots, a_N \in \mathbb{R}^n$ noktalarının etiketleri $y_k \in \{ -1, +1 \}$ olsun. $+1$ etiketli noktalar bir yanda, $-1$ etiketli noktalar öbür yanda kalacak biçimde bir $\langle w, a \rangle + \beta = 0$ hiperdüzlemi arıyoruz. Böyle bir hiperdüzlem varsa birçok tane vardır. En iyisi, noktalardan en uzakta kalanıdır. $(w, \beta)$ çiftini, bütün $k$ için $y_k (\langle w, a_k \rangle + \beta) \ge 1$ olacak biçimde ölçekleyin. O zaman $\langle w, a \rangle + \beta = \pm 1$ hiperdüzlemleri, içinde hiç nokta bulunmayan ve genişliği $2 / \lVert w \rVert$ olan bir şeridi sınırlar.

::: definition def:ldual-svm (Destek vektör makinesi)
Etiketli $(a_k, y_k)$ noktaları için sert marjinli **destek vektör makinesi** (support vector machine, SVM) şu problemdir:
$$ \text{minimize edin: } \tfrac12 \lVert w \rVert^2 \quad \text{kısıtlar:} \quad y_k (\langle w, a_k \rangle + \beta) \ge 1 , \quad k = 1, \dots, N , $$ {#eq:ldual-svm}
burada değişkenler $w \in \mathbb{R}^n$ ve $\beta \in \mathbb{R}$'dir. Yeni bir $a$ noktası $\operatorname{sign}(\langle w, a \rangle + \beta)$ etiketini alır.
:::

::: lean def:ldual-svm
:::

Problem, $n + 1$ değişkenli ve $N$ kısıtlı dışbükey kuadratik bir programdır. Nokta sayısı $N$ çoğu zaman $n$'den çok büyüktür ve noktalar duale yalnızca iç çarpımları yoluyla girer.

::: proposition prop:ldual-svm-dual (SVM'nin duali) {lean="none: the computation of the dual and the existence of optimal points need strong duality, which Mathlib does not have"}
@eq:ldual-svm probleminin duali şudur:
$$ \text{maksimize edin: } \sum_k \lambda_k - \frac12 \Big\lVert \sum_k \lambda_k y_k a_k \Big\rVert^2 \quad \text{kısıtlar:} \quad \lambda \ge 0 , \quad \sum_k \lambda_k y_k = 0 . $$ {#eq:ldual-svm-dual}
İki sınıf da boş değilse ve bir hiperdüzlem onları kesin olarak ayırıyorsa, iki problemin de optimal noktaları vardır, değerleri eşittir ve $w^* = \sum_k \lambda^*_k y_k a_k$ olur.
:::

::: proof
Lagrange fonksiyonu şudur:
$$ \tfrac12 \lVert w \rVert^2 + \sum_k \lambda_k \big( 1 - y_k (\langle w, a_k \rangle + \beta) \big) = \tfrac12 \lVert w \rVert^2 - \Big\langle w, \sum_k \lambda_k y_k a_k \Big\rangle - \beta \sum_k \lambda_k y_k + \sum_k \lambda_k . $$
$\beta$'li terim yalnızca $\sum_k \lambda_k y_k = 0$ iken alttan sınırlıdır. $w$'li kısmın minimumu $w = \sum_k \lambda_k y_k a_k$ noktasındadır ve orada değeri $-\frac12 \lVert w \rVert^2$ olur. Bu, @eq:ldual-svm-dual problemini verir. Ölçeklenmiş kesin bir ayırıcı, bir $(w, \beta)$ ile kısıtları sağlar. O zaman $(2w, 2\beta)$ kısıtları kesin olarak sağlar ve bu bir Slater noktasıdır. Amaç fonksiyonu $0$ ile alttan sınırlıdır, bu yüzden @thm:ldual-strong-duality değerlerin eşitliğini ve dual optimal bir $\lambda^*$ verir. Primal problemin bir minimum noktası vardır. $+1$ etiketli bir nokta $\beta$'yı $1 - \langle w, a_k \rangle$ ile alttan, $-1$ etiketli bir nokta $-1 - \langle w, a_k \rangle$ ile üstten sınırlar. Bu yüzden bir olurlu $(w_0, \beta_0)$ için $\lVert w \rVert \le \lVert w_0 \rVert$ koşulunu sağlayan olurlu noktalar kompakt bir küme oluşturur ve amaç fonksiyonunun bu kümede bir minimumu vardır. @prop:ldual-kkt-gap gereğince Lagrange fonksiyonunun $w$'ye göre gradyanı $(w^*, \lambda^*)$ noktasında sıfırdır ve bu, $w^*$ için verilen formüldür.
:::

::: proposition prop:ldual-support-vectors (Destek vektörleri) {lean="none: the proof needs strong duality for this problem, which Mathlib does not have"}
$(w^*, \beta^*)$, @eq:ldual-svm problemini, $\lambda^*$ de @eq:ldual-svm-dual problemini çözsün. $\lambda^*_k > 0$ ise $y_k (\langle w^*, a_k \rangle + \beta^*) = 1$'dir, yani $a_k$ şeridin kenarındadır ve $\beta^* = y_k - \langle w^*, a_k \rangle$'dir.
:::

::: proof
KKT koşulları @prop:ldual-kkt-gap gereğince sağlanır ve tamamlayıcı gevşeklik denklemi verir. Denklemi $y_k$ ile çarpın ve $y_k^2 = 1$ eşitliğini kullanın.
:::

$\lambda^*_k > 0$ olan $a_k$ noktalarına **destek vektörleri** (support vectors) denir. Bunlar şeridin kenarında yer alır ve cevap yalnızca bunlara bağlıdır. Diğer noktalar şeridin dışında kaldıkça hareket edebilir ve $(w^*, \beta^*)$ değişmez. @fig:ldual-svm içindeki resim, üç destek vektörü olan $18$ noktalık bir küme gösterir.

::: figure fig:ldual-svm {fig=c4-ldual-svm width=0.75}
$-1$ etiketli dokuz nokta (içi boş) ve $+1$ etiketli dokuz nokta (içi dolu). Düz çizgi SVM'nin $120 a_1 + 50 a_2 = 449$ hiperdüzlemidir, kesikli çizgiler ise genişliği $1.4$ olan şeridi sınırlar. Daire içine alınmış $(1.9, 2.6)$, $(3.0, 3.6)$ ve $(4.0, 1.2)$ noktaları destek vektörleridir; çarpanları $\lambda^* \approx 1.020$, $0.824$ ve $0.196$'dır.
:::

@eq:ldual-svm-dual duali noktaları yalnızca $\langle a_k, a_l \rangle$ sayıları yoluyla kullanır. Daha yüksek boyutlu bir uzaya giden bir $\psi$ dönüşümü $a_k$ yerine $\psi(a_k)$ koyabilir ve iç çarpımların yerine bir *çekirdek* $K(a_k, a_l) = \langle \psi(a_k), \psi(a_l) \rangle$ koyabilir. $\psi$ uzun olsa bile çekirdek çoğu zaman ucuzdur: $(1 + \langle a, b \rangle)^2$, derecesi en çok $2$ olan bütün tek terimlilerin uygun ağırlıklarla oluşturduğu vektörlerin iç çarpımıdır. O zaman sınıfların yalnızca dönüşümden sonra ayrılabilir olması yeter ve yeni bir noktanın etiketi $\sum_k \lambda^*_k y_k K(a_k, a) + \beta^*$ ifadesinin işaretidir. @exr:ldual-cortes-vapnik alıştırmasında XOR örüntüsünün dört noktası bu yolla ayrılır.

## Yumuşak marjin

Hiçbir hiperdüzlem sınıfları ayırmıyorsa @eq:ldual-svm probleminin olurlu noktası yoktur. Yumuşak marjin, bir noktanın kısıtını $C \xi_k$ maliyetiyle ihlal etmesine izin verir:
$$ \text{minimize edin: } \tfrac12 \lVert w \rVert^2 + C \sum_k \xi_k \quad \text{kısıtlar:} \quad y_k (\langle w, a_k \rangle + \beta) \ge 1 - \xi_k , \quad \xi \ge 0 . $$ {#eq:ldual-soft-margin}
Yeni değişkenler duali tek bir yerde değiştirir. $\eta_k \ge 0$, $\xi_k \ge 0$ kısıtının çarpanı olmak üzere $(C - \lambda_k - \eta_k) \xi_k$ ifadesinin $\xi_k$ üzerinden infimumu yalnızca $\lambda_k + \eta_k = C$ iken sonludur. Böylece dual, $\lambda \ge 0$ yerine $0 \le \lambda_k \le C$ kutusu konmuş @eq:ldual-svm-dual problemidir. Şeridin içinde ya da yanlış tarafta olan bir noktada $\xi^*_k > 0$'dır, dolayısıyla tamamlayıcı gevşeklik gereğince $\eta^*_k = 0$ ve $\lambda^*_k = C$'dir. @fig:ldual-soft-margin içindeki resimde görüldüğü gibi küçük bir $C$ çok sayıda destek vektörü olan geniş bir şerit, büyük bir $C$ dar bir şerit verir.

::: figure fig:ldual-soft-margin {fig=c4-ldual-soft-margin width=0.95}
@fig:ldual-svm içindeki noktalar, her sınıfta yanlış tarafta bulunan iki nokta daha eklenmiş hâlde. Her panel bir $C$ değeri için yumuşak marjini gösterir. (a) $C = 0.05$: şeridin genişliği $3.70$, $18$ destek vektörü. (b) $C = 0.2$: genişlik $2.62$, $12$ destek vektörü. (c) $C = 10$: genişlik $2.15$, $10$ destek vektörü. Destek vektörleri daire içine alınmıştır. Her panelde eklenen dört nokta yanlış taraftadır.
:::

Dualde tek bir denklem ve bir kutu vardır; bu da her seferinde iki çarpanı değiştirmeyi akla getirir. $\lambda_i$'yi $y_i t$ kadar, $\lambda_j$'yi $-y_j t$ kadar kaydırın. Bu, $\sum_k \lambda_k y_k$ değerini sabit tutar ve $w$, $t (a_i - a_j)$ kadar kayar. Bu doğru boyunca dual amaç fonksiyonu, ikinci türevi $-\lVert a_i - a_j \rVert^2$ olan, $t$'nin içbükey kuadratik bir fonksiyonudur. Bu yüzden en iyi $t$ bir formülle bulunur ve kutuya göre kırpılır. Bu, J. Platt'ın *ardışık minimal optimizasyon* denen yöntemidir. Burada bütün çiftler sırayla alınır [@platt1998].

::: algorithm alg:ldual-svm-coordinate (SVM duali için çiftli koordinat artırma) {lean="none: the routine is an iterative method on floating point numbers with a tolerance, and Mathlib has no specification for its output"}
Girdi: $a_k$ noktaları, $y_k$ etiketleri, $C$ sınırı (ya da $+\infty$), bir tolerans.
1. $\lambda \leftarrow 0$, $w \leftarrow 0$
2. $a_i \ne a_j$ olan her $i \ne j$ çifti için:
3.     $k = i, j$ için $G_k \leftarrow 1 - y_k \langle w, a_k \rangle$ olsun
4.     $t \leftarrow (y_i G_i - y_j G_j) / \lVert a_i - a_j \rVert^2$ olsun; $\lambda_i + y_i t$ ve $\lambda_j - y_j t$ değerleri $[0, C]$ içinde kalacak biçimde kırpın
5.     $\lambda_i \leftarrow \lambda_i + y_i t$, $\lambda_j \leftarrow \lambda_j - y_j t$, $w \leftarrow w + t (a_i - a_j)$
6. hiçbir $\lvert t \rvert$ toleransı aşmayana kadar 2. adımı yineleyin
7. $\beta \leftarrow$ $0 < \lambda_k < C$ olan $k$ değerleri üzerinden $y_k - \langle w, a_k \rangle$ değerlerinin ortalaması olsun
:::

$G_k$ sayısı dual amaç fonksiyonunun $\lambda_k$'ya göre kısmi türevidir. Bu yüzden 4. adım doğru üzerinde bir Newton adımıdır ve kuadratik bir fonksiyon için kesindir. Adım 7, @prop:ldual-support-vectors önermesini kullanır. Her $\lambda_k$ değeri $0$ ya da $C$ ise adım 7'deki ortalamada hiç terim yoktur. O zaman KKT koşulları $\beta$ için yalnızca sınırlar verir: marjin $\lambda_k = 0$ olan yerde en az $1$, $\lambda_k = C$ olan yerde en çok $1$'dir. Sınırlar arasındaki her $\beta$ işe yarar ve program orta noktayı alır. Her adım $O(n)$ işleme mal olur ve `examples/C4/dual/` içindeki program @fig:ldual-svm içindeki cevaba $10^{-9}$ duyarlıkla ulaşır.

```go file=examples/C4/dual/dual.go region=svm-pair
for k := range d {
    d[k] = a[i][k] - a[j][k]
}
eta := dot(d, d) // the curvature of the dual along the pair
if eta == 0 {
    continue
}
gi, gj := 1-y[i]*dot(w, a[i]), 1-y[j]*dot(w, a[j]) // partial derivatives of the dual
t := (y[i]*gi - y[j]*gj) / eta
lo1, hi1 := box(lam[i], y[i], C)  // keep λ_i + y_i t in [0, C]
lo2, hi2 := box(lam[j], -y[j], C) // keep λ_j − y_j t in [0, C]
t = math.Min(math.Max(t, math.Max(lo1, lo2)), math.Min(hi1, hi2))
lam[i] += y[i] * t
lam[j] -= y[j] * t
addScaled(w, t, d) // w = Σ λ_k y_k a_k moves by t (a_i − a_j)
```

## En büyük entropi

Bir zarın yüzleri $1, \dots, 6$'dır ve bildiğimiz tek şey, çok sayıda atışın ortalamasının $4.5$ olduğudur. Yüzler üzerinde hangi $p$ dağılımını varsaymalıyız? Jaynes, *entropisi* $H(p) = -\sum_k p_k \log p_k$ en büyük olan dağılımı önerdi; burada $0 \log 0 = 0$'dır. Entropi en büyük değeri olan $\log 6$'yı düzgün dağılımda alır, hep aynı yüzü gösteren bir zar için ise $0$'dır. Yani bu seçim, verinin izin verdiği en az bilgiyi ekler.

Genel durumda $N$ sonuç vardır, her $k$ sonucunun bir özellik vektörü $f_k \in \mathbb{R}^d$ vardır ve $m = \sum_k p_k f_k$ ortalamaları verilmiştir. Problem şudur:
$$ \text{maksimize edin: } H(p) \quad \text{kısıtlar:} \quad p \in \Delta_N , \quad \sum_k p_k f_k = m . $$ {#eq:ldual-max-entropy}
$-H$ fonksiyonu, dışbükey $p_k \log p_k$ fonksiyonlarının toplamı olarak dışbükeydir. Şunları tanımlayın:
$$ Z(\theta) = \sum_k e^{\langle \theta, f_k \rangle} , \qquad p_\theta(k) = \frac{e^{\langle \theta, f_k \rangle}}{Z(\theta)} , \qquad \theta \in \mathbb{R}^d . $$

::: proposition prop:ldual-max-entropy (Dual aracılığıyla en büyük entropi) {lean="none: Mathlib has no maximum entropy result for exponential families, and the proof needs long gradient computations"}
Ortalamaları $m$ olan her $p$ dağılımı ve her $\theta$ için şu sağlanır:
$$ H(p) \le \log Z(\theta) - \langle \theta, m \rangle . $$ {#eq:ldual-entropy-bound}
$\theta^*$, $\phi(\theta) = \log Z(\theta) - \langle \theta, m \rangle$ dışbükey fonksiyonunu minimize ederse $p_{\theta^*}$ dağılımının ortalamaları $m$'dir ve bu dağılım @eq:ldual-max-entropy probleminin tek çözümüdür.
:::

::: proof
Eşitliği yalnızca $t = 1$ iken sağlanan $\log t \le t - 1$ eşitsizliğini kullanın. $p_k > 0$ olan $k$ üzerinden toplayınca şu bulunur:
$$ \sum_k p_k \log \frac{p_\theta(k)}{p_k} \le \sum_k p_k \Big( \frac{p_\theta(k)}{p_k} - 1 \Big) \le 1 - 1 = 0 . $$
Böylece $H(p) \le -\sum_k p_k \log p_\theta(k) = \sum_k p_k \big( \log Z(\theta) - \langle \theta, f_k \rangle \big) = \log Z(\theta) - \langle \theta, m \rangle$ olur. Eşitlik, $p_k > 0$ olan yerde $p_\theta(k) = p_k$ olmasını gerektirir ve $\sum_{p_k > 0} p_\theta(k) = 1$ olur. Her $p_\theta(k)$ pozitif olduğundan bu, $p = p_\theta$ demektir.

$\log Z$ fonksiyonu, $\theta$'nın doğrusal fonksiyonlarının log-sum-exp'idir, bu yüzden $\phi$, @prop:cvxf-log-sum-exp gereğince dışbükeydir. Gradyanı $\nabla \phi(\theta) = \sum_k p_\theta(k) f_k - m$ olur. Bir minimum noktasında gradyan sıfırdır, bu yüzden $p_{\theta^*}$ dağılımının ortalamaları $m$'dir. Bunun için sınır eşitlikle sağlanır, dolayısıyla ortalamaları $m$ olan dağılımlar arasında en büyük entropi $p_{\theta^*}$ dağılımınındır ve böyle tek dağılım odur.
:::

@eq:ldual-entropy-bound sınırı zayıf dualitedir ve $\phi$, dual fonksiyonun negatifidir. Ortalamalar için $-\theta$ çarpanını, $\sum_k p_k = 1$ için en iyi çarpanı alın. O zaman Lagrange fonksiyonunun infimumu $\langle \theta, m \rangle - \log Z(\theta)$ olur (@exr:ldual-die). Primal problemin $N$ bilinmeyeni vardır, dualin yalnızca $d$ tanesi. Cevap bir Gibbs dağılımı biçimindedir: özelliklerin doğrusal bir fonksiyonunun üstelidir. @exr:kkt-entropy bunu KKT koşullarından bulmuştu. Dual pürüzsüz ve dışbükeydir ve Hesse matrisi $p_\theta$ altında özelliklerin kovaryans matrisidir, bu yüzden Newton yöntemi ona uygundur.

::: algorithm alg:ldual-max-entropy (Dual üzerinde Newton yöntemiyle en büyük entropi) {lean="none: the routine is an iterative Newton method on floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f_1, \dots, f_N \in \mathbb{R}^d$ özellikleri, $m$ ortalamaları, bir tolerans.
1. $\theta \leftarrow 0$
2. $p_\theta$'yı, $g = \sum_k p_\theta(k) f_k - m$ gradyanını ve $\bar f = g + m$ olmak üzere $H = \sum_k p_\theta(k) (f_k - \bar f)(f_k - \bar f)^{\mathsf T}$ kovaryansını hesaplayın
3. $\lVert g \rVert$ toleransın altındaysa durun
4. $H s = g$ denklemini çözün
5. $t = 1$ değerinden başlayarak $\phi(\theta - ts) \le \phi(\theta) - \frac14 t \langle g, s \rangle$ olana kadar $t$'yi yarıya bölün
6. $\theta \leftarrow \theta - ts$ olsun ve 2. adıma gidin
:::

```go file=examples/C4/dual/dual.go region=max-entropy
phi, g, H := entropyDual(f, m, theta) // φ(θ), its gradient E_θ f − m and its Hessian Cov_θ f
if math.Sqrt(dot(g, g)) <= tol {
    break
}
lu, err := linsys.Factor(H, true)
if err != nil {
    return nil, nil, steps, err
}
dir := lu.Solve(g) // the Newton step is −H⁻¹g
t := 1.0
for {
    next := append([]float64(nil), theta...)
    addScaled(next, -t, dir)
    if v, _, _ := entropyDual(f, m, next); v <= phi-0.25*t*dot(g, dir) || t < 1e-12 {
        theta = next
        break
    }
    t /= 2
}
```

Zar için $f_k = k$ ve $d = 1$'dir. Cevap, $r = e^{\theta^*}$ olmak üzere $p_k = r^k / \sum_l r^l$ biçimindedir; altı yüze kırpılmış bir geometrik dağılımdır. $\sum_k (k - 4.5) r^k = 0$ denkleminin kökü $r \approx 1.4493$'tür. Bu kök, $\theta = 0$ noktasından başlayarak $\lvert g \rvert$ üzerinde $10^{-12}$ toleransıyla dört Newton adımında bulunur. Entropi $1.6136$'dır, yani $\log 6 \approx 1.7918$ değerinden küçüktür ve $\phi(\theta^*)$ değerine $10^{-12}$ duyarlıkla eşittir. @fig:ldual-max-entropy içindeki resim dağılımı gösterir. $1$ ile $6$ arasında kesin olarak yer alan her ortalama için dualin bir minimum noktası vardır, çünkü $p_\theta$'nın ortalaması $\theta \to \infty$ iken $6$'ya, $\theta \to -\infty$ iken $1$'e yakınsar.

::: figure fig:ldual-max-entropy {fig=c4-ldual-max-entropy width=0.7}
Ortalaması $4.5$ olan bir zarın yüzleri üzerinde en büyük entropili dağılım. Olasılıklar yaklaşık $0.054$, $0.079$, $0.114$, $0.165$, $0.240$ ve $0.347$'dir. Her biri kendinden öncekinin $1.449$ katıdır. Kesikli çizgi, ortalama $3.5$ için cevap olan $\frac16$ düzgün dağılımıdır.
:::

Bir dağılımı en az maliyetle bir başkasının üzerine taşıyan optimal taşıma, duali yararlı olan üçüncü bir problemdir. Dualinde her yer için bir fiyat vardır ve bu dual, Bölüm 5'teki türden bir doğrusal programdır.

::: check chk:ldual-applications
Gerçek doğru üzerindeki $a_1 = 0$ ve $a_2 = 2$ noktalarının etiketleri $-1$ ve $+1$'dir. @eq:ldual-svm-dual dualini çözün ve $w^*$, $\beta^*$ ile şeridin genişliğini bulun.
:::
