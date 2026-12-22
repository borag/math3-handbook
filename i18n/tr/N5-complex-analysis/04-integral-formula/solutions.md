---
title: Çözümler
source: content/N5-complex-analysis/04-integral-formula/solutions.md
source_hash: "2758ec5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cif-formula
1. $\pi$ noktası $|\zeta| = 3$ çemberinin içinde olduğu için ilk integral $2\pi i \cos \pi = -2\pi i$ eder. $4$ noktası dışarıda olduğu için ikinci integral $0$'dır.
2. $z^2$ fonksiyonu birim çember üzerinde aynı değerleri alır. @eq:cif-formula gereğince çemberin içindeki değerler yalnızca çember üzerindeki değerlere bağlıdır, bu yüzden $|z| < 1$ için $f(z) = z^2$ olur. Yani $f(0) = 0$ ve $f(1/2) = 1/4$.
3. $z = e^{it}$ için $\cos z = \cos(\cos t) \cosh(\sin t) - i \sin(\cos t) \sinh(\sin t)$. @prop:cif-mean-value gereğince $\cos z$ fonksiyonunun birim çember üzerindeki ortalaması $\cos 0 = 1$ olur. Gerçek kısımları alın.
:::

::: answer chk:cif-taylor
1. Kutuplar $1$ ve $2$'dir. $0$ çevresinde yarıçap $1$'dir. $3i$ çevresinde $|3i - 1| = \sqrt{10}$'dur. $1.5$ çevresinde $0.5$'tir.
2. $n = 4$ ile @eq:cif-derivatives gereğince integral $2\pi i \cos^{(4)}(0)/4! = \pi i/12$ olur.
3. $D(0, r)$ üzerinde holomorf bir fonksiyonun @cor:cif-smooth gereğince her mertebeden türevi vardır ve $(-r, r)$ üzerinde karmaşık türevleri eksen boyunca alınan gerçek türevlerdir. $|x|^3$ fonksiyonunun üçüncü türevi $x > 0$ için $6$, $x < 0$ için $-6$'dır, bu yüzden $0$'da üçüncü türevi yoktur.
:::

::: answer chk:cif-liouville
1. $M = 5$ ve $r = 2$ ile @eq:cif-estimates şunu verir: $|f'(0)| \le 5/2$, $|f''(0)| \le 2 \cdot 5/4 = 5/2$ ve $|f^{(10)}(0)| \le 10! \cdot 5/2^{10} = 17718.75$.
2. @prop:cif-polynomial-growth gereğince $f$, derecesi en çok $2$ olan bir polinomdur. Kestirimler ayrıca $|a_2| \le 1$ ve $|a_0| \le 3$ verir. Örnekler: $f(z) = z^2$ ve $f(z) = 1 + z^2$.
3. $f$'nin sıfırı olmadığı için $1/f$ tam fonksiyondur ve $|1/f| \le 1$. @thm:cif-liouville gereğince sabittir, dolayısıyla $f$ de sabittir.
:::

::: answer chk:cif-morera
1. $\mathbb{D}$ içindeki kompakt bir $K$ kümesinde bir $\rho < 1$ için $|z| \le \rho$ olur, bu yüzden $K$ üzerinde düzgün olarak $|z^n| \le \rho^n \to 0$. $\mathbb{D}$ üzerindeki limit $0$'dır. $\bar{\mathbb{D}}$ üzerinde dizi $z = -1$ noktasında yakınsamaz bile.
2. $\bar{\mathbb{D}}$ üzerinde terimler en çok $1/n^2$'dir, bu yüzden seri orada @prop:cps-m-test gereğince düzgün yakınsar. @thm:cif-weierstrass gereğince toplam $\mathbb{D}$ üzerinde holomorftur ve @cor:cif-series gereğince türevi $\sum_{n \ge 1} z^{n - 1}/n$ olur.
3. Teorem, $\mathbb{C}$ içindeki bir açık kümede holomorf fonksiyonlar hakkındadır. $\sum 2^{-n} \cos(4^n z)$ serisi, $\operatorname{Im} z \ne 0$ olan her $z$ için ıraksar, çünkü $|\cos(4^n z)|$ yaklaşık $e^{4^n |\operatorname{Im} z|}/2$ gibi büyür. $\mathbb{R}$ üzerinde düzgün yakınsaklık türev hakkında bir şey söylemez ve bu $f$'nin hiçbir noktada türevi yoktur.
:::

