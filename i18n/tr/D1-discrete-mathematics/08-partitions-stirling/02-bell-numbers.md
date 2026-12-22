---
title: Bell sayıları
source: content/D1-discrete-mathematics/08-partitions-stirling/02-bell-numbers.md
source_hash: "c34eb7cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki dört arkadaş toplam 15 farklı biçimde oturabilir. Bu sayı, 4 elemanlı bir kümenin, blok sayısı kaç olursa olsun, bütün bölüntülerini sayar.

::: definition def:bell-number (Bell sayısı)
Bir $n \ge 0$ tam sayısı için $[n]$ kümesinin bölüntülerinin sayısına **Bell sayısı** (Bell number) denir ve bu sayı $B_n$ ile gösterilir. Toplama ilkesi gereğince şu eşitlik geçerlidir:
$$ B_n = \sum_{k=0}^{n} S(n, k) . $$
:::

::: lean def:bell-number
:::

@fig:ptn-stirling-triangle içindeki satır toplamları şunu verir:
$$ B_0, B_1, \dots, B_{10} = 1, 1, 2, 5, 15, 52, 203, 877, 4140, 21147, 115975 . $$
$B_3 = 5$ değeri, F1 Bölüm 6'daki sayımdır (@ex:rel-partitions-small). @thm:equivalence-partition gereğince $B_n$, aynı zamanda $n$ elemanlı bir küme üzerindeki denklik bağıntılarının sayısıdır.

::: example ex:ptn-rhymes (Kafiye düzenleri)
Bir şiirin dört dizesi var. Kafiye düzeni, $abab$ ya da $aabb$ gibi, hangi dizelerin hangileriyle kafiyeli olduğunu söyler. Kafiyeli olmak dizeler üzerinde bir denklik bağıntısıdır, bu yüzden bir kafiye düzeni $[4]$ kümesinin bir bölüntüsüdür: $abab$, $13|24$ bölüntüsüdür, $aabb$ ise $12|34$ bölüntüsüdür. Dört dize için $B_4 = 15$, on dört dizelik bir sone için ise $B_{14} = 190\,899\,322$ kafiye düzeni vardır.
:::

## Bir indirgeme bağıntısı

Bell sayılarının, ağırlık olarak binom katsayılarını kullanan kendilerine özgü bir indirgeme bağıntısı vardır.

