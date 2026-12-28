---
title: Dışbükey bir küme üzerinde minimizasyon
source: content/C4-optimization/03-optimality-kkt/03-kkt-convex-set.md
source_hash: "eac895b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısıtları fonksiyonlarla yazmadan önce bir $C$ olurlu kümesini bir bütün olarak ele alın. Sınırdaki bir minimum noktasında gradyanın sıfır olması gerekmez. Doğru olan şudur: $f$, $C$ içinde kalan hiçbir yönde azalmaz. Bu kısım bu yönleri kesin olarak tanımlar.

## Teğet ve normal koniler

::: definition def:kkt-tangent-cone (Teğet koni)
$C \subseteq \mathbb{R}^n$ ve $x \in C$ olsun. $x_k \to x$, $t_k \to 0$ ve $(x_k - x)/t_k \to d$ olacak biçimde $x_k \in C$ noktaları ve $t_k > 0$ sayıları varsa $d$ vektörüne $C$'nin $x$ noktasındaki bir **teğet doğrultu** denir. Bu vektörlerin $T_C(x)$ kümesine $C$'nin $x$ noktasındaki **teğet koni**si (tangent cone) denir.
:::

::: lean def:kkt-tangent-cone
:::

$x_k = x$ alınarak $0$ vektörünün her zaman teğet olduğu görülür. $d$ teğetse $s > 0$ için $s d$ de teğettir: $t_k$ yerine $t_k / s$ alın. Demek ki $T_C(x)$ bir konidir. Ayrıca kapalıdır. $d^{(l)} \in T_C(x)$ vektörleri $d$'ye yakınsasın. Her $l$ için $t_{k_l} < \frac1l$ ve $\lVert d^{(l)}_{k_l} - d^{(l)} \rVert < \frac1l$ olacak biçimde bir $k_l$ seçin; burada $t_k$ ve $d_k$, $d^{(l)}$ vektörüne ait adımlar ve yönlerdir. Bu adımlar ve yönler $d$'nin teğet olduğunu gösterir. $C$'nin bir iç noktasında teğet koni bütün $\mathbb{R}^n$'dir. Pürüzsüz bir eğrinin bir noktasında teğet doğrudur, pürüzsüz bir bölgenin sınırındaki bir noktada ise bir yarı uzaydır. @fig:kkt-tangent-cone içindeki resim açılış bölgesi için birinci ve üçüncü durumu ve köşede yeni bir durumu gösterir.

::: figure fig:kkt-tangent-cone {fig=c4-kkt-tangent-cone width=0.75}
@eq:kkt-running bölgesinin üç noktadaki teğet konileri; her biri kendi noktasında renkli çizilmiştir. $(-1, -\frac12)$ iç noktasında koni bütün düzlemdir. Çember üzerindeki $(-1, -2)$ noktasında teğet doğrunun üstündeki yarı düzlem, $(2, 1)$ köşesinde ise çemberin teğeti ile $y = 1$ doğrusu arasındaki konidir.
:::

