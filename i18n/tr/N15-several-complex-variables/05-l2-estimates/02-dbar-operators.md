---
title: Kapalı operatörler ve bir lemma
source: content/N15-several-complex-variables/05-l2-estimates/02-dbar-operators.md
source_hash: "c5d3d161"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\bar\partial$ operatörü bütün $L^2$ üzerinde tanımlı değildir ve sınırlı değildir. Bu kısımda, Hilbert uzayları arasındaki böyle operatörler hakkında gerekenleri topluyoruz. Sonra bir eşitsizliği bir çözüme dönüştüren lemmayı ispatlıyoruz.

## Tanım kümeleri ve eşlenikler

Bu bölümdeki bütün Hilbert uzayları karmaşıktır. Fonksiyonlardan ya da formlardan oluşan bir Hilbert uzayının iç çarpımı için $(g, f)$ yazıyoruz. İç çarpım, N7'deki gibi, ikinci yerdeki $f$'ye göre doğrusal, $g$'ye göre eşlenik doğrusaldır. $\mathbb{C}^n$'nin noktalarının $\langle z, w \rangle$ çarpımı, Bölüm 1'deki gibi, birinci yere göre doğrusaldır.

$H_1$ ve $H_2$ Hilbert uzayları olsun. Bir $T \colon H_1 \to H_2$ operatörü artık, bir $\operatorname{dom} T \subseteq H_1$ alt uzayı üzerinde doğrusal bir $T \colon \operatorname{dom} T \to H_2$ dönüşümü demektir. $\operatorname{dom} T$, $H_1$'de yoğunsa $T$ *yoğun tanımlıdır*. $T$'nin çekirdeği (sıfır uzayı) için $\ker T$, görüntüsü için $\operatorname{ran} T$ yazıyoruz. @def:omap-closed-operator gereğince, grafiği $H_1 \times H_2$'de kapalıysa $T$ kapalı bir operatördür. Demek ki $u_k \in \operatorname{dom} T$, $u_k \to u$ ve $T u_k \to g$ ise $u \in \operatorname{dom} T$ ve $T u = g$'dir. Kapalı bir operatörün sıfır uzayı kapalı bir alt uzaydır: $T u_k = 0$ alın.

