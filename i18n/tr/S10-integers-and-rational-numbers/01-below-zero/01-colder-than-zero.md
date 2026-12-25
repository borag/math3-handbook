---
title: Sıfırdan daha soğuk
source: content/S10-integers-and-rational-numbers/01-below-zero/01-colder-than-zero.md
source_hash: "6bd1732d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Su, santigrat ölçeğinde 0 derecede donar. Soğuk bir kışta hava bundan çok daha soğuk olabilir. Hava durumunda o zaman “eksi 4 derece” ya da “sıfırın altında 4 derece” denir ve termometredeki sıvının ucu 0 çizgisinin altında kalır. Böyle bir sıcaklığı, karşılaştırma yapabileceğimiz ve hesapta kullanabileceğimiz kısa tek bir sayıyla nasıl yazabiliriz?

## Ortasında sıfır olan ölçekler

Cetvel 0'dan başlar ve yalnızca bir yönde ilerler. Termometrenin ölçeği farklıdır. Bu ölçekte 0 ortadadır ve ölçek iki yönde devam eder: daha sıcak için yukarı, daha soğuk için aşağı. 0'ın 4 derece üstündeki çizgi de 4 derece altındaki çizgi de “0'dan 4 derece uzakta”dır, ama bunlar aynı sıcaklık değildir. Bu yüzden bu ölçekteki bir sayı iki bilgi gerektirir: 0'dan ne kadar uzakta olduğu ve 0'ın hangi tarafında bulunduğu.

Sıfırın üstündeki bir sıcaklığı eskisi gibi yazarız: sıfırın üstünde 4 derece $4$ °C'dir. Sıfırın altındaki bir sıcaklığı ise önüne kısa yatay bir çizgi koyarak yazarız: sıfırın altında 4 derece $-4$ °C'dir. $-4$ sayısını “negatif dört” diye okuruz. Günlük dilde “eksi dört” de denir. Bu çizgi negatif işaretidir. @fig:bz-opening ile gösterilen termometreye yeniden bakın. Termometre sabah $-4$ °C'yi, öğlen ise $2$ °C'yi gösterir.

Başka pek çok ölçeğin de sıfırı ortadadır. @fig:bz-scales bunlardan ikisini gösteriyor. Bir binada sokak düzeyindeki kat çoğunlukla 0. kattır, zemin altındaki katlar ise $-1$ ve $-2$ numaralı katlardır. Haritalardaki yükseklikler deniz seviyesinden ölçülür. Denizin 12 m üzerindeki bir kuş $12$ m yükseklikte, su yüzeyinin 12 m altındaki bir dalgıç ise $-12$ m'dedir.

::: figure fig:bz-scales {fig=s10-bz-scales width=0.95}
Ortasında sıfır olan iki ölçek. (a) Bir binanın katları: 0. kat sokak düzeyindedir, $-1$ ve $-2$ numaralı katlar zemin altındadır. (b) Deniz seviyesinin üstündeki ve altındaki yükseklikler, metre cinsinden. Tekne $0$ m'de, kuş $12$ m'de, dalgıç $-12$ m'de ve balık $-33$ m'dedir.
:::

::: definition def:bz-negative-positive (Pozitif ve negatif sayılar) {lean="none: school language for the numbers on the two sides of 0; Lean has the integers and the rational numbers with their order"}
Bir **pozitif sayı**, 0'ın 1 ile aynı tarafında bulunan $4$, $2.5$ veya $\tfrac{3}{4}$ gibi bir sayıdır. Bir **negatif sayı** ise 0'ın öbür tarafında bulunan $-4$, $-2.5$ veya $-\tfrac{3}{4}$ gibi bir sayıdır. Negatif bir sayıyı önüne negatif işareti koyarak yazarız. 0 sayısı ne pozitif ne de negatiftir.
:::

Önceki kitaplarda kullandığınız sayılar pozitif sayılar ve 0'dır. Bazen bir pozitif sayının hangi tarafta olduğunu vurgulamak için $+4$ örneğindeki gibi önüne artı işareti koyarız. $+4$ ve $4$ aynı sayıdır.

