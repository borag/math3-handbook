---
title: "Hopf-Rinow teoremi"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/index.md
source_hash: "4d5ee7a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemden orijini çıkarın ve $(-1, 0)$'dan $(1, 0)$'a yürüyün. $2$ uzunluğuna istediğiniz kadar yaklaşabilirsiniz, ama hiçbir yolun uzunluğu $2$ değildir. @fig:hori-opening bazı yolları gösteriyor. Düzlemin tamamında, bir küre üzerinde ve bir düz simit üzerinde ise herhangi iki nokta arasında bir en kısa yol vardır.

::: figure fig:hori-opening {fig=g8-hori-opening width=0.85}
Orijini çıkarılmış düzlemde $p = (-1, 0)$'dan $q = (1, 0)$'a dört eğri. Bunlar $h = 1$, $0.5$, $0.25$ ve $0.1$ için $(0, h)$'den geçer ve uzunlukları $2.828$, $2.236$, $2.062$ ve $2.010$'dur. Uzunlukların infimumu $2$'dir, ama uzunluğu $2$ olan doğru parçası eksik noktadan geçer.
:::

Delinmiş düzlemin kusuru nedir? Bazı jeodezikler sonlu bir süre sonra durur. Bazı Cauchy dizilerinin limiti yoktur. Bazı kapalı ve sınırlı kümeler kompakt değildir. Hopf ve Rinow teoremi, bu üç kusurun tek bir kusur olduğunu söyler. Bu kusur yoksa bağlantılı bir manifoldun herhangi iki noktası arasında bir en kısa jeodezik vardır.

Kısım 6.1 ve 6.2 örneği ve tanımı verir, Kısım 6.3 teoremi ispatlar. Kısım 6.4 hangi manifoldların tam olduğunu gösterir ve bir metriği bir çarpanla tam yapar. Kısım 6.5 teoremin metrik uzaylar için bir biçimini ispatlar. Öbür kısımlar teoremi kullanır: örtüler için (6.6), ışınlar ve kapalı jeodezikler için (6.7) ve uzaklıkları koruyan dönüşümler için (6.8). Sonunda bir program en kısa ilmekleri bulur (6.9).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Riemann manifoldunun tam olup olmadığına karar vermek;
- Hopf ve Rinow teoremini Gauss lemmasından ispatlamak;
- her konform sınıfta bir tam metrik ve bir sınırlı metrik bulmak;
- teoremi uzunluk uzayları için orta noktalarla ispatlamak;
- tam bir manifolddan bağlantılı bir manifolda giden bir yerel izometrinin bir örtü dönüşümü olduğunu ispatlamak;
- ışınları ve, en kısa ilmekler olarak, kapalı jeodezikleri bulmak;
- örten olan ve uzaklıkları koruyan bir dönüşümün bir izometri olduğunu ispatlamak;
- bir ilmeği bir programla kısaltmak ve sonucun neyi ispatladığını söylemek.

## Ön koşullar

Bu kitabın Bölüm 3'ü: [[riemannian-exponential-map|üstel dönüşüm]], Gauss lemması, kısa jeodezikler ve düzgün normal komşuluklar. Bölüm 1: uzaklık, bölüm uzayları ve sol değişmez metrikler. G4'ten: birimin ayrışımları ve kompakt bir manifoldun $\mathbb{R}^N$'ye gömülmesi. G5'ten: örtüler ve yolların yükseltilmesi. G1'den: kompakt metrik uzaylar ve Ascoli teoremi.
