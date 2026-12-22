---
title: Burulma dönüşümleri
source: content/N10-dynamical-systems/12-area-preserving/04-apm-twist.md
source_hash: "2aba3246"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K = 0$ için $T_0(\theta, r) = (\theta + r, r)$ dönüşümü her $r = c$ çemberini korur ve onu $c$ açısı kadar döndürür. $r$ büyüdükçe çemberler daha hızlı döner, bu yüzden bir radyal doğru parçası her adımda daha çok eğilir. @fig:apm-twist bunu gösteriyor ve küçük bir $K$ değerinin görüntüleri bükse de eğilmenin yönünü değiştirmediğini de gösteriyor.

::: figure fig:apm-twist {fig=n10-apm-twist panels=2 width=1.0}
$(1, 0.4)$ noktasından $(1, 2.4)$ noktasına giden $V$ doğru parçası ve düzlemdeki $T_K V$ ile $T_K^2 V$ görüntüleri. (a)~$K = 0$: görüntüler düzdür ve sağa yatar, ikincisi birincinin iki katı kadar. (b)~$K = 0.97$: görüntüler eğridir, ama her birinde açı $r$ ile birlikte artmaya devam eder, bu yüzden her görüntü her düşey doğruyu en çok bir kez keser.
:::

::: definition def:apm-twist-map (Burulma dönüşümü)
$I$ bir aralık olsun. Yükseltmesi $F(\theta, r) = (\theta', r')$ her noktada $\partial\theta' / \partial r > 0$ koşulunu sağlayan alan koruyan bir dönüşüme $\mathbb{S} \times I$ silindirinin bir **burulma dönüşümü** (twist map) denir. $I$ kapalı ise $F$, $\mathbb{R} \times I$ kümesinin her $r = c$ sınır doğrusunu da kendi üzerine gönderir.
:::

Koşul, $\theta'$ değerinin her radyal doğru parçası boyunca arttığını söyler. @fig:apm-twist de bunu gösteriyor.

::: definition def:apm-standard-map (Standart dönüşüm)
$K \in \mathbb{R}$ için **standart dönüşüm** (standard map), $\mathbb{S} \times \mathbb{R}$ silindiri ya da $\mathbb{S} \times \mathbb{S}$ simidi üzerinde @eq:apm-standard ile verilen $T_K$ dönüşümüdür.
:::

@eq:apm-jacobian gereğince $\partial\theta'/\partial r = 1$ olur, bu yüzden $T_K$ silindirin bir burulma dönüşümüdür. Ad, birçok sistemin bir rezonans yakınında bu dönüşüme indirgendiğini gösteren Chirikov'a [@chirikov1979] aittir. @fig:apm-standard faz portresinin $K$ ile nasıl değiştiğini gösteriyor.

::: figure fig:apm-standard {fig=n10-apm-standard panels=3 width=1.0}
$K = 0.5$, $0.97$ ve $2$ için simit üzerindeki standart dönüşüm. $800$ adımlık $20$ yörüngeden, boyunca bir teğet vektörün yavaş büyüdüğü yörüngeler koyu çizilmiştir: sırasıyla $19$, $11$ ve $9$ tanesi. $90$'a $90$'lık bir ızgaranın açık renkli hücrelerini $(0.001, 0.001)$ noktasının yörüngesi $10^5$ adımda ziyaret eder. Bu hücreler $K = 0.5$ için hücrelerin $\%5$'inden azını, $K = 2$ için yarısından fazlasını doldurur.
:::

## Üreteç fonksiyonlar

