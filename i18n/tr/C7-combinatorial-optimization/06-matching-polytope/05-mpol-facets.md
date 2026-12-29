---
title: "Hiçbir eşitsizlik gereksiz değildir"
source: content/C7-combinatorial-optimization/06-matching-polytope/05-mpol-facets.md
source_hash: "4c834fbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı oyuncu artık her çifti oluşturabilir, yani çizge $K_6$'dır. $5 \cdot 3 \cdot 1 = 15$ mükemmel eşleme vardır. Bunların kaçında 12 çifti yoktur? 12 çifti bunların üçündedir; öbür dört oyuncuyu eşleştirmenin her yolu için bir tane. Demek ki 12 eşlemede o çift yoktur. Kaçının $\{1, 2, 3\}$ ile $\{4, 5, 6\}$ arasında tam olarak bir ayrıtı vardır? Bu ayrıtı $3 \cdot 3 = 9$ yolla seçin; o zaman öbür iki ayrıt bellidir. Öbür altı eşlemenin böyle üç ayrıtı vardır.

Demek ki $x_{12} \ge 0$ eşitsizliği $\operatorname{PM}(K_6)$'nın 12 köşesinde, $\{1, 2, 3\}$'ün tek pariteli kesim eşitsizliği ise 9 köşesinde sıkıdır. Bu yüzler faset olacak kadar büyük mü? Önce politopun boyutuna ihtiyacımız var.

::: proposition prop:mpol-dimension (Boyut) {lean="none: Mathlib has no polytopes of matchings"}
$n \ge 4$ çift olsun. O zaman $\dim \operatorname{PM}(K_n) = \binom n2 - n$'dir.
:::

::: proof
Her ayrıta $x_e = \frac{1}{n-1}$ koyun. Her köşenin toplamı 1'dir ve $x_e > 0$'dır. $3 \le \lvert U \rvert \le n - 3$ olan bir kesimin en az $3(n-3)$ ayrıtı vardır. Böyle bir küme yalnızca $n \ge 6$ için vardır ve o zaman $3(n - 3) > n - 1$'dir. Demek ki @thm:mpol-edmonds gereğince $x$, $\operatorname{PM}(K_n)$'dedir ve bütün bu eşitsizlikler $x$'te kesindir. Bütün noktalarda sıkı olan kısıtlar yalnızca çizgenin köşelerinin denklemleridir.

Bunlar bağımsızdır. Bütün $x \in \mathbb{R}^E$ için $\sum_v \alpha_v x(\delta(v)) = 0$ olsun. $uv$ ayrıtının katsayısı $\alpha_u + \alpha_v = 0$'dır. Üç $u, v, w$ köşesi için $\alpha_u = -\alpha_v = \alpha_w = -\alpha_u$ elde ederiz, bu yüzden bütün sayılar 0'dır. Rank $n$'dir ve @lem:pldy-dimension iddiayı verir.
:::

$K_4$ için boyut $6 - 4 = 2$'dir; bu, @ex:mpol-k4 içindeki üçgendir. $K_6$ için $15 - 6 = 9$'dur.

## Tam çizgenin fasetleri

::: theorem thm:mpol-facets (Mükemmel eşleme politopunun fasetleri) {lean="none: Mathlib has no polytopes of matchings"}
$n \ge 6$ çift olsun. $\operatorname{PM}(K_n)$'nin fasetleri şu yüzlerdir:

1. $x_e = 0$, her $e$ ayrıtı için bir tane;
2. $x(\delta(U)) = 1$, her birinin köşe sayısı tek ve en az üç olan kümelerden oluşan her $\{U, V \setminus U\}$ çifti için bir tane.

Bütün bu fasetler farklıdır. Sayıları $\binom n2 + 2^{n-2} - n$'dir.
:::

::: proof
@thm:mpol-edmonds gereğince denklemler ve iki listenin eşitsizlikleri $\operatorname{PM}(K_n)$'yi betimler. Demek ki her faset bu eşitsizliklerden biriyle verilir (@thm:pldy-facets, afin örtünün koordinatlarında kullanılarak). Her birinin bir faset verdiğini ve hiçbir ikisinin aynısını vermediğini göstermeliyiz.

$r$ bu eşitsizliklerden biri ve $F$ onun yüzü olsun. İki iddiayı ispatlıyoruz.

