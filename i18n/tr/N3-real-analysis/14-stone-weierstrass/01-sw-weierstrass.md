---
title: Weierstrass teoremi yeniden
source: content/N3-real-analysis/14-stone-weierstrass/01-sw-weierstrass.md
source_hash: "664f0a0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, $[a, b]$ üzerindeki her sürekli fonksiyonun polinomların bir düzgün limiti olduğunu ispatlamıştı (@thm:weierstrass-approximation). İspat, @def:bernstein-polynomial içindeki Bernstein polinomlarını kullanmıştı. Bu kısım o ispatın fikrini hatırlatır ve bir toplamın yerine bir integralin geçtiği ikinci bir ispat verir.

## Bernstein ispatının fikri

$B_n f(x) = \sum_k f(k/n)\, b_{n,k}(x)$ Bernstein polinomu, $f$'nin değerlerinin ortalamasıdır. Ağırlıklar $b_{n,k}(x) \ge 0$'dır ve toplamları $1$'dir. Büyük $n$ için ağırlığın neredeyse tamamı $x$'e yakın $k/n$ noktalarında toplanır. Bu yüzden $B_n f(x)$, $f$'nin $x$ yakınındaki değerlerinin bir ortalamasına yakındır. $f$ düzgün sürekli olduğunda bu değerler de $f(x)$'e yakındır. Her ağırlık $x$'in bir polinomudur, dolayısıyla $B_n f$ bir polinomdur.

Aynı fikir bir integralle de işler. $f$'yi $x$ yakınında, kütlesi $0$ çevresinde toplanan bir ağırlık fonksiyonuyla, yani bir çekirdekle ortalarız. Çekirdek bir polinomsa ortalama $x$'in bir polinomudur.

## Landau çekirdekleri

