---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/11-noncompact-groups/solutions.md
source_hash: "6b766cf0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ncss-opening
1. Birinci sütun olan $(0, 1)$'in uzunluğu $1$'dir. Demek ki $k = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, $a = 1$ ve $n = k^{-1}g = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$'dir.
2. $g = \operatorname{diag}(2, \frac12)\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dır, dolayısıyla $k_1 = 1$, $D = \operatorname{diag}(2, \frac12)$'dir ve $k_2$, $90^\circ$ açılı dönmedir.
3. $i$'yi $e^{2t}i$'ye götürür. Uzaklık $\int dy/y = 2|t|$'dir.
:::

::: answer chk:ncss-involution
1. @lem:ncss-brackets gereğince $\theta$, $\mathfrak{su}(2)$ üzerinde $1$'dir. Demek ki $\mathfrak{k} = \mathfrak{su}(2) \oplus \mathfrak{so}(2)$'dir ve $\mathfrak{p}$, ikinci çarpandaki, izi $0$ olan simetrik matrislerin uzayıdır.
2. $D^2 = 1$ olduğundan karesi $1$ olan bir otomorfizmadır. $X = \operatorname{diag}(x, -x)$ matrisleri üzerinde $1$'dir ve orada $-\kappa(X, X) = -8x^2 < 0$'dır. Demek ki $\kappa_\theta$ pozitif tanımlı değildir.
:::

::: answer chk:ncss-cartan
1. $g^Tg = \operatorname{diag}(\frac14, 4)$'tür. Demek ki $\exp X = \operatorname{diag}(\frac12, 2)$, $X = \operatorname{diag}(-\log2, \log2)$ ve $k = g\exp(-X) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dır.
2. $K = G$, $\mathfrak{p} = 0$ demektir, dolayısıyla $\theta = 1$'dir. Bunlar, $\mathfrak{g}$ Lie cebiri kompakt olan gruplardır.
3. Kompakttır, dolayısıyla $SO(2)$'nin sonlu bir alt grubuna eşleniktir (@thm:ncss-maximal-compact). Düzlemin dönmelerinden oluşan sonlu bir grubu, içindeki en küçük pozitif dönme üretir.
:::

::: answer chk:ncss-restricted
1. $SL(2, \mathbb{R})$: $\mathfrak{a} = \{\operatorname{diag}(t, -t)\}$, $W = \{\pm1\}$ ve $\rho = t$, yani $2t$ kökünün yarısıdır. $SL(3, \mathbb{R})$: $\mathfrak{a}$, izi $0$ olan köşegen matrislerin uzayıdır, $W$, üç elemanın permütasyonlarının grubudur ve $\rho = \frac12((t_1 - t_2) + (t_2 - t_3) + (t_1 - t_3)) = t_1 - t_3$'tür.
2. Evet: $\mathfrak{so}(1, 6)$'nın, katlılığı $6 - 1 = 5$ olan bir tek pozitif kökü vardır (@ex:ncss-lorentz).
:::

::: answer chk:ncss-iwasawa
1. $SL(n, \mathbb{C})$ için: $K = SU(n)$'dir, $A$, determinantı $1$ olan pozitif köşegen matrislerden, $N$, köşegeninde birler olan karmaşık üst üçgen matrislerden oluşur. Kompakt bir grup için $K = G$'dir ve $A$ ile $N$ aşikârdır.
2. Birinci sütun $(1, 1)$'dir. Demek ki $k = \frac{1}{\sqrt2}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$, $a = \operatorname{diag}(\sqrt2, \frac{1}{\sqrt2})$ ve $n = \begin{pmatrix} 1 & \frac12 \\ 0 & 1 \end{pmatrix}$'dir.
:::

::: answer chk:ncss-haar
1. $2t$ kökünün katlılığı $2$'dir, dolayısıyla $H = \operatorname{diag}(t, -t)$ için $2\rho(H) = 4t$'dir. Yoğunluklar $e^{4t}$ ve $\sinh^2(2t)$'dir.
2. O zaman $\mathfrak{a}^+ = \{0\}$'dır ve çarpım boştur. Formül, $\int_G f$'nin bir sabit çarpı $\int_K\int_K f(k_1k_2)\,dk_1\,dk_2$ olduğunu söyler. Bu doğrudur, çünkü içteki integral $k_2$'ye bağlı değildir.
3. $Z(G)$ sonsuzsa $K$ kompakt değildir ve ölçüsü sonsuzdur. $(k_1, H, k_2) \mapsto k_1\exp(H)k_2$ dönüşümü, $M \supseteq Z(G)$'nin yörüngeleri boyunca aynı değeri alır. Demek ki sağ taraf her noktayı sonsuz kez sayar ve hemen hemen her yerde $0$'a eşit olanlar dışındaki her $f \ge 0$ için $\infty$'dur.
:::

