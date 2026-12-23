---
title: "Noktalarda patlatılmış düzlem üzerindeki eğriler"
source: content/G7-algebraic-varieties/09-blowing-up/08-blw-classes.md
source_hash: "ac8c9a83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir eğrinin sınıfı

$p_1, \dots, p_r$, $\mathbb{P}^2$'nin farklı noktaları olsun ve $\sigma : S \to \mathbb{P}^2$, istisnai eğrileri $E_1, \dots, E_r$ olan, bu noktalardaki patlatma olsun. $S$ üzerindeki indirgenemez bir eğri, $E_i$'lerden biridir ya da indirgenemez bir düzlem eğrisinin öz dönüşüğüdür. Düzlem eğrilerinde olduğu gibi katlılıklara izin veririz. Demek ki *$S$ üzerinde bir eğri*, hepsi birden $0$ olmayan $\ge 0$ katsayılarla indirgenemez eğrilerin sonlu bir toplamıdır. Bir $F$ formunun öz dönüşüğü, indirgenemez çarpanlarının, her biri ortaya çıktığı kadar alınan, öz dönüşüklerinin toplamıdır.

::: definition def:blw-class (Bir eğrinin sınıfı) {lean="none: Mathlib has no strict transforms of plane curves on a blown-up plane, so their classes in Z^(r + 1) have no statement there"}
$F$, derecesi $d$ ve katlılıkları $m_i = m_{p_i}(F)$ olan bir düzlem eğrisi olsun. $F$'nin öz dönüşüğü için **patlatılmış düzlem üzerinde sınıf** (class on a blown-up plane) $(d; m_1, \dots, m_r) \in \mathbb{Z}^{r + 1}$'dir. $E_i$'nin sınıfı, $i$ yerinde $-1$ olmak üzere, $(0; 0, \dots, -1, \dots, 0)$'dır. Eğrilerin bir toplamının sınıfı, sınıfların toplamıdır. İki sınıf için şöyle koyarız:
$$ (d; m_1, \dots, m_r) \cdot (d'; m_1', \dots, m_r') = dd' - \sum_{i = 1}^r m_im_i' . $$ {#eq:blw-form}
Bir eğrinin *öz kesişim sayısı*, eğrinin sınıfının kendisiyle bu çarpımının değeridir.
:::

Bunlar birbiriyle uyuşur, çünkü formların bir çarpımında dereceler ve katlılıklar toplanır. $E_i$'nin sınıfı, toplam dönüşüğün basit bir sınıfı olacak biçimde seçilmiştir. Toplam dönüşük $E_i$'yi $m_i$ katlılığıyla içerir (@exr:blw-total), dolayısıyla sınıfı şudur:
$$ (d; m_1, \dots, m_r) + \sum_i m_i(0; 0, \dots, -1, \dots, 0) = (d; 0, \dots, 0) . $$ {#eq:blw-total-class}

$S$'nin her $q$ noktasının yakınında, $S$ üzerindeki bir $C$ eğrisinin, bir düzlemin yerel koordinatlarında bir $f$ denklemi vardır (@cor:blw-smooth-surface). $q$ yakınındaki denklemleri $f$ ve $g$ olan iki $C$ ve $D$ eğrisi için, düzlemdeki gibi, $i_q(C, D) = \dim_k \mathcal{O}_{S, q}/(f, g)$ koyarız.

::: theorem thm:blw-classes (Ortak noktalar ve sınıflar) {lean="none: Mathlib has no curves on a blown-up plane with their intersection numbers, so the formula with the classes has no statement there"}
$C$ ve $D$, $S$ üzerinde ortak bileşeni olmayan eğriler olsun. O zaman
$$ \sum_{q \in S}i_q(C, D) = [C] \cdot [D] , $$ {#eq:blw-classes}
olur; burada $[C]$ ve $[D]$ sınıflardır. Özel olarak $[C] \cdot [D] \ge 0$'dır ve ancak ve ancak $C$ ve $D$ ayrıksa $0$'dır.
:::

::: proof
İki taraf da $C$'ye ve $D$'ye göre toplamsaldır (@thm:bzt-rules). Demek ki $C$ ve $D$ indirgenemez olsun.

*İki öz dönüşük.* $C$ ve $D$, dereceleri $d$ ve $d'$ olan $F$ ve $G$ formlarından gelsin. $E_i$ eğrilerinin dışında $\sigma$ dönüşümü bir izomorfizmadır. @eq:blw-noether-step gereğince $i_q(C, D)$'nin $q \in E_i$ üzerinden toplamı $i_{p_i}(F, G) - m_im_i'$'dür. Bu, $m_i$ ya da $m_i'$, $0$ ise de geçerlidir. Bézout teoremi (@thm:bzt-bezout) şunu verir:
$$ \sum_{q \in S}i_q(C, D) = \sum_{p \in \mathbb{P}^2}i_p(F, G) - \sum_i m_im_i' = dd' - \sum_i m_im_i' . $$

*Bir öz dönüşük ve $E_i$.* Sınıfların çarpımı $m_i$'dir. $m_i = 0$ ise eğriler ayrıktır. Değilse $p_i$'yi, $x = 0$, $F$'nin bir teğet doğrusu olmayacak biçimdeki koordinatların orijini olarak alırız. Birinci haritada $E_i$'nin denklemi $x = 0$'dır. @lem:blw-ring gereğince $\dim \mathcal{O}_q/x\mathcal{O}_q$ sayılarının toplamı $\dim \mathcal{O}_1/x\mathcal{O}_1 = m_i$'dir.

*İki istisnai eğri.* $i \ne j$ olan $E_i$ ve $E_j$ ayrıktır ve sınıflarının çarpımı $0$'dır.
:::

## Negatif eğriler

$E_i$ eğrisinin öz kesişim sayısı $-1$'dir.

::: corollary cor:blw-negative (Hareket edemeyen eğriler) {lean="none: Mathlib has no curves on a blown-up plane with their classes, so this corollary has no statement there"}
$C$, $S$ üzerinde $[C] \cdot [C] < 0$ olan indirgenemez bir eğri olsun. O zaman $C$, $S$ üzerinde sınıfı $[C]$ olan biricik eğridir.
:::

::: proof
$D$, $[D] = [C]$ olan bir eğri olsun. O zaman $[C] \cdot [D] < 0$'dır, dolayısıyla $C$ ve $D$'nin ortak bir bileşeni vardır ve bu $C$'dir. O hâlde $D = C + D'$'dür; burada $D'$, $0$'dır ya da sınıfı $0$ olan bir eğridir. Derecesi $0$ olan bir eğri, sınıfı $(0; -n_1, \dots, -n_r)$ olan bir $\sum n_iE_i$ toplamıdır. Demek ki $D' = 0$'dır.
:::

::: example ex:blw-hexagon (Altıgen)
@prop:blw-cremona önermesindeki gibi üç koordinat noktasını patlatın. $x = 0$ doğrusu $p_2$ ve $p_3$'ten geçer, dolayısıyla $L_1$'in sınıfı $(1; 0, 1, 1)$'dir. Aynı yolla $L_2$'ninki $(1; 1, 0, 1)$, $L_3$'ünki $(1; 1, 1, 0)$'dır. @fig:blw-cremona içindeki altıgenin altı kenarının hepsinin öz kesişim sayısı $-1$'dir. İki farklı kenarın çarpımı komşular için $1$'dir, örneğin $L_1 \cdot E_2 = 1$; değilse $0$'dır, örneğin $L_1 \cdot L_2 = 1 - 1 = 0$.
:::

Düzlemin, hiçbir üçü bir doğru üzerinde olmayan ve hepsi birden bir konik üzerinde olmayan altı noktasını alın. Bunlar, sayısı $-1$ olan $27$ eğri verir: $6$ tane $E_i$ eğrisi, noktalardan ikisinden geçen $15$ doğru ve beşinden geçen $6$ konik. Bölüm 11'de bunlar bir kübik yüzey üzerindeki $27$ doğru olur.

## Eğrilerin ötesinde

Bir yüzey bütün bir eğri boyunca tekil olabilir, dolayısıyla noktaların patlatılması onun çözülmesi için yetmez. Pürüzsüz bir alt varyete boyunca da patlatma yapılabilir. Hironaka'nın teoremi [@hironaka1964] bütün boyutlarda geçerlidir. $X$, karakteristiği $0$ olan bir cisim üzerinde indirgenemez bir projektif varyete olsun. O zaman pürüzsüz bir projektif $X'$ varyetesi ve $X$'in pürüzsüz noktaları üzerinde bir izomorfizma olan birasyonel bir $X' \to X$ morfizması vardır. Bu morfizma, pürüzsüz alt varyeteler boyunca patlatmaların bir bileşkesidir. Bu teoremi ne ispatlıyor ne de kullanıyoruz.

::: check chk:blw-classes
1. Düğümlü bir kübiğin düğümünü patlatırsak, öz dönüşüğünün öz kesişim sayısını hesaplayın.
2. $r = 1$ olsun. $p_1$'den geçen doğruların $S$ üzerinde, öz kesişim sayısı $0$ olan ayrık eğriler verdiğini gösterin.
3. İki konik aynı dört $p_1, \dots, p_4$ noktasından geçiyor ve bu noktaları patlatıyoruz. Öz dönüşüklerin kaç ortak noktası vardır?
:::
