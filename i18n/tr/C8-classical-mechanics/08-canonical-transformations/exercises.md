---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/08-canonical-transformations/exercises.md
source_hash: "a56dcdfc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cano-quarter-turn {level=1}
$(q, p) \mapsto (p, -q)$'nun $\mathbb{R}^{2n}$'nin kanonik bir dönüşümü olduğunu gösterin. Onu iki kez uygularsanız hangi dönüşümü elde edersiniz?
:::

::: exercise exr:cano-squares {level=1}
$n = 1$ için $\{q^2, p^2\}$'yi @eq:cano-bracket-coordinates ile hesaplayın ve @eq:cano-square-bracket eşitliğini kontrol edin.
:::

::: exercise exr:cano-scaling {level=1}
$c \ne 0$ olsun. $(q, p) \mapsto (cq, p/c)$'nin kanonik olduğunu gösterin. $(q, p) \mapsto (aq, bp)$ hangi $a, b$ için kanoniktir?
:::

::: exercise exr:cano-bracket-rules {level=2}
@prop:cano-bracket-rules önermesini @eq:cano-bracket-derivative eşitliğinden ispatlayın.
:::

::: exercise exr:cano-angular {level=2}
@prop:cano-angular-brackets önermesini ispatlayın. Önce, sabit $\mathbf{a}$ ve $\mathbf{b}$ vektörleri için $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q}$ olduğunu gösterin.
:::

::: exercise exr:cano-linear {level=2}
@prop:cano-linear önermesini ispatlayın.
:::

::: exercise exr:cano-euler-canonical {level=2}
@prop:cano-euler-canonical önermesini ispatlayın.
:::

::: exercise exr:cano-verlet-composition {level=2}
@eq:cano-verlet içindeki $S_h$ adımını üç kanonik dönüşümün bileşkesi olarak yazın ve @prop:cano-verlet-canonical önermesini ispatlayın.
:::

::: exercise exr:cano-log-map {level=2}
$q > 0$, $0 < p < \pi$ üzerinde $Q = \ln(\sin p/q)$ ve $P = q\cot p$ olsun. $(q, p) \mapsto (Q, P)$'nin kanonik ve birebir olduğunu gösterin.
:::

::: exercise exr:cano-polar-lift {level=2}
$h(x, y) = (r, \theta)$, $y = 0$, $x \le 0$ yarı doğrusu çıkarılmış düzlemde kutupsal koordinatlar olsun. Kotanjant yükseltmenin $p_r = (xp_x + yp_y)/r$ ve $p_\theta = xp_y - yp_x$ verdiğini gösterin. $\frac12(p_x^2 + p_y^2)$'yi yeni koordinatlarda yazın.
:::

::: exercise exr:cano-jacobi {level=3}
@thm:cano-jacobi-identity teoremini iki yolla ispatlayın.

1. @eq:cano-bracket-fields eşitliğini bir $h$ fonksiyonuna uygulayın.
2. Kanonik koordinatlarda, @eq:cano-bracket-fields kullanmadan çalışın. Toplamın her teriminin tam olarak bir ikinci türev içerdiğini gösterin. Sonra $f$'nin hiçbir ikinci türevinin kalmadığını gösterin ve toplamın simetrisini kullanın.
:::

::: exercise exr:cano-characterization {level=3}
@thm:cano-characterization teoremini ispatlayın. Parantezlerden formlara geçiş adımı için @prop:cano-fields kullanın.
:::

::: exercise exr:cano-darboux-planar {level=3}
@prop:cano-darboux-planar önermesini ispatlayın. $f$'nin bir sıfırı varsa $dX \wedge dY = \sigma$'nın bir harita vermeyebileceğini bir örnekle gösterin.
:::

