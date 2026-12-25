---
title: Çözümler
source: content/T8-diophantine-approximation/05-gelfond-schneider/solutions.md
source_hash: "c034a8c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dgsc-opening
1. Değerler, $k \in \mathbb{Z}$ olmak üzere $e^{2\pi ik\sqrt2}$ sayılarıdır. $k = 0$ için değer $1$'dir. $k \neq 0$ için değer @prop:dgsc-logarithms gereğince aşkındır.
2. Evet, çünkü $\sqrt3 \neq 0, 1$ cebirseldir ve $1/\sqrt3$ cebirsel ve irrasyoneldir. Ama $8^{\log_23} = 27$ olur. Burada üs aşkındır ve teorem uygulanamaz.
3. Evet. $i$ tabanı cebirseldir ve $0$ ya da $1$ değildir, $\sqrt[3]{2}$ ise cebirsel ve irrasyoneldir. Teorem bütün değerlerden söz eder.
:::

::: answer chk:dgsc-sizes
1. Eşlenikler $\pm\sqrt2/6$'dır, bu yüzden ev $\sqrt2/6 = 0.23570\ldots$ olur. $m\sqrt2/6$ sayısı $x^2 - m^2/18$ polinomunun bir köküdür. Demek ki $18$, $m^2$'yi bölmelidir ve böyle en küçük $m$, $6$'dır.
2. Burada $d = 2$, payda $1$ ve ev $(1 + \sqrt2)^{10} = 6725.99985\ldots$ olur. Sınır $1/\operatorname{house}(x)$ sayısıdır ve $x = (\sqrt2 - 1)^{10}$ ona eşittir. Eşitsizlik, derecesi iki olan bir tersinir elemanın küçük eşleniği için bir eşitliktir.
3. Çarpım $1$'dir ve paydası $1$'dir. $\sqrt2$ ve $\sqrt2/2$ sayılarının paydaları $1$ ve $2$'dir. Demek ki paydaların çarpımı $2$'dir. Yalnızca bölünebilme geçerlidir.
:::

::: answer chk:dgsc-siegel
1. $\lvert x\rvert_\infty \leq (3 \cdot 100)^{1/2} = 17.3\ldots$ olan, yani koordinatları mutlak değerce en çok $17$ olan bir çözüm vardır.
2. Çözüm, kutunun iki noktasının farkıdır. Birinci kutuda koordinatları en çok $B$'dir, ikincisinde ise yalnızca en çok $2B$'dir.
3. $S = \begin{pmatrix} 1 & \sqrt2 \\ 1 & -\sqrt2 \end{pmatrix}$ olur ve $S^{-1}$ matrisinin satırları $(\frac12, \frac12)$ ve $(\frac{1}{2\sqrt2}, -\frac{1}{2\sqrt2})$ olur. Mutlak değerlerin toplamları $1$ ve $\frac{1}{\sqrt2}$'dir. Demek ki $c_0 = 1$, $W = \sqrt2$ ve $c_K = 2\sqrt2$.
:::

::: answer chk:dgsc-real
1. Dereceler $2$, $1$ ve $0$'dır, bu yüzden $D = 3 + 2 + 1 = 6$. Katlılıkla sayıldığında en çok $5$ gerçek sıfır vardır.
2. @lem:dgsc-nonzero içinde. Sıfırların sayımı, gerçek $j\log\alpha$ üsleri olan gerçek fonksiyonlar ve gerçek $s + t\beta$ noktaları içindir.
3. O zaman $L = S^2$ ve $T_1S = S^2$ olur. $L/2$ kazancı ile $eT_1R\lvert\log\alpha\rvert$ maliyeti aynı $S^2$ mertebesindedir ve maliyetlerin sabitleri $\frac12$'den büyük olabilir.
:::

::: answer chk:dgsc-gelfond
1. $m = 6$, $q = 36$, $n = 108$. $mn = 648$ denklem ve $q^2 = 1296$ bilinmeyen vardır.
2. Katsayılar bir sayı cisminde olmalıdır ki bir payda ile çarpıp @cor:dgsc-siegel-number-field sonucunu kullanabilelim. $\lambda$ sayısı aşkındır.
3. $a + \frac b2$ üsleri $(1, 3)$ ve $(2, 1)$ için eşittir, $(2, 3)$ ve $(3, 1)$ için de eşittir. Değerler $\frac52$ ve $\frac72$'dir.
:::

::: answer chk:dgsc-proof
1. Üst sınırda. Orada $T$ fonksiyonunun tam fonksiyon olması için $m$ noktanın hepsi en az $r$ mertebeli sıfırlar olmalıdır.
2. $r^{-mr/2}$ çarpanı, $r$ ile birlikte büyüyen $mr/q$ uzaklığından gelir. Sabit bir çember üzerinde her bölüm bir sabitle sınırlıdır ve yalnızca $C^{-r}$ elde ederdik. Bu, $r!$'e karşı kazanmaz.
3. Alt sınırın üssü $0$, üst sınırın üssü $-\frac12$'dir. $d = 1$ için $\beta$ sayısı $\mathbb{Q}$'dadır ve bu, varsayımla dışlanmıştır.
:::

