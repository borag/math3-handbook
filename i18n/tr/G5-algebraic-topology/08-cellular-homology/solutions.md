---
title: "Çözümler"
source: content/G5-algebraic-topology/08-cellular-homology/solutions.md
source_hash: "dcc8d625"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cell-examples
1. Küpün $8$ köşesi, $12$ ayrıtı ve $6$ yüzü vardır ve $8 - 12 + 6 = 2$'dir.
2. Her $a_i$ harfi iki kez $+1$ üssüyle geçer, dolayısıyla $d_2 = 2 a_1 + 2 a_2 + 2 a_3$'tür. Tek köşe $d_1 = 0$ verir. Demek ki $H_1(N_3) = \mathbb{Z}^3 / \langle 2 (a_1 + a_2 + a_3) \rangle$'dir. $a_1 + a_2 + a_3$, $a_2$, $a_3$ tabanında bu $\mathbb{Z}/2 \oplus \mathbb{Z}^2$'dir.
3. Kama toplamı için, iki $1$-hücre de ilmek olduğundan $d_1 = 0$, $2$-hücre sabit bir dönüşümle yapıştırıldığından $d_2 = 0$'dır. Simit için $d_1 = 0$ ve $d_2 = a + b - a - b = 0$'dır. İki kompleks de $\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$'dir. Uzaylar homotopi denk değildir: kama toplamının temel grubu, değişmeli olmayan $F_2$ serbest grubudur, simidinki ise $\mathbb{Z}^2$'dir.
:::

::: answer chk:cell-degree
1. @prop:cell-antipodal gereğince dereceler $(-1)^2 = 1$, $(-1)^3 = -1$ ve $(-1)^4 = 1$'dir. $S^1$ ve $S^3$'ün antipodal dönüşümleri, $x \mapsto e^{i \pi t} x$ dönmeleriyle, birim dönüşüme homotoptur. $S^2$'ninki, derecesi $-1$ olduğundan, değildir.
2. Ters görüntüler $(0, 0, 1)$ ve $(0, 0, -1)$'dir. Birincinin yakınında $f$ birim dönüşümdür ve yerel derecesi $1$'dir. İkincinin yakınında $f$, $x_2 \mapsto -x_2$ yansımasıdır ve yerel derecesi $-1$'dir. Toplam $0$'dır ve bu $\deg f$'dir, çünkü $f$'nin görüntüsü açık alt yarım küreyle kesişmez (@thm:cell-degree-properties, 3. madde).
3. $f$'nin sabit noktası olmasaydı @prop:cell-antipodal gereğince $\deg f = (-1)^3 = -1$ olurdu. Bütün $x$ için $f(x) \neq -x$ olsaydı $\deg f = 1$ olurdu. İkisi de $0$ değildir.
:::

::: answer chk:cell-cellular
1. $C^{\mathrm{CW}}_k$ grupları, $k \ge 2$ olan $k$ çift sayıları için ve $k = 1$ için $0$'dır. $k$ tek sayı iken her $d_k$ böyle bir grupta ya da, yalnızca $C_1 = 0$ olan $k = 1$ için, $C_0$'da biter. $k$ çift iken her $d_k$ bir sıfır grubundan başlar. Demek ki bütün $d_k$'ler $0$'dır.
2. $v$'den $w$'ye giden bir $1$-hücre için @thm:cell-boundary-formula teoreminin 2. maddesi gereğince $d_1 = w - v$'dir. Simpleksel sınır $\partial [v, w] = w - v$'dir. Demek ki iki kompleks aynıdır.
3. Burada $d_1 = 0$'dır, dolayısıyla $H_1 = \mathbb{Z}^3 / \operatorname{im} d_2$ ve $H_2 = \ker d_2$'dir. İki rank da en çok $3$'tür ve, üç çember ile üç kürenin kama toplamındaki gibi, $d_2 = 0$ olduğunda ikisi de $3$'e eşittir.
:::