$n \ge 1$ için şunları tanımlayalım:
$$ Q_n(t) = c_n (1 - t^2)^n \quad (-1 \le t \le 1) , \qquad c_n = \Big( \int_{-1}^{1} (1 - t^2)^n \, dt \Big)^{-1} . $$ {#eq:sw-landau}
Bunlara [Landau çekirdekleri]{.idx} denir. @fig:sw-landau içindeki resim bunlardan üçünü gösterir. Çekirdekler $2n$ dereceli polinomlardır ve $c_n$ sabiti integrali $1$ yapar.

::: figure fig:sw-landau {fig=n3-sw-landau width=0.85}
$[-1, 1]$ üzerinde $Q_2$, $Q_8$ ve $Q_{32}$ Landau çekirdekleri. Her birinin integrali $1$'dir. Tepe değerleri $c_2 = 0.9375$, $c_8 = 1.6692$ ve $c_{32} = 3.2288$'dir. $n$ büyüdükçe kütle $t = 0$ yakınında toplanır.
:::

::: lemma lem:sw-landau-kernel (Landau çekirdekleri yoğunlaşır)
1. $[-1, 1]$ üzerinde $Q_n \ge 0$ ve $\int_{-1}^{1} Q_n = 1$.
2. $c_n < \sqrt n$.
3. $0 < \delta < 1$ ve $\delta \le |t| \le 1$ için $Q_n(t) \le \sqrt n\, (1 - \delta^2)^n$. Bu sınır $n \to \infty$ iken $0$'a yakınsar.
:::

::: proof
Birinci madde $c_n$'nin seçiminden gelir. 2. madde için Bernoulli eşitsizliği (@ex:mvt-bernoulli), $|t| \le 1$ için $(1 - t^2)^n \ge 1 - nt^2$ verir. Sağ taraf $|t| < 1/\sqrt n$ için pozitiftir. Böylece şunu buluruz:
$$ \int_{-1}^{1} (1 - t^2)^n \, dt \ge 2 \int_0^{1/\sqrt n} (1 - nt^2) \, dt = \frac{4}{3\sqrt n} > \frac{1}{\sqrt n} , $$
ve $c_n < \sqrt n$ olur. 3. madde için $(1 - t^2)^n$ fonksiyonu $|t|$ arttıkça azalır, bu yüzden $Q_n(t) \le c_n (1 - \delta^2)^n < \sqrt n\, (1 - \delta^2)^n$ olur. $q = 1 - \delta^2 < 1$ alın. $\sqrt n\, q^n$ ifadesinin ardışık terimlerinin oranı $q$'ya yakınsar, dolayısıyla terimler $0$'a yakınsar.
:::

::: theorem thm:sw-weierstrass (Landau çekirdekleriyle Weierstrass teoremi)
$f$, $[0, 1]$ üzerinde sürekli olsun ve $f(0) = f(1) = 0$ olsun. $[0, 1]$ dışında $f = 0$ alın. $0 \le x \le 1$ için şunu tanımlayalım:
$$ P_n(x) = \int_{-1}^{1} f(x + t)\, Q_n(t) \, dt . $$
O zaman $P_n$ en çok $2n$ dereceli bir polinomdur ve $P_n$, $[0, 1]$ üzerinde $f$'ye düzgün yakınsar. Böylece $[a, b]$ üzerindeki her sürekli fonksiyon polinomların bir düzgün limitidir.
:::

::: proof
$f(0) = f(1) = 0$ olduğundan genişletilmiş $f$, $\mathbb{R}$ üzerinde süreklidir. @thm:mcont-heine-cantor gereğince $[-1, 2]$ üzerinde düzgün süreklidir ve $M = \lVert f \rVert_\infty$ için $|f| \le M$ olur.

Önce $P_n$'nin bir polinom olduğunu gösterelim. $x \in [0, 1]$ sabitleyin ve $u = x + t$ yazın. İntegrand, $0 \le u \le 1$ olmadıkça sıfırdır ve $[0, 1]$, $[x - 1, x + 1]$ içinde yer alır. Bu yüzden şu eşitlik geçerlidir:
$$ P_n(x) = \int_0^1 f(u)\, Q_n(u - x) \, du . $$
$Q_n(u - x) = c_n \big(1 - (u - x)^2\big)^n$ ifadesini $g_j$ polinomlarıyla $\sum_{j=0}^{2n} g_j(u)\, x^j$ olarak açın. O zaman $a_j = \int_0^1 f(u) g_j(u) \, du$ için $P_n(x) = \sum_j a_j x^j$ olur.

Şimdi yakınsaklığı gösterelim. $\varepsilon > 0$ olsun ve $|y - z| < \delta$ ve $y, z \in [-1, 2]$ için $|f(y) - f(z)| < \varepsilon/2$ olacak şekilde $\delta \in (0, 1)$ seçin. $\int Q_n = 1$ olduğundan şu eşitsizlik geçerlidir:
$$ |P_n(x) - f(x)| = \Big| \int_{-1}^{1} \big( f(x + t) - f(x) \big) Q_n(t) \, dt \Big| \le \int_{|t| < \delta} \frac\varepsilon2 Q_n(t) \, dt + \int_{\delta \le |t| \le 1} 2M Q_n(t) \, dt . $$
Birinci integral en çok $\varepsilon/2$'dir. @lem:sw-landau-kernel gereğince ikincisi en çok $4M\sqrt n\,(1 - \delta^2)^n$'dir. Bu, $x$'e bağlı olmayan bir sınırla, bütün büyük $n$ için $\varepsilon/2$'den küçüktür.

Genel bir $g \in C[0, 1]$ için $f(x) = g(x) - g(0) - x\big(g(1) - g(0)\big)$ fonksiyonu $0$ ve $1$'de sıfır olur. $f$'ye yakın polinomlar ile $g(0) + x(g(1) - g(0))$ doğrusal fonksiyonunun toplamı $g$'ye yakındır. Bir $[a, b]$ aralığı, @thm:weierstrass-approximation ispatındaki değişken değiştirmeyle $[0, 1]$'e taşınır.
:::

::: lean thm:sw-weierstrass
:::

İspat çekirdek hakkında iki olguya ihtiyaç duyar: çekirdek bir polinomdur ve kütlesi $0$ çevresinde toplanır. Weierstrass 1885'te ısı denkleminin $e^{-t^2/s}$ çekirdeğini kullandı. Bu çekirdek bir polinom değildir; Weierstrass onu kuvvet serisinin bir parçasıyla değiştirdi.

$f(x) = \frac12 - |x - \frac12|$ çadırı için $P_n$'nin en büyük hatası $x = \frac12$'de oluşur. Değerler $n = 8$, $32$, $128$ ve $512$ için $0.1839$, $0.0978$, $0.0496$ ve $0.0249$'dur. Derece dört katına çıkınca hata yarıya iner, N1'deki Bernstein polinomlarında olduğu gibi. Aynı $2n$ derecesindeki Bernstein polinomunun hatası yaklaşık yarı kadardır.

::: pitfall pit:sw-landau-ends
İspatın bu biçimi için $f(0) = f(1) = 0$ koşulu gereklidir. $[0, 1]$ üzerinde $f = 1$ için $0$ ile yapılan genişletme $0$ ve $1$'de sıçrar. O zaman her $n$ için $P_n(0) = \int_0^1 Q_n = \frac12$ olur ve $P_n$ uçlarda $f$'ye yakınsamaz.
:::

::: check chk:sw-weierstrass
1. $c_1$'i ve $f(x) = x(1 - x)$ için $P_1$ polinomunu hesaplayın.
2. İspatta $\int_{-1}^{1} Q_n = 1$ integralinin neden ve nerede kullanıldığını açıklayın.
3. Bernstein ağırlıkları $b_{n,k}(x)$'in hangi özelliği, @lem:sw-landau-kernel içindeki 3. maddenin rolünü oynar?
:::
