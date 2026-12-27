---
title: Thue polinomu
source: content/T8-diophantine-approximation/07-siegels-lemma/04-dsie-polynomial.md
source_hash: "9686b428"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\alpha$, derecesi $n \geq 2$ olan gerçek bir cebirsel sayı olsun ve
$$ f(x) = a_nx^n + a_{n-1}x^{n-1} + \dots + a_0 $$
onun $\mathbb{Z}$ üzerindeki minimal polinomu olsun; burada $a_n \geq 1$ ve $H = H(f)$. Derecesi en çok $k$ olan öyle $P_0, P_1 \in \mathbb{Z}[x]$ polinomları arıyoruz ki $P_0(x) - \alpha P_1(x)$ polinomunun $\alpha$ noktasında mertebesi en az $m$ olan bir sıfırı olsun.

## Sayım

Bilinmeyenler $P_0$ ve $P_1$ polinomlarının katsayılarıdır. Bunlardan $2(k + 1)$ tane vardır. $0 \leq j < m$ olan her $j$ mertebesi için bir koşul vardır:
$$ \partial_{j0}P(\alpha, \alpha) = 0 . $$
Bilinmeyenler rasyoneldir ve $1, \alpha, \dots, \alpha^{n-1}$ sayıları $\mathbb{Q}$ üzerinde bağımsızdır. Bu yüzden her koşul rasyonel katsayılı $n$ doğrusal denklemdir, toplamda $nm$ denklem eder. $2(k + 1) > nm$ olur olmaz, yani $\frac n2m$ yakınındaki $k$ için, sıfırdan farklı bir çözüm vardır.

Siegel lemması daha çok fazladan bilinmeyen ister: lemmadaki $M/(N - M)$ üssü, $m$ büyürken sınırlı kalmalıdır. Bu yüzden derecenin $\delta$ kadarlık bir kısmından vazgeçeriz. $a_n > 1$ ise $\alpha$'nın kuvvetlerinin paydaları vardır ve sonraki lemma bunları denetim altında tutar.

::: lemma lem:dsie-powers (Kuvvetlerin koordinatları) {lean="none: Mathlib has no bound for the coordinates of the powers of a root"}
Her $s \geq 0$ tam sayısı için şu geçerlidir:
$$ a_n^s\alpha^s = u_0 + u_1\alpha + \dots + u_{n-1}\alpha^{n-1} \quad\text{burada } u_i \in \mathbb{Z}, \ \lvert u_i\rvert \leq (2H)^s . $$
:::

::: proof
$s = 0$ için bu doğrudur. $s$ için doğru olduğunu varsayalım. $a_n\alpha$ ile çarpın ve $a_n\alpha^n$ yerine $-(a_0 + \dots + a_{n-1}\alpha^{n-1})$ yazın. $\alpha^i$'deki yeni koordinat $a_nu_{i-1} - u_{n-1}a_i$ olur; burada $u_{-1} = 0$. Bu, mutlak değeri en çok $2H(2H)^s$ olan bir tam sayıdır.
:::

