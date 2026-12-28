---
title: "Bugünkü değer ve bir krediyi geri ödeme"
source: content/S20-sequences-and-series/05-geometric-sums/04-gsm-loans.md
source_hash: "82badd6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Para biriktiren kişi parayı şimdi öder, sonra geri alır. Borç alan kişi parayı şimdi alır, sonra öder. Farklı zamanlardaki paraları karşılaştırmak için her tutarı tek bir zaman noktasına taşırız. Para biriktiren için bu nokta sondur, borç alan için başlangıçtır.

## Bugünkü değer

::: definition def:gsm-present-value (Bugünkü değer)
Bir dönem için faiz oranı $i > 0$ olsun. $k$ dönem sonra ödenecek bir $A$ tutarının **bugünkü değer**i şudur:
$$ \frac{A}{(1 + i)^k} = A(1 + i)^{-k}. $$
Bu, $i$ oranıyla $k$ dönemde $A$'ya ulaşan tutardır.
:::

Bugünkü değerle S18'de tanışmıştınız (@sec:cmpd-yearly). Örneğin yıllık %5 oranla 3 yıl sonraki 1000 liranın bugünkü değeri $1000 \cdot 1.05^{-3} \approx 863.84$ liradır. 863.84 lirayı şimdi bankaya koyarsanız 3 yıl sonra 1000 liranız olur. Bir tutarı $k$ dönem geriye taşımak onu $(1 + i)^k$'ye bölmek, $k$ dönem ileriye taşımak ise $(1 + i)^k$ ile çarpmaktır.

::: theorem thm:gsm-present (Bir anüitenin bugünkü değeri)
Bir anüitede $1, 2, \dots, n$ numaralı dönemlerin sonunda yapılan $n$ tane $P$ ödemesi vardır ve bir dönem için faiz oranı $i > 0$ olur. Ödemelerin bugünkü değerlerinin toplamı şudur:
$$ V = P \cdot \frac{1 - (1 + i)^{-n}}{i}. $$
:::

::: proof
$k$. dönemin sonundaki ödemenin bugünkü değeri $P(1 + i)^{-k}$'dir. Bu yüzden şu eşitlik geçerlidir:
$$ V = P(1 + i)^{-1} + P(1 + i)^{-2} + \dots + P(1 + i)^{-n}. $$
Bu, $n$ terimli bir geometrik seridir. İlk terimi $P(1 + i)^{-1}$, oranı 1'den küçük olan $(1 + i)^{-1}$'dir. @thm:gsm-sum gereğince şu eşitlik geçerlidir:
$$ V = \frac{P}{1 + i} \cdot \frac{1 - (1 + i)^{-n}}{1 - (1 + i)^{-1}}. $$
Paydadaki ifade $1 - \frac{1}{1 + i} = \frac{i}{1 + i}$'dir. Böylece $1 + i$ çarpanları sadeleşir ve $V = P \cdot \frac{1 - (1 + i)^{-n}}{i}$ bulunur.
:::

@fig:gsm-present, yıllık %6 faizle, yılda 1000 liralık ödemeler için toplamın beş terimini gösteriyor. Ödeme ne kadar geç yapılırsa bugünkü değeri o kadar küçüktür. Hepsi birlikte şimdi $1000 \cdot \frac{1 - 1.06^{-5}}{0.06} \approx 4212.36$ lira eder.

::: figure fig:gsm-present {fig=s20-gsm-present width=0.95}
Bir zaman çizgisinde 1. yıldan 5. yıla kadar yıl sonlarında yapılan 1000 liralık beş ödeme, yıllık %6 faizle. Her ok bir ödemeyi 0. yıla geri taşır. 0. yıldaki sütunlar bugünkü değerlerdir: 943.40, 890.00, 839.62, 792.09 ve 747.26. Yuvarlanmadan toplanınca 4212.36 bulunur.
:::

