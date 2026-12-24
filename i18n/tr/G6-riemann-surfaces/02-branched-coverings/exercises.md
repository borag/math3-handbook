---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/02-branched-coverings/exercises.md
source_hash: "5e6f0159"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:brc-rational-degree {level=1}
$\mathbb{P}^1$ üzerinde $f(z) = (z^3 - 1)/(z^2 + 1)$ olsun.

1. $\deg f$'yi @prop:brc-rational-degree ile bulun.
2. $f^{-1}(\infty)$ lifini ve onun üzerindeki katlılıkları bulun ve toplamlarının $\deg f$ olduğunu kontrol edin.
:::

::: exercise exr:brc-joukowski {level=1}
$\mathbb{P}^1$ üzerinde $f(z) = z + 1/z$ olsun.

1. $\deg f$'yi, dallanma noktalarını ve dal noktalarını bulun.
2. $f$ için @eq:brc-riemann-hurwitz eşitliğini kontrol edin.
:::

::: exercise exr:brc-sextic {level=1}
$X$, $y^2 = x^6 - 1$'in yüzeyi olsun. $x \colon X \to \mathbb{P}^1$'in dal noktalarını, $X$'in $\infty$'un üzerindeki noktalarını ve $X$'in cinsini bulun.
:::

::: exercise exr:brc-degree-one {level=1}
1. Kompakt Riemann yüzeylerinin derecesi $1$ olan bir holomorf dönüşümünün biholomorf olduğunu gösterin.
2. $\mathbb{P}^1$'den bir $\mathbb{C} / \Lambda$ simidine giden, sabit olmayan hiçbir holomorf dönüşüm olmadığını gösterin.
:::

::: exercise exr:brc-fibre-count {level=2}
$f \colon X \to Y$, derecesi $n$ olan dallanmış bir örtü olsun.

1. $q$'nun üzerindeki lifin $n - \sum_{p \in f^{-1}(q)} (e_p - 1)$ noktası olduğunu gösterin.
2. Her $q \in Y$'nin öyle bir $V$ komşuluğu olduğunu gösterin ki $V$'nin üzerindeki her lifin en az $q$'nun üzerindeki lif kadar noktası olsun.
:::

::: exercise exr:brc-trigonal {level=2}
$X$, $y^3 = x^4 - 1$'in yüzeyi olsun. $x \colon X \to \mathbb{P}^1$'in, $x^4 = 1$'in dört kökünün üzerindeki ve $\infty$'un üzerindeki katlılıklarını bulun ve $X$'in cinsinin $3$ olduğunu gösterin.
:::

::: exercise exr:brc-fermat-quotient {level=2}
$C_d$, $x^d + y^d = z^d$ Fermat eğrisi ve $G$, $a^d = b^d = 1$ olan $(x : y : z) \mapsto (a x : b y : z)$ dönüşümlerinin grubu olsun.

1. $G$'nin mertebesinin $d^2$ olduğunu, $C_d$ üzerinde etki ettiğini ve $(x : y : z) \mapsto (x^d : z^d)$ dönüşümünün $G$'nin yörüngeleri üzerinde sabit olduğunu gösterin.
2. $C_d$'nin sabitleyeni aşikâr olmayan noktalarını ve etkinin imzasını bulun.
3. $C_d$'nin cinsini @eq:brc-quotient-rh ile bulun.
:::

::: exercise exr:brc-cubic-monodromy {level=2}
$\mathbb{P}^1$ üzerinde $f(z) = z^3 - 3z$ olsun.

1. $f$'nin dallanma noktalarını, katlılıklarıyla birlikte, ve dal noktalarını bulun.
2. $0$ taban noktasıyla, sonlu iki dal noktasındaki yerel monodromilerin transpozisyon olduğunu ve çarpımlarının bir $3$-devir olduğunu gösterin. $\sigma_\infty$ hangi permütasyondur?
:::

::: exercise exr:brc-wp-prime {level=2}
$E = \mathbb{C}/\Lambda$ olsun ve $\wp'$'yü bir $E \to \mathbb{P}^1$ dönüşümü olarak görün.

1. $\deg \wp' = 3$ olduğunu gösterin ve $e_0$'ı bulun.
2. @eq:brc-riemann-hurwitz ile, öteki dallanma noktalarının toplama $4$ kattığını ve bunların, $e_p - 1$ sıfırın mertebesi olmak üzere, $\wp''$'nün sıfırları olduğunu gösterin.
:::

::: exercise exr:brc-equal-genus {level=2}
$f \colon X \to Y$, cinsi $g$ olan kompakt Riemann yüzeylerinin dallanmış bir örtüsü olsun.

1. $g \ge 2$ ise $f$'nin biholomorf olduğunu gösterin.
2. $g = 1$ ise $f$'nin dallanma noktası olmadığını gösterin.
3. $g = 0$ ve $\deg f = 2$ olan bir dönüşüm verin.
:::

::: exercise exr:brc-cells {level=3}
Bu alıştırma @thm:brc-riemann-hurwitz teoremini, yükseltilmiş bir üçgenlemenin yerine G5'i koyarak, ikinci bir yolla ispatlar. $D_b$'ler, @eq:brc-over-disc içindeki gibi, $b \in B$ dal noktalarının çevresinde küçük, ayrık kapalı diskler olsun.

