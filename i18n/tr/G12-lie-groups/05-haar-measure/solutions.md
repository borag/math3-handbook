---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/05-haar-measure/solutions.md
source_hash: "ef843769"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lhaa-opening
1. Evet. @eq:lhaa-angle gereğince olasılık $1 - (\frac{\pi}{2} - 1)/\pi = \frac12 + \frac1\pi \approx 0.818$'dir.
2. Gerçek kısmı mutlak değerce en az $\cos 5^\circ$ olan noktalar, çünkü $q$ ve $-q$ aynı dönmeyi verir.
3. Evet. $q \mapsto qp$ dönüşümü de $\mathbb{R}^4$ üzerinde doğrusaldır ve uzunluğu korur, dolayısıyla $\sigma$'yı korur.
:::

::: answer chk:lhaa-existence
1. İntegrallerin yerlerinin iki kez değiştirilmesinde ve $D$'nin bir Borel fonksiyonu olduğunu gösterdiğimiz yerde. Her seferinde @thm:fub-tonelli σ-sonlu ölçüler gerektirir.
2. $a^{-1}da \wedge a^{-1}db$ formu. İki çarpan da sol değişmezdir.
3. $h \in H$ ve bir $A \subseteq H$ Borel kümesi için $hA \subseteq H$ ve $\mu_G(hA) = \mu_G(A)$'dır. $H$'nin kompakt alt kümelerinin ölçüsü sonludur ve $H$ açık olduğundan ve boş olmadığından $\mu_G(H) > 0$'dır.
:::

::: answer chk:lhaa-modular
1. $3$, $6$ ve $\frac32$.
2. @prop:lhaa-modular ve @eq:gliea-ad-exp gereğince $\Delta_G(\exp X) = e^{-\operatorname{tr}\operatorname{ad} X}$'tir. $\Delta_G = 1$ ise bu izlerin hepsi $0$'dır. Hepsi $0$ ise bütün $\exp X$'lerde $\Delta_G = 1$'dir ve bu elemanlar $G$'yi üretir.
3. $n \ge 2$ için $\mathfrak{sl}(n, \mathbb{R})$ cebiri yarı basittir, $n = 1$ için ise grubun tek bir elemanı vardır. $GL(n, \mathbb{R})$ için $\operatorname{Ad}(g)$ dönüşümü, $n \times n$ matrisler üzerinde $X \mapsto gXg^{-1}$'dir. Determinantı $(\det g)^n(\det g)^{-n} = 1$'dir.
:::

::: answer chk:lhaa-formulas
1. $\beta$'sı $0$ ya da $\pi$'nin yakınında olanlar. Bunlar $\mathbf{e}_3$'ü neredeyse sabit bırakır ya da neredeyse tersine çevirir.
2. $j(X) = |(1 - e^{-x})/x|$'tir ve $x = 0$'daki değeri $1$'dir. Sağ Haar ölçüsünün yoğunluğu $j(-X) = |(e^x - 1)/x|$'tir.
3. $\exp$ dönüşümü orada birebir değildir. $\mathbf{n}$ çevresinde $\theta > \pi$ açılı dönme, $-\mathbf{n}$ çevresinde $2\pi - \theta$ açılı dönmedir. Formül hemen hemen bütün dönmeleri iki kez sayar ve $16\pi^2$ toplam kütlesini verirdi.
:::

::: answer chk:lhaa-quotients
1. $\mu_G$ Lebesgue ölçüsüdür, $\mu_H$ ise elemanların sayısıdır. Demek ki $\lambda$, $[0, 1)^2$ karesi üzerindeki Lebesgue ölçüsüdür ve formül $\int_{\mathbb{R}^2} f \, dx = \int_{[0,1)^2} \sum_{k \in \mathbb{Z}^2} f(x + k) \, dx$ olduğunu söyler.
2. @cor:gsub-quotient-group gereğince $G/H$ bir Lie grubudur. Bir $g$ elemanı onun üzerinde $gH$ ile soldan çarpma olarak etki eder. Demek ki $G/H$'nin sol Haar ölçüsü $G$-değişmezdir ve @thm:lhaa-quotient-measure, $H$ üzerinde $\Delta_G = \Delta_H$ verir.
3. Hayır. İki noktanın açıları $s$ ve $t$ ise $|p| = r|\cos\frac{s - t}{2}|$'dir. Bu, $[0, r]$ üzerinde düzgün dağılmaz. Örneğin $|p| \le r/2$ olma olasılığı $\frac13$'tür, $\frac12$ değildir.
:::

