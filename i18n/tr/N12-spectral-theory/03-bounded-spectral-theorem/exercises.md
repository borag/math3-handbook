---
title: "Alıştırmalar"
source: content/N12-spectral-theory/03-bounded-spectral-theorem/exercises.md
source_hash: "21a4cb5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spbd-diagonal-matrix {level=1}
Farklı olmaları gerekmeyen gerçek $d_j$'lerle $D = \operatorname{diag}(d_1, \dots, d_n)$ olsun. $x$'in spektral ölçüsünün $\sum_j |x_j|^2 \delta_{d_j}$ olduğunu gösterin. $D = \operatorname{diag}(0, 1, 1, 3)$ için $\mu_x = \frac12 (\delta_1 + \delta_3)$ olan bütün $x$ birim vektörlerini betimleyin ve bunlar için $E([1, 2]) x$'i hesaplayın.
:::

::: exercise exr:spbd-reflection {level=1}
$R$ öz-eşlenik, $R^2 = I$ ve $R \ne \pm I$ olsun. $\sigma(R) = \{-1, 1\}$ ve $E(\{1\}) = \frac12 (I + R)$ olduğunu gösterin. $L^2(\mathbb{R})$ üzerinde $(R u)(t) = u(-t)$ için $u = \chi_{[0, 1]}$'in spektral ölçüsünü bulun.
:::

::: exercise exr:spbd-square-root {level=1}
$A$ öz-eşlenik ve bütün $x$ için $\langle x, A x \rangle \ge 0$ olsun. $\sqrt A = f(A)$'yı, $\sigma(A)$ üzerinde $f(t) = \sqrt t$ ile, Borel hesabıyla tanımlayın. $\sqrt A$'nın öz-eşlenik olduğunu, $\langle x, \sqrt A x \rangle \ge 0$ ve $(\sqrt A)^2 = A$ olduğunu ve bunun @prop:gelf-square-root önermesindeki karekök olduğunu gösterin. $x$'in $\sqrt A$ için spektral ölçüsünü $\mu_x$ cinsinden bulun.
:::

::: exercise exr:spbd-multiplication-measure {level=1}
$g(t) = t^2$ olsun ve $M_g$, $L^2[0, 1]$ üzerinde etki etsin. $u = 1$ ve $u(t) = t$'nin $M_g$ için spektral ölçülerini ve $E([0, \frac14])$ izdüşümünü bulun.
:::

::: exercise exr:spbd-pvm-integral {level=2}
@prop:spbd-pvm-integral önermesini ispatlayın. Önce basit $s$ için $\int s \, dE = \sum_j c_j E(\Omega_j)$'yi tanımlayın ve bunun $s$'nin gösterimine bağlı olmadığını, doğrusal ve çarpımsal olduğunu ve $\lVert (\int s \, dE) x \rVert^2 = \int |s|^2 \, d\mu^E_x$ olduğunu gösterin. Sonra düzgün limitlere geçin.
:::

::: exercise exr:spbd-support {level=2}
@prop:spbd-support önermesini ispatlayın. Madde 1 için, $\lambda \in \sigma(A)$'nın destekte olduğunu önermeden sonraki ipucuyla gösterin. Sonra, $E((\lambda - \frac1n, \lambda + \frac1n))$'lerin görüntülerindeki birim vektörleri kullanarak, desteğin bir $\lambda$ noktasının yaklaşık bir özdeğer olduğunu gösterin.
:::

::: exercise exr:spbd-semicircle {level=2}
$\mathbb{N} = \{1, 2, \dots\}$ olmak üzere $\ell^2(\mathbb{N})$ üzerinde, $u(0) = 0$ ile, $(A u)(n) = 2 u(n) - u(n + 1) - u(n - 1)$ olsun. $(U u)(\theta) = \sum_n u(n) \sqrt 2 \sin n\theta$'nın $\ell^2(\mathbb{N})$'den $L^2((0, \pi), d\theta / \pi)$ üzerine üniter olduğunu ve $U A U^{-1}$'in $2 - 2 \cos \theta$ ile çarpma olduğunu gösterin. Buradan, $\delta_1$'in spektral ölçüsünün yoğunluğunun $[0, 4]$ üzerinde $\frac{1}{2\pi} \sqrt{\lambda (4 - \lambda)}$, yani yarım çember yasası olduğunu çıkarın ve $k \le 3$ için $1, 2, 5, 14$ momentlerini $\langle \delta_1, A^k \delta_1 \rangle$ ile karşılaştırarak kontrol edin.
:::

