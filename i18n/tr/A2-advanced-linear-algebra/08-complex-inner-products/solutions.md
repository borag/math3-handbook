---
title: Çözümler
source: content/A2-advanced-linear-algebra/08-complex-inner-products/solutions.md
source_hash: "8ceba457"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cip-first-slot
Bir skaler birinci yuvadan eşleniği alınarak çıkar, yani $\langle iu, v \rangle = \overline{i}(2 + i) = -i(2 + i) = 1 - 2i$. İkinci yuvada değişmeden çıkar: $\langle u, iv \rangle = i(2 + i) = -1 + 2i$. Eşlenik simetriyle $\langle v, u \rangle = 2 - i$.
:::

::: answer chk:cip-coordinates
$\langle e_1, v \rangle = \frac{1}{\sqrt2}(\overline{1} \cdot 1 + \overline{i} \cdot 0) = \frac{1}{\sqrt2}$ ve aynı biçimde $\langle e_2, v \rangle = \frac{1}{\sqrt2}$.
:::

::: answer chk:cip-riesz-c3
Standart tabanla @thm:cip-riesz gereğince $u = (\overline{2}, \overline{0}, \overline{-i}) = (2, 0, i)$ bulunur.
:::

::: answer chk:cip-adjoint-scalar
@eq:cip-adjoint-rules ile $(3iI)^* = \overline{3i}\,I^* = -3iI$. Genel olarak $(cI)^* = \overline{c}\,I$ olur, bu yüzden $(cI)^* = cI$ eşitliği ancak ve ancak $c$ gerçek ise geçerlidir.
:::

::: answer chk:cip-unitary
Evet. Sütunlar $(1, i)/\sqrt2$ ve $(i, 1)/\sqrt2$'dir. Her birinin uzunluğu 1'dir ve iç çarpımları $\frac12(i - i) = 0$'dır. Özdeğerleri $(1 \pm i)/\sqrt2 = e^{\pm i\pi/4}$'tür ve birim çember üzerindedir.
:::

::: answer chk:cip-self-adjoint
Yalnızca ikincisi. Birincisinde köşegene göre simetrik konumdaki elemanlar $i$ ve $i$'dir ve bunlar birbirinin eşleniği değildir. Üçüncüsünde köşegendeki $i$ elemanı gerçek değildir.
:::

::: answer chk:cip-dft-constant
Sabit vektör $\sqrt N\,f_0$'dır, bu yüzden Fourier tabanındaki koordinatları $X = (\sqrt N, 0, \dots, 0)$'dır. Sabit bir sinyal yalnızca 0 frekanslı dalgayı içerir. Kontrol olarak $\lVert X \rVert^2 = N = \lVert x \rVert^2$.
:::

## Alıştırmalar

::: solution exr:cip-inner-c2
1. $\langle z, w \rangle = (2 + i)(1 + i) + (-3i) \cdot 1 = (1 + 3i) - 3i = 1$ ve $\langle w, z \rangle = \overline{1} = 1$. Sonra $\lVert z \rVert^2 = 5 + 9 = 14$ ve $\lVert w \rVert^2 = 2 + 1 = 3$. Cauchy-Schwarz eşitsizliği $1 \le \sqrt{14}\sqrt3 = \sqrt{42} \approx 6.48$ der.
2. $\langle iz, w \rangle = \overline{i}\langle z, w \rangle = -i$ ve $\langle z, iw \rangle = i\langle z, w \rangle = i$. $iz$ ve $iw$ aynı skalerden geldiği hâlde ikisi birbirinden farklıdır.
:::

::: solution exr:cip-conjugate-transpose
$$ A^* = \begin{pmatrix} 1 & 3 \\ -2i & 1 + i \\ 0 & -i \end{pmatrix}, \qquad AA^* = \begin{pmatrix} 5 & 1 + 2i \\ 1 - 2i & 12 \end{pmatrix} . $$
Köşegen elemanları gerçektir ve köşegene göre simetrik konumdaki elemanlar birbirinin eşleniğidir, bu yüzden $AA^*$ Hermitseldir.
:::

::: solution exr:cip-unitary-check
1. Üniter. Her sütunun uzunluğunun karesi $\frac14(2 + 2) = 1$'dir ve sütunların iç çarpımı $\frac14\left((1 - i)^2 + (1 + i)^2\right) = 0$'dır.
2. Üniter. $(0, i)$ ve $(i, 0)$ sütunları iç çarpımı 0 olan birim vektörlerdir.
3. Üniter. $(1, i)/\sqrt2$ ve $(1, -i)/\sqrt2$ sütunlarının iç çarpımı $\frac12(1 - 1) = 0$'dır.
4. Üniter değil. İkinci sütun $(1, 1)$'in uzunluğu $\sqrt2$'dir.

