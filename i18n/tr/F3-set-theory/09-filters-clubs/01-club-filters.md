---
title: Bir küme üzerinde filtreler ve idealler
source: content/F3-set-theory/09-filters-clubs/01-club-filters.md
source_hash: "15bfd993"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizdeki pek çok önerme, bir şeyin “hemen hemen bütün” noktalar için geçerli olduğunu söyler. Bir dizi, terimleri sonlu sayıda indis dışında $L$'ye yakın olduğunda $L$'ye yakınsar. Bir filtre, “hemen hemen bütün” ifadesini kesinleştirir: büyük sayılan kümelerin bir ailesidir. Bu kısım boyunca $S$ boş olmayan bir kümedir.

::: definition def:club-filter (Filtre)
$S$ üzerinde bir **filtre** (filter), şu dört özelliğe sahip bir $F \subseteq \mathcal{P}(S)$ ailesidir.

1. $S \in F$.
2. $\emptyset \notin F$.
3. $A \in F$ ve $A \subseteq B \subseteq S$ ise $B \in F$.
4. $A \in F$ ve $B \in F$ ise $A \cap B \in F$.
:::

::: lean def:club-filter
:::

$A \in F$ ifadesini “$A$ büyüktür” diye okuyun. O zaman bütün küme büyüktür, boş küme büyük değildir, büyük bir kümenin üst kümesi büyüktür ve iki büyük küme büyük bir kümede kesişir. Tümevarımla, $F$'nin sonlu sayıda elemanının kesişimi $F$'dedir, dolayısıyla boş değildir. Bazı kitaplar özellik 2'yi atar ve özellik 2'ye sahip bir filtreye *öz* filtre der. Mathlib de böyle yapar; Kısım 9.8 bunu gösterir.

::: definition def:club-principal (Esas filtre)
$A$, $S$'nin boş olmayan bir alt kümesi olsun. $A$'nın **esas filtre**si (principal filter), $\langle A \rangle = \{B \subseteq S : A \subseteq B\}$ ailesidir. Bir filtre, bir $A$ için $\langle A \rangle$ ise *esas*, değilse *esas olmayan* filtredir.
:::

::: lean def:club-principal
:::

$\langle A \rangle$ ailesi dört özelliğe sahiptir. $S$'yi içerir. $A \ne \emptyset$ olduğundan $\emptyset$'i içermez. $A$'nın bir üst kümesinin üst kümesi $A$'yı içerir ve $B \supseteq A$ ile $C \supseteq A$ ise $B \cap C \supseteq A$ olur. $S$ üzerindeki en küçük filtre $\langle S \rangle = \{S\}$'dir. $A \subseteq B$ ise $\langle B \rangle \subseteq \langle A \rangle$ olur: küçük bir küme daha büyük bir filtre verir.

Sonlu bir küme üzerinde her filtre esastır. $F$, sonlu bir $S$ kümesi üzerinde bir filtre olsun ve $A$, $F$'nin bütün elemanlarının kesişimi olsun. Eleman sayısı sonludur, bu yüzden özellik 4 gereğince $A \in F$ olur ve $A$ boş değildir. $F$'nin her elemanı $A$'yı içerir ve $A$'nın her üst kümesi özellik 3 gereğince $F$'dedir. Demek ki $F = \langle A \rangle$. Böylece $n$ noktalı bir kümenin, boş olmayan her alt küme için bir tane olmak üzere, tam olarak $2^n - 1$ filtresi vardır. @fig:club-filter-lattice üç noktalı bir kümedeki yedi filtreyi gösteriyor.

::: figure fig:club-filter-lattice {fig=f3-club-filter-lattice width=0.7}
$S = \{a, b, c\}$ üzerindeki filtreler. Her biri, boş olmayan bir $A \subseteq S$ için $\langle A \rangle$ esas filtresidir. Bir filtreden daha büyük bir filtreye yukarı doğru bir çizgi gider. En küçük filtre $\langle S \rangle = \{S\}$'dir. Üstteki renkli üç filtre, Kısım 9.2'deki ultrafiltrelerdir.
:::

Sonsuz kümelerin esas olmayan filtreleri vardır.

::: definition def:club-frechet (Fréchet filtresi)
$S$ sonsuz bir küme olsun. $S$ üzerindeki **Fréchet filtresi** (Fréchet filter), $S$'nin sonlu tümleyenli alt kümelerinin ailesidir: yani $S \setminus A$ sonlu olacak biçimdeki $A \subseteq S$ kümeleri.
:::

::: lean def:club-frechet
:::

Fréchet filtresi bir filtredir. $S \setminus S = \emptyset$ sonludur, $S \setminus \emptyset = S$ ise sonlu değildir. $A \subseteq B$ ise $S \setminus B \subseteq S \setminus A$ olur. Ayrıca $S \setminus (A \cap B) = (S \setminus A) \cup (S \setminus B)$, iki sonlu kümenin birleşimidir. Fréchet filtresi esas değildir. Bunun $\langle A \rangle$ olduğunu varsayalım. Her $x \in S$ için $S \setminus \{x\}$ sonlu tümleyenlidir, bu yüzden $A \subseteq S \setminus \{x\}$ olur. O zaman $A$'nın hiç elemanı yoktur ve bu imkânsızdır.

$\omega$ üzerinde Fréchet filtresi, F1'deki ve analizdeki limitleri verir. Gerçek sayıların bir $(x_n)$ dizisi, ancak ve ancak her $\varepsilon > 0$ için $\{n : |x_n - L| < \varepsilon\}$ kümesi Fréchet filtresindeyse $L$'ye yakınsar. Bu, “sonlu sayıda $n$ dışında bütün $n$ için” ifadesinin yeni bir biçimidir.

