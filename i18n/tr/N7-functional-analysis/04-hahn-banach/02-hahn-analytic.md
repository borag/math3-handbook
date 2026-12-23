---
title: "Analitik biçim"
source: content/N7-functional-analysis/04-hahn-banach/02-hahn-analytic.md
source_hash: "7dd7a3dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir genişlemenin normunu $F(x) \le \lVert f \rVert \lVert x \rVert$ eşitsizliği denetler. Sağ taraf $x$'e göre doğrusal değildir, ama doğrusal bir fonksiyonun iki özelliğini korur: alt toplamsaldır ve pozitif çarpanlar için homojendir. Hahn ve Banach, ispatın yalnızca bu iki özelliğe gereksinim duyduğunu buldu. N3'ün notları Hahn ve Banach'ın teoremlerinin sözünü vermişti ve bu kısım onların ilkini ispatlar.

## Alt doğrusal fonksiyoneller

::: definition def:hahn-sublinear (Alt doğrusal fonksiyonel)
$X$ gerçek bir vektör uzayı olsun. Aşağıdaki iki koşulu sağlayan bir $p \colon X \to \mathbb{R}$ dönüşümüne $X$ üzerinde bir **alt doğrusal fonksiyonel** (sublinear functional) denir:
$$ p(x + y) \le p(x) + p(y) \quad \text{ve} \quad p(t x) = t \, p(x) $$
Bu koşullar bütün $x, y \in X$ ve bütün gerçek $t \ge 0$ için sağlanmalıdır.
:::

::: lean def:hahn-sublinear
:::

$X$ üzerinde bir yarı norm, $p(x + y) \le p(x) + p(y)$ ve $p(t x) = |t| \, p(x)$ olan bir $p \colon X \to [0, \infty)$ dönüşümüdür. Norma benzer, ama $x \ne 0$ için $p(x) = 0$ olmasına izin verilir. Her yarı norm alt doğrusaldır, dolayısıyla her norm alt doğrusaldır. Her doğrusal fonksiyonel alt doğrusaldır. $\mathbb{R}^n$ üzerinde $p(x) = \max(x_1, \dots, x_n)$ dönüşümü alt doğrusaldır ve negatif değerler de alır. $\ell^\infty$ üzerinde $p(x) = \limsup_k x_k$ dönüşümü alt doğrusaldır, çünkü bir toplamın üst limiti en çok üst limitlerin toplamıdır. İki alt doğrusal fonksiyonelin toplamı alt doğrusaldır, maksimumları da öyledir.

Her alt doğrusal $p$ için, $t = 0$ alarak, $p(0) = 0$ olur. $0 = p(x - x) \le p(x) + p(-x)$ eşitsizliğinden $-p(-x) \le p(x)$ elde ederiz. $F \le p$ olan doğrusal bir $F$ için ayrıca $F(x) = -F(-x) \ge -p(-x)$ olur. Demek ki şu geçerlidir:
$$ -p(-x) \le F(x) \le p(x) \quad \text{şu elemanların her biri için: } x . $$
Bir norm için bu, $|F(x)| \le \lVert x \rVert$ demektir. $\mathbb{R}^2$ üzerindeki alt doğrusal bir $p$'nin grafiği, tepesi başlangıç noktasında olan dışbükey bir konidir. $F \le p$ olan doğrusal bir $F$'nin grafiği, başlangıç noktasından geçen bir düzlemdir ve @fig:hahn-sublinear içindeki gibi bu düzlem koninin altında kalır.

::: figure fig:hahn-sublinear {fig=n7-hahn-sublinear width=0.6}
$p(x, y) = \lVert (x, y) \rVert_2$ alt doğrusal fonksiyonelinin grafiği bir koni, $F(x, y) = 0.5 x + 0.3 y$ doğrusal fonksiyonelinin grafiği ise bir düzlemdir. $F(x, y) \le \sqrt{0.34} \, \lVert (x, y) \rVert_2$ olduğundan düzlem koninin altında kalır ve iki grafik yalnızca başlangıç noktasında kesişir.
:::

