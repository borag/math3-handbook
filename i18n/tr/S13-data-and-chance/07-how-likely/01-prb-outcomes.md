---
title: Eş olasılıklı çıktılar
source: content/S13-data-and-chance/07-how-likely/01-prb-outcomes.md
source_hash: "9e0bdd4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo bir zar atıyor. Zar 1, 2, 3, 4, 5 ya da 6 gösterebilir, başka bir şey gösteremez. Atıştan önce hiç kimse hangi sayının geleceğini bilmez. Leo hangi sayının daha olası olduğunu bile söyleyemez, çünkü zarın altı yüzü noktaları dışında her bakımdan aynıdır. Her yüzün üste gelme olabilirliği aynıdır.

## Çıktılar

Rastgele deney, sonucunu önceden kestiremediğimiz bir eylemdir. Zar atmak, madenî para atmak ya da bir torbadan çekmek bunun örnekleridir. Olası her sonuç bir çıktıdır. Bir deneyi anlatmak için önce bütün çıktılarını sıralarız.

- Bir madenî para atışının iki çıktısı vardır: tura (H) ve yazı (T). Harfler, resimlerdeki gibi İngilizce “heads” ve “tails” sözcüklerinden gelir.
- Bir zar atışının altı çıktısı vardır: 1, 2, 3, 4, 5 ve 6.
- Mai'nin torbasından bir çekilişin altı çıktısı vardır, her pul için bir tane. Pulları numaralandırırsak çıktılar kırmızı 1, kırmızı 2, kırmızı 3, mavi 1, mavi 2 ve yeşildir.

Liste olası her sonucu içermeli ve her sonuç yalnızca bir kez yer almalıdır. Bir zar için “1, 2, 3, 4, 5” listesi çok kısadır. “çift, 6, tek” listesi 6'yı iki kez sayar, çünkü 6 çifttir.

::: definition def:prb-equally-likely (Eş olasılıklı çıktılar) {lean="none: the school word for outcomes of an experiment of chance that all have the same chance, decided by symmetry and not by a formula"}
Bir deneyin hiçbir çıktısının gerçekleşme olabilirliği bir diğerininkinden büyük değilse bu çıktılara **eş olasılıklı çıktılar** denir.
:::

Çıktıların eş olasılıklı olduğuna deneyin yapılış biçimine bakarak karar veririz. Zar bir küptür ve küpün bir dönüşü herhangi bir yüzü başka herhangi bir yüze götürür, bu yüzden hiçbir yüz özel değildir. Bir madenî paranın iki yüzü aynı biçime ve kütleye sahiptir. Bir torbadaki pullar aynı boyuttadır ve ele aynı gelir, ayrıca çekmeden önce torbayı sallarız. Bu gerekçeler ispat değildir. Gerçek zarın, paranın ya da torbanın bir modelidir. Bölüm 8 modeli deneylerle sınar.

::: example ex:prb-cards (1'den 10'a bir kart)
On kartın üzerinde 1'den 10'a kadar sayılar yazılıdır. Kartlar aynı boyuttadır ve iyice karıldıktan sonra yüzü aşağı bakacak biçimde durur. Mai bir kart alıyor. Çıktılar 1, 2, 3, ..., 10 sayılarıdır. Hiçbir kartın olabilirliği bir diğerininkinden büyük değildir, bu yüzden on çıktı eş olasılıklıdır.
:::

::: example ex:prb-pin (Örnek olmayan bir durum: bir raptiye)
Leo bir raptiyeyi masaya düşürüyor. Raptiye ya ucu yukarı bakacak biçimde ya da ucu aşağıda, yan yatmış olarak düşer. Bu iki çıktı eş olasılıklı değildir, çünkü raptiyenin iki tarafı aynı değildir: yuvarlak başı ağırdır, ucu incedir. Raptiyenin biçimine bakarak “ucu yukarı” olabilirliğini kimse söyleyemez. Bölüm 8 bunu bir deneyle bulur.
:::

## Parçaları farklı büyüklükte çarklar

