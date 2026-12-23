---
title: "$\\mathbb{R}^n$ üzerinde Sobolev uzayları"
source: content/N8-fourier-analysis/08-tempered-distributions/07-tdis-sobolev.md
source_hash: "7b8a26aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:tdis-rules gereğince $T$'nin bir türevi $\hat T$'yi $\xi$'nin bir kuvvetiyle çarpar. Demek ki $(1 + |\xi|^2)^{m/2} \hat T$'nin karesi integrallenebilirse $T$ ve mertebesi en çok $m$ olan türevleri $L^2$'dedir. Bu koşul her gerçek $m$ için anlamlıdır.

::: definition def:tdis-sobolev (Sobolev uzayı)
$s \in \mathbb{R}$ olsun. $H^s(\mathbb{R}^n)$ **Sobolev uzayı** (Sobolev space), $\hat T$'si şu koşulu sağlayan ölçülebilir bir fonksiyon olan $T \in \mathcal{S}'(\mathbb{R}^n)$'lerin kümesidir:
$$ \lVert T \rVert_{H^s}^2 = \int_{\mathbb{R}^n} (1 + |\xi|^2)^s \, |\hat T(\xi)|^2 \, d\xi < \infty . $$ {#eq:tdis-sobolev}
:::

::: lean def:tdis-sobolev
:::

@thm:tdis-l2-restriction gereğince, aynı normla, $H^0(\mathbb{R}^n) = L^2(\mathbb{R}^n)$'dir. Ağırlık $s$ ile birlikte büyür, dolayısıyla $t > s$ için $H^t \subset H^s$ olur (@fig:tdis-sobolev). $s \ge 0$ için elemanlar $L^2$'deki fonksiyonlardır. $s < 0$ için fonksiyon olmak zorunda değildirler, ama dönüşümleri her zaman birer fonksiyondur. Tanım, $n \in \mathbb{Z}$ üzerinden toplam yerine $\xi \in \mathbb{R}^n$ frekansları üzerinden integralle ve negatif $s$'lere de izin verilerek, $H^s(\mathbb{T})$'nin tanımıdır (@def:ltwo-sobolev).

$(1 + |\xi|^2)^{s/2}$ çarpanı yavaş artan bir fonksiyondur. Demek ki $(1 + |\xi|^2)^{s/2} \hat T$'nin ters dönüşümü olan $J_s T$ her $T \in \mathcal{S}'(\mathbb{R}^n)$ için tanımlıdır ve $J_s$, $\mathcal{S}'(\mathbb{R}^n)$'den kendi üzerine birebir örten bir dönüşümdür; tersi $J_{-s}$'dir. $s > 0$ olan $J_{-s}$ operatörleri Bessel potansiyelleridir. Tanım gereği $J_s$, $H^s(\mathbb{R}^n)$'yi $L^2(\mathbb{R}^n)$ üzerine götürür ve normu korur. Demek ki $H^s(\mathbb{R}^n)$ bir Hilbert uzayıdır.

::: figure fig:tdis-sobolev {fig=n8-tdis-sobolev width=0.85}
$s = -1, 0, 1, 2$ için $[-2, 2]$ üzerinde $(1 + \xi^2)^s$ ağırlıkları. $\xi = 1$'deki değerleri $\frac12, 1, 2, 4$'tür.
:::

::: proposition prop:tdis-sobolev-integer (Tam sayı mertebe) {lean="none: Mathlib has Sobolev spaces by the Bessel potential and the derivatives of Sobolev functions, but not the characterization of integer order by derivatives in L2"}
$m \ge 0$ bir tam sayı ve $T \in \mathcal{S}'(\mathbb{R}^n)$ olsun. O zaman $T \in H^m(\mathbb{R}^n)$ olması, ancak ve ancak bütün $|\beta| \le m$ için $\partial^\beta T \in L^2(\mathbb{R}^n)$ ise geçerlidir.
:::

::: proof
@thm:tdis-l2-restriction ve @prop:tdis-rules gereğince $\partial^\beta T \in L^2$ olması, ancak ve ancak $(2\pi \xi)^\beta \hat T \in L^2$ ise geçerlidir. $\sum_{|\beta| \le m} (2\pi \xi)^{2\beta}$ polinomu $1$ ve $(2\pi \xi_j)^{2m}$ terimlerini içerir, dolayısıyla $c, C > 0$ sabitleriyle $c (1 + |\xi|^2)^m$ ile $C (1 + |\xi|^2)^m$ arasındadır.
:::

::: proposition prop:tdis-delta-sobolev (Delta) {lean="none: Mathlib has no computation of the Sobolev order of the delta"}
$a \in \mathbb{R}^n$ olsun. O zaman $\delta_a \in H^s(\mathbb{R}^n)$ olması, ancak ve ancak $s < -\frac n2$ ise geçerlidir.
:::

::: proof
$|\hat \delta_a| = |e^{-2\pi i a \cdot \xi}| = 1$'dir. Kutupsal koordinatlarda (@thm:cvar-polar) $\int (1 + |\xi|^2)^s \, d\xi$, $\int_0^\infty (1 + r^2)^s r^{n-1} \, dr$'nin bir sabit katıdır. $r \ge 1$ için integrand, $r^{2s + n - 1}$'in iki sabit katı arasında kalır. Demek ki integral ancak ve ancak $2s + n < 0$ ise sonludur.
:::

$\mathbb{R}$ üzerindeki $\mathbf{1}_{[-1/2, 1/2]}$ kutusu için $|\hat f(\xi)|^2 = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$'dir, dolayısıyla kutu ancak ve ancak $s < \frac12$ ise $H^s(\mathbb{R})$'dedir. Bu, Kısım 3.4'teki kare dalganın eşiğidir. Kutunun $\delta_{-1/2} - \delta_{1/2}$ türevi $H^{s-1}$'dedir, yani mertebesi bir düşüktür.

::: theorem thm:tdis-sobolev-embedding (Sobolev gömmesi) {lean="none: Mathlib proves that the transform of a Sobolev function of order s greater than n/2 is in L1, but not that the function is of class Ck with these bounds"}
$k \ge 0$ bir tam sayı olmak üzere $s > \frac n2 + k$ olsun ve $T \in H^s(\mathbb{R}^n)$ olsun. O zaman $T$, $k$ kez sürekli türevlenebilen bir $f$ fonksiyonudur. $|\beta| \le k$ için, $|x| \to \infty$ iken $\partial^\beta f(x) \to 0$ olur ve şu geçerlidir:
$$ \sup_x |\partial^\beta f(x)| \le C \lVert f \rVert_{H^s} , \qquad C^2 = (2\pi)^{2|\beta|} \int_{\mathbb{R}^n} (1 + |\xi|^2)^{|\beta| - s} \, d\xi < \infty . $$ {#eq:tdis-embedding}
:::

::: proof
$|\beta| \le k$ olsun. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \int |(2\pi \xi)^\beta \hat T(\xi)| \, d\xi \le (2\pi)^{|\beta|} \int (1 + |\xi|^2)^{\frac{|\beta| - s}{2}} \, (1 + |\xi|^2)^{\frac s2} |\hat T(\xi)| \, d\xi \le C \lVert T \rVert_{H^s} . $$
$2(|\beta| - s) + n < 0$ olduğundan, bir önceki ispattaki gibi, $C$ sonludur. $\beta = 0$ için bu, $\hat T \in L^1(\mathbb{R}^n)$ olduğunu söyler. @thm:tdis-isomorphism gereğince $T$, $\hat T$'nin ters dönüşümüdür; bu da şu fonksiyondur:
$$ f(x) = \int \hat T(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi . $$
Riemann-Lebesgue lemması (@thm:ftr-riemann-lebesgue) gereğince $f$ süreklidir ve sonsuzda $0$'a yakınsar. $|\beta| \le k$ için $(2\pi \xi)^\beta \hat T$ integrallenebilir olduğundan integral işareti altında türev alabiliriz (@thm:mct-parameter-derivative). Demek ki $\partial^\beta f$, $(2\pi i \xi)^\beta \hat T$'nin ters dönüşümüdür ve bu, sınırı ve $0$ limitini verir.
:::

İspat, seri yerine bir integralle, @thm:ltwo-sobolev-embedding teoreminin ispatıdır. $s > \frac n2$ koşulu kaldırılamaz: @exr:tdis-sobolev-embedding sınır durumunu ele alır.

## Normu hesaplamak

::: algorithm alg:tdis-sobolev (Örneklenmiş bir fonksiyonun Sobolev normu)
1. girdi: $\mathbb{R}$ üzerinde, $[-A, A]$ dışında küçük olan $f$, bir $s$ mertebesi ve bir $N$ çift sayısı
2. $h = \frac{2A}{N}$ ve $j = 0, \dots, N - 1$ için $x_j = -A + jh$ olsun; $\sigma = 0$ olsun
3. $k = -\frac N2, \dots, \frac N2 - 1$ için $\xi_k = \frac{k}{2A}$ olsun, $F_k = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k}$'yi hesaplayın ve $\sigma$'ya $\frac{1}{2A} (1 + \xi_k^2)^s |F_k|^2$'yi ekleyin
4. $\sqrt\sigma$'yı döndürün
:::

```go file=examples/N8/tempered/tempered.go region=sobolev
for k := -n / 2; k < n/2; k++ {
    xi := float64(k) / (2 * a)
    var c complex128
    for j, v := range y {
        x := -a + float64(j)*h
        c += complex(h*v, 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
    }
    r := cmplx.Abs(c)
    total += math.Pow(1+xi*xi, s) * r * r / (2 * a)
}
return math.Sqrt(total)
```

$f(x) = e^{-\pi x^2}$ için kesin değer $\lVert f \rVert_{H^1}^2 = \int (1 + \xi^2) e^{-2\pi \xi^2} \, d\xi = \frac{1}{\sqrt2} \big( 1 + \frac{1}{4\pi} \big)$'dir. $A = 8$ ve $N = 256$ ile algoritma, bunun karekökü olarak $0.873714$ döndürür. $n = s = 1$ ve $\beta = 0$ için @eq:tdis-embedding içindeki sabit $C = \sqrt\pi$'dir, dolayısıyla gömme $\sup |f| \le 1.5486$ verir. Gerçek değer $1$'dir.

$A = 4$ ile, $\pm\frac12$'de $\frac12$ değeriyle örneklenen kutu için, $N$ sayısı $256$'dan $1024$'e büyürken $s = 1$'deki çıktı $1.38$'den $2.16$'ya büyür. $s = \frac14$'te yalnızca $1.03$'ten $1.05$'e değişir. Bu, kutunun $H^{1/4}$'te olup $H^1$'de olmamasıyla uyuşur.

::: check chk:tdis-sobolev
1. $e^{-|x|}$ hangi $s$'ler için $H^s(\mathbb{R})$'dedir?
2. $1$ sabiti $H^s(\mathbb{R})$ uzaylarından birinde midir?
3. $T \in H^s(\mathbb{R}^n)$ olsun. $\Delta T$ hangi uzaydadır?
:::
