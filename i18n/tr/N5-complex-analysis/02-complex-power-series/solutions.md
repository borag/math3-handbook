---
title: Çözümler
source: content/N5-complex-analysis/02-complex-power-series/solutions.md
source_hash: "088d53ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cps-series
1. Evet, çünkü $|(1 + i)/2| = 1/\sqrt2 < 1$. Toplam $1/(1 - (1 + i)/2) = 1 + i$ olur.
2. $|z| \le 1$ için terimler $|z^n/(n^3 + |z|)| \le 1/n^3$ eşitsizliğini sağlar ve $\sum 1/n^3$ yakınsar. M-testi uygulanır.
3. $|z| \le r$ üzerinde terimler en fazla $M_n = (2r)^n$ olur ve $\sum M_n$ ancak ve ancak $r < 1/2$ ise yakınsar. Yani M-testi, $r < 1/2$ olan disklerde işe yarar.
:::

::: answer chk:cps-disc
1. Burada $|a_n|^{1/n} = 5/(n^2 + 1)^{1/n} \to 5$ olur, yani yarıçap $1/5$'tir.
2. $w = z^2$ alınca seri $|w| < 2$ için yakınsar, $|w| > 2$ için ıraksar. Yani yarıçap $\sqrt2$'dir.
3. Evet, @ex:cps-boundary gereğince, çünkü $-i \ne 1$.
:::

::: answer chk:cps-holomorphic
1. @thm:cps-holomorphic ile $\sum z^n = 1/(1 - z)$ ifadesinin türevini alın: toplam $1/(1 - z)^2$ olur.
2. Terim terim iki kez türev almak $f''(z) = \sum_{n \ge 1} z^{2n-2}/(2n - 2)! = \sum_{m \ge 0} z^{2m}/(2m)! = f(z)$ verir.
3. @prop:cps-coefficients gereğince $a_5 = f^{(5)}(0)/5!$ olur, dolayısıyla $f^{(5)}(0) = 5! \cdot 2^{-5} = 120/32$.
:::

::: answer chk:cps-exponential
1. $e^2 (\cos \frac{\pi}{3} + i \sin \frac{\pi}{3}) = 3.695 + 6.399 i$.
2. $e^x = 2$ ve $e^{iy} = -1$ olmalıdır, dolayısıyla $k$ tam sayı olmak üzere $z = \ln 2 + i(2k + 1)\pi$ olur.
3. $\operatorname{Im} z \ge 0$ olduğunda $|e^{iz}| = e^{\operatorname{Re}(iz)} = e^{-\operatorname{Im} z} \le 1$ olur.
:::

::: answer chk:cps-trigonometric
1. $\cos i = (e^{-1} + e)/2 = \cosh 1 = 1.543$. @eq:cps-addition gereğince $\sin(\pi/2 + i) = \cos i = 1.543$.
2. Katsayılar gerçektir ve eşlenik alma sürekli bir işlemdir.
3. $w = e^{iz}$ alınca $w + 1/w = 6$ olur, dolayısıyla $w = 3 \pm 2\sqrt2$ ve $z = 2\pi k \pm 1.763 i$.
:::

::: answer chk:cps-logarithm
1. $\operatorname{Log}(-3i) = \ln 3 - i\pi/2 = 1.099 - 1.571 i$ ve $\operatorname{Log}(\sqrt3 + i) = \ln 2 + i\pi/6 = 0.693 + 0.524 i$.
2. @eq:cps-all-logs gereğince, $k$ tam sayı olmak üzere $w = \frac12 \ln 2 + i(\pi/4 + 2\pi k)$ olur.
3. Argümanı $(\pi/2, 5\pi/2)$ aralığında alan $\ln|z| + i \arg_{\pi/2} z$ dalı, $-1$'de $i\pi$ değerini alır.
:::

::: answer chk:cps-powers
1. $2^i = e^{i \ln 2} = 0.769 + 0.639 i$. $1^{1/4}$ ifadesinin değerleri $1$, $i$, $-1$ ve $-i$'dir.
2. $|z^a| = e^{\operatorname{Re}(a \operatorname{Log} z)}$ ve $\operatorname{Re}(a \operatorname{Log} z) = \operatorname{Re} a \ln|z| - \operatorname{Im} a \operatorname{Arg} z$.
3. $\binom{i}{0} = 1$, $\binom{i}{1} = i$ ve $\binom{i}{2} = i(i - 1)/2 = -(1 + i)/2$. Yani $(1 + z)^i = 1 + iz - \frac{1 + i}{2} z^2 + \cdots$.
:::