::: answer chk:ncss-bruhat
1. $w = 1$ için bu $B$'dir, yani $g_{21} = 0$ olan matrislerdir. Öteki küme $g_{21} \ne 0$ olan matrislerden oluşur.
2. $p_0$ noktası $e_1$'in doğrusudur. Sabitleyeninin blokları $1, 2$'dir, dolayısıyla $I = \{t_2 - t_3\}$'tür. $L_0$ doğrusu $e_1, e_2$'nin düzlemidir. Sabitleyeninin blokları $2, 1$'dir, dolayısıyla $I = \{t_1 - t_2\}$'dir.
3. $r_{ij}$ rankları $i = 1$ için $1, 2, 3$, sonra $i = 2$ için $1, 2, 2$ ve $i = 3$ için $0, 1, 1$'dir. Demek ki $w(1) = 2$, $w(2) = 3$ ve $w(3) = 1$'dir.
:::

::: answer chk:ncss-real-forms
1. $K = Sp(1) \times Sp(1)$, gerçek rank $1$'dir ve kökler, katlılığı $3$ olan $\pm2t_1$'dir. $\mathfrak{so}(1, 4)$ cebirinin de katlılığı $3$ olan bir kök çifti vardır ve iki durumda da $\dim\mathfrak{k} = 6$'dır.
2. Evet. $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ile $J\operatorname{diag}(2, \frac12)J^{-1} = \operatorname{diag}(\frac12, 2)$ elde ederiz.
3. Lie cebiri basit değildir. $SU(2)$'ye izdüşüm, aşikâr olmayan bir üniter temsildir.
:::

::: answer chk:ncss-computing
1. Pozitif özdeğerler, katlılığı $4$ olan $1$ ($t_1$ ve $t_2 - t_1$'den), katlılığı $3$ olan $2$ ($t_2$ ve $2t_1$'den), katlılığı $2$ olan $3$ ve katlılığı $1$ olan $4$'tür. Negatif olanlar da aynıdır ve $0$'ın katlılığı $4$'tür. Farklı köklerin değerleri aynıdır, dolayısıyla özuzaylar kök uzaylarının toplamlarıdır.
2. $\varepsilon \ne 0$ için $g_{21}$ elemanı $0$ değildir, dolayısıyla $w$, $1$ ile $2$'nin yer değiştirmesidir, ama $\varepsilon = 0$ için $1$'dir. $k, a, n$ çarpanları $g$'nin sürekli fonksiyonlarıdır, dolayısıyla $1$'e yakınsarlar.
:::

::: answer chk:ncss-link-g8
1. Ancak ve ancak $[X, Y] = 0$ ise, çünkü $\kappa$, $\mathfrak{k}$ üzerinde negatif tanımlıdır.
2. Gerçek rank olan $n - 1$'dir.
3. Hayır. Gerçek rank $2$'dir, dolayısıyla içinde eğriliğin $0$ olduğu $2$ boyutlu bir düz altmanifold vardır.
:::

## Alıştırmalar

::: solution exr:ncss-shear
Birinci sütun $e_1$'dir ve uzunluğu $1$'dir, dolayısıyla $k = a = 1$ ve $n = g$'dir.

$g^Tg = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$'dir; izi $3$, determinantı $1$'dir. Pozitif karekökü $p = \frac{1}{\sqrt5}(g^Tg + 1) = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}$'tür, çünkü $(g^Tg)^2 = 3g^Tg - 1$, $(g^Tg + 1)^2 = 5g^Tg$'yi verir. O zaman
$$ k = gp^{-1} = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix} , $$
yani $-26.57^\circ$ açılı dönmedir.

$g^Tg$'nin özdeğerleri $\frac{3 \pm \sqrt5}{2}$'dir, dolayısıyla $\varphi = 1.6180$ ile $D = \operatorname{diag}(\varphi, 1/\varphi)$'dir. $g^Tg$'nin $\varphi^2$ için bir birim özvektörü $(1, \varphi)/\sqrt{1 + \varphi^2} = (0.5257, 0.8507)$'dir. Bu, $k_2$'nin birinci satırıdır. Demek ki
$$ k_2 = \begin{pmatrix} 0.5257 & 0.8507 \\ -0.8507 & 0.5257 \end{pmatrix} , \qquad k_1 = kk_2^{-1} = \begin{pmatrix} 0.8507 & -0.5257 \\ 0.5257 & 0.8507 \end{pmatrix} . $$
:::

::: solution exr:ncss-sopq
$X^TS + SX = 0$ denklemi $X^T = -SXS$'yi verir, dolayısıyla $\theta X = SXS = -X^T$'dir. $p + q \ge 3$ için cebir yarı basittir ve merkezi $0$'dır ve $X$ ile birlikte $X^T = -\theta X$'i içerir. @prop:ncss-star gereğince $\theta$ bir Cartan involüsyonudur.

