---
title: Ters limitler ve profinit gruplar
source: content/A5-galois-theory/12-infinite-galois/02-igal-limits.md
source_hash: "7b81db83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Profinit tam sayılar, $\mathbb{Z}/n$ sonlu gruplarından ve aralarındaki indirgeme dönüşümlerinden kurulur. Aynı kurulum, uyumlu dönüşümlerle bağlanmış her grup ailesi için işler. Bu kısım genel tarifi ve ilk örnekleri, yani $p$-adik tam sayıları verir.

## Ters sistemler

Yönlendirilmiş küme, herhangi iki elemanının bir üst sınırı bulunan, kısmi sıralı bir $I$ kümesidir. Bölünebilirlik ile sıralanmış pozitif tam sayılar bir yönlendirilmiş küme oluşturur: $m$ ve $n$ sayılarının ikisi de $\operatorname{lcm}(m, n)$ sayısını böler. Olağan sıralamayla pozitif tam sayılar da başka bir örnektir.

::: definition def:igal-inverse-limit (Ters limit)
$I$ bir yönlendirilmiş küme olsun. $I$ üzerinde grupların bir ters sistemi, $i \in I$ için $G_i$ gruplarından oluşan bir aile ve her $i \leq j$ çifti için bir $\pi_{ij} \colon G_j \to G_i$ homomorfizmasıdır. Dönüşümler $\pi_{ii} = \mathrm{id}$ koşulunu ve $i \leq j \leq k$ için $\pi_{ij}\pi_{jk} = \pi_{ik}$ koşulunu sağlamalıdır. Bu sistemin **ters limit**i (inverse limit), çarpımın şu alt grubudur:
$$ \varprojlim G_i = \Big\{ (g_i)_{i \in I} \in \prod_{i \in I} G_i : \pi_{ij}(g_j) = g_i \text{ şu değerlerin her biri için: } i \leq j \Big\} $$
$\pi_i \colon \varprojlim G_i \to G_i$ dönüşümü $i$. bileşeni alır.
:::

::: lean def:igal-inverse-limit
:::

Her $\pi_{ij}$ bir homomorfizma olduğu için $\pi_{ij}(g_j) = g_i$ koşulu çarpma ve ters alma altında kapalıdır. Dolayısıyla ters limit bir alt gruptur. Halka homomorfizmalarıyla verilen bir halkalar ters sisteminin ters limiti de aynı biçimde bir halkadır.

::: definition def:igal-profinite-group (Profinit grup)
Sonlu $G_i$ gruplarından oluşan bir ters sistem için $\varprojlim G_i$ biçimindeki, $\pi_i$ dönüşümlerinin çekirdekleriyle birlikte alınan gruba **profinit grup** (profinite group) denir.
:::

::: lean def:igal-profinite-group
:::

Çekirdekler önemlidir, çünkü gruba biçimini onlar verir. İki eleman çok sayıda $G_i$ içinde aynıysa, yani birinin tersiyle diğerinin çarpımı küçük bir çekirdeğin içindeyse, bu iki eleman yakındır. @sec:igal-krull bunu bir topolojiye dönüştürür.

Elimizde iki örnek var. $m \mid n$ için $\mathbb{Z}/n \to \mathbb{Z}/m$ indirgemeleriyle birlikte $\mathbb{Z}/n$ grupları $\widehat{\mathbb{Z}} = \varprojlim \mathbb{Z}/n$ halkasını verir. Bunlar halka olduğu için $\widehat{\mathbb{Z}}$ bir halkadır. Her sonlu $G$ grubu profinittir: $I = \{1\}$ ve $G_1 = G$ alın.

## p-adik tam sayılar

Bir $p$ asalı seçin ve $k \geq 1$ üslerini olağan biçimde sıralayın. $\mathbb{Z}/p^{k+1} \to \mathbb{Z}/p^k$ indirgemeleriyle birlikte $\mathbb{Z}/p^k$ halkaları, $p$-adik tam sayıların $\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$ halkasını verir. Bir eleman, $x_k \in \mathbb{Z}/p^k$ ve $x_{k+1} \equiv x_k \pmod{p^k}$ olan bir $(x_1, x_2, \dots)$ dizisidir. N3'te aynı halka $\mathbb{Q}_p$ cisminin kapalı birim yuvarıdır ve dizi $(x \bmod p^k)_k$ dizisidir.

$p = 2$ için seçimler bir ikili ağaç oluşturur (@fig:igal-tree). $\mathbb{Z}/2^k$ içindeki her elemanın $\mathbb{Z}/2^{k+1}$ içinde iki yükseltmesi vardır: $x$ ve $x + 2^k$. $\mathbb{Z}_2$ içindeki bir eleman, ağaçta kökten başlayan bir yoldur.

::: figure fig:igal-tree {fig=a5-igal-tree width=0.95}
$\mathbb{Z}/2 \leftarrow \mathbb{Z}/4 \leftarrow \mathbb{Z}/8 \leftarrow \mathbb{Z}/16$ ters sistemi, bir ağaç olarak. $2^{k+1}$ modülündeki her kalan, $2^k$ modülündeki indirgemesine bağlanır. $1, 3, 7, 15, \dots$ yolu 2-adik tam sayı $-1$'dir, $1, 3, 3, 11, \dots$ yolu ise $1/3$'tür.
:::

