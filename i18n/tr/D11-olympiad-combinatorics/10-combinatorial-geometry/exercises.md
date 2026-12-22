---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/exercises.md
source_hash: "b626c5d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cgeo-corners-count {level=1}
(a) Genel konumdaki üç ya da daha fazla noktanın dışbükey örtüsünün en az üç köşesi olduğunu gösterin. (b) 3'ten 8'e kadar her $m$ için, örtüsünün tam olarak $m$ köşesi olan, genel konumda 8 nokta bulun.
:::

::: exercise exr:cgeo-chain-run {level=1}
@alg:cgeo-hull algoritmasını $(0, 0)$, $(2, 3)$, $(3, 1)$, $(5, 4)$, $(6, 0)$, $(1, 6)$ altı noktası üzerinde çalıştırın. Her çıkarmayı, onu doğuran noktayla birlikte yazın ve ortaya çıkan örtüyü bulun.
:::

::: exercise exr:cgeo-regions-six {level=1}
Altı doğru genel konumdadır. Bu doğrular kaç bölge oluşturur, bunlardan kaçı sınırlı, kaçı sınırsızdır? Genel konumdaki yedinci bir doğrunun 7 bölge eklediğini kontrol edin ve bunlardan kaçının sınırlı olduğunu bulun.
:::

::: exercise exr:cgeo-pick-check {level=1}
L biçimindeki kafes çokgeninin köşeleri $(0, 0)$, $(5, 0)$, $(5, 2)$, $(2, 2)$, $(2, 5)$ ve $(0, 5)$ noktalarıdır. $B$ ve $I$ değerlerini sayın ve @eq:cgeo-pick eşitliğini, iki dikdörtgenden elde ettiğiniz alanla kontrol edin.
:::

::: exercise exr:cgeo-visible-count {level=1}
$1 \le a, b \le 6$ olan 36 $(a, b)$ noktasının kaçı orijinden görünür? $a = 6$ olan gizli noktaları listeleyin ve her biri için onu gizleyen görünür noktayı söyleyin.
:::

::: exercise exr:cgeo-comb-small {level=1}
(a) Bir nöbetçinin, 4 ya da 5 köşeli her çokgeni gözetleyebildiğini gösterin. (b) İki nöbetçiye ihtiyaç duyan, 6 köşeli bir çokgen çizin ve bir nöbetçinin neden yetmediğini açıklayın.
:::

::: exercise exr:cgeo-convex-count {level=2}
$n \ge 5$ nokta genel konumda olsun. Bu noktaların 4 noktalı alt kümelerinden en az $\binom{n}{5} / (n - 4)$ tanesinin dışbükey konumda olduğunu gösterin. (Her beş noktalı küme için @prop:php-klein önermesini kullanın ve dört noktalı bir kümenin kaç kez sayıldığını hesaplayın.)
:::

::: exercise exr:cgeo-two-colour-regions {level=2}
Düzlemde, herhangi bir konumda, sonlu sayıda doğru çizilmiştir. Bölgelerin iki renkle, uzunluğu sıfırdan büyük ortak bir kenarı olan iki bölge farklı renkte olacak biçimde boyanabileceğini gösterin. (Her doğruya bir yön verin ve bölgenin bir noktasını solunda bulunduran doğruları sayın.)
:::

::: exercise exr:cgeo-halving-count {level=2}
$n$ çift olsun ve $n$ nokta genel konumda olsun. Yarılayan doğru, noktalardan ikisinden geçen ve her yanında $(n - 2)/2$ nokta bulunan doğrudur. Her noktanın bir yarılayan doğru üzerinde olduğunu gösterin ve en az $n/2$ yarılayan doğru bulunduğunu çıkarın.
:::

::: exercise exr:cgeo-windmill-hull {level=2}
$P$, $S$'nin örtüsünün bir köşesi olsun. Yel değirmenini, $P$'den geçen ve $S$'nin bütün diğer noktalarını sağında bırakan bir doğruyla başlatın. (a) Doğru yalnızca bir noktadan geçtiği her anda solunda hiç nokta bulunmadığını gösterin. (b) Pivotların tam olarak örtünün köşeleri olduğunu gösterin. (c) $S$'nin bir noktası örtünün içinde olduğunda bu başlangıcın başarısız olduğunu çıkarın.
:::

::: exercise exr:cgeo-angles {level=2}
Her çokgenin, açısı $180°$'den küçük olan en az üç köşesi olduğunu gösterin. İki ispat verin: biri @thm:cgeo-triangulation teoreminden sonraki açı toplamıyla, diğeri köşelerin dışbükey örtüsüyle.
:::

::: exercise exr:cgeo-two-ears {level=2}
Bir üçgenlemenin kulağı, iki kenarı çokgenin sınırı üzerinde olan üçgendir. $n \ge 4$ köşeli bir çokgenin her üçgenlemesinin en az iki kulağı olduğunu gösterin. (Çokgenin kenarlarını sayın ve her üçgenin kaç tanesini taşıyabileceğine bakın.)
:::

::: exercise exr:cgeo-pick-equilateral {level=2}
Üç köşesi de kafes noktalarında olan bir eşkenar üçgen bulunmadığını gösterin. (@eq:cgeo-pick ile bulunan alanı, $s^2$ bir tam sayı olmak üzere $\frac{\sqrt{3}}{4} s^2$ alanıyla karşılaştırın.)
:::

