---
title: Çözümler
source: content/A2-advanced-linear-algebra/11-tensor-products/solutions.md
source_hash: "15991aab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tp-problem
1. İlk dönüşüm çift doğrusaldır: sabit bir $w$ için $v$'nin doğrusal fonksiyonu $w_2 v_1 - w_1 v_2$'dir, sabit bir $v$ için de $w$'nin doğrusal fonksiyonu $v_1 w_2 - v_2 w_1$'dir. İkincisi çift doğrusal değildir: $v = (1, 1)$ için her $w$ değerinde $1$ verir, oysa $w$'nin doğrusal bir fonksiyonu $w = 0$ noktasında 0'dır.
2. $\beta(e_i, f_j) = m_{ij}$: $i = 1$ ve $j = 1, 2, 3$ için değerler $1, 0, 2$, $i = 2$ için $0, 1, -1$'dir.
3. Çift doğrusal bir dönüşüm, $F^4$ içindeki $2 \cdot 3 = 6$ tane $\beta(e_i, f_j)$ değeriyle belirlenir ve bu değerler herhangi birer vektör olabilir (@prop:tp-bilinear-basis). Demek ki boyut $6 \cdot 4 = 24$'tür.
:::

::: answer chk:tp-construction
1. $2\, e_1 \otimes e_1 - 2\, e_1 \otimes e_2 + e_2 \otimes e_1 - e_2 \otimes e_2$.
2. Evet: $3\, e_1 \otimes e_2 + 6\, e_2 \otimes e_2 = (3e_1 + 6e_2) \otimes e_2$.
3. Yalnızca ikincisi. $(v, w) \mapsto w \otimes v$ dönüşümü çift doğrusaldır, bu yüzden evrensel özellik yer değiştirmeyi verir. $v \otimes w \mapsto v + w$ kuralı hiçbir şey tanımlamaz: $0 \otimes w = 0$'dır ama kural bunu $w$'ye gönderirdi.
:::

::: answer chk:tp-bases
1. $2 \cdot 3 \cdot 4 = 24$ ve $4 \cdot 3 = 12$.
2. Katsayı matrisinin bütün elemanları 1'dir, bu yüzden rank 1'dir ve tensör $(e_1 + e_2) \otimes (f_1 + f_2)$'dir.
3. $\begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$.
:::

::: answer chk:tp-kronecker
1. İki çarpım da $\begin{bmatrix} 2 & -2 \\ 3 & -3 \end{bmatrix}$'dir. Bir $a^{\mathsf T}$ satırı ve bir $u$ sütunu için iki sıra da $u a^{\mathsf T}$ matrisini verir.
2. Burada $n = 3$ ve $m = 2$'dir, bu yüzden $\det(A \otimes B) = 2^2 \cdot 5^3 = 500$ ve $\operatorname{tr}(I_3 \otimes B) = 3 \cdot 4 = 12$'dir.
3. $\operatorname{vec} X = (1, 3, 2, 4)$. $B = I_p$ için özdeşlik $\operatorname{vec}(AX) = (I_p \otimes A) \operatorname{vec} X$ olur: matris, $X$'in her sütunu için bir tane olmak üzere $p$ tane $A$ bloğuyla blok köşegendir.
:::

::: answer chk:tp-hom
1. Dönüşüm $e_1$'i $e_2$'ye, $e_2$'yi $e_2$'ye gönderir, bu yüzden matrisi $\begin{bmatrix} 0 & 0 \\ 1 & 1 \end{bmatrix}$'dir.
2. $(\varepsilon_1 + 2\varepsilon_2)(3e_1 - e_2) = 3 - 2 = 1$.
3. $\Phi^{-1}(I_n) = \sum_{i=1}^{n} \varepsilon_i \otimes e_i$'dir ve rankı $n$'dir, yani $I_n$'in rankıdır.
:::

::: answer chk:tp-extension
1. $(2 + i)(1 - i) = 3 - i$, bu yüzden tensör $(3 - i) \otimes e_1 = 1 \otimes 3e_1 + i \otimes (-e_1)$'dir, yani $x = (3, 0)$ ve $y = (-1, 0)$.
2. $a = 0$ ve $b = \sqrt2$ için $x = (0, 1)$ ve $y = (\sqrt2, 0)$ olur. O zaman $Tx = (-2, 0) = ax - by$ ve $Ty = (0, \sqrt2) = bx + ay$.
3. $\mathbb{C}^2$'nin gerçek boyutu 4'tür, bu yüzden boyut $4 \cdot 3 = 12$'dir.
:::

