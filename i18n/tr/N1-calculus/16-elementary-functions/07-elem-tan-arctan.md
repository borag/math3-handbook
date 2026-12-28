---
title: Tanjant ve arktanjant
source: content/N1-calculus/16-elementary-functions/07-elem-tan-arctan.md
source_hash: "644c1197"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanjant, orijinden çemberin $(\cos t, \sin t)$ noktasına çizilen doğrunun eğimidir. Kosinüsün sıfır olmadığı yerlerde tanımlıdır.

::: definition def:tan (Tanjant)
$\cos x \ne 0$ olan, yani $x \ne \pi/2 + k\pi$ olan bütün gerçek $x$ için tanımlanan $\tan x = \dfrac{\sin x}{\cos x}$ fonksiyonuna **tanjant** (tangent) denir.
:::

::: lean def:tan
:::

@eq:elem-periodic ile $\tan(x + \pi) = (-\sin x)/(-\cos x) = \tan x$ olur, yani tanjantın periyodu $\pi$'dir. Onu bir periyot üzerinde, $(-\pi/2, \pi/2)$ aralığında inceleriz. Bölüm kuralından ve @prop:sin-sq-add-cos-sq sonucundan,
$$ \tan' x = \frac{\cos x \cos x - \sin x \cdot (-\sin x)}{\cos^2 x} = \frac{1}{\cos^2 x} = 1 + \tan^2 x . $$ {#eq:elem-tan-derivative}
Böylece $\tan' > 0$ olur ve tanjant $(-\pi/2, \pi/2)$ üzerinde kesin artandır. $x$ soldan $\pi/2$'ye yakınsarken $\sin x \to 1$ olur ve $\cos x$ pozitif değerlerle $0$'a yakınsar, bu yüzden $\tan x \to \infty$ olur. Aynı biçimde $x$ sağdan $-\pi/2$'ye yakınsarken $\tan x \to -\infty$ olur. @thm:intermediate-value ile $(-\pi/2, \pi/2)$ aralığının görüntüsü $\mathbb{R}$'nin tamamıdır.

$\pi/4$ noktasında sinüs ve kosinüs eşittir: @eq:elem-quarter-turn ile $\sin(\pi/4) = \cos(\pi/4 - \pi/2) = \cos(-\pi/4) = \cos(\pi/4)$ olur. Dolayısıyla $\tan(\pi/4) = 1$ olur ve @prop:sin-sq-add-cos-sq ile birlikte $\sin(\pi/4) = \cos(\pi/4) = 1/\sqrt 2$ bulunur.

::: definition def:arctan (Arktanjant)
Tanjantın $(-\pi/2, \pi/2)$ üzerindeki tersi olan $\arctan : \mathbb{R} \to (-\pi/2, \pi/2)$ fonksiyonuna **arktanjant** (arctangent) denir: $\arctan y$, $\tan x = y$ olan ve $(-\pi/2, \pi/2)$ içinde bulunan tek $x$ değeridir.
:::

::: lean def:arctan
:::