::: answer chk:cps-analytic
1. $\frac{1}{1 - z} = \sum_{k \ge 0} \frac{(z - i)^k}{(1 - i)^{k+1}}$ olur ve yarıçap $|1 - i| = \sqrt2$'dir.
2. $b_k = \sum_{n \ge k} \binom{n}{k} \frac{b^{n-k}}{n!} = \frac{1}{k!} \sum_{n \ge k} \frac{b^{n-k}}{(n - k)!} = \frac{e^b}{k!}$, dolayısıyla her $z$ için $e^z = e^b \sum_k (z - b)^k/k!$ olur.
3. Evet, @prop:cps-analytic-operations gereğince, çünkü $1 + z^2$ yalnızca $\pm i$ sıfırlarına sahip bir polinomdur.
:::

## Alıştırmalar

::: solution exr:cps-radii
1. $|a_n|^{1/n} = \sqrt2 / n^{1/n} \to \sqrt2$, yani yarıçap $1/\sqrt2$'dir.
2. $|a_n/a_{n+1}| = (n + 1)^{n+1} n! / ((n + 1)! \, n^n) = (1 + 1/n)^n \to e$, yani yarıçap $e$'dir (@prop:ps-ratio-radius).
3. $z^{3n}$ katsayısı $2^n$'dir, diğer katsayılar $0$'dır. Dolayısıyla $\limsup |a_m|^{1/m} = \lim 2^{n/(3n)} = 2^{1/3}$ ve yarıçap $2^{-1/3}$'tür.
4. $2^n - 1 \le |2^n + i^n| \le 2^n + 1$ olduğundan $|a_n|^{1/n} \to 1/2$ ve yarıçap $2$'dir.
:::

::: solution exr:cps-values
1. $e^{-1 + 3\pi i/4} = e^{-1}(-1 + i)/\sqrt2 = -0.260 + 0.260 i$. @thm:cps-exp-add gereğince $e^{i\pi/2} e^{-i\pi/6} = e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i = 0.500 + 0.866 i$.
2. $\sin i = (e^{-1} - e)/(2i) = i \sinh 1 = 1.175 i$. $\cos(\pi + i) = -\cos i = -\cosh 1 = -1.543$. $\sin(\frac{\pi}{2} + i \ln 2) = \cos(i \ln 2) = \cosh(\ln 2) = (2 + \frac12)/2 = 1.250$.
3. $\operatorname{Log}(1 - i) = \frac12 \ln 2 - i\pi/4 = 0.347 - 0.785 i$. $\operatorname{Log}(-3 - 4i) = \ln 5 + i(\arctan \frac43 - \pi) = 1.609 - 2.214 i$.
:::

::: solution exr:cps-all-values
1. $i^i$ değerleri $e^{i \cdot i(\pi/2 + 2\pi k)} = e^{-\pi/2 - 2\pi k}$ olur ve hepsi gerçek ve pozitiftir.
2. Değerler $k = 0, 1, 2$ için $e^{\frac13 (i\pi + 2\pi i k)}$ olur: esas değer $e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i$, sonra $e^{i\pi} = -1$ ve $e^{5i\pi/3} = \frac12 - \frac{\sqrt3}{2} i$.
3. $1 + i$ sayısının logaritmaları $\frac12 \ln 2 + i(\pi/4 + 2\pi k)$ olur. $1 + i$ ile çarpmak gerçek kısım için $\frac12 \ln 2 - \pi/4 - 2\pi k$, sanal kısım için $\frac12 \ln 2 + \pi/4 + 2\pi k$ verir. Böylece değerler $\sqrt2 \, e^{-\pi/4 - 2\pi k} e^{i(\frac12 \ln 2 + \pi/4)}$ olur ve hepsi tek bir ışın üzerindedir. Esas değer ($k = 0$) $0.274 + 0.584 i$'dir.
:::

