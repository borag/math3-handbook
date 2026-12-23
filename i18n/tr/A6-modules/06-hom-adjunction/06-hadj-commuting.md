---
title: Matris modülleri arasındaki dönüşümler
source: content/A6-modules/06-hom-adjunction/06-hadj-commuting.md
source_hash: "ae195180"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Değişmeli matrisler

$k$ bir cisim, $A$ bir $n \times n$ matris ve $B$ bir $m \times m$ matris olsun; ikisi de $k$ üzerindedir. Bunlar $k^n$ ve $k^m$ uzaylarını $V_A$ ve $V_B$ adlı $k[x]$-modüllerine dönüştürür (@def:canf-module-of-operator). $k$-doğrusal bir $X: k^n \to k^m$ dönüşümü bir $m \times n$ matristir. $X$, ancak ve ancak her $v$ için $X(Av) = B(Xv)$ ise $k[x]$-doğrusaldır, çünkü o zaman her $f$ polinomu için $X(f(A)v) = f(B)Xv$ olur. Yani şu eşitlik geçerlidir:
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) = \{ X \in k^{m \times n} : XA = BX \} . $$
$B = A$ için bu, $A$ ile değişmeli olan matrislerin halkasıdır, yani $V_A$'nın endomorfizma halkasıdır (@def:lmod-endomorphism-ring). Bölüm 1 bunu doğrusal denklemleri çözerek bulmuştu (@alg:lmod-commutant). Yapı teoremi bu halkanın boyutunu denklem çözmeden verir.

::: theorem thm:hadj-commuting-dimension ($XA = BX$ olan matrisler) {lean="none: the proof needs the rational canonical form and the dimension of Hom between cyclic modules over a polynomial ring, which Mathlib does not have"}
$A$'nın değişmez çarpanları $d_1 \mid \dots \mid d_s$, $B$'nin değişmez çarpanları $e_1 \mid \dots \mid e_t$ olsun. O zaman şu eşitlik geçerlidir:
$$ \dim_k \{ X \in k^{m \times n} : XA = BX \} = \sum_{i=1}^{s} \sum_{j=1}^{t} \deg \gcd(d_i, e_j) . $$
:::

::: proof
@thm:canf-rational gereğince $V_A \cong \bigoplus_i k[x]/(d_i)$ ve $V_B \cong \bigoplus_j k[x]/(e_j)$ olur. @prop:hadj-sums-products önermesinin 3. maddesi gereğince gruplar olarak şu izomorfizma vardır:
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) \cong \bigoplus_{i, j} \operatorname{Hom}_{k[x]}\bigl(k[x]/(d_i), k[x]/(e_j)\bigr) $$
$k[x]$ değişmeli olduğundan bu dönüşüm $k[x]$-doğrusaldır, dolayısıyla $k$ üzerinde vektör uzaylarının da bir izomorfizmasıdır. $k[x]$ esas ideal bölgesi için @prop:hadj-cyclic-hom önermesinin 2. maddesi gereğince her toplam terimi, $g_{ij} = \gcd(d_i, e_j)$ olmak üzere $k[x]/(g_{ij})$ ile izomorftur. Bu uzayın tabanı $1, x, \dots, x^{\deg g_{ij} - 1}$ olur.
:::

::: example ex:hadj-gcd-table (EBOB tablosu)
$A$'nın değişmez çarpanları $d_1 = x - 1$ ve $d_2 = (x - 1)^2(x - 2)$, $B$'nin değişmez çarpanları $e_1 = x - 2$ ve $e_2 = (x - 1)(x - 2)^2$ olsun. İkisi de $4 \times 4$'tür. EBOB'lar $1$, $x - 1$, $x - 2$ ve $(x - 1)(x - 2)$ olup dereceleri $0, 1, 1, 2$'dir. Yani $XA = BX$ olan $X$'lerin uzayının boyutu $16$ içinden $4$'tür. @fig:hadj-gcd-table tabloyu gösteriyor.
:::

::: figure fig:hadj-gcd-table {fig=a6-hadj-gcd-table width=0.8}
@ex:hadj-gcd-table örneğindeki değişmez çarpanlar için $\deg \gcd(d_i, e_j)$ tablosu. Satırlar $d_1 = x - 1$ ve $d_2 = (x - 1)^2(x - 2)$, sütunlar $e_1 = x - 2$ ve $e_2 = (x - 1)(x - 2)^2$ çarpanlarıdır. Her hücre EBOB'u ve derecesini gösterir. Dereceler toplamı $4$ eder; bu, $XA = BX$ olan $X$'lerin uzayının boyutudur.
:::

## Bir matrisle değişmeli olan matrisler

