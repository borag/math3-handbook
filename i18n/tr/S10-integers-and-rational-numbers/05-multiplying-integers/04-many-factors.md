---
title: Çok sayıda çarpan
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/04-many-factors.md
source_hash: "31d55f5e"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$(-1) \times (-1) \times (-1)$ çarpımının işareti nedir? Soldan başlayarak çarpın. İlk iki çarpan 1 verir ve $1 \times (-1) = -1$ olur. Dördüncü bir $-1$ çarpanıyla çarpım yeniden 1 olur. Her $-1$ çarpanı işareti değiştirir. Çok sayıda çarpanın çarpımlarında işareti bulmak için negatif çarpanları saymak yeterlidir.

## Negatif çarpanları saymak

@fig:imu-running, $(-2) \times 3 \times (-1) \times (-4)$ çarpımının soldan sağa doğru hesaplanışını gösterir. Her negatif çarpandan sonra çarpımın işareti değişir. Her pozitif çarpandan sonra ise aynı kalır.

::: figure fig:imu-running {fig=s10-imu-running width=1}
$(-2) \times 3 \times (-1) \times (-4)$ çarpımının soldan sağa doğru hesaplanışı. Ara çarpımlar $-2$, $-6$, 6 ve $-24$'tür. Taralı kutularda negatif sayılar vardır. Üç negatif çarpan, çarpımı negatif yapar.
:::

::: proposition prop:imu-count (Bir çarpımın işareti)
Birkaç sayının çarpımında:

1. çarpanlardan biri 0 ise çarpım 0'dır;
2. hiçbir çarpan 0 değilse, negatif çarpanların sayısı çift olduğunda çarpım pozitif, tek olduğunda negatiftir.
:::

::: proof
Birleşme özelliği sayesinde soldan sağa, her seferinde bir çarpan olacak şekilde çarpabiliriz. Birinci bent için: ara çarpımlar bir adımda 0 çarpanına ulaşır. O adımdaki çarpım, bir sayının 0 ile çarpımıdır; @prop:imu-zero ve değişme özelliği gereğince bu 0'dır. Bundan sonra her adım 0'ı bir sayıyla çarpar ve 0 verir. İkinci bent için ilk çarpanla başlayalım. @thm:imu-sign-rules gereğince pozitif bir çarpanla çarpmak işareti korur, negatif bir çarpanla çarpmak ise değiştirir. Hiçbir çarpan alınmadan önce işaret pozitiftir ve her negatif çarpan için bir kez değişir. Çift sayıda değişimden sonra pozitif, tek sayıda değişimden sonra negatif olur.
:::

::: example ex:imu-many (Çok sayıda çarpanın çarpımları)
1. $(-1) \times (-1) \times (-1) = -1$: üç negatif çarpan, yani tek sayıda.
2. $(-2) \times (-2) \times (-2) \times (-2) = 16$: dört negatif çarpan, yani çift sayıda.
3. $(-5) \times 4 \times (-3) \times 0 \times (-7) = 0$: çarpanlardan biri 0.
4. $(-0.5) \times (-4) \times (-3) = -6$.
5. $(-1) \times 2 \times (-3) \times 4 \times (-5) = -120$.
:::

::: example ex:imu-many-non (Örnek olmayan bir durum)
Leo şöyle diyor: “$(-2) \times (-3) \times 5$ içinde negatif sayılar var, öyleyse çarpım negatiftir.” Ama iki negatif çarpan var, yani çift sayıda. $(-2) \times (-3) = 6$ örneğindeki gibi işaretleri birbirini götürür. Böylece çarpım $6 \times 5 = 30$ olur; bu pozitif bir sayıdır.
:::

## Çok sayıda çarpan için bir yöntem

Birleşme ve değişme özellikleri, çarpanları istediğiniz sırayla çarpmanızı sağlar. Büyüklükleri hesaplamayı kolaylaştıran bir sıra seçin.

::: example ex:imu-method-many (Dört çarpanlı bir çarpım)
$(-25) \times (-7) \times 4 \times (-2)$ çarpımını bulun.

Adım 1. 0 çarpanı olup olmadığına bakın. Yok.

Adım 2. Negatif çarpanları sayın: $-25$, $-7$ ve $-2$. Bunlar 3 tane, yani tek sayıda; bu yüzden çarpım negatiftir.

Adım 3. Mutlak değerleri kolay bir sırayla çarpın: $25 \times 4 = 100$ ve $7 \times 2 = 14$, bu yüzden büyüklük $100 \times 14 = 1{,}400$ olur.

Adım 4. İşaretle büyüklüğü birleştirin. Çarpım $-1{,}400$ olur.
:::

::: pitfall pit:imu-count-factors (Eksi işaretlerini değil, çarpanları sayın)
Yalnızca bir çarpımın negatif çarpanlarını sayın. Bir çıkarma işleminin eksi işareti bir çarpan değildir. $(-2) \times 3 - 4$ ifadesinde bir negatif çarpan ve bir çıkarma işlemi vardır: değeri $-6 - 4 = -10$ olur. Ayrıca $-(-3)$ gibi bir çarpan, pozitif 3 sayısıdır.
:::

::: check chk:imu-many-factors
1. Önce işareti, sonra değeri bulun: $(-2) \times (-3) \times (-4)$ ve $(-1) \times (-1) \times (-1) \times (-1) \times (-1) \times (-1)$.
2. $(-4) \times 5 \times (-25)$ çarpımını kolay bir sırayla bulun.
3. $(-8) \times 13 \times 0 \times (-6)$ çarpımını bulun.
4. Hiçbiri 0 olmayan 7 sayının çarpımı pozitiftir. Çarpanlardan kaç tanesi negatif olabilir?
:::
