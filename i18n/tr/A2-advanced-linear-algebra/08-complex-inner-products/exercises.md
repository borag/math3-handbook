---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/08-complex-inner-products/exercises.md
source_hash: "3514605b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cip-inner-c2 {level=1}
$\mathbb{C}^2$ içinde $z = (2 - i, 3i)$ ve $w = (1 + i, 1)$ olsun.

1. $\langle z, w \rangle$, $\langle w, z \rangle$, $\lVert z \rVert$ ve $\lVert w \rVert$ değerlerini hesaplayın ve Cauchy-Schwarz eşitsizliğini kontrol edin.
2. $\langle iz, w \rangle$ ve $\langle z, iw \rangle$ değerlerini hesaplayın ve 1. maddeyle karşılaştırın.
:::

::: exercise exr:cip-conjugate-transpose {level=1}
$A = \begin{pmatrix} 1 & 2i & 0 \\ 3 & 1 - i & i \end{pmatrix}$ olsun. $A^*$ matrisini bulun, $AA^*$ matrisini hesaplayın ve $AA^*$ matrisinin Hermitsel olduğunu kontrol edin.
:::

::: exercise exr:cip-unitary-check {level=1}
Bu matrislerden hangileri üniterdir? @thm:cip-unitary-equivalent içindeki 6. testi kullanın.

1. $\frac12\begin{pmatrix} 1 + i & 1 - i \\ 1 - i & 1 + i \end{pmatrix}$
2. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
3. $\frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$
4. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$

Madde 2'deki matris için özdeğerleri bulun ve bunların birim çember üzerinde olduğunu kontrol edin.
:::

::: exercise exr:cip-orthonormal-coords {level=1}
$e_1 = (1, i)/\sqrt2$ ve $e_2 = (i, 1)/\sqrt2$ vektörlerinin $\mathbb{C}^2$ uzayının bir ortonormal tabanı olduğunu gösterin. $v = (3, 1 + i)$ vektörünün koordinatlarını iki iç çarpımla bulun, @eq:cip-parseval ile verilen Parseval özdeşliğini kontrol edin ve $v$ vektörünü koordinatlarından yeniden kurun.
:::

::: exercise exr:cip-adjoint-poly {level=2}
$V$, karmaşık katsayılı $a + bx$ polinomlarının uzayı olsun. İç çarpım $\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$ ve $Dp = p'$ olsun.

1. $e_1 = 1$ ve $e_2 = \sqrt3\,(2x - 1)$ polinomlarının $V$'nin bir ortonormal tabanı olduğunu kontrol edin.
2. $D$ dönüşümünün bu tabandaki matrisini, sonra $D^*$ dönüşümünün matrisini ve $D^*1$ polinomunu bulun.
3. Cevabınızı kontrol edin: $V$ içindeki her $p$ için $\langle D^*1, p \rangle = \langle 1, Dp \rangle$.
4. @ex:cip-derivative, trigonometrik polinomlarda $D^* = -D$ olduğunu bulmuştu. Bunun burada neden geçerli olmadığını açıklayın.
:::

::: exercise exr:cip-hermitian-skew {level=2}
1. Her karmaşık $A$ matrisi için $A^*A$ ve $AA^*$ matrislerinin Hermitsel olduğunu ve $A - A^*$ matrisinin çarpık Hermitsel olduğunu gösterin.
2. $T = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$ matrisinin Kartezyen ayrışımını $T = A + iB$ biçiminde bulun.
3. Çarpık Hermitsel bir matrisin köşegen elemanlarının sanal eksen üzerinde olduğunu gösterin.
:::

::: exercise exr:cip-dft-four {level=2 compute=true}
Her vektörün 4. mertebeden ayrık Fourier dönüşümünü bulun ve her cevabı $f_0, f_1, f_2, f_3$ Fourier tabanıyla açıklayın.

1. $(1, 0, 0, 0)$
2. $(0, 1, 0, 0)$
3. $(1, -1, 1, -1)$
4. $(1, i, -1, -i)$
:::

