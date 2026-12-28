---
title: Paralel yüzeyler
source: content/G3-curves-and-surfaces/06-gauss-curvature/06-gcv-parallel.md
source_hash: "92d57ac1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin her noktasını normali boyunca aynı $t$ uzaklığı kadar kaydırın. Noktalar, birincisine paralel yeni bir yüzey oluşturur. Bu yüzey, kalınlığı $t$ olan bir boya tabakasının yüzeyi gibidir. Yüzeyin alanı ve tabakanın hacmi $t$ cinsinden polinomlardır ve katsayıları alan, toplam ortalama eğrilik ve toplam Gauss eğriliğidir. Bu, ortalama eğriliğe kendine özgü bir anlam kazandırır.

## Paralel bir yüzeyin eğrilikleri

::: definition def:gcv-parallel-surface (Paralel yüzey)
$S$, birim normali $\mathbf{N}$ olan yönlendirilmiş bir yüzey olsun ve $t$ bir sayı olsun. $\mathbf{p} + t\,\mathbf{N}(\mathbf{p})$, $\mathbf{p} \in S$ noktalarının $S^t$ kümesine, $S$ için $t$ uzaklığındaki **paralel yüzey** (parallel surface) denir. $S$'nin bir $\mathbf{x}$ haritası $\mathbf{x}^t = \mathbf{x} + t\,\mathbf{N}$ dönüşümünü verir.
:::

::: lean def:gcv-parallel-surface
:::

