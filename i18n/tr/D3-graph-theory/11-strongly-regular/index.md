---
title: Güçlü düzenli çizgeler ve dostluk teoremi
source: content/D3-graph-theory/11-strongly-regular/index.md
source_hash: "2634a786"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir partide herhangi iki konuğun tek bir ortak arkadaşı vardır. O zaman bir konuk, öbür konukların hepsinin arkadaşıdır. Bu, P. Erdős, A. Rényi ve V. T. Sós'un dostluk teoremidir [@erdos1966]. İspatı, komşuluk matrisinin özdeğerlerini kullanır. İspattaki çizgeler güçlü düzenlidir: iki köşenin ortak komşu sayısı yalnızca bu iki köşenin komşu olup olmadığına bağlıdır. @fig:srg-opening içindeki resim bunu Petersen çizgesi için gösteriyor.

::: figure fig:srg-opening {fig=d3-srg-opening width=0.45}
Petersen çizgesi. Komşu $u$ ve $v$ köşelerinin ortak komşusu yoktur. Komşu olmayan $x$ ve $y$ köşelerinin ise tek bir ortak komşusu vardır: $w$ köşesi. Her köşe çifti bu iki çiftten biri gibi davranır.
:::

Güçlü düzenli bir çizgenin özdeğerleri dört parametreden elde edilir ve katlılıklarının tam sayı olması gerekir. Bu koşul birçok parametre kümesini eler. Bu bölüm koşulu üç kez kullanır: Paley çizgeleri için, çapı 2 olan Moore çizgeleri için ve dostluk teoremi için.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çizgenin güçlü düzenli olup olmadığını test etmek ve parametreleri arasındaki bağıntıyı kullanmak;
- güçlü düzenli bir çizgenin özdeğerlerini ve katlılıklarını parametrelerden bulmak;
- tam sayı koşullarıyla parametre kümelerini elemek;
- Paley çizgelerini oluşturmak ve güçlü düzenli olduklarını ispatlamak;
- Hoffman ve Singleton'ın çapı 2 olan Moore çizgeleri hakkındaki teoremini ispatlamak;
- dostluk teoremini ispatlamak.

## Ön koşullar

F1'den [[prime|asal]] bir sayı modülünde [[congruence|denklikleri]] (@def:congruence), Öklid lemmasını (@thm:euclid-lemma) ve tersleri (@prop:inverse-mod-n) bilmeniz gerekir. A1'den [[adjacency-matrix|komşuluk matrisini]] ve yürüyüşlerle ilişkisini (@thm:walks) ve simetrik matrislerin [[eigenvalue|özdeğerlerini]] (@thm:spectral-real) bilmeniz gerekir. D1'den [[regular-graph|düzenli çizgeleri]], [[complement-graph|tümleyenleri]], [[petersen-graph|Petersen çizgesini]] (@def:graph-petersen) ve [[graph-distance|uzaklıkları]] (@def:graph-distance) bilmeniz gerekir. Bu ciltten çevreyi (@def:vcol-girth), ayrıt çizgelerini (@def:ecol-line-graph) ve spektrumlar hakkındaki Bölüm 10'u (@def:gmx-spectrum, @prop:gmx-perron-graph) bilmeniz gerekir.

$\lambda$ ve $\mu$ harfleri Bölüm 10'daki anlamlarını korur, bu yüzden güçlü düzenli bir çizgenin parametrelerini $(n, k, a, c)$ olarak yazarız. $J$ bütün elemanları 1 olan matristir, $\mathbf 1$ ise bütün bileşenleri 1 olan vektördür.
