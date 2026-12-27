---
title: Türetmeler
source: content/G4-manifolds/02-tangent-spaces/03-tgt-derivations.md
source_hash: "5acd5c74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:tgt-velocities kısmında, $S^2$ üzerindeki bir teğet vektörün fonksiyonlara, çarpım kuralını sağlayan doğrusal bir dönüşümle etki ettiğini gördük. Şimdi bu özelliği tanım olarak alıyoruz. Tanım yalnızca $M$ üzerindeki pürüzsüz fonksiyonları kullanır, bu yüzden etrafında bir uzay olsun ya da olmasın her manifoldda işler.

## Bir noktada türetmeler

$C^\infty(M)$ kümesi, noktasal toplam ve sayılarla çarpma altında bir vektör uzayıdır ve iki pürüzsüz fonksiyonun $fg$ çarpımı pürüzsüzdür. Bir haritada $\widehat{fg} = \hat{f}\hat{g}$ olur; bu, $\mathbb{R}^n$'nin bir açık kümesi üzerindeki pürüzsüz fonksiyonların çarpımıdır.

::: definition def:tgt-derivation (Bir noktada türetme)
$M$ bir pürüzsüz manifold ve $p \in M$ olsun. Şu koşulu sağlayan doğrusal bir $v \colon C^\infty(M) \to \mathbb{R}$ dönüşümüne **bir noktada türetme** (derivation at a point), daha açıkça $p$ noktasında bir türetme denir:
$$ v(fg) = f(p) \, v(g) + g(p) \, v(f) \qquad \text{şu fonksiyonların her biri için: } f, g \in C^\infty(M) . $$ {#eq:tgt-leibniz}
:::

::: lean def:tgt-derivation
:::

@eq:tgt-leibniz denklemi, $p$ noktasındaki çarpım kuralı ya da Leibniz kuralıdır. $f$ ve $g$ fonksiyonlarının değerleri yalnızca $p$ noktasında devreye girer.

::: definition def:tgt-tangent-space (Teğet uzay)
$p$ noktasındaki türetmelerin kümesine $M$'nin $p$ noktasındaki teğet uzayı, kısaca **manifoldun teğet uzayı** (tangent space of the manifold) denir ve bu küme $T_pM$ ile gösterilir. $T_pM$, şu işlemlerle bir vektör uzayıdır:
$$ (v + w)(f) = v(f) + w(f) , \qquad (cv)(f) = c \, v(f) . $$
$T_pM$ kümesinin bir elemanına $M$'nin $p$ noktasındaki **teğet vektör** (tangent vector) denir.
:::

::: lean def:tgt-tangent-space
:::

$p$ noktasındaki iki türetmenin toplamı yine $p$ noktasında bir türetmedir, çünkü @eq:tgt-leibniz denkleminin iki tarafı da $v$ bakımından doğrusaldır. Dolayısıyla $T_pM$, $C^\infty(M)$ uzayının dual uzayının bir alt uzayıdır ve bu dual uzay sonsuz boyutludur. Bu kısmın teoremi, $n$ boyutlu bir manifold için $T_pM$ uzayının boyutunun $n$ olduğunu söyler.

::: example ex:tgt-directional (Yönlü türevler)
$\mathbf{a} \in \mathbb{R}^n$ ve $\mathbf{v} \in \mathbb{R}^n$ olsun. Kısmi türevler için çarpım kuralı gereğince şu yönlü türev, $\mathbf{a}$ noktasında bir türetmedir:
$$ D_{\mathbf{v}}|_{\mathbf{a}} f = D_{\mathbf{v}} f(\mathbf{a}) = \sum_{i=1}^n v^i \, \frac{\partial f}{\partial x^i}(\mathbf{a}) $$
Özellikle $\partial/\partial x^i|_{\mathbf{a}} \colon f \mapsto \partial_i f(\mathbf{a})$ kısmi türevleri $\mathbf{a}$ noktasında türetmelerdir. $S^2$ üzerinde bir eğrinin hızı, @eq:tgt-velocity-derivative ile bir türetme verir.
:::

$C^\infty(M)$ üzerindeki her doğrusal dönüşümün bir türetme olduğu doğru değildir. $\mathbb{R}$ üzerinde $f \mapsto f(0)$ dönüşümü doğrusaldır ama $f = g = 1$ için @eq:tgt-leibniz denkleminin solu $1$, sağı $2$ verir. $f \mapsto f''(0)$ dönüşümü de türetme değildir, çünkü $(fg)'' = f''g + 2f'g' + fg''$ ifadesinde fazladan $2f'(0)g'(0)$ terimi vardır. Bir türetme, $f$'nin yalnızca $p$ noktasındaki birinci türevlerini görür. @fig:tgt-derivation içindeki resim bunu gösterir: $D_{\mathbf{v}} f(\mathbf{a})$, $f$ grafiğinin $\mathbf{a}$ noktasından $\mathbf{v}$ yönünde geçen doğru üzerindeki eğimidir.

::: figure fig:tgt-derivation {fig=g4-tgt-derivation width=1.0}
Eğim olarak bir türetme. (a) $f(x, y) = 1 + x^2/2 - y^2/3 + xy/4$ fonksiyonunun düzlem üzerindeki grafiği; $\mathbf{a} = (0.5, 0.5)$ noktasından $\mathbf{v} = (1, 0.6)$ yönünde geçen doğru, grafiğin bu doğrunun üstündeki eğrisi ve bu eğrinin $\mathbf{a}$ noktasındaki teğet doğrusu. (b) Teğet doğrusu aynı olan $t \mapsto f(\mathbf{a} + t\mathbf{v})$ fonksiyonu; teğet doğrunun eğimi $D_{\mathbf{v}} f(\mathbf{a})$'dır.
:::

::: proposition prop:tgt-constants (Türetmeler sabitleri yok eder)
$v \in T_pM$ olsun. O zaman her sabit $c$ fonksiyonu için $v(c) = 0$ olur. $f(p) = g(p) = 0$ ise $v(fg) = 0$ olur.
:::

::: proof
@eq:tgt-leibniz denkleminde $f = g = 1$ alırsak $v(1) = v(1 \cdot 1) = 1 \cdot v(1) + 1 \cdot v(1) = 2v(1)$ buluruz. Yani $v(1) = 0$ ve doğrusallıkla $v(c) = c \, v(1) = 0$ olur. $f(p) = g(p) = 0$ ise @eq:tgt-leibniz denkleminin sağındaki iki terim de sıfırdır.
:::

::: lean prop:tgt-constants
:::

## Türetmeler yereldir

Bir türetme, $M$'nin tamamı üzerindeki fonksiyonlar için tanımlıdır. Yalnızca $f$'nin $p$ yakınındaki değerlerine bağlı olmasını bekleriz. Bunu ispatlamak için $p$ yakınında $1$, $p$'den uzakta $0$ olan fonksiyonlara ihtiyacımız var. Bölüm 4 bu tümsek fonksiyonlarını özenle inceler. Burada ihtiyacımız olanı kuruyoruz.

::: lemma lem:tgt-bump (Bir tümsek fonksiyonu)
$W$, $M$'nin bir $p$ noktasının açık bir komşuluğu olsun. $0 \le \beta \le 1$ olan, $p$'nin açık bir komşuluğunda $\beta = 1$ olan ve $W$ içindeki bir kompakt $K$ kümesinin dışında $\beta = 0$ olan bir $\beta \in C^\infty(M)$ vardır.
:::

::: proof
$t > 0$ için $g(t) = e^{-1/t}$ ve $t \le 0$ için $g(t) = 0$ olsun. Bu fonksiyon, N1 içindeki @ex:tay-flat örneğinin argümanıyla $\mathbb{R}$ üzerinde pürüzsüzdür. Payda pozitif olduğu için $H(t) = g(t)/\big( g(t) + g(1 - t) \big)$ de pürüzsüzdür. $t \le 0$ için $H = 0$, $t \ge 1$ için $H = 1$ ve $0 \le H \le 1$ olur.

$p$ noktasında $U \subseteq W$ ve $\varphi(p) = \mathbf{0}$ olan bir pürüzsüz harita $(U, \varphi)$ alın. Ayrıca $\mathbf{0}$ merkezli kapalı $\bar{B}_{2r}$ yuvarı $\varphi(U)$ içinde kalacak şekilde bir $r > 0$ seçin. Şu fonksiyon
$$ b(\mathbf{x}) = H\Big( \frac{4r^2 - \lVert \mathbf{x} \rVert^2}{3r^2} \Big) $$
$\mathbb{R}^n$ üzerinde pürüzsüzdür; $\lVert \mathbf{x} \rVert \le r$ için $1$'e, $\lVert \mathbf{x} \rVert \ge 2r$ için $0$'a eşittir. $U$ üzerinde $\beta = b \circ \varphi$, $U$ dışında $\beta = 0$ olsun. $K = \varphi^{-1}(\bar{B}_{2r})$ kümesi, kompakt bir kümenin sürekli $\varphi^{-1}$ dönüşümü altındaki görüntüsü olarak kompakttır. $M$ Hausdorff olduğundan $K$ kapalıdır. $U$ açık kümesi üzerinde $\beta$, $b$ ile haritanın bileşkesi olarak pürüzsüzdür. $M \setminus K$ açık kümesi üzerinde $\beta = 0$ olur. Bu iki açık küme $M$'yi örter, bu yüzden $\beta$ pürüzsüzdür. $\beta$, $p$'yi içeren $\varphi^{-1}(B_r)$ açık kümesi üzerinde $1$'e eşittir.
:::

::: lean lem:tgt-bump
:::

Bir manifoldun Hausdorff koşulunun analiz için önemli olduğu yer burasıdır. İki orijinli doğru üzerinde, bir orijindeki tümsek öbür orijin yakınında sıfır olamaz ve ispat bozulur.

::: proposition prop:tgt-local (Türetmeler yereldir) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$v \in T_pM$ olsun ve $f, g \in C^\infty(M)$ fonksiyonları $p$'nin bir komşuluğunda aynı olsun. O zaman $v(f) = v(g)$ olur.
:::

::: proof
$h = f - g$ olsun. Bu fonksiyon $p$'nin açık bir $W$ komşuluğunda sıfırdır. @lem:tgt-bump içindeki gibi bir $\beta$ alın. O zaman $M$'nin tamamında $\beta h = 0$ olur: $W$ üzerinde $h = 0$ olduğundan, $K \subseteq W$ dışında ise $\beta = 0$ olduğundan. Dolayısıyla $\beta(p) = 1$ ve $h(p) = 0$ olduğundan $0 = v(\beta h) = \beta(p) \, v(h) + h(p) \, v(\beta) = v(h)$ bulunur.
:::

Yerellik, $M$'nin teğet uzaylarını ve $p$'yi içeren bir $U$ açık kümesinin teğet uzaylarını karşılaştırmamızı sağlar. $U$ açık kümesi, $M$'nin $U$ içinde kalan haritalarıyla bir manifolddur (@prop:smf-open-subset).

::: proposition prop:tgt-open-subset (Bir açık alt kümenin teğet uzayı) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$U$, $M$'nin açık bir alt kümesi ve $p \in U$ olsun. $v$'yi $f \mapsto v(f|_U)$ türetmesine gönderen $T_pU \to T_pM$ dönüşümü bir vektör uzayı izomorfizmasıdır.
:::

::: proof
$\iota(v) \colon f \mapsto v(f|_U)$ dönüşümü $p$ noktasında bir türetmedir, çünkü kısıtlama toplamlara ve çarpımlara uyar. $\iota$ dönüşümü doğrusaldır. Bir ters kuruyoruz. @lem:tgt-bump içindeki gibi, $p$'nin $U$ komşuluğu için bir $\beta$ tümseği seçin. $f \in C^\infty(U)$ için $\tilde{f}$, $U$ üzerinde $\beta f$, $U$ dışında $0$ olsun. @lem:tgt-bump ispatındaki gibi $\tilde{f}$, $M$ üzerinde pürüzsüzdür ve $p$ yakınında $f$ ile aynıdır. $w \in T_pM$ için $\kappa(w)(f) = w(\tilde{f})$ tanımlayın.

Bu bir türetmedir. $\widetilde{fg}$ ve $\tilde{f}\tilde{g}$ fonksiyonları $p$ yakınında aynıdır; orada ikisi de $fg$'ye eşittir. @prop:tgt-local gereğince $w(\widetilde{fg}) = w(\tilde{f}\tilde{g}) = f(p) \, w(\tilde{g}) + g(p) \, w(\tilde{f})$ olur.

İki dönüşüm birbirinin tersidir. $f \in C^\infty(M)$ için $\iota(\kappa(w))(f) = w\big( (f|_U)^\sim \big) = w(f)$ olur, çünkü $(f|_U)^\sim$ fonksiyonu $p$ yakınında $f$ ile aynıdır. $f \in C^\infty(U)$ için $\kappa(\iota(v))(f) = v(\tilde{f}|_U) = v(f)$ olur; bu, $U$ manifoldunda @prop:tgt-local ile elde edilir.
:::

Bundan sonra $T_pU$ ile $T_pM$ uzaylarını bu dönüşümle özdeşleştiriyoruz. $p$ noktasındaki bir teğet vektör, $p$ yakınında tanımlı fonksiyonlara etki eder.

## Öklid uzayının teğet uzayı

$\mathbb{R}^n$ için bütün türetmeleri bulabiliriz. Araç, bir fonksiyonu $\mathbf{a}$ noktasındaki değeri artı $x^i - a^i$ koordinatlarının pürüzsüz fonksiyonlarla çarpımlarının toplamı olarak yazan, Hadamard'ın bir formülüdür.

::: proposition prop:tgt-hadamard (Hadamard lemması) {lean="none: this library has not stated it yet"}
$U \subseteq \mathbb{R}^n$, $\mathbf{a}$ merkezli bir açık yuvar ya da $\mathbb{R}^n$ olsun ve $f \in C^\infty(U)$ olsun. Şu koşulları sağlayan $g_1, \dots, g_n \in C^\infty(U)$ fonksiyonları vardır:
$$ f(\mathbf{x}) = f(\mathbf{a}) + \sum_{i=1}^n (x^i - a^i) \, g_i(\mathbf{x}) \quad \text{şu noktalarda: } \mathbf{x} \in U , \qquad g_i(\mathbf{a}) = \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$ {#eq:tgt-hadamard}
:::

::: proof
$\mathbf{x} \in U$ için $\mathbf{a}$'dan $\mathbf{x}$'e giden doğru parçası $U$ içinde kalır. Analizin temel teoremi ve zincir kuralı gereğince şu eşitlik vardır:
$$ f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_{i=1}^n (x^i - a^i) \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
$g_i(\mathbf{x})$ son integral olsun. $\mathbf{x} = \mathbf{a}$ noktasında integrand $\partial_i f(\mathbf{a})$ sabitidir, bu yüzden $g_i(\mathbf{a}) = \partial_i f(\mathbf{a})$ olur. İntegrand $(t, \mathbf{x})$ bakımından pürüzsüzdür ve $U$ içindeki her kapalı $\bar{B}$ yuvarı için $[0, 1] \times \bar{B}$ üzerinde $\mathbf{x}$'e göre her mertebeden türevleri sınırlıdır. Bu yüzden, N1'deki @lem:tech-differentiate-under lemmasını her seferinde bir değişkene uygulayarak integral işareti altında istediğimiz kadar türev alabiliriz. Böylece $g_i$ pürüzsüzdür.
:::

$n = 1$ ve $a = 0$ için lemma, $g(x) = \int_0^1 f'(tx) \, dt$ olmak üzere $f(x) = f(0) + x \, g(x)$ olduğunu söyler; bu, $x \ne 0$ için $(f(x) - f(0))/x$'e, $x = 0$ için $f'(0)$'a eşittir. $f = \cos$ için $g(x) = (\cos x - 1)/x$ elde ederiz. Hadamard lemması, $0$ noktasında tamamlanmış bu oranın pürüzsüz olduğunu söyler.

::: theorem thm:tgt-basis (Öklid uzayının teğet uzayı) {lean="none: the proof needs Hadamard's lemma, which this library has not stated yet"}
$\mathbf{a} \in \mathbb{R}^n$ olsun. $\partial/\partial x^1|_{\mathbf{a}}, \dots, \partial/\partial x^n|_{\mathbf{a}}$ türetmeleri $T_{\mathbf{a}}\mathbb{R}^n$ uzayının bir tabanını oluşturur. Her $v \in T_{\mathbf{a}}\mathbb{R}^n$, $\mathbf{v} = \big( v(x^1), \dots, v(x^n) \big)$ vektörü boyunca $D_{\mathbf{v}}|_{\mathbf{a}}$ yönlü türevidir:
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_{\mathbf{a}} . $$ {#eq:tgt-basis}
Dolayısıyla $\mathbf{v} \mapsto D_{\mathbf{v}}|_{\mathbf{a}}$ bir $\mathbb{R}^n \to T_{\mathbf{a}}\mathbb{R}^n$ izomorfizmasıdır ve $\dim T_{\mathbf{a}}\mathbb{R}^n = n$ olur. Aynısı, $\mathbf{a}$'yı içeren her açık $U$ kümesi için $T_{\mathbf{a}}U$ uzayında da geçerlidir.
:::

::: proof
*Bağımsızlık.* $\sum_i c^i \, \partial/\partial x^i|_{\mathbf{a}}$ doğrusal bileşimini $x^j$ koordinat fonksiyonuna uygulayın. Sonuç $c^j$ olur. Yani bileşim $0$ ise bütün $c^j$ değerleri $0$'dır.

*Germe.* $v \in T_{\mathbf{a}}\mathbb{R}^n$ ve $f \in C^\infty(\mathbb{R}^n)$ olsun. $U = \mathbb{R}^n$ alarak $f$'yi @eq:tgt-hadamard biçiminde yazın. Doğrusallık, @prop:tgt-constants ve @eq:tgt-leibniz gereğince şu eşitlik vardır:
$$ v(f) = v\big( f(\mathbf{a}) \big) + \sum_{i=1}^n \Big( (a^i - a^i) \, v(g_i) + g_i(\mathbf{a}) \, v(x^i - a^i) \Big) = \sum_{i=1}^n v(x^i) \, \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$
Bu, @eq:tgt-basis denkleminin $f$'ye uygulanmış hâlidir. $\mathbf{a}$'yı içeren bir açık $U$ kümesi için @prop:tgt-open-subset önermesini kullanın.
:::

İspat, çarpım kuralının işini nerede yaptığını gösterir. Bir türetme $f(\mathbf{a})$ sabitini yok eder ve $\mathbf{a}$ noktasında sıfır olan iki fonksiyonun $(x^i - a^i)(g_i - g_i(\mathbf{a}))$ çarpımlarını yok eder. Geriye $f$'nin birinci mertebeden kısmı kalır ve türetme ona bir yönlü türev olarak etki etmek zorundadır. Hadamard lemması $f$'nin pürüzsüz olmasını ister. $k$ sonlu olmak üzere $C^k$ sınıfındaki fonksiyonlar için, bir noktadaki türetmelerin uzayı sonsuz boyutludur ve tanım bozulurdu.

::: check chk:tgt-derivations
1. $C^\infty(\mathbb{R}^2)$ üzerindeki şu dönüşümlerden hangileri $\mathbf{0}$ noktasında türetmedir: $f \mapsto \partial_1 f(\mathbf{0}) - 3\partial_2 f(\mathbf{0})$, $f \mapsto \partial_1 f(\mathbf{0}) + f(\mathbf{0})$, $f \mapsto \partial_1 \partial_2 f(\mathbf{0})$?
2. $v \in T_{\mathbf{0}}\mathbb{R}^2$ için $v(x) = 2$ ve $v(y) = -1$ olsun. $v(e^x \cos y)$ değerini hesaplayın.
3. $f(x, y) = x^2 y$ ve $\mathbf{a} = (1, 1)$ için @eq:tgt-hadamard denklemindeki $g_1, g_2$ fonksiyonlarını bulun.
:::