## Genişletmenin bir adımı

İspat, $f$'yi her seferinde bir boyut genişletir. Sıradaki önerme, bir adımın verebileceği bütün değerleri bulur.

::: proposition prop:hahn-one-step (Bir adım)
$p$, gerçek bir $X$ vektör uzayı üzerinde alt doğrusal bir fonksiyonel, $M$ bir alt uzay ve $f$, $M$ üzerinde $f \le p$ olan doğrusal bir fonksiyonel olsun. $x_0 \in X$ ve $x_0 \notin M$ olsun ve şunları tanımlayın:
$$ a = \sup_{y \in M} \big( f(y) - p(y - x_0) \big) , \qquad b = \inf_{z \in M} \big( p(z + x_0) - f(z) \big) . $$
O zaman $a$ ve $b$, $a \le b$ olan gerçek sayılardır. Gerçek bir $c$ için, $M + \mathbb{R} x_0$ üzerindeki $F(m + t x_0) = f(m) + t c$ fonksiyoneli, ancak ve ancak $a \le c \le b$ ise $F \le p$ koşulunu sağlar.
:::

::: proof
$y, z \in M$ olsun. O zaman şu geçerlidir:
$$ f(y) + f(z) = f(y + z) \le p(y + z) = p\big( (y - x_0) + (z + x_0) \big) \le p(y - x_0) + p(z + x_0) . $$
Demek ki $f(y) - p(y - x_0) \le p(z + x_0) - f(z)$ olur. Sol taraf $z$'ye, sağ taraf $y$'ye bağlı değildir. $y$ üzerinden supremum, $z$ üzerinden infimum alın. Her taraf, öteki tarafın gerçek bir değeriyle sınırlıdır, dolayısıyla $a$ ve $b$ gerçektir ve $a \le b$ olur.

$x_0 \notin M$ olduğundan $M + \mathbb{R} x_0$ uzayının her vektörünün, $m \in M$ olmak üzere tek bir $m + t x_0$ yazılışı vardır. Demek ki $F$ iyi tanımlı ve doğrusaldır. $F \le p$ koşulu, bütün $m \in M$ ve bütün gerçek $t$ için $f(m) + t c \le p(m + t x_0)$ olduğunu söyler. $t = 0$ için bu, $M$ üzerinde $f \le p$ koşuludur ve sağlanır. $t > 0$ için $t$'ye bölün ve $z = m/t$ olsun. Koşul, her $z \in M$ için $f(z) + c \le p(z + x_0)$, yani $c \le b$ olur. $t < 0$ için $s = -t > 0$'a bölün ve $y = m/s$ olsun. Koşul, her $y \in M$ için $f(y) - c \le p(y - x_0)$, yani $c \ge a$ olur. Demek ki ancak ve ancak $a \le c \le b$ ise $F \le p$ olur.
:::

::: lean prop:hahn-one-step
:::

Açılış örneği için $X = \mathbb{R}^2$, $M$ birinci eksen, $f(t, 0) = t$, $x_0 = (0, 1)$ ve $p$ norm olsun. $z = y = (t, 0)$ ile iki sınır şunlardır:
$$ b = \inf_t \big( p(t, 1) - t \big) , \qquad a = \sup_t \big( t - p(t, -1) \big) . $$
$\lVert \cdot \rVert_1$ için $p(t, 1) - t = |t| + 1 - t \ge 1$ elde ederiz ve $t \ge 0$ için eşitlik sağlanır, dolayısıyla $b = 1$ ve aynı biçimde $a = -1$ olur. $\lVert \cdot \rVert_2$ için $\sqrt{t^2 + 1} - t > 0$ elde ederiz ve $t \to \infty$ iken limit $0$'dır, dolayısıyla $b = 0$ olur. Aynı biçimde $a = 0$ olur. @fig:hahn-one-step içindeki resim iki eğriyi gösteriyor.