::: answer chk:dgsc-consequences
1. $\log_49 = \log3/\log2$, çarpanlara ayrılışın biricikliği gereğince irrasyoneldir, bu yüzden aşkındır. $\log_927 = \frac32$ aşkın değildir.
2. $\lambda = i\pi$ ve $\beta = -i\sqrt3$ alın. O zaman $\beta\lambda = \pi\sqrt3$ olur ve $\beta$ cebirseldir, rasyonel değildir.
3. Açılar $\frac\pi4$, $\frac\pi4$ ve $\frac\pi2$'dir. Bütün oranlar rasyoneldir.
:::

::: answer chk:dgsc-six
1. $\pi$ sayısı irrasyoneldir. $x = (1, \pi)$ ve $y = (\log2, \log3, \log5)$ alın. $2, 3, 5$ sayıları cebirseldir, bu yüzden öbür üç sayıdan en az biri cebirsel değildir.
2. $t$ irrasyonel ve $2^t$ bir tam sayı olduğundan $3^t$ ve $5^t$ sayılarından en az biri aşkındır. Teorem hangisi olduğunu söylemez.
3. Altı sayı $2, 4, 8, 3, 9, 27$'dir ve hepsi tam sayıdır. $y_j$ sayıları $\log2$'nin katlarıdır, bu yüzden $\mathbb{Q}$ üzerinde doğrusal bağımlıdır.
:::

## Alıştırmalar

::: solution exr:dgsc-i-to-i
$i$'nin logaritmaları, $k \in \mathbb{Z}$ olmak üzere $\lambda = i\pi(\frac12 + 2k)$ sayılarıdır. Demek ki $i^i$'nin değerleri $e^{i\lambda} = e^{-\pi(\frac12 + 2k)}$ sayılarıdır ve bunlar gerçektir. $k = 0$ için değer $0.20787\ldots$ olur. $i$ tabanı cebirseldir ve $0$ ya da $1$ değildir, $i$ üssü ise cebirseldir ve rasyonel değildir. Demek ki bütün değerler @thm:dgsc-main gereğince aşkındır.
:::

::: solution exr:dgsc-house-sum
$\sqrt2 + \sqrt3$ sayısının eşlenikleri, işaretlerin dört seçiminin hepsiyle $\pm\sqrt2 \pm \sqrt3$ sayılarıdır, bu yüzden ev $\sqrt2 + \sqrt3$'tür. İkinci sayı $1$'dir ve evi $1$'dir.

Eşitsizlik için $x = (x + y) + (-y)$ yazın. $-y$'nin eşlenikleri, $y$'nin eşleniklerinin ters işaretlileridir, bu yüzden $\operatorname{house}(-y) = \operatorname{house}(y)$. @lem:dgsc-sizes gereğince $\operatorname{house}(x) \leq \operatorname{house}(x + y) + \operatorname{house}(y)$.
:::

::: solution exr:dgsc-siegel-sharp
$A$ ve $A - 1$ sayıları aralarında asaldır. $Ax_1 = (A-1)x_2$ eşitliğinden $A$'nın $x_2$'yi böldüğü çıkar. $x_2 = 0$ ise $x_1 = 0$ olur. Demek ki $x \neq 0$ için $\lvert x_2\rvert \geq A$ olur. $(A - 1, A)$ çözümü için $\lvert x\rvert_\infty = A$'dır. Lemma, $N = 2$ ve $M = 1$ ile $2A$ sınırını verir. Demek ki bu denklemler için sınır $2$ çarpanı farkıyla doğrudur.
:::

::: solution exr:dgsc-tower
Pozitif tabanlar ve gerçek üsler için $(u^v)^w = u^{vw}$ olur. Demek ki sayı $\sqrt2^{\,2} = 2$'dir. Çelişki yoktur. $\sqrt2^{\sqrt2}$ tabanı aşkındır, bu yüzden teoremin varsayımı yanlıştır. Hesap, aşkın bir sayının irrasyonel cebirsel üslü bir kuvvetinin cebirsel olabileceğini gösterir.
:::

::: solution exr:dgsc-log-elementary
Pozitif tam sayılarla $\log3/\log2 = p/q$ ise $3^q = 2^p$ olur. Sol taraf tek, sağ taraf çifttir.

$p, q \geq 1$ aralarında asal olmak üzere $\log a/\log b = p/q$ olsun. O zaman $a^q = b^p$ olur. Her $\ell$ asalı için $u$ ve $v$, $\ell$'nin $a$ ve $b$'deki üsleri olsun. $qu = pv$ olur, bu yüzden $p$, $u$'yu böler ve $q$, $v$'yi böler; ayrıca $u/p = v/q$ olur. Dolayısıyla aynı $g \geq 2$ tam sayısıyla $a = g^p$ ve $b = g^q$ olur. Tersine, böyle sayılar $p/q$ verir. Demek ki oran, ancak ve ancak $a$ ve $b$ aynı tam sayının kuvvetleri ise rasyoneldir. Diğer bütün durumlarda @cor:dgsc-quotient gereğince aşkındır.
:::

