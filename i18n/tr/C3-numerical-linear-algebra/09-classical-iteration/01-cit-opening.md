---
title: Model problem yeniden
source: content/C3-numerical-linear-algebra/09-classical-iteration/01-cit-opening.md
source_hash: "8107ca51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm boyunca $A = D - L - U$, köşegen kısmı $D$ tersinir, kesin alt üçgen kısmı $-L$ ve kesin üst üçgen kısmı $-U$ olan bir kare matristir. C1'in üç klasik yöntemi, $A = M - N$ biçimindeki matris parçalanışlarıdır (@def:itm-splitting). Bu yöntemlerin yineleme matrisleri şunlardır:
$$ G_J = D^{-1}(L + U) , \qquad G_{GS} = (D - L)^{-1} U , \qquad G_\omega = (D - \omega L)^{-1} \bigl( (1 - \omega) D + \omega U \bigr) $$ {#eq:cit-three}
Bunlar sırasıyla Jacobi, Gauss-Seidel ve SOR yöntemlerinin matrisleridir (@def:itm-sor). Her yöntem, ancak ve ancak matrisinin spektral yarıçapı 1'in altındaysa her başlangıç için yakınsar (@thm:itm-splitting-converges).

## Model problem

Test matrisimiz, noktaları satır satır numaralandırılmış $m \times m$ ızgaranın 5 noktalı matrisi $A$'dır. Köşegeninde 4, her komşu çifti için $-1$ vardır. Bu yüzden $A$, @def:itm-discrete-laplacian içindeki ayrık Laplasyen $A_2$'nin $h^{2}$ katıdır ve $h = 1/(m + 1)$'dir. Ölçekleme yinelemelerin hiçbirini değiştirmez. @prop:itm-laplacian-eigen gereğince $A$'nın özdeğerleri, $1 \le k, l \le m$ için $4 - 2\cos k\pi h - 2\cos l\pi h$ sayılarıdır. Burada $D = 4I$ olduğundan $G_J = I - A/4$ matrisinin özdeğerleri şunlardır:
$$ \mu_{kl} = \tfrac{1}{2} (\cos k\pi h + \cos l\pi h) , \qquad \rho(G_J) = \cos \pi h . $$ {#eq:cit-jacobi-eig}
@fig:cit-jacobi-spectrum bunları $m = 7$ için gösteriyor.

::: figure fig:cit-jacobi-spectrum {fig=c3-cit-jacobi-spectrum width=0.85}
$7 \times 7$ ızgara için $G_J$ matrisinin 49 özdeğeri $\mu_{kl}$, $h = 1/8$. Bir nokta sütunu, katlılığı birden büyük bir özdeğerdir ve 0'ın katlılığı 7'dir. Küme 0'a göre simetriktir ve $\rho(G_J) = \cos(\pi/8) = 0.924$'tür.
:::

Spektrum simetriktir: $\mu_{m + 1 - k, m + 1 - l} = -\mu_{kl}$. @sec:cit-young bu simetrinin bütün bir matris sınıfı için geçerli olduğunu ve SOR'un özdeğerlerini belirlediğini gösterir.

## Dört hız

C1, model problemde Jacobi ve Gauss-Seidel hızlarını (@prop:itm-model-rates) ve en iyi SOR parametresini (@prop:itm-optimal-omega) bulmuştu. @sec:cit-chebyshev buna Chebyshev hızlandırmasını ekler. $d = 6$ basamak için @eq:itm-steps, $6 \ln 10 / (-\ln \rho)$ adım öngörür ve bunu yukarı yuvarlarız. $m = 31$ için:

| Yöntem | $\rho$ | $h = 1/32$ için | öngörülen | ölçülen |
| --- | --- | --- | --- | --- |
| Jacobi | $\cos \pi h$ | 0.99518 | 2863 | 2825 |
| Gauss-Seidel | $\cos^{2} \pi h$ | 0.99039 | 1432 | 1414 |
| SOR, $\omega_{\mathrm{opt}} = 1.8215$ | $\omega_{\mathrm{opt}} - 1$ | 0.8215 | 71 | 94 |
| Chebyshev | $\sqrt{\omega_{\mathrm{opt}} - 1}$ | 0.9063 | 141 | 147 |

SOR dışında öngörüler yakındır. $\omega_{\mathrm{opt}}$ değerinde $G_\omega$ matrisinin iki özdeğeri çakışır ve $G_\omega$ bir Jordan bloğu içerir. Bu yüzden hata $\rho^{k}$ gibi değil, $k \rho^{k}$ gibi davranır. $1 - \rho$ farkları, Jacobi ve Gauss-Seidel için $h^{2}$ mertebesinde, diğer ikisi için $h$ mertebesindedir. $h$ yarıya indiğinde ilk ikisi 4 kat, diğer ikisi 2 kat fazla adım ister.

Bölümün planı bu sayıları izler. @sec:cit-m-matrices ve @sec:cit-regular, Jacobi ve Gauss-Seidel yöntemlerinin geniş bir matris sınıfı için yakınsadığını ve Gauss-Seidel'in daha hızlı olduğunu ispatlar. @sec:cit-young, SOR ile Jacobi arasındaki bağıntıyı ispatlar. @sec:cit-chebyshev Chebyshev hızını açıklar, @sec:cit-ssor ise simetrik ve blok değişkelerini ele alır.

::: check chk:cit-opening
1. $3 \times 3$ ızgara için $G_J$ matrisinin en büyük ve en küçük özdeğeri nedir?
2. $63 \times 63$ ızgara altı basamak için yaklaşık kaç Jacobi adımı ister?
3. Gauss-Seidel yöntemi neden Jacobi yönteminin yaklaşık yarısı kadar adım ister?
:::
