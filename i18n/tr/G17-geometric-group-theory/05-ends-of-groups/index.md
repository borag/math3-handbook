---
title: "Grupların uçları"
source: content/G17-geometric-group-theory/05-ends-of-groups/index.md
source_hash: "89ca006b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her iki yönde sonsuz uzunlukta olan bir yol alın ve ortasında bir parçayı kapatın. Geriye sonsuz olan iki parça kalır. Şimdi sonsuz bir düzlem alın ve bir disk çıkarın. Disk ne kadar büyük olursa olsun geriye tek bir parça kalır. Her köşede dallanan sonsuz bir ağaçta ise disk büyüdükçe parçalar gittikçe çoğalır (@fig:gend-opening).

::: figure fig:gend-opening {fig=g17-gend-opening width=1.0}
$\mathbb{Z}$, $\mathbb{Z}^2$ ve $F_2$ gruplarının, yarıçapı $1$ olan yuvar çıkarılmış Cayley çizgeleri. Çıkarılan köşelerin içi boştur. $\mathbb{Z}$'de iki sonsuz parça, $\mathbb{Z}^2$'de bir, $F_2$'de ise on iki sonsuz parça kalır.
:::

Sonsuz kalan parçaların sayısı, *uçların* sayısıdır. Bu sayı, bir grubun her sonlu üreteç kümesi için aynıdır. Sonlu üreteçli bir grubun $0$, $1$, $2$ ya da sonsuz sayıda ucu vardır ve bunların arasında başka bir durum yoktur. En az iki uç varsa, birkaç ayrıt Cayley çizgesini iki sonsuz tarafa ayırır. Böyle kesimlerden, grubun üzerinde etki ettiği bir ağaç kurarız. Bu, bölümün ana teoremidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çizgenin uçlarını bulmak ve bir kuazi izometrinin onları koruduğunu ispatlamak;
- sonlu bir kümenin çevresinden dolaşan yollarla bir grubun tek bir ucu olduğunu ispatlamak;
- iki uçlu grupları, $\mathbb{Z}$'yi sonlu indeksle içeren gruplar olarak tanımak;
- bir Cayley çizgesinin dar kesimlerini bulmak ve iki kesimin dört köşesindeki ayrıtları saymak;
- iç içe kesimlerden oluşan bir kümeden bir ağaç kurmak ve grubun bu ağaç üzerindeki etkisini betimlemek.

## Ön koşullar

Cayley çizgelerine (@def:cos-cayley-graph), ağaçlara (@def:svk-graph), serbest çarpımlara (@def:svk-free-product), kelime metriğine (@def:wmet-word-metric) ve @sec:wmet-gallery kısmındaki örneklere ihtiyacınız var. Bölüm 2'den kuazi izometrilere (@def:qiso-quasi-isometry) ve Švarc ile Milnor'un lemmasına (@thm:qiso-svarc-milnor) ihtiyacınız var. Kısım 5.3, Cantor kümesini (@def:cpt-cantor-set) kullanır.

Bu bölümde bir *çizge* bağlantılıdır, en az bir köşesi vardır ve çoklu ayrıtı yoktur. Ayrıtlarının uzunluğu $1$'dir. Her köşenin yalnızca sonlu sayıda ayrıtı varsa çizge *yerel sonludur*. $V$ köşelerin kümesi, $d$ ise $V$ üzerindeki uzaklıktır. Bir köşe kümesinin herhangi iki noktası kümenin içindeki bir yolla birleştirilebiliyorsa bu küme *bağlantılıdır*. Bir $G$ grubunun sonlu bir $S$ üreteç kümesi için @sec:wmet-graph kısmındaki basit Cayley çizgesini kullanırız. Bu yüzden $S$ içindeki, mertebesi $2$ olan bir eleman iki değil, bir ayrıt verir. $G$ grubu bu çizge üzerinde soldan etki eder ve köşeler üzerindeki bu etki serbesttir.