::: answer chk:cell-computations
1. Kompleks, $C_0$'dan $C_6$'ya, $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z}$'dir. Demek ki $H_*(\mathbb{R}P^6) = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0$'dır.
2. $a a b b$ için $d_2 = 2 a + 2 b$'dir ve $a + b$, $b$ tabanıyla $H_1 = \mathbb{Z}^2 / \langle 2 (a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir. $a b a b^{-1}$ için $d_2 = 2 a$ ve $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$'dir. Aynı yüzey için olması gerektiği gibi, gruplar aynıdır.
3. Çarpımın $0$ boyutlu bir, $1$ boyutlu iki, $2$ boyutlu bir, $3$ boyutlu bir, $4$ boyutlu iki ve $5$ boyutlu bir hücresi vardır. Komşu boyutlar arasındaki her sınır bir $e^1$ çarpanını kaldırır ve o koordinattaki yansıma gereğince iki yerel derece birbirini götürür. Öteki sınırlar sabit dönüşümlerden gelir. Demek ki $H_* = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}, \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$'dir.
:::

::: answer chk:cell-euler
1. $e^0 \cup e^1$, $e^0 \cup e^1$ ve $e^0 \cup e^2$ yapılarının çarpımının $0$'dan $4$'e kadar olan boyutlardaki hücre sayıları $1, 2, 2, 2, 1$'dir, dolayısıyla $\chi = 1 - 2 + 2 - 2 + 1 = 0$'dır. Bütün sınırlar $0$'dır, dolayısıyla Betti sayıları aynı sayılardır ve toplamları aynıdır.
2. $P$ ve $H$, beşgenlerin ve altıgenlerin sayıları olsun. O zaman $F = P + H$, $2 E = 5 P + 6 H$ ve $3 V = 5 P + 6 H$'dir. Demek ki $V - E + F = (5 P + 6 H) (\frac{1}{3} - \frac{1}{2}) + P + H = \frac{P}{6}$'dır. Euler formülü $P = 12$ verir.
3. İkisinin de yanıtı hayırdır. $k$ yapraklı bir örtü, birinci durumda $\chi(N_2) = 0 = k \cdot 1$, ikincisinde $\chi(N_3) = -1 = k \cdot 0$ verirdi.
:::

::: answer chk:cell-approximation
1. $\theta$ açılı dönme, ancak ve ancak $1$ köşesini sabit bırakıyorsa, yani $\theta$, $2 \pi$'nin bir katı ise hücreseldir. Her $z \mapsto z^k$ dönüşümü $1$'i sabit bırakır ve $1$-iskelet $S^1$'in tamamıdır, dolayısıyla hepsi hücreseldir.
2. $f_1$ zincir dönüşümü, $C^{\mathrm{CW}}_1 = \mathbb{Z}$ üzerinde bir $m$ tam sayısıyla çarpmadır. $H_1 = \mathbb{Z} / 2 \mathbb{Z}$, $C_1$'in bir bölüm grubu olduğundan, $H_1$ üzerindeki $f_*$, $2$ modülünde $m$ ile çarpmadır.
3. $S^1$ ve $S^2$'ye tek köşeli yapıları verin. Hücresel bir $S^1 \to S^2$ dönüşümü $S^1$'i $S^2$'nin $1$-iskeletinin içine gönderir ve bu iskelet köşedir. @thm:cell-approximation gereğince her dönüşüm böyle bir sabit dönüşüme homotoptur.
:::

## Alıştırmalar

::: solution exr:cell-power-map
1. $1$ noktasının $e^{2 \pi i j / k}$ olmak üzere $k$ ters görüntüsü vardır. Her birinin yakınında $f_k$, $1$'in çevresindeki bir yay üzerine, yönü koruyan bir homeomorfizmadır, dolayısıyla her yerel derece $1$'dir ve $\deg f_k = k$'dir.
2. Çember üzerinde $z^{-1} = \bar{z}$'dir, dolayısıyla $z^k = \bar{z}^{-k} = f_{-k}(r(z))$'dir. Demek ki @thm:cell-degree-properties teoreminin 1. ve 6. maddeleri gereğince $\deg f_k = \deg f_{-k} \cdot \deg r = (-k)(-1) = k$'dir.
3. $f_0$ dönüşümü sabittir, dolayısıyla örten değildir ve derecesi $0$'dır. @thm:cell-degree-properties teoreminin 5. maddesi gereğince her $k$ için $\deg S f_k = k$'dir.
:::

