---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/11-perturbation-kam/exercises.md
source_hash: "3ae0faa6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kam-mean-sin {level=1}
$\sin^2t$'nin bir periyot üzerinden ortalamasını hesaplayın. $x' = -\varepsilon x\sin^2t$, $x(0) = 1$ denkleminin ortalamasını alın ve ortalamayı kesin çözümle karşılaştırın.
:::

::: exercise exr:kam-rotor-area {level=1}
@eq:kam-rotor dönüşümünün Jacobi determinantını hesaplayın. Sonra dönüşümü iki kaymanın bileşkesi olarak yazın ve tersini bulun.
:::

::: exercise exr:kam-fixed-points {level=1}
$K > 0$ için @eq:kam-rotor dönüşümünün silindir üzerindeki bütün sabit noktalarını bulun. Türevin özdeğerlerini bulun ve bir sabit noktanın nerede eyer noktası, nerede eliptik olduğuna karar verin.
:::

::: exercise exr:kam-accelerator {level=1}
$K = 2\pi$ olsun. @eq:kam-rotor dönüşümünün $(q, p) = (\pi/2, 0)$'dan çıkan yörüngesini izleyin. $K = 2\pi$ için hiçbir değişmez çemberin silindiri dolanmadığı sonucuna varın.
:::

::: exercise exr:kam-kapitza {level=2}
@prop:kam-kapitza önermesini ispatlayın.
:::

::: exercise exr:kam-section-area {level=2}
@prop:kam-section-area önermesini ispatlayın.
:::

::: exercise exr:kam-homological {level=2}
$\nu = (1, \sqrt2)$ olsun. @eq:kam-homological denklemini $h = \cos\varphi_1\cos\varphi_2 + \sin(3\varphi_1 - 2\varphi_2)$ için çözün. Çözümün hangi terimi en büyüktür ve neden? Bu $h$ için hangi $\nu$'lerde çözüm yoktur?
:::

::: exercise exr:kam-golden {level=2}
$\alpha = (\sqrt5 - 1)/2$ olsun. $\gamma = (3 - \sqrt5)/2$ ile bütün $z \in \mathbb{Z}^2$, $z \ne 0$ için $\lvert z_1 + z_2\alpha\rvert \ge \gamma/\lvert z\rvert$ olduğunu ispatlayın. İpucu: $\alpha'$, $x^2 + x - 1$'in öteki kökü olmak üzere, $z_1 + z_2\alpha'$ ile çarpın.
:::

::: exercise exr:kam-duffing {level=2}
@prop:kam-lindstedt-duffing önermesini ispatlayın. Sınırlar için periyot integralinde $x = A\sin u$ değişken değiştirmesini kullanın.
:::

::: exercise exr:kam-rope {level=2}
@eq:kam-rope-laws yasalarını küçük salınımların etkisinden çıkarın. $\ell q_{\max}$ yatay yer değiştirmesi $\ell$ ile nasıl değişir? $g = 9.81$ m/s$^2$ ise ve ip $1$ m'den $2$ m'ye uzuyorsa, yasaların iyi olduğu bir süre verin.
:::

::: exercise exr:kam-averaging {level=3}
@thm:kam-averaging teoremini ispatlayın.
:::

::: exercise exr:kam-adiabatic {level=3}
@prop:kam-adiabatic önermesini ispatlayın.
:::

::: exercise exr:kam-diophantine-measure {level=3}
@prop:kam-diophantine-measure önermesini ispatlayın.
:::

::: exercise exr:kam-resonance-pendulum {level=3}
@prop:kam-resonance-pendulum önermesini ispatlayın.
:::

::: exercise exr:kam-kolmogorov {level=4 source=kolmogorov1954}
Bu, Kolmogorov'un yinelemesinin bir adımıdır. $\nu$, @eq:kam-diophantine koşulunu sağlasın ve
$$ H = \langle\nu, I\rangle + \tfrac12\langle Q(\varphi)I, I\rangle + \varepsilon\bigl( A(\varphi) + \langle B(\varphi), I\rangle \bigr) , $$ {#eq:kam-exr-kolmogorov}
olsun; burada simetrik $Q$ matrisi, $A$ fonksiyonu ve $B$ vektörü $T^n$ üzerinde pürüzsüzdür. Kolaylık olsun diye $H$'nin $I$'ya göre üçüncü ya da daha yüksek mertebeden terimi yoktur. $Q$'nun $\bar Q$ ortalaması tersinir olsun. $\xi \in \mathbb{R}^n$ ile $\langle\varphi, I'\rangle + \varepsilon(X(\varphi) + \langle\xi, \varphi\rangle + \langle Y(\varphi), I'\rangle)$ biçiminde bir üreteç fonksiyon arayın. $X$, $\xi$ ve $Y$'nin, yeni değişkenlerde
$$ H = E' + \langle\nu, I'\rangle + \tfrac12\langle Q'(\varphi')I', I'\rangle + O(\varepsilon^2) $$ {#eq:kam-exr-step}
olacak biçimde seçilebildiğini gösterin; burada $E'$ bir sabittir ve sınırlı $I'$ için $Q' = Q + O(\varepsilon)$'dur. $\bar Q$'nun tersinir olduğunu nerede kullanırsınız?
:::

::: exercise exr:kam-poincare {level=4 source=poincare1892}
$n = 2$ olsun, $D$ açık ve bağlantılı olsun ve $H_0$, @eq:kam-nondegenerate koşulunu sağlasın. $F = F_0 + \varepsilon F_1 + \cdots$'nin katsayıları $T^2 \times D$ üzerinde pürüzsüz olsun ve $\varepsilon$'un her mertebesinde $\{F, H_0 + \varepsilon H_1\} = 0$ olsun. (a) $F_0$'ın yalnızca $I$'ya bağlı olduğunu gösterin. (b) $f_z(I)$ ve $h_z(I)$, $F_1$ ve $H_1$'in Fourier katsayıları olsun. $\langle z, \nu\rangle f_z = \langle z, \partial F_0/\partial I\rangle h_z$ olduğunu gösterin. (c) Bütün $z \ne 0$ ve bütün $I$ için $h_z(I) \ne 0$ olsun. $dF_0$ ve $dH_0$'ın her noktada doğrusal bağımlı olduğunu gösterin. (d) (c)'nin varsayımını sağlayan analitik bir $H_1$ verin.
:::

::: exercise exr:kam-compute-rotor {level=2 compute=true}
@alg:kam-rotor algoritmasını programlayın. $K = 0.5$ ve $K = 2$ için, $1000$ noktalık $40$ yörünge çizin. $(0.1, 0)$'dan çıkan yörüngeyi $100\,000$ darbe boyunca izleyin ve en büyük $\lvert p\rvert$'yi bildirin. Sonra başlangıcı $10^{-9}$ kadar değiştirin. Her $K$ için ne değişir?
:::

::: exercise exr:kam-lean {level=2 lean=true}
$\nu = (1, x)$ için, @prop:kam-dirichlet önermesinin güvercin yuvası ispatı $0 < z_2 \le N$ olan bir $z$ verebilir. Bunu Lean'de ispatlayın. Mathlib'de `Real.exists_int_int_abs_mul_sub_le`'yi arayın.

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  sorry
```
:::

::: lean exr:kam-lean
:::
