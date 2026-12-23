---
title: Doğrusal çok adımlı yöntemler
source: content/C1-numerical-analysis/11-multistep-methods/02-lmm-general.md
source_hash: "b4e801c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Adams yöntemleri $y$'nin bir geçmiş değerini $f$'nin birkaç değeriyle birleştirir. Diğer yöntemler, @fig:lmm-opening içindeki yöntem gibi, $y$'nin de birkaç değerini kullanır. Hepsi aynı biçimde yazılır.

## Genel biçim

::: definition def:lmm-method (Doğrusal çok adımlı yöntem)
$k \ge 1$ olsun ve $\alpha_0, \dots, \alpha_k$ ile $\beta_0, \dots, \beta_k$, $\alpha_k = 1$ ve $\lvert \alpha_0 \rvert + \lvert \beta_0 \rvert > 0$ koşullarını sağlayan gerçek sayılar olsun. $k$ adımlı ve bu katsayılara sahip **doğrusal çok adımlı yöntem** (linear multistep method), $y_{n + k}$ değerini $y_n, \dots, y_{n + k - 1}$ değerlerinden şu bağıntıyla hesaplar:
$$ \sum_{j = 0}^{k} \alpha_j y_{n + j} = h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad f_{n + j} = f(t_{n + j}, y_{n + j}) . $$ {#eq:lmm-method}
$\beta_k = 0$ ise yöntem açıktır, değilse kapalıdır. Yöntem $k$ başlangıç değerine ihtiyaç duyar: $y_0, \dots, y_{k - 1}$. $y \in C^{1}$ olan bir fonksiyon için şunu tanımlayalım:
$$ L[y, h](t) = \sum_{j = 0}^{k} \big( \alpha_j y(t + jh) - h \beta_j y'(t + jh) \big) . $$ {#eq:lmm-operator}
$n + k$ adımındaki [[local-truncation-error|yerel kesme hatası]] $\tau_{n + k} = L[y, h](t_n)$ ifadesidir; burada $y$, @eq:osm-ivp denkleminin çözümüdür.
:::

::: lean def:lmm-method
:::

“Doğrusal” sözcüğü, doğrusal olarak giren $f_{n + j}$ değerlerine işaret eder; $f$'nin kendisi doğrusal olmayabilir. $\alpha_0$ ve $\beta_0$ üzerindeki koşul, yöntemin tam olarak $k$ adımlı olduğunu söyler. Bölüm 10'daki gibi, $\tau_{n + k}$ çözümün yöntemi sağlamadaki sapma miktarıdır. Geçmiş değerler kesin ve yöntem açıksa, $\alpha_k = 1$ olduğundan bu, yeni değerin $y(t_{n + k}) - y_{n + k}$ hatasıdır. Yeterince sürekli türevi olan her $f$ için $\lvert \tau_{n + k} \rvert \le C h^{p + 1}$ ise, @def:osm-order içindeki gibi yöntemin mertebesi $p$'dir deriz.

Bazı örnekler; $\alpha$ ve $\beta$ değerleri $j = 0$'dan $j = k$'ya kadar sıralanmıştır:

- Adams yöntemlerinde $\alpha = (0, \dots, 0, -1, 1)$ olur. AB2 için $\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$'dir.
- [Açık orta nokta kuralı]{.idx}, $y_{n + 2} - y_n = 2 h f_{n + 1}$, için $\alpha = (-1, 0, 1)$ ve $\beta = (0, 2, 0)$'dir. $t_{n + 1}$ noktasındaki türevin yerine merkezi farkı koyar.
- [Milne-Simpson yöntemi]{.idx}, $y_{n + 2} - y_n = \frac{h}{3} (f_{n + 2} + 4 f_{n + 1} + f_n)$, Simpson kuralını $y'$'nün iki adım üzerindeki integraline uygular.
- @fig:lmm-opening içindeki yöntemde $\alpha = (-5, 4, 1)$ ve $\beta = (2, 4, 0)$'dır.

Program, @eq:lmm-method bağıntısını herhangi bir katsayı kümesi için uygular. Bilinen kısmı toplar ve kapalı bir yöntemde $y_{n + k} = g + h \beta_k f(t_{n + k}, y_{n + k})$ denklemini Newton yöntemiyle ya da sabit nokta yinelemesiyle çözer.

```go file=examples/C1/multistep/multistep.go region=lmm-step
g := make([]float64, len(start[0])) // the known part sum_{j<k} (h beta_j f_{n+j} - alpha_j y_{n+j})
for j := 0; j < k; j++ {
    for i := range g {
        g[i] += h*b[j]*fs[s+j][i] - a[j]*ys[s+j][i]
    }
}
y := g
if b[k] != 0 {
    y = implicit(f, jac, t, g, h*b[k], ys[s+k-1]) // y = g + h beta_k f(t_{n+k}, y)
}
```

::: definition def:lmm-characteristic (Karakteristik polinomlar)
@eq:lmm-method çok adımlı yönteminin **birinci karakteristik polinom**u (first characteristic polynomial) ve **ikinci karakteristik polinom**u (second characteristic polynomial) aşağıdaki polinomlardır; bu ikisine birlikte **çok adımlı yöntemin karakteristik polinomları** (characteristic polynomials of a multistep method) denir:
$$ \rho(\zeta) = \sum_{j = 0}^{k} \alpha_j \zeta^{j} , \qquad \sigma(\zeta) = \sum_{j = 0}^{k} \beta_j \zeta^{j} . $$ {#eq:lmm-rho-sigma}
:::

::: lean def:lmm-characteristic
:::

$\rho, \sigma$ çifti yöntemi belirler, bu yüzden $(\rho, \sigma)$ yönteminden söz edebiliriz. $k$ adımlı Adams yöntemlerinde $\rho(\zeta) = \zeta^{k} - \zeta^{k - 1}$ olur. Açık orta nokta kuralı ve Milne-Simpson yönteminde $\rho(\zeta) = \zeta^{2} - 1$'dir. @fig:lmm-opening içindeki yöntemde ise $\rho(\zeta) = \zeta^{2} + 4 \zeta - 5 = (\zeta - 1)(\zeta + 5)$'tir. İkinci kök olan $-5$, patlamayı açıklayacak.

## Katsayılardan mertebe

Bir yöntemin mertebesi, katsayılarının bir özelliğidir. $L[y, h](t)$ ifadesini Taylor teoremiyle $h$'nin kuvvetlerine göre açın. $0^{0} = 1$ alarak şunları tanımlayalım:
$$ C_0 = \sum_{j = 0}^{k} \alpha_j , \qquad C_q = \sum_{j = 0}^{k} \Big( \frac{j^{q}}{q!} \alpha_j - \frac{j^{q - 1}}{(q - 1)!} \beta_j \Big) \quad (q \ge 1) . $$ {#eq:lmm-constants}

::: theorem thm:lmm-order-conditions (Mertebe koşulları) {lean="none: the proof needs Taylor expansions with a remainder of y and y' at k + 1 points, and it is long"}
$y \in C^{p + 2}$ olsun. O zaman
$$ L[y, h](t) = C_0 y(t) + C_1 h y'(t) + \dots + C_{p + 1} h^{p + 1} y^{(p + 1)}(t) + O(h^{p + 2}) . $$ {#eq:lmm-expansion}
@eq:lmm-method yönteminin mertebesi ancak ve ancak $C_0 = C_1 = \dots = C_p = 0$ ise $p$'dir. Bu durumda $\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$ olur.
:::

::: proof
Taylor teoremine göre, her bileşen için,
$$ y(t + jh) = \sum_{q = 0}^{p + 1} \frac{(jh)^{q}}{q!} y^{(q)}(t) + O(h^{p + 2}) , \qquad h \, y'(t + jh) = \sum_{q = 1}^{p + 1} \frac{j^{q - 1} h^{q}}{(q - 1)!} y^{(q)}(t) + O(h^{p + 2}) . $$
Bunları $\alpha_j$ ve $\beta_j$ ile çarpın, farkı alın ve $j$ üzerinden toplayın. $h^{q} y^{(q)}(t)$ teriminin katsayısı $C_q$'dur ve bu @eq:lmm-expansion bağıntısıdır. $C_0 = \dots = C_p = 0$ ise $\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$ çıkar, yani mertebe $p$'dir. Tersine, bir $q \le p$ için $C_q \ne 0$ olsun ve bu özellikte en küçük $q$'yu alın. $y(t) = t^{q}/q!$ fonksiyonu $y' = t^{q - 1}/(q - 1)!$ denklemini çözer ve $q$ dereceli bir polinomdur. $t = 0$ noktasındaki Taylor açılımı $q$ teriminde biter, yani açılım kesindir ve $L[y, h](0) = C_q h^{q}$ olur. Bu, $O(h^{p + 1})$ değildir, dolayısıyla yöntemin mertebesi $p$ değildir.
:::

Koşullar katsayılara göre doğrusaldır. $k$ adımlı bir yöntemde $\alpha_k = 1$ alındıktan sonra $2k + 1$ serbest katsayı kalır ve $C_0 = \dots = C_p = 0$ koşulları $p + 1$ doğrusal denklemdir. Bu yüzden kapalı yöntem için $2k$, açık yöntem için $2k - 1$ mertebesini bekleyebiliriz. @sec:lmm-first-barrier kısmı, kararlılığın buna izin vermediğini gösterir.

Sabitler kesirli sayılardır; program onları `math/big` ile kesin olarak hesaplar, böylece bir sıfır gerçekten sıfırdır, bir yuvarlama hatası değildir. `Order`, $C_q \ne 0$ olan en küçük $q$'nun bir eksiğini ve $C_{p + 1}$'i döndürür.

```go file=examples/C1/multistep/multistep.go region=order-constants
C := make([]*big.Rat, qmax+1)
C[0] = new(big.Rat)
for _, a := range m.Alpha {
    C[0].Add(C[0], a)
}
for q := 1; q <= qmax; q++ {
    C[q] = new(big.Rat)
    for j := 0; j <= m.K(); j++ {
        jq := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q)), nil))
        jq1 := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q-1)), nil))
        fq := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q)))            // q!
        fq1 := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q-1)))         // (q-1)!, and 0! = 1
        t := new(big.Rat).Mul(jq.Quo(jq, fq), m.Alpha[j])                        // j^q / q! alpha_j
        C[q].Add(C[q], t.Sub(t, new(big.Rat).Mul(jq1.Quo(jq1, fq1), m.Beta[j]))) // - j^(q-1) / (q-1)! beta_j
    }
}
return C
```

Milne-Simpson yöntemi için $\alpha = (-1, 0, 1)$ ve $\beta = (\frac{1}{3}, \frac{4}{3}, \frac{1}{3})$:
$$ \begin{gathered} C_0 = 0 , \quad C_1 = 2 - 2 = 0 , \quad C_2 = 2 - 2 = 0 , \\ C_3 = \tfrac{8}{6} - \tfrac{4}{3} = 0 , \quad C_4 = \tfrac{16}{24} - \tfrac{2}{3} = 0 , \quad C_5 = \tfrac{32}{120} - \tfrac{5}{18} = -\tfrac{1}{90} . \end{gathered} $$
Yani yalnızca iki adımla mertebesi 4'tür. @fig:lmm-opening içindeki yöntem için $C_0 = C_1 = C_2 = C_3 = 0$ ve $C_4 = \frac{1}{6}$'dır, dolayısıyla mertebesi 3'tür.

## Hata sabiti

$C_{p + 1}$ sabiti katsayıların ölçeğine bağlıdır: $2 \rho, 2 \sigma$ yöntemi, sabitleri iki katı olan aynı yöntemdir. Yöntemleri karşılaştırmak için $\sigma(1)$'e, yani $\beta_j$ değerlerinin toplamına böleriz.

::: definition def:lmm-error-constant (Hata sabiti)
@eq:lmm-method yönteminin mertebesi $p \ge 1$ olsun. Yöntemin **hata sabiti** (error constant) $C_{p + 1}/\sigma(1)$'dir.
:::

::: lean def:lmm-error-constant
:::

Birinci karakteristik polinomunun 1'de basit bir kökü olan ve mertebesi en az 1 olan her yöntem için $\sigma(1) \ne 0$ olduğunu @sec:lmm-consistency kısmında göreceğiz. Adams yöntemlerinde $\sigma(1) = 1$'dir ve hata sabiti, @prop:lmm-adams-coefficients içindeki $\gamma_p$ ya da $\gamma_p^{*}$ sabitidir. Aynı mertebedeki yöntemler arasında, hata sabiti daha küçük olanın global hatası genellikle daha küçüktür [@hairer1993, Kısım III.2]. Tablo, şimdiye kadarki yöntemlerin hata sabitlerini, programın hesapladığı biçimde verir.

| Yöntem | $p$ | Hata sabiti |
| --- | --- | --- |
| AB1, AB2, AB3, AB4 | 1, 2, 3, 4 | $\frac{1}{2}$, $\frac{5}{12}$, $\frac{3}{8}$, $\frac{251}{720}$ |
| AM1, AM2, AM3, AM4 | 1, 2, 3, 4 | $-\frac{1}{2}$, $-\frac{1}{12}$, $-\frac{1}{24}$, $-\frac{19}{720}$ |
| BDF2, BDF3, BDF4 | 2, 3, 4 | $-\frac{1}{3}$, $-\frac{1}{4}$, $-\frac{1}{5}$ |
| Milne-Simpson | 4 | $-\frac{1}{180}$ |
| @fig:lmm-opening içindeki yöntem | 3 | $\frac{1}{36}$ |

## Geriye doğru türev formülleri

Adams yöntemleri $f$'yi interpole eder. Diğer doğal seçim $y$'yi interpole etmektir. $P$, $j = 0, \dots, k$ için $P(t_{n + j}) = y_{n + j}$ koşulunu sağlayan, derecesi en çok $k$ olan polinom olsun ve yeni noktada denklemi sağlamasını isteyelim: $P'(t_{n + k}) = f(t_{n + k}, y_{n + k})$. $0, \dots, k$ düğümlerinin Lagrange tabanıyla $P(t_n + sh) = \sum_j y_{n + j} \ell_j(s)$ olur, dolayısıyla koşul şöyle yazılır:
$$ \sum_{j = 0}^{k} \ell_j'(k) \, y_{n + j} = h f_{n + k} . $$ {#eq:lmm-bdf}
$\ell_k'(k)$'ya bölündüğünde bu, $k$ adımlı **geriye doğru türev formülü** (backward differentiation formula), yani BDF$k$ olur. Yöntem kapalıdır ve $\sigma(\zeta) = \beta_k \zeta^{k}$ yalnızca tek terimlidir. $k = 1$ için bu, kapalı Euler yöntemidir. $k = 2$ için $\ell_0'(2) = \frac{1}{2}$, $\ell_1'(2) = -2$ ve $\ell_2'(2) = \frac{3}{2}$ olur ve şunu verir:
$$ y_{n + 2} - \tfrac{4}{3} y_{n + 1} + \tfrac{1}{3} y_n = \tfrac{2}{3} h f_{n + 2} . $$
$y$ derecesi en çok $k$ olan bir polinomsa, değerlerinin interpolasyon polinomu $y$'nin kendisidir ve @eq:lmm-bdf kesin olarak sağlanır. Bu yüzden $y = 1, t, \dots, t^{k}$ için $L[y, h] = 0$ olur. @thm:lmm-order-conditions teoreminin ispatı gereğince bu, $C_0 = \dots = C_k = 0$ demektir: BDF$k$ yönteminin mertebesi $k$'dır. Hata sabiti $-1/(k + 1)$'dir.

```go file=examples/C1/multistep/multistep.go region=bdf
nodes := make([]int, k+1)
for j := range nodes {
    nodes[j] = j
}
m := Method{Name: "BDF" + itoa(k)}
for j := 0; j <= k; j++ {
    m.Alpha = append(m.Alpha, derivative(lagrange(nodes, j), k)) // l_j'(k)
    m.Beta = append(m.Beta, new(big.Rat))
}
m.Beta[k].SetInt64(1)
return normalize(m)
```

BDF yöntemleri 1952'de Curtiss ve Hirschfelder tarafından kimyasal kinetikten gelen katı problemler için önerildi [@curtiss1952] ve bugün çoğu katı problem çözücüsünün temelidir. Bölüm 12 bunun nedenini açıklar. Burada bir soru doğuruyorlar: BDF$k$ her $k$ için $k$ mertebesindedir, öyleyse programlar neden $k = 5$ ya da $6$'da duruyor? Cevap sıfır kararlılıktır.

::: check chk:lmm-general
1. AB3 ve BDF2 için $\rho$ ve $\sigma$ polinomlarını yazın.
2. AB2 için $C_0, \dots, C_3$ değerlerini hesaplayın ve $\frac{5}{12}$ hata sabitini doğrulayın.
3. Hangi $a$ değerleri için $y_{n + 2} + a y_{n + 1} - (1 + a) y_n = h (f_{n + 1} + f_n)$ yöntemi $C_0 = C_1 = 0$ koşulunu sağlar?
:::
