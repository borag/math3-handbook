---
title: "Aritmetik hiyerarşi"
source: content/F5-computability/10-arithmetical-hierarchy/index.md
source_hash: "51eb07e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9, h.s. kümelerin sınırlı bir formülün önündeki tek bir $\exists$ bloğuyla tanımlandığını gösterdi. $\mathrm{Tot}$ tamlık kümesi için $\forall \exists$ gerekir. Bu bölüm niceleyici değişimlerini sayar ve kümeleri $\Sigma_n$ ve $\Pi_n$ düzeylerine ayırır. İkinci bir ölçek, bir kâhinli makinenin ihtiyaç duyduğu sıçramaları sayar ve Post teoremi bu iki ölçeğin uyuştuğunu gösterir.

::: figure fig:ahier-opening {fig=f5-ahier-opening width=1.0}
Aritmetik hiyerarşi. $n$ düzeyinde solda $\Sigma_n$, sağda $\Pi_n$ bulunur; ikisinde birden olan kümeler, yani $\Delta_n$, bunların altında yer alır. Her sınıftan, onu kapsayan sınıflara doğru bir çizgi çıkar. $K$, $\Sigma_1$ düzeyindedir; $\mathrm{Tot}$, $\Pi_2$ düzeyinde; $\mathrm{Fin}$, $\Sigma_2$ düzeyinde; $\mathrm{Cof}$ ise $\Sigma_3$ düzeyindedir.
:::

Limit lemması $\Delta_2$ kümelerini tahminlerle betimler ve $\mathfrak{N}$ içindeki doğruluk her düzeyin üstündedir. Bölümün Go paketi `examples/F5/hier` paketidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\Sigma_n$, $\Pi_n$ ve $\Delta_n$ bağıntılarını tanımlamak ve kapanış özelliklerini ispatlamak;
- $\mathrm{Tot}$, $\mathrm{Fin}$ ve $\mathrm{Cof}$ kümelerini hiyerarşide yerleştirmek ve $\mathrm{Tot}$ ile $\mathrm{Fin}$ kümelerinin tam olduğunu ispatlamak;
- kâhinli makineleri, Turing indirgenebilirliğini ve sıçramayı tanımlamak;
- Post teoremini ispatlamak ve hiyerarşinin katı olduğunu çıkarmak;
- limit lemmasını ispatlamak;
- doğruluğun aritmetik olmadığını göstermek.

## Ön koşullar

F2'den: sınırlı formüller (@def:pa-delta-zero), prenex biçim (@thm:fol-prenex), tanımlanabilir kümeler (@def:dfn-definable) ve Tarski teoremi (@thm:inc-tarski). Bölüm 1 ile 6 arasından: eşleme (@alg:rgm-pair), Kleene $T$ yüklemi (@def:murec-t-predicate) ve s-m-n teoremi (@thm:halt-smn). Bölüm 7 ile 9 arasından: indirgemeler (@def:rice-many-one), h.s. kümeler (@thm:cenum-equivalent-forms) ve $\Sigma_1$ kümeleri (@thm:ginc-ce-sigma-one).
