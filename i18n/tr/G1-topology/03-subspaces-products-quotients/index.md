---
title: Alt uzaylar, çarpımlar ve bölüm uzayları
source: content/G1-topology/03-subspaces-products-quotients/index.md
source_hash: "8c01b675"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıt kareyi alın ve üst kenarını alt kenarına yapıştırın: bir tüp elde edersiniz. Sonra tüpü bükün ve iki uç çemberini yapıştırın: bir halkanın yüzeyini, yani simidi elde edersiniz. Topoloji bunu kesin hâle getirir. Yapıştırılmış kare, noktaların sınıflarından oluşan bir kümedir ve her noktayı kendi sınıfına gönderen dönüşümü sürekli yapan en ince topolojiyi alır. @fig:spq-opening içindeki resim kareyi ve simidi gösterir.

::: figure fig:spq-opening {fig=g1-spq-opening width=1}
(a) Kenarları işaretlenmiş bir kare: iki $a$ kenarı okları çakışacak biçimde yapıştırılır, iki $b$ kenarı da öyle. (b) Sonuç simittir. $a$ kenarı deliğin çevresinde bir çembere, $b$ kenarı tüpün çevresinde bir çembere dönüşür.
:::

Bu bölüm eski uzaylardan yeni uzayları üç yolla kurar. Bir uzayın bir alt kümesi, açık kümelerin izleriyle bir uzaydır. Uzayların bir çarpımı, izdüşümleri sürekli yapan en kaba topolojiyle bir uzaydır. Bir uzayın bir denklik bağıntısına göre bir bölüm uzayı, bölüm dönüşümünü sürekli yapan en ince topolojiyle bir uzaydır. Bunlar Bölüm 2'deki başlangıç ve varış topolojileridir. Her birinin, içine ya da dışına giden hangi dönüşümlerin sürekli olduğunu söyleyen bir evrensel özelliği vardır.

Bölüm uzaylarıyla uzayları yapıştırırız. Simit, Möbius şeridi, Klein şişesi ve projektif düzlem bir kareden elde edilir. Sınırı bir noktaya büzülmüş bir disk bir küredir ve bir noktada birleştirilen iki çember bir sekiz rakamı oluşturur. Bölüm, uzaylar üzerinde etki eden topolojik gruplarla ve bu etkilerin yörünge uzaylarıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir alt uzayın açık ve kapalı kümelerini bulmak ve alt uzay topolojisinin evrensel özelliğini kullanmak;
- çarpım topolojisini ve kutu topolojisini tabanlarla betimlemek ve bir çarpımın içine giden bir dönüşümün ne zaman sürekli olduğuna karar vermek;
- bölüm topolojisini betimlemek, bir dönüşümün bölüm dönüşümü olduğunu ispatlamak ve bölüm uzaylarının evrensel özelliğini kullanmak;
- simidi, Möbius şeridini, Klein şişesini, projektif düzlemi, kama toplamlarını, konileri ve süspansiyonları yapıştırarak kurmak;
- topolojik gruplara ve yörünge uzaylarına örnekler vermek.

## Ön koşullar

Bölüm 1'den topolojileri, kapalı kümeleri, kapanışı, komşulukları, yakınsamayı ve tabanları bilmeniz gerekir (@def:tsp-topology, @def:tsp-closed, @def:tsp-closure, @def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-basis, @thm:tsp-basis-criterion). Bölüm 2'den sürekli dönüşümleri, homeomorfizmaları, gömmeleri, açık ve kapalı dönüşümleri, başlangıç ve varış topolojilerini bilmeniz gerekir (@def:tmap-continuous, @def:tmap-homeomorphism, @def:tmap-embedding, @def:tmap-open-map, @thm:tmap-initial-universal, @thm:tmap-final-universal). F1'den denklik bağıntılarını ve bölüm kümelerini bilmeniz gerekir (@def:quotient-set). N3'ten bir metrik alt uzayın açık kümelerini, çarpım metriklerini ve $\mathbb{R}^n$ içindeki kompakt kümeleri bilmeniz gerekir (@prop:mtop-relatively-open, @def:ms-product-metric, @thm:cpt-heine-borel).
