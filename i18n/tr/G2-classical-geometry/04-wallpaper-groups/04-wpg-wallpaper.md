---
title: Duvar kâğıdı grupları ve nokta grupları
source: content/G2-classical-geometry/04-wallpaper-groups/04-wpg-wallpaper.md
source_hash: "eb42cb8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:wpg-opening içindeki desen iki bağımsız doğrultuda tekrar eder. Grubu ayrıktır ve öteleme vektörleri bir kare kafesin vektörleridir. @prop:wpg-point-group-acts gereğince nokta grubunun her matrisi bu kafesi kendi üzerine taşır. Bu kısımda bu olguyu kullanarak olası bütün nokta gruplarını buluruz.

::: definition def:wpg-wallpaper-group (Duvar kâğıdı grubu)
$E(2)$'nin, öteleme alt grubunda vektörleri doğrusal bağımsız iki öteleme bulunan ayrık bir $G$ alt grubuna **duvar kâğıdı grubu** (wallpaper group) denir.
:::

::: lean def:wpg-wallpaper-group
:::

$G$ bir duvar kâğıdı grubu olsun. $O$ noktasının $T$ altındaki yörüngesi $\Lambda$ kümesidir, bu yüzden her diskte $\Lambda$'nın yalnızca sonlu sayıda vektörü bulunur. @lem:wpg-discrete-translations gereğince $\Lambda$ bir düzlem kafesidir; buna $G$'nin kafesi deriz. @ex:wpg-chessboard içindeki satranç tahtasının grubu bir duvar kâğıdı grubudur. Bir friz grubu ise duvar kâğıdı grubu değildir, çünkü vektörleri tek bir doğru üzerindedir. @thm:ipl-leonardo içindeki sonlu gruplar da duvar kâğıdı grubu değildir.

::: theorem thm:wpg-ten-point-groups (On nokta grubu) {lean="none: the proof is long and is left to a later pass"}
$G$, $\Lambda$ kafesine sahip bir duvar kâğıdı grubu olsun.

1. $G_0$ nokta grubu sonludur. $n \in \{1, 2, 3, 4, 6\}$ için ya devirli grup $C_n$ ya da mertebesi $2n$ olan bir dihedral grup $D_n$'dir.
2. $G_0$ içinde mertebesi $3$ ya da $6$ olan bir dönme varsa $\Lambda$ altıgen bir kafestir. $G_0$ içinde mertebesi $4$ olan bir dönme varsa $\Lambda$ karedir. $G_0$ içinde bir yansıma varsa $\Lambda$ eğik değildir.
:::

::: proof
@prop:wpg-point-group-acts gereğince $G_0 \subseteq H(\Lambda)$ ve @thm:wpg-five-lattices gereğince $H(\Lambda)$, $C_2$, $D_2$, $D_4$ ve $D_6$ gruplarından biridir. Dolayısıyla $G_0$, $O(2)$'nin sonlu bir alt grubudur. Elemanları $O$'yu sabit tutan izometrilerdir. Bu yüzden @thm:ipl-leonardo gereğince $G_0$ ya mertebesi $n$ olan bir dönmeyle üretilen devirli bir gruptur ya da $n$ dönmeli bir dihedral gruptur. $G_0$ içindeki bir dönme $\Lambda$'yı korur, bu yüzden @thm:wpg-crystallographic gereğince $n$, $1$, $2$, $3$, $4$ ya da $6$'dır. Bu, (1)'i ispatlar. (2) için @thm:wpg-five-lattices içindeki tabloya bakın. Mertebesi $3$ ve $6$ olan dönmeler yalnızca $D_6$'da, mertebesi $4$ olan dönme yalnızca $D_4$'te vardır ve $C_2$'de yansıma yoktur.
:::

$C_1$, $C_2$, $C_3$, $C_4$, $C_6$, $D_1$, $D_2$, $D_3$, $D_4$ ve $D_6$ gruplarına düzlemin [kristalografik nokta grupları]{.idx} denir. @fig:wpg-point-groups içindeki resim bunların her birini bir rozetin simetri grubu olarak gösterir. On grubun hepsi ortaya çıkar. Uygun tipte bir $\Lambda$ kafesi için $T = \{\tau_{\mathbf{v}} : \mathbf{v} \in \Lambda\}$ ve $G_0$ ile üretilen grupların nokta grubu $G_0$'dır. Ama farklı duvar kâğıdı grupları aynı nokta grubuna sahip olabilir. @sec:wpg-seventeen içindeki pm ve pg grupları ikisi de $D_1$ nokta grubuna ve dikdörtgen bir kafese sahiptir.

