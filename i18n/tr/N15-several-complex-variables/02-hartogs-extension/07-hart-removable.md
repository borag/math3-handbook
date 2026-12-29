---
title: "Kaldırılabilir kümeler"
source: content/N15-several-complex-variables/02-hartogs-extension/07-hart-removable.md
source_hash: "d14ee425"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Holomorf bir fonksiyonun sıfır kümesi, sınıra ulaşan bir deliktir. $\frac1z$ fonksiyonu, böyle bir kümenin her zaman kaldırılabilir olmadığını gösterir. Ama sınırlı bir fonksiyon, tek değişkendeki gibi, onun üzerine genişler.

## Sıfır kümeleri

::: theorem thm:hart-riemann (Kaldırılabilir tekil noktalar üzerine Riemann teoremi) {lean="none: Mathlib has only the case of one variable"}
$n \ge 1$ olsun, $\Omega \subseteq \mathbb{C}^n$ bir bölge, $g \in \mathcal{O}(\Omega)$ özdeş olarak 0 olmayan bir fonksiyon ve $Z = \{ z \in \Omega : g(z) = 0 \}$ olsun. $f \in \mathcal{O}(\Omega \setminus Z)$ olsun ve $Z$'nin her noktasının, $f$'nin $W \setminus Z$ üzerinde sınırlı olduğu bir $W \subseteq \Omega$ komşuluğu bulunduğunu varsayın. O zaman $f$'nin $\mathcal{O}(\Omega)$ içinde tam olarak bir genişlemesi vardır.
:::

$Z$ kümesi boş olabilir; o zaman yapılacak bir şey yoktur.

::: proof
@thm:hsev-identity gereğince $Z$, boş küme dışında hiçbir açık küme içermez. Demek ki $\Omega \setminus Z$, $\Omega$ içinde yoğundur ve en çok bir sürekli genişleme vardır. Bu, $\Omega$'nın her açık parçası için de doğrudur. Demek ki $f$'yi her $a \in Z$'nin bir komşuluğuna genişletmek yeter: bu komşuluklardan ikisinin kesiştiği yerde genişlemeler uyuşur.

*Koordinatlar.* $a \in Z$ olsun. $\Omega$ içinde $a$ etrafındaki bir yuvarda $g(b) \ne 0$ olan bir $b$ noktası vardır. $a = 0$ olan ve $b$'nin son eksen üzerinde bulunduğu afin koordinatlar seçin ve $z = (z', w)$ yazın. O zaman $g(0, w)$, 0 yakınında $w$'nin özdeş olarak 0 olmayan holomorf bir fonksiyonudur. @prop:cif-zeros-isolated gereğince şu koşulu sağlayan bir $c > 0$ vardır:
$$ g(0, w) \ne 0 \qquad \text{şunlar için: } 0 < \lvert w \rvert \le c . $$

*Çember.* $g$ fonksiyonu süreklidir ve kompakt $z' = 0$, $\lvert w \rvert = c$ kümesi üzerinde sıfırı yoktur. Demek ki $\lvert z' \rvert < \delta$ ve $\lvert w \rvert = c$ için $g(z', w) \ne 0$ olan bir $\delta > 0$ vardır. $c$ ve $\delta$'yı, $\lvert z' \rvert < \delta$, $\lvert w \rvert \le c$ kümesi, $a$'nın, $f$'nin $Z$ dışında sınırlı olduğu bir $W$ komşuluğunun içinde kalacak kadar küçük alırız. @fig:hart-riemann bu kümeyi gösterir. Şunu koyun:
$$ F(z', w) = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = c} \frac{f(z', \zeta)}{\zeta - w} \, d\zeta \qquad \text{şunlar için: } \lvert z' \rvert < \delta , \ \lvert w \rvert < c . $$
@thm:hart-figure ispatındaki gibi $F$ holomorftur. $n = 1$ için $z'$ yoktur ve $F$ yalnızca $w$'ye bağlıdır.

*Değerler.* $\lvert z' \rvert < \delta$ olan $z'$'yü sabitleyin. $g(z', \cdot)$ fonksiyonu kapalı $\lvert w \rvert \le c$ diskinin yakınında holomorftur ve çember üzerinde sıfırı yoktur. Demek ki diskte yalnızca sonlu sayıda sıfırı vardır. Bunların dışında $f(z', \cdot)$ holomorf ve sınırlıdır. Tek değişkenli Riemann teoremi, @thm:laur-riemann-removable, gereğince kapalı diskin yakınında holomorf bir $h$ fonksiyonuna genişler. Cauchy formülü $F(z', w) = h(w)$ verir. Demek ki $Z$ dışındaki bütün noktalarda $F = f$'dir.
:::

::: figure fig:hart-riemann {fig=n15-hart-riemann width=0.7}
İspatta $a$ noktasının komşuluğu, gerçek koordinatlarla çizilmiştir. Eğri $Z$ sıfır kümesidir. 0 yakınındaki her $z'$ için $\lvert w \rvert = c$ çemberi, burada iki nokta, $Z$ ile kesişmez. Fonksiyon içeride $Z$ üzerinde kötü olabilir, ama integral yalnızca çember üzerindeki değerlerini kullanır.
:::

::: corollary cor:hart-connected (Sıfır kümeleri ayırmaz) {lean="none: not in Mathlib"}
$n \ge 1$ olsun, $\Omega \subseteq \mathbb{C}^n$ bir bölge ve $g \in \mathcal{O}(\Omega)$, sıfır kümesi $Z$ olan ve özdeş olarak 0 olmayan bir fonksiyon olsun. O zaman $\Omega \setminus Z$ bağlantılıdır, dolayısıyla bir bölgedir.
:::

