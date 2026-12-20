---
title: Çizgeler ve matrisler
source: content/D3-graph-theory/10-graphs-and-matrices/index.md
source_hash: "c4e796eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam çizge $K_4$'ün kaç kapsayan ağacı vardır? @fig:gmx-opening hepsini listeliyor: 16 tanedir. Yirmi köşeli bir çizge için liste yapmak söz konusu bile olamaz, ama 19 boyutlu bir determinant sayıyı hemen verir. G. Kirchhoff bunu 1847'de bir elektrik ağının denklemlerini çözerken buldu [@kirchhoff1847].

::: figure fig:gmx-opening {fig=d3-gmx-opening width=0.7}
$K_4$'ün 16 kapsayan ağacı. Her küçük kare $K_4$'ün dört köşesini, bir ağacın üç ayrıtını renkli, öbür üç ayrıtı açık gri olarak gösterir. Dört ağaç yıldızdır. On iki yoldan dördü karenin üç kenarı boyunca gider, dördü bir köşegeni kullanır, dördü de iki köşegeni birlikte kullanır.
:::

A1 bir çizgenin matrislerini yürüyüşleri saymak ve bileşenleri bulmak için kullandı. Bu bölüm onları iki biçimde kullanır. Birincisi, determinantlar kapsayan ağaçları ve Euler devrelerini sayar, mükemmel eşlemeleri de ortaya çıkarır. İkincisi, özdeğerler kromatik sayıyı, bağımsızlık sayısını, çapı ve bağlantılılığı sınırlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- standart çizgelerin spektrumlarını bulmak;
- matris-ağaç teoremini Cauchy-Binet formülüyle ispatlamak ve kapsayan ağaçları bir determinantla ya da özdeğerlerle saymak;
- bir yönlü çizgenin köklü yönlü ağaçlarını ve BEST teoremiyle Euler devrelerini saymak;
- bir çizgenin mükemmel eşlemesini rastgele bir Tutte matrisiyle test etmek ve hatayı Schwartz-Zippel lemmasıyla sınırlamak;
- en büyük özdeğeri sınırlamak, iki parçalı çizgeleri spektrumlarından tanımak ve iç içe geçmeyi kullanmak;
- kromatik sayıyı ve bağımsızlık sayısını özdeğerlerle, bağlantılılığı da cebirsel bağlantılılıkla sınırlamak.

## Ön koşullar

A1'den [[determinant|determinantlar]] (@thm:det-formula), [[minor|minörler]] ve [[cofactor|kofaktörler]] (@prop:adjugate), karakteristik polinom (@prop:eig-charpoly-coefficients), [[symmetric-matrix|simetrik matrislerin]] [[eigenvalue|özdeğerleri]] (@thm:spectral-real) ve [[rayleigh-quotient|Rayleigh bölümü]] (@thm:rayleigh) gerekir. Yürüyüşlerle birlikte [[adjacency-matrix|komşuluk matrisi]] de (@thm:walks) gerekir. [[incidence-matrix|Geliş matrisi]] ve [[graph-laplacian|Laplace matrisi]] de (@prop:lap-incidence, @prop:laplacian-form, @thm:laplacian-components) gerekir. D1'den [[spanning-tree|kapsayan ağaçlar]] (@thm:tree-characterizations), iki parçalı çizgeler (@thm:bipartite-odd-cycle) ve [[finite-probability-space|sonlu olasılık uzayları]] gerekir. Bu ciltten $\kappa(G)$ bağlantılılığı (@def:kcon-connectivity), Szekeres ve Wilf sınırı (@thm:vcol-szekeres-wilf) ve de Bruijn çizgeleri (@def:dig-de-bruijn-graph) gerekir.

Bu bölümde bir $G$ çizgesinin köşeleri $1, \dots, n$, ayrıtlarının sayısı $m$'dir. Aksini söylemedikçe çizgede ilmek ve çoklu ayrıt yoktur. Komşuluk matrisi $A$'nın özdeğerlerini $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$, Laplace matrisi $L$'nin özdeğerlerini $\mu_1 \le \mu_2 \le \dots \le \mu_n$ olarak yazarız. A1 ikisi için de $\lambda$ yazmıştı. Burada iki harf onları birbirinden ayırır.
