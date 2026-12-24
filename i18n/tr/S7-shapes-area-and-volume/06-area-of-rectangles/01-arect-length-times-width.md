---
title: Uzunluk çarpı genişlik
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/01-arect-length-times-width.md
source_hash: "f87ee3e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3'te dikdörtgenleri karelerle kapladınız ve kareleri saydınız. Kısa bir yol da buldunuz: satırları sayın, bir satırdaki kareleri sayın ve çarpın. Bu kısımda dikdörtgenin kenarları 2.5 cm ya da $\frac{3}{4}$ m gibi herhangi bir uzunlukta olabilir.

## Kare satırları

@fig:arect-decimal içindeki (a) resmine bakın. Dikdörtgen 5 cm uzunluğunda ve 3 cm genişliğindedir. 3 satırı vardır ve her satırda kenarı 1 cm olan 5 kare vardır. Yani $3 \times 5 = 15$ karesi vardır ve alanı 15 santimetrekare, yani $15\ \text{cm}^2$'dir. Bir kenara uzunluk, öbür kenara genişlik deriz. Genellikle uzunluk daha uzun kenardır ama hangisinin hangisi olduğu önemli değildir.

::: figure fig:arect-decimal {fig=s7-arect-decimal width=0.95}
(a) 5 cm'ye 3 cm'lik bir dikdörtgen: 15 kare. (b) 4 cm'ye 2.5 cm'lik bir dikdörtgen: 8 tam kare ve daha koyu boyalı 4 yarım kare. (c) 100 milimetrekareye bölünmüş bir santimetrekare.
:::

Şimdi (b) resmine bakın. Bu dikdörtgen 4 cm uzunluğunda ve 2.5 cm genişliğindedir. Dörder kareden oluşan 2 tam satır vardır ve bunlar 8 kare eder. Üstte 4 yarım karelik bir satır vardır ve bu da 2 kare eder. Alan $8 + 2 = 10\ \text{cm}^2$'dir. Şimdi iki uzunluğu çarpın: $4 \times 2.5 = 10$. Aynı sayıyı buluruz.

::: proposition prop:arect-area (Dikdörtgenin alanı)
Bir dikdörtgenin alanı, uzunluğu çarpı genişliğidir:
$$\text{alan} = \text{uzunluk} \times \text{genişlik}.$$
İki uzunluk da aynı birimde olmalıdır. Uzunluklar santimetre ise alan santimetrekare, metre ise alan metrekare olur. Kare için alan, kenar çarpı kenardır.
:::

::: proof (Neden işe yarar)
Tam santimetreler için dikdörtgenin satır sayısı genişliğe, her satırdaki kare sayısı da uzunluğa eşittir, tıpkı S3'teki gibi. Şimdi kenarların 4 cm ve 2.5 cm gibi bir ondalık basamağı olsun. Onları milimetreyle ölçün: 40 mm ve 25 mm. Bunlar doğal sayıdır, bu yüzden dikdörtgen her biri 40 milimetrekarelik 25 satırdır ve alanı $25 \times 40 = 1000\ \text{mm}^2$'dir. @fig:arect-decimal içindeki (c) resmi, $1\ \text{cm}^2$'nin her biri 10 milimetrekarelik 10 satır, yani $100\ \text{mm}^2$ olduğunu gösterir. Bu yüzden alan $1000 \div 100 = 10\ \text{cm}^2$'dir. Her uzunluğu milimetreye çevirince sayı 10 katına çıktı, bu yüzden küçük karelerin sayısı uzunluk çarpı genişliğin $10 \times 10 = 100$ katı oldu. Sonra yine 100'e böldük. Cevap uzunluk çarpı genişliktir.
:::

Aynı yol iki ondalık basamak için de işe yarar: kenarı milimetrenin onda biri olan karelerle ölçün. Böylece kural, cetvelle ölçebileceğiniz bütün uzunluklar için geçerlidir.

