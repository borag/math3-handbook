---
title: Bütün kesimlerin en küçüğü
source: content/C7-combinatorial-optimization/04-flows-cuts/08-fcut-global.md
source_hash: "40c98771"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün ağ nerede en zayıftır? Şimdi ne bir kaynak ne de bir kuyu veriliyor.

::: definition def:fcut-global (Global en küçük kesim)
$G = (V, E)$, $n \ge 2$ köşeli ve $u \ge 0$ sonlu kapasiteleri olan bir çizge olsun. $\emptyset \ne U \ne V$ olan ve $u(\delta(U))$ kapasitesi en küçük olan bir $U$ kümesine $G$ için bir **global en küçük kesim** (global minimum cut) denir. Bu en küçük kapasite $\lambda(G)$'dir.
:::

Demek ki $\lambda(G)$, bütün çiftler üzerinden en küçük $\lambda(x, y)$'dir ve bir Gomory-Hu ağacının en küçük etiketidir. $G$ bağlantılı değilse $\lambda(G) = 0$'dır. Bir $s$ köşesini sabitleyip öbür $n - 1$ köşe için $\lambda(s, v)$'yi de hesaplayabiliriz, çünkü $s$ her kesimin bir tarafındadır. İki yol da $n - 1$ akış gerektirir. Bu kısmın iki yöntemi akış gerektirmez. *Daraltmayla* çalışırlar: iki köşeyi bir köşede birleştirin, aralarındaki ayrıtları silin ve öbür bütün ayrıtları, paralel olanları da, koruyun. Yeni çizgenin kesimleri, $G$'nin bu iki köşeyi ayırmayan kesimleridir.

## Her zaman bağlantısı en güçlü olan köşe

Haritada $\{A\}$ kümesiyle başlayın. Kümeye giden yollarının kapasitesi en büyük olan kasabayı tekrar tekrar ekleyin. A'dan yollar 2 ile B'ye, 4 ile C'ye ve 3 ile H'ye gider, dolayısıyla C'yi ekleyin. Şimdi B'nin $2 + 1 = 3$'ü, H'nin 3'ü vardır; önce B'yi alın. Sonunda A, C, B, H, E, D, G, F sırasını elde edersiniz. Son kasaba F geldiğinde öbür bütün kasabalar kümededir ve onlara olan kapasite $1 + 4 = 5$'tir.

@sec:fcut-opening kısmındaki tablodan $\lambda(G, F) = 5$'tir. Demek ki son kasabanın kendisi, onunla sondan bir önceki kasaba arasında bir en küçük kesimdir. Bu her zaman doğrudur. Köşelerin bir $v_1, \dots, v_n$ sırasına, $i \ge 2$ için $v_i$ köşesi bütün $v \notin A_{i-1}$ arasında $u(A_{i-1}, v)$ kapasitesi en büyük olan köşeyse *en büyük bitişiklik sırası* deyin. Burada $A_i = \{v_1, \dots, v_i\}$'dir ve $u(X, v)$, $v$ ile $X$ kümesi arasındaki bütün ayrıtların kapasitesidir.

::: lemma lem:fcut-last-two (Son iki köşe) {lean="none: Mathlib has no cuts with capacities; checked by the Go tests"}
$n \ge 2$ olan bir en büyük bitişiklik sırasında $\{v_n\}$ kümesi, $v_{n-1}$ ile $v_n$ arasında bir en küçük kesimdir.
:::

