---
title: Kürenin yüzey alanı
source: content/S12-geometry-and-transformations/12-cones-and-spheres/05-cone-sphere-area.md
source_hash: "3cf4203d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topun yüzeyini, koni gibi düz bir açınıma çeviremezsiniz. Bir portakal kabuğuyla deneyin: parçalar kırılır ve düz durmaz. Bu yüzden kürenin alanını başka bir yolla, hacminden buluruz.

## İnce piramitler

Yarıçapı $r$ ve merkezi $O$ olan bir topu birçok ince parçaya kesin. Her parçanın ucu $O$'dadır ve tabanı yüzeyin küçük bir parçasıdır, @fig:cone-thin-pyramids içindeki gibi. Parçalar küçükse her taban neredeyse düzdür. O zaman her parça, tepe noktası $O$ olan neredeyse bir piramittir ve yüksekliği neredeyse $r$'dir.

::: figure fig:cone-thin-pyramids {fig=s12-cone-thin-pyramids width=0.45}
Birçok ince piramide kesilmiş bir top. Her piramidin tepe noktası $O$ merkezindedir ve tabanı yüzeyin küçük bir parçasıdır. Yan ayrıtları yarıçaptır, bu yüzden yüksekliği neredeyse $r$'dir.
:::

::: theorem thm:cone-sphere-area (Kürenin yüzey alanı)
Yarıçapı $r$ olan bir **kürenin yüzey alanı** şudur:
$$S = 4\pi r^2.$$
:::

::: proof (Neden işe yarar)
Parçaların taban alanları $B_1, B_2, B_3$ ve böyle devam etsin. Bu alanların toplamı $S$ yüzey alanını verir. Her parça, yüksekliği $r$ olan neredeyse bir piramittir. Bu yüzden hacimleri neredeyse $\frac{1}{3}B_1 r$, $\frac{1}{3}B_2 r$ ve böyle devam eder. Parçalar birlikte topu doldurur, bu yüzden
$$\frac{4}{3}\pi r^3 \approx \frac{1}{3}B_1 r + \frac{1}{3}B_2 r + \dots = \frac{1}{3}r\,(B_1 + B_2 + \dots) = \frac{1}{3}rS.$$
Parçalar küçüldükçe hata istediğimiz kadar küçülür. Böylece $\frac{1}{3}rS = \frac{4}{3}\pi r^3$ olur. İki tarafı 3 ile çarpın ve $r$'ye bölün: $S = 4\pi r^2$.
:::

Bu akıl yürütme tam bir ispat değildir, çünkü “neredeyse” ifadesi özen ister. Sonraki kitaplar bunu kesin hâle getirir. Arşimet bu kuralı başka bir yolla, birçok dikkatli adımla ispatladı.

$4\pi r^2$ kuralı, bir topun yüzeyinin, merkezinden geçen bir dairenin $\pi r^2$ alanının dört katı olduğunu söyler. Bunu bir portakalla deneyebilirsiniz. Kâğıda, yarıçapı portakalınkine eşit dört daire çizin. Portakalı soyun ve daireleri kabuk parçalarıyla kaplayın. Kabuk yaklaşık dört daireyi doldurur.

Kural, Arşimet'in gurur duyduğu bir sonucu da verir. @fig:cone-in-cylinder içindeki topu saran silindirin eğri yan yüzünün alanı, @prop:cyl-cylinder-surface uyarınca $2\pi r \times 2r = 4\pi r^2$ olur. Yani topun yüzeyi, onu saran silindirin eğri yan yüzüyle tam olarak aynı alana sahiptir.

Yarıçapı 3 cm olan bir top için
$$S = 4 \times \pi \times 3^2 = 36\pi \approx 113.1\ \text{cm}^2.$$
$36\pi$ sayısı Kısım 4'teki hacimle aynıdır, ama birimler farklıdır: burada santimetrekare, orada santimetreküp. Başka yarıçaplar için iki sayı farklı olur.

::: example ex:cone-earth (Dünya'nın yüzeyi)
Dünya, yarıçapı 6370 km olan neredeyse bir toptur. Yüzeyinin alanı
$$S = 4 \times \pi \times 6370^2 \approx 4 \times 3.14 \times 40\,580\,000 \approx 510\,000\,000\ \text{km}^2.$$
Bunun yaklaşık onda yedisi denizdir.
:::

## Hacimden yarıçap

Bazen bir topun ne kadar aldığını bilirsiniz ve yarıçapını istersiniz. $V = \frac{4}{3}\pi r^3$ denklemini $r^3$ için çözün ve Bölüm 7'de gördüğünüz [[cube-root|küpkökü]] alın.

::: example ex:cone-litre-ball (Bir litrelik top)
Yuvarlak bir cam lambaya 1 litre, yani $1000\ \text{cm}^3$ sığmalıdır. Yarıçapı ne kadardır? $\frac{4}{3}\pi r^3 = 1000$ denkleminden şunu buluruz:
$$r^3 = \frac{3 \times 1000}{4\pi} \approx 238.7, \qquad r = \sqrt[3]{238.7} \approx 6.2\ \text{cm}.$$
Kontrol edin: $6.2^3 \approx 238.3$ ve bu, $238.7$'ye yakındır. Demek ki lambanın genişliği yaklaşık 12.4 cm'dir.
:::

## Daha büyük toplar

Bir topun yarıçapını iki katına çıkarın. Bütün uzunlukları iki katına çıkar. Bu yüzden S9'a göre yüzey alanı $2 \times 2 = 4$ katına, hacmi $2 \times 2 \times 2 = 8$ katına çıkar. Kurallar da aynısını gösterir: $4\pi (2r)^2 = 4 \times 4\pi r^2$ ve $\frac{4}{3}\pi (2r)^3 = 8 \times \frac{4}{3}\pi r^3$.

Demek ki büyük bir topta her santimetreküpe düşen yüzey, küçük bir toptakinden azdır. Bu yüzden büyük bir kavunun ağırlığına göre kabuğu küçüğünden azdır ve küçük su damlaları, aynı suyu içeren büyük bir su birikintisinden daha çabuk kurur.

::: pitfall pit:cone-area-volume (Alan için kare, hacim için küp)
Kim, bir topun yüzey alanını $\frac{4}{3}\pi r^3$ diye yazıyor. İki kuralı karıştırıyor. Alan kare birimlerle ölçülür, bu yüzden kuralında $r^2$ vardır. Hacim küp birimlerle ölçülür, bu yüzden kuralında $r^3$ vardır.
:::

::: check chk:cone-sphere-area
1. Yarıçapı 10 cm olan bir topun yüzey alanını bulun. Cevabı $\pi$ ile ve en yakın doğal sayıya yuvarlayarak verin.
2. Bir topun hacmi $288\pi\ \text{cm}^3$. Yarıçapını bulun.
3. Bir topun yarıçapı 3 ile çarpılıyor. Yüzey alanı ve hacmi kaç katına çıkar?
:::
