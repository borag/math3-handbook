---
title: Bölme, çarpmanın ters işlemidir
source: content/S10-integers-and-rational-numbers/06-dividing-integers/01-division-undoes-multiplication.md
source_hash: "fc4ac31d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Ayşe'nin 12 negatif pulu var. Bunları 3 eşit gruba ayırıyor. Her gruba 4 negatif pul düşüyor, böylece @fig:idv-share içindeki gibi her grubun değeri $-4$ olur. $-4$ değerindeki üç grup $-12$ eder. Demek ki $-12$'yi 3 eşit parçaya paylaştırmak $-4$ verir.

::: figure fig:idv-share {fig=s10-idv-share width=0.7}
On iki negatif pulun 3 eşit gruba paylaştırılması. Her grubun değeri $-4$ olduğu için $(-12) \div 3 = -4$ olur.
:::

Paylaştırma, bir doğal sayıya bölerken işe yarar. Ama $-3$ gruba nasıl paylaştırabiliriz? Burada paylaştırmanın bir anlamı yoktur. Bütün sayılar için işe yarayan daha iyi bir fikir var: bölme, çarpmanın ters işlemidir. Önceki kitaplarda $12 \div 3 = 4$ olmasının nedeni $4 \times 3 = 12$ olmasıydı. Bu anlamı bütün sayılar için koruyoruz.

::: definition def:idv-quotient (Bölüm) {lean="none: the school meaning of a / b as the missing factor; Mathlib defines division on Rat as multiplication by the inverse"}
$a$ ve $b$ iki sayı ve $b$ sıfırdan farklı olmak üzere, $a \div b$ bölümü $c \times b = a$ eşitliğini sağlayan $c$ sayısıdır.
:::

Buna göre $a \div b$ bölümünü bulmak için “$b$ ile hangi sayının çarpımı $a$ eder?” sorusunu sorun. $(-12) \div 3$ bölümünü bulmak için “3 ile hangi sayının çarpımı $-12$ eder?” diye sorun. Bölüm 5'e göre $(-4) \times 3 = -12$ olduğundan $(-12) \div 3 = -4$ olur.

Tanımda “$c$ sayısı” deniyor. İki farklı sayı da bu koşulu sağlayabilir mi? Sonraki önerme, $b$ sıfırdan farklı olduğunda bunun olamayacağını gösterir.

::: proposition prop:idv-one-quotient (Tek bir bölüm)
$b$ sıfırdan farklı bir sayı olsun. $c \times b = a$ ve $d \times b = a$ ise $c = d$ olur.
:::

::: proof
$c$ ve $d$ sayılarının farklı olduğunu varsayalım. O zaman $c - d$ sıfırdan farklıdır. Dağılma özelliğine göre $(c - d) \times b = c \times b - d \times b = a - a = 0$ olur. Ama $c - d$ ve $b$ sayılarının ikisi de sıfırdan farklıdır. Bölüm 5'e göre bunların çarpımının büyüklüğü, iki pozitif sayının çarpımı olan $\lvert c - d \rvert \times \lvert b \rvert$ ifadesine eşittir ve bu çarpım sıfırdan farklıdır. Bu bir çelişkidir. Demek ki $c = d$ olur.
:::

Bir çarpma eşitliği iki bölme eşitliği verir. $(-4) \times 3 = -12$ eşitliğinden $(-12) \div 3 = -4$ sonucunu elde ederiz. Değişme özelliğine göre $3 \times (-4) = -12$ eşitliği de doğrudur, dolayısıyla $(-12) \div (-4) = 3$ olur. @fig:idv-family bu üç eşitlikten oluşan aileyi gösterir.

::: figure fig:idv-family {fig=s10-idv-family width=0.65}
Bir eşitlik ailesi. Üstteki $-12$ çarpımı, alttaki sayılardan birine bölündüğünde alttaki öbür sayıyı verir.
:::

::: example ex:idv-quotient (Çarpımlardan bölümler)
1. $(-15) \div 5 = -3$, çünkü $(-3) \times 5 = -15$.
2. $15 \div (-5) = -3$, çünkü $(-3) \times (-5) = 15$.
3. $(-15) \div (-5) = 3$, çünkü $3 \times (-5) = -15$.
4. $0 \div (-5) = 0$, çünkü $0 \times (-5) = 0$.
5. $(-7) \div 2 = -3.5$, çünkü $(-3.5) \times 2 = -7$. İki tam sayının bölümü her zaman bir tam sayı değildir.
:::

::: example ex:idv-quotient-non (Örnek olmayan bir durum)
Eren, $12 \div 3 = 4$ olduğu için $(-12) \div 3 = 4$ yazıyor. Çarpma yaparak kontrol ediyor: $4 \times 3 = 12$. Ama onun $-12$'yi bulması gerekir, 12'yi değil. Demek ki 4 bölüm değildir. Doğru bölüm $-4$'tür ve $(-4) \times 3 = -12$ olur.
:::

## Bir yöntem: çarpma sorusunu sorun

::: example ex:idv-method-check (Bölümü çarpmayla kontrol etme)
$(-35) \div 7$ bölümünü bulun.

Adım 1. Çarpma sorusunu yazın: “7 ile hangi sayının çarpımı $-35$ eder?”.

Adım 2. Büyüklüğü bulun. İşaretler olmadan $5 \times 7 = 35$ olur. Demek ki cevap 5 ya da $-5$'tir.

Adım 3. İşareti bulun. $5 \times 7 = 35$, ama $(-5) \times 7 = -35$. Demek ki cevap $-5$'tir.

Adım 4. Bölümü yazın ve kontrol edin: $(-35) \div 7 = -5$ ve $(-5) \times 7 = -35$.
:::

::: pitfall pit:idv-order (Sayıların sırası önemlidir)
Çarpmada sayıların sırası çarpımı değiştirmez. Bölmede ise sıra önemlidir. $(-12) \div 3 = -4$, ama $3 \div (-12) = -0.25$, çünkü $(-0.25) \times (-12) = 3$. Her zaman “ikinci sayı ile hangi sayının çarpımı birinci sayıyı verir?” diye sorun.
:::

::: check chk:idv-division-undoes-multiplication
1. $(-24) \div 6$ bölümünü bulun ve çarpma yaparak kontrol edin.
2. $(-9) \times 5 = -45$ eşitliğinden iki bölme eşitliği yazın.
3. Mia, $(-20) \div 4 = 5$ olduğunu söylüyor. Yanıldığını göstermek için çarpmayı kullanın.
4. $(-9) \div 2$ ve $2 \div (-8)$ bölümlerini bulun.
:::