::: answer chk:lhaa-averaging
1. İntegral sonludur, çünkü integrali alınan fonksiyon ölçüsü sonlu olan kompakt bir küme üzerinde süreklidir. Ölçü sağ değişmezdir, çünkü $G$ unimodülerdir.
2. Ortalama bütün dönmelerle değişmelidir, dolayısıyla @ex:lhaa-trace gereğince $cI$'dır. İzi $B$'nin izidir. Demek ki ortalama $\frac13(\operatorname{tr} B)I$'dır.
3. Hayır. Merkez $0$'dır, dolayısıyla @thm:lhaa-compact-algebra gereğince $\kappa$ negatif tanımlı olurdu. Ama $[v_1, v_2] = v_2$ olan $v_2$ için $(\operatorname{ad} v_2)^2 = 0$, dolayısıyla $\kappa(v_2, v_2) = 0$'dır.
:::

::: answer chk:lhaa-random
1. $0$'dır. Sağdan $\operatorname{diag}(-1, 1, \dots, 1)$ ile çarpın. Bu, $g_{11}$'in işaretini değiştirir, $g_{12}$'ninkini değiştirmez.
2. $n \ge 2$ için “Değişmez” adımı. Yoğunluk bir küp üzerinde sabittir, dışında $0$'dır ve $M \mapsto AM$ küpü korumaz.
3. $i \ne j$ için, $i$. satırın işareti değiştirilerek, $g_{ii}g_{jj}$'nin ortalamasının $0$ olduğu görülür. Demek ki ortalama $n \cdot \frac1n = 1$'dir.
:::

::: answer chk:lhaa-computing
1. $n$ tek sayı olduğunda, çünkü determinant $1$ olasılıkla $(-1)^{n-1}$'dir.
2. $2 + 3 + \dots + n = \frac{n(n + 1)}{2} - 1$ sayıya karşı $n^2$ sayı.
3. $|x| > 1$ olanları ve $x = 0$'ı. Öteki noktalar yuvarda düzgün dağılır, dolayısıyla yönleri $S^3$ üzerinde düzgün dağılır.
:::

## Alıştırmalar

::: solution exr:lhaa-real-complex
$c$ ile çarpmanın determinantı $\mathbb{R}$ üzerinde $c$, $\mathbb{C} = \mathbb{R}^2$ üzerinde $|c|^2$'dir. Demek ki @thm:cvar-change-of-variables gereğince $\frac{dx}{|x|}$ ve $\frac{dx \, dy}{x^2 + y^2}$ Haar ölçüleridir.
:::

::: solution exr:lhaa-other-coordinates
@ex:lhaa-axb örneğindeki gibi, $a \ne 0$ için $da \, db/a^2$ ve $da \, db/|a|$ ölçüleri sırasıyla sol ve sağ Haar ölçüleridir. Burada $b = as$'dir. $a$ sabit tutulduğunda ölçü olarak $db = |a| \, ds$, dolayısıyla $da \, db = |a| \, da \, ds$'dir. Sol Haar ölçüsü $\frac{da \, ds}{|a|}$, sağ Haar ölçüsü $da \, ds$'dir.
:::

::: solution exr:lhaa-gl
Elemanların $x_{11}, x_{21}, x_{12}, x_{22}$ sırasında $x \mapsto gx$ dönüşümünün matrisi $\begin{pmatrix} g & 0 \\ 0 & g \end{pmatrix}$'dir. $x_{11}, x_{12}, x_{21}, x_{22}$ sırasında $x \mapsto xg$ dönüşümünün matrisi $\begin{pmatrix} g^{\mathsf{T}} & 0 \\ 0 & g^{\mathsf{T}} \end{pmatrix}$'dir. İkisinin de determinantı $(\det g)^2$'dir. $|\det x|^{-2}$ çarpanı iki durumda da $|\det g|^{-2}$ ile çarpılır, dolayısıyla ölçü değişmezdir.

Determinantı $d$ olan karmaşık bir doğrusal dönüşümün gerçek determinantı $|d|^2$'dir. Demek ki $\mathbb{C}^{n^2}$ üzerindeki $x \mapsto gx$'in gerçek determinantı $|\det g|^{2n}$'dir ve Haar ölçüsü $|\det x|^{-2n} \, dx$'tir.
:::

