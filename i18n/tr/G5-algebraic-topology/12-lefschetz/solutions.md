---
title: "Çözümler"
source: content/G5-algebraic-topology/12-lefschetz/solutions.md
source_hash: "07a96173"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lef-examples
1. $z^{-2} = z$, $z^3 = 1$ demektir, dolayısıyla $3$ sabit nokta vardır ve $1 - d = 1 - (-2) = 3$'tür.
2. $\sigma \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$ stereografik izdüşüm ve $c \neq 0$ olsun. $f(x) = \sigma^{-1}(\sigma(x) + c)$ ve $f(N) = N$ alın. Bu dönüşüm süreklidir, $s c$ için aynı dönüşümler üzerinden birim dönüşüme homotoptur ve $N$ onun tek sabit noktasıdır.
3. $W$ üzerinde matris $\begin{pmatrix} 1 & 0 \\ 1 & 2 \end{pmatrix}$'dir ve izi $3$'tür. $V / W$ üzerinde $e_3 \mapsto e_1 + e_3 \equiv e_3$'tür ve izi $1$'dir. Demek ki $\operatorname{tr} \varphi = 4 = 1 + 2 + 1$'dir.
:::

::: answer chk:lef-number
1. $H_1 \cong \mathbb{Z}^2$ üzerinde matris $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$'dir, izi $2$'dir, $H_0$ ise $1$ verir. Demek ki $L(f) = 1 - 2 = -1$'dir.
2. $n = 1$ için @eq:lef-sphere, $L(f) = 1 + (-1) \deg f$ olur.
3. $X$'in homolojisi bir noktanınkidir ve her $f_*$, $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$ üzerinde birim dönüşümdür. Demek ki $L(f) = 1$'dir.
:::

::: answer chk:lef-simplicial-approximation
1. Dörtyüzlüde $\operatorname{St} v$, $v$'nin karşısındaki kapalı üçgen çıkarılmış küredir. Altbölüntüde $v$'nin yıldızı, $v$'deki $3$ üçgenin her birinde ikişer tane olmak üzere, $v$'deki $6$ küçük üçgenden oluşan açık altıgendir.
2. Hayır: bir simpleksel dönüşüm köşeleri köşelere gönderir. $g(0) = g(1) = 0$ dönüşümü bir yaklaşımdır, çünkü orta nokta için $x_0 = \frac{1}{2} > 0$'dır ve orta nokta $\operatorname{St} 0$'dadır.
3. Görüntü, $\mathcal{S}^n$'nin, boyutu en çok $k < n$ olan kapalı simplekslerinin sonlu bir birleşimidir. Bir $n$-simpleksin içinde hiçbir nokta içermez.
:::

::: answer chk:lef-theorem
1. $2 \pi$'nin bir katı olmayan bir açıyla dönmenin sabit noktası yoktur. Birim dönüşüme homotoptur, dolayısıyla $L = 1 - 1 = 0$'dır.
2. $a$ çemberini taban noktasına çökertin ve sonra $b$ çemberini yarım tur döndürün. $b$'nin noktaları yerinden oynar ve geri kalanlar, taban noktasının $b$'deki antipoduna gider. $H_1$ üzerinde dönüşüm $a \mapsto 0$ ve $b \mapsto b$'dir, dolayısıyla $L = 1 - 1 = 0$'dır.
3. Derecesi $1 = (-1)^{3+1}$ olan dönüşümler. $S^3$'ün antipodal dönüşümünün derecesi $1$'dir ve sabit noktası yoktur.
:::

