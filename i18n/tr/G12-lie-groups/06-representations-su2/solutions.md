---
title: "Çözümler"
source: content/G12-lie-groups/06-representations-su2/solutions.md
source_hash: "7cf51e76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sutw-opening
1. İz $3$'tür, dolayısıyla form $(x^2 + y^2 + z^2) + (2x^2 - y^2 - z^2 + 2xy)$'dir.
2. Matris $\operatorname{diag}(1, 1, -2)$'dir. Bir dönme, formu ancak ve ancak $-2$'nin özuzayını, yani $z$ eksenini koruyorsa korur. Bunlar $z$ ekseni çevresindeki dönmeler ve $z = 0$ düzlemindeki eksenler çevresinde $180^\circ$ açılı dönmelerdir.
3. Evet. $x^2 + y^2 - 2z^2$'nin doğrusu, $xz$ ile $yz$'nin germesi ve $x^2 - y^2$ ile $xy$'nin germesi, $z$ ekseni çevresindeki dönmeler altında değişmezdir.
:::

::: answer chk:sutw-representations
1. Dönmenin özdeğerleri $1$, $e^{i\theta}$ ve $e^{-i\theta}$'dır. Demek ki $\chi_V = 1 + 2\cos\theta$ ve $\chi_{V \otimes V} = (1 + 2\cos\theta)^2$'dir.
2. $\varphi \otimes w$'ye $A(v) = \varphi(v)w$ doğrusal dönüşümü karşılık gelir. $V$ sonlu boyutlu olduğundan bu, $V^* \otimes W$ ile doğrusal dönüşümlerin uzayı arasında bir izomorfizma verir. $g\varphi \otimes gw$ tensörü $v \mapsto \varphi(g^{-1}v)gw = (gAg^{-1})(v)$'ye gider.
3. Bir $G$-dönüşümü, $V \to V$ $G$-dönüşümlerinin bir $2 \times 2$ matrisidir. @prop:sutw-schur gereğince bunların her biri bir sayıdır. Demek ki boyut $4$'tür.
:::

::: answer chk:sutw-irreducible
1. $m = 2l$ çift sayı olan $V_m$'ler. Boyutları $2l + 1 = 1, 3, 5, \dots$'tir.
2. Ağırlıklar $3, 1, -1, -3$'tür. @eq:sutw-ladder gereğince $Fp_0 = \sqrt3\,p_1$ ve $Ep_1 = \sqrt3\,p_0$, dolayısıyla $EFp_0 = 3p_0$'dır.
3. $m = 0$ için evet. $m \ge 1$ için hayır: $d(t)$, $z_2^m$'yi $e^{imt}z_2^m$'ye götürür ve küçük $t > 0$ için bu, gerçek bir polinom değildir.
:::

::: answer chk:sutw-characters
1. @eq:sutw-character-so3 gereğince $\chi_4 = 1 + 2\cos\theta + 2\cos 2\theta$'dır. Değerler $1 + 0 - 2 = -1$, $1 - 1 - 1 = -1$ ve $1 - 2 + 2 = 1$'dir.
2. $4\cos^2 t = e^{2it} + 2 + e^{-2it}$, dolayısıyla $n_2 = 1$ ve $n_0 = 2$'dir. @eq:sutw-count gereğince bu $V_2 \oplus V_0$'dır; bu aynı zamanda $V_1 \otimes V_1$'dir.
3. Hayır. $F(d(t)) = e^{3it} + e^{-3it}$'dir. Bu $\chi_3 - \chi_1$'dir ve $\chi_m$'ler doğrusal bağımsızdır. Bir karakterin negatif katlılığı yoktur.
:::

::: answer chk:sutw-clebsch-gordan
1. Boyutları $7 + 5 + 3 = 15 = 5 \cdot 3$ olan $V_6 \oplus V_4 \oplus V_2$.
2. $\Omega P = 2z_1 \cdot 2w_2 = 4z_1w_2$, dolayısıyla $T_1P = 4z_1z_2$'dir. Yeniden $\Omega(4z_1w_2) = 4$, dolayısıyla $T_2P = 4$'tür.
3. Son parça $V_{|m-n|}$'dir, dolayısıyla ancak ve ancak $m = n$ ise.
:::

