---
title: "Özet"
source: content/A9-lie-algebras/12-weyl-character-formula/summary.md
source_hash: "a948fee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{ch} V$ formal karakteri, $V$'nin ağırlıklarını katlılıklarıyla kaydeder. Direkt toplamları toplamlara, tensör çarpımlarını çarpımlara dönüştürür (@prop:wchf-character-ring) ve $V$'yi izomorfizma farkıyla belirler (@prop:wchf-character-determines).
- $\rho$ Weyl vektörü pozitif köklerin toplamının yarısıdır ve temel ağırlıkların toplamıdır (@prop:wchf-rho).
- Payda özdeşliği, $\prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)e^{w\rho}$ olduğunu söyler (@prop:wchf-denominator).
- $U(\mathfrak{g})$'nin merkezi bir en yüksek ağırlık modülü üzerinde skalerlerle etki eder (@prop:wchf-center-scalar). Harish-Chandra teoremine göre, ancak ve ancak $\lambda + \rho$ ve $\mu + \rho$ ağırlıkları $W$'nin aynı yörüngesindeyse $\chi_\lambda = \chi_\mu$'dür (@thm:wchf-harish-chandra). Bunu ispatsız verdik.
- Killing formunun Casimir elemanı $\lvert\lambda + \rho\rvert^2 - \lvert\rho\rvert^2$ olarak etki eder (@prop:wchf-casimir-value).
- Freudenthal formülü katlılıkları yukarıdan aşağıya verir (@thm:wchf-freudenthal, @alg:wchf-freudenthal).
- Weyl karakter formülü $\operatorname{ch} L(\lambda) = A_{\lambda + \rho}/A_\rho$'dur (@thm:wchf-character-formula). Limiti, $\dim L(\lambda) = \prod_{\alpha \in \Phi^+} (\lambda + \rho, \alpha)/(\rho, \alpha)$ boyut formülüdür (@thm:wchf-dimension, @alg:wchf-dimension).
- Kostant formülü bir katlılığı $p$'nin değerlerinin alterne bir toplamı olarak yazar (@prop:wchf-kostant).
- Bir tensör çarpımı için, bir çarpanın ağırlıklarını $\mu + \rho$'ya ekleyin ve noktaları işaretlerle temel odaya yansıtın (@lem:wchf-tensor, @prop:wchf-tensor-sl3).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}[\Lambda]$, $e^\mu$ | ağırlık kafesinin grup halkası ve onun $\mu$ ağırlığı için taban elemanı | @sec:wchf-characters |
| $\operatorname{ch} V$ | $V$ modülünün formal karakteri | @sec:wchf-characters |
| $m_\lambda(\mu)$ | $\mu$ ağırlığının $L(\lambda)$'daki katlılığı | @sec:wchf-characters |
| $\rho$ | Weyl vektörü, pozitif köklerin toplamının yarısı | @sec:wchf-denominator |
| $\varepsilon(w)$ | $w$'nin işareti, $E$ üzerindeki determinantı | @sec:wchf-denominator |
| $A_\nu$ | $\varepsilon(w) e^{w \nu}$ terimlerinin Weyl grubu üzerinden alterne toplamı | @sec:wchf-denominator |
| $D$ | Weyl paydası | @sec:wchf-denominator |
| $Z(\mathfrak{g})$ | $\mathfrak{g}$'nin zarf cebirinin merkezi | @sec:wchf-infinitesimal |
| $\chi_\lambda$ | en yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülünün sonsuz küçük karakteri | @sec:wchf-infinitesimal |
| $\mathcal{E}$ | ağırlıkları yukarıdan sınırlı olan $e^\mu$ formal toplamlarının halkası | @sec:wchf-character-formula |
