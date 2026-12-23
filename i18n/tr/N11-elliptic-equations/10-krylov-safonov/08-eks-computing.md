---
title: "Maksimum ilkesini koruyan bir şema"
source: content/N11-elliptic-equations/10-krylov-safonov/08-eks-computing.md
source_hash: "7fb706bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Negatif olmayan ağırlıklar

$n = 2$ ve $h = \frac1N$ olsun. $-A : D^2 u = f$'yi adımı $h$ olan bir ızgara üzerinde çözmek istiyoruz. Elemanları tam sayı olan bir $e$ vektörünün yönündeki ikinci fark şudur:
$$ \delta_e^2 u(x) = u(x + he) - 2u(x) + u(x - he) . $$
Pürüzsüz bir $u$ için bu, $h^2 \, D^2 u(x) e \cdot e$'ye yakındır. Demek ki $A = \sum_e w_e \, e \otimes e$ ise
$$ L_h u(x) = - \frac{1}{h^2} \sum_e w_e(x) \, \delta_e^2 u(x) $$ {#eq:eks-scheme}
$-A : D^2 u$'ya yakındır. $L_h$'nin matrisinde köşegen dışındaki elemanlar $-\frac{w_e}{h^2}$'dir. @prop:emx-discrete gereğince bütün $w_e \ge 0$ ise ayrık maksimum ilkesi geçerlidir. $w_e \ge 0$ olan bir @eq:eks-scheme şeması bir **monoton şema**dır (monotone scheme): $x$'teki değer, komşularındaki değerlerin artan bir fonksiyonudur.

Köşegen olmayan bir matris için $e_1$ ve $e_2$ yönleri yetmez. Bir sonraki seçim, şu dört yönle en yakın sekiz noktayı kullanır:
$$ (1, 0) , \quad (0, 1) , \quad (1, 1) , \quad (1, -1) . $$

::: proposition prop:eks-nine-points (Hangi matrislerin dokuz noktası vardır?)
1. Simetrik bir $2 \times 2$ matris olan $A$'nın bu dört yönle ve bütün $w_e \ge 0$ ile bir $A = \sum_e w_e \, e \otimes e$ gösterimi ancak ve ancak şu koşul sağlanırsa vardır:
$$ a_{11} \ge |a_{12}| \quad \text{ve} \quad a_{22} \ge |a_{12}| . $$ {#eq:eks-dominant}
O zaman $a_{11} - |a_{12}|$, $a_{22} - |a_{12}|$, $\max(a_{12}, 0)$ ve $\max(-a_{12}, 0)$ böyle ağırlıklardır.
2. $\kappa \ge 1$ olsun. Özdeğerleri $1$ ve $\kappa$ olan bütün matrisler @eq:eks-dominant koşulunu ancak ve ancak $\kappa \le 3 + 2 \sqrt2 = 5.828$ ise sağlar.
:::

::: proof
*Madde 1.* Ağırlıklara, yönlerin sırasıyla, $w_1, \dots, w_4$ deyin. $A = \sum_e w_e \, e \otimes e$ denklemi şunu söyler:
$$ a_{11} = w_1 + w_3 + w_4 , \qquad a_{22} = w_2 + w_3 + w_4 , \qquad a_{12} = w_3 - w_4 . $$
Bütün $w_e \ge 0$ ise $|a_{12}| \le w_3 + w_4$'tür ve bu, en çok $a_{11}$ ve en çok $a_{22}$'dir. Tersine, önermedeki ağırlıklar bu üç denklemi sağlar.

*Madde 2.* $\kappa$'nın ekseninin açısı $\theta$ ise $a_{11} = \frac{\kappa + 1}{2} + \frac{\kappa - 1}{2} \cos 2 \theta$ ve $a_{12} = \frac{\kappa - 1}{2} \sin 2 \theta$'dır. $a_{22}$ için kosinüsün işareti değişir. $|\sin 2\theta| - \cos 2\theta$'nın bütün $\theta$'lar üzerindeki en büyük değeri $\sqrt2$'dir. Demek ki @eq:eks-dominant bütün $\theta$'lar için ancak ve ancak $\kappa + 1 \ge \sqrt2 \, (\kappa - 1)$ ise sağlanır. Bu, $\kappa \le \frac{\sqrt2 + 1}{\sqrt2 - 1} = (1 + \sqrt2)^2$ der.
:::

::: example ex:eks-hundred (1 ve 100 özdeğerleri)
$A$'nın $(2, 1)$ yönünde $100$ özdeğeri, ona dik yönde $1$ özdeğeri olsun. O zaman
$$ A = I + \tfrac{99}{5} \, (2, 1) \otimes (2, 1) = \begin{pmatrix} 80.2 & 39.6 \\ 39.6 & 20.8 \end{pmatrix} . $$
Burada $a_{22} < a_{12}$'dir. Önermedeki formül $40.6$, $-18.8$, $39.6$ ve $0$ ağırlıklarını verir. Onları kullanırsak ne olur? $f = 0$ ile tek bir iç nokta alın; sınır değeri onun üstünde ve altında $1$, öteki komşularda $0$ olsun. Şema $u = \frac{-18.8}{61.4} = -0.306$ verir. Bir olasılık ya da bir sıcaklık negatif olurdu. 1. madde gereğince dokuz nokta üzerinde hiçbir başka ağırlık seçimi işe yaramaz. Ama $A$ için ilk formülün kendisi bir gösterimdir: $(1, 0)$, $(0, 1)$ ve $(2, 1)$ yönlerinde $1$, $1$ ve $19.8$ ağırlıkları. $(2, 1)$ yönündeki komşular daha uzaktadır. $(1, 1)$ ekseni için sorun yoktur: özdeğerleri $1$ ve $100$ olan matriste $a_{11} = a_{22} = 50.5$ ve $a_{12} = 49.5$'tir.
:::

@fig:eks-stencil bu şablonu ve başka iki şablonu gösteriyor.

::: figure fig:eks-stencil {fig=n11-eks-stencil width=0.95}
Üç matris için yönler ve ağırlıklar. (a) Birim matris. (b) Satırları $(3, 2)$ ve $(2, 3)$, özdeğerleri $1$ ve $5$ olan matris. (c) @ex:eks-hundred örneğindeki matris, iki adım sağda ve bir adım yukarıda bir komşu gerektirir.
:::

Motzkin ve Wasow, verilen $a_0$ ve $a_1$ sınırları olan bütün matrisler için yeterince geniş bir şablonun var olduğunu gösterdi [@motzkinwasow1952]. Genişlik $\frac{a_1}{a_0}$ ile büyür ve sınırın yakınında uzak komşular özen ister.

## Program

::: algorithm alg:eks-scheme (İşaret testiyle dokuz nokta)
Girdi: bir $N$ sayısı, birim kare üzerindeki ızgaranın her iç noktasında bir $A(x)$ matrisi, $f$ ve $g$ fonksiyonları ve bir tolerans. Çıktı: sınırda $u = g$ ile $L_h u = f$'nin çözümü ya da bir başarısızlık. Her iç noktada @prop:eks-nine-points önermesindeki dört ağırlığı hesaplayın. Biri negatifse başarısızlıkla durun. İçeride $u = 0$ ile başlayın. İç noktaları satır satır dolaşın ve $u(x)$'in yerine şunu koyun:
$$ \frac{h^2 f(x) + \sum_e w_e \, \big( u(x + he) + u(x - he) \big)}{2 \sum_e w_e} . $$
Hiçbir değer toleranstan fazla değişmeyene kadar tekrarlayın.
:::

```go file=examples/N11/nondivergence/nondivergence.go region=scheme
// Weights returns the weights of the nine-point scheme for m in the directions
// (1,0), (0,1), (1,1), (1,-1), and false if one of them is negative.
func Weights(m Matrix) (w [4]float64, ok bool) {
    d := math.Abs(m.A12)
    w = [4]float64{m.A11 - d, m.A22 - d, math.Max(m.A12, 0), math.Max(-m.A12, 0)}
    return w, w[0] >= 0 && w[1] >= 0
}

// Solve finds the solution of -a:D^2 u = f at the points (i/n, j/n) of the unit
// square, with u = g on the boundary, by sweeps until no value changes by more
// than tol. It returns false if a weight is negative.
func Solve(n int, a func(i, j int) Matrix, f, g func(i, j int) float64, tol float64) ([][]float64, bool) {
    u, w := make([][]float64, n+1), make([][][4]float64, n+1)
    for i := range u {
        u[i], w[i] = make([]float64, n+1), make([][4]float64, n+1)
        for j := range u[i] {
            if i == 0 || j == 0 || i == n || j == n {
                u[i][j] = g(i, j)
                continue
            }
            var ok bool
            if w[i][j], ok = Weights(a(i, j)); !ok {
                return nil, false
            }
        }
    }
    h2 := 1 / float64(n*n)
    for change := math.Inf(1); change > tol; {
        change = 0
        for i := 1; i < n; i++ {
            for j := 1; j < n; j++ {
                c := w[i][j]
                s := h2*f(i, j) + c[0]*(u[i+1][j]+u[i-1][j]) + c[1]*(u[i][j+1]+u[i][j-1]) +
                    c[2]*(u[i+1][j+1]+u[i-1][j-1]) + c[3]*(u[i+1][j-1]+u[i-1][j+1])
                v := s / (2 * (c[0] + c[1] + c[2] + c[3]))
                change = math.Max(change, math.Abs(v-u[i][j]))
                u[i][j] = v
            }
        }
    }
    return u, true
}
```

Her adım bir değerin yerine komşularının bir ortalamasını koyar ve bu, hızı açıklar. Sınırın yakınında taramalar çabuk oturur, ortada ise sınırdan gelen haber yaklaşık $N^2$ tarama gerektirir. Büyük $N$ için doğrudan bir çözücü daha iyidir.

Çözüm ne kadar iyidir? $u$ pürüzsüzse monotonluk, denklemdeki küçük bir hatayı, yalnızca $a_0$ ve $a_1$'i bilen bir sabitle, $u$'daki küçük bir hataya çevirir.

::: proposition prop:eks-convergence (Şemanın hatası)
$U = (0, 1)^2$ olsun, $A(x)$ her $x \in U$'da @eq:eks-dominant koşulunu sağlasın ve sınırları $a_0$ ve $a_1$ olsun. $u$, $-A : D^2 u = f$ ile $\bar U$ üzerinde $C^4$ sınıfından olsun ve $D$, $u$'nun uzunluğu $1$ olan bir yöndeki dördüncü türevinin en büyük mutlak değeri olsun. @alg:eks-scheme algoritmasının, tam aritmetik ve $0$ toleransı için, $u_h$ çözümü şunu sağlar:
$$ |u_h - u| \le \frac{a_1 D}{24 \, a_0} \, h^2 \qquad \text{bütün ızgara noktalarında.} $$ {#eq:eks-convergence}
:::

::: proof
*Denklemdeki hata.* $x - he$'den $x + he$'ye giden doğru parçası üzerinde Taylor formülü $|\delta_e^2 u - h^2 D^2 u \, e \cdot e| \le \frac{h^4}{12} |e|^4 D$ verir. $|e|^2 \le 2$ ve $\sum_e w_e |e|^2 = \operatorname{tr} A \le 2 a_1$'dir. Demek ki $|L_h u - f| \le \frac{h^2}{12} \cdot 2 \cdot 2 a_1 D = \frac{a_1 D}{3} h^2 = T$'dir.

*Bir karşılaştırma fonksiyonu.* $A \ne 0$ olduğundan ağırlıkların en az biri $0$'dan farklıdır. $x$'te $w_e > 0$ ise $x$'ten $x + he$'ye gidebiliriz. Dört yönün her birinde ya birinci koordinat büyür ya da birinci koordinat aynı kalır ve ikincisi büyür. Demek ki sonlu sayıda adımdan sonra sınıra varırız ve @prop:emx-discrete geçerlidir. $\psi(x) = |x - (\frac12, \frac12)|^2$ olsun. $2$. dereceden bir polinom için fark bölümleri kesindir, dolayısıyla $L_h \psi = -2 \operatorname{tr} A \le -4 a_0$'dır. $W = \pm (u_h - u) + \frac{T}{4 a_0} \psi$ fonksiyonları $L_h W \le T - T = 0$'ı sağlar ve sınırda $0 \le W \le \frac{T}{4 a_0} \cdot \frac12$'dir. Demek ki her yerde $W \le \frac{T}{8 a_0}$'dır ve bu, @eq:eks-convergence eşitsizliğidir.
:::

$u = \sin(2x_1 + x_2) \, e^{x_2}$ ve özdeğerleri $1$ ve $5$ olup ekseni $x$ ile dönen bir matris için testler $N = 8$, $16$ ve $32$'de en büyük hataları $0.00375$, $0.00091$ ve $0.000226$ olarak buluyor. Oranlar $4$'e yakındır. $A$ pürüzlüyse $u$, $C^4$ sınıfından değildir ve önerme hiçbir şey söylemez. Maksimum ilkesi yine de geçerlidir ve @exr:eks-compute Hölder sürekliliğine bakar.

## Bilgisayarla temas kümeleri

İkinci program, düzlemdeki bir fonksiyonun @def:eks-contact tanımındaki anlamda temas kümesini bulur. Boyut $1$'de bir grafiğin noktalarının üstündeki en küçük içbükey fonksiyon, bir dışbükey örtünün üst kenarıdır ve soldan sağa tek bir geçiş onu bulur. Boyut $2$'de eğimleri kullanırız: bir listenin her $p$'si için $\beta(p) = \max_x (u(x) - p \cdot x)$ olsun. $\beta(p) + p \cdot x$ düzlemi grafiğe yukarıdan değer. Listenin bütün $p$'leri üzerinden minimum, $u$'nun üstünde içbükey bir fonksiyondur ve onun, listenin adımı ölçüsünde bir farkla, $u$'ya eşit olduğu yerde değme noktaları vardır.

::: algorithm alg:eks-contact (Üst temas kümesi ve eğimler)
Girdi: $u$'nun bir ızgaradaki ve sınır noktalarındaki değerleri ve iki sayı listesi, $p_1$ ve $p_2$. Çıktı: $E(x) = \min_p (\beta(p) + p \cdot x)$ fonksiyonu ve $\beta(p)$ maksimumunun içeride sınırdakinden büyük olduğu $p$ eğimlerinin sayısı. Her $p_1$ için önce her $x_2$ için $\max_{x_1} (u(x) - p_1 x_1)$'i hesaplayın. Sonra her $p_2$ için $x_2$ üzerinden maksimum, bir sütundan yalnızca bir geçiş gerektirir.
:::

```go file=examples/N11/nondivergence/nondivergence.go region=contact
// Point is a point of the plane with the value of a function there.
type Point struct{ X, Y, U float64 }

// Contact takes the values u[i][j] at the points (xs[i], ys[j]), with NaN
// outside the domain, values on the boundary, and lists of slopes. It returns
// the smallest function env[i][j] >= u[i][j] that is a minimum of planes with
// these slopes, and the number of slopes for which the maximum of u(x) - p x is
// larger inside than on the boundary.
func Contact(xs, ys []float64, u [][]float64, edge []Point, ps, qs []float64) (env [][]float64, inner int) {
    env = make([][]float64, len(xs))
    for i := range env {
        env[i] = make([]float64, len(ys))
        for j := range env[i] {
            env[i][j] = math.Inf(1)
        }
    }
    row, low := make([]float64, len(ys)), make([]float64, len(ys))
    for _, p := range ps {
        for j := range ys { // the maximum over x for each y
            row[j], low[j] = math.Inf(-1), math.Inf(1)
            for i, x := range xs {
                if v := u[i][j] - p*x; v > row[j] {
                    row[j] = v
                }
            }
        }
        for _, q := range qs {
            in, out := math.Inf(-1), math.Inf(-1)
            for j, y := range ys {
                if v := row[j] - q*y; v > in {
                    in = v
                }
            }
            for _, e := range edge {
                if v := e.U - p*e.X - q*e.Y; v > out {
                    out = v
                }
            }
            if in > out {
                inner++
            }
            top := math.Max(in, out) // the plane top + p x + q y lies above u
            for j, y := range ys {
                if v := top + q*y; v < low[j] {
                    low[j] = v
                }
            }
        }
        for i, x := range xs {
            for j := range ys {
                env[i][j] = math.Min(env[i][j], low[j]+p*x)
            }
        }
    }
    return env, inner
}
```

İlk döngü programı hızlı yapar: $m^2$ noktalı bir ızgarada $p_1$'in $m$ değeri ve $p_2$'nin $m$ değeri, $m^4$ değil, yaklaşık $m^3$ adım gerektirir.

Bu, @sec:eks-abp kısmını sayılarla test eder. Birim disk üzerinde $u = 1 - |x|^2$ için sayılan eğimlerin alanı $12.485$'tir ve kesin değer $4 \pi = 12.566$'dır. @fig:eks-slopes içindeki fonksiyon için, $200 \times 200$ hücreli bir ızgarada, eğimlerin alanı $61.9$ ve $|\det D^2 u|$'nun temas kümesi üzerindeki integrali $63.2$'dir. Program diskin $\%63$'ünü temas kümesi olarak sayar. Kesin oran $1 - \frac{1.2}{2.2 \sqrt2}$, yani yaklaşık $\%61$'dir.

## Bir rastgele yürüyüş {#sec:eks-p4-link link=P4}

Bu isteğe bağlı kısım, bölümü P4 Stokastik Süreçler'e bağlar. Kitabın geri kalanı ona bağlı değildir.

Ağırlıklar olasılıklar verir. Izgara üzerinde bir nokta yürüsün. $x$'ten $x + he$'ye ya da $x - he$'ye, her birine şu olasılıkla, adım atar:
$$ P(x, x \pm he) = \frac{w_e(x)}{2 S(x)} , \qquad S(x) = \sum_e w_e(x) . $$ {#eq:eks-walk}
Sınırda olduğu ilk $\tau$ anında durur. $A = I$ için bu, basit rastgele yürüyüştür. $L_h u = f$ denklemi şununla aynıdır:
$$ u(x) = \sum_y P(x, y) \, u(y) + \frac{h^2 f(x)}{2 S(x)} . $$
$f = 0$ için bu, $u$'nun yürüyüş için harmonik olduğunu söyler (@def:drift-harmonic). $f \ge 0$ ve $g \ge 0$ için @thm:drift-minimal-solution, çözüm için, $x$'te başlayan yollar üzerinden bir beklenen değer olarak, bir formül verir:
$$ u(x) = \mathbb{E}_x \Big[ g(X_\tau) + \sum_{k < \tau} \frac{h^2 f(X_k)}{2 S(X_k)} \Big] . $$ {#eq:eks-expectation}
@ex:drift-two-ends, $f = 0$ ile boyut $1$'de bu formüldür. Negatif olan bir ağırlık bir olasılık değildir. Demek ki @eq:eks-dominant koşulu yürüyüşün var olup olmadığını da belirler. @fig:eks-walk iki matris için yollar gösteriyor.

::: figure fig:eks-walk {fig=n11-eks-walk width=0.9}
@eq:eks-walk yürüyüşünün, bir diskin merkezinden sınırına giden üç yolu. (a) $A = I$. (b) $A$'nın satırları $(3, 2)$ ve $(2, 3)$'tür ve yollar, $5$ özdeğerine ait olan $(1, 1)$ yönünü yeğler.
:::

Bir adımın ortalaması $0$ ve ikinci momentlerinin matrisi $\frac{h^2}{S(x)} A(x)$'tir. $A = I$ için yollar, $h \to 0$ iken bir Brown hareketine (@def:bmc-brownian-rd) yaklaşır. Genel $A$ için limit bir difüzyondur ve P6 onu bir stokastik denklemden kurar. $A = \frac12 \sigma \sigma^T$ olan böyle bir $X_t$ süreci için bu bölümün teoremleri, yollar hakkında önermelerdir.

- *Alexandrov maksimum ilkesi.* $f = \mathbf{1}_E$ ve $g = 0$ olsun. O zaman $u(x)$, yolun $U$'dan çıkmadan önce $E$'de geçirdiği beklenen süredir. Demek ki bu süre en çok $C d \, |E|^{1/n}$'dir. Matris ne yaparsa yapsın, ölçüsü $0$ olan bir küme hiç süre almaz. Krylov böyle kestirimleri süreçler için ispatladı.
- *Ölçü kestirimi.* Yol $Q_3$'te başlıyorsa, $Q_1$'de ölçüsü neredeyse tam olan her kümeye, yol $Q_{4 \sqrt n}$'den çıkmadan önce, en az $\frac1M$ olasılıkla uğranır. Krylov ve Safonov'un 1979 tarihli makalesinin başlığında bu vardır [@krylovsafonov1979].
- *Hölder kestirimi.* Birbirine yakın başlayan iki yolun şansları neredeyse aynıdır. Bu, $\frac{a_1}{a_0} = 5$ ile, bölümün başındaki soruyu yanıtlar.

::: check chk:eks-computing
1. Satırları $(2, -1)$ ve $(-1, 3)$ olan matris için dört ağırlığı bulun.
2. $A$'nın özdeğerleri $1$ ve $\kappa$, $\kappa$'nın ekseni $(1, 1)$ olsun. Hangi $\kappa$'lar için dokuz nokta yeter?
3. @prop:eks-convergence önermesinde $u$, $3$. dereceden bir polinom olsun. Hata nedir?
4. @alg:eks-contact algoritmasında eğimlerin listesinde yalnızca $p = 0$ olsun. $E$ ve sayı nedir?
:::