::: proposition prop:dsie-thue-polynomial (Thue polinomu) {lean="none: Mathlib has Siegel's lemma but no auxiliary polynomials in two variables"}
$\alpha$, derecesi $n \geq 2$ olan gerçek bir cebirsel sayı olsun, $H$ yukarıdaki gibi olsun ve $0 < \delta < 1$ olsun. Şöyle tanımlayalım:
$$ c = (8H)^{n/\delta} . $$ {#eq:dsie-c}
Her $m \geq 1$ tam sayısı için, ikisi birden $0$ olmayan ve aşağıdaki özellikleri taşıyan $P_0, P_1 \in \mathbb{Z}[x]$ vardır.

1. $P_0$ ve $P_1$ polinomlarının dereceleri en çok $k = \lfloor\frac n2(1 + \delta)m\rfloor$ olur ve $k < nm$ sağlanır.
2. $P_0$ ve $P_1$ polinomlarının katsayıları mutlak değerce en çok $c^m$ olur.
3. $(x - \alpha)^m$, $\mathbb{R}[x]$ içinde $P_0(x) - \alpha P_1(x)$ polinomunu böler.
4. $P_0$ ve $P_1$, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır.
:::

::: proof
$\delta < 1$ olduğundan $\frac n2(1 + \delta)m < nm$ olur ve bu $k < nm$ verir.

*Denklemler.* $g_i$ ve $h_i$ bilinmeyen olmak üzere $P_0 = \sum_{i \leq k}g_ix^i$ ve $P_1 = \sum_{i \leq k}h_ix^i$ olsun. Özellik 3 şu demektir:
$$ \sum_{i=j}^k\binom ij(g_i\alpha^{i-j} - h_i\alpha^{i-j+1}) = 0 \qquad (0 \leq j < m) . $$ {#eq:dsie-conditions}
$a_n^{k+1}$ ile çarpın ve $s \leq k + 1$ olan her $a_n^{k+1}\alpha^s$ sayısını @lem:dsie-powers içindeki koordinatlarla yazın. Koordinatlar, mutlak değeri en çok $a_n^{k+1-s}(2H)^s \leq (2H)^{k+1}$ olan tam sayılardır. Her $j$, tam sayı katsayılı $n$ denklem verir. Binom katsayıları en çok $2^k$ olur. Böylece $N = 2(k + 1)$ bilinmeyenli $M = nm$ denklemimiz vardır; katsayıları tam sayıdır ve mutlak değerleri en çok şudur:
$$ A = (4H)^{k+1} \leq (4H)^{nm} . $$

*Siegel lemması.* $k + 1 > \frac n2(1 + \delta)m$ olur. Bu yüzden $N - M > \delta nm$ ve $M/(N - M) < 1/\delta$ olur. Ayrıca $N \leq 2nm \leq 2^{nm}$ olur, çünkü $k + 1 \leq nm$ ve her $t \geq 1$ tam sayısı için $2t \leq 2^t$. @lem:dgsc-siegel gereğince tam sayılarda sıfırdan farklı bir çözüm vardır ve bu tam sayıların mutlak değeri en çok şudur:
$$ (NA)^{M/(N-M)} \leq \bigl(2^{nm}(4H)^{nm}\bigr)^{1/\delta} = c^m . $$

*Bağımsızlık.* $P_0$ ve $P_1$, $\mathbb{Q}$ üzerinde bağımlıysa $P_0 = uR$ ve $P_1 = vR$ olur; burada $\mathbb{Q}[x]$ içinde $R \neq 0$, $u, v$ ise ikisi birden $0$ olmayan rasyonel sayılardır. O zaman $P_0 - \alpha P_1 = (u - v\alpha)R$ olur ve $\alpha$ irrasyonel olduğundan $u - v\alpha \neq 0$ sağlanır. Bu yüzden $(x - \alpha)^m$, $R$'yi böler. $f$ indirgenemez ve sıfırları basit olduğundan $f^m$, $R$'yi böler ve $R$'nin derecesi en az $nm > k$ olur; bu bir çelişkidir.
:::

$\delta \geq 1$ için işe yaramayan $P_0 = f^m$, $P_1 = 0$ ikilisine izin verilmiş olurdu. $c$ sabiti $\alpha$ ve $\delta$ sayılarına bağlıdır ama $m$'ye bağlı değildir. $\alpha = \sqrt[3]{2}$ ve $\delta = \frac1{60}$ için bu sabit $16^{180}$ olur, yani $217$ basamaklı bir sayıdır.

## 2'nin küpkökü

::: example ex:dsie-cube-root (2'nin küpkökünde çift katlı bir sıfır)
$\alpha = \sqrt[3]{2}$, $m = 2$ ve $k = 3$ olsun: sekiz bilinmeyenli altı denklem. $P_0 = \sum g_ix^i$ ve $P_1 = \sum h_ix^i$ ile $j = 0$ için koşullar şunlardır:
$$ g_0 + 2g_3 - 2h_2 = 0, \qquad g_1 - h_0 - 2h_3 = 0, \qquad g_2 - h_1 = 0 , $$
bunlar $1$, $\alpha$ ve $\alpha^2$'deki koordinatlardan gelir. $j = 1$ için koşullar şunlardır:
$$ g_1 - 6h_3 = 0, \qquad 2g_2 - h_1 = 0, \qquad 3g_3 - 2h_2 = 0 . $$
@fig:dsie-unknowns matrisi gösteriyor. Çözümlerin boyutu $2$'dir. $g_2 = h_1 = 0$ buluruz ve iki tam sayı, $s, t$, serbest kalır:
$$ P_0 = 2t(x^3 + 1) + 6sx, \qquad P_1 = 3tx^2 + s(x^3 + 4) . $$ {#eq:dsie-two-parameters}
$t = 1$ ve $s = 0$ için polinom $P = 2x^3 + 2 - 3x^2y$ olur. Sıfırı kontrol edelim: $P(x, \alpha) = 2x^3 - 3\alpha x^2 + \alpha^3 = (x - \alpha)^2(2x + \alpha)$, çünkü $\alpha^3 = 2$.
:::

::: figure fig:dsie-unknowns {fig=t8-dsie-unknowns width=0.85}
$\sqrt[3]{2}$, $m = 2$ ve $k = 3$ için doğrusal denklem sistemi. Sütunlar sekiz bilinmeyendir, satırlar ise $j = 0$ ve $j = 1$ mertebeleri için $1$, $\alpha$ ve $\alpha^2$'deki koordinatlardır. Boş bir hücre sıfırdır.
:::

$P = 0$ denklemi $y = P_0(x)/P_1(x)$ verir. Örnekteki polinom için bu şudur:
$$ y = \frac{2x^3 + 2}{3x^2} = x - \frac{x^3 - 2}{3x^2} , $$
yani $x^3 = 2$ için Newton yönteminin bir adımıdır. $P_1(\alpha) \neq 0$ ise $P_0 - \alpha P_1$ polinomunun $m$ mertebeli bir sıfırı şunu söyler: $x$, $\alpha$'ya yakın olduğunda $P_0/P_1$ de $\alpha$'ya yakındır ve hata $(x - \alpha)^m$ mertebesindedir. Newton yöntemi $x = \frac54$ değerinden $\frac{63}{50}$ verir.

Daha büyük bir $m$ için sistemi bir program kesin tam sayılarla çözer. Tablo, bilinmeyen sayısının denklem sayısından fazla olduğu en küçük $k = \lfloor\frac{3m}2\rfloor$ derecesini ve programın bulduğu en kısa çözümü kullanır.

| $m$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $k$ | $1$ | $3$ | $4$ | $6$ | $7$ | $9$ |
| En büyük katsayı | $1$ | $3$ | $4$ | $24$ | $70$ | $672$ |

$m = 3$ için polinom $x^4 + 4x - (2x^3 + 2)y$ olur. Bu polinom $x = \frac54$ değerini $y = \frac{635}{504}$ değerine gönderir; bu, @sec:dsie-opening kısmındaki üçüncü kesirdir. Katsayılar $c^m$'nin çok altındadır. Bu sayı için sistemlerin açık çözümleri vardır ve Bölüm 10 bunları kullanır. Genel bir $\alpha$ için onların yerini Siegel lemması alır.

```go file=examples/T8/auxiliary/dsie_thue.go region=system
// System returns the equations for the coefficients g_0..g_k, h_0..h_k
// of P0, P1. Row (j, e) is lead^(k+1) times coordinate e of order j.
func System(f []int64, m, k int) [][]int64 {
    n := len(f) - 1
    pw := powers(f, k)
    var rows [][]int64
    for j := 0; j < m; j++ {
        for e := 0; e < n; e++ {
            row := make([]int64, 2*(k+1))
            for i := j; i <= k; i++ {
                row[i] = binom(i, j) * pw[i-j][e]
                row[k+1+i] = -binom(i, j) * pw[i-j+1][e]
            }
            rows = append(rows, row)
        }
    }
    return rows
}
```

::: check chk:dsie-polynomial
1. $n = 4$, $m = 10$ ve $\delta = \frac15$ olsun. $k$'yi, bilinmeyen sayısını ve denklem sayısını, bir de Siegel lemmasındaki üssü hesaplayın.
2. $P = f(x)^m$, $x = \alpha$ noktasında yüksek mertebeden $0$ olduğu hâlde neden işe yaramaz?
3. $\sqrt[3]{2}$ için $m = 1$ ve $k = 1$ alın. $P$'yi bulun.
:::
