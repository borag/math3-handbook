---
title: Hazır mısınız?
source: content/C4-optimization/00-front/02-c4-are-you-ready.md
source_hash: "c0d5cb94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, kitabın N2 Çok Değişkenli Analiz, N3 Gerçek Analiz, A1 Doğrusal Cebir ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. 15 sorudan oluşur. Soruları kurşun kalem ve cep hesap makinesiyle, program kullanmadan çözün. Çoğu kişi yaklaşık 45 dakikaya ihtiyaç duyar. Cevaplar kitabın sonunda, @sec:c4-answers içindedir ve her cevap o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla doğrunuz varsa Bölüm 1 ile başlayın. Bir soruyu kaçırdıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. Soru 4, 11, 12 ve 14 Bölüm 1'den, soru 5, 6, 7 ve 10 Bölüm 2'den itibaren gereklidir. Soru 1 ve 2, Bölüm 2, 3, 6 ve 8 için, soru 3 ise Bölüm 3 ve 4 için gereklidir. Soru 8 Bölüm 2 ve 6 için, soru 9 Bölüm 6 ve 10 için, soru 13 ve 15 ise Bölüm 5 ve 9 için gereklidir.

## Analiz

1. $f(x, y) = x^3 + y^3 - 3xy$ fonksiyonunun gradyanını ve Hesse matrisini bulun.
2. 1\. sorudaki $f$ fonksiyonunun kritik noktalarını bulun ve her biri için Hesse matrisiyle yerel minimum mu, yerel maksimum mu, yoksa eyer noktası mı olduğuna karar verin.
3. $x^2 + y^2 \le 1$ dairesinin $x + y \ge 1$ doğrusuyla kesilen parçası, dairenin doğru üzerindeki ya da doğrunun üstündeki noktalarının oluşturduğu $D$ kümesidir. $f(x, y) = 2x + y$ fonksiyonunun $D$ üzerindeki en büyük ve en küçük değerini ve bu değerlerin alındığı noktaları bulun. Çember yayı üzerinde bir Lagrange çarpanı kullanın.
4. $x^2 + y^2 \le 1$ kapalı dairesi üzerindeki her sürekli fonksiyonun orada bir minimumu olduğunu açıklayın. $x^2 + y^2 < 1$ açık dairesi üzerinde minimumu olmayan bir sürekli fonksiyon ve $\mathbb{R}^2$ üzerinde alttan sınırlı olup minimumu olmayan bir sürekli fonksiyon verin.
5. $g(t) = t \log t$ fonksiyonunun $(0, \infty)$ üzerinde dışbükey olduğunu gösterin ve minimumunu bulun. $h(t) = \log(1 + e^t)$ fonksiyonunun $\mathbb{R}$ üzerinde dışbükey olduğunu gösterin.
6. $f(x, y) = e^x \cos y$ fonksiyonunun $(0, 0)$ noktasındaki 2. dereceden Taylor polinomunu yazın.
7. $f(x, y) = \tfrac12 (x^2 + 10 y^2)$ olsun. $\mathbb{R}^2$ içindeki her $u$ ve $v$ için $\lVert \nabla f(u) - \nabla f(v) \rVert \le 10 \lVert u - v \rVert$ olduğunu ve daha küçük hiçbir sabitin bunu sağlamadığını gösterin.
8. Satırları $(3, 0)$ ve $(4, 5)$ olan $A$ matrisinin Öklid normuna göre $\lVert A \rVert = \max_{\lVert x \rVert = 1} \lVert Ax \rVert$ normunu bulun.
9. $g(x) = x/2 + 1/x$ fonksiyonunun $[1, 2]$ aralığını kendi içine götürdüğünü ve orada $1/2$ sabitli bir büzülme olduğunu gösterin. Sabit noktasını bulun ve $x_0 = 1$ noktasından başlayan $x_{k+1} = g(x_k)$ yinelemesi için $\lvert x_k - x^* \rvert$ farkını sınırlayın.

## Doğrusal cebir

10. Satırları $(5, 2)$ ve $(2, 2)$ olan $A$ matrisinin özdeğerlerini ve birim özvektörlerini bulun. Birim çember üzerinde $x^{\mathsf{T}} A x$ ifadesinin en büyük ve en küçük değeri nedir?
11. Satırları $(2, t)$ ve $(t, 2)$ olan matris hangi $t$ sayıları için pozitif tanımlıdır? Hangileri için pozitif yarı tanımlıdır?
12. $T : \mathbb{R}^3 \to \mathbb{R}^2$, $T(x_1, x_2, x_3) = (x_1 + x_2, x_2 - x_3)$ doğrusal dönüşümü, $\varphi$ da $\mathbb{R}^2$ üzerinde $\varphi(u, v) = 2u - v$ doğrusal fonksiyoneli olsun. $\mathbb{R}^3$ üzerindeki $T^*(\varphi) = \varphi \circ T$ fonksiyonelini ve $T^*$ dual dönüşümünün dual tabanlardaki matrisini bulun.
13. Satırları $(1, 1, 1)$ ve $(1, 2, 3)$ olan matrisin sıfır uzayını ve görüntüsünü bulun ve rank ile sıfırlık üzerine olan teoremi kontrol edin.
14. $b = (3, 1)$ vektörünün $a = (1, 2)$ ile gerilen doğru üzerine ortogonal izdüşümünü ve $b$'nin bu doğruya uzaklığını bulun.
15. $2x + y = 4$, $x + y = 3$ sistemini yok etme yöntemiyle çözün.
