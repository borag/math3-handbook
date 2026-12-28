---
title: "Bir çarpanla büyümek"
source: content/S18-exponentials-and-logarithms/01-doubling/02-dbl-growth-factor.md
source_hash: "59d6e55d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tahtadaki pirinç bir kareden ötekine iki katına çıkar. Pek çok nicelik aynı biçimde büyür, ama başka bir çarpanla. Bir bakteri kültürü her saat üç katına çıkar. Bir kasaba her yıl $\%3$ büyür. Her durumda bir adım, niceliği aynı sayıyla çarpar.

## Büyüme çarpanı ve başlangıç değeri

::: definition def:dbl-growth (Sabit bir çarpanla büyüme)
Bir nicelik adım adım değişir ve değerleri $Q_0, Q_1, Q_2, \dots$ olur. Başlangıç değeri pozitif ve her değer kendinden önceki değerin $b$ katı ise, yani $Q_0 > 0$ ve her $n$ için $Q_{n+1} = b \cdot Q_n$ ise, nicelik $b > 1$ sabit çarpanıyla büyür. $b$ sayısına **büyüme çarpanı**, ilk değer olan $a = Q_0$'a **başlangıç değeri** denir.
:::

Adımlar saatler, yıllar, bir tahtanın kareleri ya da bir kâğıdın katlanmaları olabilir. Pirinçte adımlar karelerdir, başlangıç değeri 1'dir ve büyüme çarpanı 2'dir.

::: proposition prop:dbl-formula (Bir çarpanla büyüme kuralı)
Bir niceliğin başlangıç değeri $a$ ise ve $b$ çarpanıyla büyüyorsa, $n$ adım sonra değeri şudur:
$$ Q_n = a \cdot b^n. $$
:::

::: proof
$Q_{n+1} = b \cdot Q_n$ kuralı önce $Q_1 = a \cdot b$, sonra $Q_2 = b \cdot Q_1 = a \cdot b^2$, sonra $Q_3 = a \cdot b^3$ verir. Her adım bir $b$ çarpanı daha ekler, başka bir şey eklemez. $n$ adım sonra $n$ tane $b$ çarpanı vardır, bu yüzden $Q_n = a \cdot b^n$ olur.
:::

Bu biçimdeki bir nicelik **üstel büyüme** gösterir: değişken olan $n$ adım sayısı, [[exponent|üs]] konumundadır. “Üstel” sözcüğü değişkenin nerede olduğunu söyler, niceliğin başlangıçta ne kadar hızlı büyüdüğünü söylemez.

::: example ex:dbl-bacteria
Bir kültürde öğlen 100 bakteri var ve her bakteri her saat ikiye bölünüyor. Akşam saat 6'da kaç bakteri vardır?

Başlangıç değeri $a = 100$, büyüme çarpanı $b = 2$ ve adım bir saattir. 6 adım sonra $100 \cdot 2^6 = 6400$ bakteri vardır. @fig:dbl-bacteria sayıları gösterir.
:::

::: figure fig:dbl-bacteria {fig=s18-dbl-bacteria width=0.8}
@ex:dbl-bacteria örneğindeki bakteriler, öğlenden başlayarak her saat sayılıyor. Yükseklikler $n = 0, 1, \dots, 6$ için $100 \cdot 2^n$'dir. Her ok 2 ile çarpar.
:::

## Eşit oranlar

Bir tabloda bir çarpanla büyümeyi nasıl anlarız? Her değeri kendinden önceki değere böleriz.

::: proposition prop:dbl-ratio-test (Sabit oran koşulu)
$Q_0, Q_1, Q_2, \dots$ pozitif değerler olsun. Bu değerler, ancak ve ancak $\frac{Q_{n+1}}{Q_n}$ oranı her $n$ için aynı $b$ sayısı ise $Q_n = a \cdot b^n$ biçimindedir. Bu durumda $a = Q_0$ olur.
:::

::: proof
$Q_n = a \cdot b^n$ ise, [[laws-of-exponents|üslerin]] bölme kuralına göre her $n$ için $\frac{Q_{n+1}}{Q_n} = \frac{a \cdot b^{n+1}}{a \cdot b^n} = b$ olur. Tersine, her oran $b$ ise her $n$ için $Q_{n+1} = b \cdot Q_n$ olur ve @prop:dbl-formula bize $Q_n = Q_0 \cdot b^n$ verir.
:::