::: solution exr:lhaa-traces
$c = \cos\theta$ olsun; o zaman $\operatorname{tr} g = 1 + 2c$'dir ve $\theta$'nın yoğunluğu $(1 - c)/\pi$'dir. $[0, \pi]$ üzerinde $c$, $c^2$ ve $c^3$'ün $1/\pi$ düzgün yoğunluğuna göre ortalamaları $0$, $\frac12$ ve $0$'dır. $(1 + 2c)(1 - c) = 1 + c - 2c^2$'nin ortalaması $0$, $(1 + 2c)^2(1 - c) = 1 + 3c - 4c^3$'ün ortalaması $1$'dir. İkinci sayı @ex:lhaa-trace ile uyuşur.
:::

::: solution exr:lhaa-triangular
$G$, üst üçgen matrislerin uzayında açık bir kümedir. $g \in G$'nin köşegeni $s_1, \dots, s_n$ olsun. $x \mapsto gx$ dönüşümü $(x_{1j}, \dots, x_{jj})$ sütunu üzerinde $g$'nin sol üst $j \times j$ bloğuyla etki eder. Determinantı $\prod_j s_1 \cdots s_j = \prod_i s_i^{n-i+1}$'dir. $x \mapsto xg$ dönüşümü $(x_{ii}, \dots, x_{in})$ satırı üzerinde sağ alt blokla etki eder, dolayısıyla determinantı $\prod_i s_i \cdots s_n = \prod_i s_i^i$'dir. $gx$ çarpımının köşegeni $s_it_i$'dir. Demek ki bir sol ve bir sağ Haar ölçüsü sırasıyla şunlardır:
$$ \prod_i t_i^{-(n-i+1)} \, dx \qquad \text{ve} \qquad \prod_i t_i^{-i} \, dx . $$
@prop:lhaa-modular önermesinin 2. maddesi gereğince ikincisi, $e$'de $1$ olan bir çarpan farkıyla, birincinin $\Delta_G^{-1}$ katıdır. Demek ki $\Delta_G(x) = \prod_i t_i^{2i-n-1}$'dir. $n = 2$ için bu $t_2/t_1$'dir.
:::

::: solution exr:lhaa-small-angle
@eq:lhaa-angle gereğince olasılık $(t - \sin t)/\pi$'dir. $\sin t = t - t^3/6 + \cdots$ olduğundan bu yaklaşık $t^3/(6\pi)$'dir. Dönme vektörlerinin yuvarında, küçük $\theta$ için @eq:lhaa-so3-density yoğunluğu $1$'e yakındır. $t$ yarıçaplı yuvarın hacmi $\frac43\pi t^3$, toplam kütle $8\pi^2$'dir. Oranları $t^3/(6\pi)$'dir.

Ortanca için $t - \sin t = \frac{\pi}{2}$'yi çözeriz ve $t \approx 2.30988$, yani $132.35^\circ$ buluruz.
:::

::: solution exr:lhaa-line-measure
$M$ grubu doğrular üzerinde geçişli etki eder ve $H$, bir doğruyu kendisine gönderen hareketlerin kapalı grubu olmak üzere, $\varphi$ ve $p$ ile verilen doğrular $M/H$'nin noktalarıdır. @ex:lhaa-lines gereğince $dp \, d\varphi$ ölçüsü değişmez bir Radon ölçüsüdür. Demek ki @thm:lhaa-quotient-measure gereğince öteki değişmez Radon ölçülerinin her biri onun bir katıdır.

$|p| \, dp \, d\varphi$ ölçüsü değişmez değildir. $|p| \le 1$ olan doğruların bu ölçüye göre ölçüsü $\pi$'dir. $0 < |v| \le 1$ olan bir $v$ ile öteleme bunları, $s = v_1\cos\varphi + v_2\sin\varphi$ olmak üzere $|p - s| \le 1$ olan doğrulara gönderir. $\varphi$ sabit tutulduğunda $\int_{s-1}^{s+1} |p| \, dp = 1 + s^2$'dir. Demek ki ötelemeden sonraki ölçü $\int_0^\pi (1 + s^2) \, d\varphi > \pi$'dir. Bu ölçü başka bir rastgele seçime aittir: $0$'dan inilen dikmenin ayağı, diskin düzgün dağılmış bir noktasıdır.
:::

::: solution exr:lhaa-perfect
$\Delta_G$ değişmeli bir gruba giden bir homomorfizmadır. Demek ki her $xyx^{-1}y^{-1}$ komütatörü üzerinde, dolayısıyla onların ürettiği grup üzerinde $1$'dir.

$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$ ise her $\operatorname{ad} X$, $\operatorname{ad}[Y, Z] = \operatorname{ad} Y\operatorname{ad} Z - \operatorname{ad} Z\operatorname{ad} Y$ dönüşümlerinin bir toplamıdır ve bunların izi $0$'dır. Demek ki $\det\operatorname{Ad}(\exp X) = e^{\operatorname{tr}\operatorname{ad} X} = 1$'dir. $\exp X$ elemanları bağlantılı $G$ grubunu üretir ve $\Delta_G = 1$'dir.
:::

