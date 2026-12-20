---
title: Alıştırmalar
source: content/G2-classical-geometry/02-plane-isometries/exercises.md
source_hash: "876c483b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ipl-reflection-matrix {level=1}
$y = 2x + 1$ doğrusuna göre yansımayı $(x, y) \mapsto (\ldots, \ldots)$ biçiminde bir formül olarak yazın. Bu yansımanın $(0, 1)$ ve $(1, 3)$ noktalarını sabit bıraktığını kontrol edin.
:::

::: exercise exr:ipl-two-meeting {level=1}
$\ell$, $x$ ekseni ve $m$, $y = x$ doğrusu olsun. $\sigma_m \sigma_\ell$ ve $\sigma_\ell \sigma_m$ bileşkelerini formül olarak bulun ve adlarını söyleyin.
:::

::: exercise exr:ipl-type {level=1}
Her izometrinin türünü bulun. Dönme için merkezi, yansıma ya da kayan yansıma için ekseni verin.

1. $(x, y) \mapsto (y, x)$.
2. $(x, y) \mapsto (-x + 4, -y + 2)$.
3. $(x, y) \mapsto (y + 2, x)$.
4. $(x, y) \mapsto (x + 1, y - 3)$.
:::

::: exercise exr:ipl-glide-three {level=2}
$(x, y) \mapsto (x + 2, -y)$ kayan yansımasını üç yansımanın çarpımı olarak yazın. Bunun daha az sayıda yansımanın çarpımı olmadığını gösterin. Üç aynayı, hiçbiri $x$ ekseni olmayacak biçimde seçebilir misiniz?
:::

::: exercise exr:ipl-conj-translation {level=2}
$O$ etrafındaki dönmelerin $E(2)$ içinde bir normal alt grup oluşturmadığını gösterin. $\rho_{O, \theta}$ dönmesinin $\tau_{\mathbf{v}}$ ile eşleniğini bulun.
:::

::: exercise exr:ipl-rotation-centre {level=2}
$\rho_{(1, 0), \pi/2}\, \rho_{(0, 0), \pi/2}$ bileşkesinin türünü matrislerle hesap yaparak bulun. Sonra sonucu @prop:ipl-rotation-product ile kontrol edin.
:::

::: exercise exr:ipl-similarity-fixed {level=2}
$z \mapsto (1 + i)z + 2$ sarmal benzerliğinin oranını, açısını ve merkezini bulun. Onu $\delta_{c, k} \rho_{c, \theta}$ biçiminde yazın.
:::

::: exercise exr:ipl-segment-isometries {level=2}
$s$, $(-1, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçası olsun. $f(s) = s$ olan bütün $f$ izometrilerini bulun ve bunların dört elemanlı bir grup oluşturduğunu gösterin.
:::

::: exercise exr:ipl-two-fixed {level=2}
$f$, birbirinden farklı iki $P$ ve $Q$ noktasını sabit bırakan bir izometri olsun. $f$'nin özdeşlik dönüşümü ya da $PQ$ doğrusuna göre yansıma olduğunu gösterin.
:::

::: exercise exr:ipl-three-concurrent {level=3}
$\ell$, $m$ ve $n$, aynı bir $P$ noktasından geçen üç doğru olsun. $\sigma_n \sigma_m \sigma_\ell$ bileşkesinin $P$'den geçen bir doğruya göre yansıma olduğunu gösterin. Aynısını, bu kez onlara paralel bir doğruyla, üç paralel doğru için gösterin.
:::

::: exercise exr:ipl-chasles-synthetic {level=3}
$\ell$, $m$ ve $n$, üçü birden aynı noktadan geçmeyen ve üçü birden paralel olmayan üç doğru olsun. Koordinat kullanmadan $\sigma_n \sigma_m \sigma_\ell$ bileşkesinin bir kayan yansıma olduğunu gösterin. @prop:ipl-two-reflections önermesindeki doğru çiftlerinin seçimindeki serbestlikten yararlanın.
:::

::: exercise exr:ipl-dihedral-mirrors {level=3}
$\ell$ ve $m$, $O$'dan geçen ve aralarındaki açı $\pi/k$ olan doğrular olsun, $k \ge 2$. $\sigma_\ell$ ve $\sigma_m$ yansımalarının $2k$ elemanlı bir grup ürettiğini ve bu grubun @thm:ipl-leonardo teoremindeki $D_k$ dihedral grubu olduğunu gösterin.
:::

::: exercise exr:ipl-finite-order {level=3}
Bir $n \ge 1$ için $f^n = \mathrm{id}$ ise $f$ izometrisinin mertebesi sonludur denir. Mertebesi sonlu olan bir izometrinin özdeşlik dönüşümü, bir yansıma ya da $2\pi$'nin rasyonel katı kadar bir dönme olduğunu gösterin.
:::

::: exercise exr:ipl-decompose-random {level=3 compute=true}
`examples/G2/isom` içine, @alg:ipl-decompose algoritmasının özdeşlik için $0$, bir yansıma için $1$, bir öteleme ya da dönme için $2$, bir kayan yansıma için $3$ yansıma döndürdüğünü kontrol eden bir test ekleyin. Testi $1000$ rastgele yansıma çarpımı üzerinde çalıştırın ve $1$, $2$ ve $3$ yansımanın çarpımlarında her türün kaç kez çıktığını sayın.
:::

::: exercise exr:ipl-chasles-motion {level=4 source=chasles1830}
Chasles teoremini uzay için söylemiştir. $f(x) = Ax + b$, $\mathbb{R}^3$'ün $\det A = 1$ olan bir izometrisi olsun. $f$'nin bir öteleme ya da bir vida hareketi olduğunu gösterin: bir doğru etrafında dönme ve ardından aynı doğru boyunca bir öteleme.
:::

::: exercise exr:ipl-bounded-orbit {level=4 source=weyl1952}
Weyl, bir rozet gibi sınırlı bir şeklin her simetrisinin merkezini sabit bıraktığını açıklar. $G$, düzlemin sonlu ya da sonsuz bir izometri grubu olsun ve bir $P$ noktasının $\{ g(P) : g \in G \}$ yörüngesi sınırlı olsun. $G$'nin bütün elemanlarının bir noktayı sabit bıraktığını gösterin. Yörüngeyi içeren en küçük kapalı daireyi kullanın ve bu dairenin tek olduğunu gösterin.
:::

::: exercise exr:ipl-napoleon {level=4 source=coxeter1967}
Bir $ABC$ üçgeninin kenarları üzerine, dışına doğru üç eşkenar üçgen çizin. Bunların merkezlerinin bir eşkenar üçgenin köşeleri olduğunu gösterin. Merkezler etrafındaki $2\pi/3$ kadar üç dönmenin çarpımını kullanın.
:::

## Konuşalım

- Öklid KAK'ı ispatlamak için bir üçgeni diğerinin üzerine taşıdı, Hilbert ise KAK'ı bir aksiyom yaptı. Bu bölümden sonra iki yoldan hangisini tercih ediyorsunuz ve neden?
- Bir duvar kâğıdı bir örüntüyü iki yönde, bir friz ise tek bir yönde tekrar eder. İzometrilerin beş türünden hangileri bir frizin simetrisi olabilir?
- Proje: sonlu bir simetri grubuna sahip bir binanın ya da bir bitkinin fotoğrafını çekin ve grubu @thm:ipl-leonardo ile bulun.