::: proof
$U$, $v_{n-1}$ ile $v_n$ arasında herhangi bir kesim olsun. $u(\delta(U)) \ge u(A_{n-1}, v_n)$ olduğunu gösteriyoruz; sağ yan $\{v_n\}$'nin kapasitesidir. $i \ge 2$ için, $v_{i-1}$ ve $v_i$'den tam olarak biri $U$'daysa $v_i$'ye *kritik* deyin. $q_i$, $\delta(U)$'nun iki ucu da $A_i$'de olan bütün ayrıtlarının kapasitesi olsun. Şunu iddia ediyoruz:
$$ u(A_{i-1}, v_i) \le q_i \quad \text{her kritik köşe için: } v_i . $$ {#eq:fcut-critical}
$v_n$ kritik ve $q_n = u(\delta(U))$ olduğundan bu yeter.

İlk kritik $v_i$ köşesi için $A_{i-1}$'in tamamı öbür taraftadır. Demek ki $A_{i-1}$ ile $v_i$ arasındaki bütün ayrıtlar $\delta(U)$'dadır ve @eq:fcut-critical eşitsizliğinin iki yanı eşittir. Şimdi iddia, kritik $v_i$ köşesi için doğru olsun ve $v_j$ sonraki kritik köşe olsun. O zaman
$$ u(A_{j-1}, v_j) = u(A_{i-1}, v_j) + u(A_{j-1} \setminus A_{i-1}, v_j) . $$
$v_i$ seçildiğinde $v_j$ kümede değildi. Demek ki $u(A_{i-1}, v_j) \le u(A_{i-1}, v_i) \le q_i$ olur. $v_i, \dots, v_{j-1}$ köşelerinin hepsi aynı taraftadır ve $v_j$ öbür taraftadır. Demek ki $A_{j-1} \setminus A_{i-1}$ ile $v_j$ arasındaki bütün ayrıtlar $\delta(U)$'dadır. Bunlar $q_i$'de sayılmaz, çünkü $v_j \notin A_i$'dir. Dolayısıyla toplam en çok $q_j$'dir.
:::

::: theorem thm:fcut-stoer-wagner (Stoer ve Wagner) {lean="none: Mathlib has no cuts with capacities; checked by the Go tests"}
$G$'nin $n \ge 2$ köşesi ve $u \ge 0$ sonlu kapasiteleri olsun. Şunu $n - 1$ kez yineleyin: bir en büyük bitişiklik sırası bulun, son köşesi $t$'yi geri kalandan ayıran kesimi not edin ve son iki köşeyi, $s$ ve $t$'yi, bir köşeye daraltın. Not edilen kesimlerin en ucuzu, $G$'nin bir global en küçük kesimidir. Hepsi birlikte $O(n^3)$ adım sürer.
:::

::: proof
Bir global en küçük kesim $s$ ile $t$'yi ya ayırır ya ayırmaz. Birinci durumda, @lem:fcut-last-two gereğince not edilen kesim de onun kadar ucuzdur. İkinci durumda daraltılmış çizgenin bir kesimidir. Demek ki $\lambda(G)$, not edilen kapasite ile daraltılmış çizgenin $\lambda$'sından küçük olanıdır. $n$ üzerinden tümevarım sonucu verir: iki köşe varsa yalnızca bir kesim vardır ve o not edilir. Not edilen her kesim, $G$'nin aynı kapasiteli bir kesimidir.

Kapasiteleri, paralel ayrıtlar için toplamlarıyla, bir matriste saklayın. Bir sıra $O(n^2)$ adım sürer: her yeni köşeden sonra satırını toplamlara ekleyin ve en büyük toplamı arayın. Bir daraltma iki satırı toplar. $n - 1$ sırayla bu $O(n^3)$'tür.
:::

Haritada program her sıraya A'da başlar. Birkaç kasabanın yerini tutan bir köşe, hepsinin adıyla yazılır.

| sıra | not edilen kesim | kapasite |
| --- | --- | --- |
| A, C, B, H, E, D, G, F | F | 5 |
| A, C, B, H, E, D, FG | F, G | 4 |
| A, C, B, H, E, DFG | D, F, G | 3 |
| A, C, B, H, DEFG | D, E, F, G | 10 |
| A, C, DEFGH, B | B | 13 |
| A, BDEFGH, C | C | 7 |
| A, BCDEFGH | A dışında hepsi | 9 |

En küçüğü, @fig:fcut-opening içindeki grup için 3'tür. Go'da bir sıra aşağıdadır.

```go file=examples/C7/flows/global.go region=stoer-wagner
order := []int{alive[0]}
sum := make([]int, n) // sum[v] is the capacity between v and the vertices of the order
inOrder := make([]bool, n)
inOrder[alive[0]] = true
for len(order) < len(alive) {
    last, u := order[len(order)-1], -1
    for _, v := range alive {
        if !inOrder[v] {
            sum[v] += weight[last][v]
            if u < 0 || sum[v] > sum[u] {
                u = v
            }
        }
    }
    order, inOrder[u] = append(order, u), true
}
s, t := order[len(order)-2], order[len(order)-1]
if sum[t] < best { // the cut around t is a smallest cut between s and t
    best, side = sum[t], set(n, part[t]...)
}
```

Bir değeri ortalama olarak sabit zamanda artırabilen bir yığınla bütün sıralar birlikte $O(n(m + n \log n))$ adım sürer [@stoerwagner1997].

## Rastgele daraltın

Rastgele bir ayrıt seçin ve onu daraltın. İki köşe kalana kadar yineleyin. Bunlar iki kasaba grubunun yerini tutar. Bu kesimi döndürün. Bu algoritmaya **rastgele daraltma algoritması** (random contraction algorithm) denir. Küçük bir kesimin az ayrıtı vardır, dolayısıyla bunlar seyrek seçilir. Haritada toplam kapasite 33'tür. Bir yolu kapasitesiyle orantılı bir olasılıkla seçin. O zaman ilk adım D, F, G çevresindeki kesimi yalnızca $3/33$ olasılıkla bozar.

::: algorithm alg:fcut-contraction (Rastgele daraltma) {lean="none: checked by the Go tests"}
Girdi: $n \ge 2$ köşeli ve $u > 0$ sonlu kapasiteleri olan bağlantılı bir çizge.

1. İkiden fazla köşe olduğu sürece, $E'$ kalan ayrıtların kümesi olmak üzere, $u(e) / u(E')$ olasılıkla bir $e$ ayrıtı seçin. $e$'yi daraltın.
2. Son iki köşeden birinin yerini tuttuğu, başlangıçtaki köşelerin kümesini döndürün.
:::