::: definition def:dbar-adjoint (Yoğun tanımlı bir operatörün eşleniği) {lean="none: Mathlib has it as LinearPMap.adjoint"}
$T \colon H_1 \to H_2$ yoğun tanımlı bir operatör olsun. *Eşleniğin tanım kümesi*, yani $\operatorname{dom} T^*$, şunu sağlayan bir $C$ sayısının bulunduğu bütün $f \in H_2$'lerin kümesidir:
$$ \lvert (f, T u) \rvert \le C \, \lVert u \rVert \qquad \text{şu vektörlerin hepsi için: } u \in \operatorname{dom} T . $$ {#eq:dbar-adjoint-domain}
$f \in \operatorname{dom} T^*$ için $T^* f$ *eşleniği*, $H_1$'in şunu sağlayan vektörüdür:
$$ (T^* f, u) = (f, T u) \qquad \text{şu vektörlerin hepsi için: } u \in \operatorname{dom} T . $$ {#eq:dbar-adjoint}
:::

Böyle tam olarak bir vektör vardır. @eq:dbar-adjoint-domain gereğince $u \mapsto (f, T u)$ fonksiyoneli, yoğun $\operatorname{dom} T$ kümesinden $H_1$ üzerinde sınırlı bir doğrusal fonksiyonele genişler ve @thm:hilb-riesz-frechet bunun vektörünü verir. $T^* \colon \operatorname{dom} T^* \to H_1$ dönüşümü doğrusaldır. Bütün $H_1$ üzerinde tanımlı, sınırlı bir operatör için bu, N7'deki eşleniktir.

$\operatorname{dom} T$'yi büyütürsek @eq:dbar-adjoint-domain içinde daha çok koşul olur ve $\operatorname{dom} T^*$ küçülür (@exr:dbar-derivative-domains).

$H_1 \times H_2$ ve $H_2 \times H_1$ üzerinde $(u, u') + (g, g')$ iç çarpımlarını kullanıyoruz; böylece ikisi de Hilbert uzayıdır. Şu kümeyi alalım:
$$ W_T = \{ (- T u, u) : u \in \operatorname{dom} T \} \subseteq H_2 \times H_1 . $$
Bu, $T$'nin grafiğidir; yalnızca iki bileşen yer değiştirmiş ve bir işaret değişmiştir. Demek ki $W_T$ ancak ve ancak $T$ kapalı bir operatörse kapalıdır. @eq:dbar-adjoint denklemi, $(f, T^* f)$'nin $W_T$'ye ortogonal olduğunu söyler. Buradan şu çıkar:
$$ \{ (f, T^* f) : f \in \operatorname{dom} T^* \} = W_T^\perp . $$ {#eq:dbar-graphs}

::: lemma lem:dbar-double-adjoint (Eşlenikten geri dönüş) {lean="none: Mathlib has LinearPMap.adjoint_isClosed for part 1"}
$T \colon H_1 \to H_2$ yoğun tanımlı bir operatör olsun.

1. $T^*$ kapalı bir operatördür.
2. $T$ kapalı olsun ve $u \in H_1$ ile $g \in H_2$, bütün $f \in \operatorname{dom} T^*$ için $(T^* f, u) = (f, g)$'yi sağlasın. O zaman $u \in \operatorname{dom} T$ ve $T u = g$'dir.
3. $T$ kapalıysa $\ker T$, $\operatorname{ran} T^*$'ın ortogonal tümleyenidir.
:::

::: proof
Madde 1. Bir ortogonal tümleyen kapalıdır, dolayısıyla bu, @eq:dbar-graphs eşitliğinden çıkar.

Madde 2. Varsayım, $(-g, u)$'nun bütün $(f, T^* f)$ ikililerine ortogonal olduğunu söyler. Demek ki $(W_T^\perp)^\perp$'dedir; $W_T$ kapalı olduğundan bu, @prop:hilb-perp-perp gereğince $W_T$'dir. O hâlde $(-g, u) = (- T u', u')$ olan bir $u' \in \operatorname{dom} T$ vardır, yani $u = u'$ ve $g = T u$'dur.

Madde 3. $T u = 0$ ise bütün $f$'ler için $(T^* f, u) = (f, T u) = 0$'dır. Karşıtı, $g = 0$ ile 2. maddedir.
:::

Demek ki kapalı bir operatörü eşleniği belirler. @exr:dbar-double-adjoint bunu tamamlar: $\operatorname{dom} T^*$ yoğundur ve $T^*$'ın eşleniği $T$'dir.

## Bir eşitsizlikten bir çözüme

Şimdi $S \colon H_2 \to H_3$, $S T = 0$ olan ikinci bir operatör olsun. O zaman $T u = g$ denkleminin gerekli koşulu $S g = 0$'dır. @fig:dbar-spaces üç uzayı gösteriyor. Bizim durumumuzda $T$ ve $S$, fonksiyonlar ve $(0, 1)$-formlar üzerindeki $\bar\partial$'dir.

::: figure fig:dbar-spaces {fig=n15-dbar-spaces width=0.9}
$T$ ve $S$ operatörleriyle $H_1$, $H_2$ ve $H_3$ uzayları. $S$'nin sıfır uzayı $T$'nin görüntüsünü içerir. $\ker S$'nin ortogonal tümleyeni üzerinde $T^*$ eşleniği 0'dır.
:::

::: lemma lem:dbar-functional (Bir eşitsizlik bir çözüm verir) {lean="none: only the case of bounded operators is formal, in the exercises"}
$H_1, H_2, H_3$ Hilbert uzayları, $T \colon H_1 \to H_2$ ve $S \colon H_2 \to H_3$ de $\operatorname{ran} T \subseteq \ker S$ olan kapalı, yoğun tanımlı operatörler olsun. $g \in \ker S$ olsun ve $C \ge 0$ şunu sağlayan bir sayı olsun:
$$ \lvert (g, f) \rvert \le C \, \lVert T^* f \rVert \qquad \text{şu vektörlerin hepsi için: } f \in \operatorname{dom} T^* \cap \ker S . $$ {#eq:dbar-dual-bound}
O zaman $T u = g$ ve $\lVert u \rVert \le C$ olan bir $u \in \operatorname{dom} T$ vardır ve $u$'yu $\ker T$'ye ortogonal seçebiliriz.
:::

::: proof
*Sınır bütün $\operatorname{dom} T^*$ üzerinde geçerlidir.* $f \in \operatorname{dom} T^*$ olsun. $S$'nin sıfır uzayı kapalıdır, dolayısıyla @thm:hilb-decomposition gereğince, $f_1 \in \ker S$ ve $f_2$, $\ker S$'ye ortogonal olmak üzere, $f = f_1 + f_2$'dir. $u \in \operatorname{dom} T$ için $T u \in \ker S$ ve $(f_2, T u) = 0$'dır. Demek ki $f_2 \in \operatorname{dom} T^*$ ve $T^* f_2 = 0$'dır. O zaman $f_1 = f - f_2$, $\operatorname{dom} T^* \cap \ker S$'dedir ve $T^* f_1 = T^* f$'dir. $g \in \ker S$ olduğundan $(g, f_2) = 0$ da geçerlidir. Buradan şu çıkar:
$$ \lvert (g, f) \rvert = \lvert (g, f_1) \rvert \le C \, \lVert T^* f_1 \rVert = C \, \lVert T^* f \rVert . $$

*Bir fonksiyonel.* $\operatorname{ran} T^*$ üzerinde $\ell(T^* f) = (g, f)$ tanımını yapalım. $T^* f = T^* f'$ ise $f - f'$ için sınır $(g, f) = (g, f')$ verir. Demek ki $\ell$ iyi tanımlı ve doğrusaldır ve $\lvert \ell(h) \rvert \le C \, \lVert h \rVert$'dir. Aynı sınırla $\operatorname{ran} T^*$'ın $M$ kapanışına genişler. $M$ üzerinde @thm:hilb-riesz-frechet gereğince, $\lVert u \rVert \le C$ olan ve şunu sağlayan bir $u \in M$ vardır:
$$ (u, T^* f) = (g, f) \qquad \text{şu vektörlerin hepsi için: } f \in \operatorname{dom} T^* . $$

*Denklem.* İki tarafın eşleniğini alırız: $(T^* f, u) = (f, g)$. @lem:dbar-double-adjoint lemmasının 2. maddesi gereğince $u \in \operatorname{dom} T$ ve $T u = g$'dir. 3. madde gereğince $\operatorname{ran} T^*$'ın her vektörü $\ker T$'ye ortogonaldir, dolayısıyla $u \in M$ de öyledir.
:::

Eşitsizlik gereklidir de. $T u = g$ ise bütün $f \in \operatorname{dom} T^*$ için $\lvert (g, f) \rvert = \lvert (T u, f) \rvert = \lvert (u, T^* f) \rvert \le \lVert u \rVert \, \lVert T^* f \rVert$'dir. Demek ki @eq:dbar-dual-bound içindeki en küçük $C$, bir çözümün en küçük normudur.

Lemma her seferinde bir $g$ hakkında konuşur. $T$'nin görüntüsünün kapalı olması gerekmez (@exr:dbar-range-not-closed).

::: check chk:dbar-operators
1. @lem:dbar-functional lemmasının ispatı, $T$'nin kapalı bir operatör olduğunu nerede, $S$'nin kapalı olduğunu nerede kullanır?
2. $T$, bütün $H_1$ üzerinde tanımlı, sınırlı bir operatör olsun. $\operatorname{dom} T^*$ nedir?
3. $T$ kapalı ve $u$, $T u = g$'nin bir çözümü olsun; $P$ de $H_1$'in $\ker T$ üzerine ortogonal izdüşümü olsun. $u - P u$'nun en küçük normlu çözüm olduğunu gösterin.
:::
