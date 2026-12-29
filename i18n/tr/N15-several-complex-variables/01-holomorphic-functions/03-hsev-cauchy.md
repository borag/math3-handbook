---
title: "Holomorf fonksiyonlar ve Cauchy formülü"
source: content/N15-several-complex-variables/01-holomorphic-functions/03-hsev-cauchy.md
source_hash: "b9440efe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega \subseteq \mathbb{C}^n$ açık olsun. Holomorf fonksiyonları, tek değişkendeki gibi, her noktadaki bir türevle tanımlarız.

::: definition def:hsev-holomorphic (Çok değişkenli holomorf fonksiyon) {lean="none: Mathlib has it as DifferentiableOn over the complex numbers"}
Bir $f \colon \Omega \to \mathbb{C}$ fonksiyonu ve bir $a \in \Omega$ noktası verilsin. $\mathbb{C}$ üzerinde doğrusal olan bir $L \colon \mathbb{C}^n \to \mathbb{C}$ dönüşümü için şu geçerliyse $f$, $a$'da *karmaşık türevlenebilirdir*:
$$ f(a + h) = f(a) + L(h) + o(\lvert h \rvert) \qquad \text{şu limitte: } h \to 0 . $$ {#eq:hsev-derivative}
Bu, $\Omega$'nın her noktasında geçerliyse $f$'ye $\Omega$ üzerinde bir **çok değişkenli holomorf fonksiyon** (holomorphic function of several variables) denir ve $f \in \mathcal{O}(\Omega)$ yazılır.
:::

$L$ dönüşümü aynı zamanda $df_a$ gerçek türevidir. @lem:hsev-real-linear gereğince $f$, $a$ noktasında ancak ve ancak orada gerçek anlamda türevlenebilirse ve şu geçerliyse karmaşık türevlenebilirdir:
$$ \bar\partial_j f(a) = 0 \qquad \text{şunlar için: } j = 1, \ldots, n . $$ {#eq:hsev-cr}
O zaman $L(h) = \sum_j \partial_j f(a) h_j$'dir. Holomorf fonksiyonların toplamları ve çarpımları holomorftur; paydanın 0 olmadığı yerlerde oranları da holomorftur. İspatlar @prop:hol-rules ispatlarıdır. Özel olarak $z_1, \ldots, z_n$'nin polinomları $\mathbb{C}^n$ üzerinde holomorftur.

Şimdi $z_j$ dışındaki bütün koordinatları sabitleyin. Bu sabit değerleri taşıyan $z \in \Omega$ noktaları, $z_j$ sayılarının açık bir kümesini verir. Her $j$ ve bütün sabit değerler için $f$, bu açık küme üzerinde $z_j$'nin holomorf bir fonksiyonuysa $f$'ye $\Omega$ üzerinde *her değişkene göre holomorf* deriz. Holomorf bir fonksiyonun bu özelliği vardır: @eq:hsev-derivative içinde $h = \tau e_j$ koyun. Böyle bir fonksiyon sürekli de olur.

## Cauchy formülü

$\mathbb{T}(a, r)$ simidi üzerinde sürekli bir $g$ fonksiyonu için şunu tanımlarız:
$$ \int_{\mathbb{T}(a, r)} g(\zeta) \, d\zeta_1 \cdots d\zeta_n = \int_{[0, 2\pi]^n} g(\zeta(\theta)) \prod_{j=1}^n i r_j e^{i\theta_j} \, d\theta , \qquad \zeta_j(\theta) = a_j + r_j e^{i\theta_j} . $$ {#eq:hsev-torus-integral}
Sağdaki integrand, kompakt bir kutu üzerinde süreklidir. Dolayısıyla @thm:fub-fubini gereğince $n$ çember üzerinde art arda, herhangi bir sırayla integral alabiliriz.

::: theorem thm:hsev-cauchy (Bir polidisk üzerinde Cauchy formülü) {lean="none: Mathlib has the torus integral, but not this formula"}
$P = P(a, r)$, $\mathbb{C}^n$'de bir polidisk olsun. $f$, $\overline{P}$ üzerinde sürekli ve $P$ üzerinde her değişkene göre holomorf olsun. O zaman her $z \in P$ için
$$ f(z) = \frac{1}{(2\pi i)^n} \int_{\mathbb{T}(a, r)} \frac{f(\zeta)}{(\zeta_1 - z_1) \cdots (\zeta_n - z_n)} \, d\zeta_1 \cdots d\zeta_n . $$ {#eq:hsev-cauchy}
:::

::: proof
Önce, tek değişkenli formülün $n$ kez uygulandığı daha küçük yarıçaplar kullanırız. Sonra yarıçapları büyütürüz.

*Daha küçük yarıçaplar.* $z \in P$'yi ve her $j$ için $\lvert z_j - a_j \rvert < s_j$ olan $s < r$ yarıçaplarını sabitleyin. $z_1 \mapsto f(z_1, z_2, \ldots, z_n)$ fonksiyonu, yarıçapı $s_1$ olan kapalı diski içeren $D(a_1, r_1)$ diski üzerinde holomorftur. @thm:cif-integral-formula gereğince
$$ f(z) = \frac{1}{2\pi i} \int_{\lvert \zeta_1 - a_1 \rvert = s_1} \frac{f(\zeta_1, z_2, \ldots, z_n)}{\zeta_1 - z_1} \, d\zeta_1 . $$
Bu çember üzerindeki her $\zeta_1$ için $z_2 \mapsto f(\zeta_1, z_2, z_3, \ldots, z_n)$, $D(a_2, r_2)$ üzerinde holomorftur. Demek ki onun değerini aynı biçimde $\zeta_2$ üzerinden bir integral olarak yazabiliriz. $n$ adımdan sonra $f(z)$, $n$ çember üzerinde art arda alınan bir integraldir. İntegrallerdeki bütün noktalar $P$ içindedir. Fubini teoremi gereğince bu, $r$ yerine $s$ ile @eq:hsev-cauchy formülüdür.

*Limit.* $t < 1$ olmak üzere $s_j = t r_j$ koyun ve $t \to 1$ alın. @eq:hsev-torus-integral içinde $s$ yarıçapları için $\zeta(\theta)$ noktasının, $r$ yarıçapları için olan noktaya uzaklığı en çok $(1 - t) \lvert r \rvert$'dir. $f$ fonksiyonu, @thm:mcont-heine-cantor gereğince, kompakt $\overline{P}$ kümesi üzerinde düzgün süreklidir. Dolayısıyla $f(\zeta(\theta))$ değerleri $\theta$'ya göre düzgün yakınsar. $s_j e^{i\theta_j}$ çarpanları da düzgün yakınsar. $\lvert \zeta_j - z_j \rvert$ sayıları en az $s_j - \lvert z_j - a_j \rvert$'dir ve bu, 1'e yakın $t$'ler için, $t$'ye bağlı olmayan pozitif bir sayıdan büyüktür. Demek ki bütün integrand düzgün yakınsar ve integraller $r$ için olan integrale yakınsar.
:::

Limit gereklidir. $n = 2$ olsun. $\zeta_2$ kendi çemberi üzerinde ve $z_1$ kendi diskinin içindeyse $(z_1, \zeta_2)$ sınırın bir noktasıdır. Varsayımda, $f$'nin orada $z_1$'e göre holomorf olduğunu söyleyen hiçbir şey yoktur.

## Aynı şeyi söylemenin dört yolu

Bir $\sum_\nu c_\nu (z - a)^\nu$ kuvvet serisi, bütün çoklu indisler üzerinden bir toplamdır ve her zaman mutlak yakınsaklık isteriz.

::: lemma lem:hsev-termwise (Bir kuvvet serisinin türevleri) {lean="none: Mathlib has it for power series in a normed space, not for series over multi-indices"}
$\sum_\nu c_\nu (z - a)^\nu$, $P(a, r)$'nin her noktasında mutlak yakınsasın ve toplamı $g(z)$ olsun. O zaman $g$, $P(a, r)$ üzerinde $C^1$ sınıfındandır ve holomorftur; ayrıca
$$ \partial_j g(z) = \sum_\nu \nu_j c_\nu (z - a)^{\nu - e_j} . $$ {#eq:hsev-termwise}
Burada $\nu_j = 0$ olan bir terim 0'dır. Bu seri de $P(a, r)$'nin her noktasında mutlak yakınsar.
:::

::: proof
$s < t < r$ yarıçaplarını sabitleyin. Seri $a + t$'de mutlak yakınsar, dolayısıyla $A = \sum_\nu \lvert c_\nu \rvert t^\nu$ sonludur. $q < 1$, $s_j / t_j$ sayılarının en büyüğü olsun. $z \in P(a, s)$ için @eq:hsev-termwise içinde $\nu_j \ge 1$ olan bir terim şunu sağlar:
$$ \lvert \nu_j c_\nu (z - a)^{\nu - e_j} \rvert \le \nu_j q^{\nu_j - 1} \, \frac{\lvert c_\nu \rvert t^\nu}{t_j} \le C \lvert c_\nu \rvert t^\nu , $$
burada $C$, $k q^{k-1} / t_i$'nin bütün $k \ge 1$ ve bütün $i$'ler üzerinden maksimumudur. $k q^{k-1} \to 0$ olduğundan $C$ sonludur. Demek ki $g$'nin serisi ve @eq:hsev-termwise serisi, $P(a, s)$ üzerinde mutlak ve düzgün yakınsar.

$g$'nin her kısmi toplamı, $\partial p / \partial x_j = \partial_j p$ ve $\partial p / \partial y_j = i \partial_j p$ olan bir $p$ polinomudur. Bu türevler düzgün yakınsar. @prop:nsp-derivative-limit, bir eksene paralel her doğru parçasına uygulanınca, $g$'nin $\partial g / \partial x_j = g_j$ ve $\partial g / \partial y_j = i g_j$ kısmi türevlerinin olduğunu verir; burada $g_j$, @eq:hsev-termwise içindeki toplamdır. Bunlar süreklidir, dolayısıyla $g$, $C^1$ sınıfındandır ve $\bar\partial_j g = \frac12 (g_j + i \cdot i g_j) = 0$'dır. @thm:c1-implies-differentiable ve @eq:hsev-cr gereğince $g$ holomorftur. $s$ yarıçapları $r$'ye istediğimiz kadar yakın olabilir.
:::

::: theorem thm:hsev-equivalent (Holomorf fonksiyonların dört betimlemesi) {lean="none: Mathlib does not have the equivalence for several variables"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $f \colon \Omega \to \mathbb{C}$ olsun. Şunlar denktir:

1. $f$, $\Omega$ üzerinde holomorftur;
2. $f$, $\Omega$ üzerinde süreklidir ve her değişkene göre holomorftur;
3. her $a \in \Omega$ için öyle bir $P(a, r) \subseteq \Omega$ polidiski ve öyle $c_\nu$ sayıları vardır ki $\sum_\nu c_\nu (z - a)^\nu$, her $z \in P(a, r)$ için $f(z)$'ye mutlak yakınsar;
4. $f$, $\Omega$ üzerinde $C^1$ sınıfındandır ve $j = 1, \ldots, n$ için $\bar\partial_j f = 0$'dır.

Bunlar geçerliyse $f$, $C^\infty$ sınıfındandır ve bütün $\partial_j f$'ler $\Omega$ üzerinde holomorftur.
:::

::: proof
1'in 2'yi verdiğini yukarıda, tanımdan hemen sonra gördük.

*2'den 3'e.* $a \in \Omega$ olsun ve $\overline{P}(a, r) \subseteq \Omega$ olacak biçimde $r$ alın. $z \in P(a, r)$ olsun ve $q_j = \lvert z_j - a_j \rvert / r_j < 1$ koyun. $\zeta \in \mathbb{T}(a, r)$ için @eq:hsev-geometric geometrik serisi şunu verir:
$$ \prod_{j=1}^n \frac{1}{\zeta_j - z_j} = \prod_{j=1}^n \frac{1}{\zeta_j - a_j} \cdot \frac{1}{1 - \frac{z_j - a_j}{\zeta_j - a_j}} = \sum_\nu \frac{(z - a)^\nu}{(\zeta - a)^{\nu + 1}} . $$ {#eq:hsev-kernel}
$\nu$'nün teriminin büyüklüğü en çok $q^\nu / (r_1 \cdots r_n)$'dir. Demek ki seri $\zeta$'ya göre düzgün yakınsar; $f$ de simit üzerinde sınırlıdır. Seriyi @eq:hsev-cauchy içine koyar ve terim terim integral alırız. Bu, $f(z) = \sum_\nu c_\nu (z - a)^\nu$ eşitliğini şu katsayılarla verir:
$$ c_\nu = \frac{1}{(2\pi i)^n} \int_{\mathbb{T}(a, r)} \frac{f(\zeta)}{(\zeta - a)^{\nu + 1}} \, d\zeta_1 \cdots d\zeta_n , $$ {#eq:hsev-coefficient}
toplam mutlak yakınsar, çünkü $\sum_\nu q^\nu$ sonludur. $c_\nu$ sayıları $z$'ye bağlı değildir.

*3'ten 4'e.* Bu, her polidisk üzerinde @lem:hsev-termwise ile çıkar.

*4'ten 1'e.* $C^1$ sınıfından bir fonksiyon, @thm:c1-implies-differentiable gereğince, her noktada gerçek anlamda türevlenebilirdir ve @eq:hsev-cr geçerlidir.

Son kısım için, @lem:hsev-termwise, $\partial_j f$'nin her noktanın yakınında bir kuvvet serisi olduğunu söyler, dolayısıyla 3 numaralı özelliği vardır. Bu yüzden $\partial_j f$ holomorftur ve $C^1$ sınıfındandır. Ayrıca $\partial f / \partial x_j = \partial_j f$ ve $\partial f / \partial y_j = i \partial_j f$'dir. Demek ki $f$, $C^2$ sınıfındandır ve tümevarımla her $k$ için $C^k$ sınıfındandır.
:::

2 numaralı özellikteki “sürekli” sözcüğü gerekli midir? Değildir: bunu Kısım 4.3 ispatlar. Burada onu sınırlı fonksiyonlar için kaldırırız.

::: proposition prop:hsev-osgood (Sınırlı fonksiyonlar, Osgood lemması) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve $f \colon \Omega \to \mathbb{C}$ her değişkene göre holomorf olsun.

1. $P(a, r) \subseteq \Omega$ ve $P(a, r)$ üzerinde $\lvert f \rvert \le M$ ise bütün $z, w \in P(a, \frac12 r)$ için
$$ \lvert f(z) - f(w) \rvert \le 4M \sum_{j=1}^n \frac{\lvert z_j - w_j \rvert}{r_j} . $$ {#eq:hsev-osgood}
2. $\Omega$'nın her noktasının, üzerinde $f$'nin sınırlı olduğu bir komşuluğu varsa $f$, $\Omega$ üzerinde holomorftur.
:::

::: proof
*Tek değişken.* $h$, $D(b, \rho) \subseteq \mathbb{C}$ üzerinde $\lvert h \rvert \le M$ ile holomorf olsun. Şunu iddia ediyoruz:
$$ \lvert h(\zeta) - h(b) \rvert \le \frac{2M}{\rho} \lvert \zeta - b \rvert \qquad \text{şunlar için: } \lvert \zeta - b \rvert < \rho . $$ {#eq:hsev-schwarz}
$M' > M$ olsun. $\tau \mapsto (h(b + \rho\tau) - h(b)) / (2M')$ fonksiyonu birim diski kendi içine, 0'ı da 0'a gönderir. @thm:conf-schwarz-lemma gereğince mutlak değeri en çok $\lvert \tau \rvert$'dur. Şimdi $M' \to M$ alın.

*Madde 1.* $w$'den $z$'ye $n$ adımda gidin ve her seferinde bir koordinatı değiştirin:
$$ f(z) - f(w) = \sum_{j=1}^n \bigl( f(z_1, \ldots, z_j, w_{j+1}, \ldots, w_n) - f(z_1, \ldots, z_{j-1}, w_j, \ldots, w_n) \bigr) . $$ {#eq:hsev-telescope}
Bütün bu noktalar $P(a, \frac12 r)$ içindedir. $j$ numaralı farkta yalnızca $j$ numaralı koordinat, $w_j$'den $z_j$'ye, hareket eder. Bu koordinatın fonksiyonu $D(a_j, r_j)$ üzerinde $M$ sınırıyla holomorftur. $\lvert w_j - a_j \rvert < \frac12 r_j$ olduğundan bu disk $D(w_j, \frac12 r_j)$'yi içerir. $\lvert z_j - w_j \rvert < \frac12 r_j$ ise $\rho = \frac12 r_j$ ile @eq:hsev-schwarz, $4M \lvert z_j - w_j \rvert / r_j$ sınırını verir. Değilse fark en çok $2M$'dir ve bu da en çok $4M \lvert z_j - w_j \rvert / r_j$'dir. $n$ sınırı toplayın.

*Madde 2.* Her $a \in \Omega$, üzerinde $f$'nin sınırlı olduğu bir polidiskin merkezidir. @eq:hsev-osgood gereğince $f$, $a$ yakınında süreklidir. Demek ki $f$ süreklidir ve her değişkene göre holomorftur; @thm:hsev-equivalent uygulanır.
:::

## Bilgisayarda Cauchy formülü

Her çemberin yerine eşit aralıklı $N$ nokta koyun ve ortalamayı alın. $a = 0$ ve $r$ yarıçapları için bu şunu verir:
$$ f(z) \approx \frac{1}{N^n} \sum_{\zeta} f(\zeta) \prod_{j=1}^n \frac{\zeta_j}{\zeta_j - z_j} , \qquad \zeta_j \in \{ r_j e^{2\pi i k / N} : 0 \le k < N \} , $$ {#eq:hsev-grid}
çünkü $d\zeta_j = i \zeta_j \, d\theta_j$ içindeki $i$ çarpanı sadeleşir. $n = 2$ için programa iki döngü gerekir.

```go file=examples/N15/torus/torus.go region=cauchy
// Value returns the sum for Cauchy's integral of f at (z, w).
// The torus has the radii r1 and r2 and carries N*N points.
func Value(f Func, r1, r2 float64, N int, z, w complex128) complex128 {
    var sum complex128
    for _, a := range Circle(r1, N) {
        for _, b := range Circle(r2, N) {
            sum += f(a, b) * a / (a - z) * b / (b - w)
        }
    }
    return sum / complex(float64(N*N), 0)
}
```

::: example ex:hsev-grid (Her çember üzerinde on altı nokta)
$f(z, w) = \frac{1}{3 - z - w}$ olsun, birim simidi ve $f = \frac12$ olan $(\frac12, \frac12)$ noktasını alın. $N = 4, 8, 16, 32$ için hatalar 0.1059, 0.00480, $1.6 \cdot 10^{-5}$ ve $2.3 \cdot 10^{-10}$'dur. Büyük $N$ için, $N$ iki katına çıkınca hata yaklaşık olarak kendi karesine iner.
:::

@fig:hsev-torus ızgarayı ve hataları gösterir.

::: figure fig:hsev-torus {fig=n15-hsev-torus width=1.0 panels=2}
Solda: karşılıklı kenarları yapıştırılmış, iki açının karesi olarak simit ve $N = 8$ için ızgara. Her nokta, toplamda $f$'nin bir değeridir. Sağda: 4'ten 32'ye kadar çift $N$ sayıları için $(\frac12, \frac12)$ noktasındaki hata, logaritmik ölçekte. Noktalar $2^{-N}$ doğrusuna yaklaşır.
:::

@prop:cif-trapezoid-error içindeki gibi, $N$ nokta üzerinden toplam $\zeta^m$'yi $\zeta^{m + N}$'den ayırt edemez. Hatanın iki kaynağı vardır. Çekirdeğin @eq:hsev-kernel serisinin oranı $\lvert z_j \rvert / r_j$'dir, burada $\frac12$'dir. Öteki değişkenler kapalı disklerinde kalırsa $f$ fonksiyonu, bir $R_j > r_j$ yarıçapına kadar $\zeta_j$'ye göre holomorftur. Katsayıları $r_j / R_j$ oranıyla azalır. $q$ bu oranların en büyüğü olmak üzere, hata en çok bir sabit çarpı $q^N$'dir. Burada her $R_j < 2$ alınabilir, dolayısıyla $q$, $\frac12$'ye istediğimiz kadar yakındır. @exr:hsev-torus bu sınırı ispatlar ve hatanın çok daha küçük olduğu bir noktayı gösterir.

::: check chk:hsev-cauchy
1. @thm:hsev-cauchy ispatı, $f$'nin yalnızca $P$ üzerinde değil, kapalı polidisk üzerinde sürekli olduğunu nerede kullanır?
2. $f(z, w) = \bar z w$, $\mathbb{C}^2$ üzerinde değişkenlerinden birine göre holomorf mudur? Herhangi bir noktada karmaşık türevlenebilir midir? @eq:hsev-cr kullanın.
3. Birim simit üzerinden $\frac{1}{(2\pi i)^2} \int \frac{1}{\zeta_1 \zeta_2} \, d\zeta_1 \, d\zeta_2$ integralini hesaplayın. Bu, Cauchy formülünde hangi fonksiyonu ve hangi noktayı kullanır?
:::
