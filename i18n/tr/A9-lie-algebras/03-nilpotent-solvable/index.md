---
title: "Nilpotent ve çözülebilir cebirler, Engel ve Lie teoremleri"
source: content/A9-lie-algebras/03-nilpotent-solvable/index.md
source_hash: "5de6f8ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki üst üçgen $3 \times 3$ matrisin parantezinin köşegeninde sıfırlar vardır. Sonraki parantezler sıfırdan farklı elemanları yukarı iter ve üç adımda $0$'a ulaşılır (@fig:nsol-opening). Bu bölüm bu deseni iki tanıma dönüştürür ve desenin her zaman üçgen matrislerden gelip gelmediğini sorar.

::: figure fig:nsol-opening {fig=a9-nsol-opening width=0.95}
$\mathfrak{b}_3$'ün ve türetilmiş serisinin terimlerinin biçimleri. Gölgeli hücreler, sıfırdan farklı olabilen elemanlardır. $\mathfrak{b}_3$ için $6$ hücre, $[\mathfrak{b}_3, \mathfrak{b}_3]$ için köşegenin yukarısındaki $3$ hücre, sonraki terim için köşedeki hücre vardır, sonda ise hiç hücre yoktur.
:::

Engel teoremi, nilpotent matrislerden oluşan bir Lie cebirinin uygun bir tabanda kesin üst üçgen olduğunu söyler. Lie teoremi, $\mathbb{C}$ üzerinde, matrislerden oluşan çözülebilir bir Lie cebirinin uygun bir tabanda üst üçgen olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- matrislerden oluşan bir Lie cebirinin türetilmiş serisini ve alt merkezî serisini hesaplamak ve cebirin çözülebilir ya da nilpotent olup olmadığına karar vermek;
- çözülebilir Lie cebirlerinin alt cebirler, bölüm cebirleri ve genişlemeler altında kapalı olduğunu ve sonlu boyutlu bir Lie cebirinin bir radikali olduğunu ispatlamak;
- Engel teoremini ispatlamak ve onu, nilpotent matrislerden oluşan bir Lie cebirinin bir tabanda kesin üst üçgen olduğunu göstermek için kullanmak;
- $\mathbb{C}$ üzerinde Lie teoremini değişmezlik lemmasıyla ispatlamak ve çözülebilir bir cebirin bir ortak özvektörünü ispatın adımlarıyla bulmak;
- Lie teoreminin karakteristik $p$ iken ve $\mathbb{R}$ üzerinde nerede geçersiz olduğunu gösteren örnekleri vermek;
- $\mathbb{C}$ üzerindeki $3$ boyutlu Lie cebirlerini türetilmiş cebirin boyutuna göre listelemek;
- $L/\operatorname{Rad} L$'nin yarı basit olduğunu ve yarı basit bir Lie cebirinin sıfırdan farklı değişmeli ideali olmadığını ispatlamak.

## Ön koşullar

Bölüm 1'den idealler, bölüm cebirleri ve homomorfizmalar, $Z(L)$ merkezi, $[L, L]$ türetilmiş cebiri, $\operatorname{ad} x$ dönüşümü ve modüller gerekir. $\mathfrak{gl}(V)$, $\mathfrak{sl}_2$, $\mathfrak{b}_n$ ve $\mathfrak{n}_n$ cebirleri, $2$ boyutlu Lie cebirleri ve $\mathfrak{sl}_2$'nin basit olması da gerekir. A3, Bölüm 10'dan [[derived-series|türetilmiş seri]], [[solvable-group|çözülebilir gruplar]], [[lower-central-series|alt merkezî seri]] ve [[nilpotent-group|nilpotent gruplar]] gerekir. A2'den [[flag|bayraklar]], [[invariant-subspace|değişmez alt uzaylar]] ve [[triangularizable|üçgenleştirilebilir operatörler]] (Bölüm 4), [[quotient-space|bölüm uzayları]] (Bölüm 2) ve [[nilpotent-operator|nilpotent operatörler]] (Bölüm 5) gerekir. A1'den [[eigenvector|özvektörler]] ve [[trace|iz]] gerekir.
