---
title: "Gerçek ve kuaterniyonik temsiller ve Frobenius-Schur göstergesi"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/index.md
source_hash: "4bfb9c5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4, $D_4$ ile $Q_8$'in karakter tablolarının aynı olduğunu buldu (@prop:ctab-d4-q8). İkisinde de derecesi $2$ olan $\psi$ karakteri $2, -2, 0, 0, 0$'dır. $D_4$ için bir karenin simetrileri $\psi$'yi gerçek matrislerle verir. $Q_8$ için bunu hiçbir taban yapmaz. Demek ki tablo hangi temsillerin gerçek olduğunu söylemez, ama kareleri saymak bunu söyler: $D_4$'ün altı elemanının, $Q_8$'in ise iki elemanının karesi $1$'dir.

::: figure fig:fsi-opening {fig=a8-fsi-opening width=0.95}
Sol: $D_4$ bir kare üzerinde gerçek matrislerle etki eder. Sağ: $Q_8$'in sekiz elemanı $\pm 1, \pm i, \pm j, \pm k$. İkisinin de karakteri $\psi = (2, -2, 0, 0, 0)$'dır. Karesi $1$ olan elemanlar işaretlidir: $D_4$'te altı, $Q_8$'de iki tane.
:::

Bu bölüm, $\mathbb{C}$ üzerindeki indirgenemez temsilleri üç tipe ayırır: gerçek, karmaşık ve kuaterniyonik. Bunları değişmez bir çift doğrusal form birbirinden ayırt eder: form simetriktir, yoktur ya da alternedir. $\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$ Frobenius-Schur göstergesi $1$, $0$ ya da $-1$'dir ve tipi, tablodan ve kare alma dönüşümünden hesaplar. Aynı sayılar $G$'deki karekökleri sayar ve $\mathbb{R}[G]$'nin çarpanlarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir indirgenemez temsilin tipini değişmez formlarla ya da göstergeyle bulmak;
- bir grubun her elemanının kareköklerini ve karesi $1$ olan permütasyonları saymak;
- bir grubun gerçek sınıflarını ve gerçek değerli karakterlerini saymak;
- $\mathbb{R}[G]$'yi $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{H}$ üzerindeki matris halkalarının bir çarpımı olarak yazmak ve küçük durumlarda bir Schur indeksini hesaplamak.

## Ön koşullar

Dual temsil (@def:rgal-dual), değişmez iç çarpım (@thm:msk-invariant-inner-product), kurulan temsillerin ve iki karenin karakterleri (@prop:chor-constructions, @prop:chor-sym-alt) ve merkezî idempotentler (@thm:chor-central-idempotents) gerekir. A2'den çift doğrusal formlar (@def:form-bilinear) ve $V \otimes V$'nin ayrışımı (@prop:wedge-tensor-square) gerekir. @sec:fsi-real-algebra kısmı A6'yı kullanır: @thm:artw-artin-wedderburn, @thm:csa-frobenius ve @thm:csa-skolem-noether. @sec:fsi-square-roots kısmı ayrıca @sec:symr-lattice kısmını kullanır.