::: answer chk:tp-rank
1. $M_1 = 5 \cdot 13 = 65$, $M_2 = 7 \cdot 5 = 35$, $M_3 = 1 \cdot (-2) = -2$, $M_4 = 4 \cdot 2 = 8$, $M_5 = 3 \cdot 8 = 24$, $M_6 = 2 \cdot 11 = 22$, $M_7 = (-2) \cdot 15 = -30$. O zaman $C_{11} = 65 + 8 - 24 - 30 = 19$, $C_{12} = -2 + 24 = 22$, $C_{21} = 35 + 8 = 43$ ve $C_{22} = 65 - 35 - 2 + 22 = 50$ olur, bu da $AB$'dir.
2. $\omega \le \log_3 23 \approx 2.854$. Bu, $\log_2 7 \approx 2.807$ değerinden kötüdür; 21 ya da daha küçük bir rank gerekirdi.
3. Özyinelemeli uygulamada elemanlar bloklardır, yani matrislerdir ve matrisler değişmeli değildir. Elemanları için $a b = b a$ kullanan bir formül, blokların yanlış bir çarpımını verirdi.
:::

## Alıştırmalar

::: solution exr:tp-coordinates
1. @eq:tp-pure-coordinates gereğince $(e_1 + 2e_2) \otimes (f_1 - f_3) = e_1 \otimes f_1 - e_1 \otimes f_3 + 2\, e_2 \otimes f_1 - 2\, e_2 \otimes f_3$'tür ve tablosu $\begin{bmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \end{bmatrix}$'dir.
2. Tablo $\begin{bmatrix} 2 & 1 & 0 \\ 4 & 2 & 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 0 \end{bmatrix}$'dir, bu yüzden $t = (e_1 + 2e_2) \otimes (2f_1 + f_2)$.
3. Hayır. $\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \end{bmatrix}$ tablosunun rankı 2'dir ve @prop:tp-rank-matrix gereğince tensörün rankı 2'dir.
:::

::: solution exr:tp-complexify
1. $R u = (\cos\theta + i\sin\theta, \sin\theta - i\cos\theta) = (e^{i\theta}, -i e^{i\theta}) = e^{i\theta} u$, bu yüzden özdeğer $e^{i\theta} = \cos\theta + i\sin\theta$'dır.
2. $a = \cos\theta$ ve $b = \sin\theta$ için $x = (1, 0)$ ve $y = (0, -1)$ olur. O zaman $Rx = (\cos\theta, \sin\theta) = ax - by$ ve $Ry = (\sin\theta, -\cos\theta) = bx + ay$.
3. Düzlem $\mathbb{R}^2$'nin tamamıdır ve $x, y$ tabanındaki matris $\begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}$'dir. $x, y$ tabanı $e_1, e_2$ tabanının tersi yönlüdür; $\theta$'nın işaretinin değişmesinin nedeni budur.
:::

::: solution exr:tp-strassen-expand
$C_{11}$ için,
$$ \begin{aligned} M_1 + M_4 - M_5 + M_7 &= (A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22}) + (A_{22}B_{21} - A_{22}B_{11}) \\ &\quad - (A_{11}B_{22} + A_{12}B_{22}) + (A_{12}B_{21} + A_{12}B_{22} - A_{22}B_{21} - A_{22}B_{22}) \\ &= A_{11}B_{11} + A_{12}B_{21}. \end{aligned} $$
$C_{12}$, $C_{21}$ ve $C_{22}$ için,
$$ \begin{aligned} M_3 + M_5 &= A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}, \\ M_2 + M_4 &= A_{21}B_{11} + A_{22}B_{11} + A_{22}B_{21} - A_{22}B_{11} = A_{21}B_{11} + A_{22}B_{21}, \\ M_1 - M_2 + M_3 + M_6 &= A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22} - A_{21}B_{11} - A_{22}B_{11} \\ &\quad + A_{11}B_{12} - A_{11}B_{22} + A_{21}B_{11} + A_{21}B_{12} - A_{11}B_{11} - A_{11}B_{12} \\ &= A_{21}B_{12} + A_{22}B_{22}. \end{aligned} $$
:::