::: answer chk:sutw-harmonics
1. $\mathcal{H}_4$, $|v|^2\mathcal{H}_2$ ve $|v|^4\mathcal{H}_0$ için $\frac12 \cdot 5 \cdot 6 = 15 = 9 + 5 + 1$.
2. $L(x^2) = 2$ ve $L|v|^2 = 6$'dır. Demek ki $x^2 = \big( x^2 - \frac13|v|^2 \big) + \frac13|v|^2$'dir.
3. Evet, bir çarpan farkıyla yalnız bir tane vardır, çünkü $0$ ağırlığı $V_8$'de bir kez bulunur. Bu $35z^4 - 30z^2|v|^2 + 3|v|^4$'tür. Küre üzerinde bu, bir çarpan farkıyla @ex:sutw-sum örneğindeki $f_4$ fonksiyonudur.
:::

::: answer chk:sutw-wigner
1. $m = 2$ ve $j = k = 1$ için kök $1$'dir. Terimler, $s = 0$ için $\cos^2\frac\beta2$ ve $s = 1$ için $-\sin^2\frac\beta2$'dir. Toplam $\cos\beta = P_1(\cos\beta)$'dır.
2. $\beta = 0$'da matris birim matristir. $\beta = \pi$'de $\cos\frac\beta2 = 0$'dır, dolayısıyla yalnızca $m - k + j = 2s$ olan bir terim kalır. $s \le j$ ve $s \le m - k$ olduğundan bu, $s = j = m - k$ olmasını gerektirir. Demek ki $j + k = m$ olan elemanlar $0$ değildir ve $(-1)^k$'dir.
3. $\sum_j D^m_{jj}(g)$ izidir. $m = 4$ için @eq:sutw-ninety içindeki matrisin izi $\frac14 - \frac12 - \frac12 - \frac12 + \frac14 = -1$ ve $1 + 2\cos 90^\circ + 2\cos 180^\circ = -1$'dir.
:::

::: answer chk:sutw-types
1. Boyutu $4$ olan $V_3$'tür ve kuaterniyonik tiplidir. Boyutu $5$ olan $V_4$'tür ve gerçek tiplidir.
2. Evet. $V \oplus V$ üzerinde $K(v, w) = (-Jw, Jv)$ olsun. O zaman $K$ eşlenik doğrusaldır ve $G$ ile değişmelidir ve $K^2(v, w) = (-J^2v, -J^2w) = (v, w)$'dir. @prop:sutw-structure önermesinin ispatındaki gibi, $K(v, w) = (v, w)$ olan vektörler, $G$'nin koruduğu bir gerçek uzay oluşturur ve bunun tabanlarından biri $V \oplus V$'nin bir tabanıdır.
3. $\mathbb{C}$ üzerinde bir çift doğrusal form $b(v, w) = cvw$'dir ve $g$ onu $e^{2ikt}$ ile çarpar. Demek ki tip $k = 0$ için gerçek, $k \ne 0$ için karmaşıktır.
:::

::: answer chk:sutw-computing
1. $n = 1$ için $x = D_{00} = 1$'dir ve dört kökün dördü de $1$'dir. Demek ki $D^1(g) = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} = g$'dir.
2. @eq:sutw-highest gereğince $\sqrt{1 \cdot 2}\,c_1 = -\sqrt{2 \cdot 1}\,c_0$ ve $\sqrt{2 \cdot 1}\,c_2 = -\sqrt{1 \cdot 2}\,c_1$'dir. Demek ki $q_0 = \frac{1}{\sqrt3}(p_0 \otimes p_2 - p_1 \otimes p_1 + p_2 \otimes p_0)$'dır.
3. Bütün $r$'ler için bütün katsayıları $(a + 1)(b + 1)$ satırlı bir kare matrise yazın. Satırlarının ortonormal olduğunu test edin. Satırların sayısı boyuttur, dolayısıyla vektörler o zaman bir tabandır.
:::