::: solution exr:lhaa-unique-product
$\langle\ ,\ \rangle$ ve $\langle\ ,\ \rangle'$ değişmez iç çarpımlar olsun. $\mathfrak{g}$'nin, birincisine göre simetrik olan ve $\langle X, Y \rangle' = \langle SX, Y \rangle$ eşitliğini sağlayan bir $S$ dönüşümü vardır. Bütün $X, Y, Z$ için
$$ \langle S[X, Y], Z \rangle = \langle [X, Y], Z \rangle' = -\langle Y, [X, Z] \rangle' = -\langle SY, [X, Z] \rangle = \langle [X, SY], Z \rangle . $$
Demek ki $S$ bütün $\operatorname{ad} X$'lerle değişmelidir. $S$'nin gerçek bir $c$ özdeğeri vardır; bunun özuzayı bir idealdir ve $0$ değildir. Demek ki özuzay $\mathfrak{g}$'dir ve $\langle X, Y \rangle' = c\langle X, Y \rangle$'dir.

Vektörel çarpımlı $\mathfrak{su}(2) \cong \mathbb{R}^3$ üzerinde, $X \ne 0$'ı içeren bir ideal $X$'e dik bütün vektörleri, sonra da bütün vektörleri içerir. Demek ki birinci kısım uygulanabilir. Hem $-\kappa$ hem de $-\operatorname{tr}(XY) = \operatorname{tr}(XY^*)$ değişmez iç çarpımlardır. $X = \frac12\operatorname{diag}(i, -i)$ olsun. $\operatorname{ad} X$'in özdeğerleri $0$ ve $\pm i$'dir, dolayısıyla $\kappa(X, X) = -2$'dir. Ayrıca $\operatorname{tr} X^2 = -\frac12$'dir. Demek ki $-\kappa(X, Y) = -4\operatorname{tr}(XY)$'dir.
:::

::: solution exr:lhaa-su2-mass
Sanal kuaterniyonların $i, j, k$ tabanını alırız. Bu taban $\mathbb{R}^4$'te ortonormaldir ve soldan çarpma uzunluğu korur, dolayısıyla $|\omega|$ $\sigma$ yüzey ölçüsüdür. Bir $\mathbf{n}$ birim vektörü için $\exp(t\mathbf{n}) = \cos t + \sin t \, \mathbf{n}$'dir. Demek ki $\exp$, $|X| < \pi$ yuvarı üzerinde birebirdir ve görüntüsü $-1$ noktası çıkarılmış $S^3$'tür. $[X, Y] = XY - YX = 2X \times Y$ olduğundan, $|X| = t$ için $\operatorname{ad} X$'in özdeğerleri $0$ ve $\pm 2it$'dir. Demek ki $j(X) = (\sin t/t)^2$'dir ve toplam kütle şudur:
$$ \int_0^\pi 4\pi t^2 \, \frac{\sin^2 t}{t^2} \, dt = 4\pi \cdot \frac{\pi}{2} = 2\pi^2 . $$
$\rho$ homomorfizması $\exp(t\mathbf{n})$'yi $\mathbf{n}$ çevresinde $2t$ açılı dönmeye gönderir. Demek ki $d\rho$ her vektörü iki katına çıkarır ve hacmi $8$ ile çarpar, $\rho$ da her değeri iki kez alır. Bu, $\frac12 \cdot 8 \cdot 2\pi^2 = 8\pi^2$ verir.
:::

::: solution exr:lhaa-first-coordinate
@ex:lhaa-angle örneğindeki gibi akıl yürütürüz. $0 < \psi < \pi$ olmak üzere $u_1 = \cos\psi$ olsun. $\psi$'si sabit tutulan noktalar, boyutu $n - 2$ ve yarıçapı $\sin\psi$ olan bir küre oluşturur. Demek ki $\psi$'nin yoğunluğu $\sin^{n-2}\psi$'nin bir katıdır. $x = \cos\psi$ ve $|dx| = \sin\psi \, d\psi$ ile $u_1$'in yoğunluğu, $(-1, 1)$ üzerinde $(1 - x^2)^{(n-3)/2}$'nin bir katıdır. Toplam kütle $1$ olmalıdır, dolayısıyla şunu elde ederiz:
$$ n = 2 \colon \; \frac{1}{\pi\sqrt{1 - x^2}} , \qquad n = 3 \colon \; \frac12 , \qquad n = 4 \colon \; \frac2\pi\sqrt{1 - x^2} . $$
$u_1$ yalnızca $n = 3$ için düzgün dağılır. Bu, @ex:lhaa-euler örneğindeki $\cos\beta$ ile uyuşur.
:::

