---
title: Limitlerin integralleri ve türevleri
source: content/N1-calculus/14-function-series/04-fs-integrals-derivatives.md
source_hash: "aae02577"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:fs-pointwise içindeki $g_n$ çadırlarının integrali 1'dir ve her noktada 0'a yakınsar. Normları $\lVert g_n \rVert_{[0, 1]} = 2n$ olduğundan yakınsaklık düzgün olmaktan çok uzaktır. Düzgün yakınsaklıkta $f_n$ ile $f$ grafikleri arasındaki alan, $[a, b]$ üzerinde yüksekliği $2\lVert f_n - f \rVert$ olan bir şeridin içinde kalır, bu yüzden 0'a yakınsar. Aşağıdaki teorem bunu sürekli fonksiyonlar için kesinleştirir. Bu, @thm:continuous-integrable ile ele alınan durumdur.

::: theorem thm:uniform-limit-integral (Düzgün limitlerin integralleri)
$f_n$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve $f_n \to f$ yakınsaklığı $[a, b]$ üzerinde düzgün olsun. O zaman $f$ süreklidir ve
$$ \left| \int_a^x f_n - \int_a^x f \right| \le (b - a)\, \lVert f_n - f \rVert_{[a, b]} \quad\text{şu değerlerin her biri için: } x \in [a, b] . $$ {#eq:fs-integral-bound}
Özel olarak $\int_a^b f_n \to \int_a^b f$ olur ve $x \mapsto \int_a^x f_n$ fonksiyonları $[a, b]$ üzerinde $x \mapsto \int_a^x f$ fonksiyonuna düzgün yakınsar.
:::

::: proof
$f$ limiti @thm:uniform-limit-continuous gereğince süreklidir, bu yüzden bütün integraller @thm:continuous-integrable gereğince vardır. $\varepsilon_n = \lVert f_n - f \rVert_{[a, b]}$ alalım. O zaman $t \in [a, x]$ için $-\varepsilon_n \le f_n(t) - f(t) \le \varepsilon_n$ olur. İntegral doğrusaldır ve eşitsizlikleri korur (@thm:integral-properties), bu yüzden şunu elde ederiz:
$$ -(x - a)\varepsilon_n \le \int_a^x f_n - \int_a^x f \le (x - a)\varepsilon_n , $$
ve $x - a \le b - a$ olduğundan @eq:fs-integral-bound elde edilir. @eq:fs-integral-bound eşitsizliğinin sağ tarafı $x$'e bağlı değildir ve @prop:fs-uniform-norm gereğince 0'a yakınsar.
:::

::: lean thm:uniform-limit-integral
:::

::: example ex:fs-integral-limits (Limitlerin integralleri)
1. @ex:fs-uniform içindeki $f_n(x) = \sqrt{x^2 + 1/n^2}$ fonksiyonlarını $[0, 1]$ üzerinde alın. Teorem, hatası en çok $1/n$ olan $\int_0^1 f_n \to \int_0^1 x \,dx = \tfrac12$ sonucunu verir. $\int_0^1 f_n$ için bir formüle ihtiyacımız yoktur.
2. Teorem yeterli bir koşul verir, gerekli bir koşul değil. $[0, 1]$ üzerinde $\int_0^1 x^n\,dx = 1/(n + 1) \to 0 = \int_0^1 f$ olur. Burada $f$ noktasal limittir; yakınsaklık düzgün olmasa da bu eşitlik sağlanır.
:::

Türevler için daha fazlası gerekir. $f_n$'nin düzgün yakınsaklığı grafiklerin birbirine yaklaştığını söyler. Eğimleri hakkında hiçbir şey söylemez. @fig:fs-uniform-not-derivative, $f_n(x) = \sin(nx)/n$ fonksiyonunu gösterir. $\sin$ fonksiyonunu Bölüm 16 tanımlar. $|\sin| \le 1$ olduğundan $\lVert f_n \rVert \le 1/n$ olur, bu yüzden $f_n \to 0$ yakınsaklığı $\mathbb{R}$ üzerinde düzgündür. Ama $f_n'(x) = \cos(nx)$ fonksiyonunun çoğu noktada limiti yoktur. $x = 0$ noktasında her $n$ için değeri 1'dir, oysa limit olan 0'ın türevi 0'dır.

::: figure fig:fs-uniform-not-derivative {fig=n1-uniform-not-derivative width=1}
(a) $[0, \pi]$ üzerinde $n = 4$ (kesikli) ve $n = 16$ için $\sin(nx)/n$, $-\tfrac14$ ile $\tfrac14$ arasındaki şeridin içinde. $n$ büyüdükçe dalgalar yassılaşır ve $f_n \to 0$ yakınsaklığı düzgündür. (b) Aynı $n$ değerleri için $\cos(nx)$ türevleri. Her $n$ için $-1$ ile $1$ arasında salınırlar ve limitin türevi olan 0'a yakınsamazlar.
:::

Demek ki varsayım türevler üzerinde olmalıdır. Teoremi, sürekli türevli fonksiyonlar için ifade ediyoruz (@def:class-ck içindeki $C^1$ sınıfı). Burada analizin temel teoremi kısa bir ispat verir. @exr:fs-derivative-mvt, türevlerin sürekli olması koşulunu kaldırır.

::: theorem thm:uniform-limit-derivative (Limitlerin türevleri)
Her $f_n$'nin $[a, b]$ üzerinde sürekli bir türevi olsun, $f_n' \to g$ yakınsaklığı $[a, b]$ üzerinde düzgün olsun ve bir $c \in [a, b]$ için $(f_n(c))$ yakınsasın. O zaman $(f_n)$, $[a, b]$ üzerinde bir $f$ fonksiyonuna düzgün yakınsar ve $f$, $[a, b]$ üzerinde türevlenebilirdir ve $f' = g$ olur.
:::

::: proof
$L = \lim f_n(c)$ olsun. @thm:ftc-second gereğince $x \in [a, b]$ için $f_n(x) = f_n(c) + \int_c^x f_n'$ olur. Burada $x < c$ için $\int_c^x = -\int_x^c$ alınır. $g$ limiti @thm:uniform-limit-continuous gereğince süreklidir. Şunu tanımlayalım:
$$ f(x) = L + \int_c^x g . $$
$x \in [a, b]$ için, @thm:uniform-limit-integral içindeki sınırı $c$ ile $x$ arasındaki aralıkta uygulayarak şunu buluruz:
$$ |f_n(x) - f(x)| \le |f_n(c) - L| + \left| \int_c^x (f_n' - g) \right| \le |f_n(c) - L| + (b - a)\lVert f_n' - g \rVert_{[a, b]} . $$
Sağ taraf $x$'e bağlı değildir ve 0'a yakınsar, bu yüzden $f_n \to f$ yakınsaklığı düzgündür. $g$ sürekli olduğundan @thm:ftc-first, $x \in [a, b]$ için $f'(x) = g(x)$ verir.
:::

::: lean thm:uniform-limit-derivative
:::

::: example ex:fs-derivative-limit (Türevi bilinen bir limit)
$[-\tfrac12, \tfrac12]$ üzerinde $f_n(x) = x + \dfrac{x^2}{2} + \dfrac{x^3}{3} + \cdots + \dfrac{x^n}{n}$ olsun. O zaman $f_n(0) = 0$ ve $f_n'(x) = 1 + x + \cdots + x^{n-1}$ olur. $|x| \le \tfrac12$ için
$$ \left| f_n'(x) - \frac{1}{1 - x} \right| = \frac{|x|^n}{1 - x} \le \frac{2^{-n}}{1/2} = 2^{1-n} , $$
bu yüzden $f_n' \to 1/(1 - x)$ yakınsaklığı düzgündür. @thm:uniform-limit-derivative gereğince $f_n$, $f(0) = 0$ ve $f'(x) = 1/(1 - x)$ olan bir $f$ fonksiyonuna düzgün yakınsar. Bölüm 16, $f(x)$ fonksiyonunun $-\ln(1 - x)$ olduğunu gösterir.
:::

::: pitfall pit:fs-smooth-to-corner
Türevlenebilir fonksiyonların düzgün limiti türevlenebilir olmak zorunda değildir. @ex:fs-uniform içindeki $\sqrt{x^2 + 1/n^2}$ fonksiyonlarının her noktada türevi vardır ve bunlar, 0'da türevi olmayan $|x|$ fonksiyonuna düzgün yakınsar. Türevleri $x/\sqrt{x^2 + 1/n^2}$, $x < 0$ için $-1$'e, 0'da 0'a, $x > 0$ için 1'e yakınsar. Bu, sıçraması olan bir limittir, bu yüzden türevler düzgün yakınsayamaz. @thm:uniform-limit-derivative uygulanamaz ve sonucu geçerli olmaz.
:::

::: check chk:fs-integrals-derivatives
1. $\dfrac{x}{1 + x^n} \to x$ yakınsaklığının $[0, \tfrac12]$ üzerinde düzgün olduğunu gösterin ve $\lim_n \int_0^{1/2} \dfrac{x}{1 + x^n}\,dx$ değerini bulun.
2. $[0, 1]$ üzerinde $f_n(x) = x^n/n$ olsun. $f_n$ düzgün yakınsar mı? $f_n'$ türevleri düzgün yakınsar mı?
3. @thm:uniform-limit-derivative ispatında $(f_n(c))$ dizisinin yakınsadığını nerede kullanıyoruz? Bu varsayımın gerekli olduğunu gösteren bir örnek verin.
:::
