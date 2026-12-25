---
title: "L(D) uzayı"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/03-divl-spaces.md
source_hash: "24cf3fb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bölen bir izinler listesi görevi görebilir: her noktada bir kutbun ne kadar kötü olabileceğini ya da bir sıfırın ne kadar yüksek olması gerektiğini söyler.

## Tanım ve ilk özellikler

::: definition def:divl-space (L(D) uzayı)
$D$, kompakt $X$ Riemann yüzeyi üzerinde bir bölen olsun. $D$'nin **Riemann-Roch uzayı** (Riemann-Roch space), $X$ üzerinde $\operatorname{div} f + D \geq 0$ koşulunu sağlayan sıfırdan farklı meromorf $f$ fonksiyonlarından ve $0$'dan oluşur:
$$ L(D) = \{ f : f \text{ meromorf ve sıfırdan farklı, yüzey } X \text{ ve } \operatorname{div} f + D \geq 0 \} \cup \{ 0 \} . $$ {#eq:divl-space}
Karmaşık vektör uzayı olarak boyutu $l(D)$ ile gösterilir.
:::

::: lean def:divl-space
:::

$D = \sum_p n_p \, p$ olsun. Bir $f \neq 0$ fonksiyonu, her $p$ için $\operatorname{ord}_p f \geq - n_p$ ise $L(D)$ içindedir. $n_p > 0$ olduğu yerde mertebesi en çok $n_p$ olan bir kutba izin verilir. $n_p < 0$ olduğu yerde mertebesi en az $- n_p$ olan bir sıfır gerekir. Öteki bütün noktalarda $f$ holomorf olmalıdır. $f$, $g$ ve $f + g$ sıfırdan farklı olduğunda $\operatorname{ord}_p(f + g) \geq \min(\operatorname{ord}_p f, \operatorname{ord}_p g)$ olduğundan $L(D)$ bir vektör uzayıdır. $D \leq E$ ise $L(D) \subseteq L(E)$'dir. $D = 0$ için holomorf fonksiyonlardan oluşur, dolayısıyla $L(0) = \mathbb{C}$ ve $l(0) = 1$'dir.

::: theorem thm:divl-dimension-bound (l(D) için ilk sınırlar) {lean="none: the proof needs that a principal divisor has degree 0, which rests on the degree of a holomorphic map that Mathlib does not have"}
$D$ ve $E$, kompakt $X$ Riemann yüzeyi üzerinde bölenler olsun.

1. $D \sim E$ ise $l(D) = l(E)$'dir.
2. $\deg D < 0$ ise $L(D) = 0$'dır.
3. Her $p$ noktası için $L(D - p)$, $L(D)$'nin bir alt uzayıdır ve $\dim L(D)/L(D - p) \leq 1$'dir.
4. $\deg D \geq 0$ ise $l(D) \leq \deg D + 1$'dir.
:::

::: proof
1. $D = E + \operatorname{div} h$ olsun. $f \neq 0$ için $\operatorname{div}(f h) + E = \operatorname{div} f + D$'dir. Demek ki $f \mapsto f h$, $L(D)$'yi $L(E)$'nin içine gönderir ve $h$'ye bölme ters dönüşümdür.
2. $f \in L(D)$, $0$ değilse @thm:divl-principal-degree gereğince $0 \leq \deg(\operatorname{div} f + D) = \deg D$'dir.
3. $n = D(p)$ olsun ve $z$, $p$ merkezli bir harita olsun. Her $f \in L(D)$, $p$ yakınında, $0$ olabilen bir $c = c(f)$ sayısıyla $c z^{-n} + (z \text{'nin daha yüksek kuvvetleri})$'dir. $f \mapsto c(f)$ dönüşümü doğrusaldır ve çekirdeği $L(D - p)$'dir. Demek ki bölüm uzayının boyutu en çok $1$'dir.
4. $d = \deg D$ olsun ve herhangi bir $p$ noktası seçin. Madde 2 gereğince $L(D - (d + 1) p) = 0$'dır. Madde 3 gereğince $D - (d + 1) p$'den $D$'ye giden $d + 1$ adımın her biri boyuta en çok $1$ ekler. Demek ki $l(D) \leq d + 1$'dir ve özel olarak $L(D)$'nin boyutu sonludur.
:::

Demek ki $l(D)$ yalnızca $D$'nin sınıfına bağlıdır. Madde 4'teki sınıra küre üzerinde ulaşılır. @exr:divl-dimension-equality gereğince başka hiçbir yüzey üzerinde, derecesi pozitif olan hiçbir bölen için bu sınıra ulaşılmaz.

## Küre

::: proposition prop:divl-sphere-spaces (Küre üzerindeki uzaylar) {lean="none: the spaces L(D) on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
$n \geq 0$ için $\mathbb{P}^1$ üzerindeki $L(n \infty)$ uzayı, derecesi en çok $n$ olan polinomlardan oluşur. $\mathbb{P}^1$ üzerinde derecesi $d \geq 0$ olan her $D$ böleni için $l(D) = d + 1$'dir.
:::

::: proof
$L(n \infty)$'daki bir fonksiyon, $\mathbb{C}$'de kutbu olmayan rasyonel bir fonksiyondur, dolayısıyla bir polinomdur. $\infty$'daki mertebesi, derecesinin eksi işaretlisidir. Bu, birinci iddiayı ispatlar ve $l(n \infty) = n + 1$'dir. @prop:divl-sphere-classes gereğince $D \sim d \, \infty$'dur. Şimdi @thm:divl-dimension-bound teoreminin 1. maddesini kullanın.
:::

## Simit

::: proposition prop:divl-torus-spaces (Bir simit üzerindeki uzaylar) {lean="none: the proof needs the count of the zeros and the poles of an elliptic function, which Mathlib does not have"}
$X = \mathbb{C}/\Lambda$ olsun.

1. $L(0) = L([0]) = \mathbb{C}$'dir. $n \geq 2$ için $1, \wp, \wp', \dots, \wp^{(n - 2)}$ fonksiyonları $L(n [0])$'ın bir tabanını oluşturur. Demek ki $n \geq 1$ için $l(n [0]) = n$'dir.
2. Derecesi $n \geq 1$ olan her $D$ böleni için $l(D) = n$'dir. $\deg D = 0$ ise, $D$ esas olduğunda $l(D) = 1$, aksi hâlde $l(D) = 0$'dır.
:::

::: proof
1. $L([0])$'daki bir fonksiyonun en çok bir basit kutbu vardır, dolayısıyla @cor:ell-no-order-one gereğince sabittir. $n \geq 2$ olsun. $\wp^{(k)}$ fonksiyonunun $[0]$'da $k + 2$ mertebeli bir kutbu vardır ve başka kutbu yoktur. Demek ki $n$ fonksiyon $L(n [0])$ içindedir ve $[0]$'daki mertebeleri farklı olduğundan doğrusal bağımsızdır. $f \in L(n [0])$'ın $[0]$'da $m \geq 2$ mertebeli bir kutbu olsun. $\wp^{(m - 2)}$'nin bir katını çıkarmak kutbun mertebesini düşürür. Sonlu sayıda adımdan sonra kutbun mertebesi en çok $1$'dir ve kalan sabittir. Demek ki fonksiyonlar $L(n [0])$'ı gerer.
2. $n \geq 1$ olsun ve $n b = S(D)$ olan bir $b \in \mathbb{C}/\Lambda$ seçin. O zaman $D - n [b]$'nin derecesi $0$ ve toplamı $0$'dır, dolayısıyla @prop:divl-torus-classes gereğince $D \sim n [b]$'dir. $f(z) \mapsto f(z + b)$ dönüşümü bir $L(n [b]) \to L(n [0])$ izomorfizmasıdır, dolayısıyla $l(D) = n$'dir. $\deg D = 0$ olsun ve $f \in L(D)$ sıfırdan farklı olsun. O zaman $\operatorname{div} f + D$ efektiftir ve derecesi $0$'dır, dolayısıyla $0$'dır ve $D = \operatorname{div}(1/f)$ esastır. Bu durumda $l(D) = l(0) = 1$'dir.
:::

Simit üzerinde pozitif derece için $l(D) = \deg D$'dir; bu, küredekinden bir eksiktir.

## Hipereliptik yüzeyler

$h$, $g \geq 1$ olmak üzere, derecesi $2g + 1$ olan ve kökleri birbirinden farklı olan bir polinom ve $X$, cinsi $g$ olan kompakt $y^2 = h(x)$ yüzeyi olsun. Bunun $x = \infty$'un üzerinde tek bir $\infty$ noktası vardır. @eq:sdf-hyperelliptic-charts haritalarında $v$ fonksiyonu orada bir haritadır, $u = 1/x$'in mertebesi $2$ ve $y = v/u^{g + 1}$'in mertebesi $1 - 2(g + 1)$'dir. Demek ki
$$ \operatorname{ord}_\infty x = -2 , \qquad \operatorname{ord}_\infty y = -(2g + 1) . $$ {#eq:divl-hyperelliptic-orders}

::: proposition prop:divl-hyperelliptic-basis (Kutupları yalnızca sonsuzda olan fonksiyonlar) {lean="none: the proof needs the orders of x and y at the points of y² = h(x), read in charts that Mathlib does not have"}
$X$, $\deg h = 2g + 1$ olan $y^2 = h(x)$ yüzeyi olsun. $X$ üzerinde $\infty$'un dışında kutbu olmayan meromorf fonksiyonlar, $a$ ve $b$ polinom olmak üzere $a(x) + b(x) \, y$ fonksiyonlarıdır. $n \geq 0$ için
$$ x^i y^j , \qquad i \geq 0 , \quad j \in \{ 0, 1 \} , \quad 2i + (2g + 1) j \leq n , $$ {#eq:divl-hyperelliptic-basis}
fonksiyonları $L(n \infty)$'un bir tabanını oluşturur.
:::

::: proof
$\sigma(x, y) = (x, -y)$ olsun; bu, $X$'in $\sigma(\infty) = \infty$ olan biholomorf bir dönüşümüne genişler. $f$, $\infty$'un dışında kutbu olmayan meromorf bir fonksiyon olsun. O zaman $A = \frac{1}{2} (f + f \circ \sigma)$ ve $B = \frac{1}{2} (f - f \circ \sigma)$'nın $\infty$'un dışında kutbu yoktur, $f = A + B$, $A \circ \sigma = A$ ve $B \circ \sigma = - B$'dir.

*$A$ parçası $x$'in bir polinomudur.* $t \in \mathbb{C}$ için $x = t$ olan noktaların yerlerini $\sigma$ değiştirir, dolayısıyla $A$'nın onlar üzerinde ortak tek bir $a(t)$ değeri vardır. $h(t) \neq 0$ olduğu yerde $x$ bir haritadır, dolayısıyla $a$, $t$ yakınında holomorftur. $h$'nin bir $t_0$ kökü yakınında $a$ fonksiyonu sınırlıdır, çünkü $A$, $t_0$'ın üzerindeki noktada süreklidir ve $x$ dallanmış bir örtüdür; dolayısıyla $t \to t_0$ iken $t$'nin üzerindeki noktalar o noktaya gider. Kaldırılabilir tekil noktalar hakkındaki Riemann teoremi gereğince $a$, $\mathbb{C}$ üzerinde holomorftur. $A$'nın $\infty$'da en çok bir kutbu olduğundan, bir $C$ ve $m$ ile büyük $|t|$ için $|a(t)| \leq C |t|^m$'dir. Demek ki Cauchy eşitsizlikleri gereğince $a$ bir polinomdur.

*$B$ parçası $b(x) \, y$'dir.* $y = 0$ olan bir noktada $B = B \circ \sigma = - B$'dir, dolayısıyla $B$ orada sıfır olur; $y$'nin ise basit bir sıfırı vardır. Demek ki $B/y$'nin $\infty$'un dışında kutbu yoktur. $\sigma$ altında değişmezdir, dolayısıyla ispatın birinci parçası gereğince bir $b(x)$ polinomudur.

*Taban.* @eq:divl-hyperelliptic-orders gereğince $x^i$'nin $\infty$'daki mertebesi çift sayı olan $-2i$, $x^i y$'nin mertebesi tek sayı olan $-2i - 2g - 1$'dir. Demek ki $j \leq 1$ olan $x^i y^j$ fonksiyonlarının $\infty$'daki mertebeleri farklıdır. O hâlde bir doğrusal bileşimin mertebesi, terimlerinin mertebelerinin en küçüğüdür ve bileşim ancak ve ancak terimlerinin her biri $L(n \infty)$ içinde ise $L(n \infty)$ içindedir. Aynı olgu fonksiyonların doğrusal bağımsız olduğunu gösterir.
:::

@fig:divl-pole-orders bu fonksiyonları $g = 2$ için, yani $y^2 = x^5 - 1$ için sayar. $\infty$'da mümkün olan kutup mertebeleri $2i + 5j$, yani $0, 2, 4, 5, 6, 7, \dots$'dir ve $1$ ile $3$ mertebeleri ortaya çıkmaz. Demek ki $n = 0, 1, \dots, 6$ için $l(n \infty)$ sırayla şu değerleri alır:
$$ l(n \infty) = 1, 1, 2, 2, 3, 4, 5 \qquad \text{sırayla: } n = 0, 1, \dots, 6 . $$ {#eq:divl-genus-two-dimensions}

::: figure fig:divl-pole-orders {fig=g6-divl-pole-orders width=0.85}
$y^2 = x^5 - 1$ üzerindeki $x^i y^j$ fonksiyonları, $(i, j)$ noktaları olarak; her birinin yanında $\infty$'daki kutbun $2i + 5j$ mertebesi vardır. Eğik doğru $2i + 5j = 7$'dir. Onun üzerindeki ve solundaki altı nokta, $L(7 \infty)$'un $1, x, x^2, x^3, y, xy$ tabanıdır.
:::

$n = 3$ için @thm:divl-dimension-bound teoreminin sınırı $4$'tür, ama $l(3 \infty) = 2$'dir. $n \geq 2g - 1$ için @eq:divl-hyperelliptic-basis tabanının $n + 1 - g$ elemanı vardır, dolayısıyla sınır tam olarak $g$ kadar fazla büyüktür. @exr:divl-compute bunu $g = 2$ için kontrol eder ve Bölüm 6 bunu her kompakt yüzey üzerinde açıklar.

::: algorithm alg:divl-basis ($y^2 = h(x)$ üzerinde $L(n \infty)$'un bir tabanı)
Girdi: $\deg h = 2g + 1$ olan $y^2 = h(x)$ yüzeyinin $g \geq 1$ cinsi ve bir $n$ tam sayısı.

Çıktı: $x^i y^j$ fonksiyonlarının $L(n \infty)$'un bir tabanını oluşturduğu $(i, j)$ ikilileri, $\infty$'daki $2i + (2g + 1) j$ kutup mertebesine göre artan sırada.

1. $m = 0, 1, \dots, n$ için: $m$ çift sayı ise $(m/2, 0)$'ı çıktı olarak verin.
2. $m$ tek sayı ve $m \geq 2g + 1$ ise $((m - 2g - 1)/2, 1)$'i çıktı olarak verin.
:::

::: lean alg:divl-basis
:::

Adım 2'de, tek sayı olan $m < 2g + 1$ için hiçbir ikili verilmez. Bunlar, kutup mertebeleri listesindeki boşluklar olan $g$ tane $1, 3, \dots, 2g - 1$ sayısıdır. Go paketi `divisors`'ın `Basis` fonksiyonu bunu yapar.

```go file=examples/G6/divisors/divisors.go region=basis
// Monomial is the function x^I y^J on a surface y^2 = h(x).
type Monomial struct{ I, J int }

// Pole returns the order of the pole of m at oo when deg h = 2g + 1.
func (m Monomial) Pole(g int) int { return 2*m.I + (2*g+1)*m.J }

// Basis returns the functions x^i y^j that form a basis of L(n oo) on
// y^2 = h(x) with deg h = 2g + 1, by increasing order of the pole.
func Basis(g, n int) []Monomial {
    var b []Monomial
    for m := 0; m <= n; m++ {
        if m%2 == 0 {
            b = append(b, Monomial{m / 2, 0})
        } else if m >= 2*g+1 {
            b = append(b, Monomial{(m - 2*g - 1) / 2, 1})
        }
    }
    return b
}
```

## Norm yoluyla sıfırlar

Bir $f = a(x) + b(x) \, y \neq 0$ fonksiyonu için $N = f \cdot (f \circ \sigma) = a^2 - b^2 h$ normu $x$'in bir polinomudur. $f$'nin sıfırlarının yerini o belirler. $a$ ve $b$'nin ortak kökü olmadığını varsayalım ve $r$, $N$'nin katlılığı $k$ olan bir kökü olsun. $b(r) = 0$ olsaydı $a(r)^2 = N(r) = 0$ olurdu, ama bu dışlanmıştır. Demek ki $b(r) \neq 0$'dır ve $f$, $x = r$'nin üzerinde $P = (r, - a(r)/b(r))$ noktasında sıfır olur, başka hiçbir yerde sıfır olmaz. $h(r) \neq 0$ ise $f(\sigma(P)) \neq 0$'dır ve $x - r$'nin $P$'deki mertebesi $1$'dir, dolayısıyla $\operatorname{ord}_P f = \operatorname{ord}_P N(x) = k$'dir. $h(r) = 0$ ise $\sigma(P) = P$'dir ve $x - r$'nin $P$'deki mertebesi $2$'dir, dolayısıyla $2 \operatorname{ord}_P f = 2k$ ve yine $\operatorname{ord}_P f = k$'dir. İki durumda da $P$, $k$ mertebeli bir sıfırdır.

::: algorithm alg:divl-divisor (Bir fonksiyonun böleni) {lean="none: this library has only the orders of functions of x, not the case a + b y"}
Girdi: $p$ ve $q$ sıfırdan farklı polinomlar olmak üzere $\mathbb{P}^1$ üzerinde rasyonel bir $p/q$ fonksiyonu ya da $\deg h = 2g + 1$ ve $h$'nin kökleri birbirinden farklı olmak üzere $y^2 = h(x)$ üzerinde bir $a(x) + b(x) \, y \neq 0$ fonksiyonu. Bütün katsayılar rasyoneldir.

Çıktı: mertebeleriyle birlikte noktaların bir listesi olarak bölen.

1. $p/q$ için: $p$ ve $q$'yu en büyük ortak bölenlerine bölün. $p$'nin köklerini katlılıklarıyla, $q$'nun köklerini katlılıklarının eksi işaretlileriyle ve $\infty$'u $\deg q - \deg p$ mertebesiyle çıktı olarak verin.
2. $a + b y$ için: $G$, $a$ ve $b$'nin en büyük ortak böleni ve $a = G a_1$, $b = G b_1$ olsun.
3. $G$'nin katlılığı $m$ olan her $r$ kökü için: $h(r) \neq 0$ ise iki $(r, \pm \sqrt{h(r)})$ noktasındaki mertebelere $m$ ekleyin. $h(r) = 0$ ise $(r, 0)$'daki mertebeye $2m$ ekleyin.
4. $N_1 = a_1^2 - b_1^2 h$'nin katlılığı $k$ olan her $r$ kökü için: $(r, - a_1(r)/b_1(r))$'deki mertebeye $k$ ekleyin.
5. Adım 3 ve 4'ün noktalarını mertebeleriyle ve $\infty$'u $- \max(2 \deg a, \, 2 \deg b + 2g + 1)$ mertebesiyle çıktı olarak verin; burada sıfır polinomu maksimumun dışında bırakılır.
:::

Program en büyük ortak bölenleri ve katlılıkları kesin olarak, yalnızca kökleri sayısal olarak hesaplar. Örneğin $y^2 = x^5 - 1$ üzerinde $f = x - 1 + y$'nin normu şudur:
$$ (x - 1)^2 - x^5 + 1 = - (x - 1)(x^4 + x^3 + x^2 + 2) . $$
Demek ki $f$'nin $Q_0 = (1, 0)$'da ve $r^4 + r^3 + r^2 + 2 = 0$ olan dört $(r, 1 - r)$ noktasında basit sıfırları, $\infty$'da $5$ mertebeli bir kutbu vardır.

::: check chk:divl-spaces
1. $\mathbb{P}^1$ üzerinde $L(2 [0])$'ın ve $L(\infty - [1])$'in tabanlarını bulun.
2. Bir simit üzerinde $a \neq 0$ olsun. $L([a] + [-a] - 2 [0])$ uzayını geren bir fonksiyon bulun.
3. $y^2 = x^5 - 1$ üzerinde $l(2 \infty - P_+)$'yı ve $l(2 \infty - P_+ - P_-)$'yi bulun.
:::
