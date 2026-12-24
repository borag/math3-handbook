---
title: Mutlak değerle karşılaştırma
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/03-comparing-with-absolute-value.md
source_hash: "b45361c8"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Aynı teknenin altında iki dalgıç yüzüyor. @fig:opp-depths ile gösterildiği gibi Mai $-12$ m'de, Leo $-20$ m'de. Kim daha derinde? Leo yüzeyden 20 m, Mai ise 12 m uzakta, bu yüzden Leo daha derindedir. Yükseklik olarak bakıldığında $-20 < -12$ olur, yani Leo'nun yüksekliği daha küçük sayıdır. 0'dan daha büyük uzaklığa daha küçük sayı karşılık gelir. Bunu bütün sayılar için işe yarayan bir kurala nasıl dönüştürebiliriz?

::: figure fig:opp-depths {fig=s10-opp-depths width=0.6}
Bir teknenin altındaki iki dalgıç. Mai $-12$ m'de, Leo $-20$ m'de. Leo daha derindedir: yüksekliğinin [[absolute-value-as-distance|mutlak değer]]i daha büyüktür ve yüksekliği daha küçük sayıdır.
:::

## İki sayıyı karşılaştırma

Bölüm 1 şu kuralı verdi: iki [[negative-number|negatif sayı]]dan 0'a daha uzak olanı daha küçüktür. Mutlak değerlerle bu kuralı kısa bir biçimde yazabiliriz. @fig:opp-compare bunu $-8$ ve $-3$ için gösteriyor.

::: figure fig:opp-compare {fig=s10-opp-compare width=1}
$-8$ ve $-3$ sayıları. $-3$ ile 0 arasındaki ayracın uzunluğu $\lvert -3 \rvert = 3$, $-8$ ile 0 arasındaki ayracın uzunluğu $\lvert -8 \rvert = 8$'dir. Mutlak değeri büyük olan sayı daha soldaki noktaya karşılık gelir, bu yüzden $-8 < -3$.
:::

::: proposition prop:opp-compare (Mutlak değere göre karşılaştırma)
1. İki pozitif sayıdan mutlak değeri daha büyük olan daha büyüktür.
2. İki negatif sayıdan mutlak değeri daha büyük olan daha küçüktür.
:::

::: proof
1. Bir pozitif sayının mutlak değeri kendisidir. Bu yüzden pozitif sayılarda daha büyük mutlak değer, daha büyük sayı demektir.
2. İki negatif sayı da 0'ın solundadır. Her birinin mutlak değeri, 0'a uzaklığıdır. Mutlak değeri daha büyük olan, sol tarafta 0'dan daha uzaktadır, yani daha soldadır. Sayı doğrusunda daha solda olmak, daha küçük olmak demektir.
:::

İki sayının işaretleri farklıysa mutlak değerlere hiç gerek yoktur: negatif sayı daha küçüktür. Sayılardan biri 0 ise negatif sayı 0'dan küçük, pozitif sayı 0'dan büyüktür.

::: example ex:opp-compare (Mutlak değerlerle karşılaştırma)
$-4.7$ ve $-4.07$ sayılarını karşılaştırın.

Adım 1. İşaretlere bakın. İki sayı da negatiftir, bu yüzden 2. kuralı kullanın.

Adım 2. Mutlak değerleri bulun. $\lvert -4.7 \rvert = 4.7$ ve $\lvert -4.07 \rvert = 4.07$.

Adım 3. Mutlak değerleri karşılaştırın. $4.7 = 4.70$ ve $4.70 > 4.07$.

Adım 4. Negatif sayılar için sıralamayı tersine çevirin. Mutlak değeri daha büyük olan sayı daha küçüktür: $-4.7 < -4.07$.
:::

::: example ex:opp-compare-non (Örnek olmayan bir durum)
Leo şöyle diyor: “Daha büyük mutlak değer her zaman daha büyük sayıyı verir, bu yüzden $-9 > 2$.” 1. kural yalnızca pozitif sayılar içindir. Bir negatif sayı her zaman bir pozitif sayıdan küçüktür. Bu yüzden, $\lvert -9 \rvert = 9$ değeri $\lvert 2 \rvert = 2$ değerinden büyük olsa bile $-9 < 2$ olur.
:::

