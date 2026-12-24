---
title: Notlar
source: content/D1-discrete-mathematics/10-connectivity/notes.md
source_hash: "dd3e341a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler 1736'da, derecesi tek sayı olan en çok iki köşesi olan bağlantılı bir çoklu çizgenin bütün ayrıtlarından geçen bir patikası olduğunu söyledi ama bunu ispatlamadı [@euler1741]. İspatı, kapalı patikaları birbirine ekleyerek Hierholzer verdi. Hierholzer 1871'de öldü ve meslektaşı Wiener makaleyi 1873'te, bir konuşmadan aklında kalanlara dayanarak yazdı [@hierholzer1873].

Hamilton, oyununun arkasındaki ikosyen hesabını 1856'da buldu ve İkosyen oyununu 1857'de gösterdi. Kirkman, Hamilton'un ilk çalışmasından bir yıl önce, 1855'te bütün çokyüzlülerde böyle döngülerin bulunup bulunmadığını sormuştu [@kirkman1856]. Dirac derece koşulunu 1952'de ispatladı [@dirac1952], Ore ise onu 1960'ta köşe ikilileri üzerine kurulu bir koşulla değiştirdi [@ore1960]. Bondy ve Chvátal 1976'da kapanışı buldu [@bondy1976] ve daha eski birçok koşul ondan çıkar. Karp, 1972'de Hamilton döngüsü problemini ilk NP-tam problemleri arasında sıraladı.

Genişlik öncelikli arama, Moore'un labirentler üzerine 1957'de bir konuşma olarak sunduğu ve 1959'da basılan çalışmasında [@moore1959] ve Lee'nin 1961'de tellerin yönlendirilmesi üzerine çalışmasında [@lee1961] görülür. Tarry 1895'te, her koridordan her yönde bir kez geçen, bir labirentte yürümek için bir kural verdi [@tarry1895]. Derinlik öncelikli arama, onun kuralının özel bir durumunu izler. Hopcroft ve Tarjan 1970'lerin başında, derinlik öncelikli aramanın doğrusal zamanda ne kadar çok şey bulabildiğini gösterdi. Bunların arasında @sec:depth-first-search kısmındaki köprüler de vardır [@tarjan1972].

## Buradan nereye

Bölüm 11, döngüsü olmayan bağlantılı çizgeleri, yani ağaçları inceler. Bu bölümdeki arama ağaçları bunlara örnektir. Bölüm 12, eşlemeleri bulmak için iki tür ayrıt arasında değişen yolları kullanır. Bölüm 13 çizgeleri boyar ve bir çizge ancak ve ancak iki parçalıysa iki renkle boyanabilir. A1'de komşuluk matrisinin kuvvetleri yürüyüşleri sayar, P1'de ise bir gezgin çizge üzerinde rastgele hareket eder. Ağırlıklı çizgelerde en kısa yollar, Dijkstra algoritmasında olduğu gibi, algoritmalar üzerine sonraki bir cilde aittir. NP-tamlık teorisi de öyledir.

## Başka kitaplar

[@west2001, Kısım 1.2 ve 7.2] yürüyüşleri, bağlantılılığı, Euler devrelerini ve Hamilton döngülerini birçok alıştırmayla ele alır. [@bondy2008, Bölüm 3, 6 ve 18] aynı konuları, kapanış da dahil, derinlemesine işler. [@diestel2017, Bölüm 1 ve 10] kısa ve yoğundur. [@lovasz2003, Bölüm 7] daha yumuşak bir başlangıçtır.
