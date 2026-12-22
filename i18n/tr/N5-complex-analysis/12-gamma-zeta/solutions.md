---
title: Çözümler
source: content/N5-complex-analysis/12-gamma-zeta/solutions.md
source_hash: "af68638a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gz-continuation
1. Fonksiyon $1$ dışında holomorftur, bu yüzden yarıçap $|1 - \frac{i}{2}| = \frac{\sqrt5}{2}$'dir.
2. Hayır. Merkezler birbirinden $2$ uzaktadır ve yarıçaplar $1$'dir, bu yüzden açık diskler kesişmez. Tanım ise $D \cap E \ne \emptyset$ ister.
3. Burada $f(z) = -\operatorname{Log}(1 - z)$'dir, çünkü ikisinin de türevi $\frac{1}{1 - z}$'dir ve $0$'daki değeri $0$'dır. $\log(1 - z)$ fonksiyonu, $1$'den geçmeyen her yol boyunca devam ettirilebilir. Bu yüzden her devam yalnızca $1$'de durur.
:::

::: answer chk:gz-monodromy
1. @eq:gz-log-path gereğince değer $\int \frac{dz}{z} = 4\pi i$'dir.
2. Değer $\exp(\frac12 (\ln 4 + 2\pi i)) = -2$'dir.
3. Evet. $\sqrt z$ ve $\sqrt{z - 1}$ fonksiyonlarının her biri çember boyunca bir kez işaret değiştirir, bu yüzden çarpım ilk değerlerine döner.
:::

::: answer chk:gz-natural-boundary
1. $f(z) = \sum \frac{z^n}{n^2}$ fonksiyonu $1$ çevresindeki bir diske devam ettirilebilseydi, $z f'(z) = \sum \frac{z^n}{n} = -\operatorname{Log}(1 - z)$ fonksiyonu $z \to 1^-$ iken sınırlı kalırdı. Ama sınırlı kalmaz.
2. $i$ ve $-i$ noktaları. Fonksiyonun kutupları bu noktalardadır.
3. Hayır. $\frac{(k + 1)^2}{k^2}$ oranı $1$'e yakınsar, bu yüzden hiçbir sabit $\lambda > 1$ işe yaramaz.
:::

::: answer chk:gz-gamma
1. $\Gamma(-\frac12) = \Gamma(\frac12) / (-\frac12) = -2\sqrt\pi$ ve $\Gamma(-\frac32) = \Gamma(-\frac12) / (-\frac32) = \frac{4\sqrt\pi}{3}$.
2. @prop:gz-gamma-residues gereğince değer $\frac{(-1)^3}{3!} = -\frac16$'dır.
3. $x > 0$ için @eq:gz-euler-integral içindeki integrand pozitiftir. $(-3, -2)$ aralığında, $n = 2$ ile @eq:gz-gamma-shift şunu verir: $\Gamma(x) = \frac{\Gamma(x + 3)}{x (x + 1)(x + 2)}$. Payı pozitiftir ve paydada üç negatif çarpan vardır. Bu yüzden orada $\Gamma < 0$'dır.
:::

::: answer chk:gz-gamma-product
1. $z = 1$ noktasında kesir $\frac{n! \, n}{(n + 1)!} = \frac{n}{n + 1}$'dir ve bu $1$'e yakınsar.
2. $\Gamma(\frac14) \Gamma(\frac34) = \frac{\pi}{\sin(\pi/4)} = \pi \sqrt2$.
3. $B(3, 4) = \frac{\Gamma(3) \Gamma(4)}{\Gamma(7)} = \frac{2 \cdot 6}{720} = \frac{1}{60}$.
:::

::: answer chk:gz-zeta
1. Çarpanlar $\frac43$ ve $\frac98$'dir, çarpımları $\frac32$'dir.
2. Her $(1 - p^{-\sigma})^{-1}$ çarpanı $1$'den büyüktür, bu yüzden kısmi çarpımlar artar ve limit en az ilk çarpan olan $(1 - 2^{-\sigma})^{-1} > 1$ kadardır.
3. Burada $\zeta(s)^2 = \frac{1}{(s - 1)^2} + \frac{2\gamma}{s - 1} + \dots$ olur, bu yüzden rezidü $2\gamma$'dır.
:::