Madde 2'deki matrisin karakteristik polinomu $\lambda^2 - i^2 = \lambda^2 + 1$'dir, bu yüzden özdeğerleri $i$ ve $-i$'dir ve ikisinin de modülü 1'dir.
:::

::: solution exr:cip-orthonormal-coords
Her vektörün uzunluğu 1'dir ve $\langle e_1, e_2 \rangle = \frac12(i - i) = 0$'dır. Koordinatlar şöyledir:
$$ \langle e_1, v \rangle = \tfrac{1}{\sqrt2}\left(3 - i(1 + i)\right) = \tfrac{4 - i}{\sqrt2}, \qquad \langle e_2, v \rangle = \tfrac{1}{\sqrt2}\left(-3i + 1 + i\right) = \tfrac{1 - 2i}{\sqrt2} . $$
Parseval: $\frac{17}{2} + \frac52 = 11 = 9 + 2 = \lVert v \rVert^2$.
:::

::: solution exr:cip-adjoint-poly
1. $\lVert e_1 \rVert^2 = 1$, $\lVert e_2 \rVert^2 = 3\int_0^1 (2x - 1)^2\,dx = 3 \cdot \frac13 = 1$ ve $\langle e_1, e_2 \rangle = \sqrt3\int_0^1 (2x - 1)\,dx = 0$.
2. $De_1 = 0$ ve $De_2 = 2\sqrt3 = 2\sqrt3\,e_1$. Yani $D$'nin matrisi $\begin{pmatrix} 0 & 2\sqrt3 \\ 0 & 0 \end{pmatrix}$'tür ve $D^*$'ın matrisi onun eşlenik devriği olan $\begin{pmatrix} 0 & 0 \\ 2\sqrt3 & 0 \end{pmatrix}$'tür. Böylece $D^*1 = 2\sqrt3\,e_2 = 12x - 6$.
3. $p = a + bx$ için $\langle 1, Dp \rangle = \int_0^1 b\,dx = b$ ve $\langle 12x - 6, p \rangle = \int_0^1 (12x - 6)(a + bx)\,dx = 6a + 4b - 6a - 3b = b$.
4. Kısmi integrasyon geriye $\overline{p(1)}q(1) - \overline{p(0)}q(0)$ terimini bırakır. Bu terim periyodik fonksiyonlar için 0'dır ama burada 0 değildir. Gerçekten de $-D1 = 0$ iken $D^*1 \neq 0$'dır.
:::

::: solution exr:cip-hermitian-skew
1. @eq:cip-adjoint-rules ile $(A^*A)^* = A^*(A^*)^* = A^*A$ ve aynı biçimde $(AA^*)^* = AA^*$. Ayrıca $(A - A^*)^* = A^* - A = -(A - A^*)$.
2. $T^* = \begin{pmatrix} -i & 0 \\ 2 & 1 \end{pmatrix}$, bu yüzden $A = \frac12(T + T^*) = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ ve $B = \frac{1}{2i}(T - T^*) = \begin{pmatrix} 1 & -i \\ i & 0 \end{pmatrix}$. Kontrol: $A + iB = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$.
3. $A^* = -A$ ise $\overline{a_{kk}} = -a_{kk}$ olur, bu yüzden $2\operatorname{Re} a_{kk} = a_{kk} + \overline{a_{kk}} = 0$.
:::

::: solution exr:cip-dft-four
$N = 4$ için Fourier tabanı $f_0 = \frac12(1, 1, 1, 1)$, $f_1 = \frac12(1, i, -1, -i)$, $f_2 = \frac12(1, -1, 1, -1)$ ve $f_3 = \frac12(1, -i, -1, i)$'tür.

1. $X = \frac12(1, 1, 1, 1)$. Her $f_k$'nın ilk elemanı $\frac12$'dir, bu yüzden vektör her dalgayı eşit miktarda içerir.
2. $X_k = \frac12(-i)^k$, yani $X = \frac12(1, -i, -1, i)$. Sinyali bir adım kaydırmak $X_k$'yı $\omega^{-k} = (-i)^k$ ile çarpar.
3. Vektör $2f_2$'dir, bu yüzden $X = (0, 0, 2, 0)$.
4. Vektör $2f_1$'dir, bu yüzden $X = (0, 2, 0, 0)$.

Her durumda $\lVert X \rVert = \lVert x \rVert$. `fourier` paketinin `DFT` fonksiyonu aynı sayıları verir.
:::

