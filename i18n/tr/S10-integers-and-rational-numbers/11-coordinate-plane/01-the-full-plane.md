---
title: Düzlemin tamamı
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/01-the-full-plane.md
source_hash: "cf5c98e9"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir sayı doğrusu her sayıya bir nokta, her noktaya da bir sayı verir. Bu, bir termometre ya da bir yol için yeterlidir; bunlarda hareket tek bir yönde ileri ve geri olur. Bir harita, ekran ya da satranç tahtası için iki yön gerekir. Bir kâğıt yaprağında bir yeri bulmak için iki sayıya ihtiyacımız vardır: biri “yatay”, biri de “düşey” konum için. Bu yüzden iki sayı doğrusu alıp birbirini kesecek şekilde çizeriz.

::: definition def:quad-plane (Koordinat düzlemi) {lean="none: the school picture of the plane as two crossed number lines; Mathlib models the plane as the product type ℚ × ℚ or ℝ × ℝ of pairs"}
Yatay bir sayı doğrusu çizin; pozitif sayılar 0'ın sağında olsun. Bu doğrunun 0 noktasından geçen düşey bir sayı doğrusu çizin; pozitif sayılar 0'ın üstünde olsun. İki doğruda da aynı birimi kullanın. Bu iki doğru, çevrelerindeki düz kâğıt yaprağının bütün noktalarıyla birlikte **koordinat düzlemi**ni oluşturur. Yatay doğruya $x$ ekseni, düşey doğruya $y$ ekseni, kesiştikleri noktaya da orijin (başlangıç noktası) denir.
:::

İki eksen de Bölüm 1'deki anlamıyla birer sayı doğrusudur. Her birinin pozitif ve negatif yarısı vardır. $x$ ekseninde negatif sayılar orijinin solundadır. $y$ ekseninde negatif sayılar orijinin altındadır. $x$ ve $y$ adları burada yalnızca iki eksenin adıdır. Harfler, S11'de sayıların yerine kullanılır.

## Bir noktanın koordinatları

Düzlemde bir $A$ noktası alın. $A$'dan geçen düşey bir doğru çizin. Bu doğru $x$ eksenini tek bir sayıda keser; bu sayıya $a$ deyin. $A$'dan geçen yatay bir doğru çizin. Bu doğru $y$ eksenini tek bir sayıda keser; bu sayıya $b$ deyin. Bunu $A(a, b)$ ya da $A = (a, b)$ diye yazarız. $a$ sayısı $A$'nın birinci koordinatı, $b$ sayısı da ikinci koordinatıdır. Orijin $(0, 0)$ noktasıdır.

@fig:quad-plot, $A(-2, 3)$ noktasını gösteriyor. $A$'dan geçen düşey doğru $x$ eksenini $-2$'de, $A$'dan geçen yatay doğru da $y$ eksenini 3'te keser. Birinci koordinat, noktanın sağa ya da sola ne kadar uzakta olduğunu söyler. İkinci koordinat, ne kadar yukarıda ya da aşağıda olduğunu söyler.

::: figure fig:quad-plot {fig=s10-quad-plot width=0.62}
$A(-2, 3)$ noktası: orijinden başlayın, 2 birim sola, sonra 3 birim yukarı ilerleyin. $B(3, -1)$ noktası: 3 birim sağa, sonra 1 birim aşağı ilerleyin.
:::

::: proposition prop:quad-one-pair (Bir nokta, bir ikili)
Koordinat düzlemindeki her noktaya tam olarak bir $(a, b)$ sıralı ikilisi karşılık gelir. Rasyonel sayılardan oluşan her $(a, b)$ ikilisi tam olarak bir nokta verir.
:::

::: proof
Bir $A$ noktası alın. $A$'dan geçen tam olarak bir düşey doğru vardır ve bu doğru $x$ eksenini tam olarak bir noktada keser. Sayı doğrusu her noktaya bir sayı verdiği için bu nokta, $x$ eksenindeki tam olarak bir $a$ sayısının yeridir. Aynı şekilde, $A$'dan geçen tek yatay doğru, $y$ ekseninde tam olarak bir $b$ sayısı verir. Böylece $A$'nın tam olarak bir $(a, b)$ ikilisi vardır. Şimdi bir $(a, b)$ ikilisi alın. $a$ sayısının $x$ ekseninde bir yeri vardır ve bu yerden geçen tam olarak bir düşey doğru vardır. $b$ sayısının $y$ ekseninde bir yeri vardır ve bu yerden geçen tam olarak bir yatay doğru vardır. Bir düşey doğru ile bir yatay doğru tam olarak bir noktada kesişir. Bu nokta, koordinatları $(a, b)$ olan noktadır.
:::

