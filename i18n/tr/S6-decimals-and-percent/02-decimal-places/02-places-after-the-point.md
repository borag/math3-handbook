---
title: Noktadan sonraki basamaklar
source: content/S6-decimals-and-percent/02-decimal-places/02-places-after-the-point.md
source_hash: "f1526498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2 ve S4'te doğal sayılar için bir basamak tablosu kullandınız: birler, onlar, yüzler, binler ve daha fazlası. Her basamak, sağındaki basamağın 10 katı değerindedir. Şimdi tablo noktanın ötesine de uzanıyor.

## Noktanın iki yanında tablo

@fig:dpl-chart içindeki tabloya bakın. Nokta birler basamağından sonra durur. Sağında onda birler, yüzde birler ve binde birler vardır. Tablonun üstündeki oklar, noktanın her iki yanında da her basamağın sağındaki basamağın 10 katı değerinde olduğunu gösterir.

::: figure fig:dpl-chart {fig=s6-dpl-chart width=1}
Yüzler basamağından binde birler basamağına kadar uzanan, birler basamağından sonra noktası olan bir basamak tablosu. İlk satırda 2.345, ikinci satırda 306.07 yazılıdır. Oklar, her basamağın sağındaki basamağın 10 katı olduğunu söyler.
:::

İlk satırdaki sayı 2.345'tir. 2, 2 birlik değerindedir. 3, 3 tane onda bir, 4, 4 tane yüzde bir ve 5, 5 tane binde bir değerindedir. İkinci satırdaki sayı 306.07'dir. Bu sayıda 3 yüzlük, 0 onluk, 6 birlik, 0 tane onda bir ve 7 tane yüzde bir vardır.

Noktadan sonraki basamakların adlarında “birler” sözcüğü vardır: onda birler, yüzde birler, binde birler. Noktadan önceki basamakların adları onlar, yüzler ve binlerdir. Birler basamağı ortadadır. “Birde birler” diye bir basamak yoktur.

::: proposition prop:dpl-place-worth (Bir basamağın değeri)
Bir basamak tablosunda her basamak, sağındaki basamağın 10 katı, solundaki basamağın ise onda biri değerindedir. Bu, noktadan önce de sonra da doğrudur.
:::

::: proof (Neden işe yarar)
Noktadan önce bunu S2'den biliyorsunuz: 10 birlik bir onluk, 10 onluk bir yüzlük yapar. Noktadan sonra bu, @prop:dpl-ten-of-each kuralıdır: 10 tane binde bir bir yüzde bir, 10 tane yüzde bir bir onda bir, 10 tane onda bir de 1 bütün yapar. Böylece @fig:dpl-chart içindeki her ok “çarpı 10” der. Öbür yöne, soldan sağa gidersek her basamak kendinden öncekinin onda biridir.
:::

## Ondalık basamaklar

**Ondalık basamak**, noktadan sonraki bir basamaktır. Birinci ondalık basamak onda birler, ikincisi yüzde birler, üçüncüsü binde birlerdir. Noktadan sonra 2 rakamı olan bir ondalık gösterimin “2 ondalık basamağı var” deriz.

- 7.5'in 1 ondalık basamağı var.
- 0.35'in 2 ondalık basamağı var.
- 2.345'in 3 ondalık basamağı var.
- 306.07'nin 2 ondalık basamağı var. Noktadan sonraki 0 da sayılır: o, onda birler basamağındaki bir rakamdır.

Ondalık basamak sayısı, sayıdaki en küçük parçanın büyüklüğünü söyler. 2 ondalık basamağı olan bir sayı, kaç tane yüzde bir olduğunu söyler. 3 ondalık basamağı olan bir sayı, kaç tane binde bir olduğunu söyler.

::: example ex:dpl-count-places (En küçük basamakla sayın)
2.345'in 3 ondalık basamağı var, bu yüzden binde birlerle sayar. Bir bütün 1000 tane binde birdir, bu yüzden 2 bütün 2000 tane binde birdir. Sayı $2000 + 345 = 2345$ tane binde birdir:
$$2.345 = \frac{2345}{1000}.$$
Aynı biçimde 306.07'nin 2 ondalık basamağı var, bu yüzden $306.07 = \frac{30\,607}{100}$.
:::

::: example ex:dpl-read-aloud (Okumanın iki yolu)
4.08'i “dört tam yüzde sekiz” diye okuruz. Bu okunuş, sayının ne olduğunu söyler. Onu “dört nokta sıfır sekiz” diye de okuyabiliriz. O zaman noktadan sonraki her rakamı söyleriz, 0'ı da. “Dört nokta sekiz” ise 4.08 değil, 4.8'dir.
:::

::: pitfall pit:dpl-say-digits (Nokta yirmi beş)
0.25'i “sıfır nokta yirmi beş” diye okuyanları da duyarsınız. Ama “yirmi beş”, 2 onluk ve 5 birlik gibi duyulur. Oysa 2, 2 tane onda bir; 5 ise 5 tane yüzde birdir. Sayının ne olduğunu en iyi “sıfır tam yüzde yirmi beş” okunuşu söyler.
:::

::: check chk:dpl-places
1. 51.763 sayısında 6'nın basamak değeri kaçtır? 3'ün basamak değeri kaçtır?
2. 8.04, 0.5 ve 12.300 sayılarının kaçar ondalık basamağı var?
3. 7.026'yı paydası 1000 olan bir kesir olarak yazın.
:::
