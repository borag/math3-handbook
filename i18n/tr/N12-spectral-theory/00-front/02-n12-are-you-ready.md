---
title: "Hazır mısınız?"
source: content/N12-spectral-theory/00-front/02-n12-are-you-ready.md
source_hash: "d6053bba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N8 Fourier Analizi kitabından ve onun kapanışındaki N6 ve N7'den kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n12-answers içinde yer alır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 2, 4, 5, 7 ve 13. sorular Bölüm 1'den itibaren, 6 ve 15. sorular Bölüm 2'den itibaren gerekir. 1, 3, 8, 11 ve 12. sorular Bölüm 3 için, 10 ve 14. sorular Bölüm 4 için gerekir. 9. soru Bölüm 9 için, 10. sorudaki iz Bölüm 11 için, 14. sorudaki dağılma sınırı Bölüm 12 için gerekir.

## Ölçü ve integral

1. $\nu$, $[0, 1]$ üzerinde dağılım fonksiyonu Cantor fonksiyonu olan ölçü ve $\lambda$, $[0, 1]$ üzerindeki Lebesgue ölçüsü olmak üzere $\mu = \delta_{1/2} + \lambda + \nu$ olsun. $\mu$'nün $\lambda$'ya göre Lebesgue ayrışımını yazın. Hangi parçanın bir yoğunluğu vardır ve bu yoğunluk nedir?
2. $g$, $\mathbb{R}$ üzerinde gerçek, ölçülebilir bir fonksiyon ve $f \in L^2(\mathbb{R})$ olsun. $t \to 0$ iken $\int |e^{itg(x)} - 1|^2 \, |f(x)|^2 \, dx \to 0$ olduğunu gösterin. Hangi teoremi kullanıyorsunuz ve hangi fonksiyon baskındır?
3. $C([0, 1])$ üzerinde $\Lambda(\varphi) = \sum_{n \ge 1} 2^{-n}\varphi(1/n)$ olsun. $\Lambda$'nın pozitif bir doğrusal fonksiyonel olduğunu gösterin. Hangi $\mu$ ölçüsü $\Lambda(\varphi) = \int \varphi \, d\mu$ verir ve $\mu([0, 1])$ nedir?

## Fonksiyonel analiz

4. $D$, $\sum n^2|a_n|^2 < \infty$ olan $a \in \ell^2$'lerin kümesi olsun ve $D$ üzerinde $Ta = (n a_n)$ olsun. $T$'nin grafiğinin $\ell^2 \times \ell^2$'de kapalı olduğunu ve $T$'nin sınırlı olmadığını gösterin. Bu, kapalı grafik teoremiyle neden çelişmez?
5. $L^2(0, 1)$ üzerinde $(Mf)(x) = xf(x)$ olsun. $M$'nin spektrumunu bulun ve $M$'nin özdeğeri olmadığını gösterin. $\lambda \in (0, 1)$ için $\lVert (M - \lambda)f_k \rVert \to 0$ olan $f_k$ birim vektörlerini bulun.
6. $T$, bir Hilbert uzayı üzerinde sınırlı öz-eşlenik bir operatör ve $b \ne 0$ olmak üzere $z = a + ib$ olsun. Her $x$ için $\lVert (T - z)x \rVert \ge |b|\,\lVert x \rVert$ olduğunu gösterin. Bu, $(z - T)^{-1}$'in normu için ne verir?
7. $L^2(0, 1)$ üzerinde $(Vf)(x) = \int_0^x f(y) \, dy$ olsun. $V^n$'nin, çekirdeği $y < x$ için $(x - y)^{n-1}/(n - 1)!$, $y > x$ için 0 olan integral operatörü olduğunu ve $\lVert V^n \rVert \le 1/(n - 1)!$ olduğunu gösterin. $V$'nin spektral yarıçapını ve spektrumunu bulun. 0 bir özdeğer midir?
8. $L^2(0, 1)$ üzerinde $(Kf)(x) = \int_0^1 \min(x, y) f(y) \, dy$ olsun. $K$'nin özdeğerlerini ve normlanmış özfonksiyonlarını bulun.
9. 8\. sorudaki $K$'nin en büyük özdeğeri için bir alt sınır bulmak üzere $K$'nin Rayleigh bölümünde $f = 1$ fonksiyonunu kullanın. Bu sınırı kesin değerle karşılaştırın.
10. 8\. sorunun $K$'si için $\int_0^1\!\int_0^1 \min(x, y)^2 \, dx \, dy$ ve $\int_0^1 \min(x, x) \, dx$ integrallerini hesaplayın. Bunlar $K$'nin özdeğerlerinin hangi toplamlarıdır?
11. $T$, $\sigma(T) = [0, 1] \cup \{2\}$ olan sınırlı öz-eşlenik bir operatör olsun. $\lVert T^2 - 2T \rVert$'yi bulun. $\sigma(T)$ üzerinde öyle bir sürekli $g$ fonksiyonu bulunduğunu gösterin ki $g(T)$, 0 da birim operatör de olmayan ve $T$ ile değişmeli olan bir izdüşüm olsun.
12. 5\. sorunun $M$'si ve $[0, 1]$ üzerinde sürekli bir $f$ fonksiyonu için $f(M)$ hangi operatördür? $\sqrt{M}$ ve $(M + 1)^{-1}$'i bulun.

## Fourier analizi

13. $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi}\,dx$ dönüşümünü kullanın. $\mathbb{R}$'nin Schwartz uzayındaki $f$ için, $-f''$'nün dönüşümünün $4\pi^2\xi^2\hat{f}$ olduğunu ve $\lVert f' \rVert_2^2 = \langle f, -f'' \rangle$ olduğunu gösterin. Hangi $f \in L^2(\mathbb{R})$ için $\xi^2\hat{f}$, $L^2(\mathbb{R})$'dedir?
14. $u$, Schwartz uzayındaki bir $f$ için $u(\cdot, 0) = f$ ile $\mathbb{R}$ üzerinde $iu_t + u_{xx} = 0$ denklemini çözsün. $\hat{u}(\xi, t)$'yi $\hat{f}$ cinsinden yazın ve bütün $t$'ler için $\lVert u(\cdot, t) \rVert_2 = \lVert f \rVert_2$ olduğunu gösterin. N8, $|u(x, t)|$ için $\lVert f \rVert_1$ cinsinden hangi sınırı verir?
15. $h_0(x) = e^{-\pi x^2}$ olsun. $h_0$'ın kendi dönüşümüne eşit olduğunu ve $-h_0'' + 4\pi^2x^2h_0 = 2\pi h_0$ olduğunu gösterin.
