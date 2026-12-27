---
title: Fitting idealleri
source: content/A6-modules/08-tensor-algebras/05-talg-fitting.md
source_hash: "d540cea8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Minörlerin idealleri

Bir esas ideal bölgesi üzerinde @prop:snf-minors, değişmez çarpanları bir sunum matrisinin minörlerinden okur. Başka halkalar üzerinde Smith biçimi olmayabilir, ama Fitting, minörlerin ideallerinin yalnızca modüle bağlı olduğunu gösterdi [@fitting1936].

$R$ üzerinde bir $B$ matrisi için $I_r(B)$, $r \times r$ minörlerinin ürettiği ideal olsun. $I_0(B) = R$ olsun ve $B$'nin $r \times r$ alt matrisi yoksa $I_r(B) = 0$ olsun. Bir sütun boyunca açılım $I_r(B) \subseteq I_{r-1}(B)$ verir. $M$ modülü $m_1, \dots, m_n$ ile üretilsin. Bağıntılar, yani $\sum_i v_i m_i = 0$ olan $v \in R^n$ vektörleri, bir $K$ alt modülü oluşturur ve $M \cong R^n / K$ olur.

::: definition def:talg-fitting-ideal (Fitting idealleri)
$M$ modülü $m_1, \dots, m_n$ ile üretilsin ve bağıntıların modülü $K$ olsun. $0 \leq j < n$ için **Fitting ideali** (Fitting ideal) $\operatorname{Fitt}_j(M)$, sütunları $K$ içinde olan bütün $n \times p$ matrislerin, bütün $p$ değerleri için, $(n - j) \times (n - j)$ minörlerinin ürettiği idealdir. $j \geq n$ için $\operatorname{Fitt}_j(M) = R$ alın. Böylece şu kapsamalar vardır:
$$ \operatorname{Fitt}_0(M) \subseteq \operatorname{Fitt}_1(M) \subseteq \operatorname{Fitt}_2(M) \subseteq \dots \subseteq R . $$
:::

::: lean def:talg-fitting-ideal
:::

Uygulamada, sütunları $K$'yi üreten bir $A$ sunum matrisi kullanırız (@def:modh-presentation).

::: lemma lem:talg-fitting-matrix (Bir sunum matrisinin minörleri) {lean="none: Mathlib has no Fitting ideals, and a change of the presentation matrix needs a long argument on minors"}
$n \times k$ boyutlu bir $A$ matrisinin sütunları, $m_1, \dots, m_n$ için $K$ bağıntılarını üretsin. O zaman $0 \leq j < n$ için $\operatorname{Fitt}_j(M) = I_{n-j}(A)$ olur. $B$ ve $C$ matrisleri için $I_r(BC) \subseteq I_r(B)$ olur ve her tersinir $P$ için $I_r(PB) = I_r(B)$ olur.
:::

::: proof
$BC$'nin bir $r \times r$ alt matrisinin her sütunu, $B$'nin aynı satırlardaki sütunlarının bir bileşimidir. Determinantı her sütunda doğrusallıkla açın: her terim, $B$'nin bir $r \times r$ minörünün katıdır. Böylece $I_r(BC) \subseteq I_r(B)$ olur. Aynı argüman satırlarla $I_r(PB) \subseteq I_r(B)$ verir. Öbür kapsama için bunu $P^{-1}$'e uygulayın. $A$'nın sütunları $K$ içinde olduğundan $I_{n-j}(A) \subseteq \operatorname{Fitt}_j(M)$ olur. $B$'nin sütunları $K$ içindeyse $B = AC$ olur, dolayısıyla $I_{n-j}(B) \subseteq I_{n-j}(A)$ olur.
:::

## İdealler üreteçlere bağlı değildir

::: theorem thm:talg-fitting-invariant (Fitting idealleri değişmezdir) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
$M$ sonlu üreteçli bir modül olsun. $\operatorname{Fitt}_j(M)$ idealleri üreteçlerin seçimine bağlı değildir. İzomorf modüllerin Fitting idealleri aynıdır.
:::