::: figure fig:hahn-one-step {fig=n7-hahn-one-step width=0.95}
Üstteki eğri $p(t, 1) - t$, alttaki eğri $t - p(t, -1)$'dir; solda $\lVert \cdot \rVert_1$, sağda $\lVert \cdot \rVert_2$ içindir. İzin verilen $c$ değerleri, her $t$ için alttaki eğrinin üstünde ve üstteki eğrinin altında kalır. $\lVert \cdot \rVert_1$ için bunlar $[-1, 1]$ bandını oluşturur. $\lVert \cdot \rVert_2$ için iki eğri iki yandan $0$'a yakınsar ve geriye yalnızca $c = 0$ kalır.
:::

## Bir adımı hesaplamak

$\mathbb{R}^n$ içinde, sonlu sayıda $u_1, \dots, u_r$ vektörüyle $p(x) = \max_j \langle u_j, x \rangle$ biçiminde olan alt doğrusal bir fonksiyonele çokyüzlü denir. $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_\infty$ normları çokyüzlüdür. Örneğin $\mathbb{R}^2$ üzerinde $\lVert x \rVert_1$, $\pm x_1 \pm x_2$ ifadelerinin maksimumudur. Çokyüzlü bir $p$ ve bir $M = \mathbb{R} m$ doğrusu için @prop:hahn-one-step önermesindeki aralığın sonlu bir formülü vardır.

$f(t m) = t \varphi$ olsun. $a_j = \langle u_j, m \rangle - \varphi$ ve $b_j = \langle u_j, x_0 \rangle$ olsun. O zaman şunlar geçerlidir:
$$ p(t m + x_0) - t \varphi = \max_j (a_j t + b_j) , \qquad t \varphi - p(t m - x_0) = - \max_j (a_j t - b_j) . $$
Demek ki aralığın iki ucu da bir $g(t) = \max_j (a_j t + \beta_j)$ fonksiyonunun minimumudur; $b$ için $\beta_j = b_j$, $-a$ için $\beta_j = -b_j$ alınır. $M$ üzerindeki $f \le p$ koşulu, her gerçek $t$ için $t \varphi \le \max_j \langle u_j, m \rangle t$ olduğunu söyler. Demek ki $a_j \ge 0$ olan bir $j$ ve $a_k \le 0$ olan bir $k$ vardır.

$g$ fonksiyonu dışbükey ve parçalı doğrusaldır; en büyük eğimi $\ge 0$, en küçük eğimi $\le 0$'dır. Demek ki alttan sınırlıdır ve minimumuna bir $t_*$ noktasında ulaşır. $t_*$ noktasında $g(t_*)$ değerine ulaşan parçalar arasında eğimi $\ge 0$ olan biri ve eğimi $\le 0$ olan biri vardır, çünkü öyle olmasaydı $t$'yi biraz oynatmak $g$'yi küçültürdü. Bunlardan birinin eğimi $0$ ise $g(t_*) = \beta_j$ olur. Değilse yükselen bir $j$ parçası ile alçalan bir $k$ parçası $t_*$ noktasında kesişir ve $g(t_*)$ onların ortak değeridir:
$$ v_{jk} = \frac{a_j \beta_k - a_k \beta_j}{a_j - a_k} . $$
Tersine, $a_j = 0$ olan her $j$ için $g \ge \beta_j$ ve $a_j > 0 > a_k$ olan her çift için $g \ge v_{jk}$ olur, çünkü iki parçanın maksimumu en küçük değerini kesiştikleri noktada alır. Demek ki $\min g$ bu sayıların en büyüğüdür.

