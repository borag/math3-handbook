---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/12-lefschetz/exercises.md
source_hash: "d2a3b40d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lef-sphere-identity {level=1}
$n \ge 1$ olsun.

1. $S^n$ için $L(\mathrm{id})$'yi hesaplayın ve onun $\chi(S^n)$ olduğunu kontrol edin.
2. $\mathbb{R}P^n$ için ve $\mathbb{C}P^n$ için $L(\mathrm{id})$'yi hesaplayın.
3. $L(\mathrm{id}) = 0$ olduğunda bile $S^n$'nin birim dönüşümünün neden sabit noktaları olduğunu açıklayın.
:::

::: exercise exr:lef-antipodal {level=1}
$a$, $n \ge 1$ olmak üzere $S^n$'nin antipodal dönüşümü olsun.

1. $n$ çift iken ve $n$ tek iken $L(a)$'yı @eq:lef-sphere ile hesaplayın.
2. $n$ tek sayı iken $a$'nın birim dönüşüme homotop olduğunu doğrudan gösterin ve madde 1 ile karşılaştırın.
3. $r$, bir koordinattaki yansıma olsun. $L(r)$'yi ve $r$'nin sabit noktalarının kümesini hesaplayın.
:::

::: exercise exr:lef-power-map {level=1}
$S^1$ üzerinde $f_d(z) = z^d$ olsun.

1. $f_d$'nin hücresel olduğu bir hücre yapısıyla, $L(f_d)$'yi Hopf iz formülüyle hesaplayın.
2. $d \ge 2$ için, sabit noktalarda $|d - 1|$ köşesi olan bir hücre yapısı ve $f_d$'nin onun üzerindeki matrislerini bulun.
3. $d \neq 1$ olmak üzere $f_d$'ye homotop olan her dönüşümün bir sabit noktası olduğunu gösterin.
:::

::: exercise exr:lef-stars {level=1}
$\mathcal{K}$, kapalı $\{ 0, 1, 2 \}$ üçgeninin bütün yüzleriyle birlikte kompleksi olsun.

1. $\operatorname{St} 0$'ı betimleyin ve $\operatorname{St} 0 \cap \operatorname{St} 1 \cap \operatorname{St} 2$'nin açık üçgen olduğunu gösterin.
2. $0 \mapsto 0$, $1 \mapsto 0$, $2 \mapsto 1$ köşe dönüşümünün bir $\mathcal{K} \to \mathcal{K}$ simpleksel dönüşümü olduğunu gösterin ve görüntüsünü betimleyin.
3. $f$, $0 \mapsto 1 \mapsto 2 \mapsto 0$ simpleksel dönüşümü olsun. $|f|$'nin tek bir sabit noktası olduğunu gösterin.
:::

::: exercise exr:lef-rp2 {level=2}
Bu alıştırma $\mathbb{R}P^2$'nin sabit nokta özelliğini ikinci bir yoldan gösterir.

1. $f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$ olsun. $p \colon S^2 \to \mathbb{R}P^2$ örtüsünü ve $\pi_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$'yi kullanarak $f p$'nin bir $\tilde{f} \colon S^2 \to S^2$ dönüşümüne yükseldiğini gösterin.
2. @prop:lef-sphere-degree gereğince bir $x$ için $\tilde{f}(x) = \pm x$'tir. $f$'nin bir sabit noktası olduğunu çıkarın.
3. Her $3 \times 3$ gerçek matrisin bir gerçek özvektörü olduğunu gösterin ve tersinir matrislerin indüklediği dönüşümler için teoremi çıkarın.
:::

::: exercise exr:lef-torus-matrix {level=2}
$T^2$ üzerinde $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ olsun.

1. $L(f_A)$'yı @thm:lef-torus ile hesaplayın.
2. $f_A$'nın sabit noktalarını listeleyin.
3. $L(f_A^2)$'yi ve $f_A^2$'nin sabit noktalarının sayısını hesaplayın.
:::

::: exercise exr:lef-free-z3 {level=2}
$n \ge 1$ olsun.

