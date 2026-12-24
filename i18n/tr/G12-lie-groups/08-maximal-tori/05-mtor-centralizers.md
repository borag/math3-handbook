---
title: "Merkezleyenler ve eşlenik sınıfları"
source: content/G12-lie-groups/08-maximal-tori/05-mtor-centralizers.md
source_hash: "5aea28a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilmiş bir $S \subseteq G$ simidiyle hangi elemanlar değişmelidir? Bunlar, kapalı bir alt grup olan $Z_G(S)$ merkezleyenini oluşturur. Sıradaki ispatta bir simit ve bir eleman daha, bir maksimal simidin içinde bir araya getirilir.

::: theorem thm:mtor-centralizer (Simitlerin merkezleyenleri) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$G$ kompakt bağlantılı bir Lie grubu ve $S \subseteq G$ bir simit olsun.

1. $x \in G$, $S$'nin her elemanıyla değişmeli ise $G$'nin bir maksimal simidi $S$'yi ve $x$'i içerir.
2. $Z_G(S)$ bağlantılıdır. $G$'nin, $S$'yi içeren maksimal simitlerinin birleşimidir.
3. $T$ bir maksimal simit ise $Z_G(T) = T$'dir. Demek ki $T$'nin her elemanını yalnızca $W$'nin birim elemanı sabit bırakır.
:::

::: proof
*Madde 1.* $A$, $S$ ile $x$'in ürettiği grubun kapanışı olsun. Kompakt değişmeli bir Lie grubudur, ama bağlantılı olmayabilir. $A_0$ birim bileşeni bir simittir ve $S$'yi içerir. $A_0$'ın yan kümeleri açık olduğundan $A/A_0$ bölüm grubu sonludur. $x^kA_0$ yan kümelerinin birleşimi, kapalı kümelerin sonlu bir birleşimidir, dolayısıyla kapalıdır. $S$'yi ve $x$'i içerir, dolayısıyla $A$'dır. Buradan $A/A_0$ devirlidir ve onu $x$'in sınıfı üretir. $m$, bunun mertebesi olsun. Demek ki $x^m \in A_0$'dır.

$t_0$, $A_0$'ın bir topolojik üreteci olsun. $t_0x^{-m}$ elemanı $A_0$ simidindedir. $\exp$, $A_0$'ın Lie cebirini $A_0$ üzerine götürdüğünden $a^m = t_0x^{-m}$ olan bir $a \in A_0$ vardır. $y = xa$ koyun. O zaman $y^m = x^ma^m = t_0$'dır. $B$, $y$'nin kuvvetlerinin kümesinin kapanışı olsun. $t_0$'ın kuvvetlerini içerir, dolayısıyla $A_0$'ı içerir. Özel olarak $a \in B$ ve böylece $x = ya^{-1} \in B$'dir. @thm:mtor-conjugacy gereğince $y$ elemanı $G$'nin bir maksimal simidindedir. Bu simit kapalıdır, dolayısıyla $B$'yi ve onunla birlikte $S$'yi ve $x$'i içerir.

*Madde 2.* 1\. madde gereğince her $x \in Z_G(S)$, $S$'yi içeren bir maksimal simidin içindedir. $S$'yi içeren bir maksimal simit değişmelidir, dolayısıyla $Z_G(S)$'nin içindedir. Bağlantılıdır ve $e$'yi içerir. Ortak bir noktası olan bağlantılı kümelerin birleşimi bağlantılıdır.

*Madde 3.* $T$'yi içeren tek maksimal simit $T$'dir. $nT \in W$, $T$'nin her elemanını sabit bırakıyorsa $n \in Z_G(T) = T$'dir.
:::

$G$'nin tek bir elemanının merkezleyeninin birden çok bileşeni olabilir.

::: example ex:mtor-centralizer-so3 (Bağlantılı olmayan bir merkezleyen)
$s = \operatorname{diag}(-1, -1, 1) \in SO(3)$, $z$ ekseni çevresinde $180^\circ$'lik dönme olsun. Bir dönme, ancak ve ancak $s$'nin özuzaylarını, yani $z = 0$ düzlemini ve $z$ eksenini koruyorsa $s$ ile değişmelidir. Demek ki $Z_G(s)$, @ex:mtor-weyl-su2 örneğindeki $N(T)$ grubudur. $O(2)$'ye izomorftur ve iki bileşeni vardır. Teoremde $S$ bir simittir, $\{I, s\}$ grubu ise simit değildir.
:::

## Simidin eşlenik elemanları

::: proposition prop:mtor-conjugate-in-t (Bir maksimal simidin içinde eşleme) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$s, t \in T$, $G$'de eşlenik olsun. O zaman $t = ws$ olan bir $w \in W$ vardır.
:::