::: solution exr:lhaa-fixed-point
$x_0 \in C$ seçin ve $p = \int_G gx_0 \, dg \in \mathbb{R}^N$ olsun.

*$p$, $C$'dedir.* Değilse $c$, $C$'nin $p$'ye en yakın noktası ve $\ell(x) = \langle x - c, p - c \rangle$ olsun. O zaman $C$ dışbükey olduğundan $C$ üzerinde $\ell \le 0$'dır ve $\ell(p) > 0$'dır. Ama $\ell(p) = \int_G \ell(gx_0) \, dg \le 0$'dır, bu bir çelişkidir.

*$p$ sabittir.* $h \in G$ olsun. $x \mapsto hx$'i bir afin dönüşüme genişletiriz. $C$'de, afin germesi $C$'ninkiyle aynı $E$ olan, afin bağımsız $c_0, \dots, c_k$ noktalarını seçin ve $T$, $E$ üzerinde $Tc_i = hc_i$ olan afin dönüşüm olsun. Bir $x \in C$ noktası, $\sum_i s_i = 1$ olmak üzere $\sum_i s_ic_i$'dir. $s_i < 0$ olan terimleri $x$'in bulunduğu tarafa geçirir ve bir taraftaki sayıların toplamına böleriz. O zaman $C$'nin noktalarının, çarpanları $\ge 0$ ve toplamı $1$ olan iki bileşimi eşittir. $h$ dönüşümü, noktaların sayısı üzerinde tümevarımla, böyle bileşimlere uyar. Demek ki $hx = \sum_i s_i \, hc_i = Tx$'tir. Şimdi
$$ hp = Tp = \int_G T(gx_0) \, dg = \int_G hgx_0 \, dg = p . $$

*Teorem.* $G$, $V$ üzerindeki simetrik (ya da Hermitsel) $B$ formlarının uzayı üzerinde $(gB)(v, w) = B(\rho(g)^{-1}v, \rho(g)^{-1}w)$ ile doğrusal olarak etki eder. $B_0$ bir iç çarpım ve $C$, $s_i \ge 0$ ve $\sum_i s_i = 1$ olan bütün $\sum_i s_i \, g_iB_0$ toplamlarının kümesinin kapanışı olsun. Bu küme dışbükeydir ve $G$ onu korur. $B_0$'ın yörüngesi kompakttır, dolayısıyla $C$ sınırlıdır, o hâlde kompakttır. $V$ üzerinde bir norm sabitleyin. Sürekli $(gB_0)(v, v)$ fonksiyonunun, bütün $g \in G$ ve $|v| = 1$'in kompakt kümesi üzerinde bir $m > 0$ minimumu vardır. Demek ki bütün $B \in C$ ve $|v| = 1$ için $B(v, v) \ge m$'dir. $C$'deki bir sabit nokta değişmez bir iç çarpımdır.
:::

::: solution exr:lhaa-spheres
$S^0 = \{1, -1\}$, $S^1$ ve $S^3 = SU(2)$ Lie gruplarıdır. $G$, $n \ge 2$ olmak üzere $S^n$'ye difeomorf bir Lie grubu olsun. Bu grup kompakt ve bağlantılıdır.

