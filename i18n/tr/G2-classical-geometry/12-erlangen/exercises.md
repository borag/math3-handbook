---
title: Alıştırmalar
source: content/G2-classical-geometry/12-erlangen/exercises.md
source_hash: "b06eb8a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:erl-stabilizer-euclidean {level=1}
$\mathrm{E}(2)$ içinde $p = (3, 0)$ noktasının sabitleyenini $u \mapsto Q u + t$ dönüşümlerinin bir kümesi olarak yazın. Sonra $\{(1, 0), (-1, 0)\}$ kümesini kendi üzerine götüren bütün $\mathrm{E}(2)$ elemanlarını bulun.
:::

::: exercise exr:erl-affine-triangles {level=1}
$(0, 0)$, $(1, 0)$ ve $(0, 1)$ noktalarını $(1, 1)$, $(3, 2)$ ve $(2, 4)$ noktalarına götüren afin dönüşümü bulun. Bu dönüşümü kullanarak “$A$ köşesindeki açı bir dik açıdır” özelliğinin afin geometrinin bir değişmezi olmadığını gösterin.
:::

::: exercise exr:erl-klein-half {level=1}
@def:erl-cayley-klein-distance tanımından $d_K((0, 0), (\tfrac12, 0))$ ve $d_K((-\tfrac12, 0), (\tfrac12, 0))$ değerlerini hesaplayın ve iki değeri karşılaştırın.
:::

::: exercise exr:erl-klein-to-poincare {level=2}
$\sigma(x) = (x_1, x_2) / (1 + x_3)$, @exr:hyb-stereographic alıştırmasındaki, $\mathbf{H}^2$'den Poincaré diskine giden dönüşüm olsun. $\sigma \circ \kappa^{-1}$'in, Klein modelinden Poincaré diskine giden $u \mapsto u / (1 + \sqrt{1 - |u|^2})$ dönüşümü olduğunu gösterin. $(\tfrac12, 0)$'ın görüntüsünü bulun ve dönüşümün her noktayı merkeze doğru taşıdığını ve merkezi sabit tuttuğunu gösterin.
:::

::: exercise exr:erl-elliptic-distance {level=2}
$P = [1 : 0 : 1]$ ve $Q = [0 : 1 : 1]$ olsun. Bu noktaların eliptik uzaklığını bulun. $PQ$ doğrusunun $x_1^2 + x_2^2 + x_3^2 = 0$ koniğini kestiği iki karmaşık $A$ ve $B$ noktasını bulun ve @prop:erl-elliptic-cayley-klein önermesini bu ikili için test edin.
:::

::: exercise exr:erl-affine-from-euclidean {level=2}
@prop:erl-transfer önermesini afin grupla kullanarak iki olguyu ispatlayın. Birincisi, bir paralelkenarın köşegenleri birbirini ortalar. İkincisi, bir üçgenin kenarlarının orta noktalarının oluşturduğu üçgenin alanı, üçgenin alanının dörtte biridir.
:::

::: exercise exr:erl-sphere-quotient {level=2}
$\mathrm{SO}(3)$'ün $S^2$ üzerinde geçişli etki ettiğini, $e_3$'ün sabitleyeninin $\operatorname{diag}(R_\theta, 1)$ matrislerinin grubu olduğunu ve dolayısıyla $S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$ olduğunu gösterin. $\mathrm{SO}(3)$ içinde $g e_3 = (1, 0, 0)$ olan bir $g$ bulun ve $(1, 0, 0)$'ın sabitleyenini $g\,\mathrm{SO}(2)\,g^{-1}$ olarak yazın.
:::

::: exercise exr:erl-form-reflection-example {level=2}
$\mathbb{R}^2$ üzerinde $B(x, y) = x_1 y_1 - x_2 y_2$ ve $v = (2, 1)$ olsun. @alg:erl-form-reflection algoritmasıyla $r_v$'nin matrisini yazın. $r_v$'nin $(1, 2)$'yi sabit tuttuğunu ve $v$'yi $-v$'ye götürdüğünü test edin. $r_v$, hiperbolün $x_1^2 - x_2^2 = 1$, $x_1 > 0$ kolunu kendi üzerine götürür mü?
:::

::: exercise exr:erl-compute-decompose {level=2 compute=true}
erlangen paketinin Decompose fonksiyonunu, $\varepsilon = 0$ ile $u \mapsto (u_1 + 2, -u_2)$ kayan yansımasına, $\varepsilon = -1$ ile de $B_1 R_{\pi/2}$ dönüşümüne uygulayın. Yansımaların doğrularını adlandırın, her durumda yansıma sayısını açıklayın ve yansımaları yeniden çarpın.
:::

::: exercise exr:erl-three-reflections-axis {level=3}
@thm:erl-three-reflections teoreminin $\mathrm{O}(3)$ için ikinci bir ispatını verin. $\det(A - \det A \cdot I)$'yı hesaplayarak $\mathrm{O}(3)$ içindeki her $A$'nın özdeğeri $\det A$ olan bir $u$ özvektörü olduğunu gösterin. Sonra $e_3$ yerine $u$'yu kullanın.
:::

::: exercise exr:erl-cd-sharp {level=3}
$\theta$ ve $\varphi$'nin hiçbiri $2\pi$'nin katı olmamak üzere $\mathbb{R}^4$'ün $\operatorname{diag}(R_\theta, R_\varphi)$ dönmesinin tam dört yansımanın çarpımı olduğunu ve daha az sayıda yansımanın çarpımı olmadığını gösterin.
:::