*İddia 1: $n$ denklem ve $r$'nin denklemi bağımsızdır.* Köşelerin katsayıları $\alpha_v$, $r$'ninki $\beta$ olan bir bileşim 0 olsun. $r$, $x_{ab} \ge 0$ ise $ab$ dışındaki ayrıtlara bakın. $a$ ve $b$'den başka en az üç köşe vardır ve önceki gibi bunların bütün $\alpha_v$'leri 0'dır. O zaman üçüncü bir köşeye giden bir ayrıt nedeniyle $\alpha_a = \alpha_b = 0$ ve $\beta = 0$ olur. $r$, $U$'nun kesimine aitse $U$'nun içindeki ayrıtlara bakın. $\lvert U \rvert \ge 3$ olduğundan $v \in U$ olan bütün $\alpha_v$'ler 0'dır. Aynısı $V \setminus U$ için de geçerlidir, bu yüzden $\beta = 0$'dır.

*İddia 2: listelerin başka her $s$ eşitsizliği için, $F$ üzerinde olan ve $s$'yi kesin olarak sağlayan bir mükemmel eşleme vardır.* O zaman $F$ üzerindeki bütün mükemmel eşlemelerin ortalaması, bütün öbür eşitsizlikleri kesin olarak sağlar. Demek ki $F$ üzerinde yalnızca denklemler ve $r$ her zaman sıkıdır. İddia 1 ve @lem:pldy-dimension gereğince $F$'nin boyutu $\binom n2 - n - 1$'dir ve $F$ bir fasettir. Ayrıca $s$'nin yüzünün $r$'ninkinden farklı olduğu da çıkar.

Önce $r$, $x_{ab} \ge 0$ olsun. $ab$'yi içermeyen mükemmel eşlemelere ihtiyacımız var.

- *$s$, $x_f \ge 0$ ise.* $f$'nin eşlemede olmasını istiyoruz. $f$'nin bir ucu $a$ ya da $b$ ise $f$'yi içeren her mükemmel eşleme işimizi görür. Değilse $a$, $b$ ve $f$'nin uçlarından başka en az iki köşe kalır. $a$'yı bunlardan biriyle birleştirin ve geri kalanı serbestçe seçin.
- *$s$, $W$'nin kesimi ise.* $\delta(W)$'de üç ayrıt istiyoruz. Gerekirse $W$'nin yerine tümleyenini alın, öyle ki $a \in W$ olsun. $a$'yı $W$'nin dışında, $b$ olmayan bir köşeyle birleştirin ve $\delta(W)$'de iki ayrıt daha seçin, öyle ki üçü ayrık olsun. Her tarafta çift sayıda köşe kalır. Onları tarafların içinde eşleştirin.

Şimdi $r$, $U$'nun kesimi olsun. $\delta(U)$'da tam olarak bir ayrıtı olan mükemmel eşlemelere ihtiyacımız var.

- *$s$, $x_f \ge 0$ ise.* $f \in \delta(U)$ ise $f$'yi alın ve geri kalanı tarafların içinde eşleştirin. $f$ taraflardan birinin içindeyse bu tarafın üçüncü bir köşesi vardır. Onu öbür tarafla birleştirin, $f$'yi alın ve geri kalanı tarafların içinde eşleştirin.
- *$s$, $W$'nin kesimi ise.* $\delta(W)$'de üç ayrıt istiyoruz. $U$ ve $W$ kümeleri $V$'yi dört parçaya böler. $a, b, c, d$; $U \cap W$, $U \setminus W$, $W \setminus U$ ve kalanın büyüklükleri olsun. $a + b$, $a + c$ ve $c + d$ tek sayı olduğundan $a$ ile $d$'nin paritesi aynıdır, $b$ ile $c$'nin paritesi de öbürüdür. Gerekirse $W$'nin yerine tümleyenini koyun, öyle ki $a$ ve $d$ tek sayı olsun. $W \ne U$ olduğundan $b$ ve $c$ sayılarından en az biri 0 değildir. Gerekirse iki kümenin de yerine tümleyenlerini koyun, öyle ki $b \ge 2$ olsun. Bir ayrıtı uçlarının parçalarıyla adlandırıyoruz. $a \ge 3$ ise iki $ab$ ayrıtı ve bir $ad$ ayrıtı alın. $a = 1$ ise $c \ge 2$'dir, çünkü $\lvert W \rvert = a + c \ge 3$'tür. $ab$, $bc$, $cd$ türlerinin her birinden bir ayrıt alın. İki durumda da üç ayrıt $\delta(W)$'dedir ve tam olarak biri $\delta(U)$'dadır. Her parçada çift sayıda köşe kalır. Onları parçaların içinde eşleştirin.