::: solution exr:dgsc-two-logarithms
İkisi birden sıfır olmayan cebirsel $\beta_1, \beta_2$ sayılarıyla $\beta_1\lambda_1 + \beta_2\lambda_2 = 0$ olduğunu varsayalım. Her iki $\lambda_i$ de sıfırdan farklıdır, çünkü doğrusal bağımsızdırlar. Demek ki her iki $\beta_i$ de sıfırdan farklıdır ve $\lambda_1/\lambda_2 = -\beta_2/\beta_1$ cebirseldir. @cor:dgsc-quotient gereğince bu sayı rasyoneldir. O zaman $\lambda_1$ ve $\lambda_2$, $\mathbb{Q}$ üzerinde doğrusal bağımlıdır; bu bir çelişkidir.

Karşıt için, $e^\lambda$ cebirsel olmak üzere $\lambda \neq 0$ olsun ve $\beta$ cebirsel ve irrasyonel olsun. $e^{\beta\lambda}$'nın cebirsel olduğunu varsayalım. $\lambda_1 = \beta\lambda$ ve $\lambda_2 = \lambda$ logaritmaları $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, çünkü $\beta \notin \mathbb{Q}$. Ama $\lambda_1 - \beta\lambda_2 = 0$, cebirsel katsayılı bir bağıntıdır. Bu, önermeyle çelişir. Demek ki @prop:dgsc-logarithms içindeki logaritmalı biçim doğrudur ve bu, teoreme denktir.
:::

::: solution exr:dgsc-integer-triangle
$\theta = \pi p/q$ ve $\zeta = e^{i\theta}$ olsun. O zaman $\zeta^{2q} = 1$ olur, bu yüzden $\zeta$ ve $\zeta^{-1}$ cebirsel tam sayılardır ve $2\cos\theta = \zeta + \zeta^{-1}$ bir cebirsel tam sayıdır. Kosinüs teoremi gereğince bu sayı rasyoneldir. Demek ki bir rasyonel tam sayıdır (@prop:nfld-fractions). $0 < \theta < \pi$ olduğundan $-2 < 2\cos\theta < 2$ olur. Demek ki $\cos\theta$; $\frac12$, $0$ ya da $-\frac12$'dir ve açı $60$, $90$ ya da $120$ derecedir. Üçü de ortaya çıkar: kenarları $1, 1, 1$, sonra $3, 4, 5$ ve $9 + 25 - 49 = -15 = 2 \cdot 3 \cdot 5 \cdot (-\frac12)$ ile $3, 5, 7$ olan üçgenlerde.
:::

::: solution exr:dgsc-three-terms
Fonksiyonun üç sabit polinomu vardır, bu yüzden @lem:dgsc-real-zeros içinde $D = 3$ olur. Katlılıkla sayıldığında en çok iki gerçek sıfır vardır. $x = 0$'da değer $1 - 2 + 1 = 0$, $x = 1$'de değer $3 - 4 + 1 = 0$ olur. Demek ki sıfırlar $0$ ve $1$'dir ve her ikisi de basittir.

$x + 1 - 2^x$ için polinomlar $x + 1$ ve $-1$'dir. Demek ki $D = 2 + 1 = 3$ olur ve en çok iki sıfır vardır. Yine $0$ ve $1$ sıfırlardır.
:::

::: solution exr:dgsc-siegel-minkowski
Bilinmeyenleri, $D$ son $M$ sütuna ait olacak şekilde yeniden numaralandırın. $c = \lvert D\rvert^{1/(N-M)} \geq 1$ koyun. $x_1, \dots, x_{N-M}$ ve $1 \leq i \leq M$ için $\sum_ja_{ij}x_j$ olmak üzere $N$ doğrusal formu ele alın. Matris, $\det B = D$ olmak üzere $\begin{pmatrix} I & 0 \\ * & B \end{pmatrix}$ blok biçimindedir, bu yüzden determinantı $D$'dir. $c, \dots, c, 1, \dots, 1$ sınırlarının çarpımı $c^{N-M} = \lvert D\rvert$ olur. @prop:geon-linear-forms gereğince öyle bir $x \in \mathbb{Z}^N$, $x \neq 0$ vardır ki $j \leq N - M$ için $\lvert x_j\rvert \leq c$ ve bütün $i$ için $\lvert\sum_ja_{ij}x_j\rvert < 1$ olur. Son sayılar tam sayıdır, bu yüzden sıfırdırlar. Dolayısıyla $x$ bir çözümdür.

