---
title: Önce parantez gelir
source: content/S4-big-numbers/07-which-comes-first/02-ord-brackets.md
source_hash: "c6718180"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen önce toplamak isteriz. O zaman bunu söylemenin bir yolu gerekir. Bu yol parantezdir.

## İpe dizilen boncuklar

Kim 4 bileklik yapıyor. Her bileklikte 5 kırmızı ve 3 beyaz boncuk var. Kim kaç boncuk kullanır?

Her bileklikte $5 + 3 = 8$ boncuk var ve 4 bileklik var. Yani Kim $8 \times 4 = 32$ boncuk kullanır. Burada önce $5 + 3$ toplamı yapılmalıdır. $5 + 3 \times 4$ yazarsak @prop:ord-times-first kuralına göre önce çarparız ve 17 buluruz. Bu yanlış bir sayıdır.

Bu yüzden toplamı parantez içine alırız: $(5 + 3) \times 4$. ( ve ) biçimindeki iki eğri işarete **parantez** denir. Parantez bir ifadenin bir parçasını bir arada tutar ve o parça önce yapılır:
$$(5 + 3) \times 4 = 8 \times 4 = 32.$$

@fig:s4-ord-bracket-arrays (a) Kim'in boncuklarını gösteriyor. Her satır bir bilekliktir, her satırda 5 dolu sayma pulu ve 3 halka var. Resimde 8'li 4 satır var.

::: figure fig:s4-ord-bracket-arrays {fig=s4-ord-bracket-arrays width=1}
Resimlerde parantez. (a) Her birinde 5 sayma pulu ve 3 halka olan 4 satır: $(5 + 3) \times 4 = 32$. (b) Her birinde 4 sayma pulu ve 5 halka olan 3 satır: $3 \times (4 + 5) = 27$.
:::

Parantez ifadenin başında da sonunda da olabilir. @fig:s4-ord-bracket-arrays (b) içinde 3 satır var, her satırda 4 sayma pulu ve 5 halka var. Her satırda $4 + 5 = 9$ tane var, yani resimdekilerin sayısı şudur:
$$3 \times (4 + 5) = 3 \times 9 = 27.$$
Parantez olmadan $3 \times 4 + 5 = 12 + 5 = 17$ olur. Bu başka bir sayıdır ve başka bir hikâye anlatır: 4'lü 3 satır ve 5 tane daha.

::: example ex:ord-with-without (Parantezli ve parantezsiz)
Her çiftin değerini bulun. İki değeri karşılaştırın.

1. $2 \times 6 + 4$ ve $2 \times (6 + 4)$
2. $20 - 8 + 2$ ve $20 - (8 + 2)$
3. $24 \div 6 - 2$ ve $24 \div (6 - 2)$

*Cevap.*

1. $2 \times 6 + 4 = 12 + 4 = 16$. Parantezle $2 \times (6 + 4) = 2 \times 10 = 20$.
2. $20 - 8 + 2 = 12 + 2 = 14$. Parantezle $20 - (8 + 2) = 20 - 10 = 10$.
3. $24 \div 6 - 2 = 4 - 2 = 2$. Parantezle $24 \div (6 - 2) = 24 \div 4 = 6$.

Her çiftte parantez değeri değiştirir.
:::

## Adım adım

Uzun bir ifadede hem parantez hem çarpım olabilir. Önce parantezlerin içini hesaplayın. Sonra çarpımları ve bölümleri yapın. Sonra toplayın ve çıkarın. @fig:s4-ord-steps, $30 - (2 + 4) \times 3$ ifadesinin adımlarını gösteriyor. Her satırdaki kutu, sıradaki adımda hesaplayacağınız parçayı gösterir.

::: figure fig:s4-ord-steps {fig=s4-ord-steps width=0.65}
$30 - (2 + 4) \times 3$ ifadesinin adımları. Her satırdaki kutu, sıradaki adımda hesaplayacağınız parçayı gösterir: önce parantez, sonra çarpım, sonra çıkarma. Değer 12'dir.
:::

::: example ex:ord-long (Parantez ve çarpım)
$(7 - 2) \times 4 + 6$ ve $50 - 3 \times (9 + 1)$ ifadelerinin değerini bulun.

*Cevap.* Önce parantez, sonra çarpma, sonra toplama:
$$(7 - 2) \times 4 + 6 = 5 \times 4 + 6 = 20 + 6 = 26.$$
İkincisinde önce parantez, sonra çarpma gelir:
$$50 - 3 \times (9 + 1) = 50 - 3 \times 10 = 50 - 30 = 20.$$
:::

İşlem sırasını değiştirmeyen parantezler yanlış değildir. $5 + (3 \times 4)$ ifadesinin değeri 17'dir, $5 + 3 \times 4$ ile aynı. Böyle parantezler okuyana yardımcı olabilir.

::: pitfall pit:ord-lost-brackets (Parantezi, içini hesaplayana kadar silmeyin)
Canan $2 \times (6 + 4)$ ifadesini şöyle hesaplıyor: $2 \times 6 + 4 = 12 + 4 = 16$. İçerideki toplamı hesaplamadan önce parantezi sildi. Parantez olmadan ifadenin anlamı değişir. Önce içini hesaplayın: $6 + 4 = 10$. Parantez ancak bundan sonra kalkar: $2 \times 10 = 20$.
:::

::: check chk:ord-brackets
1. $(6 + 4) \times 5$ ve $6 + 4 \times 5$ ifadelerinin değerini bulun.
2. $3 \times (4 + 5)$ ifadesinin değerini bulun.
3. $2 + 3 \times 4$ ifadesine parantez koyarak değeri 20 yapın.
:::
