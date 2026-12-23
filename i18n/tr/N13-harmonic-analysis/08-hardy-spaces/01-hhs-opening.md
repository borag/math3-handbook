---
title: "Sıfır ortalama fark yaratır"
source: content/N13-harmonic-analysis/08-hardy-spaces/01-hhs-opening.md
source_hash: "82634c69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^1(\mathbb{R})$, $[-r, r]$'nin dışında $0$ olsun. $|x| > r$ olan hemen her $x$ için, @thm:hht-kolmogorov gereğince $p = 1$ için de geçerli olan @lem:hht-away gereğince
$$ Hf(x) = \frac1\pi \int \frac{f(y)}{x - y} \, dy = \frac{1}{\pi x} \int f \, dy + \frac{1}{\pi x} \int \frac{y f(y)}{x - y} \, dy . $$ {#eq:hhs-tail}
$|x| \ge 2r$ için ikinci terim en çok $\frac{2r}{\pi x^2} \lVert f \rVert_1$'dir. Demek ki ancak ve ancak $\int f = 0$ ise $Hf$ sonsuzda integrallenebilirdir.

## Norm ne kadar büyüktür?

$N \ge 1$ olmak üzere $f_N = 1_{[0, 1]} - 1_{[N, N+1]}$ olsun. Bütün bu fonksiyonların $L^1$'deki normu $2$, integrali $0$'dır. $L(t) = t \log |t|$, $L(0) = 0$ ile şunu elde ederiz:
$$ Hf_N(x) = \frac1\pi \log \Big| \frac{x (x - N - 1)}{(x - 1)(x - N)} \Big| = F'(x) , \qquad F(x) = \frac1\pi \big( L(x) - L(x - 1) - L(x - N) + L(x - N - 1) \big) . $$ {#eq:hhs-antiderivative}
$F$ fonksiyonu süreklidir ve $\pm\infty$'da limiti $0$'dır. Dönüşüm, oranın $-1$ olduğu yerde, yani $x_{1, 2} = \frac12 (N + 1 \mp \sqrt{N^2 + 1})$ noktalarında $0$'dır. Bu noktaların arasında pozitif, $[x_1, x_2]$'nin dışında negatiftir. Simetri gereğince $F(x_1) = - F(x_2)$'dir. Demek ki
$$ \lVert Hf_N \rVert_1 = 4 F(x_2) = \frac4\pi \big( \log N + 1 + \log 2 \big) + o(1) \qquad (N \to \infty) . $$ {#eq:hhs-growth}
Son adım için: $x_2 - N - \frac12 \to 0$'dır. Demek ki $L(x_2) - L(x_2 - 1) = \log N + 1 + o(1)$'dir ve $\pi F(x_2)$'nin öteki iki terimi $2 \cdot \frac12 \log 2$'ye yakınsar.

$N = 10$, $100$ ve $1000$ için normlar $5.0886$, $8.0193$ ve $10.9510$'dur. İki fark $2.9307$ ve $2.9317$'dir ve $\frac4\pi \log 10 = 2.9317$'ye yakındır (@fig:hhs-growth). Her bloğun iki yanında da, $N$ uzaklığına varana dek, büyüklüğü $\frac{1}{\pi |x|}$ olan birer kuyruk vardır. Bu dört kuyruk $\frac4\pi$ çarpanını verir.

::: figure fig:hhs-growth {fig=n13-hhs-growth width=0.95}
$N = 1, 2, 4, \dots, 2^{20}$ için $Hf_N$'nin $L^1(\mathbb{R})$'deki normu, $\log_{10} N$'ye göre. Düz çizgi $\frac4\pi (\log N + 1 + \log 2)$'dir.
:::

Demek ki integralin $0$ olması $\lVert Hf \rVert_1$ için bir sınır vermez. Normu $f_N$ için yalnızca $\log N$ gibi büyüyen bir uzay arıyoruz. Bu uzay $H^1(\mathbb{R})$'dir.

Diskteki analitik fonksiyonların Hardy uzayları N29'un bir konusudur. Burada $H^1(\mathbb{R}^n)$, $\mathbb{R}^n$ üzerindeki fonksiyonların bir uzayıdır ve aynı harfi taşıyan Sobolev uzayı $W^{1,2}(\mathbb{R}^n)$'dir.

::: check chk:hhs-opening
1. $1_{[0, 1]} - c \, 1_{[0, 4]}$'ün dönüşümü hangi $c$'ler için integrallenebilirdir?
2. $x_2 = 1 + \frac{\sqrt2}{2}$ olmak üzere $\lVert Hf_1 \rVert_1$'i @eq:hhs-growth formülünden hesaplayın.
3. $x \to \infty$ için $Hf_N(x)$'in baş terimini bulun.
:::
