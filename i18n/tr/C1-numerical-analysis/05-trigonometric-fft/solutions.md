---
title: Çözümler
source: content/C1-numerical-analysis/05-trigonometric-fft/solutions.md
source_hash: "c03217fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tgi-interpolation
1. $F = (3, 3, 3)$, bu yüzden $\tilde{c}_{-1} = \tilde{c}_0 = \tilde{c}_1 = 1$ ve $p(x) = 1 + e^{ix} + e^{-ix} = 1 + 2 \cos x$. Bu polinom $0$ noktasında $3$, diğer iki noktada $1 + 2 \cdot (-\frac{1}{2}) = 0$ değerini alır.
2. $k = N/2$ için $\omega^{-jN/2} = e^{-i\pi j} = (-1)^{j}$, bu yüzden $\tilde{c}_{N/2} = \frac{1}{N} \sum_j (-1)^{j} f_j$.
3. $N = 6$ çifttir ve $n = 3$ olur, bu yüzden $\mathcal{T}_6$ uzayını $\lvert k \rvert \le 2$ için $e^{ikx}$ fonksiyonları ve $\cos 3x$ gerer. Boyutu $5 + 1 = 6$'dır.
:::

::: answer chk:tgi-aliasing
1. $k \equiv 3 \pmod 8$ olan frekanslar: $-13$, $-5$, $3$, $11$ ve $19$.
2. $\cos 9x = \frac{1}{2} e^{9ix} + \frac{1}{2} e^{-9ix}$, bu yüzden $c_9 = c_{-9} = \frac{1}{2}$. O zaman $\tilde{c}_1 = c_9 = \frac{1}{2}$ ve $\tilde{c}_{-1} = c_{-9} = \frac{1}{2}$ olur, diğer bütün $\tilde{c}_k$ sıfırdır. İnterpolasyon polinomu $\cos x$'tir.
3. Hata yaklaşık $4\pi \lvert c_N \rvert$'dir ve $\lvert c_{12} \rvert / \lvert c_8 \rvert \approx 8! / (2^{4} \cdot 12!) \approx 5 \cdot 10^{-6}$. Bu yüzden hata yaklaşık $6 \cdot 10^{-12}$ olur. Ölçülen değer $6.5 \cdot 10^{-12}$'dir.
:::

::: answer chk:tgi-fft
1. 3 bitte: $0 \to 0$, $1 \to 4$, $2 \to 2$, $3 \to 6$, $4 \to 1$, $5 \to 5$, $6 \to 3$, $7 \to 7$. Sabit noktalar $0$, $2$, $5$ ve $7$'dir.
2. $\frac{16}{2} \cdot 4 = 32$ kelebek vardır ve bunların $16 - 1 = 15$ tanesinde $w = 1$'dir.
3. $E = (4, -2)$ ve $O = (6, -2)$. $\omega_4^{-1} = -i$ ile: $F_0 = 4 + 6 = 10$, $F_1 = -2 + (-i)(-2) = -2 + 2i$, $F_2 = 4 - 6 = -2$ ve $F_3 = -2 - 2i$. Bu, @ex:tgi-four ile aynıdır.
:::

::: answer chk:tgi-convolution
1. $(1, 0, 0, 0) \circledast b = b$ ve $(0, 1, 0, 0) \circledast b = (b_3, b_0, b_1, b_2)$, yani $b$'nin bir basamak döngüsel kaydırılmışıdır.
2. $(1, 0, \dots, 0)$ vektörünün dönüşümü $(1, 1, \dots, 1)$'dir. O zaman @eq:tgi-convolution, $(1, 0, \dots, 0) \circledast b$ vektörünün dönüşümünün $\hat{b}$ olduğunu söyler. Bu, madde 1 ile uyumludur.
3. $L + M - 1 = 128$, yani 2'nin bir kuvvetidir. Bu yüzden $N = 128$ seçer.
:::

::: answer chk:tgi-spectral
1. $\tilde{c}_2 = \tilde{c}_{-2} = \frac{1}{2}$ ve diğer katsayılar sıfırdır. $\pm 2i$ ile çarpmak $i e^{2ix} - i e^{-2ix} = -2 \sin 2x$ verir. Bu yüzden spektral türev $-2 \sin 2x_j$ olur ve kesindir.
2. $(-\frac{1}{2}, 0, \frac{1}{2}, 0)$.
3. Yaklaşık $\varepsilon N \approx 10^{-5}$.
:::