::: answer chk:sutw-link-a8
1. $V_4$'ün ağırlıkları, $k = 2, 1, 0, -1, -2$ olmak üzere $e^{ik\theta}$ çarpanlarını verir. $90^\circ$'nin katlarında $k = 2$ ve $k = -2$ için karakterler eşittir. Demek ki boyutu $1$ olan beş parça vardır: aşikâr olan, $k = 1$ ve $k = -1$'inkiler ve iki kez $k = 2$'ninki.
2. Satır $11, 1, -1, -1$'dir ve $\chi^2$'nin ortalaması $\frac{1}{24}(121 + 6 + 8 + 9) = 6$'dır. Karelerin bir toplamı olarak $6$, $4 + 1 + 1$ ya da altı kez $1$'dir. Grubun yalnızca $5$ sınıfı, dolayısıyla $5$ indirgenemez temsili vardır. Demek ki $V_{10}$'un $2 + 1 + 1 = 4$ parçası vardır ve bunların ikisi izomorftur.
3. Değerler $0^\circ$'de $13$, $72^\circ$'de $1 + 2\cos 72^\circ$, $144^\circ$'de $1 + 2\cos 144^\circ$, $120^\circ$ ve $180^\circ$'de $1$'dir. $\cos 72^\circ + \cos 144^\circ = -\frac12$ olduğundan ortalama $\frac{1}{60}(13 + 12 \cdot 1 + 20 + 15) = 1$'dir.
:::

## Alıştırmalar

::: solution exr:sutw-small-products
$V_2 \otimes V_2 = V_4 \oplus V_2 \oplus V_0$ ve $9 = 5 + 3 + 1$'dir. İkinci çarpım için $V_1 \otimes V_1 = V_2 \oplus V_0$ ve
$$ (V_2 \oplus V_0) \otimes V_1 = V_3 \oplus V_1 \oplus V_1 , \qquad 8 = 4 + 2 + 2 . $$
:::

::: solution exr:sutw-character-value
$\chi_3 = \sin\pi/\sin\frac\pi4 = 0$'dır. $3, 1, -1, -3$ ağırlıklarından $2\cos\frac{3\pi}4 + 2\cos\frac\pi4 = -\sqrt2 + \sqrt2 = 0$ elde ederiz. $d(\pi/4)$ elemanı $90^\circ$ açılı dönmeye gider.
:::

::: solution exr:sutw-descend
Tam olarak $m$'si çift sayı olan $V_m$'ler (@thm:sutw-irreducible): $-1$ elemanı $1$ olarak etki etmelidir ve $V_m$ üzerinde $(-1)^m$ ile etki eder. $V_m \otimes V_n$ üzerinde $(-1)^{m+n}$ ile etki eder. Demek ki $V_1 \otimes V_1 = V_2 \oplus V_0$, $SO(3)$'ün bir temsilidir, $V_1 \otimes V_2 = V_3 \oplus V_1$ ise değildir.
:::

::: solution exr:sutw-trace
İz $6$'dır, dolayısıyla matris $2I + \begin{pmatrix} 0 & 1 & 0 \\ 1 & -2 & 3 \\ 0 & 3 & 2 \end{pmatrix}$'dir. İkinci parçanın formu $-2y^2 + 2z^2 + 2xy + 6yz$'dir. Laplasyeni $-4 + 4 = 0$'dır, dolayısıyla $\mathcal{H}_2$'dedir. Birinci parçanın formu $2|v|^2$'dir ve bu $|v|^2\mathcal{H}_0$'dadır. Harmonik değildir, ama küre üzerinde $2 \in \mathcal{H}_0$ sabitidir.
:::

::: solution exr:sutw-squares
$(sP)(z, w) = P(w, z)$ olsun. $z$ ile $w$'nin yerlerini değiştirmek $\Omega$'nın işaretini değiştirir, dolayısıyla $\Omega^r(sP) = (-1)^rs(\Omega^rP)$'dir. $w = z$ için bu $T_r(sP) = (-1)^rT_rP$ verir. Demek ki alterne $P$ ve çift sayı olan $r$ için, simetrik $P$ ve tek sayı olan $r$ için de $T_rP = 0$'dır.

O hâlde @thm:sutw-clebsch-gordan izomorfizması $\operatorname{Sym}^2 V_m$'yi $r$'si çift sayı olan $V_{2m-2r}$'lerin toplamının içine, $\Lambda^2 V_m$'yi de $r$'si tek sayı olanların toplamının içine götürür. İzomorfizma örtendir, dolayısıyla iki kısıtlama da örtendir.
:::

::: solution exr:sutw-cubic
@ex:sutw-cubic örneğindeki gibi $|v|^2\mathcal{H}_1$'deki parça $\frac{1}{10}|v|^2Lp$'dir. $p = x^2y$ için $Lp = 2y$, dolayısıyla $x^2y = \big( x^2y - \frac15y|v|^2 \big) + \frac15y|v|^2$'dir. $xyz$ polinomu harmoniktir.