1. $\alpha$, $\mathfrak{g}$ üzerinde bütün parantezlerde $0$ olan bir doğrusal form olsun. $d\alpha(X, Y) = -\alpha([X, Y])$ olduğunu söyleyen @eq:lgp-maurer-cartan gereğince, bir sol değişmez $1$-form olarak kapalıdır. $H^1(S^n) = 0$ olduğundan (@thm:drc-spheres) bir $f$ fonksiyonu için $\alpha = df$'dir. $f$'nin bir maksimumunda $\alpha$ formu $0$'dır ve sol değişmez olduğundan $\alpha = 0$'dır. Demek ki $[\mathfrak{g}, \mathfrak{g}] = \mathfrak{g}$'dir.
2. $\operatorname{Ad}(G)$ altında değişmez bir iç çarpım alın ve $\varphi(X, Y, Z) = \langle [X, Y], Z \rangle$ olsun. $X$ ile $Y$'nin yerlerini değiştirirsek işareti değişir. @eq:lhaa-invariant gereğince $\varphi(X, Y, Z) = -\langle Y, [X, Z] \rangle = -\varphi(X, Z, Y)$'dir. Demek ki $\varphi$ alternedir. $0$ değildir, çünkü bazı $[X, Y]$'ler $0$ değildir ve $Z = [X, Y]$ alabiliriz. $\varphi$ aynı zamanda $e$'deki değeri bu olan sol değişmez $3$-formu göstersin. @prop:lhaa-modular önermesinin ispatı gereğince $R_g^*\varphi$, $e$'deki değeri $\varphi(\operatorname{Ad}(g^{-1})X, \operatorname{Ad}(g^{-1})Y, \operatorname{Ad}(g^{-1})Z)$ olan sol değişmez formdur. $\operatorname{Ad}(g^{-1})$ parantezi ve iç çarpımı koruduğundan bu $\varphi(X, Y, Z)$'dir.
3. $\omega$ iki yanlı değişmez bir $k$-form ve $\iota(g) = g^{-1}$ olsun. $\iota \circ L_g = R_{g^{-1}} \circ \iota$ ve $\iota \circ R_g = L_{g^{-1}} \circ \iota$ olduğundan $\iota^*\omega$ formu da iki yanlı değişmezdir. $\iota$'nın $e$'deki diferansiyeli $-1$'dir. Demek ki $e$'de, dolayısıyla her yerde $\iota^*\omega = (-1)^k\omega$'dır. $d\omega$ formu iki yanlı değişmez bir $(k + 1)$-formdur. Demek ki $(-1)^{k+1}d\omega = \iota^*d\omega = d\iota^*\omega = (-1)^kd\omega$ ve $d\omega = 0$'dır.
4. $\varphi = d\eta$ olduğunu varsayalım. İntegral her noktadaki değerlerde alınmak üzere $\bar\eta = \int_G\int_G L_g^*R_h^*\eta \, dg \, dh$ olsun. İntegrali alınan form pürüzsüzdür ve $G$ kompakttır, dolayısıyla integral işaretinin altında türev alabiliriz. $d\bar\eta = \int_G\int_G L_g^*R_h^*\varphi \, dg \, dh = \varphi$ elde ederiz. $dg$ ve $dh$ iki yanlı değişmez olduğundan $\bar\eta$ formu da iki yanlı değişmezdir. 3. adım gereğince kapalıdır, dolayısıyla $\varphi = 0$'dır, bu bir çelişkidir.

Demek ki $\varphi$ tam olmayan kapalı bir formdur ve $H^3(S^n) \ne 0$'dır. @thm:drc-spheres gereğince $n = 3$'tür.
:::

::: solution exr:lhaa-finite-quotient
@thm:lhaa-quotient-measure gereğince $H$ üzerinde $\Delta_G = \Delta_H = 1$'dir. Demek ki $\delta(gH) = \Delta_G(g)$, $G/H$ üzerinde sürekli bir fonksiyondur. $B \subseteq (0, \infty)$ Borel kümeleri için $\nu(B) = \lambda(\delta^{-1}(B))$ olsun. Bu sonlu bir ölçüdür ve $0$ değildir. $\delta(g \cdot xH) = \Delta_G(g)\delta(xH)$ ve $\lambda$ değişmez olduğundan, bütün $g \in G$ için $\nu(\Delta_G(g)B) = \nu(B)$'dir.

$\Delta_G$'nin özdeş olarak $1$ olmadığını varsayalım. O zaman $c = \Delta_G(g) > 1$ olan bir $g$ vardır. $k \in \mathbb{Z}$ olmak üzere $[c^k, c^{k+1})$ aralıkları ayrıktır, $(0, \infty)$'u örter ve $\nu$'ye göre ölçüleri aynıdır. Demek ki $\nu$'nün toplam kütlesi $0$ ya da $\infty$'dur, bu bir çelişkidir.

Ayrık bir $\Gamma$ alt grubu kapalıdır ve unimodülerdir. $ax + b$ dönüşümlerinin $G$ grubu unimodüler değildir. Demek ki hiçbir ayrık $\Gamma$ alt grubu için $G/\Gamma$'nın, toplam kütlesi sonlu ve $0$'dan farklı olan değişmez bir ölçüsü yoktur.
:::

