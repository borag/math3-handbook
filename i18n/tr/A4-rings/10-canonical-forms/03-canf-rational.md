---
title: Rasyonel kanonik biçim
source: content/A4-rings/10-canonical-forms/03-canf-rational.md
source_hash: "e69bd5ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi Bölüm 9'daki yapı teoremini $V_A$ üzerine uygulayalım. $F[x]$ halkası bir esas ideal bölgesidir ve $V_A$ sonlu üreteçlidir, bu yüzden @thm:snf-structure uygulanabilir. A2'deki rasyonel kanonik biçim, teoremin kendi önerdiği tabanda söylediği şeydir.

::: definition def:canf-rational-form (Bir matrisin rasyonel biçimi)
$A$, $F$ üzerinde bir $n \times n$ matris olsun. Değişmez çarpanları $d_1 \mid d_2 \mid \dots \mid d_s$ olsun; bunlar $xI - A$ matrisinin Smith normal biçimindeki, derecesi en az $1$ olan monik köşegen elemanlarıdır.
$$ R(A) = C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s) $$
matrisi, $A$'nın [[rational-canonical-form|rasyonel kanonik biçimi]]dir. Burada $C(d)$, A2'deki eşlik matrisidir (@def:rcf-companion). $d = x^k + a_{k-1}x^{k-1} + \dots + a_0$ için köşegenin altında birler ve son sütunda $-a_0, \dots, -a_{k-1}$ bulunur.
:::

::: lean def:canf-rational-form
:::

İlk adım, devirli bir toplam teriminin tabanıdır.

::: lemma lem:canf-companion-basis (Devirli bir modül ve eşlik matrisi)
$d = x^k + a_{k-1}x^{k-1} + \dots + a_0$, $k \geq 1$ dereceli monik bir polinom olsun ve $\bar f$, $f$'in $F[x]/(d)$ içindeki sınıfı olsun. $\bar 1, \bar x, \dots, \bar x^{k-1}$ sınıfları, $F[x]/(d)$'nin $F$ üzerinde bir tabanını oluşturur. Bu tabanda $x$ ile çarpmanın matrisi $C(d)$'dir.
:::

::: proof
Her $f$'in $d$ ile bölümünden kalan $r$, $k$'dan küçük derecelidir ve $\bar f = \bar r$ olur, bu yüzden sınıflar $F[x]/(d)$'yi gerer. $c_0 \bar 1 + \dots + c_{k-1}\bar x^{k-1} = 0$ ise $d$, derecesi $k$'dan küçük bir polinomu böler, dolayısıyla bu polinom $0$'dır ve bütün $c_i = 0$ olur. $x$ ile çarpma, $i < k - 1$ için $\bar x^{i}$ sınıfını $\bar x^{i+1}$ sınıfına götürür: bunlar köşegenin altındaki birlerdir. $\bar x^{k-1}$ sınıfını $\bar x^k = -a_0 \bar 1 - \dots - a_{k-1}\bar x^{k-1}$ sınıfına götürür: bu da son sütundur.
:::

::: lean lem:canf-companion-basis
:::

::: theorem thm:canf-rational (Rasyonel kanonik biçim)
$A$, $F$ cismi üzerinde değişmez çarpanları $d_1 \mid \dots \mid d_s$ olan bir $n \times n$ matris olsun. O zaman $F[x]$-modülleri olarak
$$ V_A \cong F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) $$
olur ve $A$, $R(A)$'ya benzerdir. $A$, derecesi en az $1$ olan monik $e_i$ polinomları ve $e_1 \mid \dots \mid e_t$ olmak üzere $C(e_1) \oplus \dots \oplus C(e_t)$ matrisine benzerse, $t = s$ ve her $i$ için $e_i = d_i$ olur.
:::

