---
title: Kümeler ve elemanlar
source: content/F1-proofs/04-sets/01-sets-and-elements.md
source_hash: "c80459e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Küme” sözcüğünü daha basit sözcüklerle tanımlamayız. Elimizde daha basit sözcük yoktur: küme, matematiğin ilk fikirlerinden biridir, tıpkı noktanın geometrinin ilk fikirlerinden biri olması gibi. Bunun yerine bir kümenin ne işe yaradığını ve nasıl davrandığını söyleriz. Bu bölümün kuralları, kitabın geri kalanının ihtiyaç duyduğu her şeydir.

::: definition def:set (Küme ve eleman)
Tek bir nesne olarak ele alınan nesneler topluluğuna **küme** (set) denir. Topluluktaki nesneler kümenin **eleman**larıdır (element). $x$, $A$ kümesinin bir elemanı olduğunda $x \in A$, olmadığında $x \notin A$ yazarız.
:::

::: lean def:set
:::

$x \in A$ ifadesini “$x$, $A$'dadır”, “$x$, $A$'ya aittir” ya da “$A$, $x$'i içerir” diye okuyabilirsiniz. Her $x$ nesnesi ve her $A$ kümesi için $x \in A$ önermesi doğru ya da yanlıştır ve $x \notin A$ onun değillemesidir. Bir kümenin başka bir içeriği yoktur: küme, “$x$ onun içinde mi?” sorularının cevaplarıyla belirlenir.

## Listeyle verilen kümeler

Bir kümeyi vermenin en basit yolu, elemanlarını süslü parantez içinde sıralamaktır. 12'nin bölenlerinin kümesi
$$ A = \{1, 2, 3, 4, 6, 12\} . $$
Yani $4 \in A$ ve $5 \notin A$. İngiliz alfabesindeki ünlü harflerin kümesi $\{a, e, i, o, u\}$'dur. Bir kümenin elemanları herhangi nesneler olabilir: sayılar, harfler, noktalar, insanlar ve ayrıca başka kümeler.

Bir listede elemanların bir sırası vardır ve bir eleman iki kez yazılabilir. Kümede bu özelliklerin hiçbiri yoktur. $\{1, 2, 3\}$, $\{3, 1, 2\}$ ve $\{1, 1, 2, 3\}$ aynı kümedir, çünkü her sayı, ancak ve ancak ötekilerin elemanıysa bunlardan birinin elemanıdır. @sec:subsets-and-equality bu kuralı kesinleştirir.

Sonlu sayıda elemanı olan kümeye sonlu küme denir ve $\lvert A \rvert$ elemanlarının sayısıdır. Yani $\lvert \{a, e, i, o, u\} \rvert = 5$ ve $\lvert \{1, 1, 2, 3\} \rvert = 3$. Aynı çubuklar bir sayının mutlak değeri için de kullanılır. Hangi anlamın kullanıldığını bağlam her zaman söyler: çubukların içinde bir küme ya da bir sayı vardır.

## Sayı kümeleri

Sonsuz dört sayı kümesinin kendi simgeleri vardır:
$$ \mathbb{N} = \{0, 1, 2, 3, \dots\}, \qquad \mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}, $$
yani doğal sayılar ve tam sayılar; $p, q \in \mathbb{Z}$ ve $q \neq 0$ olmak üzere $p/q$ biçimindeki rasyonel sayıların kümesi $\mathbb{Q}$; ve sayı doğrusunun noktaları olan gerçek sayıların kümesi $\mathbb{R}$. Bu kitapta 0 bir doğal sayıdır. Birçok kitap $\mathbb{N}$'yi 1'den başlatır; Lean ve onun kütüphanesi Mathlib ise bizim gibi 0'dan başlatır. Bölüm 7, $\mathbb{N}$'yi kurallarından inşa eder ve Bölüm 11, $\mathbb{N}$'den $\mathbb{Q}$'ya geçer. $\{0, 1, 2, 3, \dots\}$ içindeki noktalar, örüntünün sürdüğüne dair resmî olmayan bir sözdür. Bir küme vermenin sonraki yolu bu sözden kaçınır.

## Özellikle verilen kümeler

Matematikteki kümelerin çoğu listelenemeyecek kadar büyüktür. Onları elemanlarının bir özelliğiyle veririz. Bölüm 2'deki gibi $P(x)$, $x$ hakkında bir önerme ise
$$ \{x \in A \mid P(x)\} $$
kümesi, $A$'nın $P(x)$'in doğru olduğu $x$ elemanlarının kümesidir. Bunu “$P(x)$ olacak biçimde $A$'daki $x$'lerin kümesi” diye okuyun. Yani her $y$ nesnesi için
$$ y \in \{x \in A \mid P(x)\} \quad\text{ancak ve ancak}\quad y \in A \text{ ve } P(y) . $$
Böyle bir kümeyle çalışmak için bu kural yeter. Bazı kitaplar çubuk yerine iki nokta yazar: $\{x \in A : P(x)\}$.

