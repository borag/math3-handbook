---
title: Hazır mısınız?
source: content/N4-ordinary-differential-equations/00-front/02-n4-are-you-ready.md
source_hash: "6d7e0c06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz, N2 Çok Değişkenli Analiz, N3 Gerçek Analiz, A1 Doğrusal Cebir ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri denetler. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n4-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 1, 2, 3, 12 ve 13, Bölüm 1'den itibaren gerekir. Soru 4 ile 7 arası, Bölüm 2, 5, 9 ve 10 için gerekir. Soru 8 ile 11 arası, Bölüm 1 ve Bölüm 9 ile 12 arası için gerekir. Soru 14, Bölüm 6 için; soru 15 de Bölüm 7 ve 8 için gerekir.

## Birinci mertebeden denklemler

1. $y(0) = 1$ koşuluyla $y' = t y^2$ denklemini çözün. Çözüm, $t = 0$ çevresinde hangi aralıkta vardır?
2. $y(0) = 0$ koşuluyla $y' + 2y = e^{t}$ denklemini bir integrasyon çarpanıyla çözün.
3. $f(y) = \sin y$ fonksiyonunun her $y$ ve $z$ gerçek sayısı için $|f(y) - f(z)| \le |y - z|$ eşitsizliğini sağladığını gösterin. $g(y) = y^2$ fonksiyonu $\mathbb{R}$ üzerinde Lipschitz midir? $[-R, R]$ üzerinde Lipschitz midir ve hangi sabitle?

## Matrisler

4. $A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ olsun. $e^{tA}$ matrisini hesaplayın.
5. $A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ matrisinin özdeğerlerini ve özvektörlerini bulun. Sonra $x(0) = (1, 0)$ koşuluyla $x' = Ax$ denklemini çözün.
6. $J = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ olsun. $e^{tJ}$ matrisini hesaplayın.
7. $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ matrisi pozitif tanımlı mıdır? İki gerekçe verin.

## Birkaç değişken

8. $f(x, y) = (x - xy, \, -y + xy)$ olsun. $Df$ Jacobi matrisini $(0, 0)$ noktasında ve $(1, 1)$ noktasında hesaplayın.
9. $V(x, y) = x^3 - 3x + y^2$ fonksiyonunun kritik noktalarını bulun ve her birini yerel minimum, yerel maksimum ya da eyer noktası olarak sınıflandırın.
10. $F(x, y) = (2xy, \, x^2 + 3y^2)$ alanı $\mathbb{R}^2$ üzerinde korunumlu mudur? Korunumluysa bir potansiyel bulun.
11. $\gamma(t) = (\cos 2t, \sin 2t)$, $0 \le t \le 2\pi$ kapalı eğrisinin orijin çevresindeki dolanım sayısı nedir?

## Analiz

12. $g(x) = \frac{1}{2}\cos x$ fonksiyonunun $\mathbb{R}$ üzerinde bir büzülme dönüşümü olduğunu gösterin. Büzülme ilkesi bu durumda $2x = \cos x$ denklemi hakkında ne söyler?
13. $R > 0$ olsun. $\sum_{n \ge 0} \frac{x^n}{n!}$ serisinin $[-R, R]$ üzerinde düzgün yakınsadığını gösterin.
14. $\sum_{n \ge 0} \frac{(-1)^n x^{2n}}{4^n (n!)^2}$ serisinin yakınsaklık yarıçapını bulun. Sonra $\Gamma(1/2) = \sqrt{\pi}$ eşitliğinden $\Gamma(5/2)$ değerini hesaplayın.
15. $m$ ve $n$ pozitif tam sayılar olsun. $\int_0^\pi \sin(mt) \sin(nt) \, dt$ integralini $m \ne n$ için ve $m = n$ için hesaplayın.
