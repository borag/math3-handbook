---
title: Sürekli kısmi türevler
source: content/N2-multivariable-calculus/04-total-derivative/05-tot-c1.md
source_hash: "ff18e4ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam türevin tanımı, bütün yönler üzerinden aynı anda bir limit ister ve bunu elle kontrol etmek çoğu zaman zordur. Kısmi türevleri hesaplamak kolaydır, ama @sec:tot-not-enough kısmında gördüğümüz gibi varlıkları yetmez. Bu kısım, sürekliliklerinin yettiğini gösteriyor.

::: definition def:class-c1-rn ($C^1$ sınıfı)
$\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümünün bütün $\partial_j f_i$ kısmi türevleri $U$'nun her noktasında varsa ve $U$ üzerinde sürekliyse, $\mathbf{f}$ dönüşümüne $U$ üzerinde $C^1$ sınıfından ya da **sürekli türevlenebilir dönüşüm** (continuously differentiable map) denir. Bu dönüşümlerin kümesini $C^1(U)$ ile gösteririz.
:::

::: lean def:class-c1-rn
:::

::: theorem thm:c1-implies-differentiable (Sürekli kısmi türevler bir türev verir)
$\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümü $U$ üzerinde $C^1$ sınıfından olsun. O zaman $\mathbf{f}$, $U$'nun her $\mathbf{a}$ noktasında türevlenebilirdir ve $D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h}$ olur.
:::

::: lean thm:c1-implies-differentiable
:::

İspatın fikri, @fig:tot-c1-proof-path içindeki gibi $\mathbf{a}$ noktasından $\mathbf{a} + \mathbf{h}$ noktasına eksenler boyunca, her seferinde bir koordinatı değiştirerek gitmektir. Yolun her parçasında yalnızca bir koordinat hareket eder, bu yüzden N1'deki ortalama değer teoremi uygulanır. Kısmi türevlerin sürekliliği de hataları denetler.

::: figure fig:tot-c1-proof-path {fig=n2-c1-proof-path width=0.6}
$n = 2$ için ispatın yolu. Yol, $\mathbf{a}$ noktasından $x$ eksenine paralel olarak $\mathbf{p}_1 = \mathbf{a} + h_1\mathbf{e}_1$ noktasına, oradan $y$ eksenine paralel olarak $\mathbf{p}_2 = \mathbf{a} + \mathbf{h}$ noktasına gider. Yol $B(\mathbf{a}, r)$ yuvarının içinde kalır. Ortalama değer teoremi birinci parçada bir $\mathbf{q}_1$ noktası, ikinci parçada bir $\mathbf{q}_2$ noktası verir.
:::

::: proof
@prop:tot-coordinates gereğince $m = 1$ durumunu ele almak yeterlidir, yani $f \colon U \to \mathbb{R}$ olsun. $B(\mathbf{a}, r) \subseteq U$ olacak şekilde bir $r > 0$ seçin ve $\lVert \mathbf{h} \rVert < r$ olsun. $\mathbf{p}_0 = \mathbf{a}$ ve $k = 1, \dots, n$ için $\mathbf{p}_k = \mathbf{a} + h_1\mathbf{e}_1 + \dots + h_k\mathbf{e}_k$ alalım. Böylece $\mathbf{p}_n = \mathbf{a} + \mathbf{h}$ olur. $\mathbf{p}_{k-1}$ noktasından $\mathbf{p}_k$ noktasına giden doğru parçasının her noktası $\mathbf{a}$'dan, koordinatlarının mutlak değeri $\mathbf{h}$'nin koordinatlarının mutlak değerini aşmayan bir vektörle ayrılır. Bu yüzden $\mathbf{a}$ noktasına uzaklığı en çok $\lVert \mathbf{h} \rVert$ kadardır ve doğru parçası $B(\mathbf{a}, r)$ içinde kalır.

