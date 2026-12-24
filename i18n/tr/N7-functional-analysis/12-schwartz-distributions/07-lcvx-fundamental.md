---
title: "Temel çözümler"
source: content/N7-functional-analysis/12-schwartz-distributions/07-lcvx-fundamental.md
source_hash: "2a0bf820"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L = \sum_{|\alpha| \le k} a_\alpha \partial^\alpha$, $\mathbb{R}^n$ üzerinde $a_\alpha \in \mathbb{C}$ sabit katsayılı bir diferansiyel operatör olsun. $L u = f$'yi birçok $f$ sağ tarafı için çözmek için, onu bir kez, $f = \delta$ için çözmek yeterlidir.

::: definition def:lcvx-fundamental (Temel çözüm)
$\mathbb{R}^n$ üzerinde sabit katsayılı bir $L$ operatörü için, $L E = \delta$ olan bir $E \in \mathcal{D}'(\mathbb{R}^n)$ distribüsyonuna **diferansiyel operatörün temel çözümü** (fundamental solution of a differential operator) denir.
:::

::: lean def:lcvx-fundamental
:::

@prop:lcvx-heaviside gereğince $H$, $d/dx$'in bir temel çözümüdür, $\frac12 |x|$ de $d^2/dx^2$'nin bir temel çözümüdür. $L h = 0$ ise $E + h$ başka bir temel çözümdür; örneğin $d^2/dx^2$ için $\frac12 |x| + a x + b$.

## Düzlemde ve uzayda Laplace operatörü

$\Delta = \partial_1^2 + \dots + \partial_n^2$ olsun. $r = |x|$ olmak üzere radyal bir $e(r)$ fonksiyonu için $\Delta e$, düzlemde $e'' + e'/r$, uzayda $e'' + 2 e'/r$'dir. Demek ki $\mathbb{R}^2$ üzerinde $\log |x|$ ve $\mathbb{R}^3$ üzerinde $1/|x|$, $0$'ın dışında harmoniktir. İkisi de yerel integrallenebilirdir, çünkü kutupsal koordinatlarda $\int_0^1 r |\log r| \, dr$ ve $\int_0^1 r^2 \, r^{-1} \, dr$ sonludur. Delta, Green ve Gauss teoremlerinin $0$'daki sınır terimlerinden gelir. @fig:lcvx-fundamental içindeki resim iki fonksiyonu gösteriyor.

::: figure fig:lcvx-fundamental {fig=n7-lcvx-fundamental width=0.95}
Solda: düzlemde $E_2(x) = \frac{1}{2 \pi} \log |x|$'in düzey eğrileri, $0$ merkezli çemberler. Sağda: $|x| \le 2$ için, $0$'dan geçen bir doğru boyunca $E_2$ ve $E_3(x) = -\frac{1}{4 \pi |x|}$. İkisi de $0$'da $-\infty$'a ıraksar, $E_3$ daha hızlı.
:::

::: theorem thm:lcvx-fundamental-laplace (Laplace operatörünün temel çözümleri) {lean="none: Mathlib has no Green formula for the region outside a ball"}
1. $\mathbb{R}^2$ üzerinde $E_2(x) = \frac{1}{2 \pi} \log |x|$, $\Delta E_2 = \delta$ eşitliğini sağlar.
2. $\mathbb{R}^3$ üzerinde $E_3(x) = - \frac{1}{4 \pi |x|}$, $\Delta E_3 = \delta$ eşitliğini sağlar.
:::