::: answer chk:cif-zeros
1. Mertebeler $3$, $3$ ve $4$'tür; bunlar sırasıyla $z^2 (e^z - 1) = z^3 + \dots$, $\sin z - z = -z^3/6 + \dots$ ve $\cos(z^2) - 1 = -z^4/2 + \dots$ açılımlarından gelir.
2. Hayır. $n$ çift iken $1/n$ noktalarında $f(1/n) = 1/n$ olur, bu yüzden @thm:cif-identity gereğince $f(z) = z$ olur. Ama o zaman $f(1/3) = 1/3 \ne -1/3$.
3. $f$ ve $z^3$ fonksiyonları, $\mathbb{C}$ bölgesinde yığılma noktaları olan $[0, 1]$ kümesi üzerinde aynıdır. Bu yüzden $f(z) = z^3$ ve $f(i) = -i$ olur.
:::

::: answer chk:cif-maximum
1. $|e^{x + iy}| = e^x$ olduğundan en büyük değer $e$'dir ve sağ kenarın her $1 + iy$ noktasında alınır.
2. @cor:cif-maximum-boundary gereğince $\bar{\mathbb{D}}$ üzerinde $|f| \le 1$. Böylece $|f|$ iç nokta olan $0$'da maksimuma ulaşır ve @thm:cif-maximum-modulus gereğince $f$ sabittir; değeri $f(0) = 1$'dir.
3. $f(z) = z$ alın. Modülünün minimumu $0$'da $0$'dır. Sonuç, $f$'nin sıfırının olmamasını ister, oysa $f(0) = 0$.
:::

