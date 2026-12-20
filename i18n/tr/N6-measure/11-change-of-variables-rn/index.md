---
title: $\mathbb{R}^n$ içinde değişken değiştirme
source: content/N6-measure/11-change-of-variables-rn/index.md
source_hash: "d9132b83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\varphi(x, y) = (x^2 - y^2, 2xy)$ dönüşümünü alın. Bu dönüşüm $x + iy$ karmaşık sayısının karesini alır. $Q = [0.5, 1.5] \times [0, 1]$ karesinin ızgarasını eğri hücrelere büker. Bu hücreler @fig:cvar-opening içinde çizilmiştir. Her küçük hücre, neredeyse paralelkenar olan bir bölgeye gider. Bu paralelkenarı $D\varphi$ türevi verir ve alanı, hücrenin alanının $|\det D\varphi|$ katıdır. Bu alanları toplayın: $\varphi(Q)$ kümesinin alanı $\int_Q |\det D\varphi| \, dm = \int_Q 4(x^2 + y^2) \, dm = \frac{17}{3}$ olur.

::: figure fig:cvar-opening {fig=n6-cvar-opening width=0.95}
Solda: $5 \times 5$ ızgaralı $Q$ karesi ve boyalı küçük $S = [1.1, 1.3] \times [0.6, 0.8]$ karesi. Sağda: ızgara doğrularının $\varphi$ altındaki görüntüleri ve boyalı $\varphi(S)$. Kesikli paralelkenar, $S$ karesinin, merkezindeki türev altındaki görüntüsüdür. Bu paralelkenarın $0.309$ olan alanı, $\varphi(S)$ kümesinin $0.310$ olan alanına yakındır.
:::

N2, bu kuralı Jordan ölçülebilir kümeler üzerindeki sürekli fonksiyonlar için ispatladı (@thm:change-of-variables). Bu bölüm kuralı her integrallenebilir fonksiyon için ispatlar. Bunun için Bölüm 3'teki ölçüyü ve Bölüm 10'daki türev teoremini kullanır. Doğrusal dönüşümlerle ve $|\det T|$ çarpanıyla başlarız (@sec:cvar-linear). Sonra küçük bir küpü, bir $C^1$ dönüşüm altındaki görüntüsüyle karşılaştırırız ve bu tür dönüşümlerin sıfır ölçülü kümeleri sıfır ölçülü kümelere taşıdığını gösteririz (@sec:cvar-cubes). Değişken değiştirme teoremi, $E \mapsto m(\varphi(E))$ ölçüsünün türevini alarak çıkar (@sec:cvar-theorem). Kutupsal koordinatlar küre üzerindeki ölçüyü verir (@sec:cvar-polar). Bu ölçüyle kürenin alanını buluruz ve yüksek boyutta bir Gauss vektörünün nerede bulunduğunu görürüz (@sec:cvar-gaussian). Son olarak, dönüştürülmüş bir rastgele vektörün yoğunluğunu buluruz (@sec:cvar-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $T$ doğrusal dönüşümü ve bir $E$ ölçülebilir kümesi için $m(T(E)) = |\det T| \, m(E)$ eşitliğini ispatlamak;
- küçük bir küpün görüntüsünün ölçüsünü sınırlamak ve Lipschitz dönüşümlerinin sıfır ölçülü kümeleri sıfır ölçülü kümelere taşıdığını ispatlamak;
- bir $C^1$ difeomorfizma ve her integrallenebilir fonksiyon için değişken değiştirme formülünü ispatlamak;
- $\mathbb{R}^n$ içinde kutupsal koordinatlarda integral almak ve $|x|^{-a}$ fonksiyonunun ne zaman integrallenebilir olduğuna karar vermek;
- $\int e^{-|x|^2} \, dm$ integralini ve birim kürenin alanını her boyutta hesaplamak;
- yoğunluğu olan bir $X$ rastgele vektörü için $\varphi(X)$ vektörünün yoğunluğunu bulmak.

## Ön koşullar

N2'den türevi, $C^1$ dönüşümleri, ortalama değer eşitsizliğini, difeomorfizmaları, Jacobi determinantını ve ters fonksiyon teoremini bilmeniz gerekir (@def:class-c1-rn, @thm:mean-value-inequality, @def:diffeomorphism, @def:jacobian-determinant, @thm:inverse-function). A1'den elemanter matrisleri ve determinantlar için çarpım kuralını bilmeniz gerekir (@thm:invertible-elementary, @thm:det-product). Bölüm 2'den dyadik kutuları ve ölçülerin tekliğini bilmeniz gerekir (@prop:salg-dyadic, @prop:salg-sigma-finite-uniqueness). Bölüm 4, 5 ve 6'dan görüntü ölçülerini, görüntü ölçüleri ve ötelemeler için integralleri ve monoton yakınsaklık teoremini bilmeniz gerekir (@def:mfn-image, @prop:lint-translation, @thm:mct-monotone). Bölüm 3 ve 7'den $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsünü ve Tonelli teoremini bilmeniz gerekir (@thm:omeas-translation-unique, @prop:omeas-dilation, @thm:fub-tonelli). Bölüm 9 ve 10'dan Radon-Nikodym teoremini ve iyi biçimde büzülen kümeler üzerindeki ortalamaları bilmeniz gerekir (@thm:radn-radon-nikodym, @prop:ldiff-nicely).
