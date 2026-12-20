---
title: Özet
source: content/N1-calculus/17-differential-equations/summary.md
source_hash: "31e127bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birinci mertebeden bir diferansiyel denklem $y' = f(x, y)$ biçimindedir (@def:ode-first-order). Bir başlangıç değer problemi buna $y(x_0) = y_0$ koşulunu ekler (@def:solution-ivp). Yön alanı her noktada $f(x, y)$ eğimini çizer ve çözümler bu alanı izleyen eğrilerdir.
- $y' = ky$ denkleminin çözümleri $Ce^{kx}$ fonksiyonlarıdır ve yalnızca bunlardır (@thm:exp-ode-unique). Bu, $(\ln 2)/k$ ikiye katlanma süresiyle üstel büyümeyi ve $(\ln 2)/|k|$ yarı ömürle azalmayı verir.
- $h(y_0) \ne 0$ olan $y' = g(x)h(y)$ değişkenlerine ayrılabilir denklemi $\int_{y_0}^y dt/h(t) = \int_{x_0}^x g(t)\,dt$ ile çözülür (@prop:ode-separable). $h$'nin sıfırlarındaki sabit çözümler kaybolabilir. $y' = ry(1 - y/K)$ lojistik denkleminin çözümleri, @eq:ode-logistic-solution ile verilen ve $K$'ya yakınsayan S biçimli eğrilerdir.
- $p$ ve $q$ sürekli olmak üzere $y' + p(x)y = q(x)$ doğrusal denkleminin $e^{P}$ integrasyon çarpanı vardır ($P' = p$). Her başlangıç değeri için bütün aralıkta tek bir çözüm bulunur (@thm:linear-first-order).
- $y'' + y = 0$ denkleminin çözümleri $a = y(0)$ ve $b = y'(0)$ olmak üzere $a \cos x + b \sin x$ fonksiyonlarıdır ve yalnızca bunlardır (@thm:sin-cos-ode). $y^2 + (y')^2$ enerjisi sabittir ve teklik, toplam formüllerini yeniden ispatlar.
- Bir başlangıç değer problemi bir integral denklemine denktir (@lem:ode-integral-equation). $f$ sürekli ise ve $y$'ye göre bir Lipschitz koşulunu sağlıyorsa (@def:lipschitz), Picard yinelemeleri kısa bir aralıkta tek çözüme yakınsar (@thm:picard-lindelof, @thm:gronwall). Lipschitz koşulu olmadan teklik bozulabilir.
- Euler yöntemi, yön alanını $h$ büyüklüğünde adımlarla izler (@def:euler-method, @alg:euler-method). Sabit bir noktadaki hatası en çok $\frac{Kh}{2L}(e^{L(x - x_0)} - 1)$ kadardır (@prop:euler-method-error), yani mertebesi 1'dir. Heun yöntemi (@alg:heun-method) iki eğimin ortalamasını alır ve mertebesi 2'dir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $y'$ | $y' = f(x, y)$ denklemindeki bilinmeyen $y$ fonksiyonunun türevi | @sec:ode-intro |
| $L$ | $f$'nin $y$'ye göre bir Lipschitz sabiti | @sec:ode-picard |
| $\varphi_n$ | $n$. Picard yinelemesi | @sec:ode-picard |
| $h$ | Euler ve Heun yöntemlerinin adımı | @sec:ode-euler |
| $y_k$ | $x_k = x_0 + kh$ noktasında $y(x_k)$ değerine yaklaşım | @sec:ode-euler |