Çizge bağlantılı kalır, dolayısıyla her zaman seçilecek bir ayrıt vardır. $n - 2$ daraltmadan sonra algoritma durur. @fig:fcut-contraction şanslı bir çalışmayı gösterir.

::: figure fig:fcut-contraction {fig=c7-fcut-contraction width=0.95}
Haritada en iyi kesimi bulan bir çalışma. Soldan sağa: harita, üç daraltmadan sonraki beş köşeli çizge ve altı daraltmadan sonraki son iki köşe. Bir sayı, iki köşe arasındaki kapasitelerin toplamıdır. Her resimden önce daraltılan yolların adları resmin altındadır. Çalışma üç kalın yoldan, CD, CF ve DE'den hiçbirini hiç seçmedi.
:::

Ne kadar şans gerekir?

::: theorem thm:fcut-karger (Karger) {lean="none: the proof needs a probability space for a run of random contractions; checked by the Go tests with 100000 runs"}
$G$, $n \ge 2$ köşeli ve $u > 0$ sonlu kapasiteleri olan bağlantılı bir çizge olsun. $\delta(U)$ sabit bir global en küçük kesim olsun. O zaman @alg:fcut-contraction bu kesimi en az $\frac{2}{n(n-1)}$ olasılıkla döndürür. Demek ki $G$'nin en çok $\frac{n(n-1)}{2}$ global en küçük kesimi vardır; burada $U$ ve $V \setminus U$ bir kesim sayılır.
:::

