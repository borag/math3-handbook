---
title: Hermite integrali
source: content/T8-diophantine-approximation/03-liouville-e-pi/04-dliu-hermite.md
source_hash: "5b301a17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün $qe^k - p_k$ sayılarının küçük olduğu $q, p_1, \dots, p_m$ tam sayılarını istiyoruz. Tekrarlanan kısmi integrasyon bunları üretir.

Karmaşık katsayılı bir $f$ polinomu için şunu tanımlayalım:
$$ F(z) = f(z) + f'(z) + f''(z) + \dots $$ {#eq:dliu-sum-derivatives}
Toplam sonludur. Tanım $F - F' = f$ verir.

::: lemma lem:dliu-hermite-identity (Hermite özdeşliği) {lean="none: exercise exr:dliu-lean proves the real case"}
$f \in \mathbb{C}[x]$ ve $t \in \mathbb{C}$ olsun. $0$'dan $t$'ye giden doğru parçası boyunca integral alalım. O zaman şu geçerlidir:
$$ I(t) = \int_0^te^{t-u}f(u)\,du = e^tF(0) - F(t) . $$ {#eq:dliu-hermite-identity}
Doğru parçası üzerinde $\lvert f(u)\rvert \leq M$ ise $\lvert I(t)\rvert \leq \lvert t\rvert e^{\lvert t\rvert}M$ olur.
:::

::: proof
$G(u) = -e^{t-u}F(u)$ olsun. O zaman $G'(u) = e^{t-u}(F(u) - F'(u)) = e^{t-u}f(u)$ olur. Demek ki $G$, integrali alınan fonksiyonun $\mathbb{C}$ üzerinde bir ilkelidir ve @thm:cint-primitive-integral gereğince $I(t) = G(t) - G(0) = -F(t) + e^tF(0)$ olur. Doğru parçası üzerinde $\lvert t - u\rvert \leq \lvert t\rvert$ olduğundan $\lvert e^{t-u}\rvert \leq e^{\lvert t\rvert}$ olur. Uzunluk kestirimi (@thm:cint-estimate) sınırı verir.
:::

@eq:dliu-hermite-identity eşitliğinin sol tarafı küçük olabilir, sağ tarafı ise $qe^t - p$ biçimindedir. $f$ tam sayı katsayılıysa ve $t$ bir tam sayıysa, $q = F(0)$ ve $p = F(t)$ tam sayıdır. İntegrali nasıl küçük yaparız? $F(0)$ ile $F(t)$'nin bir ortak bölenine bölebiliriz. $f$'nin yüksek mertebeden bir sıfırı böyle bir bölen üretir.

::: lemma lem:dliu-factorials (Sıfırlar faktöriyel verir) {lean="none: Mathlib has it inside LindemannWeierstrass.exp_polynomial_approx"}
$f \in \mathbb{Z}[x]$ ve $k \in \mathbb{Z}$ olsun.

1. $f(x + k) = \sum_jc_jx^j$ ise $F(k) = \sum_jj!\,c_j$ olur.
2. $(x - k)^s$, $\mathbb{Z}[x]$ içinde $f$'yi bölüyorsa $s!$, $F(k)$'yi böler.
:::

::: proof
(1) Polinomlar için Taylor formülü gereğince $f^{(j)}(k) = j!\,c_j$ olur. Bu sayıları toplayın. (2) Bu koşul altında $j < s$ için $c_j = 0$ olur. $j \geq s$ için $s!$ sayısı $j!$'i böler.
:::

## $e$'nin kuvvetleri için kesirler

