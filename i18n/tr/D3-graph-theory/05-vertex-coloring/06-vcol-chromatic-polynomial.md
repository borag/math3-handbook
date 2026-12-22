---
title: Kromatik polinom
source: content/D3-graph-theory/05-vertex-coloring/06-vcol-chromatic-polynomial.md
source_hash: "8753db6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G. D. Birkhoff, 1912'de bir haritanın $k$ renkle uygun boyamalarını saydı [@birkhoff1912]. Bu sayının $k = 4$ için pozitif olduğunu ispatlamayı umuyordu. Plan başarılı olmadı ama bu sayının zengin bir yapısı var.

::: definition def:vcol-chromatic-polynomial (Kromatik polinom)
$G$ bir çizge ve $k \ge 0$ bir tam sayı olsun. O zaman $P(G, k)$, $G$ çizgesinin $\{1, \dots, k\}$ kümesindeki renklerle uygun boyamalarının sayısıdır. $k$ rengin hepsinin kullanılması gerekmez.
:::

::: lean def:vcol-chromatic-polynomial
:::

Demek ki $\chi(G)$, $P(G, k) > 0$ olan en küçük $k$ sayısıdır. Hiç ayrıtı olmayan $\overline{K_n}$ çizgesi için $P(\overline{K_n}, k) = k^n$ olur. $K_n$ için köşeler sırayla farklı renkler alır, yani
$$ P(K_n, k) = k (k - 1) (k - 2) \cdots (k - n + 1) . $$
Aşağıdaki özyineleme, her $G$ için bu sayının $k$'de $n$ dereceli bir polinom olduğunu gösterir. Buna $G$ çizgesinin **kromatik polinom**u (chromatic polynomial) diyoruz ve bir $x$ gerçek sayısındaki değerini $P(G, x)$ ile yazıyoruz.

## Silme ve daraltma

Temel araç, ayrıtlar üzerinde bir özyinelemedir. Bir $e = uv$ ayrıtı için $G/e$ çizgesi, Bölüm 1'deki daraltmadır: $u$ ve $v$ tek bir köşe olur ve bu köşe, $u$'nun ve $v$'nin bütün komşularına komşudur. Paralel hâle gelen iki ayrıt tek ayrıt olarak tutulur.