::: exercise exr:spbd-arcsine-moments {level=2}
@eq:spbd-central-binomial eşitliğini integral alarak ispatlayın: $\lambda = 4 \sin^2 \varphi$ koyun ve $\int_0^{\pi/2} \sin^{2k} \varphi \, d\varphi = \frac{\pi}{2} \binom{2k}{k} 4^{-k}$ Wallis formülünü kullanın. Arksinüs yoğunluğunun toplam kütlesinin $1$ olduğunu da kontrol edin.
:::

::: exercise exr:spbd-multiplicity {level=2}
$L^2[0, 1]$ üzerindeki $M_x$ için $1$'in devirli bir vektör olduğunu gösterin. $L^2[0, 1] \oplus L^2[0, 1]$ üzerindeki $M_x \oplus M_x$'in devirli vektörünün olmadığını gösterin: $(f, g)$ için $(\overline{g}, -\overline{f})$ vektörü her $p(A)(f, g)$'ye ortogonaldir. Buradan, iki operatörün spektrumlarının ve spektral tiplerinin aynı olduğunu ama üniter olarak denk olmadıklarını çıkarın.
:::

::: exercise exr:spbd-spectrum-supports {level=3}
$\sigma(A)$'nın, $x \in \mathcal{H}$ olmak üzere $\mu_x$ ölçülerinin desteklerinin birleşiminin kapanışı olduğunu gösterin. $\mathcal{H}$ ayrılabilirse, desteği $\sigma(A)$'nın tamamı olan bir $x$'in var olduğunu gösterin ve hiçbir $x$'in devirli olmadığı bir örnek verin.
:::

::: exercise exr:spbd-cantor-singular {level=3}
$\mu_c$, dağılım fonksiyonu $F$ Cantor fonksiyonu olan Cantor ölçüsü olsun. $F$ sürekli olduğundan $\mu_c$'nin atomunun olmadığını ve Cantor kümesinin $\mu_c$ ölçüsünün $1$, Lebesgue ölçüsünün ise $0$ olduğunu gösterin. Buradan, $L^2(\mu_c)$ üzerinde $x$ ile çarpmanın spektrumunun saf tekil sürekli ve Cantor kümesine eşit olduğunu çıkarın.
:::

::: exercise exr:spbd-rank-one {level=3}
@ex:spbd-rank-one örneğindeki gibi, gerçek $c \ne 0$ ile $L^2[0, 1]$ üzerinde $B_c u = x u + c \langle 1, u \rangle 1$ olsun. $B_c$'nin öz-eşlenik olduğunu ve $[0, 1]$ içinde özdeğerinin olmadığını gösterin. $[0, 1]$ dışında tek bir özdeğerinin olduğunu, bunun $c$'nin iki işareti için de @ex:spbd-rank-one örneğindeki formülle verildiğini ve $1$'in spektral ölçüsünün orada, kütlesi $\lambda (\lambda - 1) / c^2$ olan bir atomu olduğunu gösterin.
:::

::: exercise exr:spbd-normal-parts {level=3}
@thm:spbd-normal teoremini, @thm:gelf-functional-calculus olmadan, birbiriyle değişmeli olan $B = \frac12 (T + T^*)$ ve $C = \frac{1}{2i} (T - T^*)$ öz-eşlenik kısımlarından ispatlayın. Her $E_B(\Omega)$'nın her $E_C(\Omega')$ ile değişmeli olduğunu gösterin. $\sigma(B)$ ve $\sigma(C)$'yi küçük çaplı $\Omega_i$ ve $\Omega'_j$ Borel kümelerine bölüntüleyin, $(s_i, t_j) \in \Omega_i \times \Omega'_j$ seçin ve $\sum_{i, j} f(s_i, t_j) E_B(\Omega_i) E_C(\Omega'_j)$ toplamlarının her $f \in C(\sigma(B) \times \sigma(C))$ için normda yakınsadığını gösterin. Sonra @thm:spbd-borel-calculus teoreminden sonraki açıklamayı uygulayın.
:::

::: exercise exr:spbd-powers {level=3}
$A$ öz-eşlenik ve $\sigma(A) \subseteq [0, 1]$ olsun. Güçlü olarak $A^n \to E(\{1\})$ olduğunu ve yakınsamanın, ancak ve ancak $1$, $\sigma(A)$'nın bir limit noktası değilse normda olduğunu gösterin. $L^2[0, 1]$ üzerindeki $M_x$ için ve bir izdüşüm için limitler nedir?
:::

