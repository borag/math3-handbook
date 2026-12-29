---
title: "Hazır mısınız?"
source: content/N24-integral-equations/00-front/02-n24-are-you-ready.md
source_hash: "14d666c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N7 Fonksiyonel Analiz, N8 Fourier Analizi, N5 Karmaşık Analiz, N2 Çok Değişkenli Analiz ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri yoklar. Testte 15 soru vardır. Onları kalemle çözün. Çoğu kişiye yaklaşık 75 dakika gerekir. Cevaplar kitabın sonunda, @sec:n24-answers kısmındadır ve her cevap o beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, cevabının adını verdiği kısmı, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 1, 6 ve 8 Bölüm 1 için gereklidir. Soru 2, 3, 5 ve 15 Bölüm 2 için, Soru 13 ve 14 Bölüm 5 için gereklidir. Soru 7, 9 ve 10 Bölüm 6 için, Soru 4 Bölüm 7 için, Soru 11 ve 12 ise Bölüm 8 için gereklidir.

## Operatörler

1. Sup normlu $C[0, 1]$ üzerinde $(Ku)(x) = \int_0^1 x y \, u(y) \, dy$ olsun. $K$'nin normunu bulun. $u - \frac12 K u = g$'nin neden her $g \in C[0, 1]$ için tam olarak bir çözümü vardır? Çözümü $g = 1$ için bulun.
2. $L^2(0, 1)$ üzerindeki şu operatörlerin hangileri kompakttır? (a) $u \mapsto x u(x)$. (b) $u \mapsto \int_0^x u(y) \, dy$. (c) $u \mapsto u - \int_0^1 u(y) \, dy$. Kompakt bir operatör, 0'a zayıf yakınsayan bir diziyle ne yapar?
3. $K$, bir Banach uzayı üzerinde kompakt bir operatör olsun. $u - Ku = 0$ denkleminin tek çözümü $u = 0$'dır. $u - Ku = g$ hakkında ne söyleyebilirsiniz? Şimdi $L^2(0, 1)$ üzerinde $Ku = \int_0^1 u(y) \, dy$ olsun. $u - Ku = g$'nin hangi $g$'ler için bir çözümü vardır ve bütün çözümler nelerdir?
4. $\ell^2$ üzerindeki $L$ operatörü $(x_0, x_1, x_2, \ldots)$'yi $(x_1, x_2, x_3, \ldots)$'e gönderir. $L$'nin sıfır uzayını, görüntüsünü ve indeksini bulun. $L^3$'ün indeksi nedir? Kompakt bir $K$ operatörüyle $L^3 + K$'nin indeksi nedir?
5. $L^2(0, 1)$ üzerinde $(Vu)(x) = \int_0^x u(y) \, dy$ olsun. Tekil değerleri $n = 1, 2, \ldots$ için $\frac{2}{(2n - 1)\pi}$'dir. $V$'nin Hilbert-Schmidt normunu çekirdeğinden bulun. Bu hangi toplamı verir?
6. Değişmeli bir Banach cebirinin bir karakteri nedir? $a(\theta) = \frac52 - 2\cos\theta$ fonksiyonunun mutlak yakınsak bir Fourier serisi vardır ve hiç sıfırı yoktur. Wiener lemması $\frac1a$ hakkında ne söyler? Bunu $r = \frac12$ için $\sum_{k \in \mathbb{Z}} r^{|k|} e^{ik\theta} = \frac{1 - r^2}{1 + r^2 - 2r\cos\theta}$ formülüyle kontrol edin.

## Fourier serileri ve integralleri

7. $f(\theta) = \sum_{k \ge 0} 2^{-k} e^{ik\theta}$ olsun. $|f|^2$'nin çember üzerindeki ortalamasını bulun. Hangi $c_k$ sayıları, $k \in \mathbb{Z}$, çember üzerinde $L^2$'de olan bir fonksiyonun Fourier katsayılarıdır?
8. Gerçek $\omega$ için $\int_{-\infty}^\infty e^{-|x|} e^{i\omega x} \, dx$'i bulun. $k(x) = e^{-|x|}$ olsun. $k * k$ evrişimi için aynı integral nedir? $e^{-|x|}$'in yerine $L^1(\mathbb{R})$'deki herhangi bir fonksiyon konursa $\omega \to \infty$ iken limiti nedir?
9. $L^2(\mathbb{R})$ üzerindeki $H$ Hilbert dönüşümü, Fourier dönüşümünü $-i \operatorname{sgn} \xi$ ile çarpar. $H^2$ nedir? $Hf$'nin normu nedir? $H$ kompakt mıdır?

## Karmaşık analiz

10. Birim çemberin yönü pozitiftir. $F(z) = \frac{1}{2\pi i} \int_{|\tau| = 1} \frac{\tau + 1/\tau}{\tau - z} \, d\tau$'yu $|z| < 1$ ve $|z| > 1$ için bulun. İki formülün, çemberin bir $z$ noktasındaki farkı nedir?
11. $a(z) = z^2 + \frac{z}{2}$ olsun. $a(e^{i\theta})$ eğrisi, $0 \le \theta \le 2\pi$, 0 noktasının çevresini kaç kez dolanır? 1 noktasının çevresini kaç kez dolanır?
12. Bir $f$ tam fonksiyonu bütün $z$'ler için $|f(z)| \le 5 + |z|^{3/2}$ eşitsizliğini sağlar. $f$ ne olabilir? $z \to \infty$ iken 0'a yakınsıyorsa $f$ nedir?
13. Birim diskte harmonik, kapalı disk üzerinde sürekli ve çember üzerinde $3 + \cos 2\theta$'ya eşit olan $u$ fonksiyonunu bulun. Neden yalnızca bir tane vardır? $u(0)$'ı, $u$ için bir formül olmadan, nasıl bulursunuz?

## İki boyut ve matrisler

14. $D$, sınırı pürüzsüz bir kapalı $\Gamma$ eğrisi ve dış normali $n$ olan bir bölge olsun. $u$, kapalı bölgenin bir komşuluğunda harmonik olsun. $\int_\Gamma \partial_n u \, ds = 0$ olduğunu gösterin. $\partial_n \log |x|$'in, 0 çevresindeki bir çember üzerindeki integrali nedir? Bu neden bir çelişki değildir?
15. $\mu_1, \ldots, \mu_N$, karmaşık bir $A = (a_{ij})$ matrisinin, katlılıklarıyla sayılan özdeğerleri olsun. Satırları $(1, 1)$ ve $(0, 1)$ olan matris için $\sum |\mu_j|^2$ ile $\sum |a_{ij}|^2$'yi karşılaştırın. Birinci toplamın hiçbir zaman ikincisinden büyük olmadığını ispatlayın.
