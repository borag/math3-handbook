---
title: "Hazır mısınız?"
source: content/C5-data-analysis/00-front/02-c5-are-you-ready.md
source_hash: "37eee9c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın P2 İstatistik, C3 Sayısal Doğrusal Cebir, C4 Optimizasyon ve D3 Çizge Teorisi'nden kullandığı becerileri kontrol eder. 15 sorudan oluşur. Soruları kurşun kalemle, bilgisayar kullanmadan çözün ya da bir arkadaşınızla birlikte çalışıp karşılaştırın. Çoğu kişi yaklaşık 45 dakikaya ihtiyaç duyar. Cevaplar kitabın sonunda, @sec:c5-answers içindedir ve her cevap o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla doğrunuz varsa Bölüm 1 ile başlayın. Bir soruyu kaçırdıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. Soru 1, 2 ve 8 Bölüm 2 için, soru 3 ve 4 Bölüm 3 için gereklidir. Soru 9, 10 ve 12 Bölüm 4 için, soru 5 Bölüm 5 ve 8 için, soru 6 ve 7 Bölüm 6 için gereklidir. Soru 13 ve 14 Bölüm 9 için, soru 15 Bölüm 10 için, soru 11 ise Bölüm 2 ve 11 için gereklidir.

## Doğrusal cebir ve en küçük kareler

1. $(0, 1)$, $(1, 2)$ ve $(2, 4)$ noktalarına en küçük karelerle $y = a + bx$ doğrusunu uydurun. $X$ tasarım matrisini, $X^{\mathsf T}X\beta = X^{\mathsf T}y$ normal denklemlerini ve bunların çözümünü yazın.
2. $X$ tasarım matrisinin iki sütunu $(1, 1, 1)$ ve $(-1, 0, 1)$'dir. $H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}$ şapka matrisini hesaplayın. $H^2 = H$ olduğunu kontrol edin ve $H$'nin izini bulun.
3. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisinin bir $A = U\Sigma V^{\mathsf T}$ tekil değer ayrışımını bulun.
4. İki değişkenli bir örneklemin kovaryans matrisi $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$'dir. $S$'nin özdeğerlerini ve birim özvektörlerini bulun. Toplam varyansın ne kadarlık payı birinci özvektör boyuncadır?

## İstatistik

5. $2$, $4$ ve $9$ sayıları, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bir normal dağılımdan alınmış bir örneklemdir. Log-olabilirliği yazın ve $\mu$ ile $\sigma^2$'nin en çok olabilirlik kestirimlerini bulun.
6. $X_1$'den $X_n$'ye kadar $n$ değişken bağımsız olsun; ortalamaları $\mu$, varyansları $\sigma^2$ olsun. $\sigma^2$'nin $\hat\sigma^2 = \frac{1}{n}\sum_{i=1}^n (X_i - \overline{X})^2$ kestiricisinin yanlılığını bulun.
7. Bootstrap'in, $n$ büyüklüğündeki bir örneklemin ortalamasının standart hatasını nasıl kestirdiğini sözcüklerle söyleyin. Yeniden örneklemlerin sayısı büyük olduğunda kestirim neye yaklaşır?

## Sayısal doğrusal cebir

8. Boyutu 3 olan tersinir bir $A$ matrisinin tekil değerleri $20$, $2$ ve $0.02$'dir. $\kappa_2(A)$ koşul sayısını bulun. $Ax = b$'nin sağ tarafı $b$, $10^{-6}$ bağıl miktarında değişirse $x$'in bağıl değişimi en çok ne kadar olabilir? $\kappa_2(A^{\mathsf T}A)$ kaçtır?
9. $A = \begin{bmatrix} 2 & 0 \\ 0 & 0.1 \end{bmatrix}$ ve $b = (2, 1)$ olsun. $\lambda = 0.1$ için $\lVert Ax - b \rVert^2 + \lambda^2 \lVert x \rVert^2$ ifadesini minimum yapan $x_\lambda$ vektörünü, tekil değer ayrışımının filtre çarpanlarıyla bulun. Onu $A^{-1}b$ çözümüyle karşılaştırın.

## Optimizasyon

10. $x_1 + x_2 \ge 1$ kısıtıyla $x_1^2 + x_2^2$ ifadesini minimize edin. KKT koşullarını yazın ve onlardan noktayı ve çarpanı bulun.
11. Şu doğrusal programın dualini yazın: $x_1 + x_2 \ge 1$, $x_1 + 3x_2 \ge 2$ ve $x \ge 0$ kısıtlarıyla $2x_1 + 3x_2$ ifadesini minimize edin. İki programı da çözün ve değerlerinin aynı olduğunu kontrol edin.
12. $f(x) = |x|$ fonksiyonunun $x = 0$ noktasındaki alt diferansiyelini bulun. Onu kullanarak $\tfrac12 (x - 3)^2 + |x|$ ve $\tfrac12 (x - \tfrac12)^2 + |x|$ ifadelerini gerçek sayı doğrusu üzerinde minimize edin.

## Çizgeler ve olasılık

13. $K_3$ üçgeninin $L = D - A$ Laplasyenini yazın ve özdeğerlerini bulun.
14. Köşeleri 1, 2 ve 3, ayrıtları $\{1, 2\}$ ve $\{2, 3\}$ olan yolun Laplasyeninin özdeğerlerini bulun. İkinci en küçük özdeğer kaçtır ve ona ait bir özvektör üç köşede nasıl davranır?
15. Hilesiz bir para 100 kez atılıyor. Hoeffding eşitsizliğini kullanarak tura sayısının en çok 30 ya da en az 70 olma olasılığını sınırlayın.