$\mathcal{H}_3$'ün bir tabanı şudur:
$$ xyz , \quad x(y^2 - z^2) , \; y(z^2 - x^2) , \; z(x^2 - y^2) , \quad x^3 - \tfrac35x|v|^2 , \; y^3 - \tfrac35y|v|^2 , \; z^3 - \tfrac35z|v|^2 . $$
Yedisi de harmoniktir. $x(y^2 - z^2)$ ve $x^3 - \frac35x|v|^2$'nin tek terimlileri $x^3$, $xy^2$ ve $xz^2$'dir ve listenin başka hiçbir polinomu bunları içermez. Bu ikisi bağımsızdır ve aynısı $y$ ve $z$ için de geçerlidir. Demek ki yedisi bağımsızdır ve $\dim\mathcal{H}_3 = 7$'dir. Bir eksen çevresinde $90^\circ$ açılı bir dönme $x, y, z$'yi $\pm x, \pm y, \pm z$'nin bir permütasyonuna götürür. Demek ki listeyi işaret farkıyla permüte eder.
:::

::: solution exr:sutw-elastic-law
Simetrik matrislerin uzayı (karmaşık katsayılarla) $V_4 \oplus V_0$'dır ve öz-dualdir. Katsayılar şu temsili oluşturur:
$$ \operatorname{Sym}^2(V_4 \oplus V_0) = \operatorname{Sym}^2 V_4 \oplus (V_4 \otimes V_0) \oplus \operatorname{Sym}^2 V_0 = (V_8 \oplus V_4 \oplus V_0) \oplus V_4 \oplus V_0 $$
ve bu, @exr:sutw-squares alıştırmasından çıkar. Boyutlar $9 + 5 + 1 + 5 + 1 = 21$'dir. $V_0$'ın iki kopyası vardır, dolayısıyla değişmez kuadratik formların boyutu $2$'dir. $(\operatorname{tr} S)^2$ ve $\operatorname{tr}(S^2)$ formları değişmezdir ve bağımsızdır: yalnızca birincisi, izi $0$ olan bütün matrisler üzerinde $0$'dır.
:::

::: solution exr:sutw-y-turn
$g = r(\beta)$, $c = \cos\beta$ ve $s = \sin\beta$ olsun. O zaman $g$, $\mathbf{e}_1$'i $(c, 0, -s)$'ye götürür, $\mathbf{e}_2$'yi korur ve $\mathbf{e}_3$'ü $(s, 0, c)$'ye götürür. $gz$ fonksiyonunun $v$'deki değeri $\langle \mathbf{e}_3, g^{-1}v \rangle = \langle g\mathbf{e}_3, v \rangle = sx + cz$'dir. Aynı biçimde $gx = cx - sz$ ve $gy = y$'dir. $x = \frac{1}{\sqrt2}(p_2 - p_0)$ ile $k = 1$ sütunu şudur:
$$ gp_1 = -\tfrac{s}{\sqrt2}\,p_0 + c\,p_1 + \tfrac{s}{\sqrt2}\,p_2 . $$
$gp_0 = -\frac{1}{\sqrt2}(cx - sz - iy)$ ve $iy = \frac{1}{\sqrt2}(p_0 + p_2)$ eşitliklerinden $gp_0 = \frac{1+c}2p_0 + \frac{s}{\sqrt2}p_1 + \frac{1-c}2p_2$ elde ederiz. $k = 2$ sütunu aynı biçimde $p_2 = \frac{1}{\sqrt2}(x + iy)$'den çıkar. Demek ki
$$ D^2(r(\beta)) = \begin{pmatrix} \frac{1+c}2 & -\frac{s}{\sqrt2} & \frac{1-c}2 \\ \frac{s}{\sqrt2} & c & -\frac{s}{\sqrt2} \\ \frac{1-c}2 & \frac{s}{\sqrt2} & \frac{1+c}2 \end{pmatrix} . $$
:::

