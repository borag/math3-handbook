---
title: Özet
source: content/F5-computability/10-arithmetical-hierarchy/summary.md
source_hash: "449ecc9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\Sigma_n$ bağıntısında, karar verilebilir bir bağıntının önünde ilki $\exists$ olan $n$ dönüşümlü sınırsız niceleyici bloğu vardır. Eşleme bir bloğu daraltır ve sınıflar $\wedge$, $\vee$ ve sınırlı niceleyiciler altında kapalıdır (@def:ahier-sigma-n, @prop:ahier-contraction, @thm:ahier-closure).
- $\mathrm{Tot}$ kümesi $\Pi_2$-tamdır, $\mathrm{Fin}$ kümesi $\Sigma_2$-tamdır ve $\mathrm{Cof}$ kümesi $\Sigma_3$-tamdır (@thm:ahier-tot, @prop:ahier-fin, @prop:ahier-cof).
- Duran kâhinli bir çalışma, kâhinin yalnızca sonlu bir kısmına bağlıdır. $\le_T$ bir ön sıralamadır (@def:ahier-oracle, @prop:ahier-use, @prop:ahier-preorder).
- $A'$ sıçraması $A$ kümesine göre h.s.'dir, $A$ kümesine göre hesaplanabilir değildir ve $A$ kümesine göre h.s. kümeler için $\le_1$-tamdır (@thm:ahier-jump, @prop:ahier-jump-monotone).
- Post teoremi: $\Sigma_{n + 1}$ kümeleri $\emptyset^{(n)}$ kümesine göre h.s. kümelerdir, $\Delta_{n + 1}$ kümeleri ise $\emptyset^{(n)}$ kümesine göre hesaplanabilir olanlardır. Bu yüzden $n \ge 1$ için $\Sigma_n \ne \Pi_n$ olur (@thm:ahier-post, @thm:ahier-proper).
- Limit lemması: $A$ kümesi ancak ve ancak hesaplanabilir bir tahmin $\chi_A$'ya yakınsıyorsa $\Delta_2$ kümesidir (@thm:ahier-limit, @prop:ahier-expansionary).
- $\mathrm{Tr}_{\Sigma_n}$ kümesi $\Sigma_n$-tamdır ve $\mathrm{Tr}$ kümesi aritmetik değildir (@prop:ahier-truth).
- Bağlantı: sıçrama, hesaplanabilir iyi sıralamalar boyunca yinelenir (@fig:ahier-ordinals).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Sigma_n$ | karar verilebilir bir bağıntının önünde, ilki varlıksal olan $n$ dönüşümlü niceleyici bloğu bulunan bağıntılar | @sec:ahier-classes |
| $\Pi_n$ | karar verilebilir bir bağıntının önünde, ilki evrensel olan $n$ dönüşümlü niceleyici bloğu bulunan bağıntılar | @sec:ahier-classes |
| $\Delta_n$ | hem $\Sigma_n$ hem $\Pi_n$ olan bağıntılar | @sec:ahier-classes |
| $\mathrm{Cof}$ | tanım kümesi sonlu tümleyenli olan indisler | @sec:ahier-index-sets |
| $\varphi^A_e$ | $e$ kâhinli programının $A$ kâhiniyle hesapladığı kısmi fonksiyon | @sec:ahier-oracles |
| $W^A_e$ | $\varphi^A_e$ fonksiyonunun tanım kümesi | @sec:ahier-oracles |
| $A \le_T B$ | $A$, $B$'ye Turing indirgenebilirdir | @sec:ahier-oracles |
| $A \equiv_T B$ | $A \le_T B$ ve $B \le_T A$, Turing denkliği | @sec:ahier-oracles |
| $A'$ | $A$'nın sıçraması, $\varphi^A_e(e)$ değeri tanımlı olan $e$ sayıları | @sec:ahier-jump |
| $\emptyset^{(n)}$ | boş kümenin $n$. sıçraması | @sec:ahier-jump |
| $\mathrm{Tr}_{\Sigma_n}$ | doğru $\Sigma_n$ cümlelerinin kodları | @sec:ahier-truth |
