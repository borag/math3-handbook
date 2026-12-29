---
title: "Hazır mısınız?"
source: content/N23-special-functions-asymptotics-approximation/00-front/02-n23-are-you-ready.md
source_hash: "11f1b96b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N4 Adi Diferansiyel Denklemler, N5 Karmaşık Analiz, N6 Ölçü, N8 Fourier Analizi ve N3 Gerçek Analiz kitaplarından kullandığı becerileri yoklar. Testte 15 soru vardır. Onları kalemle ve basit bir hesap makinesiyle çözün. Çoğu kişiye yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:n23-answers kısmındadır ve her cevap o beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, cevabının adını verdiği kısmı, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 9 neredeyse her bölüm için gereklidir. Soru 6 ve 7 Bölüm 1 için, Soru 8 ve 14 Bölüm 2 için, Soru 13 ise Bölüm 3 için gereklidir. Soru 8, 10, 11, 12 ve 14 Bölüm 4 için, Soru 2, 5 ve 7 Bölüm 5 için, Soru 5, 7 ve 14 ise Bölüm 6 için gereklidir. Soru 1, 5 ve 6 Bölüm 7 için, Soru 4 ve 11 Bölüm 8 için, Soru 1, 2, 4 ve 7 ise Bölüm 9 için gereklidir. Soru 3, 5, 7, 10 ve 14 Bölüm 10 için, Soru 5, 10, 11 ve 12 Bölüm 11 için, Soru 15 ise Bölüm 12 ve 13 için gereklidir.

## Diferansiyel denklemler

1. $x^2 y'' + x y' + (x^2 - \frac19) y = 0$ denklemini ele alın. 0 ne tür bir noktadır? İndis denklemini ve köklerini bulun. Frobenius yöntemi, logaritma olmadan, seri biçiminde iki bağımsız çözüm verir mi?
2. $(0, \infty)$ üzerinde $y'' + \frac1x y' + y = 0$ denkleminin iki çözümünün Wronskiyeni $x = 1$'de 2'dir. Bütün $x > 0$ için Wronskiyenlerini bulun. $x$ 0'a yakınsarken iki çözüm ve birinci türevleri hep birlikte sınırlı kalabilir mi?
3. $y(0) = 1$ ile $y' + 2y = e^{-t}$ denklemini Laplace dönüşümüyle çözün. Son adım, dönüşüm hakkında hangi olguyu kullanır?
4. $y$, $(0, \infty)$ üzerinde $y'' + \left(1 + \frac{1}{4x^2}\right) y = 0$ denkleminin sıfır fonksiyonu olmayan gerçek bir çözümü olsun. $y$'nin $a > 0$ olan her $(a, a + \pi)$ aralığında bir sıfırı olduğunu gösterin.

## Karmaşık fonksiyonlar

5. $\int_{-\infty}^\infty \frac{\cos x}{x^2 + 1} \, dx$ integralini bir rezidüyle hesaplayın. İntegrale neden $\cos z$ değil de $e^{iz}$ koyarsınız?
6. $\Gamma(\frac14) \, \Gamma(\frac34)$ çarpımını tablo kullanmadan hesaplayın. $\Gamma$'nın $-2$'deki rezidüsünü bulun.
7. $(-\infty, 0]$ dışındaki $z$ için $z^{1/2} = e^{\frac12 \operatorname{Log} z}$ olsun. $z$ üst yarı düzlemden ve alt yarı düzlemden $-4$'e yakınsarken $z^{1/2}$'nin limitlerini bulun. $z = w = e^{3\pi i/4}$ için $(zw)^{1/2} = z^{1/2} w^{1/2}$ midir?
8. Zeta fonksiyonunun 1 noktasındaki davranışı ve $\operatorname{Re} s = 1$ doğrusu üzerindeki sıfırları hakkında ne biliyorsunuz? Bundan, bu doğrunun noktalarının yakınında $-\frac{\zeta'(s)}{\zeta(s)} - \frac{1}{s - 1}$ için ne çıkar?

## Lebesgue integrali

9. $\lim_{n \to \infty} \int_0^\infty \frac{n \sin(x/n)}{x (1 + x^2)} \, dx$ limitini bulun ve kullandığınız teoremin adını verin. $f_n$, $(0, \frac1n)$ üzerinde $n$ ve başka yerde 0 olsun. Aynı teorem neden $\int f_n \, dx$'e uygulanamaz?
10. $f$ ve $g$, $L^1(\mathbb{R})$'de olsun. $(f * g)(x) = \int f(x - y) g(y) \, dy$ hangi $x$ için vardır ve $L^1$'deki normu ne kadar büyüktür? $h$ 0'a yakınsarken $\int \lvert f(x - h) - f(x) \rvert \, dx$'e ne olur?

## Fourier serileri ve dönüşümleri

11. $a > 0$ olsun. $\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} \, dx$ ile $e^{-ax^2}$'nin Fourier dönüşümünü yazın. Dönüşümün 0'daki değeri ne söyler?
12. $f(x) = \max(0, 1 - \lvert x \rvert)$ olsun. $f$'yi bir evrişim olarak yazın, $\hat f$'yi ve sıfırlarını bulun. $\int \hat f(\xi) \, d\xi$ nedir?
13. $1 - 1 + 1 - 1 + \cdots$ serisinin kısmi toplamlarının ortalamalarının limitini ve serinin Abel toplamını bulun. Limitler varsa aynısını $1 - 2 + 3 - 4 + \cdots$ için yapın.
14. $\sum_{n = -\infty}^{\infty} e^{-\pi n^2/100}$ toplamını, $10^{-100}$'ün çok altında bir hatayla hesaplamak için Poisson toplamasını kullanın. $L^1(\mathbb{R})$'deki bir fonksiyonun Fourier dönüşümü sonsuzda nasıl davranır?

## En iyi yaklaşım

15. $p(x) = \frac34 x$'in, derecesi en çok 2 olan gerçek polinomlar arasında $[-1, 1]$ üzerinde $x^3$'ün bir en iyi yaklaşımı olduğunu gösterin. En büyük hata nedir? $-1, -\frac12, \frac12, 1$ noktalarına bakın.