::: solution exr:lhaa-crofton
1\. $u(\varphi) = (\cos\varphi, \sin\varphi)$ ve $h_\varphi(s) = c(s) \cdot u(\varphi)$ olsun. O zaman $n(p, \varphi)$, $h_\varphi(s) = p$ olan $s$'lerin sayısıdır. $[0, L]$'yi, uzunlukları $L/2^m$ olan $2^m$ ayrık $I_1, \dots, I_{2^m}$ aralığına kesin; bunların her biri bir önceki adımın bir aralığının yarısıdır. $N_m(p, \varphi)$, $p \in h_\varphi(I_j)$ olan $j$'lerin sayısı olsun. $N_m$ sayıları artarak $n$'ye yakınsar, çünkü $m$ büyükse farklı $s$ çözümleri farklı aralıklardadır.

$p \in h_\varphi(I_j)$ olan $(p, \varphi)$'lerin kümesi, $I_j \times [0, \pi)$'nin sürekli bir dönüşüm altındaki görüntüsüdür. $I_j \times [0, \pi)$ kompakt kümelerin sayılabilir bir birleşimidir, dolayısıyla görüntü bir Borel kümesidir. O hâlde $N_m$ ve $n$ Borel fonksiyonlarıdır. $\varphi$ sabit tutulduğunda ve $h = h_\varphi$ için $h(I_j)$ kümesi bir aralıktır ve $l_j$ uzunluğu şunu sağlar:
$$ |h(b_j) - h(a_j)| \le l_j \le \int_{I_j} |h'(s)| \, ds , $$
burada $a_j$ ve $b_j$, $I_j$'nin uçlarıdır. Ortalama değer teoremi gereğince sol taraf, $a_j$ ile $b_j$ arasındaki bir $\xi_j$ ile $|h'(\xi_j)|(b_j - a_j)$'dir. Demek ki sol tarafların $j$ üzerinden toplamı $|h'|$'nün bir Riemann toplamıdır ve $\int_0^L |h'| \, ds$'ye yakınsar. Monoton yakınsaklık gereğince
$$ \int_{\mathbb{R}} n(p, \varphi) \, dp = \lim_m \sum_j l_j = \int_0^L |c'(s) \cdot u(\varphi)| \, ds . $$
$c'(s) = u(\psi)$ olsun. O zaman $c'(s) \cdot u(\varphi) = \cos(\varphi - \psi)$ ve $\int_0^\pi |\cos(\varphi - \psi)| \, d\varphi = 2$'dir. Demek ki @thm:fub-tonelli şunu verir:
$$ \int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = \int_0^L\int_0^\pi |c'(s) \cdot u(\varphi)| \, d\varphi \, ds = 2L . $$

2\. $\varphi$'yi sabit tutun. $x \in B$ için $x \cdot u(\varphi)$ değerleri bir $[p_1, p_2]$ aralığı oluşturur, $x$ iç noktaları için olanlar ise $(p_1, p_2)$ açık aralığıdır. Demek ki $B$ ile kesişen hemen hemen her doğru için, $\ell$ doğrusu bir $x$ iç noktası içerir. O zaman $\ell \cap B$, $x$'i bir iç noktası olarak içeren bir doğru parçasıdır. Parçanın uçları dışındaki bütün noktaları $B$'nin iç noktalarıdır, çünkü $B$, ucun ve $x$ merkezli bir diskin gerdiği dışbükey kümeyi içerir. Demek ki $\ell$ sınırla tam iki noktada kesişir. Eğri, $c(0) = c(L)$ noktası dışında her sınır noktasından bir kez geçer. $c(0)$'dan geçen doğruların ölçüsü sıfırdır, çünkü her $\varphi$ için yalnız bir $p$ vardır. Demek ki $B$ ile kesişen hemen hemen her doğru için $n = 2$'dir. $B$ ile kesişmeyen doğrular için $n = 0$'dır. 1. adım gereğince $B$ ile kesişen doğruların ölçüsü $\frac12 \cdot 2L = L$'dir.

3\. $B_1$ ile kesişen her doğru $B_2$ ile kesişir. Demek ki 2. adım gereğince $L_1 \le L_2$'dir.
:::

::: solution exr:lhaa-unitary-moments
$u$'yu soldan ya da sağdan sabit tutulan bir üniter matrisle çarparsak ortalamalar değişmez. Permütasyon matrisleriyle bu, satırları ve sütunları permüte edebileceğimiz anlamına gelir.

