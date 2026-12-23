---
title: Ayrık küme problemi
source: content/D12-algorithms/05-union-find/01-dsu-problem.md
source_hash: "4351cb1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kruskal algoritması (@alg:kruskal), bir çizgenin ayrıtlarını ağırlıklarının sırasına göre alır. Her ayrıt için tek bir soru sorar: iki uç, şimdiye kadar kurulan ormanın aynı bileşeninde mi yer alıyor? Ayrıtlar eklenir ve hiçbir zaman çıkarılmaz, bu yüzden bileşenler yalnızca büyür. Her ayrıt için ormanı taramak $O(n)$ adıma mal olur ve bu durumda $m$ ayrıt $O(mn)$ adıma mal olur. Bu bölüm soruyu, pratikte sabit sayılabilecek bir amortize sürede yanıtlar.

## Ayrık kümeler üzerindeki işlemler

::: definition def:dsu-disjoint-sets (Ayrık küme yapısı)
Bir **ayrık küme yapısı** (disjoint-set structure), ayrık kümelerden oluşan bir aileyi tutar. Her kümenin bir elemanı onun temsilcisidir. Yapının üç işlemi vardır:

1. $\mathrm{MakeSet}(x)$, henüz hiçbir kümede olmayan bir $x$ elemanı için yeni $\{x\}$ kümesini ekler;
2. $\mathrm{Find}(x)$, $x$'i içeren kümenin temsilcisini döndürür;
3. $\mathrm{Union}(x, y)$, $x$ ve $y$'nin kümeleri farklıysa bunların yerine birleşimlerini koyar ve birleşime bir temsilci verir.
:::

::: lean def:dsu-disjoint-sets
:::

Ayrık küme yapısına birleştir-bul yapısı da denir. İki Find arasına hiçbir Union girmediği sürece, iki $x$ ve $y$ elemanı ancak ve ancak $\mathrm{Find}(x) = \mathrm{Find}(y)$ ise aynı kümededir. Bu bölümde $n$, MakeSet işlemlerinin sayısıdır ve $m$, bütün işlemlerin sayısıdır; yani $m \geq n$. Kümeler, $n$ elemanın bir bölüntüsünün blokları olur ve bölüntü yalnızca kabalaşır.

Problemin birçok kullanım alanı vardır:

- Kruskal algoritmasında kümeler, ormanın bileşenlerinin köşe kümeleridir. $\mathrm{Find}(u) \neq \mathrm{Find}(v)$ olduğunda $uv$ ayrıtı alınır ve sonra $\mathrm{Union}(u, v)$ iki bileşeni birleştirir.
- Ayrıtları tek tek gelen bir çizgenin bileşenleri yalnızca büyür. Yapı, her an iki köşenin bir yolla bağlı olup olmadığını söyler.
- Bir derleyici, “bu iki ad aynı değişkendir” diyen ifadeleri okur. Adların sınıfları kümelerdir ve her ifade bir birleştirmedir [@galler1964].

## Bağlı listeler

En basit yapı her kümeyi elemanlarının bir listesi olarak tutar ve her eleman kümesinin adını saklar. Ad, temsilcidir. Bu durumda $\mathrm{Find}(x)$, $x$'in adını tek adımda okur. $\mathrm{Union}$ ise iki listeden birinin her elemanının adını değiştirmek zorundadır. Zaman kazandıran kural, kısa listenin yeniden adlandırılmasıdır.

```go file=examples/D12/unionfind/lists.go region=lists
a, b := l.name[x], l.name[y]
if a == b {
    return false
}
if len(l.members[a]) < len(l.members[b]) { // relabel the smaller list
    a, b = b, a
}
for _, z := range l.members[b] {
    l.name[z] = a
    l.Relabels++
}
l.members[a] = append(l.members[a], l.members[b]...)
l.members[b] = nil
```

::: proposition prop:dsu-lists (Kısa listesi yeniden adlandırılan listeler) {lean="none: this library has not stated the linked lists with the smaller list relabelled as a program with a count of its steps"}
Bağlı listelerle ve kısa listenin yeniden adlandırılması kuralıyla, $n$ MakeSet işlemi içeren $m$ işlemlik bir dizi $O(m + n \log n)$ adıma mal olur.
:::

::: proof
Bir MakeSet ve bir bulma işlemi, her biri $O(1)$ adıma mal olur. Bir birleştirme, $O(1)$ adım artı yeniden adlandırdığı her eleman için bir adıma mal olur. Bir $x$ elemanını izleyin. $x$ yeniden adlandırıldığında listesi kısa olandır, bu yüzden birleştirmeden sonra $x$'in listesi öncekinin en az iki katı uzunluktadır. Bir listenin en çok $n$ elemanı vardır, bu yüzden $x$ en çok $\log_2 n$ kez yeniden adlandırılır. Böylece bütün birleştirmeler birlikte en çok $n \log_2 n$ elemanı yeniden adlandırır.
:::

Sınır bu yapı için keskindir. $n = 2^k$ tane tek elemanlı kümeyle başlayın, bunları ikişer ikişer, sonra ikilileri ikişer ikişer birleştirin ve böyle sürdürün; bir turnuvadaki gibi. $k$ turun her biri $n/2$ elemanı yeniden adlandırır, bu yüzden $n - 1$ birleştirme, $\frac{n}{2} \log_2 n$ elemanı yeniden adlandırır. Bölümün geri kalanı listelerin yerine ağaçları koyar; ağaçlarda birleştirme ucuzdur ve işi bulma yapar.

::: check chk:dsu-problem
1. $\{1\}, \dots, \{6\}$ kümelerinden başlayın ve $\mathrm{Union}(1, 2)$, $\mathrm{Union}(3, 4)$, $\mathrm{Union}(2, 4)$ ve $\mathrm{Union}(5, 6)$ işlemlerini yapın. Hangi kümeler kalır?
2. @prop:dsu-lists içindeki listelerde, 1. sorudaki birleştirmeler kaç yeniden adlandırma yapar?
3. Kruskal algoritmasının hangi soruları bulma, hangi adımları birleştirmedir?
:::
