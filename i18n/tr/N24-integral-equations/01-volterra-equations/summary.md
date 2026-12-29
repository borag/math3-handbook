---
title: Özet
source: content/N24-integral-equations/01-volterra-equations/summary.md
source_hash: "15fb34c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İkinci tür bir Volterra denklemi, $(Ku)(t) = \int_0^t k(t, s) u(s) \, ds$ ile $u = g + Ku$'dur (@def:volt-equation). İkinci mertebeden doğrusal bir başlangıç değer problemi böyle bir denklemdir (@prop:volt-from-ode).
- $|k| \le M$ olan sürekli bir çekirdek için yinelenmiş çekirdekler $|k_n(t, s)| \le M^n (t - s)^{n-1} / (n-1)!$ eşitsizliğini sağlar. Toplamları olan $r$ rezolvent çekirdeğidir ve $u = g + Rg$, $C[0, T]$'deki ve $L^1(0, T)$'deki tek çözümdür (@thm:volt-resolvent).
- İntegrallenebilir olmayan fonksiyonlar arasında teklik geçerli olmayabilir (@pit:volt-not-integrable).
- $0 < \beta < 1$ olan bir $m(t, s)(t - s)^{\beta - 1}$ çekirdeği için aynısı doğrudur ve $n\beta \ge 1$ ise $k_n$ süreklidir (@thm:volt-weak-resolvent). $m = \lambda/\Gamma(\beta)$ ve $g = 1$ için çözüm $E_\beta(\lambda t^\beta)$'dır (@prop:volt-mittag-leffler).
- $k \ge 0$ ve $v \le g + Kv$ ise $v \le g + Rg$'dir (@thm:volt-comparison). Bu, Grönwall tipinde iki eşitsizlik (@cor:volt-gronwall) ve $g$ ile $k$ değiştiğinde $u$'nun değişimi için bir sınır (@cor:volt-stability) verir.
- $k$ ve $\partial_1 k$ sürekli ve $k(t, t) \ne 0$ ise $Ku = f$'nin $L^1(0, T)$'de, ancak ve ancak $f$, $f(0) = 0$ ile mutlak sürekli ise bir çözümü vardır. Çözüm tektir ve ikinci tür bir denklemi çözer (@thm:volt-first-kind).
- Her $a \in L^1_{\mathrm{loc}}$'nin $L^1_{\mathrm{loc}}$'de bir $r = a + a * r$ rezolventi vardır. $e^{-ct} a(t)$ bir $c$ için integrallenebilirse büyük $\operatorname{Re} z$ için $\hat r = \hat a / (1 - \hat a)$'dır (@prop:volt-convolution-resolvent).
- $a \in L^1(0, \infty)$ için rezolvent, ancak ve ancak $1 - \hat a$'nın kapalı $\operatorname{Re} z \ge 0$ yarı düzleminde sıfırı yoksa $L^1(0, \infty)$'dadır (@thm:volt-paley-wiener). İspat, $\mathbb{C}\delta \oplus L^1(0, \infty)$ cebirinin bütün karakterlerini kullanır (@lem:volt-characters). O zaman sınırlı veriler sınırlı çözümler verir (@cor:volt-bounded).
- Yoğunluğu $f$ ve ortalaması $\mu < \infty$ olan bir ömür için yenileme yoğunluğu, $p \in L^1$ ve $\int_0^\infty p = \frac1\mu$ ile $h = p + \int_0^t p$'dir. Demek ki $\int_t^{t + \ell} h \to \frac\ell\mu$'dür. $f$ sınırlıysa ve 0'a yakınsıyorsa $h(t) \to \frac1\mu$'dür (@thm:volt-renewal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Delta$ | $0 \le s \le t \le T$ olan bütün $(t, s)$'lerin üçgeni | @sec:volt-memory |
| $K$ | Volterra çekirdeği $k$ olan operatör, $(Ku)(t) = \int_0^t k(t, s) u(s) \, ds$ | @sec:volt-memory |
| $a \circ b$ | çekirdeklerin bileşkesi, $\int_s^t a(t, x) b(x, s) \, dx$ | @sec:volt-resolvent |
| $k_n$ | yinelenmiş çekirdekler, $k_1 = k$ ve $k_{n+1} = k \circ k_n$ | @sec:volt-resolvent |
| $r$, $R$ | $\sum k_n$ rezolvent çekirdeği ve onun operatörü | @sec:volt-resolvent |
| $E_\beta(z)$ | Mittag-Leffler fonksiyonu, $\sum z^n / \Gamma(n\beta + 1)$ | @sec:volt-weak |
| $\partial_1 k$ | $k(t, s)$'nin $t$'ye göre türevi | @sec:volt-first-kind |
| $L^1_{\mathrm{loc}}$ | $(0, \infty)$ üzerindeki, her $T$ için $(0, T)$ üzerinde integrallenebilir olan fonksiyonlar | @sec:volt-convolution |
| $a * b$ | yarı doğru üzerindeki evrişim, $\int_0^t a(t - s) b(s) \, ds$ | @sec:volt-convolution |
| $\hat a(z)$ | Laplace dönüşümü, $\int_0^\infty e^{-zt} a(t) \, dt$ | @sec:volt-convolution |
| $\delta$ | $\mathbb{C}\delta \oplus L^1(0, \infty)$ cebirinin birimi | @sec:volt-paley-wiener |
| $f$, $\mu$ | bir ömrün yoğunluğu ve ortalaması | @sec:volt-renewal |
| $G(t)$ | ömrün $t$'den uzun olmasının $\int_t^\infty f(s) \, ds$ olasılığı | @sec:volt-renewal |
| $h$ | yenileme yoğunluğu, $f$'nin rezolventi | @sec:volt-renewal |
