---
title: Sürekli dönüşümler ve homeomorfizmalar
source: content/G1-topology/02-maps-and-homeomorphisms/index.md
source_hash: "fb8d9fe0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'te metrik uzaylar arasındaki bir dönüşüm, $x$'e yakın noktaları $f(x)$'e yakın noktalara götürüyorsa süreklidir. N3'ün Bölüm 5'i, bunun ancak ve ancak her açık kümenin ters görüntüsü açıksa sağlandığını ispatlar (@thm:mcont-open-preimage). İkinci biçim yalnızca açık kümeleri kullanır. Bu yüzden her topolojik uzayda anlamlıdır ve bu bölüm, @fig:tmap-opening içindeki gibi, onu tanım olarak alır.

::: figure fig:tmap-opening {fig=g1-tmap-opening width=1}
Düzlemden $\mathbb{R}$'ye giden $f(x, y) = x^2 + y^2$ dönüşümü. $V = (1, 2.25)$ açık aralığının ters görüntüsü, boyalı açık halkadır. Halkanın her $p$ noktasının, halkanın içinde kalan bir $B$ diski vardır ve $f(B)$, $V$ içinde kalan bir aralıktır.
:::

Bölüm önce tanımın N3'tekiyle aynı biçimlere sahip olduğunu ispatlar: kapalı kümelerle, her noktadaki komşuluklarla ve bir tabanla. Sonra daha küçük dönüşümlerden bileşke, kısıtlama ve kapalı parçalar üzerindeki dönüşümleri yapıştırma yoluyla sürekli dönüşümler kurar. Topoloji açısından iki uzay, aralarında bir homeomorfizma olduğunda aynıdır. Bölüm, bir noktası çıkarılmış çember ile doğru arasında ve doğru ile bir aralık arasında homeomorfizmalar bulur. Ayrıca tersi sürekli olmayan, sürekli bir birebir örten dönüşüm de bulur.

Açık dönüşümler ve kapalı dönüşümler, açık ya da kapalı kümeleri aynı türden kümelere gönderir. Bir dönüşüm ailesi, bütün dönüşümleri sürekli yapan, tanım kümesi üzerinde en kaba bir topoloji ya da değer kümesi üzerinde en ince bir topoloji verir. Bölüm 3 alt uzayları, çarpımları ve bölüm uzaylarını bu yolla kurar. Bölüm dizilerle biter: sürekli dönüşümler limitleri korur, ama genel olarak bunun karşıtı bozulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- topolojik uzaylar arasındaki bir dönüşümün sürekli olduğunu açık kümelerle, kapalı kümelerle, komşuluklarla, bir tabanla ya da bir alt tabanla ispatlamak;
- bileşke, kısıtlama ve yapıştırma ile sürekli dönüşümler kurmak;
- basit durumlarda iki uzayın homeomorf olduğunu ispatlamak ve homeomorfizma olmayan sürekli birebir örten dönüşümler bulmak;
- bir dönüşümün açık ya da kapalı olup olmadığına karar vermek;
- bir dönüşüm ailesinin başlangıç ve varış topolojisini betimlemek ve evrensel özelliklerini kullanmak;
- genel bir uzayda dizilerin limitlerinin sürekliliği neden belirlemediğini açıklamak.

## Ön koşullar

Bölüm 1'den topolojileri, kapalı kümeleri, kapanışı, komşulukları, yakınsak dizileri, tabanları, alt tabanları ve topolojilerin karşılaştırılmasını bilmeniz gerekir (@def:tsp-topology, @def:tsp-closed, @def:tsp-closure, @def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-basis, @def:tsp-subbasis, @prop:tsp-subbasis-generates, @def:tsp-finer, @prop:tsp-cocountable-sequences). N3'ten metrik uzayların sürekli dönüşümlerini ve homeomorfizmalarını (@def:mcont-continuous, @thm:mcont-open-preimage, @def:mcont-homeomorphism, @prop:mcont-sequential) ve iki alıştırma için $\mathbb{R}$'nin bağlantılı alt kümelerini bilmeniz gerekir.
