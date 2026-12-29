---
title: Özet
source: content/N24-integral-equations/06-cauchy-plemelj/summary.md
source_hash: "dbd7fa20"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $C^2$ sınıfından bir kapalı eğri üzerinde $|\tau - t|$ uzaklığı parametrelerin farkıyla, bir normal üzerindeki bir noktaya uzaklık ise $|\sigma - s| + |\rho|$ ile karşılaştırılabilir (@lem:plem-chord-arc). Demek ki $C^\alpha(\Gamma)$ sınıfı parametreden okunabilir. Çekirdeğinin zayıf tekilliği olan bir operatör, sınırlı fonksiyonları Hölder sürekli yapar (@prop:plem-weak-kernel).
- $\varphi \in C^\alpha(\Gamma)$ için, boşluk küçük hatalar farkıyla simetrikse $S\varphi(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau)}{\tau - t} \, d\tau$ integrali vardır ve $S1 = 1$'dir. Boşluğun iki tarafının uzunluklarının oranının limiti 1'den farklıysa $\varphi(t)$'li bir ek terim ortaya çıkar (@prop:plem-principal-value).
- $\Phi = C\varphi$ Cauchy integralinin $\Gamma$ üzerinde iki taraftan limitleri vardır; $\Phi^+ - \Phi^- = \varphi$ ve $\Phi^+ + \Phi^- = S\varphi$'dir (@thm:plem-sokhotski-plemelj). İspat için $\varphi$'nin en yakın noktadaki değeri çıkarılır. Aynı çıkarma, $\Phi$'yi $\Gamma$'nın yakınında hesaplanabilir yapar (@alg:plem-near).
- $0 < \alpha < 1$ için $S$ operatörü $C^\alpha(\Gamma)$'yı kendi içine gönderir ve $\Phi$ her tarafta $\Gamma$'ya kadar Hölder süreklidir (@thm:plem-privalov). $\alpha = 1$ için ve sürekli fonksiyonlar için bu yanlıştır.
- $\varphi$, ancak ve ancak $S\varphi = \varphi$ ise $D$'deki bir holomorf fonksiyonun, ancak ve ancak $S\varphi = -\varphi$ ise $\Gamma$'nın dış bölgesindeki, $\infty$'da limiti 0 olan bir holomorf fonksiyonun sınır değeridir (@thm:plem-boundary-values). Demek ki $S^2 = I$'dır ve $\alpha < 1$ olan her $\varphi \in C^\alpha(\Gamma)$, tam olarak bir yolla, iki türün $P_+ \varphi + P_- \varphi$ toplamıdır.
- $\int_\Gamma (S\varphi) \psi \, d\tau = -\int_\Gamma \varphi \, (S\psi) \, d\tau$'dur (@prop:plem-pairing).
- İki esas değerin sırasının değiştirilmesi $-\pi^2 \varphi(t, t)$ terimini ekler (@thm:plem-poincare-bertrand).
- Birim çember üzerinde $S$, $e^{ins}$'yi $n \ge 0$ için 1 ile, $n < 0$ için $-1$ ile çarpar. Parametreyle çekirdeği, $\cot \frac{\sigma - s}{2}$ Hilbert çekirdeği ve bir sabittir. $C^2$ sınıfından başka bir kapalı eğri üzerinde çekirdek sürekli bir fonksiyon kadar değişir (@prop:plem-hilbert-kernel). Demek ki $S$, $L^2(\Gamma)$ üzerinde sınırlıdır ve yukarıdaki formüller orada geçerlidir (@thm:plem-l2).
- Doğru üzerinde, $H$ Hilbert dönüşümüyle, $S = iH$'dir (@prop:plem-line). Bir test fonksiyonuna karşı integraller anlamında $\frac{1}{x \mp i0} = \operatorname{PV} \frac1x \pm \pi i \delta$'dır. Üst yarı düzlemde azalan bir fonksiyonun sınır değerinin sanal kısmı, gerçek kısmının Hilbert dönüşümüdür (@cor:plem-half-plane).
- Bir yayın $a$ ucunda Cauchy integrali, $\varphi(a) \ne 0$ ise $\log |z - a|$ gibi büyür. $0 < \gamma < 1$ ile $(t - a)^{-\gamma}$ gibi olan bir yoğunluk için, iki tarafta ve esas değer için bilinen çarpanlarla, $|z - a|^{-\gamma}$ gibi büyür (@prop:plem-ends).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma$, $D$ | $C^2$ sınıfından, pozitif yönlü bir kapalı eğri ve iç bölgesi | @sec:plem-hoelder |
| $\gamma$ | $\Gamma$'nın, periyodu $2\pi$ olan parametrizasyonu | @sec:plem-hoelder |
| $z_\rho(s)$ | normal üzerindeki $\gamma(s) + i\rho \gamma'(s)$ noktası; küçük $\rho > 0$ için $D$'dedir | @sec:plem-hoelder |
| $C^\alpha(\Gamma)$ | $\Gamma$ üzerinde, $\alpha$ üssüyle bir Hölder koşulunu sağlayan fonksiyonlar | @sec:plem-hoelder |
| $S\varphi$ | tekil Cauchy operatörü, $\frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau)}{\tau - t} \, d\tau$ | @sec:plem-principal-value |
| $C\varphi$, $\Phi$ | $\varphi$'nin Cauchy integrali, $\Gamma$ üzerinde olmayan noktalarda bir fonksiyon | @sec:plem-jump |
| $\Phi^+$, $\Phi^-$ | $\Phi$'nin $\Gamma$ üzerinde soldan ve sağdan limitleri | @sec:plem-jump |
| $P_+$, $P_-$ | $\frac12(I + S)$ ve $\frac12(I - S)$ izdüşümleri | @sec:plem-involution |
| $w(s, \sigma)$ | $\Gamma$'nın çekirdeği ile $\frac12 \cot \frac{\sigma - s}{2}$ arasındaki fark | @sec:plem-circle |
| $\frac{1}{x \mp i0}$ | $\frac{1}{x \mp i\varepsilon}$'un, bir test fonksiyonuna karşı integrallerdeki limiti | @sec:plem-line |
