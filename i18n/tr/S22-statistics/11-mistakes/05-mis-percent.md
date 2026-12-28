---
title: "Yanıltan yüzdeler"
source: content/S22-statistics/11-mistakes/05-mis-percent.md
source_hash: "2021b5f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzdeleri hesaplamak kolaydır, yanlış okumak da kolaydır. Yüzdelerle yapılan hataların çoğu, bütünün, yani tabanın, hiç söz edilmeden değişmesinden gelir. Bu kısım, S9'daki [[percent-change|yüzde değişim]] kavramını kullanır.

## Puanlar ve yüzdeler

::: definition def:mis-points (Yüzde puan)
Bir oran $\%p_1$ değerinden $\%p_2$ değerine değişsin. $p_2 - p_1$ farkı, @sec:sty-bias kısmındaki gibi, [[percentage-point|yüzde puan]] cinsinden değişimdir. Oranın yüzde değişimi $\frac{p_2 - p_1}{p_1} \cdot \%100$ olur.
:::

::: example ex:mis-points (Bir faiz oranı)
Bir banka faiz oranını %4'ten %6'ya çıkarıyor. Artış 2 yüzde puandır. Oranın yüzde değişimi $\frac{6 - 4}{4} = \%50$ olur. “Faiz oranı %2 arttı” diyen bir haber belirsizdir: %4'ün %2'si yalnızca 0.08 yüzde puandır.
:::

İki sayı farklı hikâyeler anlatabilir. Oyların %2'sinden %4'üne çıkan bir parti yalnızca 2 yüzde puan kazanmıştır ama payını ikiye katlamıştır. Özenli bir haber ikisini birden verir ya da iki oranı da verir.

## Bağıl risk ve mutlak risk

::: example ex:mis-risk (İki katına çıkan bir risk)
Bu örnekteki sayılar gerçek veri değildir. Bir çalışma, bir ilacın nadir görülen bir yan etkinin riskini 10 000 kişide 1'den 10 000 kişide 2'ye çıkardığını buluyor. Bir manşet şöyle diyor: “İlaç riski iki katına çıkarıyor.” Bu, %100'lük bir artıştır. Mutlak artış 10 000 kişide 1 kişidir, yani 0.01 yüzde puandır. İlaç, kullanan her 100 kişiden 1'inde ciddi bir hastalığı önlüyorsa, yarar zararın 100 katıdır.
:::

İki riskin oranı, burada 2, bağıl risktir. Bir bağlantının ne kadar güçlü olduğunu söyler. Risklerin farkı, burada 0.0001, ilacı kullanma kararı için önem taşıyan sayıdır. Nadir bir olayın yalnızca bağıl riskini veren bir haber, küçük bir değişimi büyük gösterir.

## Art arda değişimler

Bir fiyat %50 artıyor, sonra %50 azalıyor. Başladığı yere döndü mü? Hayır. Sıradaki önerme nedenini gösterir.

::: proposition prop:mis-successive (Art arda değişimler çarpılır)
$x > 0$ olan bir nicelik önce $a \cdot \%100$, sonra $b \cdot \%100$ değişsin. Burada $a > -1$ ve $b > -1$ olsun. Son değeri $x(1 + a)(1 + b)$ olur. Toplam değişim $\bigl((1 + a)(1 + b) - 1\bigr) \cdot \%100 = (a + b + ab) \cdot \%100$ olur, $(a + b) \cdot \%100$ değil.
:::

::: proof
$a \cdot \%100$ değişim $x$'i $x + a x = x(1 + a)$ yapar. İkinci değişim bu yeni değere uygulanır, bu yüzden $x(1 + a)$'yı $x(1 + a)(1 + b)$ yapar. Açınca $(1 + a)(1 + b) - 1 = a + b + ab$ bulunur.
:::

