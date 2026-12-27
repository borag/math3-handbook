---
title: Prizmaların ve silindirlerin yüzeyi
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/05-cyl-surface.md
source_hash: "6ffd62de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hacim, bir konserve kutusunun ne kadar aldığını söyler. Yüzey alanı ise kutuyu yapmak için ne kadar metal gerektiğini ya da etiketini kaplayan kâğıdın ne kadar olduğunu söyler. S7, Bölüm 11'de bir kutunun yüzey alanını açınımından bulmuştunuz. Bu kısımda aynı işi herhangi bir dik prizma ve bir silindir için yapacaksınız.

## Dik prizmanın açınımı

Dik bir prizmayı bazı ayrıtları boyunca kesin ve düz serin. Böylece onun [[net|açınımını]] elde edersiniz: iki uç yüz ve tabanın her kenarı için bir dikdörtgen. @fig:cyl-prism-net içinde taban, kenarları 3 cm, 4 cm ve 5 cm olan bir dik üçgendir ve prizmanın yüksekliği 6 cm'dir.

::: figure fig:cyl-prism-net {fig=s12-cyl-prism-net width=0.8}
Yüksekliği 6 cm olan ve tabanında kenarları 3 cm, 4 cm ve 5 cm olan bir dik üçgen bulunan dik bir prizmanın açınımı. Üç yan dikdörtgen, uzunluğu 12 cm ve yüksekliği 6 cm olan tek bir uzun dikdörtgen oluşturur.
:::

Yan dikdörtgenlerin hepsi prizmanın $h$ yüksekliğine sahiptir. Genişlikleri tabanın kenarlarıdır. Yan yana konunca tek bir uzun dikdörtgen oluştururlar. Uzunluğu tabanın çevre uzunluğu $P$'dir, yüksekliği $h$'dir.

::: proposition prop:cyl-prism-surface (Dik prizmanın yüzey alanı)
Taban alanı $B$, taban çevre uzunluğu $P$ ve yüksekliği $h$ olan bir dik prizmanın yüzey alanı şudur:
$$S = 2B + Ph.$$
:::

::: proof
Yüzey, iki uç yüzden ve yan yüzlerden oluşur. İki uç yüzün her birinin alanı $B$'dir, birlikte $2B$ eder. Yan yüzler yüksekliği $h$ olan dikdörtgenlerdir. Genişliklerinin toplamı $P$ eder, bu yüzden birlikte $P \times h$ boyutlarında bir dikdörtgen oluşturur ve alanı $Ph$'dir.
:::

@fig:cyl-prism-net içindeki prizma için taban alanı $B = \frac{1}{2} \times 3 \times 4 = 6\ \text{cm}^2$ ve çevre uzunluğu $P = 3 + 4 + 5 = 12$ cm'dir. Buna göre
$$S = 2 \times 6 + 12 \times 6 = 12 + 72 = 84\ \text{cm}^2.$$

Ayrıtları $a$, $b$ ve $c$ olan bir kutu için tabanı $a \times b$ boyutlarında alın. O zaman $B = ab$ ve $P = 2a + 2b$ olur, dolayısıyla $S = 2ab + (2a + 2b)c = 2ab + 2bc + 2ca$ bulunur. Bu, @prop:nets-box-surface içindeki kuraldır.

## Silindirin açınımı

Boş bir konserve kutusu alın ve iki ucunu kesip çıkarın. Sonra eğri yan yüzü, yani yanal yüzeyi baştan sona dümdüz kesin ve düz serin. @fig:cyl-net içindeki gibi bir dikdörtgen elde edersiniz.

::: figure fig:cyl-net {fig=s12-cyl-net width=0.7}
Yarıçapı $r$ ve yüksekliği $h$ olan bir silindirin açınımı: yarıçapı $r$ olan iki daire ve bir dikdörtgen. Dikdörtgenin yüksekliği $h$'dir, uzunluğu bir uç yüzün çemberinin uzunluğu olan $2\pi r$'dir.
:::

Dikdörtgenin yüksekliği silindirin $h$ yüksekliğidir. Uzunluğu bir ucun kenarını bir kez dolaşır, bu yüzden bu uzunluk çemberin uzunluğu olan $2\pi r$'dir. Bu durumda yanal alan $2\pi r \times h$ olur. Silindir, çok sayıda küçük yan yüzü olan bir prizmaya benzer ve $2\pi r$, tabanının çevre uzunluğunun yerini tutar.

