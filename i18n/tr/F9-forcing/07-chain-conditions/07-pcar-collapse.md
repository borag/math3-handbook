---
title: Kardinalleri çökertmek
source: content/F9-forcing/07-chain-conditions/07-pcar-collapse.md
source_hash: "ed5c3bdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar bir kardinalin kaybolması bir kazaydı. Şimdi kardinalleri bilerek kaldırıyoruz ve tam olarak hangilerinin kalktığını bilmek istiyoruz.

## Bir kardinal

::: definition def:pcar-collapse (λ'nın κ'ya çökertilmesi)
$\kappa$ düzenli bir sonsuz kardinal, $\lambda > \kappa$ da bir kardinal olsun. $\lambda$ ve $\kappa$ için **çökerten kısmi sıralı küme** (collapsing poset) $\operatorname{Fn}(\kappa, \lambda, \kappa)$ kümesidir: koşulları, $\kappa$'nın bir parçasından $\lambda$'ya giden ve $\kappa$'dan az elemanı olan fonksiyonlardır.
:::

::: proposition prop:pcar-collapse (Çökertmenin kaldırdıkları)
$\kappa < \lambda$, $M$'nin sonsuz kardinalleri olsun ve $\kappa$, $M$'de düzenli olsun. $\rho$, $M$'de hesaplanan $\lambda^{<\kappa}$ kardinali olsun. $G$, $\operatorname{Fn}(\kappa, \lambda, \kappa)^M$ üzerinde, $M$'ye göre jenerik olsun. O zaman $M[G]$'nin kardinalleri tam olarak $M$'nin $\mu \le \kappa$ veya $\mu > \rho$ koşulunu sağlayan $\mu$ kardinalleridir. $M$'nin her $\mu < \kappa$ kardinali için iki modelde $\mu$'nün alt kümeleri aynıdır.
:::

::: proof
Kısmi sıralı küme @lem:pcar-fn-closed gereğince $\kappa$-kapalıdır. Bu yüzden @thm:pcar-closed son cümleyi verir ve $\kappa$'ya kadar olan kardinallerin, $\kappa$ dâhil, korunduğunu gösterir.

Koşulları $M$'de sayalım. $\kappa$ düzenli olduğundan, bir koşulun tanım kümesi bir $\beta < \kappa$ ordinalinin alt kümesidir. Bu yüzden en çok $\kappa \cdot (\lambda + 1)^{<\kappa} = \rho$ koşul vardır. @prop:pcar-small gereğince kısmi sıralı küme $\rho^+$-cc'yi sağlar ve @thm:pcar-cc gereğince $\rho$'nun üstündeki bütün kardinaller korunur.

$\mu < \kappa$, $M$'nin bir kardinali, $s: \mu \to \lambda$ da $M$'de bir fonksiyon olsun. $p$ bir koşul olsun. Tanım kümesi $\kappa$ içinde bir $\gamma$ ile sınırlıdır, dolayısıyla $p \cup \{(\gamma + \xi, s(\xi)) : \xi < \mu\}$ bir koşuldur. O hâlde jeneriklik gereğince öyle bir $\gamma < \kappa$ vardır ki $g(\gamma + \xi) = s(\xi)$ eşitliği bütün $\xi < \mu$ için sağlanır; burada $g = \bigcup G$. Böylece $M[G]$'de $\kappa$ ordinali, $\mu$'den $\lambda$'ya giden ve $M$'de olan bütün fonksiyonların kümesi üzerine örten biçimde gönderilebilir. Bu nedenle $(\lambda^\mu)^M$ ordinalinin büyüklüğü $M[G]$'de en çok $\kappa$'dır. $\rho$ ordinali, $\mu < \kappa$ için bu ordinallerin en küçük üst sınırıdır, dolayısıyla büyüklüğü en çok $\kappa \cdot \kappa = \kappa$'dır. Demek ki $\kappa < \alpha \le \rho$ olan hiçbir $\alpha$ ordinali $M[G]$'nin kardinali değildir.
:::

