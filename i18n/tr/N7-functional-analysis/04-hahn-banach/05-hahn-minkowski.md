---
title: "Minkowski fonksiyoneli"
source: content/N7-functional-analysis/04-hahn-banach/05-hahn-minkowski.md
source_hash: "5b4f746e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hahn-Banach teoreminin geometrik biçimi dışbükey kümeleri hiperdüzlemlerle ayırır. Ona analitik biçimden ulaşmak için, dışbükey bir kümeden yapılmış alt doğrusal bir fonksiyonel gerekir. Bunu Minkowski buldu: her vektörü, kümeyi o vektörü içerene kadar büyüten çarpanla ölçün.

## Yutucu ve dengeli kümeler

::: definition def:hahn-absorbing (Yutucu ve dengeli kümeler)
$C$, gerçek bir $X$ vektör uzayının bir alt kümesi olsun. Her $x \in X$ için $x \in t C$ olan bir $t > 0$ varsa $C$ kümesi **yutucu** (absorbing) kümedir. $|\lambda| \le 1$ olan her gerçek $\lambda$ için $\lambda C \subseteq C$ ise $C$ kümesi **dengeli** (balanced) kümedir.
:::

::: lean def:hahn-absorbing
:::

$x = 0$ durumu gereğince yutucu bir küme $0$'ı içerir. $C$ dışbükey ve yutucu olsun. $x \in t C$ ve $s \ge t$ ise $x/s = (t/s)(x/t) + (1 - t/s) \, 0$, $C$'nin iki noktasının dışbükey bir bileşimidir, dolayısıyla $x \in s C$ olur. Buradan, $x \in t C$ olan $t > 0$ sayılarının kümesinin $\infty$'a kadar uzanan bir aralık olduğu çıkar. $0 \in C$ olan dışbükey bir küme, ancak ve ancak $C = -C$ ise dengelidir.

Bir normlu uzayda, bir $B(0, r)$ yuvarını içeren her $C$ kümesi yutucudur, çünkü $t > \lVert x \rVert/r$ için $x \in t C$ olur. Bir normun birim yuvarı dışbükey, yutucu ve dengelidir. $\mathbb{R}^2$ içinde, içinde $0$ bulunan bir üçgen dışbükey ve yutucudur, ama dengeli değildir. $\mathbb{R}^2$ içinde orta noktası $0$ olan bir doğru parçası dışbükey ve dengelidir, ama yutucu değildir.

## Minkowski fonksiyoneli

::: definition def:hahn-gauge (Minkowski fonksiyoneli)
$C$, gerçek bir $X$ vektör uzayının dışbükey ve yutucu bir alt kümesi olsun. Aşağıdaki $p_C$ fonksiyoneline $C$'nin **Minkowski fonksiyoneli** (Minkowski functional) denir:
$$ p_C(x) = \inf \{ t > 0 : x \in t C \} . $$
Buna $C$'nin ölçeri de denir.
:::

::: lean def:hahn-gauge
:::

::: proposition prop:hahn-gauge (Minkowski fonksiyonelinin özellikleri)
$C$, gerçek bir $X$ vektör uzayının dışbükey ve yutucu bir alt kümesi olsun.

1. $p_C$ fonksiyoneli alt doğrusaldır ve $p_C \ge 0$ olur.
2. $\{ x : p_C(x) < 1 \} \subseteq C \subseteq \{ x : p_C(x) \le 1 \}$.
3. $X$ bir normlu uzay ve $C$, $B(0, r) \subseteq C$ olan açık bir küme olsun. O zaman $p_C(x) \le \lVert x \rVert/r$ olur, $|p_C(x) - p_C(y)| \le \lVert x - y \rVert/r$ sınırı sağlanır ve $C = \{ x : p_C(x) < 1 \}$ olur.
4. $C$ dengeli ise $p_C$ bir yarı normdur.
5. $C$ bir normun açık ya da kapalı birim yuvarı ise $p_C$ bu normdur.
:::

