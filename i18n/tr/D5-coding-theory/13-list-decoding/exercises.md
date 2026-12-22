---
title: "Alıştırmalar"
source: content/D5-coding-theory/13-list-decoding/exercises.md
source_hash: "f8bd03bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ldec-weight {level=1}
$k = 4$ olsun. $x^3 y^2$'nin $(1, k - 1)$-ağırlıklı derecesini bulun. Hangi tek terimlilerin ağırlıklı derecesi 3'tür?
:::

::: exercise exr:ldec-count-six {level=1}
$k = 3$ olsun. Ağırlıklı derecesi en çok 6 olan tek terimlileri sayın ve @eq:ldec-count içindeki kestirimle karşılaştırın.
:::

::: exercise exr:ldec-johnson-sixteen {level=1}
$\operatorname{RS}_q[16, 2]$ için $n - \sqrt{n(k - 1)}$'i hesaplayın. Sonra $J_{16}(15/16)$'yı hesaplayın. Bunların her birinin $q = 16$ için izin verdiği en büyük $e$ yarıçapı nedir?
:::

::: exercise exr:ldec-count-lower {level=2}
$k \ge 2$ ve $D \ge 0$ olsun. Her $m \ge 0$ tam sayısı için $N_k(D) \ge (m + 1)(D + 1) - (k - 1)m(m + 1)/2$ olduğunu ispatlayın. Hangi $m$ için bu bir eşitliktir?
:::

::: exercise exr:ldec-welch {level=2}
$1 < k \le n$ ve $t = \lfloor (n - k)/2 \rfloor$ olsun. $\deg f < k$ olsun ve en çok $t$ tane $i$ indisi için $f(\alpha_i) \ne y_i$ olduğunu varsayın. $(E, N)$, @eq:bwd-welch sisteminin bir çözümü olsun. $N = fE$ olduğunu @prop:ldec-divides önermesinden çıkarın.
:::

::: exercise exr:ldec-product {level=2}
$P, Q \in F[x, y]$ sıfırdan farklı olsun ve $(a, b)$'deki katlılıkları $r$ ve $s$ olsun. $PQ$'nun oradaki katlılığının $r + s$ olduğunu ispatlayın.
:::

::: exercise exr:ldec-range-better {level=2}
$0 \le \delta \le \theta$ için $J_q(\delta) \ge \delta/2 + \delta^2/(8\theta)$ olduğunu ispatlayın.
:::

::: exercise exr:ldec-tree {level=2}
$\mathbb{F}_5$ üzerinde $Q = (y - 1 - x)(y - 1 - 2x)(y - 3)$ için, $k = 2$ ile @alg:ldec-roth-ruckenstein algoritmasını elle çalıştırın. Her $s$ için kaç çağrı vardır?
:::

::: exercise exr:ldec-unfold {level=2}
Parametreleri $n$, $k$ ve $m$ olan katlanmış bir Reed-Solomon kodunun bir kelimesinin $n/m$ harfinden $e$ tanesi yanlıştır. $e/(n/m) < 1 - \sqrt{(k - 1)/n}$ ve $k \ge 2$ ise @alg:ldec-gs algoritmasının iletiyi nasıl bulduğunu gösterin.
:::

::: exercise exr:ldec-lean {level=2 lean=true}
Mathlib ile Lean 4'te $p \ne 0$, bir cisim üzerinde bir polinom ve $a$, katlılığı en az $r$ olan bir kök olsun. $(x - a)^r$'nin $p$'yi böldüğünü `Polynomial.le_rootMultiplicity_iff` ile ispatlayın. Mathlib 0 polinomuna 0 kök katlılığını verir. O zaman denkliğin hangi yönü $p = 0$ için yanlıştır?
:::

