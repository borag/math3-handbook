---
title: Yok etme ağacı
source: content/C3-numerical-linear-algebra/08-sparse-direct/04-spm-etree.md
source_hash: "7b2a51a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, $L$ matrisinin tam satırlarının ve sütunlarının desenini hızlı bulmak ve işin sırasını belirlemek ister. İkisi de tek bir ağaçtan gelir.

::: definition def:spm-elimination-tree (Yok etme ağacı)
$A = LL^{\mathsf T}$ olsun. Köşegenin altında sıfır olmayan bir elemanı bulunan her $j$ sütunu için $j$'nin ebeveyni şudur:

$$\operatorname{parent}(j) = \min \{ i > j : l_{ij} \ne 0 \}.$$

Köşegenin altında sıfır olmayan elemanı bulunmayan bir sütun köktür. $A$'nın **yok etme ağacı** (elimination tree), $1, \dots, n$ köşeleri üzerinde, her $j$'den ebeveynine bir ayrıt bulunan çizgedir.
:::

::: lean def:spm-elimination-tree
:::

$\operatorname{parent}(j) > j$ olduğu için yok etme ağacı bir ormandır. $G(A)$ bağlantılı ise $j < n$ köşesinden $n$ köşesine bir yol alın. Bu yol üzerindeki, $i > j$ koşulunu sağlayan ilk $i$ köşesi, $j$'den $i$'ye bir dolgu yolu verir. Bu yüzden $j$'nin bir ebeveyni vardır ve ağacın kökü $n$'dir. $j$'den köke giden yoldaki köşeler, $j$ dahil, $j$'nin atalarıdır.

Örnek: @fig:spm-etree içindeki resim, $3 \times 3$ boyutlu ızgaranın ağaçlarını iki sıralamada gösterir. (b) resminde $1, \dots, 8$ köşelerinin ebeveynleri $3, 3, 7, 6, 6, 7, 8, 9$'dur.

::: figure fig:spm-etree {fig=c3-spm-etree width=0.95}
$3 \times 3$ ızgaranın iki sıralamadaki yok etme ağaçları. (a) Doğal sıralamada ağaç $1, 2, \dots, 9$ yoludur ve $L$'nin 29 sıfır olmayan elemanı vardır. (b) İç içe bölme sıralamasında orta sütun en sona gelir (yukarıdan 7, 8, 9), iki yanın orta noktaları 3 ve 6'dan sonra. Ağacın 9 yerine 5 düzeyi vardır ve $L$'nin 26 sıfır olmayan elemanı vardır.
:::

## Satırların yapısı

::: lemma lem:spm-etree-climb (Ağaçta tırmanmak) {lean="none: the statement is about the structure of L with no cancellation, the assumption of thm:spm-fill-path, which the text leaves informal"}
$i > j$ ve $l_{ij} \ne 0$ olsun, $p = \operatorname{parent}(j)$ olsun. O zaman $p \le i$ olur ve $p < i$ ise $l_{ip} \ne 0$ olur.
:::

::: proof
Ebeveynin tanımından $p \le i$ çıkar. $p < i$ olsun. $i$ ve $p$ ikisi de $G_{j-1}$ içinde $j$'nin komşusudur, bu yüzden $j$ adımı onları birleştirir. $j + 1, \dots, p - 1$ adımları $i$ ile $p$ arasındaki ayrıtı silmez. Böylece $\{i, p\}$, $G_{p-1}$ çizgesinin bir ayrıtıdır, yani $l_{ip} \ne 0$ olur.
:::

::: corollary cor:spm-etree-ancestor (Sıfır olmayan elemanlar yukarı giden yoldadır) {lean="none: it follows from lem:spm-etree-climb, which is also not stated"}
$i > j$ için $l_{ij} \ne 0$ ise $i$, $j$'nin atasıdır.
:::

