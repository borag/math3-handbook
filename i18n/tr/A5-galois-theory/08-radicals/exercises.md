---
title: Alıştırmalar
source: content/A5-galois-theory/08-radicals/exercises.md
source_hash: "114901af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:kumm-cardano-example {level=1}
$x^3 - 6x - 9$ denklemini Cardano formülüyle (@prop:kumm-cardano) çözün. Üç değerin $(x - 3)(x^2 + 3x + 3)$ çarpanlarına ayırmasıyla uyuştuğunu kontrol edin.
:::

::: exercise exr:kumm-pure-degree {level=1}
$K = \mathbb{Q}(\omega)$ cismi, $-\omega^2$ ilkel altıncı dereceden birim kökünü içerir. $x^6 - 8$ ve $x^6 - 9$ için @thm:kumm-pure teoremindeki $d$ derecesini ve $K$ üzerindeki Galois grubunu bulun. Her durumda polinomu $\mathbb{Q}$ üzerinde çarpanlarına ayırın ve bir $\alpha$ kökü için $\alpha^d \in K$ olduğunu kontrol edin.
:::

::: exercise exr:kumm-ferrari-exercise {level=1}
$x^4 - 4x^2 + 8x - 4$ denklemini Ferrari yöntemiyle (@alg:kumm-ferrari) çözün. @thm:kumm-quartic teoremindeki $R$ kübiğini ve köklerini, iki ikinci dereceden çarpanı ve dört kökü bulun.
:::

::: exercise exr:kumm-norm-examples {level=1}
1. $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$ içinde $17 + 12\sqrt 2$ sayısının normunun 1 olduğunu gösterin ve $17 + 12\sqrt 2 = \gamma/\sigma(\gamma)$ olacak şekilde bir $\gamma$ bulun.
2. $\mathbb{Q}(i)/\mathbb{Q}$ içinde $(-7 + 24i)/25$ için aynısını yapın.
:::

::: exercise exr:kumm-cyclic-quartic {level=2}
$\beta = \sqrt{2 + \sqrt 2}$ olsun ve $L = \mathbb{Q}(\beta)$ alın. $L$'nin $\mathbb{Q}$ üzerinde 4. dereceden bir kök genişlemesi olduğunu gösterin. $\sqrt{2 - \sqrt 2} \in L$ olduğunu gösterin ve $L/\mathbb{Q}$ genişlemesinin grubu 4. mertebeden devirli olan bir Galois genişlemesi olduğunu çıkarın. @thm:kumm-cyclic neden $L$'yi $\mathbb{Q}(\sqrt[4]{a})$ olarak yazmaz?
:::

::: exercise exr:kumm-x6-minus-2 {level=2}
$x^6 - 2$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cisminin derecesinin 12 olduğunu gösterin. Galois grubunun, $a \in (\mathbb{Z}/6)^\times$ olmak üzere $\mathbb{Z}/6$ üzerindeki bütün $k \mapsto ak + b$ dönüşümlerinin grubu olduğunu gösterin. Bölüm grupları değişmeli olan bir alt grup zinciri verin.
:::

::: exercise exr:kumm-x7-minus-3 {level=2}
$x^7 - 3$ polinomunun $\mathbb{Q}$ üzerindeki Galois grubunun mertebesini ve türetilmiş serisini bulun. Hangi alt grubun sabit cismi $\mathbb{Q}(\zeta_7)$'dir, hangisinin sabit cismi $\mathbb{Q}(\sqrt[7]{3})$'tür?
:::

::: exercise exr:kumm-pythagorean-triples {level=2}
1. İki dik kenarın sırası farkıyla, @prop:kumm-pythagorean önermesiyle $(5, 12, 13)$, $(8, 15, 17)$ ve $(20, 21, 29)$ üçlülerini veren aralarında asal $m, n$ sayılarını bulun.
2. $m, n$ aralarında asal ve $m - n$ tek sayı ise $m^2 - n^2$, $2mn$ ve $m^2 + n^2$ sayılarının ortak çarpanı olmadığını gösterin.
:::

