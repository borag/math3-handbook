---
title: Aritmetikte dizileri kodlamak
source: content/F2-logic/11-incompleteness/02-inc-beta.md
source_hash: "12e23198"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:inc-derivation-check içindeki program sonlu dizilerle çalışır: bir formülün sembollerinin dizisi ve bir ağacın düğümleri. $\mathcal{L}_A$ dilindeki bir formül yalnızca sayılardan, $0$, $S$, $+$, $\cdot$ ve $<$ ile söz eder. $p_i^{a_i + 1}$ içindeki üs alma için bir sembolü yoktur ve “bir dizi vardır” demenin doğrudan bir yolu da yoktur. Gödel'in $\beta$ fonksiyonu bu sorunu çözer. Herhangi uzunluktaki sonlu bir diziyi iki sayıyla kodlar ve yalnızca $+$ ve $\cdot$ ile tanımlanır.

::: definition def:inc-beta (Gödel'in β fonksiyonu)
Şu şekilde tanımlanan $\beta : \mathbb{N}^3 \to \mathbb{N}$ fonksiyonuna **Gödel'in $\beta$ fonksiyonu** (Gödel's $\beta$ function) denir:
$$ \beta(c, d, i) = \text{şu bölmeden kalan: } c \text{ bölü } 1 + (i + 1) d . $$
:::

::: lean def:inc-beta
:::

$\beta$ fonksiyonunun grafiği $\mathfrak{N}$ içinde sınırlı bir formülle tanımlanır. Aşağıdaki $B(c, d, i, w)$ formülü $w = \beta(c, d, i)$ olduğunu söyler:
$$ w < S(S(i) \cdot d) \wedge \exists q < S(c) \; \bigl( c = q \cdot S(S(i) \cdot d) + w \bigr) . $$
@prop:pa-delta-zero-absolute gereğince $\mathsf{Q}$, $B$ formülünün sayı terimleriyle verilen her örneğine karar verir.

::: theorem thm:inc-beta (β lemması)
Doğal sayılardan oluşan her sonlu $a_0, a_1, \dots, a_k$ dizisi için, her $i \leq k$ için $\beta(c, d, i) = a_i$ olacak şekilde $c, d \in \mathbb{N}$ vardır.
:::

::: proof
$s$, $k, a_0, \dots, a_k$ sayılarının en büyüğü olsun ve $d = s!$ alalım. $i \leq k$ için $m_i = 1 + (i + 1) d$ koyalım.

Önce $m_i$ sayılarının ikişer ikişer aralarında asal olduğunu gösterelim. $i < j \leq k$ olsun ve bir $p$ asalı hem $m_i$ hem $m_j$ sayısını bölsün. O zaman $p$ şu sayıyı böler:
$$ (j + 1) m_i - (i + 1) m_j = (j + 1) - (i + 1) = j - i . $$
Böylece $p \leq j - i \leq k \leq s$ olur ve $p$, $s! = d$ sayısını böler. Ama $p$, $m_i = 1 + (i + 1) d$ sayısını da böler, yani $p$, $1$'i böler. Bu yanlıştır.

İkinci olarak, her $i$ için $a_i \leq s \leq d < m_i$ olur. Çin kalan teoremi (@thm:chinese-remainder) $k$ kez uygulandığında, her $i \leq k$ için $c \equiv a_i \pmod{m_i}$ olacak şekilde bir $c$ vardır. $0 \leq a_i < m_i$ olduğundan $c$ sayısının $m_i$ ile bölümünden kalan $a_i$'dir, yani $\beta(c, d, i) = a_i$.
:::

::: lean thm:inc-beta
:::

İspattaki $d$ çoğu zaman gerekenden çok daha büyüktür. $3, 1, 4, 1, 5$ dizisi için ispat $s = 5$ ve $d = 120$ alır, modüller de $121, 241, 361, 481, 601$ olur. Ama $d = 6$ da işe yarar: $7, 13, 19, 25, 31$ modülleri ikişer ikişer aralarında asaldır ve terimlerden büyüktür. @fig:inc-beta kodun çözülmesini gösteriyor.

::: figure fig:inc-beta {fig=f2-inc-beta width=0.95}
$3, 1, 4, 1, 5$ dizisi $c = 763\,101$ ve $d = 6$ sayılarıyla kodlanmıştır. $i$-inci terim, $c$ sayısının $1 + (i + 1) d$ ile bölümünden kalandır, yani beş modül $7, 13, 19, 25, 31$'dir. $c$ sayısı, bu beş kalana sahip en küçük sayıdır ve Çin kalan teoremiyle bulunur.
:::

::: algorithm alg:inc-beta (β fonksiyonu için parametreler)
Girdi: bir $a_0, \dots, a_k$ dizisi. Çıktı: $i \leq k$ için $\beta(c, d, i) = a_i$ olan $c$ ve $d$.

