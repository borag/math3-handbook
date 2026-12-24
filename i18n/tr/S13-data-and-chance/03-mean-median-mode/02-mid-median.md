---
title: Ortanca
source: content/S13-data-and-chance/03-mean-median-mode/02-mid-median.md
source_hash: "757a4f7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin yedi arkadaşı ona dün gece kaç dakika kitap okuduklarını söylüyor: 12, 15, 9, 20, 14, 11 ve 18. Mai “olağan bir süre” için tek bir sayı istiyor. Süreleri en kısadan en uzuna doğru sıralıyor: 9, 11, 12, 14, 15, 18, 20. Ortadaki süre 14 dakikadır. Üç arkadaş daha az okumuş, üç arkadaş daha çok okumuş.

## Ortadaki değer

::: definition def:mid-median (Ortanca) {lean="none: the school name for the middle value of data in order, with the mean of the two middle values for an even number of values"}
Nicel verinin $n$ değerini en küçükten en büyüğe doğru sıralayın. $n$ tek ise **ortanca**, ortadaki değerdir, yani $\dfrac{n + 1}{2}$ numaralı sıradaki değerdir. $n$ çift ise ortanca, $\dfrac{n}{2}$ ve $\dfrac{n}{2} + 1$ numaralı sıralardaki ortadaki iki değerin aritmetik ortalamasıdır.
:::

@fig:mid-median iki durumu da gösteriyor. 7 değer varken ortadaki sıra $\dfrac{7 + 1}{2} = 4$'tür ve ortanca 14'tür. Sekizinci bir arkadaş 25 dakika okuyunca ortadaki iki sıra 4 ve 5 olur ve ortanca $(14 + 15) \div 2 = 14.5$ olur.

::: figure fig:mid-median {fig=s13-mid-median width=0.95}
Sıralı verinin ortancası. (a) 7 değer varken ortanca dördüncü değerdir, yani 14. (b) 8 değer varken ortanca dördüncü ve beşinci değerlerin aritmetik ortalamasıdır: 14.5.
:::

Ortanca, veriyi aynı büyüklükte iki yarıya ayırır. Bu, onun başlıca özelliğidir.

::: proposition prop:mid-half (Ortanca veriyi ikiye böler)
Veri değerlerinin en çok yarısı ortancadan küçüktür ve veri değerlerinin en çok yarısı ortancadan büyüktür.
:::

::: proof
$n$ değeri sıralayın: $x_1 \leq x_2 \leq \cdots \leq x_n$. Ortanca $m$ olsun.

$n$ tek ise $m$, $p = \dfrac{n + 1}{2}$ olmak üzere $x_p$'dir. $m$'den küçük bir değer $p$ numaralı sıradan önce gelir, bu yüzden bunlardan en çok $p - 1 = \dfrac{n - 1}{2}$ tane vardır. Bu sayı $n$'nin yarısından azdır. Aynı biçimde $m$'den büyük bir değer $p$ numaralı sıradan sonra gelir ve bunlardan en çok $\dfrac{n - 1}{2}$ tane vardır.

$n$ çift ise $p = \dfrac{n}{2}$ olsun. O zaman $m$, $x_p$ ile $x_{p+1}$'in aritmetik ortalamasıdır, bu yüzden $x_p \leq m \leq x_{p+1}$ olur. $m$'den küçük bir değer $x_{p+1}$'den de küçüktür, bu yüzden $p + 1$ numaralı sıradan önce gelir. Böyle değerlerden en çok $p = \dfrac{n}{2}$ tane vardır. Aynı biçimde $m$'den büyük bir değer $p$ numaralı sıradan sonra gelir ve bunlardan en çok $\dfrac{n}{2}$ tane vardır.
:::

Demek ki ortanca saymak anlamında bir “orta”dır: solunda ve sağında aynı sayıda ya da yaklaşık aynı sayıda değer bulunur. Aritmetik ortalama ise S8'deki gibi denge anlamında bir “orta”dır.

## Sıklık tablosundan ortanca

Bir sıklık tablosunda değerler zaten sıralıdır. Satırları değil, sıraları sayarız.

::: example ex:mid-goals-median (Gol sayısının ortancası)
@fig:mid-table içindeki gol sayılarının ortancasını bulun.

Adım 1. $n = 20$ maç var, bu çift bir sayıdır. Ortadaki iki sıra 10 ve 11'dir.

Adım 2. Tabloyu aşağı doğru sayın. 0 değeri 1. ile 3. sıraları doldurur. 1 değeri 4. ile 9. sıraları doldurur. 2 değeri 10. ile 14. sıraları doldurur.

Adım 3. 10. ve 11. sıraların ikisinde de 2 vardır, bu yüzden ortanca $(2 + 2) \div 2 = 2$ gol olur.
:::

::: example ex:mid-not-median (Örnek olmayan bir durum: yazıldığı hâliyle listenin ortası)
Mai'nin arkadaşları sürelerini 12, 15, 9, 20, 14, 11, 18 sırasıyla söyledi. Bu listenin ortası dördüncü sayıdır, yani 20. Ama 20 en uzun süredir, ortadaki bir süre değildir. Ortanca, sıralanmış verinin ortasıdır. Sıralamadan bulunan “orta”, hangi arkadaşın önce konuştuğuna bağlıdır.
:::

::: pitfall pit:mid-median-rows (Tablonun orta satırı)
Eren, gol tablosunun ortancasını orta satırı, yani 2 gollük satırı alarak buluyor. Burada şanslı. Satırları 0: 10 maç, 1: 2 maç ve 2: 1 maç olan bir tabloda orta satır 1'dir. Ama ortanca 0'dır, çünkü 13 değerin 10'u 0'dır. Satırları değil, değerlerin sıralarını sayın.
:::

::: check chk:mid-median
1. 8, 3, 6, 10, 4 verisinin ortancasını bulun.
2. 8, 3, 6, 10, 4, 7 verisinin ortancasını bulun.
3. Ayakkabı numaralarının sıklık tablosu şöyle: 36: 2 öğrenci, 37: 5, 38: 6, 39: 4, 40: 1. Ortancayı bulun.
4. Doğal sayıların ortancası doğal sayı olmayan bir sayı olabilir mi? Bir örnek verin.
:::