::: exercise exr:ldec-mean {level=3}
$c_1, \dots, c_M$, $A^n$'nin, $1 \le d \le \theta n$ olmak üzere, herhangi ikisinin uzaklığı en az $d$ olan kelimeleri olsun. $y \in A^n$ olsun ve $e$, $M$ tane $d(c_i, y)$ uzaklığının ortalaması olsun. $e < n J_q(d/n)$ ise @eq:ldec-johnson içindeki birinci eşitsizliği bu $e$ için ispatlayın. İspat neden $qdn$ sınırını vermez?
:::

::: exercise exr:ldec-random-linear {level=3}
$0 < \rho < \theta$, $0 < \varepsilon < 1 - h_q(\rho)$, $k = \lfloor (1 - h_q(\rho) - \varepsilon)n \rfloor \ge 1$ ve $s = \lceil 1/\varepsilon \rceil + 1$ olsun. Bir $G \in \mathbb{F}_q^{k \times n}$ matrisini düzgün dağılımla rastgele seçin. En az $1 - q^{-\varepsilon n}$ olasılıkla, yarıçapı $\lfloor \rho n \rfloor$ olan her yuvarın $mG$'yi $q^s$'den az $m \in \mathbb{F}_q^k$ iletisi için içerdiğini ispatlayın.
:::

::: exercise exr:ldec-list-count {level=3}
$k \ge 2$ olsun ve $t$, $t^2 > 2n(k - 1)$ olan bir pozitif tam sayı olsun. Derecesi $k$'den küçük olan polinomlardan en çok $2n/t$ tanesinin $y$ ile en az $t$ yerde uyuştuğunu, hiçbir $Q$ polinomu kullanmadan ispatlayın.
:::

::: exercise exr:ldec-soft {level=3}
$k \ge 2$ olsun. $\beta \in \mathbb{F}_q$ olan her $(\alpha_i, \beta)$ ikilisi için bir $m_{i\beta} \ge 0$ tam sayısı verilsin. $Q \ne 0$'ın ağırlıklı derecesi en çok $D$ olsun ve bütün $i$ ve $\beta$ için $(\alpha_i, \beta)$'daki katlılığı en az $m_{i\beta}$ olsun.

1. $\deg f < k$ ve $\sum_i m_{i, f(\alpha_i)} > D$ ise $y - f(x)$'in $Q$'yu böldüğünü ispatlayın.
2. Kaç doğrusal koşul vardır? Hangi $m_{i\beta}$'lar @thm:ldec-multiplicity teoremini verir?
:::

::: exercise exr:ldec-compute {level=3 compute=true}
$(n, k) = (16, 2)$, $(32, 4)$, $(64, 4)$ ve $(255, 32)$ için @alg:ldec-parameters algoritmasını $r = 1, \dots, 400$ ile çalıştırın. Ortaya çıkan her yarıçap için en küçük $r$'yi verin. $n - \sqrt{n(k - 1)}$ ile karşılaştırın. Sonra $\operatorname{RS}_{16}[16, 2]$'nin rastgele bir kelimesini 11 hatayla (1 tohumuyla) çözün ve listeyi yazdırın.
:::

::: exercise exr:ldec-paper {level=4 source=guruswamisudan1999}
$T \subseteq \mathbb{F}_q^2$, $N \ge 1$ noktalı bir küme olsun; burada birkaç noktanın birinci koordinatı aynı olabilir. $k \ge 2$ olsun ve $t$, $t^2 > N(k - 1)$ olan bir pozitif tam sayı olsun.

1. İki özelliği olan açık $r$ ve $D$ değerleri verin. Birincisi, ağırlıklı derecesi en çok $D$ olan ve $T$'nin her noktasındaki katlılığı en az $r$ olan bir $Q \ne 0$ polinomu vardır. İkincisi, $\deg f < k$ ise ve $f$'nin grafiği $T$'nin en az $t$ noktasını içeriyorsa $y - f(x)$ böyle her $Q$'yu böler.
2. Böyle $f$'lerin sayısının $Nt$'den küçük olduğunu ispatlayın.
3. Makaledeki parametre seçimini bulun ve onu sizinkiyle karşılaştırın.
:::