::: answer chk:cif-general
1. Hayır. $1$ noktası $U$'nun dışındadır ve $n(\Gamma', 1) = 1 - 0 = 1$. $U$ üzerinde holomorf olan $f(z) = 1/(z - 1)$ için $\oint_{\Gamma'} f = 2\pi i - 0 \ne 0$.
2. $U = \mathbb{C} \setminus \{0\}$ ve $\Gamma = C(0, 5) - C(0, 1)$ alın. $U$'nun dışındaki tek nokta $0$'dır ve $n(\Gamma, 0) = 1 - 1 = 0$. Böylece $\oint_\Gamma f = 0$ olur, iddia budur.
3. 2\. adımda, $U \cup V = \mathbb{C}$ elde etmek için. Bu olmadan $\varphi$ bütün düzlemde tanımlı olmaz ve Liouville teoremi uygulanamaz.
:::

::: answer chk:cif-computing
1. Noktalar $1$ ve $-1$'dir ve ikisinde de $f = 1$. Böylece $\tilde a_0 = (1 + 1)/2 = 1$ ve $\tilde a_1 = (1 - 1)/2 = 0$. Gerçek $a_0$ değeri $0$'dır: @eq:cif-aliasing eşitliğinin $j = 1$ için söylediği gibi $a_2 = 1$ katsayısı $a_0$ ile örtüşür.
2. Burada $a_m = 2^{-m-1}$, bu yüzden @eq:cif-aliasing gereğince $a_0$'daki hata $\sum_{j \ge 1} 2^{-jN - 1} = 1/(2(2^N - 1))$ olur. $2^N > 5 \cdot 10^9 + 1$ olduğunda, yani $N = 33$'ten itibaren $10^{-10}$'un altına iner.
3. @eq:cif-rounding gereğince $a_{20} = 1/20!$ değerine göre yuvarlama hatası yaklaşık $\varepsilon \, e^{0.1} \, 20!/0.1^{20} \approx 3 \cdot 10^{22}$ olur. Sonuç tamamen gürültüdür.
:::

## Alıştırmalar

::: solution exr:cif-integrals
1. $\zeta e^\zeta$ bir tam fonksiyondur ve $1$ çemberin içindedir. @eq:cif-formula gereğince integral $2\pi i \cdot 1 \cdot e = 2\pi i e$ olur.
2. $f = \sin$, $z = 0$ ve $n = 3$ ile @eq:cif-derivatives gereğince integral $2\pi i \sin'''(0)/3! = -2\pi i/6 = -\pi i/3$ olur.
3. $\frac{1}{(\zeta - 1)(\zeta - 2)} = \frac{1}{\zeta - 2} - \frac{1}{\zeta - 1}$ yazın. $|\zeta| = 3$ üzerinde iki nokta da içeridedir ve integral $2\pi i - 2\pi i = 0$ olur. $|\zeta| = 3/2$ üzerinde $1/(\zeta - 2)$ fonksiyonu çemberi içeren bir disk üzerinde holomorftur, integrali $0$'dır ve toplam integral $-2\pi i$ olur.
:::

::: solution exr:cif-radii
Her durumda @thm:cif-analytic, yarıçap için fonksiyonun holomorf olmadığı en yakın noktaya olan uzaklığı alt sınır olarak verir. Yarıçap bundan büyük değildir, çünkü bir kuvvet serisinin toplamı açık yakınsaklık diskinde süreklidir, oysa fonksiyon o noktada $\infty$'a gider.

1. $\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$. $\cosh y > 0$ olduğundan bir sıfır için $\cos x = 0$ gerekir. O zaman $\sin x = \pm 1$, dolayısıyla $\sinh y = 0$ ve $y = 0$. Yani $\cos$ fonksiyonunun sıfırları $\pi/2 + k\pi$ gerçek noktalarıdır ve yarıçap $\pi/2$'dir.
2. $1 + z + z^2$ polinomunun sıfırları $-\frac12 \pm \frac{\sqrt 3}{2} i$'dir ve ikisinin de $1$'e uzaklığı $\sqrt{9/4 + 3/4} = \sqrt 3$'tür. Yarıçap $\sqrt 3$'tür.
3. Kutuplar $\pm 2i$'dir ve $1 + i$'ye uzaklıkları $|1 - i| = \sqrt 2$ ve $|1 + 3i| = \sqrt{10}$'dur. Yarıçap $\sqrt 2$'dir.
:::

::: solution exr:cif-estimates-examples
1. $n = 3$, $r = 2$ ve $M_r \le 10$ ile @eq:cif-estimates gereğince: $|f'''(0)| \le 3! \cdot 10/8 = 7.5$.
2. Her $r > 0$ için $M_r \le e^r$, bu yüzden $|f^{(n)}(0)| \le n! \, e^r/r^n$. $r - n \ln r$ fonksiyonunun minimumu $r = n$'de olur ve bu seçim $n! \, e^n/n^n$ verir.
:::

::: solution exr:cif-growth
@eq:cif-estimates gereğince her $r > 0$ için $|a_n| \le (1 + r^{3/2})/r^n$. $n \ge 2$ için sağ taraf $r \to \infty$ iken $0$'a yakınsar, bu yüzden $a_n = 0$. @thm:cif-analytic gereğince $0$ çevresindeki Taylor serisi $\mathbb{C}$ üzerinde $f$'ye yakınsar, dolayısıyla $f(z) = a_0 + a_1 z$. Son olarak $|a_0| = |f(0)| \le 1$.
:::

::: solution exr:cif-uniqueness
1. $z^2$ fonksiyonu bu özelliğe sahiptir. Tek olan da odur: böyle iki fonksiyon, $\mathbb{D}$ içinde $0$ yığılma noktasına sahip $\{1/n\}$ kümesi üzerinde aynıdır, bu yüzden @thm:cif-identity gereğince $\mathbb{D}$ üzerinde aynıdır.
2. Böyle bir fonksiyon yoktur. $1/(2n)$ noktalarında fonksiyon $2z$'ye eşit olurdu, bu yüzden @thm:cif-identity gereğince $f(z) = 2z$ olurdu. O zaman $f(1/(2n - 1)) = 2/(2n - 1)$ olur ve bu $1/n$ değildir.
3. $f = 0$ fonksiyonu bu özelliğe sahiptir ve tek olan da odur. $f \ne 0$ olsun. Süreklilikten $f(0) = \lim f(1/n) = 0$. Disk bağlantılı olduğundan @thm:cif-identity gereğince $0$'daki sıfırın mertebesi sonlu bir $k \ge 1$'dir ve $f(z) = z^k g(z)$, burada $g$ holomorftur ve $g(0) \ne 0$ (@prop:cif-factor). O zaman $n^k |f(1/n)| = |g(1/n)| \to |g(0)| > 0$. Ama $n^k |f(1/n)| \le n^k e^{-n} \to 0$, bu bir çelişkidir.
:::

::: solution exr:cif-max-disc
$f(z) = z^2 - 1$ için maksimum, @cor:cif-maximum-boundary gereğince çember üzerindedir. Orada $|e^{2it} - 1| = |e^{it} - e^{-it}| = 2 |\sin t|$ olur ve en büyük değer $t = \pm \pi/2$'de $2$'dir. Dolayısıyla maksimum $2$'dir ve $f$ sabit olmadığından yalnızca $\pm i$'de alınır. Minimum $0$'dır ve $\pm 1$ sıfırlarında alınır.

$f(z) = e^{z^2}$ için $|f(x + iy)| = e^{x^2 - y^2}$. Çember üzerinde bu $e^{\cos 2t}$ olur. Maksimum $\pm 1$'de $e$'dir. Fonksiyonun sıfırı yoktur, bu yüzden @cor:cif-minimum-modulus gereğince minimum da çember üzerindedir. Değeri $\pm i$'de $e^{-1}$'dir.
:::

::: solution exr:cif-series
$\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$ eşitliğinden $|\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y \le \cosh^2 y$ ve $\cosh y \le e^{|y|}$ bulunur. $0 < c < \ln 2$ ve $|\operatorname{Im} z| \le c$ olsun. O zaman $|2^{-n} \sin(nz)| \le (e^c/2)^n$ ve $e^c/2 < 1$. @prop:cps-m-test gereğince seri, $|\operatorname{Im} z| \le c$ kapalı şeridi üzerinde düzgün yakınsar. $S$ içindeki her kompakt $K$ kümesi böyle bir şeridin içindedir, çünkü $|\operatorname{Im} z|$ fonksiyonunun $K$ üzerinde bir en büyük değeri vardır ve bu değer $\ln 2$'den küçüktür. Böylece seri $S$ üzerinde yerel düzgün yakınsar ve @thm:cif-weierstrass gereğince $F$ holomorftur. @cor:cif-series gereğince $F'(z) = \sum_{n \ge 1} n 2^{-n} \cos(nz)$.
:::

::: solution exr:cif-zeta-series
Her $n^{-z} = e^{-z \ln n}$ terimi bir tam fonksiyondur ve $|n^{-z}| = n^{-\operatorname{Re} z}$. $c > 1$ olsun. $\operatorname{Re} z \ge c$ yarı düzleminde terimler en çok $n^{-c}$'dir ve $\sum n^{-c}$ yakınsar, bu yüzden seri orada @prop:cps-m-test gereğince düzgün yakınsar. $\operatorname{Re} z > 1$ içindeki her kompakt küme böyle bir yarı düzlemin içindedir, çünkü $\operatorname{Re} z$ fonksiyonunun onun üzerinde bir en küçük değeri vardır. @thm:cif-weierstrass gereğince $\zeta$ holomorftur ve @cor:cif-series gereğince türevi, $-(\ln n) \, n^{-z}$ türevlerinin toplamıdır.
:::

::: solution exr:cif-real-part-bounded
1. $g = e^f$ bir tam fonksiyondur ve $|g| = e^{\operatorname{Re} f} \le 1$. @thm:cif-liouville gereğince $g$ sabittir. Dolayısıyla $0 = g' = f' e^f$ ve $e^f$'nin sıfırı olmadığından $f' = 0$. @thm:hol-zero-derivative gereğince $f$ sabittir.
2. $f$ hiçbir zaman $w$ değerini almadığı için $g = 1/(f - w)$ bir tam fonksiyondur ve $|f - w| \ge \delta$ olduğundan $|g| \le 1/\delta$. Böylece $g$ sabittir ve $f = w + 1/g$ de sabittir.
:::

::: solution exr:cif-periodic
$f$ fonksiyonu kompakt $Q = [0, 1] \times [0, 1]$ karesi üzerinde süreklidir, bu yüzden bir $M$ için $Q$ üzerinde $|f| \le M$. İki denklem ayrıca $f(z - 1) = f(z)$ ve $f(z - i) = f(z)$ verir. $z = x + iy$ için $z - \lfloor x \rfloor - i \lfloor y \rfloor$ noktası $Q$ içindedir ve $f$ orada $z$'deki değerin aynısını alır. Böylece $\mathbb{C}$ üzerinde $|f| \le M$ olur ve @thm:cif-liouville gereğince $f$ sabittir.
:::

::: solution exr:cif-coefficients-compute
Go programı şu bağıl hataları verir. İlk satır dışında $a_{10}$ ve $a_{20}$ için iki basamağa kadar aynıdır.

| $r$ | $N = 32$ | $N = 64$ | $N = 128$ |
|---|---|---|---|
| $0.3$ | $9.0 \cdot 10^{-11}$ | $1.2 \cdot 10^{-13}$ ve $1.2 \cdot 10^{-10}$ | $8.6 \cdot 10^{-14}$ ve $8.9 \cdot 10^{-11}$ |
| $0.5$ | $1.1 \cdot 10^{-3}$ | $1.3 \cdot 10^{-6}$ | $1.7 \cdot 10^{-12}$ |
| $0.6$ | $0.63$ | $0.18$ | $0.023$ |

$r = 0.3$ ve $N \ge 64$ için iki sayı sırasıyla $a_{10}$ ve $a_{20}$ içindir.

@eq:cif-aliasing gereğince $\tilde a_n - a_n = \sum_{j \ge 1} a_{n + jN} r^{jN}$. Binet formülü $F_m \approx \varphi^m/\sqrt 5$ verir, dolayısıyla $a_{n + jN}/a_n \approx \varphi^{jN}$ ve bağıl hata yaklaşık olarak
$$ \sum_{j \ge 1} (r\varphi)^{jN} = \frac{q^N}{1 - q^N}, \qquad q = r \varphi , $$
olur ve $n$'ye bağlı değildir. $r = 0.5$ için $q \approx 0.809$ ve $q^{64} \approx 1.3 \cdot 10^{-6}$. $r = 0.6$ için $q \approx 0.971$ ve hata yavaş azalır. $r = 0.3$ ve $N \ge 64$ için örtüşme hatası $10^{-20}$'nin altındadır ve geriye @eq:cif-rounding ile verilen yuvarlama hatası kalır: yaklaşık $\varepsilon \cdot 1.6 \cdot 0.3^{-n}/a_n$, ki bu $a_{20}$ için $a_{10}$'dan büyüktür.
:::

::: solution exr:cif-lean
`Differentiable.apply_eq_apply_of_bounded` lemması Mathlib'deki Liouville teoremidir: değer kümesi sınırlı olan ve $\mathbb{C}$ üzerinde türevlenebilen bir fonksiyon, herhangi iki noktada aynı değeri alır. Değer kümesinin sınırı `isBounded_iff_forall_norm_le` ile gelir. Cebirin temel teoremi `Complex.exists_root` ile verilir. Kod Lean ve Mathlib ile denetlendi.

```lean
import Mathlib

example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (M : ℝ)
    (hM : ∀ z, ‖f z‖ ≤ M) : ∃ c, ∀ z, f z = c :=
  ⟨f 0, fun z => hf.apply_eq_apply_of_bounded
    (isBounded_iff_forall_norm_le.2 ⟨M, by rintro _ ⟨x, rfl⟩; exact hM x⟩) z 0⟩

example (p : Polynomial ℂ) (hp : 0 < p.degree) : ∃ z, p.IsRoot z :=
  Complex.exists_root hp
```
:::

::: solution exr:cif-mean-square
1. Çember üzerinde $f(r e^{it}) = \sum_n a_n r^n e^{int}$ ve $r$ yakınsaklık yarıçapından küçük olduğu için $\sum_n |a_n| r^n$ yakınsar. Dolayısıyla
$$ |f(r e^{it})|^2 = \sum_{m, n} a_m \bar a_n r^{m + n} e^{i(m - n)t} $$
çift serisi $t$'ye göre düzgün yakınsar ve terim terim integrallenebilir. $e^{i(m - n)t}$ ifadesinin $[0, 2\pi]$ üzerindeki integrali $m = n$ için $2\pi$, diğer durumlarda $0$'dır.
2. Toplamın her terimi toplamdan küçük ya da ona eşittir ve $|f|^2$ ortalaması en çok $\max_{C(0, r)} |f|^2$'dir.
3. $M = |f(0)| = |a_0|$ olsun. Her $r < R$ için madde 1, $\sum_n |a_n|^2 r^{2n} \le M^2 = |a_0|^2$ verir. Böylece $n \ge 1$ için $a_n = 0$ ve $D(0, R)$ üzerinde $f = a_0$ olur.
:::

::: solution exr:cif-poisson
$f$, $R > 1$ olan $D(0, R)$ üzerinde holomorf olsun. $\zeta = e^{it}$ koyun; böylece $d\zeta = i \zeta \, dt$ ve $\bar \zeta = 1/\zeta$. Cauchy formülü şöyle yazılır:
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\zeta}{\zeta - z} \, dt . $$
$\zeta \mapsto f(\zeta) \bar z/(1 - \bar z \zeta)$ fonksiyonu, kapalı birim diski içeren $|\zeta| < \min(R, 1/|z|)$ diski üzerinde holomorftur ($z = 0$ için $0$'dır). @thm:cint-cauchy-disc gereğince çember boyunca integrali $0$'dır:
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z \zeta}{1 - \bar z \zeta} \, dt = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z}{\bar \zeta - \bar z} \, dt . $$
İki eşitliği toplayın. $|\zeta| = 1$ ile
$$ \frac{\zeta}{\zeta - z} + \frac{\bar z}{\bar \zeta - \bar z} = \frac{\zeta (\bar \zeta - \bar z) + \bar z (\zeta - z)}{|\zeta - z|^2} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$
:::

