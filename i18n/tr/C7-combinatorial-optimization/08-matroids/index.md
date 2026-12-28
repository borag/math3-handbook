---
title: Matroid optimizasyonu ve matroid kesişimi
source: content/C7-combinatorial-optimization/08-matroids/index.md
source_hash: "14b7e19f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı köy bir bisiklet yolları ağı istiyor. Dokuz bisiklet yolu olanaklıdır ve beş firma bunları yapmayı öneriyor. Her bisiklet yolu bir firmaya aittir. Meclisin iki kuralı vardır. Bisiklet yolları, olabildiğince az sayıda olmak üzere, bütün köyleri birbirine bağlamalıdır. Ayrıca bir firmanın fazla iş aldığını kimse söyleyemesin diye her firma en çok bir bisiklet yolu yapabilir. İki kural birlikte sağlanabilir mi? @fig:mati-opening bisiklet yollarını gösterir. Bir bisiklet yolunun üzerindeki sayı onun firmasıdır.

::: figure fig:mati-opening {fig=c7-mati-opening width=0.95}
Altı köy, a'dan i'ye kadar dokuz olası bisiklet yolu ve her birinin firması. Solda kalın a, b, c, d birbiri ardına alınmıştır ve beşinci bir bisiklet yolu eklenemez. Sağda kalın c, e, f, g, h bütün köyleri birbirine bağlar ve beş firmanın her biri bunlardan birini yapar.
:::

Döngüsü olmayan bir bisiklet yolları kümesi ve firmaları farklı olan bir bisiklet yolları kümesi, ikisi de iyi bilinen bir türden iyi kümelerdir. Her tür bir *matroid*dir ve bir matroid için açgözlü algoritma her zaman başarılı olur. İki kural birlikteyken, soldaki resimde görüldüğü gibi takılıp kalabilir. Yeni bir fikrin gerektiği nokta budur: daha iyi bir ilk seçim değil, seçimi onaran bir değiştirmeler zinciri. Buradaki zincir üç bisiklet yolunu geri alır ve dört tane ekler.

Aynı yöntem ilk bakışta farklı görünen problemleri çözer. İki parçalı bir çizgede eşlemeler bulur. Bir çizgeye kapsayan ağaçlar paketler ve bir çizgeyi ormanlarla örter. Ve her durduğunda, daha büyük bir çözüm olmadığını ispatlayan küçük bir sertifika verir.

Bir matroid kolaydır ve iki matroidin üstesinden bu bölümle gelinebilir. Üç matroidle problem NP-zordur. Demek ki bir sınırda çalışıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük matroidlerin ranklarını, devrelerini, duallerini ve minörlerini hesaplamak;
- açgözlü algoritmadan bir optimallik ispatı okumak;
- iki matroidin daha büyük bir ortak bağımsız kümesi olmadığını bir $S$ kümesiyle ispatlamak;
- değiştirme çizgesini çizmek ve bir çözümü bir en kısa yol boyunca iyileştirmek;
- bir çizgenin ortak ayrıtı olmayan kaç kapsayan ağacı olduğuna ve onu kaç ormanın örttüğüne karar vermek;
- ortak bir tabanın en ağır olduğunu ispatlamak için ağırlıkları iki parçaya bölmek;
- iki matroid hakkındaki problemleri tanımak ve üç matroidin neden fazla olduğunu söylemek.

## Ön koşullar

D12'den bir [[matroid]]in tanımı (@def:grd-matroid), tabanları (@def:grd-matroid-base), [[graphic-matroid|bir çizgenin matroidi]] (@prop:grd-graphic-is-matroid) ve açgözlü algoritma (@alg:grd-matroid-greedy) gerekir. Bölüm 2'den dualite (@prop:pldy-duality) ve tümüyle dual tam sayılı sistemler (@def:pldy-tdi) gerekir. Bölüm 3'te kapsayan ağaç politopu (@thm:spst-tree-polytope), Bölüm 7'de [[totally-unimodular-matrix|tümüyle unimodüler matrisler]] (@def:tuni-tu) vardır. D1'den ormanlardaki ayrıt sayıları (@prop:tree-forest-edges) ile Kőnig ve Hall teoremleri (@thm:konig, @thm:hall) gerekir. D3'ten bir düzlem çizgesinin duali (@def:kur-dual) gerekir. Kısım 8.9 [[np-complete|NP-tam]] problemler kullanır.
