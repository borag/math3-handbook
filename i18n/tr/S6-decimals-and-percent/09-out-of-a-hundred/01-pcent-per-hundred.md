---
title: Her yüz için
source: content/S6-decimals-and-percent/09-out-of-a-hundred/01-pcent-per-hundred.md
source_hash: "8e0b2133"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Yüzde” sözcüğü anlamını kendisi söyler: %35, yüzde 35, yani her yüz parçanın 35'i demektir. Yüzde, bir bütünün kaç tane yüzde birinin alındığını söyler.

## Yeni adıyla yüzde birler

@fig:pcent-opening içindeki bahçede 100 eşit parsel var, bu yüzden her parsel bahçenin yüzde biridir. Domateslerin 35 parseli var. Bunu üç biçimde söyleyebiliriz:

- bahçenin 35 tane yüzde biri: $\frac{35}{100}$;
- 0.35 ondalık gösterimi;
- bahçenin yüzde 35'i.

Yüzde 35'i %35 diye yazarız. % işareti “yüzde birler” demektir. Türkçede işaret, okunduğu gibi sayıdan önce ve boşluksuz yazılır: “yüzde 35”, %35 olur.

Bir parsel bahçenin %1'idir. Yani %1, bir yüzde birdir: $\%1 = \frac{1}{100} = 0.01$. 100 parselin hepsi bahçenin %100'üdür. Yani %100 bütündür: $\%100 = \frac{100}{100} = 1$. Hiçbir parselde havuç yoksa bahçenin %0'ında havuç vardır.

::: example ex:pcent-beans (Fasulye ve çiçekler)
Bahçenin yüzde kaçı fasulyedir? Yüzde kaçı çiçektir?

*Cevap.* Fasulyenin 100 parselden 20'si var, bu da 20 tane yüzde birdir. Demek ki bahçenin %20'si fasulyedir. Çiçeklerin $100 - 35 - 20 = 45$ parseli var, bu yüzden bahçenin %45'i çiçektir.
:::

## Parçalar %100 eder

Bahçenin üç yüzdesini toplayın: $35 + 20 + 45 = 100$. Domatesler, fasulyeler ve çiçekler bahçenin tamamını doldurur, bu yüzden yüzdelerinin toplamı %100 eder. Bu, parçalara ayırdığımız her bütün için doğrudur.

::: proposition prop:pcent-parts-add (Parçalar bütünü oluşturur)
Bir bütünü, üst üste binmeyen ve arada boşluk bırakmayan parçalara ayırın. O zaman parçaların yüzdelerinin toplamı %100 eder. Yani bir parça $\%p$ ise bütünün geri kalanı $\%(100 - p)$'dir.
:::

::: proof (Neden işe yarar)
Bütünü yüzlük bir kare olarak gösterin. Her parça bir hücre kümesidir ve yüzdesi, hücrelerinin sayısıdır. Parçalar üst üste binmez, bu yüzden hiçbir hücre iki kez sayılmaz. Boşluk yoktur, bu yüzden her hücre bir kez sayılır. Demek ki hücre sayılarının toplamı 100 eder ve yüzdelerin toplamı %100 eder. Bir parçanın $p$ hücresi varsa öbür hücreler $100 - p$ tanedir, bu yüzden bütünün geri kalanı $\%(100 - p)$'dir.
:::

## Yalnızca kareler değil

Yüzde, yalnızca bir kare için değil, 100 eşit parçası olan her bütün için işe yarar. @fig:pcent-children küçük bir okulun 100 çocuğunu gösteriyor. Her pul bir çocuktur.

::: figure fig:pcent-children {fig=s6-pcent-children width=0.9}
Küçük bir okulun her çocuğu için bir tane olmak üzere yüz pul. 23 dolu pul, okula yürüyerek gelen çocuklardır. 77 halka öbür çocuklardır.
:::

::: example ex:pcent-walk (Okula hangi çocuklar yürüyor?)
@fig:pcent-children içinde çocukların yüzde kaçı okula yürüyor? Yüzde kaçı yürümüyor?

*Cevap.* 100 çocuğun 23'ü yürüyor, bu da okulun 23 tane yüzde biridir. Demek ki çocukların %23'ü yürüyor. @prop:pcent-parts-add uyarınca öbür $\%(100 - 23) = \%77$ yürümüyor. Kontrol etmek için 77 halkayı sayabilirsiniz.
:::

Bir yüzde her zaman bir bütüne aittir. “Çocukların %23'ü”, okuldaki çocukların bir parçasıdır. “Bahçenin %35'i”, bahçenin bir parçasıdır. Bir yüzde okuduğunuzda şunu sorun: neyin yüzdesi?

::: pitfall pit:pcent-of-what (Bütünü söyleyin)
Eren şöyle diyor: “Fasulyenin payı %20, domateslerin payı %35, o hâlde fasulye domateslerin %20'si.” Bu doğru değil. İki yüzde de aynı bütünün, yani bahçenin parçalarıdır. Fasulyenin 20 parseli bahçenin %20'sidir, domateslerin %20'si değil. Bir yüzdenin ait olduğu bütünü her zaman söyleyin.
:::

::: example ex:pcent-wall (Karo duvar)
Bir duvarda 100 eşit karo var. 12 karo mavi, 50 karo beyaz, geri kalanı yeşil. Duvarın yüzde kaçı yeşildir?

*Cevap.* Mavi ve beyaz karolar duvarın $\%(12 + 50) = \%62$'sini oluşturur. Parçalar %100 eder, bu yüzden yeşil karolar duvarın $\%(100 - 62) = \%38$'idir.
:::

::: check chk:pcent-per-hundred
1. Yüzlük bir karenin 64 hücresi boyalı. Yüzde kaçı boyalı? Yüzde kaçı boyalı değil?
2. %1 ve %100'ü kesir ve ondalık gösterim olarak yazın.
3. 100 kalemlik bir kutudaki kalemlerin %30'u kırmızı, %45'i mavi. Geri kalanı siyah. Yüzde kaçı siyah?
:::
