---
title: Bölünebilirlik
source: content/F1-proofs/08-integers/02-divisibility.md
source_hash: "bf2b270e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fırıncı 12 ekmeği poşetlere koyuyor. Her poşette aynı sayıda ekmek var ve hiç ekmek artmıyor. 1, 2, 3, 4, 6 ya da 12 ekmeklik poşetler kullanabilir ama 5 ekmeklik poşetler kullanamaz, çünkü 5'lik iki poşet 2 ekmek artırır, üç poşet ise 15 ekmek ister. İşe yarayan sayılar, $k$ poşet sayısı olmak üzere $12 = d \cdot k$ eşitliğini sağlayan $d$ sayılarıdır. Bu kısım, bu fikri negatif sayılar dâhil bütün tam sayılar için kesinleştirir ve bölümün geri kalanında kullandığımız kuralları ispatlar.

## Bölenler ve katlar

::: definition def:divides (Bölünebilirlik)
$a$ ve $b$ tam sayı olsun. $b = ak$ olacak şekilde bir $k$ tam sayısı varsa $a$ sayısı $b$ sayısını **böler** (divides) deriz ve $a \mid b$ yazarız. O zaman $a$, $b$'nin bir bölenidir (divisor) ve $b$, $a$'nın bir **kat**ıdır (multiple). $a$ sayısı $b$ sayısını bölmüyorsa $a \nmid b$ yazarız.
:::

::: lean def:divides
:::

$a \mid b$ olduğunu ispatlamak için $k$ tam sayısını bulursunuz. $a \nmid b$ olduğunu ispatlamak için hiçbir $k$ tam sayısının işe yaramadığını gösterirsiniz. Birkaç örnek:

- $3 \mid 12$, çünkü $12 = 3 \cdot 4$. Ayrıca $-3 \mid 12$, çünkü $12 = (-3)(-4)$ ve $3 \mid -12$.
- $5 \nmid 12$. $12 = 5k$ ise $k$ sayısı 2 ile 3 arasındadır, çünkü $5 \cdot 2 < 12 < 5 \cdot 3$ ve 2 ile 3 arasında hiçbir tam sayı yoktur (@ex:int-between).
- Her $a$ tam sayısı için $a \mid 0$, çünkü $0 = a \cdot 0$. Yani 0 dâhil her tam sayı 0'ı böler.
- $0 \mid b$ yalnızca $b = 0$ için doğrudur, çünkü her $k$ için $0 \cdot k = 0$.
- Her $b$ için $1 \mid b$ ve $-1 \mid b$, çünkü $b = 1 \cdot b = (-1)(-b)$.
- $a \mid b$ ancak ve ancak $-a \mid b$ ise doğrudur, bu da ancak ve ancak $a \mid -b$ ise doğrudur. Yani işaretler bölünebilme için önemli değildir ve çoğu zaman $a, b \geq 0$ varsayabiliriz.

Bölüm 3'teki çift tam sayılar (@def:even), 2'nin katlarıdır. 12'nin bölenleri $\pm 1, \pm 2, \pm 3, \pm 4, \pm 6$ ve $\pm 12$'dir, toplam on iki tanedir. Pozitif olanlar fırıncının poşet boyutlarıdır.

::: pitfall pit:div-bar-not-slash
$a \mid b$ işareti doğru ya da yanlış olan bir önermedir. $a / b$ kesri ise bir sayıdır. Yani $3 \mid 12$ doğrudur, $12 \mid 3$ yanlıştır ve $12 / 3 = 4$. İkisini karıştıran “$3 \mid 12 = 4$” yazmayın. Sıraya da dikkat edin: $a \mid b$ içinde bölen ilk sırada, $b / a$ içinde ise ikinci sırada gelir. Ayrıca “$a \mid b$” ifadesi $a = 0$ için anlamlıdır, “$b / 0$” ise anlamsızdır.
:::

## Bölünebilirlik kuralları

Kuralları tanımdan ispatlarız. Her ispat aynı örüntüyü izler: her $a \mid b$ hipotezini, $k$'ye bir ad vererek $b = ak$ denklemi olarak yazın, hesaplayın ve sonucun ihtiyaç duyduğu tam sayıyı bulun.

::: proposition prop:divides-rules (Bölünebilirlik kuralları)
Her $a$, $b$, $c$, $x$ ve $y$ tam sayısı için:

1. $a \mid a$;
2. $a \mid b$ ve $b \mid c$ ise $a \mid c$;
3. $a \mid b$ ve $a \mid c$ ise $a \mid bx + cy$;
4. $a \mid b$ ve $b \neq 0$ ise $\lvert a \rvert \leq \lvert b \rvert$;
5. $a \mid b$ ve $b \mid a$ ise $a = b$ ya da $a = -b$.
:::