Demek ki $\lambda$'nın çökertilmesi $\lambda$'yı, $\kappa$ ile $\lambda$ arasındaki bütün kardinalleri ve ayrıca $\lambda^{<\kappa}$'ya kadar olan, o da dâhil, kardinalleri kaldırır. $M$'de GCH doğruysa @prop:cof-gch-powers şunu verir:
$$ \lambda^{<\kappa} = \begin{cases} \lambda & \text{eğer } \operatorname{cf} \lambda \ge \kappa , \\ \lambda^+ & \text{eğer } \operatorname{cf} \lambda < \kappa . \end{cases} $$ {#eq:pcar-gch-collapse}

::: example ex:pcar-collapse-table (GCH altında üç çökertme)
$M$'de GCH doğru olsun.

- $\operatorname{Fn}(\omega_1, \omega_3, \omega_1)$: burada $\operatorname{cf} \omega_3 = \omega_3$, dolayısıyla $\rho = \omega_3$. $\omega_2^M$ ve $\omega_3^M$ kardinalleri gider ve $\omega_4^M$ yeni $\omega_2$ olur.
- $\operatorname{Fn}(\omega, \omega_\omega)$: burada $\kappa = \omega$ ve $\rho = \omega_\omega$. $n \ge 1$ olmak üzere bütün $\omega_n^M$ kardinalleri ve $\omega_\omega^M$ sayılabilir olur. Yeni $\omega_1$, $\omega_{\omega + 1}^M$ kardinalidir.
- $\operatorname{Fn}(\omega_1, \omega_\omega, \omega_1)$: burada $\operatorname{cf} \omega_\omega = \omega < \omega_1$, dolayısıyla $\rho = \omega_{\omega + 1}$. Bu çökertme $\omega_\omega$'nın *ardılını* da kaldırır ve yeni $\omega_2$, $\omega_{\omega + 2}^M$ kardinalidir. Bunun nedeni, $\omega_\omega$ içindeki her sayılabilir dizinin $g$'nin bir parçası olarak ortaya çıkması ve bu dizilerden $\aleph_{\omega + 1}$ tane bulunmasıdır.
:::

## θ'nın altındaki bütün kardinaller

$\kappa$ ile bir $\theta$ kardinali arasındaki bütün kardinalleri çökertip $\theta$'yı koruyabilir miyiz? O zaman $\theta$, $\kappa^+$ olur. $\lambda^{<\kappa} = \lambda$ olmak üzere $\theta = \lambda^+$ ise bunu $\operatorname{Fn}(\kappa, \lambda, \kappa)$ kısmi sıralı kümesi yapar. $\theta$ bir limit kardinal ise $\theta$'nın altında en büyük bir kardinal yoktur ve hepsini aynı anda çökertiriz.

::: definition def:pcar-levy-collapse (Lévy çökertmesi)
$\kappa$ düzenli bir sonsuz kardinal, $\theta > \kappa$ da bir ordinal olsun. $\operatorname{Col}(\kappa, {<}\theta)$ ile gösterilen **Lévy çökertmesi** (Lévy collapse), aşağıdakileri sağlayan bütün $p$ fonksiyonlarının kümesidir:
$$ \operatorname{dom}(p) \subseteq \theta \times \kappa , \qquad |p| < \kappa , \qquad p(\alpha, \xi) < \alpha \text{, şu ikililerin hepsi için: } (\alpha, \xi) \in \operatorname{dom}(p) . $$
Sıralama $p \le q \iff p \supseteq q$ ile verilir.
:::

Bir koşul, her $\alpha < \theta$ için bir satırı ve $\kappa$ sütunu olan bir tabloyu betimler. $\alpha$ satırındaki elemanlar $\alpha$'nın altındaki ordinallerdir. Böylece jenerik fonksiyon, $\alpha$ satırının yerlerini $\alpha$ üzerine örten biçimde gönderir.

::: theorem thm:pcar-levy-collapse (Lévy)
$\kappa$, $M$'nin düzenli bir sonsuz kardinali olsun ve $\theta > \kappa$, $M$'de erişilemez olsun. $\mathbb{P} = \operatorname{Col}(\kappa, {<}\theta)^M$ olsun ve $G$, $\mathbb{P}$ üzerinde, $M$'ye göre jenerik olsun.

1. $M$'de $\mathbb{P}$ kısmi sıralı kümesi $\kappa$-kapalıdır ve $\theta$-cc'yi sağlar.
2. $M[G]$'nin kardinalleri tam olarak $M$'nin $\mu \le \kappa$ veya $\mu \ge \theta$ koşulunu sağlayan $\mu$ kardinalleridir. Dolayısıyla $\theta = \kappa^+$, $M[G]$'de doğrudur.
:::

::: proof
*Madde 1.* $M$'de çalışalım. Kısmi sıralı küme, @lem:pcar-fn-closed için verilen ispat gereğince $\kappa$-kapalıdır: azalan bir dizinin $\kappa$'dan az sayıdaki koşulunun birleşimi bir koşuldur.

$\theta$-cc için $(p_i)_{i < \theta}$ bir koşullar ailesi olsun. $\theta$ kardinali düzenlidir ve $\kappa$'dan büyüktür. $\alpha < \theta$ olsun ve $\nu < \theta$, $|\alpha|, \kappa \le \nu$ olan bir sonsuz kardinal olsun. O zaman $|\alpha|^{<\kappa} \le \nu^\nu = 2^\nu < \theta$ olur, çünkü $\theta$ güçlü limittir (@def:cum-inaccessible). Bu yüzden @thm:pcar-delta-system, büyüklüğü $\theta$ olan öyle bir $K \subseteq \theta$ kümesi verir ki $i \in K$ olan $p_i$ koşullarının tanım kümeleri, kökü $R$ olan bir Δ-sistemi oluşturur. Burada $|R| < \kappa < \theta$. Dolayısıyla öyle bir $\beta < \theta$ ordinali vardır ki $\alpha < \beta$ eşitsizliği bütün $(\alpha, \xi) \in R$ için sağlanır. Her $i \in K$ için $p_i \restriction R$ fonksiyonunun değerleri $\beta$'nın altındadır. Böyle en çok $|\beta|^{|R|} < \theta$ fonksiyon vardır. O hâlde $K$ içinde $p_i \restriction R = p_j \restriction R$ olan $i \ne j$ vardır. O zaman $p_i \cup p_j$ bir koşuldur ve $p_i$ ile $p_j$ bağdaşır.

*Madde 2.* Madde 1, @thm:pcar-closed ve @thm:pcar-cc gereğince, $M$'nin $\kappa$'ya kadar olan ($\kappa$ dâhil) ve $\theta$'dan başlayan kardinalleri $M[G]$'nin kardinalleridir. $\kappa < \alpha < \theta$ ve $g = \bigcup G$ olsun. $\eta < \alpha$ için $D_\eta$, en az bir $\xi < \kappa$ için $p(\alpha, \xi) = \eta$ olan $p$ koşullarının kümesi olsun. Bu küme $M$'dedir ve yoğundur, çünkü her koşulun $\alpha$ satırında $\kappa$'dan az elemanı vardır. Dolayısıyla $\xi \mapsto g(\alpha, \xi)$ her $\eta < \alpha$ değerini alır. Demek ki $M[G]$'de $|\alpha| \le \kappa$ olur ve $\alpha$ orada bir kardinal değildir.
:::

@fig:pcar-levy-collapse kardinallere ne olduğunu gösteriyor.

::: figure fig:pcar-levy-collapse {fig=f9-pcar-levy-collapse width=0.92}
$\kappa = \omega_1$ için Lévy çökertmesi. Üstteki çizgi $M$'nin kardinallerini, alttaki çizgi $M[G]$'nin kardinallerini gösterir. $\omega_1$ ile erişilemez $\theta$'nın kesin olarak arasında kalan bütün kardinaller $\omega_1$'in üzerine düşer: büyüklüğü $\aleph_1$ olan ordinallere dönüşürler. $\theta$ kardinali yeni $\omega_2$'dir.
:::

İspat $\theta$'nın iki özelliğini kullanır: $\theta$ düzenlidir ve $|\alpha|^{<\kappa} < \theta$ eşitsizliği her $\alpha < \theta$ için sağlanır. İkincisinden vazgeçemeyiz. $\lambda < \theta \le \lambda^{<\kappa}$ ise tablonun satırları, @prop:pcar-collapse içinde olduğu gibi, $\theta$'yı çökertir. Erişilemez bir kardinalin var olduğu varsayımı, ZFC tutarlıysa ZFC'de ispatlanamaz (@prop:gchl-inaccessible-strength).

$\kappa$'nın yeni bir alt kümesi, çökertmenin küçük bir parçasından sonra zaten ortaya çıkar. $\kappa < \alpha < \theta$ için $G_\alpha = G \cap \operatorname{Col}(\kappa, {<}\alpha)$ olsun.

::: lemma lem:pcar-levy-parts (κ'nın alt kümeleri erken ortaya çıkar)
$\kappa$, $\theta$ ve $G$, @thm:pcar-levy-collapse içindeki gibi olsun ve $A \in M[G]$, $\kappa$'nın bir alt kümesi olsun. O zaman $\kappa < \alpha < \theta$ ve $A \in M[G_\alpha]$ olan bir $\alpha$ vardır. $M[G]$ modeli, $M[G_\alpha]$'nın, kısmi sıralı kümenin $\alpha$'dan başlayan satırlardan oluşan parçasıyla elde edilen bir jenerik genişlemesidir.
:::

::: proof
$\sigma = \bigcup_{\xi < \kappa} \{\check{\xi}\} \times C_\xi$, $A$ için bir güzel ad olsun. $M$'de her $C_\xi$ antizincirinin büyüklüğü $\theta$'dan küçüktür ve $\theta$ düzenlidir. Bu yüzden bütün $C_\xi$ kümelerinin birleşiminin büyüklüğü $\theta$'dan küçüktür; bu koşullarda geçen bütün satırların kümesi için de aynısı geçerlidir. Bu satırlar kümesi, $\kappa < \alpha < \theta$ olan bir $\alpha$ ile sınırlıdır. O zaman bütün $C_\xi$ kümeleri $\operatorname{Col}(\kappa, {<}\alpha)^M$'nin alt kümeleridir ve $A = \{\xi : C_\xi \cap G_\alpha \ne \emptyset\} \in M[G_\alpha]$ olur. @eq:pcar-split içinde olduğu gibi, kısmi sıralı küme, $\alpha$'dan önceki satırlardan oluşan parça ile $\alpha$'dan başlayan satırlardan oluşan parçanın çarpımıdır. İkinci cümle @thm:pcar-product teoremidir.
:::

$\alpha$'dan önceki parçanın büyüklüğü $M$'de $\theta$'dan küçüktür. Bu yüzden $\theta$, $M[G_\alpha]$'da hâlâ erişilemezdir (@prop:pcar-power-bound) ve orada $2^\kappa < \theta$ olur. Demek ki $M[G]$'de $\mathcal{P}(\kappa)$ kümesi, büyüklüğü en çok $\kappa$ olan $\theta = \kappa^+$ kümenin birleşimidir ve $2^\kappa = \kappa^+$ olur. Kısım 11.8 bu lemmayı $\kappa = \omega$ için kullanır; orada $\omega$'nın alt kümeleri gerçek sayılardır.

## Kurepa ağaçları

Yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağacın $\aleph_1$ düğümü vardır. Bütün düzeylerden geçen kaç dalı olabilir?

::: definition def:pcar-kurepa (Kurepa ağacı)
Yüksekliği $\omega_1$ olan, düzeyleri sayılabilir olan ve en az $\aleph_2$ kofinal dalı bulunan bir ağaca **Kurepa ağacı** (Kurepa tree) denir.
:::

Yüksekliği $\omega_1$ olan tam ikili ağacın birçok dalı vardır, ama $\omega$ düzeyinde $2^{\aleph_0}$ düğüm bulunur. $\mathbf{L}$'de, Solovay'ın @exr:gchl-kurepa içindeki teoremi gereğince, bir Kurepa ağacı vardır. Lévy çökertmesi, Kurepa ağacı olmayan bir model verir.

::: theorem thm:pcar-silver (Silver)
$\theta$, $M$'de erişilemez olsun ve $G$, $\operatorname{Col}(\omega_1, {<}\theta)^M$ üzerinde, $M$'ye göre jenerik olsun. O zaman $M[G]$'de hiçbir Kurepa ağacı yoktur.
:::

İspat [@silver1971a] kaynağındadır. İspatın planı bu bölümün araçlarını kullanır. $T \in M[G]$, yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağaç olsun. Düğümlerinin kümesinin $\omega_1$ olduğunu varsayabiliriz. $T$'nin sıralamasını kodlayan bir küme için kullanılan @lem:pcar-levy-parts gereğince, ağaç bir $M[G_\alpha]$ modelindedir. Çökertmenin geri kalanı $M[G_\alpha]$'da $\sigma$-kapalıdır, çünkü $M$ ile $M[G_\alpha]$'da $M$'nin elemanlarından oluşan sayılabilir diziler aynıdır. $\sigma$-kapalı bir kısmi sıralı küme böyle bir ağaca yeni kofinal dal eklemez. (@exr:pcar-suslin-branch bunu ağacın kofinal dalı olmadığı durumda ispatlar ve genel durum benzerdir.) Dolayısıyla $T$'nin $M[G]$'deki bütün kofinal dalları $M[G_\alpha]$'dadır. O modelde bunlardan en çok $2^{\aleph_1} < \theta$ tane vardır. $M[G]$'de bu sayı en çok $\aleph_1$'dir.

Erişilemez kardinal gereklidir. Solovay, hiçbir Kurepa ağacı yoksa $\omega_2$'nin $\mathbf{L}$'de erişilemez olduğunu gösterdi (bkz. [@jech2003]). Demek ki “hiçbir Kurepa ağacı yoktur” önermesi, ancak ve ancak erişilemez bir kardinalin varlığı ZFC ile tutarlı ise ZFC ile tutarlıdır.

::: check chk:pcar-collapse
1. $M$'de GCH doğru olsun. $\operatorname{Fn}(\omega_2, \omega_{\omega_1}, \omega_2)$ hangi kardinalleri kaldırır?
2. Hangi kısmi sıralı küme $\omega_5^M$'yi $M[G]$'nin ilk sayılamaz kardinali yapar? Herhangi türden bir model kullanın.
3. $\operatorname{Col}(\kappa, {<}\theta)$'nın $0$ satırı nedir? $1$ satırı nedir?
4. $\theta$, $M$'de erişilemez olsun ve $G$, $\operatorname{Col}(\omega, {<}\theta)^M$ üzerinde jenerik olsun. $M[G]$'nin $\omega_1$ ve $\omega_2$ kardinalleri nedir?
:::
