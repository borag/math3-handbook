---
title: Özet
source: content/N24-integral-equations/09-wiener-hopf/summary.md
source_hash: "86ee563b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Wiener-Hopf denklemi, $k \in L^1(\mathbb{R})$ ile, $x > 0$ için $u(x) - \int_0^\infty k(x - y) \, u(y) \, dy = g(x)$'tir. Sembolü $\sigma(\omega) = 1 - \int k(x) \, e^{i\omega x} \, dx$'tir; bu, doğru üzerinde, iki uçta da limiti 1 olan sürekli bir fonksiyondur (@def:whop-operator).
- $\sigma$'nın sıfırı yoksa $\frac1\sigma - 1$ yine integrallenebilir bir fonksiyonun dönüşümüdür (@thm:whop-wiener). Demek ki bütün doğru üzerindeki denklem, ancak ve ancak $\sigma$'nın sıfırı yoksa $L^p(\mathbb{R})$'deki her $g$ için çözülebilir (@prop:whop-line).
- Bir Wiener-Hopf çarpanlara ayırması $\sigma = \sigma_- \sigma_+$'dır. $\sigma_+$ çarpanı ve çarpmaya göre tersi üst yarı düzlemde holomorftur ve $(0, \infty)$ üzerindeki fonksiyonlara aittir; $\sigma_-$ aşağıda aynı özellikleri taşır. Çarpanlar tek türlü belirlidir (@prop:whop-unique-factors). Çift bir çekirdek için $\sigma_-(\omega) = \sigma_+(-\omega)$'dır (@cor:whop-even).
- $\sigma$'nın $\kappa$ dolanım sayısı, $\omega$, $-\infty$'dan $\infty$'a giderken $\sigma(\omega)$'nın 0'ın çevresini kaç kez dolandığını sayar. Sıfırı olmayan bir sembolün ancak ve ancak $\kappa = 0$ ise bir çarpanlara ayırması vardır. Genel olarak üçüncü bir çarpan, $\big( \frac{\omega - i}{\omega + i} \big)^\kappa$ vardır (@thm:whop-factorization). Çarpanlar, sıfırlardan ve kutuplardan ya da dönüşümü $\log \sigma$ olan fonksiyonun iki yarısından bulunur.
- Krein teoremi: $\kappa = 0$ için $W_\sigma$ operatörü $1 \le p \le \infty$ olan her $L^p(0, \infty)$ üzerinde birebir örtendir ve tersi $W_{1/\sigma_+} W_{1/\sigma_-}$'dir. $\kappa < 0$ için örtendir ve sıfır uzayının boyutu $|\kappa|$'dır. $\kappa > 0$ için birebirdir ve $g$'nin $\kappa$ tane koşulu sağlaması gerekir. İndeks $-\kappa$'dır (@thm:whop-krein).
- Çarpanların sırası önemlidir: $\sigma$, $(-\infty, 0)$ üzerindeki bir çekirdeğe ya da $\tau$, $(0, \infty)$ üzerindeki bir çekirdeğe aitse $W_\sigma W_\tau = W_{\sigma\tau}$'dur (@lem:whop-product).
- $\kappa = 0$ için rezolvent çekirdeği açık bir formülle verilir (@cor:whop-resolvent). $g = 1$ için çözüm, kenardaki $\frac{1}{\sigma_-(0)}$'dan $\infty$'daki $\frac{1}{\sigma(0)}$'a gider. Gerçek değerli çift bir çekirdek için kenardaki değer limitin kareköküdür (@prop:whop-constant).
- $\lambda < \frac12$ ile $k(x) = \lambda e^{-|x|}$ için bütün formüller kısadır (@prop:whop-exponential). $\lambda \ge \frac12$ için sembolün gerçek bir sıfırı vardır ve $W_\sigma$ bir Fredholm operatörü değildir (@prop:whop-critical). Sembolü rasyonel olan bir denklem, bir diferansiyel denklem için bir sınır değer problemidir.
- Wiener ve Hopf'un tekniği: bir doğrunun iki yarısı üzerinde bilinmeyen iki fonksiyon, dönüşümleri arasında bir denklem, bir çarpanlara ayırma ve Liouville teoremi. Yarı düzlemdeki karma problem için $\sqrt{\frac{2}{\pi x}} \, e^{-x}$ akısını verir (@thm:whop-mixed-problem). Bir çözüm sınıfı belirtilmezse cevap tek türlü değildir (@pit:whop-energy).
- Milne denkleminin sembolünün 0'da çift katlı bir sıfırı vardır. Bu sıfırı bölerek ayırırız. $|J| \le c(1 + x)$ sınıfında, bir çarpan farkıyla, tek bir çözüm vardır; onun için $J(0) = \frac{1}{\sqrt3}$ ve $J(x) = x + q + o(1)$'dir, burada $q = 0.7104\ldots$ Hopf sabitidir (@thm:whop-milne).
- $\kappa = 0$ için $(0, T)$ üzerindeki denklemlerin bütün büyük $T$'ler için tek türlü çözümleri vardır ve bunlar yarı doğru üzerindeki çözüme yakınsar (@thm:whop-finite-section). $\kappa \ne 0$ için bu yanlıştır (@prop:whop-cut-converse).
- Bir rastgele yürüyüş için $1 - \zeta\varphi$'nin çarpanları bilinir: $\sigma_+$, başlangıcın üstündeki ilk noktaya aittir (@prop:whop-walk).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat f(\omega)$ | bu bölümün $\int f(x) \, e^{i\omega x} \, dx$ dönüşümü | @sec:whop-symbol |
| $W_\sigma$ | $L^p(0, \infty)$ üzerinde, sembolü $\sigma$ olan Wiener-Hopf operatörü | @sec:whop-symbol |
| $\sigma(\omega)$ | $1 - \hat k(\omega)$ sembolü | @sec:whop-symbol |
| $C_\sigma$ | bütün doğru üzerinde $u - k * u$ evrişim operatörü | @sec:whop-symbol |
| $\mathcal{W}$ | $f \in L^1(\mathbb{R})$ ile bütün $\alpha + \hat f$ fonksiyonlarının cebiri | @sec:whop-symbol |
| $\mathcal{W}_+$, $\mathcal{W}_-$ | $\mathcal{W}$'nin, $(-\infty, 0)$ üzerinde $f = 0$ olan ve $(0, \infty)$ üzerinde $f = 0$ olan fonksiyonları | @sec:whop-factorization |
| $\sigma_+$, $\sigma_-$ | sembolün çarpanları | @sec:whop-factorization |
| $t(\omega)$ | gerçek doğruyu birim çembere gönderen $\frac{\omega - i}{\omega + i}$ fonksiyonu | @sec:whop-factorization |
| $\kappa$ | sembolün dolanım sayısı | @sec:whop-factorization |
| $S$, $S'$ | $S'S = I$ olan $W_t$ ve $W_{1/t}$ operatörleri | @sec:whop-krein |
| $N_n$ | derecesi $n$'den küçük $P$ polinomlarıyla $P(x)e^{-x}$ fonksiyonlarının uzayı | @sec:whop-krein |
| $\gamma_+$, $\gamma_-$ | $\frac{1}{\sigma_+}$ ve $\frac{1}{\sigma_-}$'ye ait, $(0, \infty)$ üzerindeki fonksiyonlar | @sec:whop-krein |
| $r(x, y)$ | rezolvent çekirdeği | @sec:whop-krein |
| $m(\omega)$ | $\sqrt{\omega^2 + 1}$ karekökü | @sec:whop-technique |
| $E_n(x)$ | $\int_1^\infty e^{-xs} s^{-n} \, ds$ üstel integrali | @sec:whop-milne |
| $J(x)$ | Milne denkleminin, $J(x) - x \to q$ olan çözümü | @sec:whop-milne |
| $q$ | $0.7104\ldots$ Hopf sabiti | @sec:whop-milne |
| $\sigma_1$, $\tau_+$, $\tau_-$ | Milne'in sıfırı alınmış sembolü ve çarpanları | @sec:whop-milne |
| $P_T$ | $T$'de kesme: $(0, T)$ üzerinde $P_T u = u$, $(T, \infty)$ üzerinde 0 | @sec:whop-finite-section |
| $u_T$ | $(0, T)$ üzerindeki denklemin çözümü | @sec:whop-finite-section |