::: answer chk:gz-functional-equation
1. $\zeta(8) = (-1)^5 \frac{2^7 \pi^8}{8!} \cdot \big( -\frac{1}{30} \big) = \frac{\pi^8}{9450}$.
2. $\zeta(-7) = (-1)^7 \frac{B_8}{8} = \frac{1}{240}$.
3. @eq:gz-functional-equation gereğince $\Lambda(\frac12 + it) = \Lambda(\frac12 - it)$'dir. $\Lambda$ fonksiyonu $(1, \infty)$ üzerinde gerçektir, bu yüzden özdeşlik teoremi gereğince $\Lambda(\bar s) = \overline{\Lambda(s)}$'dir. Dolayısıyla $\Lambda(\frac12 + it)$ kendi eşleniğine eşittir.
:::

::: answer chk:gz-primes
1. $\cos 2\phi = 2 \cos^2 \phi - 1$ eşitliğini kullanın.
2. $t = 0$ noktasında $1 + it$ ve $1 + 2it$ noktaları $\zeta$ fonksiyonunun kutbudur ve $\zeta(1)$ tanımlı değildir.
3. $Z$ fonksiyonu gerçek ve süreklidir, bu yüzden bir işaret değişimi, ara değer teoremi gereğince $Z(t_0) = 0$ olan bir gerçek $t_0$ verir. $|Z(t)| = |\zeta(\frac12 + it)|$ olduğundan $\zeta(\frac12 + it_0) = 0$'dır. Hesaplanan değerler hatalarından büyük olmalıdır.
:::

## Çözümler

::: solution exr:gz-series-continuation
1. $\frac{1}{1 - z} = \frac{2/3}{1 - \frac23 (z + \frac12)} = \sum_{n \ge 0} (\frac23)^{n + 1} (z + \frac12)^n$ olur ve yarıçap $\frac32$'dir. Yeni disk $D(-\frac12, \frac32)$, $D(0, 1)$ dışında kalan $[-2, -1]$ noktalarını içerir.
2. $g(z) = \frac{1}{1 + z^2}$ olur ve kutupları $\pm i$'dedir. Bunlar çember üzerindeki tekil noktalardır. @thm:cif-analytic gereğince $1$ çevresindeki yarıçap, $|1 - i| = \sqrt2$ uzaklığıdır.
3. İki fonksiyonun da türevi $\frac{1}{1 - z}$'dir ve $0$'daki değeri $0$'dır. $-\operatorname{Log}(1 - z)$ fonksiyonu $[1, \infty)$ dışında holomorftur, bu yüzden $(-\operatorname{Log}(1 - z), D(-1, 2))$ bir fonksiyon elemanı olur. Diski $D(0, 1)$ ile kesişir ve $-2$'yi içerir.
:::

::: solution exr:gz-half-integers
1. Tümevarımla: $\Gamma(n + \frac32) = (n + \frac12) \Gamma(n + \frac12)$ ve $\frac{(2n + 2)!}{4^{n + 1} (n + 1)!} = \frac{(2n)!}{4^n n!} \cdot \frac{(2n + 1)(2n + 2)}{4(n + 1)}$ olur. Son çarpan $n + \frac12$'dir.
2. $\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$ ve $\Gamma(-\frac52) = \frac{\Gamma(\frac12)}{(-\frac52)(-\frac32)(-\frac12)} = -\frac{8\sqrt\pi}{15}$.
3. $z = n + \frac12$ noktasında $\Gamma(n + \frac12) \, n! = 2^{-2n} \sqrt\pi \, (2n)!$.
:::

