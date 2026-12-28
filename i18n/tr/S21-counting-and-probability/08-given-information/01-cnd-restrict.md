---
title: "Örnek uzayı daraltmak"
source: content/S21-counting-and-probability/08-given-information/01-cnd-restrict.md
source_hash: "01c626c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zar, bir perdenin arkasında atılıyor. Altı gelme olasılığı $\frac{1}{6}$ olur. Sonra bir arkadaşınız bakıyor ve şöyle diyor: “Sayı çift.” Artık yalnızca 2, 4 ve 6 mümkündür ve bunlar hâlâ eş olasılıklıdır. Yani altı gelme olasılığı şimdi $\frac{1}{3}$ olur. Haber zarı değiştirmedi. Bildiklerimizi değiştirdi ve olasılık, bildiklerimizi ölçer.

## Yeni örnek uzay

Bir $B$ olayının gerçekleştiğini öğrendiğimizde, $B$'nin dışındaki çıktılar artık mümkün değildir. $B$'deki çıktılar kalır ve haberde bunlardan birini ötekinden daha olası yapan hiçbir şey yoktur. Bu yüzden $\Omega$'nın çıktıları eş olasılıklı ise $B$'nin çıktıları da eş olasılıklıdır ve $B$ yeni örnek uzay olur.

Bir $A$ olayı, çıktı hem $A$'da hem $B$'de olduğunda gerçekleşmiş olur. Bu, eş olasılıklı çıktılar için şu kuralı verir:
$$ P(A \text{; koşul: } B) = \frac{|A \cap B|}{|B|}. $$
$|\Omega|$'ya değil $|B|$'ye böleriz, çünkü yeni örnek uzay $B$'dir.

::: example ex:cnd-dice (Toplam 8 iken iki zarın aynı gelmesi)
İki zar atılıyor ve toplamın 8 olduğunu öğreniyoruz. İki zarın aynı gelme olasılığı nedir?

@sec:eql-space içinde “toplam 8” olayı $B = \{(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)\}$ idi ve 5 çıktısı vardı. “İki zar aynı” olayının 6 çıktısı vardır ve bunlardan yalnızca $(4, 4)$, $B$'dedir. Yani toplamın 8 olduğu bilindiğinde iki zarın aynı gelme olasılığı $\frac{1}{5}$ olur. Haberden önce bu olasılık $\frac{6}{36} = \frac{1}{6}$ idi. @fig:cnd-restrict sayımı gösteriyor.
:::

::: figure fig:cnd-restrict {fig=s21-cnd-restrict width=0.6}
“Toplam 8” haberi, iki zarın 36 çıktısından 5'ini tutar ve ötekileri gri yapar. Kalan 5 hücreden birinde iki zar aynıdır. Bu yüzden iki zarın aynı gelme olasılığı $\frac{1}{5}$ olur.
:::

Tablonun geri kalanı artık önemli değildir. Yalnızca $B$'nin 5 hücresi sayılır ve bunlardan biri olayın içindedir.

Baştaki soru da aynı türden bir sayımdır. Büyük çocuk başta yazılırsa örnek uzay $\{\mathrm{EE}, \mathrm{EK}, \mathrm{KE}, \mathrm{KK}\}$ kümesidir. Dört ailenin eş olasılıklı olduğunu varsayın. Haber $B = \{\mathrm{EK}, \mathrm{KE}, \mathrm{KK}\}$ olayıdır ve “iki kız” olayı $\{\mathrm{KK}\}$ kümesidir. Kesişimlerinde bir çıktı vardır, bu yüzden olasılık $\frac{1}{3}$ olur.

::: example ex:cnd-face (Resimli kartlar arasında bir papaz)
52 kartlık bir desteden bir kart çekiliyor. Kartın resimli bir kart olduğunu öğreniyoruz: vale, kız ya da papaz. Kartın papaz olma olasılığı nedir?

12 resimli kart vardır ve bunlardan 4'ü papazdır. Olasılık $\frac{4}{12} = \frac{1}{3}$ olur. Haberden önce bu olasılık $\frac{4}{52} = \frac{1}{13}$ idi. Şimdi soruyu ters çevirin: kartın papaz olduğunu öğreniyoruz. Kartın resimli kart olma olasılığı nedir? Her papaz bir resimli karttır, bu yüzden olasılık 1'dir.
:::

Son örnek, sıranın önemli olduğunu gösterir. “Resimli kart iken papaz” ile “papaz iken resimli kart” farklı sorulardır ve cevapları da farklıdır. @sec:cnd-reverse buraya geri döner.

## Sıklık tabloları

Aynı kural, insanları sayan bir tablo için de geçerlidir. Bir gruptan rastgele bir kişi seçtiğimizde her kişi eş olasılıklı bir çıktıdır. Bu durumda tablonun bir satırı ya da bir sütunu bir olaydır ve “kişi bu satırda” haberi, satırı yeni örnek uzay yapar.

::: example ex:cnd-revision (Tekrar kursu ve sınav)
Bir okul, bir sınavdan önce tekrar kursu açtı. Sınava giren 200 öğrenciden 80'i kursa gitti. Tablo sonuçları gösteriyor.

| | Kursa gitti | Kursa gitmedi | Toplam |
|---|---:|---:|---:|
| Geçti | 72 | 48 | 120 |
| Kaldı | 8 | 72 | 80 |
| Toplam | 80 | 120 | 200 |

Rastgele bir öğrenci seçiliyor. Öğrencinin geçmiş olma olasılığı $\frac{120}{200} = 0.6$'dır. Öğrencinin kursa gittiğini öğrenirsek yalnızca 80 öğrencilik sütun sayılır ve bunların 72'si geçmiştir. Yani olasılık $\frac{72}{80} = 0.9$'dur. Öğrencinin kursa gitmediğini öğrenirsek olasılık $\frac{48}{120} = 0.4$'tür.
:::

Tablo, kursun öğrencileri geçirdiğini ispatlamaz. Belki kursu seçen öğrenciler bütün derslerinde daha çok çalışmıştır. Bir sıklık tablosu, iki olayın ne sıklıkla birlikte görüldüğünü gösterir. Neyin neye yol açtığını göstermez.

::: pitfall pit:cnd-older (Haber ve geliş biçimi)
Baştaki $\frac{1}{3}$ cevabı, haberin tam olarak ne olduğuna bağlıdır. Bunun yerine “büyük çocuk bir kız” haberini öğrendiğimizi varsayın. O zaman yeni örnek uzay $\{\mathrm{KE}, \mathrm{KK}\}$ kümesidir ve iki kız olma olasılığı $\frac{1}{2}$'dir. “En az biri kız” haberi üç aileyi tutar. “Büyük olan kız” haberi yalnızca ikisini tutar. Her seferinde yeni örnek uzayı yazın ve sözcüklerden tahmin yürütmeyin.
:::

::: check chk:cnd-restrict
1. Bir zar atılıyor ve sayının en az 3 olduğunu öğreniyoruz. Sayının çift olma olasılığını bulun.
2. İki madenî para atılıyor ve en az birinin tura geldiğini öğreniyoruz. İkisinin de tura gelme olasılığını bulun.
3. @ex:cnd-revision içinde, geçen bir öğrenci rastgele seçiliyor. Bu öğrencinin kursa gitmiş olma olasılığını bulun.
4. İki zar atılıyor ve kırmızı zarın 6 geldiğini öğreniyoruz. Toplamın en az 10 olma olasılığını bulun.
:::
