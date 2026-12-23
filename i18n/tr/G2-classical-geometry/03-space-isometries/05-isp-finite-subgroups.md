---
title: Sonlu dönme grupları
source: content/G2-classical-geometry/03-space-isometries/05-isp-finite-subgroups.md
source_hash: "6f311827"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathcal{T}$, $\mathcal{O}$ ve $\mathcal{I}$ grupları, uzayın dönmelerinden oluşan sonlu gruplardır. Bulunması kolay iki tür daha vardır. Bir eksen etrafında $2\pi/n$'nin katları kadar yapılan dönmeler, mertebesi $n$ olan bir $C_n$ devirli grubu oluşturur. Buna, eksene dik düzlemde yer alan ve sabit bir doğruyla $k\pi/n$ açıları yapan doğrular etrafındaki $n$ yarım dönüşü ekleyin. Sonuç, o düzlemdeki düzgün $n$-genin dönme grubu olan $D_n$'dir ve mertebesi $2n$ olan bir dihedral gruptur. Bu kısımda sonlu dönme gruplarının başka türü olmadığını ispatlayacağız. Felix Klein listeyi buldu ve beşinci dereceden denklemi incelemek için kullandı [@klein1884].

İspat, dönmelerin birim küre $S^2$ üzerinde sabit bıraktığı noktaları sayar.

::: definition def:isp-pole (Kutup)
$G$, $SO(3)$'ün sonlu bir alt grubu olsun. $G$ içinde $I$'dan farklı bir $g$ için $gp = p$ olan bir $p$ birim vektörüne $G$ için bir **kutup** (pole) denir.
:::

::: lean def:isp-pole
:::

@thm:isp-euler gereğince $G$ içindeki $I$'dan farklı her $g$'nin tam olarak iki kutbu vardır: ekseni üzerindeki iki birim vektör. Bir $p$ kutbu için $G_p$ sabitleyeni, $G$ içinde $p$'den geçen eksen etrafındaki dönmelerden ve $I$'dan oluşur. $p^\perp$ düzlemi üzerinde dönmelerle sadık biçimde etki eder, bu yüzden @thm:ipl-leonardo gereğince devirlidir. $n_p = |G_p| \ge 2$ olsun. $G$ içindeki bir $g$ dönmesi kutupları kutuplara taşır: $hp = p$ ise $(ghg^{-1})(gp) = gp$ olur. Böylece $G$ kutuplar kümesi üzerinde etki eder ve $n_p$ aynı yörüngedeki kutuplar için aynıdır.

::: proposition prop:isp-pole-counting (Kutup denklemi) {lean="none: the proof is long and is left to a later pass"}
$G \ne \{I\}$, $SO(3)$'ün mertebesi $N$ olan sonlu bir alt grubu olsun. Kutupları $k$ yörünge oluştursun ve sabitleyen mertebeleri $n_1, \ldots, n_k$ olsun. O zaman şu eşitlik geçerlidir:
$$2 \Bigl( 1 - \frac{1}{N} \Bigr) = \sum_{i = 1}^{k} \Bigl( 1 - \frac{1}{n_i} \Bigr).$$
:::

::: proof
$G$ içinde $I$'dan farklı $g$ ve $g$'nin bir kutbu olan $p$ için $(g, p)$ ikililerini sayın. $I$'dan farklı $N - 1$ elemanın her birinin iki kutbu vardır, bu yüzden $2(N - 1)$ ikili vardır. Her $p$ kutbu, $G_p$ içindeki $I$'dan farklı $n_p - 1$ elemanın kutbudur. @thm:act-orbit-stabilizer gereğince sabitleyen mertebesi $n_i$ olan bir kutbun yörüngesinde $N / n_i$ kutup vardır. Böylece şu eşitlik elde edilir:
$$2(N - 1) = \sum_{i = 1}^{k} \frac{N}{n_i} (n_i - 1).$$
$N$'ye bölün.
:::

## Kutup denklemini çözmek

$N \ge 2$ olduğundan denklemin sol tarafı en az $1$'dir ve $2$'den küçüktür. Sağ taraftaki her terim en az $1/2$'dir ve $1$'den küçüktür. Böylece $k = 2$ ya da $k = 3$ olur.

