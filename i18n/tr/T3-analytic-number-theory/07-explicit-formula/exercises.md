---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/07-explicit-formula/exercises.md
source_hash: "4e6f5014"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anxf-kernel-one {level=1}
$b > 0$ ve $T > 0$ olsun. $\frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{ds}{s}$'yi kesin olarak hesaplayın ve $T \to \infty$ için $\frac12$'ye yakınsadığını gösterin. Kısım 7.2'deki tabloda $b = 1$, $T = 5$ için değeri kontrol edin.
:::

::: exercise exr:anxf-residues {level=1}
$-\frac{\zeta'}{\zeta}(s) \frac{x^s}{s}$'nin $s = 0$'daki ve aşikâr sıfırlardaki rezidülerini hesaplayın. $x = 2$ için, aşikâr sıfırlardaki ilk üç rezidünün toplamını hepsinin toplamıyla karşılaştırın.
:::

::: exercise exr:anxf-amplitudes {level=1}
4-10 numaralı sıfırların yükseklikleri $30.4249$, $32.9351$, $37.5862$, $40.9187$, $43.3271$, $48.0052$ ve $49.7738$'dir. Her dalganın $\sqrt x$'e bölünmüş genliğini ve $\log x$'teki periyodunu bulun.
:::

::: exercise exr:anxf-unbounded {level=1}
$N(T + 1) - N(T)$'nin sınırlı olmadığını gösterin.
:::

::: exercise exr:anxf-perron-mobius {level=2}
@thm:anxf-perron teoremini $b = 1 + \frac{1}{\log x}$ ile $M(x) = \sum_{n \le x} \mu(n)$'ye uygulayın. $x \ge 2$ ve $T \ge 2$ için hatanın $O\big( \frac{x \log x}{T} + 1 \big)$ olduğunu gösterin.
:::

::: exercise exr:anxf-log-mean {level=2}
$x > 1$ için, $x$ bir asal kuvvetiyse son terimin yarısı alınmak üzere, şunu gösterin:
$$ \sum_{n \le x} \frac{\Lambda(n)}{n} = \log x - \gamma - \lim_{T \to \infty} \sum_{|\gamma_\rho| \le T} \frac{x^{\rho - 1}}{\rho - 1} + \sum_{k = 1}^\infty \frac{x^{-2k - 1}}{2k + 1} . $$
:::

::: exercise exr:anxf-psi-integral {level=2}
$x > 1$ için
$$ \int_1^x \psi(t) \, dt = \frac{x^2}{2} - \sum_\rho \frac{x^{\rho + 1}}{\rho(\rho + 1)} - x \log 2\pi + \frac{\zeta'}{\zeta}(-1) - \sum_{k = 1}^\infty \frac{x^{1 - 2k}}{2k(2k - 1)} , $$
olduğunu gösterin; burada sıfırlar üzerinden toplam mutlak yakınsar.
:::

::: exercise exr:anxf-square-sum {level=2}
$\gamma$ Euler sabiti olmak üzere $a = 2 + \gamma - \log 4\pi$ olsun.

1. $2 \sum_\rho \operatorname{Re} \frac1\rho = a$ olduğunu ve Riemann hipotezi altında $\sum_\rho \frac{1}{|\rho|^2} = a = 0.0461914\ldots$ olduğunu gösterin. Toplamlar gerçek eksenin yukarısındaki ve aşağısındaki sıfırları dolaşır.
2. Yalnızca, $|\gamma_\rho| \le T$ olan bütün sıfırlar için $\beta_\rho = \frac12$ olduğunu varsayın. Şunu gösterin:
$$ \sum_{|\gamma_\rho| > T} \frac{1}{\gamma_\rho^2} \le \Big( 1 + \frac{1}{T^2} \Big) \Big( a - \sum_{|\gamma_\rho| \le T} \frac{1}{|\rho|^2} \Big) . $$
3. $T = 1000$'e kadar olan $649$ çift $0.0442601$ verir. 2. maddedeki sınır nedir?
:::

::: exercise exr:anxf-mobius-error {level=2}
@thm:anxf-prime-number-error teoreminin $M(x)$ üzerine olan kısmını ispatlayın. @exr:anxf-perron-mobius ile başlayın ve integrali $\sigma = 1 - \frac{c}{2 \log(T + 2)}$'ye kaydırın.
:::

::: exercise exr:anxf-jump {level=2}
$f(x)$, $T \to \infty$ için $\sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho}$'nun limiti olsun. $f$'yi bir $p^k$ asal kuvvetinin yakınında betimleyin: iki yandan limitleri ve $p^k$'deki değeri bulun. Yakınsama orada neden düzgün değildir?
:::

::: exercise exr:anxf-landau-sum {level=2}
$x > 1$ sabit tutulsun ve $x$ bir tam sayı değilse $\Lambda(x) = 0$ olsun. Şunu gösterin:
$$ \sum_{0 < \gamma_\rho \le T} x^\rho = - \frac{T}{2\pi} \Lambda(x) + O_x(\log^2 T) \qquad (T \ge 2) . $$
$\frac{\zeta'}{\zeta}(s) \, x^s$'nin, $-1 \le \sigma \le 2$ ve $1 \le t \le T_1$ olan dikdörtgenin çevresindeki integralini alın.
:::

::: exercise exr:anxf-half-plane {level=3}
$\Theta$, $\beta_\rho$ sayılarının en küçük üst sınırı olsun.

1. $\frac12 \le \theta < 1$ ve $\psi(x) = x + O(x^\theta)$ olsun. $\Theta \le \theta$ olduğunu gösterin.
2. $\psi(x) = x + O(x^\Theta \log^2 x)$ olduğunu gösterin.
3. $\Theta$ üzerine hiçbir şey bilmiyorsak 1. maddede hangi $\theta$'lar olanaklıdır?
:::

::: exercise exr:anxf-region-from-error {level=3}
Bir $c > 0$ için $\psi(x) = x + O(x e^{-c \sqrt{\log x}})$ olduğunu varsayın.

1. $-\frac{\zeta'}{\zeta}(s)$'nin serisini, $\sqrt{\log X} = \frac2c \log(|t| + 2)$ olan $X$'te ikiye ayırın. $1 < \sigma \le 2$ ve $|t| \ge 2$ için $\frac{\zeta'}{\zeta}(s) = O(\log^2 |t|)$ olduğunu gösterin.
2. @prop:anxf-local-sum ile, bir $c' > 0$ için, bütün sıfırların $\beta_\rho \le 1 - \frac{c'}{\log^2 |\gamma_\rho|}$ eşitsizliğini sağladığını çıkarın.
3. Bu bölgeyi, hata terimini veren bölgeyle karşılaştırın.
:::

::: exercise exr:anxf-short-gaps {level=3}
Öyle bir $C$ sabiti olduğunu gösterin ki $T \ge 0$ olan her $[T, T + C]$ aralığı bir sıfırın yüksekliğini içersin.
:::

::: exercise exr:anxf-mean-square {level=3}
Riemann hipotezini varsayın. $m_\rho$, $\rho$ sıfırının mertebesi olsun. Şunu gösterin:
$$ \lim_{X \to \infty} \frac{1}{\log X} \int_2^X \Big( \frac{\psi(x) - x}{\sqrt x} \Big)^2 \, \frac{dx}{x} = \sum_\rho \frac{m_\rho^2}{|\rho|^2} , $$
burada son toplam birbirinden farklı sıfırları dolaşır. $x = e^u$ koyun, $T = X^2$ ile @eq:anxf-truncated formülünü kullanın ve kareyi açın.
:::

::: exercise exr:anxf-von-mangoldt {level=4 source=vonmangoldt1895}
Von Mangoldt'un, $\psi(x)$ için formülün ilk kez ispatlandığı 1895 tarihli makalesini okuyun.

1. Sıfırlar üzerine hangi olguları Hadamard'dan alıyor, hangilerini ispatlıyor?
2. Sıfırlar üzerinden toplamın yakınsadığını nasıl gösteriyor? @lem:anxf-good-heights ve Perron formülü ile karşılaştırın.
3. Bu formülden, asalların sayısı için Riemann'ın formülüne nasıl ulaşıyor?
:::

::: exercise exr:anxf-compute {level=2 compute=true}
$x = 2.1, 2.2, \dots, 1000$ için $\psi_0(x)$'i ilk $300$ sıfır çiftinden hesaplayın. En büyük hatayı bulun. Sonra, her asal kuvvetine uzaklığı en az $\frac12$ olan $x$'ler için en büyük hatayı bulun. $T = 541.8$ olmak üzere $\frac xT$ ile karşılaştırın.
:::

::: exercise exr:anxf-lean {level=2 lean=true}
Mathlib'de, kompakt bir kümenin zeta fonksiyonunun yalnızca sonlu sayıda sıfırını içerdiğini söyleyen `IsCompact.inter_riemannZetaZeros_finite` teoremi vardır. Bundan, Lean'de, her gerçek $T$ için $0 \le \sigma \le 1$ ve $|t| \le T$ olan yalnızca sonlu sayıda sıfır olduğunu, dolayısıyla $N(T)$'nin sonlu bir sayı olduğunu çıkarın.
:::

## Konuşalım

- Bir arkadaşınıza, $14.13$, $21.02$ ve $25.01$ gibi sayılardan oluşan bir listenin asalları nasıl bilebildiğini açıklayın.
- “Riemann hipotezi, asalların olabildiğince düzenli olduğunu söyler.” Bu bölümün hangi teoremi bu cümleyi kesin hâle getirir?
- Proje: zaman olarak $\log x$ ile, ilk $50$ dalgadan bir ses yapın. Bir asal kuvvetinde ne duyarsınız?