::: proof
Çalışma, kesimi ancak ve ancak $\delta(U)$'nun hiçbir ayrıtını hiç seçmezse döndürür. Bunun şimdiye kadar doğru olduğunu ve $i \ge 3$ köşenin kaldığını varsayın. Bunların her biri, $G$'nin köşelerinden oluşan, boş olmayan ve $V$'nin tamamı olmayan bir kümenin yerini tutar. Demek ki her köşedeki ayrıtların birlikte en az $\lambda = \lambda(G)$ kapasitesi vardır. Her ayrıtın iki ucu vardır, dolayısıyla kalan bütün ayrıtların birlikte en az $i\lambda/2$ kapasitesi vardır. $\delta(U)$'nun ayrıtlarının hepsi kalmıştır ve kapasiteleri $\lambda$'dır. Demek ki sonraki ayrıt en çok $2/i$ olasılıkla $\delta(U)$'dadır. Kesim bütün adımlardan en az şu olasılıkla sağ çıkar:
$$ \prod_{i=3}^{n} \Bigl(1 - \frac{2}{i}\Bigr) = \prod_{i=3}^{n} \frac{i-2}{i} = \frac{1 \cdot 2}{(n-1)n} . $$ {#eq:fcut-survive}
Bir çalışma yalnızca bir kesim döndürür. Demek ki global en küçük kesimlerin birincisini, ikincisini ve ötekileri döndürme olayları birbirini dışlar ve olasılıklarının toplamı en çok 1'dir. Demek ki bu kesimler en çok $n(n-1)/2$ tanedir.
:::

::: example ex:fcut-cycle-cuts (En çoğu döngüdedir)
$n \ge 3$ köşeli ve bütün kapasiteleri 1 olan döngüyü alın. Bir kesim, döngünün çift sayıda ayrıtını ve en az ikisini içerir, dolayısıyla $\lambda = 2$'dir. Herhangi iki ayrıt bir kesim oluşturur: onlar olmadan döngü iki yola ayrılır. Demek ki tam olarak $n(n-1)/2$ global en küçük kesim vardır ve @thm:fcut-karger teoreminin sınırı iyileştirilemez. Bir çalışma bunların her birini en az $2/(n(n-1))$ olasılıkla döndürür ve toplam en çok 1'dir. Demek ki her olasılık tam olarak $2/(n(n-1))$'dir.
:::

Çalışmayı yeni rastgele seçimlerle yineleyin ve en iyi kesimi saklayın. $r$ çalışmadan sonra hepsinin sabit bir global en küçük kesimi kaçırmış olma olasılığı en çok şudur:
$$ \Bigl(1 - \frac{2}{n(n-1)}\Bigr)^r \le e^{-2r/(n(n-1))} . $$
Demek ki $r \ge \frac{n(n-1)}{2} \ln \frac1\eta$ çalışma, onu verilen bir $\eta > 0$ sayısından büyük olmayacak kadar küçültür. Haritada $n(n-1)/2 = 28$'dir ve 194 çalışma en çok $0.001$ hata olasılığı verir.

Programda bir çalışma $O(nm)$ adım sürer, dolayısıyla bütün çalışmalar birlikte Stoer ve Wagner'inkinden yavaştır. Ama tehlike bir çalışmanın sonuna doğru gelir ve Karger ile Stein yalnızca sonu yineler. Bir global en küçük kesimi yüksek olasılıkla $O(n^2 \log^3 n)$ adımda bulurlar [@kargerstein1996]. Bunu ispatsız ifade ediyoruz.

::: pitfall pit:fcut-uniform-edge (Kapasite hesaba katılmalıdır)
Kapasiteler farklıysa ayrıtı düzgün dağılımla seçmeyin. Bir kasaba geri kalana kapasitesi $0.001$ olan 1000 paralel ayrıtla bağlı olsun ve öbür dokuz kasaba, kapasitesi 5 olan sekiz ayrıtlı bir ağaç oluştursun. En iyi kesimin kapasitesi 1'dir. Düzgün seçim onu ilk adımda $1000/1008$ olasılıkla bozar.
:::

::: check chk:fcut-global
1. Harita için F'de başlayan bir en büyük bitişiklik sırası bulun. Hangi kesimi verir?
2. @thm:fcut-karger teoreminin ispatında, $\delta(U)$'nun bir *en küçük* kesim olmasına nerede gerek vardır?
3. Haritanın yalnızca bir global en küçük kesimi vardır. Hata $0.01$ olabiliyorsa sınır kaç çalışma ister?
:::
