---
title: "Sıçrayan bir rank"
source: content/G13-schemes/08-quasi-coherent-sheaves/01-qcoh-opening.md
source_hash: "9308f676"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktanın ideali

$k$ bir cisim, $A = k[x, y]$ ve $\mathfrak{a} = (x, y)$ olsun. $\mathfrak{a}$ modülüne bir $P \in \operatorname{Spec} A$ noktasının yakınında bakarız. “$P$'nin yakınında” şu demektir: $f(P) \ne 0$ olan $f$ fonksiyonlarını tersinir yaptıktan sonra. Limitte $A_{\mathfrak{p}}$ yerel halkası üzerindeki $\mathfrak{a}_{\mathfrak{p}}$ modülünü elde ederiz; burada $\mathfrak{p}$, $P$'nin asal idealidir.

Nakayama lemması (@prop:lclz-generators) gereğince $\mathfrak{a}_{\mathfrak{p}}$'nin en küçük üreteç sayısı bir vektör uzayının boyutudur:
$$ \dim_{\kappa(P)} \mathfrak{a} \otimes_A \kappa(P) = \dim_{\kappa(P)} \mathfrak{a}_{\mathfrak{p}} / \mathfrak{p}\mathfrak{a}_{\mathfrak{p}} . $$ {#eq:qcoh-opening-fibre}
Onu hesaplayalım. İki üreteç, $(a, b) \mapsto ax + by$ ile örten bir $A^2 \to \mathfrak{a}$ dönüşümü verir. $ax + by = 0$ ise $x$ ve $y$ aralarında asal olduğundan $y$, $a$'yı böler. Demek ki bir $c \in A$ için $(a, b) = c\,(y, -x)$'tir. Bir tam dizi bulduk:
$$ A \xrightarrow{\ \binom{y}{-x}\ } A^2 \longrightarrow \mathfrak{a} \longrightarrow 0 . $$ {#eq:qcoh-opening-presentation}
$\kappa(P)$ ile tensör çarpımı sağdan tamdır (@thm:tnsm-right-exact). Demek ki $\mathfrak{a} \otimes \kappa(P)$, $\binom{y(P)}{-x(P)}$ matrisinin koçekirdeğidir. Matrisin rankı, elemanlarından biri $0$ değilse $1$'dir. Rankı, ancak ve ancak orijinde $0$'dır. Demek ki @eq:qcoh-opening-fibre içindeki boyut, @fig:qcoh-opening içindeki gibi, orijinin dışında $1$, orijinde ise $2$'dir.

Orijinin çevresinde ne olur? Onun dışında $\mathfrak{a}$ halka gibi görünür: $D(x)$ üzerinde, $x$ üreteciyle, $\mathfrak{a}_x = A_x$'tir ve $D(y)$ üzerinde $y$ elemanı üretir. Ama orijinin hiçbir komşuluğunda tek bir üreteç yetmez. $f(0, 0) \ne 0$ olan bir $f$ için $\mathfrak{a}_f$'yi tek başına üreten bir eleman, orijinde boyutu en çok $1$ olan bir lif verirdi.

::: pitfall pit:qcoh-restriction
$\mathfrak{a} \otimes \kappa(P)$ vektör uzayı, $\mathfrak{a}$'nın $\kappa(P)$'deki görüntüsü değildir. $\mathfrak{a}$'nın bütün elemanları orijinde sıfır olur, dolayısıyla bu görüntü $0$'dır. Ama $\mathfrak{a} \otimes \kappa(0) = \mathfrak{a}/\mathfrak{a}^2$'nin tabanı $x, y$'dir. Lif $\mathfrak{a}$ modülüne aittir ve $\mathfrak{a} \subset A$ kapsamasını bilmez.
:::

Aynı biçimde, bir halka üzerindeki her $M$ modülünün her $\mathfrak{p}$ asalında bir $M \otimes \kappa(\mathfrak{p})$ lifi vardır. Boyut sıçramıyorsa, her noktanın yakınında bir çarpım gibi görünen bir vektör uzayları ailesi bekleriz. İndirgenmiş şemalar üzerinde bu, sonlu üreteçli modüller için doğrudur (@thm:qcoh-constant-rank). Bunu afin olmayan bir şema için söylemek üzere önce demete ihtiyacımız var.

::: check chk:qcoh-opening
1. $k[x, y]$'nin $(x, y^2)$ idealinin liflerinin boyutunu düzlemin bütün noktalarında bulun.
2. $k[x, y]$'nin $(x, xy)$ idealinin liflerinin boyutunu bulun.
3. Lifinin boyutu $(2)$'de $3$, $(5)$'te $1$ ve öteki bütün noktalarda $1$ olan sonlu üreteçli bir $\mathbb{Z}$-modülü verin.
4. $\mathfrak{a} \ne 0$, bir tamlık bölgesinin bir ideali olsun. Jenerik noktadaki lifinin boyutu nedir?
:::
