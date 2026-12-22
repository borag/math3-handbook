---
title: Hazır mısınız?
source: content/N2-multivariable-calculus/00-front/02-n2-are-you-ready.md
source_hash: "f3cacbe5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz'den ve A1 Doğrusal Cebir'den kullandığı becerileri kontrol eder. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n2-answers kısmındadır ve her cevap, o beceriyi öğreten N1 ya da A1 kısmının adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 1 ile 3 arası, 13 ve 14, Bölüm 1'den; Soru 4 ile 6 arası, Bölüm 3'ten başlayarak gerekir. Soru 7 ve 8, Bölüm 6, 7 ve 9 için; Soru 15, Bölüm 6, 7, 9 ve 11 için gerekir. Soru 9 ve 10, Bölüm 3, 10, 12 ve 13 için gerekir. Soru 11, Bölüm 10 ve 11 için; Soru 12, Bölüm 8 için gerekir.

## Limitler ve süreklilik

1. $n = 1, 2, 3, \dots$ için $x_n = \cos(n\pi/2) + 1/n$ olsun. Terimlerinin kümesinin supremumunu bulun. Supremum terimlerden biri midir? Üç farklı limiti olan üç yakınsak alt dizi bulun. Bolzano-Weierstrass teoremi neden en az bir yakınsak alt dizi olduğunu garanti eder?
2. $f(x) = x^2$ fonksiyonunun $3$'te sürekli olduğunu $\varepsilon$ ve $\delta$ ile ispatlayın. Sonra $x \ne 0$ için $g(x) = x/|x|$ ve $g(0) = 0$ olsun. $g$'nin $0$'da sürekli olmadığını bir dizi kullanarak gösterin.
3. $f(x) = 1/x$ olsun. $f$'nin $[1, 2]$ üzerinde en büyük değeri var mıdır? $(0, 1]$ üzerinde var mıdır? $f$, $[1, 2]$ üzerinde düzgün sürekli midir? $(0, 1]$ üzerinde düzgün sürekli midir?

## Türevler

4. $f(x) = x^3$ olsun. $f(2 + h) = 8 + 12h + r(h)$ yazın, $r(h)$'yi bulun ve $h \to 0$ iken $r(h)/h \to 0$ olduğunu gösterin. Grafiğin $x = 2$'deki teğet doğrusu nedir?
5. $\sin(t^2)$ ve $e^{\cos t}$ fonksiyonlarının türevini alın. Sonra $f(x) = x^3 + x$ olsun. $f$'nin $\mathbb{R}$ üzerinde bir ters fonksiyonu olduğunu gösterin ve $(f^{-1})'(2)$'yi bulun.
6. Ortalama değer teoremini kullanarak bütün $x$ ve $y$ gerçek sayıları için $|\arctan x - \arctan y| \le |x - y|$ olduğunu ispatlayın.
7. $f(x) = \sqrt{1 + x}$ fonksiyonunun $0$'daki 2. mertebeden Taylor polinomunu bulun. Lagrange kalanını kullanarak $|x| \le 0.1$ için hatasının $10^{-4}$'ten küçük olduğunu gösterin.
8. $f(x) = x^3 - 3x$ olsun. Kritik noktalarını bulun ve her birinin yerel minimum mu yoksa yerel maksimum mu olduğuna ikinci türevle karar verin. Sonra $f$'nin $[-2, 3]$ üzerindeki en büyük ve en küçük değerini bulun.

## İntegraller ve sayısal yöntemler

9. $[0, 2]$ üzerinde, $f(1) = 3$ olan bir nokta dışında $f = 0$ olsun. Alt ve üst toplamları kullanarak $f$'nin $[0, 2]$ üzerinde integrallenebilir ve integralinin $0$ olduğunu ispatlayın.
10. $\int_0^1 x e^{x^2} \, dx$ integralini hesaplayın. Sonra $F(x) = \int_0^{x^2} \cos t \, dt$ fonksiyonunun türevini bulun.
11. $\int_1^\infty dx/x^2$ integralinin yakınsadığını gösterin ve değerini bulun. $\int_1^\infty dx/x$ yakınsar mı? Sonra $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ eşitliğini kullanarak $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx$ integralini bulun.
12. $g(x) = \cos x$ fonksiyonunun $[0, 1]$ aralığını kendi içine gönderdiğini ve $[0, 1]$ içindeki $x$ ve $y$ için $|g(x) - g(y)| \le \sin(1) \, |x - y|$ olduğunu gösterin. Bu, $x_{k+1} = \cos x_k$ yinelemesi hakkında ne söyler? Sonra $x^2 - 2 = 0$ için $x_0 = 1$'den Newton yönteminin iki adımını yapın.

## Doğrusal cebir

13. $\mathbf{u} = (1, 2, 2)$ ve $\mathbf{v} = (2, -2, 1)$ olsun. Uzunluklarını ve aralarındaki açıyı bulun. $\mathbf{u} \times \mathbf{v}$ vektörel çarpımını ve $\mathbf{u}$ ile $\mathbf{v}$ üzerindeki paralelkenarın alanını bulun. Sonra orijinden geçen ve $\mathbf{u}$ ile $\mathbf{v}$'yi içeren düzlemin bir denklemini bulun.
14. $S$ düzlemi orijin etrafında saat yönünün tersine $90^\circ$ döndürsün ve $T(x, y) = (x + 2y, 3y)$ olsun. $S$, $T$ ve $T \circ S$'nin matrislerini yazın. $T \circ S$'nin determinantını iki yolla bulun. Birim karenin $T \circ S$ altındaki görüntüsünün alanı nedir? $T \circ S$ tersinir midir?
15. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ olsun. Özdeğerlerini ve özvektörlerden oluşan ortogonal bir tabanı bulun. $q(\mathbf{x}) = \mathbf{x}^{\mathsf T} A \mathbf{x}$ kuadratik formunu yazın ve $A$'nın pozitif tanımlı olup olmadığına karar verin. $q$'nun birim çember üzerindeki en büyük ve en küçük değerini bulun. $B = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ pozitif tanımlı mıdır?
