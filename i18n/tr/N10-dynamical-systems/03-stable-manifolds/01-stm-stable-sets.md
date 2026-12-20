---
title: Bir sabit noktanın kararlı kümeleri
source: content/N10-dynamical-systems/03-stable-manifolds/01-stm-stable-sets.md
source_hash: "83a82fc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönüşümün eyeri bazı noktaları çeker, bazılarını iter. Hartman-Grobman teoremi hangilerini çektiğini söyler: eyerin yakınında bir homeomorfizma, yörüngeleri eyere yakınsayan noktaları türevin kararlı alt uzayının üzerine taşır. Bu kısım, dönüşümler için bu kümeleri adlandırır, global kümenin yerel bir parçadan nasıl kurulduğunu gösterir ve kararlı kümenin bir parabol olduğu bir örneği ayrıntılı olarak çözer.

## Kararlı ve kararsız kümeler

Bu bölüm boyunca $f$, bir $W \subseteq \mathbb{R}^n$ açık kümesinden bir açık kümenin üzerine giden bir $C^1$ difeomorfizmasıdır ve $p \in W$, $f$'nin bir sabit noktasıdır. Akışlarda olduğu gibi (@def:lzn-stable-set), $p$'nin *kararlı kümesi*
$$ W^s(p) = \{ x : f^k(x) \text{ şu değerlerin her biri için tanımlı: } k \ge 0 \text{ ve } f^k(x) \to p \} , $$
kümesidir ve *kararsız küme* $W^u(p)$, $p$'nin $f^{-1}$ için kararlı kümesidir. $p$'nin bir $U$ komşuluğu için *yerel kararlı küme* $W^s_U(p)$, her $k \ge 0$ için $f^k(x) \in U$ olan $x \in U$ noktalarının kümesidir. *Yerel kararsız küme* $W^u_U(p)$, $f^{-1}$'in yerel kararlı kümesidir.

İki küme de değişmezdir: $x \in W^s(p)$ ise $f(x)$ ve tanımlı olduğunda $f^{-1}(x)$, $W^s(p)$ içinde yer alır. Hiperbolik bir doğrusal dönüşüm $A$ için @prop:hgr-splitting, $W^s(0) = E^s$ ve $W^u(0) = E^u$ olduğunu söyler. Bir çukur için $W^s(p)$ çekim havzasıdır ve $p$'nin bir komşuluğunu içerir (@prop:hgr-sink); ayrıca $W^u(p) = \{ p \}$ olur.

Yerel küme, $p$'nin yakınında incelenebilen parçadır ve global küme ondan oluşturulur. $f^{-k}(S)$ ile, $f(x), \dots, f^k(x)$ tanımlı ve $f^k(x) \in S$ olan $x$ noktalarının kümesini gösterelim.

