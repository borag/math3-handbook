---
title: Kombinatoryal geometri
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/index.md
source_hash: "aaf3d0cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzleme, hiçbir üçü bir doğru üzerinde olmayan yedi nokta koyun. Bu noktalardan birinin, yani pivotun, içinden bir doğru çizin ve doğruyu saat yönünde döndürün. Doğru ikinci bir noktaya ulaştığında o nokta yeni pivot olur ve doğru onun çevresinde dönmeyi sürdürür. @fig:cgeo-opening böyle bir yel değirmenini üç anda gösteriyor. İlk pivotu ve ilk doğruyu, her nokta tekrar tekrar pivot olacak biçimde seçebilir miyiz? Bu, 2011 olimpiyatının 2. problemidir ve cevap evettir. İspat, doğrunun her iki tarafındaki noktaları sayar.

::: figure fig:cgeo-opening {fig=d11-cgeo-opening}
Hiçbir üçü bir doğru üzerinde olmayan yedi nokta üzerindeki yel değirmeni. Solda: doğru $P$ pivotunun çevresinde saat yönünde döner ve her iki tarafında üçer nokta vardır. Ortada: doğru $Q$ noktasına ulaşır. Sağda: $Q$ yeni pivottur ve doğru onun çevresinde dönmeyi sürdürür, yine her iki tarafında üçer nokta vardır.
:::

Bu bölümün problemleri nokta, doğru ve çokgenler hakkındadır ama argümanları önceki bölümlerden gelir: ekstremal bir seçim, bir değişmez, bir sayım, bir boyama ve tümevarım. Çok az geometri gerekir. Doğruları ve onların iki tarafını, açıları, alanları ve bir üçgenin ile bir yarı düzlemin, kendi iki noktası arasındaki her doğru parçasını içerdiği gerçeğini kullanırız.

Kısım 1, sonlu bir kümenin hangi noktalarının dışbükey örtüsünün köşeleri olduğuna karar verir ve örtüyü monoton zincirle hesaplar. Kısım 2 doğruların oluşturduğu bölgeleri sayar ve 2013 olimpiyatının kırmızı ve mavi noktalarını ayırır. Kısım 3 doğruları noktaların çevresinde döndürür: yel değirmenini çözer ve bir kırmızı ile bir mavi noktadan geçen, iki rengi de yarıya bölen bir doğru bulur. Kısım 4 çokgenleri üçgenlere keser, köşelerini boyar ve sanat galerisi teoremini ispatlar; 2006 olimpiyatının 2006 kenarlı çokgeniyle biter. Kısım 5 üçgenleri birbirine yapıştırarak bir kafes çokgeninin alanı için Pick formülünü ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir kümenin hangi noktalarının dışbükey örtüsünün köşesi olduğuna karar vermek ve örtüyü monoton zincirle hesaplamak;
- genel konumdaki doğruların bölgelerini ve sınırlı bölgelerini saymak, iki renkli noktaları doğrularla ayırmak;
- dönen bir doğruyu izlemek ve iki tarafındaki nokta sayılarını bir değişmez olarak kullanmak;
- her çokgeni köşegenlerle üçgenlere kesmek, köşelerini üç renkle boyamak ve bir galeriye nöbetçileri yerleştirmek;
- Pick formülünü ispatlamak ve hangi kafes noktalarının orijinden görüldüğüne karar vermek.

## Ön koşullar

Bölüm 4'teki [[extremal-principle|ekstremal ilkeyi]], Bölüm 5'teki [[pigeonhole-principle|güvercin yuvası ilkesini]] ve @prop:php-klein ile verilen beş noktayı, ayrıca [[proof-by-induction|tümevarımı]] bilmeniz gerekir. D1'den @prop:lines-regions ile verilen düzlemdeki doğruları, [[tree|ağaçları]] ve çokgenler için Jordan eğri teoremiyle (@thm:col-jordan) birlikte [[planar-graph|düzlem çizgelerini]] bilmeniz gerekir. Kısım 5, [[greatest-common-divisor|en büyük ortak böleni]] ve [[chinese-remainder-theorem|Çin kalan teoremini]] kullanır. Dışbükey çokgenleri, dışbükey örtüleri ve genel konumu, tanımları metinde verilen çalışma kavramları olarak kullanırız.