*Bir aileden filtreler.* $S$'nin alt kümelerinden oluşan bir $\mathcal{B}$ ailesinin, $\mathcal{B}$'nin sonlu sayıda elemanının, $k \ge 1$ olmak üzere, her $B_1 \cap \dots \cap B_k$ kesişimi boş değilse *sonlu kesişim özelliği* (finite intersection property) vardır. O zaman böyle bir kesişimi içeren $C \subseteq S$ kümeleri, $S$ ile birlikte, bir filtre oluşturur. Bu, $\mathcal{B}$'nin *ürettiği filtre*dir. $\mathcal{B}$'yi içeren her filtre, özellik 3 ve 4 gereğince onu da içerir. Örneğin $\{a, b, c\}$ üzerinde $\{\{a, b\}, \{b, c\}\}$ ailesi $\langle \{b\} \rangle$'yi üretir. Sayılamaz bir $S$ kümesi üzerinde $S \setminus \{x\}$ kümelerinin ailesi Fréchet filtresini üretir. Tümleyeni sayılabilir olan kümeler daha büyük bir filtre oluşturur, çünkü iki sayılabilir kümenin birleşimi sayılabilirdir.

Filtreler büyük kümeleri toplar. İdealler küçük kümeleri toplar.

::: definition def:club-ideal (İdeal)
$S$ üzerinde bir **ideal**, şu koşullara uyan bir $I \subseteq \mathcal{P}(S)$ ailesidir: $\emptyset \in I$ ve $S \notin I$, $I$'nin bir elemanının her alt kümesi $I$'dedir ve $I$'nin iki elemanının birleşimi $I$'dedir.
:::

::: lean def:club-ideal
:::

İki kavram dualdir. $F$, $S$ üzerinde bir filtre ise $\{S \setminus A : A \in F\}$ bir idealdir, yani $F$'nin *dual ideali*dir. Bir idealin dört özelliği, De Morgan kurallarıyla bir filtrenin özelliklerinden gelir. Aynı dönüşüm bir ideali bir filtreye çevirir, yani onun *dual filtre*sine. Sonsuz bir kümenin sonlu alt kümeleri, Fréchet filtresinin duali olan ideali oluşturur. $\langle A \rangle$'nın dual ideali, $S \setminus A$'nın alt kümelerinin ailesidir.

*Sonlu bir küme üzerindeki bütün filtreler.* Bir bilgisayar, küçük bir küme üzerindeki filtreleri bütün ailelerin taranmasıyla bulabilir. $S = \{0, 1, \dots, n - 1\}$ kümesinin alt kümelerini $2^n$'den küçük sayılar olarak kodlarız: $x \in A$ olduğunda $A$'nın kodunda $x$ numaralı bit 1'dir. O zaman $A \subseteq B$ testi `a&b == a` olur ve $A \cap B$'nin kodu `a&b`'dir.

::: algorithm alg:club-filters (Sonlu bir küme üzerindeki filtreler)
1. girdi: $n \le 4$ olan bir sayı
2. $S = \{0, \dots, n - 1\}$ kümesinin alt kümelerinden oluşan her $F$ ailesi için:
3. | eğer $S \in F$ ve $\emptyset \notin F$ ise:
4. | | eğer her $A \in F$ ve $B \subseteq S$ için $A \subseteq B$ olduğunda $B \in F$ ve $B \in F$ olduğunda $A \cap B \in F$ ise:
5. | | | $F$'yi çıktı olarak verin
:::

`examples/F3/filter` paketi bir aileyi, kodu $a$ olan alt küme elemansa $a$ numaralı biti 1 olan 64 bitlik bir sözcük olarak kodlar. 3. ve 4. satırlar şu testtir:

```go file=examples/F3/filter/filter.go region=filter
full := uint(1)<<n - 1 // the code of the whole set S
if !f.Has(full) || f.Has(0) {
    return false
}
for a := uint(0); a <= full; a++ {
    if !f.Has(a) {
        continue
    }
    for b := uint(0); b <= full; b++ {
        if a&b == a && !f.Has(b) { // a is a subset of b
            return false
        }
        if f.Has(b) && !f.Has(a&b) { // the intersection is missing
            return false
        }
    }
}
return true
```

ve tarama bütün $2^{2^n}$ ailenin üzerinden geçer:

```go file=examples/F3/filter/filter.go region=filters
var out []Family
m := uint(1) << n // the number of subsets of S
for f := uint64(0); f < uint64(1)<<m; f++ {
    if IsFilter(n, Family(f)) {
        out = append(out, Family(f))
    }
}
return out
```

$n = 0, 1, 2, 3, 4$ için $0, 1, 3, 7$ ve $15$ filtre bulur; bu da $2^n - 1$'dir. Testler, yukarıdaki argümanın ispatladığı gibi, her birinin elemanlarının kesişiminin esas filtresi olduğunu kontrol eder. $n = 4$ için tarama $65536$ aileyi test eder. $n = 5$ için yaklaşık $4.3 \times 10^9$ aile vardır ve yukarıdaki argüman her taramadan daha hızlıdır.

::: check chk:club-filters
1. $\omega$'nın alt kümelerinden oluşan şu ailelerden hangileri filtredir? (a) $0$ ve $1$'i içeren kümeler. (b) Sonsuz kümeler. (c) Her çift sayıyı içeren kümeler. (d) Sonlu sayıda çift sayı dışında bütün çift sayıları içeren kümeler.
2. $\{a, b, c\}$ üzerinde $\{\{a, b\}, \{b, c\}\}$ ailesinin ürettiği filtreyi, kümelerin bir listesi olarak yazın.
3. $\omega_1$'in sayılabilir alt kümelerinin idealinin dual filtresi nedir?
:::
