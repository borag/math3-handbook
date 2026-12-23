---
title: "Alıştırmalar"
source: content/C6-signal-processing/07-wavelets/exercises.md
source_hash: "f2dbc8b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wvlt-haar-four {level=1}
$(2, 6, 5, 1)$'in Haar dönüşümünü @eq:wvlt-haar-step adımının iki uygulamasıyla hesaplayın ve enerjiyi kontrol edin.
:::

::: exercise exr:wvlt-rebuild {level=1}
$4$ uzunluğunda bir kaydın son ortalaması $6$, son farkı $-2$ ve ilk adımın farkları $(\sqrt2, 0)$'dır; hepsi @eq:wvlt-haar-step içindeki çarpanlarladır. Kaydı bulun.
:::

::: exercise exr:wvlt-count {level=1}
$f$, tek bir sıçrama dışında doğru üzerinde sabit olsun ve $\psi$, @thm:wvlt-cohen teoremindeki gibi $L$ katsayılı bir filtrenin dalgacığı olsun. $L = 2$, $4$ ve $8$ için, $0 \le j < 10$ olan kaç $\langle \psi_{j, k}, f \rangle$ katsayısı sıfırdan farklı olabilir?
:::

::: exercise exr:wvlt-haar-step {level=2}
@prop:wvlt-haar-step önermesini ispatlayın.
:::

::: exercise exr:wvlt-haar-error {level=2}
$[0, 1]$ üzerinde $|f(x) - f(y)| \le K|x - y|$ olsun ve $P_j f$, $f$'nin $2^{-j}$ uzunluğundaki aralıklar üzerindeki ortalama değerlerini alsın. $L^2([0, 1])$'de $\lVert f - P_j f \rVert \le \frac{K}{\sqrt{12}} \, 2^{-j}$ olduğunu ve $f(x) = Kx$ için eşitliğin sağlandığını gösterin. @ex:wvlt-jump-third örneğindeki fonksiyon için hata nedir?
:::

::: exercise exr:wvlt-spline {level=2}
İkinci dereceden B-spline $\varphi = \mathbf{1}_{[0, 1)} * \mathbf{1}_{[0, 1)} * \mathbf{1}_{[0, 1)}$'dir. İnceltme denklemini, $h$ filtresini ve $m_0$'ın $\pi$'deki sıfırının mertebesini bulun. Ötelemeler ortonormal midir?
:::

::: exercise exr:wvlt-orthogonal-hat {level=2}
$\varphi$, @ex:wvlt-hat örneğindeki şapka ve $\hat\varphi_{\perp} = \hat\varphi/\sqrt F$ olsun. $\varphi_\perp$'nin bir inceltme denklemi sağladığını gösterin, onun $m_0$ fonksiyonunu bulun ve @eq:wvlt-cmf eşitliğini kontrol edin.
:::

::: exercise exr:wvlt-check-four {level=2}
@eq:wvlt-four filtresinin toplamının $\sqrt2$ olduğunu, @eq:wvlt-cmf-taps eşitliğini sağladığını ve $\sum_n g[n] = \sum_n n \, g[n] = 0$ olduğunu elle kontrol edin. Bundan, bir rampada ayrıntıların $0$ olduğu neden çıkar?
:::

::: exercise exr:wvlt-lifting {level=2}
@prop:wvlt-lifting önermesini ispatlayın.
:::

::: exercise exr:wvlt-lifting-filters {level=2}
@eq:wvlt-lifting-five-three formüllerini $s[k] = \sum_n u[n] \, x[2k + n]$ ve $d[k] = \sum_n v[n] \, x[2k + n]$ olarak yazın. $x[n] = \alpha n + \beta$'nın $d = 0$ ve $s[k] = x[2k]$ verdiğini gösterin.
:::

::: exercise exr:wvlt-symmetric {level=3}
@prop:wvlt-symmetric önermesini üç adımda ispatlayın.

1. @eq:wvlt-cmf-taps eşitliğini sıfırdan farklı ilk ve son katsayıyla kullanarak $M$'nin tek sayı olduğunu gösterin.
2. $e[k] = h[2k]$ ve $o[k] = h[2k + 1]$ olsun. $|\hat e| = |\hat o|$ olduğunu gösterin ve her frekansta $|\hat e|^2 = \frac12$ olduğu sonucunu çıkarın.
3. $e$'nin sıfırdan farklı yalnız bir katsayısı olduğunu gösterin.
:::

::: exercise exr:wvlt-six-taps {level=3}
$p = 3$ için $6$ katsayılı filtreyi kapalı biçimde bulun. $r(\omega) = \alpha + \beta e^{-i\omega} + \gamma e^{-2i\omega}$ yazın ve $\alpha + \gamma$ için bir denklemle başlayın.
:::

