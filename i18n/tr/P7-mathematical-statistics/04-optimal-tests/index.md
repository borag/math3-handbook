---
title: "Testler: Neyman-Pearson lemması ve düzgün en güçlü testler"
source: content/P7-mathematical-statistics/04-optimal-tests/index.md
source_hash: "4073e177"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki makine aynı sürede $10$ ve $22$ kez arızalanıyor. Olağan karşılaştırma $32$ toplamını sabit sayar ve düşüncede hilesiz bir parayı $32$ kez atar (@fig:umpt-two-machines). Bu bölüm, kesim noktasında bir çekilişle, bu testin geniş bir sınıfta en iyi test olduğunu ispatlar.

::: figure fig:umpt-two-machines {fig=p7-umpt-two-machines width=0.8}
Makineler eşit derecede iyiyse, toplam $32$ arıza verildiğinde birinci makinenin arıza sayısının dağılımı. Dolu sütunlar en çok $10$ olan değerlerdir. Toplamları $0.0251$'dir. Sağdaki açık renkli sütunlar en az $22$ olan değerlerdir.
:::

Her alternatifte bütün öteki testleri geçen bir test seyrek bulunur. Bu yüzden en iyi testi bir koşul altında ararız: test yansız olmalı ya da bir simetriye uymalıdır. Sonda, herhangi bir testin ne kadar iyi olabileceğini ve veri büyüdükçe hatasının ne kadar hızlı azaldığını sorarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- genelleştirilmiş Neyman-Pearson lemmasıyla birden çok koşul altında bir en iyi testi bulmak;
- bir parametrenin küçük bir aralıkta olup olmadığını test etmek ve gücü hesaplamak;
- sayımlar için de, yansız bir iki yönlü testi hesaplamak;
- tam bir istatistiğe koşullayarak bilinmeyen bir parametreyi ortadan kaldırmak;
- bir maksimal değişmez bulmak ve F testinin neden en iyi değişmez test olduğunu açıklamak;
- bir en iyi testi bir güven kümesine dönüştürmek ve “en iyi” sözünün neyi vaat etmediğini söylemek;
- iki dağılım arasındaki bütün testlerin hatalarını afinite ile sınırlamak ve üssü Stein lemmasıyla bulmak.

## Ön koşullar

Bölüm 1 ve 2: @def:smod-complete, @thm:smod-cumulants, @thm:smod-full-rank-complete, @thm:smod-basu, @thm:smod-conditional-family, @ex:smod-two-poisson, @ex:smod-normal-given-squares, @thm:dcsn-minimax. P2: @def:hyt-randomized, @thm:hyt-neyman-pearson, @thm:hyt-karlin-rubin, @prop:hyt-no-two-sided-ump, @thm:hyt-duality, @thm:sdist-normal-sample, @def:nlm-normal-linear-model, @def:nlm-noncentral-chi-squared, @prop:nlm-noncentral-mean, @thm:nlm-f-test. P3: @def:ldev-relative-entropy, @sec:ldev-uses, @eq:pexp-total-variation, @prop:slaw-iid-truncation. N1: @thm:intermediate-value. N6: @thm:fub-tonelli, @prop:lsp-jensen, @thm:lsp-holder, @thm:lsp-dense. N7: @thm:refl-l1-dual.

Bu bölümde $\varphi_0$ ve $\Phi$, $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonudur, $\phi$ ise bir testtir. $\mathbf{1}_n$ matrisi birim matris, $\mathbf{1}$ ise $(1, \ldots, 1)$ vektörüdür. $z_\alpha$, $t_{r, \alpha}$ ve $F_{q, r, \alpha}$ sayılarının sağındaki olasılık $\alpha$'dır.

Programlar `examples/P7/umptest/` klasöründedir.
