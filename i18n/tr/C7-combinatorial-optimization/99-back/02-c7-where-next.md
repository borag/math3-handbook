---
title: Sonraki adım
source: content/C7-combinatorial-optimization/99-back/02-c7-where-next.md
source_hash: "e6a15c68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir çizge üzerindeki bir probleme bakıp üç soru sorabilirsiniz. Çözümleri hangi politopu gerer? Onu ya da en azından bir parçasını hangi eşitsizlikler betimler? Dual program ne söyler? Kolay problemler için cevaplar bir algoritma ve sonucunun en iyisi olduğunun bir ispatını verir. Zor olanlar için bir sınır verirler ve iyi bir algoritma bu sınıra yakın kalır. Bu sorular başka birkaç kitaba götürür.

## C32 Yarı Tanımlı Programlama ve Kareler Toplamları

Bölüm 11 bir yarı tanımlı programı yuvarladı. C32 polinomlardan başlar: bir polinom bir kareler toplamıysa hiçbir yerde negatif değildir ve bir yarı tanımlı program kareleri bulabilir. Bu, adım adım daha iyi olan bir gevşetmeler dizisi verir. Kısım 11.2'nin gevşetmesi, en büyük kesim için bunların ilkidir. C32'nin dönüm noktası Putinar teoremi ve bu dizinin yakınsamasıdır. C17 ve G7'yi de gerektirir.

## C33 Tam Sayılı Programlama

Bölüm 7 bir çokyüzlüden köşeler kesti ve Kısım 7.8 zor koşullara bir fiyat koydu. C33 kesmelerin tam teorisini kurar ve onları dallanmayla birleştirir. Sonra yönteme kafesleri ekler. Dönüm noktası Lenstra teoremidir: sabit sayıda değişken için bir tam sayılı program polinom zamanda çözülebilir.

## C34 Mekanizma Tasarımı

Bu kitabın birçok dual değişkeni fiyattır. C34'te mallar ve değerler, doğruyu söylemeyebilecek insanlara aittir ve oyunun kuralları dürüstlüğü en iyi seçim yapmak zorundadır. Atamalar ve dualite orada, önce bir mal için, sonra birçok mal için açık artırmalarda geri döner. C21'i de gerektirir.

## D13 Kısmi Sıralı Kümeler, Kafesler ve Matroidler

Bölüm 8 matroidleri optimize etmek için kullandı. D13 onların yapısını inceler: düzlüklerin kafesini, hangi matroidlerin vektörlerden geldiğini ve sayan polinomları. Dönüm noktası, bir hiperdüzlem düzenlemesinin bölgelerini sayan Zaslavsky teoremidir.

## D14 Hesaplama Karmaşıklığı

Bölüm 10, 11 ve 12, P = NP olmadıkça ya da bir sanı yanlış olmadıkça bazı oranlara ulaşılamayacağını ifade etti. D14 bu türden ilk sonuçları ispatlar. Dönüm noktası PCP teoremidir: NP'deki bir problemin her “evet”inin, bir doğrulayıcının sabit sayıda rastgele yerde test edebileceği bir ispatı vardır.

## D15 Rastgele Algoritmalar ve P8 Yüksek Boyutlu Olasılık

Bölüm 10 paralarla, Bölüm 11 rastgele bir düzlemle yuvarlar. D15 şans kullanan algoritmaların kitabıdır. Daraltmayla en küçük kesimlerle başlar ve eşlemeler üzerinde, onları yaklaşık olarak sayan rastgele bir yürüyüşle biter. P8'de Bölüm 11'in arkasındaki çok boyutlu olasılık vardır. Onun 2.8 numaralı kısmı, sayılar vektör olduğunda bir maksimumun ne kadar büyüyebileceğini söyleyen Grothendieck eşitsizliğini ispatlar.

## Başka kitaplar

Dört kitap, her biri kendi sırası ve beğenisiyle, bu kitabın alanının büyük bir parçasını kapsar.

- A. Schrijver, *Combinatorial Optimization: Polyhedra and Efficiency*, üç ciltlik büyük başvuru kitabıdır. Bölüm 3-9'un hemen hemen her teoremini tam tarihçesiyle içerir. Bir sonucu kimin ispatladığını bilmek istiyorsanız önce oraya bakın.
- B. Korte ve J. Vygen, *Combinatorial Optimization: Theory and Algorithms*, bu kitaba en yakın olanıdır. Bölüm 3-12'nin algoritmalarının çoğunu, süreleri için kesin sınırlarla ele alır.
- D. P. Williamson ve D. B. Shmoys, *The Design of Approximation Algorithms*, Bölüm 10-12'nin konusunu yönteme göre sıralar: açgözlü, yuvarlama, primal-dual ve yarı tanımlı.
- V. Traub ve J. Vygen, *Approximation Algorithms for Traveling Salesman Problems*, Bölüm 12'den devam eder. 3/2'nin altındaki sonuçları ve yöne bağlı maliyetler için sonuçları içerir.

Kendi notlarınızı aklınızda bir soruyla yeniden okuyun: sertifika nedir? Kitabın her problemi için bir satırı olan bir tablo yapın. Birinci sütuna eşitsizlikleri, ikinciye dual değişkenleri, üçüncüye bunların harita üzerindeki anlamını yazın: uzaklıklar, hendekler, fiyatlar ya da kesimler. Bazı satırlar iki program arasında bir aralıkla biter. Bu satırlara bildiğiniz en iyi oranı ve onu ispatlayan teoremin adını yazın.
