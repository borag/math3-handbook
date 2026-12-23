---
title: Alt problemler ve bellekleme
source: content/D12-algorithms/08-dynamic-programming/01-dyp-subproblems.md
source_hash: "4d135935"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Özyineleme ile Fibonacci sayıları

$F_0 = 0$ ve $F_1 = 1$ olmak üzere $F_n = F_{n-1} + F_{n-2}$ özyinelemesi (@def:fibonacci) hemen bir programa dönüşür. Go fonksiyonu `FibNaive`, $n - 1$ ve $n - 2$ için kendini çağırır. $n$ için yaptığı çağrı sayısına $C(n)$ deyin. O zaman $C(0) = C(1) = 1$ ve $n \ge 2$ için $C(n) = 1 + C(n-1) + C(n-2)$ olur. Böylece $C(n) + 1 = (C(n-1) + 1) + (C(n-2) + 1)$ olur ve $C(n) + 1$, başlangıç değerleri 2 ve 2 olan Fibonacci indirgeme bağıntısını sağlar. Tümevarımla $C(n) = 2F_{n+1} - 1$ bulunur. $n = 6$ için bu, @fig:dyp-opening içindeki 25 çağrıyı verir. $\varphi = (1 + \sqrt 5)/2 \approx 1.618$ olmak üzere $F_{n+1} \ge \varphi^{n-1}$ olduğundan süre üstel olarak büyür.

Çağrılar tekrar eder. $F_n$ için yapılan çağrı $F_{n-2}$ için bir çağrı yapar, onun $F_{n-1}$ için yaptığı çağrı da bir tane daha yapar. Tekrarlanan her çağrı bütün işini yeniden yapar. Oysa yalnızca $n + 1$ farklı çağrı vardır, her $k \le n$ için bir tane.

## Bellekleme

İlk çare özyinelemeyi korur ve bir tablo ekler. Bir çağrı, $F_k$'yi hesaplamadan önce tabloya bakar. $F_k$ tabloda varsa çağrı onu döndürür. Yoksa çağrı $F_k$'yi özyinelemeyle hesaplar ve saklar. Bu tekniğe **bellekleme** (memoization) denir: özyinelemeli bir fonksiyon her çağrının yanıtını saklar ve aynı argümanla yapılan sonraki çağrı yanıtı tabloda bulur. Go fonksiyonu `FibMemo` içinde tablo, her $k$'ye $F_k$'yi karşılık getiren bir sözlüktür (map).

```go file=examples/D12/dynprog/fib.go region=fib-memo
var f func(k int) int
f = func(k int) int {
    if k < 2 {
        return k
    }
    if v, ok := memo[k]; ok { // solved before: look it up
        return v
    }
    memo[k] = f(k-1) + f(k-2)
    return memo[k]
}
```

Artık her $k \le n$ toplama işini bir kez yapar. $k$ için sonraki her çağrının maliyeti, tabloya bir kez bakmaktır. Her $k$'den en çok iki çağrı yapılır, bu yüzden sayılar bir kelimeye sığdığı sürece bütün hesap kelime RAM üzerinde $O(n)$ adım alır. Özyinelemenin yine $n$ düzeyi vardır ve bu, $n$ çerçevelik bir yığıt gerektirir.

İkinci çare özyinelemeyi bırakır. Tabloyu aşağıdan doldurur: önce $F_0$ ve $F_1$, sonra $F_2$ ve böyle devam eder. Her eleman yalnızca tabloda zaten bulunan elemanları kullanır. Fibonacci için yalnızca son iki eleman önemlidir, bu yüzden iki değişken yeter. Go fonksiyonu `FibTable` $O(n)$ adım ve $O(1)$ bellek kullanır.

```go file=examples/D12/dynprog/fib.go region=fib-table
a, b := 0, 1 // F(k) and F(k+1), for k = 0
for k := 0; k < n; k++ {
    a, b = b, a+b
}
return a
```

## Alt problem çizgesi

İki program aynı yapıyı paylaşır. Bir problem, daha küçük problemlerin, yani alt problemlerinin yanıtlarıyla çözülür. Bazı alt problemler ortaktır. Bir tablo her alt problemin yanıtını tutar ve her yanıt bir kez hesaplanır. Bu yönteme **dinamik programlama** (dynamic programming) denir. Bir problemin yanıtı, aynı türden alt problemlerin yanıtları cinsinden yazılır ve bu yanıtların her biri bir kez hesaplanıp bir tabloda saklanır. Bu ad, yöntemi aşamalı karar problemleri için kullanan R. Bellman'dan gelir. “Programlama” burada doğrusal programlamadaki gibi planlama demektir, kod yazmak değil.

::: definition def:dyp-subproblem-graph (Alt problem çizgesi)
Bir indirgeme bağıntısının **alt problem çizgesi** (subproblem graph), her alt problem için bir köşesi olan ve $P$ için yazılan bağıntı $Q$'nun yanıtını doğrudan kullandığında $P$'den $Q$'ya bir yayı bulunan yönlü çizgedir.
:::

::: lean def:dyp-subproblem-graph
:::

