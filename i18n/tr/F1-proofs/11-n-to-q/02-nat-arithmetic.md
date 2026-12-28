---
title: ℕ üzerinde toplama, çarpma ve sıralama
source: content/F1-proofs/11-n-to-q/02-nat-arithmetic.md
source_hash: "d119df5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $(\mathbb{N}, 0, s)$ bir Peano sistemidir ve onun aritmetiğini tanımlıyoruz. Her işlem özyineleme teoreminden, her kural da bir tümevarımla ispattan gelir. İspatlar kısadır ama dikkatle okuyun. Her ispatta tümevarım tek bir değişken üzerinden yürür, öbür değişkenler sabit kalır.

## Toplama

$m \in \mathbb{N}$ sabit olsun. $X = \mathbb{N}$, $a = m$ ve $g = s$ için özyineleme teoremi (@thm:recursion-theorem), şu koşulu sağlayan tek bir $n \mapsto m + n$ fonksiyonu verir:
$$ m + 0 = m, \qquad m + s(n) = s(m + n) \quad \text{şu değerlerin her biri için: } n \in \mathbb{N} . $$ {#eq:nq-add}
Bunu her $m$ için yapmak, herhangi iki doğal sayının $m + n$ toplamını tanımlar. İkinci kural şunu söyler: bir adım daha eklemek için elinizdeki adımları toplayın, sonra bir adım daha atın. İşte $2 = s(1)$ ve $1 = s(0)$ ile $3 + 2$:
$$ 3 + 2 = s(3 + 1) = s(s(3 + 0)) = s(s(3)) = s(4) = 5 . $$
@fig:addition-recursion, toplamlar tablosunun bu yolla, sütun sütun doldurulmuş hâlini gösteriyor.

::: figure fig:addition-recursion {fig=f1-addition-recursion width=0.55}
0'dan 4'e kadar olan $m, n$ için $m + n$ toplamları. Boyalı sütun $m + 0 = m$ kuralıdır. Her ok, $m + s(n) = s(m + n)$ kuralının bir kez kullanılmasıdır: sonraki hücre, ondan önceki hücrenin ardılıdır. Renkli hücreler $3 + 2$ hesabıdır.
:::

$n = 0$ için ikinci kural $m + 1 = m + s(0) = s(m + 0) = s(m)$ verir. Yani $m$'nin ardılı, Bölüm 7'deki gibi $m + 1$'dir. @eq:nq-add kuralları, adım sağda olacak biçimde $m + 0$ ve $m + s(n)$ hakkında konuşur. Sıradaki lemma sıfırı ve adımı sola taşır.

::: lemma lem:nq-add-left (Solda sıfır ve ardıl)
Her $m, n \in \mathbb{N}$ için:

1. $0 + n = n$;
2. $s(m) + n = s(m + n)$.
:::

::: proof
1. $n$ üzerinden tümevarımla. $n = 0$ için: @eq:nq-add gereğince $0 + 0 = 0$. $0 + k = k$ ise $0 + s(k) = s(0 + k) = s(k)$.

2. $m$ sabit olsun ve $n$ üzerinden tümevarım kullanın. $n = 0$ için: $s(m) + 0 = s(m) = s(m + 0)$. $s(m) + k = s(m + k)$ ise
$$ s(m) + s(k) = s(s(m) + k) = s(s(m + k)) = s(m + s(k)) , $$
burada ilk ve son adım @eq:nq-add eşitliğini, ortadaki adım tümevarım hipotezini kullanır.
:::

::: lean lem:nq-add-left
:::

::: proposition prop:nat-add-comm (Toplama değişmelidir)
Her $m, n \in \mathbb{N}$ için $m + n = n + m$.
:::

::: proof
$m$ sabit olsun ve $n$ üzerinden tümevarım kullanın. $n = 0$ için: @eq:nq-add ve @lem:nq-add-left lemmasının 1. maddesi gereğince $m + 0 = m = 0 + m$. $m + k = k + m$ olduğunu varsayalım. O zaman
$$ m + s(k) = s(m + k) = s(k + m) = s(k) + m , $$
burada sırayla @eq:nq-add, tümevarım hipotezi ve @lem:nq-add-left lemmasının 2. maddesi kullanıldı.
:::

::: lean prop:nat-add-comm
:::

Toplama aynı zamanda birleşmelidir: $(k + m) + n = k + (m + n)$. İspat, $n$ üzerinden kısa bir tümevarımdır ve @exr:nq-add-assoc alıştırmasıdır. Bundan sonra birleşme ve değişme özelliklerini serbestçe kullanır, toplamlarda parantezleri atarız.

::: proposition prop:nq-add-cancel (Sadeleştirme)
Her $k, m, n \in \mathbb{N}$ için:

1. $k + m = k + n$ ise $m = n$;
2. $m + n = 0$ ise $m = 0$ ve $n = 0$.
:::

::: proof
1. $k$ üzerinden tümevarımla. $k = 0$ için iddia, @lem:nq-add-left lemmasının 1. maddesi gereğince $m = n$ demektir. İddianın $k$ için doğru olduğunu varsayalım ve $s(k) + m = s(k) + n$ olsun. @lem:nq-add-left gereğince $s(k + m) = s(k + n)$. $s$ birebir olduğundan $k + m = k + n$ olur ve tümevarım hipotezi $m = n$ verir.

2. $n \neq 0$ olduğunu varsayalım. @lem:nq-zero-or-successor gereğince bir $j$ için $n = s(j)$ olur. O zaman 0 bir ardıl olmadığından $m + n = s(m + j) \neq 0$ olur. Demek ki $n = 0$ ve sonra $m = m + 0 = 0$.
:::

::: lean prop:nq-add-cancel
:::

Sadeleştirme, Bölüm 6'nın @def:int-pair bağıntısının geçişken olduğunu ispatlamak için kullandığı olgudur. Şimdi bu olgu aksiyomlardan ispatlanmış oldu.

## Çarpma

$m$ sabit olsun. $X = \mathbb{N}$, $a = 0$ ve $g(x) = x + m$ için özyineleme teoremi, şu koşulu sağlayan tek bir $n \mapsto m \cdot n$ fonksiyonu verir:
$$ m \cdot 0 = 0, \qquad m \cdot s(n) = m \cdot n + m . $$ {#eq:nq-mul}
Yani çarpma tekrarlı toplamadır: $2 \cdot 3 = 2 \cdot 2 + 2 = (2 \cdot 1 + 2) + 2 = ((2 \cdot 0 + 2) + 2) + 2 = 6$. $m \cdot n$ için $mn$ yazarız ve her zamanki gibi çarpma toplamadan önce yapılır.

::: proposition prop:nq-mul-rules (Çarpmanın kuralları)
Her $k, m, n \in \mathbb{N}$ için:

1. $0 \cdot n = 0$, $\; s(m) \cdot n = mn + n$ ve $1 \cdot n = n$;
2. $k(m + n) = km + kn$;
3. $mn = nm$;
4. $(km)n = k(mn)$;
5. $mn = 0$ ise $m = 0$ veya $n = 0$.
:::

::: proof
Burada 2. ve 5. maddeleri ispatlıyoruz. 1. madde, @lem:nq-add-left ispatı gibi $n$ üzerinden bir tümevarımdır. 3. madde @exr:nq-mul-comm alıştırmasıdır. 4. madde, 2. maddeyi kullanan, $n$ üzerinden bir tümevarımdır.

*Madde 2.* $k$ ve $m$ sabit olsun ve $n$ üzerinden tümevarım kullanın. $n = 0$ için: $k(m + 0) = km = km + 0 = km + k \cdot 0$. $k(m + j) = km + kj$ olsun. O zaman
$$ k(m + s(j)) = k \cdot s(m + j) = k(m + j) + k = km + kj + k = km + k \cdot s(j) . $$
Adımlar sırayla @eq:nq-add, @eq:nq-mul, tümevarım hipotezi ve yine @eq:nq-mul kullanır.

*Madde 5.* $m \neq 0$ ve $n \neq 0$ olduğunu varsayalım. @lem:nq-zero-or-successor gereğince bazı $a, b$ için $m = s(a)$ ve $n = s(b)$ olur. O zaman
$$ mn = m \cdot s(b) = mb + m = mb + s(a) = s(mb + a) \neq 0 . $$
:::

::: lean prop:nq-mul-rules
:::

## Sıralama

::: definition def:nq-nat-order (ℕ üzerinde sıralama)
$m, n \in \mathbb{N}$ için $m \leq n$, bir $k \in \mathbb{N}$ ile $n = m + k$ olması demektir. $m \leq n$ ve $m \neq n$ olduğunda $m < n$ yazarız.
:::

::: lean def:nq-nat-order
:::

Bu, Bölüm 7'nin sözcüklerle verdiği tanımdır. Şimdi bu tanımın beklediğiniz özelliklere sahip olduğunu ispatlıyoruz.

::: proposition prop:nq-nat-order (ℕ tam sıralıdır)
$\leq$ bağıntısı $\mathbb{N}$ üzerinde bir tam sıralamadır (@def:total-order). Her $k, m, n \in \mathbb{N}$ için:

1. ancak ve ancak $s(m) \leq n$ ise $m < n$ olur;
2. $m \leq n$ ise $m + k \leq n + k$ ve $mk \leq nk$.
:::

::: proof
Yansıyan: $m = m + 0$. Geçişken: $n = m + k$ ve $p = n + l$ ise $p = m + (k + l)$. Ters simetrik: $n = m + k$ ve $m = n + l$ ise $m + 0 = m + (k + l)$. Sadeleştirmeyle $k + l = 0$ olur, dolayısıyla @prop:nq-add-cancel gereğince $k = l = 0$ ve $m = n$.

Tam: $m$ sabit olsun ve $m \leq n$ veya $n \leq m$ olduğunu $n$ üzerinden tümevarımla ispatlayın. $n = 0$ için: $m = 0 + m$, yani $0 \leq m$. $m \leq n$ veya $n \leq m$ olduğunu varsayalım. Üç durum vardır.

- $m \leq n$ ise, diyelim $n = m + k$, o zaman $s(n) = m + s(k)$, yani $m \leq s(n)$.
- $n = m$ ise $s(n) = m + 1$, yani $m \leq s(n)$.
- $n < m$ ise $k \neq 0$ olmak üzere $m = n + k$. O zaman bir $j$ için $k = s(j)$ ve @lem:nq-add-left gereğince $m = n + s(j) = s(n) + j$. Yani $s(n) \leq m$.

1. $m < n$ ise $k \neq 0$ olmak üzere $n = m + k$, dolayısıyla üçüncü durumdaki gibi $k = s(j)$ ve $n = s(m) + j$. Tersine, $n = s(m) + j$ ise $n = m + s(j)$, yani $m \leq n$. Ayrıca $n \neq m$, çünkü $m + s(j) = m + 0$ olsaydı sadeleştirmeyle $s(j) = 0$ olurdu.

2. $n = m + j$ ise @prop:nq-mul-rules önermesinin 2. maddesi gereğince $n + k = (m + k) + j$ ve $nk = mk + jk$.
:::

::: lean prop:nq-nat-order
:::

Önermenin 1. maddesi, $m$ ile $s(m)$ arasında, ikisinden de farklı hiçbir doğal sayı olmadığını söyler. @sec:rationals içinde, bunun tersinin geçerli olduğu bir sıralamayla karşılaşırız: herhangi iki sayı arasında bir üçüncüsü vardır.

::: check chk:nq-arith
1. $2 \cdot 2$ işlemini @eq:nq-mul ve @eq:nq-add kullanarak adım adım hesaplayın. Yalnızca $1 = s(0)$, $2 = s(1)$, $3 = s(2)$ ve $4 = s(3)$ eşitliklerini kullanın.
2. @prop:nat-add-comm ispatı, @lem:nq-add-left lemmasının 2. maddesini nerede kullanır?
3. Her $m, n$ için $m \leq m + n$ olduğunu ve her $n$ için $0 \leq n$ olduğunu ispatlayın.
:::
