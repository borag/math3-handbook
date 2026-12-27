---
title: Özet
source: content/F9-forcing/09-martins-axiom/summary.md
source_hash: "5a1390d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathrm{MA}(\kappa)$, her ccc kısmi sıralı küme ve en çok $\kappa$ yoğun küme için bunların hepsiyle kesişen bir filtre verir (@def:itma-ma). $\kappa = \aleph_0$ için doğru, $\kappa = 2^{\aleph_0}$ için yanlıştır (@prop:itma-bounds). Büyüklüğü en çok $\kappa$ olan kısmi sıralı kümeler yeterlidir (@lem:itma-small).
- $\mathrm{MA}(\kappa)$ altında $\kappa$ tane sıfır ölçülü kümenin birleşimi sıfır ölçülüdür (@thm:itma-null) ve $\kappa$ tane birinci kategoriden kümenin birleşimi birinci kategoridendir (@thm:itma-meager).
- $\mathrm{MA}(\aleph_1)$ altında Suslin doğrusu yoktur (@thm:itma-suslin) ve iki ccc kısmi sıralı kümenin çarpımı ccc özelliğini taşır (@thm:itma-product).
- $\mathrm{MA}(\kappa)$ altında $\omega$'nın bir alt kümesi, büyüklüğü $\kappa$ olan hemen hemen ayrık bir ailenin bir alt kümesini kodlar. Bu yüzden $2^\kappa = 2^{\aleph_0}$ olur (@thm:itma-almost-disjoint) ve MA altında süreklilik düzenlidir (@cor:itma-regular).
- Zorlamanın iki adımı, $\mathbb{P} * \dot{\mathbb{Q}}$ ile yapılan bir adımdır (@thm:itma-two-step). Her iki adımın ccc özelliği, ccc özelliğini verir (@thm:itma-ccc-two-step).
- Sonlu destekli yinelemeler ccc özelliğini korur (@thm:itma-ccc-iteration). Uzunluk düzenli ve sayılamaz ise küçük kümeler son adımdan önce ortaya çıkar (@lem:itma-reals-last-stage).
- Kayıt tutma ile (@lem:itma-bookkeeping, @alg:itma-bookkeeping) bir yineleme, $2^{\aleph_0} = \kappa$ olan bir MA modeli verir (@thm:itma-solovay-tennenbaum). Bu yüzden ZFC, tutarlıysa, Suslin hipotezini karara bağlamaz (@cor:itma-suslin-independent).
- $\aleph_1 \le \mathfrak{p} \le \mathfrak{t} \le \mathfrak{b} \le \mathfrak{d} \le 2^{\aleph_0}$ (@thm:itma-inequalities) ve MA altında son dört işaret eşitliktir (@prop:itma-ma-characteristics).
- PFA ve MM, daha fazla kısmi sıralı küme için filtre ister (@def:itma-pfa). Her ikisi de $2^{\aleph_0} = \aleph_2$ olmasını gerektirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{MA}(\kappa)$, $\mathrm{MA}$ | $\kappa$ yoğun küme için ve bütün $\kappa < 2^{\aleph_0}$ için Martin aksiyomu | @sec:itma-axiom |
| $\mathbb{A}_\varepsilon$ | ölçüsü $\varepsilon$'dan küçük olan açık kümelerin kısmi sıralı kümesi | @sec:itma-category-measure |
| $\mathbb{P}_T$ | kısmi sıralı küme olarak, baş aşağı çevrilmiş $T$ ağacı | @sec:itma-consequences |
| $A_x$ | ikili ağacın $x \in 2^\omega$ ile oluşan dalı | @sec:itma-consequences |
| $\dot{\mathbb{Q}}$ | bir kısmi sıralı küme için bir ad | @sec:itma-two-step |
| $\mathbb{P} * \dot{\mathbb{Q}}$ | iki adımlı yineleme | @sec:itma-two-step |
| $G * H$ | $G$ ve $H$ ile verilen iki adımın jenerik filtresi | @sec:itma-two-step |
| $\operatorname{supp}(p)$ | $p$ koşulunun desteği | @sec:itma-iteration |
| $i_{\beta\alpha}$ | $\mathbb{P}_\beta$'dan $\mathbb{P}_\alpha$ içine gömme | @sec:itma-iteration |
| $G_\beta$ | $G$'nin ilk $\beta$ adıma kısıtlaması | @sec:itma-iteration |
| $f \le^* g$, $A \subseteq^* B$ | sonlu sayıda istisna farkıyla doğru | @sec:itma-characteristics |
| $\mathfrak{p}$, $\mathfrak{t}$ | sözde kesişim sayısı ve kule sayısı | @sec:itma-characteristics |
| $\mathfrak{b}$, $\mathfrak{d}$ | sınırlama sayısı ve baskınlık sayısı | @sec:itma-characteristics |
