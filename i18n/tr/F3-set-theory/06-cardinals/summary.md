---
title: Özet
source: content/F3-set-theory/06-cardinals/summary.md
source_hash: "ec8fc2d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Başlangıç ordinali, daha küçük bir ordinalle eşgüçlü olmayan bir ordinaldir ve kardinal sayı bir başlangıç ordinalidir (@def:crd-initial-ordinal, @def:crd-cardinal). İyi sıralaması olan bir $A$ kümesi için $|A|$, $A$ ile eşgüçlü olan en küçük ordinaldir ve ancak ve ancak $A \preceq B$ ise $|A| \le |B|$ olur (@prop:crd-compare).
- Hartogs teoremi, her $A$ kümesi için $A$ içine birebir gönderilemeyen en küçük $h(A)$ ordinalini verir ve seçim aksiyomunu kullanmaz (@thm:crd-hartogs). Ardıl kardinal $\kappa^+ = h(\kappa)$'dır.
- Alefler $\omega_0 = \omega$, $\omega_{\alpha + 1} = \omega_\alpha^+$ ve $\omega_\lambda = \sup_{\alpha < \lambda} \omega_\alpha$ ile tanımlanır (@def:crd-aleph). Her sonsuz kardinali sırayla ve birer kez listelerler (@prop:crd-alephs). $\omega_1$ ordinali, sayılabilir ordinallerin kümesidir.
- Kardinallerin toplamı ve çarpımı, sırasıyla bir ayrık birleşimin ve bir çarpım kümesinin büyüklükleridir (@def:crd-sum, @def:crd-product). Bu işlemler değişmeli ve birleşmelidir, çarpma da toplama üzerine dağılır (@prop:crd-laws). Cantor'un eşleme fonksiyonu $\aleph_0 \cdot \aleph_0 = \aleph_0$ olduğunu gösterir (@alg:crd-cantor-pairing).
- Kanonik sıralama, ordinal ikililerini kabuk kabuk sıralar (@def:crd-canonical-order, @prop:crd-canonical-order, @alg:crd-canonical-order). $\omega_\alpha \times \omega_\alpha$ üzerinde tipi $\omega_\alpha$'dır, bu yüzden her sonsuz $\kappa$ için $\kappa \cdot \kappa = \kappa$ olur (@thm:crd-hessenberg). Dolayısıyla biri sonsuz ve ikisi de sıfırdan farklı olduğunda $\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$ olur (@prop:crd-max).
- $\kappa^\lambda$ kuvveti, $\lambda$'dan $\kappa$'ya giden fonksiyonların kümesinin büyüklüğüdür (@def:crd-power). $\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$ ve $(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$ eşitliklerini sağlar (@prop:crd-power-laws). $|\mathcal{P}(A)| = 2^{|A|}$ ve $\kappa < 2^\kappa$ olur.
- $|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0} = \mathfrak{c}$ ve $|\mathbb{R}^n| = \mathfrak{c}$ olur (@prop:crd-continuum).
- Her biri en çok $\kappa$ büyüklüğünde olan $|I|$ tane kümenin birleşimi en çok $|I| \cdot \kappa$ büyüklüğündedir. İspat, her kümenin bir numaralandırmasını seçer (@thm:crd-union-bound). $\aleph_\omega$ kardinali, sayılabilir çoklukta daha küçük kümenin birleşimidir.
- Bet sayıları $\beth_0 = \aleph_0$, $\beth_{\alpha + 1} = 2^{\beth_\alpha}$ ile ve limitlerde supremumla tanımlanır (@def:crd-beth). $|C(\mathbb{R})| = \beth_1$ ve $|\mathbb{R}^{\mathbb{R}}| = |\mathcal{P}(\mathbb{R})| = \beth_2$ olur (@prop:crd-continuous-functions).
- Mathlib'de `Cardinal.mk`, `Cardinal.mul_eq_self`, `Cardinal.add_eq_max`, `Cardinal.cantor`, `Cardinal.aleph`, `Cardinal.beth`, `Cardinal.power_def` ve `Cardinal.mk_real` bu bölümün sonuçlarını ifade eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert A \rvert$ | $A$ kümesinin kardinali, $A$ ile eşgüçlü olan en küçük ordinal | @sec:crd-cardinals |
| $\omega_\alpha$ | indisi $\alpha$ olan başlangıç ordinali, ordinal olarak $\alpha$'ncı sonsuz kardinal | @sec:crd-hartogs |
| $\aleph_\alpha$ | alef $\alpha$, indisi $\alpha$ olan sonsuz kardinal | @sec:crd-hartogs |
| $h(A)$ | $A$'nın Hartogs sayısı, $A$ içine birebir gönderilemeyen en küçük ordinal | @sec:crd-hartogs |
| $\kappa^{+}$ | $\kappa$'nın ardıl kardinali, $\kappa$'dan büyük en küçük kardinal | @sec:crd-hartogs |
| $\mathfrak{c}$ | süreklilik kardinali, 2'nin alef sıfır kuvveti | @sec:crd-exponentiation |
| $\beth_\alpha$ | bet $\alpha$, indisi $\alpha$ olan bet sayısı | @sec:crd-beth |
