---
title: "Riemann metrikleri"
source: content/G8-riemannian-geometry/01-riemannian-metrics/index.md
source_hash: "de0bb077"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kare alın ve karşılıklı kenarlarını yapıştırın. Sonuç, her noktanın yakınında düzlemin geometrisini taşıyan bir simittir: üzerindeki küçük bir üçgenin açı toplamı $\pi$'dir. Bir halkanın yüzeyi de bir simittir, ama onun $K$ Gauss eğriliği pozitif ve negatif değerler alır (@fig:rmet-opening). İkisi difeomorftur, ama aralarındaki hiçbir dönüşüm bütün uzunlukları korumaz. Demek ki uzunluklar, pürüzsüz bir manifold üzerinde ek bir yapıdır: bir Riemann metriği.

::: figure fig:rmet-opening {fig=g8-rmet-opening width=0.95}
Simit üzerinde iki metrik. (a) Yarıçapları $2$ ve $0.8$ olan dönel yüzey. Eğriliği, dış çember üzerindeki $K = 0.4464$'ten iç çember üzerindeki $K = -1.0417$'ye gider. (b) Kenarı $2\pi$ olan ve karşılıklı kenarları yapıştırılmış kare; her noktada $K = 0$'dır. Üzerindeki kapalı çizginin eğimi $2$'dir.
:::

G4, Riemann metriklerini, bir eğrinin uzunluğunu ve iki noktanın uzaklığını tanımladı. Bu bölüm, cildin örneklerini çarpımlarla, bükülmüş çarpımlarla ve izometri gruplarına göre bölüm uzaylarıyla kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir metriği bir haritada ve bir ortonormal çatıda yazmak;
- bir $dr^2 + f(r)^2 d\theta^2$ dönel metriğinin $r = 0$'da pürüzsüz olup olmadığına karar vermek;
- bir metriği, lifleri izometrilerin yörüngeleri olan bir batırma boyunca aşağıya taşımak;
- projektif uzaylar, mercek uzayları ve simitler üzerine metrikler koymak ve iki düz simidin ne zaman izometrik olduğuna karar vermek;
- hiperbolik uzayın üç modeli arasında geçiş yapmak;
- homojen ve izotrop manifoldları tanımak ve kompakt bir Lie grubu üzerinde iki yanlı değişmez bir metrik kurmak;
- yönlendirme olmadan hacimleri, bir ızgara üzerinde de uzaklıkları hesaplamak.

## Ön koşullar

G4'ten Riemann metrikleri, uzunluklar, uzaklıklar ve izometriler (@def:tlie-riemannian-metric, @def:tlie-length, @def:tlie-riemannian-distance, @def:tlie-isometry), batırmalar (@def:sie-submersion), formların integrali (@def:stk-integral) ve etkileriyle birlikte Lie grupları (@def:lgp-lie-group, @def:lgp-smooth-action) gerekir. G5'ten örtü dönüşümleri ve onları veren etkiler (@def:covr-covering, @def:covr-action) gerekir. G3'ten Gauss eğriliği ve hiperbolik düzlem (@thm:egr-theorema-egregium, @def:ccs-hyperbolic-plane) gerekir.

Başka bir şey söylemedikçe, bu ciltte $M$, sınırı olmayan, $n \ge 1$ boyutlu, bağlantılı pürüzsüz bir manifold, $g$ ise onun üzerinde bir Riemann metriğidir. $\langle X, Y \rangle = g(X, Y)$ ve $|X| = \sqrt{\langle X, X \rangle}$ yazarız. $\mathbb{R}^{n+1}$ içinde $0$ merkezli, $r$ yarıçaplı küre, indüklenmiş metriğiyle birlikte $S^n(r)$'dir ve $S^n = S^n(1)$'dir. $F$'nin $p$'deki diferansiyeli $dF_p$'dir; nokta belliyse $dF$ yazarız.