Bloklarla yazılırsa, $A$ ve $D$ çarpık simetrik ve $C$ herhangi bir $p \times q$ matrisi olmak üzere $X = \begin{pmatrix} A & C \\ C^T & D \end{pmatrix}$'dir. $\theta$ dönüşümü $C$'nin işaretini değiştirir. Demek ki $\mathfrak{k} = \mathfrak{so}(p) \oplus \mathfrak{so}(q)$'nun boyutu $\frac{p(p - 1)}{2} + \frac{q(q - 1)}{2}$'dir ve $\mathfrak{p}$, $A = D = 0$ olan matrislerin $pq$ boyutlu uzayıdır.
:::

::: solution exr:ncss-ranks
*$SL(n, \mathbb{C})$.* $\mathfrak{p}$, izi $0$ olan Hermitsel matrislerin uzayıdır. Değişmeli Hermitsel matrislerin, özvektörlerden oluşan ortak bir ortonormal tabanı vardır. Demek ki izi $0$ olan gerçek köşegen matrisler maksimal değişmeli bir alt uzaydır ve rank $n - 1$'dir.

*$SO(1, n)_0$.* $\mathfrak{p}$, $X_v = \begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$ matrislerinden oluşur ve $[X_v, X_w]$'nin sağ alt bloğu $vw^T - wv^T$'dir. Bu, yalnızca paralel vektörler için $0$'dır. Demek ki rank $1$'dir.