::: solution exr:cps-modulus-exp
1. $z = x + iy$ ile @prop:cps-euler-formula, $e^z = e^x(\cos y + i \sin y)$ verir. Dolayısıyla $|e^z| = e^x$ ve $\overline{e^z} = e^x (\cos y - i \sin y) = e^{x - iy} = e^{\bar z}$.
2. $\operatorname{Re} z \le |z|$ ve gerçek üstel fonksiyon artan olduğundan $|e^z| = e^{\operatorname{Re} z} \le e^{|z|}$ olur. Eşitlik ancak ve ancak $\operatorname{Re} z = |z|$ ise, yani $z$ gerçek ve $z \ge 0$ ise sağlanır.
3. Ancak ve ancak $\operatorname{Im} z < 0$ ise $|e^{iz}| = e^{-\operatorname{Im} z} > 1$ olur. Sonra $|e^{z^2}| = e^{x^2 - y^2}$ olur ve bu, ancak ve ancak $|x| = |y|$ ise, yani iki köşegen üzerinde $1$'dir.
:::

::: solution exr:cps-cos-zeros
1. @eq:cps-addition gereğince $\cos z = \sin(\frac{\pi}{2} - z)$. @prop:cps-trig-zeros gereğince $\sin$ fonksiyonunun sıfırları $k\pi$ sayılarıdır, dolayısıyla ancak ve ancak $\frac{\pi}{2} - z = k\pi$, yani $k \to -k$ değişiminden sonra $z = \frac{\pi}{2} + k\pi$ ise $\cos z = 0$ olur.
2. @eq:cps-addition gereğince $\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$. Dolayısıyla $|\cos(x + iy)|^2 = \cos^2 x \cosh^2 y + \sin^2 x \sinh^2 y = \cos^2 x (1 + \sinh^2 y) + \sin^2 x \sinh^2 y = \cos^2 x + \sinh^2 y$.
3. $w = e^{iz}$ ile denklem $w + 1/w = -4$ olur, dolayısıyla $w = -2 \pm \sqrt3$. İki değer de negatiftir ve $\operatorname{Log} w = \ln(2 \mp \sqrt3) + i\pi$. $\ln(2 - \sqrt3) = -\ln(2 + \sqrt3)$ olduğundan çözümler $z = \pi + 2\pi k \pm i \ln(2 + \sqrt3) = \pi + 2\pi k \pm 1.317 i$ olur.
:::

::: solution exr:cps-log-series
1. Katsayıların modülü $1/n$'dir ve $n^{1/n} \to 1$, yani yarıçap $1$'dir. Terimler $-(-z)^n/n$ biçimindedir. @ex:cps-boundary gereğince $\sum w^n/n$ serisi $|w| = 1$, $w \ne 1$ için yakınsar, dolayısıyla seri $|z| = 1$, $z \ne -1$ için yakınsar. $z = -1$ noktasında seri $-\sum 1/n$ olur ve ıraksar.
2. @prop:cps-log-series gereğince $\operatorname{Log}(1 + z) - \operatorname{Log}(1 - z) = \sum (-1)^{n-1} z^n/n + \sum z^n/n = 2 \sum_k z^{2k+1}/(2k + 1)$. $1 \pm z$ sayılarının gerçek kısmı pozitiftir, dolayısıyla esas argümanları $(-\pi/2, \pi/2)$ aralığındadır. İki logaritmanın farkı $(1 + z)/(1 - z)$ sayısının bir logaritmasıdır ve sanal kısmı $(-\pi, \pi)$ aralığındadır, dolayısıyla esas logaritmadır.
3. $z = 1/3$ için $(1 + z)/(1 - z) = 2$ olur, dolayısıyla $\ln 2 = 2 \sum_k 3^{-(2k+1)}/(2k + 1)$. Beş terim $0.6931460$ verir, hata $1.1 \times 10^{-6}$'dır. Altı terim $0.6931471$ verir, hata $1.1 \times 10^{-7}$'dir ve bu altı ondalığı sabitler: $\ln 2 = 0.693147$.
:::

::: solution exr:cps-pythagoras
1. @thm:cauchy-product gereğince $\cos^2 z$ içindeki $z^{2m}$ katsayısı şudur:
$$ \sum_{k + l = m} \frac{(-1)^{k+l}}{(2k)! \, (2l)!} = \frac{(-1)^m}{(2m)!} \sum_{k} \binom{2m}{2k} , $$
ve $\sin^2 z$ içindeki katsayı şudur:
$$ \sum_{k + l = m - 1} \frac{(-1)^{k+l}}{(2k + 1)! \, (2l + 1)!} = \frac{(-1)^{m-1}}{(2m)!} \sum_{k} \binom{2m}{2k + 1} . $$
İkisinin toplamı, iddia edildiği gibi, $\frac{(-1)^m}{(2m)!} \sum_j (-1)^j \binom{2m}{j}$ olur. İki karenin de derecesi tek sayı olan katsayıları $0$'dır.
2. $\sum_j (-1)^j \binom{2m}{j} = (1 - 1)^{2m}$ toplamı $m \ge 1$ için $0$'dır. Sabit terim $1$'dir, dolayısıyla katsayıların tekliği gereğince $\cos^2 z + \sin^2 z = 1$.
3. @eq:cps-sin-cos-exp gereğince şunu buluruz:
$$ \cos^2 z + \sin^2 z = \frac{e^{2iz} + 2 + e^{-2iz}}{4} - \frac{e^{2iz} - 2 + e^{-2iz}}{4} = 1 . $$
:::

