---
title: Kapalı Runge-Kutta yöntemleri
source: content/C1-numerical-analysis/12-stiffness/06-stf-implicit-rk.md
source_hash: "bdad2e8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci engel doğrusal çok adımlı yöntemler için geçerlidir. $A$ matrisi dolu olan Runge-Kutta yöntemleri bu engelden kurtulur: herhangi bir mertebede A-kararlı olabilirler. Bunları kurmanın en basit yolu kolokasyondur. Kolokasyon, bir düğüm seçimini bir yönteme dönüştürür.

## Kolokasyon

::: definition def:stf-collocation (Kolokasyon yöntemi)
$c_1, \dots, c_s$, $[0, 1]$ aralığında birbirinden farklı sayılar olsun. Bu düğümlerle **kolokasyon yöntemi** (collocation method), derecesi en çok $s$ olan ve
$$ u(t_0) = y_0 , \qquad u'(t_0 + c_i h) = f\big( t_0 + c_i h, \, u(t_0 + c_i h) \big) \quad (i = 1, \dots, s) , $$ {#eq:stf-collocation}
koşullarını sağlayan $u$ polinomunu alır ve $y_1 = u(t_0 + h)$ olarak belirler.
:::

::: lean def:stf-collocation
:::

Polinom, adımın $s$ düğümünde diferansiyel denklemi sağlar. Kolokasyon yöntemi bir Runge-Kutta yöntemidir. $\ell_1, \dots, \ell_s$, düğümlerin $s - 1$ dereceli Lagrange tabanı olsun. $u'$'in derecesi en çok $s - 1$ olduğundan kendi interpolasyon polinomudur: $k_j = u'(t_0 + c_j h)$ olmak üzere $u'(t_0 + \tau h) = \sum_j k_j \ell_j(\tau)$. 0'dan $c_i$'ye ve 0'dan 1'e integral alın:
$$ u(t_0 + c_i h) = y_0 + h \sum_{j = 1}^{s} a_{ij} k_j , \qquad y_1 = y_0 + h \sum_{j = 1}^{s} b_j k_j , \qquad a_{ij} = \int_0^{c_i} \ell_j(\tau) \, d\tau , \quad b_j = \int_0^{1} \ell_j(\tau) \, d\tau . $$ {#eq:stf-collocation-tableau}
O zaman @eq:stf-collocation koşulları, bu tabloyla @eq:osm-runge-kutta denkleminin aşama denklemleridir. $b_j$ değerleri, $[0, 1]$ üzerinde $c_j$ düğümlü interpolasyonlu kuadratür kuralının ağırlıklarıdır. $s = 1$ ve $c_1 = 1$ için kapalı Euler elde ederiz. $c_1 = \frac{1}{2}$ için $y_1 = y_0 + h f(t_0 + \frac{1}{2} h, \frac{1}{2} (y_0 + y_1))$ olan kapalı orta nokta kuralını elde ederiz. $s = 2$ ve düğümler 0 ile 1 iken yamuk yöntemini elde ederiz.

Test denkleminde kolokasyon yönteminin kararlılık fonksiyonunun kapalı bir biçimi vardır. Şunları tanımlayın:
$$ M(\tau) = \prod_{i = 1}^{s} (\tau - c_i) , \qquad D(z) = \sum_{j = 0}^{s} M^{(j)}(0) \, z^{s - j} , \qquad N(z) = \sum_{j = 0}^{s} M^{(j)}(1) \, z^{s - j} . $$ {#eq:stf-mnd}

::: theorem thm:stf-collocation-order (Kolokasyon yönteminin kararlılık fonksiyonu ve mertebesi) {lean="none: the proof needs the stability function of a collocation method as a quotient of two polynomials, and it is long"}
$c_1, \dots, c_s$ düğümlü kolokasyon yönteminin kararlılık fonksiyonu $R = N/D$'dir ve
$$ R(z) - e^{z} = -\frac{z^{s + 1}}{D(z)} \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau . $$ {#eq:stf-collocation-error}
$m = 0, \dots, r - 1$ için $\int_0^{1} M(\tau) \tau^{m} \, d\tau = 0$ ise $R(z) = e^{z} + O(z^{s + r + 1})$ olur, yani yöntemin test denklemindeki mertebesi $s + r$'dir.
:::

::: proof
$y_0 = 1$ ve $v(\tau) = u(t_0 + \tau h)$ olsun. $v$, $\tau$ cinsinden derecesi en çok $s$ olan bir polinomdur. $y' = \lambda y$ denkleminde @eq:stf-collocation koşulları $v'(c_i) = z v(c_i)$ olur. Böylece $v' - z v$'nin derecesi en çok $s$'dir ve $s$ düğümde sıfırdır. Bu nedenle bir $\kappa$ sabiti için $v' - z v = \kappa M$ olur. $z \ne 0$ için bu denklemin polinom çözümü şudur:
$$ v = -\kappa \sum_{j = 0}^{s} \frac{M^{(j)}}{z^{j + 1}} , $$
bunu $\frac{d}{d\tau} - z$ uygulayarak kontrol edebiliriz: $M^{(s + 1)} = 0$ olduğundan toplam teleskopik olarak $\kappa M$'ye iner. Sonra $v(0) = -\kappa D(z)/z^{s + 1} = 1$ eşitliğinden $\kappa = -z^{s + 1}/D(z)$ çıkar ve $R(z) = v(1) = -\kappa N(z)/z^{s + 1} = N(z)/D(z)$ olur. Hata için, $d(\tau) = v(\tau) - e^{z \tau}$ fonksiyonu $d(0) = 0$ ile $d' - z d = \kappa M$ denklemini çözer. Böylece $d(1) = \kappa \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau$ olur; bu, @eq:stf-collocation-error eşitliğidir. $e^{z (1 - \tau)} = \sum_m z^{m} (1 - \tau)^{m}/m!$ açılımını yazın. $m < r$ olan terimler varsayım gereğince sıfırdır, bu yüzden integral $O(z^{r})$'dir. $D(0) = M^{(s)}(0) = s! \ne 0$ olduğundan öndeki çarpan $O(z^{s + 1})$'dir.
:::

Test denklemindeki mertebe, yöntemin her pürüzsüz problemdeki mertebesidir: düğümleri $s + r$ mertebeli bir kuadratür kuralı veren kolokasyon yönteminin mertebesi $s + r$'dir [@hairer1993, Kısım II.7]. Doğrusal olmayan problemler için ispat daha fazla araç gerektirir ve onu kaynaktan alıyoruz. En iyi düğümler $M$'yi derecesi $s$'den küçük bütün polinomlara ortogonal yapar.

## Gauss yöntemleri

$s$ aşamalı **Gauss yöntemi** (Gauss method), düğümleri $s$ dereceli Legendre polinomunun $[0, 1]$'e taşınmış sıfırları olan kolokasyon yöntemidir. O zaman $M$, derecesi $s$'den küçük polinomlara ortogonaldir ve @thm:stf-collocation-order gereğince yöntemin mertebesi $2 s$'dir. Bu, $s$ aşama için mümkün olan en yüksek mertebedir. $b_j$ değerleri, $[0, 1]$ üzerindeki [[gaussian-quadrature|Gauss kuadratürünün]] @def:qdr-gauss ağırlıklarıdır ve @prop:qdr-gauss-weights-positive gereğince pozitiftir. Bir aşamalı Gauss yöntemi kapalı orta nokta kuralıdır. İki aşamada $c_{1, 2} = \frac{1}{2} \mp \frac{\sqrt{3}}{6}$'dir ve tablo ile kararlılık fonksiyonu şöyledir:
$$ \begin{array}{c|cc} \frac{1}{2} - \frac{\sqrt{3}}{6} & \frac{1}{4} & \frac{1}{4} - \frac{\sqrt{3}}{6} \\ \frac{1}{2} + \frac{\sqrt{3}}{6} & \frac{1}{4} + \frac{\sqrt{3}}{6} & \frac{1}{4} \\ \hline & \frac{1}{2} & \frac{1}{2} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{2} z + \frac{1}{12} z^{2}}{1 - \frac{1}{2} z + \frac{1}{12} z^{2}} . $$ {#eq:stf-gauss2}
J. C. Butcher bu yöntemleri 1964'te inceledi [@butcher1964a].

::: theorem thm:stf-gauss-a-stable (Gauss yöntemleri A-kararlıdır) {lean="none: the proof needs the stability function of the Gauss methods and the zeros of the Legendre polynomials, and it is long"}
Her $s \ge 1$ için $s$ aşamalı Gauss yöntemi A-kararlıdır. Kararlılık fonksiyonu $R(z) = D(-z)/D(z)$'dir ve her gerçek $y$ için $\lvert R(i y) \rvert = 1$'dir.
:::

::: proof
$\operatorname{Re} z \le 0$ ve $D(z) \ne 0$ olsun. $v$, @thm:stf-collocation-order teoreminin ispatındaki kolokasyon polinomu olsun. O zaman şu eşitlik geçerlidir:
$$ \lvert v(1) \rvert^{2} - \lvert v(0) \rvert^{2} = \int_0^{1} 2 \operatorname{Re} \big( \overline{v(\tau)} \, v'(\tau) \big) \, d\tau . $$
İntegrali alınan fonksiyon, $\tau$ cinsinden derecesi en çok $2 s - 1$ olan gerçek bir polinomdur. $s$ düğümlü Gauss kuadratürü bu tür polinomlar için kesindir (@thm:qdr-gauss-exact), bu yüzden integral şuna eşittir:
$$ \sum_{j = 1}^{s} b_j \, 2 \operatorname{Re} \big( \overline{v(c_j)} \, v'(c_j) \big) = 2 \operatorname{Re} z \sum_{j = 1}^{s} b_j \lvert v(c_j) \rvert^{2} \le 0 , $$
çünkü $v'(c_j) = z v(c_j)$ ve $b_j > 0$'dır. Böylece $\lvert R(z) \rvert = \lvert v(1) \rvert \le 1$ olur. Bu, $D$'nin sonlu sayıdaki sıfırı dışında $\mathbb{C}^{-}$ üzerinde geçerlidir. $R$'nin $\mathbb{C}^{-}$ içinde bir kutbu olsaydı, $\lvert R \rvert$, $\mathbb{C}^{-}$'nin bu kutba yakın noktalarında sınırsız olurdu. Bu yüzden orada kutup yoktur ve süreklilikle $\mathbb{C}^{-}$'nin tamamında $\lvert R \rvert \le 1$'dir.

Gauss düğümleri simetriktir, $c_{s + 1 - i} = 1 - c_i$. Dolayısıyla $M(1 - \tau) = (-1)^{s} M(\tau)$ olur. $j$ kez türev alıp $\tau = 0$ koyunca $M^{(j)}(1) = (-1)^{s - j} M^{(j)}(0)$ bulunur. Sonra $N(z) = \sum_j M^{(j)}(0) (-z)^{s - j} = D(-z)$ olur. $D$'nin katsayıları gerçek olduğundan $D(-i y)$, $D(i y)$'nin karmaşık eşleniğidir ve $\lvert R(i y) \rvert = 1$'dir.
:::

İspat bir enerji argümanıdır: $\operatorname{Re} \lambda \le 0$ olan test denkleminde kesin $\lvert y \rvert^{2}$ büyümez ve Gauss kuadratürü bu özelliği korur. Bedeli, çift $s$ için $R(\infty) = 1$, tek $s$ için $-1$ olmasıdır. Bu yüzden Gauss yöntemleri L-kararlı değildir ve @fig:stf-l-stability içindeki resim, hızlı bileşenleri kötü sönümlediklerini gösterir.

## Radau IIA yöntemleri

Düğümleri şu polinomun sıfırları olan kolokasyon yöntemine $s$ aşamalı **Radau IIA yöntemi** (Radau IIA method) denir:
$$ M(\tau) = \frac{s!}{(2 s - 1)!} \, \frac{d^{s - 1}}{d\tau^{s - 1}} \Big( \tau^{s - 1} (\tau - 1)^{s} \Big) . $$ {#eq:stf-radau-nodes}
$s - 1$ kez kısmi integral almak, $M$'nin derecesi en çok $s - 2$ olan polinomlara ortogonal olduğunu gösterir. Sınır terimleri sıfırdır, çünkü $\tau^{s - 1} (\tau - 1)^{s}$'in 0'da $s - 1$, 1'de $s$ mertebeli bir sıfırı vardır. Rolle teoremi gereğince sıfırlar gerçektir, $(0, 1]$ içindedir ve sonuncusu $c_s = 1$'dir. Böylece @thm:stf-collocation-order gereğince yöntemin mertebesi $2 s - 1$'dir. Bir aşamada kapalı Euler elde edilir. İki aşamada $c = (\frac{1}{3}, 1)$'dir ve
$$ \begin{array}{c|cc} \frac{1}{3} & \frac{5}{12} & -\frac{1}{12} \\ 1 & \frac{3}{4} & \frac{1}{4} \\ \hline & \frac{3}{4} & \frac{1}{4} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{3} z}{1 - \frac{2}{3} z + \frac{1}{6} z^{2}} . $$ {#eq:stf-radau2}
Üç aşamalı yöntemin mertebesi 5'tir. Bu, Go programlarının ve Hairer ile Wanner'in Radau5 kodunun yöntemidir [@hairer1996, Kısım IV.8].

::: proposition prop:stf-radau-l-stable (Radau IIA yöntemleri) {lean="none: the proof needs the nodes of the Radau IIA methods for every s, from the zeros of a Jacobi polynomial, and it is long"}
Her $s$ için Radau IIA yönteminde her $j$ için $a_{sj} = b_j$'dir, yani $y_1$ son aşama değerine eşittir ve $R(\infty) = 0$'dır. $s = 1$ ve $s = 2$ olan yöntemler A-kararlıdır, dolayısıyla L-kararlıdır.
:::

::: proof
$c_s = 1$ olduğundan @eq:stf-collocation-tableau denklemi $a_{sj} = \int_0^{1} \ell_j = b_j$ verir ve $y_1 = u(t_0 + c_s h)$ olur. $N$ içinde $z^{s}$'nin katsayısı $M(1) = 0$'dır, yani $N$'nin derecesi en çok $s - 1$'dir. $D$ içinde $z^{s}$'nin katsayısı ise $M(0) = \prod_i (-c_i) \ne 0$'dır, çünkü bütün düğümler pozitiftir. Dolayısıyla $z \to \infty$ iken $R(z) \to 0$ olur. $s = 1$ için $R(z) = 1/(1 - z)$'dir ve @prop:stf-trapezoid-a-stable uygulanır. $s = 2$ için @eq:stf-radau2 kesrinin kutupları sağ yarı düzlemdeki $2 \pm i \sqrt{2}$'dir ve
$$ \lvert D(i y) \rvert^{2} - \lvert N(i y) \rvert^{2} = \Big( 1 + \frac{y^{2}}{9} + \frac{y^{4}}{36} \Big) - \Big( 1 + \frac{y^{2}}{9} \Big) = \frac{y^{4}}{36} \ge 0 , $$
burada $D$ ve $N$, @eq:stf-radau2 kesrinin paydası ve payıdır. Böylece $\lvert R(i y) \rvert \le 1$ olur ve @prop:stf-maximum-principle A-kararlılığı verir.
:::

Radau IIA yöntemleri her $s$ için A-kararlıdır. Bu, aynı testi kullanan daha uzun bir argümanla gösterilir [@hairer1996, Kısım IV.5]. @fig:stf-implicit-regions içindeki resim, dört kapalı yöntemin bölgelerini gösteriyor. Yamuk yönteminde ve Gauss yönteminde bölge tam olarak kapalı sol yarı düzlemdir. Kapalı Euler ve Radau IIA için bölge daha büyüktür: kararsız küme, kesin çözümün büyüdüğü sağ yarı düzlemin sınırlı bir parçasıdır.

::: figure fig:stf-implicit-regions {fig=c1-stf-implicit-regions width=0.95}
Dört kapalı yöntemin bölgeleri (gölgeli), $[-3, 7] \times [-5, 5]$ penceresinde. Kapalı Euler'in kararsız kümesi $\lvert z - 1 \rvert < 1$'dir. Yamuk yönteminin ve iki aşamalı Gauss yönteminin bölgesi $\operatorname{Re} z \le 0$'dır. İki aşamalı Radau IIA'nın kararsız kümesi, $2 \pm i \sqrt{2}$ kutuplarının çevresinde gerçek eksende 6'ya, yukarı doğru $3.9$'a kadar uzanır.
:::

## Bir adımın maliyeti

$n$ denklemli bir sistemde $s$ aşama, doğrusal olmayan denklemlerle bağlı $s n$ bilinmeyendir. $Y_i = y_0 + h \sum_j a_{ij} k_j$ aşama değerleri için $Z_i = Y_i - y_0$ yazın. O zaman şu denklemler elde edilir:
$$ Z_i = h \sum_{j = 1}^{s} a_{ij} f(t_0 + c_j h, y_0 + Z_j) \qquad (i = 1, \dots, s) . $$ {#eq:stf-stage-system}
Sabit nokta yinelemesi, @sec:osm-implicit kısmında açıklanan nedenle katı problemlerde başarısız olur: yalnızca $h$ çarpı Lipschitz sabiti küçükken yakınsar ve kaçınmak istediğimiz adım sınırı budur. @eq:stf-stage-system için Newton yöntemi, tüm sistemin Jacobi matrisini ister. Bu, aşamalardaki $s$ tane $\partial f/\partial y$ Jacobi matrisinden kurulan, boyutu $s n$ olan bir matristir. Basitleştirilmiş Newton hepsini tek bir $J \approx \partial f/\partial y (t_0, y_0)$ matrisiyle değiştirir. Yinelemenin matrisi o zaman $\delta_{ij} I - h a_{ij} J$ bloklarıyla $I - h A \otimes J$ olur. Bu matris adım boyunca değişmez, bu yüzden maliyeti yaklaşık $\frac{2}{3} (s n)^{3}$ olan tek bir LU ayrışımı bütün yinelemelere yeter ve $J$ hatta birkaç adım boyunca korunabilir. Program bu matrisi kurar ve düzeltmeler yuvarlama düzeyine inene kadar yineler.

```go file=examples/C1/stiff/stiff.go region=radau-iia
J := jac(t, y)
M := make([][]float64, s*n) // I - h (A kron J)
for i := 0; i < s; i++ {
    for p := 0; p < n; p++ {
        M[i*n+p] = make([]float64, s*n)
        for j := 0; j < s; j++ {
            for q := 0; q < n; q++ {
                M[i*n+p][j*n+q] = -h * m.A[i][j] * J[p][q]
            }
        }
        M[i*n+p][i*n+p]++
    }
}
Z := make([]float64, s*n) // the stage increments Z_i = Y_i - y, from 0
evals := 0
for it := 0; it < 10; it++ {
    F := make([][]float64, s)
    for j := 0; j < s; j++ {
        Y := make([]float64, n)
        for p := range Y {
            Y[p] = y[p] + Z[j*n+p]
        }
        F[j] = f(t+m.C[j]*h, Y)
    }
    evals += s
    G := make([]float64, s*n) // minus the residual of Z = h (A kron I) F
    for i := 0; i < s; i++ {
        for p := 0; p < n; p++ {
            g := Z[i*n+p]
            for j := 0; j < s; j++ {
                g -= h * m.A[i][j] * F[j][p]
            }
            G[i*n+p] = -g
        }
    }
    d := solve(M, G)
    small := true
    for i := range Z {
        Z[i] += d[i]
        if math.Abs(d[i]) > 1e-12*(1+ode.Norm(y)) {
            small = false
        }
    }
    if small {
        z := make([]float64, n)
        for p := range z {
            z[p] = y[p] + Z[(s-1)*n+p] // the method is stiffly accurate: y_1 = Y_s
        }
        return z, evals, true
    }
}
```

Üretim kodları daha da ileri gider. Üç aşamalı Radau IIA'nın $A$ matrisinin tek bir gerçek özdeğeri ve bir karmaşık özdeğer çifti vardır. Taban değişimi, $I - h A \otimes J$'yi boyutu $n$ olan bir gerçek ve bir karmaşık sisteme ayırır. Bunun maliyeti, boyutu $3 n$ olan tam sistemin maliyetinin yaklaşık beşte biridir [@hairer1996, Kısım IV.8]. `Radau` fonksiyonumuz adım uzunluğunu adım ikileme ile kontrol eder: bir adımı iki yarım adımla karşılaştırır ve aradaki farkın $2^{5} - 1$'e bölümü hatayı kestirir. Bu basit ve güvenlidir, ama kabul edilen her adım için üç adıma mal olur. Robertson problemi için bağıl toleransı $10^{-6}$ alırsak @fig:stf-robertson içindeki resimde görülen 23 adımı atar.

::: check chk:stf-implicit-rk
1. $s = 1$ ve $c_1 = \theta$ düğümlü kolokasyon yönteminin tablosunu bulun.
2. @eq:stf-mnd ile $c = (\frac{1}{3}, 1)$ düğümlerinin @eq:stf-radau2 içindeki $R$'yi verdiğini kontrol edin.
3. Üç aşamalı Radau IIA'nın bir adımında Robertson problemi için kaç bilinmeyen vardır ve Newton matrisinin boyutu nedir?
:::
