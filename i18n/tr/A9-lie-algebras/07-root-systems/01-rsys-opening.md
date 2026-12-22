---
title: "Düzlemde dört resim"
source: content/A9-lie-algebras/07-root-systems/01-rsys-opening.md
source_hash: "26c515e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce resimlere bakar, kurallarını sonra sorarız.

## Bildiğimiz kökler

Bölüm 6'da üç cebirin kökleri bir düzlemdeki vektörlerdi.

- $\mathfrak{so}_4$'ün, birbirine ortogonal iki doğru üzerinde dört kökü vardır: $\pm(\varepsilon_1 - \varepsilon_2)$ ve $\pm(\varepsilon_1 + \varepsilon_2)$ (@ex:rtsp-so4). Bu, bir dönme farkıyla, @fig:rsys-opening içindeki (a) resmidir. Adı $A_1 \times A_1$'dir.
- $\mathfrak{sl}_3$'ün altı kökü vardır; bunlar düzgün bir altıgenin köşeleridir (@ex:rtsp-hexagon). Bu, $A_2$ adlı (b) resmidir.
- $\mathfrak{so}_5$'in eksenler üzerinde dört kısa kökü ve köşegenler üzerinde dört uzun kökü vardır (@ex:rtsp-so5). Bu, $B_2$ adlı (c) resmidir.

\(d) resminin adı $G_2$'dir. On iki vektörü, @exr:rtsp-g2 alıştırmasında dizilerle yapılan bir hesaptan çıktı. Onlar için bir Lie cebiri kurmadık; bunu Bölüm 9 yapar. Onu bir vektör kümesi olarak şimdi inceleyebiliriz.

## Aynalar

$\alpha$, bir resimdeki vektörlerden biri olsun. $\alpha$'ya ortogonal doğruya göre yansıma, resmi kendisine gönderir. $\mathfrak{so}_4$, $\mathfrak{sl}_3$ ve $\mathfrak{so}_5$ için bu, @thm:rtsp-euclidean teoreminin 3. maddesidir. @fig:rsys-a2 içindeki resim altıgenin üç aynasını gösterir. $\alpha$'nın aynası aynı zamanda $-\alpha$'nın aynasıdır, dolayısıyla altı kök üç doğru verir.

::: figure fig:rsys-a2 {fig=a9-rsys-a2 width=0.5}
$A_2$'nin altı kökü ve kesikli çizgilerle üç ayna doğrusu. Noktalı yol, $\alpha$'nın aynasına göre yansımayı gösterir: bu yansıma $\beta$'yı $\alpha + \beta$'ya gönderir.
:::

Altıgenin altı simetri doğrusu vardır. Bunların yalnızca üçü bir köke ortogonaldir. Öteki üçü karşılıklı köşelerden geçer ve hiçbir kökün aynası değildir.

## Açılar ve uzunluklar

Tablo, ölçebildiklerimizi listeler.

| Resim | Kök sayısı | En küçük açı | Kökler arasındaki açılar | Uzunlukların oranı |
| --- | --- | --- | --- | --- |
| $A_1 \times A_1$ | $4$ | $90^\circ$ | $90^\circ$'nin katları | herhangi bir oran |
| $A_2$ | $6$ | $60^\circ$ | $60^\circ$'nin katları | $1$ |
| $B_2$ | $8$ | $45^\circ$ | $45^\circ$'nin katları | $1$ ya da $\sqrt2$ |
| $G_2$ | $12$ | $30^\circ$ | $30^\circ$'nin katları | $1$ ya da $\sqrt3$ |

Tablodaki her açı $30$ ya da $45$ derecenin bir katıdır. Düzgün bir beşgenin de aynaları vardır ve düzgün bir ongenin köşelerine giden on vektör, her birinin aynası altında kendi üzerlerine gider. Ama $36$ derece tabloda yoktur ve hiçbir yarı basit Lie cebirinin kökleri bu on vektör değildir. Onları dışlayan nedir? Bir kök kümesinde yansıma $\beta$'yı $\alpha$'nın bir tam sayı katı kadar kaydırır. Vektörlerinin uzunluğu $1$ olan ongende $\alpha$'nın aynası, komşu bir $\beta$'yı $\alpha$'nın $2\cos36^\circ = 1.618\ldots$ katı kadar kaydırır.

Demek ki iki sorumuz var.

- Hangi aksiyomlar bu resimleri verir ve ongeni dışlar?
- Aksiyomlar, düzlemde ve başka boyutlarda kaç resme izin verir?

Kısım 7.2 birinci soruyu, Kısım 7.4 düzlem için ikinci soruyu yanıtlar. Bölüm 9 onu bütün boyutlarda yanıtlar.

::: check chk:rsys-opening
1. $B_2$'nin resminde $\alpha = \varepsilon_1$ ve $\beta = \varepsilon_1 + \varepsilon_2$ olsun. $\beta$'nın $\alpha$'nın aynasındaki ve $\alpha$'nın $\beta$'nın aynasındaki görüntülerini bulun.
2. $A_2$'nin hangi kökleri $A_2$'nin bir ayna doğrusu üzerindedir? Aynı soruyu $B_2$ için yanıtlayın.
3. Düzgün bir sekizgenin köşelerine giden sekiz vektörün uzunlukları eşittir. $\alpha$'nın aynası, $\alpha$'nın bir komşusunu $\alpha$'nın hangi katı kadar kaydırır?
:::
