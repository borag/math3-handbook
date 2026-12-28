---
title: "Tek sayılar ve çift sayılar"
source: content/S20-sequences-and-series/03-gauss-sum/04-gau-odd.md
source_hash: "8922fc4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8'de tek sayıları noktalarla toplamıştınız: $1 + 3 = 4$, $1 + 3 + 5 = 9$, $1 + 3 + 5 + 7 = 16$. Toplamlar kare sayılara benziyordu. Şimdi bunların her zaman kare sayı olduğunu ispatlayabiliriz, çünkü tek sayılar ortak farkı 2 olan bir aritmetik dizi oluşturur.

## Tek sayıların toplamı

Tek sayılar $1, 3, 5, 7, \dots$ biçimindedir ve $n$. tek sayı $1 + (n - 1) \cdot 2 = 2n - 1$ olur.

::: proposition prop:gau-odd (İlk $n$ tek sayının toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1 + 3 + 5 + \dots + (2n - 1) = n^2. $$
:::

::: proof
Bu toplam, $n$ terimli bir aritmetik seridir. İlk terimi 1, son terimi $2n - 1$'dir. @thm:gau-sum gereğince toplam $\frac{n\left(1 + (2n - 1)\right)}{2} = \frac{n \cdot 2n}{2} = n^2$ olur.
:::

@fig:gau-gnomons (a) nedeni bir resimle gösteriyor. Bir kareyle başlayın. Ondan sonra gelen her tek sayı, bir önceki karenin çevresini saran bir L şeklidir. Kenarı $k$ olan bir karenin çevresindeki L şeklinde üstte $k$ kare, yanda $k$ kare ve köşede 1 kare vardır: $2k + 1$ kare. Böylece her L şekli bir kareyi bir sonraki kareye dönüştürür.

::: figure fig:gau-gnomons {fig=s20-gau-gnomons width=1}
(a) 1, 3, 5, 7 ve 9 kareli L şekilleri kenarı 5 olan bir kareyi doldurur, yani $1 + 3 + 5 + 7 + 9 = 25$. (b) 2, 4, 6 ve 8 kareli L şekilleri $4 \times 5$ boyutlarında bir dikdörtgeni doldurur, yani $2 + 4 + 6 + 8 = 20$.
:::

## Çift sayıların toplamı

$2, 4, 6, \dots, 2n$ çift sayıları, $1, 2, 3, \dots, n$ sayılarının iki katıdır. Bu yüzden toplamları bir üçgensel sayının iki katıdır.

::: proposition prop:gau-even (İlk $n$ çift sayının toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 2 + 4 + 6 + \dots + 2n = n(n + 1). $$
:::

::: proof
2 çarpanını dışarı alın: $2 + 4 + \dots + 2n = 2(1 + 2 + \dots + n) = 2 \cdot \frac{n(n + 1)}{2} = n(n + 1)$. Burada @prop:gau-first-n önermesini kullandık.
:::

@fig:gau-gnomons (b) içinde çift sayıların L şekilleri kare yerine dikdörtgenler oluşturur. $k$'ye $k + 1$ kareli dikdörtgen, $2(k + 1)$ kare eklediğimizde $k + 1$'e $k + 2$ kareli dikdörtgene dönüşür.

İki toplam birbirine uyar. İlk $2n$ sayma sayısı, ilk $n$ tek sayıdan ve ilk $n$ pozitif çift sayıdan oluşur, bu yüzden $n^2 + n(n + 1) = T_{2n}$ olur. Kontrol edin: $n^2 + n^2 + n = 2n^2 + n = \frac{2n(2n + 1)}{2}$.

## Bloklar hâlinde tek sayılar

Ortadan alınan bir tek sayı bloğunun toplamı, iki karenin farkıdır. Örneğin $21 + 23 + \dots + 39$ toplamı, ilk 20 tek sayının toplamından ilk 10 tek sayının toplamının çıkarılmasıdır, çünkü 21, 11. tek sayıdır ve 39, 20. tek sayıdır. Bu yüzden toplam $20^2 - 10^2 = 300$ olur.

İşte bir sürpriz. İlk tek sayıları her seferinde bir sayı artan bloklara ayırın:
$$ \frac{1}{3} = \frac{1 + 3}{5 + 7} = \frac{1 + 3 + 5}{7 + 9 + 11} = \frac{1 + 3 + 5 + 7}{9 + 11 + 13 + 15}. $$
Her kesir $\frac13$'e eşittir: örneğin $\frac{4}{12}$ ve $\frac{9}{27}$.

::: proposition prop:gau-third (Tekrar tekrar üçte bir)
Her $n \ge 1$ doğal sayısı için, ilk $n$ tek sayının toplamı, sonraki $n$ tek sayının toplamının üçte biridir.
:::

::: proof
İlk $n$ tek sayının toplamı, @prop:gau-odd gereğince $n^2$'dir. İlk $2n$ tek sayının toplamı $(2n)^2 = 4n^2$'dir. Bu yüzden sonraki $n$ tek sayının toplamı $4n^2 - n^2 = 3n^2$ olur, bu da $n^2$'nin 3 katıdır.
:::

::: example ex:gau-falling (Düşen bir taş)
Bir taş durgun hâlden düşüyor ve hava direncini yok sayıyoruz. İlk saniyede yaklaşık 4.9 m düşer. Sonraki her saniyede, bir önceki saniyeden 9.8 m daha fazla düşer. Böylece her saniyede alınan yollar 4.9 m, 14.7 m, 24.5 m, 34.3 m diye gider: 4.9 m çarpı 1, 3, 5, 7 tek sayıları.

$n$ saniye sonra taş, @prop:gau-odd gereğince $4.9 \cdot \left(1 + 3 + \dots + (2n - 1)\right) = 4.9n^2$ metre düşmüş olur. 3 saniye sonra bu $4.9 \cdot 9 = 44.1$ m eder. @fig:gau-falling ilk 4 saniyeyi gösteriyor. @prop:gau-third gereğince taş, 3. ve 4. saniyelerde, 1. ve 2. saniyelerde düştüğünün 3 katı kadar yol alır.
:::

::: figure fig:gau-falling {fig=s20-gau-falling width=0.85}
Bir taş durgun hâlden düşüyor. Noktalar taşı 0, 1, 2, 3 ve 4. saniyelerde gösteriyor. Sağda her saniyenin yolları var: 4.9 m çarpı 1, 3, 5 ve 7. Solda başlangıçtan itibaren yollar var: 4.9 m çarpı 1, 4, 9 ve 16.
:::

::: check chk:gau-odd
1. İlk 30 tek sayının toplamını ve ilk 30 çift sayının toplamını bulun.
2. $51 + 53 + \dots + 99$ toplamını iki karenin farkı olarak bulun.
3. @ex:gau-falling örneğindeki taş 5 saniye sonra ne kadar düşmüş olur? Beşinci saniyede ne kadar düşer?
4. Kenarı 6 olan bir kareyi kenarı 7 olan bir kareye dönüştüren L şeklini çizin. Kaç karesi var?
:::
