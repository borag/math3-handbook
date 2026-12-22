---
title: Hiperbolik kümeler ve Smale at nalı
source: content/N10-dynamical-systems/09-horseshoe/index.md
source_hash: "b2590498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kare alın, genişliğini üç katına çıkarana kadar uzatın, yüksekliğini üçte birine kadar sıkıştırın, uzun şeridi at nalı biçiminde bükün ve karenin üzerine geri yatırın. @fig:hors-opening sonucu gösteriyor. At nalının iki bacağı kareyi iki yatay şerit olarak keser ve bu şeritler iki düşey şeritten gelir. Bir adım ileri ve bir adım geri karede kalan bir nokta, bir düşey şeridin bir yatay şeritle kesiştiği dört kutudan birinde bulunur. Her kutuya iki sembolle ad verin: noktanın şimdi içinde bulunduğu şerit ve geldiği şerit. Yapıyı daha çok adım için tekrarlayın: sonsuza dek kalan noktalar bir Cantor kümesi oluşturur ve her noktanın adı, iki yönde de sonsuz bir sembol dizisidir.

::: figure fig:hors-opening {fig=n10-hors-opening panels=2 width=1.0}
@def:hors-horseshoe içindeki at nalı dönüşümü. (a) $V_0$ ve $V_1$ düşey şeritleriyle ve aralarındaki orta şeritle birim kare $S$. (b) $f(S)$ görüntüsü: $H_0 = f(V_0)$ ve $H_1 = f(V_1)$ yatay şeritleri $S$ içindedir; orta şeridin görüntüsü olan büküm ise dışındadır. $V_i \cap H_j$ biçimindeki dört kutu, bir adım ileri ve bir adım geri $S$ içinde kalan noktaları içerir. Bir kutu $s_{-1} s_0$ ile adlandırılır; burada $s_{-1} = j$ ve $s_0 = i$ olur.
:::

Smale bu dönüşümü ortaya koydu ve onun, Bölüm 8'deki iki yönlü kaydırmanın kılık değiştirmiş hâli olduğunu gösterdi [@smale1965]. Dönüşüm tersinirdir ve basit bir resimle verilir. Yine de her periyotta bir periyodik yörüngesi, yoğun bir yörüngesi ve ne kadar yakın başlarsa başlasın birbirinden ayrılan yörüngeleri vardır. Bunların hepsi dönüşümdeki küçük değişikliklerde korunur, çünkü dönüşüm Cantor kümesinin her noktasında bir yönde uzatır, başka bir yönde büzer. Böyle bir kümeye hiperbolik küme denir. Bu kavram, Bölüm 2 ve 3'teki hiperbolik sabit noktaları, karmaşık dinamiğe sahip kümelere genişletir. Aynı at nalı, parametresinin büyük değerleri için Hénon dönüşümünde, Bölüm 3'teki her transversal homoklinik noktanın yakınında ve üç boyutlu akışlarda ortaya çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir karenin at nalı dönüşümünü kurmak ve değişmez kümesini iki Cantor kümesinin çarpımı olarak betimlemek;
- değişmez kümenin noktalarını iki yönlü dizilerle kodlamak ve kodlamanın iki yönlü kaydırmaya bir eşleniklik olduğunu ispatlamak;
- hiperbolik kümeleri tanımlamak, bir kümenin değişmez konilerle hiperbolik olduğunu ispatlamak ve kedi dönüşümünü bir Anosov difeomorfizması olarak tanımak;
- bir hiperbolik kümenin yerel kararlı ve kararsız manifoldlarını, yerel çarpım yapısını ve ekspansifliğini ifade etmek;
- büyük $a$ için Hénon dönüşümünün bir at nalı içerdiğini diziler üzerinde bir büzülmeyle ispatlamak ve at nalının küçük pertürbasyonlarda korunduğunu göstermek;
- Hénon at nalının periyodik yörüngelerini kodlarından, değişmez kümesinin kutularını da aralık aritmetiğiyle hesaplamak;
- bir transversal homoklinik noktanın neden bir at nalı verdiğini ve at nallarının akışlarda nerede ortaya çıktığını açıklamak.

## Ön koşullar

Bölüm 2'den hiperbolik sabit noktalar ve doğrusal dönüşümler (@def:hgr-hyperbolic-fixed-point, @def:hgr-hyperbolic-linear), uyarlanmış norm (@thm:hgr-adapted-norm) ve Hénon dönüşümü (@ex:hgr-henon) gerekir. Bölüm 3'ten koniler (@def:stm-cone), kararsız manifold teoremi (@thm:stm-unstable-manifold), homoklinik noktalar ve transversallik (@def:stm-homoclinic-point, @def:stm-transverse, @prop:stm-homoclinic-accumulates) ve Melnikov teoremi (@thm:stm-melnikov) gerekir. Bölüm 4'ten kedi dönüşümü ve ekspansif dönüşümler (@def:sst-cat-map, @def:sst-expansive, @prop:sst-expansive) gerekir. Bölüm 8'den kaydırma ve iki yönlü kaydırma (@thm:symb-shift, @prop:symb-two-sided) gerekir. N3'ten Cantor kümesi (@def:cpt-cantor-set, @thm:cpt-cantor-set) ve büzülme dönüşümü ilkesi (@thm:cmap-banach) gerekir.