::: exercise exr:kumm-casus-x3-3x-1 {level=2}
Cardano formülünü $x^3 - 3x + 1$ denklemine uygulayın. $u^3 = \omega$ olduğunu, yani $u$'nun bir birim kökün küpkökü olduğunu gösterin. $u = e^{2\pi i/9}$ seçin ve üç kökü bulun. @ex:kumm-cyclic-cubic ile karşılaştırın.
:::

::: exercise exr:kumm-norm-f9 {level=2}
$\mathbb{F}_9 = \mathbb{F}_3[i]$ olsun, burada $i^2 = -1$. $\sigma$, $\mathbb{F}_3$ üzerindeki Frobenius otomorfizması olsun. $N(\beta) = \beta^4$ olduğunu gösterin ve normu 1 olan elemanları listeleyin. Her biri için, @thm:kumm-hilbert90 teoreminin vaat ettiği gibi $\beta = \gamma/\sigma(\gamma)$ olacak şekilde bir $\gamma$ bulun.
:::

::: exercise exr:kumm-artin-schreier-fp {level=2}
$p$ bir asal sayı ve $a \in \mathbb{F}_p$, $a \neq 0$ olsun. $x^p - x - a$ polinomunun $\mathbb{F}_p$ üzerinde indirgenemez olduğunu ve parçalanma cisminin $\mathbb{F}_{p^p}$ olduğunu gösterin. @prop:kumm-artin-schreier önermesindeki $\beta \mapsto \beta + 1$ üretecinin Frobenius otomorfizmasının bir kuvveti olduğunu gösterin ve hangi kuvvet olduğunu bulun.
:::

::: exercise exr:kumm-compute-formulas {level=2 compute=true}
$x^3 + x^2 - 2x + 5$ ve $x^3 - 3x^2 + 7$ kübiklerini, $x^4 + x^3 + x^2 + x + 1$ ve $x^4 + 5x^2 + 4$ dördüncü dereceden denklemlerini çözmek için `examples/A5/radicals` paketindeki `Cubic` ve `Ferrari` fonksiyonlarını kullanın. Sonuçları, `TestAgainstNewton` testinin yaptığı gibi `NewtonRoots` ile karşılaştırın. İlk dördüncü dereceden denklem için dört kökün ilkel beşinci birim kökler olduğunu kontrol edin.
:::

