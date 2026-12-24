---
title: Özet
source: content/G9-differential-topology/02-transversality/summary.md
source_hash: "c177f592"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $f$ ve $\partial f$, $Z$'ye transversal ise $f^{-1}(Z)$ sınırı olan bir altmanifolddur, koboyutu $Z$'nin koboyutudur ve sınırı $\partial X$ içinde kalır. Transversal bir ailenin hemen her üyesi transversaldir (@thm:trnv-preimage-boundary, @thm:trnv-parametric).
- $\mathbb{R}^K$'nin bir altmanifoldunun, üzerinde pürüzsüz bir retraksiyon bulunan bir komşuluğu vardır. Bu yüzden sürekli dönüşümler, kendilerine yakın pürüzsüz dönüşümlere, pürüzsüz oldukları kapalı bir kümeye göre homotoptur (@lem:trnv-retraction, @thm:trnv-whitney-approximation, @cor:trnv-smooth-homotopy).
- Her pürüzsüz dönüşüm, kendisine yakın transversal bir dönüşüme homotoptur. Homotopi, dönüşümün zaten iyi olduğu kapalı bir kümenin yakınında sabit olabilir (@thm:trnv-homotopy, @thm:trnv-extension).
- Bir altmanifold kapalı bir alt küme olsun. Koboyutu en az 2 ise bağlantılı bir manifoldun bağlantılılığını bozmaz, en az 3 ise temel grubu değiştirmez (@prop:trnv-complement).
- Boyut en az 5 iken kompakt bir yüzeyin bir dönüşümü, sınırın yakınında dönüşüm sabit tutularak bir gömmeye çevrilebilir (@prop:trnv-discs).
- Kompakt bir manifold üzerinde daldırmalar, batırmalar, gömmeler, difeomorfizmalar ve kapalı bir $Z$'ye transversal olan dönüşümler $C^1$ topolojisinde açık kümelerdir (@thm:trnv-stability). $Z$'nin koboyutu $\dim M$ ise $Z$'nin ters görüntülerinin sayısı, transversal dönüşümlerden oluşan bir homotopi boyunca aynı kalır (@cor:trnv-constant-count).
- Küçük bir değişiklik, bir dönüşümün $r$-jetini $J^r(M, N)$'nin sayılabilir çoklukta altmanifolduna transversal yapar (@thm:trnv-jet).
- Rankı $i$ olan matrislerin koboyutu $(m - i)(n - i)$'dir. Bu yüzden $n \geq 2m$ olan dönüşümler genel olarak daldırmadır, fonksiyonların yalnızca Hesse matrisi tersinir olan kritik noktaları vardır ve yüzeyler arası dönüşümlerin katlanmaları ve sivri noktaları vardır (@prop:trnv-rank, @cor:trnv-generic, @def:trnv-fold-cusp).
- Aralık aritmetiği, iki eğrinin ve onlara yakın bütün eğri çiftlerinin kesişme sayısını sertifikalar (@alg:trnv-crossings, @alg:trnv-certificate).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f \pitchfork Z$ | $f$ dönüşümü $Z$ altmanifolduna transversaldir | @sec:trnv-opening |
| $\partial f$ | $f$'nin, tanım kümesinin sınırına kısıtlaması | @sec:trnv-opening |
| $\nu_Z$ | $Z$'nin bir manifold içindeki normal demeti | @sec:trnv-approximation |
| $D_c\nu_Z$ | uzunluğu $c$'den küçük olan normal vektörler | @sec:trnv-approximation |
| $d_r(f, g)$ | iki dönüşümün, mertebesi en çok $r$ olan türevleriyle birlikte uzaklığı | @sec:trnv-stability |
| $J^r(M, N)$ | $M$'den $N$'ye dönüşümlerin $r$-jetlerinin manifoldu | @sec:trnv-jets |
| $j^r f$ | $f$'nin $r$-jeti, $M$'den jetlerin manifolduna bir dönüşüm | @sec:trnv-jets |
| $L_i(M, N)$ | rankı $i$ olan 1-jetler | @sec:trnv-generic |
| $S(f)$ | yüzeyler arası bir dönüşümün rankı $1$ olan noktalarının eğrisi | @sec:trnv-generic |
