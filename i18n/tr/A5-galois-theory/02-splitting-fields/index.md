---
title: Cebirsel genişlemeler ve parçalanma cisimleri
source: content/A5-galois-theory/02-splitting-fields/index.md
source_hash: "81e1795d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^3 - 2$ polinomunun üç karmaşık kökü vardır: $\theta = \sqrt[3]{2}$ gerçek sayısı ile, $\omega = e^{2\pi i/3}$ olmak üzere, $\omega\theta$ ve $\omega^2\theta$ sayıları (@fig:splf-opening). Her kök, $\mathbb{Q}$ üzerinde 3. dereceden bir cisim üretir. Üç cisim izomorftur, çünkü her biri $\mathbb{Q}[x]/(x^3 - 2)$ halkasının bir kopyasıdır. Yine de her biri yalnız bir kök içerir ve öbür ikisini içermez. Üç kökü de içeren en küçük cisim ne kadar büyüktür?

::: figure fig:splf-opening {fig=a5-splf-opening width=0.95}
$x^3 - 2$ polinomunun üç kökü karmaşık düzlemde, $\theta = \sqrt[3]{2}$ ile. Her kök $\mathbb{Q}$ üzerinde 3. dereceden bir cisim üretir: $\mathbb{Q}(\theta)$, $\mathbb{R}$ içinde yer alır; $\mathbb{Q}(\omega\theta)$ ve $\mathbb{Q}(\omega^2\theta)$ ise yer almaz. Üç cismin her biri yalnız bir kök içerir. Üçünü birden içeren en küçük cisim 6. dereceden $\mathbb{Q}(\theta, \omega)$ cismidir.
:::

Cevap 6. dereceden $\mathbb{Q}(\theta, \omega)$ cismidir. Bu bölüm her polinom için böyle cisimler kurar. $f$ polinomunun $K$ üzerindeki bir parçalanma cismi, $K$ üzerinde $f$'nin bütün kökleriyle üretilen bir cisimdir. Bölüm 1'deki Kronecker kurulumunu her kök için bir kez tekrarlamak, bir parçalanma cisminin var olduğunu gösterir. İzomorfizmaların genişletilmesi üzerine bir teorem, parçalanma cisminin izomorfizma farkıyla tek olduğunu gösterir. Aynı teorem, parçalanma cisminin $K$'yi sabit bırakan otomorfizmalarını sayar. Bu otomorfizmalar kökleri permüte eder; $x^3 - 2$ için bunlar, üç küpkökün altı permütasyonunun hepsidir. Bu otomorfizma grupları, cildin geri kalanının konusudur.

Son kısım, teorinin en eski aracına döner. Kökler permüte edildiğinde değişmeyen, köklerle yazılmış bir ifade, katsayıların bir polinomudur. Bu, simetrik polinomlar üzerine temel teoremdir. Bu teoremle köklerin kuvvet toplamlarını Newton özdeşlikleriyle hesaplarız. Ayrıca $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ içinde hiç doğrusal cebir kullanmadan, $\mathbb{Q}$ üzerinde kökü $\sqrt 2 + \sqrt[3]{3}$ olan bir polinomu bir resültant olarak buluruz. Bir Go paketi simetrik polinomları temel simetrik polinomlarla yazar ve resültantları kesin rasyonel sayılarla hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Q}$ ya da bir sonlu cisim üzerinde bir polinomun parçalanma cismini bulmak ve derecesini hesaplamak;
- bir cisim izomorfizmasını basit bir genişlemeye ve bir parçalanma cismine genişletmek ve genişlemeleri saymak;
- küçük bir parçalanma cisminin otomorfizmalarını, $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $\mathbb{Q}(\sqrt[3]{2}, \omega)$ örneklerindeki gibi, köklerin permütasyonları olarak listelemek;
- bir simetrik polinomu temel simetrik polinomlarla yazmak ve köklerin kuvvet toplamlarını Newton özdeşlikleriyle hesaplamak;
- bir resültant hesaplamak ve onunla kökü $\alpha + \beta$ olan bir polinom bulmak.

## Ön koşullar

Bölüm 1'den [[field-extension|cisim genişlemelerini]], bir cebirsel elemanın [[algebraic-degree|derecesini]] ve [[element-minimal-polynomial|minimal polinomunu]], ayrıca $K(\alpha) \cong K[x]/(m_\alpha)$ yapısını bilmeniz gerekir. A4'ten [[adjoined-root|eklenen kökü]] (Bölüm 2), [[ring-isomorphism|halka izomorfizmalarını]] ve [[multivariate-polynomial-ring|çok değişkenli polinomları]] (Bölüm 5) bilmeniz gerekir. A3'ten [[symmetric-group|simetrik grubu]], [[klein-four-group|Klein dörtlü grubunu]] ve [[automorphism|otomorfizmaları]] bilmeniz gerekir. A1'den [[determinant|determinantları]] bilmeniz gerekir. S15'ten [[vieta-formulas|Vieta formüllerini]] ve ikinci dereceden bir denklemin iki kökündeki [[symmetric-expression|simetrik ifadeleri]] bilmeniz gerekir.