*$p \le q$ olan $SU(p, q)$.* $\mathfrak{p}$, $C$ karmaşık $p \times q$ matrisler olmak üzere $X_C = \begin{pmatrix} 0 & C \\ C^* & 0 \end{pmatrix}$'lerden oluşur. $\mathfrak{a}$, bunlardan $C = (T, 0)$ ve $T$ gerçek ve köşegen olanların uzayı olsun. Bunlar değişmelidir. $T$'nin elemanları $t_i$ birbirinden farklı ve pozitif olsun ve $X_{C'}$, $X_C$ ile değişmeli olsun. O zaman $CC'^* = C'C^*$ ve $C^*C' = C'^*C$'dir. $C' = (Y, Z)$ yazın. İkinci denklem $TZ = 0$ ve $TY = Y^*T$'yi, birincisi $TY^* = YT$'yi verir. Demek ki $T^2Y = TY^*T = YT^2$'dir ve $Y$ köşegendir. O zaman $TY = Y^*T$, $Y$'nin gerçek olduğunu gösterir. Demek ki $\mathfrak{a}$ maksimaldir ve rank $p = \min(p, q)$'dur.
:::

::: solution exr:ncss-permutation
Ranklar $r_{11}, r_{12}, r_{13} = 1, 2, 3$'tür. Son iki satır için $1, 1, 2$'dir, çünkü $(2, 2)$ ve $(1, 1)$ satırları paraleldir. Son satır için $1, 1, 1$'dir. Birinci sütunda üç rankın üçü de $1$'dir, dolayısıyla $w(1) = 3$'tür. $j = 2$ için ranklar yalnızca $i = 1$ için artar, dolayısıyla $w(2) = 1$'dir. Geriye $w(3) = 2$ kalır.

Sütun işlemleriyle: birinci sütunun sıfırdan farklı en alttaki elemanı $3$ numaralı satırdadır. Birinci sütunu ötekilerden çıkarın. Bu, $\begin{pmatrix} 1 & -1 & 0 \\ 2 & 0 & -1 \\ 1 & 0 & 0 \end{pmatrix}$'i verir. Sütunların sıfırdan farklı en alttaki elemanları şimdi $3, 1, 2$ numaralı satırlardadır. Demek ki $w = 312$'dir. İnversiyonları $(1, 2)$ ve $(1, 3)$'tür ve hücrenin boyutu $2$'dir.
:::

::: solution exr:ncss-so12
*Madde 1.* $X$, $Xe_0 = e_2$, $Xe_1 = -e_2$ ve $Xe_2 = v$ olan matris olsun. $\mathfrak{so}(1, 2)$'dedir: birinci satırı ile birinci sütunu uyuşur ve son iki koordinattaki bloğu çarpık simetriktir. Burada $X^2e_0 = v$, $X^2e_1 = -v$, $X^2e_2 = Xv = 0$'dır, dolayısıyla $X^3 = 0$ ve $e^{xX} = 1 + xX + \frac{x^2}{2}X^2 = n_x$'tir. Demek ki $n_x$'ler $G$'nin bir alt grubunu oluşturur ve $n_xv = v$'dir.

$a_s$ boost dönüşümü $e_0, e_1$'in düzlemini korur, dolayısıyla $a_s(e_0 - e_1) = e^{-s}(e_0 - e_1)$'dir. $a_sXa_s^{-1}$ matrisi $e_2$'yi $e^sv$'ye, $v$'yi $0$'a ve $e_0 - e_1$'i $e^s \cdot 2e_2$'ye götürür. Demek ki $e^sX$'tir ve $a_sn_xa_s^{-1} = n_{e^sx}$'tir. $a_s$'nin türevi $H$ ile $X$, $[H, X] = X$'i sağlar. Gerçek rank $1$ ve katlılık $1$ olduğundan (@ex:ncss-lorentz) $\mathbb{R}H$ bir $\mathfrak{a}$ uzayıdır ve $s > 0$ olan oda için $\mathfrak{n} = \mathbb{R}X$'tir. Dolayısıyla @thm:ncss-iwasawa gereğince $G = KAN$'dir.

*Madde 2.* $gv = ka_sv = e^skv$'dir. $k$ dönmesi birinci koordinatı korur ve bu koordinat $v$ için $1$'dir. Boost dönüşümü $e_0$'ı $\cosh u\,e_0 + \sinh u\,e_2$'ye ve $e_2$'yi $\sinh u\,e_0 + \cosh u\,e_2$'ye götürür ve $e_1$'i sabit bırakır. Demek ki $gv = (\cosh u, 1, \sinh u)$'dur. Dolayısıyla $e^s = \cosh u$'dur ve $k$, $e_1$'i $(1, \sinh u)/\cosh u$'ya döndürür. $k$, $\cos\vartheta = 1/\cosh u$ ve $\sin\vartheta = \tanh u$ olan $\vartheta$ açılı dönmedir. $a_sn_x$'in son satırı $(x, -x, 1)$'dir. $k^{-1}g$'nin son satırı, $g$'nin ikinci satırının $-\sin\vartheta$ katı artı üçüncü satırının $\cos\vartheta$ katı, yani $(\tanh u, -\tanh u, 1)$'dir. Demek ki $x = \tanh u$'dur.
:::

::: solution exr:ncss-half-plane
*Madde 1.* $\infty$'un görüntüsü $a/c$'dir. Bu, ancak ve ancak $c = 0$ ise, yani ancak ve ancak matris $B$'de ise $\infty$'dur. Birinci sütunu $(\cos\varphi, \sin\varphi)$ olan dönme $\infty$'u $\cot\varphi$'ye götürür; bu, $\mathbb{R} \cup \{\infty\}$'daki bütün değerleri alır. Demek ki $G/B$, $K$ çemberinin görüntüsüdür ve $K \cap B = \{\pm1\}$'dir. Dolayısıyla $G/B = K/\{\pm1\}$ bir çemberdir.

*Madde 2.* $AN = NA$'nın bir elemanı, $\alpha > 0$ ile $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}\operatorname{diag}(\alpha, 1/\alpha)$'dır ve $i$'yi $x + \alpha^2i$'ye götürür. Demek ki $x$, $\tau$'nun gerçek kısmıdır ve $\alpha$, sanal kısmının kareköküdür. $\tau = 3 + 4i$ için şunu elde ederiz:
$$ \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix} = \begin{pmatrix} 2 & \frac32 \\ 0 & \frac12 \end{pmatrix} . $$
:::

