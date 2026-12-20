---
title: Hazır mısınız?
source: content/P2-statistics/00-front/02-p2-are-you-ready.md
source_hash: "80b5e2bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, kitabın P1 Olasılık, A1 Doğrusal Cebir, A2 İleri Doğrusal Cebir, N1 Analiz ve N2 Çok Değişkenli Analiz kitaplarından kullandığı becerileri denetler. 15 soru var. Soruları kurşun kalemle ve bilgisayar kullanmadan çözün, ama normal dağılım tablosunu kullanabilirsiniz. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Yanıtlar kitabın sonunda, @sec:p2-answers kısmındadır ve her yanıt, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruyu doğru yanıtlarsanız Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, yanıtının adını verdiği kısmı, bu kitapta o beceriyi gerektiren bölüme gelmeden önce okuyun. Soru 1 ile 4 arası ve Soru 7, Bölüm 1'den itibaren gerekir. Soru 5, 6, 8, 10 ve 14 Bölüm 2 için, Soru 3, 13 ve 15 de Bölüm 3 ve 4 için gerekir. Soru 9, 11 ve 12, Bölüm 10 ile 12 arası için gerekir.

## Olasılık

1. Hileli olmayan bir madenî para 10 kez atılıyor. Tam 7 tura gelme olasılığını ve en az 9 tura gelme olasılığını bulun.
2. $X$ ve $Y$ rastgele değişkenlerinin varyansları 4 ve 9, kovaryansları $-1$'dir. $\operatorname{Var}(X + Y)$ ve $\operatorname{Var}(2X - Y)$ değerlerini bulun.
3. Hileli olmayan bir zar atılıyor ve $N$ geliyor. Sonra $N$ tane hileli olmayan madenî para atılıyor ve $H$ tura sayısı olsun. Kule kuralını ve koşullu varyans formülünü kullanarak $E H$ ve $\operatorname{Var} H$ değerlerini bulun.
4. $X$ rastgele değişkeni ortalaması 10 ve varyansı 4 olan normal dağılıma sahiptir. $\Phi(1.5) = 0.9332$ değerini kullanarak $P(X > 13)$ olasılığını bulun. Sonra $\Phi(1.96) = 0.975$ değerini kullanarak $P(X \le c) = 0.975$ olacak şekilde $c$ sayısını bulun.
5. $X$ rastgele değişkeninin yoğunluğu $x > 0$ için $f(x) = 4x^2 e^{-2x}$'dir. Dağılımının adını söyleyin ve $E X$ ile $\operatorname{Var} X$ değerlerini bulun.
6. Ortalaması $\lambda$ olan Poisson dağılımının moment üreten fonksiyonu $\exp(\lambda(e^t - 1))$'dir. Bunu kullanarak, ortalamaları $\lambda$ ve $\mu$ olan iki bağımsız Poisson değişkeninin toplamının ortalaması $\lambda + \mu$ olan Poisson dağılımına sahip olduğunu gösterin.
7. Hileli olmayan bir zar 600 kez atılıyor. Süreklilik düzeltmesiyle birlikte merkezî limit teoremini kullanarak en az 115 kez altı gelme olasılığını yaklaşık olarak hesaplayın.
8. $U$, $(0, 1)$ aralığında düzgün dağılıma sahiptir ve $X = -2 \ln U$ olsun. $x > 0$ için $P(X > x)$ olasılığını bulun ve $X$'in dağılımının adını söyleyin.

## Doğrusal cebir

9. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ olsun. $A$ matrisinin özdeğerlerini ve özvektörlerden oluşan bir ortonormal tabanı bulun. $A$ pozitif tanımlı mıdır?
10. $\mathbb{R}^3$ içinde $u = \frac{1}{\sqrt 3}(1, 1, 1)$ ve $P = u u^\top$ olsun. $P^\top = P$ ve $P^2 = P$ olduğunu gösterin. $P$ ile $I - P$ matrislerinin izini ve rankını bulun. $x = (1, 2, 6)$ için $Px$ ve $(I - P)x$ vektörlerini bulun.
11. $y = a + bx$ doğrusunu $(0, 1)$, $(1, 3)$, $(2, 4)$ ve $(3, 4)$ noktalarına en küçük kareler yöntemiyle uydurun. Normal denklemleri yazın, çözün ve artıkları bulun.
12. $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$ olsun. $S$ matrisinin pozitif karekökünü bulun: $R^2 = S$ olan pozitif $R$ matrisi.

## Analiz

13. $f(x, y) = x^2 + xy + y^2 - 3x$ fonksiyonunun kritik noktalarını bulun ve her birinin maksimum, minimum ya da eyer noktası olduğuna karar verin.
14. Kutupsal koordinatları kullanarak $\int_{\mathbb{R}^2} e^{-(x^2 + y^2)/2} \, dx \, dy = 2\pi$ olduğunu gösterin. Buradan $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx$ değerini çıkarın.
15. $0 < p < 1$ için $\ell(p) = 7 \ln p + 13 \ln(1 - p)$ olsun. $\ell$ fonksiyonunun en büyük olduğu noktayı ve o noktada $\ell''$ değerini bulun.