::: exercise exr:cano-kepler-algebra {level=3}
@prop:cano-kepler-algebra önermesini ispatlayın. $\mathbf{W} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p}$ ve $\mathbf{u} = \mathbf{q}/\lvert\mathbf{q}\rvert$ ile $m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$ yazın. Son iddia için şu matrisleri kullanın:
$$ R(\mathbf{a}, \mathbf{b}) = \begin{pmatrix} \hat{\mathbf{a}} & \mathbf{b} \\ -\mathbf{b}^{\mathsf T} & 0 \end{pmatrix} , \qquad \hat{\mathbf{a}}\mathbf{x} = \mathbf{a} \times \mathbf{x} . $$
:::

::: exercise exr:cano-moser {level=4 source=moser1965}
Moser iki formu bir yolla birleştirir ve onun boyunca ilerler.

1. $M$, boyutu $n \ge 1$ olan, kompakt, bağlantılı, yönlendirilmiş ve sınırsız bir manifold olsun; $\mu_0$, $\mu_1$, $\int_M\mu_0 = \int_M\mu_1$ olan pozitif hacim formları olsun. $\mu_t = \mu_0 + t(\mu_1 - \mu_0)$ koyun. $\mu_1 - \mu_0 = d\alpha$ ve $i_{Z_t}\mu_t = -\alpha$ olan bir $\alpha$ formunun ve $Z_t$ alanlarının bulunduğunu gösterin.
2. $\psi_t$, $\frac{d}{dt}\psi_t = Z_t \circ \psi_t$ ve $\psi_0 = \mathrm{id}$ olan dönüşümler olsun. $\psi_1$'in $M$'nin $\psi_1^*\mu_1 = \mu_0$ olan bir difeomorfizması olduğunu gösterin.
3. Akıl yürütmeyi, @thm:cano-darboux teoremini ispatlayacak biçimde değiştirin.
:::

::: exercise exr:cano-modified-hamiltonian {level=4 source=hairer2006}
$S_h$, $T = \frac12p^2$ ve $\mathbb{R}$ üzerinde pürüzsüz bir $U(q)$ için Störmer-Verlet adımı olsun. $G$ fonksiyonları için $\mathsf{A}G = \{G, T\}$ ve $\mathsf{B}G = \{G, U\}$ olsun.

1. $G \circ S_h$'nin $h$'ye göre Taylor serisinin $e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}G$ biçimsel çarpımı olduğunu gösterin.
2. $\tilde{H}_h = H + h^2H_2$, kompakt kümeler üzerinde $\tilde{H}_h \circ S_h - \tilde{H}_h = O(h^5)$'i sağlayacak biçimde $H_2$'yi bulun. @eq:cano-modified-verlet eşitliğini kontrol edin.
3. $S_h^k(z_0)$ noktalarının $kh \le t$ için kompakt bir kümede kaldığını varsayın. $C$, $h \le 1$'den, $k$'den ve $t$'den bağımsız olmak üzere $\lvert H(S_h^kz_0) - H(z_0) \rvert \le C(h^2 + th^4)$ olduğunu gösterin.
4. $(1, 0)$ başlangıcıyla sarkaç için en büyük enerji hatasını $h^2$ mertebesine kadar bulun. Onu @ex:cano-pendulum-energy ile karşılaştırın.
:::

::: exercise exr:cano-compute {level=2 compute=true}
@ex:cano-pendulum-energy örneğinin dört yöntemini $h = 0.1$ ve $h = 0.2$ ile çalıştırın ve $t = 10$, $10^3$ ve $10^4$'e kadarki en büyük enerji hatalarının tablosunu yapın. Hangi hatalar $t$ ile büyür? $h$ yarıya indirildiğinde her hata hangi çarpanla değişir?
:::

::: exercise exr:cano-lean {level=2 lean=true}
$J^2 = -I$ ve $J^{\mathsf T} = -J$'yi Lean'de ispatlayın. Mathlib'in `Matrix.J`'si bizim yazımımızda $-J$'dir ve iki olgu bu işarete bağlı değildir.

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 := by
  sorry

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ := by
  sorry
```
:::

::: lean exr:cano-lean
:::