::: solution exr:tp-rank-2x2
1. @prop:tp-rank-matrix gereğince $t$'nin rankı, $2 \times 2$ boyutlu $[t_{ij}]$ matrisinin rankıdır. $2 \times 2$ bir matrisin rankı, ancak ve ancak matris sıfır değilse ve determinantı $t_{11} t_{22} - t_{12} t_{21}$ sıfırsa 1'dir.
2. İlkinin matrisi $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$'dir ve determinantı 1'dir, bu yüzden rankı 2'dir ve $e_1 \otimes e_2 + e_2 \otimes (-e_1)$ iki saf tensörün toplamıdır. İkincisinin matrisi $\begin{bmatrix} 2 & 6 \\ 1 & 3 \end{bmatrix}$'dir ve determinantı 0'dır, bu yüzden rankı 1'dir: $(2e_1 + e_2) \otimes (e_1 + 3e_2)$'dir.
3. Sıfırdan farklı bir saf tensör, $u, w \ne 0$ olmak üzere $u \otimes w$'dir. $\mathbb{F}_2$ üzerinde sıfırdan farklı tek skaler 1'dir, bu yüzden $u$ ve $w$, $u \otimes w$ tarafından belirlenir. Tablonun satırları 0 ya da $w$'dir ve $u$, $w$'ye eşit olan satırları işaretler. Böyle $3 \cdot 3 = 9$ tensör vardır ve 0 ile birlikte 10 saf tensör vardır.
:::

::: solution exr:tp-kronecker-eigen
1. $A$'nın özdeğerleri 2 ve 3'tür, $B$'nin özdeğerleri $i$ ve $-i$'dir. Bu yüzden $A \otimes B$'nin özdeğerleri $2i, -2i, 3i, -3i$'dir ve $A \otimes I_2 + I_2 \otimes B$'nin özdeğerleri $2 + i, 2 - i, 3 + i, 3 - i$'dir. 0 bir özdeğer olmadığı için $A \otimes B$ tersinirdir; determinantı $(2i)(-2i)(3i)(-3i) = 36 = (\det A)^2 (\det B)^2$'dir.
2. @prop:tp-kronecker-eigen gereğince özdeğerler $j, k = 1, \dots, n$ için $4 - 2\cos\frac{j\pi}{n+1} - 2\cos\frac{k\pi}{n+1}$'dir. $n = 3$ için $L$'nin özdeğerleri $2 - \sqrt2$, $2$ ve $2 + \sqrt2$'dir ve en küçük toplam $4 - 2\sqrt2 \approx 1.17$'dir.
:::

::: solution exr:tp-sylvester-solve
1. Köşegen bir $B$ için $B^{\mathsf T} \otimes I_2 + I_2 \otimes A$, $A + I$ ve $A + 2I$ bloklarıyla blok köşegendir:
$$ \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 3 & 0 & 0 \\ 0 & 0 & 3 & 1 \\ 0 & 0 & 0 & 4 \end{bmatrix} \operatorname{vec} X = \begin{bmatrix} 3 \\ 3 \\ 4 \\ 4 \end{bmatrix}. $$
Geriye doğru yerine koyma $\operatorname{vec} X = (1, 1, 1, 1)$ verir, yani $X$ bütün elemanları 1 olan matristir. Kontrol: $AX + XB = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix} + \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix} = C$.
2. Şimdi bloklar $A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$ ve $A + 5I = \begin{bmatrix} 6 & 1 \\ 0 & 7 \end{bmatrix}$'dir. $X$'in ilk sütunu $(A - I)x = (3, 3)$ denklemini çözer, bu yüzden her $s$ için $x = (s, 3)$'tür. İkinci sütun $(A + 5I)x = (4, 4)$ denklemini çözer, bu yüzden $x = (4/7, 4/7)$'dir. Böylece her $s$ için $X = \begin{bmatrix} s & 4/7 \\ 3 & 4/7 \end{bmatrix}$'dir. $C' = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ için ilk sütun $(A - I)x = (1, 0)$ ister, ama $A - I$'nin görüntüsü $(1, 1)$ noktasından geçen doğrudur, bu yüzden çözüm yoktur. İki sonuç da @cor:tp-sylvester ile uyumludur: $A$'nın bir özdeğeri 1'dir ve $-B'$ matrisinin bir özdeğeri 1'dir, bu yüzden sistemin matrisi tekildir.
:::

