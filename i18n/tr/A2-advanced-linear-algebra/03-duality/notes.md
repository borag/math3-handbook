---
title: Notlar
source: content/A2-advanced-linear-algebra/03-duality/notes.md
source_hash: "58fe4b5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün en eski kısmı son kısmıdır. Edward Waring, @eq:dual-lagrange interpolasyon formülünü 1779'da düğümlerdeki değerler üzerinden çarpımların toplamı olarak yayımladı [@waring1779]. Euler bu formülü 1783'te kullandı, Lagrange da 1795 tarihli derslerinde yeniden verdi. Bu yüzden formül onun adını taşır. Newton ve Cotes, Simpson kuralı gibi kuralların ağırlıklarını 1700 civarında, interpolasyon polinomunun integralini alarak bulmuştu. Gauss 1814'te düğümler serbestçe seçilirse kesinlik derecesinin iki katına çıktığını gösterdi. @exr:dual-gauss-two-point alıştırmasında bu etki görülür.

Doğrusal fonksiyoneller daha sonra, analizden geldi. 1900 civarında Volterra, Hadamard ve Fréchet, argümanları kendileri de fonksiyon olan fonksiyonları inceledi. Hadamard bunlara fonksiyonel adını verdi. Frigyes Riesz 1909'da, bir aralıktaki sürekli fonksiyonlar üzerindeki sürekli fonksiyonellerin integraller olduğunu gösterdi. Banach ve okulu, 1920'lerde ve 1930'larda normlu bir uzayın dualini merkezî bir araç hâline getirdi. Sonlu boyutlu uzaylar için dual uzay, dual taban ve sıfırlayan bugünkü biçimlerini 1940'ların ve 1950'lerin ders kitaplarında aldı. Halmos, sonlu boyutlu uzaylar üzerine yazdığı kitabını bunların etrafında kurdu [@halmos1958]. Amacı, okuru Hilbert uzaylarına hazırlamaktı. İkinci dualin “doğal” olup dualin doğal olmaması, Eilenberg ile Mac Lane'in 1945'te doğal dönüşümleri tanıttığı örneklerden biriydi.

## Buradan nereye

Bölüm 8, $V^{*}$ ile $V$'yi bir iç çarpım üzerinden karşılaştırır. Orada her fonksiyonel, bir $u$ vektörü için $v \mapsto \langle v, u \rangle$ biçimindedir ve dual dönüşüm $T^{*}$ eşlenik operatörü olur. Bölüm 10, $V \to V^{*}$ dönüşümleri olan çift doğrusal formları inceler. Bölüm 11 ise elemanları fonksiyonellerle eşleşen tensör çarpımlarını kurar. Analizde bir fonksiyon uzayının duali ölçüleri ve dağılımları içerir ve Hahn-Banach teoremi, bu bölümde kullandığımız taban genişletmesinin yerini alır. Sayısal analiz, interpolasyon, kuadratür ve sonlu elemanlar yöntemleri için değerlendirme fonksiyonellerinden oluşan dual tabanı kullanır.

## Başka kitaplar

[@roman2008, Bölüm 3] dual uzayı ve sıfırlayanı her boyutta ele alır ve @exr:dual-erdos-kaplansky sonucunu içerir. [@halmos1958, Bölüm 1] sonlu boyutta dual uzayların ve sıfırlayanların klasik bir anlatımıdır ve aynı kitabın Bölüm 2'si dual dönüşümü ekler. [@axler2024, Bölüm 3] dualiteyi Kısım 3F'de, dual dönüşüm ve devrikin rankıyla birlikte işler. [@hoffmankunze1971, Bölüm 3] aynı teoriyi çok sayıda matris hesabıyla verir ve Lagrange interpolasyonuna uygular. [@lang2002, Bölüm 6] cisim genişlemelerini incelemek için @exr:dual-trace-form-field içindeki iz formunu kullanır.