1. $\mathbb{Z}/3$'ün $S^{2n}$ üzerinde serbest etkisi olmadığını @prop:lef-free-action ile gösterin.
2. Bölüm uzayının sonlu bir CW kompleksi olduğunu kabul ederek, aynısını @prop:lef-free-action önermesinin 2. maddesiyle ispatlayın.
3. $\mathbb{Z}/3$'ün $S^1$ üzerinde ve $S^3$ üzerinde bir serbest etkisini bulun ve bir $g$ üreteci için $L(g)$'yi hesaplayın.
:::

::: exercise exr:lef-contractible {level=2}
$X$, sonlu bir simpleksel kompleksin bağlantılı bir retraktı olsun.

1. Sabit bir dönüşüme homotop olan her $f \colon X \to X$ dönüşümünün bir sabit noktası olduğunu gösterin.
2. Büzülebilir bir uzay üzerinden çarpanlara ayrılan her $f \colon X \to X$ dönüşümünün bir sabit noktası olduğunu gösterin.
3. $f \colon S^n \to S^n$ örten olmayan bir dönüşüm olsun. $f$'nin bir sabit noktası olduğunu gösterin.
:::

::: exercise exr:lef-klein {level=2}
$K$ Klein şişesi, yani tek bir köşesi olan, $a b a b^{-1}$ kelimesiyle kare olsun.

1. $H_1(K; \mathbb{Q}) \cong \mathbb{Q}$'yu $t$ ile çarpan bir $f$ dönüşümü için $L(f) = 1 - t$ olduğunu gösterin.
2. Karenin, $x$ koordinatı $a$ boyunca olmak üzere, $(x, y) \mapsto (x + \frac{1}{2}, y)$ dönüşümü, $K$'nin bir dönüşümünü indükler. Bunun sabit noktası olmadığını gösterin ve $t$'yi bulun.
3. Birim dönüşüme homotop olan her $f$ dönüşümü için $L(f) = 0$ olduğunu gösterin ve böyle bir sabit noktasız dönüşüm bulun.
:::

::: exercise exr:lef-surface-maps {level=2}
$M_g$, cinsi $g \ge 1$ olan kapalı ve yönlendirilebilir yüzey (@prop:cell-surfaces) olsun ve $f \colon M_g \to M_g$, $H_2(M_g) \cong \mathbb{Z}$'yi $d$ ile çarpsın ve $H_1(M_g) \cong \mathbb{Z}^{2g}$ üzerinde bir $B$ matrisiyle etki etsin.

1. $L(f) = 1 - \operatorname{tr} B + d$ olduğunu gösterin.
2. $M_g$'yi $\mathbb{R}^3$'e, onunla $2g + 2$ noktada kesişen bir doğruya göre simetrik olarak yerleştirin ve $f$, bu doğru etrafındaki $\pi$ açılı dönme olsun. $f$'nin $H_1(M_g)$ üzerinde $-1$ ile etki ettiğini kabul ederek $L(f)$'yi hesaplayın ve sabit noktaların sayısıyla karşılaştırın.
3. $g \ge 2$ iken $B = I$ ve $d = 1$ olan her dönüşümün bir sabit noktası olduğunu gösterin.
:::

::: exercise exr:lef-degree-square {level=2}
Kısım 12.3'ün $\mathcal{S}$ üçgenini ve onun altbölüntüsünü kullanın.

1. $k$, $\frac{k}{6}$ açısının indisi olmak üzere, $\operatorname{Sd} \mathcal{S}$'nin, $3$ modülünde $k \mapsto -k$ köşe dönüşümünün $z \mapsto z^{-2}$ için bir simpleksel yaklaşım olduğunu gösterin.
2. Dereceyi @eq:lef-degree-count ile hesaplayın.
3. $z \mapsto z^3$'ün $r = 3$ için bir $\operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$ simpleksel yaklaşımı olduğunu, ama $r \le 2$ için olmadığını gösterin.
:::

::: exercise exr:lef-hopf-trace-proof {level=3}
Bu alıştırma @lem:lef-chain-trace lemmasını $\mathbb{Q}$ yerine herhangi bir $F$ cismi üzerinde ispatlar ve onu bir asal modülünde uygular.