1. $e^{it}I$ ile çarpın. $u_{ij}$'nin ortalaması bütün $t$'ler için $e^{it}$ ile çarpılır, dolayısıyla $0$'dır. Soldan $\operatorname{diag}(e^{it_1}, \dots, e^{it_n})$ ile çarpın. $u_{ij}\overline{u_{kl}}$'nin ortalaması $e^{i(t_i - t_k)}$ ile çarpılır, dolayısıyla $i \ne k$ için $0$'dır. Sağdan, $j \ne l$ için aynısını elde ederiz. $|u_{ij}|^2$'lerin ortalamalarının hepsi eşittir ve $j$ üzerinden toplam $1$'dir. Demek ki $u_{ij}\overline{u_{kl}}$'nin ortalaması $(i, j) = (k, l)$ için $\frac1n$, değilse $0$'dır.
2. $a$ ve $b$, $|u_{11}|^4$'ün ve $n \ge 2$ için $|u_{11}|^2|u_{12}|^2$'nin ortalamaları olsun. İlk iki sütunu $45^\circ$ döndürmek, $x = u_{11}$, $y = u_{12}$ olmak üzere $u_{11}$ yerine $(x + y)/\sqrt2$ koyar. Demek ki $4a$ şunun ortalamasıdır:
$$ |x + y|^4 = |x|^4 + |y|^4 + 2|x|^2|y|^2 + 4(\operatorname{Re} x\bar y)^2 + 4(|x|^2 + |y|^2)\operatorname{Re} x\bar y . $$
$x$'i $e^{it}$ ile çarpabiliriz ve ortalamalar değişmez. Demek ki son terimin ortalaması $0$, $4(\operatorname{Re} x\bar y)^2 = 2|x|^2|y|^2 + 2\operatorname{Re}(x^2\bar y^2)$'nin ortalaması $2b$'dir. $4a = 2a + 4b$, yani $a = 2b$ elde ederiz. $|u_{11}|^2\sum_j |u_{1j}|^2 = |u_{11}|^2$'nin ortalaması $a + (n - 1)b = \frac1n$'dir. Demek ki $b = \frac{1}{n(n + 1)}$ ve $a = \frac{2}{n(n + 1)}$'dir. $n = 1$ için ikinci formül $a = 1$ verir ve bu doğrudur.
3. Satırlarla sütunların yerleri değiştirilerek aynı adımlar, $|u_{11}|^2|u_{21}|^2$'nin ortalamasının da $b$ olduğunu gösterir. $e$, $|u_{11}|^2|u_{22}|^2$'nin ortalaması olsun. $|u_{11}|^2\sum_j |u_{2j}|^2 = |u_{11}|^2$'nin ortalaması $b + (n - 1)e = \frac1n$'dir. Demek ki $e = \frac{1}{n^2 - 1}$'dir. İlk iki satır ortogonaldir, dolayısıyla $\sum_j u_{1j}\overline{u_{2j}} = 0$'dır. Bunu $u_{22}\overline{u_{12}}$ ile çarpar ve ortalamasını alırız. $j = 2$ terimi $b$ verir. Öteki $n - 1$ terimin her biri, söz konusu çarpım olan $j = 1$ terimiyle aynı $f$ ortalamasını verir. Demek ki $b + (n - 1)f = 0$ ve $f = -\frac{1}{n(n^2 - 1)}$'dir.
:::

::: solution exr:lhaa-two-laws
`examples/G12/haar` paketinde birinci dağılım için `AxisAngle`, ikincisi için `RandomRotation`, $h$ dönmesi için `Turn` ve ayrıca `Times` ile `Angle` fonksiyonları vardır. $1$ tohumuyla `TestTwoLaws` testi açının şu ortalamalarını bulur:

| dağılım | $g$'nin açısının ortalaması | $hg$'nin açısının ortalaması |
| --- | --- | --- |
| düzgün eksen ve açı | $89.92^\circ$ | $114.15^\circ$ |
| Haar ölçüsü | $126.34^\circ$ | $126.57^\circ$ |

Standart hatalar $0.11^\circ$ ile $0.17^\circ$ arasındadır. Demek ki birinci dağılım değişmez değildir. İkinci dağılımda iki ortalama da $126.48^\circ$ ile en çok $1.3$ standart hata farkla uyuşur.
:::

::: solution exr:lhaa-lean
Kütüphanede, $(0, \infty)$ üzerindeki integraller için $x \to cx$ yerine koyması vardır. Bunu $f(x)/x$'e uygular ve $\frac{1}{cx} = \frac1c \cdot \frac1x$'i kullanırız.

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  have h := integral_comp_mul_left_Ioi (fun x => f x * x⁻¹) 0 hc
  have e : ∀ x, f (c * x) * (c * x)⁻¹ = c⁻¹ * (f (c * x) * x⁻¹) := by
    intro x
    rw [mul_inv]
    ring
  simp only [e, integral_const_mul, mul_zero, smul_eq_mul] at h
  exact mul_left_cancel₀ (inv_ne_zero hc.ne') h
```
:::