::: solution exr:ncss-roots-su21
$\mathfrak{su}(2, 1)$ cebiri, $A$ çarpık Hermitsel bir $2 \times 2$ blok, $c \in \mathbb{C}^2$ ve $d = -\operatorname{tr} A$ olmak üzere $X = \begin{pmatrix} A & c \\ c^* & d \end{pmatrix}$'lerden oluşur. $z \in \mathbb{C}$ ile
$$ X_z = \begin{pmatrix} 0 & z & 0 \\ -\bar z & 0 & \bar z \\ 0 & z & 0 \end{pmatrix} , \qquad Y = i\begin{pmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ 1 & 0 & -1 \end{pmatrix} , \qquad U = i\operatorname{diag}(1, -2, 1) , $$
olsun. Hepsi cebirdedir. $HX$ çarpımı, $X$'in birinci ve üçüncü satırlarının yerini değiştirir ve ikinci satıra $0$ koyar; $XH$ aynısını sütunlarla yapar. Demek ki
$$ HX_z = \begin{pmatrix} 0 & z & 0 \\ 0 & 0 & 0 \\ 0 & z & 0 \end{pmatrix} , \quad X_zH = \begin{pmatrix} 0 & 0 & 0 \\ \bar z & 0 & -\bar z \\ 0 & 0 & 0 \end{pmatrix} , \quad HY = Y , \quad YH = -Y . $$
Dolayısıyla $[H, X_z] = X_z$, $[H, Y] = 2Y$ ve $[H, U] = 0$'dır. $\theta X = -X^*$ dönüşümü, özdeğerleri $-1$ ve $-2$ olan $\theta X_z$ ve $\theta Y$'yi verir. $1$, $2$, $-1$, $-2$ ve $0$ için özuzayların boyutları en az $2$, $1$, $2$, $1$ ve ($H$ ve $U$'dan) $2$'dir. Toplam $8 = \dim\mathfrak{su}(2, 1)$'dir, dolayısıyla boyutlar bunlardır.

$\operatorname{ad} H$'nin çekirdeğini $H \in \mathfrak{p}$ ve $U \in \mathfrak{k}$ gerer. Demek ki $\mathfrak{a} = \mathbb{R}H$, $\mathfrak{p}$'de maksimal değişmelidir, $\mathfrak{m} = \mathbb{R}U$ ve $\Phi = \{\pm\lambda, \pm2\lambda\}$'dır. Bir doğru üzerindeki bir sistemin Weyl grubu $\{1, -1\}$'dir.
:::

::: solution exr:ncss-order-three
$c^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$ ve $c^3 = 1$'dir. Demek ki
$$ cc^T = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} , \quad c^2(c^2)^T = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \quad S = \frac13\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix} . $$
Bu grupta matrislerin kendileri $\operatorname{Ad}(G)$'nin yerini alabilir. $S$'nin determinantı $\frac43$'tür. $\det p = 1$ olan pozitif bir $p$ için $p^{-1/2}Sp^{-1/2}$ matrisinin determinantı $\frac43$, izi $f(p)$'dir. Pozitif bir $2 \times 2$ matrisin izi, determinantının karekökünün en az $2$ katıdır ve eşitlik yalnızca $1$'in bir katı için geçerlidir. Demek ki minimum $2\sqrt{4/3} = 4/\sqrt3 = 2.3094$'tür ve yalnızca $p_0 = S/\sqrt{4/3} = \frac{1}{\sqrt3}\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$'de ortaya çıkar.

$A = p_0^{1/2}$ olsun. $cp_0c^T = p_0$'dan $A^{-1}cA$'nın ortogonal olduğunu görürüz ve determinantı $1$'dir. Demek ki $A^{-1}CA \subseteq SO(2)$'dir. $c$'nin izi $-1$'dir, dolayısıyla $A^{-1}cA$, $120^\circ$ ya da $-120^\circ$ açılı bir dönmedir.
:::

::: solution exr:ncss-finite-field
@thm:ncss-bruhat teoreminin ispatı yalnızca sütun işlemlerini ve rankları kullanır, dolayısıyla teorem her $\mathbb{F}$ cismi üzerinde $SL(n, \mathbb{F})$ için geçerlidir. Madde 3 gereğince $N_w \times B \to BwB$, $(u, b) \mapsto u\dot wb$ dönüşümü birebir örtendir ve $|N_w| = q^{\ell(w)}$'dir. Demek ki $|BwB| = q^{\ell(w)}|B|$'dir.

$SL(n, \mathbb{F})$ grubu bayraklar üzerinde geçişli olarak etki eder: $\mathbb{F}^n$'nin bir bayrağa uyarlanmış bir tabanı, bir vektörünü ölçeklersek, determinantı $1$ olan bir matrisin sütunları olur. Standart bayrağın sabitleyeni $B$'dir. Demek ki bayrakların sayısı $|G|/|B| = \sum_w q^{\ell(w)}$'dir.

Öte yandan $V_1$'i, yani $\mathbb{F}^n$'de bir doğruyu, $\frac{q^n - 1}{q - 1}$ yoldan seçeriz. Bayrağın geri kalanı, $\mathbb{F}^n/V_1 \cong \mathbb{F}^{n - 1}$'de bir bayraktır. Tümevarımla bayrakların sayısı, @eq:ncss-flag-count içindeki çarpımdır.
:::

::: solution exr:ncss-ball-growth
@eq:ncss-ball gereğince $\mu_G(B_r) = \pi(e^r - e^{-r})^2 = \pi e^{2r}(1 - e^{-2r})^2$'dir. Oran $(1 - e^{-2r})^2 \to 1$'dir.

$g = k_1\operatorname{diag}(e^t, e^{-t})k_2$ için $|g|^2 = e^{2t} + e^{-2t} = 2\cosh 2t$'dir, çünkü dönmeler kareler toplamını korur. Demek ki $\log|g| \le r$, $\cosh 2t \le \frac12e^{2r}$ demektir. $2r < \log 2$ ise küme boştur. $2r \ge \log 2$ için bu, $\cosh d = \frac12e^{2r}$ olmak üzere, $i$'yi en çok $d$ kadar uzağa taşıyan $g$'lerin kümesidir ve hacmi $2\pi(\cosh d - 1) = \pi e^{2r} - 2\pi$'dir. Büyüme aynıdır.
:::