$k = 2$ ise denklem $2/N = 1/n_1 + 1/n_2$ olur. $n_i \le N$ olduğundan bu, $n_1 = n_2 = N$ olmasını gerektirir. İki yörüngenin her biri tek bir kutuptur ve $G$'nin tamamı onu sabit bırakır.

$k = 3$ ise sabitleyen mertebelerini $n_1 \le n_2 \le n_3$ olarak sıralayın. Denklem şu hâle gelir:
$$\frac{1}{n_1} + \frac{1}{n_2} + \frac{1}{n_3} = 1 + \frac{2}{N} > 1.$$
$n_1 \ge 3$ ise sol taraf en çok $1$'dir. Demek ki $n_1 = 2$ ve $1/n_2 + 1/n_3 > 1/2$'dir. $n_2 = 2$ ise $n_3$, $n \ge 2$ olan her $n$ olabilir ve $N = 2n$ olur. $n_2 = 3$ ise $n_3$ değeri $3$, $4$ ya da $5$'tir ve $N$ sırasıyla $12$, $24$ ya da $60$ olur. $n_2 \ge 4$ ise $1/n_2 + 1/n_3 \le 1/2$ olur.

| $(n_1, n_2, n_3)$ | $N$ | yörünge büyüklükleri | grup |
|---|---|---|---|
| $(2, 2, n)$ | $2n$ | $n$, $n$, $2$ | $D_n$ |
| $(2, 3, 3)$ | $12$ | $6$, $4$, $4$ | $\mathcal{T}$ |
| $(2, 3, 4)$ | $24$ | $12$, $8$, $6$ | $\mathcal{O}$ |
| $(2, 3, 5)$ | $60$ | $30$, $20$, $12$ | $\mathcal{I}$ |

$\mathcal{I}$ için üç yörünge şunlardır: yirmiyüzlünün ayrıtlarının orta noktalarının üzerindeki $30$ nokta, yüzlerinin merkezlerinin üzerindeki $20$ nokta ve $12$ köşe. @fig:isp-poles içindeki resim bunları gösterir.

::: figure fig:isp-poles {fig=g2-isp-poles width=0.6}
Yirmiyüzlü grubunun birim küre üzerindeki $62$ kutbu; yirmiyüzlü küre üzerine çizilmiştir. $12$ büyük nokta, mertebesi $5$ olan dönmelerin kutuplarıdır. $20$ orta nokta mertebesi $3$ olanların, $30$ küçük nokta mertebesi $2$ olanların kutuplarıdır.
:::

## Sınıflandırma