*Sayım.* Köşe sayısı tek olan $2^{n-1}$ küme, dolayısıyla böyle bir küme ile tümleyeninden oluşan $2^{n-2}$ çift vardır. Tek bir köşe içeren $n$ çift, denklemlerdir.
:::

::: example ex:mpol-k6 (Altı köşe)
$n = 6$ için teorem $15 + 10 = 25$ faset verir. `matchpoly` paketi 15 mükemmel eşlemenin listesini yapar ve her eşitsizliğin yüzünün boyutunu hesaplar. 15 ayrıtın her biri 12 köşeli ve boyutu 8 olan bir yüz verir. $3 + 3$ biçimindeki 10 bölünüşün her biri 9 köşeli ve boyutu 8 olan bir yüz verir. @fig:mpol-k6 iki türü de gösteriyor. Fasetlerin sayısı hızla büyür: $n = 20$ için 262 314'tür. Bu, problemi zor yapmaz. Bölüm 5 onu bu liste olmadan çözer ve Kısım 6.7 ihlal edilen bir eşitsizliği liste olmadan bulur.
:::

::: figure fig:mpol-k6 {fig=c7-mpol-k6 width=0.95}
$K_6$'nın iki tür faseti. Sol: noktalı ayrıtı içermeyen bir eşleme; bu ayrıtın fasetindeki 12 eşlemeden biri. Orta: kesikli çizgiden tam olarak bir ayrıtı geçen bir eşleme; bu kesimin fasetindeki 9 eşlemeden biri. Sağ: çizgiden üç ayrıtı geçen bir eşleme. Bu fasetin üzerinde değildir.
:::

$n = 4$ için ikinci türden kesim yoktur. $\operatorname{PM}(K_4)$ üçgeninde $x_{12} = x_{34}$'tür, bu yüzden 12 ve 34 ayrıtları aynı faseti verir. Altı değil üç faset vardır.

## Bir çizgenin eşleme politopu

Tam olmayan bir çizge için eşitsizliklerin bazıları gereksizdir. Bir üçgende $x_1 + x_2 \le 1$ eşitsizliği, $x_1 + x_2 + x_3 \le 1$ ve $x_3 \ge 0$'dan çıkar. Eşleme politopu için kesin bir cevap vardır. Boyutu tamdır, yani $\lvert E \rvert$'dir, çünkü 0'ı ve bütün birim vektörleri içerir. Demek ki her faset, bir çarpan farkıyla, tek bir eşitsizliğe aittir.

::: theorem thm:mpol-general-facets (Pulleyblank ve Edmonds) {lean="none: Mathlib has no polytopes of matchings"}
$G$ ilmeği ve paralel ayrıtı olmayan bir çizge olsun. $\operatorname{M}(G)$'nin fasetlerini şunlar tanımlar:

1. her $e$ ayrıtı için $x_e \ge 0$;
2. en az üç komşusu olan ya da birbirine komşu olmayan tam olarak iki komşusu olan her $v$ köşesi için $x(\delta(v)) \le 1$ ve $G$'nin bir bileşeni olan her $e$ ayrıtı için $x_e \le 1$;
3. $\lvert U \rvert \ge 3$ olan ve $G[U]$'su [[factor-critical-graph|faktör-kritik]] (@def:gmat-factor-critical) olup herhangi bir köşe silindiğinde bağlantılı kalan her $U$ kümesi için $x(E[U]) \le \frac12 (\lvert U \rvert - 1)$.
:::

Sonuç [@pulleyblankedmonds1974] makalesindendir. @exr:mpol-general-facets alıştırmasında teoremi adım adım ispatlayacaksınız. Onu başka hiçbir yerde kullanmıyoruz.

::: check chk:mpol-facets
1. $K_8$'in kaç mükemmel eşlemesi $x_{12} = 0$ fasetinin üzerindedir?
2. İspatta $K_6$'nın köşelerini $U = \{1, 2, 3\}$ ve $W = \{1, 4, 5\}$ böler. Parçaları ve $\delta(U)$'da bir, $\delta(W)$'de üç ayrıtı olan bir mükemmel eşleme bulun.
3. Ayrıtları 12 ve 23 olan bir yolun eşleme politopunun hangi fasetleri vardır?
4. $\operatorname{PM}(K_2)$ neden @prop:mpol-dimension için bir istisnadır?
:::