::: example ex:sets-builder (Özellikle verilen kümeler)
1. $\{x \in \mathbb{Z} \mid x^2 < 10\} = \{-3, -2, -1, 0, 1, 2, 3\}$, çünkü $3^2 = 9 < 10$ ve $4^2 = 16 \geq 10$.
2. $\{x \in \mathbb{R} \mid x^2 - 5x + 6 = 0\} = \{2, 3\}$, yani denklemin çözüm kümesi, çünkü $x^2 - 5x + 6 = (x - 2)(x - 3)$.
3. $\{x \in \mathbb{N} \mid x \text{ böler } 12\} = \{1, 2, 3, 4, 6, 12\}$, yani @fig:sets-opening içindeki $A$ kümesi.
4. $\{x \in \mathbb{Z} \mid x = 2k \text{ olacak bir } k \in \mathbb{Z} \text{ vardır}\}$ çift tam sayılar kümesidir. Bunu $\{2k \mid k \in \mathbb{Z}\}$ diye de yazarız: $k$ bir tam sayı olmak üzere $2k$ biçimindeki bütün sayıların kümesi.
:::

$\{x \in A \mid P(x)\}$ içindeki $x$ harfi, Bölüm 2'deki “her $x$ için” ifadesindeki $x$ gibi bir bağlı değişkendir. Süslü parantezlerin dışında bir anlamı yoktur ve başka bir harf aynı kümeyi verir: $\{x \in \mathbb{Z} \mid x^2 < 10\} = \{t \in \mathbb{Z} \mid t^2 < 10\}$.

Sayı doğrusunun aralıkları, özellikle verilen kümelerdir. $a < b$ gerçek sayıları için
$$ [a, b] = \{x \in \mathbb{R} \mid a \leq x \leq b\}, \qquad (a, b) = \{x \in \mathbb{R} \mid a < x < b\}, $$
ve aynı biçimde $[a, b)$ ile $(a, b]$, yani bir ucu aralıkta, öbür ucu aralıkta olmayanlar. Köşeli parantez ucu tutar, yuvarlak parantez ucu dışarıda bırakır. $[a, \infty) = \{x \in \mathbb{R} \mid x \geq a\}$ aralığının sağ ucu yoktur ve $\infty$ bir sayı değil, bunun için kullanılan bir işarettir.

## Boş küme

Bazı özellikler hiçbir nesne için sağlanmaz. Hiçbir gerçek sayı için $x^2 = -1$ olmaz, bu yüzden $\{x \in \mathbb{R} \mid x^2 = -1\}$ kümesinin hiç elemanı yoktur.

::: definition def:sets-empty (Boş küme)
Hiç elemanı olmayan kümeye **boş küme** (empty set) denir ve $\varnothing$ ile gösterilir: her $x$ nesnesi için $x \notin \varnothing$.
:::

“Bir boş küme” değil, “boş küme” deriz, çünkü yalnızca bir tane vardır. Bunu sonraki kısım ispatlar. Yani $\{x \in \mathbb{R} \mid x^2 = -1\} = \varnothing$ ve $\{n \in \mathbb{N} \mid n < 0\} = \varnothing$ ve $\lvert \varnothing \rvert = 0$.

## Kümelerin kümeleri

Bir küme, başka bir kümenin elemanı olabilir. $\{1, \{1, 2\}\}$ kümesinin iki elemanı vardır: 1 sayısı ve $\{1, 2\}$ kümesi. 2 sayısı bunlardan biri değildir, bir elemanın elemanı olsa da. İçinde daha küçük bir kutu bulunan bir kutu burada yardımcı olur. Küçük kutu, ne tutarsa tutsun, büyük kutuda tek bir şey sayılır.

::: pitfall pit:sets-empty-in-set
$\varnothing$ ve $\{\varnothing\}$ kümeleri farklıdır. Birincinin hiç elemanı yoktur. İkincinin bir elemanı vardır, o da boş kümedir: boş bir kutu tutan bir kutudur. Yani $\lvert \varnothing \rvert = 0$ ve $\lvert \{\varnothing\} \rvert = 1$. Aynı biçimde $1$ ve $\{1\}$ farklı nesnelerdir: birincisi bir sayı, ikincisi tek elemanlı bir kümedir.
:::

::: check chk:sets-elements
1. $\{x \in \mathbb{Z} \mid -2 \leq x < 3\}$ ve $\{n^2 \mid n \in \{-2, -1, 0, 1, 2\}\}$ kümelerinin elemanlarını yazın.
2. $\{1, 2, 2, 1\}$, $\{\{1, 2\}\}$ ve $\{\varnothing, \{\varnothing\}\}$ kümelerinin kaç elemanı vardır?
3. $1$, $\{\{1\}, 2\}$ kümesinin elemanı mıdır? $\{1\}$ elemanı mıdır?
:::
