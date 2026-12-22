---
title: Hazır mısınız?
source: content/C3-numerical-linear-algebra/00-front/02-c3-are-you-ready.md
source_hash: "7f7a1e62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N2 Çok Değişkenli Analiz, A1 Doğrusal Cebir, A2 İleri Doğrusal Cebir ve C1 Sayısal Analiz kitaplarından kullandığı becerileri yoklar. 15 sorusu var. Soruları kurşun kalem ve cep hesap makinesiyle, program kullanmadan çözün. Çoğu kişi için yaklaşık 45 dakika gerekir. Cevaplar kitabın sonunda, @sec:c3-answers içinde yer alır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaparsanız Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, cevabında belirtilen kısmı, bu kitabın o beceriyi gerektiren bölümüne gelmeden önce okuyun. Soru 1, 2, 12 ve 13, Bölüm 1'den itibaren gerekir. Soru 3 ve 4, Bölüm 2, 3 ve 8 için, soru 5 ve 6 Bölüm 4 için, soru 7 de Bölüm 3 ve 13 için gerekir. Soru 8 Bölüm 1 ve 5 için, soru 9 Bölüm 6, 7, 10 ve 12 için, soru 10 da Bölüm 6 için gerekir. Soru 11 Bölüm 9 ve 13 için, soru 14 Bölüm 7 ve 10 için, soru 15 de Bölüm 9 ve 12 için gerekir.

## Normlar ve ayrışımlar

1. $x = (3, -4)$ için $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun. Üç birim yuvarı $\{x \in \mathbb{R}^2 : \lVert x \rVert \le 1\}$ aynı resimde çizin ve bu resimle $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$ eşitsizliğinin nedenini açıklayın.
2. $A$, satırları $(2, -1)$ ve $(4, 3)$ olan matris olsun. 1-normuyla ve maksimum normuyla donatılmış $\mathbb{R}^2$'nin bir dönüşümü olarak $A$'nın normları olan $\lVert A \rVert_1$ ve $\lVert A \rVert_\infty$ değerlerini bulun.
3. Satırları $(1, 2, 1)$, $(2, 5, 3)$ ve $(1, 4, 6)$ olan matrisin LU ayrışımını satırların yerini değiştirmeden bulun ve bunu kullanarak determinantı bulun.
4. Yoğun bir $n$'ye $n$ matriste yok etme yaklaşık $2n^3/3$ işlem gerektirir. $n = 1000$ için yaklaşık kaç işlem gerektirir? $n$ iki katına çıkarıldığında süre kaç katına çıkar?
5. $x = (3, 4)$ için $v = x - 5e_1$ olmak üzere $H = I - 2vv^{\mathsf{T}}/(v^{\mathsf{T}} v)$ Householder yansımasını bulun. $Hx = (5, 0)$ olduğunu ve $H$'nin simetrik ve ortogonal olduğunu kontrol edin.
6. $A$'nın satırları $(1, 0)$, $(1, 1)$ ve $(1, 2)$, $b = (1, 2, 2)$ olmak üzere $Ax = b$ için en küçük kareler çözümünü bulun. $b - Ax$ artığının $A$'nın her iki sütununa da ortogonal olduğunu kontrol edin.
7. Satırları $(9, 3)$ ve $(3, 5)$ olan matrisin $A = LL^{\mathsf{T}}$ olacak biçimdeki $L$ Cholesky çarpanını bulun.
8. Satırları $(2, 2)$ ve $(-1, 1)$ olan matrisin tekil değerlerini $A^{\mathsf{T}} A$ matrisinin özdeğerlerinden bulun ve $\kappa_2(A)$ koşul sayısını bulun.

## Özdeğerler ve yinelemeler

9. Satırları $(2, 1)$ ve $(1, 2)$ olan $A$ matrisinin özdeğerlerini ve birim özvektörlerini bulun ve $A = Q \Lambda Q^{\mathsf{T}}$ yazın. Sonra $x = (1, 0)$ vektörünün $x^{\mathsf{T}} A x / x^{\mathsf{T}} x$ Rayleigh bölümünü bulun ve bunun neden iki özdeğerin arasında olduğunu söyleyin.
10. Satırları $(4, 1, 0)$, $(0.5, -2, 0.5)$ ve $(0, 1, 7)$ olan matrisin Gershgorin disklerini çizin. Her diskin tek bir özdeğer içerdiğini gösterin ve üç özdeğerin neden gerçek olduğunu açıklayın.
11. Satırları $(4, 1)$ ve $(1, 4)$ olan matris için Jacobi yönteminin yineleme matrisini ve onun spektral yarıçapını bulun. Hata her adımda yaklaşık hangi çarpanla azalır?
12. IEEE çift duyarlığın $u$ birim yuvarlaması kaçtır? $1 + 2^{-54}$ işleminin hesaplanan değeri nedir ve neden?
13. $\operatorname{fl}(a \circ b) = (a \circ b)(1 + \delta)$ ve $\lvert \delta \rvert \le u$ olan standart modelde, $(a + b) + c$ işleminin hesaplanan değerinin, $\lvert \theta_i \rvert \le \gamma_2$ olmak üzere $a(1 + \theta_1)$, $b(1 + \theta_2)$ ve $c(1 + \theta_3)$ sayılarının kesin toplamı olduğunu gösterin.
14. Satırları $(2, 1)$ ve $(1, 2)$ olan matris için $x_0 = (1, 0)$ başlangıcından kuvvet yönteminin bir adımını atın ve $x_1$'in Rayleigh bölümünü bulun. Yöntem hangi özdeğere yakınsar ve doğrultunun hatası her adımda hangi çarpanla azalır?
15. $T_0 = 1$ ve $T_1 = x$ olmak üzere $T_{k+1}(x) = 2x T_k(x) - T_{k-1}(x)$ indirgeme bağıntısıyla $T_3$ Chebyshev polinomunu bulun. Değerlerini $1$, $1/2$, $-1/2$ ve $-1$ noktalarında ve $2$ noktasında bulun.
