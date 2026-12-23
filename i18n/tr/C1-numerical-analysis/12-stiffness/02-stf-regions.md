---
title: Test denklemi ve kararlılık bölgeleri
source: content/C1-numerical-analysis/12-stiffness/02-stf-regions.md
source_hash: "4bc58474"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:stf-linearized ile verilen doğrusallaştırma, kararlılık sorusunu $e' = J e$ biçimindeki doğrusal sistemlere indirger. $J$ köşegenleştirilebilir ise bir değişken değişimi böyle bir sistemi her özdeğer için bir skaler denkleme, yani $w' = \lambda w$ denklemine ayırır. Bu yüzden önce bir yöntemi tek bir skaler denklem üzerinde inceleriz.

::: definition def:stf-test-equation (Test denklemi)
Dahlquist'in **test denklemi** (test equation)
$$ y' = \lambda y , \qquad y(0) = 1 , \qquad \lambda \in \mathbb{C} , $$ {#eq:stf-test}
denklemidir ve çözümü $y(t) = e^{\lambda t}$ olur. $\operatorname{Re} \lambda < 0$ olduğunda çözüm sönümlenir.
:::

::: lean def:stf-test-equation
:::

$\lambda$ sayısı karmaşıktır, çünkü gerçek matrislerin karmaşık özdeğerleri olabilir; örneğin bir osilatörünkiler $\pm i \omega$'dır. @eq:stf-test denklemine $h$ adımıyla uygulanan bir yöntem, $h$ ve $\lambda$'ya yalnızca $z = h \lambda$ çarpımı yoluyla bağlıdır. Kesin çözüm sönümlendiğinde hesaplanan değerlerin de sönümlenmesini, ya da en azından sınırlı kalmasını isteriz.

## Kararlılık fonksiyonu