::: answer chk:lef-tori
1. $\det(I + I) = 4$'tür. Sabit noktalar $2 x \in \mathbb{Z}^2$'yi sağlar: bunlar $(0, 0)$, $(\frac{1}{2}, 0)$, $(0, \frac{1}{2})$ ve $(\frac{1}{2}, \frac{1}{2})$'dir.
2. $I - A = \begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix}$'in determinantı $0$'dır. $(x, y)$ noktası, $(x + y, y) - (x, y) \in \mathbb{Z}^2$, yani $y \in \mathbb{Z}$ olduğunda sabittir. Demek ki sabit noktalar $y = 0$ çemberini oluşturur.
3. $(1 - a)(1 - d) - b c = 1 - (a + d) + (a d - b c)$'dir. $A^2$ için bu $1 - 7 + 1 = -5$'tir.
:::

::: answer chk:lef-euler
1. Yalnızca simidin. $M_g$ yüzeyi için $\chi = 2 - 2 g$'dir ve bu yalnızca $g = 1$ için $0$'dır; simidin de $x + t c$ akışları vardır.
2. Grubun mertebesi $4 > 2$'dir, dolayısıyla @prop:lef-free-action önermesinin 3. maddesi onu dışlar.
3. @prop:lef-free-action önermesinin 2. maddesi gereğince $\chi(X) = 3 \chi(X / G)$'dir.
:::

## Alıştırmalar

::: solution exr:lef-sphere-identity
1. $H_0$ ve $H_n$, $\mathbb{Q}$'dur ve birim dönüşüm $1$ ile etki eder, dolayısıyla $L(\mathrm{id}) = 1 + (-1)^n = \chi(S^n)$'dir.
2. @prop:cell-rpn gereğince $H_k(\mathbb{R}P^n; \mathbb{Q})$, $k = 0$ için ve $n$ tek iken $k = n$ için $\mathbb{Q}$'dur. Demek ki $L(\mathrm{id})$ çift $n$ için $1$, tek $n$ için $0$'dır. $\mathbb{C}P^n$ için @prop:cell-cpn gereğince $L(\mathrm{id}) = n + 1$'dir.
3. Teorem yalnızca, $L(f) \neq 0$'ın bir sabit noktayı zorunlu kıldığını söyler. $L(f) = 0$ olduğunda hiçbir şey söylemez.
:::

::: solution exr:lef-antipodal
1. $\deg a = (-1)^{n+1}$'dir, dolayısıyla bütün $n$'ler için $L(a) = 1 + (-1)^n (-1)^{n+1} = 0$'dır.
2. $n$ tek sayı iken $S^n \subseteq \mathbb{C}^{(n+1)/2}$ olarak görün ve $h_t(z) = e^{i \pi t} z$ alın. O zaman, madde 1'deki gibi, $L(a) = L(\mathrm{id}) = 1 + (-1)^n = 0$'dır.
3. $\deg r = -1$'dir, dolayısıyla $L(r) = 1 - (-1)^n$'dir: çift $n$ için $0$ ve tek $n$ için $2$. Sabit noktalar, o koordinatı $0$ olan noktalardır; bunlar bir $S^{n-1}$ küresi oluşturur.
:::

::: solution exr:lef-power-map
1. $1$'deki bir köşe ve bir ayrıtla $f_d$ hücreseldir ve $f_0 = (1)$ ve $f_1 = (d)$'dir. Demek ki $L(f_d) = 1 - d$'dir.
2. Köşeleri, $f_d$'nin sabit bıraktığı $(d-1)$-inci birim köklere koyun. Açısı $\frac{1}{d - 1}$ tur olan bir ayrıt, birinci ucundan başlayan $\frac{d}{d - 1} = 1 + \frac{1}{d - 1}$ turluk bir yaya gider. Demek ki $f_1(e_j) = e_j + \sum_i e_i$'dir ve köşegen elemanlar $2$'dir. O zaman $L(f_d) = (d - 1) - 2(d - 1) = 1 - d$'dir.
3. $f_d$'ye homotop bir dönüşüm için $L = 1 - d \neq 0$'dır.
:::