::: theorem thm:vcol-deletion-contraction (Silme ve daraltma)
$G$ çizgesinin her $e$ ayrıtı için,
$$ P(G, k) = P(G - e, k) - P(G / e, k) . $$ {#eq:vcol-deletion-contraction}
:::

::: proof
$e = uv$ olsun. $G - e$ çizgesinin uygun boyamaları iki gruba ayrılır. Birinci grupta $u$ ve $v$ farklı renklere sahiptir. Bunlar $G$'nin uygun boyamalarıdır. İkinci grupta $u$ ve $v$ aynı renge sahiptir. Böyle bir boyama, ortak rengin birleşen köşeye verilmesiyle $G/e$'nin uygun bir boyamasını verir. $G/e$'nin her uygun boyaması bu gruptaki tek bir boyamadan gelir. Böylece $P(G - e, k) = P(G, k) + P(G/e, k)$ olur.
:::

::: lean thm:vcol-deletion-contraction
:::

Sağdaki çizgelerin ayrıtı daha azdır. Ayrıtı olmayan bir çizgenin $k^n$ boyaması vardır, bu yüzden ayrıtlar üzerinden tümevarım, $P(G, k)$'nin $k$'de bir polinom olduğunu gösterir. @fig:vcol-deletion-contraction içinde özyineleme $C_4$'e uygulanıyor.

::: figure fig:vcol-deletion-contraction {fig=d3-vcol-deletion-contraction width=0.9}
\(a) $e = uv$ ayrıtlı $C_4$ döngü çizgesi için silme ve daraltma. (b) $C_4 - e$ çizgesi, $k (k - 1)^3$ uygun boyaması olan bir yoldur. (c) $C_4 / e$ çizgesi, $k (k - 1) (k - 2)$ uygun boyaması olan bir üçgendir.
:::

::: example ex:vcol-four-cycle (4-döngü)
@fig:vcol-deletion-contraction içindeki sonuçlardan,
$$ P(C_4, k) = k (k - 1)^3 - k (k - 1)(k - 2) = k (k - 1)(k^2 - 3k + 3) = k^4 - 4k^3 + 6k^2 - 3k . $$
$k = 2$ için bu, döngü boyunca dönüşümlü giden iki boyamayı verir.
:::

::: proposition prop:vcol-tree-polynomial (Ağaçlar ve döngüler) {lean="none: Mathlib has no chromatic polynomial, and the D3 count of colorings is a number, not a polynomial"}
$n$ köşeli her $T$ ağacı için $P(T, k) = k (k - 1)^{n-1}$ olur. $n \ge 3$ için $C_n$ döngüsünde
$$ P(C_n, k) = (k - 1)^n + (-1)^n (k - 1) . $$ {#eq:vcol-cycle-polynomial}
:::

::: proof
Ağaç için $n$ üzerinden tümevarım kullanın. $n = 1$ durumu açıktır. $n \ge 2$ için $v$, $T$'nin bir yaprağı olsun. $T - v$'nin her uygun boyaması $k - 1$ yolla genişler, çünkü $v$ tek komşusunun rengini almamalıdır. Böylece $P(T, k) = (k - 1) P(T - v, k)$ olur.

Döngü için $n$ üzerinden tümevarım kullanın. $n = 3$ için $P(C_3, k) = k(k - 1)(k - 2) = (k - 1)^3 - (k - 1)$ olur. $n \ge 4$ için $C_n$'nin bir $e$ ayrıtını alın. O zaman $C_n - e$, $n$ köşeli bir yoldur ve $C_n / e$, $C_{n-1}$'dir. @thm:vcol-deletion-contraction ve tümevarımla,
$$ P(C_n, k) = k (k - 1)^{n-1} - (k - 1)^{n-1} - (-1)^{n-1} (k - 1) = (k - 1)^n + (-1)^n (k - 1) . $$
:::

Farklı çizgeler aynı polinoma sahip olabilir: $n$ köşeli bütün ağaçlar böyledir.

## Katsayılar

::: proposition prop:vcol-polynomial-coefficients (Katsayılar) {lean="none: Mathlib has no chromatic polynomial, so its coefficients are not available"}
$G$'nin $n \ge 1$ köşesi ve $m$ ayrıtı olsun ve $P(G, k) = \sum_{i=0}^{n} c_i k^i$ yazın. O zaman:

1. $c_n = 1$ ve $c_{n-1} = -m$;
2. katsayıların işaretleri dönüşümlüdür: her $i$ için $(-1)^{n-i} c_i \ge 0$;
3. $c_0 = 0$.
:::

::: proof
$m$ üzerinden tümevarım kullanın. $m = 0$ ise $P(G, k) = k^n$ olur ve üç iddia da geçerlidir. $m \ge 1$ olsun ve $e$ bir ayrıt olsun. $G - e$ çizgesinin $n$ köşesi ve $m - 1$ ayrıtı vardır. $G/e$ çizgesinin $n - 1 \ge 1$ köşesi ve en çok $m - 1$ ayrıtı vardır. Tümevarımla, $P(G - e, k) = k^n - (m - 1) k^{n-1} + \dots$ ve $P(G/e, k) = k^{n-1} - \dots$ olur. @eq:vcol-deletion-contraction ile çıkarmak $c_n = 1$ ve $c_{n-1} = -(m - 1) - 1 = -m$ sonucunu verir.

İşaretler için, $P(G - e, k)$ içindeki $k^i$ katsayısının işareti $(-1)^{n-i}$'dir ya da katsayı sıfırdır. $P(G/e, k)$ içindeki $k^i$ katsayısının işareti $(-1)^{n-1-i}$'dir ya da katsayı sıfırdır, bu yüzden negatifinin işareti $(-1)^{n-i}$'dir ya da sıfırdır. Aynı işaretli iki sayının toplamı da o işareti taşır. İki sabit terim de sıfırdır, yani $c_0 = 0$.
:::

Demek ki kromatik polinomun negatif kökü yoktur. $x < 0$ için her $c_i x^i$ teriminin işareti $(-1)^{n-i} (-1)^i = (-1)^n$'dir ya da terim sıfırdır ve $x^n$ terimi sıfır değildir. Böylece $(-1)^n P(G, x) > 0$ olur. Bileşen sayısı, $c_i \ne 0$ olan en küçük $i$ sayısıdır (@exr:vcol-components).

$-1$'deki değer de bir şeyi sayar. $G$'nin bir yönlendirmesinde yönlü döngü yoksa o yönlendirmeye [döngüsüz]{.idx} denir.

::: theorem thm:vcol-stanley (Stanley teoremi) {lean="none: needs the chromatic polynomial at a negative value and acyclic orientations, which Mathlib does not have"}
$n$ köşeli her $G$ çizgesi için $(-1)^n P(G, -1)$, $G$'nin döngüsüz yönlendirmelerinin sayısıdır.
:::

R. Stanley bunu 1973'te ispatladı [@stanley1973]. $K_n$ için değer $n!$'dir ve $K_n$'nin bir döngüsüz yönlendirmesi, köşelerinin bir doğrusal sıralamasıyla aynı şeydir.

## Polinomu hesaplamak

::: algorithm alg:vcol-chromatic-polynomial (Silme ve daraltmayla kromatik polinom)
**Girdi:** $0, \dots, n - 1$ köşeli, ayrıt listesiyle verilen bir çizge.

**Çıktı:** kromatik polinomunun $c_0, \dots, c_n$ katsayıları.

1. Hiç ayrıt yoksa $k^n$ döndürün.
2. Aksi hâlde ilk ayrıtı $e = uv$ alın. $G - e$ polinomunu ve $G/e$ polinomunu özyinelemeyle hesaplayın.
3. Farkı döndürün.
:::

`examples/D3/coloring` içindeki `chrom` programı kesin tam sayılar kullanır. $G/e$'yi oluşturmak için $v$'yi $u$'ya katar ve son köşeye boşalan $v$ numarasını verir.

```go file=examples/D3/coloring/coloring.go region=chrompoly
p := make([]*big.Int, n+1)
for i := range p {
    p[i] = new(big.Int)
}
if len(edges) == 0 { // n vertices and no edge: k^n
    p[n].SetInt64(1)
    return p
}
u, v := edges[0][0], edges[0][1]
rest := edges[1:]
// G / e: v merges into u, and the last vertex n-1 takes the number v
merged := [][2]int{}
seen := map[[2]int]bool{}
for _, e := range rest {
    a, b := e[0], e[1]
    if a == v {
        a = u
    }
    if b == v {
        b = u
    }
    if a == n-1 {
        a = v
    }
    if b == n-1 {
        b = v
    }
    f := [2]int{min(a, b), max(a, b)}
    if !seen[f] { // two edges to the same vertex become one
        seen[f] = true
        merged = append(merged, f)
    }
}
del, con := chrom(n, rest), chrom(n-1, merged)
for i := range del {
    p[i].Set(del[i])
    if i < len(con) {
        p[i].Sub(p[i], con[i]) // P(G) = P(G - e) - P(G / e)
    }
}
return p
```

Her çağrı, bir ayrıtı eksik iki çağrı yapar, bu yüzden süre en çok $2^m$ çarpı bir polinomdur. Test, sonucu $k \le 5$ için bütün boyamaların sayımıyla karşılaştırır. Hızlı bir yöntem olması olası değildir, çünkü $P(G, 3) > 0$ testi $G$'nin 3 renkle boyanabilir olup olmadığına karar verir ve bu NP-tam bir sorudur.

@fig:vcol-chromatic-poly üç kromatik polinomu küçük tam sayıların yakınında çiziyor.

::: figure fig:vcol-chromatic-poly {fig=d3-vcol-chromatic-poly width=0.75}
$-0.3 \le k \le 2.8$ için $C_4$, $C_5$ ve $K_4 - e$ çizgelerinin kromatik polinomları. Üçü de $k = 0$ ve $k = 1$'de sıfır olur. $C_5$ ve $K_4 - e$ çizgeleri üç renk ister, bu yüzden polinomları $k = 2$'de de sıfır olur. $C_4$'ün polinomu $k = 2$'de pozitiftir, çünkü $C_4$ iki parçalıdır.
:::

Bu terimlerle dört renk teoremi [@appel1977], her $G$ düzlemsel çizgesi için $P(G, 4) > 0$ olduğunu söyler.

::: check chk:vcol-chromatic-polynomial
1. $P(K_{1,3}, k)$ ve $P(K_4 - e, k)$ değerlerini hesaplayın.
2. $k^4 - 3k^3 + 3k^2$ bir kromatik polinom olabilir mi?
3. @ex:vcol-four-cycle örneğinden $C_4$'ün döngüsüz yönlendirmelerinin sayısını bulun.
:::
