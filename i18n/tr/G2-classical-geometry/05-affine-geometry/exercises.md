---
title: Alıştırmalar
source: content/G2-classical-geometry/05-affine-geometry/exercises.md
source_hash: "4120010a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:afg-centroid-incentre {level=1}
$A = (0, 0)$, $B = (4, 0)$, $C = (0, 3)$ olsun. $ABC$ üçgeninin ağırlık merkezinin barisentrik koordinatlarını bulun. İç teğet çemberin merkezi, $a$, $b$, $c$ kenar uzunlukları için $(a A + b B + c C)/(a + b + c)$ noktasıdır. Onu bulun ve her kenar doğrusuna uzaklığının $1$ olduğunu kontrol edin.
:::

::: exercise exr:afg-triangle-map {level=1}
$(1, 0)$, $(0, 1)$, $(1, 1)$ noktalarını $(0, 0)$, $(2, 0)$, $(0, 2)$ noktalarına gönderen $\mathbb{R}^2$ üzerindeki afin dönüşümü $x \mapsto Mx + t$ biçiminde bulun. Bu dönüşüm $(0, 0)$ noktasını nereye gönderir?
:::

::: exercise exr:afg-span-three {level=1}
$\mathbb{R}^3$ içindeki $(1, 0, 0)$, $(0, 1, 1)$, $(2, 1, 0)$ noktalarının afin germesini tek bir doğrusal denklemin çözümleri olarak bulun.
:::

::: exercise exr:afg-medians {level=2}
@prop:afg-centroid önermesini $\mathbb{R}^2$ içindeki üçgenler için @sec:afg-ceva-menelaus kısmındaki yöntemle ispatlayın: önermeyi $(0, 0)$, $(2, 0)$, $(1, \sqrt3)$ üçgeni için kontrol edin ve bir afin dönüşüm kullanın.
:::

::: exercise exr:afg-varignon-area {level=2}
$ABCD$, $\mathbb{R}^2$ içinde dışbükey bir dörtgen olsun. @prop:afg-varignon önermesindeki Varignon paralelkenarı $KLMN$'nin alanının $ABCD$ alanının yarısı olduğunu ispatlayın.
:::

::: exercise exr:afg-area-ratio {level=2}
$f(x) = Mx + t$, $\mathbb{R}^2$ üzerinde bir afin dönüşüm olsun. $f$ dönüşümünün alanları $|\det M|$ ile çarptığını ispatlayın. Buradan, üç kenarortayın bir üçgeni eşit alanlı altı üçgene böldüğünü çıkarın.
:::

::: exercise exr:afg-agl-line {level=2}
$p$ asal sayısı için $|\mathrm{AGL}_1(\mathbb{F}_p)| = p(p - 1)$ olduğunu ispatlayın. $|\mathrm{AGL}_2(\mathbb{F}_q)|$ değerini bulun.
:::

::: exercise exr:afg-helly-nonconvex {level=2}
$\mathbb{R}^2$ içinde, her biri iki diskin birleşimi olan, her ikisi kesişen ama üçünün ortak noktası olmayan üç küme bulun. Sonra $\mathbb{R}^2$ içinde, her üçü kesişen ama dördünün ortak noktası olmayan dört bağlantılı küme bulun. @thm:afg-helly teoreminin ispatının hangi adımı bozulur?
:::

::: exercise exr:afg-fundamental-rationals {level=3}
$\mathbb{Q}^2$ üzerinde her doğruyu bir doğrunun üzerine götüren bir birebir örten fonksiyonun afin olduğunu ispatlayın. @thm:afg-fundamental teoreminin ispatını uyarlayın.
:::

::: exercise exr:afg-caratheodory {level=3}
@thm:afg-caratheodory teoremini ispatlayın. $X = \sum_{i=1}^{k} \lambda_i X_i$, tüm $\lambda_i > 0$ ve $k \ge n + 2$ olan bir dışbükey bileşim olsun. $\sum_i c_i = 0$ olacak biçimde $\sum_i c_i X_i = 0$ bağımlılığını alın ve uygun bir $t > 0$ için $\lambda_i - t c_i$ katsayılarının daha az noktalı bir dışbükey bileşim verdiğini gösterin.
:::

