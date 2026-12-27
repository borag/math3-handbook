---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/exercises.md
source_hash: "e2dea7f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hos-quartic {level=1}
$\lambda > 0$ için, has olmayan integral olarak, $\int_{-\infty}^\infty e^{i\lambda x^4} \, dx = 2\Gamma(\frac54) \, e^{i\pi/8} \, \lambda^{-1/4}$ olduğunu gösterin. Burada $2\Gamma(\frac54) = 1.8128$'dir.
:::

::: exercise exr:hos-critical-points {level=1}
$\varphi(x) = \frac{x^3}{3} - x$ olsun. Kritik noktaları ve oradaki $\varphi''$ sayılarını bulun. $a \in C_c^\infty(J)$ için $e^{i\lambda\varphi} a$'nın integralinin mertebesi, $J = (-1, 1)$ ve $J = (0, 2)$ iken nedir? $J = (0, 2)$ için ana terimi verin.
:::

::: exercise exr:hos-two-bounds {level=1}
@thm:hos-van-der-corput, $\int_0^1 e^{i\lambda(x^2 + x)} \, dx$ için $k = 1$ ile ve $k = 2$ ile hangi sınırları verir? Hangi $\lambda$'lar için birinci sınır daha iyidir?
:::

::: exercise exr:hos-saddle {level=1}
$a \in C_c^\infty(\mathbb{R}^2)$ olsun. $\varphi(x, y) = x^2 - y^2$'nin kritik noktasının imzasını ve $e^{i\lambda\varphi} a$'nın integralinin ana terimini bulun.
:::

::: exercise exr:hos-monotone {level=2}
$\lambda = 1, 2, 3, \dots$ için $[0, \frac{4\pi}{3}]$ üzerinde $\varphi_\lambda' \ge 1$ ve $\int_0^{4\pi/3} e^{i\lambda\varphi_\lambda(x)} \, dx = \frac\pi3$ olan pürüzsüz bir $\varphi_\lambda$ bulun. Demek ki @thm:hos-van-der-corput, $k = 1$ için monoton bir $\varphi'$ gerektirir. $s = \lambda\varphi_\lambda(x)$ için $\frac{dx}{ds} = \frac{1}{3\lambda} (2 + \cos s)$ olsun.
:::

::: exercise exr:hos-amplitude {level=2}
@prop:hos-amplitude önermesini ispatlayın.
:::

::: exercise exr:hos-bessel {level=2}
@eq:hos-bessel eşitliğini ispatlayın.
:::

::: exercise exr:hos-dirichlet {level=2}
Bütün gerçek $a < b$ için $\big| \int_a^b \frac{\sin x}{x} \, dx \big| \le 8$ olduğunu ispatlayın.
:::

::: exercise exr:hos-segment {level=2}
$\mu$, düzlemdeki $\{(t, 0) : 0 < t < 1\}$ doğru parçası üzerinde, $\psi \in C_c^\infty((0, 1))$ ve $\int \psi \, dt \ne 0$ olmak üzere, $\psi(t) \, dt$ ölçüsü olsun. $\hat\mu$'nün hangi yönlerde azalması yoktur? Her $c > 0$ için $\hat\mu$'nün $|\xi_1| \ge c |\xi_2|$ kümesinde $\frac{1}{|\xi|}$'nin her kuvvetinden daha hızlı azaldığını gösterin.
:::

::: exercise exr:hos-morse {level=3}
@lem:hos-morse lemmasını ispatlayın.
:::

::: exercise exr:hos-cubic {level=3}
$\mu$, $\psi \in C_c^\infty((-1, 1))$ olmak üzere $(t, t^3)$ eğrisi üzerinde $\psi(t) \, dt$ ölçüsü olsun. $\xi \ne 0$ için $|\hat\mu(\xi)| \le C |\xi|^{-1/3}$ olduğunu ispatlayın. $\psi(0) \ne 0$ ise daha büyük hiçbir üssün mümkün olmadığını gösterin.
:::