::: exercise exr:cip-riesz-functional {level=2}
1. $\mathbb{C}^3$ üzerinde $\varphi(z) = z_1 + (1 + i)z_2 - iz_3$ fonksiyonelinin $u$ Riesz vektörünü bulun. $|\varphi(z)|$ ifadesinin birim $z$ vektörleri üzerindeki en büyük değerini ve bu değerin elde edildiği bir birim vektörü bulun.
2. @exr:cip-adjoint-poly alıştırmasındaki uzayda $\varphi(p) = p(1)$ fonksiyonelinin Riesz vektörünü bulun. Bunu $x \mapsto 1 - x$ değişimiyle @ex:cip-riesz-poly ile ilişkilendirin.
:::

::: exercise exr:cip-gram-schmidt-c3 {level=2 compute=true}
@alg:cip-gram-schmidt algoritmasını $a_1 = (1, 0, i)$, $a_2 = (i, 1, 0)$ ve $a_3 = (0, 0, 1)$ vektörlerine elle uygulayın. Sonucu $A = QR$ biçiminde yazın, $Q^*Q = I$ olduğunu kontrol edin ve sayılarınızı `cqr` paketinin `GramSchmidt` fonksiyonuyla kontrol edin.
:::

::: exercise exr:cip-parallelogram {level=2}
1. Karmaşık bir iç çarpım uzayında $\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$ paralelkenar yasasını ispatlayın.
2. $\mathbb{C}^2$ üzerinde $\lVert z \rVert_\infty = \max(|z_1|, |z_2|)$ tanımlayın. $u = (1, 0)$ ve $v = (0, 1)$ için paralelkenar yasasının sağlanmadığını gösterin. Uzunluğu $\lVert \cdot \rVert_\infty$ olan neden hiçbir Hermitsel iç çarpım bulunmadığını açıklayın.
:::

::: exercise exr:cip-polarization-real {level=3 lean=true}
1. Gerçek bir iç çarpım uzayında $\langle u, v \rangle = \frac14\left(\lVert u + v \rVert^2 - \lVert u - v \rVert^2\right)$ eşitliğini ispatlayın.
2. Karmaşık bir iç çarpım uzayında aynı sağ tarafın $\operatorname{Re}\langle u, v \rangle$ değerine eşit olduğunu ve $\operatorname{Im}\langle u, v \rangle = \operatorname{Re}\langle iu, v \rangle$ olduğunu gösterin.
3. Madde 2'yi kullanarak @prop:cip-polarization için ikinci bir ispat verin.
:::

::: lean exr:cip-polarization-real
:::

::: exercise exr:cip-kernel-range {level=3 lean=true}
$T : V \to W$, sonlu boyutlu karmaşık iç çarpım uzayları arasında bir doğrusal dönüşüm olsun.

1. @eq:cip-kernel-range içindeki ilk denklemden $\operatorname{range} T^* = (\ker T)^{\perp}$ olduğunu ispatlayın.
2. $T$'nin ancak ve ancak $T^*$ örten ise birebir olduğunu gösterin.
3. $\ker T^*T = \ker T$ olduğunu gösterin ve $T^*T$ ile $T$ dönüşümlerinin rankının aynı olduğunu çıkarın.
:::

::: lean exr:cip-kernel-range
:::

::: exercise exr:cip-gram-psd {level=3}
$v_1, \dots, v_m$ karmaşık bir iç çarpım uzayının vektörleri olsun. $G$, elemanları $G_{jk} = \langle v_j, v_k \rangle$ olan $m \times m$ matris, yani listenin Gram matrisi olsun.

1. $G$ matrisinin Hermitsel olduğunu gösterin.
2. $\mathbb{C}^m$ içindeki her $c$ için $c^*Gc = \lVert c_1v_1 + \dots + c_mv_m \rVert^2$ olduğunu, dolayısıyla $c^*Gc \ge 0$ olduğunu gösterin.
3. $G$ matrisinin ancak ve ancak $v_1, \dots, v_m$ vektörleri doğrusal bağımsız ise tersinir olduğunu gösterin.
4. $m = 2$ için $\det G \ge 0$ koşulunun Cauchy-Schwarz eşitsizliği olduğunu gösterin.
:::