::: solution exr:tp-distributive
1. $(v_1 + v_2, w) \mapsto (v_1 \otimes w, v_2 \otimes w)$ dönüşümü, her bileşeni çift doğrusal olduğu için çift doğrusaldır. Bu yüzden @thm:tp-universal, belirtilen değerleri alan tek bir doğrusal $\psi$ verir. Ters için, $V_1 \times W$ üzerindeki $(v_1, w) \mapsto (v_1 + 0) \otimes w$ ve $V_2 \times W$ üzerindeki $(v_2, w) \mapsto (0 + v_2) \otimes w$ çift doğrusal dönüşümleri $\chi_1$ ve $\chi_2$ doğrusal dönüşümlerini verir ve $\chi(t_1, t_2) = \chi_1(t_1) + \chi_2(t_2)$ alırız. O zaman $\chi\psi((v_1 + v_2) \otimes w) = (v_1 + 0) \otimes w + (0 + v_2) \otimes w = (v_1 + v_2) \otimes w$ olur, yani $\chi\psi$ saf tensörler üzerinde birim dönüşümdür ve saf tensörler uzayı gerer. Ayrıca $\psi\chi(v_1 \otimes w, 0) = (v_1 \otimes w, 0)$ ve $\psi\chi(0, v_2 \otimes w) = (0, v_2 \otimes w)$'dir ve bu elemanlar direkt toplamı gerer. Demek ki $\psi$ ve $\chi$ birbirinin tersidir.
2. $k$ üzerinden tümevarımla: $F^k = F \oplus F^{k-1}$, bu yüzden $F^k \otimes W \cong (F \otimes W) \oplus (F^{k-1} \otimes W)$'dir ve @thm:tp-isomorphisms teoremindeki üçüncü izomorfizma gereğince $F \otimes W \cong W$'dir.
:::

::: solution exr:tp-unique
1. $\psi \circ \varphi : T \to T$ dönüşümü doğrusaldır ve $v \otimes w$'yi $v \otimes w$'ye gönderir. $T$'nin birim dönüşümü de aynısını yapar. $T$'nin evrensel özelliğini $\otimes$ çift doğrusal dönüşümünün kendisine uygulayın: $\lambda(v \otimes w) = v \otimes w$ koşulunu sağlayan tek bir doğrusal $\lambda : T \to T$ dönüşümü vardır, bu yüzden $\psi \circ \varphi$ birim dönüşümdür.
2. Aynı biçimde $\varphi \circ \psi$, $T'$ uzayının birim dönüşümüdür ve $\varphi$ bir izomorfizmadır. $T$'nin evrensel özelliği gereğince $\varphi(v \otimes w) = v \otimes' w$ koşulunu sağlayan tek doğrusal dönüşüm odur.
:::

::: solution exr:tp-rank-matrix
1. $t = \sum_{k=1}^{r} v_k \otimes w_k$ ise $C = \sum_k a_k b_k^{\mathsf T}$'dir; burada $a_k$ ve $b_k$, $v_k$ ve $w_k$'nin koordinat vektörleridir. O zaman $C$'nin her sütunu $a_1, \dots, a_r$ vektörlerinin bir bileşimidir, bu yüzden $C$'nin sütun uzayının boyutu en çok $r$'dir ve $\operatorname{rank} C \le r$'dir. Dolayısıyla $\operatorname{rank} C$, tensör rankından büyük değildir.
2. $\operatorname{rank} C = r$ olsun ve $a_1, \dots, a_r$, $C$'nin sütun uzayının bir tabanı olsun. $C$'nin $j$ sütunu, bazı $b_{jk}$ sayıları için $\sum_k b_{jk} a_k$'dir; bu da $b_k = (b_{1k}, \dots, b_{nk})$ olmak üzere $C = \sum_{k=1}^{r} a_k b_k^{\mathsf T}$ demektir. $v_k \in V$ ve $w_k \in W$ vektörlerinin koordinatları $a_k$ ve $b_k$ olsun. O zaman $t$ ile $\sum_k v_k \otimes w_k$ aynı katsayı matrisine sahiptir, yani eşittirler ve tensör rankı en çok $r$'dir.
:::