::: solution exr:cps-sqrt-continuity
1. Yarıklı düzlemde $\sqrt z = e^{\frac12 \operatorname{Log} z}$ süreklidir, çünkü orada $\operatorname{Log}$ süreklidir. $0$ noktasında $|\sqrt z - \sqrt 0| = \sqrt{|z|} \to 0$ olur.
2. $r > 0$ olsun. O zaman $\sqrt{-r} = i\sqrt r$. $z_n = -r - i/n$ noktaları $-r$'ye yakınsar ve $\operatorname{Arg} z_n \to -\pi$ olur, dolayısıyla $\sqrt{z_n} = \sqrt{|z_n|} \, e^{i \operatorname{Arg}(z_n)/2} \to -i \sqrt r \ne \sqrt{-r}$.
3. Yarıklı düzlemdeki $h$ için $h \to 0$ iken $|(\sqrt h - \sqrt 0)/h| = 1/\sqrt{|h|} \to \infty$ olur. Yani fark bölümünün limiti yoktur.
:::

::: solution exr:cps-exp-compute
`examples/N5/series` paketi şu değerleri verir. Bağıl hata, Go'nun `cmplx.Exp` kütüphane fonksiyonuna göre ölçülmüştür.

| $z$ | yarılama | terim | sınır | hata |
| --- | --- | --- | --- | --- |
| $10i$ | 5 | 13 | $4.2 \times 10^{-13}$ | $3.0 \times 10^{-15}$ |
| $100i$ | 8 | 14 | $3.6 \times 10^{-12}$ | $1.1 \times 10^{-14}$ |
| $1000i$ | 11 | 15 | $3.0 \times 10^{-11}$ | $1.1 \times 10^{-13}$ |
| $20 + 20i$ | 6 | 14 | $8.9 \times 10^{-13}$ | $6.4 \times 10^{-15}$ |
| $-30$ | 6 | 14 | $8.9 \times 10^{-13}$ | $9.4 \times 10^{-16}$ |

1. Sınır her durumda geçerlidir ve gerçek hatanın yaklaşık $100$ katıdır. $1000i$ için değer $0.562379076290622 + 0.826879540531934 i$'dir.
2. Düz seri, $z = 30i$ için $0.154354 - 0.988034 i$ verir ve bağıl hata $10^{-4}$'tür. $z = 100i$ için $1.2 \times 10^{26}$, $z = -30$ için $6.1 \times 10^{-6}$ verir; oysa gerçek değerlerin modülü $1$ ve $9.36 \times 10^{-14}$'tür. En büyük terim yaklaşık $e^{|z|}/\sqrt{2\pi |z|}$ büyüklüğündedir ve büyüklüğünün $2^{-53}$ katı olan yuvarlama hatası yok olmaz.
3. Döngü, $|z|/2^k \le 1/2$ olan ilk $k$ değerinde durur, dolayısıyla $|z| > 1/2$ için $2|z| \le 2^k < 4|z|$ olur. Her kare alma bağıl hatayı ikiye katlar, çünkü $(1 + \varepsilon)^2 \approx 1 + 2\varepsilon$. Böylece toplamın bağıl hatası yaklaşık $2^k$ ile çarpılır ve bu çarpan $2|z|$ ile $4|z|$ arasındadır. Hiçbir yöntem bundan çok daha iyisini yapamaz: $z$'yi $\delta$ bağıl hatasıyla yuvarlamak $e^z$'yi $|z| \delta$ bağıl miktarı kadar değiştirir.
:::

::: solution exr:cps-lean
`Function.Periodic.int_mul` lemması, bir $c$ periyodunu, bir $n$ tam sayısı için $n c$ periyoduna dönüştürür.

