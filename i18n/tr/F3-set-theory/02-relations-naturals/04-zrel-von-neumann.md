---
title: Geçişken kümeler ve von Neumann doğal sayıları
source: content/F3-set-theory/02-relations-naturals/04-zrel-von-neumann.md
source_hash: "4841cd5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Bölüm 11, bütün aritmetiğin bir Peano sisteminden çıktığını gösterdi. Bu sistem, bir başlangıcı ve üç aksiyoma uyan bir ardıl fonksiyonu olan bir kümedir (@def:peano-system). Orada ayrıca küme teorisinin bir Peano sistemini sonsuzluk aksiyomundan kurduğu söylendi. Bu kısım onu kurar. Başlangıç $\emptyset$'dir, ardıl ise Kısım 1.5'teki $S$ işlemidir.

## Ardıl ve ilk doğal sayılar

::: definition def:zrel-successor (Ardıl)
Bir $x$ kümesinin *ardılı*, $S(x) = x \cup \{x\}$ kümesidir.
:::

::: lean def:zrel-successor
:::

$S(x)$, çiftleme ve birleşim aksiyomları gereğince bir kümedir. Elemanları $x$'in elemanları ve $x$'in kendisidir. $\emptyset$'den başlayarak $S$'nin verdiği kümelere ad veriyoruz:
$$ 0 = \emptyset, \quad 1 = S(0) = \{0\}, \quad 2 = S(1) = \{0, 1\}, \quad 3 = S(2) = \{0, 1, 2\}, \quad 4 = S(3) = \{0, 1, 2, 3\} . $$
Bunlar @fig:zrel-opening içindeki kümelerdir. Her durumda $n$ sayısı $n$ elemanlı bir kümedir ve elemanları ondan önceki sayılardır. Yani $n + 1 = S(n) = n \cup \{n\}$, $n$'nin kendisi olan bir eleman ekler. Bu seçim von Neumann'a aittir ve Bölüm 3 onu bütün ordinallere genişletir.

$0, 1, 2, \dots$ kümeleri, çoğu kümede bulunmayan bir özelliğe sahiptir. $3$'ün her elemanı aynı zamanda $3$'ün bir alt kümesidir: $0 = \emptyset \subseteq 3$, $1 = \{0\} \subseteq 3$ ve $2 = \{0, 1\} \subseteq 3$.

## Geçişken kümeler

::: definition def:zrel-transitive (Geçişken küme)
$x$'in elemanlarının her elemanı $x$'in de elemanıysa $x$ kümesine **geçişken küme** (transitive set) denir: $z \in y$ ve $y \in x$ ise $z \in x$.
:::

::: lean def:zrel-transitive
:::

Ad, $\in$ bağıntısından gelir: geçişken bir kümenin elemanları üzerinde $z \in y \in x$ ifadesi $z \in x$ verir. Bu, F1'deki geçişkenliğin (@def:transitive) zayıf bir biçimidir. Tanımın iki başka biçimi de yararlıdır. Bir $x$ kümesi ancak ve ancak $x$'in her elemanı $x$'in bir alt kümesi ise geçişkendir; bu da ancak ve ancak $\bigcup x \subseteq x$ ise doğrudur. İkisi de $x$'in elemanlarının elemanlarının $x$'te olduğunu yeniden söyler.

Bölüm 1'deki elemanlık resimlerinde, bir kümenin dışından ona hiçbir ok girmiyorsa küme geçişkendir: $z \in y$ ve $y$ kümedeyse $z$ de kümededir. @fig:zrel-transitive içindeki resim her türden birer küme gösterir.

