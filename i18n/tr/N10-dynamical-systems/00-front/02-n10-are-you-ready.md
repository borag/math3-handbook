---
title: Hazır mısınız?
source: content/N10-dynamical-systems/00-front/02-n10-are-you-ready.md
source_hash: "a4ff488d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz, N2 Çok Değişkenli Analiz, N3 Gerçel Analiz, N4 Adi Diferansiyel Denklemler, G1 Topoloji, A1 Doğrusal Cebir ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri denetler. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n10-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının adını verdiği kısmı okuyun. 1'den 4'e kadar olan sorular Bölüm 1'den itibaren gereklidir. 5'ten 7'ye kadar olan sorular Bölüm 8'den 10'a kadar olan bölümler ve Bölüm 13 için gereklidir. 8'den 11'e kadar olan sorular Bölüm 2, 3, 4, 8 ve 12 için gereklidir. 12'den 15'e kadar olan sorular Bölüm 1'den 5'e kadar olan bölümler için gereklidir.

## Yineleme ve türevler

1. $x_0 = 1$ olmak üzere $x_{n+1} = \frac{1}{2}\left(x_n + \frac{2}{x_n}\right)$ olsun. $x_1$ ve $x_2$ değerlerini hesaplayın. Dizinin pozitif bir limiti varsa bu limitin $\sqrt{2}$ olduğunu gösterin.
2. $g(x) = \cos x$ fonksiyonunun $[0, 1]$ aralığını kendi içine taşıdığını ve orada $|g'(x)| \le \sin 1 < 1$ olduğunu gösterin. Bu durumda büzülme ilkesi $\cos x = x$ denklemi hakkında ne söyler?
3. $f(x) = x^3 - x$ olsun. $[-1, 1]$ aralığındaki her $x$ ve $y$ için $|f(x) - f(y)| \le 2|x - y|$ olduğunu gösterin.
4. $F(x, y) = (x + y^2, \, y + x^2)$ olsun. $F$ fonksiyonunun $(0, 0)$ yakınında neden türevlenebilir bir tersi vardır?

## Kompakt kümeler ve diziler

5. $\frac{1}{4}$ sayısı orta üçte birler Cantor kümesinde midir? Sayının 3 tabanındaki açılımını yazın.
6. $X$ kompakt bir metrik uzay ve $f \colon X \to X$ sürekli bir dönüşüm olsun. $f(X)$ kümesinin kompakt olduğunu ve $\{x : f(x) = x\}$ sabit noktalar kümesinin kapalı olduğunu gösterin.
7. $s = (s_0, s_1, \ldots)$ dizilerinin $\{0, 1\}^{\mathbb{N}}$ kümesine, $\{0, 1\}$ ayrık olmak üzere çarpım topolojisini verin. $s_0 = 0$ olan dizilerin kümesi açık mıdır? Kapalı mıdır?

## Matrisler

8. $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrisinin özdeğerlerini bulun. Birinin 1'den büyük, diğerinin 0 ile 1 arasında olduğunu gösterin.
9. $J = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ olsun. Her $n \ge 1$ için $J^n$ matrisini hesaplayın.
10. $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ matrisinin spektral yarıçapını bulun. $n \to \infty$ iken $\|A^n\|^{1/n}$ ifadesinin limiti nedir?
11. $B = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ olsun. $B^2$ matrisinin bütün elemanlarının pozitif olduğunu gösterin. Perron-Frobenius teoremi, $B$ matrisinin modülü en büyük olan özdeğeri hakkında ne söyler?

## Diferansiyel denklemler

12. $A = \begin{pmatrix} -1 & 0 \\ 0 & 2 \end{pmatrix}$ için $x' = Ax$ denklemini çözün. Hangi başlangıç noktaları için çözüm $t \to \infty$ iken $0$'a yakınsar?
13. $x' = y$, $y' = x - x^3$ sisteminin denge noktalarını bulun. $(0, 0)$'daki denge noktasını doğrusallaştırmayla sınıflandırın. Doğrusallaştırma $(1, 0)$ noktasında ne söyler ve bir ilk integral buna ne ekler?
14. $V(x, y) = x^2 + y^2$ fonksiyonunun, $x' = -x + y$, $y' = -x - y^3$ sistemi için orijinde bir Lyapunov fonksiyonu olduğunu gösterin. Orijin asimptotik kararlı mıdır?
15. Kutupsal koordinatlarda $r' = r(1 - r^2)$ ve $\theta' = 1$ olsun. Periyodik yörüngeyi bulun. Pozitif $x$ ekseni üzerindeki $P$ Poincaré dönüşümünü ve $P'(1)$ değerini hesaplayın. Periyodik yörünge kararlı mıdır?