::: proposition prop:stm-global (Yerelden global kümeye)
$U$, $p$'nin öyle bir komşuluğu olsun ki her $x \in W^s_U(p)$ için $f^k(x) \to p$ olsun. O zaman
$$ W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_U(p) \big) , $$ {#eq:stm-global}
ve birleşim artandır. Her $x \in W^u_U(p)$ için $f^{-k}(x) \to p$ ise aynısı $W^u(p)$ için de geçerlidir; bu durumda $f^{-k}$ yerine $f^k$ yazılır.
:::

::: proof
$x \in W^s(p)$ olsun. $f^k(x) \to p$ ve $U$, $p$'nin bir komşuluğu olduğundan, her $k \ge N$ için $f^k(x) \in U$ olacak bir $N$ vardır. Bu yüzden $f^N(x) \in W^s_U(p)$ olur. Tersine, $f^N(x) \in W^s_U(p)$ ise $U$ üzerindeki varsayımdan $f^{N + k}(x) \to p$ olur, dolayısıyla $x \in W^s(p)$ olur. $f$, $W^s_U(p)$ kümesini kendi içine gönderdiği için $f^{-k}(W^s_U(p)) \subseteq f^{-(k+1)}(W^s_U(p))$ olur ve birleşim artandır. $W^u(p)$ için ifade, $f^{-1}$ için ifadedir.
:::

$U$ üzerindeki varsayım atlanamaz: $U$ ikinci bir $q$ sabit noktasını içeriyorsa $q \in W^s_U(p)$ olur ama $q \notin W^s(p)$ olur. Hiperbolik bir sabit nokta için @thm:stm-unstable-manifold, bu varsayımı sağlayan ve üzerinde yerel kümelerin birer grafik olduğu küçük $U$ komşulukları verir. Bu durumda global kümeler, bir grafiğin görüntülerinin artan birleşimleridir. @fig:stm-opening içindeki gibi bükülebilirler, katlanabilirler ve $p$'nin yakınına geri dönebilirler. Bu yüzden global küme, herhangi bir şeyin üzerinde bir grafik olmak zorunda değildir.

## Parabol olan bir kararlı küme

::: proposition prop:stm-parabola (Kararlı küme olarak parabol)
Aşağıdaki
$$ f(x, y) = \Big( \frac{x}{2}, \ 2y - \frac74 x^2 \Big) $$ {#eq:stm-parabola-map}
dönüşümünün $0$'da bir eyeri vardır; kararlı kümesi $W^s(0) = \{ (x, y) : y = x^2 \}$ ve kararsız kümesi $W^u(0) = \{ (0, y) : y \in \mathbb{R} \}$ olur.
:::

::: proof
$0$'daki türev $\operatorname{diag}(\frac12, 2)$'dir. Bu yüzden $0$, $E^s$'nin $x$ ekseni ve $E^u$'nun $y$ ekseni olduğu bir eyerdir. $w(x, y) = y - x^2$ olsun. O zaman
$$ w(f(x, y)) = 2y - \frac74 x^2 - \frac14 x^2 = 2 (y - x^2) = 2 \, w(x, y) . $$ {#eq:stm-parabola-doubling}
$w(x, y) \ne 0$ ise $w(f^k(x, y)) = 2^k w(x, y)$ sınırsızdır, bu yüzden $f^k(x, y)$, $0$'a yakınsamaz. $w(x, y) = 0$ ise $f^k(x, y) = (x/2^k, x^2/4^k) \to 0$ olur. Demek ki $W^s(0)$ paraboldür. Ters dönüşüm $f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$'dir. Birinci koordinatı iki katına çıkar, bu yüzden bir geri yörünge ancak $x = 0$ ise $0$'a yakınsayabilir; $y$ ekseni üzerinde ise $f^{-1}(0, y) = (0, y/2)$, $0$'a yakınsar.
:::

$w$ fonksiyonu daha fazlasını yapar. $h(x, y) = (x, \, y - x^2)$ dönüşümü düzlemin bir difeomorfizmasıdır ve @eq:stm-parabola-doubling, $A = \operatorname{diag}(\frac12, 2)$ olmak üzere $h \circ f = A \circ h$ olduğunu söyler. Yani $f$, bütün düzlemde doğrusal kısmına, parabolü $E^s$ üzerine taşıyan pürüzsüz bir dönüşümle eşleniktir. Parabol $0$'da $E^s$'ye teğettir; kararlı manifold teoremi de bunu öngörecektir. Ama parabol $E^s$ değildir (@fig:stm-parabola).

::: figure fig:stm-parabola {fig=n10-stm-parabola width=0.62}
$f(x, y) = (x/2, \, 2y - \frac74 x^2)$ dönüşümünün yörüngeleri. $y = x^2$ parabolü üzerindeki noktalar (vurgulu) onun boyunca $0$'daki eyere gider. Parabolün üstündeki ve altındaki noktalar kararsız küme olan $y$ eksenine yaklaşır ve $y - x^2$ farkı her adımda iki katına çıkar.
:::

Bu örnekte kararlı küme, bir formülle verilen global pürüzsüz bir eğridir. Genel durumda bunların hiçbiri doğru değildir. Sonraki üç kısımda hiperbolik bir sabit noktanın yerel kararlı kümesinin, $E^s$'ye teğet pürüzsüz bir daire olduğunu ispatlayacağız. Global küme, bu dairenin ters görüntülerinin birleşimidir ve @sec:stm-homoclinic bu birleşimin ne kadar karmaşık olabileceğini gösterir.

::: check chk:stm-stable-sets
1. @eq:stm-parabola-map dönüşümü için $(2, 4)$ ve $(2, 3)$ noktalarının yörüngelerinin üç adımını ve bu yörüngeler boyunca $y - x^2$ değerlerini hesaplayın.
2. Bir çukurun kararlı kümesinin açık olduğunu gösterin.
3. $\mathbb{R}$ üzerinde bir difeomorfizma olan $f(x) = \frac12 x + \frac12 x^3$ olsun. Sabit noktalarını ve $W^s(0)$, $W^u(1)$, $W^u(-1)$ kümelerini bulun.
:::
