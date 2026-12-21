---
title: "Zaman: P, NP ve Cook-Levin teoremine giden köprü"
source: content/F5-computability/14-time/index.md
source_hash: "2840840e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İlk on üç bölüm, bir problemin bir programla çözülüp çözülemeyeceğini sordu. Bu bölüm, programın kaç adım attığını soruyor ve hesaplanabilirlik teorisi karmaşıklık teorisine dönüşüyor (@fig:pnp-opening).

::: figure fig:pnp-opening {fig=f5-pnp-opening width=1.0}
Hesaplanabilirliğin her kavramının, polinomla sınırlı bir karşılığı vardır: karar verilebilir kümeler ve P, h.s. kümeler ve NP, durma kümesi $K$ ve SAT, çok-bir indirgemeler ve polinom zamanlı indirgemeler.
:::

Cevap, makineye yalnızca bir polinom farkıyla bağlıdır. Church teoreminin tablosu da polinom büyüklüğüne kesilince Cook-Levin teoremini ispatlar. Go paketi `examples/F5/time` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- zamanı tanımlamak ve birden çok şeridin ve yazmaç programlarının zamanı en çok bir polinom kadar değiştirdiğini ispatlamak;
- sınırlı durma probleminin birli bir sınırla P içinde olduğunu, ikili bir sınırla ise olmadığını göstermek;
- NP sınıfını polinomla sınırlı $\Sigma_1$ kümeleri olarak betimlemek;
- $T$ adımlık bir çalışmayı CNF formülü olarak yazmak ve ondan Cook-Levin teoremini ispatlamak;
- göreceleşen ispatların P ile NP sorusunu neden çözemeyeceğini açıklamak.

## Ön koşullar

Tek yönlü ve çok şeritli Turing makineleri (@thm:turm-one-way, @thm:turm-multitape), durma problemi (@thm:halt-halting), Church'ün tablosu (@prop:rice-tableau-sentence) ve kâhinli makineler (@def:ahier-oracle). F2'den: sağlanabilirlik ve DPLL (@def:bool-sat, @alg:bool-dpll) ile Presburger aritmetiği (@thm:pa-presburger-complete).