::: proof
$t = gsg^{-1}$ olsun. $T$ simidi $s$'yi içerir, dolayısıyla $T \subseteq Z_G(s)$'dir. $u \in T$ için $g^{-1}ug$ elemanı $g^{-1}tg = s$ ile değişmelidir. Demek ki $g^{-1}Tg \subseteq Z_G(s)$ de geçerlidir. $K$, $Z_G(s)$'nin birim bileşeni olsun. Kompakt bağlantılı bir Lie grubudur. Her iki simit bağlantılıdır, dolayısıyla ikisi de $K$'nin içindedir. $G$'de maksimaldirler, dolayısıyla $K$'de de maksimaldirler. $K$ grubu için @thm:mtor-conjugacy gereğince şu koşulu sağlayan bir $h \in K$ vardır:
$$ h(g^{-1}Tg)h^{-1} = T . $$ {#eq:mtor-two-tori}
$n = gh^{-1}$ koyun. @eq:mtor-two-tori eşitliğinden $nTn^{-1} = g(h^{-1}Th)g^{-1} = g(g^{-1}Tg)g^{-1} = T$ elde ederiz, dolayısıyla $n \in N(T)$'dir. $h$, $s$ ile değişmeli olduğundan $nsn^{-1} = gsg^{-1} = t$'dir.
:::

İspat, $s$'nin yerinde bir $M \subseteq T$ kümesi için de işler: $gMg^{-1} \subseteq T$ ise öyle bir $n \in N(T)$ vardır ki bütün $m \in M$ için $nmn^{-1} = gmg^{-1}$'dir. Burada $K$, $Z_G(M)$'nin birim bileşenidir.

::: corollary cor:mtor-classes (Eşlenik sınıflarının uzayı) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$G$'nin her eşlenik sınıfının $T$ ile kesişimi $W$'nin tek bir yörüngesidir. $Wt$ yörüngesini $t$'nin sınıfına götüren dönüşüm, $T/W$'den $G$'nin [[conjugacy-class|eşlenik sınıflarının]] uzayı üzerine bir homeomorfizmadır.
:::

::: proof
İlk iddia, @prop:mtor-conjugate-in-t ile birlikte @thm:mtor-conjugacy teoremidir. Demek ki dönüşüm birebir örtendir. Her iki uzayda bölüm topolojisi vardır. $T$'nin $G$'ye içerme dönüşümü süreklidir, dolayısıyla dönüşüm süreklidir. $F \subseteq T$ kapalı ve $W$ altında değişmez olsun. $F$ ile kesişen sınıfların birleşimi, kompakt $G \times F$ kümesinin $(g, t) \mapsto gtg^{-1}$ altındaki görüntüsüdür. Demek ki kompakttır ve $G$'de kapalıdır. Buradan dönüşüm kapalı kümeleri kapalı kümelere götürür ve tersi süreklidir.
:::

Demek ki $G$ üzerinde, eşlenik sınıfları üzerinde sabit olan bir fonksiyon, $T$ üzerinde $W$'nin koruduğu bir fonksiyonla aynı şeydir. $SO(3)$ için $T/W$ uzayı, açıların $0 \le \theta \le \pi$ doğru parçasıdır. Sol ucu, merkezdeki $e$ elemanıdır. Sağ ucu, merkezde olmayan $180^\circ$'lik dönmelerin sınıfıdır.

::: example ex:mtor-su3-triangle ($SU(3)$'ün üçgeni)
$t = \operatorname{diag}(e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}) \in SU(3)$ olsun. Weyl grubu üç elemanı permüte eder. Her sınıfın, şu koşulları sağlayan açılarla tam olarak bir betimlemesi olduğunu ileri sürüyoruz:
$$ \theta_1 \ge \theta_2 \ge \theta_3 \ge \theta_1 - 2\pi , \qquad \theta_1 + \theta_2 + \theta_3 = 0 . $$ {#eq:mtor-alcove}
$e^{i\theta}$'sı $t$'nin bir elemanı olan bütün $\theta$ gerçek sayılarını, her birini elemanın bulunduğu sayıda, artmayan tek bir $(\theta_i)_{i \in \mathbb{Z}}$ dizisine yazın. O zaman $\theta_{i+3} = \theta_i - 2\pi$'dir. Eşitsizlikleri sağlayan üçlüler, bu dizinin ardışık üç terimidir. Bir yer sağa gidersek $\theta_i$'nin yerine $\theta_i - 2\pi$ gelir, dolayısıyla toplam $2\pi$ azalır. $\det t = 1$ olduğundan toplam $2\pi$'nin bir katıdır. Demek ki bu üçlülerden tam olarak birinin toplamı $0$'dır.

@eq:mtor-alcove koşulları, $\theta_1 + \theta_2 + \theta_3 = 0$ düzleminde bir üçgen betimler. Bir köşede üç eşitsizlikten ikisi eşitliktir. Köşeler şunlardır:
$$ (0, 0, 0) , \qquad \big( \tfrac{2\pi}3, \tfrac{2\pi}3, -\tfrac{4\pi}3 \big) , \qquad \big( \tfrac{4\pi}3, -\tfrac{2\pi}3, -\tfrac{2\pi}3 \big) . $$ {#eq:mtor-corners}
$\omega = e^{2\pi i/3}$ ile bunlar $I$, $\omega I$ ve $\omega^2I$'ya aittir. Demek ki $SU(3)$ için köşeler merkezin elemanlarıdır (@fig:mtor-su3). $SO(3)$ örneği, bunun bütün gruplar için bir kural olmadığını gösterir.
:::

::: figure fig:mtor-su3 {fig=g12-mtor-su3 width=0.95}
Toplamı $0$ olan açıların düzleminde $SU(3)$'ün $T/W$ uzayı. Altıgende, sınırı dışında, $T$'nin her elemanı için bir nokta vardır. Altıgen, $W$'nin her elemanı için bir tane olmak üzere, gölgeli üçgenin altı görüntüsünden oluşur. Sağda, üç köşesiyle üçgen vardır. Ortadaki nokta $\operatorname{diag}(\omega, 1, \omega^2)$'nin sınıfıdır ve kenarların üzerinde iki özdeğer eşittir.
:::

::: check chk:mtor-centralizers
1. $U(3)$'te $S = \{ \operatorname{diag}(z, z, 1) \}$ simidinin merkezleyenini bulun.
2. $SU(3)$'ün izi $0$ olan elemanlarının sınıfı, @eq:mtor-alcove üçgeninin hangi noktasıdır?
3. $\operatorname{diag}(i, 1)$ ve $\operatorname{diag}(1, i)$, $U(2)$'de eşlenik midir? Bir simit olan bir $G = T$ grubunda iki eleman ne zaman eşleniktir?
:::
