---
title: Kitap sonu değerlendirmesi
source: content/D1-discrete-mathematics/99-back/02-d1-milestone-check.md
source_hash: "de769651"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kontrol kitabın dönüm noktasını test eder. Dönüm noktasında sonlu nesneleri sayabilir ve çizgeler hakkındaki ilk teoremleri ispatlayabilirsiniz. Bir algoritmanın maliyetini ana teoremle ölçebilir ve Dijkstra algoritmasının doğru olduğunu da ispatlayabilirsiniz. Kontrolde, kitabın dört kesiminde, her bölüm için bir, son bölüm için iki tane olmak üzere 17 soru vardır. Soruları kurşun kalemle çözün ve kitabın programlarını yalnızca bir cevabı kontrol etmek için kullanın. Çoğu kişinin yaklaşık 90 dakikaya ihtiyacı olur. Cevaplar @sec:d1-milestone-answers kısmındadır ve her cevap, yeniden okunacak kısımların adını verir.

## Sayma

1. Bir parolanın 6 karakteri vardır ve her biri, 26 harften biri ya da 10 rakamdan biridir. Kaç parola en az bir rakam içerir? Kullandığınız ilkelerin adını söyleyin.
2. COMMITTEE kelimesinin dokuz harfinin hepsiyle kaç kelime yazabilirsiniz? $x_1 + x_2 + x_3 = 15$ denkleminin, $x_1 \ge 2$, $x_2 \ge 3$ ve $x_3 \ge 0$ koşullarını sağlayan kaç tam sayı çözümü vardır?
3. $n \ge 2$ için $\sum_{k=0}^{n} k^2 \binom{n}{k} = n(n + 1) \, 2^{n-2}$ olduğunu sayarak ispatlayın. Sonra $(0, 0)$ noktasından $(5, 3)$ noktasına, sağa ve yukarı birim adımlarla giden kafes yollarını ve bunların arasından $(2, 2)$ noktasından geçmeyenleri sayın.
4. 17 farklı gerçek sayıdan oluşan her dizinin, uzunluğu 5 olan artan ya da azalan bir alt dizisi olduğunu ispatlayın. Bunların hiçbirini içermeyen, 16 farklı sayıdan oluşan bir dizi verin.
5. $[5]$ kümesinin düzensiz sıralamalarının $D_5$ sayısını hesaplayın. $\{1, \dots, 105\}$ içinde 3, 5 ve 7'nin hiçbirine bölünmeyen kaç tam sayı vardır?

## İndirgeme bağıntıları ve üreteç fonksiyonlar

6. $a_0 = 1$ ve $a_1 = 4$ ile $a_n = 5a_{n-1} - 6a_{n-2}$ indirgeme bağıntısını çözün. Sonra $b_0 = 1$ ve $b_1 = 4$ ile $b_n = 4b_{n-1} - 4b_{n-2}$ indirgeme bağıntısını çözün. Her formülü $n = 2$'de kontrol edin.
7. 7 köşeli dışbükey bir çokgen, kesişmeyen köşegenlerle kaç yolla üçgenlere kesilebilir? Sonra 7'nin parçaları birbirinden farklı olan bölüntülerini ve bütün parçaları tek sayı olan bölüntülerini listeleyin ve iki sayımın aynı olduğunu söyleyen teoremin adını verin.
8. İkinci tür Stirling sayılarının indirgeme bağıntısıyla $S(6, 4)$ değerini hesaplayın. $[6]$ kümesinden $[4]$ kümesine örten fonksiyonları içerme ve dışlamayla sayın ve cevabın neden $4! \, S(6, 4)$ olduğunu açıklayın. $B_5$ Bell sayısı nedir?

## Çizgeler

9. $(6, 6, 5, 4, 3, 2, 2)$ ve $(4, 3, 3, 2, 2)$ listelerinin basit çizgelerin derece listeleri olup olmadığına Havel-Hakimi testiyle karar verin. Derece listesi olan her liste için bir çizge çizin.
10. $K_{2,3}$'ün bir Euler devresi, bir Euler patikası, bir Hamilton döngüsü ya da bir Hamilton yolu var mıdır? Her cevabı ispatlayın.
11. $[6]$ üzerindeki, ayrıtları $12$, $13$, $34$, $35$ ve $56$ olan ağacın Prüfer kodunu bulun. $[6]$ üzerinde hangi ağacın kodu $(4, 4, 4, 4)$'tür? $[5]$ köşe kümesi üzerinde kaç ağaç vardır?
12. İki parçalı $G$ çizgesinin parçaları $\{x_1, x_2, x_3, x_4\}$ ve $\{y_1, y_2, y_3, y_4\}$, ayrıtları $x_1 y_1$, $x_1 y_2$, $x_2 y_1$, $x_3 y_1$, $x_4 y_2$, $x_4 y_3$ ve $x_4 y_4$'tür. Hall koşulunu sağlamayan bir küme bulun. Bir en büyük eşleme ve bir en küçük köşe örtüsü bulun ve Kőnig teoremini bunlar üzerinde kontrol edin.
13. Bağlantılı bir düzlem çizgesinin 8 köşesi vardır ve yüzlerinin her biri bir üçgenle sınırlanır. Kaç ayrıtı ve kaç yüzü vardır? $G$, 11 köşeli basit bir çizge ise $G$'nin ya da tümleyeninin düzlemsel olmadığını ispatlayın. $W_n$ tekerleği, $C_n$ döngüsü ile döngünün $n$ köşesinin hepsine birleştirilmiş bir köşeden oluşur. $W_5$ ve $W_6$'nın kromatik sayılarını bulun.
14. $R(3, 3) = 6$ olduğunu ispatlayın. Sonra bir köşede bölmeyi kullanarak $R(3, 4) \le 10$ olduğunu ispatlayın.

## Şans ve maliyet

15. Hilesiz bir madenî para 10 kez atılıyor. $i$ ve $i + 1$ numaralı atışların ikisinin de tura geldiği $i \in \{1, \dots, 9\}$ sayılarının beklenen sayısını bulun. Sonra $X$, 100 atıştaki turaların sayısı olsun ve Chebyshev eşitsizliğini kullanarak $\mathbb{P}(\lvert X - 50 \rvert \ge 10)$ olasılığını sınırlayın.
16. $T(n) = 4T(n/2) + n^2$, $T(n) = 3T(n/2) + n$, $T(n) = 2T(n/2) + n^2$ ve $T(n) = T(n/2) + 1$ için $T(n)$'nin büyümesini ana teoremle bulun. Bunlardan hangisi ikili aramanın maliyetidir?
17. Çizgenin köşeleri $s, a, b, c, t$, ayrıtları $sa$, $sb$, $ab$, $ac$, $bc$, $at$ ve $ct$'dir; ağırlıkları $w(sa) = 4$, $w(sb) = 1$, $w(ab) = 2$, $w(ac) = 1$, $w(bc) = 5$, $w(at) = 6$ ve $w(ct) = 3$'tür. $s$'den başlayarak Dijkstra algoritmasını çalıştırın. Köşeleri bitirdiği sırayı, uzaklıkları ve $s$'den $t$'ye bir en kısa yolu verin. Doğruluk ispatının hangi adımı, ağırlıkların negatif olmamasını kullanır?

## Nereden başlamalı

14 ya da daha fazla soruyu doğru yaparsanız dönüm noktasına ulaşmışsınız demektir. O zaman @sec:d1-where-next kısmındaki kitaplara geçin. Bir kesimde soru kaçırırsanız, cevaplarının adını verdiği kısımları yeniden okuyun ve o kesimin sorularını bir hafta sonra yeniden çözün.