::: solution exr:tp-associative
1. $w \in W$ sabit olsun. $(u, v) \mapsto u \otimes (v \otimes w)$ dönüşümü çift doğrusaldır, bu yüzden $L_w(u \otimes v) = u \otimes (v \otimes w)$ olan bir doğrusal $L_w : U \otimes V \to U \otimes (V \otimes W)$ dönüşümü verir.
2. $(U \otimes V) \times W$ üzerindeki $(x, w) \mapsto L_w(x)$ dönüşümü $x$'te doğrusaldır; $w$'de de doğrusaldır, çünkü $L_{w + w'}$ ile $L_w + L_{w'}$ uzayı geren saf tensörler $u \otimes v$ üzerinde aynıdır. Yani çift doğrusaldır ve $(U \otimes V) \otimes W$ üzerinde $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$ olan bir doğrusal $\alpha$ dönüşümü verir. $(u \otimes v) \otimes w$ tensörleri uzayı gerdiği için teklik geçerlidir.
3. $e_i$, $f_j$, $g_k$ tabanlarıyla $\alpha$, sol tarafın $(e_i \otimes f_j) \otimes g_k$ tabanını sağ tarafın $e_i \otimes (f_j \otimes g_k)$ tabanına gönderir, bu yüzden bir izomorfizmadır.
:::

::: solution exr:tp-complexify-basis
1. @thm:tp-basis gereğince, $\mathbb{C}$'nin gerçek tabanı $1, i$ ile, $1 \otimes e_k$ ve $i \otimes e_k$ biçimindeki $2n$ tensör $V_{\mathbb{C}}$'nin gerçek bir tabanını oluşturur. Bu yüzden her eleman, $x = \sum a_k e_k$ ve $y = \sum b_k e_k$ olmak üzere $\sum_k a_k (1 \otimes e_k) + \sum_k b_k (i \otimes e_k) = 1 \otimes x + i \otimes y$ biçimindedir ve $a_k$, $b_k$ gerçek sayıları tek olduğu için $x$ ve $y$ de tektir.
2. $i \otimes e_k = i \cdot (1 \otimes e_k)$ olduğundan, $1 \otimes e_k$ tensörlerinin karmaşık germesi bir gerçek taban içerir ve $V_{\mathbb{C}}$'nin tamamıdır. Gerçek $a_k$, $b_k$ için $\sum_k (a_k + i b_k) \cdot (1 \otimes e_k) = 0$ ise $1 \otimes \sum a_k e_k + i \otimes \sum b_k e_k = 0$ olur ve 1. madde $\sum a_k e_k = \sum b_k e_k = 0$ verir, yani bütün $a_k$ ve $b_k$ sıfırdır.
3. $T_{\mathbb{C}}(1 \otimes x + i \otimes y) = 1 \otimes Tx + i \otimes Ty$'dir. Özellikle $T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j = \sum_i a_{ij}\,(1 \otimes e_i)$'dir; burada $[a_{ij}]$, $T$'nin matrisidir.
:::