::: solution exr:cip-riesz-functional
1. $u = (1, 1 - i, i)$, yani katsayıların eşlenikleri. Cauchy-Schwarz ile birim $z$ için $|\varphi(z)| = |\langle u, z \rangle| \le \lVert u \rVert = \sqrt{1 + 2 + 1} = 2$ olur ve eşitlik $z = u/2$ noktasında sağlanır.
2. Koşullar $\langle u, 1 \rangle = 1$ ve $\langle u, x \rangle = 1$'dir. $u = a + bx$ için bunlar $a + \frac{b}{2} = 1$ ve $\frac{a}{2} + \frac{b}{3} = 1$ olur, yani $a = -2$, $b = 6$ ve $u = 6x - 2$. $t = 1 - x$ değişimi $p(1)$'i $q(x) = p(1 - x)$ ile $q(0)$'a çevirir ve $4 - 6x$'i $4 - 6(1 - t) = 6t - 2$'ye çevirir.
:::

::: solution exr:cip-gram-schmidt-c3
$q_1 = (1, 0, i)/\sqrt2$. Sonra $r_{12} = \langle q_1, a_2 \rangle = i/\sqrt2$ ve $w_2 = a_2 - r_{12}q_1 = (\frac{i}{2}, 1, \frac12)$, uzunluğu $\sqrt{3/2}$, bu yüzden $q_2 = (i, 2, 1)/\sqrt6$. Sonra $r_{13} = \langle q_1, a_3 \rangle = -i/\sqrt2$ ve $r_{23} = \langle q_2, a_3 \rangle = 1/\sqrt6$, bu yüzden $w_3 = (0, 0, 1) + \frac{i}{2}(1, 0, i) - \frac16(i, 2, 1) = \frac13(i, -1, 1)$, uzunluğu $1/\sqrt3$ ve $q_3 = (i, -1, 1)/\sqrt3$. Böylece
$$ Q = \begin{pmatrix} 1/\sqrt2 & i/\sqrt6 & i/\sqrt3 \\ 0 & 2/\sqrt6 & -1/\sqrt3 \\ i/\sqrt2 & 1/\sqrt6 & 1/\sqrt3 \end{pmatrix}, \qquad R = \begin{pmatrix} \sqrt2 & i/\sqrt2 & -i/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 1/\sqrt3 \end{pmatrix} . $$
:::

::: solution exr:cip-parallelogram
1. @eq:cip-expand ile $\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$. İki denklemi toplayın.
2. $\lVert u + v \rVert_\infty = \lVert u - v \rVert_\infty = 1$, bu yüzden sol taraf 2'dir, sağ taraf ise $2 + 2 = 4$'tür. Madde 1 gereğince hiçbir Hermitsel iç çarpım bu uzunluğu vermez.
:::

::: hint exr:cip-polarization-real
1. $\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\langle u, v \rangle + \lVert v \rVert^2$ açılımını yazın ve çıkarın.
2. $\mathbb{C}$ üzerinde aynı çıkarma, @eq:cip-expand ile $4\operatorname{Re}\langle u, v \rangle$ bırakır. Ayrıca $\langle iu, v \rangle = -i\langle u, v \rangle$ ve $\operatorname{Re}(-ia) = \operatorname{Im} a$.
3. $\langle u, v \rangle = \operatorname{Re}\langle u, v \rangle + i\operatorname{Re}\langle iu, v \rangle$. Madde 2'yi iki gerçek kısma uygulayın ve @prop:cip-polarization içindeki dört terimle karşılaştırın.
:::

::: hint exr:cip-kernel-range
1. Birinci denklemi $T^*$'a uygulayın ve $(T^*)^* = T$ kullanın: $\ker T = (\operatorname{range} T^*)^{\perp}$. Ortogonal tümleyenleri alın ve sonlu boyutta $(U^{\perp})^{\perp} = U$ olduğunu kullanın.
2. $\ker T = \{0\}$ eşitliği ancak ve ancak $(\ker T)^{\perp} = V$ ise geçerlidir.
3. $T^*Tv = 0$ ise $0 = \langle v, T^*Tv \rangle = \langle Tv, Tv \rangle$. Sonra tanım kümeleri aynı olan $T$ ve $T^*T$ için rank-sıfırlık teoremini kullanın.
:::

::: hint exr:cip-gram-psd
1. $G_{kj} = \langle v_k, v_j \rangle = \overline{\langle v_j, v_k \rangle}$.
2. İki yuvanın kurallarıyla $c^*Gc = \sum_{j,k} \overline{c_j}\,\langle v_j, v_k \rangle\,c_k = \langle \sum_j c_jv_j, \sum_k c_kv_k \rangle$.
3. $Gc = 0$ ise $c^*Gc = 0$ olur, bu yüzden $\sum c_jv_j = 0$. $\sum c_kv_k = 0$ ise $(Gc)_j = \langle v_j, \sum_k c_kv_k \rangle = 0$.
4. $\det G = \lVert v_1 \rVert^2\lVert v_2 \rVert^2 - |\langle v_1, v_2 \rangle|^2$.
:::

