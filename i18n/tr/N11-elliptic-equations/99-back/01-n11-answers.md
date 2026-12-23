---
title: "Testin cevapları"
source: content/N11-elliptic-equations/99-back/01-n11-answers.md
source_hash: "c0c919c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n11-are-you-ready testinin cevaplarıdır. Her cevabın ardından, parantez içinde, o beceriyi öğreten, daha önceki bir kitabın kısmı belirtilir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Kutupsal koordinatlarda $\int_B |x|^{-pa} \, dx = 4\pi\int_0^1 r^{2 - pa} \, dr$'dir ve bu, ancak ve ancak $pa < 3$ ise sonludur. Demek ki $|x|^{-a}$, $a < 3/2$ için $L^2(B)$'de, $a < 1/2$ için $L^6(B)$'dedir. (N6, Kısım 11.4.)
2. Her $x \in (0, 1)$ için, $1/k \le x$ olur olmaz $f_k(x) = 0$'dır, dolayısıyla limit 0'dır. $\lVert f_k \rVert_{L^1} = \sqrt{k}/k = k^{-1/2}$, 0'a yakınsar, dolayısıyla $f_k$, $L^1$'de 0'a yakınsar. Her $k$ için $\lVert f_k \rVert_{L^2} = 1$'dir. $L^2$'deki bir limit $L^1$'deki limit de olurdu; bu ise 0'dır. Demek ki $f_k$, $L^2$'de yakınsamaz. (N6, Kısım 8.5.)
3. $\int_0^1 f^2 \, dx = \int_0^\infty 2t \, m\{f > t\} \, dt$'dir. Ölçü en çok 1'dir ve en çok $t^{-3}$'tür. Demek ki integral en çok $\int_0^1 2t \, dt + \int_1^\infty 2t^{-2} \, dt = 1 + 2 = 3$'tür. (N6, Kısım 7.6.)
4. $x > 1$ olsun. $(x - r, x + r)$ aralığı $[-1, 1]$ ile yalnızca $r > x - 1$ için kesişir. Ortak parçanın uzunluğu $r = x + 1$'e kadar $r - (x - 1)$'dir, bundan sonra 2 kalır. Demek ki ortalama $r = x + 1$'e kadar büyür, sonra düşer ve $Mf(x) = 2/(2(x + 1)) = 1/(|x| + 1)$'dir. $[-1, 1]$'in içinde değer en az $1/2$'dir. Demek ki $Mf > 1/4$ olması, ancak ve ancak $|x| < 3$ ise geçerlidir; bu, ölçüsü 6 olan bir kümedir. Maksimal eşitsizlik $3 \cdot 2/(1/4) = 24$ sınırını verir. (N6, Kısım 10.3.)
5. $B(e_1, e_2) = -1$ ve $B(e_2, e_1) = 1$ olduğundan $B$ simetrik değildir. $B(u, u) = u_1^2 + u_2^2$'dir, dolayısıyla $\alpha = 1$'dir. Lax ve Milgram teoremi, tek bir $u$ bulunduğunu ve $|u| \le |\ell|/\alpha = |\ell|$ olduğunu söyler. Burada $u$ hesaplanabilir ve $|u| = |\ell|/\sqrt{2}$'dir. (N7, Kısım 2.7.)
6. $y \in H$ için Bessel eşitsizliği $\sum |\langle e_k, y \rangle|^2 \le \lVert y \rVert^2$ olduğunu söyler, dolayısıyla $\langle e_k, y \rangle$, 0'a yakınsar. Kompakt bir operatör zayıf yakınsamayı normda yakınsamaya çevirir, dolayısıyla $Te_k$ normda 0'a yakınsar. $\lVert e_k \rVert = 1$ olduğundan birim dönüşüm bunu yapmaz. Demek ki sonsuz boyutlu bir Hilbert uzayının birim dönüşümü kompakt değildir. (N7, Kısım 7.1 ve 9.2.)
7. Denklem her $k$ için $(1 - 1/k)a_k = f_k$'dir. $k = 1$ için $f_1 = 0$ der. $f_1 = 0$ ise, $1 - 1/k \ge 1/2$ olduğundan, $k \ge 2$ için $a_k = f_k/(1 - 1/k)$, $\ell^2$'dedir ve $a_1$ serbesttir. Demek ki ancak ve ancak $f$, $e_1$'e ortogonal ise bir çözüm vardır ve o zaman sonsuz çoklukta çözüm vardır. $u - Tu = 0$'ın yalnızca 0 çözümü varsa alternatif, $u - Tu = f$'nin her $f$ için tek bir çözümü olduğunu söyler. (N7, Kısım 9.5.)
8. Birinci türev $\operatorname{sign} x$'tir ve bu bir fonksiyondur. İkincisi $2\delta$'dır, yani 0'daki nokta kütlenin iki katıdır; bu bir fonksiyon değildir. (N7, Kısım 12.6.)
9. $(1 + \xi^2)^s \cdot 4(1 + 4\pi^2\xi^2)^{-2}$'nin integrali ancak ve ancak $2s - 4 < -1$ ise, yani $s < 3/2$ için sonludur. (N8, Kısım 8.7.)
10. $\partial_1\partial_2 u$'nun dönüşümü $-4\pi^2\xi_1\xi_2\,\hat{u}$, $\Delta u$'nunki ise $-4\pi^2|\xi|^2\,\hat{u}$'dur. $|\xi_1\xi_2| \le \frac{1}{2}|\xi|^2$ olduğundan her $\xi$ noktasında birincinin mutlak değeri ikincininkinin en çok yarısıdır. Plancherel teoremi iddiayı verir. (N8, Kısım 6.3 ve 12.5.)
11. $u(0)$, $\cos^2\theta$'nın çember üzerindeki ortalamasıdır; bu da $1/2$'dir. Maksimum ilkesi gereğince en büyük değer 1'dir ve $u$ bu değeri $\theta = 0$ ve $\theta = \pi$'de alır. $u$ sabit olmadığından, güçlü maksimum ilkesi gereğince bu değer içeride alınamaz. Gerçekten $u = \frac{1}{2} + \frac{1}{2}(x^2 - y^2)$'dir. (N9, Kısım 3.2 ve 3.3.)
12. $\Delta|x|^2 = 2n$'dir, dolayısıyla $k = 1/(2n)$'dir. İki çözümün farkı harmonik, kapalı yuvar üzerinde sürekli ve küre üzerinde 0'dır. Maksimum ilkesi ona ve negatifine uygulanınca fark 0'dır. (N9, Kısım 3.3.)
13. $\nabla\Phi = -x/(4\pi|x|^3)$'tür, dolayısıyla $\nabla\Phi \cdot \nu = -1/(4\pi r^2)$'dir ve integral her $r$ için $-1$'dir. $\Phi$, 0'ın dışında harmonik olduğundan akı $r$'ye bağlı değildir. $\mathbb{R}^3$ üzerinde distribüsyon olarak $-\Delta\Phi = \delta$'dır. (N9, Kısım 4.1.)
14. $\sin jx \sin ky$ çarpımlarının özdeğerleri $j^2 + k^2$'dir, dolayısıyla $\lambda_1 = 2$'dir. Kenarı $2\pi$ olan kare için bu $(1/2)^2 + (1/2)^2 = 1/2$'dir; kare daha büyük olduğundan daha küçüktür. $(0, \pi)^2$ üzerindeki test fonksiyonları için en küçük özdeğer $\int |\nabla u|^2 \ge 2\int u^2$ verir. (N9, Kısım 7.2 ve 7.5.)
15. İki çözümün $w$ farkı, bütün $v \in V(U)$ için $\int \nabla w \cdot \nabla v = 0$'ı sağlar. $v = w$ ile bu, $\nabla w = 0$ verir ve $\lambda_1\int w^2 \le \int |\nabla w|^2 = 0$'dır, dolayısıyla $w = 0$'dır. Sınır için $v = u$ alın. O zaman $\lVert \nabla u \rVert^2 = \int fu \le \lVert f \rVert\,\lVert u \rVert \le \lambda_1^{-1/2}\lVert f \rVert\,\lVert \nabla u \rVert$'dir. $\lVert \nabla u \rVert$, 0 değilse ona bölün. (N9, Kısım 7.5 ve 8.3.)
