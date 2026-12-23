---
title: "Min-max ilkesi"
source: content/N7-functional-analysis/10-compact-spectral-theorem/03-cst-min-max.md
source_hash: "0137e06d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simetrik bir matris için en büyük özdeğer [[rayleigh-quotient|Rayleigh bölümünün]] maksimumudur (@thm:rayleigh) ve Courant ile Fischer'in teoremi her özdeğeri minimumların maksimumu olarak verir (@thm:man-courant-fischer). İki olgu da kompakt öz-eşlenik bir operatörün pozitif özdeğerleri için geçerlidir ve test fonksiyonlarından alt sınırlar verir.

Bu kısımda $T \in B(H)$ kompakt ve öz-eşleniktir ve Rayleigh bölümü şudur:
$$ R_T(x) = \frac{\langle x, T x \rangle}{\langle x, x \rangle} , \qquad x \ne 0 . $$
Bu değer gerçektir. $T$'nin pozitif özdeğerlerini azalan sırada, her birini özuzayının boyutu kadar sayıda, ortonormal $e_1^+, e_2^+, \ldots$ özvektörleriyle birlikte, $\mu_1^+ \ge \mu_2^+ \ge \cdots > 0$ olarak listeleyin. Bunlar @thm:cst-spectral teoreminin $\mu_n$'leri arasındadır. $K$ için bütün özdeğerler pozitiftir ve $\mu_n^+ = \mu_n = 1/(n^2 \pi^2)$'dir.

## En büyük özdeğer

::: proposition prop:cst-rayleigh-bound (Rayleigh bölümü ve en büyük özdeğer)
$T \in B(H)$ kompakt ve öz-eşlenik olsun ve $T$'nin pozitif bir özdeğeri olduğunu varsayın. O zaman her $x \ne 0$ için $R_T(x) \le \mu_1^+$ olur ve $x$, $\mu_1^+$'ya ait bir özvektör iken eşitlik geçerlidir. Demek ki $\mu_1^+$, $R_T$'nin maksimumudur.
:::

::: proof
$x \ne 0$ olsun. @eq:cst-expansion gereğince $\langle x, T x \rangle = \sum_n \mu_n |\langle e_n, x \rangle|^2$ olur. $\mu_n < 0$ olan terimleri atın ve her $\mu_n > 0$'ı $\mu_1^+$ ile sınırlayın. O zaman Bessel eşitsizliği $\langle x, T x \rangle \le \mu_1^+ \sum_n |\langle e_n, x \rangle|^2 \le \mu_1^+ \lVert x \rVert^2$ verir. $T x = \mu_1^+ x$ için Rayleigh bölümü $\mu_1^+$'dır.
:::

::: lean prop:cst-rayleigh-bound
:::

Demek ki her test vektörü $\mu_1^+$ için bir alt sınır verir. $K$ için $f(x) = x (1 - x)$ alın. O zaman $K f$, $u(0) = u(1) = 0$ ile $-u'' = x - x^2$ denklemini çözer, dolayısıyla şunlar geçerlidir:
$$ K f(x) = \frac{x - 2 x^3 + x^4}{12} , \qquad \langle f, f \rangle = \frac{1}{30} , \qquad \langle f, K f \rangle = \frac{17}{5040} . $$
Böylece $R_K(f) = 17/168 = 0.1011905$'tir, oysa $\mu_1 = 1/\pi^2 = 0.1013212$'dir. $f$, $e_1 = \sqrt2 \sin(\pi x)$ özvektörüne yakın olduğundan sınır $\%0.13$ düşüktür. @fig:cst-rayleigh içindeki resim iki fonksiyonu karşılaştırıyor.

::: figure fig:cst-rayleigh {fig=n7-cst-rayleigh width=0.6}
$4 x (1 - x)$ test fonksiyonu (sürekli çizgi) ve $K$'nin ilk özfonksiyonu $\sin(\pi x)$ (kesikli çizgi); $x = \frac12$'de çakışacak biçimde ölçeklenmişlerdir. İki eğri arasındaki fark en çok $0.06$'dır ve $4 x (1 - x)$, $\sin(\pi x)$'in üstündedir.
:::

## Min-max ilkesi

İkinci özdeğer, $R_T$'nin $e_1^+$'ya ortogonal vektörler üzerindeki maksimumudur, ama bunun için $e_1^+$ gerekir. Courant ile Fischer'in biçimi hiçbir özvektör gerektirmez.