::: proof
$A$ ve $B$ ayrık açık kümeler olmak üzere $\Omega \setminus Z = A \cup B$ olsun. $A$ üzerinde $f = 1$, $B$ üzerinde $f = 0$ olsun. Bu fonksiyon $\Omega \setminus Z$ üzerinde holomorf ve sınırlıdır, dolayısıyla @thm:hart-riemann gereğince bir $F \in \mathcal{O}(\Omega)$ genişlemesi vardır. $F(F - 1)$ fonksiyonu yoğun $\Omega \setminus Z$ kümesi üzerinde, dolayısıyla $\Omega$ üzerinde 0'dır. Demek ki sürekli $F$ fonksiyonu, bağlantılı $\Omega$ kümesi üzerinde yalnızca 0 ve 1 değerlerini alır. Sabittir ve $A$ ya da $B$ boştur.
:::

Gerçek bir doğru düzlemi iki parçaya böler. Holomorf bir fonksiyonun sıfır kümesinin gerçek boyutu uzayınkinden iki eksiktir ve çevresinden dolaşan bir yol vardır.

::: example ex:hart-bounds (Ne kadar büyümeye izin var)
$f$, $z = 0$ doğrusu çıkarılmış $\Delta^2$ üzerinde holomorf olsun. $f$ sınırlıysa genişler. $\lvert z f \rvert$ sınırlıysa $zf$ bir $h$ fonksiyonuna genişler ve $h \in \mathcal{O}(\Delta^2)$ ile $f = \frac hz$'dir. Demek ki $f$ ancak ve ancak bütün $w$'ler için $h(0, w) = 0$ ise genişler. $\lvert f \rvert \le \lvert z \rvert^{-1/2}$ ise bu olur, bkz. @exr:hart-root-bound. $\lvert f \rvert \le \lvert z \rvert^{-1}$ sınırı yetmez: $\frac1z$ onu sağlar.
:::

## İki denklem

İki denklemi olan bir küme daha küçüktür ve hiçbir sınır gerekmez.

::: proposition prop:hart-codim2 (Koboyutu iki olan kümeler) {lean="none: not in Mathlib"}
$n \ge 2$ ve $\Omega \subseteq \mathbb{C}^n$ açık olsun.

1. $E = \{ z \in \Omega : z_1 = z_2 = 0 \}$ olsun. Her $f \in \mathcal{O}(\Omega \setminus E)$'nin $\mathcal{O}(\Omega)$ içinde tam olarak bir genişlemesi vardır.
2. $M \subset \Omega$, $\Omega$ içinde kapalı ve boyutu en çok $n - 2$ olan bir karmaşık altmanifold olsun. Her $f \in \mathcal{O}(\Omega \setminus M)$'nin $\mathcal{O}(\Omega)$ içinde tam olarak bir genişlemesi vardır.
:::

::: proof
$\Omega \setminus E$ ve $\Omega \setminus M$ kümeleri $\Omega$ içinde yoğundur. @thm:hart-riemann ispatındaki gibi, $f$'yi çıkarılan kümenin her $a$ noktasının yakınında genişletmek yeter.

*Madde 1.* $a \in E$ ve $P(a, (\delta, \ldots, \delta)) \subseteq \Omega$ olsun. Özel değişken olarak $w = z_2$'yi, ötekiler olarak $z' = (z_1, z_3, \ldots, z_n)$'yi kullanın. $D$, $\lvert z_1 \rvert < \delta$ ve $j \ge 3$ için $\lvert z_j - a_j \rvert < \delta$ olan bütün $z'$'lerin polidiski olsun ve $D_0$, $D$'nin $z_1 \ne 0$ olan kısmı olsun. $b = 0$ ve $R = \delta$ ile @thm:hart-figure teoreminin $H$ kümesi, $z_1 \ne 0$ ya da $w \ne 0$ olan noktalardan oluşur. Bu, $E$'si çıkarılmış polidisktir. Demek ki $f$ polidiske genişler.

*Madde 2.* @def:hsev-submanifold gereğince $a \in M$ yakınında, $M$'nin $k \le n - 2$ ile $\zeta_{k+1} = \cdots = \zeta_n = 0$ olarak verildiği holomorf koordinatlar vardır. Yeniden numaralamadan sonra $M$, $\zeta_1 = \zeta_2 = 0$ kümesi içindedir. Madde 1 gereğince $f$'nin bu daha büyük kümenin tümleyenine kısıtlaması $a$'nın bir komşuluğuna genişler. Genişleme yoğun bir küme üzerinde $f$ ile uyuşur ve ikisi de $M$ dışında süreklidir. Demek ki $M$ dışında uyuşurlar.
:::

Bir nokta $k = 0$ durumudur, dolayısıyla bu, @cor:hart-isolated sonucunun 2 numaralı maddesini içerir. Bir denklem için önerme, $\frac1z$ nedeniyle, yanlıştır.

::: check chk:hart-removable
1. $\{ (z, w) \in B_2 : z w \ne 0 \}$ bağlantılı mıdır?
2. $f$, $\Omega$ üzerinde sürekli ve $\{ g = 0 \}$ dışında holomorf olsun; burada $g$, @thm:hart-riemann içindeki gibidir. $f$, $\Omega$ üzerinde holomorf mudur?
3. $z$'si gerçek olan bütün $(z, w)$'lerin kümesinin $\mathbb{C}^2$ içindeki gerçek boyutu 3'tür. Tümleyen üzerinde, genişlemeyen sınırlı bir holomorf fonksiyon verin. @thm:hart-riemann ispatının hangi adımı geçersizdir?
:::