::: proposition prop:gcv-parallel (Paralel bir yüzeyin eğrilikleri) {lean="none: this library has only the area formula at one point, not the curvatures of the parallel surface"}
Harita normaliyle alınan bir haritada şu eşitlik geçerlidir:
$$ \mathbf{x}^t_u \times \mathbf{x}^t_v = \big( 1 - 2Ht + Kt^2 \big)\, \mathbf{x}_u \times \mathbf{x}_v . $$ {#eq:gcv-parallel-area}
$1 - 2Ht + Kt^2 > 0$ olan yerlerde $\mathbf{x}^t$ dönüşümü regülerdir, $\mathbf{x}^t(u, v)$ noktasındaki harita normali $\mathbf{N}(u, v)$'dir ve asli eğrilikleri aynı asli doğrultularda $k_i/(1 - tk_i)$'dir. Dolayısıyla
$$ K^t = \frac{K}{1 - 2Ht + Kt^2} , \qquad H^t = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$ {#eq:gcv-parallel}
:::

::: proof
$\mathbf{N}_u = -W\mathbf{x}_u$ olduğundan $\mathbf{x}^t_u = (I - tW)\,\mathbf{x}_u$ ve $\mathbf{x}^t_v = (I - tW)\,\mathbf{x}_v$ olur. Burada $I$, $T_{\mathbf{p}}S$ üzerindeki birim dönüşümdür. @lem:gcv-normal-cross ispatındaki gibi, bunların vektörel çarpımı $\det(I - tW)\,\mathbf{x}_u \times \mathbf{x}_v$'dir. Asli doğrultulardan oluşan bir tabanda $\det(I - tW) = (1 - tk_1)(1 - tk_2) = 1 - 2Ht + Kt^2$ olur.

Bu çarpan pozitif olan yerlerde $\mathbf{x}^t_u$ ve $\mathbf{x}^t_v$, $T_{\mathbf{p}}S$ içinde yer alır ve vektörel çarpımları $\mathbf{N}$'nin pozitif bir katıdır. Bu yüzden $\mathbf{x}^t$'nin harita normali $\mathbf{N}$'dir. Türevi $\mathbf{N}_u = -W\mathbf{x}_u = -W(I - tW)^{-1}\mathbf{x}^t_u$'dur ve $v$ için de aynısı geçerlidir. Böylece $\mathbf{x}^t$'nin şekil operatörü $W(I - tW)^{-1}$'dir. $W$'nin bir asli doğrultusu olan $\mathbf{e}_i$, bu operatörün $k_i/(1 - tk_i)$ özdeğerine ait bir özvektörüdür. Buradan $K^t = k_1k_2/((1 - tk_1)(1 - tk_2))$ olur ve şu bulunur:
$$ H^t = \frac{1}{2}\Big( \frac{k_1}{1 - tk_1} + \frac{k_2}{1 - tk_2} \Big) = \frac{k_1 + k_2 - 2tk_1k_2}{2(1 - tk_1)(1 - tk_2)} = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$
:::

Dışa doğru normali olan $r$ yarıçaplı küre için $k_i = -1/r$ olur ve paralel yüzeyin $k_i/(1 - tk_i)$ değeri $-1/(r + t)$'dir. Bu yüzey, $r + t$ yarıçaplı küredir.

$1 - tk_i$ çarpanı, $t = 1/k_i$ için, yani asli eğriliğin merkezi olan $\mathbf{p} + \mathbf{N}/k_i$ noktasında sıfır olur. Bu merkezler $S$'nin [odak kümesi]{.idx}ni oluşturur ve paralel yüzeyler bu kümeyle kesiştikleri yerde tekildir. Aynı durum düzlemde de olur: birim normali $\mathbf{n}$ ve işaretli eğriliği $\kappa$ olan bir $\boldsymbol{\alpha}$ eğrisi için $(\boldsymbol{\alpha} + t\mathbf{n})' = (1 - t\kappa)\,\boldsymbol{\alpha}'$ olur ve paralel eğrilerinin evolütü üzerinde sivri uçları vardır; @fig:gcv-parallel içindeki resim bunu gösterir.

::: figure fig:gcv-parallel {fig=g3-gcv-parallel width=0.62}
Yarı eksenleri $2$ ve $1.4$ olan bir elips (kalın), içe doğru normali boyunca $-0.5$, $0.5$ ve $1.7$ uzaklıklarındaki paralel eğrileri (ince) ve evolütü, yani eğrilik merkezlerinin eğrisi (kesikli). $1.7$ uzaklığındaki eğrinin evolüt üzerinde, $1 - t\kappa = 0$ olan noktalarda dört sivri ucu vardır.
:::

## Steiner formülü

Kompakt bir yüzey için küçük uzaklıklardaki paralel yüzeyler regülerdir ve kendilerini kesmez.

::: lemma lem:gcv-tube (Küçük paralel yüzeyler)
$S$ kompakt ve yönlendirilmiş bir yüzey olsun. $\lvert s \rvert < \varepsilon$ için $S$ üzerinde $1 - 2Hs + Ks^2 > 0$ olacak ve $(\mathbf{p}, s) \mapsto \mathbf{p} + s\,\mathbf{N}(\mathbf{p})$ dönüşümü $S \times (-\varepsilon, \varepsilon)$ üzerinde birebir olacak şekilde bir $\varepsilon > 0$ vardır.
:::

::: proof
Asli eğrilikler @prop:gcv-principal-from-kh gereğince süreklidir, bu yüzden $S$ üzerinde bir $k$ sayısıyla sınırlıdır. $\lvert s \rvert < 1/(2k)$ için $1 - sk_i$ çarpanlarının ikisi de pozitiftir.

Hiçbir $\varepsilon$ için dönüşümün birebir olmadığını varsayalım. O zaman her $n$ için $\lvert s_n \rvert, \lvert \sigma_n \rvert < 1/n$ olan ve aynı görüntüye sahip $(\mathbf{p}_n, s_n) \ne (\mathbf{q}_n, \sigma_n)$ ikilileri vardır. @thm:bolzano-weierstrass-rn gereğince $\mathbf{p}_n \to \mathbf{p}$ ve $\mathbf{q}_n \to \mathbf{q}$ olduğunu varsayabiliriz. $\lVert \mathbf{p}_n - \mathbf{q}_n \rVert \le \lvert s_n \rvert + \lvert \sigma_n \rvert$ olduğundan $\mathbf{p} = \mathbf{q}$ olur. $\mathbf{x}$, $\mathbf{p} = \mathbf{x}(u_0, v_0)$ civarında bir harita olsun. $\mathbf{G}(u, v, s) = \mathbf{x}(u, v) + s\,\mathbf{N}(u, v)$ dönüşümünün $(u_0, v_0, 0)$ noktasındaki Jacobi matrisinin sütunları $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$'dir ve bunlar bağımsızdır. @thm:inverse-function gereğince $\mathbf{G}$, $(u_0, v_0, 0)$ yakınında birebirdir. Büyük $n$ için iki ikili de bu komşuluğun içinde kalır. Bu bir çelişkidir.
:::

::: theorem thm:gcv-steiner (Steiner formülü)
$S$ kompakt ve yönlendirilmiş bir yüzey olsun ve $\varepsilon$, @lem:gcv-tube içindeki gibi olsun. $\lvert t \rvert < \varepsilon$ için $S^t$'nin alanı şudur:
$$ A(S^t) = A(S) - 2t\iint_S H\,dA + t^2 \iint_S K\,dA , $$ {#eq:gcv-steiner-area}
ve $0 < t < \varepsilon$ için $\{ \mathbf{p} + s\,\mathbf{N}(\mathbf{p}) : \mathbf{p} \in S, \ 0 \le s \le t \}$ tabakasının hacmi de şudur:
$$ V(t) = t\,A(S) - t^2\iint_S H\,dA + \frac{t^3}{3} \iint_S K\,dA . $$ {#eq:gcv-steiner-volume}
:::

::: proof
$S$'yi haritalarda $\mathbf{x}(Q)$ parçalarına bölün. Her parçada, pozitif çarpanlı @eq:gcv-parallel-area şunu verir:
$$ A(\mathbf{x}^t(Q)) = \iint_Q \big( 1 - 2Ht + Kt^2 \big)\, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
Parçalar üzerinden toplayın. Hacim için, lemmadaki $\mathbf{G}$ dönüşümü $Q \times [0, t]$ üzerinde birebirdir. Jacobi matrisinin determinantı, $\langle \mathbf{x}^s_u \times \mathbf{x}^s_v, \mathbf{N} \rangle = (1 - 2Hs + Ks^2)\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert > 0$ karma çarpımıdır. @thm:change-of-variables gereğince $\mathbf{G}(Q \times [0, t])$'nin hacmi, bunun $Q \times [0, t]$ üzerindeki integralidir. Önce $s$ üzerinden integral alın, sonra parçalar üzerinden toplayın.
:::

Bu polinomlara **Steiner formülü** (Steiner's formula) denir. Dışa doğru normali olan $r$ yarıçaplı küre için $\iint H\,dA = -4\pi r$ ve $\iint K\,dA = 4\pi$ olur ve @eq:gcv-steiner-area, $4\pi r^2 + 8\pi rt + 4\pi t^2 = 4\pi(r + t)^2$ sonucunu verir. @eq:gmap-torus içindeki simit için, @eq:gcv-torus gereğince $H\,dA = -\frac12(A + 2R\cos v)\,du\,dv$ olur, dolayısıyla $\iint H\,dA = -2\pi^2 A$ bulunur. $\iint K\,dA = 0$ ile birlikte bu, $A(S^t) = 4\pi^2 A(R + t)$ verir. Bu, tüp yarıçapı $R + t$ olan simidin alanıdır.

@eq:gcv-steiner-area ifadesinin $t = 0$ noktasındaki türevi $-2\iint H\,dA$'dır. Demek ki toplam ortalama eğrilik, yüzey normalleri boyunca kaydırıldığında alanın değişme hızıdır. Bölüm 11, her noktayı kendi uzaklığı kadar kaydırır ve alanı birinci mertebeden azalamayan yüzeyleri bulur: bunlar $H = 0$ olan yüzeylerdir.

::: check chk:gcv-parallel
1. Dışa doğru normali olan $r$ yarıçaplı silindirin paralel yüzeyleri için $K^t$ ve $H^t$ değerlerini bulun ve yüzeyleri betimleyin.
2. @eq:gcv-steiner-volume, hangi $t$ için $r$ ve $r + t$ yarıçaplı küreler arasındaki kabuğun hacmini verir? Kontrol edin.
:::