1. $C_k$'de $B_k$'nin bir tabanını seçin, onu $Z_k$'nin bir tabanına genişletin ve sınırları $B_{k-1}$'in seçilen tabanı olan vektörleri ekleyin. Bunun $C_k$'nin bir tabanı olduğunu ve $\varphi_k$'nin bu tabandaki matrisinin blok üst üçgen olduğunu gösterin ve üç köşegen bloğu belirleyin. $F$ üzerinde @eq:lef-chain-trace eşitliğini çıkarın.
2. $f$, sonlu bir CW kompleksinin hücresel bir dönüşümü ve $p$ bir asal olsun. $H_k(X; \mathbb{Z}/p) \cong H_k(C^{\mathrm{CW}}(X) \otimes \mathbb{Z}/p)$ olduğunu kabul ederek, $p$ modülünde $\sum_k (-1)^k \operatorname{tr} f_*|_{H_k(X; \mathbb{Z}/p)} \equiv L(f)$ olduğunu gösterin.
3. Madde 2'yi, $k \le 2$ olan üç $H_k(\mathbb{R}P^2; \mathbb{Z}/2)$ grubunun hepsinin $\mathbb{Z}/2$ olduğu, $\mathbb{R}P^2$'nin birim dönüşümü ve $p = 2$ için kontrol edin.
:::

::: exercise exr:lef-approximation-proof {level=3}
Bu alıştırma @thm:lef-simplicial-approximation teoremini adım adım ispatlar. $f \colon |\mathcal{K}| \to |\mathcal{L}|$ bir dönüşüm olsun.

1. $|\mathcal{K}|$ üzerinde $x \mapsto x_v$'nin sürekli, dolayısıyla $\operatorname{St} v$'nin açık olduğunu ve $\operatorname{St} v$'nin kapanışının, $v$'yi içeren kapalı simplekslerin birleşimi olduğunu gösterin.
2. $\mathcal{L}$'nin $w$ köşeleri için $f^{-1}(\operatorname{St} w)$ kümelerinin, $|\mathcal{K}|$'nin, bir $\delta > 0$ Lebesgue sayısı olan bir açık örtüsünü oluşturduğunu gösterin. $|\mathcal{K}|$'nin, çapı $\delta$'dan küçük olan her alt kümesinin örtünün bir kümesinin içinde olduğunu gösterin.
3. @lem:exc-diameter lemmasını kullanarak $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$ olan bir $r$ bulun ve her daha büyük $r$'nin de işe yaradığını gösterin.
4. Böyle bir $r$ için, $\operatorname{Sd}^r \mathcal{K}$'nin her $\operatorname{St} v$ açık yıldızının $B(v, \delta)$ yuvarının içinde olduğunu gösterin. $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$ olan bir $g$ köşe dönüşümünün var olduğunu çıkarın ve ispatı @lem:lef-approximation-close ile bitirin.
5. $f$ zaten bir $g$ simpleksel dönüşümünün $|g|$ dönüşümü ise, $r = 0$ ile $g$'nin $f$ için bir simpleksel yaklaşım olduğunu gösterin.
6. $\mathcal{K}$, $\{ 0, 1 \}$ ayrıtı, $|\mathcal{K}|$, $x = x_1$ yoluyla $[0, 1]$ ile özdeşleştirilmiş ve $f(x) = 4 x (1 - x)$ olsun. $f$ için bir $\operatorname{Sd}^r \mathcal{K} \to \mathcal{K}$ simpleksel yaklaşımının var olduğu en küçük $r$'yi ve bir yaklaşım bulun.
:::

::: exercise exr:lef-torus-proof {level=3}
Bu alıştırma @thm:lef-torus teoremini elle kontrol eder.

1. $n = 2$ için $\sum_S (-1)^{|S|} \det A_{S S} = 1 - \operatorname{tr} A + \det A = \det(I - A)$ olduğunu gösterin.
2. $n = 3$ için $8$ tane $S$ kümesi üzerinden toplamı açıkça yazın ve onu $A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ için $\det(I - A)$ ile karşılaştırarak kontrol edin.
3. $\det(I - A) = 0$ ise $f_A$'nın sonsuz sayıda sabit noktası olduğunu gösterin.
:::

