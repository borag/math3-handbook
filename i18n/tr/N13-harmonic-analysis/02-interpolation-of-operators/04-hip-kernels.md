---
title: "Çekirdekler"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/04-hip-kernels.md
source_hash: "a8212afd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok operatör, ölçülebilir bir $K$ çekirdeğiyle, $Tf(y) = \int_X K(y, x) f(x) \, d\mu(x)$ biçimindedir. $K$ için sınırlar $T$ hakkında ne söyler?

::: corollary cor:hip-young (Young eşitsizliği) {lean="none: Mathlib has convolution but not Young's inequality for its norms"}
$1 \le p, q, r \le \infty$ ve $1 + \frac1q = \frac1p + \frac1r$ olsun. $f \in L^p(\mathbb{R}^n)$ ve $g \in L^r(\mathbb{R}^n)$ ise $f * g$ hemen her yerde vardır ve $\lVert f * g \rVert_q \le \lVert f \rVert_p \lVert g \rVert_r$'dir.
:::

::: proof
$g \in L^r$'yi sabit tutalım ve $Tf = f * g$ olsun. @prop:lsp-young-convolution gereğince $T$'nin $L^1$'den $L^r$'ye normu en çok $\lVert g \rVert_r$'dir ve integral hemen her yerde mutlak yakınsar. Hölder eşitsizliği gereğince her yerde $|f * g| \le \lVert f \rVert_{r'} \lVert g \rVert_r$'dir, dolayısıyla $T$'nin $L^{r'}$'den $L^\infty$'a normu en çok $\lVert g \rVert_r$'dir. Buna göre $T$, $L^1 + L^{r'}$ üzerinde doğrusaldır. İkisinin arasındaki $\theta$ parametreli nokta şudur:
$$ \frac1p = 1 - \theta + \frac{\theta}{r'} = 1 - \frac{\theta}{r} , \qquad \frac1q = \frac{1 - \theta}{r} = \frac1p + \frac1r - 1 . $$
$0 \le \theta \le 1$ için bu, $1 \le p \le r'$ olan her $p$'yi verir ve bunlar, bir $q$'nun bulunduğu üslerin hepsidir. Demek ki @thm:hip-riesz-thorin iddiayı ispatlar.
:::

## Schur testi

Sıradaki test, @prop:bop-schur önermesinin $L^2$ üzerinde yaptığı gibi, iki ağırlık kullanır.

::: proposition prop:hip-schur ($L^p$ üzerinde Schur testi) {lean="none: Mathlib has no Schur test for integral operators"}
$\mu$ ve $\nu$ $\sigma$-sonlu, $K$, $Y \times X$ üzerinde ölçülebilir ve $1 < p < \infty$ olsun. $X$ üzerinde $u > 0$ ve $Y$ üzerinde $v > 0$ ölçülebilir fonksiyonlarının ve $A, B$ sabitlerinin bulunduğunu, bunlarla hemen her $y$ ve hemen her $x$ için
$$ \int_X |K(y, x)| \, u(x)^{p'} d\mu(x) \le A^{p'} v(y)^{p'} , \qquad \int_Y |K(y, x)| \, v(y)^{p} \, d\nu(y) \le B^{p} \, u(x)^{p} $$
olduğunu varsayın. O zaman $f \in L^p(\mu)$ ise $\int_X K(y, x) f(x) \, d\mu(x)$ hemen her $y$ için mutlak yakınsar ve $K$ çekirdekli $T$ operatörü $\lVert Tf \rVert_p \le A B \lVert f \rVert_p$'yi sağlar.
:::

Bu, **Schur testi**dir (Schur test). İspat, integrali alınan fonksiyonu $|K|^{1/p'} u \cdot |K|^{1/p} u^{-1} |f|$ olarak ayırır ve Hölder eşitsizliğini ve Tonelli teoremini kullanır (@exr:hip-schur). $u = v = 1$ alın. Hemen her $y$ için $\int |K(y, x)| \, d\mu(x) \le A_\infty$ ve hemen her $x$ için $\int |K(y, x)| \, d\nu(y) \le A_1$ ise $L^p$ üzerindeki norm, @thm:hip-riesz-thorin teoremindeki gibi, en çok $A_\infty^{1/p'} A_1^{1/p}$'dir. Bu integraller ıraksadığında ağırlıklar yardım eder.

::: proposition prop:hip-hilbert-kernel ($\frac{1}{x + y}$ çekirdeği) {lean="none: Mathlib has neither this operator nor its norm"}
$1 < p < \infty$ olsun. $Tf(y) = \int_0^\infty \frac{f(x)}{x + y} \, dx$ operatörü $L^p(0, \infty)$ üzerinde sınırlıdır ve normu tam olarak $\frac{\pi}{\sin(\pi/p)}$'dir.
:::

::: proof
*Üst sınır.* Çekirdek homojendir: $0 < a < 1$ için $x = y t$ değişken değiştirmesi ve $a$'nın yerine $1 - a$ konmuş @eq:res-keyhole, $\sin \pi (1 - a) = \sin \pi a$ olduğundan, şunu verir:
$$ \int_0^\infty \frac{x^{-a}}{x + y} \, dx = y^{-a} \int_0^\infty \frac{t^{-a}}{1 + t} \, dt = \frac{\pi}{\sin \pi a} \, y^{-a} . $$
@prop:hip-schur içinde $u(x) = v(x) = x^{-1/(p p')}$ kullanırız. O zaman $u^{p'} = x^{-1/p}$ ve $v^p = y^{-1/p'}$'dür. İki koşul $A^{p'} = \frac{\pi}{\sin(\pi/p)}$ ve $B^p = \frac{\pi}{\sin(\pi/p')}$ ile geçerlidir. Bu iki sayı eşittir, çünkü $\frac{\pi}{p'} = \pi - \frac{\pi}{p}$'dir. Demek ki $AB = \frac{\pi}{\sin(\pi/p)}$'dir.

*Alt sınır.* $N > 1$, $f(x) = x^{-1/p} 1_{(1,N)}(x)$ ve $h(y) = y^{-1/p'} 1_{(1,N)}(y)$ olsun. O zaman $\lVert f \rVert_p^p = \lVert h \rVert_{p'}^{p'} = \log N$'dir, dolayısıyla $\lVert T \rVert \ge \frac{1}{\log N} \int (Tf) h \, dy$'dir. Önce $x = yt$, sonra $y = N^s$ koyun. Bu şunu verir:
$$ \frac{1}{\log N} \int_1^N \! \int_{1/y}^{N/y} \frac{t^{-1/p}}{1 + t} \, dt \, \frac{dy}{y} = \int_0^1 \int_{N^{-s}}^{N^{1-s}} \frac{t^{-1/p}}{1 + t} \, dt \, ds . $$
Her $s \in (0, 1)$ için içteki aralık $N \to \infty$ iken $(0, \infty)$'a büyür. Monoton yakınsaklık gereğince sağ taraf $\frac{\pi}{\sin(\pi/p)}$'ye gider.
:::

@exr:hip-hilbert-compute, @thm:bop-hilbert-inequality teoremindeki Hilbert matrisini $\ell^p$ üzerinde ele alır.

::: example ex:hip-hardy (Hardy operatörü)
$(0, \infty)$ üzerinde $Hf(y) = \frac1y \int_0^y f(x) \, dx$, yani $f$'nin $(0, y)$ üzerindeki ortalaması olsun. Çekirdeği $\frac1y 1_{\{x < y\}}$'dir. $1 < p < \infty$ olsun. $Hf(y) = \int_0^1 f(ty) \, dt$'dir ve $y \mapsto f(ty)$ fonksiyonunun normu $t^{-1/p} \lVert f \rVert_p$'dir. Demek ki Minkowski'nin integral eşitsizliği (@exr:hip-beckner alıştırmasının çözümünde ispatlanır) gereğince $\lVert Hf \rVert_p \le \int_0^1 t^{-1/p} \, dt \, \lVert f \rVert_p = p' \, \lVert f \rVert_p$'dir. Bu, Hardy eşitsizliğidir. @exr:hip-hardy onu Schur testiyle ispatlar ve $p'$'nün en iyi sabit olduğunu gösterir.
:::

::: check chk:hip-kernels
1. $f \in L^{3/2}(\mathbb{R}^n)$ ve $g \in L^{6/5}(\mathbb{R}^n)$ ise Young eşitsizliği $f * g$'yi hangi $q$ için sınırlar?
2. Elemanları en az $0$ olan bir matrisin satır toplamları en çok $2$, sütun toplamları en çok $8$'dir. $\ell^3$ üzerindeki normunu sınırlayın.
3. $\frac{1}{x + y}$ çekirdekli operatörün $L^4(0, \infty)$ üzerindeki normu nedir?
:::
