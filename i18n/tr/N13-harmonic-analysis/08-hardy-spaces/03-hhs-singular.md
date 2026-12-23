---
title: "Yeniden tekil integraller"
source: content/N13-harmonic-analysis/08-hardy-spaces/03-hhs-singular.md
source_hash: "d94efff1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Calderón-Zygmund operatörü $L^1$'i yalnızca zayıf $L^1$'e götürür. $H^1$ üzerinde sınır güçlüdür.

::: theorem thm:hhs-singular ($H^1$'den $L^1$'e) {lean="none: new; Mathlib has no singular integrals and no Hardy spaces"}
$T$, $L^2(\mathbb{R}^n)$ üzerinde $\lVert Tf \rVert_2 \le A \lVert f \rVert_2$ olan bir doğrusal operatör olsun ve köşegenin dışında, Hörmander koşulunu aynı $A$ sabitiyle sağlayan bir $K$ çekirdeği olsun. $f \in H^1(\mathbb{R}^n)$ için $Tf$, $T$'nin $L^1(\mathbb{R}^n)$'ye genişlemesinin değeri olsun (@thm:hcz-weak). O zaman
$$ \lVert Tf \rVert_1 \le C_n \, A \, \lVert f \rVert_{H^1} , \qquad C_n = 1 + (2 \sqrt n)^{n/2} . $$ {#eq:hhs-singular}
:::

@eq:hcz-kernel-hormander gereğince teorem her Calderón-Zygmund operatörü için, özel olarak $H$ ve $R_j$ Riesz dönüşümleri için geçerlidir. Bir atom için, küpünün yakınında $L^2$ üzerindeki sınırı, ondan uzakta $\int a = 0$'ı kullanırız. İkinci bir adım atomlardan toplamlara geçer.

::: proof
*Atomlar.* $a$, merkezi $z$ olan kapalı $Q$ küpü üzerinde bir atom olsun. O zaman $\lVert a \rVert_2 \le |Q|^{-1/2}$'dir. Cauchy-Schwarz eşitsizliği gereğince $\int_{Q^*} |Ta| \, dx \le |Q^*|^{1/2} \, A \, \lVert a \rVert_2 \le (2 \sqrt n)^{n/2} A$'dır.

$x \notin Q^*$ ve $y \in Q$ olsun. O zaman $|x - z| > \sqrt n \, \ell(Q) \ge 2 |y - z|$'dir. Böyle hemen her $x$ için @eq:hcz-off-diagonal $Ta(x) = \int_Q K(x, y) a(y) \, dy$ verir. $\int a = 0$ olduğundan $K(x, y)$'den $K(x, z)$'yi çıkarabiliriz. Demek ki Tonelli teoremi ve @eq:hcz-hormander gereğince
$$ \int_{\mathbb{R}^n \setminus Q^*} |Ta| \, dx \le \int_Q |a(y)| \int_{|x - z| > 2|y - z|} |K(x, y) - K(x, z)| \, dx \, dy \le A \, \lVert a \rVert_1 \le A . $$
Birlikte, her atom için $\lVert Ta \rVert_1 \le C_n A$'dır.

*Toplamlar.* $f = \sum_j c_j a_j$ bir atomik ayrışım, $f_m$ ilk $m$ terimin toplamı olsun. O zaman $L^1$'de $f_m \to f$'dir, dolayısıyla @lem:hcz-extension gereğince ölçüde $Tf_m \to Tf$'dir. Öte yandan $Tf_m = \sum_{j \le m} c_j Ta_j$'dir ve bu, $L^1$'de $\lVert g \rVert_1 \le C_n A \sum_j |c_j|$ olan bir $g$ fonksiyonuna yakınsar. Ölçüde limitler biriciktir, dolayısıyla $Tf = g$'dir. Bütün ayrışımlar üzerinden infimum alın.
:::

## Atomlar üzerinde bir sınır neden yetmez?

$T$, atomların sonlu doğrusal bileşimleri üzerinde doğrusal olsun ve bütün $a$ atomları için $\lVert Ta \rVert_1 \le 1$ olsun. $f = \sum_j c_j a_j$ sonlu bir toplamsa $\lVert Tf \rVert_1 \le \sum_j |c_j|$'dir. Ama $\lVert f \rVert_{H^1}$ sonsuz toplamlar üzerinden de alınan bir infimumdur ve sonlu toplamlar üzerinden infimum çok daha büyük olabilir. Bownik bir örnek verdi [@bownik2005]: $H^1$'in yoğun bir alt uzayı üzerinde, bütün atomlar üzerinde ortak bir sabitle sınırlı olan, ama $H^1$'e sınırlı bir genişlemesi olmayan bir doğrusal fonksiyonel. Demek ki sonsuz toplamlar için $T \big( \sum_j c_j a_j \big) = \sum_j c_j T a_j$'yi veren ikinci bir olgu gerekir. Tekil integraller için bu olgu $L^1$ üzerindeki zayıf sınırdır. $L^2$ üzerindeki sınır yetmez, çünkü $f_m$'nin $L^2$'de yakınsaması gerekmez.

::: check chk:hhs-singular
1. İspat $\int a = 0$'ı nerede kullanır?
2. @thm:hhs-singular teoremini birim dönüşüme uygulayın. Ne söyler?
3. $f \in H^1(\mathbb{R})$ olsun. $\int_{|x| > R} |Hf| \, dx$ büyük $R$ için neden küçüktür, ama büyüklüğü genel olarak neden $\frac1R$ değildir?
:::
