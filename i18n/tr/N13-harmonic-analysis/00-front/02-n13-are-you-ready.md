---
title: "Hazır mısınız?"
source: content/N13-harmonic-analysis/00-front/02-n13-are-you-ready.md
source_hash: "4dee0db0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N8 Fourier Analizi'nden ve onun kapanışındaki N3, N6 ve N7'den kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n13-answers içinde yer alır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 1, 2, 3 ve 5. sorular Bölüm 1'den itibaren, 4, 6 ve 7. sorular Bölüm 2'den itibaren gerekir. 8, 10, 12 ve 14. sorular Bölüm 3 için, 13. soru Bölüm 4 için, 11. soru Bölüm 5 için gerekir. 9. soru Bölüm 7 için, 15. soru Bölüm 10 için gerekir.

## Ölçü ve $L^p$ uzayları

1. $a > 0$ ve $\mathbb{R}^3$ üzerinde $f(x) = |x|^{-a}$ olsun. $f$, hangi $p \ge 1$ için birim yuvarın $L^p$'sindedir, hangileri için birim yuvarın tümleyeninin $L^p$'sindedir? $t > 0$ için $f > t$ olan kümenin ölçüsünü bulun.
2. $f$, $\mathbb{R}$ üzerinde ölçülebilir ve $0 \le f \le 1$ olsun ve her $t > 0$ için $f > t$ olan kümenin ölçüsü en çok $A/t$ olsun. $\int f^2 \, dx \le 2A$ olduğunu gösterin.
3. $f \in L^1(\mathbb{R}^n)$ ve $\alpha > 0$ olsun ve $B_1, \ldots, B_N$, $|f|$'nin her biri üzerindeki ortalaması $\alpha$'dan büyük olan yuvarlar olsun. Yuvarların birleşiminin ölçüsünün en çok $\frac{3^n}{\alpha}\int |f| \, dx$ olduğunu gösterin. Neden bütün yuvarların ölçülerini toplayamazsınız?
4. $1 < p < \infty$ ve $g \in L^p(\mathbb{R})$ olsun ve $h(x) = \int_{x-1}^x g(y) \, dy$ olsun. Her $x$ için $|h(x)| \le \lVert g \rVert_{L^p}$ olduğunu ve $\lVert h \rVert_{L^p} \le \lVert g \rVert_{L^p}$ olduğunu gösterin.
5. $f \in L^1(\mathbb{R})$ ve $A_k f(x) = k\int_x^{x + 1/k} f(y) \, dy$ olsun. Hemen her $x$ için $A_k f(x)$'in limiti nedir? $A_k f$, $L^1(\mathbb{R})$'de yakınsar mı? Nedenini söyleyin.

## Fonksiyonel analiz

6. $1 < p < \infty$ olsun ve $g$, $\mathbb{R}^n$ üzerinde, her yuvar üzerinde integrallenebilir olan bir fonksiyon olsun. Bir yuvarın dışında 0 olan her sınırlı ölçülebilir $f$ için $\left|\int fg \, dx\right| \le A\lVert f \rVert_{L^p}$ olsun. Bundan $g$ için ne çıkar? $L^p$ üzerindeki her sınırlı fonksiyonelin böyle bir fonksiyondan geldiğini hangi teorem söyler?
7. Kompakt destekli sürekli fonksiyonlar üzerinde bir $T$ doğrusal dönüşümü tanımlıdır ve bunların her biri için $\lVert Tf \rVert_{L^2} \le 3\lVert f \rVert_{L^2}$'dir. $T$'nin $L^2(\mathbb{R}^n)$'ye tek bir sürekli genişlemesi olduğunu gösterin. $L^2$'de $Tf_k \to Tf$ ise $Tf_k(x)$ hemen her $x$ için yakınsar mı?
8. $S_1, S_2, \ldots$ bir $X$ Banach uzayı üzerinde sınırlı doğrusal operatörler olsun. Her $f \in X$ için $S_N f$ yakınsıyorsa $\lVert S_N \rVert$ normları hakkında ne biliyorsunuz? Şimdi bu normlar en çok $C$ olsun ve yoğun bir alt kümedeki bütün $f$'ler için $S_N f \to f$ olsun. Her $f \in X$ için $S_N f \to f$ olduğunu gösterin.
9. $f_k$, $L^p(0, 1)$'de $\lVert f_k \rVert \le 1$ olan bir dizi olsun. $1 < p < \infty$ ise bir alt dizi hakkında ne söyleyebilirsiniz? $f_k = k\,1_{(0, 1/k)}$ ile bunun $p = 1$ için yanlış olduğunu gösterin.

## Fourier analizi

10. $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi} \, dx$ dönüşümünü kullanın. $[-\frac{1}{2}, \frac{1}{2}]$'nin $f$ gösterge fonksiyonu için $\hat{f}$'yi bulun. $\int |\hat{f}|^2 \, d\xi$'yi hiç integral almadan bulun. $\hat{f}$ neden integrallenebilir değildir?
11. $f$, $\mathbb{R}^n$ üzerinde bir Schwartz fonksiyonu ve $g(x) = f(2^j x)$ olsun. $\hat{g}$'yi $\hat{f}$ ile ifade edin. $|\xi| > 1$ için $\hat{f}(\xi) = 0$ ise $\hat{g}$ nerede 0'dan farklı olabilir? $\lVert g \rVert_{L^p}/\lVert f \rVert_{L^p}$ nedir?
12. $L^2(\mathbb{R})$ üzerindeki $H$ Hilbert dönüşümünün çarpanı $-i\operatorname{sign}\xi$'dir. $\lVert Hf \rVert_{L^2} = \lVert f \rVert_{L^2}$ ve $H(Hf) = -f$ olduğunu gösterin. $f(x) = 1/(1 + x^2)$ fonksiyonunun dönüşümü $\pi e^{-2\pi|\xi|}$'dir. $Hf$'yi bulun.
13. $\mathbb{R}^2$ üzerindeki bir $u$ Schwartz fonksiyonu için $\partial_1\partial_2 u$'yu, $\Delta u$'ya uygulanan bir $T_m$ çarpan operatörü olarak yazın. $m$'yi ve $T_m$'nin $L^2(\mathbb{R}^2)$ üzerindeki normunu bulun.
14. $\mathbb{R}$ üzerinde ılımlı bir distribüsyon olarak $\cos 2\pi x$'in Fourier dönüşümünü bulun. Bu fonksiyonun $L^1$ ya da $L^2$ anlamında neden bir dönüşümü yoktur?
15. $f$, $\mathbb{R}^n$ üzerinde bir Schwartz fonksiyonu olsun ve $u$, $u(x, 0) = f(x)$ ile $\partial_t u = i\Delta u$'yu çözsün. $\hat{u}(\xi, t)$'yi bulun. $\lVert u(\cdot, t) \rVert_{L^2}$ neden $t$'ye bağlı değildir? $|u(x, t)| \le (4\pi|t|)^{-n/2}\lVert f \rVert_{L^1}$ sınırı, küçük bir kümede başlayan bir dalga hakkında ne söyler?