::: proof
1. $a = a \cdot 1$.
2. $b = ak$ ve $c = bl$ olsun; $k$ ve $l$ tam sayıdır. O zaman $c = (ak)l = a(kl)$ ve $kl$ bir tam sayıdır.
3. $b = ak$ ve $c = al$ olsun. O zaman $bx + cy = akx + aly = a(kx + ly)$ ve $kx + ly$ bir tam sayıdır.
4. $b = ak$ olsun. $b \neq 0$ olduğundan hem $a \neq 0$ hem $k \neq 0$ olur, yani $\lvert a \rvert > 0$ ve $\lvert k \rvert \geq 1$. $1 \leq \lvert k \rvert$ eşitsizliğini $\lvert a \rvert$ ile çarpın (@prop:int-order-rules, madde 3): $\lvert a \rvert \leq \lvert a \rvert \lvert k \rvert = \lvert b \rvert$.
5. $b = 0$ ise bir $l$ için $a = bl = 0$ olur, yani $a = b$. $b \neq 0$ ise $a \neq 0$ da olur, çünkü 0 yalnızca 0'ı böler. 4. madde gereğince $\lvert a \rvert \leq \lvert b \rvert$ ve $\lvert b \rvert \leq \lvert a \rvert$. Yani $\lvert a \rvert = \lvert b \rvert$ ve $a = \pm b$.
:::

::: lean prop:divides-rules
:::

Madde 3, en sık kullandığımız kuraldır. $x$ ve $y$ tam sayı olmak üzere $bx + cy$ ifadesi, $b$ ve $c$'nin bir tam sayı bileşimidir ve kural şunu söyler: $b$ ile $c$'nin bir ortak böleni, bunların her tam sayı bileşimini böler. İki özel durum $a \mid b + c$ ve $a \mid b - c$'dir. Madde 4, sıfırdan farklı bir tam sayının yalnızca sonlu sayıda böleni olduğunu, bunların hepsinin $-\lvert b \rvert$ ile $\lvert b \rvert$ arasında olduğunu söyler. Pozitif tam sayılar üzerinde madde 1, 2 ve 5, bölünebilmenin yansıyan, geçişken ve ters simetrik olduğunu söyler: bu, @ex:rel-divides-order örneğindeki kısmi sıralamadır.

::: example ex:div-consecutive (Ardışık tam sayılar)
$n$ bir tam sayı olsun ve $d$, $d \mid n$ ve $d \mid n + 1$ olan pozitif bir tam sayı olsun. Madde 3'te $x = -1$ ve $y = 1$ alınırsa $d$, $(n + 1) - n = 1$ sayısını böler. Madde 4 gereğince $d \leq 1$, yani $d = 1$. İki ardışık tam sayının 1'den başka ortak pozitif böleni yoktur.
:::

::: example ex:div-combination (Bir tam sayı bileşimi)
$7 \mid 2n + 3$ olsun. 7, $5n + 4$ sayısını böler mi? $n$'yi yok eden bir bileşim arayın: $5(2n + 3) - 2(5n + 4) = 15 - 8 = 7$. Yani $2(5n + 4) = 5(2n + 3) - 7$ ve 7, madde 3 gereğince sağ tarafı böler. Böylece $7 \mid 2(5n + 4)$. $7 \mid 5n + 4$ sonucuna varmak için 2 çarpanını sadeleştirmemiz gerekir. Bu adım, 7 ve 2 hakkında @sec:bezout kısmında ispatladığımız bir olguya ihtiyaç duyar (@lem:div-coprime-divides). Şimdilik bir durumu kontrol edin: $n = 2$ için $2n + 3 = 7$ ve $5n + 4 = 14$.
:::

::: example ex:div-not-rule (Yanlış olan bir kural)
$a \mid bc$ ise $a \mid b$ ya da $a \mid c$ doğru mudur? Hayır: $6 \mid 4 \cdot 9 = 36$ ama $6 \nmid 4$ ve $6 \nmid 9$. Bölüm 9, $a$ asal olduğunda kuralın doğru olduğunu ispatlar. Bir kuralın yanlış olduğunu göstermek için tek bir karşı örnek yeter.
:::

::: check chk:div-divides
1. $-4 \mid 20$ doğru mu? $20 \mid -4$ doğru mu? $0 \mid 0$ doğru mu? Her cevap için bir gerekçe verin.
2. 18'in ve 30'un pozitif bölenlerini ve bunların ortak pozitif bölenlerini yazın.
3. $a \mid b$ ise $a^2 \mid b^2$ olduğunu ispatlayın.
4. $a \mid b + c$ olup $a \nmid b$ ve $a \nmid c$ olan $a$, $b$ ve $c$ tam sayıları bulun.
:::