İki açı bir yörünge parçasını belirler. Yükseltmenin $\theta$ ve $\theta'$ değerleri verilince $T_K$ formülü $r' = \theta' - \theta$ ve $r = \theta' - \theta - K\sin\theta$ değerlerini geri verir. Şu fonksiyonu alalım:
$$ h(\theta, \theta') = \tfrac12 (\theta' - \theta)^2 - K\cos\theta $$ {#eq:apm-standard-h}
Bu fonksiyonla bunlar $r = -\partial_1 h(\theta, \theta')$ ve $r' = \partial_2 h(\theta, \theta')$ biçimini alır. Burada $\partial_1$ ve $\partial_2$ iki değişkene göre kısmi türevlerdir. Bu özelliği taşıyan fonksiyona dönüşümün üreteç fonksiyonu denir.

::: theorem thm:apm-generating-function (Üreteç fonksiyonlar)
$h$, $\partial_1 \partial_2 h < 0$ olan $(x, x')$ ikililerinin bir açık kümesinde $C^2$ sınıfından olsun. $F(x, y) = (x', y')$ dönüşümü şu eşitliklerle tanımlansın:
$$ y = -\partial_1 h(x, x') , \qquad y' = \partial_2 h(x, x') . $$ {#eq:apm-generating}

1. $\det DF = 1$ olur, yani $F$ birebir olduğu yerde alanı korur ve $\partial x'/\partial y = -1/\partial_1\partial_2 h > 0$ olur.
2. Her $k$ için $y_k = -\partial_1 h(x_k, x_{k+1})$ olan bir $(x_k, y_k)$ dizisi, ancak ve ancak şu koşul sağlanıyorsa $F$'nin bir yörüngesidir:
$$ \partial_2 h(x_{k-1}, x_k) + \partial_1 h(x_k, x_{k+1}) = 0 \quad \text{şu değerlerin her biri için: } k . $$ {#eq:apm-euler-lagrange}
:::

::: proof
1. $h_{ij}$, $(x, x')$ noktasındaki ikinci türevleri göstersin. $y = -\partial_1 h(x, x')$ eşitliğini $x$ ya da $y$ sabit tutarak türetmek $\partial x'/\partial y = -1/h_{12}$ ve $\partial x'/\partial x = -h_{11}/h_{12}$ verir. Sonra $y' = \partial_2 h(x, x')$ eşitliği $\partial y'/\partial y = -h_{22}/h_{12}$ ve $\partial y'/\partial x = h_{12} - h_{11}h_{22}/h_{12}$ verir. $DF$'nin determinantı şudur:
$$ \frac{h_{11}h_{22}}{h_{12}^2} + \frac{1}{h_{12}} \Big( h_{12} - \frac{h_{11}h_{22}}{h_{12}} \Big) = 1 . $$
2. Dizi, $y_k = \partial_2 h(x_{k-1}, x_k)$ olduğunda bir yörüngedir. Bu, $k - 1$ adımından $k$ adımına geçiş için @eq:apm-generating eşitliğinin ikinci yarısıdır. $y_k = -\partial_1 h(x_k, x_{k+1})$ olduğundan bu, @eq:apm-euler-lagrange eşitliğidir.
:::

2\. maddedeki koşul şunu söyler: uç noktalar sabit tutulduğunda $\sum_{k=a}^{b-1} h(x_k, x_{k+1})$ toplamının $x_{a+1}, \dots, x_{b-1}$ değişkenlerinin her birinde bir kritik noktası vardır. Yani yörüngeler, mekaniğin varyasyon ilkesinde olduğu gibi, kesikli bir eylemin kritik noktalarıdır. Standart dönüşüm için $\partial_1\partial_2 h = -1$ olur ve @eq:apm-euler-lagrange şuna dönüşür:
$$ \theta_{k+1} - 2\theta_k + \theta_{k-1} = K\sin\theta_k , $$ {#eq:apm-lagrange}
bu, $\theta'' = K\sin\theta$ sarkaç denkleminin kesikli bir biçimidir. Bir yörünge açılar dizisidir ve yarıçaplar $r_k = \theta_k - \theta_{k-1}$ olarak bulunur.

## Kritik nokta olarak periyodik yörüngeler

$q \ge 1$ ve $p$ bir tam sayı olmak üzere, her $k$ için $\theta_{k+q} = \theta_k + 2\pi p$ ve $r_{k+q} = r_k$ ise yükseltmenin bir yörüngesi $p/q$ tipindedir. Bu yörünge silindir üzerinde $q$ periyotlu bir periyodik yörünge verir ve bu yörünge boyunca açı $p$ tur yapar. Bu tür yörüngeler şu fonksiyonun kritik noktalarıdır:
$$ W(\theta_0, \dots, \theta_{q-1}) = \sum_{k=0}^{q-1} h(\theta_k, \theta_{k+1}) , \qquad \theta_q = \theta_0 + 2\pi p . $$ {#eq:apm-action}
Gerçekten de $h(\theta + 2\pi, \theta' + 2\pi) = h(\theta, \theta')$ olduğundan $\partial W/\partial\theta_k = 0$ eşitliği, $k = 0$ için de, $k$ noktasındaki @eq:apm-lagrange eşitliğidir.

Her $\theta_k$ değeri $2\pi$ kadar arttığında $W$ değişmez ve $W \ge \frac12 \sum (\theta_{k+1} - \theta_k)^2 - q|K|$ olur. Bu yüzden açılar birbirinden uzaklaştığında $W$, $+\infty$'a ıraksar ve $W$ bir minimum değer alır. Standart dönüşümün her $p$ ve her $q \ge 1$ için $p/q$ tipinde bir periyodik yörüngesi vardır. $W$'nin eyer tipinden ikinci bir kritik noktası ikinci bir yörünge verir. $K = 0.8$ ve $1/3$ tipi için minimum, $\theta = 0$ noktasından geçen hiperbolik yörüngedir, eyer ise $\theta = \pi$ noktasından geçen eliptik yörüngedir (@fig:apm-birkhoff).

`symplectic` paketinin `PeriodicOrbit` fonksiyonu, $c = 0$ ya da $c = \pi$ olmak üzere $c + 2\pi pk/q$ açılarından başlayarak @eq:apm-lagrange üzerinde Newton yöntemiyle bu yörüngeleri bulur. Matrisi $W$'nin Hesse matrisidir: köşelerinde de eleman bulunan üç köşegenli bir matristir, köşegende $2 + K\cos\theta_k$, yanında $-1$ vardır.

::: algorithm alg:apm-standard-map (Standart dönüşümün yörüngeleri)
1. girdi: $K$, bir başlangıç $(\theta, r)$ ve adım sayısı $n$
2. $M \leftarrow I$ olsun; $\theta$ ve $r$ değerlerini $2\pi$ modülüne indirgeyin
3. $n$ kez tekrarlayın: $M \leftarrow DT_K(\theta) \, M$ (@eq:apm-jacobian gereğince); $r \leftarrow r + K\sin\theta$; $\theta \leftarrow \theta + r$; ikisini de $2\pi$ modülüne indirgeyin ve $(\theta, r)$ noktasını kaydedin
4. noktaları ve başlangıçtaki $M = DT_K^n$ matrisini döndürün; determinantı $1$ olmalıdır
:::

`Orbit` fonksiyonu algoritmayı izler. $M$ çarpımı zincir kuralı gereğince $T_K^n$'nin türevidir ve aritmetik için bir test işlevi görür.

```go file=examples/N10/symplectic/symplectic.go region=standard
pts := make([][2]float64, 0, n+1)
M := Identity
theta, r = Mod2Pi(theta), Mod2Pi(r)
pts = append(pts, [2]float64{theta, r})
for k := 0; k < n; k++ {
    M = Jacobian(K, theta).Mul(M) // the chain rule
    theta, r = Standard(K, theta, r)
    theta, r = Mod2Pi(theta), Mod2Pi(r) // the map has period 2 pi in both
    pts = append(pts, [2]float64{theta, r})
}
return pts, M
```

$K = 0.97$ için ve $(1, 2)$ noktasından başlayan $50$ adımda $M$'nin en büyük elemanının büyüklüğü $8.58$ ve $\det M = 0.999999999999943$ olur. Her çarpanın determinantı tam olarak $1$ olduğundan determinant, $1$'den yalnızca yuvarlama nedeniyle sapar.

::: check chk:apm-twist
1. $(\theta, r) \mapsto (\theta - r, r)$ dönüşümü @def:apm-twist-map anlamında bir burulma dönüşümü müdür? Ya tersi?
2. $T_0$ için bir üreteç fonksiyon bulun ve @eq:apm-euler-lagrange ile $T_0$'ın yörüngelerini bulun.
3. $0 < K < 2\pi$ için $T_K$'nin silindir üzerindeki $0/1$ ve $1/1$ tipindeki yörüngelerini bulun.
:::