```lean
import Mathlib

example : Function.Periodic Complex.exp (2 * Real.pi * Complex.I) :=
  Complex.exp_periodic

example (n : ℤ) (z : ℂ) :
    Complex.exp (z + n * (2 * Real.pi * Complex.I)) = Complex.exp z :=
  (Complex.exp_periodic.int_mul n) z

example (z : ℂ) : Complex.exp z = 1 ↔ ∃ n : ℤ, z = n * (2 * Real.pi * Complex.I) :=
  Complex.exp_eq_one_iff

#check @Complex.log_exp
```

`Complex.exp_eq_one_iff` önermesi, @thm:cps-exp-periodic teoreminin ikinci iddiasıdır. `Complex.log_exp` lemması, $-\pi < \operatorname{Im} x \le \pi$ olduğunda, yani @prop:cps-exp-strip içindeki şerit üzerinde, $\log(e^x) = x$ olduğunu söyler.
:::

::: solution exr:cps-holomorphic-recentering
1. $|h| \le \rho/2$ olsun. O zaman $|f(b + h) - b_0 - b_1 h| = \left| \sum_{k \ge 2} b_k h^k \right| \le C |h|^2$ olur, burada $C = \sum_{k \ge 2} |b_k| (\rho/2)^{k-2}$. Bu toplam sonludur, çünkü $b$ çevresindeki seri, $\rho/2 < \rho$ uzaklığında mutlak yakınsaktır.
2. $0 < |h| \le \rho/2$ için madde 1, $\left| \frac{f(b + h) - f(b)}{h} - b_1 \right| \le C|h|$ verir ve bu $0$'a yakınsar. Yani $f'(b) = b_1$.
3. @eq:cps-recentering formülü $k = 1$ ile $b_1 = \sum_n n a_n (b - c)^{n-1}$ verir. Madde 2 ile birlikte bu, $z = b$ noktasında @eq:cps-derived olur. İspat yalnızca çift seriyi kullanır, @thm:cps-holomorphic teoremini kullanmaz.
:::

::: solution exr:cps-periods-subgroup
1. $w \in P$ ise $z = 0$ alın: o zaman $e^w = 1$. Tersine, @thm:cps-exp-add gereğince $e^w = 1$ olması $e^{z + w} = e^z e^w = e^z$ verir. $e^{w_1} = e^{w_2} = 1$ ise $e^{w_1 + w_2} = 1$ ve $e^{-w_1} = 1/e^{w_1} = 1$ olur, dolayısıyla $P$ bir alt gruptur.
2. $|w| \le 1/2$ için şu eşitsizlik geçerlidir:
$$ |e^w - 1 - w| \le \sum_{n \ge 2} \frac{|w|^n}{n!} \le |w| \sum_{n \ge 2} \frac{2^{1-n}}{n!} = 2|w| (e^{1/2} - \tfrac32) \le 0.3 |w| , $$
dolayısıyla $|e^w - 1| \ge 0.7 |w| \ge |w|/2$. Yani $0 < |w| \le 1/2$ için $e^w \ne 1$.
3. $e^w = 1$ olması $e^{\operatorname{Re} w} = |e^w| = 1$ verir, dolayısıyla $\operatorname{Re} w = 0$. $G \subseteq i\mathbb{R}$ böyle bir alt grup ve $G \ne \{0\}$ olsun; $t$, $is \in G$ olan $s > 0$ sayılarının infimumu olsun. O zaman $t \ge 1/2$. $t$ sayısı $G$'de olmasaydı, $t < s_1 < s_2 < t + 1/2$ olacak biçimde $is_1, is_2 \in G$ bulunurdu ve $i(s_2 - s_1) \in G$, $D(0, 1/2)$ içinde $0$'dan farklı bir nokta olurdu. Dolayısıyla $it \in G$. $is \in G$ için $s = mt + r$ yazın, burada $m \in \mathbb{Z}$ ve $0 \le r < t$. O zaman $ir = is - m \cdot it \in G$ olur, dolayısıyla $t$ seçimi gereğince $r = 0$. Böylece $G = it\mathbb{Z}$. $G = P$ için @prop:cps-euler-formula, ancak ve ancak $\cos s = 1$ ve $\sin s = 0$ ise $e^{is} = 1$ olduğunu verir. Bunu sağlayan en küçük $s > 0$ sayısı $2\pi$'dir (@prop:elem-periodic), dolayısıyla $t = 2\pi$.
:::