::: proof
@thm:canf-presentation gereğince $xI - A$, $V_A$'yı sunar. Onun Smith normal biçimi $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ de $V_A$'yı sunar (@prop:modh-change-presentation). Böylece şu izomorfizma vardır:
$$ V_A \cong \big(F[x]/(1)\big)^{n - s} \oplus F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) , $$
ve $F[x]/(1) = 0$ olur. Toplam terimleri için @lem:canf-companion-basis içindeki tabanları bir araya koyun. Sonuç, $V_A$'nın $F$ üzerinde bir tabanıdır ve $x$ bu tabanda $R(A)$ ile etki eder. $x$, $V_A$ üzerinde $A$ olarak etki ettiği için $A$ ve $R(A)$ aynı operatörün iki tabandaki matrisleridir, yani benzerdir.

Tekliği göstermek için $A$'nın $B = C(e_1) \oplus \dots \oplus C(e_t)$ matrisine benzer olduğunu varsayın. O zaman $V_A \cong V_B$ olur (@prop:modh-operator-presentation ya da doğrudan: $B = S^{-1}AS$ olacak biçimde bir $S$, $V_B$'den $V_A$'ya $v \mapsto Sv$ izomorfizmasını verir). @lem:canf-companion-basis gereğince $V_B \cong F[x]/(e_1) \oplus \dots \oplus F[x]/(e_t)$ olur. Dereceleri en az $1$ olduğu için $e_i$'ler tersinir eleman değildir. Böylece iki liste de aynı modülün değişmez çarpanlarıdır ve ikisi de monik olduğundan @thm:snf-uniqueness, $t = s$ ve $e_i = d_i$ sonucunu verir.
:::

Bu, A2'deki @thm:rcf-rational-form teoremidir. Varlık kısmı A2'deki ispattır, yalnızca artık modüller diliyle yazılmıştır. Teklik kısmı yenidir. A2 onu $xI - A$ matrisinin minörlerinden, yani matrislerin bir özelliğinden almıştı. Burada ise teklik, $V_A$ modülünün bir özelliği olan @thm:snf-uniqueness teoreminden gelir ve hiçbir matris işe karışmaz. @thm:snf-structure yerine @thm:snf-elementary ile aynı argüman, A2'deki elemanter bölenler biçimini verir (@thm:rcf-elementary-form): $A$, bütün $q$ elemanter bölenleri üzerinden alınan $C(q)$ matrislerinin direkt toplamına benzerdir.

::: example ex:canf-rational (Bir matrisin iki blok biçimi)
$\mathbb{Q}$ üzerinde, boyutu $4$ olan $B = I_2 \oplus \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisini alın. O zaman $xI - B$ matrisi, $\operatorname{diag}(x - 1, x - 1)$ ile onun yanında duran, determinantı $x^2 + 1$ olan ve elemanlarından biri tersinir eleman olan $2 \times 2$ bir bloktan oluşur. Dolayısıyla $xI - B$, $\operatorname{diag}(1, x - 1, x - 1, x^2 + 1)$ matrisine denktir. $x - 1$, $x^2 + 1$'i bölmediği için bu köşegen Smith normal biçiminde değildir. @prop:snf-crt-split gereğince şu izomorfizma vardır:
$$ V_B \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/\big((x - 1)(x^2 + 1)\big) . $$
Böylece elemanter bölenler $x - 1$, $x - 1$, $x^2 + 1$'dir ve değişmez çarpanlar $d_1 = x - 1$ ile $d_2 = (x - 1)(x^2 + 1) = x^3 - x^2 + x - 1$'dir. @fig:canf-companion-blocks içindeki resim iki biçimi gösteriyor:
$$ R(B) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 1 \end{pmatrix} , \qquad C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1) = B . $$
:::

::: figure fig:canf-companion-blocks {fig=a4-canf-companion-blocks width=0.9}
@ex:canf-rational içindeki $B$ matrisinin iki blok biçimi. Solda: her değişmez çarpan için bir blok içeren rasyonel kanonik biçim $C(x - 1) \oplus C(x^3 - x^2 + x - 1)$. Sağda: her elemanter bölen için bir blok içeren elemanter bölenler biçimi $C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1)$.
:::