::: exercise exr:hos-ball {level=3}
Yarıçapı $R \ge 1$ olan yuvardaki $\mathbb{Z}^3$ noktalarının sayısının $\frac{4\pi}{3} R^3 + O(R^{3/2})$ olduğunu ispatlayın.
:::

::: exercise exr:hos-schrodinger {level=3}
$u$, dönüşümü $|\xi| \ge 1$ için $0$ olan bir $f$ Schwartz fonksiyonu için serbest Schrödinger denkleminin çözümü (@thm:fpde-schrodinger) olsun. @thm:hos-stationary-phase teoreminden, $C = C(n)$ ile, $|u(x, t)| \le C (1 + |t|)^{-n/2} \, \lVert f \rVert_1$ sonucunu çıkarın. @prop:fpde-dispersion önermesini kullanmayın.
:::

::: exercise exr:hos-spherical-needed {level=3}
$n \ge 2$ ve $p = \frac{n}{n-1}$ olsun. Birim yuvarın $f$ gösterge fonksiyonu için $M_S f \notin L^p(\mathbb{R}^n)$ olduğunu gösterin. Bütün $f \in L^p(\mathbb{R}^n)$ Borel fonksiyonları için bir $|\{M_S f > \alpha\}| \le C\alpha^{-p} \, \lVert f \rVert_p^p$ zayıf sınırı var mıdır?
:::

::: exercise exr:hos-huxley {level=4 source=huxley2003}
Bir $\theta < \frac23$ için $N(R) = \pi R^2 + O(R^\theta)$ olduğunu ispatlayın.
:::

::: exercise exr:hos-stein-wainger {level=4 source=steinwainger1978}
1. Her $d$ için öyle bir $C_d$ sabiti olduğunu ispatlayın ki bütün $0 < a < b$ ve derecesi en çok $d$ olan bütün gerçek $P$ polinomları için $\big| \int_{a < |x| < b} e^{iP(x)} \, \frac{dx}{x} \big| \le C_d$ olsun.
2. $f \in C_c^\infty(\mathbb{R}^2)$ için $H_{a, b} f(x) = \int_{a < |t| < b} f(x_1 - t, x_2 - t^2) \, \frac{dt}{t}$ olsun. $a$ ve $b$'ye bağlı olmayan bir sabitle $\lVert H_{a, b} f \rVert_2 \le C \lVert f \rVert_2$ olduğunu ispatlayın.
:::

::: exercise exr:hos-best-constant {level=2 compute=true}
$C$, bütün $\lambda > 0$, bütün $a < b$ ve $|\varphi''| \ge 1$ olan bütün kuadratik $\varphi$ polinomları için $\big| \int_a^b e^{i\lambda\varphi(x)} \, dx \big| \le C\lambda^{-1/2}$ olan en küçük sayı olsun. Kısım 10.1'deki $F$ fonksiyonuyla $C = \sqrt2 \sup_{u < v} |F(v) - F(u)|$ olduğunu gösterin. $C$'yi üç ondalık basamakla hesaplayın ve $c_2 = 8$ ile karşılaştırın.
:::

::: exercise exr:hos-lean {level=1 lean=true}
Yarıçapı $10$ olan diskin tam olarak $317$ tam sayı noktası içerdiğini Lean'de ispatlayın.
:::

::: lean exr:hos-lean
:::

## Konuşalım

- Fazın durduğu noktanın neden integralin büyük kısmını verdiğini, girişteki spiralle, bir arkadaşınıza açıklayın.
- Tartışın: bu bölümün hangi ispatlarında sonucu eğrilik belirler?
- Proje: kareli kâğıda yarıçapı $R$ olan çemberler çizin ve $R = 1, \dots, 12$ için içerideki noktaları sayın. Hataları $R^{2/3}$ ile karşılaştırın.
