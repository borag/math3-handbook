---
title: Kitap sonu değerlendirmesi
source: content/D12-algorithms/99-back/02-d12-milestone-check.md
source_hash: "4641d194"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol kitabın dönüm noktasını sınar: Cook-Levin teoremini ispatlayabilir ve sağlanabilirliğin zorluğunu başka problemlere taşıyabilirsiniz, ayrıca buna götüren algoritmaları tasarlayıp analiz edebilirsiniz. Kontrol 15 sorudan oluşur: kitabın beş kesiminde, her bölüm için bir ya da iki soru. Soruları kalemle çözün ve kitabın programlarını yalnızca bir cevabı kontrol etmek için kullanın. Çoğu kişi yaklaşık 90 dakikaya ihtiyaç duyar. Cevaplar @sec:d12-milestone-answers kısmındadır ve her cevap yeniden okunacak kısımları belirtir.

## Temeller

1. Dolduğunda bloğunu iki katına çıkaran boş bir dinamik diziyle başlayın. 17 ekleme kaç eleman kopyalar ve toplam kaç adıma mal olur? Sonra, $n$ eleman ve $c$ kapasite için $\Phi = 2n - c$ potansiyeliyle, her eklemenin amortize maliyetinin en çok 3 olduğunu gösterin.
2. Rastgele hızlı sıralama dört farklı anahtarı sıralıyor. En küçük anahtarı en büyük anahtarla karşılaştırma olasılığını ve beklenen karşılaştırma sayısını bulun. Bu sayıyı, dört anahtar için bir karşılaştırmalı sıralamanın alt sınırlarıyla, en kötü durum ve ortalama durum için karşılaştırın.

## Bölmek ve saklamak

3. $T(x) = T(x/2) + T(x/4) + x$ bağıntısını Akra-Bazzi teoremiyle çözün. $p$ üssünü kesin olarak bulun. Sonra $T(x) = T(x/2) + T(x/4) + 1$ bağıntısını çözün.
4. $a = (1, 1, 0, 0)$ dizisinin dönüşümünü dördüncü dereceden birim köklerde hesaplayın. Her değerin karesini alın ve $(1 + x)^2$ polinomunun katsayılarını bulmak için ters dönüşümü uygulayın. Çarpım için neden $n = 2$ değil de $n = 4$ nokta gerekir?
5. $1, 2, \dots, 7$ anahtarlarını bu sırayla boş bir AVL ağacına ekleyin. Döndürmeler hangi düğümlerde olur ve son ağaç nedir?
6. Ranka göre birleştirmeyle, kökünün rankı 3 olan bir kümenin en az kaç elemanı olmalıdır? 8 elemanda böyle bir kök üreten bir birleştirme dizisi verin. Sonra $\alpha(7)$, $\alpha(8)$ ve $\alpha(10^6)$ değerlerini hesaplayın.

## Çizgeler, açgözlülük ve dinamik programlama

7. Yönlü bir çizgenin yayları $ab$, $bc$, $ca$, $cd$, $de$, $ed$ ve $ef$'dir. Güçlü bileşenlerini ve bileşen çizgesini topolojik sırayla bulun. Şimdi her yaya 1 ağırlığını verin; yalnızca $de$ yayının ağırlığı 2, $ed$ yayının ağırlığı $-3$ olsun. Bellman-Ford algoritması $a$'dan başlayınca ne yapar, $f$'den başlayınca ne yapar?
8. $a, b, c, d, e$ harfleri için sıklıkları $5, 3, 2, 1, 1$ olan bir Huffman kodu kurun ve maliyetini bulun. Sonra para üstü için açgözlü kuralın $1, 5, 7$ madenî paralarıyla başarısız olduğunu gösterin.
9. Dört öğenin ağırlıkları $1, 2, 3, 4$, değerleri $1, 6, 10, 16$ ve kapasite 6'dır. Sırt çantası tablosunun son satırı $K(4, w)$'yi doldurun ve en iyi kümelerden birini bulun. $O(nW)$ sınırı neden bir polinom sınırı değildir?

## Akışlar ve dizgiler

10. Bir ağın yayları şöyledir: kapasitesi 4 olan $sa$, kapasitesi 3 olan $sb$, kapasitesi 2 olan $ab$, kapasitesi 2 olan $at$ ve kapasitesi 4 olan $bt$. Bir en büyük akış ve bir en küçük kesim bulun ve değerlerinin eşit olduğunu kontrol edin.
11. İki parçalı bir çizgenin parçaları $\{u_1, u_2, u_3\}$ ve $\{w_1, w_2, w_3\}$, ayrıtları $u_1 w_1$, $u_2 w_1$, $u_3 w_1$, $u_3 w_2$ ve $u_3 w_3$'tür. Bir akışla en büyük eşlemelerden birini bulun ve bir en küçük kesimden en küçük köşe örtülerinden birini okuyun.
12. aabaaab örüntüsünün önek fonksiyonunu hesaplayın. Sonra cocoa kelimesinin sonek dizisini ve lcp dizisini bulun ve bunları kullanarak boş olmayan farklı alt dizgilerinin sayısını bulun.

## NP-tamlık

13. $G$, $a, b, c, d, e$ yolu olsun. $G$'nin bir en büyük bağımsız kümesini ve bir en küçük köşe örtüsünü bulun ve iki problem arasındaki indirgemeyi açıklayın. INDEPENDENT-SET NP-tam ise VERTEX-COVER neden NP-tamdır?
14. Cook-Levin teoreminin ispatında, tablonun 0. satırını bir başlangıç konfigürasyonu yapan tümceler hangileridir ve sertifika nerede görünür? Formül neden polinom büyüklüktedir? Sonra 3-SAT'ın NP-tam olduğunun ispatındaki gibi $(x_1 \vee \neg x_2 \vee x_3 \vee x_4 \vee \neg x_5)$ tümcesini üç literalli tümcelerle değiştirin.
15. $(x_1 \vee x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2 \vee \neg x_3)$ için 3-SAT'tan yapılan indirgemenin kurduğu alt küme toplamı örneğini yazın. $x_1 = 1$, $x_2 = x_3 = 0$ atamasına uygun sayıları ve hedefe ulaştıran aylak sayıları seçin. Bölüm 8'deki sırt çantası tablosu bu tür örneklere neden polinom zamanda karar vermez?

## Nereden başlamalı

12 ya da daha fazla soruyu doğru yaptıysanız dönüm noktasına ulaştınız. O zaman @sec:d12-where-next içindeki kitaplara geçin. Bir kesimin sorularını kaçırdıysanız, cevaplarının belirttiği kısımları yeniden okuyun ve o kesimin sorularını bir hafta sonra yeniden çözün.