::: example ex:igal-two-adic (İki 2-adik tam sayı)
$-1$ tam sayısı, $x_k = 2^k - 1$ olan $(1, 3, 7, 15, \dots)$ yoludur. $1/3$ sayısı da bir 2-adik tam sayıdır. Her düzeyde 3 tek sayı olduğu için $2^k$ modülünde bir tersi vardır:
$$ \begin{aligned} 3 \cdot 1 &\equiv 1 \pmod 2, & 3 \cdot 3 &\equiv 1 \pmod 4 \text{ ve} \pmod 8, \\ 3 \cdot 11 &\equiv 1 \pmod{16} \text{ ve} \pmod{32}, & 3 \cdot 43 &\equiv 1 \pmod{64} . \end{aligned} $$
Bu tersler uyumludur, çünkü $2^{k+1}$ modülündeki bir ters, $2^k$ modülünde bir terse indirgenir. Böylece $1/3 = (1, 3, 3, 11, 11, 43, \dots)$ olur ve $\mathbb{Z}_2$ içinde $3 \cdot (1/3) = 1$ olur. 2 tam sayısının tersi yoktur, çünkü $2x \equiv 1 \pmod 2$ denkleminin çözümü yoktur.
:::

Aynı gerekçe, $x \in \mathbb{Z}_p$ elemanının ancak ve ancak $x_1 \neq 0$ ise tersinir olduğunu gösterir. Dolayısıyla tersinir elemanlar grubu $\mathbb{Z}_p^\times = \varprojlim (\mathbb{Z}/p^k)^\times$ bir profinit gruptur. `Inverses` fonksiyonu $1/a$ sayısının düzeylerini hesaplar.

```go file=examples/A5/profinite/profinite.go region=units
// Order returns the multiplicative order of a modulo m, for gcd(a, m) = 1.
func Order(a, m int) int {
    x := Mod(a, m)
    for k := 1; ; k++ {
        if x == 1%m {
            return k
        }
        x = x * Mod(a, m) % m
    }
}

// Inverses returns the inverses of a modulo p, p^2, ..., p^k. They form a
// compatible family, the p-adic integer 1/a.
func Inverses(a, p, k int) []int {
    var out []int
    q := 1
    for j := 1; j <= k; j++ {
        q *= p
        for x := 1; x < q; x++ {
            if Mod(a*x, q) == 1 {
                out = append(out, x)
                break
            }
        }
    }
    return out
}
```

## Limitler ne kadar büyüktür

@fig:igal-tree içindeki ağaçta bir yol, $x_k = b_1 + 2b_2 + \dots + 2^{k-1}b_k$ olan bir $b_1, b_2, \dots$ ikili basamak dizisidir. Her basamak dizisi bir yol verir. Dolayısıyla $\mathbb{Z}_2$, bütün 0-1 dizilerinin kümesiyle birebir ve örten bir dönüşümle eşlenir. Cantor'un köşegen yöntemiyle (@thm:cantor-diagonal) $\mathbb{Z}_2$ sayılamazdır. Tam sayılar, basamakları ya hep sıfırla ya da hep birle biten yollardır.

::: proposition prop:igal-zhat-product (Çarpım olarak profinit tam sayılar) {lean="none: the statement compares the profinite integers with a product of p-adic integers, which is left to a later pass"}
$(a_n)_n \in \widehat{\mathbb{Z}}$ elemanını, bütün $\ell$ asalları üzerinden $\big((a_{\ell^k})_{k \geq 1}\big)_{\ell}$ ailesine gönderen dönüşüm, şu halka izomorfizmasıdır:
$$ \widehat{\mathbb{Z}} \to \prod_{\ell \text{ asal}} \mathbb{Z}_\ell . $$
Özellikle $\widehat{\mathbb{Z}}$ sayılamazdır, alt grubu $\mathbb{Z}$ ise sayılabilirdir.
:::

::: proof
İşlemler düzey düzey etki ettiği için dönüşüm bir halka homomorfizmasıdır. Dönüşüm birebirdir: bütün asal kuvvetleri için $a_{\ell^k} = 0$ ise $n = \ell_1^{k_1}\cdots\ell_r^{k_r}$ yazın. Uyumluluk, her $\ell_i^{k_i}$ modülünde $a_n \equiv 0$ verir. Dolayısıyla Çin kalan teoremi (@cor:rcrt-f1) gereğince $a_n = 0$ olur.

Dönüşüm örtendir. Her $\ell$ için $x^{(\ell)} \in \mathbb{Z}_\ell$ verilsin. $n$ sayısını tam bölen her $\ell^{k}$ asal kuvveti için $a_n \equiv x^{(\ell)}_{k} \pmod{\ell^{k}}$ olacak şekilde $a_n$ sınıfını alın. $m \mid n$ ise $a_n \bmod m$ sınıfı, $a_m$ sınıfını tanımlayan koşulları sağlar. Böylece aile uyumludur ve verilen aileye gönderilir. Son iddia, sayılamaz çarpan $\mathbb{Z}_2$ sayesinde çıkar.
:::

Bu izomorfizma altında @ex:igal-not-power içindeki $e$ ailesi $(0, 1, 1, 1, \dots)$ olur: $\mathbb{Z}_2$ içinde sıfır, tek sayı olan her $\ell$ için $\mathbb{Z}_\ell$ içinde bir. Bu, $e^2 = e$ eşitliğini açıklar ve $e$'nin bir tam sayı olmadığını bir kez daha gösterir. Frobenius her çarpanda $(1, 1, 1, \dots)$ elemanıdır.

::: check chk:igal-limits
1. 3-adik tam sayı $-1$'i, $3, 9, 27$ modülündeki kalanlardan oluşan bir $(x_1, x_2, x_3)$ dizisi olarak yazın.
2. $\mathbb{Z}_2$ içinde $1/5$ sayısını $2^4$ düzeyine kadar bulun.
3. $\mathbb{Z}_2 \times \mathbb{Z}_3 \times \mathbb{Z}_5 \times \cdots$ çarpımının hangi elemanı 6 tam sayısına karşılık gelir?
:::