::: hint exr:cip-unitary-hermitian
1. $v - Pv$, $U$'ya ortogonal olduğu için $\langle Pu, v \rangle = \langle Pu, Pv \rangle = \langle u, Pv \rangle$. $P^2 = P$ ile $U_P^*U_P = (2P - I)^2 = 4P - 4P + I = I$. $U_P$ dönüşümü $U$'nun her vektörünü sabit bırakır ve $U^{\perp}$'nin her vektörünü kendisinin negatifine gönderir: bu, $U$'ya göre yansımadır.
2. $S^2 = S^*S = I$ ve $Sv = \lambda v$ ise $\lambda^2 = 1$. Sonra $P^2 = \frac14(S^2 + 2S + I) = P$ ve $P^* = P$, bu yüzden $\langle Pu, v - Pv \rangle = \langle u, Pv - P^2v \rangle = 0$: $v - Pv$ vektörü $P$'nin görüntüsüne ortogonaldir.
:::

::: hint exr:cip-convolution
1. $\sqrt N\,Z_k = \sum_j \omega^{-jk}\sum_m x_my_{j-m}$ ifadesinde $l = j - m$ (mod $N$) alın ve $\omega^{-jk} = \omega^{-mk}\omega^{-lk}$ özelliğini kullanın. Çift toplam, $\sqrt N X_k$ ile $\sqrt N Y_k$'nın çarpımına ayrılır.
2. $(Cf_k)_j = \frac{1}{\sqrt N}\sum_l c_l\,\omega^{(j - l)k} = \left(\sum_l c_l\omega^{-lk}\right) f_k(j)$. Yani $f_k$, özdeğeri $\sum_l c_l\omega^{-lk}$ olan bir özvektördür ve bu özdeğer, $c$'nin $k$ noktasındaki dönüşümünün $\sqrt N$ katıdır. Başka bir deyişle $U^*CU$ köşegendir.
3. İki tarafı $10^{-12}$ hata payıyla karşılaştırın.
:::

::: hint exr:cip-numerical-range
$M$, $u$ ve $v$'nin gerdiği alt uzay, $P$ de $M$ üzerine ortogonal izdüşüm olsun. $S$, $PT$'nin $M$'ye kısıtlaması olsun. O zaman $W(S)$, $W(T)$ içinde kalır ve $\alpha$ ile $\beta$'yı içerir, bu yüzden boyutun 2 olduğu durumu ele almak yeterlidir. $M$'nin, ilk vektörü $S$'nin bir özvektörü olan bir ortonormal tabanını seçin. O zaman $S$'nin matrisi $\begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$ olur. $W(aS + bI) = aW(S) + b$ olduğundan $\lambda_1$'i 0'a ve $\lambda_2$'yi 1'e taşıyabilirsiniz; $\lambda_1 = \lambda_2$ ise 0'a taşıyın. $x = (\cos t, e^{is}\sin t)$ için $\langle x, Sx \rangle$ değerini hesaplayın ve değerlerin, odakları $\lambda_1$ ve $\lambda_2$ olan ve küçük ekseni $|c|$ olan bir elipsin içini doldurduğunu, @fig:cip-cartesian içindeki resimde olduğu gibi gösterin. İçi dolu bir elips dışbükeydir. Bu, Toeplitz [@toeplitz1918] ve Hausdorff [@hausdorff1919] tarafından izlenen yoldur.
:::

::: hint exr:cip-fft
1. $X_k = \frac{1}{\sqrt N}\sum_j \omega^{-jk}x_j$ toplamını $j = 2m$ ve $j = 2m + 1$ terimlerine ayırın. $\omega^2 = e^{2\pi i/(N/2)}$ ve $\omega^{-(k + N/2)} = -\omega^{-k}$ özelliklerini, ayrıca $\sqrt{N} = \sqrt2\sqrt{N/2}$ eşitliğini kullanın.
2. $M(N)$ çarpma sayısını gösteriyorsa $M(N) = 2M(N/2) + N/2$ olur, bu yüzden $M(2^p) = \frac{p}{2}2^p$.
3. `fourier` paketi ayırmayı $1/\sqrt2$ çarpanları olmadan yapar ve sonda bir kez $1/\sqrt N$ ile çarpar:

```go file=examples/A2/fourier/fourier.go region=fft
n := len(x)
if n == 1 {
    return []complex128{x[0]}
}
if n%2 != 0 {
    panic("fourier: FFT needs a power of 2")
}
even, odd := make([]complex128, n/2), make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = x[2*j], x[2*j+1]
}
e, o := fft(even), fft(odd)
y := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * o[k]
    y[k], y[k+n/2] = e[k]+t, e[k]-t
}
return y
```

$N^2$ sayısı ile $\frac12N\log_2 N$ sayısının karşılaştırması, $N = 1024$ için 200'e yakın bir kazanç öngörür.
:::