::: proof
$p_0 = j$ ve $p_{s+1} = \operatorname{parent}(p_s)$ olsun. @lem:spm-etree-climb gereğince, $p_s < i$ olduğu sürece $l_{i p_s} \ne 0$ ve $p_{s+1} \le i$ olur. $p_s$ sayıları artar ve en çok $i$ kadar kalır, bu yüzden $i$'ye ulaşırlar.
:::

::: theorem thm:spm-etree-rows (L'nin satırları alt ağaçlardır) {lean="none: the proof uses the fill path theorem and the climbing lemma, thm:spm-fill-path and lem:spm-etree-climb, which are also not stated"}
$i$ bir satır olsun. $l_{ij} \ne 0$ olan $j \le i$ sütunları, $i$ ile $a_{ik} \ne 0$ olan her $k < i$ köşesinden $i$'ye yok etme ağacında giden yollardaki köşelerdir. Bunlar kökü $i$ olan bir alt ağaç oluşturur.
:::

::: proof
$k < i$ için $a_{ik} \ne 0$ olsun. O zaman $l_{ik} \ne 0$ olur ve @cor:spm-etree-ancestor gereğince $i$, $k$'nin atasıdır. @lem:spm-etree-climb, $k$'ya, onun ebeveynine ve böyle devam ederek uygulanırsa, $i$ satırının $k$'dan $i$'ye giden yoldaki her sütunda sıfır olmayan bir elemanı olduğu görülür.

Şimdi $G(A)$ içinde $k = w_0, w_1, \dots, w_r = j$ biçiminde, $s < r$ için $w_s < j$ olan bir yol bulunsun. $r$ üzerinden tümevarımla $j$'nin $k$'nın atası olduğunu gösteririz. $r = 1$ için $l_{jk} \ne 0$ olur ve @cor:spm-etree-ancestor uygulanır. $r \ge 2$ için $m$, $w_0, \dots, w_{r-1}$ içindeki en büyük olsun. $m$'den $j$'ye giden kısım bir dolgu yoludur, bu yüzden $j$, $m$'nin atasıdır. $m \ne k$ ise $k$'dan $m$'ye giden kısım aynı türden daha kısa bir yoldur, bu yüzden $m$, $k$'nın atasıdır.

Şimdi $j < i$ için $l_{ij} \ne 0$ olsun. @thm:spm-fill-path gereğince, $s < t$ için $v_s < j$ olan bir $i, v_1, \dots, v_t = j$ yolu vardır. O zaman $k = v_1$ için $a_{ik} \ne 0$ olur ve yukarıdaki adım gereğince $j$, $k$'nın atasıdır. Ayrıca $i$, $j$'nin atasıdır. Böylece $j$, $k$'dan $i$'ye giden yolun üzerindedir.
:::

Bu kümeye $i$'nin satır alt ağacı diyoruz. Onu bulmak için, $a_{ik} \ne 0$ olan her $k$'dan başlayıp $i$'ye ya da işaretli bir köşeye ulaşana kadar ağaçta tırmanın. Örnek: @fig:spm-etree içindeki (b) resminde $A$'nın 9. satırının sıfır olmayan elemanları 2, 5 ve 8. sütunlardadır. $2, 3, 7, 8, 9$ ve $5, 6, 7, 8, 9$ yolları $L$'nin 9. satırına 7 sıfır olmayan eleman verir.

## Ağacı bulmak

Liu'nun algoritması ağacı $A$'nın deseninden satır satır bulur [@liu1990]. İlk $i - 1$ köşenin ağacı, $A$'nın ağacının bir parçasıdır. @thm:spm-etree-rows gereğince, $i$'nin bir $k < i$ komşusundan başlayan yol bu ormanda kendi ağacının köküne kadar çıkar ve bu kök $i$'yi ebeveyn olarak alır. Kısayollardan oluşan ikinci bir `anc` dizisi tırmanışları kısa tutar.

::: algorithm alg:spm-etree (Yok etme ağacı, yol sıkıştırmalı Liu algoritması)
1. $i = 1, \dots, n$ için
2. | $\mathrm{parent}(i) \leftarrow 0$, $\mathrm{anc}(i) \leftarrow 0$
3. | $a_{ik} \ne 0$ olan her $k < i$ için
4. | | $r \leftarrow k$
5. | | $r \ne 0$ ve $r < i$ olduğu sürece
6. | | | $t \leftarrow \mathrm{anc}(r)$, $\mathrm{anc}(r) \leftarrow i$
7. | | | $t = 0$ ise $\mathrm{parent}(r) \leftarrow i$
8. | | | $r \leftarrow t$
:::

Burada 0 “yok” demektir. Programda köşeler 0'dan başlayarak sayılır ve $-1$ “yok” demektir.

```go file=examples/C3/sparse/sparse.go region=etree
for i := 0; i < n; i++ {
    parent[i], anc[i] = -1, -1
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        for r := A.Col[p]; r != -1 && r < i; {
            next := anc[r]
            anc[r] = i
            if next == -1 {
                parent[r] = i
            }
            r = next
        }
    }
}
```

Süre $O(\operatorname{nnz}(A) \log n)$'dir ve uygulamada $\operatorname{nnz}(A)$'ya yakındır [@liu1990].

## Sembolik ayrışım

Seyrek bir Cholesky programı iki aşamada çalışır. **Sembolik ayrışım** (symbolic factorization), $L$'nin yapısını $A$'nın deseninden bulur ve belleği ayırır. Sayısal ayrışım ise değerleri hesaplar. Aynı desene sahip çok sayıda sistem için sembolik aşama bir kez çalışır.

::: proposition prop:spm-symbolic (Sütunlar çocuklardan gelir) {lean="none: the structure of L is the symbolic structure with no cancellation, which the text leaves informal, and the count of operations has no model in Lean"}
Her $j$ sütunu için, $L$'nin $j$ sütununun köşegen altındaki yapısı şu kümedir:

$$\{ i > j : a_{ij} \ne 0 \} \cup \bigcup_{c :\, \operatorname{parent}(c) = j} \{ i > j : l_{ic} \ne 0 \}.$$

Böylece $L$'nin yapısı $O(\operatorname{nnz}(A) + \operatorname{nnz}(L))$ işlemle bulunabilir.
:::

::: proof
$c$, $j$'nin çocuğuysa ve $i > j$ için $l_{ic} \ne 0$ ise @lem:spm-etree-climb $l_{ij} \ne 0$ verir. Tersine, $i > j$ için $l_{ij} \ne 0$ ve $a_{ij} = 0$ olsun. @thm:spm-etree-rows gereğince $j$, $a_{ik} \ne 0$ olan bir $k \ne j$ köşesinden $i$'ye giden yolun üzerindedir. Bu yolda $j$'den önceki köşe, $l_{ic} \ne 0$ olan bir $c$ çocuğudur. Her çocuğun listesi, ebeveyni tarafından bir kez okunur.
:::

::: algorithm alg:spm-symbolic (Ayrışım çarpanının sütun sayıları)
1. yok etme ağacını @alg:spm-etree ile bulun
2. $j = 1, \dots, n$ için
3. | $S_j \leftarrow \{ i > j : a_{ij} \ne 0 \}$
4. | $j$'nin her $c$ çocuğu için: $S_j \leftarrow S_j \cup (S_c \setminus \{j\})$ ve $S_c$'yi serbest bırakın
5. | $c_j \leftarrow \lvert S_j \rvert + 1$
:::

Daha hızlı yöntemler sayıları $\operatorname{nnz}(A)$'ya yakın sürede bulur [@davis2006, Bölüm 4].

## Bir çizelge olarak ağaç

$L$'nin $j$ sütunu yalnızca $l_{jt} \ne 0$ olan $t < j$ sütunlarına ihtiyaç duyar. Bunlar $j$'nin torunlarıdır. Bu yüzden ayrık alt ağaçlar aynı anda hesaplanabilir ve ağacın yüksekliği paralel adımların sayısını sınırlar. $30 \times 30$ ızgarada doğal sıralama ve ters Cuthill-McKee sıralaması 900 düzeyli bir yol verir. En küçük derece sıralaması 109 düzey, iç içe bölme 82 düzey verir.

## Yukarı bakan Cholesky

Mertebesi $k$ olan baş bloğu şöyle yazın:

$$\begin{pmatrix} A_{11} & a_{12} \\ a_{12}^{\mathsf T} & a_{kk} \end{pmatrix} = \begin{pmatrix} L_{11} & 0 \\ \ell_{12}^{\mathsf T} & l_{kk} \end{pmatrix} \begin{pmatrix} L_{11}^{\mathsf T} & \ell_{12} \\ 0 & l_{kk} \end{pmatrix}.$$

O zaman $L_{11} \ell_{12} = a_{12}$ ve $l_{kk} = \sqrt{a_{kk} - \ell_{12}^{\mathsf T} \ell_{12}}$ olur. $\ell_{12}$'nin deseni $k$'nın satır alt ağacıdır ve program yalnızca bu bilinmeyenler için çözer.

::: algorithm alg:spm-sparse-cholesky (Yukarı bakan seyrek Cholesky)
1. $k = 1, \dots, n$ için
2. | $S \leftarrow$ $a_{kj} \ne 0$ olan her $j < k$ köşesinden $k$'ya giden yollardaki köşeler, $k$ hariç
3. | $j \in S$ için $x_j \leftarrow a_{kj}$
4. | $d \leftarrow a_{kk}$
5. | artan sırayla her $j \in S$ için
6. | | $l_{kj} \leftarrow x_j / l_{jj}$, $d \leftarrow d - l_{kj}^{2}$
7. | | $j < i < k$ ve $l_{ij} \ne 0$ olan her $i$ için: $x_i \leftarrow x_i - l_{ij} l_{kj}$
8. | $l_{kk} \leftarrow \sqrt{d}$
:::

```go file=examples/C3/sparse/sparse.go region=sparse-cholesky
for k := 0; k < n; k++ {
    // the pattern of row k: climb the tree from each a_ik, i < k
    mark[k] = k
    s := []int{}
    d := 0.0
    for p := A.RowPtr[k]; p < A.RowPtr[k+1]; p++ {
        i := A.Col[p]
        if i > k {
            continue
        }
        if i == k {
            d = A.Val[p]
            continue
        }
        x[i] = A.Val[p]
        for ; mark[i] != k; i = parent[i] {
            mark[i] = k
            s = append(s, i)
        }
    }
    sort.Ints(s) // children come before their parents
    // solve with the rows above for row k of L
    for _, j := range s {
        lkj := x[j] / vals[j][0]
        x[j] = 0
        for q := 1; q < len(cols[j]); q++ {
            x[cols[j][q]] -= vals[j][q] * lkj
        }
        d -= lkj * lkj
        cols[j] = append(cols[j], k)
        vals[j] = append(vals[j], lkj)
    }
    if d <= 0 {
        return nil, ErrNotPositive
    }
    cols[k] = append(cols[k], k)
    vals[k] = append(vals[k], math.Sqrt(d))
}
```

Program $L$'yi sütunlar hâlinde saklar ve $k$ satırı, $j \in S$ olan her sütunun sonuna bir eleman ekler.

::: check chk:spm-etree
1. Bir köşegen matrisin yok etme ağacı nedir?
2. @fig:spm-etree içindeki (b) resminde $L$'nin 8. satırının hangi elemanları vardır?
3. Yüksekliği 12 ve 1000 köşesi olan bir ağaç verilsin. İşlemci sayısı sınırsızsa ve her sütun bir adım sürüyorsa, ayrışım en az kaç adım ister?
:::