::: exercise exr:spbd-von-neumann {level=4 source=vonneumann1930}
Von Neumann, sınırsız öz-eşlenik bir $A$ için spektral teoremi onun $V = (A - i)(A + i)^{-1}$ Cayley dönüşümü yoluyla ispatladı. @prop:sadj-cayley gereğince $V$ üniterdir, $1 - V$ birebirdir, görüntüsü $D(A)$'dır ve $A = i (1 + V)(1 - V)^{-1}$'dir. $F$, $V$'nin izdüşüm değerli ölçüsü olsun ve $E(\Omega) = F(\{ z \in \mathbb{T} \setminus \{1\} : i (1 + z)/(1 - z) \in \Omega \})$ olsun. $F(\{1\}) = 0$ olduğunu, $E$'nin $\mathbb{R}$ üzerinde izdüşüm değerli bir ölçü olduğunu ve $x \in D(A)$ için $\langle x, A x \rangle = \int \lambda \, d\mu^E_x(\lambda)$ olduğunu gösterin.
:::

::: exercise exr:spbd-riesz-monotone {level=4 source=riesznagy1955}
Riesz spektral izdüşümleri ölçüler olmadan kurdu. $A$ öz-eşlenik olsun. Önce, öz-eşlenik operatörlerin azalan bir $S_1 \ge S_2 \ge \dots \ge 0$ dizisinin güçlü yakınsadığını gösterin. $t \in \mathbb{R}$ için, $\sigma(A)$ üzerinde $\chi_{(-\infty, t]}$'ye azalan $p_n$ polinomları seçin ve $E(t)$, $p_n(A)$'nın güçlü limiti olsun. $E(t)$'nin seçime bağlı olmayan bir izdüşüm olduğunu, $t$'ye göre arttığını ve sağdan sürekli olduğunu gösterin. Son olarak, bölüntünün inceliği $0$'a yakınsarken $A$'nın $\sum_j \lambda_j (E(t_j) - E(t_{j-1}))$ toplamlarının norm limiti olduğunu gösterin.
:::

::: exercise exr:spbd-moments-compute {level=2 compute=true}
$A$, $-\Delta$'nın $\{-31, \dots, 31\}$ penceresindeki matrisi olmak üzere, $k \le 30$ için $v_k = A^k\delta_0$ vektörlerini, her adımda $A$'yı bir kez uygulayarak, bir kez 64 bitlik tam sayılarla ve bir kez kayan noktayla hesaplayın. Tam sayı değerlerinin $v_k(0) = \binom{2k}{k}$ eşitliğini sağladığını kontrol edin. Kayan nokta vektörünün bir elemanının yanlış olduğu ilk $k$'yi bulun ve bu $k$'nin, her adımın üç terimini toplama sırasına neden bağlı olmadığını açıklayın.
:::

::: exercise exr:spbd-lean-real-spectrum {level=2 lean=true}
Mathlib'de `IsSelfAdjoint.mem_spectrum_eq_re`, bir C*-cebirinin öz-eşlenik bir elemanının spektrumundaki bir $z$ noktasının $z = \operatorname{Re} z$ eşitliğini sağladığını söyler. Bunu Lean'de, karmaşık bir Hilbert uzayı üzerindeki `H →L[ℂ] H` sınırlı operatörlerindeki $A$ için ifade edin ve spektrumun her noktasının sanal kısmının $0$ olduğunu çıkarın.
:::

## Konuşalım

- Bir matris, özvektörlerden oluşan bir tabanda köşegendir. Bir sınıf arkadaşınıza $M_x$ ve $-\Delta$'nın hangi anlamda köşegen olduğunu, $E(\Omega)$ izdüşümlerini, çarpma biçimini ve @eq:spbd-riemann içindeki toplamları kullanarak açıklayın.
- Borel hesabının @thm:spbd-borel-calculus teoreminin 3. maddesinde neden güçlü yakınsamaya gerek duyduğunu ve operatör normunda neyin ters gittiğini tartışın.
- $M_x \oplus M_x$'in spektrumu $M_x$'inkine eşittir. Öz-eşlenik bir operatörü üniter denklik farkıyla, spektrumun ötesinde hangi verilerin belirlediğini tartışın.
- Proje: $-\Delta$'nın $\{-n, \dots, n\}$ üzerindeki matrisi için Lanczos sürecini rastgele bir birim vektörle çalıştırın ve $N$ büyüdükçe Gauss düğümlerinin $[0, 4]$'ü nasıl doldurduğunu izleyin.
