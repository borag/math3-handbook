---
title: Limitler ve kolimitler
source: content/F6-category-theory/05-limits/index.md
source_hash: "ac18b062"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltler pek çok nesneyi tek bir tarifle kurdu. İki grubun çarpımı, iki uzayın çarpımı ve iki alt kümenin kesişimi, her biri parçalara giden dönüşümleri olan en iyi nesnedir. Kümelerin ayrık birleşimi, bir grubun bir normal alt gruba göre bölüm grubu ve iki çemberin kama toplamı ise her biri parçalardan gelen dönüşümleri olan en iyi nesnedir. @fig:lim-pushout içindeki resim sonuncusunu çizer: iki çember ve bir nokta, sekiz biçiminde yapıştırılır.

::: figure fig:lim-pushout {fig=f6-lim-pushout width=0.7}
İki çemberin kama toplamı, uzayların bir ileri itmesi olarak. Bir nokta her çemberin taban noktasına gider ve ileri itme iki çemberi bu noktada yapıştırır; sonuç sekiz biçimli $S^1 \vee S^1$ uzayıdır. Program her çemberi $n$ köşeli ve $n$ ayrıtlı bir devir çizgesi olarak modeller. Köşe kümelerini birleştir-bul ile yapıştırır. $n = 3, \dots, 12$ için $2n - 1$ köşe olduğunu, yapıştırılan köşenin derecesinin $4$ olduğunu ve köşe sayısı eksi ayrıt sayısının $-1$ olduğunu kontrol eder.
:::

Bu bölüm tarife tek bir ad verir. Bir kategorideki bir diyagram, küçük bir kategoriden, yani biçiminden çıkan bir funktördür. Diyagramın bir limiti, diyagrama giden uyumlu bir morfizma ailesi olan evrensel nesnedir; bir kolimiti ise diyagramdan gelen uyumlu bir morfizma ailesi olan evrensel nesnedir. Biçim iki nesneden oluşuyor ve hiç ok içermiyorsa limit çarpım, kolimit koçarpımdır. İki paralel okla bunlar eşitleyici ve koeşitleyicidir. Tek bir nesneye giden iki okla limit geri çekmedir. Tek bir nesneden çıkan iki okla kolimit ileri itmedir.

Bölüm 4'e göre bir limit, konilerin funktörünün bir temsilidir. Bu yüzden izdüşümlere uyan tek bir izomorfizma farkıyla tektir. Her limit, çarpımlar arasındaki iki morfizmanın bir eşitleyicisidir. Bu yüzden çarpımları ve eşitleyicileri olan bir kategorinin bütün limitleri vardır. Kümelerin, grupların, halkaların, modüllerin ve uzayların bütün limitleri ve bütün kolimitleri vardır. Cisimlerin ve pek çok başka kategorinin yoktur.

Son kısımlar hangi funktörlerin limitleri koruduğunu sorar. $\operatorname{Hom}(X, -)$ funktörü hepsini korur. Gruplardan kümelere giden unutkan funktör limitleri korur ama koçarpımları korumaz. Bir zincirin birleşimi gibi filtreli biçimler üzerindeki kolimitler kümelerde iyi davranır: sonlu limitlerle yer değiştirirler. `finlim` adlı bir Go paketi sonlu kümelerin sonlu diyagramlarının limitlerini ve kolimitlerini hesaplar. Evrensel özellikleri bütün konileri deneyerek kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kümelerde, gruplarda, değişmeli gruplarda, halkalarda, vektör uzaylarında, uzaylarda ve kısmi sıralı kümelerde son ve başlangıç nesnelerini, çarpımları ve koçarpımları bulmak;
- eşitleyicileri, koeşitleyicileri, geri çekmeleri ve ileri itmeleri hesaplamak ve geri çekmeler için yapıştırma lemmasını kullanmak;
- bir diyagramın limitini ve kolimitini tanımlamak, bir limitin tek bir izomorfizma farkıyla tek olduğunu ispatlamak ve kümelerde limitleri uyumlu aileler olarak hesaplamak;
- her limiti çarpımlardan ve eşitleyicilerden kurmak ve bir kategorinin tam olup olmadığına karar vermek;
- bir funktörün bir limiti koruyup korumadığına, yansıtıp yansıtmadığına ya da yaratıp yaratmadığına karar vermek ve bir funktör kategorisinde limitleri her nesnede hesaplamak;
- kümelerin filtreli kolimitlerini hesaplamak ve kümelerde bunların sonlu limitlerle yer değiştirdiğini ispatlamak;
- sonlu kümelerin sonlu diyagramlarının limitlerini ve kolimitlerini bir programla hesaplamak ve bir koniyi evrensel özellik için test etmek.

## Ön koşullar

Bölüm 1'den [[category|kategorilere]], [[monomorphism|monomorfizmalara]], bir [[preorder|ön sıralamanın]] kategorisine, [[opposite-category|karşıt kategoriye]], dualite ilkesine ve [[discrete-category|ayrık kategorilere]] ihtiyacınız var. Bölüm 2'den [[functor|funktörlere]], [[forgetful-functor|unutkan funktörlere]], [[hom-functor|hom-funktörlerine]], [[natural-transformation|doğal dönüşümlere]] ve [[functor-category|funktör kategorisine]] ihtiyacınız var. Bölüm 4'ten [[representable-functor|temsil edilebilir funktörlere]], [[universal-element|evrensel elemanlara]] ve bir temsilin tekliğine ihtiyacınız var. A3'ten [[direct-product|direkt çarpımlara]] (A3, Bölüm 7), [[quotient-group|bölüm gruplarına]] (A3, Bölüm 3) ve [[group-presentation|sunumlara]] (A3, Bölüm 11) ihtiyacınız var. A4'ten [[product-ring|halkaların çarpımına]] (A4, Bölüm 7) ihtiyacınız var. G1'den [[subspace-topology|alt uzay]], [[product-topology|çarpım]] ve [[quotient-topology|bölüm]] topolojilerine, [[wedge-sum|kama toplamına]] ve [[adjunction-space|yapıştırma uzayına]] (G1, Bölüm 3) ve [[initial-topology|başlangıç]] ve [[final-topology|varış]] topolojilerine (G1, Bölüm 2) ihtiyacınız var. F1'den [[quotient-set|bölüm kümelerine]] ve [[least-upper-bound|en küçük üst sınırlara]] (F1, Bölüm 6) ihtiyacınız var.
