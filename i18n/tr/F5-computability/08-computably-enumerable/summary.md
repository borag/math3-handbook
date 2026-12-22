---
title: Özet
source: content/F5-computability/08-computably-enumerable/summary.md
source_hash: "79001744"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir küme, kısmi hesaplanabilir bir fonksiyonun $W_e$ tanım kümesi olduğunda hesaplanabilir sayılabilir kümedir. Denk olarak, böyle bir fonksiyonun görüntü kümesidir, ya da boştur ya da bir tam fonksiyonun görüntü kümesidir, ya da karar verilebilir bir bağıntının izdüşümüdür (@def:cenum-ce, @thm:cenum-equivalent-forms, @fig:cenum-forms). H.s. kümeler birleşim, kesişim, ters görüntü ve izdüşüm altında kapalıdır (@prop:cenum-union, @prop:cenum-projection).
- Bir küme, ancak ve ancak kendisi ve tümleyeni h.s. ise karar verilebilirdir. Karar veren algoritma iki listeleyiciden birini bekler (@thm:cenum-complement, @alg:cenum-decide, @fig:cenum-two-listers). $K$ ve $K_0$ h.s. kümelerdir ve karar verilebilir değildir, bu yüzden tümleyenleri h.s. değildir (@prop:cenum-k-ce).
- H.s. aksiyomlu bir teorinin sonuçları h.s. bir küme oluşturur ve bu türden tam bir teori karar verilebilirdir (@thm:cenum-theories, @prop:cenum-complete-decidable, @fig:cenum-theory).
- Rice-Shapiro teoremi: bir fonksiyon h.s. bir sınıfa, ancak ve ancak en az bir sonlu parçası o sınıfta ise aittir. Bu nedenle $\mathrm{Tot}$, $\overline{\mathrm{Tot}}$, $E$ ve $\mathrm{Fin}$ h.s. değildir (@thm:cenum-rice-shapiro, @prop:cenum-tot, @fig:cenum-rice-shapiro, @fig:cenum-landscape).
- Kleene özyineleme teoremi: her tam hesaplanabilir $f$ için $\varphi_{f(e)} = \varphi_e$ olan bir $e$ vardır, hatta sonsuz çoklukta vardır. Parametreli bir sürüm de geçerlidir. Bu teorem Rice teoremini yeniden ispatlar (@thm:cenum-recursion, @prop:cenum-parameters, @fig:cenum-recursion).
- Kendi numarasını çıktı olarak veren bir program vardır ve bir Go programı, bir boşluk içeren bir şablonla kendi metnini yazdırır. F2'deki köşegen lemması aynı yapıdır (@prop:cenum-quine, @fig:cenum-quine).
- $\{ e : \varphi_e(e) = 0 \}$ ve $\{ e : \varphi_e(e) = 1 \}$ kümeleri h.s., ayrık ve özyinelemeli ayrılamazdır (@def:cenum-inseparable, @thm:cenum-inseparable, @fig:cenum-inseparable).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{A}$ | $\mathbb{N} \setminus A$ tümleyeni | @sec:cenum-complement |
| $\theta \subseteq \psi$ | $\psi$, $\theta$ sonlu fonksiyonunun bir genişlemesidir | @sec:cenum-rice-shapiro |
| $E$ | boş fonksiyonun indisleri | @sec:cenum-rice-shapiro |
| $\mathrm{Fin}$ | tanım kümesi sonlu olan indisler | @sec:cenum-rice-shapiro |