::: solution exr:sutw-casimir-polynomials
Koordinatlar için $x_1, x_2, x_3$, türevler için $\partial_i$ yazın. $\pm Y_k$ alanları, $i < j$ olmak üzere $x_i\partial_j - x_j\partial_i$'dir. Çarpım kuralı şunu verir:
$$ (x_i\partial_j - x_j\partial_i)^2 = x_i^2\partial_j^2 + x_j^2\partial_i^2 - 2x_ix_j\partial_i\partial_j - x_i\partial_i - x_j\partial_j . $$
Üç kareyi toplarız. İlk iki terim $|v|^2L - \sum_i x_i^2\partial_i^2$, son ikisi $-2\mathcal{E}$ verir. Demek ki toplam $|v|^2L - \sum_{i,j} x_ix_j\partial_i\partial_j - 2\mathcal{E}$'dir. $\mathcal{E}^2 = \sum_{i,j} x_ix_j\partial_i\partial_j + \mathcal{E}$ olduğundan şunu elde ederiz:
$$ C = \sum_k Y_k^2 = |v|^2L - \mathcal{E}^2 - \mathcal{E} . $$
$p \in \mathcal{H}_l$ için $Lp = 0$ ve $\mathcal{E}p = lp$'dir. Demek ki $Cp = -(l^2 + l)p$'dir.
:::

::: solution exr:sutw-u2
$V$, $U(2)$ altında indirgenemez olsun. $\lambda \in U(1)$ skaler matrisleri $U(2)$ ile değişmelidir, dolayısıyla sayılarla etki ederler (@prop:sutw-schur) ve @ex:sutw-circle gereğince bu sayı, $n \in \mathbb{Z}$ olmak üzere $\lambda^n$'dir. Her $g \in U(2)$, $\lambda^2 = \det g$ ve $h \in SU(2)$ olmak üzere $\lambda h$'dir. Demek ki $SU(2)$'nin değişmez alt uzayları $U(2)$'ninkilerle aynıdır ve $SU(2)$'nin bir temsili olarak $V \cong V_m$'dir. $-1$ elemanı iki grupta da vardır, dolayısıyla $(-1)^n = (-1)^m$'dir.

Tersine, $m \ge 0$ ve $k \in \mathbb{Z}$ için $U(2)$, $m$ dereceli polinomlar üzerinde $(gp)(z) = (\det g)^k\,p(g^{-1}z)$ ile etki etsin. Bu, $SU(2)$ üzerinde $V_m$'dir ve $\lambda$, $\lambda^{2k-m}$ ile etki eder. $n \equiv m \pmod 2$ olan her $n$ yalnız bir $k$ için ortaya çıkar. $g = \lambda h$ olduğundan $(m, n)$ ikilisi $V$'yi belirler. Demek ki liste tamdır ve farklı $(m, k)$ ikilileri izomorf olmayan temsiller verir.
:::

::: solution exr:sutw-catalan
İntegral, $V_0$'ın $V_1^{\otimes 2n}$'deki katlılığıdır, dolayısıyla değişmez vektörlerin uzayının boyutudur. @thm:sutw-integration gereğince bu şudur:
$$ \frac2\pi\int_0^\pi (2\cos t)^{2n}\sin^2 t \, dt = \frac1\pi\int_0^\pi \big( e^{it} + e^{-it} \big)^{2n}(1 - \cos 2t) \, dt . $$
$(e^{it} + e^{-it})^{2n}$'de sabit terim $\binom{2n}n$'dir, $e^{2it}$ ve $e^{-2it}$'nin katsayısı $\binom{2n}{n-1}$'dir. Demek ki integral $\binom{2n}n - \binom{2n}{n-1} = \binom{2n}n\big( 1 - \frac{n}{n+1} \big) = \frac{1}{n+1}\binom{2n}n$'dir. $n = 1, \dots, 5$ için ilk değerler $1, 2, 5, 14, 42$'dir.

Düzgün dağılımlı $t$ için ortalama $\binom{2n}n$'dir. Bu farklı bir sayıdır: $0$ ağırlığının uzayının boyutudur.
:::

