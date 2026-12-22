---
title: "Brown hareketinin yol özellikleri"
source: content/P4-stochastic-processes/11-brownian-paths/index.md
source_hash: "090bde6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Brown yolu alın ve onu büyütün. $c^{-1/2} B_{ct}$ ölçeklemesi gereğince resmin dağılımı her büyütmede aynıdır. @fig:bpth-opening içindeki resim, simüle edilmiş bir yola en hızlı hareket ettiği yerde yaklaşır ve yol orada, aynı uzunlukta tipik bir parçadan çok daha fazla tırmanır.

::: figure fig:bpth-opening {fig=p4-bpth-opening width=1.0 panels=3}
$2^{20}$ adımlı, simüle edilmiş tek bir yol, numpy tohumu $4$ ile, uzunlukları (a) $1$, (b) $2^{-6}$ ve (c) $2^{-12}$ olan üç pencerede. Her pencere bir öncekinin içinde, gri bantta yer alır. $u$ sayısı pencerenin geçen kısmıdır ve yükseklikler, pencere uzunluğunun karekökü birim alınarak verilmiştir. (c) penceresi, $2^{-12}$ süresi boyunca en büyük artımın, yani $4.55$ birimlik artımın bulunduğu anda başlar. Bütün panellerin eksenleri aynıdır.
:::

En büyük artım ne kadar büyüktür? Yol uzun bir sürede ne kadar uzağa gider? Sıfırları ve maksimumları nerededir? @cor:bmc-holder gereğince yolların $\frac12$'nin altındaki her Hölder mertebesi vardır ve @prop:bmc-half gereğince hiçbir aralıkta $\frac12$ mertebesi yoktur. Bu bölüm bu sınırda kesin cevaplar verir.

İspatların çoğu aynı üç aracı kullanır. Ayrık aralıklar üzerindeki artımlar bağımsızdır; bu, ikinci Borel-Cantelli lemması yoluyla alt sınırlar verir. Gauss kuyruğu, birincisi yoluyla üst sınırlar verir. Yolun yalnızca ilk anına bağlı olan bir olayın olasılığı ise $0$ ya da $1$'dir.

$\log$ logaritması doğal logaritmadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Brown hareketinin sabit tutulan bir anda, bir an sonrasına baksanız bile, yeniden başladığını ispatlamak ve bir 0-1 yasası çıkarmak;
- Lévy'nin $[0, 1]$ üzerindeki kesin süreklilik modülünü ifade etmek ve ispatlamak;
- yinelenmiş logaritma yasasını büyük zamanlarda ifade etmek ve ispatlamak ve onu zaman terslemesiyle küçük zamanlara taşımak;
- sayılabilir sayıda andan bütün anlara geçmek ve bu adımın nerede başarısız olduğunu söylemek;
- yerel maksimumların kesin yerel maksimum olduğunu ve yoğun bulunduğunu, sıfır kümesinin ise kapalı, sınırsız ve Lebesgue ölçüsü 0 olduğunu göstermek;
- $\int B \, dB$'nin neden yolun bir Stieltjes integrali olmadığını açıklamak.

## Ön koşullar

P1'den iki Borel-Cantelli lemması (Bölüm 2) gerekir. P3'ten σ-cebirlerinin bağımsızlığı (Bölüm 3), toplamlar için Lévy eşitsizliği (Bölüm 4) ve değişmezlikleri ve karesel değişimiyle birlikte Brown hareketi (Bölüm 13) gerekir. N6'dan Tonelli teoremi, N3'ten Riemann-Stieltjes integrali gerekir. Bölüm 10'da yolların Hölder mertebeleri vardır (@cor:bmc-holder). Bazı alıştırmalar ayrıca koşullu beklenen değerleri (P3, Bölüm 9), monoton fonksiyonlar üzerine Lebesgue teoremini (N6) ve merkezî binom katsayısının sınırlarını (P1, Bölüm 12) kullanır.