::: theorem thm:stf-stability-function (Bir Runge-Kutta yönteminin kararlılık fonksiyonu)
Bir Runge-Kutta yönteminin $s$ aşamalı $A$, $b$, $c$ tablosu olsun ve $\mathbb{1} = (1, \dots, 1)^{T} \in \mathbb{R}^{s}$ olsun. Yöntemin @eq:stf-test denklemine $y_0$'dan yaptığı bir adım, $I - z A$ tersinir olduğu sürece $y_1 = R(z) \, y_0$, $z = h \lambda$ verir ve
$$ R(z) = 1 + z \, b^{T} (I - z A)^{-1} \mathbb{1} = \frac{\det (I - z A + z \mathbb{1} b^{T})}{\det (I - z A)} . $$ {#eq:stf-stability-function}
Yani $R$, payının ve paydasının derecesi en çok $s$ olan bir rasyonel fonksiyondur. Açık bir yöntem için $R$, derecesi en çok $s$ olan bir polinomdur. Yöntemin mertebesi $p$ ise $z \to 0$ iken $R(z) = e^{z} + O(z^{p + 1})$ olur.
:::

::: proof
@eq:osm-runge-kutta içindeki aşamalar için $K_i = h k_i$ yazalım. $f(t, y) = \lambda y$ için bunlar $K_i = z (y_0 + \sum_j a_{ij} K_j)$ eşitliğini, yani $(I - z A) K = z y_0 \mathbb{1}$ eşitliğini sağlar. O zaman $y_1 = y_0 + b^{T} K = (1 + z b^{T} (I - z A)^{-1} \mathbb{1}) \, y_0$ olur. İkinci biçim için, $M = I - z A$, $u = z \mathbb{1}$ ve $v = b$ ile matris determinant lemması $\det (M + u v^{T}) = \det M \, (1 + v^{T} M^{-1} u)$ oranı verir. Her elemanın derecesi en çok 1 olduğundan her determinant, $z$ cinsinden derecesi en çok $s$ olan bir polinomdur. Açık bir yöntem için $A$ kesin alt üçgensel olduğundan $\det (I - z A) = 1$ olur. Mertebesi $p$ olan bir yöntemin, $\lambda$ sabitlenmiş pürüzsüz @eq:stf-test probleminde yerel hatası $O(h^{p + 1})$'dir. $y(h) = e^{z}$ olduğundan bu, $R(z) - e^{z} = O(z^{p + 1})$ verir.
:::

::: lean thm:stf-stability-function
:::

::: definition def:stf-stability-function (Kararlılık fonksiyonu)
@eq:stf-stability-function ile verilen $R$ rasyonel fonksiyonuna Runge-Kutta yönteminin **kararlılık fonksiyonu** (stability function) denir.
:::

::: lean def:stf-stability-function
:::

Açık Euler için $R(z) = 1 + z$ olur. Bu, $z = -50 h$ ile @eq:stf-euler-factor ifadesidir. Kapalı Euler için $R(z) = 1/(1 - z)$, yamuk yöntemi için $R(z) = (1 + z/2)/(1 - z/2)$ olur. $s$ aşamalı ve mertebesi $p = s \le 4$ olan açık bir yöntemde $R$ polinomu, $z^{s}$'e kadar $e^{z}$ ile örtüşür. Dolayısıyla $R$, $1 + z + \dots + z^{s}/s!$ Taylor polinomudur. RK4 için bu polinom şudur:
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$ {#eq:stf-rk4}
Program, herhangi bir tablo için $R(z)$ değerini hesaplar. $(I - z A) k = \mathbb{1}$ karmaşık doğrusal sistemini Gauss yok etmesiyle çözer ve $1 + z \, b^{T} k$ değerini oluşturur.

```go file=examples/C1/stiff/stiff.go region=stability-function
s := len(m.B)
M := make([][]complex128, s) // I - zA
one := make([]complex128, s)
for i := range M {
    M[i] = make([]complex128, s)
    for j := range M[i] {
        M[i][j] = -z * complex(m.A[i][j], 0)
    }
    M[i][i]++
    one[i] = 1
}
k := csolve(M, one) // the stages: (I - zA) k = 1
r := complex(1, 0)
for i := range k {
    r += z * complex(m.B[i], 0) * k[i]
}
return r
```

## Mutlak kararlılık bölgesi

::: definition def:stf-region (Mutlak kararlılık bölgesi)
$R$ kararlılık fonksiyonuna sahip bir Runge-Kutta yönteminin **mutlak kararlılık bölgesi** (region of absolute stability) şu kümedir:
$$ \mathcal{S} = \{ z \in \mathbb{C} : \lvert R(z) \rvert \le 1 \} . $$ {#eq:stf-region}
@eq:lmm-method doğrusal çok adımlı yöntemi için $\mathcal{S}$, $\alpha_k - z \beta_k \ne 0$ olan ve $\rho(\zeta) - z \sigma(\zeta)$ polinomunun @def:lmm-root-condition içindeki kök koşulunu sağladığı $z$ değerlerinin kümesidir.
:::

::: lean def:stf-region
:::

$z \in \mathcal{S}$ için $y_n = R(z)^{n}$ değerleri sınırlı kalır. $\lvert R(z) \rvert > 1$ olduğunda bu değerler $\lvert R(z) \rvert^{n}$ gibi büyür, oysa kesin çözüm sönümlenebilir. Çok adımlı durum @sec:stf-multistep-regions kısmında açıklanır. Bu bölümdeki şekiller $\mathcal{S}$ kümesini bir ızgara üzerinde hesaplar: program her ızgara noktasında bir test yapar ve bölgenin sınırı $\lvert R \rvert = 1$ eş düzey eğrisi olarak çizilir.

```go file=examples/C1/stiff/stiff.go region=region-grid
g := make([][]bool, ny)
for j := range g {
    g[j] = make([]bool, nx)
    y := y0 + float64(j)*(y1-y0)/float64(ny-1)
    for i := range g[j] {
        x := x0 + float64(i)*(x1-x0)/float64(nx-1)
        g[j][i] = stable(complex(x, y))
    }
}
return g
```

@fig:stf-rk-regions içindeki resim, beş açık yöntemin bölgelerini gösteriyor. Açık Euler'in bölgesi, merkezi $-1$ ve yarıçapı 1 olan $\lvert 1 + z \rvert \le 1$ diskidir. Beş bölgenin hepsi sınırlıdır, polinomlar için böyle olması gerekir, ve aşama sayısıyla yavaş büyürler: negatif gerçek eksende $-2$, $-2$, $-2.51$, $-2.79$ ve $-3.31$ noktalarına ulaşırlar. RK3 ve RK4, sırasıyla $\sqrt{3}$ ve $2 \sqrt{2}$'ye kadar sanal eksenin bir parçasını içerir. Bu, sönümsüz salınımlar için önemlidir. Açık Euler ve Heun yöntemi, 0 dışında sanal eksenin hiçbir noktasını içermez, çünkü $\lvert 1 + i y \rvert^{2} = 1 + y^{2}$ ve $\lvert 1 + i y - y^{2}/2 \rvert^{2} = 1 + y^{4}/4$ olur.

::: figure fig:stf-rk-regions {fig=c1-stf-rk-regions width=0.8}
Açık Euler, Heun yöntemi, RK3, RK4 ve 5. mertebeden Dormand-Prince yönteminin mutlak kararlılık bölgeleri (gölgeli). Negatif gerçek eksende sırasıyla $-2$, $-2$, $-2.51$, $-2.79$ ve $-3.31$ noktasında biterler. Dormand-Prince bölgesinin $0.95 \pm 3.6 i$ yakınında iki küçük adası vardır ve RK4 bölgesini kapsamaz.
:::

## Doğrusal sistemler

Skaler bölgeler, matrisi köşegenleştirilebilir olan doğrusal sistemlerin kararlılığını belirler. Burada $\kappa(V) = \lVert V \rVert_2 \lVert V^{-1} \rVert_2$, $V$'nin [[condition-number|koşul sayısı]]dır.

::: proposition prop:stf-linear-system (Doğrusal bir sistem için kararlılık) {lean="none: the proof needs the spectral norm of the matrix V and its condition number, and it is long"}
$J = V \Lambda V^{-1}$ ve $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_m)$ olsun ve $y' = J y$ sistemine $h$ adımlı bir Runge-Kutta yöntemi uygulayalım. O zaman
$$ \lVert y_n \rVert_2 \le \kappa(V) \, \max_i \lvert R(h \lambda_i) \rvert^{n} \, \lVert y_0 \rVert_2 . $$ {#eq:stf-system-bound}
Özel olarak, her $i$ için $h \lambda_i \in \mathcal{S}$ ise her $n$ için $\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$ olur.
:::

::: proof
$w = V^{-1} y$ olsun. Yöntem, doğrusal değişken değişimiyle uyumludur: $k_1, \dots, k_s$, $y_n$'den başlayan $y' = J y$ için aşamalarsa, $V^{-1} k_i$ de $V^{-1} y_n$'den başlayan $w' = \Lambda w$ için aşamalardır. Bunun nedeni, @eq:osm-runge-kutta içindeki her aşama denkleminin aşamalara ve değerlere göre doğrusal olmasıdır. $w' = \Lambda w$ sistemi, her bileşen için bir tane olmak üzere $m$ test denklemidir. Bu yüzden $w_{n, i} = R(h \lambda_i)^{n} w_{0, i}$ olur ve $\lVert w_n \rVert_2 \le \max_i \lvert R(h \lambda_i) \rvert^{n} \lVert w_0 \rVert_2$ elde edilir. Sonra $\lVert y_n \rVert_2 = \lVert V w_n \rVert_2 \le \lVert V \rVert_2 \lVert w_n \rVert_2$ ve $\lVert w_0 \rVert_2 \le \lVert V^{-1} \rVert_2 \lVert y_0 \rVert_2$ olur.
:::

Normal bir matris için $V$ üniterdir ve $\kappa(V) = 1$ olur. Normalden uzak bir matriste $\kappa(V)$ çarpanı büyük olabilir. Özdeğerler büyük $n$ için davranışı verir ama geçici büyümeyi vermez. Büyük katı sistemlerin tipik bir kaynağı çizgiler yöntemidir. $[0, 1]$ üzerinde, iki uçta $u = 0$ olacak şekilde $u_t = u_{xx}$ denklemini, $\Delta x = 1/(N + 1)$ olan bir ızgara üzerindeki $u_i(t) \approx u(i \Delta x, t)$ değerleri ve $x$'e göre ikinci farkla değiştirin:
$$ u_i' = \frac{u_{i - 1} - 2 u_i + u_{i + 1}}{\Delta x^{2}} \qquad (i = 1, \dots, N) , $$ {#eq:stf-heat}
burada $u_0 = u_{N + 1} = 0$ olur. Bu sistemin matrisi simetriktir ve özdeğerleri şunlardır:
$$ \lambda_k = -\frac{4}{\Delta x^{2}} \sin^{2} \frac{k \pi \Delta x}{2} \qquad (k = 1, \dots, N) , $$
bu değerler $-\pi^{2}$ ile yaklaşık $-4/\Delta x^{2}$ arasındadır. $N = 20$ için bunlar $[-1754, -9.85]$ aralığında yer alır. @prop:stf-linear-system gereğince RK4, $h \le 2.79/1754 \approx 1.59 \cdot 10^{-3}$ için kararlıdır; @fig:stf-eigenvalues içindeki resim bu sınırın iki yanını gösterir. $\Delta x$'i yarıya indirmek kararlı adımı 4'e böler, oysa istediğimiz mod olan en yavaş mod değişmez.

::: figure fig:stf-eigenvalues {fig=c1-stf-eigenvalues width=0.95}
$N = 20$ ve RK4 ile @eq:stf-heat sistemi. (a) RK4 bölgesine (gri) karşı $h \lambda_k$ noktaları: $h = 1.5 \cdot 10^{-3}$ için (eksenin üstünde çizilmiş) hepsi içeridedir; $h = 2 \cdot 10^{-3}$ için (altta) büyüklükçe en büyük altı nokta dışarıdadır, sonuncusu $-3.51$'dedir. (b) $u_i(0) = 1$ için $t = 0.1$'e kadar en büyük $\lvert u_i \rvert$, logaritmik ölçekte. Küçük adım $0.47$'de biter; büyük adımda $\lvert R(-3.51) \rvert = 2.76$ olur ve değerler yaklaşık $10^{18}$'e kadar büyür.
:::

::: check chk:stf-regions
1. Heun yönteminin $R(z)$ fonksiyonunu tablosundan @eq:stf-stability-function ile hesaplayın.
2. $z = -1 + i$ açık Euler'in bölgesinde mi? $z = -2.5$ RK4'ün bölgesinde mi?
3. @eq:stf-heat içinde $N = 40$ ise RK4'ün en büyük kararlı adımı nedir?
:::
