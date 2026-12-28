---
title: "Eşlemeler ve Edmonds algoritması"
source: content/C7-combinatorial-optimization/05-weighted-matchings/index.md
source_hash: "077cef5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Haritamızın sekiz kasabasında sekiz arkadaş yaşıyor. Her birine bir eş bulunacak ve bir çiftin iki eşi buluşmak istiyor. Bütün çiftlerin birlikte gittiği yol olabildiğince kısa olsun. @fig:wmat-opening, toplamı 18 km olan dört çifti gösteriyor. Daha iyi bir seçim var mı? Bütün eşleştirmelerin listesi bunu cevaplardı ve bu listenin 105 satırı var. Resimdeki gri şekiller de cevabı verir ve onları bir dakikada kontrol edebilirsiniz.

::: figure fig:wmat-opening {fig=c7-wmat-opening width=0.8}
Kalın çizilmiş dört çiftle birlikte harita ve her kasabanın çevresinde bir çember. Haritadaki uzaklıklar iki eksen boyunca ölçülür, bu yüzden bir çember, bir köşesi üzerinde duran bir karedir. A ve F çevresindeki çemberlerin yarıçapı 3, öbür altısının yarıçapı 2'dir. Hiçbir ikisi örtüşmez ve yarıçapların toplamı 18'dir.
:::

İki kasabayı birleştiren bir yol her iki çemberden de çıkmak zorundadır, bu yüzden uzunluğu en az iki yarıçapın toplamı kadardır. Bir eşleştirmenin dört yolu sekiz çemberin hepsinden çıkar. Demek ki hiçbir eşleştirmenin yolu 18 km'den kısa değildir.

Böyle bir ispat, dual bir doğrusal programın bir çözümüdür. Bu bölümde en kısa eşleştirmeyi ve çemberleri birlikte arıyoruz. Çemberlerin bazen yetmediğini göreceğiz. O zaman üye sayısı tek olan bir kasaba kümesinin çevresine bir hendek kazılır. Jack Edmonds 1965'te, çemberlerle hendeklerin birlikte her zaman bir ispat verdiğini ve hızlı bir algoritmanın onları bulduğunu gösterdi.

Kısım 5.1 sekiz kasabayı inceler. Kısım 5.2 iki taraflı çizgeleri ele alır; orada her kişi bir iş alır ve çemberlerin yerine fiyatlar geçer. Kısım 5.3 en büyük eşlemeyi bulan çiçek algoritmasına yeniden bakar ve adımlarını sayar. Kısım 5.4 hendekleri bulur. Kısım 5.5 ve 5.6'da Edmonds algoritması ve onun işe yaradığının ispatı vardır. Kısım 5.7 onunla iki yakın problemi çözer. Kısım 5.8'de bir postacı bir kasabanın bütün sokaklarından geçer ve olabildiğince az sokaktan iki kez geçmek ister. Kısım 5.9 programları çalıştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir mükemmel eşlemenin en ucuz olduğunu çemberlerle, fiyatlarla ya da hendeklerle ispatlamak;
- bir atama problemini Macar yöntemiyle elle çözmek ve yöntemin neden durduğunu söylemek;
- en büyük eşlemeyi bulan çiçek algoritmasının adımlarını saymak;
- Edmonds algoritmasını küçük bir çizgede çalıştırmak: ağaçlar büyütmek, dual çözümü değiştirmek, çiçekleri büzmek ve açmak;
- algoritmanın bir en ucuz mükemmel eşleme bulduğunu ya da böyle bir eşlemenin olmadığını gösterdiğini ispatlamak;
- en ağır eşlemeler, ayrıt örtüleri, T-birleşimleri ve bir postacının yürüyüşü hakkındaki soruları mükemmel eşlemeler hakkındaki sorulara dönüştürmek.

## Ön koşullar

D1'den [[matching|eşlemeler]] (@def:matching), [[perfect-matching|mükemmel eşlemeler]] (@def:perfect-matching) ve bütün ayrıtlardan geçen kapalı yürüyüşler (@thm:euler-trail) gerekir. D3'ten alterne ağaçlarıyla birlikte çiçek algoritması (@alg:gmat-blossom) gerekir. D12'den bütün köşe çiftleri arasındaki en kısa yollar (@thm:gra-floyd-warshall) gerekir. Bölüm 1'den indirgemeler (@prop:gopt-matching-transform), Bölüm 2'den de bir doğrusal programın duali (@prop:pldy-duality) gerekir.
