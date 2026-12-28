---
title: İki karenin toplamı olan tüm sayılar
source: content/T1-elementary-number-theory/06-sums-of-squares/03-sqs-two-all.md
source_hash: "e4301cc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Asallardan tüm $n$ sayılarına geçiyoruz. İlk araç, iki karenin toplamlarını çarpan bir özdeşliktir.

::: proposition prop:sqs-brahmagupta (İki kare toplamlarının çarpımı)
Tüm $a, b, c, d$ sayıları için şu eşitlik geçerlidir:
$$
(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 .
$$
Yani iki kare toplamı olan iki sayının çarpımı da iki kare toplamıdır.
:::

::: proof
Her iki taraf da $a^2 c^2 + a^2 d^2 + b^2 c^2 + b^2 d^2$ değerine eşittir, çünkü sağ tarafta $-2abcd$ ve $+2abcd$ çapraz terimleri birbirini götürür.
:::

::: lean prop:sqs-brahmagupta
:::

Bu eşitliğe **Brahmagupta-Fibonacci özdeşliği** (Brahmagupta-Fibonacci identity) denir. Diophantos bunu Arithmetica adlı eserinde kullandı. Brahmagupta ise 628'de $x^2 - N y^2$ için genel bir biçim verdi [@weil1984]. $c$ ile $d$ yer değiştirince ikinci bir yol çıkar: $(ac + bd)^2 + (ad - bc)^2$. Örneğin $5 \cdot 13 = (2^2 + 1^2)(3^2 + 2^2)$ için $65 = 4^2 + 7^2 = 8^2 + 1^2$ bulunur.

## Ölçüt

$q \equiv 3 \pmod 4$ olan bir asal, iki karenin toplamını ancak özel bir biçimde bölebilir.

::: lemma lem:sqs-divides-both (4 modülünde 3'e denk asallar iki terimi de böler)
$q \equiv 3 \pmod 4$ bir asal olsun. $q \mid x^2 + y^2$ ise $q \mid x$ ve $q \mid y$ olur.
:::

::: proof
$q \nmid y$ olduğunu varsayalım ve $y'$, $y$'nin $q$ modülünde bir tersi olsun. O zaman $(x y')^2 \equiv -1 \pmod q$ olur, yani $-1$, $q$ modülünde bir karedir. Bu, $q \equiv 3 \pmod 4$ için yanlıştır (@sec:qres-minus-one-two). Demek ki $q \mid y$ olur, sonra $q \mid x^2$ ve dolayısıyla $q \mid x$ bulunur.
:::

::: lean lem:sqs-divides-both
:::

::: theorem thm:sqs-two-squares (İki kare toplamları)
Bir $n$ pozitif tam sayısı, ancak ve ancak $q \equiv 3 \pmod 4$ olan her $q$ asalı $n$'nin asal çarpanlara ayrılışında çift üsle yer alıyorsa iki karenin toplamıdır.
:::

::: proof
Koşulun sağlandığını varsayalım. O zaman $n = m^2 k$ yazılır. Burada $k$, 2 asalının ve $p \equiv 1 \pmod 4$ olan asalların çarpımıdır ve $k = 1$ olabilir. Bu asalların her biri iki karenin toplamıdır (@thm:sqs-two-squares-prime). Bu yüzden @prop:sqs-brahmagupta gereğince $k$ da öyledir; $k = x^2 + y^2$ olsun. O zaman $n = (mx)^2 + (my)^2$ olur.

Tersi için $n$ üzerinde güçlü tümevarım kullanırız. $n = x^2 + y^2$ olsun. $n$'yi $q \equiv 3 \pmod 4$ olan hiçbir asal bölmüyorsa ispatlanacak bir şey yoktur. Aksi hâlde $n$'yi bölen bir $q \equiv 3 \pmod 4$ asalı alalım. @lem:sqs-divides-both gereğince $q \mid x$ ve $q \mid y$ olur. Böylece $q^2 \mid n$ olur ve $n / q^2 = (x/q)^2 + (y/q)^2$ daha küçük bir iki kare toplamıdır. Tümevarımla, $q' \equiv 3 \pmod 4$ olan her $q'$ asalı $n/q^2$'nin asal çarpanlara ayrılışında çift üsle yer alır. Dolayısıyla $n$'ninkinde de çift üsle yer alır.
:::

::: lean thm:sqs-two-squares
:::

Örneğin $245 = 5 \cdot 7^2 = 7^2 (2^2 + 1^2) = 14^2 + 7^2$ olur. Buna karşılık $21 = 3 \cdot 7$ ve $63 = 3^2 \cdot 7$ iki karenin toplamı değildir.

## Gösterimleri saymak

$r_2(n)$, $x^2 + y^2 = n$ olan $(x, y)$ tam sayı ikililerinin sayısı olsun. @fig:sqs-opening içindeki resimde olduğu gibi işaretler ve sıra önemlidir. $\chi(d)$, çift $d$ için $0$, $d \equiv 1 \pmod 4$ için $1$ ve $d \equiv 3 \pmod 4$ için $-1$ olsun. O zaman $\chi$ tam çarpımsaldır.

::: proposition prop:sqs-r2 (Gösterim sayısı)
Her $n \geq 1$ için şu eşitlik geçerlidir:
$$
r_2(n) = 4 \sum_{d \mid n} \chi(d) .
$$
$n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$ ve $p_j \equiv 1$, $q_k \equiv 3 \pmod 4$ ise, tüm $f_k$ çift olduğunda bu sayı $4 \prod (e_j + 1)$, aksi hâlde $0$ olur.
:::

$\sum_{d \mid n} \chi(d)$ toplamı @thm:arf-multiplicative-sum gereğince çarpımsaldır. Değeri, $p \equiv 1$ olmak üzere bir $p^e$ kuvvetinde $e + 1$, $2^c$ kuvvetinde $1$, $q \equiv 3$ olmak üzere bir $q^f$ kuvvetinde ise $1 - 1 + 1 - \dots$ olur. Bu da $f$ çift sayıysa $1$, tek sayıysa $0$ eder. Böylece iki biçim uyuşur. Bunların noktaları saydığının ispatı @sec:sqs-gaussian kısmında gelir. Örneğin 65'in bölenleri $1, 5, 13, 65$'tir ve hepsi $\equiv 1 \pmod 4$ olduğundan $r_2(65) = 16$ olur. @fig:sqs-r2 içindeki resim, $n \leq 100$ için $r_2(n)$ değerlerini gösterir.

::: figure fig:sqs-r2 {fig=t1-sqs-r2 width=0.95}
$n \leq 100$ için $x^2 + y^2 = n$ çemberi üzerindeki noktaların sayısı $r_2(n)$. Bu $n$ değerlerinden 57'si için sayı 0'dır. En büyük değer olan 16, $65 = 5 \cdot 13$ ve $85 = 5 \cdot 17$ için alınır (turuncu).
:::

$r_2(n)$'nin ortalaması $\pi$'dir: $\sum_{n \leq x} r_2(n)$ toplamı, alanı $\pi x$ olan bir diskteki $\mathbb{Z}^2$ noktalarını sayar ve her nokta, diske yakın ve yalnızca kendisine ait bir birim karenin içindedir.

::: check chk:sqs-two-all
1. @prop:sqs-brahmagupta ile $221 = 13 \cdot 17$ sayısını iki karenin toplamı olarak iki farklı biçimde yazın.
2. 90, 91 ve 92 sayılarından hangileri iki karenin toplamıdır?
3. @prop:sqs-r2 ile $r_2(50)$ değerini hesaplayın ve $x \geq y \geq 0$ olan ikilileri listeleyin.
:::