::: answer chk:tgi-chebyshev
1. Noktalar $\cos 0 = 1$, $\cos \frac{\pi}{2} = 0$ ve $\cos \pi = -1$'dir, bu yüzden $g = (1, 0, 1, 0)$. Dönüşümü $G = (2, 0, 2, 0)$'dır.
2. $c_0 = G_0/4 = \frac{1}{2}$, $c_1 = G_1/2 = 0$ ve $c_2 = G_2/4 = \frac{1}{2}$.
3. $\overline{G_k} = \sum_j g_j \omega^{jk}$. $j$ yerine $2n - j$ koymak indisleri mod $2n$ permüte eder. $g_{2n - j} = g_j$ kullanılınca $\sum_j g_j \omega^{-jk} = G_k$ elde edilir.
:::

::: answer chk:tgi-rounding
1. $10 \cdot 1.1 \cdot 10^{-16} \cdot 30 \approx 3.3 \cdot 10^{-14}$.
2. $\lvert w \rvert = 1$ olan $\begin{pmatrix} 1 & w \\ 1 & -w \end{pmatrix}$ matrisinin sütunları ortogonaldir ve uzunlukları $\sqrt{2}$'dir. Bu yüzden matris, bir üniter matrisin $\sqrt{2}$ katıdır. Bir aşama ayrık çiftlere etki eder, bu yüzden o da bir üniter matrisin $\sqrt{2}$ katıdır ve vektörün normunu ve hatasının normunu aynı çarpanla çarpar.
3. Her elemanın hatası $u \lVert F \rVert_2 \ge 10^{3} u \approx 10^{-13}$ mertebesindedir ve bu, $F_5$'in onda biridir. En çok bir doğru basamak bekleyin, belki hiç yoktur.
:::

## Alıştırmalar

::: hint exr:tgi-dft-four
$F_k = \sum_j f_j (-i)^{jk}$. Dört değerden ikisinin eşit olmasını bekleyin.
:::

::: solution exr:tgi-dft-four
1. $F_0 = 4$, $F_1 = 2 + (-i) + 0 + i = 2$, $F_2 = 2 - 1 + 0 - 1 = 0$ ve $F_3 = 2 + i + 0 - i = 2$.
2. $\tilde{c} = (1, \frac{1}{2}, 0, \frac{1}{2})$, bu yüzden $p(x) = 1 + \frac{1}{2} e^{ix} + \frac{1}{2} e^{-ix} = 1 + \cos x$. Bu polinom $2, 1, 0, 1$ değerlerini alır.
3. $16 + 4 + 0 + 4 = 24 = 4 \cdot (4 + 1 + 0 + 1)$.
:::

::: hint exr:tgi-three-points
$\omega^{-1} = -\frac{1}{2} - \frac{\sqrt{3}}{2} i$ ve gerçek veri için $\tilde{c}_{-1} = \overline{\tilde{c}_1}$.
:::

::: solution exr:tgi-three-points
$\tilde{c}_0 = 1$ ve $\tilde{c}_1 = \frac{1}{3}(1 + 2\omega^{-1}) = \frac{1}{3}(-\sqrt{3} \, i) = -\frac{i}{\sqrt{3}}$. O zaman $p(x) = 1 + 2 \operatorname{Re}(-\frac{i}{\sqrt{3}} e^{ix}) = 1 + \frac{2}{\sqrt{3}} \sin x$. Bu polinom $0$ noktasında $1$, $\frac{2\pi}{3}$ noktasında $1 + 1 = 2$ ve $\frac{4\pi}{3}$ noktasında $1 - 1 = 0$ değerini alır.
:::

::: hint exr:tgi-bit-reverse-13
$13 = 1101_2$. $N = 32$ için onu beş bitle yazın.
:::

