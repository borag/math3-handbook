---
title: "Hazır mısınız?"
source: content/N9-partial-differential-equations/00-front/02-n9-are-you-ready.md
source_hash: "dd95e8e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N4 Adi Diferansiyel Denklemler ve N8 Fourier Analizi kitaplarından, ayrıca bunların kapanışındaki N2, N5, N6 ve N7'den kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n9-answers içinde yer alır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 1, 2 ve 8. sorular Bölüm 1'den itibaren, 4. soru Bölüm 2'den itibaren gerekir. 3, 7 ve 11. sorular Bölüm 3 için, 6. soru Bölüm 4 için gerekir. 9, 10 ve 14. sorular Bölüm 5 için, 5 ve 13. sorular Bölüm 7 için, 12. soru Bölüm 8 için, 15. soru Bölüm 11 için gerekir.

## Çok değişken

1. $B$, sınırındaki dışa doğru birim normal $\nu$ olmak üzere $\mathbb{R}^3$'ün birim yuvarı ve $F(x) = x$ olsun. $\int_B \operatorname{div} F \, dx$ ve $\int_{\partial B} F \cdot \nu \, dS$ integrallerini hesaplayın. Bunların eşit olduğunu hangi teorem söyler?
2. $\mathbb{R}^3$ üzerinde $x^2 + y^2 - 2z^2$ fonksiyonunun Laplasyenini hesaplayın. Sonra $\mathbb{R}^3$'ün bir $x \neq 0$ noktasında $1/|x|$ fonksiyonunun Laplasyenini hesaplayın. $r = |x|$ yazın ve $\Delta w(r) = w''(r) + \frac{2}{r}w'(r)$ eşitliğini kullanın.
3. $\mathbb{R}^3$'ün $B$ birim yuvarı üzerinde $\int_B |x|^2 \, dx$ integralini küresel koordinatlarda hesaplayın. $|x|^2$'nin $B$ üzerindeki ortalaması nedir?

## Adi diferansiyel denklemler

4. $x' = x^2$ denklemini $x(0) = a > 0$ ile çözün. Çözüm, 0'ı içeren hangi aralıkta vardır? Cevap, $\mathbb{R}$ üzerindeki $x^2$ alanının akışı hakkında ne söyler?
5. $y(0) = y(1) = 0$ ile $-y'' = \lambda y$ denkleminin 0 olmayan bir çözümünün bulunduğu bütün $\lambda$ sayılarını ve bu çözümleri bulun. Bunların arasında neden hiçbir $\lambda \le 0$ yoktur?
6. $y(0) = y(1) = 0$ ile $-y'' = f$ probleminin Green fonksiyonu, $x \le s$ için $G(x, s) = x(1 - s)$ ve $s \le x$ için $s(1 - x)$'tir. $y(x) = \int_0^1 G(x, s) \, ds$ integralini hesaplayın ve $-y'' = 1$ olduğunu kontrol edin.

## Karmaşık analiz

7. $u(x, y) = e^x \cos y$ fonksiyonu holomorf bir fonksiyonun gerçek kısmıdır. Hangi fonksiyonun? $u$'nun, merkezi 0 ve yarıçapı 3 olan çember üzerindeki ortalamasını bulun.
8. $f$, $|z| < 2$ diskinde holomorf olsun ve orada $|f| \le 1$ olsun. $|f^{(k)}(0)|$ için, böyle her $f$ için geçerli olan bir sınır verin.

## Ölçü ve Hilbert uzayları

9. $t > 0$ için $\int_{\mathbb{R}^n} e^{-|x|^2/(4t)} \, dx$ integralini hesaplayın.
10. $g$, $\mathbb{R}$ üzerinde sınırlı ve ölçülebilir olsun ve $t > 0$ için $F(t) = \int_{\mathbb{R}} e^{-tx^2} g(x) \, dx$ olsun. $F'(t) = -\int_{\mathbb{R}} x^2 e^{-tx^2} g(x) \, dx$ olduğunu gösterin. Verilen bir $t_0 > 0$ yakınında hangi sınıra ihtiyacınız var?
11. $\eta$, $\mathbb{R}$ üzerinde değerleri en az 0 olan, $(-1, 1)$ dışında sıfır olan ve integrali 1 olan pürüzsüz bir fonksiyon olsun. $0 < \varepsilon < 1$ ile $\eta_\varepsilon(x) = \varepsilon^{-1}\eta(x/\varepsilon)$ ve $g = 1_{[-1, 1]}$ olsun. $\eta_\varepsilon * g$ nerede 1'e, nerede 0'a eşittir?
12. $L^2[0, 1]$ gerçek Hilbert uzayı üzerinde $\ell(f) = \int_0^1 x f(x) \, dx$ olsun. Her $f$ için $\ell(f) = \langle f, w \rangle$ olan $w$ fonksiyonunu ve $\|\ell\|$ değerini bulun.
13. $e_1, e_2, \ldots$ bir Hilbert uzayının tam bir ortonormal sistemi ve $T(\sum a_k e_k) = \sum k^{-2} a_k e_k$ olsun. $T$ neden kompakttır? $e_1$'e ortogonal olan $v$ birim vektörleri üzerinde $\langle Tv, v \rangle$'nin en büyük değerini bulun.

## Fourier analizi

14. Çember üzerinde $u_t = u_{\theta\theta}$ denkleminin $u(\theta, 0) = \cos\theta + \cos 3\theta$ olan bir $u(\theta, t)$ çözümünü bulun. $\theta = 0$ ve $t = 1$'de iki teriminden hangisi daha büyüktür ve ötekinin kaç katıdır?
15. N8'in $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi}\,dx$ Fourier dönüşümünü kullanın. $f$, $\mathbb{R}$ üzerinde bir Schwartz fonksiyonu olsun. $u - u'' = f$ denkleminin bir $u$ Schwartz çözümü vardır. $\hat{u}$'yu $\hat{f}$ cinsinden bulun. Paydada neden sıfır yoktur ve $u + u'' = f$ için ne bozulur?