::: theorem thm:cst-min-max (Min-max ilkesi)
$T \in B(H)$ kompakt ve öz-eşlenik, $n \ge 1$ olsun ve $T$'nin, katlılıklarıyla sayılan en az $n$ pozitif özdeğeri olduğunu varsayın. O zaman şu geçerlidir:
$$ \mu_n^+ = \max_{\dim E = n} \; \min_{x \in E, \, x \ne 0} R_T(x) , $$ {#eq:cst-min-max}
burada $E$, $H$'nin $n$ boyutlu alt uzayları üzerinden geçer. Maksimuma, $e_1^+, \dots, e_n^+$'nın germesinde ulaşılır.
:::

::: lean thm:cst-min-max
:::

@exr:cst-min-max-proof ispatı, @thm:man-courant-fischer çizgisinde, $\mathbb{C}^n$'nin özvektör tabanının yerine @eq:cst-expansion koyarak verir. Bu teoreme **kompakt operatörler için min-max ilkesi** (min-max principle for compact operators) denir. $-T$ için negatif özdeğerleri aynı biçimde verir.

## Rayleigh-Ritz sınırları

@eq:cst-min-max eşitliğinin $E$ alt uzaylarını, $m$ boyutlu sabit bir $E_m$ uzayının alt uzaylarına kısıtlayın. Maksimum ancak küçülebilir. $E_m$ üzerinde problem, simetrik bir $m \times m$ matris problemidir ve sonuç, ilk $m$ özdeğerin her biri için bir alt sınırdır.

::: algorithm alg:cst-rayleigh-ritz (Rayleigh-Ritz sınırları)
$\varphi_1, \dots, \varphi_m$, $E_m$'nin bir tabanı olsun. $G_{ij} = \langle \varphi_i, \varphi_j \rangle$ Gram matrisini ve $A_{ij} = \langle \varphi_i, T \varphi_j \rangle$ matrisini kurun. $G = L L^{\mathsf T}$'yi Cholesky ile çarpanlarına ayırın ve $C = L^{-1} A L^{-\mathsf T}$ simetrik matrisinin $\rho_1 \ge \cdots \ge \rho_m$ özdeğerlerini bulun. $T$'nin en az $j$ pozitif özdeğeri varsa ve $\rho_j > 0$ ise $\rho_j \le \mu_j^+$ olur.

```go file=examples/N7/compactspec/compactspec.go region=rayleigh-ritz
g := make([][]float64, m)
a := make([][]float64, m)
for i := range m {
    g[i] = make([]float64, m)
    a[i] = make([]float64, m)
    for j := range m {
        g[i][j] = integral(phi[i], phi[j])
        a[i][j] = integral(phi[i], applyK(phi[j]))
    }
}
l := cholesky(g)
c := lowerSolve(l, transpose(lowerSolve(l, a)))
vals, _ := Jacobi(c)
```
:::

Sınır şu nedenle geçerlidir. $x = \sum_i c_i \varphi_i$ için Rayleigh bölümü $R_T(x) = c^{\mathsf T} A c / c^{\mathsf T} G c$'dir ve $d = L^{\mathsf T} c$ ile $d^{\mathsf T} C d / d^{\mathsf T} d$'ye eşittir. $C$ için @thm:man-courant-fischer gereğince $\rho_j$, $R_T$'nin minimumunun, $E_m$'nin $j$ boyutlu alt uzayları üzerinden maksimumudur. Bunlar @eq:cst-min-max eşitliğindeki alt uzaylar arasındadır, dolayısıyla $\rho_j \le \mu_j^+$ olur.

$K$ için program $\varphi_j = x^j (1 - x)$, $j = 1, \dots, m$, polinomlarını kullanır. O zaman $K \varphi_j$ bir polinomdur ve $G$ ile $A$'nın elemanları polinomların kesin integralleridir. $m = 1$ için sınır yine $17/168$'dir. $m = 4$ için program şu değerleri verir.

| $j$ | $m = 4$ için $\rho_j$ | $\mu_j = 1/(j^2 \pi^2)$ |
|---|---|---|
| 1 | 0.101321135 | 0.101321184 |
| 2 | 0.025328922 | 0.025330296 |
| 3 | 0.010800077 | 0.011257909 |
| 4 | 0.005806609 | 0.006332574 |

Her $\rho_j$, $\mu_j$'nin altındadır. İlk sınır altı basamağa kadar doğrudur (hata $5 \cdot 10^{-8}$) ve $j$ büyüdükçe sınırlar kötüleşir, çünkü düşük dereceli polinomlar $\sin(j \pi x)$'in sıfırlarını izleyemez.

$C$'nin özdeğerleri A1'in Jacobi yönteminden gelir (@alg:jacobi-eigen).

::: algorithm alg:cst-jacobi (Jacobi yöntemi)
$b_{pq} \ne 0$ olan her $p < q$ yeri için $\theta = (b_{qq} - b_{pp}) / (2 b_{pq})$, $t$, $t^2 + 2 \theta t - 1 = 0$'ın modülü daha küçük olan kökü ve $c = 1/\sqrt{t^2 + 1}$ ile $s = t c$ olsun. $J$, $p$ ve $q$ koordinatlarının düzleminde $c$ ve $s$ ile verilen dönme olmak üzere, $B$'nin yerine $J^{\mathsf T} B J$, $W$'nin yerine $W J$ koyun; $W$ başlangıçta birim matristir. Köşegen dışındaki elemanlar ihmal edilebilir olana kadar taramaları tekrarlayın.

```go file=examples/N7/compactspec/compactspec.go region=jacobi
theta := (b[q][q] - b[p][p]) / (2 * b[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
rotate(b, v, p, q, c, s)
```
:::

::: check chk:cst-min-max
1. $f = 1$ için $R_K(f)$'yi hesaplayın. $1/\pi^2$ için bir alt sınır mıdır ve ne kadar iyidir?
2. $T$, $\ell^2$ üzerinde, $T e_k = (-1)^{k+1} e_k / k$ olan $T x = (x_1, -x_2/2, x_3/3, -x_4/4, \ldots)$ köşegen operatörü olsun. $\mu_1^+$ ve $\mu_2^+$'yı bulun.
3. $E_m$ büyürken $\rho_1$ Rayleigh-Ritz sınırı neden hiç azalmaz?
:::