::: solution exr:cell-platonic
1. Her ayrıt iki yüzün üzerindedir ve iki köşeyi birleştirir. Her yüzün $p$ ayrıtı vardır ve her köşe $q$ ayrıtın üzerindedir. (Ayrıt, yüz) ve (ayrıt, köşe) ikililerini saymak $2 E = p F$ ve $2 E = q V$ verir.
2. $V - E + F = 2$'de $V = 2 E / q$ ve $F = 2 E / p$ yazın ve $2 E$'ye bölün.
3. $\frac{1}{E} > 0$ olduğundan $\frac{1}{p} + \frac{1}{q} > \frac{1}{2}$, yani $(p - 2)(q - 2) < 4$ olmalıdır. $p, q \ge 3$ ile çözümler $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ ve $(5, 3)$'tür. Bunlar $E = 6, 12, 12, 30, 30$, sonra da $(V, F) = (4, 4)$, $(6, 8)$, $(8, 6)$, $(12, 20)$ ve $(20, 12)$ verir. Bunlar @fig:cell-polyhedra içindeki dörtyüzlü, sekizyüzlü, küp, yirmiyüzlü ve onikiyüzlüdür.
:::

::: solution exr:cell-s2-s1
1. $e^0 \times e^1$ $1$-hücresi tek köşede bir ilmektir, dolayısıyla $d_1 = 0$'dır. $e^2 \times e^0$ $2$-hücresi sabit bir dönüşümle yapıştırılır, dolayısıyla $d_2 = 0$'dır.
2. $e^2 \times e^1$ $3$-hücresi yalnızca $e^2 \times e^0$ ile kesişebilir. Bu açık hücrenin bir noktasının $\partial (D^2 \times D^1)$'de $(x, \pm 1)$ olmak üzere iki ters görüntüsü vardır. $t \mapsto -t$ yansıması bunların yerlerini değiştirir, derecesi $-1$'dir ve yapıştırma dönüşümünü değiştirmez. @eq:cell-symmetric gereğince yerel dereceler birbirini götürür ve $d_3 = 0$'dır.
3. Bütün sınırlar $0$'dır, dolayısıyla $k = 0, 1, 2, 3$ için $H_k(S^2 \times S^1) \cong \mathbb{Z}$ ve $\chi = 1 - 1 + 1 - 1 = 0$'dır.
:::

::: solution exr:cell-moore
1. Yapıştırma dönüşümünün çember üzerindeki derecesi $k$ olduğundan kompleks $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{k} \mathbb{Z}$'dir. Demek ki $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/k$ ve $H_2 = 0$'dır.
2. $k = 1$ için yapıştırma dönüşümü bir homeomorfizmadır ve $X_1 \cong D^2$ büzülebilirdir. $k = 2$ için, @prop:cw-projective önermesindeki $z \mapsto z^2$ dönüşümüdür ve $X_2 \cong \mathbb{R}P^2$'dir. $k \ge 2$ için $H_1 \ne 0$'dır, dolayısıyla $X_k$ büzülebilir değildir. $k \ne 2$ için $H_1 \not\cong \mathbb{Z}/2$'dir, dolayısıyla $X_k \not\cong \mathbb{R}P^2$'dir.
3. Her $k$ için $\chi(X_k) = 1 - 1 + 1 = 1$'dir. $H_1 = \mathbb{Z}/k$ grubunun $k$ elemanı vardır, dolayısıyla $k$'yi belirler.
:::