::: solution exr:cif-real-on-real
@thm:cif-analytic gereğince her $z$ için $f(z) = \sum_n a_n z^n$ ve $a_n = f^{(n)}(0)/n!$. Gerçek eksen üzerinde karmaşık türev, gerçek fark bölümlerinin limitidir, bu yüzden $f$'nin türevleri eksen üzerinde gerçektir ve her $a_n$ gerçektir. Aynısı herhangi bir gerçek $c$ noktasındaki katsayılar için de geçerlidir. Böylece $f(\bar z) = \sum_n a_n \bar z^n = \overline{\sum_n a_n z^n} = \overline{f(z)}$.

İkinci bir ispat @thm:cif-identity kullanır: $g(z) = \overline{f(\bar z)}$ bir tam fonksiyondur, çünkü $z$'deki fark bölümü, $f$'nin $\bar z$'deki fark bölümünün eşleniğidir. $g$, $\mathbb{R}$ üzerinde $f$ ile aynıdır, dolayısıyla $g = f$.
:::

::: solution exr:cif-polynomial-bound
$p(z) = c_0 + c_1 z + \dots + c_n z^n$ olsun. O zaman $q(z) = z^n p(1/z) = c_0 z^n + \dots + c_n$ bir polinomdur. $|z| = 1$ için $|1/z| = 1$ olduğundan $|q(z)| = |p(1/z)| \le M$. @cor:cif-maximum-boundary gereğince $|w| \le 1$ için $|q(w)| \le M$. $|z| \ge 1$ için $w = 1/z$ koyun. O zaman $|p(z)| = |q(w)|/|w|^n \le M |z|^n$.
:::

