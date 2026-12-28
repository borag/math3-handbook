---
title: "Eskilerden yeni toplamlar"
source: content/S20-sequences-and-series/09-squares-and-cubes/05-sqc-mixed.md
source_hash: "d9fa7986"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık üç toplam biliyoruz: $T_n = \sum k$, $P_n = \sum k^2$ ve $C_n = \sum k^3$. Bölüm 6'daki kurallarla bu üç toplam, terimi $k$'ye göre derecesi en çok 3 olan bir polinom olan her toplamı verir. Terimi açın, toplamı parçalara ayırın ve formülleri yerine yazın.

## Ardışık sayıların çarpımları

::: proposition prop:sqc-neighbours (Ardışık sayıların çarpımları)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:

$$ 1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}. $$
:::

::: proof
$k(k + 1) = k^2 + k$ olduğundan @prop:sig-add toplam kuralı şunu verir:

$$ \sum_{k=1}^{n} k(k + 1) = P_n + T_n = \frac{n(n + 1)(2n + 1)}{6} + \frac{3n(n + 1)}{6} = \frac{n(n + 1)(2n + 4)}{6} = \frac{n(n + 1)(n + 2)}{3}. $$
:::

Formülü akılda tutmak kolaydır. Ardışık iki sayının çarpımlarının toplamı, ardışık üç sayının çarpımının 3'e bölümüdür. Aynı biçimde, $1 + 2 + \dots + n$ toplamı, ardışık iki sayının çarpımı olan $n(n + 1)$ sayısının 2'ye bölümüdür. Sonraki durumu @exr:sqc-three-neighbours alıştırması soruyor.

::: example ex:sqc-odd-squares (Tek sayıların kareleri)
$1^2 + 3^2 + 5^2 + \dots + (2n - 1)^2$ toplamını hesaplayın. $(2k - 1)^2 = 4k^2 - 4k + 1$ olarak açın. Kurallara göre şu eşitlik geçerlidir:

$$ \sum_{k=1}^{n} (2k - 1)^2 = 4P_n - 4T_n + n = \frac{2n(n + 1)(2n + 1)}{3} - 2n(n + 1) + n. $$

$\frac{n}{3}$ çarpanını dışarı alın: parantezin içi $2(n + 1)(2n + 1) - 6(n + 1) + 3 = 4n^2 - 1$ olur. Yani toplam $\frac{n(2n - 1)(2n + 1)}{3}$ olur. $n = 3$ için: $1 + 9 + 25 = 35 = \frac{3 \cdot 5 \cdot 7}{3}$.
:::

İkinci bir yol daha var. $(2n - 1)^2$'ye kadar olan tek sayıların kareleri, $(2n)^2$'ye kadar olan bütün kareler arasından çift sayıların kareleri çıkarılınca kalan karelerdir. Çift sayıların kareleri de $(2k)^2 = 4k^2$ biçimindedir. Yani toplam $P_{2n} - 4P_n$ olur. $n = 3$ için: $P_6 - 4P_3 = 91 - 56 = 35$.

## Tabanı üçgen olan yığınlar

Top gülleleri ve portakallar, katları üçgen olan bir yığın da oluşturabilir. En üst kat tek bir toptur. Altındaki kat 3 toptan oluşan bir üçgendir, sonraki 6 toptan, sonraki 10 toptan. $k$. kat, $T_k$ toptan oluşan bir üçgendir (@fig:sqc-tetra). Yığının biçimi bir dörtyüzlüdür, yani dört yüzü de üçgen olan bir piramittir.

::: figure fig:sqc-tetra {fig=s20-sqc-tetra width=0.6}
4 katlı bir üçgen yığının dört katı, yukarıdan görünüş. Katlarda 1, 3, 6 ve 10 top var, bu yüzden yığında 20 top vardır.
:::

::: definition def:sqc-tetrahedral (Dörtyüzlü sayı)
$n \ge 1$ bir doğal sayı olsun. $n$. **dörtyüzlü sayı** şudur:

$$ \mathrm{Te}_n = T_1 + T_2 + \dots + T_n = \sum_{k=1}^{n} \frac{k(k + 1)}{2}. $$