::: proof
Madde 1. $\varphi$'nin desteği $B(0, R)$ içinde olsun. Baskın yakınsaklık gereğince şu geçerlidir:
$$ \langle \Delta E_2, \varphi \rangle = \int E_2 \, \Delta \varphi \, dx = \lim_{\varepsilon \to 0} \iint_{D_\varepsilon} E_2 \, \Delta \varphi \, dA , $$
burada $D_\varepsilon$, $\varepsilon \le |x| \le R$ dairesel halkasıdır. $E = E_2$ ve $x = (x_1, x_2)$ yazın ve şöyle tanımlayın:
$$ P = - (E \, \partial_2 \varphi - \varphi \, \partial_2 E) , \qquad Q = E \, \partial_1 \varphi - \varphi \, \partial_1 E . $$
O zaman $D_\varepsilon$ üzerinde $\partial_1 Q - \partial_2 P = E \Delta \varphi - \varphi \Delta E = E \Delta \varphi$ olur. @thm:green-general teoremini, dış çember saat yönünün tersine, iç çember saat yönünde dolaşılarak uygulayın. Dış çember üzerinde $\varphi$ ve türevleri $0$'dır. $(\varepsilon \cos t, \varepsilon \sin t)$ çemberi üzerinde, $\partial_r$, $x/|x|$ boyunca türev olmak üzere, $P \, dx_1 + Q \, dx_2 = (E \, \partial_r \varphi - \varphi \, \partial_r E) \, \varepsilon \, dt$ olur. Buradan şu çıkar:
$$ \iint_{D_\varepsilon} E \, \Delta \varphi \, dA = - \int_0^{2 \pi} \Big( \frac{\log \varepsilon}{2 \pi} \partial_r \varphi - \frac{\varphi}{2 \pi \varepsilon} \Big) \varepsilon \, dt . $$
Birinci parça en çok $\varepsilon |\log \varepsilon| \sup |\nabla \varphi| \to 0$'dır. İkinci parça, $\varphi$'nin çember üzerindeki ortalamasıdır ve $\varphi(0)$'a yakınsar.

Madde 2. $S_\varepsilon$, $\mathbb{R}^3$'te $\varepsilon \le |x| \le R$ kabuğu, $E = E_3$ ve $\mathbf{F} = E \nabla \varphi - \varphi \nabla E$ olsun. O zaman $S_\varepsilon$ üzerinde $\operatorname{div} \mathbf{F} = E \Delta \varphi$'dir ve @thm:gauss-general gereğince $\iiint_{S_\varepsilon} E \Delta \varphi \, dV$, $\mathbf{F}$'nin $S_\varepsilon$'dan dışarı akısıdır. İç küre üzerinde dış normal $- x/\varepsilon$'dur, $E = -1/(4 \pi \varepsilon)$ ve $\partial_r E = 1/(4 \pi \varepsilon^2)$'dir. Demek ki akı şudur:
$$ \iint_{|x| = \varepsilon} \Big( \frac{1}{4 \pi \varepsilon} \partial_r \varphi + \frac{\varphi}{4 \pi \varepsilon^2} \Big) \, dS . $$
Birinci parça en çok $\varepsilon \sup |\nabla \varphi|$'dir; ikinci parça, $\varphi$'nin küre üzerindeki ortalamasıdır ve $\varphi(0)$'a yakınsar.
:::

Sabitler, işaret farkıyla, birim çemberin uzunluğunun ve birim kürenin alanının çarpmaya göre tersleridir. @exr:lcvx-heat alıştırması ısı operatörünü işler.

## Evrişim ve Lu = f'nin çözümü

$u \in \mathcal{D}'(\mathbb{R}^n)$ ve $f \in C_c^\infty(\mathbb{R}^n)$ için evrişim şu fonksiyondur:
$$ (u * f)(x) = \langle u , f(x - \cdot) \rangle , $$
burada $f(x - \cdot)$, $y \mapsto f(x - y)$ test fonksiyonudur. $u = u_g$ için bu, N6'nın $g * f$ evrişimidir ve $\delta * f = f$'dir.