::: theorem thm:isp-finite-so3 (SO(3)'ün sonlu alt grupları) {lean="none: the proof needs the pole equation, which this library has not stated yet"}
$SO(3)$'ün sonlu bir $G$ alt grubu, tek bir eksen etrafındaki dönmelerden oluşan bir $C_n$ devirli grubudur ya da mertebesi $2n$ olan bir $D_n$ dihedral grubudur. Aksi hâlde merkezi $0$ olan bir düzgün dörtyüzlünün, sekizyüzlünün ya da yirmiyüzlünün dönme grubudur.
:::

::: proof
$G = \{I\}$ ise bu $C_1$'dir. Değilse kutup denkleminin satırlarını sırayla ele alırız.

İki yörünge. $G$'nin tamamı bir $p$ kutbunu sabit bırakır, bu yüzden $G = G_p$'dir ve $G_p$ tek bir eksen etrafındaki dönmelerden oluşan devirli bir gruptur.

$(2, 2, n)$. $p$, büyüklüğü $2$ olan yörüngede ve $n_p = n$ olsun. O zaman $G_p$'nin indeksi $2$'dir, bu yüzden $G$ içinde normaldir (@prop:hom-index-two). $q$ yörüngenin öbür kutbu olsun, yani bir $g$ için $q = gp$. O zaman $G_q = gG_pg^{-1} = G_p$ olur. $G_p$ içindeki $I$'dan farklı bir $r$ dönmesi $q$'yü sabit bırakır ve $q \ne p$ olduğundan $q = -p$ olur. $G \setminus G_p$ içindeki her $g$ elemanı $p$'yi $-p$'ye taşır. $p$ vektörünün $g$ dönmesinin ekseni boyunca bileşeni değişmez, bu yüzden $p$ eksene diktir ve $g$'nin açısı $\pi$'dir. Yani $g$, $p^\perp$ içindeki bir doğru etrafında yarım dönüştür. $p^\perp$ düzlemine kısıtlandığında $G_p$'nin elemanları $n$ dönme olarak, bu yarım dönüşler ise doğrulara göre $n$ yansıma olarak etki eder. $p^\perp$ düzleminin her noktasını yalnızca $I$ sabit bırakır, bu yüzden bu kısıtlama birebirdir. @thm:ipl-leonardo gereğince görüntü, mertebesi $2n$ olan bir dihedral gruptur ve aynaları düzgün bir $n$-genin aynalarıdır. Böylece $G = D_n$.

$(2, 3, 3)$. $\Omega$, $4$ kutuplu bir yörünge, $p$ bu yörüngede ve $r$, $p$ etrafında mertebesi $3$ olan bir dönme olsun. O zaman $r$ küre üzerinde yalnızca $\pm p$'yi sabit bırakır. $-p$, $\Omega$ içinde olsaydı $r$, $\Omega$'nın öbür $2$ noktasını sabit nokta bırakmadan permüte ederdi; mertebesi $3$ olan bir permütasyon bunu yapamaz. Bu yüzden $r$, $\Omega \setminus \{p\}$ kümesinin $3$ noktasını döngüsel olarak birbirine taşır ve bu noktaların $p$'ye uzaklığı aynıdır. Bu durum $\Omega$ içindeki her $p$ için geçerlidir, bu yüzden $\Omega$ içindeki altı uzaklığın hepsi eşittir ve $\Omega$, düzgün bir dörtyüzlünün köşeleri kümesidir. $G$, $\Omega$'yı kendisine taşır, bu yüzden dörtyüzlünün dönme grubunun bir alt grubudur. İkisinin de mertebesi $12$'dir, bu yüzden eşittirler.

$(2, 3, 4)$. $\Omega$, $6$ kutuplu yörünge, $p$ bu yörüngede ve $r$, $p$ etrafında mertebesi $4$ olan bir dönme olsun. $r^2$ yarım dönüşü yalnızca $\pm p$'yi sabit bırakır, bu yüzden $\Omega$'nın $\pm p$ dışındaki her noktasının $r$'nin kuvvetleri altında $4$ görüntüsü vardır. $6 = 1 + 1 + 4$ olduğundan $-p$ noktası $\Omega$ içindedir ve öbür $4$ nokta $r$'nin tek bir devrini oluşturur. Bu noktaların $p$'ye ve $-p$'ye uzaklığı aynıdır, bu yüzden $p^\perp$ düzleminde bir karenin köşelerinde yer alırlar. Dolayısıyla $\Omega$, düzgün bir sekizyüzlünün köşeleri kümesidir ve daha önceki gibi $G$ onun dönme grubudur.

$(2, 3, 5)$. $\Omega$, $12$ kutuplu yörünge olsun. Aynı yöntem, $\Omega$'nın düzgün bir yirmiyüzlünün köşeleri kümesi olduğunu ve $G$'nin onun dönme grubu olduğunu gösterir. @exr:isp-pole-icosahedron alıştırması ayrıntıları ister.
:::

Merkezi $0$ olan ve köşeleri birim küre üzerinde bulunan iki düzgün dörtyüzlü, $O(3)$ içindeki bir $g$ matrisiyle birbirine götürülür. $\det g = -1$ ise $g$ yerine $g\sigma$ alın; burada $\sigma$, ilk dörtyüzlüyü kendisine taşıyan bir yansımadır. Aynısı sekizyüzlü ve yirmiyüzlü için de geçerlidir. Böylece $SO(3)$'ün her sonlu alt grubu, $SO(3)$ içinde $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$ ya da $\mathcal{I}$ ile eşleniktir. $D_2$, $\mathcal{T}$, $\mathcal{O}$ ve $\mathcal{I}$ grupları sırasıyla üç farklı ayrıtı olan dikdörtgen bir kutunun, dörtyüzlünün, küpün ve yirmiyüzlünün dönme gruplarıdır.

::: check chk:isp-finite-subgroups
1. $\mathcal{T}$ için, $N = 12$ ve $(n_1, n_2, n_3) = (2, 3, 3)$ alarak kutup denklemini kontrol edin.
2. Sekizyüzlü grubunun kaç kutbu vardır?
3. $D_1$ grubu nedir?
:::
