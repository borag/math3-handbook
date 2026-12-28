---
title: "Yüzdeyle azalan değer"
source: content/S18-exponentials-and-logarithms/05-compound-interest/05-cmpd-depreciation.md
source_hash: "63a496b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yeni bir araba 20 000 lira olsun (hesap kolay olsun diye küçük bir fiyat seçtik). Bir yıl sonra artık ikinci el olduğu için değeri daha azdır. Yaygın bir kurala göre bir araba her yıl değerinin aynı yüzdesini kaybeder. Bu, negatif oranlı bir bileşik faizdir ve büyüme çarpanı bir [[decay-factor|azalma çarpanı]] olur.

## Değer kaybı

::: definition def:cmpd-depreciation (Değer kaybı)
Bir nesnenin değerinin zamanla azalmasına **değer kaybı** denir. Yıllık değer kaybı oranı $d$ ise ($0 < d < 1$), nesne her yıl, o yılın başındaki değerinin $d$ katını kaybeder. $t$ yıl sonraki değeri şudur:
$$ V = V_0 (1 - d)^t, $$
burada $V_0$, nesnenin yeniyken değeridir.
:::

Formül, @prop:dbl-formula önermesindeki formülün $1 - d$ azalma çarpanıyla yazılmış hâlidir: her yıl değerin $1 - d$ kadarı kalır. Bu türden bir değer kaybı bu yüzden [[exponential-decay|üstel azalmadır]]. $d = \%15$ olan araba için 1, 2 ve 5 yıl sonraki değerler 17 000, 14 450 ve yaklaşık 8874 liradır.

Başka bir kural her yıl aynı miktarı düşürür: araba yılda 2000 lira kaybeder ve 10 yıl sonra hiçbir değeri kalmaz. Buna doğrusal değer kaybı denir. @fig:cmpd-car iki kuralı karşılaştırıyor. Yüzde kuralı, değer büyükken başlangıçta büyük miktarlar düşürür, sonra giderek daha az düşürür.

::: figure fig:cmpd-car {fig=s18-cmpd-car width=0.9}
20 000 lira değerindeki bir araba 12 yıl boyunca. $20\,000 \cdot 0.85^t$ noktaları her yıl değerin $\%15$'i kadar düşer ve 0'a hiç ulaşmaz. Doğru her yıl 2000 lira düşer ve 10 yıl sonra 0'a ulaşır. İki kural $t = 0$'da, sonra $t = 6$ ile $t = 7$ arasında bir kez daha eşit değerler verir.
:::

::: proposition prop:cmpd-loss (Her yıldaki kayıp)
$d$ oranlı değer kaybında $t + 1$. yıldaki kayıp $d V_0 (1 - d)^t$'dir. Bu kayıplar yıldan yıla azalır ve ilk $n$ yıldaki toplamları $V_0 - V_0(1 - d)^n$'dir.
:::

::: proof
Değer $V_0(1 - d)^t$'den $V_0(1 - d)^{t+1}$'e düşer, bu yüzden kayıp $V_0(1 - d)^t\big(1 - (1 - d)\big) = d V_0 (1 - d)^t$'dir. Her kayıp, bir önceki kaybın $1 - d < 1$ katıdır, bu yüzden kayıplar azalır. İlk $n$ yılın kayıpları birlikte $V_0$'dan $V_0(1 - d)^n$'e düşüşe eşittir.
:::

::: example ex:cmpd-find-rate (Oranı bulun)
Bir makinenin fiyatı 20 000 liraydı ve 3 yıl sonra değeri 11 000 lira oldu. Makine her yıl aynı yüzdeyi kaybediyorsa değer kaybı oranını bulun.

$(1 - d)^3 = \frac{11\,000}{20\,000} = 0.55$ olmalıdır. Buradan $1 - d = 0.55^{1/3} \approx 0.8193$ ve $d \approx 0.181$ bulunur. Makine her yıl değerinin yaklaşık $\%18.1$'ini kaybeder.
:::

