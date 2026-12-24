---
title: "Özet"
source: content/G12-lie-groups/04-lie-correspondence/summary.md
source_hash: "164a13ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathfrak{g}$'nin her $\mathfrak{h}$ alt cebiri yalnız bir bağlantılı Lie alt grubuna, yani $\exp \mathfrak{h}$'nin ürettiği gruba aittir (@thm:lcor-subgroup). $G$'nin içine, değerleri bu alt grupta olan pürüzsüz bir dönüşüm, onun içine de pürüzsüzdür (@lem:lcor-leaf).
- Bağlantılı bir Lie grubunun evrensel örtüsü bir Lie grubudur. İzdüşümün çekirdeği ayrıktır, merkezîdir ve $\pi_1(G)$'ye izomorftur (@thm:lcor-universal-cover-group). Demek ki $\pi_1(G)$ değişmelidir (@prop:lcor-pi1-abelian).
- $G$ basit bağlantılı ise cebirlerin her homomorfizması grupların yalnız bir homomorfizmasına integrallenir (@thm:lcor-integrate). Bağlantılı bir $G$ için bu, ancak ve ancak $\widetilde G$ üzerindeki integrali $\pi_1(G)$ üzerinde aşikâr ise olur (@cor:lcor-descend).
- Sonlu boyutlu her gerçek Lie cebiri, basit bağlantılı bir Lie grubunun cebiridir (@thm:lcor-lie-third). İspat, merkezi $0$ olan cebirler ve çözülebilir cebirler için tamdır, diğer durumlarda Ado teoremini kullanır.
- Cebiri aynı olan bağlantılı gruplar, basit bağlantılı olanın ayrık merkezî alt gruplara göre bölüm gruplarıdır (@cor:lcor-equivalence).
- $\mathrm{Spin}(n)$, $n = 3, 4, 5, 6$ için $SU(2)$, $SU(2) \times SU(2)$, $Sp(2)$ ve $SU(4)$'tür. $SL(2, \mathbb{C})$, $SO(1, 3)_0$'ı örter (@thm:lcor-low-rank).
- $SL(2, \mathbb{R})$'nin evrensel örtü grubu bir matris grubu değildir (@thm:lcor-not-matrix).
- $SU(n)$ ve $SL(n, \mathbb{C})$'nin, sürekli ve holomorf olmak üzere, temsilleri aynıdır (@prop:lcor-unitary-trick).
- Bir dönme yolu adım adım yükselir (@alg:lcor-lift). Kutupsal çarpanın açısı $SL(2, \mathbb{R})$ içindeki dolanım sayısını verir (@alg:lcor-winding).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{D}^{\mathfrak{h}}$ | $\mathfrak{h}$ alt cebirinin sol değişmez distribüsyonu | @sec:lcor-subgroups |
| $\widetilde{G}$ | $G$'nin evrensel örtü grubu | @sec:lcor-universal-cover |
| $\widetilde{F}$ | bir homomorfizmanın evrensel örtü grubu üzerindeki integrali | @sec:lcor-integrate |
| $\operatorname{Aut}(G)$ | $G$'nin otomorfizmalarının grubu | @sec:lcor-third |
| $\mathrm{Spin}(n)$ | spin grubu, yani $SO(n)$'nin evrensel örtü grubu | @sec:lcor-spin |
| $\varphi_{\mathbb{C}}$ | $\varphi$'nin karmaşık doğrusal genişlemesi | @sec:lcor-not-matrix |
| $V_m$ | iki değişkenli, derecesi $m$ olan homojen polinomlar; $SU(2)$'nin, boyutu $m + 1$ olan bir temsili | @sec:lcor-unitary-trick |
| $\sigma(A)$ | $A$ dönmesinin üzerindeki, gerçek kısmı pozitif olan birim kuaterniyon | @sec:lcor-computing |
| $w(\gamma)$ | $SL(2, \mathbb{R})$ içindeki kapalı bir yolun dolanım sayısı | @sec:lcor-computing |
