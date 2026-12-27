---
title: Yönlendirmesi olmayan bir yüzey
source: content/N20-geometric-measure-theory/10-varifolds-allard/01-vrfd-opening.md
source_hash: "65481c9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kasaba bir üçgenin köşelerinde yer alıyor. Kasabalardan gelen yollar içerideki bir $p$ noktasında buluşuyor. Yolların toplam uzunluğunun en küçük olması için $p$ nerede olmalıdır? Kasabalar $a_1, a_2, a_3$ olsun ve $u_i = \frac{a_i - p}{|a_i - p|}$, $p$'den $a_i$'ye giden birim vektör olsun. $p$ noktası $v$ hız vektörüyle hareket ederse $|a_i - p|$ uzunluğu $-u_i \cdot v$ hızıyla değişir. Buna göre toplam uzunluğun değişim hızı şudur:
$$ - (u_1 + u_2 + u_3) \cdot v . $$ {#eq:vrfd-three-rate}
En iyi noktada bu, her $v$ için $0$'dır. Üç birim vektörün toplamı ancak ve ancak aralarındaki açılar $120°$ ise $0$ olur (@exr:vrfd-lean). Resim, @fig:vrfd-opening içindeki (a) resmidir.

::: example ex:vrfd-junctions (Üç doğru parçası ve dört doğru parçası)
*Üç doğru parçası.* $p \mapsto \sum_i |a_i - p|$ fonksiyonu dışbükeydir, çünkü her terimi dışbükeydir. Bu yüzden türevinin $0$ olduğu bir nokta bir minimumdur. Üç birim vektörün dengesi en kısa yıldızı bulur.

*Dört doğru parçası.* Birim karenin köşegenleri dik açıyla kesişir. Merkezdeki dört birim vektörün toplamı $0$'dır, bu yüzden merkez de dengededir ve dört uç noktalı en kısa yıldızı verir. Uzunluk $2\sqrt2 = 2.8284$ olur. Ama dört noktayı birleştirmenin tek yolu yıldız değildir. @fig:vrfd-opening içindeki (c) ağının, her birinde açıları $120°$ olan iki üçlü noktası vardır ve ortadaki doğru parçası karenin iki kenarına paraleldir. Eğik bir doğru parçasının yatay genişliği $\frac{1}{2\sqrt3}$, uzunluğu $\frac{1}{\sqrt3}$ olur. Buna göre ağın uzunluğu şudur:
$$ 4 \cdot \frac{1}{\sqrt3} + \Big( 1 - 2 \cdot \frac{1}{2 \sqrt3} \Big) = 1 + \sqrt3 = 2.7321 . $$ {#eq:vrfd-square-network}
Bu ağ iki köşegenden daha kısadır.
:::

Demek ki denge, birinci mertebeden bir koşuldur. Bütün uzayın küçük ve pürüzsüz bir hareketinin uzunluğu birinci mertebede değiştirmediğini söyler. Bir hareket, dört doğru parçalı bir noktayı üç doğru parçalı iki noktaya ayıramaz.

Uzayda bir sabun zarının yaprakları, ayrıtlar boyunca üçer üçer, $120°$'lik açılarla buluşur. Plateau bunu 1873'te deneylere dayanarak betimledi [@plateau1873], Taylor ise bir yüzyıl sonra en küçük alanlı kümelerin bir sınıfı için ispatladı [@taylor1976]. Nesneleri bu yüzeyler olan bir teori istiyoruz.

## Onu hangi ölçü betimler?

Sonlu çevreli kümeler betimlemez. Bir diskteki bir $E$ kümesinin sınırının (a) resmindeki üç doğru parçası olduğunu varsayalım. Üçlü noktanın çevresini küçük bir çember üzerinde bir kez dolanın. Çember sınırı üç kez keser ve her kesişte $E$'den tümleyene ya da tümleyenden $E$'ye geçer. Üç değişimden sonra, aynı noktada olduğumuz hâlde, sınırın başlangıçtakine göre öbür tarafındayızdır. Demek ki böyle bir küme yoktur.

Akımlar bir yönlendirme görür. Her doğru parçasına bir yön ve $1$ katlılığını verin. Toplamın sınırında üçlü noktanın katsayısı $\pm 1 \pm 1 \pm 1$ olur. Bu bir tek sayıdır, dolayısıyla $0$ değildir. Şeklin, zarın bitmediği noktada bir sınırı vardır.

Üç doğru parçası üzerindeki $\mathcal{H}^1$ ölçüsünün yönlendirmeye ihtiyacı yoktur. Ama yalnızca bu ölçüyü tutarsak, sonraki kısmın bir zikzak çizgiyle gösterdiği gibi, limit alırken bir şey kaybederiz. Çare, her noktadaki teğet doğruyu verinin bir parçası olarak tutmaktır. Bu, ikililer üzerinde bir ölçü verir: bir nokta ve $0$'dan geçen, yönü olmayan bir doğru.

::: check chk:vrfd-opening
1. Düzlemdeki beş birim vektör bir düzgün beşgenin köşelerini gösteriyor. Beş doğru parçasından oluşan yıldız dengede midir? Bunun en kısa ağ olup olmadığını tahmin edebilir misiniz?
2. Üç doğru parçası $p$'de $90°$, $135°$ ve $135°$ açılarıyla buluşuyor. $p$'nin hangi yöndeki küçük bir hareketi toplam uzunluğu küçültür?
3. Küçük çemberle yapılan akıl yürütme bir karenin iki köşegenini neden dışlamaz?
:::