::: solution exr:cif-general-derivatives
$z \notin \Gamma^*$ için $F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$ olsun. $z_0 \in U \setminus \Gamma^*$ noktasını sabitleyin ve $d > 0$ öyle küçük olsun ki $D(z_0, d) \subseteq U$ ve $d \le \operatorname{dist}(z_0, \Gamma^*)$ olsun. $|z - z_0| \le d/2$ ve $\zeta \in \Gamma^*$ için
$$ \frac{1}{\zeta - z} = \sum_{k = 0}^{\infty} \frac{(z - z_0)^k}{(\zeta - z_0)^{k + 1}} , $$
ve terimler en çok $2^{-k}/d$'dir, bu yüzden seri $\Gamma^*$ üzerinde düzgün yakınsar. @prop:cint-uniform-limit gereğince terim terim integrallenebilir:
$$ F(z) = \sum_{k = 0}^{\infty} c_k (z - z_0)^k, \qquad c_k = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z_0)^{k + 1}} \, d\zeta . $$
Böylece @prop:cps-coefficients gereğince $F^{(k)}(z_0) = k! \, c_k$. Öte yandan @thm:cif-general-formula, $D(z_0, d)$ üzerinde $F(z) = n(\Gamma, z) f(z)$ verir ve indis bu disk üzerinde sabittir. Böylece $F^{(k)}(z_0) = n(\Gamma, z_0) f^{(k)}(z_0)$.
:::

