---
title: Özet
source: content/C1-numerical-analysis/02-nonlinear-equations/summary.md
source_hash: "25d7032f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İkiye bölme yöntemi her adımda bir kök aralığını yarıya böler. Regula falsi, kirişin sıfırını alır, dışbükey bir fonksiyon için bir uç noktayı sabit tutar ve @eq:nle-falsi-rate oranıyla doğrusal olarak yakınsar (@prop:nle-regula-falsi-linear). Illinois yöntemi sabit ucu ortadan kaldırır.
- $g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p)$ olan bir sabit nokta yinelemesinin mertebesi $q$, asimptotik hata sabiti $\lvert g^{(q)}(p) \rvert / q!$'dir (@def:nle-superlinear, @thm:nle-fixed-point-order).
- Aitken $\Delta^2$ yöntemi, doğrusal yakınsayan bir dizinin daha hızlı yakınsamasını sağlar (@prop:nle-aitken). Steffensen yöntemi ise türev kullanmadan 2. mertebedendir (@thm:nle-steffensen).
- Newton yöntemi $e_{n + 1} = f''(\xi_n) e_n^2 / (2 f'(x_n))$ bağıntısını sağlar (@thm:nle-newton-local), Fourier'nin işaret koşulları altında monoton yakınsar (@prop:nle-newton-convex) ve $m$ katlı bir kökte $(m - 1)/m$ oranıyla doğrusal yakınsar (@prop:nle-multiple-root).
- Kiriş yönteminin mertebesi $\phi$'dir (@thm:nle-secant-order). $f'$ değerinin maliyeti $f$ değerinin maliyetinin $0.44$ katından fazla olduğunda Newton yönteminden daha iyidir (@eq:nle-cost).
- Brent yöntemi bir kök aralığını korur ve ikiye bölme, kiriş yöntemi ile ters ikinci dereceden interpolasyon arasında seçim yapar (@eq:nle-iqi). İkiye bölme yönteminden hiçbir zaman çok daha yavaş değildir.
- Horner algoritmasıyla birlikte Newton yöntemi, bir polinomun köklerini tek tek bulur. Küçük kökler önce gelirse ileri deflasyon kararlıdır (@eq:nle-deflate).
- $\mathbb{R}^n$ üzerinde bir normda büzülme dönüşümü olan bir dönüşümün tek bir sabit noktası vardır (@prop:nle-contraction-rn). Sistemler için Newton yöntemi her adımda @eq:nle-newton-system denklemini çözer ve Jacobi matrisi tersinir olan bir kökün yakınında karesel yakınsar (@thm:nle-newton-system).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{x}_{n}$ | $x_n, x_{n + 1}, x_{n + 2}$ için Aitken değeri | @sec:nle-fixed-point |
| $\phi$ | altın oran $(1 + \sqrt{5})/2$, kiriş yönteminin mertebesi | @sec:nle-secant |
| $J_{\mathbf{f}}(\mathbf{x})$ | $\mathbf{f}$ fonksiyonunun $\mathbf{x}$ noktasındaki Jacobi matrisi | @sec:nle-systems |