Geriye son $M$ koordinatı kestirmek kalır. Cramer kuralı bunların her birini $\sum_{j \leq N-M}e_jx_j$ olarak verir; burada $e_j$, işaret farkıyla, paydası $D$ olan iki minörün oranıdır. $D$ minörünün mutlak değeri en büyüktür, bu yüzden $\lvert e_j\rvert \leq 1$. Demek ki bu koordinatlar mutlak değerce en çok $(N - M)c$'dir.

Determinant formülü gereğince $\lvert D\rvert \leq M!A^M$ olur. Demek ki sınırda $A$'nın üssü, @lem:dgsc-siegel içindekiyle aynı $M/(N - M)$ üssüdür.
:::

::: solution exr:dgsc-gaussian
$u_j, v_j$ tam sayılar olmak üzere $x_j = u_j + iv_j$ ve $a_{ij} = r_{ij} + is_{ij}$ yazın. $i$ numaralı denklem şu iki denkleme denktir:
$$ \sum_j(r_{ij}u_j - s_{ij}v_j) = 0, \qquad \sum_j(s_{ij}u_j + r_{ij}v_j) = 0 . $$
Bunlar $2N$ bilinmeyenli $2M$ denklemdir. Katsayılar mutlak değerce en çok $A$'dır. @lem:dgsc-siegel, $\lvert u_j\rvert, \lvert v_j\rvert \leq (2NA)^{2M/(2N-2M)}$ olan sıfırdan farklı bir çözüm verir. Dolayısıyla $\lvert x_j\rvert = \sqrt{u_j^2 + v_j^2} \leq \sqrt2(2NA)^{M/(N-M)}$.
:::

::: solution exr:dgsc-ramanujan
$\lambda = i\pi$ ve $\beta = -i\sqrt{163}$ alın. O zaman $e^\lambda = -1$ ve $\beta\lambda = \pi\sqrt{163}$ olur. $\beta$ sayısı cebirseldir ve rasyonel değildir. @prop:dgsc-logarithms gereğince $e^{\pi\sqrt{163}}$ sayısı aşkındır.

$262537412640768744$ tam sayısına uzaklığı yaklaşık $7.5 \cdot 10^{-13}$'tür. Hesabın ispatlanmış bir hata sınırı varsa bu, sayının bir tam sayı olmadığını gösterir. Büyük paydalı bir kesri ya da daha yüksek dereceli bir cebirsel sayıyı dışlamaz. Böyle sayılar yoğundur, bu yüzden sonlu sayıda basamak onları dışlayamaz. (Küçük uzaklığın karmaşık çarpım teorisinde bir nedeni vardır ve bu, bu cildin dışındaki yöntemleri gerektirir.)
:::

::: solution exr:dgsc-beta-rational
@prop:dgsc-real-case içinde ilk yanlış adım baştadır. $s + \frac t2$ noktaları $S \geq 3$ için birbirinden farklı değildir; örneğin $0 + \frac22 = 1 + \frac02$. Demek ki determinantın iki sütunu eşittir, $\Delta = 0$ olur ve Liouville eşitsizliği uygulanamaz. $S = 2$ için dört nokta hâlâ birbirinden farklıdır, ama ispat büyük $S$ gerektirir.

@thm:dgsc-main teoreminin ispatında $R$ fonksiyonu vardır. Ama $a + \frac b2$ üsleri birbirinden farklı değildir, bu yüzden @lem:dgsc-first-order yanlıştır. Örneğin diğer bütün katsayılar $0$ olmak üzere $\eta_{13} = 1$ ve $\eta_{21} = -1$, $R = 0$ verir. O zaman ne bir $r$ mertebesi ne de bir $\rho \neq 0$ sayısı vardır.
:::

::: solution exr:dgsc-rational-power
$u = \sqrt2$ ve $v = 2\log_23$ alın. O zaman $u^v = 2^{\log_23} = 3$ olur. $\sqrt2$ sayısı irrasyoneldir ve $\log_23 = \log3/\log2$, @exr:dgsc-log-elementary gereğince irrasyoneldir. Demek ki $v$ irrasyoneldir.

$u$ ve $v$'nin ikisi birden cebirsel olsaydı, $u \neq 0, 1$ olurdu ve $v$ irrasyoneldir. Demek ki $u^v$, @thm:dgsc-main gereğince aşkın olurdu. Dolayısıyla $u$ ve $v$'nin ikisi birden cebirsel olamaz.
:::

::: solution exr:dgsc-integer-power
$2^t > 0$ olduğundan çözümler, $N \geq 1$ tam sayıları için $t = \log_2N$ sayılarıdır. $q \geq 1$ olmak üzere en sade biçimde $t = p/q$ ise $N^q = 2^p$ olur. Demek ki $N = 2^j$, $jq = p$ olmak üzere ikinin bir kuvvetidir ve o zaman $t = j$ bir tam sayıdır. $N$ ikinin bir kuvveti değilse $t$ irrasyoneldir. İki logaritmanın oranıdır, bu yüzden @cor:dgsc-quotient gereğince aşkındır. Hem cebirsel hem irrasyonel olan hiçbir $t$ yoktur.
:::

