---
title: "Bağlantı: N4'te sinüs serileri"
source: content/N8-fourier-analysis/02-convergence-summability/09-fejr-sine-series.md
source_hash: "7859e060"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bu bölümün testlerini N4'teki sinüs serilerine uygular. Sonraki bölümler ona dayanmaz.

## Sinüs serileri ve sınır değer problemleri {#sec:fejr-link-n4 link=N4}

N4, Bölüm 7, $[0, 1]$ üzerinde $-y'' = \lambda y$ denkleminin $y(0) = y(1) = 0$ Dirichlet koşullarıyla $\sin n\pi t$ özfonksiyonlarını buldu (@prop:bvp-dirichlet-eigen). Fonksiyonları bunlar cinsinden şu katsayılarla açtı:
$$ b_n = 2 \int_0^1 f(t) \sin n\pi t \, dt , $$
ve @ex:bvp-sine-series örneğindeki $t(1 - t)$ parabolünde olduğu gibi serinin yakınsaklığını varsaydı. N4, Bölüm 8 ise yakınsaklığı, herhangi bir düzgün Sturm-Liouville probleminin özfonksiyonları için ispatladı (@thm:strm-expansion). Sürekli bir $f$ için seri karesel ortalama normunda yakınsar; $f$, $C^2$ sınıfındansa ve sınır koşullarını sağlıyorsa düzgün yakınsar.

Sinüs serisi bir Fourier serisidir. $f$, $[0, 1]$ üzerinde integrallenebilir olsun ve $g$, $0 < \theta < \pi$ için $f(\theta / \pi)$'ye eşit olan, $2\pi$ periyotlu tek fonksiyon olsun. $g$ tek fonksiyon olduğundan $\hat g(n) = -\frac{i}{\pi} \int_0^\pi f(\theta / \pi) \sin n\theta \, d\theta = -\frac{i}{2} b_n$ ve $\hat g(-n) = -\hat g(n)$ olur. Demek ki şu elde edilir:
$$ S_N g(\pi t) = \sum_{n=1}^{N} b_n \sin n\pi t , $$ {#eq:fejr-sine-series}
ve bu bölümün her sonucu, $g$ aracılığıyla sinüs serisine uygulanır. Bundan üç sonuç çıkar.

Birincisi, $f$, $[0, 1]$ üzerinde sınırlı değişimli olsun; parçalı monoton bir $f$ bunun bir örneğidir. O zaman $g$ çember üzerinde sınırlı değişimlidir ve @thm:fejr-jordan gereğince sinüs serisi her $t \in (0, 1)$ noktasında $\frac12 \big( f(t+) + f(t-) \big)$'ye yakınsar. $t = 0$ ve $t = 1$'de $0$'a yakınsar, çünkü $f(0)$ ve $f(1)$ değerleri ne olursa olsun $g(0+) + g(0-) = f(0+) - f(0+) = 0$ ve $g(\pi+) + g(\pi-) = -f(1-) + f(1-) = 0$'dır. $f$ sağlamasa bile seri Dirichlet koşullarını her zaman sağlar.

İkincisi, $f$, $[0, 1]$ üzerinde sürekli ve $f(0) = f(1) = 0$ olsun. O zaman $g$ çember üzerinde süreklidir ve @thm:fejr-fejer gereğince sinüs serisinin Fejér ortalamaları $f$'ye düzgün yakınsar. $f$'nin hiçbir türevi gerekmez. Bunun yanında $f$ parçalı pürüzsüzse, Kısım 2.7'deki akıl yürütmeyle $\sum |b_n| < \infty$ olur ve serinin kendisi düzgün yakınsar. @thm:strm-expansion teoreminin 3. maddesi $C^2$ istemişti.

Üçüncüsü, $f(0+) \ne 0$ ise $g$ fonksiyonu $0$'da $2 f(0+)$ kadar sıçrar ve Kısım 2.7'deki Gibbs olayı aralığın ucunda ortaya çıkar. En basit durum $f = 1$'dir. O zaman tek sayı olan $n$ için $b_n = \frac{4}{n\pi}$, çift sayı olan $n$ için $0$'dır ve $g$ kare dalgadır: sinüs serisi, $\theta = \pi t$'deki @eq:fejr-square-sum toplamıdır. Her $t \in (0, 1)$ noktasında $1$'e, uçlarda $0$'a yakınsar ve $N$ büyüdükçe $S_N$ kısmi toplamları $t = 0$ yakınında $1.17898$'e çıkar. $1$ sabiti Dirichlet koşullarını sağlamaz ve @thm:strm-expansion teoreminin 3. maddesi uygulanmaz. 2. madde uygulanır, ama yalnızca karesel ortalamada yakınsaklık verir.

@ex:bvp-sine-series örneğindeki parabol için $f(0) = f(1) = 0$'dır ve $f$ pürüzsüzdür, dolayısıyla Dini testi, Dirichlet-Jordan testi ve Fejér teoremi uygulanır; büyüklüğü $n^{-3}$ olan $b_n$ katsayıları da düzgün yakınsaklığı doğrudan verir.
