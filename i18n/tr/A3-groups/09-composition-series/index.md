---
title: Bileşim serileri ve Jordan-Hölder teoremi
source: content/A3-groups/09-composition-series/index.md
source_hash: "dea3bc38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}/60$ grubunun alt grupları 60'ın her böleni için bir alt grup olmak üzere bir kafes oluşturur ve @fig:jh-opening bu kafesi çizer. En üstten $\{0\}$'a kadar inin ve her adımda asal indeksli bir alt gruba geçin. Bir yürüyüş mertebeyi sırayla $2, 2, 3, 5$ ile böler, bir başkası $5, 3, 2, 2$ ile böler. Her adımın bölüm grubu asal mertebelidir ve her yürüyüş, bir sırayla, aynı dört bölüm grubuyla karşılaşır: $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$.

::: figure fig:jh-opening {fig=a3-jh-opening width=0.9}
$\mathbb{Z}/60$ grubunun alt gruplarının kafesi. Alt gruplar mertebeleriyle etiketlenmiştir ve asal indeksli her adım için bir çizgi vardır. İki bileşim serisi kalın çizilmiştir: sağda $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$ çarpanları, solda $\mathbb{Z}/5, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$ çarpanları vardır.
:::

Bu bölüm aynı işi her sonlu grup için yapar. Bir sayı asallara ayrıldığı gibi, bir bileşim serisi bir grubu basit parçalara, yani bileşim çarpanlarına ayırır. Jordan-Hölder teoremi, parçaların, ayırmanın nasıl yapıldığına bağlı olmadığını söyler. Teoremi iki kez ispatlarız: önce mertebe üzerinden tümevarımla, sonra her grupta çalışan Zassenhaus lemması ve Schreier inceltme teoremiyle. Sonra önceki bölümlerdeki grupların parçalarını buluruz ve sonlu basit grupların bütün sonlu grupların parçaları olduğunu görürüz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir alt grup zincirinin alt normal seri mi yoksa bileşim serisi mi olduğuna karar vermek ve çarpanlarını bulmak;
- sonlu bir grubun bileşim serisini, maksimal normal alt gruplarından elle ya da bir programla bulmak;
- Jordan-Hölder teoremini ifade etmek ve ispatlamak, iki grubun izomorf olmadığını göstermek için kullanmak;
- Zassenhaus lemmasını ve Schreier inceltme teoremini ispatlamak ve iki seri için Schreier yapısını uygulamak;
- devirli, dihedral, simetrik ve alterne grupların, $p$-gruplarının ve direkt çarpımların bileşim çarpanlarını bulmak;
- sonlu basit grupların neden bütün sonlu grupların yapı taşları olduğunu açıklamak.

## Ön koşullar

F1'den asal çarpanlara ayırmanın tekliğini (@thm:fundamental-theorem-arithmetic) bilmeniz gerekir. Bölüm 2-6'dan Lagrange teoremini (@thm:cos-lagrange), ikinci ve üçüncü izomorfizma teoremlerini (@thm:hom-second-isomorphism, @thm:hom-third-isomorphism) ve karşılık teoremini (@thm:hom-correspondence) bilmeniz gerekir. Ayrıca [[simple-group|basit gruplar]] (@def:alt-simple-group), $n \geq 5$ için $A_n$'nin basitliği (@thm:alt-an-simple) ve bir $p$-grubunun merkezi (@prop:act-p-group-center) gerekir.
