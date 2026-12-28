---
title: "Toplam olasılık kuralı"
source: content/S21-counting-and-probability/08-given-information/04-cnd-total.md
source_hash: "e352a642"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fabrikada cıvata yapan üç makine var. 1. makine cıvataların yarısını, 2. makine $\%30$'unu, 3. makine $\%20$'sini yapıyor. 1. makinenin cıvatalarının $\%2$'si kusurlu. 2. makinede bu pay $\%3$, 3. makinede $\%5$. Günlük üretimden rastgele bir cıvata alınıyor. Bu cıvatanın kusurlu olma olasılığı nedir? Her makine için cevabı biliyoruz. Bu kısım üç cevabı bir araya getirir.

## Örnek uzayı bölmek

::: definition def:cnd-partition (Parçalanış) {lean="none: the school name for a finite family of pairwise disjoint events whose union is the whole sample space"}
$B_1, B_2, \dots, B_k$ olayları ayrık olduğunda ve birleşimleri $\Omega$ olduğunda, bu olaylar örnek uzayın bir parçalanışıdır. O zaman her çıktı bu olayların tam birinde bulunur.
:::

Üç makine bir parçalanış verir: her cıvata tam olarak bir makineden gelir. Bir $B$ olayı ve onun tümleyeni $B^{c}$, her zaman $k = 2$ olan bir parçalanış verir.

::: theorem thm:cnd-total (Toplam olasılık kuralı)
$B_1, \dots, B_k$, $\Omega$'nın bir parçalanışı olsun ve her $i$ için $P(B_i) > 0$ olsun. O zaman her $A$ olayı için şu eşitlik geçerlidir:
$$ P(A) = P(B_1) \cdot P(A \mid B_1) + P(B_2) \cdot P(A \mid B_2) + \dots + P(B_k) \cdot P(A \mid B_k). $$
:::

::: proof
$A$'nın her çıktısı tam olarak bir $B_i$ içinde bulunur. Bu yüzden $A$, $A \cap B_1, \dots, A \cap B_k$ olaylarının birleşimidir ve $B_i$ olayları ayrık olduğu için bu olaylar da ayrıktır. Toplama kuralına göre şu eşitlik geçerlidir:
$$ P(A) = P(A \cap B_1) + \dots + P(A \cap B_k). $$
Çarpma kuralına göre her $i$ için $P(A \cap B_i) = P(B_i) \cdot P(A \mid B_i)$ olur.
:::

Buna **toplam olasılık kuralı** denir. Sözle: $A$'nın olasılığı, koşullu olasılıklarının ağırlıklı ortalamasıdır ve ağırlıklar parçaların olasılıklarıdır. Parçalar yalnızca $B$ ve $B^{c}$ olduğunda kural şöyle yazılır:
$$ P(A) = P(B) \cdot P(A \mid B) + P(B^{c}) \cdot P(A \mid B^{c}). $$

## Kuralın ağacı

Bir ağaç şemasında $B_1, \dots, B_k$ parçaları birinci aşamanın dallarıdır ve $A$ ikinci aşamanın bir sonucudur. Her $P(B_i) \cdot P(A \mid B_i)$ çarpımı, $A$'da biten bir yoldur. Kural bu yolları toplar.

::: example ex:cnd-bolts (Kusurlu cıvatalar)
Başlangıçtaki cıvatalar için ağaç @fig:cnd-total içinde görülüyor. “Kusurlu” ile biten yollar şunu verir:
$$ P(\text{kusurlu}) = 0.5 \cdot 0.02 + 0.3 \cdot 0.03 + 0.2 \cdot 0.05 = 0.010 + 0.009 + 0.010 = 0.029. $$
Demek ki bütün cıvataların $\%2.9$'u kusurludur.
:::

::: figure fig:cnd-total {fig=s21-cnd-total width=0.8}
Cıvataların ağacı. Birinci aşama makinedir ve olasılıkları 0.5, 0.3 ve 0.2'dir. İkinci aşama “kusurlu” ya da “iyi” olur ve her makinenin koşullu olasılıklarını taşır. “Kusurlu” ile biten üç yolun olasılıkları 0.010, 0.009 ve 0.010'dur ve toplamları 0.029'dur.
:::

