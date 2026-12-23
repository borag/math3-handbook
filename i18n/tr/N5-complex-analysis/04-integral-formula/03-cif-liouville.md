---
title: Cauchy kestirimleri ve Liouville teoremi
source: content/N5-complex-analysis/04-integral-formula/03-cif-liouville.md
source_hash: "c88a650c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:cif-coefficients katsayı formülü, Bölüm 3'teki uzunluk kestirimiyle birlikte, holomorf bir fonksiyonun bir noktadaki türevlerini onun bir çember üzerindeki büyüklüğüyle sınırlar. Bu sınır, bir tam fonksiyonun sabit olmadıkça sınırlı kalamayacağını göstermek için yeterince güçlüdür.

## Kestirimler

::: theorem thm:cif-estimates (Cauchy kestirimleri)
$f$, $\bar D(a, r)$ kümesini içeren bir açık küme üzerinde holomorf olsun ve $M_r$, $|f|$ fonksiyonunun $C(a, r)$ üzerindeki en büyük değeri olsun. O zaman her $n \ge 0$ için
$$ |f^{(n)}(a)| \le \frac{n! \, M_r}{r^n} , \qquad |a_n| \le \frac{M_r}{r^n} . $$ {#eq:cif-estimates}
:::

::: proof
Çember üzerinde $|f(\zeta)/(\zeta - a)^{n + 1}| \le M_r / r^{n + 1}$ olur ve çemberin uzunluğu $2\pi r$'dir. @eq:cint-estimate uzunluk kestirimini @eq:cif-coefficients formülüne uygularsak $|a_n| \le \frac{1}{2\pi} \cdot 2\pi r \cdot M_r / r^{n + 1} = M_r / r^n$ elde ederiz. $n!$ ile çarpın.
:::

::: lean thm:cif-estimates
:::

Bu sınırlara **Cauchy kestirimleri** (Cauchy's estimates) denir. Yarıçapı $r$ olan bir disk üzerinde $M$ ile sınırlı bir fonksiyonun Taylor katsayılarının en az $M r^{-n}$ kadar hızlı azaldığını söylerler. Gerçek bir fonksiyon bir aralıkta küçük olduğu hâlde çok büyük türevlere sahip olabilir: $\varepsilon \sin(x/\varepsilon^2)$ fonksiyonunun büyüklüğü en çok $\varepsilon$'dur ama $0$'daki türevi $1/\varepsilon$'dur. Holomorf fonksiyonlarda bu olamaz.

::: example ex:cif-estimates ($e^z$ için kestirimler)
$f = e^z$ ve $a = 0$ için $|e^z| = e^{\operatorname{Re} z}$ fonksiyonunun $C(0, r)$ üzerindeki maksimumu $e^r$'dir. Böylece @eq:cif-estimates her $r > 0$ için $1/n! = |a_n| \le e^r / r^n$ verir. Sağ taraf $r = n$ noktasında en küçüktür ve orada $e^n / n^n$ olur. Bu, $n! \ge n^n e^{-n}$ biçiminde bir alt sınırdır. Stirling formülünün zayıf bir biçimidir ve $\sqrt n$ mertebesinde bir çarpan farkıyla doğrudur.
:::

## Liouville teoremi

$n = 1$ için kestirimi sınırlı bir tam fonksiyona uygulayın. $M$ sınırı her çemberde aynıdır ve yarıçap istediğimiz kadar büyük olabilir. @fig:cif-liouville üç çemberde $M/R$ sınırını gösteriyor.

::: figure fig:cif-liouville {fig=n5-cif-liouville width=1}
(a) Bir $a$ noktası çevresinde yarıçapı $1$, $2$ ve $3$ olan çemberler. (b) $\mathbb{C}$ üzerinde $|f| \le M$ ise yarıçapı $R$ olan çember $|f'(a)| \le M/R$ verir. Grafik bu sınırı $M = 1$ için gösterir ve $1$, $1/2$, $1/3$ değerleri işaretlidir. $R$ büyüdükçe sınır $0$'a yakınsar, bu yüzden $f'(a) = 0$ olur.
:::

::: theorem thm:cif-liouville (Liouville teoremi)
Sınırlı bir tam fonksiyon sabittir.
:::

::: proof
Her $z$ için $|f(z)| \le M$ olsun. Her $a$ ve her $R > 0$ için $n = 1$ ile @eq:cif-estimates, $|f'(a)| \le M/R$ verir. $R \to \infty$ alın: o zaman $f'(a) = 0$ olur. Böylece $\mathbb{C}$ üzerinde $f' = 0$ olur ve @thm:hol-zero-derivative gereğince $f$ sabittir.
:::

::: lean thm:cif-liouville
:::

Bu, **Liouville teoremi**dir (Liouville's theorem). Gerçek fonksiyonlar için geçerli değildir: $\sin x$ ve $1/(1 + x^2)$ fonksiyonları $\mathbb{R}$ üzerinde sınırlıdır ve her mertebeden türevleri vardır. Karmaşık düzlemde $|\sin(iy)| = \sinh |y|$ sınırsızdır ve $1/(1 + z^2)$ tam fonksiyon değildir. $\mathbb{R}$ üzerinde sınırlı ve sabit olmayan bir fonksiyonun bütün $\mathbb{C}$ üzerine holomorf bir genişlemesi olamaz.

Aynı ispat daha büyük $n$ ile, polinom hızıyla büyüyen bir tam fonksiyonun polinom olduğunu gösterir.

::: proposition prop:cif-polynomial-growth (Polinom hızıyla büyüyen tam fonksiyonlar)
$f$ tam fonksiyon olsun ve $|f(z)| \le A + B |z|^N$ eşitsizliğini her $z$ için sağlayan $A$, $B$ sabitleri ile bir $N \ge 0$ tam sayısı bulunsun. O zaman $f$, derecesi en çok $N$ olan bir polinomdur.
:::

::: proof
@thm:cif-analytic gereğince bütün $\mathbb{C}$ üzerinde $f(z) = \sum_n a_n z^n$ olur. $n > N$ için $C(0, R)$ üzerindeki kestirim $|a_n| \le (A + B R^N)/R^n$ verir ve bu, $R \to \infty$ iken $0$'a yakınsar. Böylece $n > N$ için $a_n = 0$ olur.
:::

::: lean prop:cif-polynomial-growth
:::

## Cebirin temel teoremi

S23, derecesi en az $1$ olan her polinomun karmaşık bir kökü olduğunu, yani cebirin temel teoremini söyler. Liouville teoremi kısa bir ispat verir. Bu ispatı teoremin ifadesinden ayırt etmek için **temel teoremin Liouville ispatı** (Liouville's proof of the fundamental theorem) diye adlandırıyoruz.

::: theorem thm:cif-fta (Cebirin temel teoremi)
Karmaşık katsayılı, $n \ge 1$ ve $c_n \neq 0$ olan her $p(z) = c_n z^n + \dots + c_1 z + c_0$ polinomunun $\mathbb{C}$ içinde bir kökü vardır. Dolayısıyla bazı $z_1, \dots, z_n \in \mathbb{C}$ için $p(z) = c_n (z - z_1) \cdots (z - z_n)$ olur.
:::

::: proof
$p$'nin kökü olmadığını varsayın. O zaman $f = 1/p$ tam fonksiyondur. $|z| \ge 1$ için
$$ |p(z)| \ge |c_n| |z|^n - \big( |c_{n-1}| + \dots + |c_0| \big) |z|^{n-1} = |z|^{n-1} \big( |c_n| |z| - S \big) , $$
burada $S = |c_{n-1}| + \dots + |c_0|$'dır. Böylece $|z| \ge R = \max(1, 2S/|c_n|)$ iken $|p(z)| \ge |c_n| |z|^n / 2$ olur ve orada $|f(z)| \le 2/|c_n|$ olur. Kompakt $\bar D(0, R)$ diski üzerinde sürekli $f$ fonksiyonu da sınırlıdır (@thm:mcont-extreme-value). Demek ki $f$ sınırlı bir tam fonksiyondur ve @thm:cif-liouville gereğince sabittir. O zaman $p$ sabit olur ve bu, $n \ge 1$ ile $c_n \neq 0$ koşullarıyla çelişir.

Çarpanlara ayırma için $z_1$ bir kök olsun. $z - z_1$'e bölmek, derecesi $n - 1$ ve baş katsayısı aynı olan bir $q$ ile $p(z) = (z - z_1) q(z)$ verir. $n$ üzerinden tümevarım ispatı tamamlar.
:::

::: lean thm:cif-fta
:::

İspat, $p$'nin sonsuzdaki büyüklüğünü gösterir ve köklerin nerede olduğu hakkında hiçbir şey söylemez. Bölüm 7, bir eğrinin içindeki kökleri argüman ilkesiyle sayar ve Rouché teoremiyle bulur.

::: check chk:cif-liouville
1. $f$, $\bar D(0, 2)$ kümesinin bir komşuluğunda holomorf olsun ve $C(0, 2)$ üzerinde $|f| \le 5$ olsun. $|f'(0)|$, $|f''(0)|$ ve $|f^{(10)}(0)|$ için birer sınır bulun.
2. $f$ tam fonksiyon olsun ve $|f(z)| \le 3 + |z|^2$ olsun. $f$ ne olabilir? İki örnek verin.
3. $f$ tam fonksiyon olsun ve her $z$ için $|f(z)| \ge 1$ olsun. $f$'nin sabit olduğunu gösterin.
:::