::: pitfall pit:cmpd-up-down (Aşağı ve yine yukarı)
Bir hisse senedi bir yıl $\%20$ düşüyor, ertesi yıl $\%20$ yükseliyor. İlk değerine geri dönmez: çarpanlar $0.8 \cdot 1.2 = 0.96$ verir, yani $\%4$ kayıp. $\%20$'lik bir düşüşten sonra ilk değerine dönmesi için hisse senedi $\%25$ yükselmelidir, çünkü $0.8 \cdot 1.25 = 1$.
:::

## Enflasyon

Fiyatlar da yüzdeyle değişir. Fiyatlar yılda $\%3$ artarsa, şimdi 100 lira tutan bir mal sepeti $t$ yıl sonra $100 \cdot 1.03^t$ lira tutar. Fiyatların bu artışına enflasyon denir. Soruyu ters çevirin: Bugünkü 100 liranın satın alma gücü gelecekte ne kadar olur? Aynı para sepetin $\frac{1}{1.03^t} = \left(\frac{1}{1.03}\right)^t$ kadarını alır, yani paranın değeri her yıl $\frac{1}{1.03} \approx 0.971$ çarpanıyla azalır (@fig:cmpd-inflation).

::: figure fig:cmpd-inflation {fig=s18-cmpd-inflation width=0.85}
Fiyatlar yılda $\%3$ artarken 100 liranın, bugünün fiyatlarıyla satın alma gücü. $100 \cdot 1.03^{-t}$ noktaları 10 yıl sonra 74.4'e, 20 yıl sonra 55.4'e ve 30 yıl sonra 41.2'ye düşer.
:::

Bu yüzden yılda $\%2$ getiren birikim, fiyatlar yılda $\%3$ arttığında değer kaybeder. Bir yıl sonra 100 lira 102 lira olmuştur ama sepet 103 lira tutar. Reel büyüme çarpanı $\frac{1.02}{1.03} \approx 0.990$'dır, yani yılda yaklaşık $\%1$ kayıp.

## Sonraki bölüm için bir soru

@fig:cmpd-often içindeki resme dönün. En basit sayıları alın: yıllık $\%100$ faizle 1 lira, yani $P = 1$ ve $r = 1$. Yılda bir kez eklenince 2 verir. Yılda $n$ kez eklenince $\left(1 + \frac{1}{n}\right)^n$ verir.

| $n$ | 1 | 2 | 4 | 12 | 365 | 1000 |
|---|---|---|---|---|---|---|
| $\left(1 + \frac1n\right)^n$ | 2 | 2.25 | 2.4414 | 2.6130 | 2.7146 | 2.7169 |

@prop:cmpd-split önermesine göre $n$ bir doğal sayıyla çarpıldığında sayılar büyür. Sayılar sınırsız mı büyür, yani faizi her saniye ekleyen bir banka istediğiniz her miktarı öder mi? Yoksa bir tavanın altında mı kalır? @fig:cmpd-question ilk değerleri gösteriyor. Jacob Bernoulli bu soruyu 1683'te sordu [@maor1994] ve Bölüm 6 bu soruyu cevaplıyor.

::: figure fig:cmpd-question {fig=s18-cmpd-question width=0.85}
$n = 1, 2, \dots, 40$ için $\left(n, \left(1 + \frac1n\right)^n\right)$ noktaları. Noktalar 2 ve 2.25 ile başlar, giderek daha yavaş yükselir ve 2.72'nin altında kalır.
:::

::: check chk:cmpd-depreciation
1. Bir telefon 30 000 lira tutuyor ve her yıl değerinin $\%25$'ini kaybediyor. 3 yıl sonraki değerini bulun.
2. Bir araba her yıl değerinin $\%12$'sini kaybediyor. 5 yıl sonra ilk değerinin yüzde kaçı kalır?
3. Fiyatlar yılda $\%2$ artıyor. Bugünkü 1000 liranın 10 yıl sonraki satın alma gücü, bugünün parasıyla ne kadardır?
4. $\left(1 + \frac{1}{10}\right)^{10}$ değerini dört ondalık basamağa kadar hesaplayın. Tablodaki $n = 4$ ve $n = 12$ değerlerinin arasında mı?
:::
