---
title: Noktanın üzerinden elde aktarmak
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/03-dadd-carrying.md
source_hash: "419c4a3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2'de bir sütunun toplamı 10 ya da daha fazla olduğunda 1'i elde olarak aktarmıştınız: 10 birlik 1 onluk eder. Ondalık gösterimlerde de durum aynıdır. 10 tane yüzde bir 1 tane onda bir eder, 10 tane onda bir de 1 birlik eder. Elde, yüzde birlerden onda birlere, onda birlerden de noktanın üzerinden birlere geçebilir.

## On yüzde bir, bir onda bir eder

$0.47 + 0.35$ işlemini bir yüzlük karede bulun. @fig:dadd-carry-square içinde ilk 47 hücre boyalıdır: 4 tam sütun ve 7 hücre. Sonra 35 hücre taranmıştır. Tarama, boyalı hücrelerden sonra sütunlarda aşağı doğru sürer.

::: figure fig:dadd-carry-square {fig=s6-dadd-carry-square width=0.4}
Bir yüzlük kare. İlk 47 hücre boyalıdır. Sonraki 35 hücre taralıdır. Birlikte 8 sütunu ve 2 hücreyi doldururlar.
:::

Tam sütunları ve tek hücreleri sayın. Boyalı 4 sütun ile taralı 3 sütun 7 sütun eder. Boyalı 7 tek hücre ile taralı 5 tek hücre 12 hücre eder. Bunların 10 tanesi bir sütun daha doldurur ve 2 hücre artar. Demek ki 8 tam sütun ve 2 hücre vardır: $0.47 + 0.35 = 0.82$.

12 hücrenin oluşturduğu tam sütun eldedir. Alt alta toplamada yüzde birler basamağına 2 yazarız ve 1'i elde olarak onda birler basamağına aktarırız.

## On onda bir, bir birlik eder

$3.67 + 2.85$ işlemini yapın. @fig:dadd-carry-steps işlemi sağdan başlayarak her seferinde bir basamak olarak gösterir.

::: figure fig:dadd-carry-steps {fig=s6-dadd-carry-steps width=0.95}
3.67 + 2.85 alt alta, üç adımda. Üzerinde çalışılan basamak renklidir. (a) Yüzde birler: $7 + 5 = 12$. 2 yazın, 1 tane onda bir elde var. (b) Onda birler: $1 + 6 + 8 = 15$. 5 yazın, 1 birlik elde var. (c) Birler: $1 + 3 + 2 = 6$.
:::

- *Yüzde birler.* $7 + 5 = 12$ tane yüzde bir. Bu 1 tane onda bir ve 2 tane yüzde bir eder. 2 yazın ve 1'i elde olarak onda birler sütununa aktarın.
- *Onda birler.* $1 + 6 + 8 = 15$ tane onda bir. Bu 1 birlik ve 5 tane onda bir eder. 5 yazın ve 1'i elde olarak noktanın üzerinden birler sütununa aktarın.
- *Birler.* $1 + 3 + 2 = 6$ birlik. 6 yazın.

Sonucun noktasını öbür noktaların altına koyun. Demek ki $3.67 + 2.85 = 6.52$.

Nokta, birler ile onda birler basamakları arasında bir işarettir. Kendi başına bir sütun değildir ve elde, sanki orada yokmuş gibi onun üzerinden geçer. Bunun nedeni, 10 birliğin 1 onluk etmesi gibi 10 tane onda birin 1 birlik etmesidir.

::: proposition prop:dadd-whole-numbers (Ondalık gösterimlerin toplamı, doğal sayıların toplamıdır)
Noktadan sonra aynı sayıda rakamı olan iki ondalık gösterimin toplamının rakamları, noktalar atılınca elde edilen iki doğal sayının toplamının rakamlarıyla aynıdır. Toplamda noktadan sonra yine aynı sayıda rakam bulunur.
:::

::: proof (Neden işe yarar)
Noktadan sonra iki rakamı olan iki sayı alın, örneğin 3.67 ve 2.85. Yüzde birlerle yazınca bunlar $\frac{367}{100}$ ve $\frac{285}{100}$ olur. @prop:dadd-same-place gereği toplam $\frac{367 + 285}{100} = \frac{652}{100}$ olur ve bu 6.52'dir. Alt alta toplama, 367 ile 285'i aynı eldelerle doğal sayı olarak toplar. Noktadan sonra bir ya da üç rakamı olan sayılar da onda birler ya da binde birlerle aynı biçimde çalışır.
:::

Demek ki eldeler için yeni bir kurala gerek yoktur. Boş basamakları sıfırlarla doldurun ki iki sayının da noktadan sonra aynı sayıda rakamı olsun. Sonra doğal sayılarda olduğu gibi toplayın ve noktayı yerine koyun.

::: example ex:dadd-race (İki koşu)
Eren pistin çevresini 58.75 saniyede koşuyor. Sonra ikinci kez koşuyor ve bu koşu 61.4 saniye sürüyor. Toplam ne kadar süre koşar? $58.75 + 61.40$ yazın. Yüzde birler: $5 + 0 = 5$. Onda birler: $7 + 4 = 11$. 1 yazın, 1 elde var. Birler: $1 + 8 + 1 = 10$. 0 yazın, 1 elde var. Onlar: $1 + 5 + 6 = 12$. 12 yazın. Demek ki Eren toplam 120.15 saniye koşar.
:::

::: pitfall pit:dadd-carry-lost (Noktanın üzerinden geçen eldeyi unutmak kolaydır)
Bazı öğrenciler $3.67 + 2.85 = 5.52$ yazar. Yüzde birlerden onda birlere eldeyi aktarırlar ama nokta yolda olduğu için onda birlerden birlere geçen eldeyi unuturlar. Bir tahmin hatayı gösterir. 3.67, 4'e yakındır ve 2.85, 3'e yakındır, bu yüzden toplam 7'ye yakın olmalıdır. 5.52 toplamı çok küçüktür.
:::

::: check chk:dadd-carrying
1. $0.58 + 0.34$ işlemini yapın. Bir yüzlük kare çizin.
2. $4.76 + 3.48$ işlemini alt alta yapın. Eldeleri gösterin.
3. $9.9 + 0.1$ ve $0.99 + 0.01$ işlemlerini yapın.
:::