$k$'yi sabitleyin ve 0 ile $h_k$ arasındaki $t$ için $\varphi(t) = f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$ alın. $\varphi$'nin $t$ noktasındaki fark bölümü, $f$'nin $\mathbf{p}_{k-1} + t\mathbf{e}_k$ noktasında $\mathbf{e}_k$ boyunca aldığı fark bölümüdür. Dolayısıyla $\varphi'(t) = \partial_k f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$ olur ve $\varphi$ bu aralıkta türevlenebilir, dolayısıyla süreklidir. Ortalama değer teoremine (@thm:mean-value) göre, $\mathbf{p}_{k-1}$ ile $\mathbf{p}_k$ arasındaki doğru parçasında şu eşitliği sağlayan bir $\mathbf{q}_k$ noktası vardır:
$$ f(\mathbf{p}_k) - f(\mathbf{p}_{k-1}) = \varphi(h_k) - \varphi(0) = h_k \, \partial_k f(\mathbf{q}_k) . $$
$h_k = 0$ için bu eşitlik $\mathbf{q}_k = \mathbf{p}_{k-1}$ ile geçerlidir. Bu eşitlikleri $k = 1, \dots, n$ için toplarız. Soldaki toplam teleskopik olarak sadeleşir ve şunu elde ederiz:
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - \sum_{k=1}^n \partial_k f(\mathbf{a}) \, h_k = \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big) h_k . $$
@eq:rn-cauchy-schwarz ile verilen Cauchy-Schwarz eşitsizliği gereğince sağ tarafın mutlak değeri en çok $\lVert \mathbf{h} \rVert \, \rho(\mathbf{h})$ olur; burada $\rho(\mathbf{h})$ şudur:
$$ \rho(\mathbf{h}) = \Big( \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big)^2 \Big)^{1/2} . $$
Her $\mathbf{q}_k$ için $\lVert \mathbf{q}_k - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$ olur. $\varepsilon > 0$ alalım. Her $\partial_k f$, $\mathbf{a}$ noktasında sürekli olduğundan, $0 < \delta \le r$ olacak şekilde öyle bir $\delta$ vardır ki bütün $k$ ve $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ koşulunu sağlayan bütün $\mathbf{x}$ için $|\partial_k f(\mathbf{x}) - \partial_k f(\mathbf{a})| < \varepsilon/\sqrt{n}$ olur. O zaman $0 < \lVert \mathbf{h} \rVert < \delta$ için $\rho(\mathbf{h}) < \varepsilon$ buluruz. Bu, matrisi $J_f(\mathbf{a})$ olan $\mathbf{h} \mapsto \sum_k \partial_k f(\mathbf{a}) h_k$ doğrusal dönüşümü için @eq:tot-derivative bağıntısını ispatlar.
:::

İspat, teoremin varsaydığından azını kullanır. Kısmi türevlerin $\mathbf{a}$ çevresindeki bir yuvarda var olmasını ve yalnızca $\mathbf{a}$ noktasında sürekli olmasını ister. @exr:tot-weaker-c1 varsayımı daha da zayıflatır.

::: example ex:tot-c1-examples ($C^1$ sınıfından dönüşümler)
$x_1, \dots, x_n$ değişkenlerinin polinomları $\mathbb{R}^n$ üzerinde $C^1$ sınıfındandır: kısmi türevleri yine polinomdur ve @prop:top-continuity-rules gereğince süreklidir. $C^1$ fonksiyonların toplamları, çarpımları ve oranları tanımlı oldukları yerde $C^1$ sınıfındandır. $g$ bir $C^1$ fonksiyonu ise $e^{g}$, $\sin g$ ve $\cos g$ fonksiyonları da, N1'deki tek değişkenli kurallar gereğince öyledir. Örneğin @ex:tot-polar-jacobian örneğindeki $\mathbf{P}$ kutupsal dönüşümü $\mathbb{R}^2$ üzerinde $C^1$ sınıfındandır, dolayısıyla her noktada türevlenebilirdir. @ex:tot-partial-examples örneğindeki $g(x, y, z) = x e^{yz}$ için de aynısı geçerlidir.

@ex:tot-bad-function örneğindeki $f$ fonksiyonu, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ açık kümesi üzerinde $C^1$ sınıfındandır. Şu kısmi türevi ise orijinde sürekli değildir:
$$ f_x(x, y) = \frac{y(y^2 - x^2)}{(x^2 + y^2)^2} \qquad \big((x, y) \ne (0, 0)\big) $$
$x = 0$ doğrusu üzerinde $1/y$'ye eşittir, oysa $f_x(0, 0) = 0$'dır.
:::

Kavramlarımız arasındaki gerektirmeler bir zincir oluşturur:
$$ \begin{aligned} C^1 \text{, şu noktanın bir komşuluğunda: } \mathbf{a} &\;\Longrightarrow\; \text{şu noktada türevlenebilir: } \mathbf{a} \\ &\;\Longrightarrow\; \text{şu noktada bütün yönlü türevler var: } \mathbf{a} \\ &\;\Longrightarrow\; \text{şu noktada bütün kısmi türevler var: } \mathbf{a} . \end{aligned} $$
@sec:tot-not-enough kısmındaki örnekler, son iki okun tersinin doğru olmadığını gösterir.

::: pitfall pit:tot-c1-not-necessary (Türevlenebilir bir dönüşüm $C^1$ sınıfından olmak zorunda değildir)
İlk okun tersi de doğru değildir. $\mathbb{R}^2$ içinde $\mathbf{x} \ne \mathbf{0}$ için $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$ ve $f(\mathbf{0}) = 0$ olsun. O zaman $|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$ olur, bu yüzden $f$, $\mathbf{0}$ noktasında türevlenebilirdir ve $Df(\mathbf{0}) = 0$'dır. Ama @exr:tot-differentiable-not-c1 alıştırmasının gösterdiği gibi $f_x$'in orijinde limiti yoktur. Bu, N1'deki $x^2 \sin(1/x)$ örneğinin iki değişkenli hâlidir.
:::

::: check chk:tot-c1
$f(x, y) = \sin(x^2 y) + e^{x - y}$ fonksiyonunun neden $\mathbb{R}^2$'nin her noktasında türevlenebilir olduğunu açıklayın ve $Df(0, 0)$ değerini bulun.
:::
