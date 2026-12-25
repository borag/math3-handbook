---
title: Ayna görüntüleri
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/03-mirror-images.md
source_hash: "0f633572"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Kareli bir kâğıdı, $(3, 2)$ noktasında bir damla yaş mürekkep varken $x$ ekseni boyunca katlayın. Mürekkep, kâğıdın diğer yarısına ikinci bir nokta basar. Bu nokta 3 birim sağda ve 2 birim aşağıdadır: $(3, -2)$ noktasıdır. Katlama yatay hareketi aynı bırakır, yukarı doğru hareketi ise aynı uzunlukta aşağı doğru bir harekete dönüştürür. Bölüm 2'de bir sayının ters işaretli sayısı, sayı doğrusunda 0'a göre ayna görüntüsüydü. Düzlemde ise koordinatların ters işaretli sayıları, eksenlere göre ayna görüntülerini verir.

::: proposition prop:quad-mirror (Bir noktanın ayna görüntüleri)
$A(a, b)$, koordinat düzleminde bir nokta olsun.

1. $A$'nın $x$ eksenine göre ayna görüntüsü, yani simetriği $(a, -b)$ noktasıdır.
2. $A$'nın $y$ eksenine göre ayna görüntüsü $(-a, b)$ noktasıdır.
3. $A$'nın orijine göre simetriği $(-a, -b)$ noktasıdır. Bu, $A$'nın önce bir eksene, sonra diğer eksene göre görüntüsünün alınmasıyla elde edilir.
:::

::: proof
$A$'nın $x$ eksenine göre ayna görüntüsü, $A$ ile aynı düşey doğru üzerindedir; $x$ ekseninden aynı uzaklıkta, ama diğer taraftadır. Aynı düşey doğru, birinci koordinatın aynı $a$ olması demektir. $b$ ikinci koordinatı, $A$'nın düşey bir sayı doğrusundaki yeridir. 0'ın diğer tarafında ve 0'dan aynı uzaklıkta olan nokta, $b$'nin ters işaretli sayısı olan $-b$'dir. Böylece görüntü $(a, -b)$ olur. $y$ ekseni için görüntü aynı yatay doğru üzerindedir, bu yüzden ikinci koordinat $b$ olarak kalır. Birinci koordinat, ters işaretli sayısı olan $-a$'ya dönüşür; böylece görüntü $(-a, b)$ olur. Orijin için önce $x$ eksenine göre görüntüyü, $(a, -b)$'yi, sonra onun $y$ eksenine göre görüntüsünü alalım. Bu, birinci koordinatı $-a$ yapar ve $-b$'yi değiştirmez; sonuç $(-a, -b)$ olur.
:::

@fig:quad-mirror, $A(3, 2)$ noktasının üç görüntüsünü gösterir. Dört nokta, merkezi orijinde olan bir dikdörtgenin köşelerini oluşturur.

::: figure fig:quad-mirror {fig=s10-quad-mirror width=0.62}
$A(3, 2)$ noktası ve ayna görüntüleri: $x$ eksenine göre $(3, -2)$, $y$ eksenine göre $(-3, 2)$; orijine göre simetriği ise $(-3, -2)$. Kesikli çizgiler $A$ noktasını görüntüleriyle birleştirir. Katlama çizgileri eksenlerdir.
:::

::: example ex:quad-mirror (Ayna görüntüleri)
1. $(4, 1)$ noktasının $x$ eksenine göre görüntüsü $(4, -1)$ noktasıdır.
2. $(-5, 3)$ noktasının $y$ eksenine göre görüntüsü $(5, 3)$ noktasıdır, çünkü $-5$'in ters işaretli sayısı 5'tir.
3. $(-2, -6)$ noktasının orijine göre simetriği $(2, 6)$ noktasıdır.
4. $(0, 4)$ noktasının $y$ eksenine göre görüntüsü yine $(0, 4)$ noktasıdır. Ayna çizgisi üzerindeki bir nokta, $-0 = 0$ olduğu için kendi görüntüsüdür.
:::

Görüntüler bir noktayı bir bölgeden başka bir bölgeye de taşır. $x$ eksenine göre görüntü, ikinci koordinatın işaretini değiştirir. Bu yüzden I. bölgedeki bir noktayı IV. bölgeye, II. bölgedeki bir noktayı III. bölgeye taşır. Orijine göre simetri iki işareti de değiştirir; bu yüzden I. bölgeyi III. bölgeye, II. bölgeyi IV. bölgeye taşır.

::: example ex:quad-mirror-non (Örnek olmayan bir durum)
Sara, $(3, 2)$ noktasının orijine göre simetriğinin $(2, 3)$ olduğunu söylüyor. İki koordinatın yerini değiştiriyor. Ama $(2, 3)$ noktası hâlâ I. bölgededir; iki eksene göre de $(3, 2)$ ile aynı taraftadır. Orijine göre simetriği her iki eksenin de diğer tarafındadır, bu yüzden iki işaret de değişmelidir. Simetriği $(-3, -2)$ noktasıdır.
:::

## Ayna görüntüleri için bir yöntem

::: example ex:quad-method-mirror (Bir görüntüyü adım adım bulmak)
$P(-4, 1.5)$ noktasının $x$ eksenine göre görüntüsünü bulun ve bir çizim üzerinde kontrol edin.

Adım 1. Ayna çizgisini adlandırın: $x$ ekseni. Birinci koordinat aynı kalır.

Adım 2. İkinci koordinatı ters işaretli sayısıyla değiştirin: 1.5 sayısının ters işaretli sayısı $-1.5$ olur.

Adım 3. Görüntüyü yazın ve ona yeni bir ad verin: $Q(-4, -1.5)$.

Adım 4. Kontrol: $P$, $x$ ekseninin 1.5 birim üzerinde, $Q$ ise 1.5 birim altındadır; ikisi de $-4$'ten geçen düşey doğru üzerindedir. $Q$'nün $x$ eksenine göre görüntüsü yeniden $P$'dir.
:::

Aynı doğruya göre alınan bir ayna görüntüsünün ayna görüntüsü, başladığınız noktadır. Çünkü bir sayının ters işaretli sayısının ters işaretli sayısı yine sayının kendisidir: $-(-b) = b$.

::: pitfall pit:quad-which-sign (Hangi koordinat değişir)
$x$ eksenine göre görüntü birinci koordinatı değil, ikinci koordinatı değiştirir. Eksenin adı $x$ olduğu için bu size ters gelebilir. Ama ayna çizgisi $x$ eksenidir ve nokta onun diğer tarafına yukarı ya da aşağı hareket eder. Yukarı ya da aşağı hareket ikinci koordinattır. Emin değilseniz hızlı bir çizim yapın.
:::

::: check chk:quad-mirror-images
1. $(2, -7)$ noktasının $x$ eksenine, $y$ eksenine ve orijine göre simetriklerini yazın.
2. Bir noktanın $y$ eksenine göre görüntüsü $(6, -1)$ noktasıdır. Noktanın kendisi nedir?
3. Bir nokta II. bölgede. Orijine göre simetriği hangi bölgededir?
4. Hangi noktalar $x$ eksenine göre kendi görüntüleridir?
:::