::: figure fig:zrel-transitive {fig=f3-zrel-transitive width=0.9}
Elemanlık okları: $u$'dan $v$'ye giden bir ok $u \in v$ demektir. Solda: $3 = \{0, 1, 2\}$ kümesi ve elemanları arasındaki bütün oklar. Her ok kutunun içinden başlar, bu yüzden $3$ geçişkendir. Sağda: $y = \{1, \{1\}\}$ kümesi. $1 = \{0\}$ elemanının $0$ elemanı vardır ve $0$, $y$'de değildir. Bu yüzden dışarıdan bir ok girer ve $y$ geçişken değildir.
:::

::: example ex:zrel-transitive-sets (Geçişken ya da değil)
1. $\emptyset$ geçişkendir: hiç elemanı yoktur, bu yüzden koşul sağlanır.
2. $\{\emptyset\}$ ve $\{\emptyset, \{\emptyset\}\}$ geçişkendir; her elemanı kontrol etmek yeter.
3. $\{\{\emptyset\}\}$ geçişken değildir: $\emptyset \in \{\emptyset\} \in \{\{\emptyset\}\}$ ama $\emptyset \notin \{\{\emptyset\}\}$.
4. $\{\emptyset, \{\{\emptyset\}\}\}$ geçişken değildir, çünkü elemanı $\{\{\emptyset\}\}$'in $\{\emptyset\}$ elemanı vardır ve bu eksiktir.
:::

Ardıl bu özelliği korur. $x$ geçişkense ve $z \in y \in S(x)$ ise $y \in x$ ya da $y = x$ olur. İlk durumda $x$ geçişken olduğu için $z \in x$ olur, ikinci durumda ise doğrudan $z \in x$ olur. Her iki seferde de $z \in x \subseteq S(x)$ olur. Yani $S(x)$ geçişkendir.

## Doğal sayılar kümesi

$0, 1, 2, \dots$ doğal sayıları, $\emptyset$'den $S$ ile ulaştığımız kümelerdir. Onları tek bir kümede toplamak için Kısım 1.5'teki tümevarımsal kümeleri (@def:zfc-inductive) kullanırız: $\emptyset$'yi içeren ve $S$ altında kapalı olan kümeler. Sonsuzluk aksiyomu böyle bir kümenin var olduğunu söyler. Tümevarımsal bir küme bütün doğal sayıları içerir ve başka kümeleri de içerebilir. Doğal sayılar, her tümevarımsal kümede bulunan kümelerdir.

::: definition def:zrel-omega (Omega kümesi)
$\omega$ kümesi, bütün tümevarımsal kümelerin kesişimidir:
$$ \omega = \{x \in I : x \in J \text{ şu tümevarımsal kümelerin her biri için: } J\} , $$
burada $I$ herhangi bir tümevarımsal kümedir. Elemanlarına **von Neumann doğal sayıları** (von Neumann naturals) ya da *doğal sayılar* denir.
:::

::: lean def:zrel-omega
:::

Küme $I$'ya bağlı değildir: $I$ ve $I'$ iki tümevarımsal küme ise iki sürüm de her tümevarımsal kümede bulunan $x$'lerin kümesidir. @fig:zrel-omega-inductive içindeki resim fikri gösterir. Her tümevarımsal küme $0, 1, 2, \dots$ zincirini ve belki daha fazlasını içerir, hepsinin ortak payı ise zincirdir.

::: figure fig:zrel-omega-inductive {fig=f3-zrel-omega-inductive width=0.9}
Üç tümevarımsal küme: $I_1$, $I_2$ ve $I_3$. Her biri $0, 1, 2, \dots$ zincirini ve gri ile gösterilen bazı başka kümeleri içerir. Hepsinin üst üste bindiği boyalı şerit yalnızca zinciri içerir. Bütün tümevarımsal kümelerin kesişimi $\omega$'dır.
:::