::: solution exr:lef-stars
1. $\operatorname{St} 0 = \{ x : x_0 > 0 \}$, kapalı $\{ 1, 2 \}$ ayrıtı çıkarılmış kapalı üçgendir. Kesişim, üç koordinatın da pozitif olduğu kümedir, yani açık üçgendir.
2. Simplekslerin görüntüleri $\{ 0, 1 \}$, $\{ 0 \}$, $\{ 0, 1 \}$, $\{ 0, 1 \}$ ve köşelerdir, hepsi simplekstir. $|g|$'nin görüntüsü $|\{ 0, 1 \}|$ kapalı ayrıtıdır.
3. $|f|(x_0, x_1, x_2) = (x_2, x_0, x_1)$'dir ve bu yalnızca $(\frac{1}{3}, \frac{1}{3}, \frac{1}{3})$ ağırlık merkezinde $x$'tir.
:::

::: solution exr:lef-rp2
1. $S^2$ basit bağlantılıdır, dolayısıyla Bölüm 4'ün yükseltme ölçütü gereğince $f p \colon S^2 \to \mathbb{R}P^2$, $p$ örtüsü boyunca yükselir.
2. $\tilde{f}(x) = \pm x$ ise $f(p(x)) = p(\tilde{f}(x)) = p(x)$'tir.
3. Karakteristik polinomun derecesi $3$, katsayıları gerçektir, dolayısıyla bir gerçek kökü ve buna ait bir $v$ gerçek özvektörü vardır. İndüklenen dönüşüm $v$'nin doğrusunu sabit bırakır.
:::

::: solution exr:lef-torus-matrix
1. $\det \begin{pmatrix} 0 & -2 \\ -3 & -3 \end{pmatrix} = -6$'dır, dolayısıyla $L(f_A) = -6$'dır.
2. $(A - I)(x, y) = (2 y, 3 x + 3 y)$'nin bileşenleri tam sayı olmalıdır. Demek ki $y \in \{ 0, \frac{1}{2} \}$ ve $x + y \in \frac{1}{3} \mathbb{Z}$'dir. $6$ nokta $(0, 0)$, $(\frac{1}{3}, 0)$, $(\frac{2}{3}, 0)$, $(\frac{1}{6}, \frac{1}{2})$, $(\frac{1}{2}, \frac{1}{2})$, $(\frac{5}{6}, \frac{1}{2})$'dir.
3. $\operatorname{tr} A^2 = 29$ ve $\det A^2 = 4$'tür, dolayısıyla $L(f_A^2) = 1 - 29 + 4 = -24$'tür ve $f_A^2$'nin $24$ sabit noktası vardır.
:::