::: proposition prop:lcvx-solve (Lu = f'yi çözmek) {lean="none: Mathlib has no convolution of a distribution and a test function"}
$u \in \mathcal{D}'(\mathbb{R}^n)$ ve $f \in C_c^\infty(\mathbb{R}^n)$ olsun.

1. $u * f$ fonksiyonu pürüzsüzdür ve $\partial^\alpha (u * f) = u * \partial^\alpha f = (\partial^\alpha u) * f$ olur.
2. $E$, $L$'nin bir temel çözümü ise $L (E * f) = f$ olur.
:::

::: proof
Madde 1. $x$'i ve bir $e_j$ birim vektörünü sabitleyin ve $0 < |t| \le 1$ için $\theta_t(y) = (f(x + t e_j - y) - f(x - y))/t$ olsun. Bunların destekleri ortak bir kompakt kümenin içindedir ve ortalama değer teoremi gereğince düzgün olarak $\partial^\beta \theta_t \to \partial^\beta [(\partial_j f)(x - \cdot)]$ olur. Demek ki $\mathcal{D}(\mathbb{R}^n)$'de $\theta_t \to (\partial_j f)(x - \cdot)$ ve $\partial_j (u * f)(x) = (u * \partial_j f)(x)$ olur. Aynı biçimde $u * f$ süreklidir ve tümevarım bütün türevleri verir. $(\partial_j f)(x - y) = - \partial_{y_j} [f(x - y)]$ olduğundan $u * \partial_j f = (\partial_j u) * f$ de olur.

Madde 2. 1\. madde gereğince $L (E * f) = (L E) * f = \delta * f = f$'dir.
:::

$n = 2$ ve $f \in C_c^\infty(\mathbb{R}^2)$ için bu şunu söyler:
$$ u(x) = \frac{1}{2 \pi} \int_{\mathbb{R}^2} \log |x - y| \, f(y) \, dy $$ {#eq:lcvx-log-potential}
fonksiyonu $\Delta u = f$'nin bir çözümüdür. Öteki her çözüm ondan harmonik bir fonksiyon kadar farklıdır.

Sabit katsayılı operatörlerin hepsinin bir temel çözümü var mıdır? Malgrange ve Ehrenpreis, birbirinden bağımsız olarak, evet yanıtını verdi [@malgrange1956; @ehrenpreis1954].

::: theorem thm:lcvx-malgrange-ehrenpreis (Malgrange-Ehrenpreis) {lean="none: Mathlib has no theorem on fundamental solutions of operators with constant coefficients"}
$\mathbb{R}^n$ üzerinde sabit katsayılı her $L \ne 0$ diferansiyel operatörünün bir temel çözümü vardır.
:::

İspatlar N8'in Fourier dönüşümünü ve Hahn-Banach teoremini kullanır. @exr:lcvx-malgrange1956 alıştırması adi diferansiyel operatörleri işler.

## Izgara üzerinde Poisson denklemi

@eq:lcvx-log-potential çözümünü bilgisayarda beş nokta fark denklemiyle karşılaştırarak kontrol ederiz.

::: algorithm alg:lcvx-poisson (Poisson denklemini evrişimle çözmek)
1. girdi: desteği $[-1, 1]^2$ karesinin içinde olan $f$ ve bir $N$ çift sayısı; $h = 2/N$ olsun ve $y_{i j}$, karedeki kenarı $h$ olan $N^2$ hücrenin merkezleri olsun
2. $[-2, 2]^2$ üzerindeki $h$ adımlı ızgaranın her $x$ düğümü için $u(x) = \frac{h^2}{2 \pi} \sum_{i, j} f(y_{i j}) \log |x - y_{i j}|$ alın
3. aynı düğümlerde, $[-2, 2]^2$'nin sınırında $v = u$ olan ve her iç düğümde $v(x + h e_1) + v(x - h e_1) + v(x + h e_2) + v(x - h e_2) - 4 v(x) = h^2 f(x)$ olan $v$'yi ardışık aşırı gevşetmeyle bulun
4. düğümler üzerinden $\max |u - v|$ değerini döndürün
:::

```go file=examples/N7/distrib/distrib.go region=poisson
u := make([][]float64, m+1)
for a := range m + 1 {
    u[a] = make([]float64, m+1)
    for b := range m + 1 {
        x1, x2 := -2+float64(a)*h, -2+float64(b)*h
        s := 0.0
        for i := range n {
            for j := range n {
                y1, y2 := -1+(float64(i)+0.5)*h, -1+(float64(j)+0.5)*h
                s += f(y1, y2) * math.Log(math.Hypot(x1-y1, x2-y2))
            }
        }
        u[a][b] = h * h / (2 * math.Pi) * s
    }
}
```

Düğümler hiçbir zaman hücre merkezi değildir, dolayısıyla logaritma sonludur. Paketin testi algoritmayı $f(x) = \psi(|x|)$ için çalıştırır. Fark, $N = 16$ için $6.37 \times 10^{-4}$, $N = 32$ için $1.69 \times 10^{-4}$'tür. Fark $3.78$'e bölünmüştür; bu, mertebesi $2$ olan bir yöntemde olduğu gibi, $4$'e yakındır.

::: check chk:lcvx-fundamental
1. $\frac12 \operatorname{sign} x$'in $d/dx$'in bir temel çözümü olduğunu gösterin. $c$ ve $d$ sabitleriyle hangi $c H + d$ fonksiyonları temel çözümdür?
2. $\mathbb{R}^2 \setminus \{0\}$ üzerinde $\Delta \log |x| = 0$ olduğunu $x$ ve $y$ koordinatlarıyla kontrol edin.
3. $f \in C_c^\infty(\mathbb{R})$ için $H * f$'yi bir integral olarak yazın ve türevinin $f$ olduğunu kontrol edin.
:::