::: hint exr:dgsc-derivatives
Birinci madde için $f(z) = \sum_na_nz^n$ fonksiyonunun satırını, satıra bağlı olmayan $v_n$ vektörleriyle $\sum_na_nz^nv_n$ biçiminde yazın.
:::

::: solution exr:dgsc-derivatives
(1) $f_\nu(z) = \sum_na_{\nu n}z^n$ olsun. O zaman şu olur:
$$ z^kf_\nu^{(k)}(z\xi_\mu) = \sum_{n \geq k}a_{\nu n}\,n(n-1)\cdots(n-k+1)\,\xi_\mu^{n-k}z^n . $$
Demek ki $\nu$ numaralı satır $\sum_na_{\nu n}z^nv_n$'dir. $v_n$ vektörünün elemanları $n(n-1)\cdots(n-k+1)\xi_\mu^{n-k}$ sayılarıdır ($k > n$ için sıfır) ve vektör $\nu$'ye bağlı değildir. Satırlardaki doğrusallık gereğince $\Psi$ içinde $z^m$'nin katsayısı, $n_1 + \dots + n_L = m$ olan $a_{1n_1} \cdots a_{Ln_L}\det(v_{n_1}, \dots, v_{n_L})$ sayılarının bir toplamıdır. $n_\nu$'lerden ikisi eşitse determinant sıfırdır. Aksi hâlde $m \geq L(L-1)/2$ olur. Ayrıca $\Psi(1) = \Delta$'dır, bu yüzden @cor:cif-maximum-boundary, $\Delta$'yı önceki gibi sınırlar.

(2) $\Delta = 0$ ise katsayılarının hepsi birden sıfır olmayan bir $F = \sum c_{ij}x^i\alpha^{jx}$ bileşimi için, bütün $\mu$ ve bütün $k < K$ için $F^{(k)}(\xi_\mu) = 0$ olur. Demek ki $F$'nin katlılıkla sayıldığında en az $nK = L$ gerçek sıfırı vardır. @lem:dgsc-real-zeros gereğince en çok $T_0T_1 - 1 = L - 1$ sıfırı vardır.

(3) $T_0 = 1$ için fonksiyonlar $\alpha^{jx}$'tir ve $k$ mertebeli türev $j^k(\log\alpha)^k\alpha^{jx}$'tir. $(\log\alpha)^k$ çarpanı bütün sütunda aynıdır, bu yüzden onu dışarı alabiliriz. Kalan $j^k\alpha^{jx}$ kısmı, $\alpha^\beta$ cebirselse $x = s + t\beta$'da cebirseldir. $T_0 \geq 2$ ve $k \geq 1$ için $i = 1$'e karşılık gelen eleman $j^k(\log\alpha)^kx\alpha^{jx} + kj^{k-1}(\log\alpha)^{k-1}\alpha^{jx}$'tir. $j \geq 1$ için bunda $\log\alpha$'nın iki farklı kuvveti vardır. $(\log\alpha)^k$ ile bölündükten sonra aşkın $1/\log\alpha$ sayısı kalır. Demek ki yalnızca $T_0 = 1$ işe yarar. $T_0 = 1$ ile, Gelfond'un fonksiyonundaki gibi iki üs kullanılır.
:::

::: hint exr:dgsc-six-proof
$q = 4n^3$ ve $N = 2n^2$ alın ve $F$, $1 \leq k_1, k_2, k_3 \leq N$ olan noktalarda sıfır olsun. $M$, $F$'nin $1 \leq k_i \leq M$ olan bütün noktalarda sıfır olduğu en büyük tam sayı olsun. $\max k_i = M + 1$ olan sıfırdan farklı bir değere bakın. $Y = \lvert y_1\rvert + \lvert y_2\rvert + \lvert y_3\rvert$ olmak üzere, yarıçapı $8YM$ olan bir çember üzerinde maksimum ilkesi bir $2^{-M^3}$ çarpanı verir.
:::

::: solution exr:dgsc-six-proof
Altı $e^{x_iy_j}$ sayısının, derecesi $d$ olan bir $K \subset \mathbb{C}$ sayı cisminde olduğunu varsayalım. $C_1, C_2, \dots$ harfleri, yalnızca $x_i$'lere, $y_j$'lere ve $K$'ye bağlı olan, en az $1$ olan sabitlerdir. $k = (k_1, k_2, k_3)$ için $z_k = k_1y_1 + k_2y_2 + k_3y_3$ olsun. Bu noktalar, birbirinden farklı $k$ tam sayı vektörleri için birbirinden farklıdır.

