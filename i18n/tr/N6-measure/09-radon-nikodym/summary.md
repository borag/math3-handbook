---
title: Özet
source: content/N6-measure/09-radon-nikodym/summary.md
source_hash: "596ff1a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İşaretli ölçü, gerçek değerli ve sayılabilir toplamsal bir küme fonksiyonudur. $\mu_1 - \mu_2$ ya da integrallenebilir bir $f$ için $f \cdot \mu$ bunun örnekleridir (@def:radn-signed). Ölçülebilir bütün alt kümelerinde $\nu \ge 0$ ise bir küme pozitiftir (@def:radn-positive-set).
- Sonlu her işaretli ölçü uzayı bir pozitif $P$ kümesine ve bir negatif $N$ kümesine ayırır; bu kümeler sıfır kümeleri farkıyla tektir (@thm:radn-hahn, @alg:radn-hahn).
- Sonlu her işaretli ölçü, $\nu^+ \perp \nu^-$ olacak biçimde $\nu = \nu^+ - \nu^-$ olarak tek bir yolla yazılır. Ayrıca $|\nu| = \nu^+ + \nu^-$ olur (@thm:radn-jordan, @def:radn-total-variation). $\nu = f \cdot \mu$ için parçalar $f^+ \cdot \mu$ ve $f^- \cdot \mu$ olur (@prop:radn-density-parts). $\mathbb{R}$ üzerinde bu, sınırlı değişimli bir fonksiyonun Jordan ayrışımıdır (@prop:radn-distribution-jordan).
- $\mu$'nün sıfır kümeleri $\nu$ için de sıfır kümesi ise $\nu \ll \mu$ yazılır (@def:radn-absolutely-continuous). Sonlu bir $\nu$ için bu, bir ε-δ koşuluna denktir (@thm:radn-epsilon-delta).
- $\mu$ ve $\nu$ σ-sonlu ve $\nu \ll \mu$ ise $\nu = g \cdot \mu$ olur. Burada $g = \frac{d\nu}{d\mu}$ hemen her yerde tektir (@thm:radn-radon-nikodym, @def:radn-derivative). Von Neumann'ın ispatı $L^2(\mu + \nu)$ üzerinde Riesz temsilini kullanır. Türevler zincir kuralına uyar (@prop:radn-chain-rule).
- $\mu$ ve $\nu$ σ-sonlu ise $\nu_a \ll \mu$ ve $\nu_s \perp \mu$ olacak biçimde $\nu = \nu_a + \nu_s$ tek bir yolla yazılır (@thm:radn-lebesgue-decomposition). $\mathbb{R}$ üzerinde, sınırlı kümelerde sonlu olan bir ölçü $\nu_{ac} + \nu_{sc} + \nu_d$ toplamıdır; bunlar mutlak sürekli, tekil sürekli ve atomik kısımlardır (@prop:radn-line-decomposition).
- $\mu$, $\mathcal{G}$ üzerinde σ-sonlu ise $\mathbb{E}[f \mid \mathcal{G}]$, $\mathcal{G}$'nin kümelerinde $f$ ile aynı integralleri veren $\mathcal{G}$-ölçülebilir fonksiyondur (@def:radn-conditional). Bu fonksiyon bir Radon-Nikodym türevi olarak elde edilir ve kule kuralına uyar (@thm:radn-conditional-exists, @prop:radn-tower).
- Bir rastgele değişkenin yoğunluğu $\frac{d\mu_X}{dm}$ türevidir. $\mathbb{E}[Y \mid X]$ ise $B \mapsto \mathbb{E}[Y \mathbf{1}_{\{X \in B\}}]$ ölçüsünün $\mu_X$'e göre türevinden gelir (@sec:radn-link-p1).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f \cdot \mu$ | $A \mapsto \int_A f \, d\mu$ işaretli ölçüsü | @sec:radn-signed |
| $\nu^+$ | bir $\nu$ işaretli ölçüsünün pozitif kısmı | @sec:radn-jordan |
| $\nu^-$ | bir $\nu$ işaretli ölçüsünün negatif kısmı | @sec:radn-jordan |
| $\lvert \nu \rvert$ | bir işaretli ölçünün $\nu^+ + \nu^-$ toplam değişim ölçüsü | @sec:radn-jordan |
| $\mu \perp \nu$ | ölçüler karşılıklı tekildir | @sec:radn-jordan |
| $\nu \ll \mu$ | $\nu$ ölçüsü $\mu$'ye göre mutlak süreklidir | @sec:radn-absolute |
| $\frac{d\nu}{d\mu}$ | $\nu$'nün $\mu$'ye göre Radon-Nikodym türevi | @sec:radn-theorem |
| $\nu_a$ | $\nu$'nün Lebesgue ayrışımındaki mutlak sürekli kısım | @sec:radn-lebesgue-decomposition |
| $\nu_s$ | $\nu$'nün Lebesgue ayrışımındaki tekil kısım | @sec:radn-lebesgue-decomposition |
| $\nu_{ac}$ | $\mathbb{R}$ üzerindeki bir ölçünün mutlak sürekli kısmı | @sec:radn-lebesgue-decomposition |
| $\nu_{sc}$ | $\mathbb{R}$ üzerindeki bir ölçünün tekil sürekli kısmı | @sec:radn-lebesgue-decomposition |
| $\nu_d$ | $\mathbb{R}$ üzerindeki bir ölçünün atomik kısmı | @sec:radn-lebesgue-decomposition |
| $\mathbb{E}[f \mid \mathcal{G}]$ | $f$'nin bir σ-cebire göre koşullu beklenen değeri | @sec:radn-conditional |
