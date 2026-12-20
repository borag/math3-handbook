---
title: Hazır mısınız?
source: content/P3-probability-theory/00-front/02-p3-are-you-ready.md
source_hash: "969e0e6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın P1 Olasılık ve N6 Ölçü kitaplarından kullandığı becerileri kontrol eder. 15 soru içerir. Soruları kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 45 dakika yeter. Cevaplar kitabın sonunda, @sec:p3-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1'den başlayın. Bir soruyu yanlış yaptıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın belirttiği kısmı okuyun. Soru 1 ile 9, Bölüm 1'den itibaren gerekir. Soru 10, Bölüm 1 ve 3 için gerekir. Soru 11 ve 12, Bölüm 2, 3 ve 4 için gerekir. Soru 13 ve 14, Bölüm 2 ve 9 için gerekir. Soru 15, Bölüm 8, 9 ve 11 için gerekir.

## Olaylar ve dağılımlar

1. $\Omega = \{1, 2, 3, 4, 5, 6\}$ kümesinde $\mathcal{A}$, $\{1, 2\}$ ve $\{1, 3\}$ olaylarını içeren en küçük σ-cebir olsun. $\mathcal{A}$ içindeki en küçük boş olmayan olayları bulun ve $\mathcal{A}$ içindeki olayları sayın.
2. $U$, $(0, 1)$ üzerinde düzgün olsun ve $\lambda > 0$ olsun. $X = -\frac{1}{\lambda} \log U$ için dağılım fonksiyonunu bulun. Bu hangi dağılımdır?
3. $X$, $k = 1, 2, \ldots$ için $\mathbb{P}(X = k) = (1 - p)^{k - 1} p$ olan geometrik bir değişken olsun, burada $0 < p < 1$. $\mathbb{E}[X] = \sum_{k \ge 0} \mathbb{P}(X > k)$ formülünden $\mathbb{E}[X]$ değerini hesaplayın.
4. $A_1, A_2, \ldots$ olayları için $\mathbb{P}(A_n) = \frac{1}{n^2}$ olsun. Bunlardan sonsuz çoğunun gerçekleşme olasılığı nedir? Bunu hangi teorem söyler?

## Toplamlar ve limitler

5. $X_1, X_2, \ldots$ bağımsız olsun, ortalamaları $\mu$ ve varyansları $\sigma^2$ olsun ve $S_n = X_1 + \cdots + X_n$ olsun. $\mathbb{P}(|S_n / n - \mu| \ge \varepsilon)$ için bir üst sınır verin ve büyük sayılar zayıf yasasını çıkarın.
6. $p$ parametreli bir Bernoulli değişkeninin ve bu türden $n$ bağımsız değişkenin toplamının moment üreten fonksiyonunu bulun. İkinci moment üreten fonksiyon hangi dağılıma aittir?
7. Hilesiz bir madenî para 10 000 kez atılıyor. Merkezî limit teoremini kullanarak en az 5100 kez tura gelme olasılığını yaklaşık olarak hesaplayın.
8. Hilesiz bir zar atın ve gelen sayıya $N$ deyin. Sonra $N$ hilesiz madenî para atın ve tura sayısına $H$ deyin. $N$'ye koşullayarak $\mathbb{E}[H]$ değerini hesaplayın.
9. $\{1, 2\}$ üzerindeki bir Markov zincirinin geçiş matrisi $\begin{pmatrix} 1 - a & a \\ b & 1 - b \end{pmatrix}$ olsun, burada $0 < a, b < 1$. Durağan dağılımını bulun. $X_n$'nin dağılımı her başlangıçtan ona yakınsar mı?

## Ölçü ve integral

10. $\mathbb{R}$'nin Borel kümeleri üzerindeki iki olasılık ölçüsü $\mu$ ve $\nu$, her $(-\infty, x]$ yarım doğrusuna aynı değeri veriyor. Bütün Borel kümelerinde neden $\mu = \nu$ olduğunu açıklayın. İspat yarım doğruların hangi özelliğini kullanır?
11. $\lim_{n \to \infty} \int_0^\infty e^{-x} \cos(x / n) \, dx$ değerini bulun ve limiti integralin içine almanızı sağlayan teoremin adını söyleyin. Sonra $[0, 1]$ üzerinde $f_n = n \cdot 1_{(0, 1/n)}$ olsun. Her noktada $\lim f_n(x)$ değerini ve $\lim \int_0^1 f_n \, dx$ değerini bulun. Aynı teorem neden uygulanamaz?
12. $X$ ve $Y$ bağımsız olsun ve $[0, 1]$ üzerinde düzgün olsun. $\mathbb{E}[\max(X, Y)]$ değerini birim kare üzerinde bir integral olarak hesaplayın ve ardışık integrali gerekçelendirin.
13. $f(x) = x^{-1/3}$ hangi $p \ge 1$ için $L^p(0, 1)$ içindedir? Her $X$ rastgele değişkeni için $\mathbb{E}|X| \le (\mathbb{E}[X^2])^{1/2}$ olduğunu göstermek için Hölder eşitsizliğini kullanın.
14. $k \ge 0$ ve $0 \le j < 2^k$ için $f_{k, j}$, $[0, 1]$ üzerinde $[j 2^{-k}, (j + 1) 2^{-k}]$ aralığının gösterge fonksiyonu olsun ve bu fonksiyonları $f_{0,0}, f_{1,0}, f_{1,1}, f_{2,0}, \ldots$ sırasıyla sıralayın. Dizi ölçüde 0'a yakınsar mı? Dizi hangi noktalarda 0'a yakınsar? Hemen hemen her yerde 0'a yakınsayan bir alt dizi bulun.
15. Lebesgue ölçüsü $m$ olan $[0, 1]$ üzerinde $\nu(A) = \int_A 2x \, dx$ olsun. $\nu$, $m$'ye göre mutlak sürekli midir ve $d\nu / dm$ nedir? $\delta_0$ nokta kütlesi $m$'ye göre mutlak sürekli midir?