::: solution exr:gz-residues
1. Kutuplar $-\frac n2$, $n \ge 0$ noktalarındadır. $-\frac n2$ yakınında $\Gamma(2z) = \frac{(-1)^n / n!}{2z + n} + \dots$ olur, bu yüzden rezidü $\frac{(-1)^n}{2 \cdot n!}$'dir.
2. Kısmi çarpımlar yerel düzgün yakınsar, bu yüzden @thm:cif-weierstrass gereğince logaritmik türevleri de yakınsar. Bu, $-\frac{\Gamma'(z)}{\Gamma(z)} = \frac1z + \gamma + \sum_{k \ge 1} \big( \frac{1}{k + z} - \frac1k \big)$ eşitliğini verir. $z = 1$ noktasında toplam teleskopik olarak $-1$ olur, bu yüzden $-\Gamma'(1) = \gamma$.
3. $\Gamma(z)^2 = \frac{\Gamma(z + 1)^2}{z^2}$ olur, bu yüzden rezidü $\Gamma(z + 1)^2$ fonksiyonunun $0$'daki türevidir, yani $2 \Gamma'(1) = -2\gamma$.
:::

::: solution exr:gz-zeta-four
1. @eq:laur-cot gereğince $\pi \cot \pi z = \frac1z - \frac{\pi^2 z}{3} - \frac{\pi^4 z^3}{45} - \frac{2 \pi^6 z^5}{945} - \cdots$ olur. $\frac{\pi \cot \pi z}{z^4}$ fonksiyonunun $0$'daki rezidüsü $-\frac{\pi^4}{45}$'tir. Bu yüzden $\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$ ve $\zeta(4) = \frac{\pi^4}{90}$.
2. Rezidü $-\frac{2\pi^6}{945}$'tir, bu yüzden $\zeta(6) = \frac{\pi^6}{945}$. @eq:gz-zeta-even şunu verir: $\frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{\pi^6}{945}$.
:::

::: solution exr:gz-zeta-values
1. $\zeta(6) = \frac{\pi^6}{945}$, $\zeta(-5) = -\frac{B_6}{6} = -\frac{1}{252}$ ve $\zeta(-6) = 0$, yani bir aşikâr sıfırdır.
2. $\zeta(-1) = 2 (2\pi)^{-2} \cos(\pi) \, \Gamma(2) \, \frac{\pi^2}{6} = -\frac{1}{12}$.
3. $\zeta(-2k - 1) = -\frac{B_{2k + 2}}{2k + 2}$ olur ve $B_{2k + 2}$ sayısının işareti $(-1)^k$'dir. Bu yüzden $\zeta(-2k - 1)$ sayısının işareti $(-1)^{k + 1}$'dir: $-1, -5, -9$ noktalarında negatif, $-3, -7$ noktalarında pozitiftir.
:::

::: solution exr:gz-log-paths
1. $\pi i$.
2. Kapalı çokgen $2\pi i$ ekler, son kenar $\frac{\pi i}{2}$ ekler, bu yüzden değer $\frac{5\pi i}{2}$'dir.
3. $1 - 4\pi i$.
4. Madde 2'deki yol için $\exp(\frac{5\pi i}{4}) = -\frac{1 + i}{\sqrt2}$, madde 3'teki yol için $\exp(\frac12 - 2\pi i) = \sqrt e$.
:::

::: solution exr:gz-beta
1. Gerçek $a, b > 0$ için integrandlar pozitiftir, bu yüzden $\Gamma(a) \Gamma(b) = \iint s^{a - 1} t^{b - 1} e^{-s - t} \, ds \, dt$ integraline Fubini teoremi uygulanır. $(u, v) \mapsto (uv, u(1 - v))$ dönüşümü, $(0, \infty) \times (0, 1)$ kümesini $(0, \infty)^2$ üzerine birebir örten biçimde götürür. Tersi $u = s + t$, $v = \frac{s}{s + t}$'dir ve Jacobi determinantı $-u$'dur. İntegrand $u^{a + b - 1} e^{-u} \, v^{a - 1} (1 - v)^{b - 1}$ olur ve integral ayrışır.
2. Sabit bir gerçek $b > 0$ için iki taraf da $\operatorname{Re} a > 0$ üzerinde $a$'ya göre holomorftur; bunu @prop:cif-integral-holomorphic ve @cor:gz-gamma-no-zeros verir. Gerçek $a$ için eşittirler, bu yüzden bütün $a$ için eşittirler. Sonra $a$'yı sabitleyip aynısını $b$ için yapın.
3. $t = \sin^2 \theta$ koyun, $dt = 2 \sin \theta \cos \theta \, d\theta$ olur. $\sin^4$ için $a = \frac52$ ve $b = \frac12$'dir ve integral $\frac12 \cdot \frac{\Gamma(\frac52) \Gamma(\frac12)}{\Gamma(3)} = \frac{3\pi}{16}$ olur.
:::

::: solution exr:gz-gamma-critical
1. $\Gamma(\bar z) = \overline{\Gamma(z)}$ eşitliğiyle $|\Gamma(\frac12 + it)|^2 = \Gamma(\frac12 + it) \Gamma(\frac12 - it)$ olur. $z = \frac12 + it$ için @eq:gz-reflection bunu $\frac{\pi}{\sin(\frac\pi2 + i\pi t)} = \frac{\pi}{\cos(i\pi t)} = \frac{\pi}{\cosh \pi t}$ yapar.
2. $\Gamma(-it) = \frac{\Gamma(1 - it)}{-it}$ olur, bu yüzden $|\Gamma(it)|^2 = \frac{\pi}{-it \sin(i\pi t)} = \frac{\pi}{t \sinh \pi t}$.
3. $\cosh \pi t \sim \frac12 e^{\pi |t|}$.
:::

::: solution exr:gz-eta
1. $\frac{d}{dx} x^{-s} = -s x^{-s - 1}$ olduğundan özdeşlik, analizin temel teoremidir. Bu ikilinin modülü en fazla $|s| (2m - 1)^{-\sigma - 1}$'dir. $\operatorname{Re} s > 0$ içindeki bir kompakt kümede $\sigma \ge \sigma_0 > 0$ ve $|s| \le R$ olur ve M-testi uygulanır.
2. Kompakt küme üzerinde terimler düzgün olarak $0$'a yakınsar, çünkü $|n^{-s}| \le n^{-\sigma_0}$'dır. Bu yüzden tek sayıda terim içeren kısmi toplamlar da düzgün yakınsar. Toplam, @thm:cif-weierstrass gereğince holomorftur.
3. @eq:gz-eta eşitliğinin iki tarafı da @thm:gz-zeta-continuation gereğince $\operatorname{Re} s > 0$ yarı düzleminden $1$ çıkarılarak elde edilen küme üzerinde holomorftur. $\operatorname{Re} s > 1$ için eşittirler, bu yüzden özdeşlik teoremi gereğince orada eşittirler. $s_k \ne 1$ noktasında çarpan sıfırlanır ve $\zeta$ sonludur.
:::

::: solution exr:gz-prime-sums
1. Her çarpanı geometrik seriye açın ve @thm:gz-euler-product ispatındaki gibi çarpın. Çarpım, bütün asal çarpanları en fazla $N$ olan $n$ sayıları üzerinden $\frac1n$ toplamıdır; bu sayılar, $n \le N$ olan bütün sayıları içerir. Ayrıca $\sum_{n \le N} \frac1n > \int_1^{N + 1} \frac{dx}{x} > \ln N$.
2. Logaritma alın: $\sum_{p \le N} -\ln(1 - \frac1p) > \ln \ln N$. Sol taraf en fazla $\sum_{p \le N} \frac1p + \sum_p \frac{1}{p^2}$'dir ve son toplam $1$'den küçüktür.
3. Metne göre $\sum_p p^{-\sigma} = \ln \zeta(\sigma) + O(1)$'dir. @thm:gz-zeta-continuation gereğince $\zeta(\sigma) = \frac{1}{\sigma - 1} (1 + O(\sigma - 1))$.
:::

::: solution exr:gz-hardy-zeros
1. $n = 60$ ve $0.05$ adımıyla sıfırlar $40.9187$, $43.3271$, $48.0052$ ve $49.7738$'dir.
2. Modüller yaklaşık $0.031$, $1.5 \cdot 10^{-7}$ ve $2 \cdot 10^{-15}$'tir. Hata, yuvarlama hatasına ulaşana kadar, on terim daha eklenince $10^5$'ten fazla bir çarpanla düşer.
3. Fark yaklaşık $1.1 \cdot 10^{-3}$'tür. Hata sınırı $\frac{1}{|\Gamma(s)|} = \sqrt{\cosh(\pi t)/\pi}$ terimini içerir; bu terim $t = 14$ için yaklaşık $10^{9}$, $t = 40$ için yaklaşık $10^{27}$'dir. Bu yüzden $n$, $t$ ile orantılı büyümelidir.
:::

::: solution exr:gz-lean
1. ve 2. Aşağıdaki iki ispat, lemmanın ilgili özel durumunu dönüştürür.
3. $s = -n$ için Mathlib'de $\Gamma(-n) = 0$ ve $\sin(-\pi n) = 0$'dır, bu yüzden iki taraf da $0$'dır. $s = n \ge 1$ için aynı biçimde $\Gamma(1 - n) = 0$ olur. Aşağıdaki üçüncü örnek ilk durumu gösterir.

```lean
import Mathlib

open Real

example : Complex.Gamma (1 / 2) * Complex.Gamma (1 / 2) = π := by
  have h := Complex.Gamma_mul_Gamma_one_sub (1 / 2)
  rw [show (1 : ℂ) - 1 / 2 = 1 / 2 by norm_num, show (π : ℂ) * (1 / 2) = π / 2 by ring,
    Complex.sin_pi_div_two, div_one] at h
  exact h

example : Real.Gamma (1 / 4) * Real.Gamma (3 / 4) = π * √2 := by
  have h := Real.Gamma_mul_Gamma_one_sub (1 / 4)
  rw [show (1 : ℝ) - 1 / 4 = 3 / 4 by norm_num, show π * (1 / 4) = π / 4 by ring,
    Real.sin_pi_div_four] at h
  rw [h]
  have h2 : √2 ≠ 0 := by positivity
  field_simp
  rw [Real.sq_sqrt (by norm_num : (0 : ℝ) ≤ 2)]

example (n : ℕ) : Complex.Gamma (-n) * Complex.Gamma (1 - (-n)) = 0 := by
  rw [Complex.Gamma_neg_nat_eq_zero, zero_mul]
```
:::

::: solution exr:gz-monodromy-proof
1. Her $\gamma_t([s_j, s_{j+1}])$ parçası kompakttır ve $D_j$ açık diskinin içindedir, bu yüzden $D_j$'nin tümleyenine uzaklığı pozitiftir. Parça sayısı sonludur ve $\gamma_t(1) \in D_n$'dir; $\varepsilon$ değerini bu uzaklıkların en küçüğünden küçük alın.
2. Bütün $s$ için $|\sigma(s) - \gamma_t(s)| < \varepsilon$ ise $\sigma([s_j, s_{j+1}]) \subseteq D_j$ ve $\sigma(1) \in D_n$'dir. @def:gz-continuation-path tanımının öbür koşulu yalnızca elemanlarla ilgilidir. Bu yüzden aynı elemanlar $\sigma$ boyunca bir devam oluşturur ve devam $(f_n, D_n)$ ile biter.
3. $H$ homotopisi düzgün süreklidir, bu yüzden $|u - t| < \delta$ için $|\gamma_u(s) - \gamma_t(s)| < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır. Madde 2 ve @thm:gz-uniqueness gereğince bu $u$ değerleri için $b$ yakınında $g_u = g_t$ olur. Bu yüzden küme de tümleyeni de açıktır. Aralık bağlantılıdır, bu yüzden küme $[0, 1]$'dir.
4. $\mathbb{C} \setminus \{0\}$ üzerinde $(\operatorname{Log}, D(1, 1))$ elemanı her yol boyunca devam eder, ama birim çember boyunca $\operatorname{Log} + 2\pi i$ olarak döner. Bu elemanı genişleten, $\mathbb{C} \setminus \{0\}$ üzerinde holomorf bir fonksiyon yoktur.
:::

::: solution exr:gz-factorial-series
1. Katsayılar $0$ ve $1$'dir ve sonsuz sayıda katsayı $1$'dir, bu yüzden @thm:cps-cauchy-hadamard gereğince yarıçap $1$'dir.
2. $n \ge q$ için $q$, $n!$ sayısını böler, bu yüzden $w^{n!} = 1$'dir. @prop:gz-lacunary ispatındaki gibi $|f(rw)| \ge \sum_{n = q}^{N} r^{n!} - q$ olur. Bu, her $N$ için $r \to 1$ iken $N - q + 1 - q$'ya yakınsar.
3. $w$ noktaları çemberde yoğundur, hiçbiri regüler değildir ve tekil noktalar kapalı bir küme oluşturur. $\frac{(k + 1)!}{k!} = k + 1 \ge 2$ olduğundan boşluk teoremi de $\lambda = 2$ ile uygulanır.
:::

::: solution exr:gz-reflection-product
1. @eq:gz-weierstrass eşitliğini $z$ ve $-z$ noktalarında çarpın. $e^{\pm \gamma z}$ ve $e^{\pm z/k}$ çarpanları sadeleşir ve $(1 + \frac zk)(1 - \frac zk) = 1 - \frac{z^2}{k^2}$ olur.
2. Madde 1 ve sinüs çarpımı gereğince $\Gamma(z) \Gamma(-z) = -\frac{\pi}{z \sin \pi z}$ olur. $-z$ ile çarpın.
3. $z = \frac12$ noktasında $1 = \frac\pi2 \prod_{k \ge 1} \frac{4k^2 - 1}{4k^2}$ olur, bu yüzden $\frac\pi2 = \prod_{k \ge 1} \frac{2k \cdot 2k}{(2k - 1)(2k + 1)}$.
:::

::: solution exr:gz-no-zeros
1. Çift toplam mutlak yakınsaktır, çünkü en fazla $\sum_n n^{-\sigma}$ kadardır. Her $p$ için $\exp \sum_k \frac{p^{-ks}}{k} = \frac{1}{1 - p^{-s}}$ olur, çünkü $|w| < 1$ için $\sum_k \frac{w^k}{k} = -\operatorname{Log}(1 - w)$'dir. Bu yüzden $p \le N$ üzerindeki toplamın üsteli kısmi çarpımdır ve @thm:gz-euler-product limiti verir.
2. $\cos 2\phi = 2\cos^2 \phi - 1$ eşitliğini kullanın.
3. $1 + it$ noktasındaki bir sıfır $|\zeta(\sigma + it)| \le C(\sigma - 1)$ yapar ve $\zeta(\sigma) \le \frac{2}{\sigma - 1}$'dir. Çarpım sınırlı kalır ve bir çelişki çıkmaz. İspat, $a_1 > a_0$ olan bir $a_0 + a_1 \cos \phi + a_2 \cos 2\phi \ge 0$ kosinüs toplamına ihtiyaç duyar.
:::

::: solution exr:gz-bohr-mollerup
1. $0 < \lambda < 1$ için $t^{\lambda x + (1 - \lambda) y - 1} e^{-t} = (t^{x - 1} e^{-t})^\lambda (t^{y - 1} e^{-t})^{1 - \lambda}$ yazın ve $p = \frac1\lambda$ ile Hölder eşitsizliğini kullanın. Bu, $\Gamma(\lambda x + (1 - \lambda) y) \le \Gamma(x)^\lambda \Gamma(y)^{1 - \lambda}$ eşitsizliğini verir.
2. $f(1) = 1$ olduğundan $f(n) = (n - 1)!$'dir. Dışbükey bir fonksiyonun eğimleri artar, bu yüzden $\ln(n - 1) \le \frac{\ln f(n + x) - \ln f(n)}{x} \le \ln n$ olur. Dolayısıyla $(n - 1)^x (n - 1)! \le f(n + x) \le n^x (n - 1)!$ ve $f(n + x) = x (x + 1) \cdots (x + n - 1) f(x)$.
3. Üst sınır $G_n(x) \cdot \frac{x + n}{n}$'dir; burada $G_n$, @eq:gz-gauss içindeki kesirdir. $n$ yerine $n + 1$ alınan alt sınır $G_n(x)$'tir. İkisi de $\Gamma(x)$'e yakınsar, bu yüzden $(0, 1]$ üzerinde $f = \Gamma$'dır ve özyineleme $(0, \infty)$ üzerinde $f = \Gamma$ verir.
:::

::: solution exr:gz-theta-proof
1. $e^{-\pi t z^2}$ tam fonksiyonunun dikdörtgen çevresindeki integrali $0$'dır. Düşey kenarlarda $|e^{-\pi t z^2}| \le e^{-\pi t R^2 + \pi a^2/t}$ olur ve bu $0$'a yakınsar. Bu yüzden $\operatorname{Im} z = \frac at$ doğrusu üzerindeki integral $\int e^{-\pi t x^2} \, dx = t^{-1/2}$'ye eşittir. $-\pi t (x + \frac{ia}{t})^2 = -\pi t x^2 - 2\pi i a x + \frac{\pi a^2}{t}$ açılımını yazın.
2. $x \mapsto x + 1$ kayması $n$'yi $n + 1$'e götürür. Seri ve türevi $[0, 1]$ üzerinde M-testi gereğince düzgün yakınsar. $e^{-2\pi i m n} = 1$ olduğundan katsayı $\sum_n \int_n^{n + 1} e^{-\pi t u^2} e^{-2\pi i m u} \, du$'dur; bu, $a = m$ ile madde 1'deki integraldir.
3. $x = 0$ noktasında $\theta(t) = g(0) = \sum_m t^{-1/2} e^{-\pi m^2/t} = t^{-1/2} \theta(\frac1t)$.
:::
