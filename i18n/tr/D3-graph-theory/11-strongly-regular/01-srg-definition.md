---
title: Güçlü düzenli çizgeler
source: content/D3-graph-theory/11-strongly-regular/01-srg-definition.md
source_hash: "db22c52d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir düzenli çizgede her köşenin komşu sayısı aynıdır. Güçlü düzenli bir çizge daha fazlasını ister: aynı türden her köşe çiftinin ortak komşu sayısı aynıdır.

::: definition def:srg-strongly-regular (Güçlü düzenli çizge)
$G$, $n$ köşeli, ne tam çizge ne de ayrıtsız olan bir çizge olsun. Aşağıdaki koşullar sağlanıyorsa $G$ çizgesine $(n, k, a, c)$ parametreli bir **güçlü düzenli çizge** (strongly regular graph) denir:

1. her köşenin derecesi $k$'dır;
2. komşu olan her iki köşenin tam $a$ ortak komşusu vardır;
3. komşu olmayan, birbirinden farklı her iki köşenin tam $c$ ortak komşusu vardır.
:::

::: lean def:srg-strongly-regular
:::

$K_n$ çizgesini ve tümleyenini hariç tutarız, çünkü bunlar için $a$ ile $c$ değerlerinden biri anlamsızdır.

## Örnekler

$C_5$ döngü çizgesi $(5, 2, 0, 1)$ parametreleriyle güçlü düzenlidir. Komşu iki köşenin ortak komşusu yoktur. Komşu olmayan iki köşenin ortak komşusu ise aralarındaki köşe ortak komşudur.

Petersen çizgesinin köşeleri $\{1, \dots, 5\}$ kümesinin 2 elemanlı alt kümeleridir ve ayrık alt kümeler komşudur (@def:graph-petersen). Ayrık iki $A$ ve $B$ alt kümesi beş elemandan dördünü örter, bu yüzden ikisiyle de ayrık olan bir 2 elemanlı alt küme yoktur. Bir ortak elemanı olan $A$ ve $B$ alt kümeleri üç elemanı örter ve kalan iki eleman, ikisiyle de ayrık olan tek 2 elemanlı alt kümeyi oluşturur. Demek ki Petersen çizgesinin parametreleri $(10, 3, 0, 1)$'dir.