Başlangıçtaki $V$ değeri ile @thm:gsm-annuity teoremindeki, sondaki $A$ değeri birbirine bağlıdır: $V(1 + i)^n = P \cdot \frac{(1 + i)^n - 1}{i} = A$. Yani $V$, olması gerektiği gibi $A$'nın bugünkü değeridir.

## Bir kredinin taksiti

Bir banka şimdi $L$ tutarında kredi verir ve karşılığında $n$ tane eşit $P$ ödemesi alır. Kredinin faiz oranı $i$ ile ödemelerin bugünkü değeri $L$ olmalıdır. Bunu S18'de @exr:cmpd-loan-present alıştırmasında ispatlamıştınız. Yani $L = V$ olur ve denklemi $P$ için çözeriz.

::: proposition prop:gsm-payment (Bir kredinin taksiti)
Bir dönem için faiz oranı $i > 0$ olan $L$ tutarında bir kredi, dönem sonlarında yapılan $n$ eşit ödemeyle geri ödenir. Her ödeme şu tutardadır:
$$ P = \frac{L i}{1 - (1 + i)^{-n}}. $$
:::

::: proof
Son ödemeden sonra borç, ancak ve ancak ödemelerin bugünkü değeri $L$ ise sıfır olur. Bunu @prop:cmpd-loan önermesinde ve @exr:cmpd-loan-present alıştırmasında görmüştük. @thm:gsm-present gereği bu, $P \cdot \frac{1 - (1 + i)^{-n}}{i} = L$ demektir. $i$ ile çarpın ve pozitif olan $1 - (1 + i)^{-n}$ ifadesine bölün.
:::

Pay ve paydayı $(1 + i)^n$ ile çarparsanız $P = \frac{L i (1 + i)^n}{(1 + i)^n - 1}$ bulursunuz. Bu, @prop:cmpd-loan önermesindeki biçimdir.

## Geri ödeme tablosu

::: definition def:gsm-repayment-table (Geri ödeme tablosu)
Bir kredinin **geri ödeme tablosu**nda her ödeme için bir satır vardır. Satır; ödemeyi, dönemin faizini, ödemenin borcu kapatan kısmını ve ödemeden sonraki borcu gösterir.
:::

Her dönemde faiz, dönem başındaki borcun $i$ katıdır. Her ödemeyle önce bu faiz ödenir. Ödemenin kalanı borcun bir kısmını kapatır. Kenji yıllık %6 faizle 5 yıllığına 20 000 lira kredi çekiyor. @prop:gsm-payment gereği her yıl $P = \frac{20\,000 \cdot 0.06}{1 - 1.06^{-5}} \approx 4747.93$ lira öder. İşte Kenji'nin geri ödeme tablosu; her tutar iki ondalık basamağa yuvarlanmıştır.

| yıl | ödeme | faiz | kapatılan borç | kalan borç |
|---|---|---|---|---|
| 1 | 4747.93 | 1200.00 | 3547.93 | 16 452.07 |
| 2 | 4747.93 | 987.12 | 3760.81 | 12 691.26 |
| 3 | 4747.93 | 761.48 | 3986.45 | 8704.81 |
| 4 | 4747.93 | 522.29 | 4225.64 | 4479.17 |
| 5 | 4747.92 | 268.75 | 4479.17 | 0.00 |

Yuvarlama yüzünden sonda 0.01 fazla kalır, bu yüzden son ödeme 0.01 daha azdır. Kenji toplamda $5 \cdot 4747.93 - 0.01 = 23\,739.64$ öder, yani kredi için 3739.64 lira faiz ödemiş olur.

“Kapatılan borç” sütununa bakın: $3760.81 \approx 1.06 \cdot 3547.93$ ve $3986.45 \approx 1.06 \cdot 3760.81$. Borcu kapatan kısımlar her yıl 1.06 çarpanıyla büyür.