::: proposition prop:ptn-bell-recurrence ($B_n$ için indirgeme bağıntısı)
Her $n \ge 0$ için şu eşitlik geçerlidir:
$$ B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k . $$ {#eq:ptn-bell-rule}
:::

::: proof
$[n + 1]$ kümesinin bölüntülerini, $n + 1$ elemanını içeren $T$ bloğuna göre ayırın. $T \setminus \{n + 1\}$ kümesinin $n - k$ elemanı olsun. Bu elemanları $[n]$ içinden seçmenin $\binom{n}{n-k} = \binom{n}{k}$ yolu vardır. Diğer bloklar, $[n]$ kümesinin geri kalan $k$ elemanının bir bölüntüsünü oluşturur ve bunların sayısı $B_k$'dir. Böylece çarpma ilkesi her $k$ için $\binom{n}{k} B_k$ bölüntü verir ve toplama ilkesi bunları toplar.
:::

::: lean prop:ptn-bell-recurrence
:::

Örneğin, $B_5 = \binom{4}{0} \cdot 1 + \binom{4}{1} \cdot 1 + \binom{4}{2} \cdot 2 + \binom{4}{3} \cdot 5 + \binom{4}{4} \cdot 15 = 1 + 4 + 12 + 20 + 15 = 52$. Bölüm 7, aynı kuralı Bell sayılarının üstel üreteç fonksiyonundan bulmuştu (@exr:gf-bell-egf).

## Bell üçgeni

İndirgeme bağıntısı, her yeni sayı için Pascal üçgeninin bir satırına ihtiyaç duyar. C. S. Peirce'ün 1880'de bulduğu bir üçgen ise yalnızca toplamalara ihtiyaç duyar. Bu üçgene çoğu kez Bell üçgeni denir. Satırları iki kuralla kurulur:

1. 0 numaralı satır yalnızca 1 sayısından oluşur ve sonraki her satır, üstündeki satırın son sayısıyla başlar;
2. bir satırın sonraki her elemanı, solundaki eleman ile o elemanın üstündeki elemanın toplamıdır.

$0 \le k \le n$ için $n$. satırın $k$ numaralı elemanına $A(n, k)$ deyin. Kurallar şunu söyler: $A(0, 0) = 1$, $n \ge 1$ için $A(n, 0) = A(n - 1, n - 1)$ ve $1 \le k \le n$ için $A(n, k) = A(n, k - 1) + A(n - 1, k - 1)$. @fig:ptn-bell-triangle içindeki resim 0 ile 6 arasındaki satırları gösterir.

::: figure fig:ptn-bell-triangle {fig=d1-bell-triangle width=0.8}
Bell üçgeni, 0 ile 6 arasındaki satırlar. Her satır, üstündeki satırın son elemanıyla başlar ve sonraki her eleman, solundaki eleman ile o elemanın üstündeki elemanın toplamıdır, örneğin $37 = 27 + 10$. Boyalı ilk sütun $B_0, \dots, B_6$ Bell sayılarını içerir ve $n$. satırın son elemanı $B_{n+1}$'dir.
:::

::: proposition prop:ptn-bell-triangle (Bell üçgeni)
$0 \le k \le n$ için şu eşitlik geçerlidir:
$$ A(n, k) = \sum_{j=0}^{k} \binom{k}{j} B_{n-k+j} . $$
Özel olarak $A(n, 0) = B_n$ ve $A(n, n) = B_{n+1}$.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun ve formülün $n - 1$. satır için geçerli olduğunu varsayın. O zaman @eq:ptn-bell-rule gereğince $A(n, 0) = A(n - 1, n - 1) = \sum_j \binom{n-1}{j} B_j = B_n$ olur. Bu, $k = 0$ için formüldür.

Şimdi $1 \le k \le n$ olsun ve formülün $A(n, k - 1)$ için geçerli olduğunu varsayalım. Üçgenin kuralı ve iki formül gereğince şunu buluruz:
$$ A(n, k) = \sum_{j} \binom{k-1}{j} B_{n-k+1+j} + \sum_{j} \binom{k-1}{j} B_{n-k+j} = \sum_{j} \Bigl( \binom{k-1}{j-1} + \binom{k-1}{j} \Bigr) B_{n-k+j} , $$
burada birinci toplamda $j$ yerine $j - 1$ yazıldı. Pascal kuralı (@eq:bin-pascal-rule) parantezi $\binom{k}{j}$ yapar. Bu, formülü $k$ için ispatlar. $k = n$ için yine @eq:ptn-bell-rule gereğince $A(n, n) = \sum_j \binom{n}{j} B_j = B_{n+1}$ elde edilir.
:::

::: lean prop:ptn-bell-triangle
:::

Üçgen, $B_0, \dots, B_n$ için yaklaşık $n^2/2$ toplama ister ve aynı anda yalnızca bir satırı tutar. Bell sayıları hızla büyür: $B_{25}$ hâlâ 64 bite sığar ama $B_{26}$ sığmaz. `examples/D1/stirling` içindeki Go sürümü, `math/big` paketinin büyük tam sayılarını kullanır:

```go file=examples/D1/stirling/stirling.go region=triangle
B := []*big.Int{big.NewInt(1)}
row := []*big.Int{big.NewInt(1)}
for len(B) <= n {
    next := []*big.Int{row[len(row)-1]}
    for _, a := range row {
        next = append(next, new(big.Int).Add(next[len(next)-1], a))
    }
    B = append(B, next[0])
    row = next
}
return B
```

Paketteki test, üçgenin sayılarını $n = 100$'e kadar Stirling sayılarının satır toplamlarıyla karşılaştırır ve örnek, $2^{64}$'ü aşan ilk Bell sayısını yazdırır:

```text
26 4638590332229999353 49631246523618756274
846749014511809332450147
```
İlk satır $n = 26$, $B_{25}$ ve $B_{26}$ değerlerini verir, ikinci satır ise $B_{30}$ değerini verir.

::: check chk:ptn-bell
1. @fig:ptn-bell-triangle içindeki 6. satırdan Bell üçgeninin 7. satırını hesaplayın ve $B_7$ ile $B_8$ değerlerini okuyun.
2. 5 elemanlı bir kümenin kaç denklik bağıntısı vardır?
3. $[4]$ kümesinin 15 bölüntüsünden kaçında 1 ve 4 aynı blokta bulunur?
:::
