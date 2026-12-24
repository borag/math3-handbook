---
title: İşlem önceliği
source: content/S4-big-numbers/07-which-comes-first/03-ord-rules.md
source_hash: "dbe3cc93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık iki kural biliyorsunuz: önce parantez gelir, çarpma ve bölme de toplamadan ve çıkarmadan önce gelir. Bir soru kaldı. Aynı türden iki işaret olduğunda ne yaparsınız?

## Üç adım

İşte anlaşmanın tamamı. Buna **işlem önceliği** diyoruz.

1. Önce parantezin içindeki kısmı hesaplayın.
2. Sonra soldan sağa doğru çarpın ve bölün.
3. Sonra soldan sağa doğru toplayın ve çıkarın.

@fig:s4-ord-levels işlem önceliğini üç basamaklı bir merdiven olarak gösteriyor. En üst basamaktan başlayın. Bir basamakta yapılacak işlem kalmayınca bir alt basamağa inin. Alttaki iki basamaktaki oklar “soldan sağa” anlamına gelir.

::: figure fig:s4-ord-levels {fig=s4-ord-levels width=0.8}
Bir merdiven olarak işlem önceliği. Birinci basamak parantezdir. İkinci basamak çarpma ve bölmedir. Üçüncü basamak toplama ve çıkarmadır. İkinci ve üçüncü basamakta soldan sağa doğru hesaplayın.
:::

Çarpma ve bölme aynı basamaktadır, bu yüzden ikisinden hiçbiri önce gelmez. Onları okuduğunuz sırayla, soldan sağa yapın. Toplama ve çıkarmada da aynısını yapın.

## Çıkarın, sonra yine çıkarın

Eren'in 20 kartı var. Canan'a 5 kart, sonra Kim'e 3 kart veriyor. Şimdi kaç kartı var? İfade $20 - 5 - 3$ olur. Soldan sağa doğru hesaplayın:
$$20 - 5 - 3 = 15 - 3 = 12.$$
Eren'in 12 kartı var. @fig:s4-ord-hops içindeki resme bakın. Eren 20'den 5 geri gidiyor ve 15'e varıyor. Sonra 3 geri gidiyor ve 12'ye varıyor.

::: figure fig:s4-ord-hops {fig=s4-ord-hops width=0.85}
20'den geriye iki sıçrama: 5'lik bir sıçramayla 15'e, sonra 3'lük bir sıçramayla 12'ye. 20'den geriye 8'lik tek bir uzun sıçrama da 12'ye varır.
:::

@fig:s4-ord-hops içindeki uzun sıçrama bir şey daha gösteriyor. Eren toplam $5 + 3 = 8$ kart veriyor ve $20 - 8$ de 12 eder. Bu her zaman böyledir.

::: proposition prop:ord-take-two (İki sayıyı çıkarmak)
Bir sayıyı çıkarıp sonra bir başkasını çıkarmak, ikisinin toplamını çıkarmakla aynıdır:
$$a - b - c = a - (b + c).$$
Örneğin $20 - 5 - 3 = 20 - (5 + 3) = 12$.
:::

::: proof (Neden işe yarar)
@fig:s4-ord-hops içindeki sayı doğrusuna bakın. $b$ çıkarmak, $b$ kadar geriye sıçramaktır. Sonra $c$ çıkarmak, vardığınız yerden $c$ kadar geriye sıçramaktır. İki sıçrama birlikte toplam $b + c$ kadar geriye gider. $a$'dan $b + c$ kadar geriye tek bir sıçrama da aynı yolu gider ve aynı sayıya varır.
:::

::: pitfall pit:ord-add-first (Önce toplamayın)
Canan $20 - 5 - 3$ işlemini şöyle yapıyor: “$5 - 3 = 2$ ve $20 - 2 = 18$.” Ama onun adımları $20 - (5 - 3)$ ifadesini bulur. Bu başka bir ifadedir. Eren önce 5 kart, sonra 3 kart daha veriyor. 5 kart verip 3 kart geri almıyor. @prop:ord-take-two ile değer $20 - (5 + 3) = 12$ olur. Aynı şekilde $20 - 5 + 3 = 15 + 3 = 18$ olur, $20 - 8 = 12$ olmaz.
:::

## Bölün, sonra çarpın

Aynı kural $\times$ ve $\div$ için de geçerlidir. Eren'in 4 eşit kutuda 24 yumurtası var. 2 kutu alıyor. Kaç yumurta alıyor? İfade $24 \div 4 \times 2$ olur. Soldan sağa doğru hesaplayın:
$$24 \div 4 \times 2 = 6 \times 2 = 12.$$
Her kutuda $24 \div 4 = 6$ yumurta var ve 2 kutuda 12 yumurta var.

Önce çarparsanız $4 \times 2 = 8$ ve $24 \div 8 = 3$ bulursunuz. Bu, başka bir ifade olan $24 \div (4 \times 2)$ ifadesinin değeridir. Bu, hikâyeye uymaz: Eren 3'ten fazla yumurta alıyor.

::: example ex:ord-same-step (Aynı basamaktaki işaretler)
Her ifadenin değerini bulun.

1. $30 - 10 + 5$
2. $36 \div 6 \times 3$
3. $8 \times 5 \div 4$

*Cevap.* Her birinde soldan sağa doğru hesaplayın.

1. $30 - 10 + 5 = 20 + 5 = 25$.
2. $36 \div 6 \times 3 = 6 \times 3 = 18$.
3. $8 \times 5 \div 4 = 40 \div 4 = 10$.
:::

::: example ex:ord-all-steps (Üç basamağın hepsi)
$40 - 12 \div (5 - 2) \times 3$ ifadesinin değerini bulun.

*Cevap.* Birinci basamak parantezdir. İkinci basamak soldan sağa önce bölme, sonra çarpmadır. Üçüncü basamak çıkarmadır.
$$40 - 12 \div (5 - 2) \times 3 = 40 - 12 \div 3 \times 3 = 40 - 4 \times 3 = 40 - 12 = 28.$$
:::

::: check chk:ord-rules
1. $50 - 20 - 10$ ve $50 - 20 + 10$ ifadelerinin değerini bulun.
2. $18 \div 3 \times 2$ ifadesinin değerini bulun.
3. $5 \times (8 - 2) \div 3$ ifadesinin değerini bulun.
:::
