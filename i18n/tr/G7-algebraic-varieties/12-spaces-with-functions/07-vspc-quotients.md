---
title: "Sonlu gruplara göre bölümler"
source: content/G7-algebraic-varieties/12-spaces-with-functions/07-vspc-quotients.md
source_hash: "6beb0063"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi uzayın noktaları düzlemin noktalarının $\{ p, -p \}$ çiftleridir? Onun üzerindeki bir fonksiyon, düzlem üzerinde $f(p) = f(-p)$ olan bir $f$ fonksiyonudur. $\operatorname{char} k \ne 2$ için bu özellikteki polinomlar, derecesi tek sayı olan terimi olmayanlardır, dolayısıyla $k[x^2, xy, y^2]$ halkasını oluştururlar. Bu, koninin halkasıdır. Demek ki $\pm 1$ modülünde düzlem $xz = y^2$ konisi olmalıdır (@fig:vspc-quotient).

::: figure fig:vspc-quotient {fig=g7-vspc-quotient width=0.95}
Düzlemden $xz = y^2$ konisine $(s, t) \mapsto (s^2, st, t^2)$ dönüşümü, gerçek noktalarla. Düzlemin yarısı koninin bir kanadını örter ve kenarının iki yarısı yapıştırılır. Öteki kanat, koordinatları sanal olan noktalardan gelir.
:::

## Değişmezlerin halkası

$X$ bir afin varyete ve $G$, $X$ üzerinde varyetenin otomorfizmalarıyla etki eden sonlu bir grup olsun. O zaman $G$, $A = k[X]$ üzerinde $(gf)(p) = f(g^{-1}p)$ ile etki eder. *Değişmezler*, $A^G = \{ f \in A : gf = f \text{, şu elemanların her biri için: } g \in G \}$ alt cebirinin elemanları, yani her yörünge üzerinde sabit olan fonksiyonlardır.

::: theorem thm:vspc-quotient (Sonlu bir gruba göre bölüm) {lean="none: Mathlib has invariant rings, but not their finite generation for a finite group acting on an affine algebra, nor the quotient variety"}
Sonlu bir $G$ grubu $X$ afin varyetesi üzerinde etki etsin ve $A = k[X]$ olsun.

1. $A^G$ halkası bir afin cebirdir ve $A$ onun üzerinde sonlu bir cebirdir.
2. $Y$, halkası $A^G$ olan afin varyete ve $\pi : X \to Y$, $A^G \subseteq A$ kapsamasının morfizması olsun. O zaman $\pi$ örtendir ve lifleri $G$'nin yörüngeleridir.
3. Bir $V \subseteq Y$ kümesi ancak ve ancak $\pi^{-1}(V)$ açık ise açıktır. Açık $V$ için bir $f : V \to k$ fonksiyonu ancak ve ancak $f \circ \pi$, $\pi^{-1}(V)$ üzerinde regüler ise regülerdir.
4. $\varphi : X \to T$, bir fonksiyonlu uzaya, her yörünge üzerinde sabit olan bir morfizma olsun. $\varphi = \psi \circ \pi$ olan tam olarak bir $\psi : Y \to T$ morfizması vardır.
:::

$\pi$ dönüşümüyle birlikte $Y$ varyetesi **sonlu gruba göre bölüm**dür (quotient by a finite group) ve $X/G$ ile yazılır. Karakteristik üzerine hiçbir koşul gerekmez.

