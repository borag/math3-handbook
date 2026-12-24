---
title: Koninin yüzeyi
source: content/S12-geometry-and-transformations/12-cones-and-spheres/03-cone-slant.md
source_hash: "978f64da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir parti şapkası, patlamış mısır için bir kâğıt bardak ve bir abajur düz kâğıttan yapılır. Ne kadar kâğıt gerekir? Bu kısımda dik bir koninin eğri yan yüzünü düz bir açınım olarak açacağız ve alanını bulacağız. Bu kısımda her koni diktir.

## Ana doğru

::: definition def:cone-slant-height (Ana doğru)
Dik bir koninin eğri yan yüzündeki, tepe noktasından taban çemberine uzanan bir doğru parçasının uzunluğuna koninin **ana doğru**su denir ve $l$ ile gösterilir.
:::

Bütün bu doğru parçalarının uzunluğu aynıdır, çünkü tepe noktası tabanın merkezinin tam üstündedir ve taban çemberinin her noktasının merkeze uzaklığı $r$'dir. Ana doğru yükseklikten daha uzundur. Onu, @fig:cone-slant içindeki gibi, koninin içindeki bir dik üçgenle bulursunuz.

::: figure fig:cone-slant {fig=s12-cone-slant width=0.75}
(a) Yarıçapı $r$, yüksekliği $h$ ve ana doğrusu $l$ olan dik bir koni. (b) Koniden çıkarılan dik üçgen. Dik kenarları $h$ ve $r$, uzun kenarı $l$'dir.
:::

Yükseklik tepe noktasından tabanın merkezine iner. Yarıçap merkezden çemberin bir noktasına gider. Yükseklik tabana dik olduğu için bunlar dik açıyla kesişir. Ana doğru, bu ikisinin diğer uçlarını birleştirir. Böylece üç doğru parçası, dik kenarları $h$ ve $r$, uzun kenarı $l$ olan bir dik üçgen oluşturur.

::: proposition prop:cone-slant (Koninin ana doğrusu)
Yarıçapı $r$ ve yüksekliği $h$ olan dik bir koninin ana doğrusu şudur:
$$l = \sqrt{r^2 + h^2}.$$
:::

::: proof
@fig:cone-slant (b) içindeki dik üçgenin dik kenarları $r$ ve $h$, uzun kenarı $l$'dir. Pisagor bağıntısına (@thm:pyth-theorem) göre $l^2 = r^2 + h^2$. Ana doğru bir uzunluktur, bu yüzden $r^2 + h^2$'nin pozitif karekökü olur.
:::

Yarıçapı 6 cm ve yüksekliği 8 cm olan bir koni için
$$l = \sqrt{6^2 + 8^2} = \sqrt{36 + 64} = \sqrt{100} = 10\ \text{cm}.$$

## Koninin açınımı

Kâğıttan bir koninin eğri yan yüzünü bir ana doğru boyunca kesin ve düz yatırın. @fig:cone-net içindeki gibi, yarıçapı $l$ olan bir dairenin parçasını, yani bir [[sector]] elde edersiniz. Daire diliminin merkezi tepe noktası, yayı ise taban çemberidir. Tabanı, yani yarıçapı $r$ olan bir daireyi ekleyin; koninin açınımını elde edersiniz.

::: figure fig:cone-net {fig=s12-cone-net width=0.75}
Yarıçapı 3 ve ana doğrusu 5 olan bir koninin açınımı. Eğri yan yüz, yarıçapı 5 ve açısı $216^\circ$ olan bir daire dilimi olarak açılır. Yayının uzunluğu taban çemberinin uzunluğu kadardır: $2\pi \times 3$. Taban, yarıçapı 3 olan bir dairedir.
:::

Daire dilimi ne kadar büyüktür? Yayının uzunluğu taban çemberinin uzunluğuna eşittir: $2\pi r$. Yarıçapı $l$ olan bütün çemberin uzunluğu $2\pi l$'dir. Yani yay, bütün çemberin
$$\frac{2\pi r}{2\pi l} = \frac{r}{l}$$
kadarıdır. Bir yay ile onun daire dilimi, kendi çemberinin aynı kadarıdır, çünkü merkezdeki eşit açılar eşit yaylar ve eşit daire dilimleri keser. Böylece daire diliminin açısı $\frac{r}{l} \times 360^\circ$ olur. @prop:disc-sector gereğince alanı, bütün dairenin alanı $\pi l^2$'nin $\frac{r}{l}$ kadarıdır.