::: solution exr:cell-rp3
1. @prop:cell-rpn gereğince kompleks $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z}$'dir ve $H_* = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$'dir. $m = 2$ ve $n = 2$ olan mercek uzayı $\mathbb{R}P^3$'tür ve @sec:cell-computations aynı listeyi verir.
2. $q \colon \mathbb{R}P^3 \to \mathbb{R}P^3 / \mathbb{R}P^2$ olsun. $d_3 = 0$ ve $H_3(\mathbb{R}P^2) = 0$ olduğundan $j_3$ dönüşümü bir izomorfizmadır ve $q_*$, $H_3(\mathbb{R}P^3)$'ü bölüm küresinin $H_3$ grubu üzerine izomorfik olarak gönderir. Demek ki $\deg p = \pm \deg (q \circ p)$'dir. $q \circ p$ dönüşümü $q \circ p \circ a = q \circ p$'yi sağlar. Açık $3$-hücrenin bir noktasının $\pm x$ olmak üzere iki ters görüntüsü vardır ve $x$'teki yerel derece bir $\varepsilon = \pm 1$'dir. $S^3$ üzerinde antipodal dönüşümün derecesi $1$'dir, dolayısıyla @eq:cell-symmetric gereğince iki yerel derece de $\varepsilon$'dur ve $\deg (q \circ p) = 2 \varepsilon$'dur.
3. $S^2$ üzerinde antipodal dönüşümün derecesi $-1$'dir, dolayısıyla iki yerel derece $\varepsilon$ ve $-\varepsilon$'dur ve toplam $0$'dır. Bu, @fig:cell-rpn-boundary içindeki $d_3 = 0$ sınırıdır.
:::

::: solution exr:cell-cpn-euler
1. $0, 2, \ldots, 2 n$ boyutlarının her birinde bir hücre vardır, dolayısıyla $\chi = n + 1$'dir. @prop:cell-cpn gereğince Betti sayıları bu boyutlarda $1$, öteki durumlarda $0$'dır ve toplamları aynıdır.
2. $H_k$, $\mathbb{Z}^{c_k}$'nin bir alt grubu olan $\ker d_k$'nin bir bölüm grubudur. Demek ki $b_k \le \operatorname{rank} \ker d_k \le c_k$'dir. $\mathbb{C}P^n$ için toplam hücre sayısı en az $\sum_k b_k = n + 1$'dir.
3. $n \ge 1$ için $H_0 \ne 0$ ve $H_1 \ne 0$'dır, dolayısıyla $c_0 \ge 1$ ve $c_1 \ge 1$'dir. $\mathbb{R}P^2$ için $H_1 = \mathbb{Z}/2$, $\mathbb{Z}^{c_1}$'in bir alt grubunun, $d_2$'nin sıfırdan farklı bir görüntüsüne göre bölüm grubudur, dolayısıyla $c_2 \ge 1$ de olur. $\mathbb{R}P^2$ üzerindeki bir yapı en az üç hücre gerektirir ve standart yapının üç hücresi vardır.
:::

::: solution exr:cell-even-sphere-fields
1. $f$'nin sabit noktası yoksa @prop:cell-antipodal önermesinin 2. maddesi gereğince $\deg f = (-1)^{n+1} = -1$'dir. Bütün $x$ için $f(x) \ne -x$ ise 3. madde gereğince $\deg f = 1$'dir. İkisi birden geçerli olamaz, dolayısıyla $f$'nin $f(x) = x$ ya da $f(x) = -x$ olan bir noktası vardır.
2. $v$ sıfırı olmayan bir teğet alan olsaydı $f(x) = v(x) / |v(x)|$, $x$'e dik olurdu, dolayısıyla bütün $x$ için $f(x) \ne \pm x$ olurdu. Bu, madde 1 ile çelişir.
3. Antipodal dönüşümün sabit noktası yoktur ve birim dönüşümün $f(x) = -x$ olan noktası yoktur.
:::

::: solution exr:cell-covering-euler
1. $0$'dan $2 n$'ye kadar her boyutta bir hücre olduğundan $\chi(\mathbb{R}P^{2n}) = 1$'dir ve @prop:cell-covering-euler önermesinin iki yapraklı örtü için öngördüğü gibi $\chi(S^{2n}) = 2 = 2 \cdot 1$'dir. $\mathbb{R}P^{2n}$ sonlu bir $Y$ kompleksini $k$ yaprakla örtüyorsa $1 = k \chi(Y)$'dir, dolayısıyla $k = 1$'dir.
2. @prop:cell-covering-euler $\chi(M_g) = k \chi(N_h)$, yani $2 - 2 g = k (2 - h)$ verir. $k = 2$ için bu $2 - 2 g = 4 - 2 h$'dir, dolayısıyla $g = h - 1$'dir. $h = 2$ için $2 - 2 g = 0$ olur, dolayısıyla $g = 1$'dir ve $k$ üzerinde hiçbir koşul vermez.
3. @prop:pres-schreier-index gereğince rank $3 (2 - 1) + 1 = 4$'tür. Bir Schreier çizgesinin köşeleri $0, 1, 2$'dir, $a$ ayrıtları $3$ modülünde $i$'den $i + 1$'e gider ve her köşede bir $b$ ilmeği vardır. $3$ köşesi ve $6$ ayrıtı vardır ve $1 - \chi = 1 - (3 - 6) = 4$'tür.
:::