::: example ex:arect-card (Bir kartpostal)
Bir kartpostal 15 cm uzunluğunda ve 10.5 cm genişliğindedir. Alanı $15 \times 10.5 = 157.5\ \text{cm}^2$'dir. Çarpmak için 10.5'i 10 ve 0.5 diye ayırın: $15 \times 10 = 150$ ve $15 \times 0.5 = 7.5$, yani çarpım $150 + 7.5 = 157.5$'tir.
:::

::: example ex:arect-square-tile (Kare bir karo)
Kare bir karonun kenarları 1.2 m'dir. Alanı $1.2 \times 1.2 = 1.44\ \text{m}^2$'dir. Bu, bir buçuk metrekareden biraz azdır. Kenarları toplamayın: $1.2 + 1.2 = 2.4$ bir alan değildir.
:::

## Kenarları kesir olan dikdörtgenler

Bir kenar, metrenin bir [[fraction|kesri]] de olabilir. @fig:arect-fraction içindeki (a) resmine bakın. Büyük karenin kenarları 1 m'dir, bu yüzden alanı $1\ \text{m}^2$'dir. Kareyi 2 eşit sütuna ve 3 eşit satıra böleriz. Bu, 6 eşit parça verir, yani her parça $\frac{1}{6}\ \text{m}^2$'dir. Köşedeki boyalı dikdörtgen $\frac{1}{2}$ m uzunluğunda ve $\frac{1}{3}$ m genişliğindedir ve bu parçalardan biridir. Bu yüzden alanı $\frac{1}{6}\ \text{m}^2$'dir ve $\frac{1}{2} \times \frac{1}{3} = \frac{1}{6}$'dir.

::: figure fig:arect-fraction {fig=s7-arect-fraction width=0.8}
Bir metrekarenin içindeki dikdörtgenler. (a) $\frac{1}{2}$ m'ye $\frac{1}{3}$ m'lik dikdörtgen, 6 eşit parçadan 1'idir. (b) $\frac{3}{4}$ m'ye $\frac{2}{3}$ m'lik dikdörtgen, 12 eşit parçadan 6'sını kaplar.
:::

\(b) resminde kare 4 sütuna ve 3 satıra, yani 12 eşit parçaya bölünmüştür. Boyalı dikdörtgen $\frac{3}{4}$ m uzunluğunda ve $\frac{2}{3}$ m genişliğindedir. Üçer parçalık 2 satırı, yani 12 parçadan 6'sını kaplar ve alanı $\frac{6}{12} = \frac{1}{2}\ \text{m}^2$'dir. Uzunluk çarpı genişlik de $\frac{3}{4} \times \frac{2}{3} = \frac{6}{12} = \frac{1}{2}$ verir, yani aynı cevabı. Bu, S5, Bölüm 9'daki “bir parçanın bir parçası” resmidir.

::: pitfall pit:arect-units (İki kenar için de aynı birimi kullanın)
Bir kumaş parçası 2 m uzunluğunda ve 50 cm genişliğindedir. Eren $2 \times 50 = 100$ yazıyor. Ama 100 ne? İki uzunluk farklı birimlerdedir. 50 cm'yi 0.5 m'ye çevirin: alan $2 \times 0.5 = 1\ \text{m}^2$'dir. Ya da 2 m'yi 200 cm'ye çevirin: alan $200 \times 50 = 10\,000\ \text{cm}^2$'dir. İki cevap da doğrudur. Bunların neden aynı alan olduğunu Kısım 2 gösterir.
:::

::: check chk:arect-formula
1. Uzunluğu 7 cm ve genişliği 4.5 cm olan bir dikdörtgenin alanını bulun.
2. Kenarları 0.5 m olan bir karenin alanını bulun. Bu, bir metrekarenin kaçta kaçıdır?
3. Bir dikdörtgen $\frac{1}{2}$ m uzunluğunda ve $\frac{1}{4}$ m genişliğindedir. Onu bir metrekarenin içine çizin ve alanını bulun.
4. Bir kapı 2 m yüksekliğinde ve 80 cm genişliğindedir. Alanını metrekare cinsinden bulun.
:::