::: proof
Önce bir $y = \sum_i c_i m_i$ üreteci ekleyin. Bir $(v, s) \in R^{n+1}$ vektörü, ancak ve ancak $v + sc \in K$ ise yeni bir bağıntıdır. Yani yeni bağıntılar, $v \in K$ olan $(v, 0)$ vektörleri ve $(-c, 1)$ ile gerilir. Yeni bağıntıların her matrisi, bir $C$ için $B'C$ biçimindedir. Burada $B'$ şu matristir:
$$ B' = \begin{bmatrix} B & -c \\ 0 & 1 \end{bmatrix} \qquad \text{burada } B \text{ matrisinin sütunları şu modüldedir: } K . $$
Her $i \leq n$ için son satırın $c_i$ katını $i$. satıra ekleyin. Bu, tersinir bir $P$ ile $B' \mapsto PB'$ işlemidir ve $B'' = \begin{bmatrix} B & 0 \\ 0 & 1 \end{bmatrix}$ verir. $B''$'nin bir $(r + 1) \times (r + 1)$ minörü, $B$'nin bir $r \times r$ minörüdür, ya da $0$'dır, ya da $B$'nin bir $(r + 1) \times (r + 1)$ minörüdür. Böylece @lem:talg-fitting-matrix gereğince $I_{r+1}(B'C) \subseteq I_{r+1}(B') = I_{r+1}(B'') = I_r(B)$ olur ve $B'$ kendisi yeni bağıntıların bir matrisidir. $r = n - j$ alınca yeni $\operatorname{Fitt}_j$ eskisiyle aynıdır.

İki üreteç kümesi için, ikinci kümeyi birinciye birer birer ekleyin, birinciyi de ikinciye ekleyin. İkisi de birleşimi iki farklı sırayla verir. @lem:talg-fitting-matrix gereğince bir permütasyon matrisi $P$ idealleri değiştirmez, dolayısıyla idealler aynıdır. Bir izomorfizma, üreteçleri ve bağıntıları korur.
:::

$M$'nin $j$ üreteci varsa $\operatorname{Fitt}_j(M) = R$ olur. Dolayısıyla $\operatorname{Fitt}_j(M) \neq R$ ise $M$'nin $j$'den fazla üretece ihtiyacı vardır. $\operatorname{Ann}(M) = \{r \in R : rM = 0\}$ olsun.

::: proposition prop:talg-fitting-annihilator ($\operatorname{Fitt}_0$ ideali modülü sıfırlar) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
Her sonlu üreteçli $M$ modülü için $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$ olur.
:::

::: proof
$B$, sütunları $K$ içinde olan $n \times n$ bir matris olsun ve $m$ üreteçlerin sütunu olsun. O zaman $B^{\mathsf{T}} m = 0$ olur. $\operatorname{adj}(B^{\mathsf{T}})$ ile çarpın: @eq:talg-adjugate gereğince $(\det B)\, m_i = 0$ olur.
:::

## Örnekler