::: proof
1. Her $x$, bütün büyük $t$'ler için $t C$ içindedir, dolayısıyla $p_C(x)$, $\ge 0$ olan gerçek bir sayıdır. $s > 0$ için, ancak ve ancak $s x \in s t C$ ise $x \in t C$ olur, dolayısıyla $p_C(s x) = s \, p_C(x)$'tir. Ayrıca her $t > 0$ için $0 \in t C$ olduğundan $p_C(0) = 0$'dır. $x, y \in X$ ve $\varepsilon > 0$ olsun. @def:hahn-absorbing tanımından sonraki açıklama gereğince $s = p_C(x) + \varepsilon$ ile $x \in s C$ ve $t = p_C(y) + \varepsilon$ ile $y \in t C$ olur. O zaman şu geçerlidir:
$$ x + y = (s + t) \Big( \frac{s}{s + t} \cdot \frac{x}{s} + \frac{t}{s + t} \cdot \frac{y}{t} \Big) \in (s + t) C , $$
çünkü $C$ dışbükeydir. Demek ki her $\varepsilon > 0$ için $p_C(x + y) \le p_C(x) + p_C(y) + 2 \varepsilon$ olur.
2. $p_C(x) < 1$ ise bir $t < 1$ için $x \in t C$, dolayısıyla $x \in 1 \cdot C$ olur. $x \in C$ ise $t = 1$ tanımdaki kümededir, dolayısıyla $p_C(x) \le 1$ olur.
3. $s > \lVert x \rVert/r$ için $x/s$ vektörü $B(0, r) \subseteq C$ içindedir, dolayısıyla $p_C(x) \le s$ olur. Buradan $p_C(x) \le \lVert x \rVert/r$ çıkar. 1\. madde gereğince $p_C(x) \le p_C(y) + p_C(x - y) \le p_C(y) + \lVert x - y \rVert/r$ olur ve $x$ ile $y$'nin yerleri değiştirildiğinde de aynısı geçerlidir. $x \in C$ olsun. $C$ açık olduğundan bir $\varepsilon > 0$ için $(1 + \varepsilon) x \in C$ olur. O zaman $p_C(x) \le 1/(1 + \varepsilon) < 1$ olur. 2\. maddeyle birlikte $C = \{ p_C < 1 \}$ çıkar.
4. $C$ dengeli ise $-C = C$, dolayısıyla $p_C(-x) = p_C(x)$ olur. 1\. maddeyle birlikte her gerçek $t$ için $p_C(t x) = |t| \, p_C(x)$ olur ve $p_C$ bir yarı normdur.
5. Açık yuvar için, ancak ve ancak $\lVert x \rVert < t$ ise $x \in t C$ olur. Kapalı yuvar için, ancak ve ancak $\lVert x \rVert \le t$ ise $x \in t C$ olur. Her iki durumda da bu $t > 0$ sayılarının infimumu $\lVert x \rVert$'tir.
:::

::: lean prop:hahn-gauge
:::

3\. madde, açık ve dışbükey bir $C$'nin sınırının $p_C = 1$ düzey kümesi olduğunu söyler. $p_C(x) > 0$ olan bir $x$ vektörü için, $0$'dan çıkıp $x$'ten geçen ışın $C$'den $x/p_C(x)$ noktasında çıkar. Demek ki $p_C(x)$, ışının $0$'dan sınıra kadar olan parçası birim alındığında $x$'in uzunluğudur.

::: example ex:hahn-gauge-triangle (Bir üçgenin ölçeri)
$C$, $\mathbb{R}^2$ içinde köşeleri $(-1, -1)$, $(2, -1)$ ve $(-1, 2)$ olan üçgen olsun. Bu, $x \ge -1$, $y \ge -1$ ve $x + y \le 1$ olan $(x, y)$'lerin kümesidir. O zaman $t C$; $x \ge -t$, $y \ge -t$ ve $x + y \le t$ ile verilir, dolayısıyla şu olur:
$$ p_C(x, y) = \max(-x, -y, x + y) . $$
Bu maksimum hiçbir zaman negatif değildir. $v = (1, \frac12)$ için $p_C(v) = \frac32$ elde ederiz ve $0$'dan çıkıp $v$'den geçen ışın $C$'den, $x + y = 1$ kenarı üzerindeki $v/p_C(v) = (\frac23, \frac13)$ noktasında çıkar. $-v$ için $p_C(-v) = 1$ elde ederiz, dolayısıyla $p_C$ çift değildir ve bir yarı norm değildir. @fig:hahn-gauge içindeki resim üç düzey kümesini gösteriyor.
:::