::: solution exr:ncss-big-cell
$r_{ij}(\dot w_0)$ sayısı, $n + 1 - l \ge i$ olan $l \le j$'lerin sayısıdır. Demek ki $\min(j, n + 1 - i)$'dir, yani bu boyuttaki bir köşenin olabilecek en büyük rankıdır. @thm:ncss-bruhat teoreminin ispatı gereğince $g$, ancak ve ancak bütün $r_{ij}(g)$'ler bu değerleri alıyorsa $Bw_0B$'dedir.

Alıyorlarsa $i = n + 1 - j$ alın: $j \times j$ köşesinin rankı $j$'dir ve determinantı $0$ değildir. Tersine, bu determinantlar bütün $j < n$ için sıfırdan farklı olsun. $j = n$ için köşe, determinantı $1$ olan $g$'dir. Satırları $i, \dots, n$ olan ve $j$ sütunu olan köşeye bakın ve $m = \min(j, n + 1 - i)$ olsun. Bu köşe, rankı $m$ olan sol alt $m \times m$ köşesini içerir. Demek ki $r_{ij}(g) = m$'dir.
:::

::: solution exr:ncss-p-generates
$\mathfrak{h} = \mathfrak{p} + [\mathfrak{p}, \mathfrak{p}]$ olsun. Jacobi özdeşliği gereğince $[\mathfrak{k}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{p}]$'dir ve $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$'dir. Üstelik $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{h}$ ve $[\mathfrak{p}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{k}] \subseteq \mathfrak{p}$'dir. Demek ki $\mathfrak{h}$ bir idealdir. $\mathfrak{g}$ kompakt olmadığı için $0$ değildir. Demek ki $\mathfrak{h} = \mathfrak{g}$'dir ve $\mathfrak{h}$'nin $\mathfrak{k}$'deki kısmı $[\mathfrak{p}, \mathfrak{p}]$'dir.

$\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ için $\mathfrak{p}$ uzayı ikinci çarpanın içindedir ve yalnızca bu çarpanı üretir.
:::

::: solution exr:ncss-overgroups
$BQB = Q$ olduğundan $Q$ grubu $BwB$ kümelerinin bir birleşimidir. $V$, bu $w$'lerin kümesi olsun. $w, w' \in V$ ise $\dot w\dot w'$ ve $\dot w^{-1}$, $Q$'dadır, dolayısıyla $V$, permütasyonların $S_3$ grubunun bir alt grubudur.

$w \in V$ ve $w(i) > w(j)$ olan $i < j$ alın. O zaman bütün $x$'ler için $\dot w(1 + xE_{ij})\dot w^{-1} = 1 \pm xE_{w(i)w(j)}$, $Q$'dadır. Bu bir alt üçgen matristir.

$V$, $w = 321$'i içeriyorsa $(3, 2)$, $(3, 1)$ ve $(2, 1)$ yerlerindeki elemanları elde ederiz. $V$ bir $3$-döngü içeriyorsa $231$ ve $312$'yi içerir. Birincisi $(2, 1)$ ve $(3, 1)$'i, ikincisi $(3, 1)$ ve $(3, 2)$'yi verir. İki durumda da $Q$, $i \ne j$ olan bütün $1 + xE_{ij}$ matrislerini içerir. Bunlar $SL(3, \mathbb{R})$'yi üretir, dolayısıyla $Q = G$'dir.

$S_3$'ün öteki alt grupları $\{1\}$, $\{1, 213\}$ ve $\{1, 132\}$'dir. Birincisi için $Q = B$'dir. İkincisi için $w = 213$ ile $Q = B \cup B\dot wB$'dir. Blokları $2, 1$ olan blok üst üçgen matrislerin grubu $B$'yi içerir ve içindeki permütasyon matrisleri, işaretler farkıyla, yalnızca $1$ ve $213$'ünkilerdir. Demek ki bu grup da $B \cup B\dot wB$'dir ve $I = \{t_1 - t_2\}$ için $Q = P_I$'dır. Aynı biçimde üçüncü alt grup $1, 2$ bloklarını verir. Demek ki $Q$'nun kapalı olmasına ihtiyacımız olmadı.
:::

