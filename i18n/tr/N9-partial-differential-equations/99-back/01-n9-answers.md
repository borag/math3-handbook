---
title: "Testin cevapları"
source: content/N9-partial-differential-equations/99-back/01-n9-answers.md
source_hash: "5138125d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n9-are-you-ready testinin cevaplarıdır. Her cevabın ardından, parantez içinde, o beceriyi öğreten, daha önceki bir kitabın kısmı belirtilir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $\operatorname{div} F = 3$'tür, dolayısıyla birinci integral $3 \cdot \frac{4}{3}\pi = 4\pi$'dir. Küre üzerinde $\nu = x$'tir, dolayısıyla $F \cdot \nu = |x|^2 = 1$ olur ve ikinci integral kürenin $4\pi$ alanıdır. Diverjans teoremi bunların eşit olduğunu söyler. (N2, Kısım 15.4 ve 15.5.)
2. Polinomun ikinci türevleri 2, 2 ve $-4$'tür, dolayısıyla Laplasyeni 0'dır. $w(r) = r^{-1}$ için $w' = -r^{-2}$ ve $w'' = 2r^{-3}$'tür, dolayısıyla $\Delta w = 2r^{-3} - 2r^{-3} = 0$ olur. Her iki fonksiyon da harmoniktir, ikincisi 0'dan uzakta. (N2, Kısım 6.6.)
3. Yarıçapı $r$ olan kürenin alanı $4\pi r^2$'dir, dolayısıyla integral $\int_0^1 r^2 \cdot 4\pi r^2 \, dr = 4\pi/5$'tir. $B$'nin hacmi $4\pi/3$'tür, dolayısıyla ortalama $3/5$'tir. (N2, Kısım 11.4.)
4. $x'/x^2 = 1$, $-1/x = t - 1/a$ verir, dolayısıyla $x(t) = a/(1 - at)$ olur. Çözüm $t < 1/a$ için vardır ve $t$, $1/a$'ya yakınsarken sonsuza ıraksar. Demek ki bu alanın akışı bütün $t$'ler için tanımlı değildir: $a > 0$ olan bir nokta $1/a$ sonlu zamanında çıkıp gider. (N4, Kısım 3.3, 3.4 ve 3.6.)
5. $\mu > 0$ olmak üzere $\lambda = \mu^2$ için, $y(0) = 0$ olan bir çözüm $\sin\mu x$'in bir katıdır ve $\sin\mu = 0$, $\mu = k\pi$ verir. Demek ki $k = 1, 2, \ldots$ için $\lambda = k^2\pi^2$'dir ve çözümler $c\sin k\pi x$'tir. $y$ bir çözümse, denklemi $y$ ile çarpın ve kısmi integrasyon yapın: $\lambda\int_0^1 y^2 = \int_0^1 y'^2$. Bu, her yerde $y' = 0$ olmadıkça $\lambda > 0$ olmasını zorunlu kılar; her yerde $y' = 0$ ise $y = 0$'dır. (N4, Kısım 7.5.)
6. $y(x) = (1 - x)\int_0^x s \, ds + x\int_x^1 (1 - s) \, ds = \frac{1}{2}(1 - x)x^2 + \frac{1}{2}x(1 - x)^2 = \frac{1}{2}x(1 - x)$. Demek ki $y'' = -1$ ve $y(0) = y(1) = 0$ olur. (N4, Kısım 7.3.)
7. $e^{x + iy} = e^x(\cos y + i\sin y)$ olduğundan $u$, $e^z$'nin gerçek kısmıdır. Ortalama değer özelliği gereğince çember üzerindeki ortalama, bu yarıçap için de başka her yarıçap için de $u(0, 0) = 1$'dir. (N5, Kısım 8.2.)
8. $|z| = r$ çemberi üzerinde Cauchy kestirimi, her $r < 2$ için $|f^{(k)}(0)| \le k!/r^k$ verir. $r$'yi 2'ye yakınsatın. O zaman $|f^{(k)}(0)| \le k!/2^k$ olur. (N5, Kısım 4.3.)
9. Fubini teoremi gereğince integral, $\int_{\mathbb{R}} e^{-s^2/(4t)} \, ds$'nin $n$-inci kuvvetidir. $s = 2\sqrt{t}\,v$ değişken değiştirmesi bunu $2\sqrt{t}\int_{\mathbb{R}} e^{-v^2} \, dv = \sqrt{4\pi t}$'ye dönüştürür. Demek ki integral $(4\pi t)^{n/2}$'dir. (N6, Kısım 11.5.)
10. $|g| \le C$ olsun. $t > t_0/2$ için integrantın $t$'ye göre türevi mutlak değerce en çok $Cx^2e^{-t_0x^2/2}$'dir. Bu sınır integrallenebilirdir ve $t$'ye bağlı değildir, dolayısıyla $t_0$'da integral işareti altında türev alabilirsiniz. (N6, Kısım 6.5.)
11. $(\eta_\varepsilon * g)(x)$, $\eta_\varepsilon(x - y)$'nin $-1 \le y \le 1$ üzerindeki integralidir ve $\eta_\varepsilon(x - y)$, $|x - y| \ge \varepsilon$ için sıfırdır. Demek ki değer $|x| \le 1 - \varepsilon$ için 1, $|x| \ge 1 + \varepsilon$ için 0'dır. Bu kümelerin arasında fonksiyon pürüzsüzdür ve 0'dan 1'e kadar değerler alır. Bazı $\eta$'lar için 1 ve 0 değerlerinin alındığı kümeler biraz daha büyüktür. (N6, Kısım 8.6.)
12. $w(x) = x$. Riesz teoremi gereğince $\|\ell\| = \|w\| = (\int_0^1 x^2 \, dx)^{1/2} = 1/\sqrt{3}$ olur. (N7, Kısım 2.4.)
13. $T$, yalnızca ilk $m$ terimi tutan operatörlerin norm limitidir, çünkü geri kalanın normu $(m + 1)^{-2}$'dir. Bu operatörler sonlu ranklıdır, dolayısıyla $T$ kompakttır. Bir $v = \sum_{k \ge 2} a_k e_k$ birim vektörü için $\langle Tv, v \rangle = \sum_{k \ge 2} k^{-2}|a_k|^2 \le 1/4$'tür ve eşitlik $v = e_2$ için sağlanır. $1/4$ değeri ikinci özdeğerdir. (N7, Kısım 9.2, 10.2 ve 10.3.)
14. $u(\theta, t) = e^{-t}\cos\theta + e^{-9t}\cos 3\theta$. $\theta = 0$ ve $t = 1$'de terimler $e^{-1}$ ve $e^{-9}$'dur, dolayısıyla birincisi ikincinin $e^8 \approx 2981$ katıdır. (N8, Kısım 4.5.)
15. $u''$'nün dönüşümü $(2\pi i\xi)^2\hat{u} = -4\pi^2\xi^2\hat{u}$'dur, dolayısıyla $(1 + 4\pi^2\xi^2)\hat{u} = \hat{f}$ ve $\hat{u} = \hat{f}/(1 + 4\pi^2\xi^2)$ olur. Payda en az 1'dir. $u + u'' = f$ için çarpan $1 - 4\pi^2\xi^2$'dir ve bu, $\xi = \pm 1/(2\pi)$'de sıfırdır. Demek ki bir Schwartz çözümü ancak $\hat{f}$ bu iki noktada sıfırsa var olabilir. (N8, Kısım 5.3 ve 5.5.)