Fibonacci özyinelemesinin alt problem çizgesinin köşeleri $0, \dots, n$'dir ve her $k \ge 2$ için $k$'den $k - 1$'e ve $k - 2$'ye giden yayları vardır. @fig:dyp-opening bu çizgeyi $n = 6$ için çağrı ağacının yanında çizer. Ağaç çizgeyi açar: çizgenin kökünden başlayan her yol ağacın bir düğümü olur. Küçük bir çizgenin üstel sayıda yolu olabilir ve düz özyineleme her yolun bedelini öder.

Çizge döngüsüz olmalıdır. Bir $P \to \dots \to P$ döngüsü, $P$'nin yanıtının kendisine bağlı olduğu anlamına gelirdi ve özyineleme durmazdı. Bellekleme, çizgeyi en üstteki problemden başlayan derinlik öncelikli aramanın sırasıyla gezer ve bir alt problem, kullandığı bütün alt problemlerden sonra biter. Aşağıdan doldurma, her alt problemin kullandığı alt problemlerden sonra geldiği bir sıra ister. Bu, ters çevrilmiş çizgenin bir topolojik sırasıdır (@def:gra-topological). Çoğu problemde sıra doğaldır: artan $k$, artan önekler ya da artan aralık uzunlukları.

::: proposition prop:dyp-memo-cost (Bir dinamik programın maliyeti) {lean="none: the statement counts the calls of a recursion with memoization, and this library has no model of memoization yet"}
Bir indirgeme bağıntısının alt problem kümesi $V$ olsun ve her $P \in V$ için, $P$'nin kullandığı yanıtlar bilindikten sonra $P$'nin yanıtı $w(P)$ adımda bulunsun. Her tablo bakışı $O(1)$ adım alıyorsa, bellekleme ve topolojik sırayla aşağıdan doldurma ikisi de $O\bigl(\sum_{P \in V} (1 + w(P))\bigr)$ adım alır.
:::

::: proof
Aşağıdan doldurma her $P$'yi bir kez ziyaret eder ve kullandığı yanıtlar zaten tabloda olduğundan her ziyaret $O(1 + w(P))$ adım alır. Belleklemede, $P$ için bir çağrı ya $P$'yi tabloda bulur ya da onu hesaplar. $P$'yi yalnızca bir kez hesaplar ve bunun maliyeti, yaptığı çağrılar dışında $O(1 + w(P))$ adımdır. Böyle her hesap en çok $w(P)$ çağrı yapar. Bu yüzden yanıtını tabloda bulan çağrıların sayısı en çok $\sum_P w(P)$'dir ve her biri $O(1)$ adıma mal olur.
:::

Genellikle $w(P)$ yaklaşık olarak $P$'nin alt problem çizgesindeki çıkış derecesidir. O zaman yayların kümesi $A$ olmak üzere maliyet, bir çizge aramasında olduğu gibi $O(|V| + |A|)$ olur. Fibonacci için $|V| = n + 1$ ve $|A| = 2n - 2$ olduğundan maliyet $O(n)$'dir.

## Optimal alt yapı

Bu bölümün çoğu problemi en iyi bir çözüm ister: değeri en büyük bir küme, ağırlığı en küçük bir yol, en kısa bir tur. En iyi değer için bir indirgeme bağıntısı, problemin bir özelliğini gerektirir. Bir problemin optimal bir çözümü alt problemlerin optimal çözümlerinden oluşuyorsa, problemin **optimal alt yapı** (optimal substructure) özelliği olduğu söylenir. O zaman bir problemin en iyi değeri, ilk ya da son adımın birkaç seçeneğinden gelir. Bu değer, bu seçenekler üzerinden, adımın maliyeti ile geriye kalan alt problemin en iyi değerinin toplamının en iyisidir.

Aşağıdaki her kısım aynı planı izler.

1. Alt problemleri tanımlayın, genellikle bir önek uzunluğu ya da bir indis aralığı gibi birkaç tam sayıyla.
2. İndirgeme bağıntısını yazın ve onu optimal alt yapıyla ve bir çözümün bir parçasını değiştirerek ispatlayın.
3. Tabloyu, her elemanın yalnızca önceki elemanları kullandığı bir sırayla doldurun.
4. Yalnızca değeri değil, bir çözümü de bulmak için tabloda geriye doğru yürüyün.
5. Maliyeti @prop:dyp-memo-cost ile sınırlayın.

@sec:dyp-shortest-paths optimal alt yapıya optimallik ilkesi adıyla geri döner. Ayrıca bu özelliğin sağlanmadığı, dolayısıyla bu biçimde bir indirgeme bağıntısının bulunmadığı bir problem de verir.

::: check chk:dyp-subproblems
1. `FibNaive` $n = 10$ için kaç çağrı yapar ve `FibTable` kaç toplama yapar?
2. $T_n = T_{n-1} + T_{n-2} + T_{n-3}$ indirgeme bağıntısının alt problem çizgesini $n = 5$ için çizin. Kaç yayı var?
3. Binom katsayıları $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ eşitliğini sağlar. $\binom{n}{k}$ için alt problemler nelerdir ve tablo kaç adım alır?
:::