::: exercise exr:lef-periodic-count {level=3}
$A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, özdeğerleri $\lambda$ ve $\lambda^{-1}$ olan matris ve $N_n$, $f_A^n$'nin sabit noktalarının sayısı olsun.

1. $N_n = \lambda^n + \lambda^{-n} - 2$ olduğunu ve $t_n = \operatorname{tr} A^n$'nin, $t_0 = 2$ ve $t_1 = 3$ ile $t_{n+1} = 3 t_n - t_{n-1}$'i sağladığını gösterin.
2. $N_1, \ldots, N_6$'yı hesaplayın.
3. $P_n$, en küçük periyodu $n$ olan noktaların sayısı olsun. $N_n = \sum_{d \mid n} P_d$ olduğunu gösterin ve $P_1, \ldots, P_6$'yı hesaplayın. $n$'nin $P_n$'yi böldüğünü kontrol edin.
:::

::: exercise exr:lef-lefschetz1926 {level=4 source=lefschetz1926}
Lefschetz, teoremini önce manifoldlar için, $M \times M$'de $f$'nin grafiğinin köşegenle kesişimlerini sayarak ispatladı.

1. $S^1$ üzerinde $d \neq 1$ olan $f_d$ için, $T^2$'de $f_d$'nin grafiği ile köşegenin $|d - 1|$ noktada kesiştiğini gösterin.
2. $H_1(T^2) \cong \mathbb{Z}^2$'de $f_d$'nin grafiğinin sınıfı $(1, d)$, köşegenin sınıfı $(1, 1)$'dir. Bunların kesişim sayısı, yani @fig:pdual-intersection-torus içindeki gibi kesişmelerin işaretli sayısı, $\det \begin{pmatrix} 1 & 1 \\ d & 1 \end{pmatrix}$'dir. Bunun $L(f_d)$ olduğunu gösterin.
3. @fig:lef-opening içindeki her kesişmenin işaretinin aynı olduğunu gösterin ve bunu madde 2 ile ilişkilendirin.
:::

::: exercise exr:lef-hopf1929 {level=4 source=hopf1929}
Hopf, teoremi bütün sonlu komplekslere genişletti ve $L(f) = 0$ olan bir dönüşümün çoğu zaman sabit noktalarından kurtarılabildiğini gösterdi.

1. $f \colon \mathcal{K} \to \mathcal{K}$ bir simpleksel dönüşüm olsun. $|f|$'nin her sabit noktasının, $f(s) = s$ olan bir $|s|$ kapalı simpleksinde olduğunu gösterin.
2. $S^2$'nin ekvator düzlemine göre $r$ yansıması için, $r$'ye homotop, sabit noktasız bir dönüşüm bulun.
3. $S^2$ üzerinde $L(f) = 0$ olan her dönüşümün, sabit noktasız bir dönüşüme homotop olduğunu gösterin. Hopf'un, dereceleri aynı olan iki $S^n \to S^n$ dönüşümünün homotop olduğunu söyleyen teoremini kullanın.
:::

::: exercise exr:lef-compute {level=2 compute=true}
`examples/G5/lefschetz/lefschetz.go` dosyasındaki `Number`, `HomologyTraces`, `TorusCount` ve `TorusFixed` fonksiyonlarını kullanın.

1. $S^2$'nin, $T^2$'nin ve $\mathbb{R}P^2$'nin birim dönüşümlerinin $L$'sini hücresel komplekslerinden hesaplayın ve `Number` ile `HomologyTraces`'i karşılaştırın.
2. Kedi dönüşümü ve $n \le 20$ için $|\det(I - A^n)|$'yi hesaplayın ve onu $n \le 8$ için `TorusFixed`'in listelediği noktaların sayısıyla karşılaştırarak kontrol edin.
3. Elemanları $\{ -2, \ldots, 2 \}$'de olan ve $f_A$'nın tek bir sabit noktası olduğu bütün $2 \times 2$ tam sayı matrislerini bulun.
:::

::: exercise exr:lef-lean-cat {level=2 lean=true}
Kedi dönüşümü için $\det(I - A) = -1$'dir. Bunu Lean'de `Matrix.det_fin_two` ve `simp` ile ispatlayın.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  sorry
```
:::

::: lean exr:lef-lean-cat
:::