Çark, merkezi etrafında dönen bir oku olan bir dairedir. Ok durduğunda dairenin bir parçasını gösterir. Aynı büyüklükteki parçaların olabilirliği aynıdır. Daha büyük bir parçanın olabilirliği daha büyüktür. @fig:prb-spinners ile gösterilen çarkta kırmızı parça dairenin yarısıdır, mavi ve yeşil parçalar ise dörtte birer parçadır.

::: figure fig:prb-spinners {fig=s13-prb-spinners width=0.9}
(a) Üç parçalı bir çark. Kırmızı (R) dairenin yarısıdır, mavi (B) ve yeşil (G) dörtte birer parçadır. Üç renk eş olasılıklı değildir. (b) Aynı çark, kırmızı yarısı iki çeyreğe bölünmüş hâliyle. Şimdi dairenin dört eşit parçası vardır ve dört parça eş olasılıklı çıktılardır.
:::

(a) içindeki çarkın üç rengi eş olasılıklı değildir: kırmızının olabilirliği mavininkinin iki katıdır. Ama kırmızı yarıyı (b) içindeki gibi iki çeyreğe bölebiliriz. O zaman dört çeyrek dört eş olasılıklı çıktıdır ve kırmızı bunlardan ikisini alır. Bu yöntem, parçaları dairenin basit kesirleri olan her çarkta işe yarar.

::: example ex:prb-spinner-cut (Bir çarkı eşit parçalara bölmek)
Bir çarkın üç parçası var: sarı dairenin $\tfrac{1}{2}$'i, beyaz $\tfrac{1}{3}$'i ve siyah $\tfrac{1}{6}$'idir. Bu çark için eş olasılıklı çıktılar bulun.

Adım 1. Üç kesri ortak paydayla yazın: $\tfrac{1}{2} = \tfrac{3}{6}$, $\tfrac{1}{3} = \tfrac{2}{6}$ ve $\tfrac{1}{6} = \tfrac{1}{6}$.

Adım 2. Daireyi her biri $60^\circ$ olan 6 eşit parçaya bölün.

Adım 3. Sarı parçalardan 3'ünü, beyaz 2'sini ve siyah 1'ini alır. Kontrol edin: $3 + 2 + 1 = 6$.

6 parça eş olasılıklı çıktılardır. Sarı bunlardan 3'ünde, beyaz 2'sinde ve siyah 1'inde gerçekleşir.
:::

Aynı fikir açılıştaki torba için de işe yarar. Üç renk eş olasılıklı değildir ama altı pul eş olasılıklıdır. Bu yüzden renkleri değil pulları sıralarız.

::: pitfall pit:prb-colours (Pulların yerine renkler)
Leo şöyle diyor: “Torbada kırmızı, mavi ve yeşil pullar var. Bu üç çıktı eder, yani her rengin olabilirliği $\tfrac{1}{3}$.” Ama torbada 3 kırmızı pul ve 1 yeşil pul var, bu yüzden kırmızı yeşilden daha olasıdır. Renkler eş olasılıklı çıktılar değildir. Saymadan önce şunu sorun: “Listemdeki her çıktının olabilirliği aynı mı?” Değilse, listeyi olabilirlikleri aynı olan daha küçük çıktılara bölün. Tek tek pullar ya da bir çarkın eşit parçaları buna örnektir.
:::

::: check chk:prb-outcomes
1. MATHS sözcüğünün beş harfi eşit kartlara yazıldıktan sonra bir harf alıyorsunuz. Çıktıları sıralayın.
2. İki zarın “toplam 2” ve “toplam 7” çıktıları eş olasılıklı mı? S8'deki 36 yolu kullanın.
3. Bir çark $\tfrac{3}{4}$ beyaz ve $\tfrac{1}{4}$ siyahtır. Onu kaç eşit parçaya bölmelisiniz ve bunların kaçı beyazdır?
4. Leo bir zarın çıktılarını “küçük (1, 2, 3)”, “büyük (4, 5, 6)” ve “altı” diye sıralıyor. Listesinde ne yanlış?
:::
