---
title: "Hazır mısınız?"
source: content/C6-signal-processing/00-front/02-c6-are-you-ready.md
source_hash: "3334e9ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın N8 Fourier Analizi, C3 Sayısal Doğrusal Cebir, P1 Olasılık, C4 Optimizasyon, C1 Sayısal Analiz, N5 Karmaşık Analiz ve A1 Doğrusal Cebir'den kullandığı becerileri kontrol eder. 15 sorusu vardır ve her biri yalnızca birkaç satır gerektirir. Soruları kurşun kalemle, bilgisayar kullanmadan çözün. Yaklaşık 45 dakika ayırın. Cevaplar kitabın sonunda, @sec:c6-answers içindedir ve her cevap o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla doğrunuz varsa Bölüm 1 ile başlayın. Bir soruyu kaçırdıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. Soru 1, 4 ve 8 Bölüm 1'den, soru 2 ise Bölüm 2'den başlayarak gereklidir. Soru 3, 5, 7 ve 9 Bölüm 3 için, soru 6 Bölüm 4 için, soru 14 ise Bölüm 5 için gereklidir. Soru 11 ve 13 Bölüm 8-10 için, soru 10, 12 ve 15 ise Bölüm 9 ve 10 için gereklidir.

## Fourier dönüşümü

1. $-\frac12 \le x \le \frac12$ için $f(x) = 1$ ve öteki $x$'ler için $f(x) = 0$ olsun. $\xi \ne 0$ için ve $\xi = 0$ için $\hat f(\xi) = \int f(x)\, e^{-2\pi i x \xi}\, dx$ değerini bulun.
2. Sürekli bir $f \in L^2(\mathbb{R})$ fonksiyonu $[-1, 1]$'e bant sınırlıdır. $n \in \mathbb{Z}$ olmak üzere $n/2$ noktalarındaki değerleri $f$'yi belirler mi? Bunu hangi teorem, hangi $W$ ile söyler?
3. $k = 0, 1, 2, 3$ için ve $(a_0, a_1, a_2, a_3) = (1, 0, 0, 0)$ sayıları için $A_k = \sum_{n=0}^{3} a_n e^{-2\pi i k n/4}$ değerlerini hesaplayın.
4. $f$, 1. sorudaki fonksiyon olsun ve $0 \le x \le 1$ için $g(x) = 1$, öteki $x$'ler için $g(x) = 0$ olsun. $\int \overline{\hat f(\xi)}\, \hat g(\xi)\, d\xi$ integralini, $\hat g$'yi hesaplamadan bulun. İntegrali $L^2(\mathbb{R})$'de bir iç çarpım olarak okuyun.

## Bilgisayarda doğrusal cebir

5. Elemanları $4$, $1$ ve $\frac12$ olan köşegen matrisin 2-normundaki koşul sayısını bulun.
6. $(0, 1)$, $(1, 2)$ ve $(2, 4)$ noktalarına en küçük kareler anlamında en iyi uyan $y = a + bt$ doğrusunu bulun.
7. Boyutu 100 olan simetrik pozitif tanımlı bir matrisin özdeğerleri yalnızca 1, 2 ve 5'tir. Eşlenik gradyan yöntemi, kesin aritmetikte çözüme en çok kaç adımdan sonra ulaşır?

## Olasılık

8. $X_1, \dots, X_{100}$ değişkenleri bağımsızdır ve her birinin varyansı 4'tür. Ortalamalarının varyansını ve standart sapmasını bulun.
9. $X$, beklenen değeri 10 ve varyansı 9 olan normal dağılıma sahip olsun. Standart normal dağılım fonksiyonu $\Phi$ için $\Phi(2) = 0.9772$ olduğuna göre $\mathbb{P}(X > 16)$ olasılığını bulun.
10. 20 olayın her birinin olasılığı en çok 0.002'dir. Bunlardan en az birinin gerçekleşme olasılığı için ne söyleyebilirsiniz? Olayların bağımsız olması gerekir mi?

## Dışbükey optimizasyon

11. $f(x) = |x|$ fonksiyonunun $x = 0$'daki bütün alt gradyanlarını bulun. Bunları kullanarak $x = 0$'ın $|x| + \frac{x}{2}$ ifadesini $\mathbb{R}$ üzerinde minimum yaptığını gösterin.
12. Şu doğrusal programın dualini yazın: $x_1 + x_2 \ge 3$ ve $x_1, x_2 \ge 0$ kısıtlarıyla $x_1 + 2x_2$ ifadesini minimize edin. İki problemin de en iyi değerlerini bulun.
13. $\frac12 (x - 3)^2 + |x|$ ifadesini minimum yapan $x$'i bulun. $3$ yerine $0.5$ konursa cevap ne olur?

## Karmaşık sayılar ve sıfır uzayları

14. $\dfrac{1}{z^2 - 1}$ fonksiyonunun $z = 1$'deki rezidüsünü bulun. Bunu kullanarak bu fonksiyonun, saat yönünün tersine bir kez dolaşılan $|z - 1| = 1$ çemberi üzerindeki integralini bulun.
15. $\begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ matrisinin sıfır uzayını bulun.