Bir esas ideal bölgesi üzerinde, $M$ modülünün sunum matrisi $\operatorname{diag}(d_1, \dots, d_n)$ ve $d_1 \mid d_2 \mid \dots \mid d_n$ ise @prop:snf-minors şunu verir:
$$ \operatorname{Fitt}_j(M) = (d_1 d_2 \cdots d_{n-j}) \qquad (0 \leq j \leq n) . $$ {#eq:talg-fitting-pid}
Böylece Fitting idealleri $M$'yi izomorfizma farkıyla belirler (@exr:talg-fitting1936).

::: example ex:talg-fitting-zmzn ($\mathbb{Z}/m \oplus \mathbb{Z}/n$ grupları)
$\operatorname{diag}(m, n)$ sunum matrisi şunu verir:
$$ \operatorname{Fitt}_0 = (mn) , \qquad \operatorname{Fitt}_1 = (m, n) = (\gcd(m, n)) , \qquad \operatorname{Fitt}_2 = \mathbb{Z} . $$
Böylece $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ ve $\mathbb{Z}/2 \oplus \mathbb{Z}/12$ gruplarının ikisi de $(24) \subseteq (2) \subseteq \mathbb{Z}$ verir ve bunlar izomorftur. $\mathbb{Z}/24$ için $\operatorname{Fitt}_1 = \mathbb{Z}$ olduğundan o farklıdır.
:::

::: example ex:talg-fitting-xy ($k[x, y]$ üzerinde iki modül)
$k$ bir cisim ve $R = k[x, y]$ olsun. $k = R/(x, y)$ modülünün sunum matrisi $\begin{bmatrix} x & y \end{bmatrix}$ olduğundan $\operatorname{Fitt}_0(k) = (x, y)$ olur; bu ideal sıfırlayandır. Ayrıca $\operatorname{Fitt}_1(k) = R$ olur.

Şimdi $x$ ve $y$ üreteçleriyle $I = (x, y)$ alın. $ax + by = 0$ ise asal $x$, $by$'yi böler, dolayısıyla $b = xg$ ve $a = -yg$ olur. Böylece sunum matrisi $(-y, x)$ sütunudur ve $2 \times 2$ minörü yoktur. Dolayısıyla şu idealler bulunur:
$$ \operatorname{Fitt}_0(I) = 0 , \qquad \operatorname{Fitt}_1(I) = (x, y) , \qquad \operatorname{Fitt}_2(I) = R . $$
$\operatorname{Fitt}_1(I) \neq R$ olduğundan $I$ esas değildir: bu, @prop:pring-not-principal önermesini yeniden ispatlar.
:::

## Tam sayılar üzerinde hesaplama

::: algorithm alg:talg-fitting (Tam sayılar üzerinde Fitting idealleri) {lean="none: the proof that the method is correct rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
Girdi: $n \times k$ boyutlu bir tam sayı matrisi $A$. Çıktı: $\operatorname{Fitt}_j(\mathbb{Z}^n / A\mathbb{Z}^k) = (g_j)$ olacak şekilde $g_0, \dots, g_n \geq 0$ tam sayıları.

1. $j = 0, 1, \dots, n$ için:
2. $\quad r \gets n - j$; $r = 0$ ise $g_j \gets 1$ yapın ve sonraki $j$'ye geçin
3. $\quad g_j \gets 0$
4. $\quad$ $r$ satırdan oluşan her küme ve $r$ sütundan oluşan her küme için: $g_j \gets \gcd(g_j, \text{minör})$
5. $g_0, \dots, g_n$ değerlerini döndürün
:::

$\mathbb{Z}$ içinde birkaç tam sayının ürettiği ideal, bunların en büyük ortak böleni tarafından üretilir. Bu yüzden algoritma @lem:talg-fitting-matrix gereğince doğrudur. Her $j$ için $\binom{n}{r}\binom{k}{r}$ minör hesaplar (@fig:talg-fitting). `examples/A6/algebras` içindeki `Fitting` fonksiyonu onu izler:

```go file=examples/A6/algebras/algebras.go region=fitting
r := n - j
if r == 0 {
    g[j] = 1 // the empty minor is 1
    continue
}
for _, rows := range subsets(n, r) {
    for _, cols := range subsets(k, r) {
        m := make([][]int64, r)
        for p, i := range rows {
            for _, l := range cols {
                m[p] = append(m[p], a[i][l])
            }
        }
        g[j] = gcd(g[j], Det(m))
    }
}
```

::: figure fig:talg-fitting {fig=a6-talg-fitting width=0.95}
Sunum matrisi $A = \begin{bmatrix} 2 & 0 & 6 \\ 0 & 4 & 2 \end{bmatrix}$ olan $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$ grubu. $i$ ve $j$ sütunlarındaki $2 \times 2$ minörler $[ij]$, $\operatorname{Fitt}_0(M) = (4)$ verir ve elemanlar $\operatorname{Fitt}_1(M) = (2)$ verir. @eq:talg-fitting-pid gereğince $d_1 = 2$ ve $d_1 d_2 = 4$ olur.
:::

::: check chk:talg-fitting
1. $\mathbb{Z}$ üzerinde $\mathbb{Z}/6 \oplus \mathbb{Z}/10$ grubunun Fitting ideallerini bulun ve grubu Smith biçiminde yazın.
2. $\mathbb{Z}$-modülü $\mathbb{Z}^2$ ve $\mathbb{Z} \oplus \mathbb{Z}/5$ için Fitting ideallerini bulun.
3. $R = k[x]$ olsun. $R/(x^2)$ ve $R/(x) \oplus R/(x)$ için Fitting ideallerini bulun.
:::
