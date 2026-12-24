---
title: Üçgenlemeler
source: content/G4-manifolds/04-partitions-whitney/08-pou-link-g3.md
source_hash: "2f62df41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey üçgenlere, $n$ boyutlu bir manifold da $n$ boyutlu simplekslere kesilebilir. Bu kısım, her pürüzsüz manifoldun pürüzsüz simplekslerle bu biçimde kesilebileceğini belirtir ve sonucu G3'ün kullandığı yüzey üçgenlemeleriyle ilişkilendirir.

## Pürüzsüz üçgenlemeler

$\mathbb{R}^N$ içinde $k$ boyutlu bir simpleks, genel konumdaki $k + 1$ noktanın dışbükey örtüsüdür: bir doğru parçası, bir üçgen, bir dörtyüzlü ve böyle devam eder. Bir simpleksel kompleks $K$, $\mathbb{R}^N$ içinde, üyelerinin yüzlerini içeren ve herhangi iki üyesinin ortak bir yüzde kesiştiği ya da hiç kesişmediği simpleksler ailesidir. Ayrıca her noktanın, üyelerin yalnızca sonlu sayıda olanıyla kesişen bir komşuluğu vardır. Birleşimi $\lvert K \rvert$, $\mathbb{R}^N$ içinde kapalı bir alt kümedir.

::: definition def:pou-triangulation (Manifoldun üçgenlemesi) {lean="none: this library has no triangulations of manifolds yet"}
$M$ pürüzsüz bir $n$ boyutlu manifold olsun. Bir $t \colon \lvert K \rvert \to M$ homeomorfizmasıyla birlikte verilen bir $K$ simpleksel kompleksine $M$ için bir **manifoldun üçgenlemesi** (triangulation of a manifold) denir. $t$'nin $K$'nın her kapalı $\sigma$ simpleksine kısıtlaması, $\sigma$'nın kendi düzlemindeki bir komşuluğunda pürüzsüz bir dönüşüme genişliyorsa üçgenleme pürüzsüzdür. Bu dönüşümün $\sigma$'nın her noktasında birebir bir diferansiyeli olmalıdır.
:::

Dönel simidin $9$ köşeli pürüzsüz bir üçgenlemesi vardır: açıların $[0, 2\pi]^2$ karesini $3 \times 3$ kareden oluşan bir ızgaraya bölün ve her kareyi bir köşegen boyunca kesin. Sonra $18$ üçgeni simide gönderin. Izgara her yönde $3$ kare ister. $2$ kare olsaydı iki farklı üçgenin üç köşesi aynı olurdu ve simpleksel kompleks buna izin vermez.

::: theorem thm:pou-triangulation (Pürüzsüz manifoldların üçgenlemeleri vardır) {lean="none: Mathlib has no triangulations of manifolds"}
Her pürüzsüz manifoldun pürüzsüz bir üçgenlemesi vardır. Bir manifoldun herhangi iki pürüzsüz üçgenlemesinin, simpleksel kompleks olarak izomorf olan altbölüntüleri vardır.
:::

Cairns varlığı kompakt manifoldlar için 1935'te ispatladı [@cairns1935], Whitehead ise teklikle birlikte genel teoremi 1940'ta verdi [@whitehead1940]. İspat, $M$'yi @thm:pou-whitney ile $\mathbb{R}^N$ içine gömer, $\mathbb{R}^N$'yi $M$'ye göre genel konumdaki küçük küplere keser ve her küpün içinde kalan $M$ parçalarını üçgenlemek için transversallik kullanır. Biz ispatı vermiyoruz. $4$ ve daha yüksek boyutlu topolojik manifoldların üçgenlemesi hiç olmayabilir, bu yüzden burada pürüzsüz yapı önem taşır.

## G3'teki yüzeylerin üçgenlemeleri {#sec:pou-link-g3-surfaces link=G3}

G3, global Gauss-Bonnet teoremi için kompakt bir regüler yüzeyin üçgenlemelerine ihtiyaç duydu ve bunların varlığını topolojiden aldı (@thm:ggb-triangulations-exist). Regüler bir yüzey, Bölüm 1'e göre pürüzsüz bir $2$ boyutlu manifolddur. Bu yüzden @thm:pou-triangulation ona pürüzsüz bir üçgenleme verir. Bu üçgenlemenin üçgenlerinin kenarları pürüzsüz yaylardır ve diferansiyelleri birebirdir; G3 de [[triangulation-of-surface|üçgenlemelerinden]] bunu ister. Her üçgenin verilen bir açık küme ailesinden birinin içinde kalmasını sağlamak için altbölüntü alın: bir üçgenlemenin yeterince çok tekrarlanan barisentrik altbölüntüsü, istediğimiz kadar küçük üçgenlerden oluşur.

G3'ün [[euler-characteristic|Euler karakteristiği]] $V - E + F$ (@def:ggb-euler-characteristic) böyle bir üçgenlemeden hesaplanır. Yukarıdaki simit üçgenlemesi için $V - E + F = 9 - 27 + 18 = 0$ olur. G3, bu sayının üçgenlemeye bağlı olmadığını Gauss-Bonnet teoremiyle gösterdi (@thm:ggb-chi-invariant). Bölüm 10 onu de Rham kohomolojisinden okur: manifoldun belirlediği vektör uzaylarının boyutlarının alterne toplamı olarak, hiç üçgenleme kullanmadan.

::: check chk:pou-link-g3
1. Bir dörtyüzlünün sınırı, birleşimi $S^2$'ye homeomorf olan bir simpleksel komplekstir. Köşelerini, ayrıtlarını ve üçgenlerini sayın ve $V - E + F$ değerini hesaplayın.
2. Yukarıdaki simit üçgenlemesinin neden $27$ ayrıtı vardır?
3. $K$, köşeleri $(\pm 1, \pm 1)$ olan ve dört ayrıtlı karenin sınırı olsun ve $t(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert$ olsun. $t$, $S^1$'in pürüzsüz bir üçgenlemesi midir?
:::