::: exercise exr:afg-helly-infinite {level=3}
1. @thm:afg-helly teoremini $\mathbb{R}$ içindeki kapalı aralıklar için doğrudan ispatlayın.
2. $\mathcal{F}$, $\mathbb{R}^n$ içinde her $n + 1$ tanesi kesişen kompakt dışbükey kümelerin sonsuz bir ailesi olsun. $\mathcal{F}$ ailesinin tüm kümelerinin ortak bir noktası olduğunu ispatlayın.
3. Madde 2'nin, $\mathbb{R}$ içindeki $[k, \infty)$, $k = 1, 2, 3, \dots$ kapalı kümeleri için geçersiz olduğunu gösterin.
:::

::: exercise exr:afg-f2-bijections {level=3}
$\mathbb{F}_2^n$ içinde her doğrunun tam iki noktası vardır, bu yüzden her birebir örten fonksiyon doğruları doğruların üzerine götürür.

1. $\mathbb{F}_2^2$ üzerindeki her birebir örten fonksiyonun afin olduğunu gösterin.
2. $\mathbb{F}_2^3$ üzerinde $(0, 0, 0)$ ile $(1, 0, 0)$ noktalarının yerini değiştirip diğer altı noktayı sabit bırakan birebir örten fonksiyonun afin olmadığını gösterin.
3. @thm:afg-fundamental teoreminin ispatının hangi adımı $\mathbb{F}_2$ üzerinde bozulur? Madde 2'deki fonksiyonun her düzlemi bir düzlemin üzerine götürmediğini gösterin.
:::

::: exercise exr:afg-helly-discs {level=3 compute=true}
$m$ rastgele disk çizen ve bu disklerin her üçünün ortak bir noktası olup olmadığına ve $m$ diskin hepsinin ortak bir noktası olup olmadığına karar veren bir program yazın. Programı birçok kez çalıştırın ve @thm:afg-helly teoremini kontrol edin.
:::

::: exercise exr:afg-mobius-areas {level=4 source=mobius1827}
$X_1$, $X_2$, $X_3$ noktalarının $ABC$ üçgenine göre barisentrik koordinatları $(x_i, y_i, z_i)$ olsun.

1. $X_1 X_2 X_3$ üçgeninin işaretli alanının, $ABC$ üçgeninin işaretli alanının $\det [x_i \ y_i \ z_i]$ katı olduğunu ispatlayın.
2. $P$, $Q$, $R$, sırasıyla $BC$, $CA$, $AB$ kenarları üzerinde $\overline{BP}/\overline{PC} = \overline{CQ}/\overline{QA} = \overline{AR}/\overline{RB} = 2$ olan noktalar olsun. $AP$, $BQ$, $CR$ Ceva doğrularının, alanı $ABC$ alanının yedide biri olan bir üçgen sınırladığını ispatlayın.
:::

::: exercise exr:afg-helly-sharp {level=4 source=helly1923}
@thm:afg-helly teoremindeki $n + 1$ sayısının daha küçük yapılamayacağını gösterin: $\mathbb{R}^n$ içinde, her $n$ tanesi kesişen ama hepsinin ortak noktası olmayan $n + 1$ dışbükey küme bulun.
:::

::: exercise exr:afg-radon-sharp {level=4 source=radon1921}
$n + 2$ sayısının olabilecek en küçük sayı olduğunu gösterin: $\mathbb{R}^n$ içindeki $n + 1$ afin bağımsız noktanın Radon ayrımı yoktur. Sonra düzlemdeki, hiçbir üçü bir doğru üzerinde olmayan dört noktanın tek bir Radon ayrımı olduğunu ve bunun @fig:afg-radon içindeki (a) ya da (b) biçiminde olduğunu gösterin.
:::

## Konuşalım

- Okul geometrisinin hangi olguları afin geometride geçerli kalır, hangileri için bir uzaklık gerekir?
- Temel teorem $\mathbb{R}$ ve $\mathbb{Q}$ üzerinde doğrudur, $\mathbb{C}$ ve $\mathbb{F}_2$ üzerinde yanlıştır, diğer cisimler üzerinde ise neredeyse doğrudur. Teoremin geçersiz olduğu her durum cisim hakkında ne söyler?
- Proje: düzgün bir altıgenin rastgele afin dönüşümler altındaki görüntülerini çizin. Altıgenin hangi özellikleri korunur?
