---
title: "Hazır mısınız?"
source: content/G8-riemannian-geometry/00-front/02-g8-are-you-ready.md
source_hash: "f9af9b90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın G3 Eğriler ve Yüzeyler, G4 Manifoldlar ve G5 Cebirsel Topoloji kitaplarından kullandığı becerileri kontrol eder. 15 sorudan oluşur. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi yaklaşık 60 dakikaya ihtiyaç duyar. Cevaplar kitabın sonunda, @sec:g8-answers kısmındadır ve her cevap o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu kaçırdıysanız, bu kitabın ona ihtiyaç duyan bölümüne gelmeden önce, cevabının belirttiği kısmı okuyun. Bölüm 1 için Soru 6, 8, 10 ve 14, Bölüm 2 için Soru 3 ve 7 gereklidir. Bölüm 3 için Soru 2, 5 ve 9, Bölüm 4 için Soru 1, 4 ve 15, Bölüm 6 için Soru 12 ve 13 gereklidir. Soru 11, Bölüm 12 için gereklidir.

## Eğriler ve yüzeyler

1. Bir yüzeyin metriği, bir noktanın çevresindeki kutupsal koordinatlarda $dr^2 + \sinh^2 r \, d\theta^2$'dir. Gauss eğriliğini bulun. $r = 1$ çemberinin uzunluğunu ve $r < 1$ diskinin alanını bulun ve ikisini de düzlemdeki değerlerle karşılaştırın.
2. $x^2 + y^2 = 1$ silindiri üzerinde $(1, 0, 0)$'dan $(1, 0, 1)$'e giden bütün jeodezikleri ve uzunluklarını bulun. İki nokta arasındaki en kısa eğri hangisidir? Ötekilerin her biri, kendi üzerindeki, birbirine yakın noktalar arasında bir en kısa eğri midir?
3. Birim kürenin bir teğet vektörü, paralel taşımayla $30°$ kuzey enlem çemberinin çevresinde bir kez dolaştırılıyor. Geri geldiğinde hangi açı kadar dönmüştür?
4. $K = -1$ olan bir yüzey üzerindeki bir jeodezik üçgen bir diski sınırlıyor ve üç açısı da $\pi/4$'tür. Alanı kaçtır? Cinsi 2 olan kompakt bir yüzeyin her noktasında $K \ge 0$ olabilir mi?
5. Bir dönel yüzey üzerinde bir jeodezik, yarıçapı 2 olan paraleli, paralelle 60° açı yaparak kesiyor. Jeodeziğin, eksene uzaklığı 1'den küçük olan bir noktaya hiçbir zaman ulaşmadığını gösterin.

## Manifoldlar

6. $\mathbb{R}^3$ üzerinde $F(x, y, z) = x^2 + y^2 - z^2$ olsun. $F^{-1}(s)$, hangi $s$ sayıları için her noktasının yakınında pürüzsüz bir yüzeydir? $F^{-1}(-1)$'in, üzerindeki bir $p = (a, b, c)$ noktasındaki teğet düzlemini bulun.
7. $\mathbb{R}^2$ üzerinde $X = \partial_x$ ve $Y = x \, \partial_y$ olsun. $[X, Y]$'yi hesaplayın. $X$ ile $Y$'nin akışları değişmeli midir? $\alpha = dy$ için $d\alpha(X, Y) = X(\alpha(Y)) - Y(\alpha(X)) - \alpha([X, Y])$ formülünü kontrol edin.
8. Kutupsal koordinatlarda düzlemin metriği $dr^2 + r^2 \, d\theta^2$'dir. $\theta$ açı fonksiyonunun gradyanını ve bu gradyanın uzunluğunu bulun. Gradyan neden $\partial_\theta$ değildir?
9. $\mathbb{R}^2$ üzerinde $g = (1 + x^2 + y^2)(dx^2 + dy^2)$ olsun. $\partial_x$, $g$'nin bir Killing alanı mıdır? $-y \, \partial_x + x \, \partial_y$ öyle midir? Her cevap için bir gerekçe verin.
10. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olsun. $e^{tA}$'yı hesaplayın. $SO(3)$ grubu $S^2$ küresi üzerinde etki eder. $e_3$ noktasını hangi alt grup sabit bırakır ve homojen uzaylar üzerine teorem $S^2$ hakkında ne söyler?
11. $M$, sınırı olmayan, kompakt, bağlantılı, yönlendirilmiş bir Riemann manifoldu, $f$ de özdeş olarak $0$ olmayan ve bir $\lambda$ sayısı için $\Delta f = -\lambda f$ koşulunu sağlayan pürüzsüz bir fonksiyon olsun. $\lambda \ge 0$ olduğunu gösterin. $\lambda = 0$ ise $f$ nedir?

## Temel grup ve örtüler

12. $S^1 \times S^2$'nin ve $\mathbb{R}P^3$'ün temel gruplarını ve her birinin evrensel örtüsünü bulun. Evrensel örtü bu ikisinden hangisi için kompakttır?
13. $S^2$'den $S^1 \times S^1$ simidine giden her sürekli dönüşümün bir sabit dönüşüme homotop olduğunu gösterin.
14. $\zeta = e^{2\pi i/4}$ olsun ve $S^3 \subset \mathbb{C}^2$ üzerinde $T(z, w) = (\zeta z, \zeta^q w)$ olsun. $q = 1$ için, $T$'nin birim dönüşüm dışındaki hiçbir kuvvetinin sabit noktası olmadığını gösterin. $S^3$'ün, $T$'nin ürettiği gruba göre bölüm uzayının temel grubu nedir? $q = 2$ için ne bozulur?
15. Hangi kompakt bağlantılı yüzeylerin Euler karakteristiği pozitiftir, hangilerininki 0'dır? Bunlardan hangileri yönlendirilebilirdir?