Dışbükey bir küme için teğet koninin basit bir tarifi vardır. $C$ dışbükey ve $x \in C$ olsun. $y \in C$ için $x_k = x + \frac1k (y - x)$ noktaları $C$ içindedir, dolayısıyla $y - x$, $t_k = \frac1k$ ile teğettir. $T_C(x)$ kapalı bir koni olduğundan, $y \in C$ ve $s \ge 0$ olmak üzere $s(y - x)$ vektörlerinin konisinin kapanışını içerir. Tersine, her $(x_k - x)/t_k$ oranı bu koninin içindedir, dolayısıyla limiti kapanışın içindedir. Böylece
$$ T_C(x) = \overline{ \{ s (y - x) : y \in C , \ s \ge 0 \} } \qquad \text{şu dışbükey küme için: } C . $$ {#eq:kkt-tangent-convex}

::: definition def:kkt-normal-cone (Normal koni)
$C \subseteq \mathbb{R}^n$ dışbükey ve $x \in C$ olsun. $C$'nin $x$ noktasındaki **normal koni**si (normal cone) şudur:
$$ N_C(x) = \{ g \in \mathbb{R}^n : \langle g, y - x \rangle \le 0 \text{ şu değerlerin her biri için: } y \in C \} . $$
:::

::: lean def:kkt-normal-cone
:::

Bu, Bölüm 2'deki @eq:cvxf-normal-cone kümesidir; orada gösterge fonksiyonunun alt diferansiyeli olarak ortaya çıkmıştı. Bir $g$ vektörü, $x$ noktası $\langle g, \cdot \rangle$ doğrusal fonksiyonunu $C$ üzerinde maksimize ettiğinde $x$ noktasında normaldir. @eq:kkt-tangent-convex gereğince, ancak ve ancak her $d \in T_C(x)$ için $\langle g, d \rangle \le 0$ ise $g \in N_C(x)$'tir. Bölüm 1'in diliyle $N_C(x) = -T_C(x)^*$, yani dual koninin (@def:cvxs-dual-cone) negatifidir. Normal koni kapalı bir dışbükey konidir. Bir iç noktada $\{ 0 \}$'dır ve @fig:kkt-normal-cone içindeki resimde olduğu gibi sınır sivrildikçe büyür.

::: figure fig:kkt-normal-cone {fig=c4-kkt-normal-cone width=0.7}
Bir beşgenin normal konileri, bulundukları noktalarda çizilmiştir. Bir kenarın iç noktasında koni, kenarın dış normali boyunca uzanan ışındır. Bir köşede, orada birleşen iki kenarın normalleri arasındaki renkli kamadır. Kamalar ve kenarların ışınlarının taradığı şeritler beşgenin dışındaki düzlemi örter, çünkü dışarıdaki her $z$ noktası, $x = P_C(z)$ izdüşümü için $x + N_C(x)$ içindedir.
:::

::: proposition prop:kkt-normal-cone-examples (Üç normal koni) {lean="none: the three computations of normal cones are not in Mathlib and need long coordinate arguments"}
1. $l_i < u_i$ olmak üzere $C = \{ x : l \le x \le u \}$ kutusu için, bir $g$ vektörü ancak ve ancak $x_i = l_i$ olan yerlerde $g_i \le 0$, $x_i = u_i$ olan yerlerde $g_i \ge 0$ ve $l_i < x_i < u_i$ olan yerlerde $g_i = 0$ ise $N_C(x)$ içindedir.
2. $C = \{ x : \lVert x \rVert \le r \}$ yuvarı ve $\lVert x \rVert = r$ için $N_C(x) = \{ s x : s \ge 0 \}$'dır.
3. $\Delta_n$ standart simpleksi için, bir $g$ vektörü ancak ve ancak $x_i > 0$ olan yerlerde $g_i = s$ ve $x_i = 0$ olan yerlerde $g_i \le s$ olacak biçimde bir $s$ sayısı varsa $N_{\Delta_n}(x)$ içindedir.
:::

::: proof
1. $\langle g, y - x \rangle = \sum_i g_i (y_i - x_i)$ toplamı terimlere ayrılır ve her $y_i$, $[l_i, u_i]$ aralığında diğerlerinden bağımsız olarak değişir. Dolayısıyla toplam, ancak ve ancak her terim en çok $0$ ise her $y \in C$ için en çok $0$'dır. $g_i (y_i - x_i)$ terimi ise ancak ve ancak belirtilen işaret koşulu sağlanıyorsa her $y_i \in [l_i, u_i]$ için en çok $0$'dır.
2. Cauchy-Schwarz eşitsizliği gereğince $C$ üzerinde $\langle g, y \rangle \le r \lVert g \rVert$'dir ve $g \ne 0$ ise eşitlik yalnızca $y = r g / \lVert g \rVert$ noktasında sağlanır. Dolayısıyla bir $g \ne 0$ vektörü ancak ve ancak $x = r g / \lVert g \rVert$ ise, yani $s = \lVert g \rVert / r > 0$ için $g = s x$ ise $x$ noktasında normaldir.
3. $\Delta_n$ üzerinde doğrusal bir fonksiyon en büyük değerini bir $e_i$ köşesinde alır, dolayısıyla $\max_{y \in \Delta_n} \langle g, y \rangle = \max_i g_i = s$'dir. Böylece $g$, ancak ve ancak $\sum_i g_i x_i = s$ ise $x$ noktasında normaldir. $x \ge 0$ ve $\sum_i x_i = 1$ olduğundan bu, ancak ve ancak $x_i > 0$ olan her $i$ için $g_i = s$ ise sağlanır.
:::

## Birinci mertebeden koşul

::: theorem thm:kkt-variational (Bir küme üzerinde birinci mertebeden koşul)
$f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilir ve $x^* \in S \subseteq \mathbb{R}^n$ olsun.

1. $x^*$, $f$'nin $S$ üzerinde bir yerel minimum noktası ise her $d \in T_S(x^*)$ için $\langle \nabla f(x^*), d \rangle \ge 0$'dır.
2. $S = C$ dışbükeyse ve $x^*$ bir yerel minimum noktası ise şu sağlanır:
$$ \langle \nabla f(x^*), y - x^* \rangle \ge 0 \quad \text{şu değerlerin her biri için: } y \in C , \qquad \text{yani} \qquad -\nabla f(x^*) \in N_C(x^*) . $$ {#eq:kkt-variational}
3. $C$ ve $f$ dışbükeyse ve @eq:kkt-variational sağlanıyorsa $x^*$, $f$'nin $C$ üzerinde bir global minimum noktasıdır.
:::

::: proof
Madde 1'in ispatı @exr:kkt-variational-proof alıştırmasıdır: $d_k \to d$ olmak üzere $x_k = x^* + t_k d_k$ yazın ve $f(x_k) \ge f(x^*)$ eşitsizliğini birinci mertebeye kadar açın. Madde 2 bundan çıkar, çünkü $y \in C$ için $y - x^* \in T_C(x^*)$'dır. Madde 3 için, @thm:cvxf-first-order gereğince $y \in C$ için $f(y) \ge f(x^*) + \langle \nabla f(x^*), y - x^* \rangle \ge f(x^*)$'dır.
:::

::: lean thm:kkt-variational
:::

Bir iç noktada $N_C(x^*) = \{ 0 \}$'dır ve teorem Fermat kuralına dönüşür. Sınırda $-\nabla f(x^*)$, $C$'nin dışına, normal koninin içine yönelir: $C$'nin içine giden her yön yokuş yukarıdır. @prop:kkt-normal-cone-examples ile birleştirilince teorem üç küme üzerindeki koşulları verir.

- Kutu: $\partial f / \partial x_i (x^*)$, $x^*_i = l_i$ olan yerlerde $\ge 0$, $x^*_i = u_i$ olan yerlerde $\le 0$, arada ise $0$'dır.
- Yuvar: içeride $\nabla f(x^*) = 0$, küre üzerinde ise $s \ge 0$ ile $\nabla f(x^*) = -s x^*$'dır.
- Simpleks: $\partial f / \partial x_i (x^*)$ kısmi türevleri $x^*_i > 0$ olan yerlerde tek bir $c$ sayısına eşit, $x^*_i = 0$ olan yerlerde ise en az $c$'dir.

Sonuncusu eşit marjinal maliyetler kuralıdır. Birkaç kullanım arasında paylaştırılan bir bütçe, küçük bir miktarı bir kullanımdan ötekine aktarmak maliyeti düşürmüyorsa en iyidir.

## İzdüşümün bir sabit noktası

@eq:kkt-variational koşulu, Bölüm 1'deki $P_C$ izdüşümünün @eq:cvxs-obtuse ölçütüyle aynı biçimdedir. Bu, bir programın uygulayabileceği bir test verir.

::: proposition prop:kkt-fixed-point (Bir sabit nokta olarak koşul)
$C$ boş olmayan, kapalı ve dışbükey bir küme, $f$ türevlenebilir, $x^* \in C$ ve $t > 0$ olsun. O zaman @eq:kkt-variational ancak ve ancak şu eşitlik sağlanıyorsa sağlanır:
$$ x^* = P_C \big( x^* - t \nabla f(x^*) \big) . $$ {#eq:kkt-fixed-point}
:::

::: proof
@thm:cvxs-projection gereğince, ancak ve ancak her $y \in C$ için $\langle z - x^*, y - x^* \rangle \le 0$ ise $x^* = P_C(z)$'dir. $z = x^* - t \nabla f(x^*)$ için bu koşul $-t \langle \nabla f(x^*), y - x^* \rangle \le 0$ olur; $t > 0$ olduğundan bu da @eq:kkt-variational koşuludur.
:::

::: lean prop:kkt-fixed-point
:::

$x \mapsto P_C(x - t \nabla f(x))$ dönüşümü yokuş aşağı bir adım atar ve $C$'ye geri döner. Sabit noktaları birinci mertebeden koşulu sağlayan noktalardır. Bölüm 6 bu dönüşümü izdüşümlü gradyan yöntemi olarak yineler. $\lVert x - P_C(x - t \nabla f(x)) \rVert$ uzaklığı $x$'in böyle bir noktaya ne kadar uzak olduğunu ölçer ve ancak ve ancak $x$ böyle bir noktaysa sıfırdır.

::: check chk:kkt-convex-set
$f(x) = (x_1 - 2)^2 + (x_2 + 1)^2 + x_3^2$ fonksiyonunu $[0, 1]^3$ kutusu üzerinde minimize edin. Minimum noktasını kırparak tahmin edin ve yukarıdaki kutu koşullarını doğrulayın.
:::
