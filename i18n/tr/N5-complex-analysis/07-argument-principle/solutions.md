---
title: Çözümler
source: content/N5-complex-analysis/07-argument-principle/solutions.md
source_hash: "005badaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:argp-log-derivative
1. @eq:argp-log-rules ile $f'/f = 3/(z - 2) + 1 - 1/(z + 1)$ bulunur. Rezidüler $2$'de $3$, $-1$'de $-1$'dir.
2. $\cos z$ fonksiyonunun $\pi/2$'de basit bir sıfırı vardır, bu yüzden @prop:argp-log-derivative-residues ile $(\cos z)'/\cos z$ fonksiyonunun oradaki rezidüsü $1$'dir. Böylece $\tan z$ fonksiyonunun rezidüsü $-1$ olur.
3. Büyük $|z|$ için $\frac{p'}{p} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 - \frac{2}{z} + \frac{5}{z^2} \big)^{-1} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 + \frac{2}{z} - \frac{1}{z^2} + \dots \big) = \frac{2}{z} + \frac{2}{z^2} - \frac{6}{z^3} + \dots$ olur. Yani $s_1 = 2$ ve $s_2 = -6$. Kökler $1 \pm 2i$'dir ve gerçekten $(1 + 2i)^2 + (1 - 2i)^2 = -6$.
:::

::: answer chk:argp-principle
1. $D(0, 4)$ içinde $\tan z$ fonksiyonunun $0$ ve $\pm \pi$ basit sıfırları ile $\pm \pi/2$ basit kutupları vardır. Sonraki $\pm 3\pi/2$ kutuplarının modülü $4$'ten büyüktür. İntegral $3 - 2 = 1$'dir.
2. Bir polinomun kutbu yoktur ve sıfırlarının sayısı sonludur. $R$, bütün sıfırların modüllerinden büyük olduğunda çember hepsini içine alır ve mertebeleri toplamı $n$ eder.
3. $f$'nin sıfırları $-1/10$'un beşinci kökleridir ve modülleri $10^{-1/5} \approx 0.63 < 1$'dir. Yani çemberin görüntüsü $0$ etrafında $5$ kez dolanır.
:::

::: answer chk:argp-rouche
1. $|z| = 1$ üzerinde $|z^4 + 3| \le 4 < 6 = |6z|$ olduğundan polinomun $\mathbb{D}$ içindeki sıfır sayısı $6z$ ile aynıdır, yani birdir. $|z| = 2$ üzerinde $|6z + 3| \le 15 < 16 = |z^4|$ olduğundan $D(0, 2)$ içinde dört sıfırı vardır.
2. $|z| = 1$ üzerinde $|z^6 + z - 1| \le 3 < 5 = |{-5z^4}|$. Yani $\mathbb{D}$ içinde dört sıfır vardır.
3. $f(z) = z$ ve $g(z) = 2z$ ile çember üzerinde $|f - g| = 1 = |f|$ olur, yani kesin eşitsizlik sağlanmaz. Roller yer değiştirince $|g - f| = 1 < 2 = |g|$ olur ve teorem uygulanır. İki fonksiyonun da $\mathbb{D}$ içinde tek bir sıfırı vardır.
:::

::: answer chk:argp-open-mapping
1. $0$'ı içeren bir disk, küçük $\varepsilon > 0$ için $\varepsilon$ ve $-\varepsilon$ sayılarını içerir ve bunların kareleri aynıdır. Sağ yarı düzlemde $z^2 = w^2$ ise $z = \pm w$ olur ve $w$ yarı düzlemdeyse $-w$ orada değildir.
2. $f(U)$ görüntüsü bir $|w| = c$ çemberi üzerindedir ve hiçbir disk bir çemberin üzerine sığmaz, yani bir çemberin alt kümesi değildir. $f$ sabit olmasaydı @thm:argp-open-mapping ile $f(U)$ açık ve boş olmayan bir küme olurdu, bu mümkün değildir. Yani $f$ sabittir.
3. $|w| < 1$ olan her $w$'nin $|z| = |w|^{1/2} < 1$ olan bir karekökü $z$ vardır. Yani görüntü birim disktir ve açıktır.
:::

::: answer chk:argp-hurwitz
1. $\cos(z/n)$ fonksiyonunun sıfırları $n \pi (k + 1/2)$'dir ve en küçük modül $n\pi/2 > R$'dir. Limit, sıfırı olmayan $1$ sabitidir. @thm:argp-hurwitz, $D(0, R)$'den büyük bir diskle birlikte büyük $n$ için de sıfır olmadığını verir.
2. $f_n$'nin sıfırları $0$ ve $\pm \sqrt{3/n}$'dir. Limit $z^3$'ün $0$'da mertebesi $3$ olan bir sıfırı vardır. $n > 12$ için $\sqrt{3/n} < 1/2$ olduğundan $f_n$'nin $D(0, 1/2)$ içinde üç sıfırı vardır, yani $z^3$ ile aynı sayıda.
3. Evet. Limit $z$'dir. Her $f_n$ yalınkattır: $f_n(z) = f_n(w)$ ise $(z - w)(1 + (z + w)/n) = 0$ olur ve $|z + w| < 2 \le n$. Bu, @cor:argp-univalent-limits ile uyumludur.
:::

::: answer chk:argp-counting
1. $0$ ve $\pm 1$ sıfırları $D(0, 2)$ içindedir, bu yüzden integral $s_2 = 0 + 1 + 1 = 2$ olur.
2. @eq:argp-newton ile $e_1 = 0$, $e_2 = (0 - 2)/2 = -1$ ve $3 e_3 = e_2 s_1 - e_1 s_2 + s_3 = 0$. Polinom $z^3 - z$'dir ve sıfırları $0$ ve $\pm 1$'dir.
3. $\pi > 3$ olduğundan $\sin z$'nin $D(0, 3)$ içindeki tek sıfırı $0$'dır. İntegral, $s_1 = 0$ kuvvet toplamıdır.
:::

::: answer chk:argp-stability
1. Birincisi $(z + 1)^3$'tür, bütün sıfırları $-1$'dedir, yani kararlıdır. İkincisinde $a b = 2 < 3 = c$ olduğundan kararlı değildir. Sıfırları yaklaşık $-1.28$ ve $0.14 \pm 1.53 i$ noktalarıdır.
2. $c = 0$ ise $0$ bir sıfırdır. $b = 0$ ve $c > 0$ ise $\pm i \sqrt c$ sıfırları eksen üzerindedir. Aksi hâlde $p(iy) = (c - y^2) + i b y$ sıfır olmaz. $b > 0$ ve $c > 0$ için eğri alt yarı düzlemde $-1$ yönünden gelir, negatif sanal ekseni, $c > 0$ noktasını ve pozitif sanal ekseni keser. Sonra üst yarı düzlemde $-1$ yönüne döner. Argüman $2\pi$ artar, yani $L - R = 2$ ve $L = 2$. $b < 0$ için eğri ters yönde gider, değişim $-2\pi$ olur ve $R = 2$. $c < 0$ için eğri sol yarı düzlemde kalır, değişim $0$ olur ve $L = R = 1$.
3. Üçüncü dereceden polinomlar için kurala göre ancak ve ancak $k > 0$ ve $2 \cdot 3 > k$ ise kararlıdır, yani $0 < k < 6$.
:::

## Alıştırmalar

::: solution exr:argp-rouche-polynomials
$z^4 - 5z + 1$ için: $|z| = 1$ üzerinde $|z^4 + 1| \le 2 < 5 = |5z|$ olduğundan $\mathbb{D}$ içinde tek bir sıfır vardır ve çember üzerinde sıfır yoktur. $|z| = 2$ üzerinde $|5z - 1| \le 11 < 16 = |z^4|$ olduğundan dört sıfırın hepsi $D(0, 2)$ içindedir. Yani üç sıfır dairesel halkadadır. Modülleri $1.64$ ve iki kez $1.75$'tir, dördüncü sıfır $0.2$ civarındadır.

$z^6 + 4z^2 - 1$ için: $|z| = 1$ üzerinde $|z^6 - 1| \le 2 < 4 = |4z^2|$ olduğundan $\mathbb{D}$ içinde iki sıfır vardır. $|z| = 2$ üzerinde $|4z^2 - 1| \le 17 < 64$ olduğundan altısı da $D(0, 2)$ içindedir ve dördü halkadadır. Gerçekte $w = z^2$, $w^3 + 4w - 1 = 0$ denklemini sağlar. Bu denklemin $0.246$ civarında bir gerçek kökü ve modülü $2.015$ olan iki karmaşık kökü vardır.
:::

::: solution exr:argp-index-picture
@eq:argp-w-points ile $\mathbb{D}$ içindeki çözüm sayısı, $\gamma = C(0, 1)$ için $n(f \circ \gamma, w)$ indisidir. @eq:argp-winding içindeki gibi, görüntü eğrisinin $w$'den çıkan bir ışınla kesişimlerini sayın. $w = 2$ noktası iki ilmeğin arasındadır ve indis $1$'dir. $w = -0.3$ noktası küçük ilmeğin içindedir ve indis $2$'dir. $w = 4$ noktası büyük ilmeğin dışındadır ve indis $0$'dır. $w = -0.3$ için doğrudan kontrol: $f + 0.3$ üçüncü dereceden polinomunun $\mathbb{D}$ içinde $0.82 - 0.15i$ ve $-0.17 - 0.29i$ civarında iki sıfırı, $1.66$ civarında bir sıfırı daha vardır.
:::

::: solution exr:argp-residues
İlk fonksiyon için $f(z) = (z - 1)^2 / \big( (z - i)^3 (z + i)^2 \big)$ yazılır, çünkü $z^2 + 1 = (z - i)(z + i)$ ve bir $z + i$ çarpanı sadeleşir. @prop:argp-log-derivative-residues ile $f'/f$ fonksiyonunun rezidüleri $1$'de $2$, $i$'de $-3$ ve $-i$'de $-2$'dir.

$\sin z/z^3$ için $f'/f = \cot z - 3/z$ olur. $k \ne 0$ olmak üzere $k\pi$ noktalarında rezidüsü $1$ olan basit kutupları vardır. $0$'da rezidü $1 - 3 = -2$'dir, yani $f$'nin $0$'daki kutup mertebesinin eksi işaretlisi.

$\cos(\pi z)$ için $f'/f = -\pi \tan(\pi z)$ olur. $k \in \mathbb{Z}$ olmak üzere $k + 1/2$ noktalarında basit kutupları vardır ve her birinde rezidü $1$'dir.
:::

::: solution exr:argp-quintic
$|z| = 1/2$ üzerinde $|z^5 + 1| \le 1 + 1/32 < 7.5 = |15 z|$ olduğundan $D(0, 1/2)$ içinde tek bir sıfır vardır. $|z| = 3/2$ üzerinde $|z^5 + 1| \le 7.6 + 1 < 22.5 = |15 z|$ olduğundan $D(0, 3/2)$ içinde tek bir sıfır vardır. $|z| = 2$ üzerinde $|15 z + 1| \le 31 < 32 = |z^5|$ olduğundan beş sıfırın hepsi $D(0, 2)$ içindedir. Eşitsizlikler kesin olduğundan üç çemberin hiçbirinde sıfır yoktur. Yani $3/2 < |z| < 2$ dairesel halkasında dört sıfır vardır. Modülleri $1.96$ ve $1.98$'dir, her biri iki kez.
:::

::: solution exr:argp-exp-power
$f(z) = 3z^n$ ve $g(z) = 3z^n - e^z$ olsun. $|z| = 1$ üzerinde $|f - g| = |e^z| = e^{\operatorname{Re} z} \le e < 3 = |f|$. @thm:argp-rouche ile $g$'nin $\mathbb{D}$ içinde mertebeleriyle sayılmış $n$ sıfırı vardır. Bir sıfırda $e^z = 3z^n$ olur, yani $g'(z) = 3n z^{n - 1} - e^z = 3 z^{n - 1} (n - z)$. Burada $g(0) = -1$ olduğundan $z \ne 0$, $|z| < 1$ olduğundan $z \ne n$. Yani $g'(z) \ne 0$ ve $n$ sıfır basit ve birbirinden farklıdır.
:::

::: solution exr:argp-injective-entire
1. Birebir bir fonksiyon sabit değildir. @thm:argp-open-mapping ile $f(\mathbb{D})$ açıktır. $g(z) = f(1/z)$ fonksiyonunun $0$'da esaslı tekil noktası olsun. @thm:laur-casorati-weierstrass ile $g(\{ 0 < |z| < 1 \}) = f(\{ |z| > 1 \})$ kümesi $\mathbb{C}$ içinde yoğundur, yani açık $f(\mathbb{D})$ kümesiyle kesişir. O zaman $|z| > 1 > |w|$ olan bir $z$ ve bir $w$ için $f(z) = f(w)$ olur. Bu, birebirliğe aykırıdır.
2. Demek ki $g$'nin $0$'da kaldırılabilir tekil noktası ya da kutbu vardır. Kaldırılabilirse $f$, $\mathbb{D}$'nin dışında ve $\bar{\mathbb{D}}$ üzerinde sınırlıdır, yani @thm:cif-liouville ile sabittir, bu mümkün değildir. Yani $f$'nin $\infty$'da kutbu vardır ve @thm:laur-entire-polynomial ile polinomdur. Derecesi $d \ge 2$ ise $f - f(0)$'ın mertebeleriyle sayılmış $d$ sıfırı vardır. Birebirlik yalnızca mertebesi $d \ge 2$ olan $0$ sıfırını bırakır, yani $f'(0) = 0$ olur ve bu @prop:argp-univalent-derivative ile çelişir. Yani $d = 1$.
:::

::: solution exr:argp-open-z2
1. $|z| < r$ ise $|z^2| < r^2$. $w = \rho e^{i\theta}$ ve $\rho < r^2$ ise $z = \rho^{1/2} e^{i\theta/2}$ için $z^2 = w$ ve $|z| < r$. Yarım diskte $z = \rho e^{i\theta}$, $0 < \rho < 1$ ve $|\theta| < \pi/2$ olur ve $z^2 = \rho^2 e^{2i\theta}$ için $|2\theta| < \pi$. Bunlar $\mathbb{D}$'nin $(-1, 0]$ yarım doğrusu dışındaki noktalarıdır ve her biri tek bir $z$'den gelir.
2. $|w - a^2| < r(2|a| - r)$ olsun ve $\pm z$, $w$'nin kareköklerini göstersin. $u = z - a$ ve $v = -z - a$ alın. O zaman $uv = a^2 - w$ ve $u + v = -2a$, yani $|u| + |v| \ge 2|a|$. $m = \min(|u|, |v|)$ olsun. $m \ge r$ ise ya $m \le |a|$ ve $t(2|a| - t)$ fonksiyonu $[0, |a|]$ üzerinde arttığı için $|uv| \ge m(2|a| - m) \ge r(2|a| - r)$ olur, ya da $m > |a|$ ve $|uv| \ge m^2 > |a|^2 \ge r(2|a| - r)$ olur. İkisi de $|uv| = |w - a^2| < r(2|a| - r)$ ile çelişir. Yani $w$'nin bir karekökü $D(a, r)$ içindedir.
3. $(-1, 1)$ aralığının görüntüsü $[0, 1)$'dir ve $0$ etrafındaki hiçbir aralık onun içinde değildir. Gerçek durumda karşılığı olmayan adım sayımdır: $f(a)$ yakınındaki $w$ için $f(z) = w$ denkleminin $a$ yakınında @thm:argp-local-form ile $m$ karmaşık çözümü vardır, ama $w < 0$ için $x^2 = w$ denkleminin gerçek çözümü yoktur.
:::

::: solution exr:argp-stable-cubic
$z^3 + 4z^2 + 5z + 2$ için $\Delta_1 = 4$, $\Delta_2 = 20 - 2 = 18$ ve $\Delta_3 = 2 \cdot 18 = 36$. Kararlıdır. Gerçekte $(z + 1)^2 (z + 2)$'dir.

$z^3 + z^2 + 4z + 30$ için $\Delta_2 = 4 - 30 < 0$ olduğundan kararlı değildir. Gerçekte $-3$ bir sıfırdır ve polinom $(z + 3)(z^2 - 2z + 10)$'dur, sıfırları $1 \pm 3i$'dir. Yani $L = 1$ ve $R = 2$. Eksen üzerinde $p(iy) = (30 - y^2) + i y (4 - y^2)$. $y \to -\infty$ için nokta $i$ yönünde $\infty$'a gider, $y \to \infty$ için $-i$ yönünde. Arada pozitif sanal ekseni $y = -\sqrt{30}$'da keser, pozitif gerçek ekseni $y = -2, 0, 2$'de $0$'ın etrafını dolanmadan üç kez keser ve negatif sanal ekseni $y = \sqrt{30}$'da keser. Argüman $\pi/2$'den $-\pi/2$'ye gider, değişim $-\pi = \pi (L - R)$'dir.

$z^4 + 2z^3 + 3z^2 + 2z + 1$ için Hurwitz matrisinin satırları $(2, 2, 0, 0)$, $(1, 3, 1, 0)$, $(0, 2, 2, 0)$ ve $(0, 1, 3, 1)$'dir. Minörler $\Delta_1 = 2$, $\Delta_2 = 4$, $\Delta_3 = 4$ ve $\Delta_4 = 4$'tür, yani kararlıdır. Gerçekte $(z^2 + z + 1)^2$'dir.
:::

::: solution exr:argp-one-root
$e^{z}$ ile çarpın: çözümler $g(z) = e^{\lambda} z - e^{z}$ fonksiyonunun sıfırlarıdır. $f(z) = e^\lambda z$ olsun. $|z| = 1$ üzerinde $|f - g| = |e^z| \le e < e^\lambda = |f|$. @thm:argp-rouche ile $g$'nin $\mathbb{D}$ içinde, $f$ gibi, bir sıfırı vardır. $[0, 1]$ üzerinde $x e^{\lambda - x} - 1$ gerçek fonksiyonu $0$'da $-1$, $1$'de $e^{\lambda - 1} - 1 > 0$ olur. Yani $(0, 1)$ içinde bir sıfırı vardır ve $\mathbb{D}$ içindeki tek çözüm odur.
:::

::: solution exr:argp-principle-direct
$f$, $\bar D(c, r)$ yakınında meromorf olsun ve $C(c, r)$ üzerinde sıfırı ya da kutbu olmasın. Sıfırlar ve kutuplar yalıtılmıştır, yani $\bar D(c, r)$ içinde sonlu sayıdadır ve $r \le |z - c| < r'$ içinde hiçbiri olmayacak bir $r' > r$ vardır. $a_j$, $D(c, r)$ içindeki sıfırlar, $b_k$ da $D(c, r)$ içindeki kutuplar olsun; her biri mertebesi kadar tekrarlansın. O zaman $g = f \prod_k (z - b_k) / \prod_j (z - a_j)$ bu noktalarda kaldırılabilir tekil noktalara sahiptir ve bunlar giderildikten sonra $g$, $D(c, r')$ üzerinde sıfırsız holomorftur. @eq:argp-log-rules ile
$$ \frac{f'}{f} = \frac{g'}{g} + \sum_j \frac{1}{z - a_j} - \sum_k \frac{1}{z - b_k} . $$
$g'/g$ fonksiyonu $D(c, r')$ üzerinde holomorftur, yani $C(c, r)$ üzerindeki integrali @thm:cint-cauchy-disc ile $0$'dır. $|a - c| < r$ için $\oint_{C(c, r)} dz/(z - a) = 2\pi i$, çünkü $C(c, r)$'nin $a$ etrafındaki indisi $1$'dir. Yani $f'/f$ integrali, sıfır sayısı eksi kutup sayısının $2\pi i$ katıdır.
:::

::: solution exr:argp-rouche-symmetric
$\Gamma^*$ üzerinde bir noktada $f(z) = 0$ ise eşitsizlik $|g(z)| < |g(z)|$ verir. Yani $\Gamma^*$ üzerinde $f \ne 0$ ve aynı şekilde $g \ne 0$. $\Gamma^*$ yakınında $h = g/f$ olsun. $|f|$'e bölmek $|1 - h| < 1 + |h|$ verir. $|1 - h| \le 1 + |h|$ üçgen eşitsizliğinde eşitlik ancak ve ancak $-h$, $\ge 0$ olan bir gerçek sayı ise sağlanır. Yani $h$, $\Gamma^*$ üzerinde $(-\infty, 0]$ içinde değer almaz, dolayısıyla $\Gamma^* \subseteq W$ olan bir açık $W$ kümesi üzerinde de almaz. $W$ üzerinde $\operatorname{Log} h$ holomorftur ve türevi $h'/h$'dir. Yani @thm:cint-primitive-integral ile $\oint_\Gamma h'/h \, dz = 0$ olur ve @thm:argp-rouche ispatının sonu $f$ ve $g$ için aynı sayıyı verir.
:::

::: solution exr:argp-open-minimum
Kompakt çember üzerinde $|f - f(a)| > 0$ olduğundan $\delta > 0$. $|w - f(a)| < \delta$ olsun. $C(a, r)$ üzerinde $|f - w| \ge |f - f(a)| - |f(a) - w| > 2\delta - \delta = \delta$, oysa $|f(a) - w| < \delta$. Yani $|f - w|$'nin $\bar D(a, r)$ üzerindeki minimumu $D(a, r)$ içindeki bir noktada alınır. $f - w$'nin $D(a, r)$ içinde sıfırı olmasaydı @cor:cif-minimum-modulus ile $f - w$, $D(a, r)$ üzerinde sabit olurdu ve @thm:cif-identity ile $f$, $U$ üzerinde sabit olurdu. Yani $D(f(a), \delta) \subseteq f(D(a, r))$.

$V \subseteq U$ açık küme ve $a \in V$ için $f - f(a)$ fonksiyonunun sıfırları yalıtılmıştır, yani $\bar D(a, r) \subseteq V$ ve $C(a, r)$ üzerinde $f \ne f(a)$ olan bir $r > 0$ vardır. O zaman $f(V)$, $f(a)$ etrafında bir disk içerir, yani $f(V)$ açıktır.
:::

::: solution exr:argp-hurwitz-integral
$\delta = \min_{C(a, r)} |f| > 0$ olsun. @thm:cif-weierstrass ile kompakt çember üzerinde $f_n \to f$ ve $f_n' \to f'$ düzgün yakınsar. Büyük $n$ için çember üzerinde $|f_n| \ge \delta/2$ ve
$$ \Big| \frac{f_n'}{f_n} - \frac{f'}{f} \Big| = \frac{|f_n' f - f' f_n|}{|f_n| \, |f|} \le \frac{2}{\delta^2} \big( |f_n' - f'| \, |f| + |f'| \, |f - f_n| \big) \to 0 $$
$C(a, r)$ üzerinde düzgün olarak. Yani integraller @thm:cint-estimate ile yakınsar. @thm:argp-argument-principle ile bunlar $f_n$'nin $D(a, r)$ içindeki sıfır sayıları $N_n$'dir ve limit $f$'nin sıfır sayısı $N$'dir. Yakınsak bir tam sayı dizisi bir indisten sonra sabittir, yani büyük $n$ için $N_n = N$.
:::

::: solution exr:argp-szego
1. $j = n - k$ ile
$$ \frac{n!}{(nz)^n} s_n(nz) = \sum_{j = 0}^{n} c_{n, j} \, z^{-j} , \qquad c_{n, j} = \frac{n (n - 1) \cdots (n - j + 1)}{n^j} . $$
Burada $0 \le c_{n, j} \le 1$ ve her sabit $j$ için $c_{n, j} \to 1$. $|z| \ge \rho > 1$ için terimler en çok $\rho^{-j}$'dir, bu toplanabilir bir sınırdır. Yani toplam $|z| \ge \rho$ üzerinde düzgün olarak $\sum_j z^{-j} = 1/(1 - 1/z)$ değerine yakınsar.
2. $k = n + j$ ile
$$ \frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) = \sum_{j \ge 1} d_{n, j} \, z^j , \qquad d_{n, j} = \frac{n^j}{(n + 1) \cdots (n + j)} . $$
Yine $0 < d_{n, j} \le 1$ ve $d_{n, j} \to 1$ olur, ve $|z| \le \rho < 1$ için terimler en çok $\rho^j$'dir. Yani toplam $|z| \le \rho$ üzerinde düzgün olarak $z/(1 - z)$'ye yakınsar.
3. Stirling formülüyle $n! = \sqrt{2\pi n} \, n^n e^{-n} (1 + o(1))$. Yani $\big| (nz)^n/(n! \, e^{nz}) \big| = |z|^n e^{n (1 - \operatorname{Re} z)} (2\pi n)^{-1/2} (1 + o(1))$ ve $n$. kök $|z| e^{1 - \operatorname{Re} z} = |z e^{1 - z}|$ değerine yakınsar.
4. $K$ kümesini kompakt $K_1 = K \cap \{ |z| \ge 1 \}$, $K_2 = K \cap \{ |z| \le 1, |z e^{1 - z}| \le 1 \}$ ve $K_3 = K \cap \{ |z| \le 1, |z e^{1 - z}| \ge 1 \}$ parçalarına ayırın. $K_1$ üzerinde noktalar $|z| \ge \rho > 1$ sağlar ve 1. madde $s_n(nz) = \frac{(nz)^n}{n!} \big( \frac{z}{z - 1} + o(1) \big)$ verir, bu büyük $n$ için $0$ değildir. $K_2$ üzerinde $|z e^{1 - z}| \le q < 1$ ve $|z| \le \rho < 1$ olduğundan 2. ve 3. maddeler gereğince şu eşitlik vardır:
$$ s_n(nz) = e^{nz} \Big( 1 - \frac{(nz)^n}{n! \, e^{nz}} \big( \tfrac{z}{1 - z} + o(1) \big) \Big) , $$
ve parantezdeki ikinci terim $0$'a yakınsar. $K_3$ üzerinde $|z e^{1 - z}| \ge q > 1$ olduğundan $z \ne 0$ ve aynı formül $(nz)^n/n!$'e bölününce $s_n(nz) \, n!/(nz)^n = -z/(1 - z) + o(1)$ verir, bu büyük $n$ için $0$ değildir. Yani $s_n(nz)$'nin sıfırlarının her yığılma noktası eğri üzerinde ya da birim çember üzerindedir. Szegő, $|z| = 1$ yakınında daha ince bir kestirimle yığılma noktalarının tam olarak eğrinin noktaları olduğunu gösterdi, @fig:argp-szego da bunu düşündürür.
:::

::: solution exr:argp-delves-lyness
1. $|z| = r$ için $\frac{z^{p + 1}}{z - a} = \sum_{m \ge 0} a^m z^{p - m}$. $(r\omega^k)^{p - m}$ ifadesinin $k$ üzerinden ortalaması, $N$, $p - m$'yi bölüyorsa $r^{p - m}$, bölmüyorsa $0$'dır. $0 \le p < N$ olduğundan katkı veren indisler $m = p + jN$, $j \ge 0$'dır. Toplam $\sum_j a^{p + jN} r^{-jN} = a^p/(1 - (a/r)^N)$ olur.
2. @eq:argp-log-rules ile $f'/f = \sum_j 1/(z - a_j) + h$ olur, burada $h = g'/g$ ve $g = f / \prod_j (z - a_j)$ fonksiyonunun $D(0, \rho)$ içinde sıfırı yoktur. $c = 0$ ile @eq:argp-trapezoid toplamı, $z_k^{p + 1} f'(z_k)/f(z_k)$ ifadesinin ortalamasıdır. 1. madde gereğince birinci parça $\sum_j a_j^p / (1 - (a_j/r)^N)$ verir. Bu, $s_p$'den en çok $q = \max_j |a_j|/r$ olmak üzere $\sum_j |a_j|^p \, q^N / (1 - q^N)$ kadar farklıdır. İkinci parça, $D(0, \rho)$ üzerinde holomorf ve $H(0) = 0$ olan $H(z) = z^{p + 1} h(z)$ fonksiyonunun ayrık ortalamasıdır. $n = 0$ ve $\rho' < \rho$ yarıçapı ile @prop:cif-trapezoid-error gereğince bu, $M' = \max_{C(0, \rho')} |H|$ olmak üzere en çok $M' (r/\rho')^N / (1 - (r/\rho')^N)$'dir.
3. $s_0$ büyükse 6. adımdaki polinomun derecesi yüksektir ve sıfırları, toplamların hatalarını taşıyan katsayılara duyarlı biçimde bağlıdır. Bu yüzden Delves ve Lyness, her parçada birkaç sıfır kalana kadar diski böler. Bir sıfır çembere yakınsa $q$, $1$'e yakındır ve hata $N$ ile yavaş azalır. Ayrıca sıfırın yakınında $f'/f$ büyüktür, bu yüzden toplamın terimleri doğruluğunu yitirir.
:::

::: solution exr:argp-count-compute
Karelerdeki sıfırlar $h = 1$ için $-0.37$ ve $0.61$, $h = 5$ ve $h = 8$ için ayrıca $4.71$, $h = 9$ için ayrıca $6.26 \pm 8.11 i$ noktalarıdır. Yani gerçek sayılar $2$, $3$, $3$ ve $5$'tir.

1. İkiye bölme kuralıyla fonksiyon, $h = 1, 5, 8$ için hem $n = 1$ hem $n = 4$ ile $26$ ila $68$ değerlendirmeden sonra $2$, $3$, $3$ verir. $h = 9$ ve $n = 1$ için $2$ verir, bu yanlıştır. $n = 4$ ile $60$ değerlendirmeden sonra $5$ verir.
2. İkiye bölmeden $n = 1$ her kare için $0$ verir. $h = 1$ için her $n \ge 2$, $2$ verir. $h = 5$ için $n = 2$ ve $n = 4$, $1$ verir ve $n = 8$, $3$ verir. $h = 8$ için $n = 2$, $1$ verir, $n = 4$, $-1$ verir ve $n = 8$, $3$ verir. $h = 9$ için $n = 2$ ve $n = 4$, $1$ verir ve $n = 8$, $5$ verir.
3. Kural, $f(b)/f(a)$'nın argümanı $\pi/4$'ü aşınca adımı ikiye böler. İki uç değer argüman olarak yakın çıkarsa, bir adımın içinde görüntünün $2\pi$'nin katı kadar dönmesini göremez. Büyük karelerde $e^z$, sağ kenarda $e^{h}$ gibi büyür ve $\arg e^{z} = \operatorname{Im} z$ olduğundan hızlı döner. $h = 9$ ve $n = 1$ için bazı ilk adımlar bu testi yanlış bir argümanla geçer. Daha ince bir başlangıç ya da adımı denetleyen bir $|f'|$ sınırı hatayı giderir.
:::

::: solution exr:argp-lean
`AnalyticOnNhd.is_constant_or_isOpen` teoremi, önbağlantılı bir açık küme üzerinde analitik bir fonksiyonun orada sabit olduğunu ya da açık alt kümeleri açık kümelere gönderdiğini söyler. Bir tam fonksiyon her noktada analitiktir.

```lean
example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (h : ¬ ∃ w, ∀ z, f z = w) :
    IsOpen (Set.range f) := by
  have ha : AnalyticOnNhd ℂ f Set.univ := fun z _ => hf.analyticAt z
  rcases ha.is_constant_or_isOpen isPreconnected_univ with ⟨w, hw⟩ | h2
  · exact absurd ⟨w, fun z => hw z (Set.mem_univ z)⟩ h
  · simpa [Set.image_univ] using h2 Set.univ subset_rfl isOpen_univ
```
:::