@thm:continuous-inverse ile arktanjant sürekli ve kesin artandır. @thm:inverse-derivative ve @eq:elem-tan-derivative ile,
$$ \arctan' y = \frac{1}{\tan'(\arctan y)} = \frac{1}{1 + y^2} . $$ {#eq:elem-arctan-derivative}
Arktanjant, $\sin$ ve $\cos$ serilerinden bir oran ve bir ters alma yoluyla kurulur. Yine de türevi basit bir rasyonel fonksiyondur. $\arctan 0 = 0$ olduğundan @thm:ftc-second şunu verir:
$$ \arctan x = \int_0^x \frac{dt}{1 + t^2} . $$ {#eq:elem-arctan-integral}
Özel olarak $\arctan 1 = \pi/4$ olur, yani $\pi = 4 \int_0^1 dt/(1 + t^2)$. @fig:elem-tan-arctan iki fonksiyonu gösteriyor. Tanjant $\pm \pi/2$'de $\pm\infty$'a ıraksadığı için arktanjant $\pm\infty$'da $\pm \pi/2$'ye yakınsar.

::: figure fig:elem-tan-arctan {fig=n1-tan-arctan width=1}
(a) $(-\pi/2, \pi/2)$ üzerinde tanjant; $x = \pm\pi/2$ düşey asimptotları kesikli çizgiyle gösterilmiştir. (b) Tanjantın tersi olan arktanjant, $[-6, 6]$ üzerinde; $y = \pm\pi/2$ yatay asimptotları kesikli çizgiyle gösterilmiştir. Her grafik, ötekinin $y = x$ doğrusuna göre ayna görüntüsüdür.
:::

## $\pi$ için bir seri

@eq:elem-arctan-integral integrali $\pi$ için bir seri verir. $q = t^2$ alınırsa $1 - q + q^2 - \dots + (-q)^{n-1} = (1 - (-q)^n)/(1 + q)$ sonlu geometrik toplamı şunu verir:
$$ \frac{1}{1 + t^2} = \sum_{k=0}^{n-1} (-1)^k t^{2k} + \frac{(-1)^n t^{2n}}{1 + t^2} . $$ {#eq:elem-geometric-remainder}
Bu eşitlik her $n$ ve her $t$ için kesindir; hiçbir sonsuz seri kullanılmaz.

::: proposition prop:leibniz-pi (Leibniz serisi)
$$ \frac{\pi}{4} = 1 - \frac13 + \frac15 - \frac17 + \cdots = \sum_{k=0}^\infty \frac{(-1)^k}{2k + 1} . $$
Daha kesin olarak, $S_n = \sum_{k=0}^{n-1} (-1)^k/(2k + 1)$ kısmi toplamı $|\pi/4 - S_n| \le 1/(2n + 1)$ eşitsizliğini sağlar.
:::

::: proof
@eq:elem-geometric-remainder eşitliğinin 0'dan 1'e integralini alın. @eq:elem-arctan-integral ve $\int_0^1 t^{2k}\,dt = 1/(2k + 1)$ ile,
$$ \frac\pi4 = S_n + (-1)^n \int_0^1 \frac{t^{2n}}{1 + t^2}\,dt . $$
$[0, 1]$ üzerinde integrand 0 ile $t^{2n}$ arasındadır. Bu yüzden @thm:integral-properties ile integral, 0 ile $\int_0^1 t^{2n}\,dt = 1/(2n + 1)$ arasındadır. Bu değer $n \to \infty$ iken 0'a yakınsar.
:::

::: lean prop:leibniz-pi
:::

Seri, hesaplama için pek işe yaramaz. $n$ terimden sonraki hatası $\pi/4$ için yaklaşık $1/(4n)$, yani $\pi$ için yaklaşık $1/n$'dir. $\pi$'nin her yeni basamağı on katı kadar terime mal olur. @fig:elem-leibniz-partial-sums bu yavaş zikzakı gösteriyor. $4 S_n$ sayıları şunlardır:

| $n$ | 1 | 2 | 3 | 4 | 10 | 100 | 1000 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $4 S_n$ | 4 | 2.66667 | 3.46667 | 2.89524 | 3.04184 | 3.13159 | 3.14059 |
| $\pi - 4 S_n$ | $-0.858$ | $0.475$ | $-0.325$ | $0.246$ | $0.0998$ | $0.0100$ | $0.00100$ |

::: figure fig:elem-leibniz-partial-sums {fig=n1-leibniz-partial-sums width=0.8}
$n = 1, \dots, 30$ için $4 S_n$ sayıları (noktalar). Sayılar sırayla $\pi$'nin (kesikli çizgi) üstünde ve altında kalır, @prop:leibniz-pi içindeki $\pi \pm 4/(2n + 1)$ eğrilerinin arasındadır ve aradaki fark $1/n$ gibi küçülür.
:::

Aynı integralde 1 yerine $x$ alınırsa $|x| \le 1$ için $\arctan x = x - x^3/3 + x^5/5 - \cdots$ bulunur ve küçük $x$ için bu seri hızlı yakınsar. $\tan$ için bir toplam formülü olduğundan $\pi/4$, küçük sayıların arktanjantlarının toplamıdır. Örneğin @exr:elem-tan-addition ile $\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$ olur. @alg:machin içindeki Machin formülü $\pi/4 = 4 \arctan \tfrac15 - \arctan \tfrac1{239}$, her terimde birden fazla basamak kazandırır.

::: check chk:elem-tan
1. $x > 0$ için $\arctan(1/x)$ fonksiyonunun türevini bulun ve sonucu $\arctan(1/x) = \pi/2 - \arctan x$ eşitliğiyle açıklayın.
2. $\pi/4$ için hatanın $10^{-4}$'ten küçük olması için @prop:leibniz-pi gereğince Leibniz serisinin kaç terimi gerekir?
3. $\arctan \tfrac12 \approx \tfrac12 - \tfrac1{24} + \tfrac1{160}$ değerini hesaplayın ve hatayı sınırlayın.
:::
