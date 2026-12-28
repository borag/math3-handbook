---
title: Kapalı bir dışbükey kümeye izdüşüm
source: content/C4-optimization/01-convex-sets/04-cvxs-projection.md
source_hash: "6b917a4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir talebi karşılamayan bir diyet, talebi karşılayan en yakın diyetle düzeltilebilir. A1'de bir alt uzayın en yakın noktası ortogonal izdüşümdü (@thm:best-approximation). Bu kısım, boş olmayan her kapalı dışbükey kümede bir en yakın noktanın var olduğunu, bu noktanın tek olduğunu ve bir açıyla nitelendiğini gösterir. Norm, Öklid normudur.

::: theorem thm:cvxs-projection (Kapalı bir dışbükey kümeye izdüşüm)
$C \subseteq \mathbb{R}^n$ boş olmayan, kapalı ve dışbükey bir küme olsun ve $y \in \mathbb{R}^n$ olsun.

1. $C$ içinde öyle tek bir $x$ noktası vardır ki her $z \in C$ için $\lVert y - x \rVert \le \lVert y - z \rVert$ olur.
2. Bir $x \in C$ noktası ancak ve ancak şu koşulu sağlıyorsa bu en yakın noktadır:
$$ \langle y - x , z - x \rangle \le 0 \qquad \text{şu noktaların her biri için: } z \in C . $$ {#eq:cvxs-obtuse}
:::

::: proof
Varlık. $z_0 \in C$ seçin ve $R = \lVert y - z_0 \rVert$ alın. $C_R = C \cap \{ z : \lVert y - z \rVert \le R \}$ kümesi kapalı ve sınırlıdır, bu yüzden @thm:heine-borel gereğince kompakttır ve $z_0$'ı içerir. $z \mapsto \lVert y - z \rVert$ sürekli fonksiyonu, @thm:extreme-value-rn gereğince $C_R$ üzerinde bir $x$ noktasında en küçük değerini alır. $C$ içinde $C_R$'nin dışında kalan noktalar $R \ge \lVert y - x \rVert$ değerinden daha uzaktadır, dolayısıyla $x$, bütün $C$ içinde en yakın noktadır.

Teklik. $x_1, x_2 \in C$ noktalarının ikisi de en küçük uzaklık olan $d$ değerine sahip olsun. Orta noktaları $m$, $C$ içindedir. $\lVert a + b \rVert^2 + \lVert a - b \rVert^2 = 2 \lVert a \rVert^2 + 2 \lVert b \rVert^2$ paralelkenar yasasını $a = y - x_1$ ve $b = y - x_2$ için uygularsak şunu buluruz:
$$ \lVert y - m \rVert^2 = \tfrac12 \lVert y - x_1 \rVert^2 + \tfrac12 \lVert y - x_2 \rVert^2 - \tfrac14 \lVert x_1 - x_2 \rVert^2 = d^2 - \tfrac14 \lVert x_1 - x_2 \rVert^2 . $$
$\lVert y - m \rVert \ge d$ olduğu için bu eşitlik $x_1 = x_2$ olmasını gerektirir.

Ölçüt. $x$ en yakın nokta, $z \in C$ ve $0 < t \le 1$ olsun. $x + t (z - x)$ noktası $C$ içindedir, bu yüzden şu geçerlidir:
$$ \lVert y - x \rVert^2 \le \lVert y - x - t (z - x) \rVert^2 = \lVert y - x \rVert^2 - 2t \langle y - x, z - x \rangle + t^2 \lVert z - x \rVert^2 . $$
$\lVert y - x \rVert^2$ terimini çıkarın, $2t$'ye bölün ve $t \to 0$ alın: bu, @eq:cvxs-obtuse koşulunu verir. Tersine, $x \in C$ noktası @eq:cvxs-obtuse koşulunu sağlıyorsa her $z \in C$ için şu geçerlidir:
$$ \lVert y - z \rVert^2 = \lVert y - x \rVert^2 - 2 \langle y - x, z - x \rangle + \lVert z - x \rVert^2 \ge \lVert y - x \rVert^2 . $$
:::

::: lean thm:cvxs-projection
:::

N6, Bölüm 8'deki $L^2$ gibi, iç çarpımlı bir [[complete-metric-space|tam]] uzayda kapalı ve sınırlı kümelerin kompakt olması gerekmez. Orada en yakın nokta, minimize eden bir dizinin limitidir. Paralelkenar yasası bu dizinin bir Cauchy dizisi olduğunu gösterir.

::: definition def:cvxs-projection (Kapalı bir dışbükey kümeye izdüşüm)
$C \subseteq \mathbb{R}^n$ boş olmayan, kapalı ve dışbükey bir küme olsun. $y$ noktasını $C$ içindeki en yakın noktasına gönderen $P_C \colon \mathbb{R}^n \to C$ dönüşümüne, burada $C$'ye olmak üzere, **dışbükey kümeye izdüşüm** (projection onto a convex set) denir. Buna metrik izdüşüm de denir.
:::

::: lean def:cvxs-projection
:::

@eq:cvxs-obtuse koşulu şunu söyler: $P_C(y)$ noktasında, $y$ yönü ile $C$'nin herhangi bir noktasının yönü arasındaki açı en az bir dik açıdır. @fig:cvxs-projection içindeki resim bu geniş açıyı gösterir. $y \in C$ ise $P_C(y) = y$ olur.

::: figure fig:cvxs-projection {fig=c4-cvxs-projection width=0.7}
$y = (3.6, 3.7)$ noktasının, köşeleri $(0, 0)$, $(3, 0)$, $(4, 2)$, $(2, 3)$ ve $(0, 2)$ olan dışbükey $C$ çokgenine izdüşümü $P_C(y) = (3, 2.5)$ noktasıdır. Bu nokta, $x + 2y = 8$ doğrusu üzerindeki kenarın orta noktasıdır. $y - P_C(y) = (0.6, 1.2)$ vektörü bu kenara diktir. Her $z \in C$ için, $P_C(y)$ noktasında $y$ ile $z$ arasındaki açı en az bir dik açıdır. $z = (0, 0)$ için $\langle y - P_C(y), z - P_C(y) \rangle$ iç çarpımı $-4.8$'dir.
:::

::: proposition prop:cvxs-nonexpansive (İzdüşüm genişletmez)
$C$ boş olmayan, kapalı ve dışbükey olsun. Her $y, y' \in \mathbb{R}^n$ için
$$ \lVert P_C(y) - P_C(y') \rVert \le \lVert y - y' \rVert . $$
:::

::: proof
$x = P_C(y)$ ve $x' = P_C(y')$ olsun. @eq:cvxs-obtuse koşulunu $z = x'$ ve $z = x$ için uygularsak şunu buluruz:
$$ \langle y - x, x' - x \rangle \le 0 , \qquad \langle y' - x', x - x' \rangle \le 0 . $$
İkisini toplayın: $\langle (y - y') - (x - x'), x' - x \rangle \le 0$, yani $\lVert x - x' \rVert^2 \le \langle y - y', x - x' \rangle$. Cauchy-Schwarz eşitsizliği gereğince sağ taraf en çok $\lVert y - y' \rVert \, \lVert x - x' \rVert$ kadardır. $\lVert x - x' \rVert$ sıfır değilse ona bölün.
:::

::: lean prop:cvxs-nonexpansive
:::

Demek ki $P_C$, sabiti 1 olan bir [[lipschitz-map|Lipschitz dönüşümüdür]] ve özel olarak süreklidir. Bölüm 6'daki gradyan yöntemleri her adımdan sonra izdüşüm alır ve bu özellik hatalarının büyümesini engeller.

## Kapalı biçimli izdüşümler

@sec:cvxs-sets kısmındaki katalogda yer alan kümeler için izdüşümün bir formülü vardır. Her durumda formülü @eq:cvxs-obtuse koşulu ispatlar.

1. $l \le u$ olmak üzere bir kutu $\{ x : l \le x \le u \}$. İzdüşüm her koordinatı kırpar: $P(y)_i = \min(\max(y_i, l_i), u_i)$. Kutu içindeki bir $z$ için @eq:cvxs-obtuse koşulundaki her $(y_i - x_i)(z_i - x_i)$ terimi $\le 0$'dır. Örnek: $(2, -1, 0.5)$ noktası $[0, 1]^3$ küpünde $(1, 0, 0.5)$ noktasına izdüşer.
2. Bir yuvar $\{ x : \lVert x - c \rVert \le r \}$. $y$ dışarıdaysa $d = y - c$ için $P(y) = c + r d / \lVert d \rVert$ olur. Bu nokta, $c$'den $y$'ye giden doğru parçasının küreyle kesiştiği noktadır. Burada $y - x = (\lVert d \rVert - r) d / \lVert d \rVert$ ve yuvar içindeki her $z$ için şu geçerlidir:
$$ \Big\langle \frac{d}{\lVert d \rVert}, z - x \Big\rangle = \Big\langle \frac{d}{\lVert d \rVert}, z - c \Big\rangle - r \le \lVert z - c \rVert - r \le 0 . $$
3. $a \ne 0$ olmak üzere bir yarı uzay $\{ x : \langle a, x \rangle \le \beta \}$. $\langle a, y \rangle > \beta$ ise $P(y) = y - \frac{\langle a, y \rangle - \beta}{\lVert a \rVert^2} \, a$ olur. Bu nokta, $y$'den hiperdüzleme inen dikmenin ayağıdır. Uzaklık, @prop:rn-distance-hyperplane içindeki gibi $(\langle a, y \rangle - \beta)/\lVert a \rVert$ değeridir. Burada $y - x$, $a$'nın pozitif bir katıdır ve $\langle a, z - x \rangle = \langle a, z \rangle - \beta \le 0$ olur.
4. Bir afin küme $\{ x : Ax = b \}$; burada $m \times n$ boyutlu $A$ matrisinin satırları doğrusal bağımsızdır. O zaman $P(y) = y - A^{\mathsf T} (A A^{\mathsf T})^{-1} (Ay - b)$ olur. Burada $y - x = A^{\mathsf T} w$ ve $A(z - x) = 0$ olduğundan $\langle y - x, z - x \rangle = 0$ bulunur.
5. Bir alt uzay $V$. $z$ ve $2x - z$ noktalarının ikisi de $V$ içinde olduğundan @eq:cvxs-obtuse koşulu, her $z \in V$ için $\langle y - x, z - x \rangle = 0$ olur, yani $y - x \perp V$. Bu, A1'in [[orthogonal-projection|ortogonal izdüşümüdür]] (@def:orthogonal-projection).

İlk iki durum birkaç satır koddur. `convex` paketinin `ProjectBox` ve `ProjectBall` fonksiyonları bunları yapar. `TestNonexpansive` testi, yuvar, bir kutu ve aşağıdaki simpleks için @prop:cvxs-nonexpansive önermesini 500 rastgele nokta çiftinde kontrol eder.

::: algorithm alg:cvxs-project-box-ball (Bir kutuya ve bir yuvara izdüşüm) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
1. kutu: $i = 1, \dots, n$ için: $x_i \leftarrow \min(\max(y_i, l_i), u_i)$
2. yuvar: $d \leftarrow y - c$
3. $\lVert d \rVert \le r$ ise: $y$ döndürün, değilse $c + r d / \lVert d \rVert$ döndürün
:::

```go file=examples/C4/convex/convex.go region=project-box-ball
x := make([]float64, len(y))
for i, v := range y {
    x[i] = math.Min(math.Max(v, lo[i]), hi[i]) // clip each coordinate to [lo_i, hi_i]
}
```

## Simplekse izdüşüm

@eq:cvxs-simplex içindeki standart $\Delta_n$ simpleksi için bu türden bir formül yoktur, ama izdüşümü hemen hemen aynı ölçüde ucuzdur. Bütün koordinatları tek bir $\tau$ sayısı kadar aşağı kaydırır ve negatif olanları keser.

::: proposition prop:cvxs-simplex-projection (Simplekse izdüşüm) {lean="none: the formula for the projection on the simplex needs a long sorting argument that Mathlib does not have"}
$y \in \mathbb{R}^n$ olsun. $\sum_{i=1}^n \max(y_i - \tau, 0) = 1$ eşitliğini sağlayan tek bir $\tau$ sayısı vardır ve
$$ P_{\Delta_n}(y)_i = \max(y_i - \tau, 0) \qquad (i = 1, \dots, n) . $$ {#eq:cvxs-simplex-projection}
$u_1 \ge u_2 \ge \dots \ge u_n$, $y$'nin koordinatlarının azalan sıradaki dizilişi ve $S_k = u_1 + \dots + u_k$ olsun. $u_k > (S_k - 1)/k$ koşulunu sağlayan $k$ sayıları, bir $k^* \ge 1$ için $1, 2, \dots, k^*$'dır ve $\tau = (S_{k^*} - 1)/k^*$ olur.
:::

::: proof
$g(\tau) = \sum_i \max(y_i - \tau, 0)$ fonksiyonu sürekli ve artmayandır. $\tau \ge \max_i y_i$ için 0'dır, $\tau \to -\infty$ iken sonsuza ıraksar ve pozitif olduğu yerde kesin olarak azalır. Dolayısıyla $g(\tau) = 1$ denkleminin tek bir çözümü vardır. $x$, @eq:cvxs-simplex-projection ile verilen nokta olsun. O zaman $x \ge 0$ ve $\sum_i x_i = g(\tau) = 1$ olur, yani $x \in \Delta_n$. $x_i > 0$ ise $y_i - x_i = \tau$ olur. $x_i = 0$ ise $y_i \le \tau$ ve $y_i - x_i = y_i \le \tau$ olur. $z \in \Delta_n$ için bundan şu çıkar:
$$ \langle y - x, z \rangle = \sum_i (y_i - x_i) z_i \le \tau \sum_i z_i = \tau \qquad \text{ve} \qquad \langle y - x, x \rangle = \sum_{x_i > 0} \tau x_i = \tau , $$
dolayısıyla $\langle y - x, z - x \rangle \le 0$ olur ve @thm:cvxs-projection gereğince $x = P_{\Delta_n}(y)$ bulunur.

Kural için $h(k) = k u_k - S_k + 1$ alın. O zaman $u_k > (S_k - 1)/k$ koşulu ancak ve ancak $h(k) > 0$ ise sağlanır. $h(1) = 1$ olur ve şu geçerlidir:
$$ h(k + 1) - h(k) = (k + 1) u_{k+1} - u_{k+1} - k u_k = k (u_{k+1} - u_k) \le 0 , $$
dolayısıyla $h$ artmayandır ve $h(k) > 0$ olan $k$ sayıları $1, \dots, k^*$'dır. $\tau = (S_{k^*} - 1)/k^*$ alın. O zaman $h(k^*) > 0$ ifadesi $u_{k^*} > \tau$ verir. $k^* < n$ ise $h(k^* + 1) \le 0$ ifadesi $k^* u_{k^*+1} \le S_{k^*} - 1$ verir, yani $u_{k^*+1} \le \tau$. Böylece $\tau$'yu aşan koordinatlar tam da en büyük $k^*$ koordinattır ve $g(\tau) = S_{k^*} - k^* \tau = 1$ olur.
:::

$y = (1, 1, 1)$ için $k^* = 3$, $\tau = \frac23$ ve $P(y) = (\frac13, \frac13, \frac13)$ olur. $y = (0.5, 1.5, -1)$ için $k^* = 1$, $\tau = \frac12$ ve $P(y) = (0, 1, 0)$ olur. Bu kural, M. Held, P. Wolfe ve H. Crowder'ın alt gradyan yöntemleri üzerine bir makalesinde yer aldı [@held1974].

::: algorithm alg:cvxs-project-simplex (Sıralama ile standart simplekse izdüşüm) {lean="none: the routine works with floating point numbers and sorts them, and Mathlib has no specification for its output"}
1. $y$'nin koordinatlarını $u_1 \ge \dots \ge u_n$ olacak şekilde sıralayın; $S \leftarrow 0$
2. $k = 1, \dots, n$ için:
3. | $S \leftarrow S + u_k$, $t \leftarrow (S - 1)/k$
4. | $u_k > t$ ise: $\tau \leftarrow t$
5. $x_i = \max(y_i - \tau, 0)$ olan $x$'i döndürün
:::

Sıralama $O(n \log n)$ işlem, geri kalanı $O(n)$ işlem tutar. $u_k > t$ olan $k$ sayıları başta geldiği için tutulan son $t$ değeri $\tau$'dur. `ProjectSimplex` fonksiyonu algoritmayı çalıştırır ve `TestProjectSimplex` testi yukarıdaki iki örneği kontrol eder. `TestProjectSimplexCriterion` testi, 200 rastgele nokta için @eq:cvxs-obtuse koşulunu $e_1, \dots, e_n$ köşelerinde kontrol eder. Bu yeterlidir, çünkü her $z \in \Delta_n$ köşelerin bir dışbükey bileşimidir ve @eq:cvxs-obtuse, $z$'ye göre afindir.

```go file=examples/C4/convex/convex.go region=project-simplex
n := len(y)
u := append([]float64(nil), y...)
sort.Sort(sort.Reverse(sort.Float64Slice(u))) // u₁ ≥ u₂ ≥ ... ≥ uₙ
sum, tau := 0.0, 0.0
for k := 1; k <= n; k++ {
    sum += u[k-1]
    t := (sum - 1) / float64(k) // the threshold if the k largest coordinates stay positive
    if u[k-1]-t > 0 {
        tau = t // the largest such k gives τ
    }
}
x := make([]float64, n)
for i, v := range y {
    x[i] = math.Max(v-tau, 0)
}
```

::: check chk:cvxs-projection
1. $(2, 3)$ noktasını $[0, 1] \times [0, 2]$ kutusuna ve $(0, 0)$ merkezli, yarıçapı 2 olan diske izdüşürün.
2. $(1, 2, 3)$ noktasını $x_1 + x_2 + x_3 \le 3$ yarı uzayına izdüşürün.
3. $(2, 0, -1)$ ve $(0.4, 0.3, 0.2)$ noktalarını $\Delta_3$ üzerine izdüşürün.
:::