::: figure fig:hahn-gauge {fig=n7-hahn-gauge width=0.5}
Köşeleri $(-1, -1)$, $(2, -1)$ ve $(-1, 2)$ olan $C$ üçgeni, $p_C \le 1$ alt düzey kümesidir. $p_C = \frac12$ ve $p_C = \frac32$ düzey kümeleri, $\frac12 C$ ve $\frac32 C$ üçgenlerinin sınırlarıdır. $v = (1, \frac12)$ noktası $p_C = \frac32$ üzerindedir ve $0$'dan çıkıp $v$'den geçen ışın $C$'nin sınırıyla $(\frac23, \frac13)$ noktasında kesişir.
:::

## Bir çokgenin ölçerini hesaplamak

@ex:hahn-gauge-triangle örneğindeki yöntem, içinde $0$ bulunan her dışbükey çokgen için işe yarar. Saat yönünün tersine sıralamada, bir $v$ köşesinden sonraki $w$ köşesine giden her kenar bir $\langle a, x \rangle = b$ doğrusu üzerindedir. Burada $a = (w_2 - v_2, v_1 - w_1)$, $C$'nin dışına yönelen bir normaldir ve $0$ içeride olduğundan $b = \langle a, v \rangle > 0$'dır. Çokgen, her $i$ kenarı için $\langle a_i, x \rangle \le b_i$ olan kümedir ve $t C$, $\langle a_i, x \rangle \le t b_i$ olan kümedir. Demek ki $p_C(x) = \max_i \langle a_i, x \rangle / b_i$ olur ve bu sayı $\ge 0$'dır.

::: algorithm alg:hahn-gauge (Dışbükey bir çokgenin ölçeri)
1. girdi: dışbükey bir $C$ çokgeninin, $C$'nin içindeki bir $0$ noktası çevresinde saat yönünün tersine sıralanmış $v_1, \dots, v_N$ köşeleri ve bir $x$ noktası
2. her $i$ için $w$, $v = v_i$'den sonraki köşe olsun; $a_i = (w_2 - v_2, v_1 - w_1)$ ve $b_i = \langle a_i, v \rangle$ olsun
3. $0$ ile $\langle a_i, x \rangle / b_i$ sayılarının en büyüğünü döndürün
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=gauge
g := 0.0
n := len(corners)
for i := range corners {
    v, w := corners[i], corners[(i+1)%n]
    a := Vec{w[1] - v[1], v[0] - w[0]} // the outer normal of the edge
    b := dot(a, v)                     // b > 0 since 0 is inside
    g = math.Max(g, dot(a, x)/b)
}
return g
```

@ex:hahn-gauge-triangle örneğindeki üçgen için üç kenar $(a_i, b_i) = ((0, -3), 3)$, $((3, 3), 3)$ ve $((-3, 0), 3)$ verir. Demek ki program, örnekteki gibi, $\max(-y, x + y, -x)$ ifadesini hesaplar. $0$, $C$'nin içinde iken 3. adımdaki $0$ sayısı hiçbir şeyi değiştirmez. Yalnızca programı, $0$'ı çevrelemeyen bir köşe listesinden korur.

::: check chk:hahn-minkowski
1. $\mathbb{R}^2$ içinde, $0$ merkezli ve $2$ yarıçaplı diskin ve $\{ (x, y) : x < 1 \}$ yarı düzleminin Minkowski fonksiyonelini bulun.
2. @ex:hahn-gauge-triangle örneğindeki üçgen için $p_C(-2, 3)$ değerini ve $0$'dan çıkıp $(-2, 3)$ noktasından geçen ışının $C$'den çıktığı noktayı bulun.
3. $(\frac12, 0)$ merkezli ve $1$ yarıçaplı açık disk $\mathbb{R}^2$ içinde yutucu mudur? Dengeli midir?
:::