$m \geq 1$ ve $s \geq 1$ olsun. $1, \dots, m$ noktalarının her birinde $s$ mertebeli bir sıfırı ve $0$'da $s - 1$ mertebeli bir sıfırı olan bir polinom seçeriz:
$$ f(x) = x^{s-1}(x-1)^s(x-2)^s \cdots (x-m)^s . $$ {#eq:dliu-hermite-function}
@fig:dliu-hermite-function bir durumu gösteriyor. Fonksiyon, sıfırlarının yakınında yassı, sıfırlarının arasında küçüktür.

::: figure fig:dliu-hermite-function {fig=t8-dliu-hermite-function width=0.8}
$f(x) = x^2(x-1)^3(x-2)^3$ polinomu, yani $m = 2$, $s = 3$ durumu. Boyalı alan, $e^{1-u}$ çarpanı uygulanmadan önceki $I(1)$'dir.
:::

::: proposition prop:dliu-hermite-fractions (Hermite kesirleri) {lean="none: Mathlib has the version LindemannWeierstrass.exp_polynomial_approx"}
$f$, @eq:dliu-hermite-function eşitliğindeki gibi olsun ve şunları tanımlayalım:
$$ Q = \frac{F(0)}{(s-1)!}, \qquad P_k = \frac{F(k)}{(s-1)!} \qquad (1 \leq k \leq m) . $$

1. $Q$ ve $P_1, \dots, P_m$ tam sayıdır ve $s$ her $P_k$'yi böler.
2. $s$ modülüne göre $Q \equiv \bigl((-1)^mm!\bigr)^s$ olur.
3. $\displaystyle\lvert Qe^k - P_k\rvert \leq ke^k\frac{m^{(m+1)s-1}}{(s-1)!}$ olur ve $m$ sabitken bu sınır $s \to \infty$ için $0$'a yakınsar.
:::

::: proof
(1) @lem:dliu-factorials gereğince $(s-1)!$, $F(0)$'ı böler ve $1 \leq k \leq m$ için $s!$, $F(k)$'yi böler. (2) $f = \sum_jc_jx^j$ yazalım. O zaman $F(0) = \sum_{j \geq s-1}j!\,c_j$ olur. $j \geq s$ olan terimler $s!$ ile bölünür. İlk katsayı, $\prod_k(x-k)^s$ çarpımının $0$'daki değeridir, dolayısıyla $c_{s-1} = ((-1)^mm!)^s$ olur. $(s-1)!$'e bölün.

(3) @lem:dliu-hermite-identity gereğince sol taraf $\lvert I(k)\rvert/(s-1)!$'dir. $[0, m]$ üzerinde $f$'nin $(m+1)s - 1$ doğrusal çarpanının her biri mutlak değerce en çok $m$'dir. Bu yüzden orada $\lvert f\rvert \leq m^{(m+1)s-1}$ olur. Faktöriyel, her $C^s$ kuvvetinden daha hızlı büyür.
:::

@prop:dliu-criterion ölçütünün istediği gibi, tam sayıların ortak bir $Q$ paydası vardır. Sıfırdan farklı tam sayıyı madde 2 verecektir.

::: example ex:dliu-first-fractions ($e$ için ilk kesirler)
$m = 1$ olsun. $s = 2$ için $f(x) = x(x-1)^2 = x^3 - 2x^2 + x$ ve şu eşitlik geçerlidir:
$$ F(x) = (x^3 - 2x^2 + x) + (3x^2 - 4x + 1) + (6x - 4) + 6 = x^3 + x^2 + 3x + 3 . $$
Demek ki $Q = F(0) = 3$, $P_1 = F(1) = 8$ ve $3e - 8 = 0.1548\ldots$

$s = 3$ için $f(x) = x^2(x-1)^3 = x^5 - 3x^4 + 3x^3 - x^2$ olur. @lem:dliu-factorials gereğince $F(0) = 120 - 72 + 18 - 2 = 64$ olur. $F(1)$ için $f(x+1) = (x+1)^2x^3 = x^5 + 2x^4 + x^3$ eşitliğini kullanın, buradan $F(1) = 120 + 48 + 6 = 174$ çıkar. $2! = 2$ ile bölmek $Q = 32$, $P_1 = 87$ ve $32e - 87 = -0.0149\ldots$ verir. $\frac83$ ve $\frac{87}{32}$ kesirleri $e$'nin yakınsayanlarıdır.
:::

::: example ex:dliu-hermite-two ($e$ ve $e^2$ için kesirler)
$m = 2$ ve $s = 5$ olsun. O zaman değerler şunlardır:
$$ Q = 1214222672, \qquad P_1 = 3300599425, \qquad P_2 = 8971959440 , $$
ve $Qe - P_1$ ile $Qe^2 - P_2$ formları yaklaşık olarak $0.00059$ ve $0.0015$'tir. Madde 1'in söylediği gibi, her iki pay da $0$ ya da $5$ ile biter.
:::

Sayılar kısa bir programdan geliyor. Program, @lem:dliu-factorials içindeki gibi, $f(x+k)$'nin katsayılarıyla çalışır.

```go file=examples/T8/hermite/dliu_fractions.go region=values
// DerivativeSum returns F(k) = f(k) + f'(k) + ... for the coefficients c of f.
func DerivativeSum(c []*big.Int, k int64) *big.Int {
    c, x := append([]*big.Int(nil), c...), big.NewInt(k)
    sum, fact := new(big.Int), big.NewInt(1)
    for i := range c {
        for j := len(c) - 2; j >= i; j-- {
            c[j] = new(big.Int).Add(c[j], new(big.Int).Mul(x, c[j+1]))
        }
        sum.Add(sum, new(big.Int).Mul(fact, c[i])) // c[i] belongs to x^i in f(x+k)
        fact.Mul(fact, big.NewInt(int64(i+1)))
    }
    return sum
}
```

## Dört adım

Hermite'in ispatının, Bölüm 4-9'da yeniden karşımıza çıkan bir biçimi vardır. Oradaki her aşkınlık ispatının, @fig:dliu-four-steps ile gösterilen dört adımı vardır.

1. Bir bağıntının geçerli olduğunu varsayın. Bir **yardımcı fonksiyon** (auxiliary function) seçin: yüksek mertebeden birçok sıfırı olan bir polinom ya da analitik bir fonksiyon.
2. Analiz, ondan kurulan belli bir sayının küçük olduğunu gösterir.
3. Aritmetik ya da cebir, bu sayının sıfır olmadığını gösterir.
4. Sıfırdan farklı bir tam sayı mutlak değerce en az $1$'dir ve sıfırdan farklı bir cebirsel sayının da benzer bir alt sınırı vardır. Bu, adım 2 ile çelişir.

::: figure fig:dliu-four-steps {fig=t8-dliu-four-steps width=0.95}
Bir $N$ sayısı için dört adım. Adım 2 ve 4'teki sınırlar birbiriyle çelişir.
:::

Burada yardımcı fonksiyon @eq:dliu-hermite-function eşitliğindeki $f$'dir ve açıkça yazılmıştır. Bölüm 5-9'da onu kimse açıkça yazamaz. Orada var olduğunu güvercin yuvası ilkesi ya da bir determinant gösterir ve adım 3 en zor adım olur.

::: check chk:dliu-hermite
1. $f(x) = x^2$ için $F$'yi ve $I(t)$'yi hesaplayın.
2. $m = 1$ ve $s = 1$ olsun. $Q$ ve $P_1$ nedir, $Qe - P_1$ nedir?
3. @prop:dliu-hermite-fractions içindeki madde 2, $Q$'yu $s$ modülüne göre verir. $m = 2$ ise bu madde hangi $s$ değerleri için $s \nmid Q$ olduğunu gösterir?
:::
