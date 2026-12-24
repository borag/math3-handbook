---
title: Onda birler ve yüzde birler basamağına yuvarlayın
source: content/S6-decimals-and-percent/03-comparing-rounding/05-rnd-to-places.md
source_hash: "472b9162"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren 60 m koşuyor ve Kim süreyi kronometreyle ölçüyor. Kronometre 9.47 saniyeyi gösteriyor. Kim süreyi, her süre için bir ondalık basamak bulunan bir tabloya yazıyor. En yakın tam saniye olan 9, 9.47'den çok uzak. Bu yüzden Kim süreyi bir ondalık basamağa, yani en yakın onda bire yuvarlıyor.

## Sonraki basamağa bakın

Kural, doğal sayılardaki kuralla aynıdır. Onda birler basamağına yuvarlamak için yüzde birler basamağındaki rakama, yani hemen sağdaki basamağın rakamına bakın. Yüzde birler basamağına yuvarlamak için binde birler basamağındaki rakama bakın. Bu rakam 5 ya da daha büyükse yukarı yuvarlayın. 4 ya da daha küçükse aşağı yuvarlayın.

9.47 sayısında 7 tane yüzde bir var. 7, 5'ten büyük olduğu için yukarı yuvarlarız: $9.47 \approx 9.5$. Eren'in tablodaki süresi 9.5 saniyedir.

@fig:rnd-to-places (a) içindeki doğruya bakın. Doğru, yüzde birlerle 2.9'dan 3.0'a gider. 2.97 sayısı ortanın, yani 2.95'in ötesindedir. Bu yüzden bir ondalık basamağa 2.97 yukarı yuvarlanır ve 3.0 olur. 9 tane onda bir ile 1 tane onda bir daha 10 tane onda bir eder, bu da bir bütündür. $2.97 \approx 3.0$ yazarız. (b) içinde doğru, binde birlerle 0.34'ten 0.35'e gider. 0.348 sayısı ortanın, yani 0.345'in ötesindedir. Bu yüzden iki ondalık basamağa $0.348 \approx 0.35$ olur.

::: figure fig:rnd-to-places {fig=s6-rnd-to-places width=1}
Her birinin ortasında kesikli bir çizgi olan iki sayı doğrusu. (a) Yüzde birlerle 2.9'dan 3.0'a: bir ok 2.97'yi 3.0'a taşır. (b) Binde birlerle 0.34'ten 0.35'e: bir ok 0.348'i 0.35'e taşır.
:::

::: proposition prop:rnd-half-step (Yuvarlama bir sayıyı ne kadar kaydırır)
En yakın doğal sayıya yuvarladığınızda, bulduğunuz sayı ile ilk sayı arasındaki fark en fazla 0.5'tir. Onda birler basamağına yuvarladığınızda en fazla 0.05 uzaktadır. Yüzde birler basamağına yuvarladığınızda en fazla 0.005 uzaktadır.
:::

::: proof (Neden işe yarar)
Bir ondalık basamağı ele alın. Sayı, 2.9 ve 3.0 gibi yan yana iki onda birin arasındadır. Bu iki onda bir arasında 0.1 fark vardır ve orta nokta her birine 0.05 uzaktadır. Yuvarlama, iki onda birden yakın olanı verir. Sayı ortadaysa üsttekini verir. Sayı, yakın olan onda birden hiçbir zaman 0.05'ten fazla uzak değildir ve ortadayken her birine tam 0.05 uzaktadır. Aynı gerekçe, aralarında 1 fark olan doğal sayılar için ve aralarında 0.01 fark olan yüzde birler için de geçerlidir.
:::

::: example ex:rnd-one-place (Bir basamağa yuvarlayın)
Onda birler basamağına yuvarlayın. 6.042 sayısında 4 tane yüzde bir var, bu yüzden $6.042 \approx 6.0$. 0.96 sayısında 6 tane yüzde bir var, bu yüzden yukarı yuvarlayın: 9 tane onda bir ile 1 tane onda bir daha 10 tane onda bir eder, bu yüzden $0.96 \approx 1.0$. 15.35 sayısında 5 tane yüzde bir var, bu yüzden $15.35 \approx 15.4$.
:::

::: example ex:rnd-two-places (İki basamağa yuvarlayın)
Yüzde birler basamağına yuvarlayın. 1.204 sayısında 4 tane binde bir var, bu yüzden $1.204 \approx 1.20$. 5.995 sayısında 5 tane binde bir var, bu yüzden yukarı yuvarlayın: 99 tane yüzde bir ile 1 tane yüzde bir daha bir bütün eder, bu yüzden $5.995 \approx 6.00$.
:::

::: pitfall pit:rnd-keep-zero (Sıfırı koruyun)
Eren 2.97'yi onda birler basamağına yuvarlıyor ve 3 yazıyor. 3 ve 3.0 sayıları eşittir. Ama soru bir ondalık basamak istiyor, bu yüzden cevapta noktadan sonra bir rakam olmalıdır. 3.0 içindeki 0, okuyan kişiye sayının en yakın onda bire göre doğru olduğunu söyler. $2.97 \approx 3.0$ yazın.
:::

::: check chk:rnd-places
1. 4.762 sayısını önce onda birler, sonra yüzde birler basamağına yuvarlayın.
2. 0.096 sayısını yüzde birler basamağına yuvarlayın.
3. İki ondalık basamaklı bir sayı, onda birler basamağına yuvarlandığında 1.4 oluyor. Bu sayı en az kaç olabilir? En çok kaç olabilir?
:::
