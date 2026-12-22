---
title: "Killing formu ve Cartan ölçütleri"
source: content/A9-lie-algebras/04-killing-form/index.md
source_hash: "633f4e0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $L$ Lie cebirinin her $x$ elemanı $L$ üzerinde $\operatorname{ad} x$ doğrusal dönüşümüyle etki eder. İki eleman için $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ sayısı, $L$ üzerinde simetrik bir çift doğrusal form tanımlar. Onu bir parantez tablosundan hesaplayabiliriz (@fig:kill-opening).

::: figure fig:kill-opening {fig=a9-kill-opening width=0.55}
$\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ formunun $\mathfrak{sl}_2$ üzerinde $e$, $h$, $f$ tabanındaki matrisi. Sıfırdan farklı üç elemanı gölgelidir. Determinant $-128$'dir.
:::

Cartan, bu tek formun karakteristik $0$'da iki soruyu karara bağladığını gösterdi. Form, $L$'nin çözülebilir olup olmadığını ve $L$'nin yarı basit olup olmadığını söyler. Yarı basit cebirler o zaman basit ideallere ayrılır ve bütün türetmeleri iç türetmedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lie cebirinin Killing formunu parantezlerinden hesaplamak ve formun radikalini, $\mathbb{R}$ üzerinde de imzasını bulmak;
- bir iz formunun değişmez olduğunu ve bir idealin ortogonal uzayının bir ideal olduğunu ispatlamak;
- $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$'nin Killing formlarını $z \mapsto azb$'nin izinden çıkarmak;
- çözülebilirlik ve yarı basitlik için Cartan ölçütlerini iz lemmasından ispatlamak;
- yarı basit bir Lie cebirini basit ideallerine ayırmak ve bütün ideallerini listelemek;
- yarı basit bir Lie cebirinin her türetmesinin iç türetme olduğunu ispatlamak;
- iki gerçek Lie cebirinin izomorf olmadığını göstermek için imzayı kullanmak.

## Ön koşullar

Bölüm 1'den idealler, $Z(L)$ merkezi, $[L, L]$ türetilmiş cebiri, basit Lie cebirleri, modüller ve türetmeler gerekir. $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$ cebirleri de gerekir. Bölüm 3'ten [[solvable-lie-algebra|çözülebilir Lie cebirleri]], [[engel-theorem|Engel teoremi]], [[lie-theorem-solvable|Lie teoremi]] ve [[semisimple-lie-algebra|yarı basit Lie cebirleri]] gerekir. A2'den [[bilinear-form|çift doğrusal formlar]], [[nondegenerate-form|dejenere olmayan formlar]] ve [[signature|imza]] (Bölüm 10), karmaşıklaştırmalar (Bölüm 11) ve Jordan-Chevalley ayrışımı (Bölüm 5) gerekir.

## Gösterim kuralları

Bu bölümdeki her Lie cebiri ve her modül sonlu boyutludur. Kısım 4.4'ten başlayarak $k$, $\mathbb{Q}$, $\mathbb{R}$ ya da $\mathbb{C}$ gibi, $\mathbb{C}$'nin bir alt cismidir. Aynı teoremler, $\mathbb{C}$'nin yerinde bir cebirsel kapanış olmak üzere, karakteristiği $0$ olan her cisim üzerinde geçerlidir. Kısım 4.1-4.3'te cismi her seferinde belirtiriz.