1. $Y'$, $Y$'den $D_b$'lerin içlerinin çıkarılmasıyla elde edilen küme ve $X' = f^{-1}(Y')$ olsun. $f \colon X' \to Y'$'nin $n$ yapraklı bir örtü olduğunu gösterin.
2. $\chi(Y') = 2 - 2h - |B|$ ve $\chi(X') = 2 - 2g - |f^{-1}(B)|$ olduğunu gösterin.
3. @eq:brc-riemann-hurwitz eşitliğini ispatlamak için @prop:cell-covering-euler önermesini kullanın.
:::

::: exercise exr:brc-plane-curve {level=3}
@prop:brc-plane-curve-genus ispatının ayrıntılarını doldurun.

1. $O$'nun ve koordinatların, $O \notin C$ olacak ve $(1 : 0)$, $\pi$'nin bir dal noktası olmayacak biçimde seçilebileceğini gösterin.
2. $G = F_y / z^{d-1}$'in, $C$ üzerinde, $(1 : 0)$'ın üzerindeki her noktada $d - 1$ mertebeli bir kutbu olan bir meromorf fonksiyon olduğunu gösterin.
3. $C$'nin $z \ne 0$ olan bir $p$ noktasında $G$'nin mertebesinin $e_p - 1$ olduğunu gösterin.
4. $G$'nin, mertebeleriyle sayıldığında, sıfırlarının sayısının neden kutuplarının sayısına eşit olduğunu açıklayın.
:::

::: exercise exr:brc-genus-two {level=3}
$X$'in cinsi $2$ olsun.

1. $X$'in, mertebesi bir $p$ asalı olan bir otomorfizmasının en çok $2 + 4/(p - 1)$, dolayısıyla en çok $6$ sabit noktası olduğunu gösterin.
2. $X$, $y^2 = x(x^4 - 1)$'in yüzeyi ve $\varphi(x, y) = (i x, e^{\pi i / 4} y)$ olsun. $\varphi$'nin, $\varphi^4 = \iota$ olan, $X$'in $8$ mertebeli bir otomorfizması olduğunu gösterin.
3. $\langle \varphi \rangle$'nin etkisinin imzasını bulun ve @eq:brc-quotient-rh eşitliğini kontrol edin.
:::

::: exercise exr:brc-hurwitz-next {level=3}
$G$, cinsi $g \ge 2$ olan bir yüzey üzerinde $|G| < 84 (g - 1)$ ile etki etsin. $|G| \le 48 (g - 1)$ olduğunu gösterin ve $|G| = 48 (g - 1)$ ile $|G| = 40 (g - 1)$ olan imzaları bulun.
:::

::: exercise exr:brc-hurwitz1891 {level=4 source=hurwitz1891a}
Hurwitz, $\mathbb{P}^1$'in dal noktaları verilmiş dallanmış örtülerini, permütasyon listelerini sayarak saydı.

1. $B$ sonlu olsun ve boş olmasın. Derecesi $2$ ve dal kümesi tam olarak $B$ olan dallanmış bir örtünün ancak ve ancak $|B|$ çift sayı ise var olduğunu ve biricik olduğunu gösterin.
2. $B$'nin dört noktası olsun. $S_3$ içindeki, çarpımı $1$ olan ve geçişli bir grup üreten dört transpozisyonluk listeleri sayın. İzomorfizma farkıyla, $B$'nin her noktasının üzerinde basit bir dallanma noktası olan, derecesi $3$ olan $4$ örtü bulunduğunu gösterin.
3. Bu örtülerin cinsini bulun.
:::

::: exercise exr:brc-macbeath1965 {level=4 source=macbeath1965}
Hurwitz grubu, $a^2 = b^3 = (ab)^7 = 1$ olan $a$ ve $b$ ile üretilen sonlu bir $G \ne 1$ grubudur.

1. Bir Hurwitz grubunun komütatör alt grubuna eşit olduğunu gösterin.
2. Bir $G$ Hurwitz grubunun, cinsi $1 + |G|/84$ olan kompakt bir Riemann yüzeyi üzerinde etki ettiğini göstermek için @thm:brc-existence teoremini kullanın.
3. $\operatorname{PSL}(2, \mathbb{F}_8)$ grubu $504$ mertebeli bir Hurwitz grubudur. Yüzeyinin cinsini bulun.
:::

::: exercise exr:brc-compute {level=2 compute=true}
Go paketi `monodromy` ile, $y^2 = x^5 - 1$'in ve $x^4 + y^4 = 1$'in köklerini, dal noktalarının çevresindeki standart ilmekler boyunca izleyin. Yerel monodromileri bildirin, çarpımlarının $1$ olduğunu kontrol edin ve cinsleri @alg:brc-genus ile hesaplayın.
:::

::: exercise exr:brc-lean-klein {level=2 lean=true}
Klein kuartiğinin $168$ otomorfizması vardır ve bölüm uzayının üç dal noktasının üzerinde, $e = 2$, $3$ ve $7$ olan $84$, $56$ ve $24$ nokta bulunur. $2 \cdot 3 - 2 = 168 \cdot (-2) + 84 \cdot 1 + 56 \cdot 2 + 24 \cdot 6$ Riemann-Hurwitz sayımını Lean'de `norm_num` ile kontrol edin.

```lean
import Mathlib.Tactic.NormNum

example : (2 * 3 - 2 : ℤ) = 168 * (-2) + 84 * 1 + 56 * 2 + 24 * 6 := by
  sorry
```
:::
