---
title: Bölüm olarak tam sayılar
source: content/F1-proofs/11-n-to-q/03-integer-pairs.md
source_hash: "8bd6633d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{N}$ içinde $x + 5 = 2$ denkleminin çözümü yoktur. Bölüm 6 bunu onarmak için tam sayıları kurdu (@def:int-pair): doğal sayıların $(a, b)$ ikilisi $a - b$ farkının yerine geçer ve $(a, b) \sim (c, d)$, $a + d = b + c$ demektir. Tam sayılar sınıflardır ve $\mathbb{Z}$, $(\mathbb{N} \times \mathbb{N})/{\sim}$ bölüm kümesidir. Bölüm 6,
$$ [(a, b)] + [(c, d)] = [(a + c, b + d)] $$
toplamının iyi tanımlı olduğunu ve $[(m, 0)]$ sınıflarının $\mathbb{N}$'nin bir kopyasını oluşturduğunu ispatladı (@prop:int-from-pairs). Oradaki ispatlar $\mathbb{N}$ içindeki toplama ve sadeleştirme kurallarını kullandı. @sec:nat-arithmetic bu kuralları artık aksiyomlardan ispatladı. Bu kısım negatifleri, çarpmayı ve sıralamayı ekler ve $\mathbb{Z}$ kurallarını verir.

## Negatifler

$-[(a, b)] = [(b, a)]$ olarak tanımlayın. Bu kural iyi tanımlıdır: $a + b' = b + a'$ ise $b + a' = a + b'$ olur ve bu $(b, a) \sim (b', a')$ demektir. Ayrıca
$$ [(a, b)] + [(b, a)] = [(a + b, a + b)] = [(0, 0)] , $$
yani 0'ın sınıfı. Böylece her $x$ tam sayısının $x + (-x) = 0$ olan bir negatifi $-x$ vardır. Artık $\mathbb{Z}$ içindeki her $x + y = w$ denkleminin $x = w + (-y)$ çözümü vardır ve $w + (-y)$ yerine $w - y$ yazarız. $\mathbb{Z}$ içinde çıkarma her zaman yapılabilir. $x + 5 = 2$ denkleminin çözümü $x = [(2, 5)] = [(0, 3)]$'tür, yani $-3$.

## Çarpma

