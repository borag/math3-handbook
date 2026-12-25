---
title: Bölgeler
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/02-quadrants.md
source_hash: "1ef32377"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Kasaba haritasında $(3, 2)$ noktasındaki okul belediye binasının kuzeydoğusunda, $(-2, -3)$ noktasındaki göl ise güneybatısındadır. İki yol kasabayı dört semte ayırır. Bir yerin semtini bilmek için tam adresine ihtiyacımız yoktur. Yalnızca iki sayısının işaretlerine ihtiyacımız vardır: doğu ya da batı, kuzey ya da güney.

::: definition def:quad-quadrant (Bölge) {lean="none: the school name for the four open parts of the plane by the signs of the coordinates; in Mathlib each is a set of pairs given by the signs of p.1 and p.2"}
İki eksen, koordinat düzlemini dört parçaya ayırır. Eksenler üzerindeki noktalar hariç her parça bir **bölge**dir. Bölgeler I, II, III ve IV ile numaralandırılır. I. bölge sağ üsttedir. Numaralar orijin çevresinde saat yönünün tersine ilerler: II. bölge sol üstte, III. bölge sol altta ve IV. bölge sağ alttadır.
:::

@fig:quad-quadrants dört bölgeyi gösterir. Bölgelerin olağan adları Romen rakamlarıyla yazılır. Konuşurken “birinci bölge”, “ikinci bölge” gibi adlar da kullanırız.

::: figure fig:quad-quadrants {fig=s10-quad-quadrants width=0.62}
Dört bölge ve her birindeki koordinatların işaretleri: I $(+, +)$, II $(-, +)$, III $(-, -)$, IV $(+, -)$. $A(-3, 2)$ ve $B(2, -1)$ noktaları II. ve IV. bölgelerdedir. $C(3, 0)$ noktası $x$ ekseni üzerindedir ve hiçbir bölgede değildir.
:::

::: proposition prop:quad-signs (İşaretler bölgeyi söyler)
$(a, b)$, bir eksen üzerinde olmayan bir nokta olsun. Nokta; $a > 0$ ve $b > 0$ olduğunda I. bölgede, $a < 0$ ve $b > 0$ olduğunda II. bölgede, $a < 0$ ve $b < 0$ olduğunda III. bölgede, $a > 0$ ve $b < 0$ olduğunda IV. bölgededir. $a = 0$ veya $b = 0$ olan bir nokta bir eksen üzerindedir ve hiçbir bölgede değildir.
:::

::: proof
$y$ ekseni, birinci koordinatı 0 olan noktaların oluşturduğu düşey doğrudur. Sağındaki noktaların birinci koordinatı pozitif, solundaki noktaların birinci koordinatı negatiftir. $x$ ekseni, ikinci koordinatı 0 olan noktaların oluşturduğu yatay doğrudur. Üstündeki noktaların ikinci koordinatı pozitif, altındaki noktaların ikinci koordinatı negatiftir. I. bölge, $y$ ekseninin sağında ve $x$ ekseninin üstünde kalan parçadır; bu yüzden noktalarında $a > 0$ ve $b > 0$ olur. Diğer üç bölge için de sonuç, konumlarından aynı biçimde çıkar. $a = 0$ olan bir nokta $y$ ekseni, $b = 0$ olan bir nokta $x$ ekseni üzerindedir. Bölgeler eksenleri içermediğinden böyle bir nokta hiçbir bölgede değildir.
:::

Düzlemin her noktası şu dokuz yerden tam olarak birindedir: dört bölgeden biri, eksenlerin pozitif ya da negatif dört kısmından biri veya orijin. İspatta $a$ ve $b$ sayılarının her biri pozitif, negatif veya 0 olduğundan $3 \times 3 = 9$ işaret durumu vardır. Dört durum bölgeleri, dört durum eksenlerin yarılarını verir; $a = 0$, $b = 0$ durumu da orijini verir.

::: example ex:quad-quadrant (Bölgeyi bulma)
1. $A(-3, 2)$: birinci koordinat negatif, ikinci koordinat pozitiftir; bu yüzden $A$, II. bölgededir.
2. $B(2, -1)$: önce pozitif, sonra negatiftir; bu yüzden $B$, IV. bölgededir.
3. $(-0.5, -7)$: ikisi de negatiftir, bu yüzden nokta III. bölgededir.
4. $(\tfrac{1}{3}, 100)$: ikisi de pozitiftir, bu yüzden nokta I. bölgededir. $y$ eksenine yakındır ama üzerinde değildir.
:::

::: example ex:quad-quadrant-non (Örnek olmayan bir durum)
Tom, 3 pozitif ve 0 “negatif değil” olduğu için $C(3, 0)$ noktasının I. bölgede olduğunu söylüyor. Oysa 0 ne pozitif ne de negatiftir. $C$ noktası $x$ ekseni üzerinde, I. ve IV. bölgelerin arasındaki doğru üzerindedir. Hiçbir bölgede değildir.
:::

## Bölgeyi belirleme yöntemi

::: example ex:quad-method-quadrant (Bölgeyi adım adım belirlemek)
$P(-1.2, -0.4)$ noktası hangi bölgededir?

Adım 1. Koordinatlarda 0 olup olmadığını kontrol edin. İki koordinat da 0 olmadığından $P$ bir eksen üzerinde değildir.

Adım 2. Birinci koordinatın işaretini yazın: $-1.2 < 0$ olduğundan işaret $-$ olur. Nokta $y$ ekseninin solundadır.

Adım 3. İkinci koordinatın işaretini yazın: $-0.4 < 0$ olduğundan işaret $-$ olur. Nokta $x$ ekseninin altındadır.

Adım 4. $(-, -)$ işaret ikilisini şu listeyle eşleştirin: I $(+, +)$, II $(-, +)$, III $(-, -)$, IV $(+, -)$. Buna göre $P$, III. bölgededir.
:::

Yöntem tersine de işler. Bir nokta IV. bölgedeyse ve birinci koordinatı 5 ise ikinci koordinatı negatiftir. Bu koordinat $-1$, $-\tfrac{1}{2}$ veya $-100$ olabilir ama 0 ya da 2 olamaz.

::: pitfall pit:quad-turn (Bölgelerin sırası)
Bölgeler, sağ üstten başlanarak orijin çevresinde saat yönünün tersine numaralandırılır. Bir kitabın satırları gibi soldan sağa ve sonra aşağı doğru numaralandırılmaz. Bu yanlış sırada sol alt parça şans eseri III. bölge olurdu ama sol üst parça I. bölge olurdu. I. bölgenin, iki koordinatın da pozitif olduğu bölge olduğunu unutmayın.
:::

::: check chk:quad-quadrants
1. $(5, -2)$, $(-5, -2)$ ve $(-5, 2)$ noktalarının bölgelerini söyleyin.
2. Birinci koordinat hangi bölgelerde negatiftir?
3. $(0, -4)$ noktası nerededir?
4. Bir nokta II. bölgededir ve ikinci koordinatı 6'dır. İki olası birinci koordinat verin.
:::
