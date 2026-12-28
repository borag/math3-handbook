---
title: Karşıt doğru değildir
source: content/A3-groups/02-subgroups-cosets/06-cos-converse.md
source_hash: "958aaea6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lagrange teoremi, bir alt grubun mertebesinin grubun mertebesini böldüğünü söyler. $|G|$'nin her böleni bir alt grubun mertebesi olarak ortaya çıkar mı? Devirli gruplarda çıkar, bunu @thm:cos-cyclic-subgroups gösterir. Bu kısımda, mertebesi 12 olan ve mertebesi 6 olan hiçbir alt grubu bulunmayan bir grup buluyoruz. Bu grup, düzgün bir dörtyüzlünün dönmelerinin kümesidir.

## Bir dörtyüzlünün dönmeleri

Düzgün bir dörtyüzlünün köşelerini 1, 2, 3, 4 diye numaralandırın. Dörtyüzlüyü kendi üzerine götüren bir dönme, köşeleri permüte eder. Permütasyon dönmeyi belirler, çünkü uzaklıkları koruyan bir uzay dönüşümü, aynı düzlemde olmayan dört noktanın görüntüleriyle belirlenir. Düzlemdeki üç nokta için bunu @lem:grp-three-points gösterir. Bu dönmeler üç türdendir.

1. Birim eleman $e$.
2. Bir köşeden ve karşısındaki yüzün merkezinden geçen eksen etrafında $120$ ve $240$ derecelik dönmeler. Her biri o köşeyi sabit tutar ve diğer üçünü bir devir içinde döndürür. Dört eksen ve her eksen etrafında iki dönme vardır, yani sekiz dönme olur. Bunlar $S_4$'ün sekiz 3-devridir, örneğin $(1\ 2\ 3)$ ve $(1\ 3\ 2)$.
3. İki karşıt ayrıtın orta noktalarından geçen eksen etrafında yarım dönüşler. $12$ ve $34$ ayrıtlarının orta noktalarından geçen doğru etrafındaki yarım dönüş, $1$ ile $2$'nin ve $3$ ile $4$'ün yerini değiştirir. Üç karşıt ayrıt çifti vardır, yani üç yarım dönüş olur: $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$ ve $(1\ 4)(2\ 3)$.

Bu 12 dönme eder ve başka dönme yoktur. Dörtyüzlünün bir $\rho$ dönmesi, $1$ köşesini bir $v$ köşesine götürür. Listedeki bir $\sigma$ dönmesi $v$'yi $1$'e geri götürür. O zaman $\sigma\rho$, $1$ köşesini ve merkezi sabit tutar. Bu yüzden bunlardan geçen eksen etrafında bir dönmedir ve diğer üç köşeyi $0$, $120$ ya da $240$ derece kendi aralarında döndürür. Yani $\sigma\rho$ listededir ve $\rho = \sigma^{-1}(\sigma\rho)$ da listededir, çünkü dörtyüzlünün dönmelerinin çarpımları ve tersleri yine onun dönmeleridir.

Bu 12 permütasyonluk grubu $A_4$ ile gösteririz. Bölüm 6'da onunla, dört noktanın çift permütasyonlarından oluşan alterne grup olarak yeniden karşılaşacağız. `subgroups` paketi onu $\langle (1\ 2\ 3), (1\ 2)(3\ 4) \rangle$ olarak kurar ve aynı 12 elemanı bulur.

## Mertebesi 6 olan alt grup yok

$A_4$'ün elemanlarının mertebeleri 1, 3 (sekiz eleman) ve 2 (üç eleman) olur. Mertebesi 6 olan bir alt grubun indeksi 2 olurdu. İndeksi 2 olan alt grupların özel bir özelliği vardır.

::: lemma lem:cos-index-two-squares (Kareler indeksi 2 olan alt grupta yer alır)
$[G : H] = 2$ ise $G$'deki her $g$ için $g^2 \in H$ olur.
:::

::: proof
$g \in H$ ise $g^2 \in H$ olur. $g \notin H$ olsun. İki sol yan küme $H$ ve $gH$'dir ve $gH$, $H$'nin dışındaki elemanların kümesidir. $g^2 \notin H$ olduğunu varsayalım. O zaman $g^2 \in gH$ olur, yani $H$'de bir $h$ için $g^2 = gh$ olur. $g$'yi sadeleştirmek $g = h \in H$ verir ve bu bir çelişkidir. Demek ki $g^2 \in H$.
:::

