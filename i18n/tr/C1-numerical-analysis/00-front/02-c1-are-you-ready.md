---
title: Hazır mısınız?
source: content/C1-numerical-analysis/00-front/02-c1-are-you-ready.md
source_hash: "62514d90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, kitabın N1 Analiz, N2 Çok Değişkenli Analiz, A1 Doğrusal Cebir ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. 15 sorusu vardır. Soruları kalem ve cep hesap makinesiyle, program kullanmadan çözün. Çoğu kişi yaklaşık 45 dakikaya ihtiyaç duyar. Cevaplar kitabın sonunda, @sec:c1-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1'den başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 1 ve 2, Bölüm 1'den itibaren gerekir. Soru 3 ve 4 Bölüm 2 için, soru 5 Bölüm 6 için, soru 6 da Bölüm 3 ve 4 için gerekir. Soru 7 ve 8, Bölüm 10 ile 12 arası için gerekir. Soru 9 ve 10 Bölüm 2, 7 ve 8 için, soru 11 ile 13 arası Bölüm 7 ile 9 arası için, soru 14 Bölüm 8 ve 9 için, soru 15 de Bölüm 5 için gerekir.

## Tek değişken

1. $e^x$ fonksiyonunun $0$ noktasındaki üçüncü dereceden Taylor polinomunu ve kalanının Lagrange biçimini yazın. Kalanı kullanarak $0 \le x \le 1/2$ için $\lvert e^x - (1 + x + x^2/2 + x^3/6) \rvert$ ifadesi için bir üst sınır bulun.
2. Ortalama değer teoremini kullanarak bütün gerçek $a$ ve $b$ için $\lvert \sin a - \sin b \rvert \le \lvert a - b \rvert$ olduğunu ispatlayın.
3. $g(x) = \cos x$ olsun. $g$ fonksiyonunun $[0, 1]$ aralığını kendi içine götürdüğünü ve orada $\lvert g'(x) \rvert \le \sin 1 < 1$ olduğunu gösterin. N1'deki büzülme dönüşümü teoremi bu durumda $x_0 = 1$ olmak üzere $x_{n+1} = \cos x_n$ dizisi hakkında ne söyler?
4. $x^2 - 2 = 0$ denklemi için $x_0 = 1$ noktasından başlayarak Newton yönteminin iki adımını atın. $x_2$'yi kesir olarak yazın ve $\sqrt{2} \approx 1.414214$ ile karşılaştırın.
5. İki alt aralıklı yamuk kuralını kullanarak $\int_0^1 x^2 \, dx$ integralini yaklaşık olarak hesaplayın. Hatayı $(b - a) h^2 M_2 / 12$ sınırıyla karşılaştırın. Burada $M_2$, $\lvert f'' \rvert$ için bir sınırdır.
6. $\max_{0 \le x \le 1} \lvert x - x^2 \rvert$ değerini bulun. Sonra $x^n \to 0$ yakınsamasının $[0, 1/2]$ üzerinde düzgün, $[0, 1)$ üzerinde düzgün olmadığını gösterin.
7. $y' = y$, $y(0) = 1$ için $y_0(t) = 1$ ile başlayarak ilk iki Picard yinelemesini, $y_1$ ve $y_2$'yi hesaplayın. Sonra $f(t, y) = \sin y$ fonksiyonunun $y$ bakımından 1 sabitiyle Lipschitz koşulunu sağladığını gösterin.
8. $y' = -2y$, $y(0) = 1$ için $h = 0.25$ ile Euler yönteminin iki adımını uygulayın. Sonucu $y(0.5) = e^{-1}$ kesin değeriyle karşılaştırın.

## Birkaç değişken ve matrisler

9. $A$, satırları $(1, 2)$ ve $(-3, 4)$ olan matris olsun. $\lVert A \rVert_1$ ve $\lVert A \rVert_\infty$ değerlerini, yani $\mathbb{R}^2$ önce 1-normuyla, sonra maksimum normuyla donatıldığında $A$'nın bir dönüşüm olarak normlarını bulun.
10. $F(x, y) = (x^2 + y^2 - 4,\ xy - 1)$ olsun. $F$'nin Jacobi matrisini yazın; bu matrisin ve determinantının $(2, 1)$ noktasındaki değerini hesaplayın.
11. Satırları $(2, 1, 1)$, $(4, 3, 3)$ ve $(8, 7, 9)$ olan matrisin LU ayrışımını satır değişimi yapmadan bulun.
12. Satırları $(4, 2)$ ve $(2, 5)$ olan matrisin Cholesky çarpanı $L$'yi, $A = LL^{\mathsf{T}}$ olacak şekilde bulun.
13. Satırları $(2, 1)$, $(1, 2)$ olan simetrik $B$ matrisi ile satırları $(1, 0.999)$, $(0.999, 1)$ olan $C$ matrisi pozitif tanımlıdır. Bu matrislerin $\kappa_2$ koşul sayılarını bulun. Hangisi için $\mathbf{b}$'deki küçük bir değişiklik, $B\mathbf{x} = \mathbf{b}$ ya da $C\mathbf{x} = \mathbf{b}$ sisteminin çözümünde büyük bir bağıl değişikliğe yol açabilir?
14. Gershgorin teoremini kullanarak satırları $(4, 1, 0)$, $(1, 4, 1)$ ve $(0, 1, 4)$ olan matrisin her özdeğerinin $[2, 6]$ aralığında olduğunu gösterin. Bu, matrisin tersinir ve pozitif tanımlı olduğunu neden ispatlar? Satırları $(0, 1/2)$ ve $(1/2, 0)$ olan matrisin spektral yarıçapını bulun ve kuvvetlerine ne olduğunu söyleyin.
15. 4 uzunluklu $x = (1, 2, 1, 0)$ vektörünün A2'deki ayrık Fourier dönüşümünü hesaplayın ve $\lVert X \rVert = \lVert x \rVert$ olduğunu kontrol edin.