Bu sayı, $n$ katlı bir yığındaki top sayısıdır. Bu yığında $k$. kat, $T_k$ toptan oluşan bir üçgendir.
:::

İlk dörtyüzlü sayılar 1, 4, 10, 20, 35, 56'dır. Her biri bir [[triangle-number|üçgensel sayılar]] toplamıdır.

::: proposition prop:sqc-tetrahedral (Dörtyüzlü sayılar)
Her $n \ge 1$ doğal sayısı için $\mathrm{Te}_n = \frac{n(n + 1)(n + 2)}{6}$ olur.
:::

::: proof
Her terim, ardışık iki sayının çarpımının yarısıdır: $T_k = \frac12 k(k + 1)$. @prop:sig-factor ve @prop:sqc-neighbours önermelerine göre $\mathrm{Te}_n = \frac12 \cdot \frac{n(n + 1)(n + 2)}{3}$ olur.
:::

::: example ex:sqc-tetra-pile (12 katlı bir yığın)
Ayşe, portakallardan 12 katlı bir üçgen yığın yapıyor. En alt katta $T_{12} = 78$ portakal var ve yığında $\mathrm{Te}_{12} = \frac{12 \cdot 13 \cdot 14}{6} = 364$ portakal var. 12 katlı bir kare piramitte ise $P_{12} = 650$ portakal vardır.
:::

## Üçgen yığınlardan kare yığınlar

$k$'ye $k$'lik bir top karesinden oluşan kat, @fig:sqc-split-layers içindeki resimdeki gibi, bir köşegen boyunca $T_k$ topluk bir üçgene ve $T_{k-1}$ topluk bir üçgene ayrılır. Bu, @prop:gau-neighbours önermesidir: $T_0 = 0$ olmak üzere $k^2 = T_k + T_{k-1}$ olur.

::: figure fig:sqc-split-layers {fig=s20-sqc-split-layers width=0.6}
1, 4, 9 ve 16 topluk kare katlar. Köşegenin üzerindeki ve altındaki koyu toplar $T_k$ topluk bir üçgen, açık renkli toplar da $T_{k-1}$ topluk bir üçgen oluşturur.
:::

::: proposition prop:sqc-two-piles (İki üçgen yığından bir kare piramit)
Her $n \ge 2$ doğal sayısı için $P_n = \mathrm{Te}_n + \mathrm{Te}_{n-1}$ olur.
:::

::: proof
@prop:gau-neighbours önermesine göre $P_n = \sum_{k=1}^{n} \left(T_k + T_{k-1}\right) = \sum_{k=1}^{n} T_k + \sum_{k=1}^{n} T_{k-1}$ olur. İlk toplam $\mathrm{Te}_n$'dir. İkinci toplamda $k = 1$ için terim $T_0 = 0$'dır, diğer terimler de $T_1, \dots, T_{n-1}$'dir. Bu yüzden ikinci toplam $\mathrm{Te}_{n-1}$'dir.
:::

Yani toplardan yapılmış bir kare piramit, biri ötekinden bir kat eksik iki üçgen yığındır. Örneğin $P_4 = 30 = 20 + 10 = \mathrm{Te}_4 + \mathrm{Te}_3$ olur. Formüller de buna uyar, çünkü @prop:sqc-tetrahedral önermesine göre şu eşitlik geçerlidir:

$$ \frac{n(n + 1)(n + 2)}{6} + \frac{(n - 1)n(n + 1)}{6} = \frac{n(n + 1)\left((n + 2) + (n - 1)\right)}{6} = \frac{n(n + 1)(2n + 1)}{6}. $$

::: check chk:sqc-mixed
1. $1 \cdot 2 + 2 \cdot 3 + \dots + 10 \cdot 11$ toplamını hesaplayın.
2. $\mathrm{Te}_{10}$ sayısını hesaplayın ve $\mathrm{Te}_{10} - \mathrm{Te}_9 = T_{10}$ olduğunu kontrol edin.
3. $\sum_{k=1}^{10} (k^2 - 2k)$ toplamını hesaplayın.
4. Bir kare piramidin 9 katı var. Piramitte kaç top vardır? Bu sayıyı iki dörtyüzlü sayının toplamı olarak yazın.
:::
