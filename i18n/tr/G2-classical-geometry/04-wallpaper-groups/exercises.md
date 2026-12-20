---
title: Alıştırmalar
source: content/G2-classical-geometry/04-wallpaper-groups/exercises.md
source_hash: "fb52a2af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:wpg-frieze-letters {level=1}
Her kenar süsünün friz grubunu bulun.

1. $\ldots$ L L L L $\ldots$
2. $\ldots$ b d b d $\ldots$
3. $\ldots$ H H H H $\ldots$
4. $\ldots$ p b p b $\ldots$, p ve b harfleri aynı yükseklikte.
:::

::: exercise exr:wpg-lattice-type {level=1}
Her tabanın verdiği düzlem kafesinin tipini bulun: (1) $(3, 0)$, $(0, 2)$; (2) $(2, 0)$, $(1, \sqrt{3})$; (3) $(1, 2)$, $(2, -1)$; (4) $(2, 1)$, $(3, 3)$.
:::

::: exercise exr:wpg-hex-orders {level=1}
$\{2, 3, 4, 5, 6\}$ kümesindeki hangi $n$ değerleri için $O$ etrafındaki $n$ mertebeli bir dönme $\Lambda_6$ kafesini kendi üzerine eşler?
:::

::: exercise exr:wpg-reduce-hand {level=2}
$(6, 1)$, $(10, 3)$ tabanını @alg:wpg-lattice-reduce algoritmasıyla indirgeyin. Kafesin tipini ve alanını bulun.
:::

::: exercise exr:wpg-p4g-point-group {level=2}
p4g grubunun nokta grubunun sekiz matrisini yazın. Bunlardan hangileri için p4g'nin bu matrise sahip elemanlarından biri bir yansımadır?
:::

::: exercise exr:wpg-frieze-generators {level=2}
Her friz grubunun en çok üç elemanla üretildiğini gösterin. Hangi friz grupları tek bir elemanla üretilir?
:::

::: exercise exr:wpg-symmorphic-four {level=2}
@thm:wpg-seventeen içindeki pg, pmg, pgg ve p4g gruplarının simorfik olmadığını, diğer on üçünün ise simorfik olduğunu gösterin.
:::

::: exercise exr:wpg-brick-wall {level=2}
Bir duvar $2 \times 1$ boyutunda tuğlalarla örülmüştür. $k \le y \le k + 1$ sırasındaki tuğlaların köşeleri, $m$ tam sayı olmak üzere, $(2m + k, k)$ noktalarıdır. Duvarın kafesini, aynalarını ve grubunu bulun.
:::

::: exercise exr:wpg-no-translations {level=3}
$G$, tek ötelemesi özdeşlik olan bir ayrık izometri grubu olsun. $G$'nin sonlu olduğunu ve bu yüzden @thm:ipl-leonardo içindeki gruplardan biri olduğunu gösterin.
:::

::: exercise exr:wpg-crystallographic-cyclotomic {level=3}
@thm:wpg-crystallographic için üçüncü bir ispat verin. $R_{2\pi/n}$ bir kafesi koruyorsa, $R_{2\pi/n}$ dönmesinin karakteristik polinomunun katsayılarının tam sayı olduğunu gösterin ve $e^{2\pi i/n}$ sayısının $\mathbb{Q}$ üzerindeki derecesini kullanın.
:::

::: exercise exr:wpg-forced-lattice {level=3}
$G$, $\Lambda \ne \{0\}$ olan bir ayrık izometri grubu olsun ve $G_0$, $n \ge 3$ mertebeli bir dönme içersin. $G$'nin bir duvar kâğıdı grubu olduğunu gösterin.
:::

::: exercise exr:wpg-pm-pg {level=3}
pm ve pg gruplarının aynı nokta grubuna ve aynı kafese sahip olmalarına rağmen soyut grup olarak izomorf olmadıklarını gösterin.
:::

::: exercise exr:wpg-domain-p4g {level=3}
p4g grubunun üçgen biçiminde bir temel bölgesini bulun ve alanını @prop:wpg-domain-area gereğince kontrol edin.
:::

::: exercise exr:wpg-compute-name {level=3 compute=true}
`examples/G2/wallpaper` paketiyle, kafes tabanı $(3, 1)$, $(5, 2)$ ve üreteçleri $R_{\pi/2}$ ile $(S_0, (1/2, 1/2))$ olan grubu, ayrıca tabanı $(1, 0)$, $(21/2, \sqrt{3}/2)$ ve üreteçleri $R_{2\pi/3}$ ile $S_0$ olan grubu kurun. İndirgenmiş bir tabanı, kafesin tipini ve her grubun adını yazdırın. Sonra $(1, 0)$, $(0, 1)$ tabanı ile $R_{\pi/2}$ ve $(S_0, (0, 1/2))$ üreteçleri için `New` fonksiyonunun neden hata verdiğini açıklayın.
:::

::: exercise exr:wpg-fedorov {level=4 source=fedorov1891}
Fedorov, on yedi düzlem grubunun ilk tam listesini verdi [@fedorov1891]. [@schattschneider1978] içindeki anlatımdan yararlanarak onun gruplarını @thm:wpg-seventeen içindeki satırlarla eşleştirin.
:::

::: exercise exr:wpg-polya-motif {level=4 source=polya1924}
Pólya, on yedi grubun her biri için bir desen çizdi [@polya1924]. Her $G$ duvar kâğıdı grubunun bir desenin tam simetri grubu olduğunu gösterin. Sabitleyeni aşikâr olan bir $P$ noktası alın ve her $g(P)$ noktasına, simetrisi olmayan küçük bir motifin görüntüsünü koyun.
:::

::: exercise exr:wpg-full-symbols {level=4 source=schattschneider1978}
[@schattschneider1978] içindeki tam uluslararası simgelerin kurallarını okuyun. On yedi grubun her birinin tam simgesini yazın ve her harfi, @fig:wpg-seventeen-a ve @fig:wpg-seventeen-b içindeki desenlerin aynaları ile kayan yansıma eksenleri üzerinden açıklayın.
:::

::: exercise exr:wpg-cost-list {level=4 source=conway2008}
@def:wpg-orbifold-signature içindeki biçime sahip, @thm:wpg-cost içindeki bedeli $2$ olan bütün sözcükleri bulun ve bunların tam on yedi tane olduğunu gösterin [@conway2008].
:::

## Konuşalım

- @thm:wpg-seventeen teoreminin ispatı uzun bir durum incelemesidir, @fig:wpg-flowchart içindeki şema ise kısadır. Yalnızca on yedi grup olduğuna bir arkadaşınızı inandırmak için ikisinden hangisini kullanırdınız?
- Kristalografik kısıtlama, $5$ mertebeli bir dönmeyi dışlar. Oysa Penrose döşemeleri gibi düzlemin bazı döşemelerinde bir nokta etrafında beşli simetri vardır. Bunlar bu bölümün hangi varsayımını sağlamaz?
- Proje: duvarlarda, zeminlerde ve kumaşlarda on desenin fotoğrafını çekin ve her birinin grubunu @fig:wpg-flowchart içindeki şemayla adlandırın. Hangi gruplar sık görülüyor, hangilerini bulamadınız?
