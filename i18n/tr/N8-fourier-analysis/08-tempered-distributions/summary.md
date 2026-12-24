---
title: "Özet"
source: content/N8-fourier-analysis/08-tempered-distributions/summary.md
source_hash: "9fff5f54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir ılımlı distribüsyon, $\mathcal{S}(\mathbb{R}^n)$ üzerinde, tek bir $q_N$ ile bir sınırı olan bir doğrusal fonksiyoneldir (@def:tdis-tempered). Polinom sınırları olan fonksiyonlar, ölçüler ve $\operatorname{pv} \frac1x$ birer örnektir (@prop:tdis-examples), $e^x$ ise değildir.
- Türevler, çarpımlar ve ötelemeler test fonksiyonuna taşınır (@prop:tdis-operations) ve $T * \varphi$ yavaş artan bir fonksiyondur (@prop:tdis-convolution-smooth).
- $\hat T(\varphi) = T(\hat \varphi)$ dönüşümü $L^1$ ve $L^2$ üzerindekilerle uyuşur (@prop:tdis-agreement). $\mathcal{S}'(\mathbb{R}^n)$'nin zayıf-yıldız topolojisinde bir homeomorfizmasıdır (@thm:tdis-isomorphism) ve $L^2$ üzerinde üniterdir (@thm:tdis-l2-restriction).
- $\hat \delta_a = e^{-2\pi i a \cdot \xi}$ ve $\hat 1 = \delta$ (@prop:tdis-delta-transform), ayrıca $\widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac1\xi$ (@prop:tdis-principal-value).
- $L$'nin tarağının dönüşümü $\frac{1}{\operatorname{vol}(L)} \delta_{L^*}$'dır (@thm:tdis-comb). Periyodik distribüsyonlar, katsayıları polinom hızıyla büyüyen Fourier serileridir (@prop:tdis-periodic).
- $H^s(\mathbb{R}^n)$, $(1 + |\xi|^2)^s$ ağırlığıyla tanımlanır. $\delta$'yı ancak ve ancak $s < -\frac n2$ ise içerir (@prop:tdis-delta-sobolev) ve $s > \frac n2 + k$ için elemanları $C^k$'dir (@thm:tdis-sobolev-embedding).
- $P(\xi)$'ye bölmek temel çözümler verir; örneğin $\mathbb{R}^3$ üzerinde $1 - \Delta$ için $\frac{e^{-|x|}}{4\pi|x|}$ (@prop:tdis-helmholtz). Her ılımlı distribüsyon, polinom hızıyla büyüyen sürekli bir fonksiyonun bir türevidir (@thm:tdis-structure).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{S}'(\mathbb{R}^n)$ | ılımlı distribüsyonlar uzayı | @sec:tdis-definition |
| $q_N$ | $N$'ye kadar Schwartz yarı normlarının toplamı | @sec:tdis-definition |
| $T * \varphi$ | bir Schwartz fonksiyonuyla evrişim | @sec:tdis-operations |
| $\hat T$ | $T$'nin Fourier dönüşümü | @sec:tdis-fourier |
| $\delta_L$ | $L$ kafesinin Dirac tarağı | @sec:tdis-comb |
| $c_n(T)$ | bir periyodik distribüsyonun Fourier katsayısı | @sec:tdis-comb |
| $H^s(\mathbb{R}^n)$ | $s$ mertebesinden Sobolev uzayı | @sec:tdis-sobolev |