::: theorem thm:cone-curved-area (Koninin eğri yan yüzü)
Yarıçapı $r$ ve ana doğrusu $l$ olan dik bir koninin eğri yan yüzünün alanı şudur:
$$\pi r l.$$
Tabanla birlikte yüzey alanı şudur:
$$S = \pi r^2 + \pi r l.$$
Eğri yan yüzün açınımı, yarıçapı $l$ ve açısı $\frac{r}{l} \times 360^\circ$ olan bir daire dilimidir.
:::

::: proof
Eğri yan yüz, yarıçapı $l$ olan ve kendi dairesinin $\frac{r}{l}$ kadarı olan bir daire dilimi olarak açılır. Alanı $\frac{r}{l} \times \pi l^2 = \pi r l$ olur. Taban, alanı $\pi r^2$ olan bir dairedir.
:::

@fig:cone-net içindeki koni için $r = 3$ ve $l = 5$. Daire diliminin açısı $\frac{3}{5} \times 360^\circ = 216^\circ$'dir. Eğri yüzün alanı $\pi \times 3 \times 5 = 15\pi$, yüzey alanı $9\pi + 15\pi = 24\pi \approx 75.4$ birim karedir.

::: example ex:cone-roof (Yuvarlak bir çatı)
Yuvarlak bir kulenin çatısı, yarıçapı 6 m ve yüksekliği 8 m olan bir konidir. Kaç metrekare çatı kiremidi gerekir? Ana doğru, yukarıda bulduğumuz gibi $l = 10$ m'dir. Çatının tabanı yoktur, bu yüzden yalnızca eğri yan yüz sayılır:
$$\pi \times 6 \times 10 = 60\pi \approx 188.5\ \text{m}^2.$$
:::

::: example ex:cone-hat (Bir parti şapkası)
Canan, kartondan yarıçapı 20 cm olan bir yarım daire keser ve onu kıvırarak bir şapka yapar. Ana doğru $l = 20$ cm'dir. Yayın uzunluğu $2\pi \times 20$'nin yarısı, yani $20\pi$ cm'dir. Bu uzunluk şapkanın taban çemberi olur, bu yüzden $2\pi r = 20\pi$ ve $r = 10$ cm'dir. Şapkanın yüksekliği
$$h = \sqrt{20^2 - 10^2} = \sqrt{300} \approx 17.3\ \text{cm}.$$
:::

## Piramidin yüzeyi

Bir piramidin yüzleri düzdür, bu yüzden açınımı, tabanı ile birkaç üçgenden oluşur. Dik bir kare piramitte dört üçgen birbirinin kopyasıdır. Bir üçgenin alanını bulmak için tepe noktasından tabanın bir kenarının ortasına inen yüksekliğe ihtiyacınız vardır. Bunu yine piramidin içindeki bir dik üçgen verir.

::: example ex:cone-pyramid-surface (Kare bir piramit)
Dik bir kare piramidin taban kenarı 10 cm, yüksekliği 12 cm'dir. Tepe noktası tabanın merkezinin 12 cm üstündedir ve tabanın bir kenarının ortası merkezden 5 cm uzaktadır. Bu yüzden her üçgenin yüksekliği $\sqrt{5^2 + 12^2} = \sqrt{169} = 13$ cm'dir. Alanı $\frac{1}{2} \times 10 \times 13 = 65\ \text{cm}^2$ olur. Yüzey alanı
$$S = 10^2 + 4 \times 65 = 100 + 260 = 360\ \text{cm}^2.$$
:::

::: pitfall pit:cone-height-slant (Yükseklik mi, ana doğru mu)
Kim, @ex:cone-roof içindeki çatının alanını $\pi \times 6 \times 8 = 48\pi$ diye bulur. Ana doğru $l = 10$ m yerine $h = 8$ m yüksekliğini kullanır. $\pi r l$ kuralı, yüzey üzerinde duran ana doğruyu ister. Hacim için $\frac{1}{3}\pi r^2 h$ kuralı ise içeriden geçen yüksekliği ister.
:::

::: check chk:cone-slant
1. Bir koninin yarıçapı 5 cm, yüksekliği 12 cm'dir. Ana doğrusunu ve eğri yan yüzünün alanını bulun.
2. Bir koninin eğri yan yüzünün açınımı, yarıçapı 10 cm ve açısı $144^\circ$ olan bir daire dilimidir. Koninin yarıçapını bulun.
3. Yarıçapı 4 cm ve ana doğrusu 9 cm olan bir koninin yüzey alanını bulun. Cevabı $\pi$ ile verin.
:::