$\omega$ hakkında iki olguya ihtiyacımız var. Birincisi, $\omega$ tümevarımsaldır. $\emptyset$ her tümevarımsal kümededir, bu yüzden $\emptyset \in \omega$. $n \in \omega$ ise $n$ her tümevarımsal $J$ kümesindedir, bu yüzden her $J$ için $S(n) \in J$ olur ve $S(n) \in \omega$ olur. İkincisi, tanım gereği her tümevarımsal $J$ kümesi için $\omega \subseteq J$. Yani $\omega$ en küçük tümevarımsal kümedir. İkinci olgu, kılık değiştirmiş tümevarım ilkesidir ve Kısım 2.5 onu bir teorem olarak ifade eder.

::: proposition prop:zrel-nat-transitive (Doğal sayılar geçişkendir)
Her doğal sayı geçişken bir kümedir ve $\omega$ geçişken bir kümedir.
:::

::: proof
$T = \{n \in \omega : n \text{ geçişkendir}\}$ olsun. O zaman $0 = \emptyset \in T$ ve $n \in T$ ise yukarıda gösterildiği gibi $S(n)$ geçişkendir, bu yüzden $S(n) \in T$. Yani $T$ tümevarımsaldır ve $\omega \subseteq T$. Dolayısıyla $T = \omega$ ve her doğal sayı geçişkendir.

$\omega$ için $U = \{n \in \omega : n \subseteq \omega\}$ olsun. O zaman $\emptyset \in U$. $n \in U$ ise $n \subseteq \omega$ ve $n \in \omega$ olur, bu yüzden $S(n) = n \cup \{n\} \subseteq \omega$ ve $S(n) \in U$ olur. Yani $U$ tümevarımsaldır ve $U = \omega$. $\omega$'nın her elemanı $\omega$'nın bir alt kümesidir, bu yüzden $\omega$ geçişkendir.
:::

::: lean prop:zrel-nat-transitive
:::

Yani bir doğal sayının her elemanı bir doğal sayıdır. Kısım 2.6'da $n$'nin elemanlarının tam olarak $n$'den küçük doğal sayılar olduğunu ispatlayacağız.

## Kod olarak doğal sayılar

Her doğal sayı kalıtsal sonludur, bu yüzden Kısım 1.7 anlamında bir kodu vardır. Ardıl, kodu $c(n)$ olan tek bir $n$ elemanı ekler, bu yüzden
$$ c(S(n)) = c(n) + 2^{c(n)} . $$
$0, 1, 2, 3, 4$ sayılarının kodları $0$, $1$, $3$, $11$ ve $2059$'dur ve $5$'in kodu $2059 + 2^{2059}$'dur; bu, 620 basamaklı bir sayıdır.

::: algorithm alg:zrel-nat (n doğal sayısı bir kod olarak)
1. $c = 0$ olsun, yani $\emptyset$'nin kodu
2. $n$ kez tekrarlayın: $c$'nin $c$ numaralı bitini 1 yapın, bu $2^c$ ekler
3. $c$'yi döndürün
:::

```go file=examples/F3/hfset/hfset.go region=nat
c := new(big.Int) // the code of 0 = ∅
for i := 0; i < n; i++ {
    pos := int(c.Int64()) // the code of i, a bit position
    c.SetBit(c, pos, 1)   // i ∪ {i}: add 2^code(i)
}
return c
```

Testler, $n \le 4$ için $n + 1$'in kodunun $c(n) + 2^{c(n)}$ olduğunu ve $n$'nin elemanlarının $0, \dots, n - 1$ olarak çözüldüğünü kontrol eder. Ayrıca $0$'dan $3$'e kadar olan sayıların kodlarının `Transitive` testini geçtiğini, $\{\{\emptyset\}\}$ kümesinin 2 kodunun ise bu testte başarısız olduğunu kontrol eder.

::: check chk:zrel-von-neumann
1. $3$'ü yalnızca küme parantezleri ve $\emptyset$ ile yazın ve üç elemanı olduğunu kontrol edin.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ geçişken midir? Bir doğal sayı mıdır?
3. Her $n$ doğal sayısı için $\bigcup S(n) = n$ olduğunu gösterin.
:::