## İki cevap ya da cevap yok

Mutlak değeri 3 olan sayılar hangileridir? Bunlar 0'dan 3 birim uzaklıktaki sayılardır. @fig:opp-two-answers ile gösterildiği gibi, her iki tarafta birer tane olmak üzere iki tane vardır: $3$ ve $-3$.

::: figure fig:opp-two-answers {fig=s10-opp-two-answers width=1}
Mutlak değeri 3 olan sayılar: her biri 0'dan 3 birim uzaklıkta olan $3$ ve $-3$ noktaları.
:::

Buna göre “$\lvert x \rvert = 3$, $x$ nedir?” gibi bir sorunun iki cevabı vardır: $x = 3$ ve $x = -3$. $\lvert x \rvert = 0$ sorusunun tek cevabı vardır: $x = 0$. $\lvert x \rvert = -2$ sorusunun ise cevabı yoktur, çünkü hiçbir uzaklık negatif değildir.

## 0'dan belirli bir uzaklık içinde

Çoğu zaman yalnızca tam olarak belirli bir uzaklıktaki sayıları değil, 0'a yakın olan bütün sayıları isteriz. @fig:opp-within, mutlak değeri 3 ya da daha küçük olan sayıları gösteriyor. Bunlar, iki uç da dâhil olmak üzere, $-3$ ile $3$ arasındaki doğru parçasını doldurur. Bu koşulu $\lvert x \rvert \le 3$ diye yazarız.

::: figure fig:opp-within {fig=s10-opp-within width=1}
$\lvert x \rvert \le 3$ koşulunu sağlayan $x$ sayıları: iki uç da dâhil olmak üzere $-3$ ile $3$ arasındaki bütün noktalar. Bunlar 0'dan en fazla 3 birim uzaklıktaki sayılardır.
:::

Mutlak değerler hataları iyi anlatır. Bir oyunda bir kavanozda 50 fasulye var ve dört arkadaş kaç fasulye olduğunu tahmin ediyor. Mai 46, Leo 53, Kim 49 ve Eren 52 diyor. Bir tahminin hatası, tahminden 50 çıkarılarak bulunur: Mai $-4$, Leo $+3$, Kim $-1$ ve Eren $+2$. @fig:opp-guesses hataları bir doğru üzerinde gösteriyor. İşaret, tahminin az mı fazla mı olduğunu söyler. Mutlak değer, tahminin ne kadar uzak kaldığını söyler. En iyi tahmin, hatasının mutlak değeri en küçük olan tahmindir. Bu, hatası $\lvert -1 \rvert = 1$ olan Kim'in tahminidir.

::: figure fig:opp-guesses {fig=s10-opp-guesses width=1}
Bir kavanozdaki 50 fasulye için yapılan dört tahminin hataları: Mai $-4$, Kim $-1$, Eren $2$ ve Leo $3$. Kim'in hatası 0'a en yakın olanıdır, bu yüzden onun tahmini en iyisidir.
:::

::: pitfall pit:opp-one-answer (İki tarafa da bakın)
Mutlak değeri verilen sayıları ararken yalnızca pozitif olanı bulmak kolaydır. “Hangi sayılar 0'dan 3 birim uzaklıktadır?” sorusunun 0'ın her iki tarafında da bir cevabı vardır. Sayı doğrusunu çizin, sola ve sağa bakın.
:::

::: check chk:opp-comparing-with-absolute-value
1. $<$ ya da $>$ yazın: $-15$ ve $-51$; $-0.6$ ve $-0.06$; $-\tfrac{2}{3}$ ve $-\tfrac{3}{4}$.
2. $\lvert x \rvert = 8$ olan bütün $x$ sayılarını bulun. $\lvert x \rvert = -8$ olan bütün $x$ sayılarını bulun.
3. $\lvert x \rvert \le 2$ olan $x$ tam sayıları hangileridir?
4. Bir un torbasında 1000 g un olmalıdır. Hatası 15 g'dan fazla olan torbalar reddedilir. Bir torbada 982 g un var. Bu torba reddedilir mi?
:::