::: solution exr:sutw-so4
*Madde 1.* $p_i \otimes p_j$ vektörü $(d(t), d(t'))$'nin, değeri $e^{i(m-2i)t + i(n-2j)t'}$ olan bir özvektörüdür; burada üssün her terimindeki ilk $i$ sanal birimdir. Farklı indis ikilileri farklı fonksiyonlar verir. Demek ki değişmez bir $U \ne 0$ alt uzayı bir $p_i \otimes p_j$ içerir ve iki çarpanın merdiven dönüşümleriyle bunların hepsini içerir.

$V$ indirgenemez ve sonlu boyutlu olsun. $SU(2) \times 1$ birinci çarpanının $V$'de indirgenemez bir alt uzayı vardır, diyelim ki $V_m$. $W$, birinci çarpanla değişmeli olan $A \colon V_m \to V$ dönüşümlerinin uzayı olsun. İkinci çarpan birinciyle değişmeli olduğundan $W$ üzerinde $A \mapsto hA$ ile etki eder. $W \ne 0$, indirgenemez bir $V_n$ içerir. O zaman $v \otimes A \mapsto Av$, iki çarpanla da değişmeli olan bir $V_m \otimes V_n \to V$ dönüşümüdür. $0$ değildir, dolayısıyla birebir örtendir (@prop:sutw-schur). $(m, n)$ ikilisi biriciktir, çünkü birinci çarpan $V_m \otimes V_n$ üzerinde $V_m$'nin $n + 1$ kopyası, ikincisi ise $V_n$'nin $m + 1$ kopyası olarak etki eder.

*Madde 2.* $SO(4)$ üzerine giden dönüşümün çekirdeği $\{\pm(1, 1)\}$'dir ve $(-1, -1)$, $V_m \otimes V_n$ üzerinde $(-1)^{m+n}$ ile etki eder. Demek ki koşul, $m + n$'nin çift sayı olmasıdır. $\mathbb{R}^4$, yani kuaterniyonların uzayı üzerinde $(p, q)$, $x \mapsto px\bar q$ ile etki eder. Burada $(-1, 1)$ ve $(1, -1)$, $-1$ ile etki eder. Demek ki $\mathbb{C}^4$'ün her indirgenemez parçasında $m$ de $n$ de tek sayıdır ve parçanın boyutu en az $4$'tür. O hâlde $\mathbb{C}^4 \cong V_1 \otimes V_1$'dir.

*Madde 3.* $(V_1 \otimes V_1) \otimes (V_1 \otimes V_1)$'in iki çarpanının yer değiştirmesi $ss'$ çarpımıdır. Burada $s$, birinci grubun iki $V_1$ uzayının yerlerini, $s'$ ikincininkilerin yerlerini değiştirir. Çarpım, tam olarak $s$ ve $s'$'nden birinin $1$, ötekinin $-1$ olduğu yerde $-1$'dir. Demek ki
$$ \Lambda^2(V_1 \otimes V_1) = (\operatorname{Sym}^2 V_1 \otimes \Lambda^2 V_1) \oplus (\Lambda^2 V_1 \otimes \operatorname{Sym}^2 V_1) = (V_2 \otimes V_0) \oplus (V_0 \otimes V_2) . $$
İki parçanın da boyutu $3$'tür ve parçalar izomorf değildir.
:::

::: solution exr:sutw-curvature
İlk iki kural $R$'nin, boyutu $3$ olan $\Lambda^2\mathbb{R}^3$ üzerinde bir simetrik çift doğrusal form olduğunu söyler. Bu formların boyutu $6$'dır.

Üçüncü kural ilk ikisinden çıkar. $B(x, y, z, w)$ onun sol tarafı olsun. $x, y, z$'yi devirli olarak permüte edersek değişmez. $y = x$ için $0 + R(x, z, x, w) + R(z, x, x, w) = 0$'dır. Demek ki $B$, $x, y, z$'ye göre alternedir ve $x, y, z = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ ve $w$'yi bunlardan biri almak yeter. Devirli simetri gereğince $w = \mathbf{e}_1$ olsun. $R_{ijkl} = R(\mathbf{e}_i, \mathbf{e}_j, \mathbf{e}_k, \mathbf{e}_l)$ ile toplam şudur:
$$ R_{1231} + R_{2311} + R_{3121} = R_{1231} + 0 + R_{2131} = 0 , $$
burada $R_{3121} = R_{2131}$ ikililerin yer değiştirmesidir ve $R_{2131} = -R_{1231}$'dir.

Vektörel çarpım, $SO(3)$ ile değişmeli olan bir $\Lambda^2\mathbb{R}^3 \to \mathbb{R}^3$ izomorfizması verir. Demek ki $R$, $\mathbb{R}^3$ üzerindeki bir kuadratik forma karşılık gelir ve bunlar $1 + 5$ olarak parçalanır (@prop:sutw-five).
:::

::: solution exr:sutw-triple
Değişmez vektörlerin uzayının boyutu $V_0$'ın katlılığıdır. @thm:sutw-clebsch-gordan gereğince $V_a \otimes V_b$, $n = a + b, a + b - 2, \dots, |a - b|$ olan $V_n$'lerin toplamıdır ve $V_n \otimes V_c$ ancak ve ancak $n = c$ ise $V_0$'ı içerir, o zaman da bir kez içerir. Demek ki değişmez bir $v \ne 0$ vektörü ancak ve ancak $a + b + c$ çift sayıysa ve $|a - b| \le c \le a + b$ ise vardır ve bir çarpan farkıyla biriciktir.

$[z, w] = z_1w_2 - z_2w_1$ olsun. Bu, determinantı $1$ olan ortak bir yerine koyma altında değişmez. Yukarıdaki durumda
$$ [z, w]^{(a+b-c)/2} \, [w, u]^{(b+c-a)/2} \, [u, z]^{(c+a-b)/2} $$
içindeki üsler $\ge 0$ tam sayılardır. Polinomun derecesi $z$'ye göre $a$, $w$'ye göre $b$, $u$'ya göre $c$'dir. Değişmezdir ve $0$ olmayan polinomların bir çarpımı olarak $0$ değildir.
:::

::: solution exr:sutw-hermite
@cor:sutw-multiplicity gereğince $d(t)$ üzerindeki karakterleri karşılaştırmak yeter, dolayısıyla ağırlıkları sayarız. $\operatorname{Sym}^n V_m$'nin tabanı, $m \ge i_1 \ge \dots \ge i_n \ge 0$ olan $p_{i_1}p_{i_2}\cdots p_{i_n}$ çarpımlarıdır. Bu çarpımın ağırlığı $\sum_k (m - 2i_k) = mn - 2(i_1 + \dots + i_n)$'dir. $i_1 \ge \dots \ge i_n$ sayıları, toplamları $s$'nin, en çok $n$ parçalı ve her parçası en çok $m$ olan bir bölüntüsünü oluşturur. Demek ki $mn - 2s$ ağırlığı, böyle bölüntülerin sayısı kadar kez bulunur.

$\operatorname{Sym}^m V_n$ için $s$'nin en çok $m$ parçalı ve her parçası en çok $n$ olan bölüntülerini sayarız. Bir bölüntüyü hücrelerden oluşan satırlar olarak çizin ve satırlarla sütunların yerlerini değiştirin. Bu, iki küme arasında birebir örten bir eşlemedir ve $s$ aynı kalır. Demek ki her ağırlık eşit sayıda bulunur. (Aynı bölüntüler @exr:sltw-partitions-in-a-box alıştırmasında da vardır.)
:::

::: solution exr:sutw-coefficients
*Dönüşüm.* $p \in V_M$ için şu verilsin:
$$ \Phi(p) = (z_1w_2 - z_2w_1)^r \, \frac{(a-r)!}{M!}\Big( w_1\frac{\partial}{\partial z_1} + w_2\frac{\partial}{\partial z_2} \Big)^{b-r}p . $$
$M - (b - r) + r = a$ olduğundan derecesi $z$'ye göre $a$, $w$'ye göre $b$'dir. @prop:sutw-recursion önermesinin ispatındaki gibi bu bir $G$-dönüşümüdür ve birinci çarpan değişmezdir. $\ell(z)^n$'nin $w$ yönündeki türevi $n\,\ell(w)\ell(z)^{n-1}$'dir. Demek ki $\Phi(\ell^M) = (z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$'dir.

*Katsayılar.* $\sigma, \tau$ parametreleriyle $\ell(z) = \sigma z_2 - \tau z_1$ alın. @eq:sutw-basis gereğince
$$ \ell^M = \sum_j \binom Mj \sigma^{M-j}\tau^jz_2^{M-j}(-z_1)^j = \sum_j \sigma^{M-j}\tau^j \, \frac{M!}{\sqrt{(M-j)!\,j!}} \, p_j . $$
$\Phi(\ell^M)$'yi de açarız. $\tau$'yu $\ell(z)^{a-r}$'nin $x$ çarpanından ve $\ell(w)^{b-r}$'nin $j - x$ çarpanından alır ve şunu yazarız:
$$ (z_1w_2 - z_2w_1)^r = \sum_s \binom rs (-1)^s(-z_1)^sw_2^s \, z_2^{r-s}(-w_1)^{r-s} . $$
$-z_1$'in kuvveti $i = x + s$, $-w_1$'in kuvveti $j - x + r - s = j + r - i = k$'dir. $z_2^{a-i}(-z_1)^i$ tek terimlisi $\sqrt{(a-i)!\,i!}\,p_i$'dir ve aynısı $w$ için de geçerlidir. $\sigma^{M-j}\tau^j$'nin katsayılarını karşılaştırırız. $\Phi(p_j)$'de $p_i \otimes p_k$'nin katsayısı şudur:
$$ \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} . $$

*Norm.* $\Phi^*\Phi$, $V_M$'nin bir $G$-dönüşümüdür, dolayısıyla bir $\nu^2$ sayısıdır ve bütün $j$'ler için $|\Phi(p_j)| = \nu$'dür. $j = 0$ için yalnızca $s = i$ ve $k = r - i$ bir terim verir. Demek ki
$$ \nu^2 = \frac{1}{M!}\sum_{i=0}^r \binom ri^2 (a-i)!\,i!\,(b-r+i)!\,(r-i)! = \frac{(r!)^2(a-r)!\,(b-r)!}{M!} \sum_{i=0}^r \binom{a-i}{r-i}\binom{b-r+i}{i} . $$
Son toplam, $(1 - x)^{-(a-r+1)}(1 - x)^{-(b-r+1)} = (1 - x)^{-(M+2)}$'de $x^r$'nin katsayısıdır. Bu $\binom{M+1+r}{r} = \binom{a+b-r+1}{r}$'dir.

*Aynı taban.* $\Phi(p_j)/\nu$ vektörleri ortonormaldir ve $F$ onları @eq:sutw-ladder içindeki gibi hareket ettirir. $\Phi(p_0)$'da $p_0 \otimes p_r$'nin katsayısında yalnızca $s = 0$ terimi vardır, dolayısıyla bu katsayı pozitiftir. $q_0$'ın biricikliği gereğince bunlar @alg:sutw-cg-coefficient algoritmasının $q_j$ vektörleridir.
:::

::: solution exr:sutw-forms-table
Doğrusal formların ağırlıkları $2, 0, -2$'dir. Ağırlığı $2$ olan $i$ çarpanlı ve ağırlığı $-2$ olan $j$ çarpanlı bir tek terimlinin ağırlığı $2(i - j)$'dir. `examples/G12/su2` paketinin `FormParts` fonksiyonu bunları $i + j \le d$ için sayar ve @eq:sutw-count içindeki farkları alır. Sonuç şudur:

| $d$ | $V_m$ parçaları, $m$ değerleriyle |
| --- | --- |
| $1$ | $2$ |
| $2$ | $0, 4$ |
| $3$ | $2, 6$ |
| $4$ | $0, 4, 8$ |
| $5$ | $2, 6, 10$ |
| $6$ | $0, 4, 8, 12$ |
| $7$ | $2, 6, 10, 14$ |
| $8$ | $0, 4, 8, 12, 16$ |
| $9$ | $2, 6, 10, 14, 18$ |
| $10$ | $0, 4, 8, 12, 16, 20$ |

Bunlar, $\mathcal{H}_l \cong V_{2l}$ olmak üzere, her biri bir kez bulunan $\mathcal{H}_d, |v|^2\mathcal{H}_{d-2}, \dots$ parçalarıdır.
:::

::: solution exr:sutw-lean
$(m + 2)t = (m + 1)t + t$ ve $mt = (m + 1)t - t$ yazarız. İki toplam formülünün toplamı $2\sin((m + 1)t)\cos t$'dir ve $\sin 2t = 2\sin t\cos t$'dir.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  have h1 : sin ((m + 2) * t) = sin ((m + 1) * t) * cos t + cos ((m + 1) * t) * sin t := by
    rw [← sin_add]
    ring_nf
  have h2 : sin (m * t) = sin ((m + 1) * t) * cos t - cos ((m + 1) * t) * sin t := by
    rw [← sin_sub]
    ring_nf
  rw [h1, h2, sin_two_mul]
  field_simp
  ring
```
:::