İspat aynı zamanda bir yöntemdir. $xI - A$ matrisinin Smith normal biçimini $F[x]$ üzerinde @alg:snf-smith ile hesaplarız, derecesi en az $1$ olan köşegen elemanlarını tutarız ve onların eşlik matrislerini yazarız.

::: algorithm alg:canf-rational (Rasyonel kanonik biçim)
Girdi: $\mathbb{Q}$ üzerinde bir $n \times n$ matris $A$. Çıktı: $A$'nın değişmez çarpanları $d_1 \mid \dots \mid d_s$ ve $R(A)$ matrisi.

1. $\mathbb{Q}[x]$ üzerinde $xI - A$ matrisini oluşturun
2. @alg:snf-smith algoritmasıyla bu matrisin Smith normal biçimini, monik $e_i$ ile $\operatorname{diag}(e_1, \dots, e_n)$ olarak bulun
3. Derecesi en az $1$ olan $e_i$'ler sırasıyla $d_1, \dots, d_s$ olsun
4. Her $i$ için $C(d_i)$ matrisini yazın
5. $d_1, \dots, d_s$ ve $C(d_1) \oplus \dots \oplus C(d_s)$ matrisini döndürün
:::

`examples/A4/canonical` paketi bu algoritmayı izler. 2. adım için Bölüm 9'daki `smith.QX` halkasıyla `smith.Smith` çağrısını yapar. Testleri rastgele $A$ matrisleri ve rastgele tersinir $S$ matrisleri alır; $SAS^{-1}$ matrisinin değişmez çarpanlarının $A$'nınkilerle aynı olduğunu, bunların çarpımının $\det(xI - A)$ olduğunu ve $A$'nın $R(A)$'ya benzer olduğunu kontrol eder.

```go file=examples/A4/canonical/canonical.go region=rational
// InvariantFactors returns the invariant factors d_1 | d_2 | ... | d_s of a:
// the monic diagonal entries of degree at least 1 of the Smith normal form
// of x I - a over Q[x].
func InvariantFactors(a Matrix) []smith.Poly {
    var ds []smith.Poly
    for _, d := range smith.Smith[smith.Poly](smith.QX{}, CharMatrix(a)).Diagonal() {
        if d.Deg() >= 1 {
            ds = append(ds, d)
        }
    }
    return ds
}

// Companion returns the companion matrix of a monic polynomial p of degree
// d >= 1: ones below the diagonal and -a_0, ..., -a_{d-1} in the last column.
func Companion(p smith.Poly) Matrix {
    d := p.Deg()
    c := Zero(d)
    for i := 1; i < d; i++ {
        c[i][i-1].SetInt64(1)
    }
    for i := range d {
        c[i][d-1].Neg(p[i])
    }
    return c
}

// BlockDiagonal returns the block diagonal matrix with the given blocks.
func BlockDiagonal(blocks []Matrix) Matrix {
    n := 0
    for _, b := range blocks {
        n += len(b)
    }
    m := Zero(n)
    at := 0
    for _, b := range blocks {
        for i := range b {
            for j := range b {
                m[at+i][at+j].Set(b[i][j])
            }
        }
        at += len(b)
    }
    return m
}

// Rational returns the rational canonical form of a, the block diagonal
// matrix C(d_1) + ... + C(d_s) of the companion matrices of its invariant
// factors.
func Rational(a Matrix) Matrix {
    var blocks []Matrix
    for _, d := range InvariantFactors(a) {
        blocks = append(blocks, Companion(d))
    }
    return BlockDiagonal(blocks)
}
```

::: check chk:canf-rational
1. Değişmez çarpanları $x - 2$, $x - 2$ ve $(x - 2)(x^2 + 3)$ olan $5 \times 5$ bir $A$ matrisi için $R(A)$ matrisini yazın.
2. Bir $A$ matrisi için $R(A) = A$ olsun. $A$ hakkında ne söyleyebilirsiniz?
3. $F$ üzerinde hangi $2 \times 2$ matrislerin iki değişmez çarpanı vardır?
:::
