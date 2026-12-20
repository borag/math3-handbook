---
title: Hazır mısınız?
source: content/N6-measure/00-front/02-n6-are-you-ready.md
source_hash: "9904c02f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar, N1 Analiz, N2 Çok Değişkenli Analiz, N3 Gerçel Analiz ve G1 Topoloji kitaplarından kullandığı becerileri denetler. Testte 15 soru var. Soruları kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n6-answers kısmındadır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, cevabının belirttiği kısmı, bu kitabın o beceriye ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 1 ile 8, Bölüm 1'den itibaren gerekir. Soru 9, Bölüm 3, 9 ve 10 için gerekir. Soru 10 ve 11, Bölüm 7 ve 11 için gerekir. Soru 12 ile 15, Bölüm 3, 8 ve 12 için gerekir.

## Kümeler ve diziler

1. Uç noktaları rasyonel olan ve $a < b$ koşulunu sağlayan $(a, b)$ açık aralıklarının kümesinin sayılabilir olduğunu gösterin. $\mathbb{N}$'nin bütün alt kümelerinin kümesi sayılabilir midir?
2. $n \ge 1$ için $a_n = (-1)^n + \frac{1}{n}$ olsun. $\sup_n a_n$, $\inf_n a_n$, $\limsup_{n \to \infty} a_n$ ve $\liminf_{n \to \infty} a_n$ değerlerini bulun.

## Tek değişkenli integraller

3. $[0, 1]$ üzerinde $f(x) = x$ olsun ve $[0, 1]$ aralığını uzunluğu $\frac{1}{n}$ olan $n$ aralığa bölün. Bu bölüntü için $f$'nin alt toplamını ve üst toplamını hesaplayın ve buradan $\int_0^1 x \, dx$ değerini çıkarın.
4. Rasyonel $x$ için $D(x) = 1$, irrasyonel $x$ için $D(x) = 0$ olsun. $D$'nin $[0, 1]$ üzerindeki her alt toplamının 0, her üst toplamının 1 olduğunu gösterin. $D$ Riemann integrallenebilir midir?
5. $\int_1^\infty x^{-p} \, dx$ hangi $p > 0$ için yakınsar? $\int_0^1 x^{-p} \, dx$ hangi $p > 0$ için yakınsar?
6. $[0, 1]$ üzerinde $f_n(x) = 2n^2 x e^{-n^2 x^2}$ olsun. $f_n$'nin noktasal limiti $f$'yi bulun. $\int_0^1 f_n(x) \, dx$ değerini ve bunun limitini hesaplayın. Yakınsaklık düzgün müdür?

## Sıfır ölçülü kümeler

7. $[0, 1]$ içindeki rasyonel sayıların kümesinin sıfır ölçülü olduğunu gösterin. Cantor kümesinin sıfır ölçülü olduğunu gösterin.
8. Cantor kümesinin gösterge fonksiyonu $[0, 1]$ üzerinde Riemann integrallenebilir midir? Öyleyse integrali nedir?
9. $F(x) = x^2$ fonksiyonunun $[-1, 1]$ üzerindeki toplam değişimini bulun ve $F$'yi iki artan fonksiyonun farkı olarak yazın.

## Çok değişkenli integraller

10. $R = [0, 1] \times [0, 2]$ dikdörtgeni üzerinde $\iint_R x y^2 \, dA$ integralini her iki sırayla ardışık integral olarak hesaplayın.
11. $\iint_{x^2 + y^2 \le 1} (x^2 + y^2) \, dA$ integralini kutupsal koordinatlarda hesaplayın. Değişken değiştirme hangi çarpanı ekler?

## Uzaylar

12. $U = \{x \in \mathbb{R} : |x - 1| > 2\} \cup (0, \frac{1}{2})$ kümesini ayrık açık aralıkların birleşimi olarak yazın. $\mathbb{R}$'nin her açık kümesi neden sayılabilir çoklukta ayrık açık aralığın birleşimidir?
13. $K \subseteq \mathbb{R}$ kompakt, $U \supseteq K$ açık ve $U \ne \mathbb{R}$ olsun. $K$'ye uzaklığı $\delta$'dan küçük olan her noktanın $U$ içinde kaldığı bir $\delta > 0$ bulunduğunu gösterin.
14. $C[0, 1]$, $\|f\|_\infty = \sup |f|$ normu için tam mıdır? $\|f\|_1 = \int_0^1 |f(x)| \, dx$ normu için tam mıdır?
15. $[0, 1]$ üzerinde $f = 1$ ve $(-1, 2)$ dışında $f = 0$ olan sürekli bir $f \colon \mathbb{R} \to [0, 1]$ fonksiyonu bulun. Urysohn lemması normal bir uzayda ne söyler?