Doğrusal bir kuralda farklar eşittir: adımdan adıma aynı sayı eklenir. Bir çarpanla büyümede oranlar eşittir: adımdan adıma aynı sayıyla çarpılır. @fig:dbl-ratios iki koşulu tek bir sayı dizisinde gösterir.

::: figure fig:dbl-ratios {fig=s18-dbl-ratios width=0.9}
3, 6, 12, 24, 48 dizisi. Üstündeki oranların hepsi 2'dir, bu yüzden dizi 2 çarpanıyla büyür. Altındaki farklar 3, 6, 12 ve 24'tür, eşit değildir, bu yüzden dizi doğrusal değildir.
:::

::: example ex:dbl-which-table
Hangi diziler sabit bir çarpanla büyür? Kuralı yazın.

(a) 5, 15, 45, 135 (b) 2, 6, 10, 14 (c) 80, 88, 96.8, 106.48

(a) Oranlar $\frac{15}{5} = \frac{45}{15} = \frac{135}{45} = 3$'tür. Demek ki $Q_n = 5 \cdot 3^n$. (b) Oranlar önce 3, sonra $\frac{10}{6}$'dur ve birbirinden farklıdır. Farkların hepsi 4'tür, bu yüzden bu dizi doğrusaldır: $Q_n = 2 + 4n$. (c) Oranlar $\frac{88}{80} = 1.1$, $\frac{96.8}{88} = 1.1$ ve $\frac{106.48}{96.8} = 1.1$'dir. Demek ki $Q_n = 80 \cdot 1.1^n$.
:::

## Yüzdeler çarpan olarak

Bir adımda $\%p$ büyüme, niceliğin $\frac{p}{100}$ katını kendisine ekler. Yeni değer $Q \cdot \left(1 + \frac{p}{100}\right)$ olur. Bu sayı S9'daki [[multiplier|değişim çarpanıdır]] ve büyüme çarpanıdır. $\%3$'lük büyümenin çarpanı $1.03$, $\%50$'lik büyümenin çarpanı $1.5$'tir.

::: example ex:dbl-town
Bir kasabanın nüfusu 20 000 kişidir ve her yıl $\%3$ artıyor. $n$ yıl sonraki nüfusu yazın ve $n = 10$ için hesaplayın.

Çarpan $b = 1.03$'tür, bu yüzden $n$ yıl sonraki nüfus $20\,000 \cdot 1.03^n$ olur. 10 yıl sonra $20\,000 \cdot 1.03^{10} \approx 20\,000 \cdot 1.3439 \approx 26\,900$ olur.
:::

::: pitfall pit:dbl-add-percents (Yüzdeler toplanmaz)
“Kasaba yılda $\%10$ büyüyor, o hâlde üç yılda $\%30$ büyür.” Bu yanlıştır. Üç yıl için çarpan $1.1^3 = 1.331$'dir, yani büyüme $\%33.1$'dir. Her yıl, bir önceki yıldan daha büyük bir sayının $\%10$'unu ekler (@fig:dbl-percents). Birkaç adımın büyüme çarpanları çarpılır; büyüme yüzdeleri ise toplanmaz.
:::

::: figure fig:dbl-percents {fig=s18-dbl-percents width=0.75}
Yılda $\%10$ büyüyen 100'lük bir nicelik. Sütunlar 100, 110, 121 ve 133.1'i gösterir. 130'daki kesikli çizgi, @pit:dbl-add-percents tuzağındaki yanlış cevaptır. Her yıl bir önceki yıldan daha fazla ekler: önce 10, sonra 11, sonra 12.1.
:::

::: check chk:dbl-growth-factor
1. Bir niceliğin başlangıç değeri 7 ve büyüme çarpanı 2'dir. $n$ adım sonraki değerini yazın ve $n = 5$ için hesaplayın.
2. 4, 6, 9, 13.5 dizisi sabit bir çarpanla büyüyor mu? Büyüyorsa kuralı yazın.
3. Yılda $\%8$'lik bir büyümenin ve yılda $\%100$'lük bir büyümenin büyüme çarpanını yazın.
4. Bir fiyat iki yıl boyunca yılda $\%5$ artıyor. Toplamda yüzde kaç artmıştır?
:::