*Yardımcı fonksiyon.* $n \geq 1$ için $q = 4n^3$ ve $N = 2n^2$ olsun. O zaman $q^2 = 16n^6 = 2N^3$ olur. Hepsi birden sıfır olmayan öyle $p_{ab} \in \mathcal{O}_K$, $0 \leq a, b < q$ arıyoruz ki $F(z) = \sum p_{ab}e^{(ax_1 + bx_2)z}$, $1 \leq k_i \leq N$ olan bütün $z_k$'lerde sıfır olsun. Şu eşitlik vardır:
$$ F(z_k) = \sum_{a,b}p_{ab}\prod_{j=1}^3(e^{x_1y_j})^{ak_j}(e^{x_2y_j})^{bk_j} . $$
Bunlar $2N^3$ bilinmeyenli $N^3$ denklemdir. $c \geq 1$ altı sayının bir ortak paydası ise $c^{6qN}$ katsayıları cebirsel tam sayılar yapar ve bunların evi en çok $C_1^{qN}$ olur. @cor:dgsc-siegel-number-field gereğince, $1$ üssüyle, $\operatorname{house}(p_{ab}) \leq C_2^{qN}$ olan bir çözüm vardır.

*Fonksiyon özdeş olarak sıfır değildir.* $ax_1 + bx_2$ sayıları birbirinden farklıdır, çünkü $x_1$ ve $x_2$ doğrusal bağımsızdır. $F = 0$ ise $0$'daki bütün türevler sıfırdır ve @lem:dgsc-first-order lemmasının akıl yürütmesi bütün $p_{ab}$'lerin sıfır olduğunu gösterir.

*Sıfır olmayan ilk değer.* $n$'yi sabit tutalım. Bütün $k_i \geq 1$ olan en az bir $k$ için $F(z_k) \neq 0$ olduğunu iddia ediyoruz. Böyle olmadığını varsayalım. $w \in \mathbb{C}$ olsun ve $M$, $Y = \sum\lvert y_j\rvert$ olmak üzere $YM \geq \lvert w\rvert$ olan bir tam sayı olsun. Çarpım $1 \leq k_i \leq M$ üzerinden olmak üzere $F(z)\prod_k\frac{w - z_k}{z - z_k}$ fonksiyonu tam fonksiyondur ve $w$'deki değeri $F(w)$'dir. $\lvert z\rvert = 5YM$ üzerinde $M^3$ bölümün her biri mutlak değerce en çok $\frac{2YM}{4YM} = \frac12$'dir. ($w$, $z_k$'lerden biriyse zaten $F(w) = 0$ olur.) Demek ki $F$'ye bağlı olan ama $M$'ye bağlı olmayan bir $B$ sayısıyla $\lvert F(w)\rvert \leq 2^{-M^3}\max_{\lvert z\rvert = 5YM}\lvert F(z)\rvert \leq 2^{-M^3}B^M$ olur. $M \to \infty$ için her $w$ için $F(w) = 0$ elde ederiz; bu bir çelişkidir.

Demek ki $1 \leq k_i \leq M$ olan bütün $k$'ler için $F(z_k) = 0$ olacak şekilde en büyük bir $M \geq N$ vardır. $\max k_i' = M + 1$, bütün $k_i' \geq 1$ ve $\xi = F(z_{k'}) \neq 0$ olan bir $k'$ vardır.

*Küçük.* $\lvert z_{k'}\rvert \leq Y(M+1) \leq 2YM$ olur. $\lvert z\rvert = 8YM$ çemberi üzerinde $\frac{z_{k'} - z_k}{z - z_k}$ bölümleri en çok $\frac{3YM}{7YM} < \frac12$'dir. Demek ki şu olur:
$$ \lvert\xi\rvert \leq 2^{-M^3}\max_{\lvert z\rvert = 8YM}\lvert F(z)\rvert \leq 2^{-M^3} \cdot q^2C_2^{qN}e^{8YMq(\lvert x_1\rvert + \lvert x_2\rvert)} \leq 2^{-M^3}C_3^{qM} . $$

*Büyük.* $c^{6q(M+1)}\xi$ sayısı bir cebirsel tam sayıdır ve $\operatorname{house}(\xi) \leq q^2C_2^{qN}C_4^{q(M+1)} \leq C_5^{qM}$ olur. @lem:dgsc-liouville gereğince $\lvert\xi\rvert \geq C_6^{-qM}$.

*Çelişki.* $2^{M^3} \leq (C_3C_6)^{qM}$ elde ederiz. $q^2 = 2N^3 \leq 2M^3$ olduğundan $qM \leq \sqrt2M^{5/2}$ olur. Demek ki $M^{1/2} \leq \sqrt2\log(C_3C_6)/\log2$. Ama $M \geq N = 2n^2$'dir ve $n$ keyfîydi. Bu, büyük $n$ için bir çelişkidir.
:::

::: hint exr:dgsc-lower-bound
$\theta = \log2/\log3$ olsun. $(s + t\theta)^i3^{js}2^{jt}$ ve $(s + t\beta)^i3^{js}2^{jt}$ sayılarının determinantlarını karşılaştırın. Birincisi $x^i3^{jx}$ fonksiyonları için bir interpolasyon determinantıdır, ikincisi ise $\mathbb{Q}(\beta)$'dadır. Noktaların seçimi için, sıfırdan farklı hiçbir $\sum c_{ij}X^iY^j$ polinomunun büyük bir kutunun bütün $(s + t\beta, 3^s2^t)$ noktalarında sıfır olmadığını gösterin.
:::

