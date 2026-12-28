---
title: Alıştırmalar
source: content/S22-statistics/03-standard-deviation/exercises.md
source_hash: "0e347944"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sdv-rms-list {level=1}
$-2$, 2, $-2$, 2 sayılarının ve 0, 0, 0, 4 sayılarının karesel ortalamasını bulun. Hangi listenin karesel ortalaması daha büyüktür, hangi listenin mutlak değerlerinin ortalaması daha büyüktür?
:::

::: exercise exr:sdv-small {level=1}
Her listenin ortalamasını ve standart sapmasını bulun.

(a) 5, 5, 5, 5. (b) 4, 6, 8, 10, 12. (c) 0, 10.
:::

::: exercise exr:sdv-guess {level=1}
Bir ilkokulun öğrencileri 6 ile 11 yaş arasındadır. Yaşlarının standart sapması için en olası sayı hangisidir: 0.2 yıl, 2 yıl ya da 20 yıl? Hesap yapmadan açıklayın.
:::

::: exercise exr:sdv-bonus {level=1}
Bir sınavda not ortalaması 58 ve standart sapma 11'dir. Her durumda yeni ortalamayı ve standart sapmayı verin.

(a) Her nota 7 puan eklenir. (b) Her not 1.5 ile çarpılır. (c) Her $x$ notu $100 - x$ olur.
:::

::: exercise exr:sdv-cheb-read {level=1}
Chebyshev eşitsizliğine göre, herhangi bir listenin en çok yüzde kaçı ortalamadan 3 ya da daha fazla standart sapma uzaktadır? En az yüzde kaçı ortalamadan 1.5 standart sapmadan daha az uzaktadır?
:::

::: exercise exr:sdv-buttons {level=1}
2, 4, 6 listesi için $\sigma$ ve $s$ değerlerini bulun. Hesap makinesinin hangi tuşu daha büyük sayıyı verir?
:::

::: exercise exr:sdv-table {level=2}
20 ailelik bir anket çocuk sayısını veriyor: 5 ailenin çocuğu yok, 8 ailenin bir, 5 ailenin iki, 2 ailenin üç çocuğu var. Kestirme yolu kullanarak aile başına çocuk sayısının ortalamasını ve standart sapmasını bulun.
:::

::: exercise exr:sdv-add-mean {level=2}
9 değerli bir listenin ortalaması 30 ve standart sapması 4'tür. Listeye onuncu bir değer olarak 30 eklenir. Yeni ortalamayı ve yeni standart sapmayı bulun.
:::

::: exercise exr:sdv-cheb-count {level=2}
200 değerli bir listenin ortalaması 50 ve standart sapması 10'dur.

(a) Uç noktalar dışarıda sayılmak üzere, en çok kaç değer 30 ile 70 arasındaki aralığın dışındadır?

(b) En çok kaç değer ortalamadan 15 ya da daha fazla uzaktadır?
:::

::: exercise exr:sdv-q-min {level=2}
3, 5, 10 listesi için $\frac13 \sum (x_i - c)^2$ ifadesini $c = 0$, 5 ve 6 için doğrudan hesaplayın. Sonra üç cevabı @prop:sdv-min ile kontrol edin.
:::

::: exercise exr:sdv-sample-est {level=2}
5 elmalık bir örneklemin kütleleri 152, 160, 147, 171 ve 155 g'dır. Örneklemin ortalamasını ve $s$ değerini bulun. Sonra $\sigma$ değerini bulun ve hangi sayının hasattaki bütün elmaların kütlesinin standart sapmasını tahmin ettiğini söyleyin.
:::

::: exercise exr:sdv-ozone-k {level=2}
Ozon ölçümlerinin ortalaması 42.1 ppb, standart sapması 32.8 ppb'dir. En yüksek ölçüm 168 ppb'dir. Bu değer ortalamanın kaç standart sapma üstündedir? 116 ölçüm arasında ortalamadan en az bu kadar uzak olan ölçümlerin sayısı hakkında Chebyshev eşitsizliği ne söyler?
:::

::: exercise exr:sdv-two-groups {level=3}
Her biri 10 öğrencili iki sınıfın not ortalamaları 60 ve 70'tir ve ikisinin de standart sapması 5'tir. 20 notun tamamının ortalamasını ve standart sapmasını bulun.
:::

::: exercise exr:sdv-range {level=3}
Bir listenin en küçük değeri $a$, en büyük değeri $b$ olsun. $\sigma \leq \frac{b - a}{2}$ olduğunu ispatlayın. Eşitliğin sağlandığı bir liste verin.
:::

::: exercise exr:sdv-sharp {level=3}
$2k^2$ bir doğal sayı olacak biçimde $k \geq 1$ bir sayı olsun. Değerlerinin ortalamadan en az $k$ standart sapma uzakta olan kesri tam olarak $\frac{1}{k^2}$ olan bir liste bulun.
:::

::: exercise exr:sdv-largest {level=3}
Her listede en az bir değerin ortalamadan en az bir standart sapma uzakta olduğunu, yani bir $i$ için $|x_i - \bar{x}| \geq \sigma$ olduğunu ispatlayın.
:::

::: exercise exr:sdv-bienayme {level=4 source=bienayme1853}
Bienaymé eşitsizliği $k\sigma$ yerine bir $t$ uzaklığıyla ifade etti.

(a) Bir listenin en çok $\frac{\sigma^2}{t^2}$ kesrinin ortalamadan $t > 0$ ya da daha fazla uzakta olduğunu ispatlayın.

(b) 299 gayzer bekleme süresinin varyansı 192.3'tür. 72.3 olan ortalamadan 30 dakika ya da daha fazla ayrılan bekleme süreleri için (a) ne verir? Bekleme süreleri 43 ile 108 dakika arasındadır; gerçekte böyle kaç bekleme süresi vardır?

(c) (a) maddesindeki sınırın bu veriler için neden zayıf olduğunu açıklayın.
:::

## Konuşalım

1. Standart sapmanın neden sapmaların karesini aldığını ve sonra neden karekök aldığını bir arkadaşınıza açıklayın. 1, 2, 4, 7, 11 listesini ve @fig:sdv-squares içindeki resmi kullanın.
2. Hesap makinenizde ya da bir hesap tablosunda iki standart sapma tuşunu bulun. Onları 1, 2, 3 listesinde deneyin ve hangisinin 0.816 verdiğini ve nedenini sınıfa açıklayın.
3. Gerçek verilerle küçük bir proje. Meteoroloji Genel Müdürlüğünün sitesinden iki şehir için bir ayın günlük en yüksek sıcaklıklarını santigrat derece olarak alın. Her şehir için ortalamayı ve standart sapmayı hesaplayın. Hangi şehrin havasının daha durağan olduğunu söyleyin ve günlerin yüzde kaçının ortalamadan en çok bir ve en çok iki standart sapma uzakta olduğunu kontrol edin.
