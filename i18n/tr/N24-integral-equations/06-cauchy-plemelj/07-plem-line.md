---
title: Doğru
source: content/N24-integral-equations/06-cauchy-plemelj/07-plem-line.md
source_hash: "aa37a2e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek doğru bir kapalı eğri değildir, ama daha basittir: eğriliği yoktur. Onu $-\infty$'dan $\infty$'a doğru geçersek üst yarı düzlem sol tarafındadır. Yeni soru, sonsuzda ne olduğudur. $L^2(\mathbb{R})$'de, bir Hölder koşulunu sağlayan yoğunluklar alırız:
$$ \varphi \in L^2(\mathbb{R}) , \qquad |\varphi(x) - \varphi(x')| \le N |x - x'|^\alpha \quad (x, x' \in \mathbb{R}) , $$ {#eq:plem-line-class}
burada $0 < \alpha \le 1$ ve $N$ bir sayıdır. $\varphi \in L^2(\mathbb{R}) \cap C^\alpha(\mathbb{R})$ yazarız. Böyle bir fonksiyon sınırlıdır: $|\varphi(x)| = b$ ise $x$ çevresinde, uzunluğu yalnızca $b$, $N$ ve $\alpha$'ya bağlı olan ve $b$ ile artan bir aralık üzerinde $|\varphi| \ge \frac b2$'dir ve $\int |\varphi|^2$ sonludur. Demek ki $\varphi$, daha küçük her üsle de bir Hölder koşulunu sağlar.

Doğru üzerinde olmayan $z$ ve $x \in \mathbb{R}$ için şunlar olsun:
$$ \Phi(z) = \frac{1}{2\pi i} \int_{-\infty}^\infty \frac{\varphi(\tau)}{\tau - z} \, d\tau , \qquad (S\varphi)(x) = \frac{1}{\pi i} \operatorname{PV} \int_{-\infty}^\infty \frac{\varphi(\tau)}{\tau - x} \, d\tau = \frac{1}{\pi i} \int_0^\infty \frac{\varphi(x + u) - \varphi(x - u)}{u} \, du . $$ {#eq:plem-line-integrals}
Esas değerin boşluğu $|\tau - x| \le \varepsilon$'dur. $\frac1u$, $u > 1$ için karesi integrallenebilir olduğundan, bütün integraller Cauchy-Schwarz eşitsizliği gereğince sonsuzda mutlak yakınsar. Son integral 0'da @eq:plem-line-class gereğince yakınsar. $\Phi$ fonksiyonu doğru üzerinde olmayan noktalarda holomorftur: $[-R, R]$ üzerinde bu @prop:cif-integral-holomorphic önermesidir, kalanı ise $z$ noktalarının kompakt kümeleri üzerinde düzgün olarak küçüktür.

::: proposition prop:plem-line (Doğru üzerinde sıçrama formülleri) {lean="none: Mathlib has no Hilbert transform and no boundary values of Cauchy integrals"}
$0 < \alpha \le 1$ ile $\varphi \in L^2(\mathbb{R}) \cap C^\alpha(\mathbb{R})$ olsun.

1. $\Phi$'nin üst yarı düzlemden ve alt yarı düzlemden doğruya sürekli genişlemeleri vardır. Bunların doğru üzerindeki değerleri sınırlı fonksiyonlardır ve
$$ \Phi^+ = \tfrac12 \varphi + \tfrac12 S\varphi , \qquad \Phi^- = -\tfrac12 \varphi + \tfrac12 S\varphi . $$ {#eq:plem-line-jump}
2. $H$, @def:plch-hilbert içindeki Hilbert dönüşümü olmak üzere, hemen hemen her yerde $S\varphi = i \, H\varphi$'dir. Demek ki $S = iH$, $L^2(\mathbb{R})$ üzerinde $S^2 = I$ olan üniter bir operatöre genişler.
:::

::: proof
*Madde 1.* $\alpha < 1$ olduğunu varsayabiliriz. $y > 0$ ile $z = x + iy$ ve $\tau = x + u$ olsun.
$$ \frac{1}{\tau - z} = \frac{1}{u - iy} = \frac{u}{u^2 + y^2} + \frac{iy}{u^2 + y^2} $$ {#eq:plem-line-kernel}
eşitliğinden şunu elde ederiz:
$$ \Phi(x + iy) = \frac{1}{2\pi} \int_{-\infty}^\infty \frac{y \, \varphi(x + u)}{u^2 + y^2} \, du + \frac{1}{2\pi i} \int_0^\infty \big( \varphi(x + u) - \varphi(x - u) \big) \, \frac{u}{u^2 + y^2} \, du . $$ {#eq:plem-line-parts}
$\int_{-\infty}^\infty \frac{y \, du}{u^2 + y^2} = \pi$ olduğundan birinci terimin $\frac12 \varphi(x)$'ten farkı en çok şudur:
$$ \frac{N}{2\pi} \int_{-\infty}^\infty \frac{y |u|^\alpha}{u^2 + y^2} \, du = \frac{N y^\alpha}{2\pi} \int_{-\infty}^\infty \frac{|v|^\alpha}{1 + v^2} \, dv . $$
İkinci terimin $\frac12 (S\varphi)(x)$'ten farkı yalnızca $\frac1u$ yerine gelen $\frac{u}{u^2 + y^2}$ çarpanıdır ve $\frac1u - \frac{u}{u^2 + y^2} = \frac{y^2}{u(u^2 + y^2)}$'dir. $u \le 1$ için $|\varphi(x + u) - \varphi(x - u)| \le N (2u)^\alpha$'yı, $u \ge 1$ için Cauchy-Schwarz eşitsizliğini kullanırız. Demek ki fark en çok şudur:
$$ \frac{2^\alpha N}{2\pi} \int_0^1 \frac{u^{\alpha - 1} y^2}{u^2 + y^2} \, du + \frac{y^2}{2\pi} \cdot 2 \lVert \varphi \rVert_2 \le B \, (y^\alpha + y^2) , $$
burada $B$, $x$'e bağlı değildir. $u = yv$ değişken değiştirmesi birinci sınırı verir. Demek ki $y \to 0+$ iken $\Phi(x + iy) \to \frac12 \varphi(x) + \frac12 (S\varphi)(x)$'tir ve bu yakınsama $x$'e göre düzgündür. Limit, sürekli fonksiyonların düzgün limiti olarak süreklidir ve $\Phi$'nin genişlemesi süreklidir. $S\varphi$ fonksiyonu aynı iki eşitsizlik gereğince sınırlıdır. $y < 0$ için @eq:plem-line-parts içindeki birinci terim işaret değiştirir, ikincisi değişmez.

*Madde 2.* $H_\varepsilon$, @prop:plch-principal-value içindeki operatör olsun. $\tau = x - y$ ile
$$ H_\varepsilon \varphi(x) = \frac1\pi \int_{\varepsilon < |y| < 1/\varepsilon} \frac{\varphi(x - y)}{y} \, dy = -\frac1\pi \int_{\varepsilon < |\tau - x| < 1/\varepsilon} \frac{\varphi(\tau)}{\tau - x} \, d\tau \to -\frac1\pi \cdot \pi i \, (S\varphi)(x) = -i \, (S\varphi)(x) $$
ve bu her $x$ için doğrudur. @prop:plch-principal-value gereğince $f \in L^1 \cap L^2$ için $L^2$'de $H_\varepsilon f \to Hf$'dir. İspatı, $H_\varepsilon$'un, Fourier dönüşümü 2 ile sınırlı olan integrallenebilir bir fonksiyonla evrişim olduğunu gösterir. Demek ki bütün $f \in L^2(\mathbb{R})$'ler için $\lVert H_\varepsilon f \rVert_2 \le 2 \lVert f \rVert_2$'dir. $L^1 \cap L^2$ yoğun olduğundan her $f \in L^2(\mathbb{R})$ için $L^2$'de $H_\varepsilon f \to Hf$'dir. Bir alt dizi hemen hemen her yerde yakınsar, dolayısıyla hemen hemen her yerde $H\varphi = -i S\varphi$'dir. @thm:plch-hilbert-unitary gereğince $H$ üniterdir ve $H^2 = -I$'dır. Demek ki $iH$ üniterdir ve $(iH)^2 = I$'dır.
:::

Fourier tarafında $H$, $-i \operatorname{sgn} \xi$ ile çarpar ve dolayısıyla $S$, $\operatorname{sgn} \xi$ ile çarpar. Bu, $S$'nin katsayıları $n \ge 0$ için 1 ile, $n < 0$ için $-1$ ile çarptığı çember üzerindeki resmin aynısıdır.

## $i0$ içeren formüller

$\psi \in L^2(\mathbb{R}) \cap C^\alpha(\mathbb{R})$ olsun, örneğin kompakt destekli, sürekli türevlenebilir bir fonksiyon. $\frac{\psi(x)}{x - i\varepsilon}$'un integrali, $\psi$ yoğunluğu için $2\pi i \, \Phi(i\varepsilon)$'dur. Demek ki 0 noktasında @eq:plem-line-jump şunu söyler:
$$ \lim_{\varepsilon \to 0+} \int_{-\infty}^\infty \frac{\psi(x)}{x \mp i\varepsilon} \, dx = \operatorname{PV} \int_{-\infty}^\infty \frac{\psi(x)}{x} \, dx \pm \pi i \, \psi(0) . $$ {#eq:plem-i-zero}
Fizikçiler bunu çekirdekler arasında bir eşitlik olarak yazar:
$$ \frac{1}{x \mp i0} = \operatorname{PV} \frac1x \pm \pi i \, \delta(x) . $$ {#eq:plem-dirac}
Burada $\delta$, [[dirac-delta-distribution|Dirac delta]]sıdır. Eşitlik, böyle her $\psi$ fonksiyonu için @eq:plem-i-zero demektir, daha fazlası değil. @eq:plem-line-kernel içindeki resim iki terimi de gösterir. $\frac{1}{x - i\varepsilon}$'un gerçek kısmı bir tek fonksiyondur ve 0'dan uzakta $\frac1x$ gibi görünür. Sanal kısım, alanı $\pi$ olan bir tepedir (@fig:plem-line).

::: figure fig:plem-line {fig=n24-plem-line width=0.95}
$\varepsilon = 0.4$, $0.2$ ve $0.1$ için $\frac{1}{x - i\varepsilon}$'un $\frac{x}{x^2 + \varepsilon^2}$ gerçek kısmı (solda) ve $\frac{\varepsilon}{x^2 + \varepsilon^2}$ sanal kısmı (sağda).
:::

::: example ex:plem-gauss (Bir Gauss fonksiyonuna karşı)
$\psi(x) = e^{-x^2}$ olsun. O zaman $\frac{\psi(x)}{x}$ bir tek fonksiyondur, dolayısıyla esas değeri 0'dır ve $\psi(0) = 1$'dir. Demek ki
$$ \lim_{\varepsilon \to 0+} \int_{-\infty}^\infty \frac{e^{-x^2}}{x - i\varepsilon} \, dx = \pi i . $$
$\varepsilon = 0.1$, $0.01$ ve $0.001$ için bir program $2.81630 i$, $3.10646 i$ ve $3.13805 i$ verir; $\pi = 3.14159$'dur. Hata $2 \sqrt\pi \, \varepsilon$'a yakındır.
:::

## Gerçek kısım ve sanal kısım

::: corollary cor:plem-half-plane (Yarı düzlemde fonksiyonlar) {lean="none: rests on prop:plem-line"}
$F$, $\operatorname{Im} z \ge 0$ için sürekli ve sınırlı, $\operatorname{Im} z > 0$ için holomorf olsun ve $y \to \infty$ iken $F(iy) \to 0$ olsun. Doğru üzerinde $f(x) = F(x)$'in @eq:plem-line-class koşulunu sağladığını varsayın ve gerçek $u$ ve $v$ ile $f = u + iv$ yazın. O zaman $Sf = f$'dir ve hemen hemen her yerde
$$ Hu = v , \qquad Hv = -u . $$ {#eq:plem-conjugate-pair}
:::

::: proof
$\Phi$, $f$'nin Cauchy integrali olsun. Üst yarı düzlemde $G = F - \Phi$, alt yarı düzlemde $G = -\Phi$ olsun. Doğru üzerindeki limitler $f - \Phi^+$ ve $-\Phi^-$'dir ve @eq:plem-line-jump gereğince uyuşurlar. Demek ki $G$ düzlemde süreklidir ve @lem:plem-glue gereğince tam fonksiyondur. $\Phi$ fonksiyonu $|\operatorname{Im} z| \ge 1$ için Cauchy-Schwarz eşitsizliği gereğince, $0 < |\operatorname{Im} z| < 1$ için ise @prop:plem-line içindeki düzgün limitler gereğince sınırlıdır. Demek ki $G$ sınırlıdır ve @thm:cif-liouville gereğince sabittir. Aynı eşitsizlik $y \to \infty$ iken $\Phi(iy) \to 0$ verir. Demek ki sabit 0'dır. Buradan alt yarı düzlemde $\Phi = 0$'dır, $\Phi^- = 0$ ve $Sf = f$'dir. @prop:plem-line gereğince $H(u + iv) = -i(u + iv) = v - iu$'dur. $H$ gerçek fonksiyonları gerçek fonksiyonlara gönderdiğinden gerçek kısımları ve sanal kısımları karşılaştırabiliriz.
:::

Demek ki böyle bir fonksiyonun doğru üzerindeki gerçek kısmı sanal kısmını belirler. Fizikte bu eşitlikler dağılma (dispersiyon) bağıntıları adıyla bilinir. Orada $F$, bir maddenin $x$ frekanslı bir dalgaya nasıl tepki verdiğini betimler. Fonksiyon bir yarı düzlemde holomorftur, çünkü tepki nedenden önce gelemez.

::: check chk:plem-line
1. $\lim_{\varepsilon \to 0+} \int_{-\infty}^\infty \frac{e^{-x^2}}{x - 1 + i\varepsilon} \, dx$, bir esas değerle yazılınca nedir?
2. $L^2(\mathbb{R}) \cap C^1(\mathbb{R})$'de, değerleri gerçek olan ve $S\varphi = \varphi$'yi sağlayan bir $\varphi \ne 0$ fonksiyonu var mıdır?
3. Neden yalnızca Hölder koşulu yetmez de sonsuzda bir koşulla birlikte @eq:plem-line-class gerekir?
:::
