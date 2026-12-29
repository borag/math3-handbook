---
title: "Özet"
source: content/N24-integral-equations/04-abel-radon/summary.md
source_hash: "7289948f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $0 < \alpha < 1$ ile $\int_0^t (t - s)^{-\alpha} u(s) \, ds = f(t)$ Abel denkleminin $L^1$'de en çok bir çözümü vardır. $(x - t)^{\alpha - 1}$ ile çarpar ve integral alırız; geriye yalnızca $\int_0^x u$ kalır. Bir çözüm ancak ve ancak $\int_0^x f(t) (x - t)^{\alpha - 1} \, dt$ mutlak sürekliyse ve 0'da 0 değerini alıyorsa vardır (@thm:abeq-inversion).
- Mutlak sürekli bir $f$ için çözüm, $f'$'nün bir integrali ile $f(0) \, t^{\alpha - 1}$'li bir terimin toplamıdır (@cor:abeq-smooth-data).
- $\beta$ mertebeli $J^\beta$ integrali $\beta$ mertebe pürüzsüzlük verir (@prop:abeq-smoothing). Tekil değerleri, $n^{-\beta}$'nın iki farklı sabitle çarpımlarının arasındadır (@thm:abeq-singular-values). Demek ki $J^{1/2}$'nin ters çevrilmesi bir türevin yarısı kadar kötüdür.
- $k(t, t) \ne 0$ olan bir $k(t, s)$ çarpanıyla, aynı ikinci integral alma, pürüzsüz çekirdekli birinci tür bir denklem verir. Demek ki çözüm yine tektir ve pürüzsüz veri için vardır (@thm:abeq-general).
- İniş süresinin yüksekliğe bağlı olmadığı eğri sikloittir (@thm:abeq-tautochrone).
- Radyal bir fonksiyon için doğrular üzerinden integraller $F(p) = 2 \int_p^\infty f(r) \frac{r \, dr}{\sqrt{r^2 - p^2}}$'dir. $b^2 - r^2$ ve $b^2 - p^2$ değişkenleri bunu $\alpha = \frac12$ olan Abel denklemine dönüştürür ve $f(r) = -\frac1\pi \int_r^\infty \frac{F'(p) \, dp}{\sqrt{p^2 - r^2}}$'dir (@thm:abeq-radial-inversion).
- $x$'ten $q$ uzaklığındaki bütün doğrular üzerinden integrallerin $F_x(q)$ ortalaması, merkezindeki değeri $f(x)$ olan radyal bir fonksiyonun doğru integrali dönüşümüdür. Bu, $f(x) = -\frac1\pi \int_0^\infty \frac{F_x'(q)}{q} \, dq$ Radon formülünü verir (@thm:abeq-radon). Formül $x$'ten uzak doğruları da gerektirir (@ex:abeq-interior).
- Açıya göre Fourier katsayıları, çekirdeğinde bir Chebyshev polinomu olan Abel türünden denklemleri sağlar (@thm:abeq-cormack). Demek ki bir daireye değmeyen doğrular, kompakt destekli sürekli bir fonksiyonu dairenin dışında belirler (@thm:abeq-support). Azalma üzerine bir koşul olmadan bu yanlıştır (@ex:abeq-power-counterexample).
- $\lVert f \rVert_2^2 = \int_0^\pi \int |\sigma| \, |\hat g(\varphi, \sigma)|^2 \, d\sigma \, d\varphi$'dir, dolayısıyla Radon dönüşümünün ters çevrilmesi yarım türev yitirir (@thm:abeq-stability).
- $\int p^m \, Rf(\varphi, p) \, dp$ integrali, $\cos \varphi$ ve $\sin \varphi$'nin $m$. dereceden homojen bir polinomudur (@prop:abeq-moments).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T(h)$ | $h$ yüksekliğinden iniş süresi | @sec:abeq-opening |
| $S(y)$ | eğrinin $y$ yüksekliğine kadar olan uzunluğu | @sec:abeq-opening |
| $J^\beta$ | çekirdeği $\frac{(t - s)^{\beta - 1}}{\Gamma(\beta)}$ olan $\beta$ mertebeli integral | @sec:abeq-inversion |
| $L(x, s)$ | ikinci integral almadan sonraki çekirdek | @sec:abeq-general |
| $Rf$ | $\theta = (\cos \varphi, \sin \varphi)$ olmak üzere, $f$'nin $x \cdot \theta = p$ doğrusu üzerinden integrali, $Rf(\varphi, p)$ olarak | @sec:abeq-radial |
| $F(p)$ | radyal bir fonksiyonun doğru integrali dönüşümü | @sec:abeq-radial |
| $F_x(q)$ | $x$'ten $q$ uzaklığındaki doğrular üzerinden integrallerin ortalaması | @sec:abeq-radon |
| $f_l(r)$, $g_l(p)$ | $f$ ve $Rf$'nin açıya göre Fourier katsayıları | @sec:abeq-support |
| $T_n$ | $T_n(\cos \psi) = \cos n\psi$ olan Chebyshev polinomu | @sec:abeq-support |
| $\hat g(\varphi, \sigma)$ | $Rf(\varphi, p)$'nin $p$'ye göre Fourier dönüşümü | @sec:abeq-stability |