::: proposition prop:cyl-cylinder-surface (Silindirin yüzey alanı)
Bir **silindirin yüzey alanı**, iki ucunun ve yanal yüzeyinin alanlarının toplamıdır. Yarıçapı $r$ ve yüksekliği $h$ olan dik bir silindirin yanal alanı $2\pi r h$, yüzey alanı ise şudur:
$$S = 2\pi r^2 + 2\pi r h.$$
:::

::: proof
Silindirin açınımı, yarıçapı $r$ olan iki daireden ve $2\pi r \times h$ boyutlarında bir dikdörtgenden oluşur. Dairelerin her birinin alanı $\pi r^2$, dikdörtgenin alanı $2\pi r h$'dir. Açınım yüzeyi boşluksuz ve üst üste binmeden kaplar, bu yüzden alanlar toplanır.
:::

::: example ex:cyl-label (Bir konservenin etiketi)
@ex:cyl-can içindeki kutunun yarıçapı 3.5 cm ve yüksekliği 11 cm'dir. Etiket yanal yüzeyi kaplar:
$$2\pi \times 3.5 \times 11 = 77\pi \approx 241.9\ \text{cm}^2.$$
İki uç yüzün alanı $2 \times \pi \times 3.5^2 = 24.5\pi \approx 77.0\ \text{cm}^2$'dir. Birleşme yerlerinde metal boşa gitmezse bütün kutu $101.5\pi \approx 318.9\ \text{cm}^2$ metal ister.
:::

::: example ex:cyl-pillar (Bir sütunu boyayın)
Yuvarlak bir sütunun yarıçapı 0.3 m ve yüksekliği 4 m'dir. Uçları zemine ve tavana değer, bu yüzden yalnızca yanal yüzey boyanır:
$$2\pi \times 0.3 \times 4 = 2.4\pi \approx 7.54\ \text{m}^2.$$
Bir litre boya $8\ \text{m}^2$ kaplar, bu yüzden bir kat için bir litre yeter.
:::

::: example ex:cyl-open-tank (Kapağı olmayan bir depo)
@ex:cyl-tank içindeki deponun yarıçapı 0.5 m, yüksekliği 1.2 m'dir ve kapağı yoktur. Yüzeyi bir uç yüzden ve yanal yüzeyden oluşur:
$$\pi \times 0.5^2 + 2\pi \times 0.5 \times 1.2 = 0.25\pi + 1.2\pi = 1.45\pi \approx 4.56\ \text{m}^2.$$
:::

Yüzey alanı ile hacim farklı biçimlerde büyür. Bir silindirin yarıçapını ve yüksekliğini iki katına çıkarırsanız açınımındaki her uzunluk iki katına çıkar, bu yüzden yüzey alanı 4 katına çıkar. Hacim ise $2^2 \times 2 = 8$ katına çıkar.

::: pitfall pit:cyl-area-volume (Alan mı, hacim mi)
$2\pi r h$ ve $\pi r^2 h$ sayıları birbirine benzer, ama farklı şeyleri ölçer. Birincisi bir alandır ve $\text{cm}^2$ gibi kare birimlerle verilir. İkincisi bir hacimdir ve $\text{cm}^3$ gibi küp birimlerle verilir. Her cevabın yanına birimi yazın ve problemin hangisini istediğini sorun.
:::

::: pitfall pit:cyl-slanted-net (Eğik bir yan yüz dikdörtgen değildir)
$S = 2B + Ph$ kuralı dik prizmalar içindir, $2\pi r h$ ise dik silindirler içindir. Eğik bir prizmanın yan yüzleri paralelkenardır ve bunların yüksekliği $h$ değildir. Bir desteyi iterseniz hacimler değişmez, ama yüzey alanları değişir.
:::

::: check chk:cyl-surface
1. Dik bir prizmanın yüksekliği 10 cm'dir ve tabanı kenarı 4 cm olan bir karedir. Yüzey alanını bulun.
2. Bir silindirin yarıçapı 2 cm ve yüksekliği 5 cm'dir. Yanal alanını ve yüzey alanını bulun. Tam cevapları $\pi$ ile verin.
3. Kâğıttan bir borunun iki ucu da açıktır. Yarıçapı 2 cm, uzunluğu 30 cm'dir. Ne kadar kâğıt gerekir?
:::