Cıvataları sayarak da aynı sayıyı buluruz ve bu iyi bir kontroldür. 1000 cıvata düşünün. 1. makine 500 tane yapar ve bunların $\%2$'si, yani 10 cıvata kusurludur. 2. makine 300 tane yapar, 9 tanesi kusurludur. 3. makine 200 tane yapar, 10 tanesi kusurludur. Böylece 1000 cıvatanın 29'u kusurludur.

::: example ex:cnd-two-bags (Zarla seçilen bir torba)
Birinci torbada 3 kırmızı ve 1 mavi pul var. İkinci torbada 1 kırmızı ve 2 mavi pul var. Bir zar atın. 1 ya da 2 gelirse birinci torbadan, aksi hâlde ikinci torbadan bir pul alın. Kırmızı pul gelme olasılığını bulun.

Parçalanış “torba 1” ve “torba 2” olaylarıdır ve olasılıkları $\frac{1}{3}$ ve $\frac{2}{3}$ olur. Buna göre şunu buluruz:
$$ P(\text{kırmızı}) = \frac{1}{3} \cdot \frac{3}{4} + \frac{2}{3} \cdot \frac{1}{3} = \frac{1}{4} + \frac{2}{9} = \frac{17}{36} \approx 0.47. $$
Pullar eş olasılıklı değildir. İkinci torbadaki bir kırmızı pul, birinci torbadaki bir kırmızı puldan daha sık alınır, bu yüzden 7 pulu sayarak sonuca varamayız.
:::

::: example ex:cnd-second-heart (İkinci kart)
İki kart geri koymadan çekiliyor. İkinci kartın kupa olma olasılığını bulun.

Birinci karta göre ayırın: kupa ya da kupa değil. Birinci kart kupaysa kalan 51 kartın 12'si kupadır. Birinci kart başka bir kartsa 51 kartın 13'ü kupadır. Buna göre şunu buluruz:
$$ P(\text{ikinci kart kupa}) = \frac{13}{52} \cdot \frac{12}{51} + \frac{39}{52} \cdot \frac{13}{51} = \frac{156 + 507}{2652} = \frac{663}{2652} = \frac{1}{4}. $$
Bu sayı, @ex:eql-second-card örneğinin simetriyle bulduğu gibi, birinci kart için olan sayıyla aynıdır.
:::

::: pitfall pit:cnd-plain-mean (Ağırlıksız ortalama)
Üç makinenin kusurlu payları $\%2$, $\%3$ ve $\%5$'tir. Bunların aritmetik ortalaması $\frac{2 + 3 + 5}{3} \approx \%3.3$'tür ama doğru cevap $\%2.9$'dur. Aritmetik ortalama, üç makinenin aynı sayıda cıvata yaptığını varsayar. Toplam olasılık kuralı her payı kendi parçasının olasılığıyla ağırlıklandırır. Aritmetik ortalama yalnızca parçalar eş olasılıklı olduğunda doğrudur.
:::

::: check chk:cnd-total
1. Okul günlerinin $\%60$'ında hava kurudur. Otobüs kuru günlerin $\%10$'unda, yağışlı günlerin $\%30$'unda geç kalır. Belirli bir günde otobüsün geç kalma olasılığını bulun.
2. Bir madenî para atılıyor. Tura gelirse bir zar, yazı gelirse iki zar atılıyor. En az bir altı gelme olasılığını bulun.
3. @ex:cnd-two-bags içinde kuralı değiştirin: çift sayı gelirse birinci torbadan alın. Kırmızı pul gelme olasılığını bulun.
4. Bir sınıfta öğrencilerin $\%40$'ı satranç kulübünde. Kulüp üyelerinin $\%75$'i, diğerlerinin $\%50$'si bulmacayı sever. Sınıfın hangi payı bulmacayı sever?
:::