::: solution exr:tp-kronecker-eigen-proof
@thm:inv-triangularization gereğince, $A = P R P^{-1}$ ve $B = Q R' Q^{-1}$ olacak biçimde tersinir $P$ ve $Q$ vardır; burada $R$ ve $R'$ köşegenleri $\lambda_1, \dots, \lambda_n$ ve $\mu_1, \dots, \mu_m$ olan üst üçgen matrislerdir. @prop:tp-kronecker-rules önermesinin 1. ve 3. maddeleri gereğince,
$$ A \otimes B = (P \otimes Q)(R \otimes R')(P \otimes Q)^{-1}. $$
$R \otimes R'$ matrisinin blokları $r_{ij} R'$'dir; bu bloklar blok köşegenin altında sıfırdır ve köşegen blokları $\lambda_i R'$ üst üçgendir. Bu yüzden $R \otimes R'$ üst üçgendir ve köşegen elemanları $\lambda_i \mu_k$'dır. Benzer matrislerin karakteristik polinomu aynıdır ve üçgen bir matrisin özdeğerleri köşegen elemanlarıdır. Toplam için aynı benzerlik $A \otimes I_m + I_n \otimes B$ matrisini $R \otimes I_m + I_n \otimes R'$ matrisine gönderir; bu matris, köşegen elemanları $\lambda_i + \mu_k$ olan üst üçgen bir matristir.
:::

::: solution exr:tp-trace-cyclic
1. $x \in V$ için $ST(x) = S(\alpha(x) w) = \alpha(x)\gamma(w) v$'dir, bu yüzden $ST = \Phi(\gamma(w)\, \alpha \otimes v)$ ve @prop:tp-trace-contraction gereğince $\operatorname{tr}(ST) = \gamma(w)\alpha(v)$'dir. $y \in W$ için $TS(y) = T(\gamma(y) v) = \gamma(y)\alpha(v) w$'dir, bu yüzden $TS = \Phi(\alpha(v)\, \gamma \otimes w)$ ve $\operatorname{tr}(TS) = \alpha(v)\gamma(w)$'dir. İki sayı eşittir.
2. $(S, T) \mapsto \operatorname{tr}(ST) - \operatorname{tr}(TS)$ dönüşümü çift doğrusaldır. @thm:tp-hom ve @prop:tp-sum-of-pure gereğince her $S$ ve her $T$, 1. maddedeki biçimde dönüşümlerin toplamıdır ve 1. madde gereğince dönüşüm bu tür ikililerde sıfırdır. Yani dönüşüm sıfırdır.
3. $S = AB$ ve $T = C$ ile 2. madde $\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$ verir. $A = E_{11}$, $B = E_{12}$ ve $C = E_{21}$ için $ABC = E_{12}E_{21} = E_{11}$ matrisinin izi 1'dir, ama $E_{12}E_{11} = 0$ olduğu için $BAC = 0$'dır.
:::

::: solution exr:tp-sym-alt
1. $\sigma^2$ birim dönüşüm olduğundan $\sigma(t + \sigma t) = t + \sigma t$ ve $\sigma(t - \sigma t) = -(t - \sigma t)$'dir. Bu yüzden $t = \frac12(t + \sigma t) + \frac12(t - \sigma t)$, $\mathrm{Sym}$'in bir elemanı ile $\mathrm{Alt}$'ın bir elemanının toplamıdır. $t$ ikisinde de bulunuyorsa $t = \sigma t = -t$'dir, yani $2t = 0$ ve $t = 0$'dır. İki küme de, $\sigma - \mathrm{id}$ ve $\sigma + \mathrm{id}$ dönüşümlerinin çekirdekleri olarak alt uzaylardır.
2. $t = \sum t_{ij}\, e_i \otimes e_j$ için $\sigma t = \sum t_{ij}\, e_j \otimes e_i$'dir, bu yüzden ancak ve ancak her $i, j$ için $t_{ij} = t_{ji}$ ise $\sigma t = t$ olur. Böyle bir $t$, $\sum_{i < j} t_{ij}(e_i \otimes e_j + e_j \otimes e_i) + \sum_i \frac{t_{ii}}{2}(2\, e_i \otimes e_i)$ biçimindedir ve sayılan tensörler ayrık taban tensörü kümeleri kullandığı için bağımsızdır. Yani $\dim \mathrm{Sym} = n(n+1)/2$'dir. Aynı biçimde $\sigma t = -t$, $t_{ij} = -t_{ji}$ demektir, bu yüzden $t_{ii} = 0$ ve $t = \sum_{i < j} t_{ij}(e_i \otimes e_j - e_j \otimes e_i)$'dir ve $\dim \mathrm{Alt} = n(n-1)/2$'dir. Toplam, 1. maddenin gerektirdiği gibi $n^2$'dir.
3. Simetrik matrisler ve çarpık simetrik matrisler ($C^{\mathsf T} = -C$).
4. $\mathbb{F}_2$ üzerinde $-1 = 1$'dir, bu yüzden $\sigma(e_1 \otimes e_1) = e_1 \otimes e_1 = -e_1 \otimes e_1$'dir. 1. maddenin ispatı 2'ye böler ve $\mathbb{F}_2$ üzerinde bu mümkün değildir.
:::

::: solution exr:tp-strassen-speed
Sayılar bilgisayara bağlıdır. @fig:tp-strassen-speed içindeki ölçümlerin yapıldığı sunucuda, kesme boyutu 64 iken geçiş noktası 1024 ile 1536 arasındadır. Daha küçük bir kesme boyutu Strassen çarpımını yavaşlatır, çünkü işin daha büyük kısmı küçük blokların toplamlarına gider; daha büyük bir kesme boyutu, bu boyuttaki bloklar önbelleğe sığmaya devam ettiği sürece geçiş noktasını biraz aşağı çeker. Önceden ayrılmış matrislere yapılan toplamlar bellek ayırmanın çoğunu ortadan kaldırır ve $n = 2048$ için hızlanma, çarpma sayımının verdiği $(8/7)^5 \approx 1.95$ çarpanına yaklaşır. Özenli bir rapor işlemciyi, Go sürümünü, çalıştırma sayısını ve sürelerin nasıl alındığını belirtir (test üç denemenin en iyisini alır).
:::

::: solution exr:tp-lean-finrank
1. `open scoped TensorProduct` ile:
```lean
example : Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6 := by
  rw [Module.finrank_tensorProduct, Module.finrank_fin_fun, Module.finrank_fin_fun]
```
İlk yeniden yazımdan sonra hedef `finrank ℚ (Fin 2 → ℚ) * finrank ℚ (Fin 3 → ℚ) = 6` olur ve diğer iki yeniden yazım onu `2 * 3 = 6` biçimine getirir; `rw` bunu hesaplayarak kapatır.
2. @eq:tp-dimension boyut formülünü tek bir durumda kontrol eder. $e_i \otimes f_j$ tabanını adlandırmaz; Mathlib'de bu taban `Module.Basis.tensorProduct` adını taşır.
:::

::: hint exr:tp-lean-trace
Determinant yalnızca değişmeli bir halka üzerinde tanımlıdır, çünkü bir permütasyon boyunca elemanların çarpımı aksi hâlde çarpanların sırasına bağlıdır; iz bir toplamdır ve değişmeliliğe ihtiyaç duymaz. Madde 2 için `Matrix.trace` ve `Matrix.diag` tanımlarını açın, elemanları `Matrix.kronecker_apply` ile yeniden yazın, ikililer üzerindeki toplamı `Fintype.sum_prod_type` ile ayırın ve iki toplamın çarpımını `Finset.sum_mul_sum` ile çift toplama çevirin. Bu lemmalarla tek bir `simp only` hedefi kapatır.
:::

::: hint exr:tp-rank-r-vs-c
Madde 2, $\det(sS_1 + uS_2) = -s^2 - u^2$ verir; bu, gerçek $(s, u) \ne (0, 0)$ için sıfır değildir. Madde 3'te $S_1$ ve $S_2$, katsayıları $a_1$ ve $a_2$'nin koordinatları olan, $M_1$ ve $M_2$'nin doğrusal bileşimleridir. $s a_{11} + u a_{12} = 0$ olacak biçimde $(s, u)$ seçin; bu, iki bilinmeyenli tek bir denklemdir. Madde 4'te $z^{\otimes 3}$'ü açın: gerçek kısım, çift sayıda $i e_2$ çarpanı içeren terimleri toplar.
:::

::: hint exr:tp-c-tensor-c
$(z, w) \mapsto (zw, z\bar w)$ dönüşümü gerçek çift doğrusaldır. Tabanda $\psi(1 \otimes 1) = (1, 1)$, $\psi(1 \otimes i) = (i, -i)$, $\psi(i \otimes 1) = (i, i)$ ve $\psi(i \otimes i) = (-1, 1)$'dir; bu dört vektör, gerçek boyutu 4 olan $\mathbb{C}^2$ içinde $\mathbb{R}$ üzerinde bağımsızdır. Madde 3 için $\frac12(1 \otimes 1 \mp i \otimes i)$ ifadesini deneyin. Madde 4 için $J_{\mathbb{C}} = \mathrm{id} \otimes J$, $z \otimes w$'yi $z \otimes iw$'ye gönderir ve özdeğerler $i$ ve $-i$'dir.
:::

::: hint exr:tp-winograd
Kaynak: S. Winograd, On multiplication of 2 × 2 matrices [@winograd1971]. J. Landsberg bunun ve daha büyük matrisler için alt sınırların güncel bir anlatımını verir [@landsberg2012, Bölüm 11].
:::

::: hint exr:tp-alphatensor
Kaynak: A. Fawzi ve diğerleri, Discovering faster matrix multiplication algorithms with reinforcement learning [@fawzi2022]. Ayrışımlar, makalenin adını verdiği depodadır. $U$, $V$, $W$ matrislerinin satırlarını makaledeki sırayla ikililerle indeksleyin ve makalenin $W$ çarpanını $C$'nin devriği için verebileceğini unutmayın.
:::
