---
title: Yazı turadan polinomlar
source: content/P1-probability/10-laws-of-large-numbers/06-lln-bernstein.md
source_hash: "01d35c42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'in Bölüm 14'ünde, $[0, 1]$ üzerinde tanımlı bir $f$ fonksiyonunun şu Bernstein polinomuyla tanıştık (@def:bernstein-polynomial):
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) \binom nk x^k (1 - x)^{n-k} , $$
ve her sürekli $f$ için $B_n f \to f$ yakınsamasının düzgün olduğunu ispatladık (@thm:weierstrass-approximation). Sergei Bernstein bu polinomları 1912'de buldu ve onları olasılık kullanarak buldu [@bernstein1912]. İspatı, bütün madenî paralar için aynı anda kullanılan zayıf büyük sayılar yasasıdır. Bu kısımda N1'deki ispatı bu dille yeniden okuyoruz.

$x \in [0, 1]$ seçin ve tura gelme olasılığı $x$ olan bir madenî parayı $n$ kez atın. $S_n$, tura sayısı olsun. O zaman $S_n$, $n$ ve $x$ parametreleriyle binom dağılımlıdır (@def:binomial), yani $\mathbb{P}(S_n = k) = \binom nk x^k (1 - x)^{n-k}$. @thm:lotus gereğince şu eşitlik vardır:
$$ B_n f(x) = \mathbb{E}\Big[ f\Big( \frac{S_n}{n} \Big) \Big] . $$ {#eq:lln-bernstein-mean}
Yani $B_n f(x)$, $f$ fonksiyonunun tura sıklığındaki beklenen değeridir. Zayıf yasaya göre $\frac{S_n}{n}$ sıklığı, yüksek bir olasılıkla $x$'e yakındır. Sürekli bir $f$, $x$ yakınında az değişir. Bu yüzden $f(\frac{S_n}{n})$ yüksek bir olasılıkla $f(x)$'e yakındır ve beklenen değeri de öyledir. Tek iş, sınırları $x$'ten bağımsız yapmaktır.

::: proposition prop:bernstein-polynomials (Zayıf yasayla Bernstein polinomları)
$f$, $[0, 1]$ üzerinde sürekli olsun ve $|f| \le M$ olsun. $\varepsilon > 0$ alın ve $\delta > 0$, $|s - t| < \delta$ olduğunda her zaman $|f(s) - f(t)| \le \varepsilon$ olacak biçimde seçilsin. O zaman her $n \ge 1$ ve her $x \in [0, 1]$ için,
$$ |B_n f(x) - f(x)| \le \varepsilon + \frac{M}{2n\delta^2} . $$
Dolayısıyla $B_n f \to f$ yakınsaması $[0, 1]$ üzerinde düzgündür.
:::

::: proof
Böyle bir $\delta$ vardır: @thm:heine-cantor gereğince, $f$ kapalı ve sınırlı bir aralıkta sürekli olduğundan düzgün süreklidir (@def:uniformly-continuous). $x$'i sabitleyin ve $A$ olayı $\{|\frac{S_n}{n} - x| \ge \delta\}$ olsun. $\frac{S_n}{n}$ sıklığının beklenen değeri $x$, varyansı $\frac{x(1 - x)}{n} \le \frac{1}{4n}$ olduğundan Chebyshev eşitsizliği şunu verir:
$$ \mathbb{P}(A) \le \frac{x(1 - x)}{n\delta^2} \le \frac{1}{4n\delta^2} . $$
Bu sınır $x$'e bağlı değildir. @eq:lln-bernstein-mean ve beklenen değerin monotonluğu ile şunu elde ederiz:
$$ |B_n f(x) - f(x)| = \Big| \mathbb{E}\Big[ f\Big(\frac{S_n}{n}\Big) - f(x) \Big] \Big| \le \mathbb{E}\Big[ \Big| f\Big(\frac{S_n}{n}\Big) - f(x) \Big| \Big] . $$
Son beklenen değeri $A$ üzerinde ve $A$'nın tümleyeni üzerinde ayırın. $A$'nın dışında integrali alınan fonksiyon en çok $\varepsilon$'dur. $A$ üzerinde en çok $2M$'dir. Böylece şu sonuç çıkar:
$$ |B_n f(x) - f(x)| \le \varepsilon + 2M \, \mathbb{P}(A) \le \varepsilon + \frac{2M}{4n\delta^2} = \varepsilon + \frac{M}{2n\delta^2} . $$
Verilen bir $\varepsilon$ için sağ taraf, $n > \frac{M}{2\varepsilon\delta^2}$ olan her $n$ için ve bütün $x$'ler için aynı anda $2\varepsilon$'un altındadır.
:::

::: lean prop:bernstein-polynomials
:::

İspat, N1'deki ispatın satır satır aynısıdır. @lem:fs-bernstein-moments içindeki üçüncü toplam $\frac{S_n}{n}$'nin varyansıdır ve $k$ indislerini ayıran adım Chebyshev eşitsizliğidir. Toplamların neden işe yaradığını olasılık açıklar: $B_n f(x)$, $f$ fonksiyonunun $x$ yakınındaki değerlerinin, bir binom dağılımının ağırlıklarıyla alınmış ortalamasıdır. @fig:lln-bernstein polinomları ve ağırlıkları gösteriyor.

::: figure fig:lln-bernstein {fig=p1-bernstein width=1}
(a) $f(x) = \sin(2\pi x)$ fonksiyonu (gri) ve $n = 5$ (noktalı), $20$ (kesikli) ve $100$ (sürekli) için Bernstein polinomları. En büyük hatalar $0.54$, $0.18$ ve $0.039$'dur; $x = 0.27$ ile $x = 0.3$ arasında ve simetrik noktalarda görülürler. (b) $x = 0.3$ için $\binom nk x^k (1 - x)^{n-k}$ ağırlıkları, $\frac kn$'ye karşı, $n = 20$ (çubuklar) ve $n = 100$ (noktalar) için. $[0.2, 0.4]$ dışındaki ağırlık $0.22$'den $0.021$'e düşer.
:::

::: example ex:lln-bernstein-sine (Pürüzsüz bir fonksiyon için ne kadar hızlı)
$f(x) = \sin(2\pi x)$ için $M = 1$ alabiliriz ve $|f'| \le 2\pi$ olduğundan $\delta = \frac{\varepsilon}{2\pi}$ işe yarar. O zaman @prop:bernstein-polynomials sınırı $\varepsilon + \frac{2\pi^2}{n\varepsilon^2}$ olur. En iyi seçim $\varepsilon = (4\pi^2/n)^{1/3}$ olup $n^{-1/3}$ mertebesinde $\frac32 (4\pi^2/n)^{1/3}$ sınırını verir. $n = 100$ için bu yaklaşık $1.10$'dur. $n = 100$ için gerçek hata $0.039$'dur. Sınır geçerlidir ama kabadır.

Daha iyi bir kestirim için $f$ fonksiyonunun $x$ noktasındaki Taylor açılımı kullanılır (@thm:taylor-lagrange):
$$ f\Big(\frac{S_n}{n}\Big) = f(x) + f'(x) \Big( \frac{S_n}{n} - x \Big) + \frac12 f''(\xi) \Big( \frac{S_n}{n} - x \Big)^2 $$
burada $\xi$, $x$ ile $\frac{S_n}{n}$ arasında bir sayıdır. Beklenen değerleri alın. Ortadaki terimin beklenen değeri 0'dır ve son terimin beklenen değeri yaklaşık $\frac12 f''(x) \frac{x(1 - x)}{n}$'dir. $x = \frac14$ için bu $\frac12 (-4\pi^2) \frac{3}{16n} \approx -\frac{3.70}{n}$ eder. $n = 100$ için öngörülen değer $-0.037$'dir ve hesaplanan değer $B_{100} f(\frac14) - 1 = -0.036$'dır.
:::

Hoeffding eşitsizliği kuyruk terimini iyileştirir. $\frac{S_n}{n}$ sıklığı, değerleri $[0, 1]$ içinde olan $n$ bağımsız değişkenin ortalamasıdır. Bu yüzden @thm:hoeffding, $\mathbb{P}(A) \le 2e^{-2n\delta^2}$ sonucunu verir. @prop:bernstein-polynomials sınırı $\varepsilon + 4M e^{-2n\delta^2}$ olur. Sabit bir $\delta$ için kuyruk terimi artık $n$ ile üstel olarak azalır ve hatanın büyüklüğü çoğunlukla $\varepsilon$'a, yani $f$ fonksiyonunun pürüzsüzlüğüne bağlıdır.

::: pitfall pit:lln-bernstein-interpolate (Bernstein polinomları enterpolasyon yapmaz)
$B_n f$, $f$ fonksiyonunu enterpole etmez: genel olarak $B_n f(\frac kn) \ne f(\frac kn)$ olur. $B_n f$ yalnızca uçlarda $f$ ile aynıdır, çünkü $x = 0$ için $S_n = 0$ ve $x = 1$ için $S_n = n$'dir. Ayrıca $B_n$ polinomları korumaz: $f(x) = x^2$ için $B_n f \ne f$ olur (@ex:fs-bernstein-small). Bernstein polinomları ispatlar için bir araçtır. Verilen bir dereceden en iyi polinom için sayısal analizin daha iyi yöntemleri vardır.
:::

::: check chk:lln-bernstein
1. @eq:lln-bernstein-mean ve $\operatorname{Var}(\frac{S_n}{n}) = \frac{x(1 - x)}{n}$ eşitliğini kullanarak $f(x) = x^2$ için $B_n f$ ifadesini bulun.
2. $f$ sürekli olsun ve $[0, 1]$ üzerinde $f \ge 0$ olsun. $B_n f \ge 0$ eşitsizliği $[0, 1]$ üzerinde neden geçerlidir?
3. $f(x) = |x - \frac12|$ için $B_n f(\frac12) - f(\frac12)$ ifadesi $S_n$ cinsinden nedir? Bunun en çok $\frac{1}{2\sqrt n}$ olduğunu göstermek için Jensen eşitsizliğini kullanın.
:::
