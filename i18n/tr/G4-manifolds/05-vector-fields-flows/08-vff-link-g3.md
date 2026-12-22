---
title: G3 yüzeylerindeki vektör alanları
source: content/G4-manifolds/05-vector-fields-flows/08-vff-link-g3.md
source_hash: "de5d1028"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, Poincaré-Hopf teoremini ispatlamak için regüler yüzeyler üzerindeki teğet vektör alanlarını kullandı. Bu kısım, onların @sec:vff-fields içindeki vektör alanları olduğunu gösterir ve G3'teki sıfırları bu bölümün akışlarıyla okur.

## Teğet alanlar ve sıfırları {#sec:vff-link-g3-zeros link=G3}

$S$ bir [[regular-surface|regüler yüzey]] olsun. G3, her $\mathbf{p}$ noktasında $\mathbf{w}(\mathbf{p})$ değeri [[tangent-plane-surface|teğet düzlem]] içinde olan bir $\mathbf{w} \colon S \to \mathbb{R}^3$ dönüşümüne $S$ üzerinde bir vektör alanı der. Bu alanın her parametrizasyondaki bileşenleri pürüzsüzse alan pürüzsüzdür. Bölüm 2'deki teğet düzlemin $T_{\mathbf{p}}S$ ile özdeşleştirilmesine göre böyle bir $\mathbf{w}$, @def:vff-vector-field anlamında bir vektör alanıdır. Onun $\mathbf{x}^{-1}$ haritasındaki bileşenleri, $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ eşitliğini sağlayan $a$ ve $b$ fonksiyonlarıdır. Böylece iki pürüzsüzlük kavramı, @prop:vff-restriction içindeki gibi, birbiriyle uyuşur. G3'ün alanları, $2$-manifold olarak $S$ üzerindeki pürüzsüz vektör alanlarıdır.

G3, yalıtılmış bir sıfırın [[index-of-vector-field|indeksini]], alanın küçük bir çember boyunca dolanım sayısıyla tanımladı (@def:ggb-index). @fig:vff-singular-points içindeki dört resmin indeksleri $1$, $1$, $-1$ ve $1$'dir: kaynak, çukur ve merkez çemberle birlikte bir kez döner, eyer ise ters yönde bir kez döner. [[poincare-hopf-theorem|Poincaré-Hopf teoremi]] (@thm:ggb-poincare-hopf) şunu söyler: kompakt ve yönlendirilmiş bir yüzeyde, sıfırları yalıtılmış bir alanın indekslerinin toplamı Euler karakteristiğine eşittir.

@ex:vff-sphere-rotation içindeki dönme alanının iki sıfırı vardır: kutuplar. İkisi de merkezdir. Bunu @eq:vff-stereographic-rotation ve onun $\varphi_S$ haritasındaki benzeri gösterir. Her birinin indeksi $1$'dir ve $1 + 1 = 2 = \chi(S^2)$ olur. Simit üzerindeki $\partial/\partial u + \alpha \, \partial/\partial v$ alanının hiç sıfırı yoktur ve $\chi(T^2) = 0$'dır. Dik duran simit üzerindeki yükseklik fonksiyonunun gradyanının dört sıfırı vardır: altta bir kaynak, üstte bir çukur ve iki eyer. Toplam $1 + 1 - 1 - 1 = 0$ olur.

[[hairy-ball-theorem|Tüylü top teoremi]] (@thm:ggb-hairy-ball) buradan çıkar: $S^2$ üzerindeki her alanın bir sıfırı vardır. @prop:vff-odd-spheres içindeki, boyutu tek sayı olan küreler, boyutun önemli olduğunu gösterir. Bölüm 10 teoremi, eğrilik yerine antipodal dönüşümün derecesini kullanarak boyutu çift olan her küre için ispatlar.
