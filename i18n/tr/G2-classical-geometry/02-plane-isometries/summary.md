---
title: Özet
source: content/G2-classical-geometry/02-plane-isometries/summary.md
source_hash: "3d9fcf20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Düzlemin izometrisi uzaklıkları korur (@def:ipl-isometry). Doğruları doğruların içine götürür (@lem:ipl-lines-to-lines) ve aynı doğru üzerinde olmayan üç noktanın görüntüleriyle belirlenir (@thm:ipl-three-point).
- Bir doğruya göre yansıma, doğrunun iki tarafını birbiriyle değiştirir (@def:ipl-reflection). Her izometri en çok üç yansımanın çarpımıdır, bu yüzden bire bir örtendir (@thm:ipl-three-reflections). Kenarları eşit olan iki üçgeni birbirine götüren tek bir izometri vardır (@cor:ipl-triangles).
- Her izometri, $A$ matrisi $O(2)$ içinde olan bir $x \mapsto Ax + b$ dönüşümüdür (@thm:ipl-affine, @def:ipl-orthogonal-group). $O(2)$'nin elemanları $R_\theta$ dönme matrisleri ve $S_\varphi$ yansıma matrisleridir (@prop:ipl-o2). $E(2)$ Öklid grubu, $\mathbb{R}^2 \rtimes O(2)$ yarı direkt çarpımıdır (@def:ipl-euclidean-group, @prop:ipl-semidirect).
- $\det A = 1$ ise izometri yön koruyandır, $\det A = -1$ ise yön değiştirendir (@def:ipl-direct). Çift sayıda yansımanın çarpımı yön koruyan, tek sayıda yansımanın çarpımı yön değiştiren bir izometridir (@cor:ipl-orientation).
- İki yansıma bir öteleme ya da bir dönme verir (@prop:ipl-two-reflections). Her izometri özdeşlik dönüşümü, öteleme, dönme, yansıma ya da kayan yansımadır (@def:ipl-glide, @thm:ipl-chasles).
- İki dönme bir dönme ya da bir öteleme verir (@prop:ipl-rotation-product). Eşlenik alma, merkezi, aynayı ya da vektörü eşlenik alan dönüşümle taşır (@prop:ipl-conjugation). İzometrilerin sonlu bir grubu devirli ya da dihedral gruptur ve bir noktayı sabit bırakır (@thm:ipl-leonardo).
- Bir benzerlik dönüşümü bütün uzaklıkları bir $k$ oranıyla çarpar ve $x \mapsto kAx + b$ dönüşümüdür (@def:ipl-similarity, @prop:ipl-similarity-form). $k \ne 1$ için tek bir merkezi vardır (@thm:ipl-similarity-fixed-point). Karmaşık sayılarda yön koruyan benzerlikler $z \mapsto az + b$, yön değiştirenler $z \mapsto a\overline{z} + b$ dönüşümleridir (@prop:ipl-complex-form).
- Kesin rasyonel verilerle bir program, bir izometrinin türünü (@alg:ipl-classify) ve onun için en kısa yansıma listesini (@alg:ipl-decompose) bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\tau_{\mathbf{v}}$ | $\mathbf{v}$ vektörü kadar öteleme | @sec:ipl-isometries |
| $\rho_{P, \theta}$ | $P$ noktası etrafında $\theta$ açısı kadar dönme | @sec:ipl-isometries |
| $\sigma_\ell$ | $\ell$ doğrusuna göre yansıma | @sec:ipl-reflections |
| $O(2)$ | $2 \times 2$ matrislerin ortogonal grubu | @sec:ipl-affine |
| $SO(2)$ | $2 \times 2$ matrislerin özel ortogonal grubu | @sec:ipl-affine |
| $E(2)$ | düzlemin Öklid grubu | @sec:ipl-affine |
| $\delta_{C, k}$ | merkezi $C$, oranı $k$ olan homoteti | @sec:ipl-similarities |