::: proof
1. Her $a \in A$, $\prod_{g \in G} (T - ga)$ polinomunun bir sıfırıdır. Başkatsayısı $1$'dir ve katsayıları değişmezlerdir. $A = k[a_1, \dots, a_n]$ olsun ve $B \subseteq A^G$, $a_1, \dots, a_n$'nin polinomlarının katsayılarının ürettiği $k$-cebiri olsun. O zaman $A = B[a_1, \dots, a_n]$, @prop:intx-tower gereğince sonlu üreteçli bir $B$-modülüdür. $B$ halkası Noether halkasıdır, dolayısıyla $A$'nın $A^G$ $B$-alt modülü de sonlu üreteçlidir. Modülün üreteçleri ile $B$ cebirinin üreteçleri birlikte $A^G$ $k$-cebirini üretir. $A$'nın $B$ üzerindeki üreteçleri $A$'yı $A^G$ üzerinde de üretir.
2. $\mathfrak{n}$, $q \in Y$'nin maksimal ideali olsun. @thm:intx-lying-over gereğince $A$'nın $\mathfrak{n}$ üzerinde bir asal ideali vardır ve onu içeren bir maksimal ideal de $\mathfrak{n}$ üzerindedir. Bu, $\pi(p) = q$ olan bir $p$ noktasına aittir. Bir değişmez yörüngeler üzerinde sabittir, dolayısıyla $\pi$ yörüngeler üzerinde sabittir. $p$ ve $p'$'nün yörüngeleri farklı olsun. Bunlar ayrık sonlu kümelerdir, dolayısıyla Çin kalan teoremi (@thm:rcrt-crt) gereğince $Gp$ üzerinde değeri $1$, $Gp'$ üzerinde değeri $0$ olan bir $f \in A$ vardır. $F = \prod_{g \in G} gf$ fonksiyonu, $F(p) = 1$ ve $F(p') = 0$ olan bir değişmezdir. Demek ki $\pi(p) \ne \pi(p')$'dür.
3. $\pi$ morfizması süreklidir. $\pi^{-1}(V)$ açık olsun. $\pi$ sonlu olduğundan kapalı kümeleri kapalı kümelere gönderir (@prop:vdim-finite). $X \setminus \pi^{-1}(V)$'nin görüntüsü $Y \setminus V$'dir, çünkü $\pi$ örtendir. Demek ki $V$ açıktır. Şimdi $f \circ \pi$, $\pi^{-1}(V)$ üzerinde regüler olsun. $f$'yi, $h \in A^G$ olmak üzere $D(h) \subseteq V$ esas açık kümeleri üzerinde test edebiliriz. Orada $a \in A$ olmak üzere $f \circ \pi = a/h^m$'dir. $f \circ \pi$ fonksiyonu yörüngeler üzerinde sabittir, dolayısıyla bütün $g \in G$ için $A_h$ içinde $ga/h^m = a/h^m$'dir. Bu nedenle öyle bir $r \ge 0$ vardır ki bütün $g$'ler için $h^r(ga - a) = 0$ olur. Demek ki $a' = h^ra$ bir değişmezdir ve $f = a'/h^{m + r}$, $D(h)$ üzerinde regülerdir. $\pi$ bir morfizma olduğundan öteki yön açıktır.
4. $\pi$'nin lifleri yörüngeler olduğundan tam olarak bir $\psi$ dönüşümü vardır. Açık $W \subseteq T$ için $\pi^{-1}(\psi^{-1}(W)) = \varphi^{-1}(W)$ kümesi açıktır, dolayısıyla 3. madde gereğince $\psi^{-1}(W)$ açıktır. $f \in \mathcal{O}_T(W)$ için $f \circ \psi \circ \pi = f \circ \varphi$ fonksiyonu regülerdir, dolayısıyla 3. madde gereğince $f \circ \psi$ regülerdir.
:::

Demek ki $X/G$, bölüm topolojisiyle yörüngelerin kümesidir ve regüler fonksiyonları, $X$ üzerindeki, yörüngeler üzerinde sabit olan regüler fonksiyonlardır. $X$ normal ise $X/G$ normaldir. Gerçekten $f \in k(X/G)$, $A^G$ üzerinde tam olsun. $k(X)$'in bir elemanı olarak $A$ üzerinde tamdır, dolayısıyla $f \in A$'dır ve $f$ bir fonksiyon olarak değişmezdir.

## Köşegen etkiler

$\operatorname{char} k \nmid n$ olmak üzere $n \ge 1$ olsun ve $\omega \in k$, $1$'in ilkel bir $n$'inci kökü olsun. $G$, $\mathbb{A}^2$ üzerinde $(x, y) \mapsto (\omega x, \omega^{-1}y)$ ile etki eden, mertebesi $n$ olan devirli grup olsun. Bir $x^ay^b$ tek terimlisi, $\omega$'nın üssü $\pm(a - b)$ olan bir kuvvetiyle çarpılır. Demek ki bir polinom ancak ve ancak tek terimlilerinin her birinde $a \equiv b \pmod n$ ise değişmezdir. Bu tek terimliler $x^n$, $y^n$ ve $xy$'nin çarpımlarıdır. $u = x^n$, $v = y^n$ ve $w = xy$ ile değişmezler $uv = w^n$ olan $k[u, v, w]$'dir, dolayısıyla $\mathbb{A}^2/G$ şu yüzeydir:

$$ uv = w^n \quad \text{, şunun içinde: } \mathbb{A}^3 . $$ {#eq:vspc-an}

$n = 2$ için bu, konidir. $n = 3$ için başka denklem olmadığının ispatı @exr:vspc-cyclic-three alıştırmasıdır.

Sonlu bir değişmeli grup $\mathbb{A}^n$ üzerinde doğrusal etki etsin ve $\operatorname{char} k$ mertebesini bölmesin. Uygun koordinatlarda köşegen matrislerle etki eder ve değişmezleri üsleri sayarak buluruz. Grubu $\mathbb{Z}/n_1 \times \dots \times \mathbb{Z}/n_r$ olarak yazalım ve $i$ çarpanının üreteci $x_j$'yi $\omega_i^{w_{ij}}$ ile çarpsın; burada $\omega_i$, $1$'in ilkel bir $n_i$'inci köküdür. $x^a$ tek terimlisi, bütün $i$'ler için $\sum_j w_{ij}a_j \equiv 0 \pmod{n_i}$ olduğunda değişmezdir.

::: proposition prop:vspc-noether-bound (Üreteçlerin dereceleri) {lean="none: Mathlib has no bound by the group order on the degrees of generators of invariant rings, so Noether's bound has no statement there"}
Mertebesi $N$ olan bir grubun böyle bir etkisi için değişmezlerin halkası, derecesi en çok $N$ olan değişmez tek terimliler tarafından üretilir.
:::

::: proof
Değişmezler, değişmez tek terimlilerin doğrusal bileşimleridir. $x^a$, derecesi $d > N$ olan değişmez bir tek terimli olsun. Onu $d$ değişkenin bir çarpımı olarak yazalım ve $m_e$ bunların ilk $e$ tanesinin çarpımı olsun. Bir tek terimlinin *ağırlığı*, $\sum_j w_{ij}a_j \bmod n_i$ sayılarının vektörüdür. Olanaklı $N$ ağırlık vardır, dolayısıyla $m_1, \dots, m_{N + 1}$ tek terimlilerinin ikisinin ağırlığı aynıdır; bunlar $e < e'$ olmak üzere $m_e$ ve $m_{e'}$ olsun. O zaman $m_{e'}/m_e$, derecesi en az $1$ ve en çok $N$ olan değişmez bir tek terimlidir ve $x^a$'yı böler. Oran değişmezdir ve derecesi daha küçüktür. $d$ üzerinde tümevarım iddiayı verir.
:::

::: algorithm alg:vspc-invariants (Köşegen bir grubun değişmezlerinin üreteçleri)
Girdi, $n_i$ sayılarının listesi ve $w_{ij}$'lerin matrisidir. Derecesi $1, 2, \dots, N$ olan değişmez tek terimlileri listeleyin. Daha önce tutulan hiçbir tek terimli onu bölmüyorsa bir tek terimliyi tutun.
:::

```go file=examples/G7/gluing/gluing.go region=invariants
order := 1
for _, m := range n {
    order *= m
}
var kept [][]int
for d := 1; d <= order; d++ {
    for _, a := range monomials(len(w[0]), d) {
        old := func(b []int) bool { return divides(b, a) }
        if invariant(a, n, w) && !slices.ContainsFunc(kept, old) {
            kept = append(kept, a)
        }
    }
}
return kept
```

Tutulan bir $m$ tek terimlisi değişmez bir $m'$ tek terimlisini bölüyorsa $m'/m$ değişmezdir, dolayısıyla $m'$ gerekmez. Yukarıdaki grup ve $n = 5$ için program $(1, 1)$, $(5, 0)$ ve $(0, 5)$ üslerini döndürür. $n = 1$ için $(1, 0)$ ve $(0, 1)$ döndürür.

Karakteristik $2$'de $-1$ matrisi birim matristir ve düzlemin $\pm 1$'e göre bölümü düzlemdir. Koni bu bölüm değildir, ama @ex:vspc-cone-normal gereğince yine de normal bir yüzeydir.

::: check chk:vspc-quotients
1. $G = \{ \pm 1 \}$, $\operatorname{char} k \ne 2$ olmak üzere, $\mathbb{A}^1$ üzerinde $t \mapsto -t$ ile etki etsin. $\mathbb{A}^1/G$ nedir?
2. $\omega$, birimin ilkel bir küpkökü olmak üzere, $x, y$'deki hangi tek terimliler $(x, y) \mapsto (\omega x, \omega y)$'nin değişmezlerini üretir?
3. Bütün $c \in k$, $c \ne 0$ elemanlarının grubu $\mathbb{A}^2$ üzerinde $(cx, cy)$ ile etki eder. Değişmezler nelerdir? Yörüngeleri ayırırlar mı?
:::