::: exercise exr:cgeo-isosceles-small {level=2}
@prop:cgeo-isosceles önermesinin dilini, $m = 4$ olan düzgün sekizgen için kullanın. (a) Hangi yay üçlüleri iyi-ikiz üçgenler verir? (b) Yayları $3, 3, 2$ olan bir üçgen kullanan, 4 iyi-ikiz üçgenli bir ayrışım bulun. (c) Böyle bir üçgen kullanmayan, 4 iyi-ikiz üçgenli bir ayrışım bulun.
:::

::: exercise exr:cgeo-pick-cases {level=2}
@thm:cgeo-pick teoreminin ispatındaki 3. adımı tamamlayın. (a) Bir kafes üçgeni $T$'nin köşelerinden birinin, $T$'yi içeren ve kenarları kafes doğruları üzerinde olan en küçük dikdörtgenin de bir köşesi olduğunu gösterin. (b) $T$'nin bu dikdörtgende duruşunun bütün biçimlerini listeleyin. Her durumda dikdörtgeni, $T$ ile dik kenarları kafes doğruları üzerinde olan dik üçgenlerin ve en çok bir daha küçük dikdörtgenin birleşimi olarak yazın. (c) Her durumda $T$ için Pick formülünü çıkarın.
:::

::: exercise exr:cgeo-windmill-code {level=2 compute=true}
examples/D11/hull içindeki `Windmill` fonksiyonunu kullanın. Genel konumda 8 noktadan oluşan 100 rastgele küme alın. Her küme ve 0'dan 7'ye kadar her $k$ sayısı için yel değirmenini solunda $k$ nokta olacak biçimde başlatın ve bir tam dönüş içinde 8 noktanın hepsinin pivot olup olmadığını kaydedin. Hangi $k$ değerleri her küme için işe yarıyor? Cevabı @lem:cgeo-turn ile açıklayın.
:::

::: exercise exr:cgeo-hull-code {level=2 compute=true}
examples/D11/hull içindeki `Hull` fonksiyonunu kullanın. $n = 10, 100, 1000, 10\,000, 100\,000$ için koordinatları $\{0, 1, \dots, 10^6\}$ kümesinden olan $n$ rastgele nokta alın ve her $n$ için 20 küme üzerinden ortalama köşe sayısını bulun. $n$ on kat büyüdüğünde ortalama nasıl değişiyor?
:::

::: exercise exr:cgeo-chain-proof {level=3}
@alg:cgeo-hull algoritmasının genel konumdaki noktalar için doğru olduğunu ispatlayın. Okunan nokta sayısı üzerinden tümevarım kullanın. $j$. noktadan sonra alt zincirin, ilk $j$ noktanın örtüsünün alt kısmının köşelerini listelediğini gösterin ve aynısını üst zincir için yapın.
:::

::: exercise exr:cgeo-lattice-pentagon {level=3}
Her dışbükey kafes beşgeninin içinde bir kafes noktası bulunduğunu gösterin.
:::

::: exercise exr:cgeo-circle-three {level=3}
$2n + 3$ nokta verilmiştir. Hiçbir üçü bir doğru üzerinde, hiçbir dördü bir çember üzerinde değildir. Noktalardan üçünden geçen ve içinde tam olarak $n$, dışında tam olarak $n$ nokta bulunan bir çember olduğunu gösterin.
:::

::: exercise exr:cgeo-lines-triangles {level=3}
$n \ge 3$ doğru genel konumda olsun. Her doğrunun, üçgen olan en az bir bölgenin kenarı olduğunu gösterin ve en az $n/3$ bölgenin üçgen olduğunu çıkarın.
:::

::: exercise exr:cgeo-pentagon-nine {level=4 source=kalbfleisch1970}
Genel konumdaki 9 noktalık her kümenin dışbükey konumda 5 nokta içerdiğini gösterin ve hiçbir 5'i dışbükey konumda olmayan, genel konumda 8 nokta bulun. İlk önermeyi E. Makai ispatladı. J. D. Kalbfleisch, J. G. Kalbfleisch ve R. G. Stanton 1970'te bir ispat yayımladı.
:::

::: exercise exr:cgeo-reeve {level=4 source=reeve1957}
$r \ge 1$ tam sayısı için $T_r$, köşeleri $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$ ve $(1, 1, r)$ olan dörtyüzlü olsun. $T_r$'nin köşelerinden başka kafes noktası olmadığını ve hacminin $r/6$ olduğunu gösterin. Bir kafes çokyüzlüsünün hacminin, içindeki ve sınırındaki kafes noktalarının sayılarının bir fonksiyonu olmadığını çıkarın. Bu dörtyüzlüler J. E. Reeve'e aittir.
:::

## Konuşalım

- Bu bölümün birkaç ispatı, bir doğrunun iki yanındaki noktaları sayar ve doğru hareket ederken sayıyı izler. Bir arkadaşınızla hangi ispatların bunlar olduğunu ve Pick teoreminde doğrunun rolünü neyin oynadığını konuşun.
- Sanat galerisi teoremini bir arkadaşınıza kâğıttan bir çokgenle öğretin. Arkadaşınız çokgeni üçgenlesin ve köşeleri boyasın, sonra en küçük renk sınıfının köşelerine nöbetçi olarak bozuk paralar koysun.
- Küçük proje: examples/D11/hull programını, yel değirmenini adım adım metinle çizecek ve on tam dönüş boyunca her noktanın kaç kez pivot olduğunu sayacak biçimde genişletin.
