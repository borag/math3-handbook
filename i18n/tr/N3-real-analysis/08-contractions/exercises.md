---
title: Alıştırmalar
source: content/N3-real-analysis/08-contractions/exercises.md
source_hash: "09c49c61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cmap-constants {level=1}
Hangi dönüşümlerin büzülme dönüşümü olduğuna karar verin. Her büzülme dönüşümü için bir büzülme sabiti verin ve sabit noktayı bulun.

1. $\mathbb{R}$ üzerindeki $f(x) = \tfrac12 \sin x + 1$ dönüşümü.
2. $[0, \infty)$ üzerindeki $f(x) = 1/(1 + x)$ dönüşümü ve aynı dönüşümün $[\tfrac12, 1]$ üzerindeki hâli.
3. $\mathbb{R}^2$ üzerinde maksimum normuyla $f(x, y) = (y/2, \, x/3 + 1)$ dönüşümü.
4. $[1, \infty)$ üzerindeki $f(x) = \sqrt{x}$ dönüşümü ve aynı dönüşümün $[0, 1]$ üzerindeki hâli.
:::

::: exercise exr:cmap-cosine {level=1}
$x_0 = 0$ ve $x_{n+1} = \cos x_n$ olsun, @fig:cmap-opening içindeki gibi.

1. $x_1, \dots, x_5$ değerlerini dört basamağa kadar bulun.
2. $L = \sin 1$ ile @eq:cmap-apriori eşitsizliğini kullanarak $|x_n - p| \le 10^{-6}$ olacak bir $n$ bulun.
3. Yinelemeyi durdurmak için @prop:cmap-a-posteriori içindeki sonsal sınırı kullanın. İki adım sayısını karşılaştırın.
:::

::: exercise exr:cmap-neumann-matrix {level=1}
$T$, satırları $(a, b)$ ve $(0, a)$ olan matris olsun. Burada $|a| < 1$ olsun.

1. $T^k$ matrisinin satırlarının $(a^k, \, k a^{k-1} b)$ ve $(0, a^k)$ olduğunu tümevarımla gösterin.
2. Neumann serisini toplayın ve toplamın $I - T$ matrisinin tersi olduğunu kontrol edin.
3. $a = \tfrac12$ ve $b = 4$ olsun. $\mathbb{R}^2$ üzerindeki maksimum normu için $\lVert T \rVert > 1$ olduğunu, buna karşın $\sum_k \lVert T^k \rVert < \infty$ olduğunu gösterin. @prop:cmap-neumann önermesinin hangi varsayımı burada sağlanıyor?
:::

::: exercise exr:cmap-jacobi-practice {level=1}
$4x + y + z = 6$, $x + 5y + 2z = 8$, $x + 2y + 6z = 9$ sistemini ele alın. Çözümü $(1, 1, 1)$'dir.

1. Maksimum normu için Jacobi yinelemesinin $L$ sabitini bulun.
2. $0$'dan başlayarak Jacobi yinelemesinin üç adımını yapın. Önsel sınırı, sonsal sınırı ve gerçek hatayı karşılaştırın.
3. $0$'dan başlayarak Gauss ve Seidel yönteminin üç adımını yapın. Burada her yeni koordinat sonraki denklemlerde hemen kullanılır.
4. $A$ satırlara göre kesin olarak köşegen baskın olsun ve Jacobi sabiti $L$ olsun. Gauss ve Seidel yönteminin bir adımının, maksimum normu için $L$ sabitiyle bir büzülme dönüşümü olduğunu gösterin.
:::

::: exercise exr:cmap-a-posteriori {level=2}
$f$, tam bir metrik uzayın $L$ sabitli bir büzülme dönüşümü olsun. Sabit noktası $p$, yinelemeleri $x_n$ olsun.

1. $d(x_n, p) \ge d(x_n, x_{n+1})/(1 + L)$ olduğunu gösterin.
2. $L \, d(x_{n-1}, x_n)/(1 - L)$ sonsal sınırının @eq:cmap-apriori içindeki önsel sınırı hiçbir zaman aşmadığını gösterin.
3. $0 < L < 1$ ve $x_0 = 1$ için $\mathbb{R}$ üzerinde $f(x) = Lx$ dönüşümünde $d(x_n, p)$ değerini ve iki sınırı bulun. Hangi sınırlar kesindir?
:::