::: solution exr:cell-surface-degree
1. $(1, 1)$ köşesi sabittir ve $S^1 \times \{ 1 \} \cup \{ 1 \} \times S^1$ $1$-iskeleti kendi içine gider.
2. $[0, 1]^2$ karesi üzerinde $\Phi(s, t) = (e^{2 \pi i s}, e^{2 \pi i t})$ olsun ve $q$, $1$-iskeleti çökertsin. $k, l \ne 0$ alın. Açık hücrenin bir $\Phi(s_0, t_0)$ noktasının, açık karede, $1$ modülünde $k s \equiv s_0$ ve $l t \equiv t_0$ olan $|k l|$ tane $(s, t)$ ters görüntüsü vardır. Her birinin yakınında $q \circ f$, bu koordinatlarda $(s, t) \mapsto (k s, l t)$ doğrusal dönüşümüdür. Yerel derecesi $k l$'nin işaretidir, çünkü pozitif bir ölçekleme birim dönüşüme homotoptur ve bir yansımanın derecesi $-1$'dir. Demek ki $f_2(e) = |k l| \operatorname{sign}(k l) \, e = k l \, e$'dir. $k$ ya da $l$ $0$ ise $f$, $T^2$'yi $1$-iskeletin içine gönderir ve $f_2 = 0$'dır. İki tarafta da $j_2 [T^2] = e$ olduğundan ve $j_2$, $f$ ile değişmeli olduğundan $f_* [T^2] = k l [T^2]$'dir.
3. $(z, w) \mapsto (z^d, w)$ dönüşümünün derecesi $d$'dir. Bir $S^2 \to T^2$ dönüşümünün derecesi, @sec:cell-degree kısmındaki $\mathbb{R}^2$'ye yükseltme gereğince $0$'dır.
:::

::: solution exr:cell-lean-rank-nullity
Birinci ifade Mathlib'de `LinearMap.finrank_range_add_finrank_ker`'dir. İkincisi için `Submodule.finrank_quotient_add_finrank`, $\dim (W / \operatorname{im} f) + \dim \operatorname{im} f = \dim W$ verir. Doğal sayıların iki denklemi tam sayıların tek bir denklemi olur ve `omega` onu çözer.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  exact LinearMap.finrank_range_add_finrank_ker f

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  have h1 := LinearMap.finrank_range_add_finrank_ker f
  have h2 := Submodule.finrank_quotient_add_finrank (LinearMap.range f)
  omega
