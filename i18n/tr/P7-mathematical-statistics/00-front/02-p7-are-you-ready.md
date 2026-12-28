---
title: Hazır mısınız?
source: content/P7-mathematical-statistics/00-front/02-p7-are-you-ready.md
source_hash: "613b626b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın P2 İstatistik, P3 Olasılık Teorisi, P8 Yüksek Boyutlu Olasılık, N2 Çok Değişkenli Analiz ve A1 Doğrusal Cebir'den kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve normal dağılımın bir tablosuyla çözün. Çoğu kişi için yaklaşık 60 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:p7-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 2, 7 ve 15. sorular Bölüm 1 için, 5. soru Bölüm 2 için gereklidir. 1, 3 ve 14. sorular Bölüm 3 için, 4 ve 13. sorular Bölüm 4 için gereklidir. 8 ve 10. sorular Bölüm 5'ten başlayarak, 6. soru Bölüm 6 için, 12. soru Bölüm 7 için gereklidir. 9 ve 11. sorular Bölüm 10 için gereklidir.

## Kestirimler ve testler

1. $X_1, \ldots, X_{16}$ bağımsız ve normal olsun, ortalamaları $\mu$, varyansları $\sigma^2$ olsun. $\bar X$ ortalaması ile $S^2$ örneklem varyansının ortak dağılımını verin. $\frac{4(\bar X - \mu)}{S}$'nin dağılımı nedir? Verinin normal olmasına bu ifadelerin hangileri için ihtiyacınız vardır?
2. Bir para bilinmeyen bir $p$ olasılığıyla tura gösterir. Onu $n = 10$ kez atıyorsunuz ve $T$ tura geliyor. $i$. atış tura gösterirse $X_i = 1$, göstermezse $X_i = 0$ olsun. $T$'nin yeterli olduğunu gösterin. İlk iki atışın $X_1 X_2$ çarpımının ortalaması $p^2$'dir. $E(X_1 X_2 \mid T)$'yi hesaplayın ve $T = 7$ için değerini verin. $p^2$'nin varyansı daha küçük olan yansız bir kestirimi neden olamaz?
3. Lambaların $X_1, \ldots, X_n$ ömürleri bağımsızdır ve yoğunlukları $x > 0$ için $\lambda e^{-\lambda x}$'tir. $\lambda$'nın en çok olabilirlik kestirimini ve tek bir ömrün Fisher bilgisini bulun. $\sqrt{n}\,(\hat\lambda - \lambda)$'nın limit dağılımı nedir? $n = 100$ ve $\hat\lambda = 2$ için $\lambda$'nın, düzeyi yaklaşık $\%95$ olan bir aralığını verin.
4. Ortalaması $\mu$ ve varyansı 1 olan 9 bağımsız normal değeriniz var. $\mu = 0$'ın $\mu = 1$'e karşı $0.05$ düzeyindeki en güçlü testini ve gücünü bulun. Aynı test neden her $\mu > 0$'a karşı en iyisidir? Neden bütün $\mu \ne 0$'lara karşı böyle bir test yoktur?
5. Bir paranın $p$ olasılığının önsel dağılımı $\operatorname{Beta}(2, 2)$'dir ve 10 atışta 7 tura görüyorsunuz. Sonsal dağılımı verin. $p$'nin hangi kestirimi için $(a - p)^2$'nin sonsal ortalaması en küçüktür? Hangisi için $\lvert a - p \rvert$'nin sonsal ortalaması en küçüktür?
6. $Z$ vektörünün 12 bağımsız standart normal koordinatı vardır ve $M$, 2 boyutlu bir alt uzaya dik izdüşümün matrisidir. $\lVert M Z \rVert^2$ ve $\lVert Z - M Z \rVert^2$'nin ortak dağılımını verin. Birinciyi ikinciye bölün. Bu oranın hangi katının dağılımı bir $F$ dağılımıdır?

## Dağılımlar ve limitler

7. $(X, Y)$ çifti ortak normaldir. İki ortalama da 0, iki varyans da 1, kovaryans $\rho$'dur. $X = x$ verildiğinde $Y$'nin koşullu dağılımını bulun. Hangi $g$ fonksiyonu $E(Y - g(X))^2$'yi olabildiğince küçük yapar ve en küçük değer nedir?
8. $X_n \Rightarrow X$ olsun ve $Y_n$ olasılıkta bir $c$ sabitine gitsin. $X_n + Y_n$ ve $X_n Y_n$'nin dağılımda limitleri nedir? Şimdi $X_n = \frac1n$ sabit olsun. $P(X_n \le 0)$, $P(X \le 0)$'a gider mi? $X_n \Rightarrow X$, hangi $B$ kümeleri için $P(X_n \in B) \to P(X \in B)$ verir?
9. $\frac1n$ olasılıkla $X_n = n$, aksi hâlde $X_n = 0$ olsun. $X_n$ olasılıkta 0'a gider mi? Ortalamalar 0'a gider mi? Burada eksik olan özelliğin adını söyleyin. Her $n$ için $E X_n^2 \le 5$ olan bir dizinin bu özelliği olduğunu gösterin.
10. $n$ bağımsız denemede 1, 2, 3 sonuçlarının olasılıkları $p_1$, $p_2$, $p_3$, sayımları $N_1$, $N_2$, $N_3$'tür. Koordinatları $\frac{N_i - n p_i}{\sqrt n}$ olan vektörün limit dağılımı nedir? Kovaryans matrisi tersinir midir?
11. $P$ dağılımı altında $Z$ değişkeni standart normaldir. $h$ bir gerçek sayı ve $dQ = e^{hZ - h^2/2} \, dP$ olsun. $Q$'nun bir olasılık olduğunu gösterin. $Z$'nin $Q$ altındaki dağılımı nedir?

## Sınıflar, entropi ve uzaklık

12. Bütün $(-\infty, t]$ yarı doğrularının sınıfını alın. VC boyutu nedir? Doğrunun $n$ noktasını kaç farklı alt kümeye ayırabilir? $F$ sürekli bir dağılım fonksiyonu olsun. $L_2(F)$'de, bir yarı doğrunun her gösterge fonksiyonuna $\varepsilon$'dan yakın olmak için yarı doğruların yaklaşık $\frac{1}{\varepsilon^2}$ tanesinin yeterli olduğunu gösterin. $\int_0^1 \sqrt{\ln \frac{1}{\varepsilon^2}} \, d\varepsilon$ integrali sonlu mudur?
13. Ortalaması $h$ ve varyansı 1 olan normal dağılımın standart normal dağılıma göre göreli entropisini hesaplayın. Büyüklüğü $n$ olan örneklemler için bu nedir? $h = \frac{1}{\sqrt n}$ için iki örneklem dağılımının toplam varyasyon uzaklığını Pinsker eşitsizliğiyle sınırlayın. Sınırı kesin uzaklıkla karşılaştırın.

## Matrisler ve türevler

14. $\Sigma = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ olsun. Özdeğerlerini ve tersini bulun. Pozitif tanımlı mıdır? $\Sigma_{11}$ elemanını $\frac{1}{(\Sigma^{-1})_{11}}$ ile karşılaştırın. $X$, ortalaması 0 ve kovaryans matrisi $\Sigma$ olan normal bir vektör olsun. $X^{\mathsf T} \Sigma^{-1} X$'in dağılımı nedir?
15. $f(x, y) = \ln(1 + e^x + e^y)$ olsun. $f$'nin $(0, 0)$'daki gradyanını ve ikinci türevlerinin matrisini bulun. $f(0.1, 0.1)$'i ikinci mertebeden Taylor formülüyle yaklaşık olarak bulun.