::: solution exr:tgi-bit-reverse-13
1. $N = 16$ için $1101 \to 1011$, yani $r(13) = 11$. $N = 32$ için $01101 \to 10110$, yani $r(13) = 22$.
2. Bit listesini iki kez ters çevirmek listeyi geri verir.
3. Bir sabit noktanın bitleri iki yönde de aynı okunur, bu yüzden ilk $\lceil p/2 \rceil$ biti onu belirler. $N = 16$ için $2^{2} = 4$, $N = 32$ için $2^{3} = 8$ tane vardır.
:::

::: hint exr:tgi-circular-four
Madde 2'de $\hat{b} = (2, 1 - i, 0, 1 + i)$.
:::

::: solution exr:tgi-circular-four
1. İndisler mod 4 alınarak $(a \circledast b)_j = a_j + a_{j - 1}$, bu da $(1 + 4, 2 + 1, 3 + 2, 4 + 3) = (5, 3, 5, 7)$ verir.
2. $\hat{a} = (10, -2 + 2i, -2, -2 - 2i)$ ve $\hat{b} = (2, 1 - i, 0, 1 + i)$, bu yüzden çarpım $(20, 4i, 0, -4i)$'dir. @eq:tgi-inverse gereğince ters dönüşüm $\frac{1}{4}(20 + 4i \cdot i^{j} - 4i \cdot i^{3j})$'dir ve $j = 0, 1, 2, 3$ için $5, 3, 5, 7$ olur.
3. Doğrusal evrişim $(1, 3, 5, 7, 4)$'tür ve uzunluğu 5'tir. Dairesel evrişimde son eleman 4, başa sarılmış ve ilk elemana eklenmiştir.
:::

::: hint exr:tgi-alias-trapezoid
$\sum_{m \ne 0} r^{\lvert m \rvert N}$ geometrik serisini toplayın.
:::

::: solution exr:tgi-alias-trapezoid
1. $\tilde{c}_0 = \frac{1}{\sqrt{3}} \bigl(1 + 2 \sum_{m \ge 1} r^{mN}\bigr) = \frac{1}{\sqrt{3}} \bigl(1 + \frac{2 r^{N}}{1 - r^{N}}\bigr) = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$.
2. $T_N = 2\pi \tilde{c}_0$, bu yüzden $T_N - \frac{2\pi}{\sqrt{3}} = \frac{4\pi}{\sqrt{3}} \frac{r^{N}}{1 - r^{N}}$. $r^{4} = 5.16 \cdot 10^{-3}$ ve $r^{8} = 2.66 \cdot 10^{-5}$ ile bu, $3.76 \cdot 10^{-2}$ ve $1.93 \cdot 10^{-4}$ verir.
3. $7.26 \, r^{N} < 10^{-12}$ olmalıdır, yani $N > \log(1.38 \cdot 10^{-13})/\log r = 22.5$. Bu yüzden $N = 23$.
:::

::: hint exr:tgi-cos5
Her frekansı mod 8 ile $-4, \dots, 4$ aralığına indirgeyin ve en üstteki terimi unutmayın.
:::

::: solution exr:tgi-cos5
1. $5 \equiv -3$ ve $-5 \equiv 3$, bu yüzden örnekler $\cos 3x$'in örnekleridir ve interpolasyon polinomu $\cos 3x$'tir.
2. $\sin 4x_j = \sin \pi j = 0$, bu yüzden interpolasyon polinomu $0$'dır.
3. $\cos 4x$, $\mathcal{T}_8$ içindedir, bu yüzden interpolasyon polinomu $\cos 4x$'in kendisidir.
4. $12 \equiv 4$ ve $9 \equiv 1$, bu yüzden interpolasyon polinomu $\cos 4x + \sin x$'tir.
:::

::: hint exr:tgi-count-1024
$p = 10$ ile @thm:tgi-fft-count teoremini ve $N - 1$ olan basit kelebek sayısını kullanın.
:::

::: solution exr:tgi-count-1024
1. $512 \cdot 10 = 5120$ kelebek vardır ve bunların $5120 - 1023 = 4097$ tanesinde $w \ne 1$'dir.
2. Bir kelebek $6 + 2 \cdot 2 = 10$ gerçek işleme mal olur, bu yüzden toplam yaklaşık $5.1 \cdot 10^{4}$ işlemdir.
3. Doğrudan toplam $N^{2} \approx 1.05 \cdot 10^{6}$ karmaşık çarpma ve o kadar toplama, yani yaklaşık $8.4 \cdot 10^{6}$ gerçek işlem ister. Bu, FFT'nin işlem sayısının 164 katıdır. Süreler arasında ölçülen oran 89'dur.
:::