$[(a, b)] \cdot [(c, d)]$ çarpımı ne olmalıdır? İkililer $a - b$ ve $c - d$ yerine geçiyorsa okul cebiri şunu verir:
$$ (a - b)(c - d) = (ac + bd) - (ad + bc) , $$
ve sağ tarafta parantezlerin içinde eksi işareti yoktur. Bu, şu tanımı önerir:
$$ [(a, b)] \cdot [(c, d)] = [(ac + bd, ad + bc)] . $$ {#eq:nq-int-mul}
Yukarıdaki cebir yalnızca bir kılavuzdur: onu ispat olarak kullanamayız, çünkü tanımı yaptığımızda tam sayılar henüz yoktur. İspatlamamız gereken şey, kuralın iyi tanımlı olduğudur.

::: proposition prop:nq-int-mul (Tam sayılarda çarpma iyi tanımlıdır)
$(a, b) \sim (a', b')$ ve $(c, d) \sim (c', d')$ ise
$$ (ac + bd, ad + bc) \sim (a'c' + b'd', a'd' + b'c') . $$
:::

::: proof
Her seferinde bir ikiliyi değiştiririz. Önce $(a, b) \sim (a', b')$ olsun, yani $a + b' = a' + b$. Bu sayıya $t$ diyelim. Şunu göstermeliyiz:
$$ (ac + bd) + (a'd + b'c) = (ad + bc) + (a'c + b'd) . $$
$c$ içeren terimleri ve $d$ içeren terimleri bir araya getirin. Sol taraf $(a + b')c + (a' + b)d = tc + td$ olur. Sağ taraf $(a + b')d + (a' + b)c = td + tc$ olur. Demek ki iki taraf eşittir. @eq:nq-int-mul formülü iki ikilinin yerini değiştirdiğimizde değişmez, çünkü $\mathbb{N}$ içinde çarpma değişmelidir. Bu yüzden aynı gerekçe ikinci ikilinin değiştirilmesi için de geçerlidir. İki değişikliği art arda yapmak, geçişkenlik ile iddiayı verir.
:::

::: lean prop:nq-int-mul
:::

Artık işaretlerle hesap yapabiliriz. $2 = [(2, 0)]$, $-2 = [(0, 2)]$ ve $-3 = [(0, 3)]$ için:
$$ 2 \cdot (-3) = [(2 \cdot 0 + 0 \cdot 3, \; 2 \cdot 3 + 0 \cdot 0)] = [(0, 6)] = -6, \qquad (-2) \cdot (-3) = [(0 \cdot 0 + 2 \cdot 3, \; 0 \cdot 3 + 2 \cdot 0)] = [(6, 0)] = 6 . $$
Eksi çarpı eksi artıdır, çünkü iki ikinci bileşenin çarpımı olan $2 \cdot 3$, sonucun ilk bileşenine düşer. Bu fazladan bir kural değildir. Tanımdan çıkar ve dağılma özelliğini koruyan tek tanım budur (@exr:nq-minus-times-minus).

## Sıralama

Tam sayılar için $[(a, b)] \leq [(c, d)]$, $\mathbb{N}$ içinde $a + d \leq b + c$ demektir. Fikir, eksi işaretleri karşı tarafa geçirilmiş $a - b \leq c - d$ eşitsizliğidir. @exr:nq-int-order sizden bunun iyi tanımlı olduğunu ispatlamanızı ister. $\mathbb{N}$'nin kopyası üzerinde bu eski sıralamadır: $[(m, 0)] \leq [(n, 0)]$, $m + 0 \leq 0 + n$ yani $m \leq n$ demektir.

::: proposition prop:nq-int-rules (ℤ'nin kuralları)
$0 = [(0, 0)]$ ve $1 = [(1, 0)]$ olsun. Her $x, y, w$ tam sayısı için:

1. $x + y = y + x$, $(x + y) + w = x + (y + w)$, $x + 0 = x$ ve $x + (-x) = 0$;
2. $xy = yx$, $(xy)w = x(yw)$, $x \cdot 1 = x$ ve $x(y + w) = xy + xw$;
3. $0 \neq 1$ ve $xy = 0$ ise $x = 0$ veya $y = 0$;
4. $\leq$ bir tam sıralamadır; $x \leq y$ ise $x + w \leq y + w$; ve $0 \leq x$ ile $0 \leq y$ ise $0 \leq xy$;
5. $\mathbb{N} \to \mathbb{Z}$, $m \mapsto [(m, 0)]$ dönüşümü birebirdir ve toplamları, çarpımları ve sıralamayı korur.
:::

::: proof
Tam sayıları ikili sınıfları olarak yazdığımızda her kural $\mathbb{N}$ içindeki bir kurala dönüşür. Üç kuralı ispatlıyoruz, diğerleri aynı biçimde gider.

Çarpımın değişme özelliği: $[(c, d)] \cdot [(a, b)] = [(ca + db, cb + da)]$ ve bu, $\mathbb{N}$ içinde $+$ ile $\cdot$ işlemlerinin değişme özelliği sayesinde $[(ac + bd, ad + bc)]$ olur.

Sıfır bölen yokluğu: @prop:int-from-pairs önermesinin 1. maddesi gereğince her tam sayı, $m \in \mathbb{N}$ için $[(m, 0)]$ veya $[(0, m)]$ biçimindedir. @eq:nq-int-mul gereğince böyle iki sınıfın çarpımı $[(mn, 0)]$ veya $[(0, mn)]$ olur. Bu çarpım yalnızca $mn = 0$ ise 0'dır ve o zaman @prop:nq-mul-rules gereğince $m = 0$ veya $n = 0$ olur.

Bir çarpımın görüntüsü: $[(m, 0)] \cdot [(n, 0)] = [(mn + 0, m \cdot 0 + 0 \cdot n)] = [(mn, 0)]$.
:::

::: lean prop:nq-int-rules
:::

Toplaması ve çarpması 1. ve 2. maddelere uyan bir kümeye değişmeli halka denir. 3. madde $\mathbb{Z}$'yi tamlık bölgesi yapar ve A1 bu yapıları inceler. Bundan sonra, 5. maddenin izin verdiği gibi, $m$ doğal sayısını $[(m, 0)]$ tam sayısıyla özdeşleştiririz. Tam sayıları $\dots, -2, -1, 0, 1, 2, \dots$ olarak yazarız ve ikilileri unuturuz.

::: check chk:nq-int
1. @eq:nq-int-mul ile $[(1, 4)] \cdot [(5, 2)]$ çarpımını hesaplayın. Hangi tam sayıdır?
2. Her $x$ tam sayısı için $-(-x) = x$ olduğunu ispatlayın.
3. $[(a, b)] \leq [(c, d)]$ tanımı neden $a \leq c$ değil de $a + d \leq b + c$ kullanır? $a \leq c$ ile sorunu gösteren iki ikili bulun.
:::
