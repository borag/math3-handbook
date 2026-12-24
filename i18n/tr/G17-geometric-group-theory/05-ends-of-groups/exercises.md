---
title: Alıştırmalar
source: content/G17-geometric-group-theory/05-ends-of-groups/exercises.md
source_hash: "61da0402"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gend-comb {level=1}
*Tarak* çizgesinin köşeleri, $m, j \geq 0$ tam sayılar olmak üzere $(m, j)$ ikilileridir. Ayrıtlar $(m, 0)$ köşesini $(m + 1, 0)$ köşesine ve $(m, j)$ köşesini $(m, j + 1)$ köşesine birleştirir. Tarağın bütün uçlarını bulun. Bunların hangileri uçlar uzayının yalıtılmış noktalarıdır?
:::

::: exercise exr:gend-prism {level=1}
$\mathbb{Z} \times \mathbb{Z}/5$ grubunun iki ucu olduğunu sonlu köşe kümeleriyle ve bu bölümün hiçbir teoremini kullanmadan gösterin.
:::

::: exercise exr:gend-free-parts {level=1}
$X$, $F_r$ grubunun $r \geq 2$ elemanlı bir tabana göre Cayley çizgesi olsun. Uzunluğu en çok $n$ olan bütün köşeleri çıkardıktan sonra $X$'in kaç bileşeni kalır? $F_2$ için bu sayının $4 \cdot 3^n$ olduğunu gösterin. Yalnızca uzunluğu $n$'den küçük olan köşeleri çıkarırsak, $n \geq 1$ için bu sayı kaçtır?
:::

::: exercise exr:gend-ladder {level=1}
$A$, merdivenin, yani @ex:gend-narrow içindeki $\mathbb{Z} \times \mathbb{Z}/2$ çizgesinin bir kesimi olsun. Merdivenin bir basamağı $\partial A$ içinde bulunuyorsa $A$'nın dar olmadığını gösterin. Bütün dar kesimleri bulun.
:::

::: exercise exr:gend-finite-normal {level=2}
$N$, sonlu üreteçli $G$ grubunun sonlu bir normal alt grubu olsun. $\operatorname{Ends}(G)$ ile $\operatorname{Ends}(G/N)$ uzaylarının homeomorf olduğunu ve $N$'nin her elemanının $G$'nin her ucunu sabit bıraktığını gösterin.
:::

::: exercise exr:gend-no-group {level=2}
İki ucu olan ve üzerinde hiçbir grubun sonlu sayıda köşe yörüngesiyle etki etmediği yerel sonlu bir çizge bulun.
:::

::: exercise exr:gend-torsion {level=2}
Her elemanının mertebesi sonlu olan sonsuz ve sonlu üreteçli bir grubun iki uçlu olmadığını gösterin. Şimdi $G$'nin iki ucu olsun. Sonlu mertebeli elemanların ancak ve ancak $G$ her iki ucu da sabit bırakıyorsa bir alt grup oluşturduğunu gösterin.
:::

::: exercise exr:gend-hyperbolic-plane {level=2}
$\mathbb{H}^2$ düzleminin tek bir ucu olduğunu gösterin.
:::

::: exercise exr:gend-bs {level=3}
$BS(1, 2)$ grubunun tek bir ucu olduğunu gösterin. @sec:wmet-gallery kısmındaki $(k, d)$ ikililerini ve $|k| \leq n$, $|d| \leq n$ ve $2^nd \in \mathbb{Z}$ koşullarını sağlayan ikililerden oluşan sonlu $Q_n$ kümelerini kullanın.
:::

::: exercise exr:gend-free-product {level=3}
$G_1$ ve $G_2$, aşikâr olmayan ve ikisinin birden mertebesi $2$ olmayan sonlu üreteçli gruplar olsun. $G_1 * G_2$ grubunun sonsuz sayıda ucu olduğunu gösterin.
:::

::: exercise exr:gend-normal {level=3}
$G$ sonlu üreteçli bir grup olsun ve sonsuz olan, indeksi de sonsuz olan sonlu üreteçli bir $N$ normal alt grubu bulunsun. $G$'nin tek bir ucu olduğunu gösterin.
:::

::: exercise exr:gend-dunwoody {level=4 source=dunwoody1982}
$X$, köşelerinin sonsuz sayıda ayrıtı olabilen bağlantılı bir çizge olsun. $\partial A$ sonlu olacak ve $A$ ile $A^*$ kümelerinin her ikisi de bir ışın içerecek şekilde bir $A$ köşe kümesinin var olduğunu varsayalım. Bu türden öyle bir $A$ kümesi olduğunu gösterin ki $X$'in her $g$ otomorfizması için $A$, $gA$ ile iç içe olsun. Buradan, $\{ gA, gA^* \}$ ikililerinin, üzerinde $X$'in otomorfizmalarının etki ettiği bir ağacın ayrıtları olduğu sonucunu çıkarın.
:::

::: exercise exr:gend-extra-generator {level=2 compute=true}
$\mathbb{Z}/2 * \mathbb{Z}/3$ grubunu $c$, $u$ ve $cu$ üreteçleriyle alın. $B(9)$ yuvarında, $1$ köşesindeki her ayrıttan geçen dar kesimleri hesaplayın. Sonra sonsuz çizgenin $k$ sayısını ve bütün dar kesimlerini ispatıyla birlikte bulun.
:::

::: exercise exr:gend-lean-corners {level=2 lean=true}
@lem:gend-corners içindeki eşitsizliği, sonlu bir çizgenin iki köşe kümesi için Lean'de ispatlayın.
:::

## Konuşalım

1. Bir çizgenin tam üç ucu olabildiği hâlde bir grubun neden tam üç ucu olamayacağını formül kullanmadan açıklayın.
2. Bir yol haritasında, bir çizgiyi az sayıda yolun kestiği yerler vardır. Böyle bir çizgi dar kesimlerin hangi özelliklerini taşır ve sonlu bir haritada hangileri sağlanmayabilir?