::: solution exr:dgsc-lower-bound
$\theta = \log2/\log3$, $\varepsilon = \lvert\beta - \theta\rvert$ ve $h = \log H > 1$ olsun. $\varepsilon \geq 1$ ise gösterilecek bir şey yoktur. Bu yüzden $\varepsilon < 1$ olsun; o zaman $\lvert\beta\rvert < 2$ olur. $C_1, C_2, \dots$ harfleri, yalnızca $d$'ye bağlı olan, en az $1$ olan sabitlerdir. $\kappa \geq 2$, sonda $d$'nin bir fonksiyonu olarak seçilecek bir tam sayı olsun ve şunları alalım:
$$ g = \lceil h\rceil, \quad T_0 = \kappa^3g, \quad T_1 = \kappa g, \quad L = T_0T_1 = \kappa^4g^2, \quad S_1 = \kappa g, \quad S_2 = \kappa^2g, \quad S = 2\kappa^2g . $$

*Adım 1: sıfır olmayan bir determinant.* $0 \leq s, t < S$ için, $0 \leq i < T_0$ ve $0 \leq j < T_1$ olmak üzere $L$ tane $(s + t\beta)^i3^{js}2^{jt}$ sayısından oluşan sütunu ele alın. Bu sütunların $L$ boyutlu uzayı gerdiğini iddia ediyoruz. Germiyorlarsa, $\deg P_j < T_0$ ve $j < T_1$ olan ve bütün $(s + t\beta, 3^s2^t)$ noktalarında sıfır olan bir $P(X, Y) = \sum_jP_j(X)Y^j \neq 0$ polinomu vardır.

$J$, $P_j \neq 0$ olan $j$'lerin kümesi olsun. $0 \leq s, t < S_1$ olan $3^s2^t$ sayıları birbirinden farklıdır ve bunlardan $S_1^2 \geq T_1 \geq \lvert J\rvert$ tane vardır. $\lvert J\rvert$ tane $(s_\nu, t_\nu)$ ikilisi seçin ve $x_\nu = s_\nu + t_\nu\beta$ ile $y_\nu = 3^{s_\nu}2^{t_\nu}$ koyun. Şu polinomu ele alın:
$$ A(X) = \det\bigl(P_j(X + x_\nu)y_\nu^j\bigr)_{\nu,\,j \in J} . $$
Derecesi en çok $\lvert J\rvert(T_0 - 1) < L$'dir. Olabilecek en yüksek kuvvetin katsayısı, $P_j$'lerin baş katsayılarının çarpımı ile $\det(y_\nu^j)$'nin çarpımıdır. Bu determinant sıfır değildir. Sıfır olsaydı, katsayılarının hepsi birden sıfır olmayan bir $\sum_{j \in J}c_je^{jx}$ fonksiyonunun birbirinden farklı $\lvert J\rvert$ tane gerçek $\log y_\nu$ sıfırı olurdu; bu, @lem:dgsc-real-zeros ile çelişir. Demek ki $A \neq 0$.

