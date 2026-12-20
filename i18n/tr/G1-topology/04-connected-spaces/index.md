---
title: Bağlantılılık ve yol bağlantılılık
source: content/G1-topology/04-connected-spaces/index.md
source_hash: "7124bdcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uzay, ayrık ve boş olmayan iki açık kümenin birleşimi değilse tek parçadır. Herhangi iki noktasını sürekli bir yol birleştiriyorsa uzay daha güçlü bir anlamda tek parçadır. N3 iki fikri de metrik uzaylar için ele aldı ve birinci özelliğe sahip olup ikincisine sahip olmayan bir uzay da gösterdi: @fig:tcon-opening içindeki resimde görülen topoloğun sinüs eğrisi.

::: figure fig:tcon-opening {fig=g1-tcon-opening width=0.85}
Topoloğun sinüs eğrisi: $0 < x \le 1$ için $\sin(1/x)$'in $G$ grafiği ile $(0, -1)$'den $(0, 1)$'e giden $J$ doğru parçası birlikte. Uzay bağlantılıdır ve iki yol bileşeni vardır: $G$ ve $J$.
:::

Bu bölüm bu fikirleri topolojik uzaylara taşır. N3'ün tanımları ve ispatlarının çoğu yalnızca açık kümeleri kullanır, bu yüzden hiç değişmeden aktarılır. Yeni uzaylarla yeni sorular gelir. Sonsuz sayıda bağlantılı uzayın çarpımı çarpım topolojisinde bağlantılıdır, kutu topolojisinde ise değildir. Bir uzay bileşenlerine ve ayrıca yarı bileşenlerine ayrılır; ikisi farklı olabilir. Bir uzay yol bağlantılı olup yine de küçük komşuluklarının bağlantılı olmadığı noktalara sahip olabilir; tarak uzayı buna bir örnektir. Bölüm, bağlantılılığın iki uzayın homeomorf olmadığını göstermek için bir araç olarak kullanılmasıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir uzayın bağlantılılığını açık-kapalı kümelerle ya da $\{ 0, 1 \}$'e giden dönüşümlerle test etmek; bağlantılı kümelerin görüntülerini, birleşimlerini ve kapanışlarını kullanmak;
- bağlantılı uzayların çarpımının bağlantılı olduğunu ispatlamak ve kutu topolojisinde $\mathbb{R}^\omega$ uzayının bir ayrışımını bulmak;
- bir uzayın bileşenlerini, yarı bileşenlerini ve yol bileşenlerini bulmak;
- tarak uzayını örnek alarak yerel bağlantılılığı bağlantılılıktan ayırt etmek;
- iki uzayın homeomorf olmadığını göstermek için bağlantılılığı ve kesim noktalarını kullanmak.

## Ön koşullar

N3'ten ayrışımları, bağlantılı kümeleri, bileşenleri, yolları ve kesim noktalarını bilmeniz gerekir (@def:mcon-separation, @def:mcon-connected, @def:mcon-component, @def:mcon-path-connected, @def:mcon-cut-point). Ayrıca $\mathbb{R}$ içindeki bağlantılı alt kümeleri (@thm:mcon-intervals) ve topoloğun sinüs eğrisini (@prop:mcon-sine-curve) bilmeniz gerekir. Bölüm 1, 2 ve 3'ten kapalı kümeleri, kapanışı, tabanları, sürekli dönüşümleri, homeomorfizmaları, alt uzayları, çarpımları ve bölüm uzaylarını bilmeniz gerekir (@def:tsp-closed, @def:tsp-closure, @def:tsp-basis, @def:tmap-continuous, @def:tmap-homeomorphism, @def:spq-subspace, @def:spq-product, @def:spq-box, @def:spq-quotient).