İkinci yüzde, yeni bir tabanın yüzdesidir. Değişimlerin çarpılmasının nedeni budur. $ab$ terimi, değişimin değişimidir. $a$ ve $b$ küçükken küçüktür, bu yüzden küçük yüzdelerde $a + b$ toplamı iyi bir yaklaşımdır. Büyük yüzdelerde değildir.

::: corollary cor:mis-up-down (Bir artış ve eşit bir azalış)
$0 < p < 1$ olmak üzere, $p \cdot \%100$ artışın ardından $p \cdot \%100$ azalış gelirse başlangıç değerinin $1 - p^2$ kadarı kalır. Yani nicelik başladığından daha düşük bir değerde biter.
:::

::: proof
@prop:mis-successive önermesini $a = p$ ve $b = -p$ ile kullanın: $(1 + p)(1 - p) = 1 - p^2 < 1$.
:::

%50 artan 200 liralık bir fiyat 300 lira olur. Sonra %50 azalış, 300'ün yarısını alır ve 150 lira bırakır. Bu, başlangıcın $1 - 0.5^2 = 0.75$ kadarıdır. %20 artış ve %20 azalış, başlangıcın $1 - 0.04 = 0.96$ kadarını bırakır. %25 artıştan sonra eski fiyata dönmek için fiyatın %20 azalması gerekir, çünkü $1.25 \cdot 0.8 = 1$.

::: proposition prop:mis-undo (Eski değere döndüren değişim)
Bir nicelik $a > 0$ olmak üzere $a \cdot \%100$ artarsa, onu geri getiren azalış $\frac{a}{1 + a} \cdot \%100$ kadardır ve bu, $a \cdot \%100$'den küçüktür.
:::

::: proof
$(1 + a)(1 + b) = 1$ olacak şekilde bir $b$ gerekir, bu yüzden $1 + b = \frac{1}{1 + a}$ ve $b = \frac{1}{1 + a} - 1 = -\frac{a}{1 + a}$ olur. $1 + a > 1$ olduğu için $\frac{a}{1 + a}$ kesri $a$'dan küçüktür.
:::

::: pitfall pit:mis-mean-change (Yüzde değişimlerin ortalaması)
Bir fon bir yılda %10 büyüyor, ertesi yıl %10 küçülüyor. Bir haber, iki yıllık ortalama değişimin %0 olduğunu söylüyor. Ama @cor:mis-up-down sonucuna göre fonun değeri başlangıcın $0.99$ katıdır: %1 kaybetmiştir. Yüzde değişimlerin ortalaması toplam değişimi vermez. Bunun yerine $1 + a$ çarpanlarını çarpın.
:::

## Gizli tabanlı yüzdeler

Bir yüzde ancak tabanıyla birlikte bir anlam taşır. “Kazaların %60'ı evin 10 km çevresinde oluyor” gibi bir cümle, evin yakınındaki yollar için bir uyarı gibi duyulur. Ama sürüşün çoğu evin yakınında yapılır, bu yüzden kazaların çoğu da orada olur. Tehlikeyi karşılaştırmak için kazaların payına değil, sürülen kilometre başına orana bakmamız gerekir. Aynı biçimde, “bir ödülü kazananların yarısı A okuluna gitti” cümlesi, bütün adayların ne kadarının A okuluna gittiğini bilmedikçe pek az şey söyler.

Aynı soru, Kısım 2'deki Berkeley verisini de açıklar: kadınların %30.4'ü, farklı oranlara sahip altı bölümü karıştıran bir tabanın yüzdesidir.

::: check chk:mis-percent
1. Okula yürüyerek giden öğrencilerin payı %30'dan %24'e düşüyor. Değişimi yüzde puan ve yüzde cinsinden verin.
2. Bir gömlek 400 lira. Fiyatı %25 artırılıyor, sonra %25 indiriliyor. Son fiyatı bulun.
3. Bir kentin nüfusu on yılda %20 azalıyor. Eski büyüklüğüne ulaşması için nüfusun yüzde kaç artması gerekir?
:::
