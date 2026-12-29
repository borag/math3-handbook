---
title: Nyström yöntemi
source: content/N24-integral-equations/12-numerical-methods/02-nyst-method.md
source_hash: "ff2a198d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$, $[a, b]^2$ üzerinde gerçek ya da karmaşık sürekli bir fonksiyon ve $(Ku)(x) = \int_a^b k(x, y) u(y) \, dy$ olsun. $[a, b]$'de farklı $x_1, \dots, x_n$ düğümleri ve gerçek $w_1, \dots, w_n$ ağırlıkları olan bir kural alın. $K$ operatöründe integralin yerine kuralı koyarız. Bu, şu operatörü verir:
$$ (K_n u)(x) = \sum_{j=1}^n w_j \, k(x, x_j) \, u(x_j) , \qquad u \in C[a, b] . $$ {#eq:nyst-operator}
Kısaca **Nyström yöntemi** (Nyström method), $u - Ku = g$ yerine $u_n - K_n u_n = g$ denklemini çözer. Bölüm 2'deki gibi bir $\lambda$ parametresi burada $k$'nin bir parçasıdır.

$K_n$ operatörü $u$'nun tek tek noktalardaki değerlerine ihtiyaç duyar. Bu yüzden maksimum normuyla $C[a, b]$'de çalışırız. $L^2(a, b)$'deki bir fonksiyonun noktalarda değeri yoktur ve $K_n$'nin orada anlamı yoktur. $C[a, b]$ üzerinde operatör sınırlıdır ve
$$ \lVert K_n \rVert = \max_{a \le x \le b} \, \sum_{j=1}^n |w_j| \, |k(x, x_j)| . $$ {#eq:nyst-operator-norm}
Gerçekten, toplam bir sınırdır. Sabit bir $x$ için $|u| \le 1$ olan sürekli bir $u$ fonksiyonu düğümlerde, mutlak değeri en çok 1 olan herhangi $n$ değeri alabilir; demek ki sınıra ulaşılır. $K_n$'nin görüntüsünü $n$ tane $k(\cdot, x_j)$ fonksiyonu gerer. Demek ki $K_n$ sonlu ranklıdır ve kompakttır.

## Sistem

::: proposition prop:nyst-system (Operatör ve matris) {lean="none: the library has no quadrature rules for integral equations"}
$A$, elemanları $a_{ij} = w_j k(x_i, x_j)$ olan $n \times n$ matris ve $g \in C[a, b]$ olsun.

1. $u_n \in C[a, b]$, $u_n - K_n u_n = g$ denklemini çözerse $z_i = u_n(x_i)$ sayıları şu sistemi çözer:
$$ z_i - \sum_{j=1}^n w_j k(x_i, x_j) z_j = g(x_i) , \qquad i = 1, \dots, n . $$ {#eq:nyst-system}
2. $z_1, \dots, z_n$, @eq:nyst-system sistemini çözerse
$$ u_n(x) = g(x) + \sum_{j=1}^n w_j k(x, x_j) z_j $$ {#eq:nyst-interpolation}
fonksiyonu $u_n - K_n u_n = g$ denklemini çözer ve $u_n(x_i) = z_i$'dir.
3. $I - K_n$ operatörü ancak ve ancak $I - A$ matrisi tersinirse $C[a, b]$'nin bir birebir örten dönüşümüdür.
4. Bu durumda $\lVert (I - A)^{-1} \rVert \le \lVert (I - K_n)^{-1} \rVert$ ve $\lVert I - A \rVert \le 1 + \lVert K_n \rVert$'dir; burada matrislerin normu, $\mathbb{C}^n$ üzerindeki maksimum normuna karşılık gelen normdur.
:::

::: proof
1. Denklemde $x = x_i$ koyun.

2. @eq:nyst-interpolation fonksiyonu süreklidir. $x = x_i$'deki değeri, @eq:nyst-system gereğince $g(x_i) + \sum_j w_j k(x_i, x_j) z_j = z_i$'dir. Demek ki @eq:nyst-interpolation içinde $z_j$ yerine $u_n(x_j)$ yazabiliriz ve bu, $u_n = g + K_n u_n$'dir.

3. Madde 1 ve 2, denklemin $u_n$ çözümleri ile sağ tarafı $b = (g(x_i))_i$ olan sistemin $z$ çözümleri arasında birebir örten bir eşleme verir. $I - A$ tersinirse sistemin her $b$ için tam olarak bir çözümü vardır, dolayısıyla denklemin de her $g$ için tam olarak bir çözümü vardır. Tersine, $I - K_n$ birebir örten ve $b \in \mathbb{C}^n$ olsun. Düğümler farklıdır, dolayısıyla $g(x_i) = b_i$ olan bir $g \in C[a, b]$ vardır. Denklemin bu $g$ için bir çözümü vardır, dolayısıyla sistemin de $b$ için bir çözümü vardır. Örten bir kare matris tersinirdir.

4. $b \in \mathbb{C}^n$ için $g$, $g(x_i) = b_i$ olan, komşu düğümlerin arasında doğrusal, düğümlerin dışında sabit olan fonksiyon olsun. O zaman $\lVert g \rVert = \max_i |b_i|$'dir. $z = (I - A)^{-1} b$ vektörünün elemanları, $u_n = (I - K_n)^{-1} g$ olmak üzere $u_n(x_i)$'dir. Demek ki $\max_i |z_i| \le \lVert u_n \rVert \le \lVert (I - K_n)^{-1} \rVert \max_i |b_i|$'dir. İkinci sınır, $x = x_i$ noktalarındaki @eq:nyst-operator-norm eşitliğidir.
:::

@eq:nyst-interpolation formülü yöntemin bir parçasıdır. $u_n$'yi, $g$ ile $k$'nin içerdiği bilgiyle, bütün noktalarda verir. $(x_i, z_i)$ noktalarından geçen bir eğri bu bilgiyi kullanmazdı. @fig:nyst-interpolant bunu Kısım 1'in denklemi ve üç düğüm için gösterir.

::: figure fig:nyst-interpolant {fig=n24-nyst-interpolant width=0.62}
@sec:nyst-opening kısmındaki denklem, 2 adımlı yamuk kuralıyla. Noktalar üç $z_j$ sayısıdır, onlardan geçen eğri ise @eq:nyst-interpolation ile verilen $u_2$'dir. Kesikli eğri $e^x$ çözümüdür. $u_2$ eğrisi, üç sayıdan geldiği hâlde, çözüm kadar pürüzsüzdür.
:::

::: algorithm alg:nyst-solve (Nyström yöntemi)
Girdi: sürekli bir `k` çekirdeği, düğümleri `r.X` ve ağırlıkları `r.W` olan bir `r` kuralı ve bir `g` fonksiyonu. Çıktı: $u_n$'nin düğümlerdeki değerleri ve sonra her $x$ için $u_n(x)$.

Birinci adım, @eq:nyst-system sisteminin $I - A$ matrisini doldurur ve sistemi satır değiştirmeli yok etmeyle çözer.

```go file=examples/N24/nystrom/nystrom.go region=solve
b := make([]float64, len(r.X))
for i, x := range r.X {
    b[i] = g(x)
}
u := layers.Solve(Matrix(k, r), b)
```

İkinci adım @eq:nyst-interpolation formülüdür.

```go file=examples/N24/nystrom/nystrom.go region=at
u := s.G(x)
for j, y := range s.R.X {
    u += s.R.W[j] * s.K(x, y) * s.U[j]
}
return u
```

Birinci adım, çekirdeğin $n^2$ değerine ve yaklaşık $\frac13 n^3$ çarpmaya mal olur. İkinci adımın her noktası, çekirdeğin $n$ değerine mal olur.
:::

$I - A$ matrisi aynı zamanda @alg:fdet-matrix algoritmasının matrisidir. Demek ki tek bir yok etme hem çözümü hem de $D$ determinantının bir yaklaşımını verir. Yöntem, N7'nin ispatsız kullandığı @alg:fred-nystrom algoritmasıdır. Madde 4, sistemin denklem kadar iyi koşullu olduğunu söyler: $\lVert K_n \rVert$ ile $\lVert (I - K_n)^{-1} \rVert$ sınırlı kalırsa matrislerin koşul sayıları da sınırlı kalır. Kısım 1'in çekirdeği ve 1'den 64'e kadar adımlı yamuk kuralı için maksimum normundaki koşul sayıları 5.0 ile 6.8 arasındadır.

Planlanan Rastgeleleştirilmiş Sayısal Doğrusal Cebir cildi, Nyström'ün adını başka bir yöntem için kullanır. Orada büyük bir matrisin yerine, onun birkaç sütunundan yapılmış düşük ranklı bir matris konur.

## Operatörler normda yakınsamaz

$\lVert K_n - K \rVert$ 0'a yakınsasaydı Neumann serisi çözümlerin yakınsaklığını tek satırda verirdi. Bu, 0 dışında hiçbir çekirdek ve hiçbir kural dizisi için olmaz.

::: proposition prop:nyst-no-norm (Normda yakınsama yoktur) {lean="none: the library has no quadrature rules for integral equations"}
$k$, $[a, b]^2$ üzerinde sürekli ve $K_n$, sonlu sayıda düğümü olan bir kurala ait olsun. O zaman
$$ \lVert K_n - K \rVert \ge \lVert K \rVert = \max_{a \le x \le b} \int_a^b |k(x, y)| \, dy . $$
:::

::: proof
$M = \max |k|$ olsun. $x \mapsto \int_a^b |k(x, y)| \, dy$ fonksiyonu süreklidir. $x_0$, onun en büyük değeri $m$'yi aldığı bir nokta olsun. $\lVert u \rVert \le 1$ için bütün $x$'lerde $|(Ku)(x)| \le m$'dir, dolayısıyla $\lVert K \rVert \le m$'dir.

$0 < \delta < 1$ olsun. $s(y) = \overline{k(x_0, y)} \, / \, (|k(x_0, y)| + \delta)$ fonksiyonu süreklidir ve $|s| \le 1$'dir. $0 \le \eta \le 1$ olan, bütün düğümlerde 0 olan ve düğümlerin çevresindeki, toplam uzunluğu $\delta$ olan küçük aralıkların dışında 1 olan sürekli bir $\eta$ fonksiyonu seçin. $u = \eta s$ olsun. O zaman $\lVert u \rVert \le 1$'dir. $p = |k(x_0, y)|$ sayısı $\frac{p^2}{p + \delta} \ge p - \delta$ eşitsizliğini sağlar. Demek ki
$$ (Ku)(x_0) = \int_a^b \eta(y) \, \frac{|k(x_0, y)|^2}{|k(x_0, y)| + \delta} \, dy \ge \int_a^b \big( |k(x_0, y)| - \delta \big) \, dy - M \delta = m - (b - a + M) \delta . $$
Burada $M\delta$ terimi, $1 - \eta$'nın 0 olmadığı küçük aralıklar içindir. $\delta$ keyfî olduğundan $\lVert K \rVert \ge m$'dir. Ama düğümlerde $u = 0$'dır, dolayısıyla $K_n u = 0$'dır. Aynı $u$ fonksiyonu $\lVert (K_n - K) u \rVert \ge m - (b - a + M) \delta$ ve $\lVert K_n - K \rVert \ge m = \lVert K \rVert$ verir.
:::

İspattaki $u$ fonksiyonunun büyüklüğü 1'e yakındır ve her düğümde dar bir vadisi vardır. Kural yalnızca vadilerin diplerini görür. Daha çok düğüm için vadiler başka yerlerdedir ve böyle bir fonksiyon her zaman vardır. Ama fonksiyon $n$'ye bağlıdır. *Sabit* bir sürekli $u$ fonksiyonu için toplamlar integrale yakınsar, çünkü tek bir fonksiyonun vadileri düğümleri izleyemez. Sonraki kısım yalnızca bunu kullanır.

::: check chk:nyst-method
1. Sabit $k = c$ çekirdeği ve $\sum_j w_j = b - a$ olan bir kural için @eq:nyst-system sistemini yazın. Sistemi $g = 1$ için çözün. Hangi $c$ için çözümü yoktur?
2. Bir kuralın iki düğümü eşittir. @prop:nyst-system önermesinin 3. maddesinin ispatında ne ters gider? Kuralı nasıl onarırsınız?
3. Bir arkadaşınız şöyle diyor: “$z_i$ sayılarından geçen spline'lar kullanıyorum, çünkü çözüm pürüzsüz.” @eq:nyst-interpolation, spline'ların vermediği neyi verir?
:::