::: example ex:bz-readings (Ölçüm değerlerini sayıyla yazmak)
1. Bir derin dondurucu yiyecekleri sıfırın altında 18 derecede saklar. İçinin sıcaklığı $-18$ °C'dir.
2. Ölü Deniz, deniz seviyesinin yaklaşık 430 m altındadır. Yüksekliği yaklaşık $-430$ m'dir.
3. Bir otoparkın zemin altında üç katı var. En alt kat $-3$ numaralı kattır.
4. Bir yaz gününde hava $31$ °C'dir; bunu $+31$ °C olarak da yazabiliriz.
:::

Ortasında sıfır olan bir ölçekteki her ölçüm değeri üç türden biridir. Sıfır düzeyinin üstünde, altında ya da sıfır düzeyindedir. Dolayısıyla her sayı pozitif, negatif ya da 0'dır ve bunlardan yalnızca biridir.

::: example ex:bz-not-negative (Örnek olmayan bir durum)
0 bir negatif sayı mıdır? Hayır. $0$ °C sıcaklık sıfırın altında değildir, üstünde de değildir. Sıfır düzeyindedir. Bu yüzden 0 ne negatif ne de pozitiftir. $-0$ yazmak yeni bir sayı vermez: sıfırın 0 derece altı, sıfırın 0 derece üstüyle aynı sıcaklıktır.
:::

## Sıfırı ve pozitif tarafı seçmek

İki taraflı bir ölçek iki seçim gerektirir. Önce sıfır düzeyini seçeriz. Sonra hangi tarafın pozitif olduğunu seçeriz. Sıcaklıklarda ve yüksekliklerde genellikle yukarı yön pozitif seçilir. Bir banka hesabında elinizdeki para pozitif, borcunuz negatiftir. 30 liralık bir borç $-30$ olur.

::: example ex:bz-write-signed (Bir ölçüm değerini işaretli sayıyla yazmak)
Bir denizaltı, deniz yüzeyinin 75 m altındadır. Yüksekliğini bir sayı olarak yazın.

Adım 1. Sıfır düzeyini bulun. Denizdeki yükseklikler deniz yüzeyinden ölçülür, bu yüzden yüzey $0$ m'dir.

Adım 2. Pozitif tarafı bulun. Yukarı yön pozitiftir, bu yüzden yüzeyin üstündeki yükseklikler pozitiftir.

Adım 3. Sayıyı yazın. Denizaltı, sıfır düzeyinden negatif tarafta 75 m uzaktadır. Bu yüzden yüksekliği $-75$ m'dir.
:::

Aynı üç adım her ölçekte işe yarar. Sıfır başka bir yerde seçilirse aynı yer başka bir sayı alır. @sec:signed-changes bu konuya geri döner.

::: pitfall pit:bz-drop-sign (İşareti atlamayın)
$-4$ °C ile $4$ °C sıcaklıklarında aynı rakam vardır, ama aralarında 8 derece fark vardır. Soğuk bir günde bu fark, yolun buz tutması ile tutmaması arasındaki farktır. İşaret sayının bir parçasıdır. Onu her seferinde yazın ve her seferinde okuyun.
:::

::: check chk:bz-colder-than-zero
1. Her ölçüm değerini bir sayıyla yazın: sıfırın altında 9 derece; denizden 250 m yukarısı; zeminin altındaki ikinci kat; 45 liralık bir borç.
2. Şu sayılardan hangileri pozitif, hangileri negatif, hangisi ise hiçbiri değildir: $7$, $-0.5$, $0$, $-12$, $+3$, $\tfrac{2}{5}$?
3. Bir balık, göl yüzeyinin 40 m altında yüzüyor. Yükseklikleri gölün yüzeyinden ölçün. Balığın yüksekliği nedir?
4. Leo şöyle diyor: “$-3$ °C, $3$ °C'den daha sıcaktır, çünkü iki sayıda da 3 var.” Haklı mı? Açıklayın.
:::
