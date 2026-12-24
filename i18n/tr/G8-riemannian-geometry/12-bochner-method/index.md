---
title: "Bochner yöntemi: harmonik formlar ve Killing alanları"
source: content/G8-riemannian-geometry/12-bochner-method/index.md
source_hash: "690e6d68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir, dolayısıyla birim kürenin eğriliği $+1$'dir. Düz simit üzerinde $dx$ formu kapalıdır ve her noktada uzunluğu $1$'dir. Cinsi $2$ olan bir yüzey üzerinde ise, her metrikte, her $1$-formun bir sıfırı vardır (@fig:boch-opening).

::: figure fig:boch-opening {fig=g8-boch-opening width=1.0}
Harmonik $\omega$ $1$-formlarının seviye çizgileri: bir çizginin her $v$ teğet vektörü için $\omega(v) = 0$'dır. (a) Düz simit üzerinde $2 \, dx + dy$ formu. Karenin karşıt kenarları yapıştırılmıştır. (b) $\mathbb{R}^3$'te cinsi $2$ olan bir yüzeyin yukarıdan görünüşü. Alt yarı, ayna görüntüsüdür. Kesişme noktasının yakınında çizgiler bir eyer oluşturur: orada $\omega = 0$'dır. İkinci sıfır onun altındadır.
:::

Harmonik formlar, sınıflarının en kısa kapalı formlarıdır. Bochner yöntemi onların uzunluğunun ikinci türevini hesaplar. Sonuç Ricci eğriliğini içerir. Kompakt bir manifold üzerinde $\operatorname{Ric} \ge 0$ ise her harmonik $1$-formun uzunluğu sabittir ve bunlardan en çok $n$ tanesi bağımsızdır. Demek ki eğrilik, topolojiye ait olan birinci Betti sayısını sınırlar. Aynı yöntem $\operatorname{Ric} \le 0$ için Killing alanlarını ele alır ve Laplace operatörünün birinci özdeğeri için bir alt sınır verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\delta\omega$ ve $\Delta_H\omega$'yı hesaplamak ve bir formun harmonik olup olmadığına karar vermek;
- kapalı formların bir sınıfının en çok bir harmonik formu olduğunu ve bunun en kısa form olduğunu ispatlamak;
- Weitzenböck formülünü ve Bochner formülünü türetmek;
- $\operatorname{Ric} \ge 0$ için $b_1$'i sınırlamak ve bu sınırı kullanarak böyle metrikleri dışlamak;
- $\operatorname{Ric} < 0$ olan kompakt bir manifoldun izometri grubunun sonlu olduğunu göstermek;
- Lichnerowicz kestirimini ve eşitlik durumunu ispatlamak;
- birinci özdeğerleri ve harmonik formları bir programla hesaplamak.

## Ön koşullar

Bölüm 2: diverjans (@prop:lcc-divergence), [[riemannian-hessian|Hesse formu]] ve Killing denklemi (@prop:lcc-killing). Bölüm 4: [[ricci-curvature|Ricci eğriliği]] ve [[curvature-operator|eğrilik operatörü]]. Bölüm 5: [[jacobi-field|Jacobi alanları]]. Bölüm 6: izometri grubu (@prop:hori-isometry-compact). Bölüm 10: Killing-Hopf teoremi (@thm:scc-killing-hopf). G4: [[exterior-derivative-on-manifold|dış türev]] ve [[de-rham-cohomology|de Rham kohomolojisi]]. A2: [[hodge-star|Hodge yıldızı]].
