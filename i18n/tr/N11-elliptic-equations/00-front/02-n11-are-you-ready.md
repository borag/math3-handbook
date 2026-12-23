---
title: "Hazır mısınız?"
source: content/N11-elliptic-equations/00-front/02-n11-are-you-ready.md
source_hash: "d85c2c40"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N9 Kısmi Diferansiyel Denklemler'den ve onun kapanışındaki N6, N7 ve N8'den kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n11-answers içinde yer alır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 1, 2, 8 ve 9. sorular Bölüm 1'den itibaren, 3, 4 ve 6. sorular Bölüm 2'den itibaren gerekir. 5, 7 ve 15. sorular Bölüm 3 için, 10. soru Bölüm 4 için, 11, 12 ve 14. sorular Bölüm 5 için gerekir. 13. soru Bölüm 7 için gerekir.

## Ölçü ve $L^p$ uzayları

1. $B$, $\mathbb{R}^3$'ün birim yuvarı olsun. $|x|^{-a}$ hangi $a$ gerçek sayıları için $L^2(B)$'dedir, hangileri için $L^6(B)$'dedir?
2. $(0, 1/k)$ üzerinde $f_k = \sqrt{k}$ ve $(0, 1)$'in geri kalanında $f_k = 0$ olsun. Her $x$ için $f_k(x)$'in limitini bulun. $f_k$, $L^1(0, 1)$'de yakınsar mı? $L^2(0, 1)$'de yakınsar mı?
3. $f \ge 0$, $(0, 1)$ üzerinde ölçülebilir olsun ve her $t > 0$ için $f > t$ olan kümenin ölçüsü en çok $t^{-3}$ olsun. $\int_0^1 f^2 \, dx \le 3$ olduğunu gösterin.
4. $\mathbb{R}$ üzerinde $f = 1_{[-1, 1]}$ olsun ve $Mf(x)$, $f$'nin, merkezi $x$ olan bir aralık üzerindeki en büyük ortalaması olsun. $|x| > 1$ için $Mf(x)$'i ve $Mf > 1/4$ olan kümenin ölçüsünü bulun. Bunu, maksimal eşitsizliğin 3 sabitiyle verdiği sınırla karşılaştırın.

## Fonksiyonel analiz

5. $\mathbb{R}^2$ üzerinde $B(u, v) = u_1v_1 + u_2v_1 - u_1v_2 + u_2v_2$ olsun. $B$ simetrik midir? Bütün $u$'lar için $B(u, u) \ge \alpha|u|^2$ olan en büyük $\alpha$'yı bulun. Her $\ell \in \mathbb{R}^2$ için, $B(u, v) = \ell \cdot v$ eşitliğini bütün $v$'ler için sağlayan tek bir $u$ bulunduğunu hangi teorem söyler ve bu teorem $|u|$ için hangi sınırı verir?
6. $e_1, e_2, \ldots$ bir $H$ Hilbert uzayında ortonormal bir dizi ve $T$, $H$ üzerinde kompakt bir operatör olsun. $e_k$ neden 0'a zayıf yakınsar? Bundan $Te_k$ için ne çıkar? $H$'nin birim dönüşümü neden kompakt değildir?
7. $\ell^2$ üzerinde $T(a_1, a_2, a_3, \ldots) = (a_1, a_2/2, a_3/3, \ldots)$ olsun. $u - Tu = f$ denkleminin hangi $f \in \ell^2$ için bir çözümü vardır ve kaç çözümü vardır? $u - Tu = 0$'ın yalnızca 0 çözümü varsa Fredholm alternatifi kompakt bir $T$ operatörü için ne söyler?
8. $\mathbb{R}$ üzerinde $|x|$'in distribüsyon olarak birinci ve ikinci türevini bulun. Bunların her biri bir fonksiyon mudur?

## Fourier analizi

9. $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi}\,dx$ dönüşümünü kullanın. $\mathbb{R}$ üzerinde $e^{-|x|}$'in dönüşümü $2/(1 + 4\pi^2\xi^2)$'dir. $e^{-|x|}$ hangi $s$'ler için N8'in $H^s(\mathbb{R})$ uzayındadır?
10. $u$, $\mathbb{R}^2$ üzerinde bir Schwartz fonksiyonu olsun. $\lVert \partial_1\partial_2 u \rVert_{L^2} \le \frac{1}{2}\lVert \Delta u \rVert_{L^2}$ olduğunu gösterin.

## Kısmi diferansiyel denklemler

11. $u$, $\mathbb{R}^2$'nin birim diskinde harmonik, kapalı diskte sürekli ve birim çemberin $\theta$ açılı noktasında $\cos^2\theta$'ya eşit olsun. $u(0)$'ı bulun. $u$'nun kapalı disk üzerindeki en büyük değeri nedir? $u$ bu değeri diskin içinde alabilir mi?
12. $u = k(1 - |x|^2)$ fonksiyonu $\mathbb{R}^n$'nin birim yuvarında $-\Delta u = 1$'i çözecek biçimde bir $k$ sabiti bulun. Kapalı yuvar üzerinde sürekli ve küre üzerinde 0 olan başka bir çözüm neden yoktur?
13. 0'sız $\mathbb{R}^3$ üzerinde $\Phi(x) = 1/(4\pi|x|)$ olsun. $\nu$ dışa doğru birim normal olmak üzere $\nabla\Phi \cdot \nu$'nün $r$ yarıçaplı küre üzerindeki integralini hesaplayın. Cevap $\mathbb{R}^3$ üzerinde $-\Delta\Phi$ hakkında ne söyler?
14. Sınırda 0 değeriyle, $(0, \pi)^2$ karesi üzerinde $-\Delta$'nın en küçük $\lambda_1$ özdeğerini bulun. $(0, 2\pi)^2$ karesi için bu nedir? Birinci karedeki $u$ test fonksiyonları için, $\int |\nabla u|^2$ ile $\int u^2$ arasında hangi eşitsizliği verir?
15. $U$ sınırlı ve açık olsun, $f \in L^2(U)$ olsun ve $V(U)$ enerji uzayındaki $u$, her $v \in V(U)$ için $\int_U \nabla u \cdot \nabla v \, dx = \int_U fv \, dx$'i sağlasın. Böyle ikinci bir $u$ olmadığını ve $\lambda_1$, $U$ üzerinde $-\Delta$'nın en küçük özdeğeri olmak üzere $\lVert \nabla u \rVert_{L^2} \le \lambda_1^{-1/2}\lVert f \rVert_{L^2}$ olduğunu gösterin.