```

İkinci biçim, koçekirdek eksi çekirdektir. Dereceler üzerinden alterne işaretlerle toplandığında, hücrelerden Betti sayılarına geçiş adımıdır. Mathlib, zincirlerin boyutlarının alterne toplamı olan `HomologicalComplex.eulerChar`'ı ve homolojinin boyutlarının alterne toplamı olan `HomologicalComplex.homologyEulerChar`'ı tanımlar. Bunların eşitliği yeni adımdır.
:::

::: solution exr:cell-compute-projective
1. `cellular_test.go` dosyasındaki `Example` testi, $\mathbb{R}P^1$'den $\mathbb{R}P^{10}$'a ve $\mathbb{C}P^1$'den $\mathbb{C}P^3$'e kadar homolojiyi yazdırır. Örneğin $\mathbb{R}P^{10}$; $\mathbb{Z}$'yi, tek derecelerde beş kez $\mathbb{Z}/2$'yi ve $2$'den $10$'a kadar çift derecelerde $0$'ı verir. Sınır matrisleri $\mathbb{R}P^n$ için sırayla $(0)$ ve $(2)$'dir, $\mathbb{C}P^n$ için boştur.
2. Hücreler $\sum_{k=0}^{n} (-1)^k$ verir; bu, $n$ çift iken $1$, $n$ tek iken $0$'dır. Betti sayıları $b_0 = 1$ ve $n$ tek iken $b_n = 1$'dir ve aynı toplamları verir.
3. Program $\mathbb{Z}$, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/2$, $0$ verir. $0$'dan büyük derecelerdeki bütün gruplar sonludur, dolayısıyla, bir noktadaki gibi, $b_0 = 1$ ve öteki Betti sayıları $0$'dır. Bir çarpımın hücreleri çarpılır, dolayısıyla $\chi(X \times Y) = \chi(X) \chi(Y)$'dir ve bu burada $1 \cdot 1$'dir.
:::

::: solution exr:cell-compute-polytopes
1. Yüz sayıları üzerinde kısa bir döngü, Platon cisimleri için $2$, $d$-simpleks, $d$-küp ve çapraz politop için $1 + (-1)^{d-1}$ verir; çapraz politop için $f_k = 2^{k+1} \binom{d}{k+1}$'dir. `TestPolyhedra` testi cisimleri ve $4$-küpü kontrol eder.
2. $\chi(S^3) = 0$ olduğu gibi, $24 - 96 + 96 - 24 = 0$, $120 - 720 + 1200 - 600 = 0$ ve $600 - 1200 + 720 - 120 = 0$'dır.
3. Küp için $\sum_{k=0}^{d} (-1)^k 2^{d-k} \binom{d}{k} = (2 - 1)^d = 1$'dir ve $k = d$ terimi $(-1)^d$'dir. Demek ki $d - 1$'e kadar olan toplam $1 - (-1)^d = 1 + (-1)^{d-1}$'dir. Simpleks için $j = k + 1$ alın. O zaman $\sum_{j=1}^{d} (-1)^{j-1} \binom{d+1}{j} = 1 + (-1)^{d+1}$'dir, çünkü $0 \le j \le d + 1$ üzerindeki tam alterne toplam $(1 - 1)^{d+1} = 0$'dır.
:::

::: solution exr:cell-cellular-proof
1. İspat $H_n(X^{n-1}) = 0$, $H_{n-1}(X^{n-2}) = 0$ ve $H_n(X^{n+1}) \cong H_n(X)$'i kullanır. İlk ikisi @lem:cell-skeleta lemmasının, yalnızca sonlu iskeletleri kullanan 2. maddesidir. Üçüncüsü 3. maddedir ve onun ispatı sonsuz durumu kompaktlıkla kapsar: her zincir sonlu bir iskeletin içindedir. Hücresel bir $f$ dönüşümü her $(X^k, X^{k-1})$ çiftini $(Y^k, Y^{k-1})$'e ve her $X^k$'yi $Y^k$'ye gönderir. $j_n$ ve $\partial_{n+1}$ dönüşümleri ve $X^{n+1} \to X$ içerme dönüşümleri, @thm:exc-long-exact gereğince böyle dönüşümler için doğaldır. Demek ki $f_*$, ispattaki dört izomorfizmanın her biriyle değişmelidir ve $H^{\mathrm{CW}}_n(X) \cong H_n(X)$ bileşke izomorfizması $f$ ile değişmelidir.
2. $e_\alpha$, bir $\sigma \colon \Delta^n \to X$ $n$-simpleksinin hücresi olsun ve $\iota_n$'yi, $\Delta^n$'nin birim simpleksinin $H_n(\Delta^n, \partial \Delta^n)$'deki sınıfı olarak seçin. O zaman $\partial \iota_n = \sum_i (-1)^i \delta_i$'dir ve @thm:cell-boundary-formula ispatı gereğince $d_n(e_\alpha)$, $\sum_i (-1)^i \sigma \circ \delta_i$'nin sınıfına karşılık gelir. Her $\sigma \circ \delta_i$ bir yüzün karakteristik dönüşümüdür. Demek ki $d_n(e_\alpha) = \sum_i (-1)^i e_{\sigma \delta_i}$'dir ve bu simpleksel sınırdır.
:::

::: solution exr:cell-antipodal-proof
1. $\Phi_\pm$'nin $S^{k-1} = \partial D^k$'ye kısıtlaması $y \mapsto (y, 0)$, yani $S^{k-1}$'in birim dönüşümüdür. Demek ki $d(e^k_+) = d(e^k_-)$'dir ve $z_k$ bir çevrimdir. $k \ge 2$ için $z_{k-1} = d(e^k_+)$ çevrimi $0$ değildir. $k = 1$ için $d(e^1_\pm) = (1, 0) - (-1, 0) \ne 0$'dır. Demek ki $\ker d_k = \mathbb{Z} z_k$'dir.
2. $a$ her $k$ için $S^k$'yi kendisine gönderir, dolayısıyla hücreseldir. Ayrıca $a(\Phi_+(y)) = (-y, -\sqrt{1 - |y|^2}) = \Phi_-(-y)$'dir.
3. $(D^k, S^{k-1})$'in $-\mathrm{id}$ dönüşümü, $H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$ üzerinde $S^{k-1}$'in antipodal dönüşümü olarak etki eder. Tümevarım varsayımı gereğince bu, $(-1)^k$ ile çarpmadır. $k = 1$ için $S^0$'ın iki noktasının yerlerini değiştirir ve $\tilde{H}_0(S^0)$ üzerinde $-1$ ile etki eder. Demek ki $a_k(e^k_+) = (-1)^k e^k_-$ ve aynı biçimde $a_k(e^k_-) = (-1)^k e^k_+$'dır.
4. $a_n(z_n) = (-1)^n (e^n_- - e^n_+) = (-1)^{n+1} z_n$'dir. $H_n(S^n) \cong \ker d_n = \mathbb{Z} z_n$ olduğundan ve izomorfizma hücresel $a$ dönüşümüyle değişmeli olduğundan $\deg a = (-1)^{n+1}$'dir.
:::

::: solution exr:cell-lens
1. $f$, $(2k - 1)$-hücrenin yapıştırma dönüşümünün ardından $(2k - 2)$-hücre üzerine çökertme olsun. @prop:cw-lens önermesinin 3. maddesi gereğince $u \le 0$ için $f(x, u) = q \Phi_k(x)$ ve $u \ge 0$ için $f(x, u) = q \Phi_k(\rho(x))$'tir. $g(x, u) = (\rho(x), -u)$ olsun. O zaman üst yarım kürenin her noktasının yakınında $f = f \circ g$'dir. Açık hücrenin bir noktasının, $u < 0$ olan bir $p$ ters görüntüsü ve $u > 0$ olan bir $g^{-1}(p)$ ters görüntüsü vardır. @eq:cell-symmetric argümanı yalnızca noktanın yakınında $f = f \circ g$ olmasını kullanır, dolayısıyla iki yerel derece $\deg g$ çarpanı kadar farklıdır. Burada $\rho$ karmaşık doğrusaldır, dolayısıyla birim dönüşüme homotoptur ve $u \mapsto -u$ bir yansımadır. Demek ki $\deg g = -1$ ve $d_{2k-1} = 0$'dır.
2. $H_*(L(m, r)) = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$'dir. Boyut $5$ ve $m = 3$ için $H_* = \mathbb{Z}, \mathbb{Z}/3, 0, \mathbb{Z}/3, 0, \mathbb{Z}$'dir.
3. $H_1(L(m, r)) = \mathbb{Z}/m$ ve $H_1(\mathbb{R}P^3) = \mathbb{Z}/2$'dir, dolayısıyla yalnızca $m = 2$ için aynıdırlar. $m \ge 2$ olduğundan $H_1 \neq 0 = H_1(S^3)$'tür.
:::

::: solution exr:cell-free-action
1. Her $g$ bir homeomorfizmadır, dolayısıyla $\deg g = \pm 1$'dir ve @thm:cell-degree-properties teoreminin 1. maddesi gereğince $\deg (g h) = \deg g \deg h$'dir.
2. $g \ne 1$ için $g$ dönüşümünün sabit noktası yoktur, dolayısıyla $\deg g = (-1)^{2n+1} = -1$'dir. Demek ki çekirdek aşikârdır ve $G$, $\{ \pm 1 \}$'e gömülür.
3. Yörünge dönüşümü $|G|$ yapraklı bir örtüdür. Demek ki $2 = \chi(S^{2n}) = |G| \, \chi(S^{2n}/G)$'dir ve $|G|$, $2$'yi böler.
4. $\mathbb{Z}/m$, $S^{2n-1} \subseteq \mathbb{C}^n$ üzerinde $z \mapsto e^{2 \pi i j / m} z$ ile etki eder. $j \not\equiv 0$ için bunun sabit noktası yoktur, çünkü $e^{2 \pi i j / m} z = z$, $z = 0$ olmasını zorunlu kılar.
:::

::: solution exr:cell-hopf1927
1. $\sigma^{-1}$ ters izdüşümü, çarpanı $2 / (1 + |x|^2)$ olan konform bir dönüşümdür. Demek ki $|v| = 2 / (1 + |x|^2)$'dir ve bu, nokta $N$'ye yakınsarken, yani $|x| \to \infty$ iken $0$'a yakınsar. $N$'nin dışında $d \sigma^{-1}$ birebirdir, dolayısıyla $v \ne 0$'dır.
2. $w = x / |x|^2$ haritası güney kutbundan stereografik izdüşümdür ve $N$'yi $w = 0$'a gönderir. $x$'teki türevi, $u = x / |x| = w / |w|$ olmak üzere, $e$'yi $(|x|^2 e - 2 (x \cdot e) x) / |x|^4 = |x|^{-2} (e - 2 (u \cdot e) u)$'ya gönderir.
3. $g(-u) = g(u)$ olduğu açıktır. $g(u) = -e$ ise $(u \cdot e) u = e$'dir, dolayısıyla $u = \pm e$'dir ve $g(\pm e) = -e$'dir. $e$ yakınında, $h \perp e$ olmak üzere $u = e + h$ yazın. O zaman $g(u) = -e - 2 h + O(|h|^2)$'dir, dolayısıyla $g$ orada, yerel derecesi $\varepsilon = \pm 1$ olan yerel bir homeomorfizmadır. $S^{n-1}$'in antipodal dönüşümünün derecesi $(-1)^n$'dir, dolayısıyla @eq:cell-symmetric $\deg g = \varepsilon (1 + (-1)^n)$ verir.
4. İndeks, $v$'nin yönünün sıfırın çevresindeki küçük bir küre üzerindeki derecesidir ve bu $\pm \deg g = \pm (1 + (-1)^n) = \pm \chi(S^n)$'dir. $n = 2$ için karmaşık gösterimle $e - 2 (u \cdot e) u = 1 - (u + \bar{u}) u = -u^2$'dir; bu, @fig:cell-hairy-ball içindeki $-w^2$ alanıdır ve indeks $2$'dir.
:::

::: solution exr:cell-whitehead1949
1. Bir hücrenin kapanışı kompakt $\Phi_\alpha(D^n)$ kümesidir ve bu, @thm:cw-compact-finite gereğince sonlu sayıda hücreyle kesişir. $F$'nin her kapalı hücreyle kesişimi kapalı bir küme ise her $\Phi_\alpha^{-1}(F)$ kapalıdır, dolayısıyla @lem:cw-topology lemmasının 3. maddesi gereğince $F$ kapalıdır.
2. Her kapalı doğru parçası üç hücreyle kesişir: kendisi, uç noktası ve $0$. $B$ kümesi her kapalı doğru parçasıyla bir noktada, her köşeyle en çok bir noktada kesişir, dolayısıyla bu kesişimler kapalıdır. Ama $B$'nin noktaları $0 \notin B$'ye yakınsar, dolayısıyla $B$, $Y$'de kapalı değildir.
3. Kapalı hücreler $S^1$'in noktaları ve $D^2$ diskinin tamamıdır. $D^2$ ile kesişimi kapalı bir küme olan bir küme kapalıdır, dolayısıyla zayıf topoloji sağlanır. Açık diskin kapanışı sayılamaz çoklukta olan $0$-hücrelerin hepsiyle kesişir, dolayısıyla kapanış sonluluğu sağlanmaz. $0$-hücrelerin birleşimi, yol bağlantılı olan çemberdir, dolayısıyla onun $H_0$ grubu $\mathbb{Z}$'dir ve $0$-hücreler üzerinde serbest değildir. @lem:cell-skeleta lemmasının 1. maddesi $k = 0$ için geçerli olmaz.
:::