::: exercise exr:cmap-volterra-sine {level=2}
$[0, b]$ üzerinde $f(t) = t - \int_0^t (t - s) f(s) \, ds$ Volterra denklemini ele alın.

1. $f_0 = 0$'dan başlayarak $f_1$, $f_2$ ve $f_3$ yinelemelerini bulun.
2. Çözümü yinelemelerden tahmin edin ve kontrol edin.
3. $f \in C^2[0, b]$ için denklemin, $f(0) = 0$ ve $f'(0) = 1$ ile $f'' = -f$ denklemine denk olduğunu gösterin.
:::

::: exercise exr:cmap-segment-square {level=2}
$S$, $(0, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçası olsun. $Q = [0, 1]^2$ birim kare olsun ve $V$, $Q$'nun dört köşesinin kümesi olsun. Öklid uzaklığını kullanın.

1. $d_H(S, Q)$, $d_H(S, V)$ ve $d_H(V, Q)$ değerlerini bulun.
2. $Q$'dan kendi sınırına olan Hausdorff uzaklığını bulun.
3. $d_H(A, B)$ değerinin, $A \subseteq B_\varepsilon$ ve $B \subseteq A_\varepsilon$ olacak şekildeki en küçük $\varepsilon \ge 0$ olduğunu gösterin.
:::

::: exercise exr:cmap-no-fixed-point {level=2}
$X = [1, \infty)$ üzerinde $f(x) = x + 1/x$ olsun.

1. $f$ dönüşümünün $X$'i kendi içine götürdüğünü ve $X$ içindeki her $x \ne y$ için $|f(x) - f(y)| < |x - y|$ olduğunu gösterin.
2. $f$ dönüşümünün sabit noktası olmadığını gösterin. @thm:cmap-banach teoreminin hangi varsayımı bozulur, @prop:cmap-edelstein önermesinin hangi varsayımı bozulur?
3. $x_0 = 1$'den başlayan yinelemeler için $x_n^2 \ge 2n$ olduğunu gösterin ve böylece $x_n \to \infty$ olduğunu çıkarın.
:::

::: exercise exr:cmap-grid-constant {level=2}
Bu alıştırma @alg:cmap-picard içindeki $q$ sabitini ispatlar. $K = 2L$ olsun, $t_i = a + ih$ olsun ve $\mathbb{R}^n$ noktalarından oluşan $v = (v_0, \dots, v_m)$ vektörleri için $\lVert v \rVert_K = \max_i e^{-K(t_i - a)} |v_i|$ olsun.

1. $e^{Ks}$ için yamuk kuralının tek bir $[t_{j-1}, t_j]$ hücresinde verdiği değerin, integralin $\tfrac12 Kh \coth(\tfrac12 Kh) = Lh \coth(Lh)$ katı olduğunu gösterin.
2. Adım 5, $y$'yi $z$'ye ve $y'$'yü $z'$'ye göndersin. $q = \tfrac12 Lh \coth(Lh)$ ile $\lVert z - z' \rVert_K \le q \lVert y - y' \rVert_K$ olduğunu gösterin.
3. $h \to 0$ iken $q \to \tfrac12$ olduğunu ve $Lh \le \tfrac12$ için $q < 0.55$ olduğunu gösterin.
:::

::: exercise exr:cmap-ode-dependence {level=2}
$P$ kompakt bir metrik uzay olsun ve $f \colon [a, b] \times \mathbb{R}^n \times P \to \mathbb{R}^n$ sürekli olsun. Her $t$, $y$, $z$ ve $\mu$ için $|f(t, y, \mu) - f(t, z, \mu)| \le L |y - z|$ olsun. $y_\mu$, $y' = f(t, y, \mu)$, $y(a) = y_0$ probleminin çözümü olsun.

1. Sabit bir $y \in C([a, b], \mathbb{R}^n)$ için, $\mu \mapsto \Phi_\mu y$ dönüşümünün maksimum normuna göre sürekli olduğunu gösterin. Burada $\Phi_\mu$, $f(\cdot, \cdot, \mu)$ için Picard operatörüdür.
2. @prop:cmap-parameter önermesini kullanarak $\mu \mapsto y_\mu$ dönüşümünün $P$'den $C([a, b], \mathbb{R}^n)$'ye sürekli olduğunu gösterin.
3. $P = [0, 1]$ ile $[0, 1]$ üzerinde $y' = \mu y$, $y(0) = 1$ için @thm:cmap-dependence teoreminin verilen biçimiyle uygulanamadığını gösterin. $|y_\mu(t) - y_\nu(t)|$ için doğrudan bir üst sınır bulun.
:::

::: exercise exr:cmap-ifs-compute {level=2 compute=true}
1. @alg:cmap-chaos-game ve @alg:cmap-set-iteration için programlar yazın ve ikisiyle de Sierpiński üçgenini ve eğrelti otunu çizin.
2. Sierpiński üçgeni için, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olacak şekilde, $2^k \times 2^k$ pikselli ızgaralarda küme yinelemesini çalıştırın. Sonucun piksellerini sayın; önce tam ızgaradan, sonra tek bir pikselden başlayın.
3. $98 \times 200$ pikselli bir ızgarada eğrelti otu için kaos oyununun noktalarını işaretleyin, sonra bu noktalardan başlayarak küme yinelemesini çalıştırın. Piksel sayılarını karşılaştırın.
:::

::: exercise exr:cmap-lean {level=2 lean=true}
Bu olguları Lean 4 ve Mathlib ile ifade edin. Mathlib, $K$ sabitli bir $f$ büzülme dönüşümü için `ContractingWith K f` yazar. Burada $K$'nin tipi `NNReal`'dir.

1. Boş olmayan tam bir metrik uzayın bir büzülme dönüşümünün bir sabit noktası vardır, `ContractingWith.fixedPoint f hf`, ve tek sabit nokta odur.
2. @eq:cmap-apriori içindeki önsel sınır.
3. $[0, 1]$'i kendi içine götüren ve değerleri $\cos x$ olan bir $g$ dönüşümü için `ContractingWith K g` ispatının var olduğunu varsayın ve $\cos p = p$ olacak şekilde $[0, 1]$ içinde tek bir $p$ bulunduğunu çıkarın.
4. Tam bir normlu halkada, $\lVert x \rVert < 1$ iken $(1 - x) \sum_k x^k = 1$ olur.
:::

::: lean exr:cmap-lean
:::

::: exercise exr:cmap-power-contraction {level=3}
$X$ boş olmayan tam bir metrik uzay olsun ve $f \colon X \to X$, bir $m \ge 1$ için $f^m$ bir büzülme dönüşümü olacak şekilde bir dönüşüm olsun.

1. $f$ dönüşümünün tek bir $p$ sabit noktası olduğunu gösterin. İpucu: $f$ dönüşümünün, $f^m$ dönüşümünün sabit noktasını $f^m$ dönüşümünün bir sabit noktasına götürdüğünü gösterin.
2. Her $x_0 \in X$ için $f^n(x_0) \to p$ olduğunu gösterin.
3. @thm:cmap-picard-lindelof teoremindeki Picard operatörü için $\lVert \Phi^m y - \Phi^m z \rVert_\infty \le \dfrac{(L(b - a))^m}{m!} \lVert y - z \rVert_\infty$ olduğunu gösterin. Ağırlıklı norm yerine maksimum normuyla teoremi çıkarın.
:::

::: exercise exr:cmap-attractor-points {level=3}
$F$, $L$ sabitli $f_1, \dots, f_m$ yinelenen fonksiyon sisteminin çekicisi olsun. Her $w = i_1 \cdots i_k$ kelimesi için $f_w = f_{i_1} \circ \cdots \circ f_{i_k}$ olsun ve $p_w$, $f_w$ dönüşümünün sabit noktası olsun.

1. $f_w$ dönüşümünün $L^k$ sabitli bir büzülme dönüşümü olduğunu ve $p_w \in F$ olduğunu gösterin.
2. $F$ kümesinin, uzunluğu $k$ olan kelimeler üzerinden $f_w(F)$ kümelerinin birleşimi olduğunu ve bunların her birinin çapının en çok $L^k \operatorname{diam} F$ olduğunu gösterin.
3. $F$ kümesinin $p_w$ noktaları kümesinin kapanışı olduğunu çıkarın.
4. $\mathbb{R}$ üzerinde $x/2$, $x/2 + \tfrac12$ sistemi için $p_w$ noktalarını bulun.
:::

::: exercise exr:cmap-cantor-ifs {level=3}
$\mathbb{R}$ üzerinde $f_1(x) = x/3$ ve $f_2(x) = x/3 + \tfrac23$ olsun ve $C$, aşamaları $C_n$ olan Cantor kümesi olsun.

1. @prop:cpt-cantor-digits içindeki üçlü tabanlı basamakları kullanarak $f_1(C) \cup f_2(C) = C$ olduğunu gösterin. $C$ kümesinin bu sistemin çekicisi olduğunu çıkarın.
2. $H^n([0, 1]) = C_n$ olduğunu gösterin ve @thm:cmap-hutchinson teoremini @ex:cmap-hausdorff-cantor ile karşılaştırın.
3. $x/4$, $x/4 + \tfrac34$ sisteminin çekicisini, noktalarının $4$ tabanındaki basamaklarıyla betimleyin ve @exr:cpt-box-dimension içindeki $D$ kümesiyle karşılaştırın.
:::

::: exercise exr:cmap-edelstein-iterates {level=3}
$X$, $f$ ve $p$, @prop:cmap-edelstein içindeki gibi olsun ve $x_n = f^n(x_0)$ olsun.

1. $d(x_n, p)$ dizisinin azaldığını gösterin ve limitine $r$ deyin.
2. Bir $x_{n_k}$ alt dizisi $q$'ya yakınsasın. $d(q, p) = r$ ve $d(f(q), p) = r$ olduğunu gösterin.
3. $r = 0$ olduğunu, dolayısıyla $x_n \to p$ olduğunu çıkarın.
4. $[0, 1]$ üzerinde $f = \sin$ için, hiçbir $L < 1$ sayısının $f$ dönüşümünün $[0, 1]$ üzerinde bir büzülme sabiti olmadığını gösterin.
:::

::: exercise exr:cmap-bielecki {level=4 source=bielecki1956}
$\Delta = \{ (t, s) : a \le s \le t \le b \}$ olmak üzere $k$, $\Delta \times \mathbb{R}$ üzerinde sürekli olsun ve $|k(t, s, u) - k(t, s, v)| \le L |u - v|$ olsun. $g \in C[a, b]$ olsun ve doğrusal olmayan Volterra denklemini ele alın:
$$ f(t) = g(t) + \int_a^t k(t, s, f(s)) \, ds . $$

1. Her $f \in C[a, b]$ için sağ taraf $Ff$ fonksiyonunun sürekli olduğunu gösterin.
2. $F$ dönüşümünün, $K = 2L$ ile $\lVert \cdot \rVert_K$ normu için $\tfrac12$ sabitli bir büzülme dönüşümü olduğunu gösterin. Denklemin $C[a, b]$ içinde tek bir çözümü olduğunu çıkarın.
3. Her $b > 0$ için $f(t) = t + \int_0^t e^{s - t} \arctan f(s) \, ds$ denkleminin $[0, b]$ üzerinde tek bir sürekli çözümü olduğunu gösterin.
4. $n = 1$ için @thm:cmap-picard-lindelof teoreminin madde 2'nin bir özel durumu olduğunu gösterin.
:::

::: exercise exr:cmap-self-similar {level=4 source=hutchinson1981}
$f_1, \dots, f_m$, $\mathbb{R}^n$'nin, oranları $(0, 1)$ aralığındaki $r_1, \dots, r_m$ sayıları olan benzerlik dönüşümleri olsun, yani $|f_i(x) - f_i(y)| = r_i |x - y|$ olsun.

1. $r_1^s + \cdots + r_m^s = 1$ olacak şekilde tek bir $s \ge 0$ sayısı olduğunu gösterin. Bu, sistemin benzerlik boyutudur.
2. Cantor kümesi için, Sierpiński üçgeni için, Koch eğrisinin oranı $\tfrac13$ olan dört dönüşümü için ve $\tfrac12$ ile $\tfrac14$ oranları için $s$ değerini bulun.
3. $F$, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan Sierpiński üçgeni olsun ve $N(s)$, $F$'yi örten ve kenarı $s$ olan karelerin en küçük sayısı olsun. $3^k/4 \le N(2^{-k}) \le 3^k$ olduğunu gösterin. $F$ kümesinin kutu sayma boyutunun benzerlik boyutuna eşit olduğunu çıkarın.
4. $\mathbb{R}$ üzerinde $x/2$, $x/2 + \tfrac14$, $x/2 + \tfrac12$ sisteminin benzerlik boyutunu ve çekicisini bulun. İki boyut burada neden farklıdır?
:::