::: figure fig:wpg-point-groups {fig=g2-wpg-point-groups width=1}
On nokta grubu, her biri tek bir bayrağın kopyalarından oluşan bir rozetin grubu olarak. Üst satırda $C_1$, $C_2$, $C_3$, $C_4$ ve $C_6$ devirli grupları var. Alt satırda $D_1$, $D_2$, $D_3$, $D_4$ ve $D_6$ dihedral grupları var.
:::

$T$ ve $G_0$ ile bu biçimde oluşturulan gruplar en basit olanlardır. Bunlarda öyle bir nokta vardır ki $G_0$'ın her matrisi için, matrisi bu olan bir eleman o noktayı sabit tutar.

::: definition def:wpg-symmorphic (Simorfik grup)
Bir $G$ duvar kâğıdı grubunda şu koşulu sağlayan bir $P$ noktası varsa $G$'ye **simorfik** (symmorphic) denir: $G_0$ içindeki her $A$ için, $G$'nin doğrusal kısmı $A$ olan bir elemanı $P$'yi sabit tutar.
:::

::: lean def:wpg-symmorphic
:::

::: proposition prop:wpg-symmorphic-split (Simorfik gruplar ayrışır)
$G$ simorfik olsun, $P$ tanımdaki nokta olsun ve $G_P$, $P$'nin sabitleyeni olsun. O zaman $p$, $G_P$'yi $G_0$ üzerine izomorfik olarak taşır ve $G$, $T \rtimes G_P$ yarı direkt çarpımıdır.
:::

::: proof
$P$'yi sabit tutan ve doğrusal kısmı $I$ olan bir izometri birim dönüşümdür, bu yüzden $p$, $G_P$ üzerinde birebirdir. Tanım gereği $G_0$ üzerine örtendir. $g \in G$ olsun ve $h \in G_P$ aynı doğrusal kısma sahip olsun. O zaman $p(gh^{-1}) = I$, yani $gh^{-1} \in T$ ve $g \in T G_P$. Ayrıca sabit noktası olan bir öteleme birim dönüşüm olduğundan $T \cap G_P = \{1\}$ ve @prop:wpg-exact-sequence gereğince $T$ normaldir. Böylece @def:sdp-semidirect gereğince $G = T \rtimes G_P$.
:::

::: lean prop:wpg-symmorphic-split
:::

::: example ex:wpg-symmorphic (Simorfik ve simorfik olmayan)
Satranç tahtasının grubu simorfiktir. Bir karenin merkezi $P$, o karenin sekiz simetrisi tarafından sabit tutulur; $D_4$'ün her matrisi için bunlardan bir tane vardır. Şimdi $G$, $\tau_{(1, 0)}$, $\tau_{(0, 1)}$ ve $g(x, y) = (-x, y + 1/2)$ kayan yansımasıyla üretilsin. Nokta grubu $D_1 = \{I, S_{\pi/2}\}$'dir ve $g^2 = \tau_{(0, 1)}$ olduğundan kafesi $\mathbb{Z}^2$'dir. Matrisi $S_{\pi/2}$ olan her eleman, $m$ ve $n$ tam sayıları için $(x, y) \mapsto (-x + m, y + n + 1/2)$ biçimindedir. Her noktayı düşey yönde $n + 1/2 \ne 0$ kadar kaydırır, bu yüzden hiçbir noktayı sabit tutmaz. Dolayısıyla $G$ simorfik değildir.
:::

Bu örnekteki grup pg'dir. @sec:wpg-seventeen kısmında on yedi duvar kâğıdı grubundan tam dördünün simorfik olmadığını buluruz: pg, pmg, pgg ve p4g.

::: pitfall pit:wpg-symmorphic-mirror
Aynaları olan bir grubun simorfik olmayabilir. @fig:wpg-opening içindeki p4g grubunun aynaları ve çeyrek dönüşleri vardır, ama hiçbir ayna bir çeyrek dönüşün merkezinden geçmez. Bu yüzden hiçbir nokta, matrisi $R_{\pi/2}$ olan bir eleman ve matrisi bir yansıma matrisi olan bir eleman tarafından birlikte sabit tutulmaz. Bir grubun simorfik olduğunu ispatlamak için $G_0$'ın tamamı için aynı anda işe yarayan tek bir nokta bulun.
:::

::: check chk:wpg-wallpaper
1. Bir duvar kâğıdı grubunun nokta grubu $10$ elemanlı olabilir mi?
2. Bir duvar kâğıdı grubunun nokta grubu $C_4$'tür. Kafesinin tipi nedir?
3. $G$, $\tau_{(1, 0)}$, $\tau_{(0, 1)}$ ve $x \mapsto -x$ yarım dönüşüyle üretilsin. $G$ simorfik midir?
:::