::: algorithm alg:hahn-one-step (Çokyüzlü bir alt doğrusal fonksiyonel için bir adım)
1. girdi: $\mathbb{R}^n$ içinde $u_1, \dots, u_r$ vektörleri, bir $m \ne 0$ vektörü, $\min_j \langle u_j, m \rangle \le \varphi \le \max_j \langle u_j, m \rangle$ olan bir $\varphi$ sayısı ve $x_0 \notin \mathbb{R} m$
2. her $j$ için $a_j = \langle u_j, m \rangle - \varphi$ ve $b_j = \langle u_j, x_0 \rangle$ olsun
3. $\beta_j$ sayıları için $\mu(\beta)$, $a_j = 0$ olan $\beta_j$'lerin ve $a_j > 0 > a_k$ olan $v_{jk}$'lerin en büyüğü olsun
4. $[-\mu(-b), \mu(b)]$ aralığını döndürün
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=infmax
best := math.Inf(-1)
for j := range a {
    if a[j] == 0 {
        best = math.Max(best, b[j])
    }
    for k := range a {
        if a[j] > 0 && a[k] < 0 {
            // the value where the rising piece j meets the falling piece k
            best = math.Max(best, (a[j]*b[k]-a[k]*b[j])/(a[j]-a[k]))
        }
    }
}
return best
```

```go file=examples/N7/hahnbanach/hahnbanach.go region=onestep
a := make([]float64, len(u))
b := make([]float64, len(u))
nb := make([]float64, len(u))
for j, uj := range u {
    var um, ux float64
    for i := range uj {
        um += uj[i] * m[i]
        ux += uj[i] * x0[i]
    }
    a[j], b[j], nb[j] = um-phi, ux, -ux
}
hi = infMax(a, b)   // inf over t of p(t m + x0) - t phi
lo = -infMax(a, nb) // sup over t of t phi - p(t m - x0)
return lo, hi
```

$\lVert \cdot \rVert_1$ ile açılış örneği için dört $(\pm 1, \pm 1)$ vektörü, $m = (1, 0)$, $\varphi = 1$ ve $x_0 = (0, 1)$, $[-1, 1]$ aralığını verir. $\lVert \cdot \rVert_\infty$ ile dört vektör, yani $(\pm 1, 0)$ ve $(0, \pm 1)$, $[0, 0]$ verir. İkisi de @ex:hahn-plane örneğiyle uyuşur. Program her parça çiftini bir kez kullanır, dolayısıyla yaklaşık $r^2$ adım atar.

## Teorem

Aralığı hiçbir zaman boş olmadığından, bir adımlık genişleme hiçbir zaman başarısız olmaz. $X$'in tamamına ulaşmak için genel olarak sonsuz çoklukta adım gerekir ve bunları Zorn lemması (@thm:fld-zorn) birleştirir.

::: theorem thm:hahn-dominated (Hahn-Banach teoremi)
$p$, gerçek bir $X$ vektör uzayı üzerinde alt doğrusal bir fonksiyonel, $M$, $X$'in bir alt uzayı ve $f$, $M$ üzerinde $f \le p$ olan doğrusal bir fonksiyonel olsun. O zaman $X$ üzerinde, $M$ üzerinde $F = f$ ve $X$ üzerinde $F \le p$ olan doğrusal bir $F$ fonksiyoneli vardır.
:::

::: proof
$\mathcal{P}$, şu $(N, g)$ çiftlerinin kümesi olsun: $N$, $M \subseteq N$ olan bir alt uzaydır ve $g$, $N$ üzerinde, $M$ üzerinde $g = f$ ve $N$ üzerinde $g \le p$ olan doğrusal bir fonksiyoneldir. $N \subseteq N'$ ve $N$ üzerinde $g' = g$ ise $(N, g) \preceq (N', g')$ yazın. Bu, $\mathcal{P}$ üzerinde bir kısmi sıralamadır ve $(M, f) \in \mathcal{P}$ olur.

$\mathcal{C}$, $\mathcal{P}$ içinde bir zincir olsun. $\mathcal{C}$ boş ise $(M, f)$ bir üst sınırdır. Değilse $N_1$, $\mathcal{C}$ içindeki çiftlerin $N$ alt uzaylarının birleşimi olsun. Zincir tam sıralı olduğundan $N_1$'in herhangi iki vektörü zincirin bir $N$ alt uzayında birlikte bulunur. Demek ki $N_1$ bir alt uzaydır. $x \in N_1$ için, zincirin $x \in N$ olan herhangi bir $(N, g)$ çiftiyle $g_1(x) = g(x)$ olsun. Böyle iki çift karşılaştırılabilirdir, dolayısıyla aynı değeri verirler. Aynı biçimde $g_1$ doğrusaldır, $M$ üzerinde $g_1 = f$ ve $g_1 \le p$ olur. Demek ki $(N_1, g_1) \in \mathcal{P}$, $\mathcal{C}$'nin bir üst sınırıdır.

Zorn lemması gereğince $\mathcal{P}$'nin bir $(N, g)$ maksimal elemanı vardır. $N \ne X$ olduğunu varsayın ve $x_0 \in X$, $x_0 \notin N$ olsun. @prop:hahn-one-step, $g$'yi $p$'nin altında kalarak $N + \mathbb{R} x_0$'a genişletir. Bu, $\mathcal{P}$'nin daha büyük bir elemanını verir ve maksimallikle çelişir. Demek ki $N = X$ olur ve istediğimiz fonksiyonel $F = g$'dir.
:::

::: lean thm:hahn-dominated
:::

@thm:hahn-dominated teoremine, analitik biçimiyle **Hahn-Banach teoremi** (Hahn-Banach theorem) denir. İspat $F$ için bir formül vermez ve genel olarak $F$ tek değildir.

## Ayrılabilir uzaylar

$X$ ayrılabilir bir normlu uzay iken sayılabilir çoklukta adım yeter ve Zorn lemması gerekmez.

::: proposition prop:hahn-separable-case (Ayrılabilir uzaylar)
$X$ ayrılabilir bir normlu uzay, $M$ bir alt uzay ve $f \in M^*$ olsun. O zaman $M$ üzerinde $F = f$ ve $\lVert F \rVert = \lVert f \rVert$ olan bir $F \in X^*$ vardır. İspat, seçim aksiyomunun hiçbir biçimini kullanmaz.
:::

::: proof
$p(x) = \lVert f \rVert \lVert x \rVert$ olsun. O zaman $p$ alt doğrusaldır ve $M$ üzerinde $f \le p$ olur. $(x_n)_{n \ge 1}$, $X$ içinde yoğun bir dizi olsun. $M_0 = M$, $f_0 = f$ ve $M_n = M_{n-1} + \mathbb{R} x_n$ olsun. $x_n \in M_{n-1}$ ise $f_n = f_{n-1}$ olsun. Değilse $f_n$, @prop:hahn-one-step önermesinin $c = b$, yani aralığın üst ucu ile verdiği genişleme olsun. O zaman $M_n$ üzerinde $f_n \le p$ ve $M_{n-1}$ üzerinde $f_n = f_{n-1}$ olur.

$M_n$ alt uzaylarının $D$ birleşimi bir alt uzaydır ve $f_n$'ler $D$ üzerinde, $F_0 \le p$ olan tek bir doğrusal $F_0$ fonksiyoneli tanımlar. Demek ki $D$ üzerinde $|F_0(x)| \le \lVert f \rVert \lVert x \rVert$ olur. $D$ alt uzayı her $x_n$'yi içerir, dolayısıyla $X$ içinde yoğundur. Kısım 4.1 gereğince $F_0$'ın, $\lVert F \rVert = \lVert F_0 \rVert \le \lVert f \rVert$ olan bir $F \in X^*$ genişlemesi vardır. Ayrıca $F$, $f$'yi genişlettiği için $\lVert F \rVert \ge \lVert f \rVert$ olur. Her adım bir seçim değil, bir kural kullanır, dolayısıyla seçim aksiyomunun hiçbir biçimi işe karışmaz.
:::

::: lean prop:hahn-separable-case
:::

## Karmaşık uzaylar

Karmaşık bir vektör uzayında, karmaşık bir doğrusal fonksiyonel gerçek kısmıyla belirlenir. Bohnenblust ve Sobczyk bu düşünceyle teoremi karmaşık uzaylara taşıdı [@bohnenblustsobczyk1938]. Burada, her karmaşık $\lambda$ için $p(\lambda x) = |\lambda| p(x)$ olsun diye $p$ bir yarı norm olmalıdır.

::: theorem thm:hahn-complex (Karmaşık Hahn-Banach teoremi)
$X$ karmaşık bir vektör uzayı, $p$, $X$ üzerinde bir yarı norm, $M$ bir alt uzay ve $f$, $M$ üzerinde $|f| \le p$ olan karmaşık bir doğrusal fonksiyonel olsun. O zaman $X$ üzerinde, $M$ üzerinde $F = f$ ve $X$ üzerinde $|F| \le p$ olan karmaşık bir doğrusal $F$ fonksiyoneli vardır.
:::

::: proof
$X$ ve $M$'yi gerçek vektör uzayları olarak düşünün. $u = \operatorname{Re} f$ gerçek kısmı $M$ üzerinde gerçek doğrusaldır ve $u \le |f| \le p$ olur. @thm:hahn-dominated gereğince $X$ üzerinde, $M$ üzerinde $U = u$ ve $U \le p$ olan gerçek doğrusal bir $U$ vardır. $F$ şöyle tanımlansın:
$$ F(x) = U(x) - i \, U(i x) . $$

$U$ öyle olduğundan $F$ dönüşümü toplamsal ve gerçek homojendir. Ayrıca $F(i x) = U(i x) - i U(-x) = i \big( U(x) - i U(i x) \big) = i F(x)$ olur. Demek ki $F$ karmaşık doğrusaldır. $x \in M$ için $f(x)$'in sanal kısmı $\operatorname{Im} f(x) = - \operatorname{Re} \big( i f(x) \big) = - u(i x)$'tir. Demek ki $f(x) = u(x) - i u(i x) = F(x)$ olur.

$x \in X$ olsun ve gerçek bir $\theta$ ile $F(x) = |F(x)| e^{i \theta}$ yazın. O zaman $F(e^{-i \theta} x) = |F(x)|$ gerçektir, dolayısıyla $U(e^{-i \theta} x)$ gerçek kısmına eşittir. Buradan şu çıkar:
$$ |F(x)| = U(e^{-i \theta} x) \le p(e^{-i \theta} x) = p(x) . $$
:::

::: lean thm:hahn-complex
:::

Sonraki kısımların bütün sonuçlarının, aynı ispatlarla ve @thm:hahn-dominated yerine bu teoremle, karmaşık biçimleri vardır. Biz gerçek skalerlerde kalıyoruz.

::: check chk:hahn-analytic
1. $\mathbb{R}^2$ üzerindeki şu dönüşümlerden hangileri alt doğrusaldır: $|x| + 2|y|$, $\max(x, 0)$, $x^2 + y^2$, $|x - y| - x$?
2. $\mathbb{R}^2$ üzerinde $p(x, y) = \max(x, y)$, $M$ birinci eksen ve $f(t, 0) = \varphi t$ olsun. Hangi $\varphi$ için $M$ üzerinde $f \le p$ olur? $\varphi = \frac12$ ve $x_0 = (0, 1)$ için @prop:hahn-one-step önermesindeki aralığı bulun.
3. @thm:hahn-dominated teoreminin ispatında $\mathcal{C}$'nin bir zincir olduğunu nerede kullanırız?
:::