::: solution exr:ncss-normalizer
$X \in \mathfrak{p}$ ile $g = k\exp X$, $K$'yi normallesin. O zaman $\exp X$, $K$'yi normaller. $l \in K$ olsun. $\exp(X)l\exp(-X)$ elemanı $K$'dedir, dolayısıyla @thm:ncss-cartan içindeki $\Theta$ onu sabit bırakır ve
$$ \exp(X)\,l\exp(-X) = \exp(-X)\,l\exp(X) . $$
Demek ki $l$, $\exp(2X)$ ile değişmelidir. Bu, $\exp(2\operatorname{Ad}(l)X) = \exp(2X)$ demektir. $\exp$ dönüşümü $\mathfrak{p}$ üzerinde birebirdir, dolayısıyla bütün $l \in K$ için $\operatorname{Ad}(l)X = X$'tir. Dolayısıyla $U \in \mathfrak{k}$ için $[U, X] = 0$'dır.

$Y \in \mathfrak{p}$ olsun. O zaman $[X, Y] \in \mathfrak{k}$'dir ve bütün $U \in \mathfrak{k}$ için $\kappa([X, Y], U) = \kappa(Y, [U, X]) = 0$'dır. $\kappa$, $\mathfrak{k}$ üzerinde negatif tanımlı olduğundan $[X, Y] = 0$'dır. Demek ki $X$, $\mathfrak{g}$'nin $0$ olan merkezindedir ve $g = k$'dir.
:::

::: solution exr:ncss-kostant
*Madde 1.* $t = t_1 = -t_2$ olsun. $k$'nin birinci sütunu $(\cos\varphi, \sin\varphi)$ olsun. $ak$'nin $A$ kısmının birinci elemanı, birinci sütunun uzunluğudur, dolayısıyla $y(k) = \operatorname{diag}(s, -s)$'dir; burada
$$ e^{2s} = e^{2t}\cos^2\varphi + e^{-2t}\sin^2\varphi . $$
Bu, $\varphi$'nin, minimumu $e^{-2t}$ ve maksimumu $e^{2t}$ olan sürekli bir fonksiyonudur. Demek ki $s$ tam olarak $[-t, t]$'deki değerleri alır.

*Madde 2.* $ak = k'a'n'$ olsun ve $a'_1, \dots, a'_n$, $a'$'nün elemanları olsun. Bir $J = \{j_1 < \dots < j_m\}$ kümesi için $\bigwedge^m\mathbb{R}^n$'de $e_J = e_{j_1} \wedge \dots \wedge e_{j_m}$ olsun. $a'n'$ üst üçgen olduğundan $\bigwedge^m(a'n')e_J$'de $e_J$'nin katsayısı, $j \in J$ olan $a'_j$'lerin çarpımıdır. $\bigwedge^m k$ ve $\bigwedge^m k'$ dönüşümleri ortogonaldir. Demek ki çarpım, en çok $\bigwedge^m(ak) = \bigwedge^m(k'a'n')$'nün normudur; bu da $\bigwedge^ma$'nın normu, yani $e^{t_1 + \dots + t_m}$'dir. Dolayısıyla $y = y(k)$ için
$$ \sum_{j \in J} y_j \le t_1 + \dots + t_m \quad \text{eğer } |J| = m , \qquad \sum_{j = 1}^n y_j = 0 = \sum_{j = 1}^n t_j . $$

$y$'nin, $wH$'lerin $C$ dışbükey örtüsünde olmadığını varsayalım. O zaman bütün $z \in C$ için $\sum c_jy_j > \sum c_jz_j$ olan bir $c$ vektörü vardır. $\pi$, $c_{\pi(1)} \ge \dots \ge c_{\pi(n)}$ olan bir permütasyon olsun. Kısmi toplamayla ve yukarıdaki eşitsizliklerle
$$ \sum_j c_{\pi(j)}y_{\pi(j)} = \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} y_{\pi(j)} \le \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} t_j = \sum_j c_{\pi(j)}t_j . $$
Sağ taraf, $z_{\pi(j)} = t_j$ olan $z = wH$ noktası için $\sum c_jz_j$'dir. Bu bir çelişkidir.
:::

::: solution exr:ncss-self-adjoint
*Kompakt bir grup.* $\theta$, $\mathfrak{g} \subseteq \mathfrak{gl}(n, \mathbb{R})$'nin, $\mathfrak{k}$ ve $\mathfrak{p}$ ile, bir Cartan involüsyonu olsun. $\mathfrak{gl}(n, \mathbb{C})$'de $\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$ olsun. Bu gerçek bir Lie cebiridir. $X$ ve $Y$ gerçek matrisler olmak üzere $X + iY = 0$ ise $X = Y = 0$'dır. Demek ki $\mathfrak{g} \oplus i\mathfrak{g}$, $\mathfrak{g}$'nin karmaşıklaştırmasıdır ve $\mathfrak{u}$ onun bir gerçek formudur. Killing formu negatif tanımlıdır, çünkü $\kappa(iX, iX) = -\kappa(X, X)$'tir. $U$, $GL(n, \mathbb{C})$'nin Lie cebiri $\mathfrak{u}$ olan bağlantılı Lie alt grubu olsun. $\mathfrak{u}$ cebiri kompakttır ve merkezi $0$'dır, dolayısıyla kompakt bir Lie grubuna aittir (@thm:lhaa-compact-algebra). @thm:ccls-weyl-finite gereğince birim bileşenin evrensel örtü grubu kompakttır. $U$ bu basit bağlantılı grubun bir bölüm grubudur, dolayısıyla $U$ kompakttır.

