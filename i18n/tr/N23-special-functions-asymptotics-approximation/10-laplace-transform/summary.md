---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/summary.md
source_hash: "ca116413"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yerel integrallenebilir bir $f$'nin dönüşümü $[0, T]$ üzerindeki integrallerin bir limitidir. $s_0$'da yakınsarsa $\operatorname{Re} s > \operatorname{Re} s_0$ için, sektörlerde düzgün olarak, yakınsar ve $F$ orada holomorftur (@thm:lopc-abscissa). Yakınsaklık apsisi mutlak yakınsaklık apsisinden küçük olabilir (@ex:lopc-abscissa).
- $F$, $s_0$'da yakınsıyorsa ve bir $\ell > 0$ ile bütün $n \ge 1$ için $F(s_0 + n\ell) = 0$ ise hemen hemen her yerde $f = 0$'dır (@thm:lopc-lerch). Demek ki bir dönüşüm fonksiyonunu belirler (@cor:lopc-unique).
- Bir evrişim bir çarpıma gider (@thm:lopc-convolution). $f$'nin $\infty$'daki limiti $sF(s)$'nin 0'daki limitini, $f$'nin 0'daki limiti $sF(s)$'nin $\infty$'daki limitini verir (@prop:lopc-limits). Karşıtı, bir koşul olmadan yanlıştır.
- $\frac{1}{2\pi i} e^{st} F(s)$'nin düşey bir doğru üzerindeki integrali, $f$ $t$ yakınında sınırlı değişimliyse, $f(t+)$ ve $f(t-)$'nin ortalamasını verir (@thm:lopc-bromwich). $F$ büyük yarım çemberler üzerinde küçükse $e^{st} F(s)$'nin rezidüleri $f$'yi verir (@prop:lopc-residues). Bir kesim, çevresinde bir integral verir (@ex:lopc-bessel-loop).
- $\frac{(-1)^n}{n!} \big( \frac nt \big)^{n+1} F^{(n)}\big( \frac nt \big)$, $f$'nin sürekli olduğu yerde $f(t)$'ye yakınsar. Hata yaklaşık $\frac1n \big( t f'(t) + \frac{t^2}{2} f''(t) \big)$'dir (@thm:lopc-post-widder).
- $(0, \infty)$ üzerinde bütün $n$'ler için $(-1)^n F^{(n)} \ge 0$ olan fonksiyonlar, $[0, \infty)$ üzerinde, dönüşümü bütün $s > 0$'lar için sonlu olan pozitif ölçülerin dönüşümleridir (@thm:lopc-bernstein).
- $\frac1s$'nin kuvvetlerine ve basit kesirlere açılımlar Heaviside kurallarını $F$ üzerine önermelere çevirir (@prop:lopc-heaviside). $\alpha$ mertebeli integralin çarpanı $s^{-\alpha}$'dır ve $I^\alpha I^\beta = I^{\alpha + \beta}$'dır (@prop:lopc-fractional). Abel denkleminin tam olarak bir çözümü vardır ve onu açık bir formül verir (@thm:lopc-abel-equation).
- $\frac1s e^{-x\sqrt s}$, ucu sıcak olan bir yarı doğrudaki sıcaklığın, $\operatorname{erfc}\big( \frac{x}{2\sqrt t} \big)$'nin dönüşümüdür (@prop:lopc-heat).
- $F$'nin ilk tekilliği 0'daysa ve orada $F(s) \sim \sum a_n s^{\lambda_n - 1}$ ise, @thm:lopc-large-time teoreminin koşulları altında, büyük $t$ için $f(t) \sim \sum \frac{a_n}{\Gamma(1 - \lambda_n)} t^{-\lambda_n}$'dir. Önce başka tekil noktalar arayın (@pit:lopc-other-singularities).
- Sayılar için doğru sola bükülür ve yamuk kuralı kullanılır (@ex:lopc-talbot). $F$'nin bütün tekil noktaları konturun sol yanında kalmalıdır (@pit:lopc-talbot-poles).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{L}$ | $[0, \infty)$ üzerindeki bir $f$ fonksiyonunun, değerleri $F(s)$ olan Laplace dönüşümü | @sec:lopc-opening |
| $\sigma_c$, $\sigma_a$ | yakınsaklık ve mutlak yakınsaklık apsisleri | @sec:lopc-opening |
| $S_\delta$ | köşesi $s_0$ olan $\lvert\operatorname{Arg}(s - s_0)\rvert \le \frac\pi2 - \delta$ sektörü | @sec:lopc-opening |
| $\Phi(t)$ | $e^{-s_0 u} f(u)$'nun $[0, t]$ üzerindeki integrali | @sec:lopc-opening |
| $\rho(t)$ | $e^{-s_0 u} f(u)$'nun $[t, \infty)$ üzerindeki integrali | @sec:lopc-opening |
| $f * g$ | $[0, \infty)$ üzerindeki evrişim | @sec:lopc-rules |
| $L_n f(t)$ | $f(t)$'nin Post ve Widder yaklaşımı | @sec:lopc-post-widder |
| $k_n(v)$ | Post-Widder formülündeki gama yoğunluğu | @sec:lopc-post-widder |
| $\mu$ | Bernstein teoremindeki ölçü | @sec:lopc-monotone |
| $p$ | Heaviside'ın $\frac{d}{dt}$ için sembolü | @sec:lopc-operational |
| $I^\alpha f$ | 0'dan başlayan, $\alpha > 0$ mertebeli integral | @sec:lopc-operational |
| $\operatorname{erfc}$ | tamamlayıcı hata fonksiyonu | @sec:lopc-heat |
| $H_{r,\eta}$ | negatif eksenin çevresindeki ilmek | @sec:lopc-heat |
| $N$ | Talbot kuralının düğüm sayısı | @sec:lopc-talbot |
| $s(\theta_k)$ | Talbot kuralının kontur üzerindeki düğümleri | @sec:lopc-talbot |
