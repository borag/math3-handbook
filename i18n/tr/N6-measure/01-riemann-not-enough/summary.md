---
title: Özet
source: content/N6-measure/01-riemann-not-enough/summary.md
source_hash: "4a1582f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Riemann integrali limitleri kaybeder. Monoton limitler (@thm:riem-limit-not-integrable), $d_1$-Cauchy dizileri (@thm:riem-not-complete) ve sınırlı türevler (@rem:riem-volterra) Riemann integraline sahip olmayabilir.
- Sayılabilir kümeler sıfır ölçülüdür (@prop:riem-rationals-null, @alg:riem-rationals). N3'teki Riesz integrali limitlerin integralini alır, ama kümelere bir büyüklük vermez ve yalnızca aralıklar üzerinde çalışır.
- Lebesgue toplamları görüntü kümesini dilimler: $\sum y_{k-1} |E_k|$, burada $E_k = \{y_{k-1} \le f < y_k\}$ (@def:riem-lebesgue-sum, @alg:riem-lebesgue-sum). Bu toplamlar bir basamak fonksiyonunun integralini iki yandan sıkıştırır (@prop:riem-slicing-step) ve levhalar hâlinde yeniden düzenlenir (@eq:riem-layer-cake).
- Sürekli bir $f$ için $\{f > t\}$ kümeleri açık aralıkların sayılabilir birleşimleridir (@prop:riem-level-sets-open). Limitler için bu kümeler $\mathbb{Q} \cap [0, 1]$ kadar kötü olabilir (@eq:riem-union-of-slices).
- Bir uzunluk, aralıklar üzerindeki uzunluğu genişletmeli, öteleme altında değişmez olmalı ve sayılabilir toplamsal olmalıdır (@def:riem-translation-invariant). Bu kurallar sayılabilir kümeleri sıfır ölçülü yapar ve uzunlukları artan birleşimler boyunca sürekli kılar (@prop:riem-wish-consequences).
- Bir Vitali kümesi (@def:riem-vitali-set), hiçbir uzunluğun bu üç kuralı bütün alt kümeler üzerinde sağlayamayacağını gösterir (@thm:riem-vitali).
- Serbest grup (@def:riem-paradoxical) ve Banach ile Tarski'ye göre $\mathbb{R}^3$ içindeki yuvar (@thm:riem-banach-tarski) gibi paradoksal kümelerin sonlu toplamsal ve değişmez bir büyüklüğü yoktur (@prop:riem-paradox-no-measure, @cor:riem-no-volume-on-all-sets).
- Cilt yalnızca bir $\sigma$-cebirin kümelerini ölçer ve ana çizgisi Lebesgue'in türev alma teoremiyle son bulur (@rem:riem-milestone).
