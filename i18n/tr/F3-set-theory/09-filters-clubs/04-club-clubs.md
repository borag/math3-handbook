---
title: Kapalı sınırsız kümeler
source: content/F3-set-theory/09-filters-clubs/04-club-clubs.md
source_hash: "02970c44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\omega$ üzerinde sonlu tümleyenli kümeler doğal büyük kümelerdir. $\omega_1$ üzerinde daha fazla doğal aday vardır. $\omega_1$'in sayılabilir bir alt kümesi, @prop:wo-sup ve @prop:cho-countable-union gereğince sınırlıdır. Bu yüzden tümleyeni sayılabilir olan kümeler, her kuyruğu içeren bir filtre oluşturur. Ama $\omega_1$'in sıralaması daha ince bir kavram verir. Bölümün geri kalanı bu kavramı işler. Bu kısımda ve sonraki üç kısımda $\kappa$, düzenli bir sayılamaz kardinaldir (@def:cof-regular) ve $\kappa = \omega_1$ diye düşünebilirsiniz. Her ardıl kardinal @thm:cof-successor-regular gereğince düzenlidir, bu yüzden $\omega_1$ ve $\omega_2$ birer örnektir.

::: definition def:club-club (Club)
$C \subseteq \kappa$ olsun. $\sup(C \cap \alpha) = \alpha$ olan her limit ordinal $\alpha < \kappa$ için $\alpha \in C$ ise $C$ kümesi $\kappa$ içinde *kapalıdır*. Her $\beta < \kappa$ için $\gamma \ge \beta$ olan bir $\gamma \in C$ varsa $C$ kümesi $\kappa$ içinde *sınırsızdır*. $\kappa$ içinde bir **club**, $\kappa$'nın kapalı sınırsız bir alt kümesidir.
:::

::: lean def:club-club
:::

Bir $C$ kümesi ancak ve ancak $\sup X < \kappa$ olan her boş olmayan $X \subseteq C$ için $\sup X \in C$ ise kapalıdır. $X$'in en büyük bir elemanı varsa $\sup X$ o elemandır. Yoksa $\alpha = \sup X$ bir limit ordinaldir ve $\sup (C \cap \alpha) = \alpha$ olur. Yani $C$'nin noktalarından oluşan her artan dizinin limiti, $\kappa$'nın altındaysa, $C$ içindedir. @fig:club-club, $\omega_1$ içinde bir club gösteriyor.

::: figure fig:club-club {fig=f3-club-club width=0.9}
$\omega_1$ içinde bir club, $\omega_1$'e kadar çıkan bir doğru üzerinde çizilmiştir. Club'ın noktalarından oluşan renkli her artan dizinin supremumu, dolu bir halkada, club içindedir. İçi boş noktalar olarak çizilen ardıl ordinaller, kapalı olmayan sınırsız bir küme oluşturur.
:::

*$\omega_1$ içinde örnekler.* $\omega_1$ kümesi bir club'dır ve her $\{\alpha : \beta < \alpha < \omega_1\}$ kuyruğu da öyledir. Sayılabilir limit ordinaller bir club oluşturur: limit ordinallerin supremumu bir limit ordinaldir ve $\beta + \omega$, $\beta$'nın üstünde bir limittir. Ardıl ordinaller kapalı olmayan sınırsız bir küme oluşturur: $\omega$, altındaki ardılların supremumudur. Sayılabilir bir küme sınırlı olduğu için club değildir. $\omega + 1 = \{0, 1, \dots, \omega\}$ kümesi kapalıdır ama sınırlıdır.

Sonraki teorem ana araçtır. $\operatorname{cf} \kappa > \omega$ olmasını ister. $\kappa$'yı düzenli ve sayılamaz almamızın nedeni budur.

::: theorem thm:club-club-filter (Club filtresi)
$\kappa$ düzenli bir sayılamaz kardinal olsun.

1. $\kappa$ içinde $\kappa$'dan az sayıda club'ın kesişimi bir club'dır.
2. Bir club içeren $A \subseteq \kappa$ kümeleri $\kappa$ üzerinde bir filtre oluşturur, buna *club filtresi* denir. Bu filtre, elemanlarından $\kappa$'dan az sayıda olan her ailenin kesişimini içerir ve hiçbir sınırlı küme içermez.
:::

::: proof
*Madde 1.* $\lambda < \kappa$ olsun ve her $\xi < \lambda$ için $C_\xi$ bir club olsun, kesişimleri $C$ olsun. $\sup(C \cap \alpha) = \alpha$ olan bir limit $\alpha < \kappa$ alalım. Her $\xi$ için $C_\xi \cap \alpha \supseteq C \cap \alpha$ olduğundan $\sup (C_\xi \cap \alpha) = \alpha$ ve $\alpha \in C_\xi$ olur. Yani $C$ kapalıdır.

Sınırsızlık için $\beta < \kappa$ olsun. $\kappa$'nın altında $\beta_0 < \beta_1 < \dots$ dizisini kuralım. $\beta_0 = \beta$ olsun. $\beta_n$ verilince her $\xi < \lambda$ için $\gamma_{n, \xi}$, $C_\xi$'nin $\beta_n$'nin üstündeki en küçük elemanı olsun ve $\beta_{n+1} = \sup_{\xi < \lambda} (\gamma_{n, \xi} + 1)$ olsun. Bu, $\kappa$'nın altındaki $\lambda < \kappa$ tane ordinalin supremumudur. $\kappa$ düzenli olduğu için $\beta_{n+1} < \kappa$ olur. $\alpha = \sup_n \beta_n$ olsun. $\operatorname{cf} \kappa > \omega$ olduğundan $\alpha < \kappa$ ve $\alpha$ bir limit ordinaldir. Her $\xi$ için $C_\xi$'nin $\gamma_{n, \xi}$ noktaları $\beta_n < \gamma_{n, \xi} < \beta_{n+1} < \alpha$ koşulunu sağlar. Böylece $\sup (C_\xi \cap \alpha) = \alpha$ ve $\alpha \in C_\xi$ olur. Demek ki $\alpha \in C$ ve $\alpha > \beta$.

