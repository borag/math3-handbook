---
title: Doğru mu, ters mi?
source: content/S9-ratio-and-rate/11-inverse-proportion/04-direct-or-inverse.md
source_hash: "c6d021af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fırıncı ekmek satıyor. On ekmek 30 liraya, 20 ekmek 60 liraya satılıyor. Bir öğretmen 30 öğrenciyi takımlara ayırıyor. On takımda üçer öğrenci, 15 takımda ikişer öğrenci var. İki hikâyede de bir nicelik 10'dan daha büyük bir sayıya geçiyor. İlk hikâyede öbür nicelik de büyüyor. İkinci hikâyede küçülüyor. Elinizdeki hikâyenin hangi türden olduğuna nasıl karar verirsiniz? Bir tabloya bakın ve neyin aynı kaldığını test edin.

## İki test

Bölüm 9'dan doğru [[proportion]] testini biliyorsunuz: bütün ikililerde $y \div x$ [[ratio|oranı]] aynıdır. @sec:constant-product kısmında ters orantı testini gördünüz: bütün ikililerde $x \times y$ çarpımı aynıdır. @fig:ivp-tests bu iki testi üç tabloda gösteriyor.

::: figure fig:ivp-tests {fig=s9-ivp-tests width=1}
Üç tabloda iki test. (a) Her ikilide $y \div x$ 3'tür: nicelikler doğru orantılıdır. (b) Her ikilide $x \times y$ 36'dır: nicelikler ters orantılıdır. (c) $x \times y$ 9, 14 ve 12'dir ve $y \div x$ de değişir: nicelikler ne doğru ne ters orantılıdır.
:::

::: example ex:ivp-test-steps (Bir tabloyu test edin)
$x$ ve $y$ niceliklerinin doğru orantılı mı, ters orantılı mı, yoksa hiçbiri mi olduğuna karar verin.

| $x$ | 3 | 5 | 6 | 10 |
| --- | --- | --- | --- | --- |
| $y$ | 20 | 12 | 10 | 6 |

Adım 1. Yöne bakın. $x$ büyürken $y$ küçülüyor. Bu yüzden nicelikler doğru orantılı olamaz.

Adım 2. Her sütun için çarpımı hesaplayın: $3 \times 20 = 60$, $5 \times 12 = 60$, $6 \times 10 = 60$ ve $10 \times 6 = 60$.

Adım 3. Bütün çarpımlar 60. Demek ki $x$ ve $y$ ters orantılıdır ve sabit çarpım 60'tır.
:::

Adım 1 çabuk bir ilk bakıştır. Bir türü eleyebilir ama öbür türü ispatlayamaz. Karar veren test Adım 2'dir.

::: proposition prop:ivp-not-both (Asla ikisi birden değil)
Değerleri değişen iki nicelik hem doğru orantılı hem de ters orantılı olamaz.
:::

::: proof
$x'$ sayısı $x$'ten büyük olacak biçimde iki değer ikilisi alın: $(x, y)$ ve $(x', y')$. Nicelikler doğru orantılıysa, 1'den büyük bir $n$ sayısı için $x' = n \times x$ olur ve o zaman $y' = n \times y$ olur, yani $y'$, $y$'den büyüktür. Ters orantılıysa @prop:ivp-double-half uyarınca $y' = y \div n$ olur, yani $y'$, $y$'den küçüktür. Bir sayı $y$'den hem büyük hem küçük olamaz. Bu yüzden iki tür aynı anda geçerli olamaz.
:::

## Hız ve zaman

Uzunluğu sabit bir yolculukta hız ile zaman ters orantılıdır. Çarpım yoldur: yol = hız × zaman. Bu, Bölüm 4'teki [[speed|hızın]] yeni bir okunuşudur.

Zaman sabit olunca hikâye değişir. Bir araba 2 saat gidiyor. 50 km/sa hızla 100 km, 80 km/sa hızla 160 km yol alıyor. Şimdi hız ile yol doğru orantılıdır ve oran 2'dir, yani zamandır. Aynı üç nicelik, ters orantı da verebilir, doğru orantı da. Hangi niceliğin sabit kaldığına bağlıdır.

::: example ex:ivp-speed-fixed (Hangi nicelik sabit?)
1. Bir koşucu 10 km koşuyor. Yol sabit olduğu için koşucunun hızı ile süresi ters orantılıdır.
2. Bir koşucu 1 saat koşuyor. Zaman sabit olduğu için hız ile yol doğru orantılıdır.
3. Bir koşucu 12 km/sa hızla koşuyor. Hız sabit olduğu için zaman ile yol doğru orantılıdır.
:::

## Paylar ve payın büyüklüğü

600 liralık bir ödül eşit olarak paylaştırılıyor. Kazananların sayısı ile her payın büyüklüğü ters orantılıdır ve sabit çarpım 600'dür. İki kazanan üç yüzer lira, 3 kazanan iki yüzer lira, 5 kazanan yüz yirmişer lira alır.

Her kazanan aynı sabit miktarı, örneğin 50 lirayı alıyorsa hikâye doğru orantılıdır. Kazananların sayısı ile ödenen toplam para doğru orantılıdır: 2 kazanan 100 liraya, 3 kazanan 150 liraya mal olur. Yine şunu sorun: sabit olan toplam para mı, yoksa payın büyüklüğü mü?

## İkisi de olmayan hikâyeler

Birçok hikâye ne doğru orantılıdır ne ters orantılı. İşte üç örnek.

::: example ex:ivp-neither (Ne doğru ne ters orantı)
1. Bir taksinin açılış ücreti 30 lira, her kilometre için ücret 10 lira. 1 km'nin tutarı 40 lira, 2 km'nin tutarı 50 liradır. $40 \div 1$ ve $50 \div 2$ oranları farklıdır ve $1 \times 40$ ile $2 \times 50$ çarpımları da farklıdır.
2. Bir çocuğun yaşı ve boyu: birlikte büyürler ama yaş iki katına çıkınca boy iki katına çıkmaz.
3. @fig:ivp-tank içindeki depoda kalan su: zaman büyürken azalır ama çarpım aynı değildir.
:::

::: pitfall pit:ivp-direction-only (Yalnızca yöne bakarak karar vermek)
Ravi $x = 1, 2, 4$ ve $y = 9, 7, 3$ tablosunu görüyor. Şöyle diyor: “$x$ büyürken $y$ azalıyor, o hâlde ters orantılılar.” Oysa $1 \times 9 = 9$, $2 \times 7 = 14$ ve $4 \times 3 = 12$. Çarpımlar aynı değil. “Biri artınca öteki azalır” bir ipucudur, test değildir. Çarpımları her zaman hesaplayın.
:::

::: check chk:ivp-direct-inverse
Her tablo için $x$ ve $y$ niceliklerinin doğru orantılı mı, ters orantılı mı, yoksa hiçbiri mi olduğuna karar verin. Varsa sabiti yazın.

1. $x$: 2, 4, 5; $y$: 10, 5, 4.
2. $x$: 2, 4, 5; $y$: 6, 12, 15.
3. $x$: 2, 4, 5; $y$: 12, 8, 6.
4. Bir havuz, hepsi birbirinin aynı olan hortumlarla dolduruluyor. Hortum sayısı ile havuzun dolma süresi doğru orantılı mı, ters orantılı mı, yoksa hiçbiri mi? Neyi varsayıyorsunuz?
:::
