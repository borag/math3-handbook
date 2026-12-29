---
title: Testin cevapları
source: content/N24-integral-equations/99-back/01-n24-answers.md
source_hash: "6df35c9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n24-are-you-ready kısmının cevaplarıdır. Her cevaptan sonra parantez içindeki sözcükler, o beceriyi öğreten daha önceki bir kitabın kısmını belirtir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Norm $\max_x \int_0^1 x y \, dy = \frac12$'dir. Demek ki $\frac12 K$'nin normu $\frac14 < 1$'dir ve Neumann serisi $I - \frac12 K$'nin sınırlı bir tersini verir. $g = 1$ için, $c = \int_0^1 y u(y) \, dy = \frac12 + \frac{c}{6}$ ile $u = 1 + \frac{c}{2} x$ yazın. Demek ki $c = \frac35$ ve $u = 1 + \frac{3x}{10}$'dur. (N7, Kısım 3.2 ve 3.3.)
2. Yalnızca (b) kompakttır. $x < \frac12$ için 0 olan fonksiyonlar üzerinde (a) operatörü $\|xu\| \ge \frac12 \|u\|$ eşitsizliğini sağlar ve bu uzay sonsuz boyutludur. (c) operatörü, $I$ eksi kompakt bir operatördür ve $I$ kompakt değildir. Kompakt bir operatör, 0'a zayıf yakınsamayı 0'a normda yakınsamaya çevirir. (N7, Kısım 9.2.)
3. Her $g$ için tam olarak bir çözümü vardır ve $I - K$'nin tersi sınırlıdır. Örnekte denklemin iki tarafının integralini alın. Bir çözüm için $\int_0^1 g = 0$ gerekir ve o zaman çözümler, herhangi bir $c$ sabitiyle, $u = g + c$'dir. Demek ki serbest sabitlerin sayısı da koşulların sayısı da 1'dir. (N7, Kısım 9.5.)
4. Sıfır uzayının boyutu 1'dir ve bu uzay $(1, 0, 0, \ldots)$'ın katlarından oluşur. Görüntü $\ell^2$'nin tamamıdır. Demek ki indeks 1'dir. Bir çarpımın indeksi indekslerin toplamıdır, dolayısıyla $L^3$'ün indeksi 3'tür ve kompakt bir $K$ operatörü onu değiştirmez. (N7, Kısım 9.7.)
5. Çekirdek $y < x$ için 1, $y > x$ için 0'dır, dolayısıyla normun karesi $\frac12$'dir. Bu, tekil değerlerin karelerinin de toplamıdır. Demek ki $\sum_{n \ge 1} \frac{4}{(2n-1)^2 \pi^2} = \frac12$, yani $1 + \frac19 + \frac1{25} + \cdots = \frac{\pi^2}{8}$'dir. (N7, Kısım 10.4 ve 10.5.)
6. Bir karakter, $\mathbb{C}$'ye giden, çarpımsal olan ve 0 olmayan bir doğrusal dönüşümdür. Wiener lemması gereğince $\frac1a$'nın da mutlak yakınsak bir Fourier serisi vardır. $r = \frac12$ için formülün paydası $\frac54 - \cos\theta = \frac{a}{2}$'dir. Demek ki $\frac1a = \frac23 \sum_k 2^{-|k|} e^{ik\theta}$'dır. (N7, Kısım 11.3 ve 11.4.)
7. Parseval formülü gereğince ortalama $\sum_{k \ge 0} 4^{-k} = \frac43$'tür. $c_k$ sayıları, ancak ve ancak $\sum |c_k|^2$ sonluysa $L^2$'deki bir fonksiyonun katsayılarıdır. (N8, Kısım 3.3.)
8. İntegral $\frac{1}{1 - i\omega} + \frac{1}{1 + i\omega} = \frac{2}{1 + \omega^2}$'dir. Evrişim için çarpım, yani $\frac{4}{(1 + \omega^2)^2}$'dir. $L^1(\mathbb{R})$'deki her fonksiyon için, Riemann-Lebesgue lemması gereğince, limit 0'dır. (N8, Kısım 5.2 ve 5.3.)
9. $\xi \ne 0$ için $(-i \operatorname{sgn} \xi)^2 = -1$ olduğundan $H^2 = -I$'dır. Plancherel teoremi gereğince $\|Hf\| = \|f\|$'dir. Bu operatör kompakt değildir, çünkü $H^2 = -I$ kompakt değildir. (N8, Kısım 6.6.)
10. $|z| < 1$ için $\tau$ terimi, Cauchy formülü gereğince $z$ verir. $\frac1\tau$ terimi $z$'deki ve 0'daki rezidülerden $\frac1z - \frac1z = 0$ verir; $z = 0$ için de 0 verir. Demek ki $F(z) = z$'dir. $|z| > 1$ için $\tau$ terimi 0 verir, 0'daki rezidü ise $F(z) = -\frac1z$ verir. Fark, $z$'deki yoğunluk olan $z + \frac1z$'dir. (N5, Kısım 4.1 ve 6.2.)
11. $a$'nın kutbu olmadığından, argüman ilkesi gereğince $\lambda$'nın çevresindeki turların sayısı, $a - \lambda$'nın diskteki sıfırlarının sayısıdır. $\lambda = 0$ için sıfırlar 0 ve $-\frac12$'dir, dolayısıyla cevap 2'dir. $\lambda = 1$ için sıfırlar yaklaşık $0.78$ ve $-1.28$'dir, dolayısıyla cevap 1'dir. (N5, Kısım 3.6 ve 7.2.)
12. $f$, katsayılar için Cauchy kestirimi gereğince, derecesi en çok 1 olan bir polinomdur. $f$ 0'a yakınsıyorsa sınırlıdır, dolayısıyla Liouville teoremi gereğince sabittir ve bu sabit 0'dır. (N5, Kısım 4.3.)
13. $u = 3 + r^2 \cos 2\theta$, yani $3 + z^2$'nin gerçek kısmıdır. İki çözümün farkı çember üzerinde 0'dır, dolayısıyla maksimum ilkesi gereğince diskte 0'dır. $u(0) = 3$ değeri, sınır değerlerinin ortalamasıdır. (N5, Kısım 8.2-8.4.)
14. Green teoreminin akılı biçimi gereğince integral $\iint_D \Delta u \, dA = 0$'dır. $\log |x|$ ve yarıçapı $R$ olan bir çember için integral $\frac1R \cdot 2\pi R = 2\pi$'dir. $\log |x|$ fonksiyonu, 0'da bir değeri olmadığından, kapalı diskin bir komşuluğunda harmonik değildir. (N2, Kısım 13.6.)
15. Özdeğerler 1 ve 1'dir, dolayısıyla toplamlar 2 ve 3'tür. İspat için, $T = U^*AU$'nun üçgensel olduğu bir üniter $U$ matrisi seçin. $T$'nin köşegeninde özdeğerler vardır, dolayısıyla $\sum |\mu_j|^2$ en çok $T$'nin bütün elemanlarının mutlak değerlerinin kareleri toplamıdır. Bu, $T^*T$'nin izidir; o da $A^*A$'nın izine eşittir ve bu iz $\sum |a_{ij}|^2$'dir. (A2, Kısım 9.1.)
