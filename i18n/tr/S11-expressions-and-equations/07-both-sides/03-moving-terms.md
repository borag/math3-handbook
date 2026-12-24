---
title: Terimleri taşımak
source: content/S11-expressions-and-equations/07-both-sides/03-moving-terms.md
source_hash: "b4b88a06"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

$5x - 3 = 2x + 9$ denklemini terazi yöntemiyle çözün. İlk adım, $-3$'ün yok olması için iki tarafa da 3 eklemektir. @fig:bot-move bu adımı üç satırda gösteriyor.

::: figure fig:bot-move {fig=s11-bot-move width=0.75}
$5x - 3 = 2x + 9$ denkleminin iki tarafına da $3$ ekleyin. Solda $-3 + 3 = 0$ olduğundan terim yok olur. Sağda $9 + 3 = 12$. $-3$ terimi sanki diğer tarafa atlayıp $+3$ olarak geri gelir.
:::

İlk ve son satıra bakın. $-3$ terimi sol taraftan ayrıldı ve $+3$ terimi sağ tarafa geldi. Sanki terim “$=$” işaretinin üzerinden karşıya geçmiş ve işaretini değiştirmiş gibi görünür. Bu, “iki tarafa da 3 ekleyin” adımını yazmanın kısa bir yoludur. Yeni bir kural değildir.

## İşaret neden değişir

Kısa yol her terim için işe yarar; $2x$ gibi $x$ içeren terimler için de. Herhangi bir $T$ [[term|terimi]] için önerme şudur.

::: proposition prop:bot-move-term (Bir terimi taşımak)
$A$, $B$ ve $T$, $x$ cinsinden ifadeler olsun. $A + T = B$ ve $A = B - T$ denklemleri aynı çözüm kümesine sahiptir.
:::

::: proof
$x$ yerine herhangi bir sayı alın. O zaman $A$, $B$ ve $T$ birer sayıya dönüşür. Bu sayı için $A + T = B$ doğruysa, iki taraftan da $T$'nin değerini çıkarın: $A = B - T$ doğru olur. $A = B - T$ doğruysa, iki tarafa da $T$'nin değerini ekleyin: $A + T = B$ doğru olur. Demek ki bir sayı için birinci denklemi sağlamakla ikinci denklemi sağlamak aynı şeydir.
:::

::: lean prop:bot-move-term
:::

Sözle ifade edersek: diğer tarafa geçen bir terim işaret değiştirir. $+T$ terimi $-T$ olur, $-T$ terimi de $+T$ olur. Önerme, “iki tarafa da aynısını yapın” kuralının tek satırda yazılmış biçimidir.

## Plan

Kısa yolla birinci dereceden bir denklem en fazla dört satırda çözülür.

::: algorithm alg:bot-solve (Birinci dereceden bir denklemi çözmek)
Birinci dereceden bir denklemi çözmek için:

1. $x$ içeren bütün terimleri bir tarafa taşıyın ve taşıdığınız her terimin işaretini değiştirin.
2. Bütün sayıları diğer tarafa taşıyın ve onların da işaretlerini değiştirin.
3. Her taraftaki [[like-terms|benzer terimler]]i birleştirin.
4. İki tarafı da $x$'in katsayısına bölün.
5. Cevabı ilk denklemde kontrol edin.
:::

$x$ için, katsayısının pozitif olacağı tarafı seçin. Böylece bir eksi işaretinden kurtulursunuz.

::: example ex:bot-short (Kısa yol)
$5x - 3 = 2x + 9$ denklemini çözün.