::: exercise exr:wvlt-partition {level=3}
$h$, $m_0(0) = 1$ ve $m_0(\pi) = 0$ olan sonlu bir filtre olsun ve sınırlı destekli $\varphi \in L^2(\mathbb{R})$, @eq:wvlt-refinement denklemini ve $\int \varphi = 1$ eşitliğini sağlasın. $S(x) = \sum_k \varphi(x - k)$ olsun. Hemen her $x$ için $S(x) = S(2x)$ olduğunu gösterin ve $S$'nin Fourier katsayılarından hemen her yerde $S = 1$ olduğu sonucunu çıkarın. Bu, $p = 1$ için, sonsuz çarpımlar olmadan, @prop:wvlt-strang-fix önermesidir.
:::

::: exercise exr:wvlt-two-dimensions {level=3}
@prop:wvlt-two-dimensions önermesini ispatlayın.
:::

::: exercise exr:wvlt-cohen {level=4 source=cohen1990}
Cohen koşulunu, @ex:wvlt-stretched örneğinden sonra ifade edildiği biçimiyle, toplamı $\sqrt2$ olan sonlu bir eşlenik ayna filtresi için ispatlayın.

1. Böyle bir $K$ kümesi var olsun. @thm:wvlt-cohen teoreminin ispatını değiştirin: sonlu çarpımları bir aralık yerine $2^n K$'de kesin ve $\varphi$'nin ötelemelerinin ortonormal olduğunu gösterin.
2. Ötelemeler ortonormal olsun. $\sum_k |\hat\varphi(\xi + k)|^2 = 1$ olduğunu ve $\hat\varphi$'nin sürekli olduğunu kullanarak, üzerinde dönüşümün sıfırı olmayan bir $K$ kümesi bulun.
3. @ex:wvlt-stretched örneğindeki filtre için hiçbir $K$ kümesinin var olmadığını gösterin.
:::

::: exercise exr:wvlt-symmetric-pairs {level=4 source=cohendaubechiesfeauveau1992}
$1 \le q < p$, $y = \sin^2 \frac\omega2$, $m_0 = (1 - y)^q$ ve, @eq:wvlt-smallest içindeki $B_p$ ile, $\tilde m_0 = (1 - y)^{p - q} B_p(y)$ olsun.

1. @eq:wvlt-two-filters eşitliğinin geçerli olduğunu gösterin. İki simetrik filtrenin kaç katsayısı vardır? $\psi$ ve $\tilde\psi$'nin, varsalar, kaç tane sıfır olan momenti vardır?
2. $m_0$ için @eq:wvlt-product çarpımının $(\operatorname{sinc} \xi)^{2q}$ olduğunu gösterin.
3. $p = 2$ ve $q = 1$ olsun. $[0, 1]$ üzerinde $B_2(y) \, B_2(4y(1 - y)) < 6.5$ olduğunu gösterin. $|\xi| \ge 1$ için $\tilde m_0$'ın çarpımının en çok $C |\xi|^{-0.64}$ olduğu, dolayısıyla $\tilde\varphi \in L^2(\mathbb{R})$ olduğu sonucunu çıkarın.
4. Bu çift için $\langle \tilde\varphi, \varphi(\cdot - k) \rangle$'nin $k = 0$ için $1$ ve $k \ne 0$ için $0$ olduğunu gösterin.
:::

::: exercise exr:wvlt-compute {level=2 compute=true}
@thm:wvlt-daubechies teoreminin filtrelerini $p = 2, \dots, 10$ için $B_p$'nin sıfırlarından hesaplayın. @eq:wvlt-cmf-taps denklemlerindeki ve $m < p$ için $\sum_n n^m g[n] = 0$ eşitliklerindeki en büyük hatayı yazdırın. İkinci hata neden $p$ ile büyür?
:::

::: exercise exr:wvlt-lean {level=1 lean=true}
Gerçek $a$, $b$ için $\big( \frac{a + b}{\sqrt2} \big)^2 + \big( \frac{a - b}{\sqrt2} \big)^2 = a^2 + b^2$ olduğunu Lean 4'te Mathlib ile ifade edin ve ispatlayın. `div_pow` ve `Real.sq_sqrt` lemmaları ve `ring` taktiği yeter.
:::

::: lean exr:wvlt-lean
:::

## Konuşalım

- Bir arkadaşınıza $7$, $-2$, $-1$, $3$, $-1$, $-2$, $1$, $1$ sayılarının blok sinyalini nasıl betimlediğini ve önce hangisini atacağınızı açıklayın.
- Grubunuzla tartışın: birçok sıfır olan momenti olan bir dalgacık mı, kısa bir dalgacık mı? Konuşma sesini, bir fotoğrafı ve bir kalp atışının çizgisini düşünün.
- @thm:wvlt-daubechies teoreminin ispatını, $y$'nin tek bir polinomu üzerine bir hikâye olarak öğretin.
- Proje: bir fotoğrafı 5 ve 3 katsayılı çiftle dönüştürün, küçük ayrıntıları $0$ yapın ve gözünüzün görebildiği ilk hataları bulun.