$B = A$ için $\gcd(d_i, d_j) = d_{\min(i, j)}$ olur. $(i, i)$ çifti için ve diğer $2(s - i)$ çift için küçük olan indis $i$'dir. Yani $A$ ile değişmeli olan matrisler şu boyutta bir uzay oluşturur:
$$ \sum_{i=1}^{s} \bigl(2(s - i) + 1\bigr) \deg d_i . $$ {#eq:hadj-commutant}
Bu sayı en az $\sum_i \deg d_i = n$ kadardır. $A$'nın polinomları $A$ ile değişmelidir. Bunlar $\deg d_s$ boyutunda bir uzay oluşturur; bu, minimal polinomun derecesidir (@cor:canf-char-min). $s = 1$ iken iki sayı da $n$'dir, dolayısıyla $A$ ile değişmeli olan her matris $A$'nın bir polinomudur.

$n$ boyutlu bir $J = \lambda I + N$ Jordan bloğunun tek bir değişmez çarpanı vardır: $(x - \lambda)^n$. Yani $J$ ile değişmeli olan matrisler $c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$ polinomlarıdır: her köşegen boyunca sabit olan üst üçgen matrisler. @fig:hadj-commuting bunları gösteriyor.

::: figure fig:hadj-commuting {fig=a6-hadj-commuting width=0.95}
Nilpotent Jordan matrisleriyle değişmeli olan matrisler. (a) $4$ boyutlu tek bir blok için: $XJ = JX$ olan bir $X$ matrisi her köşegen boyunca sabittir ve köşegenin altında $0$'dır; $4$ serbest elemanı vardır. (b) $2$ ve $1$ boyutlu bloklar için: değişmeli matrisler $\begin{bmatrix} a & b & c \\ 0 & a & 0 \\ 0 & d & e \end{bmatrix}$ biçimindedir ve $5$ serbest elemanı vardır; bu, $p = (2, 1)$ için $\sum_{i, j} \min(p_i, p_j)$ sayısıdır.
:::

Jordan blokları $p_1 \geq \dots \geq p_s$ boyutlarında olan nilpotent bir matris için değişmez çarpanlar $x^{p_s} \mid \dots \mid x^{p_1}$ olur. Boyut $\sum_{i, j} \min(p_i, p_j)$ kadardır. $(2, 1)$ blokları için bu $2 + 1 + 1 + 1 = 5$ eder; @fig:hadj-commuting içindeki gibi.

## Sylvester denklemi

$L(X) = XA - BX$ dönüşümü $k^{m \times n}$ üzerinde doğrusaldır. Çekirdeği $\operatorname{Hom}_{k[x]}(V_A, V_B)$'dir. Yani her $\gcd(d_i, e_j)$ değeri $1$ ise $XA - BX = C$ denkleminin her $C$ için tek bir çözümü vardır. $d_i \mid d_s$ ve $e_j \mid e_t$ olduğundan bu, ancak ve ancak $d_s$ ve $e_t$ minimal polinomları aralarında asal ise geçerlidir. EBOB, $k$ büyüdüğünde değişmez; çünkü Öklid algoritması onu verir. Dolayısıyla koşul, $k$'yi içeren cebirsel kapalı bir cisimde $A$ ve $B$'nin ortak özdeğerinin olmamasıdır. $\mathbb{C}$ üzerinde bu, $-B$ ve $A$ matrisleri için @cor:tp-sylvester sonucudur. Buradaki ispat her cisim üzerinde geçerlidir.

Örneğin $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $B = \operatorname{diag}(1, 2)$ olsun. O zaman $d_1 = (x - 1)^2$, $e_1 = (x - 1)(x - 2)$ ve EBOB $x - 1$'dir. Yani $XA = BX$ çözümleri $X = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ile gerilen bir doğru oluşturur ve $XA - BX = C$ denkleminin bazı $C$ için çözümü yoktur.

::: algorithm alg:hadj-commutant-dimension ($XA = BX$ olan $X$'lerin uzayının boyutu) {lean="none: the proof that the method is correct rests on the dimension formula for the matrices X with XA = BX, which is not in Lean yet"}
Girdi: $\mathbb{Q}$ üzerinde bir $n \times n$ matris $A$ ve bir $m \times m$ matris $B$. Çıktı: iki yolla hesaplanan $\dim \{X : XA = BX\}$.

1. $X$'in elemanlarında $mn \times mn$ sistemini kurun: $(XA - BX)_{ij} = \sum_l X_{il} A_{lj} - \sum_l B_{il} X_{lj}$
2. $D_1 \gets mn -$ sistemin rankı (satır indirgemeyle)
3. $d_1, \dots, d_s \gets$ $A$'nın değişmez çarpanları, $e_1, \dots, e_t \gets$ $B$'ninkiler (@alg:canf-rational)
4. $D_2 \gets \sum_{i, j} \deg \gcd(d_i, e_j)$
5. $D_1$ ve $D_2$'yi döndürün
:::

@thm:hadj-commuting-dimension gereğince $D_1 = D_2$ olur. `examples/A6/hom` içindeki `EliminationDim` fonksiyonu 1. adımdaki sistemi kurar, `GcdDim` ise 3. ve 4. adımları izler. `TestRandom` testi bunları katlı özdeğerleri olan rastgele matrislerde karşılaştırır.

```go file=examples/A6/hom/hom.go region=system
n, m := len(a), len(b)
sys := make([][]*big.Rat, 0, m*n)
for i := 0; i < m; i++ {
    for j := 0; j < n; j++ {
        row := make([]*big.Rat, m*n)
        for t := range row {
            row[t] = new(big.Rat)
        }
        for l := 0; l < n; l++ { // (XA)_ij = sum_l X_il A_lj
            row[i*n+l].Add(row[i*n+l], a[l][j])
        }
        for l := 0; l < m; l++ { // (BX)_ij = sum_l B_il X_lj
            row[l*n+j].Sub(row[l*n+j], b[i][l])
        }
        sys = append(sys, row)
    }
}
return len(modules.NullSpace[*big.Rat](field.Q{}, sys, m*n))
```

::: check chk:hadj-commuting
1. $\operatorname{diag}(2, 2, 3, 3, 3)$ ile değişmeli olan matrislerin uzayının boyutunu @eq:hadj-commutant eşitliğinden ve doğrudan bulun.
2. $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ile değişmeli olan bütün $2 \times 2$ matrisleri bulun.
3. $X \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} - \lambda X = C$ denkleminin her $C$ için tek bir $X \in k^{1 \times 2}$ çözümü olması hangi $\lambda$ değerleri için geçerlidir?
:::
