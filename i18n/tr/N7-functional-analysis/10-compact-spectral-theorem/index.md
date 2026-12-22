---
title: "Kompakt öz-eşlenik operatörler için spektral teorem"
source: content/N7-functional-analysis/10-compact-spectral-theorem/index.md
source_hash: "bb04b813"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simetrik bir matrisin özvektörlerden oluşan ortonormal bir tabanı vardır ve matris bu tabanda köşegendir. İki ucundan sabitlenmiş bir telin modları $\sin(n \pi x)$'tir ve telin her biçimi modların bir toplamıdır. @fig:cst-opening içindeki resim ilk dördünü gösteriyor. Bu bölüm, iki olgunun tek bir teorem olduğunu gösterir. Bir Hilbert uzayı üzerindeki kompakt öz-eşlenik bir operatör, özvektörlerden oluşan ortonormal bir sistemde köşegendir ve özdeğerleri $0$'a yakınsar. Telin $K$ operatörü böyle bir operatördür ve özvektörleri modlardır.

::: figure fig:cst-opening {fig=n7-cst-opening width=0.8}
$[0, 1]$ üzerindeki telin ilk dört modu $\sin(n \pi x)$, $n = 1, 2, 3, 4$ için.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kompakt öz-eşlenik operatörler için spektral teoremi ispatlamak;
- özdeğerleri min-max ilkesiyle nitelendirmek ve onları test fonksiyonlarıyla ve Rayleigh-Ritz yöntemiyle sınırlamak;
- kompakt öz-eşlenik bir operatörün fonksiyonlarını, pozitif bir operatörün karekökünü ve kompakt bir operatörün tekil değerlerini tanımlamak;
- $L^2$ üzerindeki Hilbert-Schmidt operatörlerinin, çekirdekleri karesi integrallenebilir olan integral operatörleri olduğunu göstermek;
- bir Mercer çekirdeğini Mercer teoremiyle açmak ve operatörünün izini hesaplamak;
- integral denklemlerini özfonksiyonlarla çözmek ve N4'ün Sturm-Liouville problemleri için açılım teoremini ispatlamak.

## Ön koşullar

A1 ve A2'den matrisler için spektral teoremler (@thm:spectral-real, @thm:spec-complex), Rayleigh bölümü (@thm:rayleigh), karekökler (@thm:spec-square-root) ve Courant-Fischer teoremi (@thm:man-courant-fischer) gerekir. N3'ten kompakt operatörler (@def:asc-compact-operator) ve Dini teoremi (@prop:nsp-dini), N6'dan Fubini teoremi (@thm:fub-fubini) gerekir. Önceki bölümlerden tam ortonormal sistemler (@thm:hilb-parseval), Bölüm 3'ün $V$, $M$ ve $K$ operatörleri (@sec:bop-examples), sayısal değer kümesi (@thm:sptr-self-adjoint, @prop:sptr-numerical-norm) ve spektrumlarıyla birlikte kompakt operatörler (@prop:fred-ideal, @thm:fred-spectrum) gerekir.

Bu bölümde $H$, $\mathbb{K} = \mathbb{R}$ ya da $\mathbb{C}$ üzerinde bir Hilbert uzayıdır ve teoremler ikisi için de geçerlidir. $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır. $L^2[0, 1]$ ve $L^2([0, 1]^2)$ uzaylarında Lebesgue ölçüsü vardır. $V$, $M$ ve $K$ harfleri Bölüm 3'teki anlamlarını korur. Kompakt öz-eşlenik bir operatörün sıfırdan farklı özdeğerleri $\mu_1, \mu_2, \ldots$'dir ve $e_1, e_2, \ldots$ bunlara ait ortonormal özvektörlerdir.