::: exercise exr:cip-unitary-hermitian {level=3}
1. $P$, $V$ uzayının bir $U$ alt uzayı üzerine ortogonal izdüşüm olsun. $P^* = P$ olduğunu ve $U_P = 2P - I$ dönüşümünün hem üniter hem öz-eşlenik olduğunu gösterin. $U_P$ dönüşümünü sözle anlatın.
2. Tersine, $S$ hem üniter hem öz-eşlenik olsun. $S^2 = I$ olduğunu, $S$'nin her özdeğerinin $1$ ya da $-1$ olduğunu ve $P = (S + I)/2$ dönüşümünün bir ortogonal izdüşüm olduğunu gösterin.
:::

::: exercise exr:cip-convolution {level=3 compute=true}
$\mathbb{C}^N$ içindeki $x$ ve $y$ için dairesel evrişim, elemanları $(x \ast y)_j = \sum_{m=0}^{N-1} x_m\,y_{(j - m) \bmod N}$ olan $x \ast y$ vektörüdür.

1. $X$, $Y$ ve $Z$ sırasıyla $x$, $y$ ve $x \ast y$ vektörlerinin ayrık Fourier dönüşümleri olsun. $Z_k = \sqrt N\,X_kY_k$ olduğunu gösterin.
2. Dolaşımlı bir $C$ matrisinin elemanları $C_{jm} = c_{(j - m) \bmod N}$ olsun, yani $Cy = c \ast y$. Her $f_k$ Fourier vektörünün $C$ matrisinin bir özvektörü olduğunu çıkarın ve özdeğerini bulun.
3. Madde 1'i Go dilinde, `DFT` fonksiyonuyla, 16. mertebeden rastgele vektörler için kontrol edin.
:::

::: exercise exr:cip-numerical-range {level=4 source=toeplitz1918}
Toeplitz [@toeplitz1918] ve Hausdorff [@hausdorff1919] teoremini ispatlayın: sonlu boyutlu karmaşık bir iç çarpım uzayında bir $T$ operatörünün sayısal değer kümesi $W(T)$ dışbükeydir. $W(T)$ kümesinden, $u$ ve $v$ birim vektörleriyle $\alpha = \langle u, Tu \rangle$ ve $\beta = \langle v, Tv \rangle$ olmak üzere iki nokta alın ve $\alpha$ noktasından $\beta$ noktasına giden doğru parçasının $W(T)$ içinde olduğunu gösterin.
:::

::: exercise exr:cip-fft {level=4 compute=true source=cooley1965}
$N$ çift olsun. $E$ ve $O$, sırasıyla $(x_0, x_2, \dots, x_{N-2})$ ve $(x_1, x_3, \dots, x_{N-1})$ vektörlerinin $N/2$ mertebeli üniter ayrık Fourier dönüşümleri olsun.

1. $0 \le k < N/2$ için, $\omega = e^{2\pi i/N}$ olmak üzere şunu gösterin:
$$ X_k = \frac{E_k + \omega^{-k}O_k}{\sqrt2}, \qquad X_{k + N/2} = \frac{E_k - \omega^{-k}O_k}{\sqrt2} . $$
2. Madde 1'i tekrar tekrar kullanarak $N = 2^p$ mertebeli dönüşümü yaklaşık $N\log_2 N$ karmaşık çarpmayla hesaplayın.
3. Yöntemi Go dilinde yazın, 1024'e kadar $N$ değerleri için `DFT` ile karşılaştırarak test edin ve çalışma sürelerini karşılaştırın.
:::

## Konuşalım

- Bir arkadaşınıza, $(1, i)$ vektörüyle, A1'deki standart iç çarpımın karmaşık uzunlukları neden ölçemediğini açıklayın.
- Eşlenik operatörün neden bir iç çarpıma ihtiyaç duyduğunu, Bölüm 3'teki dual dönüşümün ise neden ihtiyaç duymadığını tartışın.
- Küçük bir proje: kısa bir sesin ayrık Fourier dönüşümünü `fourier` paketiyle alın, katsayıların en büyük onda birini tutun ve geri dönüştürün. Neyi kaybettiğinizi açıklamak için @eq:cip-parseval eşitliğini kullanın.