::: solution exr:cps-no-sqrt
1. $h$, sürekli fonksiyonların çarpımı olarak süreklidir ve $h(t)^2 = g(e^{it})^2 e^{-it} = e^{it} e^{-it} = 1$ olur, dolayısıyla $h(t) = \pm 1$.
2. $[0, 2\pi]$ bağlantılıdır ve $h$, $\{1, -1\}$ kümesinde değer alan sürekli bir fonksiyondur, dolayısıyla $h$ sabittir (@prop:mcon-constant). Ama $h(2\pi) = g(1) e^{-i\pi} = -g(1) = -h(0)$ ve $h(0) \ne 0$. Bu bir çelişkidir.
3. $L$ logaritmanın bir dalı ise $e^{L/2}$ süreklidir ve $(e^{L/2})^2 = e^{L} = z$ olur. Birim çemberi içeren bir açık kümede bir dal, çember üzerinde sürekli bir karekök verirdi ve madde 2 bunu dışlar.
:::

::: solution exr:cps-recentering-radius
1. $|z - b| < |1 - b|$ için $\frac{1}{1 - z} = \frac{1}{(1 - b) - (z - b)} = \sum_{k \ge 0} \frac{(z - b)^k}{(1 - b)^{k+1}}$ olur ve kök testi gereğince yarıçap $|1 - b|$'dir. $|1 - b| \ge 1 - |b|$ olduğundan ve eşitlik ancak ve ancak $b$ negatif olmayan bir gerçek sayı ise sağlandığından, vaat edilen yarıçap ancak ve ancak $b \in [0, 1)$ ise gerçek yarıçapa eşittir.
2. Katsayıları $0$ ve $1$ olduğundan serinin yarıçapı $1$'dir. $n \ge m$ için $\eta^{2^n} = 1$ olur, dolayısıyla $f(t\eta) = \sum_{n < m} (t\eta)^{2^n} + \sum_{n \ge m} t^{2^n}$. İlk toplam $m$ ile sınırlıdır, ikincisi $t \to 1$ iken sonsuza ıraksar. Şimdi $g$, $f$ serisinin $b = r\eta$ çevresindeki toplamı olsun ve yarıçapının $\rho > 1 - r$ olduğunu varsayın. @thm:cps-recentering gereğince $|z - b| < 1 - r$ üzerinde $g = f$ olur ve bu küme, $r \le t < 1$ için $t\eta$ noktalarını içerir. $\eta$ noktası $|z - b| < \rho$ diskindedir, dolayısıyla $f(t\eta) = g(t\eta) \to g(\eta)$ olur ve bu bir çelişkidir.
3. @ex:cps-log-analytic içindeki $F$ serisinin katsayıları $(-1)^{n-1}/(n c^n)$'dir, dolayısıyla yarıçapı $|c|$'dir. $\operatorname{Re} c < 0$ olduğunda $c$'den kesime uzaklık $|\operatorname{Im} c| < |c|$ olur ve $F$ diski kesimi keser. $F$ toplamı süreklidir, oysa $\operatorname{Log}$ kesimi geçerken sıçrar, dolayısıyla kesimin öbür yanında $F \ne \operatorname{Log}$. Orada $F$, $\operatorname{Log} + 2\pi i$ dalıdır; $c = -1 + \frac{i}{10}$ ve $z = -1 - \frac{i}{10}$ için $0.005 + 3.241 i$ verir.
:::