*Bir iç çarpım.* $U$ üzerinden bir ortalamayla, $\mathbb{C}^n$ üzerinde $U$'nun koruduğu bir $\langle v, w \rangle$ Hermitsel iç çarpımı vardır. $\mathfrak{u}$'nun elemanları ona göre çarpık Hermitseldir. Demek ki $X \in \mathfrak{k}$ çarpık Hermitseldir ve $iX$ çarpık Hermitsel olduğundan $X \in \mathfrak{p}$ Hermitseldir. $v, w \in \mathbb{R}^n$ için $b(v, w) = \operatorname{Re}\langle v, w \rangle$ olsun. Bu, $\mathbb{R}^n$ üzerinde bir iç çarpımdır. $\mathfrak{g}$'deki matrisler gerçektir, dolayısıyla $b$'ye göre $\mathfrak{k}$'dekiler çarpık simetrik, $\mathfrak{p}$'dekiler simetriktir.

*Eşleme.* $b(v, w) = (hv)^Thw$ olan bir $h \in GL(n, \mathbb{R})$ seçin. $X$'in $b$'ye göre devriği $h^{-1}(hXh^{-1})^Th$'dir. Demek ki, sırasıyla $X \in \mathfrak{k}$ ve $X \in \mathfrak{p}$ için, $(hXh^{-1})^T = \mp hXh^{-1}$'dir. Dolayısıyla $h\mathfrak{g}h^{-1}$ her elemanının devriğini içerir. $hGh^{-1}$ grubunu, $X \in h\mathfrak{g}h^{-1}$ olan $e^{X}$ matrisleri üretir ve $(e^X)^T = e^{X^T}$'dir. Demek ki her $g$ ile birlikte $g^T$'yi içerir.
:::

::: solution exr:ncss-hexagon
Rastgele bir dönme, elemanları bağımsız ve normal dağılımlı olan bir matrisin $k$ çarpanıdır, çünkü böyle bir matrisin dağılımı soldan dönmeler altında değişmez. Determinantı negatifse önce iki satırın yerini değiştirin. Sonra $ak$'ye @alg:ncss-factor algoritmasının 1. adımını uygulayın ve köşegenin logaritmalarını alın.

$2000$ noktanın hepsi, köşeleri $(1, \frac14, -\frac54)$'ün altı permütasyonu olan altıgenin içindedir. Bizim çalıştırmamızda birinci koordinat $-1.2013$ ile $0.9996$ arasında değişir, dolayısıyla noktalar $-\frac54$ ve $1$ uçlarına yaklaşır. Paketin `TestConvexity` testi, @exr:ncss-kostant alıştırmasının çözümündeki eşitsizlikleri her nokta için kontrol eder.
:::

::: solution exr:ncss-lean
$c = g_{21} \ne 0$ ise $b = \begin{pmatrix} 1 & g_{11}/c \\ 0 & 1 \end{pmatrix}$ ve $b' = \begin{pmatrix} c & g_{22} \\ 0 & 1/c \end{pmatrix}$ alabiliriz. $g_{11}g_{22} - 1 = g_{12}c$ olduğundan $bwb'$ çarpımı $g$'dir.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.LinearCombination

open Matrix

example {F : Type*} [Field F] (g : Matrix (Fin 2) (Fin 2) F) (hg : g.det = 1) :
    g 1 0 = 0 ∨ ∃ b b' : Matrix (Fin 2) (Fin 2) F, b.det = 1 ∧ b'.det = 1 ∧
      b 1 0 = 0 ∧ b' 1 0 = 0 ∧ g = b * !![0, -1; 1, 0] * b' := by
  by_cases hc : g 1 0 = 0
  · exact Or.inl hc
  · right
    have h : g 0 0 * g 1 1 - g 0 1 * g 1 0 = 1 := by rw [← det_fin_two, hg]
    refine ⟨!![1, g 0 0 / g 1 0; 0, 1], !![g 1 0, g 1 1; 0, 1 / g 1 0], ?_, ?_, rfl, rfl, ?_⟩
    · simp [det_fin_two]
    · simp [det_fin_two, hc]
    · ext i j
      fin_cases i <;> fin_cases j
      · simp [Matrix.mul_apply, Fin.sum_univ_two, hc]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
        field_simp
        linear_combination -h
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
```
:::