::: hint exr:tgi-padding
@prop:tgi-zero-padding önermesinin ispatını izleyin ve $j - m < 0$ olan terimlere bakın.
:::

::: solution exr:tgi-padding
1. $N \ge 100 + 50 - 1 = 149$ ve Go fonksiyonu $256$ seçer.
2. $N = 128$ ile $j - m < 0$ olan terimler $l_{j + 128}$ terimleridir. Bunlar başa sarılır ve $l_j$'ye eklenir. $l$ vektörünün uzunluğu 149 olduğundan bu, $j \le 20$ için olur: bu elemanlar yanlıştır ve $l_{128}, \dots, l_{148}$ eksiktir.
:::

::: hint exr:tgi-sin-exact
Örnekler $\mathcal{T}_N$ içindeki bir fonksiyonun örnekleriyse, interpolasyon polinomu o fonksiyondur.
:::

::: solution exr:tgi-sin-exact
1. $n \ge 2$ için $\sin x = \frac{1}{2i}(e^{ix} - e^{-ix})$, $\mathcal{T}_N$ içindedir. Bu yüzden @thm:tgi-interpolant gereğince kendi interpolasyon polinomudur ve $p'(x_j) = \cos x_j$.
2. $1 \le k < n$ için aynı argüman işler. $k > n$ için örnekler, onunla örtüşen daha düşük frekanslı bir dalganın örnekleridir ve yöntem bu dalganın türevini alır, bu yüzden sonuç genel olarak yanlıştır. Yani tam olarak $1 \le k \le n - 1$ için doğrudur.
3. $\sin nx$ fonksiyonunun örneklerinin hepsi $0$'dır, bu yüzden yöntem $0$ verir. Kesin değerler ise $n (-1)^{j}$'dir. $\sin nx$ dalgası ızgarada görünmezdir.
:::

::: hint exr:tgi-multiply
Basamakları `math/rand` ile üretin ve ondalık dizgileri `big.Int` türünün `SetString` yöntemiyle dönüştürün.
:::

::: solution exr:tgi-multiply
1. Çarpımlar uyuşur, paketin testinde olduğu gibi.
2. 10 000 basamaklı rastgele çarpanlar için evrişimin elemanları yaklaşık $10^{9}$'un altındadır ve en yakın tam sayıya uzaklıkları $10^{-7}$ mertebesindedir; bu, $\frac{1}{2}$'nin çok altındadır.
3. Süre $n \log n$ gibi büyür: basamak sayısı 10 katına çıkınca süre 10 katından biraz fazlasına çıkar, okul yönteminde ise 100 katına çıkar.
:::

::: hint exr:tgi-strip
$k > 0$ için yolu $\operatorname{Im} z = -b$ doğrusuna indirin; orada $\lvert e^{-ikz} \rvert = e^{-kb}$.
:::

::: solution exr:tgi-strip
$k > 0$ ve $0 < b < a$ olsun. Cauchy teoremi gereğince $g(z) = f(z) e^{-ikz}$ fonksiyonunun köşeleri $0$, $2\pi$, $2\pi - ib$ ve $-ib$ olan dikdörtgen çevresindeki integrali sıfırdır. $g(z + 2\pi) = g(z)$ olduğundan düşey kenarlar birbirini götürür. Böylece
$$ \int_0^{2\pi} f(x) e^{-ikx} \, dx = \int_0^{2\pi} f(x - ib) e^{-ik(x - ib)} \, dx . $$
Alt kenarda $\lvert e^{-ik(x - ib)} \rvert = e^{-kb}$ ve $\lvert f \rvert \le M$, bu yüzden $\lvert c_k \rvert \le \frac{1}{2\pi} \cdot 2\pi M e^{-kb} = M e^{-kb}$. $b \to a$ alınca $\lvert c_k \rvert \le M e^{-ak}$ bulunur. $k < 0$ için yolu aynı biçimde $\operatorname{Im} z = b$ doğrusuna yukarı taşıyın. $k = 0$ için sınır $\lvert c_0 \rvert \le M$'dir.
:::