::: exercise exr:kumm-lean-x5-minus-2 {level=2 lean=true}
Mathlib, `gal_X_pow_sub_C_isSolvable` lemmasında, $x^n - a$ polinomunun Galois grubunun her cisim üzerinde çözülebilir olduğunu ispatlar. Bu lemmayı, $x^5 - 2$ polinomunun $\mathbb{Q}$ üzerindeki grubunun, yani @prop:kumm-x5-minus-2 önermesindeki $F_{20}$ grubunun çözülebilir olduğunu ispatlamak için kullanın.

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  sorry
```
:::

::: lean exr:kumm-lean-x5-minus-2
:::

::: exercise exr:kumm-xp-minus-a {level=3}
$K$ karakteristiği 0 olan bir cisim, $p$ bir asal sayı ve $a \in K$ olsun. $x^p - a$ polinomunun ya $K$ üzerinde indirgenemez olduğunu ya da $K$ içinde bir kökü olduğunu gösterin. ($\alpha$, bir parçalanma cismindeki bir kök olsun. $0 < d < p$ olmak üzere $d$ dereceli bir monik çarpan $g$ ise, sabit terimi bir $p$. dereceden $\eta$ birim kökü için $\pm\eta\alpha^d$ olur. $ud + vp = 1$ eşitliğini kullanın.)
:::

::: exercise exr:kumm-same-field {level=3}
$p$ bir asal sayı olsun. $K$ karakteristiği 0 olan ve ilkel bir $p$. dereceden birim kök içeren bir cisim olsun. $a, b \in K$ sıfırdan farklı olsun ve $K$ içinde $p$. kuvvet olmasın. Bir genişlemede $\alpha^p = a$ ve $\beta^p = b$ olsun. $K(\alpha) = K(\beta)$ eşitliğinin, ancak ve ancak bir $c \in K$ ve $1 \leq k < p$ olan bir $k$ için $b = a^kc^p$ ise sağlandığını gösterin.
:::

::: exercise exr:kumm-casus {level=3}
$K \subseteq \mathbb{R}$ bir cisim olsun ve $f \in K[x]$ üç gerçek kökü olan indirgenemez bir kübik olsun. $f$'nin hiçbir kökünün, $R \subseteq \mathbb{R}$ olan bir $R/K$ kök genişlemesinde bulunmadığını gösterin. Demek ki @exr:kumm-casus-x3-3x-1 alıştırmasındaki $x^3 - 3x + 1$ gibi indirgenemez bir kübik için Cardano'nun $\mathbb{C}$ üzerinden dolaşımından kaçınılamaz. @ex:kumm-bombelli örneğindeki indirgenebilir kübik için kaçınılabilir, çünkü kökleri $\mathbb{Q}(\sqrt 3)$ içindedir. (Önce $\delta$'yı ekleyin. $\mathbb{R}$ içinde, üsleri asal olan bir kök kulesi ve $f$'nin bir kökünü içeren ilk cismi alın. @exr:kumm-xp-minus-a alıştırmasını kullanın.)
:::

::: exercise exr:kumm-prime-degree {level=3}
$p \geq 5$ bir asal sayı olsun ve $f \in \mathbb{Q}[x]$, tam olarak $p - 2$ gerçek kökü olan $p$ dereceli indirgenemez bir polinom olsun. Bir $p$-devrinin ve bir transpozisyonun $S_p$'yi ürettiğini gösterin; @exr:solv-generate-s5 alıştırması bunu $p = 5$ için yapar. $f$'nin Galois grubunun $S_p$ olduğunu ve $f$'nin köklerle çözülebilir olmadığını çıkarın. Bunu $x^5 - 6x + 3$ polinomuna uygulayın.
:::

::: exercise exr:kumm-ars-magna {level=4 source=cardano1545}
Cardano, Ars Magna'da [@cardano1545] yalnızca Ferrari yönteminin çözebildiği bir problem sordu. 10'u, birinci ile ikincinin çarpımı 6 olacak şekilde, sürekli orantılı üç parçaya bölün.

1. Orta parçaya $x$ deyin. Parçaların $6/x$, $x$ ve $x^3/6$ olduğunu ve $x^4 + 6x^2 + 36 = 60x$ olduğunu gösterin.
2. Ferrari yönteminin $m$ cinsinden kübiğini, onun gerçek kökü $m$'yi dört basamağa kadar ve iki gerçek $x$ çözümünü bulun.
:::

::: exercise exr:kumm-lagrange-quartic {level=4 source=lagrange1771}
Lagrange [@lagrange1771], dördüncü dereceden denklemi, köklerin permütasyonları altında $x_1x_2 + x_3x_4$ ifadesinin aldığı üç değer üzerinden çözdü. $f = x^4 + px^2 + qx + r$ polinomunun kökleri $x_1, \dots, x_4$ olsun ve $\varphi_1 = x_1x_2 + x_3x_4$, $\varphi_2 = x_1x_3 + x_2x_4$ ve $\varphi_3 = x_1x_4 + x_2x_3$ alın.

1. $\theta_i$, @thm:kumm-quartic teoremindeki gibi olmak üzere $\varphi_i = p - \theta_i$ olduğunu gösterin.
2. $\varphi_i$ sayılarının $z^3 - pz^2 - 4rz + 4pr - q^2$ polinomunun kökleri olduğunu çıkarın.
3. $\varphi_1$'in $S_4$ içindeki sabitleyeninin 8. mertebeden bir dihedral grup olduğunu gösterin.
:::