Şimdi $0 \leq s', t' < S_2$ olan $s', t'$ alın. $s_\nu + s' < S$ ve $t_\nu + t' < S$ olur. Demek ki $x' = s' + t'\beta$ ve $y' = 3^{s'}2^{t'}$ için, bütün $\nu$'ler için $\sum_{j \in J}P_j(x' + x_\nu)y_\nu^jy'^j = 0$ elde ederiz. $y'^j$ sayıları sıfır değildir, bu yüzden matrisin sütunları doğrusal bağımlıdır ve $A(x') = 0$ olur. $S_2^2 = L$ tane $x'$ sayısı birbirinden farklıdır, çünkü $\beta$ irrasyoneldir. Demek ki $A$'nın sıfırları derecesinden fazladır; bu bir çelişkidir.

Dolayısıyla $(s + t\beta)^i3^{js}2^{jt}$ sayılarının $\Delta_\beta$ determinantının sıfır olmadığı $L$ tane $(s, t)$ ikilisi vardır. $\Delta_\theta$, aynı ikililer için $\beta$ yerine $\theta$ ile oluşturulan determinant olsun.

*Adım 2: $\Delta_\beta$ çok küçük değildir.* $a \leq H$ minimal polinomun baş katsayısı olsun. O zaman $a\beta$ bir cebirsel tam sayıdır, bu yüzden $a^{LT_0}\Delta_\beta$ da öyledir. Polinomun bir kökünün mutlak değeri en çok $1 + H$'dir. Demek ki $s + t\beta$'nın her eşleniği mutlak değerce en çok $S(2 + H) \leq 2SH$'dir ve $\operatorname{house}(\Delta_\beta) \leq L^L(2SH)^{T_0L}6^{T_1SL}$ olur. $E_1 = T_0(h + \log S) + T_1S + \log L$ ile @lem:dgsc-liouville şunu verir:
$$ \log\lvert\Delta_\beta\rvert \geq -C_1LE_1 . $$

*Adım 3: $\Delta_\theta$ küçüktür.* $3^\theta = 2$ olur, bu yüzden $3^{js}2^{jt} = 3^{j(s + t\theta)}$. Demek ki $\Delta_\theta$, $x^i3^{jx}$ fonksiyonlarının, mutlak değerce en çok $2S$ olan $s + t\theta$ noktalarındaki interpolasyon determinantıdır. @lem:dgsc-small, $E = e$ ve $R = 2S$ ile şunu verir:
$$ \log\lvert\Delta_\theta\rvert \leq -\frac{L(L-1)}{2} + C_2LE_1 . $$

*Adım 4: fark.* $\lvert s + t\beta\rvert \leq 3S$ ve $\lvert s + t\theta\rvert \leq 3S$ olur. Demek ki aynı yerdeki iki eleman arasındaki fark en çok $\varepsilon ST_0(3S)^{T_0-1}6^{T_1S} \leq \varepsilon T_0(3S)^{T_0}6^{T_1S}$'dir. $L$ elemanlı iki çarpımın farkında çarpanları birbiri ardınca değiştiririz. $L!$ çarpım vardır, bu yüzden şu olur:
$$ \lvert\Delta_\beta - \Delta_\theta\rvert \leq \varepsilon \cdot L! \cdot L \cdot T_0\bigl((3S)^{T_0}6^{T_1S}\bigr)^L \leq \varepsilon e^{C_3LE_1} . $$

*Adım 5: $\kappa$'nın seçimi.* $h \leq g$, $T_0h/L \leq 1/\kappa$ ve $T_1S/L = 2/\kappa$ olur. Ayrıca $T_0\log S/L = \log(2\kappa^2g)/(\kappa g)$ ve $\log L/L$, büyük $\kappa$ için, $g \geq 1$'e göre düzgün olarak küçüktür. Demek ki yalnızca $d$'ye bağlı olan uygun bir $\kappa$ için $(C_1 + C_2 + C_3)E_1 \leq L/16$ ve $L \geq 16$ olur. O zaman şu olur:
$$ \lvert\Delta_\beta\rvert \geq e^{-L^2/16}, \qquad \lvert\Delta_\theta\rvert \leq e^{-L^2/2 + L/2 + L^2/16} \leq e^{-L^2/4} \leq \tfrac12e^{-L^2/16} . $$
Demek ki $\varepsilon e^{L^2/16} \geq \lvert\Delta_\beta - \Delta_\theta\rvert \geq \frac12e^{-L^2/16}$ ve $\varepsilon \geq \frac12e^{-L^2/8} \geq e^{-L^2}$ olur. Burada $L^2 = \kappa^8g^4 \leq \kappa^8(2h)^4$'tür. Demek ki $\varepsilon \geq \exp(-16\kappa^8(\log H)^4)$.

Bütün sabitler hesaplanabilir, bu yüzden sınır efektiftir. Daha iyi olan $H^{-C}$ sınırında $4$ yerine $1$ üssü vardır. Bu, Baker'ın cebirsel katsayılar için bir teoreminin özel bir durumudur [@baker1975b, Bölüm 3]. Bölüm 6 teoremi tam sayı katsayılar için ifade eder.
:::

::: solution exr:dgsc-lean
Denklemi tek satırlı bir matris olarak yazarız ve Mathlib'in lemmasını $m = 1$ ile kullanırız.

```lean
import Mathlib.NumberTheory.SiegelsLemma

open Matrix
open scoped Matrix.Norms.Elementwise

example {n : ℕ} (hn : 2 ≤ n) (a : Fin n → ℤ) :
    ∃ x : Fin n → ℤ, x ≠ 0 ∧ ∑ j, a j * x j = 0 ∧
      ‖x‖ ≤ (n * max 1 ‖a‖) ^ ((1 : ℝ) / (n - 1)) := by
  have hA : ‖replicateRow (Fin 1) a‖ = ‖a‖ := norm_replicateRow a
  obtain ⟨x, hx, h0, hb⟩ :=
    Int.Matrix.exists_ne_zero_int_vec_norm_le (replicateRow (Fin 1) a)
      (by rw [Fintype.card_fin, Fintype.card_fin]; omega) (by rw [Fintype.card_fin]; omega)
  refine ⟨x, hx, congrFun h0 0, ?_⟩
  rw [hA, Fintype.card_fin, Fintype.card_fin, Nat.cast_one] at hb
  exact hb
```

`hA` satırı, tek satırlı bir matrisin normunun o satırın normu olduğunu söyler. Mathlib'in lemması, bilinmeyenlerden daha az denklem ve en az bir denklem ister; `omega` her ikisini de ispatlar.
:::
