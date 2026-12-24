---
title: Daldırmalar, h-ilkesi ve kürenin içini dışına çevirme
source: content/G9-differential-topology/11-immersions-h-principle/index.md
source_hash: "7b5a5b8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kürenin dış yüzünü kırmızıya, iç yüzünü maviye boyayın. Şimdi küreyi uzayda hareket ettirin. Küre kendi içinden geçebilir, ama pürüzsüz kalmalı ve üzerinde hiçbir zaman bir kat izi ya da sivri bir uç oluşmamalıdır. Mavi yüzü dışarı çıkarabilir misiniz? Düzlemdeki bir çember için bu olanaksızdır ve tek bir tam sayı kullanan kısa bir ispat bunu gösterir. Küre için bu olanaklıdır, ama ilk denemeler başarısız olur. @fig:hpri-opening, iki yarıyı birbirinin içinden iterseniz geriye ne kaldığını gösteriyor.

::: figure fig:hpri-opening {fig=g9-hpri-opening width=1.0}
Başarısız olan iki deneme. (a) Üst ve alt parçaları birbirinin içinden itilen bir çember. Geriye iki küçük ilmek kalır ve eğri yeniden bir çember olmadan önce bunların noktalara büzülmesi gerekir. (b) Yarıları birbirinin içinden itilen bir küre, kesilip açılmış hâlde. Kırmızı yüz artık içeridedir, ama dar bir ilmek bütün ekvator boyunca dolanır.
:::

İlk ispat bir resimden değil, genel bir teoremden geldi. Teorem, daha büyük boyutlu bir manifolda giden daldırmaların esnek olduğunu söyler: türevlerin doğrusal cebirinde bir engel yoksa, hiçbir engel yoktur. Bu bölüm teoremi oluklama ile ispatlar. Küçük ve hızlı dalgalar bir yüzeye istediğimiz eğimleri verir ve hiçbir noktayı uzağa taşımaz. Bölümün sonunda kürenin içini dışına çeviren bir hareket için bir formül de yazarız ve bir program bu harekette hiç kat izi olmadığını kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kapalı bir eğrinin dönme sayısını hesaplamak ve düzlemdeki iki eğrinin düzenli homotop olup olmadığına karar vermek;
- birinci türevler üzerindeki bir koşulu bir bağıntı olarak betimlemek ve biçimsel çözümleri çözümlerden ayırt etmek;
- açık bir kümede, başlangıcı ve ortalaması verilen pürüzsüz bir ilmek bulmak;
- bir dönüşümü bir yönde oluklamak ve dönüşümdeki ve türevlerindeki değişimi sınırlamak;
- bir bağıntının bol olup olmadığına karar vermek ve açık bol bağıntılar için h-ilkesini ispatlamak;
- daldırmaları birebir demet homomorfizmalarıyla sınıflandırmak ve kürenin içinin dışına çevrilebileceğini ispatlamak;
- başka esnek problemlerin ve esnek olmayan bir problemin adını vermek;
- bir dönüşüm ailesinde hiç kat izi olmadığını aralık aritmetiğiyle ispatlamak.

## Ön koşullar

G4'ten [[immersion|daldırmalara]] ve [[submersion|batırmalara]] (@def:sie-immersion, @def:sie-submersion), [[smooth-homotopy|pürüzsüz homotopilere]] (@def:pou-smooth-homotopy), [[smooth-partition-of-unity|birimin ayrışımlarına]] (@thm:pou-partition-exists) ve [[bundle-homomorphism|demet homomorfizmalarına]] ihtiyacınız var. G5'ten bir yolun gerçek doğruya yükseltmesine (@prop:fgrp-path-lifting), [[loop-degree|bir ilmeğin derecesine]] (@def:fgrp-loop-degree) ve [[covering-map|örtü dönüşümlerine]] ihtiyacınız var. Bölüm 1'den $\mathbb{R}^K$ içindeki kapalı gömmelere (@thm:msrd-whitney), Bölüm 2'den de jetlere (@def:trnv-jet) ve sürekli dönüşümlere pürüzsüz dönüşümlerle yaklaşmaya (@thm:trnv-whitney-approximation) ihtiyacınız var. Bölüm 3-8 kullanılmaz.

Kendi başınıza okuyorsanız @sec:hpri-opening kısmından @sec:hpri-immersions kısmına kadar sırayla ilerleyin: bu kısımlar ana yoldur. İlk okumada @lem:hpri-loop ifadesini ve @thm:hpri-ample ispatının global parçasını kabul edebilir, @sec:hpri-immersions kısmında kürenin içinin dışına çevrilmesini gördükten sonra bunlara geri dönebilirsiniz. @sec:hpri-flexible ve @sec:hpri-computing bekleyebilir ve bunlar birbirine bağlı değildir.
