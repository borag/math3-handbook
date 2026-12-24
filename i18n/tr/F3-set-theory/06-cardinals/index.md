---
title: Kardinaller, çarpımların ve birleşimlerin kardinalitesi
source: content/F3-set-theory/06-cardinals/index.md
source_hash: "79175909"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayı ikililerini kare kare sıralayın: önce $(0, 0)$, sonra en büyük bileşeni $1$ olan üç ikili, sonra en büyük bileşeni $2$ olan beş ikili ve böyle devam edin. Her ikiliye bir yer düşer ve her yere bir ikili düşer. Demek ki doğal sayı ikilileri, doğal sayılar kadar çoktur. @fig:crd-opening içindeki resim bu sıralamayı $5 \times 5$ karesi üzerinde gösterir. Aynı sıralama, herhangi bir sonsuz başlangıç ordinalinin ikilileri üzerinde, her sonsuz kardinal $\kappa$ için $\kappa \cdot \kappa = \kappa$ olduğunu ispatlar.

::: figure fig:crd-opening {fig=f3-crd-opening width=0.55}
$5 \times 5$ üzerinde kanonik sıralama. Yol ikilileri sırayla birleştirir ve her ikili kendi yerini taşır. Yol her kareden çıkmadan önce sırayla $1 \times 1$ karesini, sonra $2 \times 2$ karesini, sonra $3 \times 3$ karesini doldurur ve böyle sürer. Bu yüzden $n \times n$ karesi $0$'dan $n^2 - 1$'e kadar olan yerleri içerir.
:::

F1 kümelerin büyüklüklerini karşılaştırdı ama büyüklüğün ne olduğunu söylemedi. Bu bölüm büyüklükleri birer küme yapar. Bir kümenin kardinali, o kümenin büyüklüğündeki en küçük ordinaldir ve kardinaller başlangıç ordinalleridir. Hartogs teoremi her küme için, seçim kullanmadan, onun içine birebir gönderilemeyecek kadar büyük bir ordinal verir. Bununla sonsuz kardinaller tek bir artan liste oluşturur: $\aleph_0 < \aleph_1 < \aleph_2 < \dots$ alefleri. Sonra bölüm kardinallerin toplamını, çarpımını ve kuvvetini tanımlar, sonsuz kardinallerin toplamlarının ve çarpımlarının maksimum olduğunu ispatlar ve analizdeki kümelerin büyüklüklerini hesaplar. Son kısım aynı olguları Lean'de ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hangi ordinallerin kardinal olduğunu söylemek ve iyi sıralı bir kümenin kardinalini bulmak;
- Hartogs teoremini ispatlamak ve $\aleph_\alpha$ alefleri ile $\omega_\alpha$ başlangıç ordinallerini tanımlamak;
- kardinalleri toplamak, çarpmak, kuvvetlerini almak ve bu işlemlerin yasalarını kullanmak;
- her sonsuz kardinal için $\kappa \cdot \kappa = \kappa$ olduğunu ve biri sonsuzsa, ikisi de sıfırdan farklıysa $\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$ olduğunu ispatlamak;
- Cantor'un eşleme fonksiyonunu ve $\omega \times \omega$ kümesinin kanonik sıralamasını @alg:crd-cantor-pairing ve @alg:crd-canonical-order ile hesaplamak;
- kümelerin bir birleşiminin büyüklüğüne sınır koymak ve seçim aksiyomunun nerede devreye girdiğini söylemek;
- $\mathbb{R}$, $\mathbb{R}^n$, $C(\mathbb{R})$ ve $\mathbb{R}^{\mathbb{R}}$ kümelerinin büyüklüklerini bet sayıları olarak bulmak;
- `Cardinal.mul_eq_self`, `Cardinal.power_def` ve `Cardinal.mk_real` Mathlib ifadelerini okumak.

## Ön koşullar

F1, Bölüm 10'dan eşgüçlü kümeleri, Schröder-Bernstein teoremini ve Cantor teoremini bilmeniz gerekir (@def:equinumerous, @thm:schroeder-bernstein, @thm:cantor-power-set). Bölüm 3'ten ordinalleri ve sıra tiplerini (@def:wo-ordinal, @thm:wo-ordinal-type), Bölüm 4'ten sonlu ötesi tümevarımı ve özyinelemeyi bilmeniz gerekir (@thm:tfr-induction, @thm:tfr-recursion). Bölüm 5, bu bölümün kardinal işlemlerle karşılaştırdığı ordinal işlemlerini verir. Kısım 6.8, önceki bölümlerdeki Lean'i kullanır.
