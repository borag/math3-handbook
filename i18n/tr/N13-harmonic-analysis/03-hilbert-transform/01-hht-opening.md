---
title: "Hangi sınırlar geçerli olabilir?"
source: content/N13-harmonic-analysis/03-hilbert-transform/01-hht-opening.md
source_hash: "1464efed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^2(\mathbb{R})$ için $Hf$ [[hilbert-transform|Hilbert dönüşümü]], $L^2(\mathbb{R})$'de şunu sağlayan fonksiyondur:
$$ \widehat{Hf}(\xi) = -i \operatorname{sgn}(\xi) \, \hat f(\xi) . $$ {#eq:hht-symbol}
$\hat f$'yi çarptığımız $-i \operatorname{sgn} \xi$ fonksiyonu $H$'nin *sembolü*dür; N8 ona çarpan der. @thm:plch-hilbert-unitary gereğince $\lVert Hf \rVert_2 = \lVert f \rVert_2$ ve $H^2 = -I$'dır ve gerçek $f$ için $Hf$ gerçektir. Son olgu $H \overline f = \overline{Hf}$ verir ve bununla N8'in $\langle Hf, g \rangle = - \langle f, Hg \rangle$ formülü şuna dönüşür:
$$ \int_{\mathbb{R}} (Hf) \, g \, dx = - \int_{\mathbb{R}} f \, (Hg) \, dx \qquad (f, g \in L^2(\mathbb{R})) . $$ {#eq:hht-transpose}

::: example ex:hht-pairs (İki çift)
1. $a < b$ için, @exr:plch-hilbert-interval gereğince, $H 1_{[a, b]}(x) = \frac1\pi \log \big| \frac{x - a}{x - b} \big|$'dir. Fonksiyon $b$'nin yakınında pozitif, $a$'nın yakınında negatiftir.
2. @thm:plch-hilbert-unitary teoreminden sonraki örnek gereğince $\frac{1}{1 + x^2}$'nin Hilbert dönüşümü $\frac{x}{1 + x^2}$'dir. Birinci fonksiyon $L^1$'dedir. İkincisi her $p > 1$ için $L^p$'dedir, ama $L^1$'de değildir.
:::

$-i \operatorname{sgn} \xi$ sembolü, $\xi$ yerine $r > 0$ olmak üzere $\xi / r$ koyarsak değişmez, $\xi$ yerine $-\xi$ koyarsak işaret değiştirir. Demek ki
$$ H\big( f(r \, \cdot) \big)(x) = (Hf)(rx) , \qquad H\big( f(- \, \cdot) \big)(x) = -(Hf)(-x) , $$ {#eq:hht-symmetry}
ve $H$, ötelemelerle değişmelidir (@exr:hht-scaling). $\lVert Hf \rVert_q \le C \lVert f \rVert_p$ sınırına, $f(x)$ yerine $f(rx)$ ile bakalım. Sol taraf $r^{-1/q}$ çarpanını, sağ taraf $r^{-1/p}$ çarpanını alır. $p \ne q$ için $r$'yi, sınır bozulacak biçimde seçebiliriz. Demek ki $q = p$ olası biricik durumdur.

Blok $p = \infty$ ve $p = 1$'i dışlar. Üstelik $\int f \ne 0$ olan $f \in L^1$ için $Hf$ hiçbir zaman integrallenebilir değildir; bu, $H$'nin @sec:hht-weak kısmındaki $L^1$'e genişlemesiyle, @exr:hht-mean-zero gereğincedir. Neden yine $\frac{1}{\pi x} \int f$ kuyruğudur.

Şimdiye kadar $H$, $L^2(\mathbb{R})$ üzerinde tanımlıdır. $f \in L^p$ olsun. $f(x) \ne 0$ olan hemen her $x$'te $\frac1\pi \int \frac{f(y)}{x - y} \, dy$ integrali mutlak yakınsamaz, dolayısıyla $Hf$'yi tanımlamaz. Üç adımda ilerleriz:

1. $L^2 \cap L^p$ üzerindeki $\lVert Hf \rVert_p \le C \lVert f \rVert_p$ sınırı, $1 < p < \infty$ için $H$'yi $L^p$'ye genişletir (@sec:hht-riesz).
2. $L^1 \cap L^2$ üzerindeki bir zayıf sınır, ölçüde limitlerle, $H$'yi $L^1$'e genişletir (@sec:hht-weak).
3. $1 \le p < \infty$ için kesilmiş integraller hemen her $x$ için $Hf(x)$'e yakınsar (@sec:hht-truncations).

::: check chk:hht-opening
1. Hangi $x$ için $H 1_{[0,1]}(x) = 0$'dır?
2. $f$ fonksiyonu $L^2(\mathbb{R})$'dedir ve $Hf = f$'dir. $f$ nedir?
3. Doğrusal bir $T$ operatörü $r > 0$ için $T(f(r \, \cdot)) = r^{-1} (Tf)(r \, \cdot)$ koşulunu sağlıyor. Hangi üsler, $f, Tf \neq 0$ ile, $\lVert Tf \rVert_q \le C \lVert f \rVert_p$'yi sağlayabilir?
:::
