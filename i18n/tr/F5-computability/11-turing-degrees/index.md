---
title: "Dereceler ve Friedberg ile Muchnik'in öncelik yöntemi"
source: content/F5-computability/11-turing-degrees/index.md
source_hash: "61885d65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10 kümeleri bir kâhinle yapılan indirgemelerle karşılaştırdı. Bu bölüm birbirine indirgenen kümeleri derecelerde toplar ve derecelerin sıralamasını inceler. Post 1944'te, karar verilemez her h.s. kümenin $K$ kadar zor olup olmadığını sordu. Friedberg ve Muchnik, yeni bir ispat yöntemiyle hayır cevabını verdi.

::: figure fig:tdeg-opening {fig=f5-tdeg-opening width=0.9}
H.s. Turing dereceleri. Karar verilebilir kümelerin derecesi olan $\mathbf{0}$ en altta, $K$'nın derecesi olan $\mathbf{0}'$ en üsttedir. Friedberg ile Muchnik'in $A$ ve $B$ kümelerinin $\mathbf{a}$ ve $\mathbf{b}$ dereceleri bu ikisinin kesin olarak arasında yer alır ve hiçbiri ötekinin altında değildir.
:::

İlk dört kısım çok-bir indirgemeleri kullanır. Yaratıcı kümeler, $K$ kadar zor olan h.s. kümelerdir ve Post'un basit kümeleri yaratıcı değildir. Son üç kısım Turing indirgemelerini kullanır ve kümeleri aşamalarla inşa eder. Go paketi `examples/F5/priority` dizinindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- m-derecelerini ve Turing derecelerini, sıralamalarıyla, birleşimleriyle ve sıçramalarıyla birlikte tanımlamak;
- $K$'nın yaratıcı olduğunu, $\mathsf{Q}$'yu içeren tutarlı bir teorinin teoremlerinin de yaratıcı olduğunu ispatlamak;
- Myhill'in teoremlerini ispatlamak: yaratıcı kümeler $1$-tamdır ve $1$-denk kümeler hesaplanabilir olarak izomorftur;
- basit bir küme inşa etmek ve onun yaratıcı olmadığını göstermek;
- sonlu genişletmelerle $\mathbf{0}'$'ın altında iki karşılaştırılamaz derece inşa etmek;
- sonlu zararlı bir öncelik inşasını izlemek ve Friedberg ile Muchnik teoremini ispatlamak.

## Ön koşullar

F1'den: Cantor teoremi (@thm:cantor-power-set). F2'den: ileri geri yöntemi (@thm:dfn-cantor). Bölüm 6-8'den: s-m-n teoremi (@thm:halt-smn), indirgemeler (@def:rice-many-one), h.s. kümeler (@def:cenum-ce) ve parametreli özyineleme teoremi (@prop:cenum-parameters). Bölüm 9 ve 10'dan: Rosser karşılaştırması (@prop:ginc-rosser), kâhinler (@def:ahier-oracle), kullanım ilkesi (@prop:ahier-use) ve sıçrama (@thm:ahier-jump).