::: hint exr:tgi-radix-3
$\omega_N^{-M} = \zeta$ ve $A$, $B$, $C$'nin periyodu $M$'dir.
:::

::: solution exr:tgi-radix-3
1. $j = 3l + r$, $r = 0, 1, 2$ ve $\omega_N^{3} = \omega_M$ ile toplam $F_k = \sum_r \omega_N^{-rk} \sum_l f_{3l + r} \omega_M^{-lk}$ biçiminde ayrılır. Bu, istenen eşitliktir.
2. $b = \omega_N^{-k} B_k$ ve $c = \omega_N^{-2k} C_k$ alın. $\omega_N^{-(k + M)} = \zeta \omega_N^{-k}$ olduğundan $F_k = A_k + b + c$, $F_{k + M} = A_k + \zeta b + \zeta^{2} c$ ve $F_{k + 2M} = A_k + \zeta^{2} b + \zeta c$ elde ederiz. Bu, $(A_k, b, c)$ vektörünün uzunluğu 3 olan bir dönüşümüdür.
3. Her düzey $2M = \frac{2N}{3}$ döndürme çarpanı çarpması ve her biri sabit maliyetli $M$ tane uzunluğu 3 olan dönüşüm kullanır. Bu yüzden her düzeyin maliyeti $O(N)$'dir, $q = \log_3 N$ düzey vardır ve toplam $O(N \log N)$ olur; döndürme çarpanı çarpmalarının sayısı $\frac{2N}{3} \log_3 N$'dir.
:::

::: hint exr:tgi-dct-half-length
Gerçek bir vektörün $E$ dönüşümü $\overline{E_{n - k}} = E_k$ eşitliğini sağlar.
:::

::: solution exr:tgi-dct-half-length
1. Doğrusallıktan $Z = E + iO$. Çift ve tek indisli örnekler gerçek olduğundan $\overline{E_{n - k}} = E_k$ ve $\overline{O_{n - k}} = O_k$. Bu yüzden $\overline{Z_{n - k}} = E_k - iO_k$ olur ve bunu $Z_k = E_k + iO_k$ ile toplayıp çıkarmak iki formülü verir.
2. Uzunluğu $n$ olan bir FFT $Z$'yi verir, madde 1 $E$ ve $O$'yu $O(n)$ işlemle verir ve @eq:tgi-butterfly, $n$ çarpma daha ile $G_k$ ve $G_{k + n}$'i verir. @prop:tgi-chebyshev-dct içindeki kosinüs dönüşümü için bu, uzunluğu $2n$ olan karmaşık bir FFT yerine uzunluğu $n$ olan bir FFT kullanmak demektir.
:::

::: hint exr:tgi-skew
$D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$ yazın; burada $W$'nin elemanları $\omega^{-jk}$'dır.
:::

::: solution exr:tgi-skew
@eq:tgi-coefficients ve @prop:tgi-inverse gereğince $D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$, bu yüzden $D_{jl} = \frac{1}{N} \sum_k d_k \omega^{(j - l)k}$.

1. $d_k$ saf sanaldır, $0 < k < N$ için $d_{N - k} = -d_k$ ve $d_0 = d_n = 0$. Bu yüzden $\overline{d_k} = d_{N - k}$ ve $k \to N - k$ değişken değiştirmesinden sonra $\overline{D_{jl}} = \frac{1}{N} \sum_k d_{N - k} \omega^{-(j - l)k} = D_{jl}$.
2. $D$ gerçektir, bu yüzden $D^{\mathsf T} = D^{*} = \frac{1}{N} W^{*} \operatorname{diag}(\overline{d}) W = -D$, çünkü $\overline{d} = -d$.
3. $\frac{1}{\sqrt{N}} W$ üniterdir, bu yüzden $W^{*}$'nin sütunları $D$'nin özvektörleridir ve özdeğerleri $d_k$'dır: $\lvert k \rvert < n$ için $ik$, $k = n$ için $0$. $0$ özdeğeri $k = 0$ ve $k = n$'ye aittir ve $D$ köşegenleştirilebilirdir, bu yüzden rankı $N - 2$'dir.
:::
