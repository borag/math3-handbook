---
title: "Köklerin toplamı ve çarpımı"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/index.md
source_hash: "ce2b33a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplamı 10, çarpımı 21 olan iki sayı bulun. Birkaç denemeyle cevap çıkar: $1 \cdot 9 = 9$, $2 \cdot 8 = 16$, $3 \cdot 7 = 21$. Sayılar 3 ve 7'dir. Ama denemeler her zaman işe yaramaz. Toplamı 10, çarpımı 20 olan iki sayı hangileridir? Toplamı 10, çarpımı 26 olan iki sayı hangileridir?

Deneme gerektirmeyen bir yöntem var. Toplamın yarısını, $5$'i alın ve karesini bulun: $25$. Çarpımı çıkarın: $25 - 21 = 4$. $4$'ün karekökü $2$'dir. Sayılar $5 + 2 = 7$ ve $5 - 2 = 3$'tür. @fig:vieta-opening yöntemin neden işe yaradığını gösteriyor. Kenarları 7 ve 3 olan dikdörtgeni uzun kenarı boyunca 5. birimden kesin ve kesilen şeridi üste taşıyın. Sonuç, bir köşesi eksik olan, kenarı 5 olan bir karedir. Eksik köşenin kenarı 2'dir.

::: figure fig:vieta-opening {fig=s15-vieta-opening width=1}
(a) Kenarları 7 ve 3 olan bir dikdörtgen. Çevresinin yarısı 10, alanı 21'dir. Kesik çizgi, 2 × 3 boyutlarında bir şerit keser. (b) Şerit üste taşınır. Şekil, kenarı 2 olan bir köşe karesi eksik, kenarı 5 olan bir karedir: $25 - 4 = 21$.
:::

Babil'deki yazıcılar bu türden problemleri yaklaşık 4000 yıl önce, yarıya bölme, kare alma ve kök alma gibi aynı adımlarla çözüyordu [@oconnor2000z]. Bu bölümde bu tür problemleri ikinci dereceden denklemlerle ilişkilendireceğiz. 3 ve 7 sayıları $x^2 - 10x + 21 = 0$ denkleminin kökleridir. Bunların toplamı $10$ ve çarpımı $21$ katsayılarda görünür. Bu her ikinci dereceden denklem için doğrudur ve denklemi çözmeden birçok sonuç verir.

::: note {for=teachers}
Kısım 1, Vieta formüllerini iki yolla ve $a(x - r)(x - s)$ çarpanlara ayrılmış biçimini ispatlar. Kısım 2 formülleri tersine çevirir: toplamı ve çarpımı verilen iki sayı tek bir denklemin kökleridir. Kısım 3, $r^2 + s^2$ gibi simetrik ifadeleri katsayılardan hesaplar. Kısım 4 köklerin işaretlerini katsayılardan okur ve bir çözümü hızlıca kontrol etmenin yollarını verir. Kısım 5 parametreli denklemleri ele alır. Formülleri söylemek kolaydır ve öğrenciler Kısım 2'deki zihinden çözmeyi sever. Sık görülen hata, formüllerin gerçek kök gerektirdiğini unutmaktır: önce her zaman diskriminantı hesaplayın. Kısım 5'ten sınıfa göre seçim yapın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. Vieta formüllerini söylemek ve ispatlamak, ikinci dereceden bir polinomu $a(x - r)(x - s)$ biçiminde yazmak;
2. toplamı ve çarpımı verilen iki sayıyı bulmak, basit denklemleri zihinden çözmek;
3. $r^2 + s^2$ ve $\frac1r + \frac1s$ gibi ifadeleri kökleri bulmadan katsayılardan hesaplamak;
4. denklemi çözmeden köklerin işaretlerini bulmak ve bir çözümü hızlıca kontrol etmek;
5. köklerle ilgili bir koşulun bir parametreyi belirlediği problemleri çözmek.

## Başlamadan önce

Bölüm 4'ten toplamın karesine (@thm:sp-square-sum) ihtiyacınız var. Bölüm 6'dan kökleri verilen denkleme (@prop:zp-given-roots) ihtiyacınız var. Bölüm 8'den kök formülüne (@thm:qf-formula), diskriminanta ve kök sayısına (@thm:qf-discriminant), çift katlı köke (@def:qf-double-root) ve indirgenmiş diskriminanta (@def:qf-reduced) ihtiyacınız var. Bölüm 10'dan toplamı verilen iki sayının en büyük çarpımına (@prop:mm-square-largest) ihtiyacınız var.