$m \times m$ tahtasının $m^2$ karesini köşe kabul eden ve aynı satırda ya da aynı sütunda olan iki kareyi komşu yapan çizgeye bu tahtanın **kale çizgesi** (rook's graph) denir. Yani bir kale ayrıtlar boyunca hareket eder. Her karenin $2(m - 1)$ komşusu vardır. Aynı satırdaki iki karenin ortak komşuları, satırın geri kalan $m - 2$ karesidir. $i \ne i'$ ve $j \ne j'$ olmak üzere $(i, j)$ ve $(i', j')$ karelerinin iki ortak komşusu vardır: $(i, j')$ ve $(i', j)$. Böylece parametreler $(m^2, 2(m - 1), m - 2, 2)$ olur.

$m \ge 4$ için $K_m$ çizgesinin ayrıt çizgesine (@def:ecol-line-graph) **üçgensel çizge** (triangular graph) denir ve $T(m)$ ile gösterilir. Köşeleri $\{1, \dots, m\}$ kümesinin 2 elemanlı alt kümeleridir ve iki alt küme kesiştiğinde komşudur. $\{i, j\}$ alt kümesi $2(m - 2)$ başka alt kümeyle kesişir. Komşu $\{i, j\}$ ve $\{i, l\}$ köşelerinin ortak komşuları $\{j, l\}$ ve $x \notin \{i, j, l\}$ koşulunu sağlayan $m - 3$ elemanın her biri için $\{i, x\}$ alt kümeleridir. Ayrık $\{i, j\}$ ve $\{l, x\}$ alt kümelerinin dört ortak komşusu vardır: $\{i, l\}$, $\{i, x\}$, $\{j, l\}$ ve $\{j, x\}$. Böylece $T(m)$ çizgesinin parametreleri $(m(m - 1)/2, 2(m - 2), m - 2, 4)$'tür. $T(5)$ çizgesinde iki alt küme ancak ve ancak Petersen çizgesinde komşu değilse kesişir, bu yüzden $T(5)$, Petersen çizgesinin tümleyenidir. @fig:srg-examples içindeki resim bu çizgelerden üçünü gösteriyor.

::: figure fig:srg-examples {fig=d3-srg-examples width=0.9}
Üç güçlü düzenli çizge ve parametreleri. Solda: $C_5$ döngü çizgesi, $(5, 2, 0, 1)$. Ortada: $3 \times 3$ tahtasının kale çizgesi, $(9, 4, 1, 2)$. Sağda: $T(5)$ üçgensel çizgesi, $(10, 6, 3, 4)$; $ij$ köşesi $\{i, j\}$ alt kümesine karşılık gelir.
:::

Clebsch çizgesinin köşeleri uzunluğu 4 olan 16 ikili kelimedir ve iki kelime tek bir yerde ya da dört yerin hepsinde farklıysa komşudur. Parametreleri $(16, 5, 0, 2)$'dir (@exr:srg-clebsch). İki aile dejenere bir biçimde güçlü düzenlidir. $r \ge 2$ olmak üzere $K_r$ çizgesinin iki ya da daha fazla kopyasının ayrık birleşiminde $c = 0$ olur. Bunun tümleyeni olan tam çok parçalı çizgede ise $c = k$ olur (@exr:srg-disconnected).

## Tümleyen ve parametre bağıntısı

::: proposition prop:srg-complement (Tümleyen)
$(n, k, a, c)$ parametreli bir güçlü düzenli çizgenin tümleyeni, $(n, n - k - 1, n - 2k + c - 2, n - 2k + a)$ parametreleriyle güçlü düzenlidir.
:::

::: proof
$\bar G$ tümleyeni $(n - k - 1)$-düzenlidir ve ne tam çizgedir ne de ayrıtsızdır. $u$ ve $v$ birbirinden farklı olsun. $u$ ile $v$'nin $\bar G$ içindeki bir ortak komşusu, $u$ ve $v$'den farklı olup $N(u) \cup N(v)$ kümesinin dışında kalan bir köşedir. $u$ ve $v$, $\bar G$ içinde komşuysa $N(u) \cup N(v)$ kümesinin $2k - c$ elemanı vardır, bunların hiçbiri $u$ ya da $v$ değildir ve $n - 2 - (2k - c)$ köşe kalır. $u$ ve $v$, $G$ içinde komşuysa $N(u) \cup N(v)$ kümesinin $2k - a$ elemanı vardır, bunlardan ikisi $u$ ve $v$'dir ve $n - 2 - (2k - a - 2)$ köşe kalır.
:::

::: lean prop:srg-complement
:::

Petersen çizgesinden, olması gerektiği gibi, $T(5)$ çizgesinin parametreleri olan $(10, 6, 3, 4)$ elde edilir. Dört parametre birbirinden bağımsız değildir.

::: theorem thm:srg-parameter-relation (Parametre bağıntısı)
$(n, k, a, c)$ parametreli bir güçlü düzenli çizge şu eşitliği sağlar:
$$ k(k - a - 1) = (n - k - 1)c . $$ {#eq:srg-relation}
:::

::: proof
Bir $v$ köşesi seçin. $N$ onun $k$ komşusunun kümesi, $M$ ise $v$'ye komşu olmayan öbür $n - k - 1$ köşenin kümesi olsun. $N$ ile $M$ arasındaki ayrıtları iki yolla sayarız (@fig:srg-double-count). Bir $w \in N$ köşesinin $k$ komşusu vardır: $v$; $N$ içinde $a$ köşe, çünkü bunlar $v$ ile $w$'nin ortak komşularıdır; kalan $k - a - 1$ komşu da $M$ içindedir. Bir $x \in M$ köşesinin $N$ içinde tam $c$ komşusu vardır: bunlar $v$ ile $x$'in ortak komşularıdır. Böylece ayrıt sayısı $k(k - a - 1) = (n - k - 1)c$ olur.
:::

::: lean thm:srg-parameter-relation
:::

::: figure fig:srg-double-count {fig=d3-srg-double-count width=0.55}
Petersen çizgesi için @thm:srg-parameter-relation ispatındaki çift sayım. $v$'nin $k = 3$ komşusunun her birinden aşağıdaki öbür altı köşeye $k - a - 1 = 2$ ayrıt iner, bu altı köşenin her birinden de yukarıya $c = 1$ ayrıt çıkar. Yani $3 \cdot 2 = 6 \cdot 1$.
:::

Böylece $c > 0$ olduğunda $n = 1 + k + k(k - a - 1)/c$ olur ve üç parametre dördüncüyü belirler.

## Bir test

`examples/D3/srg` içindeki `Parameters` fonksiyonu bir çizgenin güçlü düzenli olup olmadığını test eder. Her köşe çiftinin ortak komşularını sayar ve her türden ilk sayımı saklar:

```go file=examples/D3/srg/srg.go region=parameters
for u := 0; u < n; u++ {
    if g.Degree(u) != p.K {
        return p, false
    }
    for v := u + 1; v < n; v++ {
        common := 0
        for w := 0; w < n; w++ {
            common += m[u][w] * m[v][w]
        }
        x := &p.C // the slot for this pair: a if u and v are adjacent, c if not
        if m[u][v] == 1 {
            x = &p.A
        }
        if *x >= 0 && *x != common {
            return p, false
        }
        *x = common
    }
}
```

Bu, $n^3$ ile orantılı zaman alır. Testler fonksiyonu bu kısmın örnekleri üzerinde ve tümleyenleri üzerinde çalıştırıp sonucu @prop:srg-complement ile karşılaştırır.

::: check chk:srg-definition
1. $K_{3,3}$ güçlü düzenli mi? Öyleyse parametrelerini bulun.
2. $C_5$ çizgesinin tümleyeninin parametrelerini bulun. Bu hangi çizgedir?
3. Bir güçlü düzenli çizgede $k = 4$, $a = 1$ ve $c = 2$ ise $n$ değerini bulun.
:::