::: exercise exr:erl-klein-perpendicular {level=3}
$L_m$ ve $L_n$, $\mathbf{H}^2$'nin kesişen iki doğrusu olsun ve $[m]$, $\kappa(L_m)$'nin doğrusunun $C$'ye göre kutbu olsun (@def:pmap-polar). @prop:hyb-two-reflections önermesini kullanarak, doğruların ancak ve ancak $\kappa(L_n)$ kirişini içeren $\mathbb{RP}^2$ doğrusu $[m]$'den geçiyorsa dik açıyla kesiştiğini gösterin. $u_1 = \tfrac12$ kirişinin kutbunu bulun ve bunun, kirişin uçlarında $C$'ye çizilen teğetlerin kesiştiği nokta olduğunu gösterin.
:::

::: exercise exr:erl-degenerate {level=3}
$\mathbb{R}^3$ üzerinde dejenere $B(x, y) = x_1 y_1 + x_2 y_2$ formunu alın. $B$'nin her $r_v$ yansımasının $e_3$'ü sabit tuttuğunu ve $x' = (x_1, x_2)$, $H$, $\mathrm{O}(2)$ içinde ve $c$, $\mathbb{R}^2$ içinde olmak üzere $(x', x_3) \mapsto (H x', x_3 + c \cdot x')$ biçiminde olduğunu gösterin. $\mathrm{O}(B)$'nin yansımaların çarpımı olmayan bir elemanını bulun.
:::

::: exercise exr:erl-principal-group {level=4 source=klein1872}
Klein, uzayın hareketlerinden, benzerlik dönüşümlerinden ve yansımalarından oluşan gruba esas grup, bu grubun koruduğu özelliklere de geometrik özellikler der. Düzlemde bu grubun $\mathrm{Sim}(2)$ olduğunu ve $0$'ın sabitleyeninin, $k > 0$ ve $Q$, $\mathrm{O}(2)$ içinde olmak üzere $u \mapsto k Q u$ dönüşümlerinin grubu olduğunu gösterin. “$ABC$ üçgeninin bir dik açısı vardır” ve “$AB$ doğru parçasının uzunluğu $1$'dir” özelliklerinden hangileri Klein'ın anlamında geometriktir?
:::

::: exercise exr:erl-laguerre {level=4 source=cayley1859}
Cayley'nin yapısı Öklid açısını da verir. $I = [1 : i : 0]$ ve $\bar I = [1 : -i : 0]$, her $x^2 + y^2 = r^2 z^2$ çemberinin $z = 0$ doğrusu üzerindeki iki karmaşık noktası olsun. $0$'dan geçen iki doğrunun doğrultuları $(\cos \alpha, \sin \alpha)$ ve $(\cos \beta, \sin \beta)$, bu doğruların $z = 0$ üzerindeki noktaları da $L_\alpha = [\cos \alpha : \sin \alpha : 0]$ ve $L_\beta$ olsun. $(I, \bar I; L_\alpha, L_\beta) = e^{2 i (\alpha - \beta)}$ olduğunu gösterin; böylece doğrular arasındaki açı, işaret ve $\pi$'nin katları dışında, bir çapraz oranın logaritmasının $\tfrac{1}{2i}$ katıdır.
:::

::: exercise exr:erl-transfer-conic {level=4 source=hawkins1984}
Klein programı iki geometriyi, bir grup etkisini ötekine taşıyan bire bir örten bir dönüşüm aracılığıyla karşılaştırır. $t \in \mathbb{R}$ için $\nu(t) = [1 : t : t^2]$ ve $\nu(\infty) = [0 : 0 : 1]$ olsun. $\nu$'nün $\mathbb{RP}^1$'den $y^2 = x z$ koniğinin üzerine bire bir örten olduğunu gösterin. $a d - b c \ne 0$ olmak üzere $g(t) = (a t + b) / (c t + d)$ için $\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$ olan bir $3 \times 3$ $M$ matrisi bulun. Demek ki $\mathrm{PGL}_2(\mathbb{R})$ ile birlikte projektif doğru, onu koruyan projektif dönüşümlerle birlikte bir koniktir.
:::

::: exercise exr:erl-product-geometry {level=4 source=thurston1982}
$X = S^2 \times \mathbb{R}$ olsun ve $G = \mathrm{O}(3) \times \mathrm{E}(1)$ grubu $(A, h) \cdot (x, s) = (A x, h(s))$ ile etki etsin. Burada $\mathrm{E}(1)$, $s \mapsto \pm s + c$ dönüşümlerinin grubudur. Etkinin geçişli olduğunu gösterin, $(e_3, 0)$'ın sabitleyenini bulun ve $X$'i $G / H$ olarak yazın. Sabitleyenin hiçbir elemanının, $(e_3, 0)$ noktasında $\mathbb{R}$ boyunca olan bir doğrultuyu $S^2$ boyunca olan bir doğrultuya taşımadığını gösterin.
:::

## Konuşalım

- Klein programı önce grubu, sonra uzayı koyar. Bu cildin teoremlerinden hangisini, noktalar yerine grup cinsinden daha kolay ifade ederdiniz?
- Üç metrik düzlemin sabitleyeni aynı $\mathrm{O}(2)$ grubudur ve @thm:erl-three-reflections teoreminin üçü için tek bir ispatı vardır. Bu cildin ispatlarında eğriliğin işareti nerede önemliydi, nerede önemli değildi?
