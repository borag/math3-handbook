---
title: Alıştırmalar
source: content/D3-graph-theory/07-list-coloring/exercises.md
source_hash: "52ce73f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lcol-small {level=1 compute=true}
$P_4$ yol çizgesinin, $K_{1,4}$ yıldızının, $C_4$ ve $C_5$ döngü çizgelerinin, $K_4$ tam çizgesinin ve dış döngüsünde dört köşe bulunan $W_4$ tekerlek çizgesinin seçim sayılarını bulun. Değerlerinizi `examples/D3/listcolor` içindeki `Choosable` ile kontrol edin. Listeleri $1, \dots, 5$ renklerinden oluşturun.
:::

::: exercise exr:lcol-c4-lists {level=1}
$v_1 v_2 v_3 v_4$ 4-döngüsünün listeleri $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{4, 1\}$ olsun. Bütün $L$-boyamalarını bulun.
:::

::: exercise exr:lcol-kernel-small {level=1}
$D$ yönlü çizgesinin köşeleri $1, \dots, 5$, yayları $12$, $23$, $34$, $45$, $51$ ve $13$'tür. $D$'nin bütün çekirdeklerini bulun. $13$ yayı olmayan yönlü 5-döngünün bir çekirdeği var mı?
:::

::: exercise exr:lcol-k33 {level=2}
$\operatorname{ch}(K_{3,3}) = 3$ olduğunu gösterin. Tarafların adı $A$ ve $B$ olsun ve listelerin boyutu 3 olsun. Önce $A$ üzerindeki iki listenin bir rengi ortak kullandığı durumu ele alın.
:::

::: exercise exr:lcol-k24 {level=2 compute=true}
$\operatorname{ch}(K_{2,4}) = 3$ olduğunu gösterin. Alt sınır için @sec:lcol-two-choosable içindeki listeleri, üst sınır için boyama sayısını kullanın. Sonra `BadLists` ile $K_{2,3}$ için boyutu 2 olan kötü listelerin bulunmadığını kontrol edin.
:::

::: exercise exr:lcol-trees {level=2}
En az bir ayrıtı olan her ağacın seçim sayısının 2 olduğunu gösterin. Hangi ormanlar 1-seçilebilirdir?
:::

::: exercise exr:lcol-planar-bipartite {level=2}
@cor:lcol-planar-bipartite sonucunun ispatını tamamlayın.

1. $G$, her $S$ ayrıt kümesinin en az $|S|/2$ köşeye değdiği bir çizge olsun. Bir tarafında $G$'nin ayrıtları, öbür tarafında her köşenin iki kopyası bulunan iki parçalı bir çizge kurun. @thm:hall kullanarak $G$'nin bütün çıkış derecelerinin en çok 2 olduğu bir yönlendirmesi bulunduğunu gösterin.
2. İki parçalı bir çizgenin bir yönlendirmesinin her Euler alt çizgesinin çift sayıda yaya sahip olduğunu gösterin.
:::

::: exercise exr:lcol-acyclic-kernel {level=2}
$D$, yönlü döngüsü olmayan bir yönlü çizge olsun.

1. $D$'nin çıkış derecesi 0 olan bir köşesi bulunduğunu gösterin.
2. $D$'nin bir çekirdeği bulunduğunu gösterin. Çıkış derecesi 0 olan köşelerle başlayın; bu köşeleri ve onlara giren bir yayı olan köşeleri silin.
3. $D$'nin çekirdek-mükemmel olduğunu ve @thm:lcol-kernel-coloring sonucunun $\operatorname{ch}(G) \le \operatorname{col}(G)$ açgözlü sınırını içerdiğini çıkarın.
:::

::: exercise exr:lcol-even-cycle-kernel {level=3}
Uzunluğu çift sayı olan bir $C_{2n}$ döngüsünü döngü boyunca bir yönde yönlendirin. Bu yönlendirmenin çekirdek-mükemmel olduğunu gösterin ve @thm:lcol-kernel-coloring sonucundan, uzunluğu çift sayı olan döngülerin 2-seçilebilir olduğunun ikinci bir ispatını çıkarın. Bu akıl yürütme uzunluğu tek sayı olan döngülerde neden çöker?
:::

::: exercise exr:lcol-precolor {level=3}
$G$, listelerinin boyutu 5 olan bir düzlemsel çizge ve $v$ bir köşe olsun. @thm:lcol-thomassen kullanarak $L(v)$ içindeki her rengin $G$'nin bir $L$-boyamasına genişletilebildiğini gösterin. Sonra $uv$ bir ayrıt olsun ve $L(u)$ ile $L(v)$ içinden alınan herhangi iki farklı rengin genişletilebildiğini gösterin.
:::

::: exercise exr:lcol-many-sides {level=3}
$k \ge 2$ olsun. $K_{k, k^k}$ çizgesinin $k$-seçilebilir olmadığını gösterin. Küçük taraftaki $k$ köşeye boyutu $k$ olan ayrık $A_1, \dots, A_k$ listelerini verin. Büyük taraftaki her köşeye de her $A_i$ ile tek bir renkte kesişen $k^k$ kümeden birini verin.
:::

::: exercise exr:lcol-thomassen-paper {level=4}
Thomassen'in makalesini okuyun [@thomassen1994]. Makale kısadır. İspatını @thm:lcol-thomassen ispatıyla karşılaştırın ve genel bir düzlem çizgesini nasıl yakın üçgenlemeye indirgediğini açıklayın.
:::

::: exercise exr:lcol-voigt-paper {level=4}
Voigt'un makalesini okuyun [@voigt1993]. Onun çizgesini tarif edin, köşelerini sayın ve @sec:lcol-voigt içindeki $H$ çizgesiyle karşılaştırın.
:::

::: exercise exr:lcol-galvin-paper {level=4}
Galvin'in makalesini okuyun [@galvin1995]. İspatının kararlı eşlemeleri nasıl kullandığını ve iki parçalı çoklu çizgeleri nasıl kapsadığını açıklayın.
:::

::: exercise exr:lcol-alon-tarsi-paper {level=4}
Alon ve Tarsi'yi okuyun [@alon1992]. İspatlarının kullandığı polinom sonucunu ifade edin ve bu sonucun @thm:lcol-alon-tarsi teoremini neden verdiğini açıklayın.
:::
