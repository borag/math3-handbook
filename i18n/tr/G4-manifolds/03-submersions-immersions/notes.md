---
title: Notlar
source: content/G4-manifolds/03-submersions-immersions/notes.md
source_hash: "546446da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney'in 1936 tarihli makalesi, bu bölümün kavramlarını haritalarla tanımlanan manifoldlar için kurdu [@whitney1936]. Makale, pürüzsüz bir dönüşümün rankını tanımladı, daldırmaları ve gömmeleri kullandı ve her pürüzsüz $n$-manifoldun $\mathbb{R}^{2n+1}$ içine gömüldüğünü, $\mathbb{R}^{2n}$ içine daldırıldığını ispatladı. İspatlar, @thm:sie-rank-theorem içindeki gibi yerel normal biçimlerdir ve bir birimin ayrışımıyla bir araya getirilir. 1944'te Whitney gömmeler için boyutu $\mathbb{R}^{2n}$'ye [@whitney1944], $n \ge 2$ olduğunda daldırmalar için $\mathbb{R}^{2n-1}$'e indirdi [@whitney1944b]. İkinci makale, @exr:sie-whitney içindeki şemsiyeyi inceler. Şemsiye, bir yüzeyin $\mathbb{R}^3$ içine bir dönüşümünün küçük değişiklikler altında kaybedemeyeceği tek tekil noktadır.

Rank teoreminin kendisi daha eskidir. On dokuzuncu yüzyılda bu, fonksiyonel bağımlılık üzerine bir teoremdi: $n$ fonksiyonun Jacobi matrisinin bir noktanın yakınında rankı $r$ ise, bunlardan $n - r$ tanesi diğer $r$ tanesinin fonksiyonudur. @thm:sie-rank-theorem ispatının 3. adımı bu ifadedir.

Hopf, $S^3 \to S^2$ dönüşümünü 1931'de buldu. Amacı, farklı boyutlu küreler arasındaki bir dönüşümün esaslı olabileceğini, yani sabit bir dönüşüme homotop olmayabileceğini göstermekti [@hopf1931]. Böyle bir dönüşümün değişmezi, iki lifin bağlanma sayısıdır ve @exr:sie-hopf bunu Hopf dönüşümü için hesaplar. Hopf dönüşümü, $S^3$'ü $S^2$ üzerinde çemberlerden oluşan ve çarpım olmayan bir demet yapar: $S^3$, $S^2 \times S^1$ ile difeomorf değildir.

## Buradan nereye

Bölüm 4, Sard teoremini ispatlar: pürüzsüz bir dönüşümün kritik değerleri sıfır ölçümlüdür, bu yüzden hemen her değer regülerdir ve @thm:sie-regular-level-set hemen her seviye kümesine uygulanır. Sonra Whitney gömme teoremini kolay biçimiyle ispatlar: her manifold, bir $\mathbb{R}^N$ içindeki gömülü bir altmanifoldla difeomorftur. Bölüm 6, izdüşümleri batırma olan ve @cor:sie-local-forms içindeki yerel biçime sahip vektör demetlerini kurar. Bölüm 12, @sec:sie-level-sets içindeki matris gruplarının Lie grupları olduğunu gösterir ve $I$ noktasındaki teğet uzayı, yani $O(n)$ için çarpık simetrik matrisleri, Lie cebiri olarak kullanır.

## Başka kitaplar

[@lee2013, Bölüm 4 ve Bölüm 5] bu bölüme en yakın kaynaktır. Rank teoremini aynı yolla ispatlar, gömülü ve daldırılmış altmanifoldları dilim haritalarıyla ele alır ve sekiz şekli ile yoğun doğru örneklerini aynı biçimde verir. [@tu2011, Bölüm 9 ve Bölüm 11] önce regüler seviye kümesi teoremini, ardından rank teoremini ispatlar ve örnek olarak birçok matris grubu kullanır. [@guillemin1974, Bölüm 1] baştan itibaren $\mathbb{R}^N$ içindeki manifoldlarla çalışır, bu yüzden bütün altmanifoldları gömülüdür ve yerel daldırma ve batırma teoremlerine birkaç sayfada ulaşır. Transversallik üzerine olan sonraki bölümü, bu bölümden sonra atılacak iyi bir adımdır.

Mathlib'de `Manifold.IsImmersionAt` ve `Manifold.IsImmersion`, ayrıca `Manifold.IsSubmersionAt` ve `Manifold.IsSubmersion` ile birlikte `Manifold.IsSmoothEmbedding` vardır [@mathlib2026]. Oradaki daldırmalar, diferansiyelin bire bir olmasıyla değil, @cor:sie-local-forms içindeki yerel normal biçimle tanımlanır: dönüşümün bir tümleyenin içerme dönüşümü olduğu haritalar aracılığıyla. Sonlu boyutta iki tanım, @thm:sie-rank-theorem gereğince uyuşur. Ortogonal gruplar `Matrix.orthogonalGroup` ve `Matrix.specialOrthogonalGroup` ile verilir ve kürenin pürüzsüz yapısı, @exr:sie-lean içindeki `contMDiff_coe_sphere` lemmasıyla gelir. Mathlib'de bu yazı yazılırken Hopf dönüşümü yoktur.