1. $s$, $k, a_0, \dots, a_k$ sayılarının en büyüğü olsun ve $d = s!$ alın
2. $c = 0$ ve $M = 1$ alın
3. $i = 0, 1, \dots, k$ için: $m = 1 + (i + 1) d$ alın; $M$'nin $m$ modülündeki tersini kullanarak $c + t M \equiv a_i \pmod{m}$ olacak şekilde $t < m$ bulun; $c$ yerine $c + t M$, $M$ yerine $M m$ yazın
4. $c$ ve $d$ değerlerini döndürün
:::

Adım 3 bir $i$ için yapıldıktan sonra $c$ sayısı $m_0, \dots, m_i$ modülleri için doğru kalanlara sahiptir ve $M$ bu modüllerin çarpımıdır. $M$ ve $m$ aralarında asal olduğu için ters vardır. Bu, @thm:chinese-remainder teoreminin ispatının modül modül yapılmış hâlidir.

```go file=examples/F2/godel/beta.go region=beta

// FindBeta returns c and d with β(c, d, i) = a[i] for each i, as in the proof of Theorem thm:inc-beta. It takes
// d = s! for s the largest of k and the entries, where a has k + 1 entries, so that the moduli 1 + (i + 1)d are
// pairwise coprime and larger than the entries. Then the Chinese remainder theorem gives c below their product.
func FindBeta(a []int64) (c, d *big.Int) {
    s := int64(len(a) - 1)
    for _, x := range a {
        s = max(s, x)
    }
    d = big.NewInt(1)
    for j := int64(2); j <= s; j++ {
        d.Mul(d, big.NewInt(j))
    }
    c, M := big.NewInt(0), big.NewInt(1) // c solves the congruences for the entries so far, modulo M
    for i, x := range a {
        m := new(big.Int).Mul(big.NewInt(int64(i)+1), d)
        m.Add(m, big.NewInt(1))
        // Find c' = c + tM with c' ≡ x (mod m): t = (x − c)·M⁻¹ mod m.
        t := new(big.Int).Sub(big.NewInt(x), c)
        t.Mul(t, new(big.Int).ModInverse(M, m))
        t.Mod(t, m)
        c.Add(c, t.Mul(t, M))
        M.Mul(M, m)
    }
    return c, d
}
```

Testler @alg:inc-beta algoritmasını, uzunluğu en çok $3$ ve terimleri en çok $20$ olan her dizide ve uzunluğu $4$ ile $6$ arasında olan $3000$ rastgele dizide çalıştırır ve her terimi $\beta$ ile kontrol eder.

## Toplama ve çarpmayla özyineleme

$\beta$ lemması, bir formülün “şu özelliklere sahip bir sonlu dizi vardır” demesini sağlar. Özyinelemeyle tanımlanan bir fonksiyon, bir hesaplama dizisinin sonundaki değerdir, bu yüzden grafiği tanımlanabilir olur. Örneğin $y = 2^x$ eşitliği $\mathfrak{N}$ içinde ancak ve ancak $a_0 = 1$, $i < x$ için $a_{i + 1} = 2 a_i$ ve $a_x = y$ olan bir $a_0, \dots, a_x$ dizisi varsa geçerlidir. @thm:inc-beta gereğince bu, ancak ve ancak şu formül
$$ \exists c \, \exists d \; \Bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; \bigl( B(c, d, i, w) \wedge B(c, d, S(i), w + w) \bigr) \wedge B(c, d, x, y) \Bigr) $$
$x$ ve $y$ için doğruysa geçerlidir. Aynı yöntem $p_i$ sayısını, $\langle a_1, \dots, a_k \rangle$ kodunu ve @prop:inc-derivation-check içindeki programın her adımını tanımlar. $\exists w$ niceleyicisi sınırlıdır, çünkü $\beta(c, d, i) \leq c$. Böylece formül, $\theta$ sınırlı olmak üzere $\exists c \, \exists d \; \theta$ biçimindedir ve $\mathfrak{N}$ içinde, $e$ sayısı $c$ ve $d$'yi sınırlamak üzere, bir $\Sigma_1$ formülü olan $\exists e \; \theta'$ ile denktir. Bundan çıkan sonucu @sec:inc-representable belirtir.

::: check chk:inc-beta
1. $i = 0, 1, 2, 3$ için $\beta(100, 2, i)$ değerlerini hesaplayın.
2. @thm:inc-beta teoreminin ispatı neden yalnızca her $i$ için $s \geq a_i$ değil, $s \geq k$ koşulunu da ister?
3. $2^x$ formülünün biçimine uyarak, $\mathfrak{N}$ içinde $\{(x, y) : y = x!\}$ kümesini tanımlayan bir formül yazın.
:::
