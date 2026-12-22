---
title: Eşlemeler ve işaret değiştiren involüsyonlar
source: content/D2-combinatorics/01-involutions/index.md
source_hash: "0a3d2de9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yarı uzunluğu 4 olan 14 Dyck yolu vardır ve @fig:invol-opening içindeki resim bu yolları eksene ilk döndükleri yere göre ayırır. Dört sınıfta 5, 2, 2 ve 5 yol bulunur. D1'deki bir formül bu sayıları $C_k C_{3-k}$ olarak verir, ama bir dönüşüm bunları açıklar: ilk dönüşten önceki parça ile sonraki parçanın yerini değiştirin. Bu bölüm dönüşümlerle yapılan ispatları ve bunların işaretli toplamlar için olan eşini anlatır. İşaret değiştiren bir involüsyon her pozitif terimi bir negatif terimle eşler, böylece yalnızca eşlenmemiş terimler kalır.

::: figure fig:invol-opening {fig=d2-invol-opening width=1.0}
Yarı uzunluğu 4 olan 14 Dyck yolu, eksene ilk dönüşlerine göre (2, 4, 6 ya da 8 numaralı adımda) renklendirilmiştir. Büyük nokta bu dönüşü gösterir. Sınıflarda $5 = C_0C_3$, $2 = C_1C_2$, $2 = C_2C_1$ ve $5 = C_3C_0$ yol vardır.
:::

Bölüm, D1'deki eşleme yoluyla ispatlarla başlar ve bunlara ağırlıklar ekler, böylece tek bir dönüşüm üreteç fonksiyonlar arasındaki bir özdeşliği ispatlar. Sonra işaretleri ekler. İşaretli toplamın sabit noktaların işaretli sayısına eşit olduğunu söyleyen tek bir teorem; binom katsayılarının alterne toplamlarını, tek hamlede içerme ve dışlama ilkesini ve Gessel'in Vandermonde determinantına turnuvalarla verdiği ispatı verir. Garsia ve Milne'in involüsyon ilkesi iki involüsyonu ve bir eşlemeyi bir eşlemeye dönüştürür. Son kısım beş Catalan ailesini açık dönüşümlerle birleştirir ve Catalan formülünün üçüncü bir ispatını veren devir lemmasını ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağırlığı koruyan bir eşlemeyle üreteç fonksiyonlar arasındaki bir özdeşliği ispatlamak;
- işaret değiştiren bir involüsyonla alterne bir toplamı hesaplamak ve bir dönüşümün involüsyon olduğunu program yardımıyla kontrol etmek;
- içerme ve dışlama ilkesini, düzensiz sıralama formülünü ve binom ters çevirmesini tek bir involüsyonla ispatlamak;
- Vandermonde determinantını Gessel'in turnuvalar üzerindeki involüsyonuyla ispatlamak;
- involüsyon ilkesini uygulamak ve neden bir eşleme verdiğini açıklamak;
- Dyck yolları, düzlem ağaçları, ikili ağaçlar, üçgenlemeler ve kesişmeyen bölüntüler arasında geçiş yapmak;
- devir lemmasını kelimeleri saymak için kullanmak ve ondan Catalan formülünü ve oy sayımı teoremini türetmek.

## Ön koşullar

D1'den [[bijective-proof|eşleme yoluyla ispat]]ları ve [[vandermonde-identity|Vandermonde özdeşliği]]ni (Bölüm 3), [[inclusion-exclusion|içerme ve dışlama ilkesi]]ni ve [[derangement|düzensiz sıralama]]ları (Bölüm 5) ve [[catalan-number|Catalan sayıları]]nı ve ailelerini (Bölüm 7, Kısım 4) bilmeniz gerekir. A1'den, permütasyonlar üzerinde işaretli bir toplam olarak [[determinant|determinant]]ı (Bölüm 7, Kısım 4) bilmeniz gerekir. F1'den [[bijective|eşlemeleri]] ve tümevarımı bilmeniz gerekir.