::: proposition prop:gsm-principal (Borcu kapatan kısımlar)
Bir dönem için faiz oranı $i > 0$ olan $L$ tutarında bir kredi, $n$ eşit $P$ ödemesiyle geri ödenir. $c_k$, $k$. ödemenin borcu kapatan kısmı olsun. O zaman $c_1 = P - iL$ ve her $k$ için $c_{k+1} = (1 + i)c_k$ olur. Yani $c_1, c_2, \dots, c_n$ oranı $1 + i$ olan bir geometrik dizidir ve toplamı $L$'dir.
:::

::: proof
$B_k$, $k$. ödemeden sonraki borç olsun ve $B_0 = L$ olsun. $k + 1$. ödeme $iB_k$ faizini öder, bu yüzden $c_{k+1} = P - iB_k$ olur ve borç $B_k - c_{k+1}$'e düşer. Özel olarak $c_1 = P - iL$'dir. $B_k = B_{k-1} - c_k$ olduğundan şu eşitlik geçerlidir:
$$ c_{k+1} = P - iB_k = P - iB_{k-1} + ic_k = c_k + ic_k = (1 + i)c_k. $$
$c_1, \dots, c_n$ kısımları birlikte borcun tamamını kapatır, çünkü borç son ödemeden sonra sıfırdır. Bu yüzden toplamları $L$'dir.
:::

Bu sonuçla @prop:gsm-payment önermesini kontrol edebiliriz. @thm:gsm-sum gereğince kısımların toplamı $c_1 \cdot \frac{(1 + i)^n - 1}{i}$ olur. $c_1 = P - iL$ iken bu toplam, ancak ve ancak $P\left((1 + i)^n - 1\right) = iL(1 + i)^n$ ise $L$'ye eşittir. Bu da yine @prop:cmpd-loan önermesindeki taksittir.

## Uzun vadeli krediler

Uzun vadeli bir kredide ilk ödemelerin büyük kısmını faiz alır. Ayşe ve Tom, yıllık %4 faizle 25 yıllığına 2 000 000 lira kredi çekerek bir daire alıyor. Yıllık ödemeleri $\frac{2\,000\,000 \cdot 0.04}{1 - 1.04^{-25}} \approx 128\,023.93$ liradır. İlk yılın faizi 80 000 liradır, bu yüzden ilk ödemenin yalnızca 48 023.93 lirası borcu kapatır. Toplamda $25 \cdot 128\,023.93 \approx 3\,200\,600$ lira öderler, bu da krediden 1 200 600 lira fazladır. @fig:gsm-split her ödemenin nasıl bölündüğünü gösteriyor. Borç başta yavaş düşer: 25 yılın 15'inden sonra hâlâ 1 038 388.72 lira borç vardır, bu da kredinin yarısından fazladır.

::: figure fig:gsm-split {fig=s20-gsm-split width=0.9}
Yıllık %4 faizli 2 000 000 liralık bir kredinin her biri 128 023.93 lira olan 25 yıllık ödemesi. Her sütunun koyu kısmı faizdir, açık kısmı borcu kapatır. Açık kısımlar her yıl 1.04 çarpanıyla büyür, 48 023.93 liradan yaklaşık 123 100 liraya çıkar.
:::

::: check chk:gsm-loans
1. Yıllık %3 faizle 4 yıl sonraki 5000 liranın bugünkü değerini bulun.
2. Aylık %0.5 faizle, her ayın sonunda yapılan 300 liralık 60 ödemenin bugünkü değerini bulun.
3. Aylık %1 faizli 9000 liralık bir kredi 24 eşit aylık ödemeyle geri ödeniyor. Ödemeyi ve geri ödeme tablosunun ilk satırını bulun.
4. Kenji'nin tablosunda borcu kapatan ilk kısım 3547.93'tür. 5. yıldaki kısmı tabloya bakmadan @prop:gsm-principal ile bulun.
:::