::: solution exr:cif-dixon-lemma
1. $K \subseteq U$ kompakt olsun. $\Gamma^* \times K$ kümesi kompakttır ve $U \times U$ içindedir, ayrıca $g$ orada @lem:cif-difference-quotient gereğince süreklidir. @thm:mcont-heine-cantor gereğince düzgün süreklidir. $h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$ olsun. $K \subseteq U$ kapalı diski içindeki $z, z_0$ için @thm:cint-estimate şunu verir:
$$ |h(z) - h(z_0)| \le \frac{L(\Gamma)}{2\pi} \max_{\zeta \in \Gamma^*} |g(\zeta, z) - g(\zeta, z_0)| , $$
ve bu, $z \to z_0$ iken $0$'a yakınsar. Dolayısıyla $h$ süreklidir.
2. $T \subseteq U$ kapalı bir üçgen olsun. $\partial T$'nin kenarlarını ve $\Gamma$'nın pürüzsüz parçalarını kompakt aralıklar üzerinde parametrelendirin. Çift integralin integrandı, böyle iki aralığın her çarpımı üzerinde süreklidir. @thm:fubini-box gereğince
$$ \oint_{\partial T} h(z) \, dz = \frac{1}{2\pi i} \oint_\Gamma \Big( \oint_{\partial T} g(\zeta, z) \, dz \Big) d\zeta . $$
Her $\zeta$ için $z \mapsto g(\zeta, z)$ fonksiyonu $U$ üzerinde süreklidir ve $\zeta$ dışında holomorftur, bu yüzden iç integral @thm:cint-goursat gereğince $0$'dır. @thm:cif-morera gereğince $h$ holomorftur.
3. Karşıtı için $a \notin U$ olsun. $1/(z - a)$ fonksiyonu $U$ üzerinde holomorftur ve $\Gamma$ boyunca integrali $2\pi i \, n(\Gamma, a)$'dır. Dolayısıyla $U$ üzerinde holomorf her $f$ için $\oint_\Gamma f = 0$ ise $n(\Gamma, a) = 0$ olur.
:::
