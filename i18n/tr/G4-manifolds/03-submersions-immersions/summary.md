---
title: Özet
source: content/G4-manifolds/03-submersions-immersions/summary.md
source_hash: "92b6efe6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $F$ pürüzsüz dönüşümünün $p$ noktasındaki rankı, $dF_p$ dönüşümünün rankıdır (@def:sie-rank). Bir daldırmanın her noktada diferansiyeli bire birdir, bir batırmanın diferansiyeli ise örtendir (@def:sie-immersion, @def:sie-submersion). Rank, bir noktanın yakınında yalnızca artabilir (@prop:sie-rank-semicontinuous). Dik duran simit üzerindeki yükseklik fonksiyonu rankı dört noktada düşer ve sekiz şekli $(\sin 2t, \sin t)$ bire bir bir daldırmadır.
- Rank teoremi: sabit rankı $r$ olan bir dönüşüm, uygun haritalarda $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$ biçimindedir (@thm:sie-rank-theorem). İspat, ters fonksiyon teoremini iki kez kullanır. Daldırmalar yerel olarak içerme dönüşümleri, batırmalar yerel olarak izdüşümlerdir (@cor:sie-local-forms).
- Pürüzsüz gömme, görüntüsü üzerine homeomorfizma olan bir daldırmadır (@def:sie-smooth-embedding). Açık aralık üzerindeki sekiz şekli ve simit üzerindeki eğimi irrasyonel yoğun doğru, gömme olmayan bire bir daldırmalardır (@prop:sie-figure-eight, @prop:sie-dense-line). Has bire bir bir daldırma, örneğin kompakt bir manifoldun daldırması, bir gömmedir (@thm:sie-proper-embedding).
- Gömülü altmanifold, alt uzay topolojisi ve içerme dönüşümünü bir gömme yapan bir pürüzsüz yapı ile donatılmış bir alt kümedir (@def:sie-embedded-submanifold). Bir alt küme ancak ve ancak dilim haritaları varsa gömülü altmanifolddur ve bu durumda yapısı tektir (@thm:sie-slice-chart). Pürüzsüz dönüşümlerin grafikleri ve gömmelerin görüntüleri örneklerdir (@prop:sie-graph). $T_pS$ teğet uzayı, $S$ içindeki eğrilerin hızlarından oluşan, $T_pM$ uzayının bir alt uzayıdır (@prop:sie-tangent-subspace).
- $F$ dönüşümünün bir kritik noktası, $dF_p$ dönüşümünün örten olmadığı bir noktadır; bir regüler değer ise seviye kümesinde kritik nokta bulunmayan değerdir (@def:sie-critical-point, @def:sie-regular-value). Regüler bir seviye kümesi olan $F^{-1}(c)$, boyutu $m - n$ olan kapalı bir gömülü altmanifolddur ve $T_pS = \ker dF_p$ olur (@thm:sie-regular-level-set). $0$ kritik değerindeki $x^2 + y^2 = z^2$ konisi bir altmanifold değildir.
- Küreler, boyutu $n(n-1)/2$ olan ve $T_I O(n)$ uzayı çarpık simetrik matrislerden oluşan $O(n)$, $SO(n)$, boyutu $n^2 - 1$ olan $SL(n, \mathbb{R})$ ve boyutu $3$ olan $O(2, 1)$ regüler seviye kümeleridir (@prop:sie-orthogonal-group, @prop:sie-lorentz). $SO(3)$ üzerindeki Cayley haritaları aynı yapıyı verir (@prop:sie-so3).
- Bir pürüzsüz dönüşüm ancak ve ancak her noktadan geçen yerel kesitleri varsa batırmadır (@thm:sie-submersion-sections). Batırmalar açık dönüşümlerdir (@prop:sie-open-map) ve örten bir batırmanın hedefinden çıkan bir dönüşüm, batırmayla bileşkesi pürüzsüzse pürüzsüzdür (@cor:sie-characteristic).
- $H(z_1, z_2) = (2 z_1 \bar{z}_2, |z_1|^2 - |z_2|^2)$ biçimindeki Hopf dönüşümü, $S^3$'ten $S^2$ üzerine bir batırmadır ve lifleri $\lambda z$ çemberleridir (@prop:sie-hopf-map). Stereografik resimde herhangi iki lif, birbirine halka gibi geçmiş çemberlerdir.
- Daldırılmış altmanifold, içerme dönüşümünü bir daldırma yapan bir topoloji ve bir pürüzsüz yapı ile donatılmış bir alt kümedir (@def:sie-immersed-submanifold). Sekiz şeklinin böyle iki yapısı vardır. Değerleri $S$ içinde olan, $M$ içine giden pürüzsüz bir dönüşüm, $S$ içine sürekliyse $S$ içine pürüzsüzdür. $S$ gömülüyse bu her zaman geçerlidir (@thm:sie-immersed-smooth).
- G3 içindeki regüler yüzeyler, $\mathbb{R}^3$ uzayının boyutu $2$ olan gömülü altmanifoldlarıdır. G3 içindeki grafik ve seviye kümesi teoremleri bu bölümün özel durumlarıdır (@sec:sie-link-g3).
- Bilgisayarla, bir Jacobi matrisinin rankı, bir toleransın üzerindeki tekil değerlerinin sayısıdır (@alg:sie-rank). Hopf dönüşümünün diferansiyelinin tekil değerleri her noktada $2$, $2$ ve $0$'dır (@alg:sie-hopf).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{rank}_{p} F$ | pürüzsüz bir $F$ dönüşümünün $p$ noktasındaki rankı, yani $dF_p$ diferansiyelinin rankı | @sec:sie-rank |