::: solution exr:cps-fejer
1. $W_k = \sum_{j=1}^{k} w^j$ olsun, böylece $|W_k| = |w(1 - w^k)/(1 - w)| \le 2/|1 - w|$. Kısmi toplama formülü şunu verir:
$$ \sum_{k=1}^{p} \frac{w^k}{k} = \frac{W_p}{p} + \sum_{k=1}^{p-1} W_k \left( \frac1k - \frac{1}{k + 1} \right) , $$
dolayısıyla modül en fazla $\frac{2}{|1 - w|} \left( \frac1p + 1 - \frac1p \right) = \frac{2}{|1 - w|}$ olur.
2. $V_n(w) = \sum_{k=1}^{n} w^k/k - \sum_{k=1}^{n} w^{n+k}/k$. $p \le n$ için kısmi toplam $\sum_{k \le p} w^k/k$ olur ve madde 1 gereğince modülü en fazla $\min(H_n, 2/|1 - w|)$'dir. $1 \le q \le n$ için $p = n + q$ alınırsa kısmi toplam $L_n(w) - w^n \sum_{k \le q} w^k/k$ olur ve modülü en fazla $\min(2H_n, 4/|1 - w|)$'dir.
3. Her katsayının modülü en fazla $\varepsilon_j/k \le 1$ olur, dolayısıyla yarıçap en az $1$'dir. $z^{m_j + 1}$ katsayısı $\varepsilon_j e^{-i\alpha_j}$'dir, modülü $1/j^2$'dir ve $(1/j^2)^{1/(m_j + 1)} \to 1$. Yani yarıçap $1$'dir. $|z| = 1$ ve $w_j = z e^{-i\alpha_j}$ olsun. Madde 2 gereğince bir kısmi toplamın tam ya da kısmi her $j$ bloğunun modülü en fazla $4\varepsilon_j/|1 - w_j|$'dir. Dolayısıyla Cauchy ölçütü gereğince $\sum_j \varepsilon_j/|1 - w_j| < \infty$ ise seri yakınsar. $z \ne 1$ için $|1 - w_j| = |e^{i\alpha_j} - z| \to |1 - z| > 0$ olur, dolayısıyla büyük $j$ için terimler en fazla bir sabit çarpı $1/j^2$ kadardır. $z = 1$ için $|1 - w_j| = 2\sin(\alpha_j/2) \ge 2\alpha_j/\pi$ olur, çünkü $[0, \pi/2]$ üzerinde $\sin x \ge 2x/\pi$. O zaman $\varepsilon_j/|1 - w_j| \le \frac{\pi}{2} j^{-3/2}$ olur ve bu terimler de toplanabilirdir.
4. $z = e^{i\alpha_j}$ noktasında $w_j = 1$ olur. Serinin derecesi $m_j + 1$'den $m_j + n_j$'ye kadar olan terimlerinin toplamı $\varepsilon_j H_{n_j} \ge \varepsilon_j \ln n_j \ge \varepsilon_j j^2 = 1$ eder. Yani kısmi toplamlar çember üzerinde düzgün Cauchy değildir.
:::

::: solution exr:cps-exp-unique
1. $h(z) = f(z) e^{-z}$ olsun. O zaman $\mathbb{C}$ üzerinde $h' = f' e^{-z} - f e^{-z} = 0$ olur, dolayısıyla @thm:hol-zero-derivative gereğince $h$ sabittir ve $h(0) = 1$. Böylece $e^z e^{-z} = 1$ kullanılarak $f(z) = e^z$ bulunur.
2. $(n + 1)! \, j! \le (n + 1 + j)!$ olduğundan şunu elde ederiz:
$$ \left| \sum_{k > n} \frac{z^k}{k!} \right| \le \frac{|z|^{n+1}}{(n + 1)!} \sum_{j \ge 0} \frac{(n + 1)! \, |z|^j}{(n + 1 + j)!} \le \frac{|z|^{n+1}}{(n + 1)!} e^{|z|} . $$
3. Madde 2, $|z| \le 1$ üzerinde $C = e/(n + 1)!$ ile $p_n$ için sınırı verir. $p$ böyle bir başka polinom olsun ve $q = p - p_n = \sum_{k \le n} q_k z^k$ alın. O zaman küçük $|z|$ için $|q(z)| \le C' |z|^{n+1}$ olur. $q \ne 0$ ise $q_k$ onun sıfırdan farklı ilk katsayısı olsun. O zaman $z \to 0$ iken $|q(z)|/|z|^k \to |q_k| > 0$ olur, ama aynı zamanda $|q(z)|/|z|^k \le C' |z|^{n+1-k} \to 0$. Yani $q = 0$.
4. $g(0) = g(0)^2$, dolayısıyla $g(0)$ sayısı $0$ ya da $1$'dir. $g(0) = 0$ ise her $z$ için $g(z) = g(z) g(0) = 0$ olur ve bu dışlanmıştır. Yani $g(0) = 1$ ve
$$ \frac{g(z + h) - g(z)}{h} = g(z) \frac{g(h) - g(0)}{h} \to a \, g(z) . $$
Dolayısıyla $g' = a g$. Madde 1'deki gibi, $g(z) e^{-az}$ fonksiyonunun türevi $0$'dır ve $0$'daki değeri $1$'dir, dolayısıyla $g(z) = e^{az}$.
:::