Önerme, düzlem ile ikililerin birebir eşleştiğini söyler. Böylece $(-2, 3)$ noktasından sanki ikilinin kendisiymiş gibi söz edebilir, noktalar hakkında bilgi edinmek için ikililerle hesap yapabiliriz.

::: example ex:quad-plane (Noktalar ve koordinatları)
1. Orijin $O(0, 0)$ noktasıdır.
2. $C(4, 0)$ noktası $x$ ekseni üzerinde, orijinin 4 birim sağındadır. $x$ ekseni üzerindeki her noktanın ikinci koordinatı 0'dır.
3. $D(0, -2)$ noktası $y$ ekseni üzerinde, orijinin 2 birim altındadır. $y$ ekseni üzerindeki her noktanın birinci koordinatı 0'dır.
4. $E(-1.5, -2.5)$ noktası 1.5 birim solda ve 2.5 birim aşağıdadır. Koordinatlar ondalık gösterimle ya da kesirle de yazılabilir.
5. $(\tfrac{1}{2}, -\tfrac{3}{4})$ noktası yarım birim sağda ve dörtte üç birim aşağıdadır.
:::

::: example ex:quad-plane-non (Örnek olmayan bir durum)
Mia, $(2, 3)$ ve $(3, 2)$ noktalarının aynı nokta olduğunu söylüyor, çünkü ikisi de 2 ve 3 sayılarını kullanıyor. Bunlar aynı değildir. $(2, 3)$ noktası 2 birim sağda ve 3 birim yukarıdadır. $(3, 2)$ noktası 3 birim sağda ve 2 birim yukarıdadır. İki sayının sırası da ikilinin bir parçasıdır. $(2, 3)$ ve $(3, 2)$ ikilileri ancak $2 = 3$ ve $3 = 2$ olsaydı eşit olurdu; bu ise yanlıştır.
:::

İki $(a, b)$ ve $(c, d)$ ikilisi ancak $a = c$ ve $b = d$ olduğunda aynı noktayı adlandırır. Bu, önermeden çıkar: bir noktanın yalnızca bir ikilisi vardır.

## Bir noktayı işaretleme yöntemi

::: example ex:quad-method-plot (Bir noktayı adım adım işaretlemek)
$A(-2, 3)$ noktasını işaretleyin.

Adım 1. Orijinden başlayın.

Adım 2. Birinci koordinatı, $-2$'yi okuyun. Bu sayı negatiftir, bu yüzden $x$ ekseni boyunca 2 birim sola ilerleyin. Şimdi $x$ ekseninde $-2$ sayısının bulunduğu yerdesiniz.

Adım 3. İkinci koordinatı, 3'ü okuyun. Bu sayı pozitiftir, bu yüzden $y$ eksenine paralel olarak 3 birim yukarı ilerleyin.

Adım 4. Noktayı işaretleyin ve adını yazın: $A(-2, 3)$.

Adım 5. Kontrol: $A$'dan $x$ eksenine aşağı doğru düşey bir doğru çizin. Bu doğru ekseni $-2$'de keser. $A$'dan $y$ eksenine yatay bir doğru çizin. Bu doğru ekseni 3'te keser.
:::

Önceden çizilmiş bir noktanın koordinatlarını okumak için yolu tersine izleyin. Noktadan $x$ eksenine doğru dümdüz aşağı ya da yukarı gidin ve birinci koordinatı okuyun. Sonra $y$ eksenine doğru yatay olarak dümdüz gidin ve ikinci koordinatı okuyun.

::: pitfall pit:quad-order (Önce yana, sonra yukarı)
Birinci koordinat her zaman $x$ ekseni boyunca yatay harekettir. İkincisi her zaman yukarı ya da aşağı harekettir. Bunu hatırlamanın iyi bir yolu: merdivenleri çıkmadan önce koridorda yürürsünüz. Önce yukarı giderseniz $(-2, 3)$, farklı bir nokta olan $(3, -2)$'ye dönüşür.
:::

::: check chk:quad-the-full-plane
1. Orijinin koordinatlarını ve $x$ ekseninde onun 5 birim solundaki noktanın koordinatlarını verin.
2. Orijinden $(4, -3)$ noktasına nasıl ulaşılacağını açıklayın.
3. Şu noktalardan hangileri $y$ ekseni üzerindedir: $(0, 7)$, $(7, 0)$, $(0, -1)$?
4. $(-1, 4)$ ve $(4, -1)$ aynı nokta mıdır? Nedenini söyleyin.
:::