*Madde 2.* $\kappa$ kümesi bir club'dır. Bir club sınırsız, dolayısıyla boş olmadığı için boş küme hiçbir club içermez. Bir club içeren kümenin üst kümesi de o club'ı içerir. $\xi < \lambda < \kappa$ için $A_\xi \supseteq C_\xi$ ise $\bigcap_\xi A_\xi$, madde 1 gereğince $\bigcap_\xi C_\xi$ club'ını içerir. Sınırlı bir küme sınırsız bir küme içermez, bu yüzden hiçbir club içermez.
:::

::: lean thm:club-club-filter
:::

$\kappa = \omega_1$ için club filtresi sayılabilir kesişimler altında kapalıdır ve hiçbir sayılabilir küme içermez. Kısım 9.7, bunun bir ultrafiltre olmadığını gösterir. Normal fonksiyonlar çok sayıda club verir. Bölüm 4 onları bütün ordinaller üzerinde tanımladı (@def:tfr-normal). Burada, kesin artan olan ve her limit $\alpha < \kappa$ için $f(\alpha) = \sup_{\beta < \alpha} f(\beta)$ koşulunu sağlayan bir $f : \kappa \to \kappa$ fonksiyonuna *normal* diyoruz. Bölüm 4'te olduğu gibi her $\beta$ için $f(\beta) \ge \beta$ olur (@lem:wo-increasing).

::: proposition prop:club-fixed-points (Normal fonksiyonlardan club'lar)
$\kappa$ düzenli bir sayılamaz kardinal olsun ve $f : \kappa \to \kappa$ normal olsun. O zaman $f$'nin görüntü kümesi ve $f$'nin sabit noktalarının kümesi olan $\{\alpha < \kappa : f(\alpha) = \alpha\}$, $\kappa$ içinde club'lardır.
:::

::: proof
*Görüntü kümesi.* $f(\beta) \ge \beta$ olduğundan sınırsızdır. $\sup(\operatorname{ran} f \cap \alpha) = \alpha$ olan bir limit $\alpha < \kappa$ alalım. $\{\beta : f(\beta) < \alpha\}$ kümesi $\kappa$'nın bir başlangıç dilimidir, dolayısıyla bir $\delta$ ordinalidir ve $0 < \delta \le \alpha$ olur. $\delta = \gamma + 1$ ise $f(\gamma)$, $\operatorname{ran} f \cap \alpha$ kümesinin en büyük elemanıdır ve supremum $f(\gamma) < \alpha$ olur. Demek ki $\delta$ bir limittir ve $f(\delta) = \sup_{\beta < \delta} f(\beta) = \sup(\operatorname{ran} f \cap \alpha) = \alpha$ olur.

*Sabit noktalar.* $D$ sabit noktaların kümesi olsun ve $\sup(D \cap \alpha) = \alpha$ olan bir limit $\alpha < \kappa$ alalım. $f$ artan olduğundan ve $D \cap \alpha$, $\alpha$ içinde kofinal olduğundan $f(\alpha) = \sup_{\beta < \alpha} f(\beta) = \sup_{\beta \in D \cap \alpha} f(\beta) = \sup (D \cap \alpha) = \alpha$ olur. Yani $D$ kapalıdır. Sınırsızlık için $\beta < \kappa$ olsun, $\beta_0 = \beta + 1$ ve $\beta_{n+1} = f(\beta_n)$ alalım. Dizi azalmaz ve $\operatorname{cf} \kappa > \omega$ olduğundan $\alpha = \sup_n \beta_n < \kappa$ olur. Dizi bir $n$'den sonra sabitse $\alpha = \beta_n$ bir sabit noktadır. Değilse $\alpha$ bir limittir ve $f(\alpha) = \sup_n f(\beta_n) = \sup_n \beta_{n+1} = \alpha$ olur. İki durumda da $\alpha > \beta$.
:::

::: lean prop:club-fixed-points
:::

İkinci yarı, @thm:tfr-fixed-point teoreminin $\kappa$ içindeki hâlidir. Örneğin $\alpha \mapsto \omega^\alpha$, @prop:oar-exp-laws gereğince normaldir ve $\omega_1$'i $\omega_1$'e gönderir. Bu yüzden $\omega_1$'in altındaki epsilon sayıları $\omega_1$ içinde bir club oluşturur. $\alpha \mapsto \omega \cdot \alpha$ dönüşümü de normaldir ve görüntü kümesi, $0$ ile sayılabilir limit ordinallerdir.

::: check chk:club-clubs
1. Bu kümelerden hangileri $\omega_1$ içinde club'dır? (a) $\{\omega \cdot \alpha : \alpha < \omega_1\}$. (b) $\{\alpha + 1 : \alpha < \omega_1\}$. (c) $\{\alpha : \omega^2 < \alpha < \omega_1\}$. (d) Limit ordinallerin bir limiti olan sayılabilir $\alpha$'ların kümesi.
2. $\omega_1$'in sayılabilir bir alt kümesi neden sınırlıdır?
3. @thm:club-club-filter teoreminin ispatı $\kappa$'nın düzenli olmasını nerede, $\operatorname{cf} \kappa > \omega$ olmasını nerede kullanır?
:::