::: solution exr:lef-free-z3
1. $3 > 2$'dir.
2. $\chi(S^{2n}) = 2$, $3 \chi(X / G)$ olurdu; $\chi(X / G)$ bir tam sayı olduğundan bu olanaksızdır.
3. $S^1$ üzerinde üçte bir tur dönmeyi, $S^3$ üzerinde $\zeta = e^{2 \pi i / 3}$ olmak üzere $(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$ dönüşümünü kullanın. İkisi de birim dönüşüme homotoptur, dolayısıyla iki durumda da $L(g) = 1 - 1 = 0$'dır.
:::

::: solution exr:lef-contractible
1. @prop:lef-homotopy-invariance önermesinin 3. maddesi gereğince $L(f) = 1$'dir.
2. $g \colon X \to C$ ve $C$ büzülebilir olmak üzere $f = h g$ ise $g = \mathrm{id}_C \circ g$ sabit bir dönüşüme homotoptur, $f$ de öyledir. Madde 1'i kullanın.
3. $f$ bir $y$ noktasını almıyorsa, büzülebilir olan $S^n \setminus \{ y \} \cong \mathbb{R}^n$ üzerinden çarpanlara ayrılır.
:::

::: solution exr:lef-klein
1. @prop:shom-klein gereğince $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$ ve $H_2(K) = 0$'dır. Demek ki $L(f) = 1 - t$'dir.
2. $G$, $(x, y) \mapsto ((-1)^n x + m, y + n)$ dönüşümlerinin grubu olmak üzere $K = \mathbb{R}^2 / G$ yazın. $s(x, y) = (x + \frac{1}{2}, y)$ dönüşümü $g \in G$ için $s g s^{-1} \in G$'yi sağlar, dolayısıyla $K$'nin bir dönüşümünü indükler. Bir sabit nokta, bir $g \in G$ için $g(x, y) = (x + \frac{1}{2}, y)$ olmasını, dolayısıyla $n = 0$ ve $m = \frac{1}{2}$ olmasını gerektirir, ki bu olanaksızdır. $b$ ilmeği, sınıfı $b - a$ olan bir ilmeğe gider, dolayısıyla $t = 1$ ve $L = 0$'dır.
3. $L(f) = L(\mathrm{id}) = \chi(K) = 0$'dır. $(x, y) \mapsto (x, y + c)$ dönüşümleri her $c$ için $G$ ile değişmelidir, dolayısıyla birim dönüşümden $c = \frac{1}{2}$ olan dönüşüme bir homotopi indüklerler. O dönüşümün sabit noktası yoktur, çünkü bir sabit nokta $n = \frac{1}{2}$ olmasını gerektirirdi.
:::

::: solution exr:lef-surface-maps
1. Rasyonel gruplar $H_0 \cong \mathbb{Q}$, $H_1 \cong \mathbb{Q}^{2g}$ ve $H_2 \cong \mathbb{Q}$'dur ve $M_g$ yol bağlantılı olduğundan $f_*$, $H_0$ üzerinde birim dönüşümdür. Demek ki $L(f) = 1 - \operatorname{tr} B + d$'dir.
2. Dönme $\mathbb{R}^3$'ün yönlendirmesini korur ve $M_g$'nin her noktadaki dış normalini görüntüdeki dış normale gönderir, dolayısıyla $M_g$'nin yönlendirmesini korur ve $d = 1$'dir. $B = -I$ ile $\operatorname{tr} B = -2g$ ve $L(f) = 2g + 2$'dir. Bu, sabit noktaların, yani $M_g$'nin doğru üzerindeki noktalarının sayısıdır. Bunların her birinin yakınında $f$ teğet düzlemi $\pi$ kadar döndürür ve her biri $1$ indeksiyle sayılır.
3. O zaman $L(f) = 2 - 2g \neq 0$'dır ve $M_g$ sonlu bir CW kompleksi olduğundan @thm:lef-lefschetz uygulanır.
:::

::: solution exr:lef-degree-square
1. $\operatorname{Sd} \mathcal{S}$'nin $k$ köşesinin yıldızı, $\frac{k-1}{6}$ ile $\frac{k+1}{6}$ arasındaki açılardan oluşur. $z \mapsto z^{-2}$ dönüşümü onu $-\frac{k+1}{3}$ ile $-\frac{k-1}{3}$ arasındaki yay üzerine, yani $3$ modülünde $-k$ köşesinin yıldızı üzerine gönderir.
2. $\mathcal{S}$'nin her ayrıtı, yönlendirmeye ters iki ayrıtla örtülür, dolayısıyla $p = 0$, $q = 2$ ve $\deg = -2$'dir.
3. $\operatorname{Sd}^r \mathcal{S}$'nin $\frac{k}{3 \cdot 2^r}$ açısındaki bir köşesinin yıldızı, $\frac{k}{2^r}$ merkezli, yarı genişliği $\frac{1}{2^r}$ olan yaya gider. Bu yay, $|\frac{k}{2^r} - \frac{j}{3}| \le \frac{1}{3} - \frac{1}{2^r}$ olduğunda bir $\frac{j}{3}$ köşesinin yıldızının içindedir. $r = 1$ için yay, bir noktası çıkarılmış bütün çemberdir. $r = 2$ ve $k = 2$ için $\frac{1}{2}$ merkezinin her köşeye uzaklığı en az $\frac{1}{6} > \frac{1}{12}$'dir. $r = 3$ için her noktanın bir köşeye uzaklığı en çok $\frac{1}{6} \le \frac{5}{24}$'tür, dolayısıyla en yakın bir köşe işe yarar.
:::

::: solution exr:lef-hopf-trace-proof
1. Vektörler bağımsızdır ve sayıları $\dim Z_k + \dim B_{k-1} = \dim C_k$'dir. $\varphi_k$ dönüşümü $B_k$ ve $Z_k$'yi korur, dolayısıyla matrisi blok üst üçgendir. Köşegen bloklar $\varphi_k|_{B_k}$, $Z_k / B_k = H_k(C)$ üzerinde $\varphi_*$ ve $C_k / Z_k$ üzerindeki dönüşümdür; $\partial$ bu sonuncuyu $\varphi_{k-1}|_{B_{k-1}}$ ile eşlenik kılar. Toplam, @lem:lef-chain-trace ispatındaki gibi teleskopiktir.
2. $f_k \otimes \mathbb{Z}/p$'nin matrisleri, $p$ modülünde $f_k$'nin matrisleridir. $\mathbb{Z}/p$ üzerinde madde 1 gereğince $H_k(X; \mathbb{Z}/p)$ üzerindeki izlerin toplamı, $p$ modülünde $\sum_k (-1)^k \operatorname{tr} f_k$'dir ve bu, @thm:lef-hopf-trace gereğince $L(f)$'dir.
3. Toplam $1 - 1 + 1 = 1 = L(\mathrm{id})$'dir.
:::

::: solution exr:lef-approximation-proof
1. $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$'dir ve $x_v$ bir koordinattır. Bir açık simpleksin kapanışı kapalı simplekstir ve $\operatorname{St} v$ açık simplekslerin sonlu bir birleşimidir.
2. $\mathcal{L}$'nin açık yıldızları $|\mathcal{L}|$'yi örter ve madde 1 gereğince açıktır, dolayısıyla ters görüntüleri bir açık örtü oluşturur. $|\mathcal{K}|$ uzayı kompakt bir metrik uzaydır, dolayısıyla @thm:cpt-lebesgue-number, her $B(x, \delta)$ yuvarı örtünün bir kümesinin içinde olan bir $\delta$ verir. Çapı $\delta$'dan küçük olan ve bir $a$ noktasını içeren bir $A$ kümesi $B(a, \delta)$'nın içindedir.
3. @lem:exc-diameter gereğince $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le (\frac{n}{n+1})^r \operatorname{mesh} \mathcal{K}$'dir ve bu $0$'a yakınsar. $\operatorname{Sd}^r \mathcal{K}$'ye uygulanan aynı lemma, inceliğin $r$ ile büyümediğini gösterir.
4. $x \in \operatorname{St} v$ ise $v$, $x$'in taşıyıcısının bir köşesidir, dolayısıyla $x$ ve $v$ ortak bir kapalı simplekstedir ve $|x - v| < \delta$'dır. Demek ki $\operatorname{St} v \subseteq B(v, \delta)$'dır; bu yuvar bir $f^{-1}(\operatorname{St} w)$'nin içindedir ve $g(v) = w$ alırız. O zaman @lem:lef-approximation-close, $g$'nin simpleksel ve $f$'ye homotop olduğunu gösterir.
5. $x_v > 0$ ise $|g|(x) = \sum_u x_u e_{g(u)}$'nun $g(v)$'deki koordinatı en az $x_v > 0$'dır.
6. $r = 0$ için $\operatorname{St} 0 = [0, 1)$, $0$ ve $\frac{1}{2}$'yi içerir ve $f(0) = 0 \notin \operatorname{St} 1$ ve $f(\frac{1}{2}) = 1 \notin \operatorname{St} 0$'dır. $r = 1$ için $g(0) = 0$, $g(\frac{1}{2}) = 1$ ve $g(1) = 0$ alın. O zaman $f([0, \frac{1}{2})) = [0, 1)$, $f((0, 1)) = (0, 1]$ ve $f((\frac{1}{2}, 1]) = [0, 1)$ doğru yıldızların içindedir.
:::

::: solution exr:lef-torus-proof
1. Kümeler $\varnothing$, $\{ 1 \}$, $\{ 2 \}$ ve $\{ 1, 2 \}$'dir ve $1 - a_{11} - a_{22} + \det A$ verir.
2. Boş küme $1$, tek elemanlı kümeler $-(0 + 0 + 1)$, iki elemanlı kümeler $0 + 0 + 0$ ve bütün küme $-\det A = -1$ verir. Toplam $-1$'dir ve son satır boyunca açılımla $\det(I - A) = -1$'dir.
3. $A - I$'nın çekirdeği $\mathbb{R}^n$'nin sıfırdan farklı bir alt uzayıdır. Noktaları sabittir ve $0$'dan geçen bir doğrunun $\mathbb{Z}^n$ modülünde sonsuz sayıda farklı noktası vardır.
:::

::: solution exr:lef-periodic-count
1. $\det(I - A^n) = 1 - t_n + 1 = 2 - t_n$ ve $t_n = \lambda^n + \lambda^{-n} > 2$'dir. $\lambda^{\pm 1}$ sayıları $x^2 - 3 x + 1$'in kökleridir ve bu, özyinelemeyi verir.
2. $t_n = 2, 3, 7, 18, 47, 123, 322$'dir, dolayısıyla $N_1, \ldots, N_6 = 1, 5, 16, 45, 121, 320$'dir.
3. $f^n x = x$ olan bir noktanın, $n$'yi bölen bir $d$ en küçük periyodu vardır. Demek ki $P_1, \ldots, P_6 = 1, 4, 15, 40, 120, 300$'dür. En küçük periyodu $n$ olan noktalar, her biri $n$ noktalı yörüngelere ayrılır.
:::

::: solution exr:lef-lefschetz1926
1. $z^d = z$ olan $(z, z^d)$ noktaları; bunların sayısı $|d - 1|$'dir.
2. $\det = 1 - d = L(f_d)$'dir.
3. Her kesişmede grafiğin eğimi $3$, köşegenin eğimi $1$'dir, dolayısıyla teğet yönler ikilisinin yönlendirmesi her seferinde aynıdır. Her kesişme $-1$ sayılır ve $-2$ toplamı, madde 2'nin $1 - 3$ kesişim sayısıdır.
:::

::: solution exr:lef-hopf1929
1. $x$'in taşıyıcısı $s$ ise $|f|(x)$'in taşıyıcısı $f(s)$'dir. Bir sabit nokta $f(s) = s$ verir.
2. $r$'nin, düşey eksen etrafındaki $\pi$ açılı dönmeyle bileşkesini alın. Bileşke antipodal dönüşümdür ve dönme birim dönüşüme homotoptur.
3. $L(f) = 1 + \deg f = 0$, $\deg f = -1 = \deg a$ verir. Hopf'un teoremi gereğince $f \simeq a$'dır ve $a$'nın sabit noktası yoktur.
:::

::: solution exr:lef-compute
1. `Number` $2$, $0$ ve $1$ verir, `HomologyTraces` de öyle.
2. Sayılar $1, 5, 16, 45, 121, 320, 841, 2205, \ldots$'tir ve $n = 20$ için $228\,826\,125$'e kadar gider; $n \le 8$ için `TorusFixed` aynı sonucu verir.
3. Böyle $120$ matris vardır; $60$'ı için $\det(I - A) = 1$, $60$'ı için $\det(I - A) = -1$'dir.
:::

::: solution exr:lef-lean-cat
`Matrix.det_fin_two` determinantı açar ve `simp`, $I - A$'nın elemanlarını ve aritmetiği hesaplar.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  simp [Matrix.det_fin_two]
```
:::
