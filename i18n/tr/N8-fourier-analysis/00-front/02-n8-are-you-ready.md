---
title: "Hazır mısınız?"
source: content/N8-fourier-analysis/00-front/02-n8-are-you-ready.md
source_hash: "3e24a7e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N5 Karmaşık Analiz ve N7 Fonksiyonel Analiz kitaplarından, ayrıca bunların kapanışındaki N6 Ölçü, N3 Gerçek Analiz ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n8-answers içinde yer alır ve her cevap, o beceriyi öğreten N5, N6, N7, N3 ya da A2 kısmını belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 4, 5, 7, 8, 10 ve 15. sorular Bölüm 1'den itibaren, 2 ve 14. sorular Bölüm 2'den itibaren gerekir. 9 ve 12. sorular Bölüm 3 için, 1, 3 ve 6. sorular Bölüm 5 için gerekir. 11. soru Bölüm 6 için, 13. soru Bölüm 9 için gerekir.

## Karmaşık analiz

1. $\int_{-\infty}^{\infty} dx/(1 + x^2)$ integralini, üst yarı düzlemdeki bir yarım diskle, rezidü teoremiyle hesaplayın. Sonra $\cos z$ yerine $e^{iz}$ alarak $\int_{-\infty}^{\infty} \cos x/(1 + x^2) \, dx$ integralini aynı yolla hesaplayın.
2. $0 \le r < 1$ için $P_r(t) = (1 - r^2)/(1 - 2r\cos t + r^2) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{int}$ olsun. $\frac{1}{2\pi}\int_{-\pi}^{\pi} P_r(\varphi - t)\cos t \, dt$ Poisson integralini hesaplayın. Bu, $x + iy = re^{i\varphi}$ değişkeninin hangi harmonik fonksiyonudur?

## Ölçü ve integral

3. $\int_{\mathbb{R}^2} e^{-(x^2 + y^2)} \, dx \, dy$ integralini kutupsal koordinatlarda hesaplayın. Buradan $\int_{\mathbb{R}} e^{-x^2} \, dx$ ve $\int_{\mathbb{R}} e^{-\pi x^2} \, dx$ değerlerini çıkarın.
4. $\mathbb{R}$ üzerinde $f(x) = e^{-|x|}$ fonksiyonunun $\|f\|_1$ ve $\|f\|_2$ normlarını bulun.
5. $\mathbb{R}$ üzerinde $f = g = 1_{[0, 1]}$ olsun. $f * g$'yi ve onun $L^1$ ile $L^2$ içindeki normlarını hesaplayın. $\|f * g\|_p \le \|f\|_1 \|g\|_p$ Young eşitsizliğini $p = 1$ ve $p = 2$ için kontrol edin.
6. $t \to 0$ iken $\int_{\mathbb{R}} e^{-x^2}\cos(tx) \, dx$ integralinin $\int_{\mathbb{R}} e^{-x^2} \, dx$ değerine yakınsadığını gösterin. Limiti integralin içine almanızı hangi teorem, hangi sınırla sağlar?
7. $\mathbb{R}^2$ üzerinde $f(x, y) = e^{-|x| - |y|}$ olsun. $f$'nin integralini neden iki sıradan hangisiyle isterseniz alabilirsiniz? $\int_{\mathbb{R}^2} f$ değerini hesaplayın.
8. $\mu$, $\mathbb{T} = \{z \in \mathbb{C} : |z| = 1\}$ çember grubunun $\mu(\mathbb{T}) = 1$ koşulunu sağlayan Haar ölçüsü olsun. $\{e^{it} : 0 \le t \le \pi/3\}$ yayının ölçüsünü bulun.

## Hilbert uzayları ve operatörler

9. $L^2[-\pi, \pi]$ içinde $f(x) = x$ fonksiyonunun $1$, $\cos x$ ve $\sin x$'in germesi üzerine izdüşümünü bulun. $f$'nin bu germeye uzaklığının karesini bulun.
10. Testere dişinin $c_n = \frac{1}{2\pi}\int_{-\pi}^{\pi} \theta e^{-in\theta} \, d\theta$ katsayılarını hesaplayın. Bessel eşitsizliği $\sum_{n=1}^{N} 1/n^2$ hakkında ne söyler?
11. $g = 1_{[0, 1]}$ olsun ve $L^2(\mathbb{R})$ üzerinde $Tf = f * g$ alın. $\|T\| \le 1$ olduğunu gösterin. $f = 1_{[0, n]}$ için $\|Tf\|_2$ değerini hesaplayın ve $\|T\|$'yi bulun.
12. $[0, 1]$ üzerinde, $L^2$ içinde 0'a yakınsayan ve $[0, 1]$'in hiçbir noktasında yakınsamayan bir fonksiyon dizisi verin.

## Doğrusal cebir ve gerçek analiz

13. $N = 4$ için A2'deki ayrık Fourier dönüşümü $X_k = \frac{1}{2}\sum_{j=0}^{3} e^{-2\pi ijk/4} x_j$'dir. Onu $x = (1, 1, 0, 0)$ için hesaplayın ve $\|X\| = \|x\|$ olduğunu kontrol edin.
14. $\sin x$'in $[0, 2\pi]$ üzerindeki toplam değişimini bulun.
15. $\sum_{k=1}^{\infty} \cos(kx)/k^2$ serisinin $[0, 2\pi]$ üzerinde düzgün yakınsadığını gösterin. Toplamının $\cos x + \cos(2x)/4$ kısmi toplamına uzaklığını M-testiyle sınırlayın.