$$
\begin{aligned} 5x - 3 &= 2x + 9 && \text{ilk denklem} \\ 5x - 2x &= 9 + 3 && \text{taşıyın: } 2x \text{ sola, } -3 \text{ sağa; işaretleri değiştirin} \\ 3x &= 12 && \text{benzer terimleri birleştirin} \\ x &= 4 && \text{iki tarafı da 3'e bölün} \end{aligned}
$$

Kontrol: $5 \cdot 4 - 3 = 17$ ve $2 \cdot 4 + 9 = 17$.
:::

::: example ex:bot-right (Bilinmeyen sağa gider)
$4 - 3x = 2x - 11$ denklemini çözün.

Adım 1. $-3$ katsayısı $2$'den küçüktür. $-3x$'i sağa taşıyın; sağda $+3x$ olur: $4 = 2x + 3x - 11$.

Adım 2. $-11$'i sola taşıyın; solda $+11$ olur: $4 + 11 = 2x + 3x$.

Adım 3. Birleştirin: $15 = 5x$.

Adım 4. 5'e bölün: $x = 3$.

Adım 5. Kontrol: $4 - 3 \cdot 3 = -5$ ve $2 \cdot 3 - 11 = -5$.
:::

::: example ex:bot-fraction (Cevap bir kesir)
$6x + 5 = 2x + 7$ denklemini çözün.

Adım 1. $2x$'i sola taşıyın: $6x - 2x + 5 = 7$.

Adım 2. $5$'i sağa taşıyın: $6x - 2x = 7 - 5$.

Adım 3. Birleştirin: $4x = 2$.

Adım 4. 4'e bölün: $x = \frac{2}{4} = \frac{1}{2}$.

Adım 5. Kontrol: $6 \cdot \frac{1}{2} + 5 = 8$ ve $2 \cdot \frac{1}{2} + 7 = 8$.
:::

Kural, $+$ ya da $-$ ile bağlanan parçalar olan terimleri taşır. Bir çarpanı taşımaz. Bu karşı örnek farkı gösterir.

::: pitfall pit:bot-coefficient (Çarpan, terim gibi taşınmaz)
$3x = 12$ denkleminde 3, $3x$ teriminin bir çarpanıdır. Terim değildir. Bu yüzden $3x = 12$ denkleminden $x = 12 - 3$ elde edilmez. “3 ile çarpma” işlemini geri almak için [[inverse-operation|ters işlem]]i kullanın: iki tarafı da 3'e bölün. Böylece $x = 4$ elde edilir.
:::

Bu bölümde en sık yapılan hata, bir terimin taşınırken işaretinin aynı kalmasıdır.

::: pitfall pit:bot-sign (Taşınan terimin eski işaretini koruması)
Bir öğrenci $5x - 3 = 2x + 9$ denklemini $5x - 2x = 9 - 3$ olarak yazar. $2x$ işaret değiştirmiştir ama $-3$ değiştirmemiştir. Öğrenci $3x = 6$ ve $x = 2$ bulur. Kontrol edin: $5 \cdot 2 - 3 = 7$, ama $2 \cdot 2 + 9 = 13$. @fig:bot-sign-table içindeki tablo iki tarafı gösterir. $x = 2$ için farklı, $x = 4$ için aynıdır. “$=$” işaretinin diğer tarafına geçen her terimin işaretini değiştirin, başka hiçbir terimin işaretini değiştirmeyin. Emin değilseniz işlemi iki taraf için de yazın: “iki tarafa da 3 ekleyin”.
:::

::: figure fig:bot-sign-table {fig=s11-bot-sign-table width=0.6}
$5x - 3$ ve $2x + 9$ ifadelerinin değerleri. $x = 2$ için tarafların değerleri 7 ve 13'tür, yani 2 bir çözüm değildir. $x = 4$ için iki taraf da 17'dir.
:::

::: check chk:bot-moving
1. $4x - 7 = x$ denkleminde $-7$ terimini diğer tarafa taşıyın ve denklemi çözün.
2. $3x + 8 = 5x - 2$ denklemini çözün.
3. Eren, $2x + 5 = x - 1$ denklemini $2x - x = -1 + 5$ olarak yazıyor. Hatasını bulun ve doğru cevabı verin.
:::