::: lean lem:cos-index-two-squares
:::

::: proposition prop:cos-a4-no-six ($A_4$'ün mertebesi 6 olan alt grubu yoktur)
Mertebesi 12 olan $A_4$ grubunun mertebesi 6 olan bir alt grubu yoktur.
:::

::: proof
$H$, mertebesi 6 olan bir alt grup olsun. @thm:cos-lagrange gereğince indeksi $12/6 = 2$ olur. $c$, sekiz 3-devirden biri olsun. $c^3 = e$ olduğundan $c = c^4 = (c^2)^2$ bir karedir, dolayısıyla @lem:cos-index-two-squares gereğince $c \in H$ olur. O zaman $H$ sekiz 3-devrin hepsini içerir ve bu, onun 6 elemanından fazladır. Demek ki böyle bir $H$ yoktur.
:::

@exr:cos-a4-second-proof alıştırması, eleman mertebelerine dayanan ikinci bir ispat verir. @alg:cos-all-subgroups algoritması $A_4$'ün alt gruplarını listeler. Mertebesi 1 olan bir, mertebesi 2 olan üç, mertebesi 3 olan dört, mertebesi 4 olan bir alt grubu ve $A_4$'ün kendisi vardır, ama mertebesi 6 olan yoktur. 12'nin alt grup mertebesi olarak ortaya çıkan bölenleri, 12'yi bölen 2, 4 ve 3 asal kuvvetlerinin hepsini içerir. Bölüm 5, bunun her zaman olduğunu ispatlar: mertebesi bir $p$ asalı için $p^k$ ile bölünen bir grubun, mertebesi $p^k$ olan bir alt grubu vardır.

## Kule kuralı

İndeksler, bir alt grup zinciri boyunca çarpılır.

::: proposition prop:cos-index-tower (Kule kuralı)
$K \le H \le G$ olsun ve $[G : H]$ ile $[H : K]$ sonlu olsun. O zaman $[G : K] = [G : H] \cdot [H : K]$ olur.
:::

::: proof
$g_1, \dots, g_m$, $H$'nin $G$ içindeki sol yan kümelerini, $h_1, \dots, h_n$ ise $K$'nin $H$ içindeki sol yan kümelerini temsil etsin. $g_i h_j$ biçimindeki $mn$ elemanın, $K$'nin $G$ içindeki sol yan kümelerini, her yan kümeyi bir kez olmak üzere temsil ettiğini gösterelim.

Her yan kümeye ulaşılır. $x \in G$ olsun. O zaman bir $i$ için $x \in g_i H$ olur, yani $H$'de bir $h$ ile $x = g_i h$ olur. Bir $j$ için de $h \in h_j K$ olur, dolayısıyla $x \in g_i h_j K$ olur.

Hiçbir yan kümeye iki kez ulaşılmaz. $g_i h_j K = g_{i'} h_{j'} K$ olsun. O zaman $K$'de bir $k$ için $g_i h_j = g_{i'} h_{j'} k$ olur. $h_j$ ve $h_{j'} k$ elemanları $H$'de olduğundan sağ taraf $g_{i'} H$'de, sol taraf $g_i H$'de yer alır. Yani $g_i H = g_{i'} H$ ve $i = i'$ olur. $g_i$'yi sadeleştirmek $h_j = h_{j'} k$ verir, dolayısıyla $h_j K = h_{j'} K$ ve $j = j'$ olur.
:::

::: lean prop:cos-index-tower
:::

Sonlu $G$ için kural Lagrange teoreminden de çıkar: $|G|/|K| = (|G|/|H|)(|H|/|K|)$. Yukarıdaki ispat ise $G$'nin sonlu olmasını gerektirmez. Örneğin $[\mathbb{Z} : 12\mathbb{Z}] = [\mathbb{Z} : 4\mathbb{Z}] \cdot [4\mathbb{Z} : 12\mathbb{Z}] = 4 \cdot 3$.

::: check chk:cos-converse
1. Dörtyüzlünün 12 dönmesinden hangileri 4 numaralı köşeyi sabit tutar? Bunlar $\{1, 2, 3\}$ kümesinin hangi permütasyonlarıdır?
2. $D_4$'ün, 8'i bölen her sayı için o mertebede bir alt grubu var mı?
3. $[\mathbb{Z} : 6\mathbb{Z}]$, $[6\mathbb{Z} : 30\mathbb{Z}]$ ve $[\mathbb{Z} : 30\mathbb{Z}]$ değerlerini bulun.
:::
