---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/09-federer-fleming/solutions.md
source_hash: "2426d9f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fefl-opening
1. $\mathbf{M}(T_k') = k \cdot \frac{1}{\sqrt k} = \sqrt k$. Ayrıca $\frac{1}{\sqrt k} T_k' = T_k$ olur, bu yüzden limit @ex:curr-spread içindeki $T$ akışıdır.
2. Dilim $0$'dır. $f$ fonksiyonu her doğru parçası üzerinde sabittir. Bu yüzden $r \ne \frac jk$ için kesim, doğru parçalarını bütün olarak ayırır ve yeni uç nokta ortaya çıkmaz.
3. $1$ ile $5$ arasında. Her noktanın maliyeti en az $1$'dir.
:::

::: answer chk:fefl-deformation
1. $u = (0.1, 0.2, 0.4)$ ve bütün $k_i = 0$. Üçüncü en küçük sayı $0.4$'tür, bu yüzden $\lambda(x) = 0.8$. $0.8$ ile bölmek $\psi(x) = (0.625, 0.75, 1)$ verir. Bu, $x_3 = 1$ üst yüzünün bir noktasıdır.
2. $\{\lambda < t\}$ kümesi, ilk $m + 1$ indis için $|u_i| < \frac t2$ olan noktaları içerir. Ölçüsü en az $t^{m+1}$'dir. Bu yüzden $s \ge 1$ için $|\{\lambda^{-(m+1)} > s\}| \ge \frac1s$ ve $\int_1^\infty \frac{ds}{s} = \infty$ olur.
3. $S = 0$, çünkü $\mathbf{M}(S) \le c \, \varepsilon \, \mathbf{M}(\partial T) = 0$. İntegral bir $T$ için $\mathbf{M}(P)$ sayısı $\varepsilon^m$'nin bir tam katıdır ve en çok $c \, \mathbf{M}(T)$'dir. $c \, \mathbf{M}(T) < \varepsilon^m$ ise $P = 0$ olur.
:::

::: answer chk:fefl-isoperimetric
1. $\frac{\sqrt{\pi} \, r}{2 \pi r} = \frac{1}{2 \sqrt\pi} \approx 0.282$. Bu $r$'ye bağlı değildir, çünkü @eq:fefl-isoperimetric eşitsizliğinin her iki yanı da bir uzunluğun $m - 1$ kuvvetinin boyutunu taşır.
2. $\mathbf{M}(S) = 0$ verir, böylece $T = P + \partial R$ olur. $S = 0$ olmadan son adım yalnızca $T = \partial R + S$ der.
3. Bütün dizi zayıf olarak $0$'a yakınsar, çünkü çemberler her kompakt kümeyi terk eder. Sonlu bir ağ yoktur. Desteği kompakt olan, $\lVert \omega \rVert \le 1$, $\lVert d\omega \rVert \le 1$ ve $a = [\![S]\!](\omega) > 0$ koşullarını sağlayan bir $\omega$ formu alın ve onu $T_j$ ile birlikte taşıyın. Desteği kompakt olan sonlu sayıda $P_i$ akımı, büyük $j$ için taşınmış form üzerinde $0$'dır. Bu yüzden @eq:curr-flat-bound gereğince $\mathbf{F}_{\mathbb{Z}}(T_j - P_i) \ge a$ olur.
:::

::: answer chk:fefl-slices-bv
1. $x_1$ ile dilim, $0 < y < 3$ için $[\![(y, \frac43 y)]\!]$ ve başka yerlerde $0$'dır; integrali $3$'tür. $x_2$ ile dilim, $0 < y < 4$ için $[\![(\frac34 y, y)]\!]$'dir; integrali $4$'tür. Her ikisi de en çok $\mathbf{M}(T) = 5$'tir.
2. $x_1$ ve $0 < y < 1$ için dilim, $\{y\} \times [0, 1]$ üzerindeki Lebesgue ölçüsüdür. $x_2$ için $0$'dır, çünkü bütün $\varphi$ için $T(\varphi \, dx^2) = 0$ olur.
3. Sınır $0$'dır ve $\nu$, uzunluk ölçüsünün görüntüsüdür. $(-1, 1)$ üzerinde $\frac{2}{\sqrt{1 - y^2}}$ yoğunluğuna sahiptir. Hayır: $y \to 1$ iken $y$ çevresindeki $r = 1 - y$ yarıçaplı aralığın ölçüsü $2 \arccos(1 - 2r)$'dir, bu da yaklaşık $4 \sqrt r$'dir. Bunun $2r$ ile bölümü sonsuza gider.
:::

::: answer chk:fefl-rectifiable-slices
1. $x_1$ ile dilimler doğru parçalarına yayılmıştır, bu yüzden varsayım sağlanmaz. İspatta bu, @lem:fefl-graphs ile ilgilidir: grafiklerin hiçbir sayılabilir ailesi dilimleri taşımaz. Bu yüzden Adım 1 bir $E$ kümesi bulamaz.
2. Adım 1'deki küme vardır ve Adım 2 teğet yönü verir. Adım 3'te katlılık $\theta = \frac12$'dir ve bu bir tam sayı değildir.
3. Eşit $z$ ile iki deneme değerinin farkı $z |x - x'|$'dir. Farklı $z$ ve $z'$ ile fazladan bir $(z - z') \frac \rho2$ terimi vardır ve @eq:fefl-graph elde edilmez.
:::

::: answer chk:fefl-compactness
1. Limit $[\![2]\!]$'dir. Kütle $3$'ten $1$'e iner, yani $2$ kütlesi kaybolur.
2. $T = [\![E]\!]$ ve $m = n$ için @thm:fefl-boundary-rectifiability.
3. $1$ boyutu için ispat, her $x$ için $\mu(\{x\})$'in bir tam sayı olduğunu gösterir. Burada $p$'de bu değer $\frac12$'dir.
:::

::: answer chk:fefl-plateau
1. Yalnızca $2 [\![p, q]\!]$. Bu akım @exr:fefl-segment alıştırmasındaki formla kalibre edilmiştir, bu yüzden en küçük kütleye sahiptir. Başka bir en küçükleyenin desteği $p$'den $q$'ya giden doğru parçasının içindedir (@exr:fefl-hull). İkisinin farkı, bir doğru üzerinde $1$ boyutlu ve kompakt destekli bir devirdir, bu yüzden @cor:curr-constancy gereğince $0$'dır.
2. $p_\# T_j$ görüntüsü yine $S$'nin bir dolgusu olmalıdır. Sınırı $p_\# S$'dir ve bu $S$'ye eşittir, çünkü $p$, $\operatorname{supp} S$'yi sabit bırakır.
3. Silindirin alanı $2 \pi \cdot 0.5 = 3.142$, disklerinki $6.283$'tür. Üçünün içinde en küçük alan katenoidindir.
:::

::: answer chk:fefl-calibrations
1. Birincisi kapalıdır ama kokütlesi $2$'dir, bu yüzden bir kalibrasyon değildir. İkincisi bir kalibrasyondur: $d\phi = -\sin(x_1) \, dx^1 \wedge dx^1 \wedge dx^2 = 0$ ve kokütlesi $|\cos x_1| \le 1$'dir.
2. Alanlar $a$ ve $a'$ olsun. O zaman $T(dx^1 \wedge dx^2) = a - a'$ olur ve bu, $\mathbf{M}(T) = a + a'$ değerinden küçüktür. Bu yüzden $T$ bu form için kalibre edilmiş değildir. Ama kütleyi en küçükler. Düzleme $p$ izdüşümü kütleyi artırmaz. $\partial T$'nin bir $T'$ dolgusu için $p_\# T' - T$ akımı, düzlemde en yüksek boyutlu ve kompakt destekli bir devirdir, bu yüzden $0$'dır. Dolayısıyla $\mathbf{M}(T) \le \mathbf{M}(T')$ olur.
3. $\langle Jv, w \rangle = \langle \partial_{y_1}, w \rangle = \cos \alpha$. $1$ değeri $\alpha = 0$ gerektirir ve o zaman düzlem karmaşıktır.
:::

::: answer chk:fefl-computing
1. Kutu $[0, 3]^3$ olsun. $z$ yüksekliğindeki yatay bir kare, yukarı yönlü normale göre $w = -1 + \frac23 z$ değerini alır. $x$ eksenine ortogonal olan ve $x$ konumunda bulunan bir kare, $e_1$ normaline göre $w = \frac12 - \frac13 x$ değerini alır ve aynısı $y$ için de geçerlidir. Her küp için farklar $\frac23$, $-\frac13$ ve $-\frac13$'tür, toplamları $0$'dır. Bütün değerler mutlak değerce en çok $1$'dir. Üst karede $w = 1$, alt karede $w = -1$'dir, bu yüzden $\sum_e w_e c_e = 9 + 9 = 18$ olur.
2. $p = c$, $q = 0$ ve toplam $\sum_e c_e$'dir.
3. $y_0 = y_2 = -1$ ve diğer bütün $y_s = 0$ alın. $0, 1, 2$ üçgeni, $0$'dan $1$ üzerinden $2$'ye giden yolun yerine bir ayrıt koyar. $2, 3, 4$ üçgeni de $2$'den $4$'e aynısını yapar. Yeni yol $0 \to 2 \to 4 \to 0$'dır.
:::

## Alıştırmalar

::: solution exr:fefl-short
1. $\mathbf{M}(T_k) = k \cdot \frac1k = 1$. $2k$ uç nokta birbirinden farklıdır, bu yüzden $\mathbf{M}(\partial T_k) = 2k$ olur.
2. $\omega = \omega_1 \, dx + \omega_2 \, dy$ için
$$ T_k(\omega) = \sum_{j=1}^k \int_0^{1/k} \omega_1(x, \tfrac jk) \, dx \to T(\omega) = \int_0^1 \omega_1(0, y) \, dy . $$
Burada $\omega_1(x, \frac jk) = \omega_1(0, \frac jk) + O(\frac1k)$'dir ve geri kalan bir Riemann toplamıdır. Limit $\{0\} \times [0, 1]$ doğru parçası üzerinde yaşar; $\lVert T \rVert$ uzunluğa eşittir ve $\vec{T} = e_1$'dir.
3. Hayır. Doğru parçasının her noktadaki teğeti $e_2$'dir ve doğrultulabilir bir akım için $\vec{T}$, hemen her yerde kümeye teğettir. Kütleler sınırlıdır ama sınırların kütleleri sınırlı değildir.
:::

::: solution exr:fefl-triangle
$\phi = dx^1 \wedge dx^2$ olsun ve $\Delta$'yı $[\![\Delta]\!](\phi) = a$ olacak şekilde yönlendirin.

1. $[\![\Delta]\!]$ akımı $\phi$ için kalibre edilmiştir ve kütlesi $a$'dır. @prop:fefl-calibration önermesini kullanın.

2. $\mathbf{M}(T) = a$ olduğunu varsayalım. O zaman $T$ de $\phi$ için kalibre edilmiştir, bu yüzden hemen her yerde $\vec{T} = e_1 \wedge e_2$ olur. $N = T \llcorner x_3^2$ olsun. @eq:curr-product-rule gereğince
$$ \partial N = (\partial T) \llcorner x_3^2 - T \llcorner (2 x_3 \, dx^3) = 0 . $$
Birinci terim $0$'dır, çünkü $\partial T$, $x_3 = 0$ düzleminde yaşar. İkincisi $0$'dır, çünkü her $\alpha$ kovektörü için $\langle dx^3 \wedge \alpha, e_1 \wedge e_2 \rangle = 0$ olur. Bu yüzden $N$ kompakt destekli bir devirdir ve @cor:curr-cone gereğince $N = \partial R$ olur. $d\phi = 0$ olduğundan
$$ 0 = R(d\phi) = N(\phi) = \int x_3^2 \, d\lVert T \rVert . $$
Bu yüzden $\lVert T \rVert$ düzlem üzerinde yaşar ve $\operatorname{supp} T$ düzlemin içindedir. Bu, varsayımla çelişir.
:::

::: solution exr:fefl-segment
$e = \frac{q - p}{|q - p|}$ ve $\phi = \sum_i e_i \, dx^i$ olsun. Bu form kapalıdır, kokütlesi $|e| = 1$'dir ve $[\![p, q]\!](\phi) = \langle e, q - p \rangle = |q - p| = \mathbf{M}([\![p, q]\!])$ olur.

Sabit $a_i$ ile $\phi = \sum_i a_i \, dx^i$ başka bir kalibrasyon olsun. O zaman $|a| \le 1$ ve $\langle a, e \rangle = 1$ olur. Cauchy ve Schwarz eşitsizliğinin eşitlik durumu gereğince $a = e$'dir. Bu yüzden yalnız bir tane vardır.
:::

::: solution exr:fefl-polygon
$E_k$, $S$ ile $P_k$ arasındaki bölge olsun. O zaman $[\![S]\!] - [\![P_k]\!] = \partial [\![E_k]\!]$ olur. Çokgen, alanı $\frac12 \sin \frac{2\pi}{k}$ olan $k$ üçgenden oluşur. Bu yüzden
$$ \mathbf{F}_{\mathbb{Z}}([\![S]\!] - [\![P_k]\!]) \le \pi - \frac k2 \sin \frac{2\pi}{k} \to 0 . $$
$k = 6$ için sınır $\pi - \frac{3 \sqrt3}{2} \approx 0.544$'tür. Çember ile çokgen yalnızca $6$ noktada buluşur, bu yüzden $\mathbf{M}([\![S]\!] - [\![P_6]\!]) = 2\pi + 6 \approx 12.28$ olur. İki eğri birbirine yakındır ama kütle bunu görmez.
:::

::: solution exr:fefl-curve-grid
$N$, $N \ge \frac \ell\varepsilon$ koşulunu sağlayan en küçük tam sayı olsun; böylece $N \le \frac \ell\varepsilon + 1$ olur. Eğriyi $a = x_0, x_1, \dots, x_N = b$ noktalarında, uzunluğu en çok $\varepsilon$ olan $N$ parçaya kesin. $v_i$, $x_i$'ye en yakın bir köşe olsun. O zaman $v_i - x_i$'nin her koordinatı mutlak değerce en çok $\frac \varepsilon2$'dir ve $|v_i - x_i| \le \frac{\varepsilon}{\sqrt2}$ olur.

*Ayrıtlar.* Koordinatların mutlak değerlerinin toplamı $x_i - x_{i-1}$ için en çok $\sqrt2 \, \varepsilon$'dur. Bu yüzden $v_i - v_{i-1}$ için en çok $(\sqrt2 + 2) \, \varepsilon < 4 \varepsilon$'dur. Bu toplam $\varepsilon$'un bir tam katıdır, bu yüzden en çok $3 \varepsilon$'dur. Dolayısıyla $v_{i-1}$'den $v_i$'ye ayrıtlar boyunca giden, uzunluğu en çok $3 \varepsilon$ olan bir $Q_i$ yolu vardır. $P = \sum_i Q_i$ olsun. O zaman $\mathbf{M}(P) \le 3 \varepsilon N \le 3 (\ell + \varepsilon)$ olur.

*İlmekler.* $L_i$, $i$'inci parça boyunca $x_i$'ye, sonra $v_i$'ye, $Q_i$ boyunca geriye $v_{i-1}$'e ve $x_{i-1}$'e giden kapalı eğri olsun. Uzunluğu en çok $\varepsilon + \sqrt2 \, \varepsilon + 3 \varepsilon < 6 \varepsilon$'dur. $Q_i$'yi, karşılıklı köşeleri $v_{i-1}$ ve $v_i$ olan dikdörtgenin içinde alırız. O zaman $L_i$'nin bütün noktalarının $x_i$'ye uzaklığı en çok $\varepsilon + \frac{\varepsilon}{\sqrt2} < 2 \varepsilon$'dur. Bu yüzden $L_i$ üzerindeki, tepe noktası bu nokta olan $R_i$ konisi için $\partial R_i = L_i$ ve $\mathbf{M}(R_i) \le \frac12 \cdot 2 \varepsilon \cdot 6 \varepsilon = 6 \varepsilon^2$ olur. $R = \sum_i R_i$ için $\mathbf{M}(R) \le 6 \varepsilon^2 N \le 6 \varepsilon (\ell + \varepsilon)$ elde ederiz.

*Toplam.* $\sum_i L_i$ içinde $x_i$ ile $v_i$ arasındaki doğru parçaları $0 < i < N$ için birbirini götürür. Bu yüzden $\partial R = T + [\![b, v_N]\!] - [\![a, v_0]\!] - P$ ve
$$ T = P + \partial R + S , \qquad S = [\![a, v_0]\!] - [\![b, v_N]\!] , \qquad \mathbf{M}(S) \le \sqrt2 \, \varepsilon . $$
Son sınır, $a \ne b$ için $c \, \varepsilon \, \mathbf{M}(\partial T)$ biçimindedir. Diğer ikisinde fazladan bir $\varepsilon$ vardır. Bu yalnızca $\ell < \varepsilon$ için önemlidir: kısa bir eğri iki köşe arasındaki orta doğruyu geçebilir ve o zaman $P$ bütün bir ayrıttır. @thm:fefl-deformation içinde ızgaranın iyi konumu bunu önler.
:::

::: solution exr:fefl-centers
$0 \le t \le 1$ için $\{\lambda < t\}$ kümesi, kenarı $t$ olan bir küptür. Bu yüzden $\lambda$'nın $[0, 1]$ üzerindeki yoğunluğu $n t^{n-1}$'dir ve $\lambda^{-k}$'nin ortalaması $k < n$ için $\int_0^1 n \, t^{n-1-k} \, dt = \frac{n}{n - k}$ olur.

1. $n = 2$ ve $k = 1$ için bu $2$'dir.
2. $k = n - 1$ için $n$'dir.
3. Sonsuzdur. Uzunlukları $\frac1\lambda$ ile uzatan bir dönüşüm, $n$ boyutlu bir kütleyi $\lambda^{-n}$ ile uzatabilir ve ızgaranın hiçbir konumu bunu bütün akımlar için integrallenebilir yapmaz. Böyle olması da gerekir. Küpün sınırı için $\mathcal{H}^n = 0$'dır, bu yüzden @thm:curr-absolute gereğince onun üzerindeki $n$ boyutlu biricik normal akım $0$'dır. Sınıra doğru bir itme bütün akımı kaybederdi. Süpürülen $R$'nin boyutu $n + 1$'dir, bu yüzden o da $0$'dır ve kaybolanın yerini tutamaz.
:::

::: solution exr:fefl-dust
$\mathbf{M}(T_k) = k^2 \cdot k^{-2} = 1$. $k \ge 2$ için doğru parçaları ayrıktır, çünkü $k^{-2} < \frac1k$'dir. Bu yüzden $\mathbf{M}(\partial T_k) = 2k^2$ olur ve bu $k = 1$ için de geçerlidir. $\omega = \omega_1 \, dx + \omega_2 \, dy$ için
$$ T_k(\omega) = \sum_{i,j=1}^k \int_0^{k^{-2}} \omega_1( \tfrac ik + t, \tfrac jk ) \, dt \to \int_{[0, 1]^2} \omega_1 \, dx \, dy , $$
çünkü $k^{-2} \omega_1(\frac ik, \frac jk)$ sayılarının toplamı bir Riemann toplamıdır ve geri kalan $O(k^{-2})$'dir. Limit, @ex:curr-spread içindeki akıştır ve doğrultulabilir değildir. Bütün katlılıklar $1$'dir ama sınırların kütleleri sınırlı değildir ve kapanış teoremi bu sınıra ihtiyaç duyar.
:::

::: solution exr:fefl-annulus
$\phi = dx^1 \wedge dx^2$ olsun, $p$ düzleme izdüşüm olsun ve $D_r$, $r$ yarıçaplı disk olsun.

1. Düzlemdeki $A = \{1 \le |x| \le 2\}$ için $\partial [\![A]\!] = [\![S_2]\!] - [\![S_1]\!]$ ve $[\![A]\!](\phi) = 3 \pi = \mathbf{M}([\![A]\!])$ olur. Bu yüzden $[\![A]\!]$ kalibre edilmiştir ve kütleyi en küçükler. $T$, en küçük kütleli başka bir dolgu olsun. @prop:fefl-calibration gereğince $\phi$ için kalibre edilmiştir ve @exr:fefl-triangle alıştırmasındaki akıl yürütme $\operatorname{supp} T$'nin düzlemin içinde olduğunu gösterir. O zaman $T - [\![A]\!]$, $\mathbb{R}^2$'de $2$ boyutlu ve kompakt destekli bir devirdir. @cor:curr-constancy gereğince $0$'dır.

2. $[\![D_2]\!] + [\![D_1]\!]$ akımının katlılığı $D_1$ üzerinde $2$, halka üzerinde $1$'dir. Kütlesi $4 \pi + \pi = 5 \pi$'dir ve $\phi$ üzerindeki değeri de budur. Bu yüzden kalibre edilmiştir ve aynı akıl yürütmeyle biricik en küçükleyendir.
:::

::: solution exr:fefl-hull
$\partial T = 0$ ise $0$ bir dolgudur, bu yüzden $T = 0$ ve $\operatorname{supp} T = \varnothing \subset C$ olur. O hâlde $\partial T \ne 0$ olsun. O zaman $C$ kompakttır ve boş değildir. $T$; $E$, $\theta$ ve $\tau$ ile verilsin.

1. $x \in \operatorname{supp} T \setminus C$ olsun. Kesin ayırma gereğince öyle bir $e$ birim vektörü ve öyle bir $a$ sayısı vardır ki $z \in C$ için $\langle e, z \rangle \le a$ ve $\langle e, x \rangle > a$ olur. $\{f > 0\}$ kümesi $x$'in bir komşuluğudur, bu yüzden $\lVert T \rVert$ için ölçüsü pozitiftir.

2. $p$ dönüşümü, $\{f \le 0\}$ yarı uzayına en yakın nokta dönüşümüdür. Lipschitz sabiti $1$'dir ve $C$'yi sabit bırakır, bu yüzden $p_\# T$, $\partial T$'nin bir integral dolgusudur. $\{f \le 0\}$ üzerinde özdeşliktir. $\{f \ge 0\}$ üzerinde, $Pv = v - \langle v, e \rangle e$ doğrusal dönüşümü ile $z \mapsto Pz + ae$'dir. $f(x) > 0$ olan bir $x \in E$ alalım, $V = T_xE$ olsun ve $g = \nabla^E f(x)$, $e$'nin $V$'ye izdüşümü olsun. $V$'nin $g = |g| v_1$ olan bir $v_1, \dots, v_m$ ortonormal tabanını alın. O zaman $i \ge 2$ için $Pv_i = v_i$ olur ve $Pv_1 = v_1 - |g| e$ bu $v_i$'lere ortogonaldir, uzunluğu da $\sqrt{1 - |g|^2}$'dir. Bu yüzden $|\Lambda_m P \, \tau| = \sqrt{1 - |g|^2}$ olur ve @eq:curr-rectifiable-image şunu verir:
$$ \mathbf{M}(p_\# T) \le \int_{E \cap \{f \le 0\}} \theta \, d\mathcal{H}^m + \int_{E \cap \{f > 0\}} \sqrt{1 - |\nabla^E f|^2} \; \theta \, d\mathcal{H}^m . $$
$\mathbf{M}(T) \le \mathbf{M}(p_\# T)$ olduğundan, karekök $E \cap \{f > 0\}$ üzerinde hemen her yerde $1$'dir. Bu yüzden orada $\nabla^E f = 0$ olur.

3. $s > 0$ için $f$ ile dilimler, $f^+ = \max(f, 0)$ ile dilimlerdir. $\{f > 0\}$ üzerinde $\nabla^E f^+ = \nabla^E f$ ve $E$'nin geri kalanında hemen her yerde $\nabla^E f^+ = 0$ olur. $f^+$ için @prop:curr-integral-slices gereğince $\int_0^\infty \mathbf{M}(\langle T, f, s \rangle) \, ds = \int_E |\nabla^E f^+| \, \theta \, d\mathcal{H}^m = 0$ olur. Bu yüzden hemen hemen her $s > 0$ için $\langle T, f, s \rangle = 0$ olur ve o zaman
$$ \partial( T \llcorner \{f \le s\} ) = (\partial T) \llcorner \{f \le s\} + \langle T, f, s \rangle = \partial T . $$
Bu yüzden $T \llcorner \{f \le s\}$, $\partial T$'nin bir integral dolgusudur. Kütlesi $\mathbf{M}(T) - \lVert T \rVert(\{f > s\})$'dir ve bu, küçük $s$ için $\mathbf{M}(T)$'den küçüktür. Bu bir çelişkidir. Bu yüzden kütleyi en küçükleyen her akımın desteği, sınırının desteğinin dışbükey örtüsünün içindedir.
:::

::: solution exr:fefl-catenoid
`plateau` paketinin `Catenoid` programı, verilen bir $c$ için $h$'yi ve alanı döndürür; `Root` da $c$'yi ikiye bölme yöntemiyle bulur.

| $h$ | $c$ | alan |
| --- | --- | --- |
| $0.5$ | $0.9675$ | $3.108$ |
| $1.0$ | $0.8483$ | $5.992$ |
| $1.1$ | $0.8046$ | $6.512$ |
| $1.2$ | $0.7451$ | $7.000$ |
| $1.3$ | $0.6416$ | $7.440$ |

Disklerin alanı $2 \pi = 6.283$'tür. Alanlar $h = 1.0554$'te eşittir.

En büyük uzaklık için $t = \frac{h}{2c}$ koyun. Denklem $c = \frac{1}{\cosh t}$ der, bu yüzden $h = \frac{2t}{\cosh t}$ olur. Türev, $t \tanh t = 1$ için $0$'dır ve bunun çözümü $t = 1.1997$'dir. Bu yüzden en büyük uzaklık $1.3255$'tir. Daha küçük bir $h$ için iki çözüm vardır ve küçük olan $t$, büyük olan $c$'ye aittir.
:::

::: solution exr:fefl-omega
1. $\alpha_j = dx^j \wedge dy^j$ formları değişmelidir ve kareleri $0$'dır. Bu yüzden $\frac12 \Omega^2 = \sum_{j < k} \alpha_j \wedge \alpha_k$ olur. $\mathbb{C}^2$'de bu, $dx^1 \wedge dy^1 \wedge dx^2 \wedge dy^2$ hacim formudur. $\mathbb{C}^3$'te $\alpha_1 \wedge \alpha_2$, $\alpha_1 \wedge \alpha_3$ ve $\alpha_2 \wedge \alpha_3$ terimlerinin, yani üç terimin toplamıdır. Bunlar işaret farkıyla farklı taban formlarıdır, bu yüzden Öklid normu $\sqrt3$'tür. @thm:fefl-wirtinger gereğince kokütle $1$'dir.

2. Dört vektör ortonormaldir. $\alpha_3$ içeren terimlerde $dy^3$ bulunur ve bu, dört vektörün hepsinde $0$'dır. Birinci terimin değeri $\cos \alpha$'dır. Bu yüzden değer $\cos \alpha$'dır ve yalnızca $\alpha = 0$ için $1$ olur; orada düzlem $\mathbb{C}^2 \times \{0\}$'dır.
:::

::: solution exr:fefl-lines
İki disk tek bir noktada buluşur, bu yüzden her iki akımın da kütlesi $2 \pi$'dir. $\Omega$ formu $D_1$ üzerinde $dx^1 \wedge dy^1$, $D_2$ üzerinde $dx^2 \wedge dy^2$'dir. Bu yüzden $([\![D_1]\!] + [\![D_2]\!])(\Omega) = 2 \pi$ olur ve toplam $\Omega$ ile kalibre edilmiştir.

Fark için $\Omega' = dx^1 \wedge dy^1 - dx^2 \wedge dy^2$ olsun. $(z, w) \mapsto (z, \overline{w})$ izometrisi $\Omega$'yı $\Omega'$'ye götürür, bu yüzden $\Omega'$ de bir kalibrasyondur. $[\![D_1]\!] - [\![D_2]\!]$ üzerindeki değeri $\pi + \pi = 2 \pi$'dir.

$D_1 \cup D_2$ desteği $0$ yakınında bir yüzey değildir. Bir yüzeyde $0$'ın, $0$'ı çıkardığımızda bağlantılı kalan, istenildiği kadar küçük komşulukları vardır. Burada $0$'ın her küçük komşuluğu $D_1$'in ve $D_2$'nin parçalarına ayrılır. Bu yüzden kütleyi en küçükleyen bir akımın koboyut $2$'de bir kesişmesi olabilir.
:::

::: solution exr:fefl-code
`Box(2, 2, 2)` kutusunu ve her birinde dört kare bulunan üç yüz üzerindeki $c$ zincirini alın. `Least`, $12$ döndürür; bu, $c$'nin kendi kütlesidir.

İspat için $i \in \{1, 2, 3\}$ olsun. $c$'nin $e_i$'ye ortogonal bütün kareleri bir yüzde bulunur ve $e_i$'ye göre aynı $\sigma_i$ işaretini taşır. $w^i$, kutunun $e_i$'ye ortogonal olan her karesinde $\sigma_i$, diğer bütün karelerde $0$ olsun. Bu, $e_i$ boyunca izdüşümü ölçen sabit formdur. $D^{\mathsf T} w^i = 0$ eşitliğini sağlar, çünkü her küpün zıt işaretli böyle iki yüzü vardır. @prop:fefl-grid önermesinin 1. maddesindeki gibi, $c + Dy$'nin $e_i$'ye ortogonal olan karelerinin kütlesi en az $\sum_e w^i_e c_e = 4$'tür. Üç yön birlikte en az $12$ verir.

Küpün bu yüzlerin karşısındaki üç yüzünün, doğru işaretlerle, sınırı aynıdır ve kütlesi de $12$'dir. Bu yüzden en küçükleyen biricik değildir.
:::

::: solution exr:fefl-unimodular
$D$'nin her bloğu $D$ ile aynı özelliğe sahiptir. Bu yüzden bu türden bir $A$ kare matrisinin determinantının $0$, $1$ veya $-1$ olduğunu göstermek yeter. Büyüklük üzerinde tümevarım kullanırız. $1$ büyüklüğü için determinant, elemanın kendisidir. Daha büyük bir büyüklük için üç durum vardır.

- $A$'nın bir satırı $0$'dır. O zaman $\det A = 0$ olur.
- Bir satırın $0$'dan farklı tek bir elemanı vardır. Bu satıra göre açın. Böylece $\det A$, aynı türden daha küçük bir determinantın $\pm 1$ katıdır.
- Her satırda bir $1$ ve bir $-1$ vardır. O zaman sütunların toplamı $0$'dır, bu yüzden $\det A = 0$ olur.

$A$ tekil olmayan bir kare blok ve $b$ tam sayılı olsun. Cramer kuralı gereğince $x_i = \frac{\det A_i}{\det A}$ olur; burada $A_i$'de $i$'inci sütunun yerinde $b$ vardır. Pay tam sayıdır ve payda $\pm 1$'dir. Bu yüzden $x$ tam sayılıdır. Doğrusal programın köşeleri böyle denklemleri çözer ve bu, @prop:fefl-grid önermesinin 2. maddesi için ikinci bir gerekçedir.
:::

::: solution exr:fefl-closure-one
$K = \sup_j ( \mathbf{M}(T_j) + \mathbf{M}(\partial T_j) )$ olsun.

1. Katlılığı $p_F$ olan her $F$ ayrıtının yerine, $p_F$'nin işaretinin yönünde $|p_F|$ paralel ok koyun. $\partial P$'nin bir köşedeki katsayısı, orada biten okların sayısı eksi orada başlayan okların sayısıdır. $\partial P \ne 0$ ise katsayısı negatif olan bir köşede başlayın ve kullanılmamış okları olabildiğince uzun süre izleyin. Bu yürüyüş yalnızca katsayısı pozitif olan bir köşede durabilir. Yolu çıkarın. Sınırın kütlesi $2$ azalır ve geri kalan yine bu türden bir zincirdir. $\frac12 \mathbf{M}(\partial P)$ adımdan sonra sınır $0$'dır. O zaman kullanılmamış okları izleyen her yürüyüş başlangıcına geri döner ve hiç ok kalmayana kadar kapalı yolları çıkarırız. Her ok bir kez kullanılır, bu yüzden bütün uzunlukların toplamı $\sum_F |p_F| \varepsilon = \mathbf{M}(P)$'dir.

2. $\varepsilon = \frac1j$ ile @thm:fefl-deformation ve ondan sonraki açıklamalar gereğince $T_j = P_j + \partial R_j + S_j$ ve $\mathbf{M}(R_j) + \mathbf{M}(S_j) \le \frac{cK}{j} \to 0$ olur. Bu yüzden zayıf olarak $P_j \to T$ de olur. Bütün $P_j$'ler ortak bir yuvarın içindedir ve $K' = cK$ ile $\mathbf{M}(P_j) + \mathbf{M}(\partial P_j) \le K'$ olur. Madde 1 gereğince $P_j$, en çok $\frac12 K'$ yolun ve uzunlukları $\ell_{j,1} \ge \ell_{j,2} \ge \dots$ olan $\gamma_{j,1}, \gamma_{j,2}, \dots$ kapalı yollarının toplamıdır. Her iki listeyi de sabit yollarla doldurun. $\sum_i \ell_{j,i} \le K'$ olduğundan $\ell_{j,i} \le \frac{K'}{i}$ olur.

Her yolu $[0, 1]$ üzerinde sabit hızla parametrelendirin. Bütün bu dönüşümlerin Lipschitz sabiti $K'$'dir ve değerleri ortak bir yuvarın içindedir. @thm:asc-arzela-ascoli ve bir köşegen dizi gereğince, her $i$ için $\gamma_{j,i}$ dönüşümlerinin bir $\gamma_i$ Lipschitz dönüşümüne düzgün yakınsadığını varsayabiliriz. Diğer yolların her biri için de aynısını varsayabiliriz. Ortak bir Lipschitz sabitiyle düzgün yakınsaklık, $[\![0, 1]\!]$'in görüntülerinin zayıf yakınsamasını verir. @eq:curr-homotopy ve @eq:curr-affine-homotopy gereğince fark, kütlesi en çok $K' \sup |\gamma_{j,i} - \gamma_i|$ olan bir akımın sınırı artı uçlardaki iki kısa doğru parçasıdır.

3. $\gamma$, $x_0$ noktasından geçen $\ell$ uzunluğunda kapalı bir yol olsun ve $L_\omega$, $\omega$'nın bir Lipschitz sabiti olsun. Sabit katsayılı bir form bir fonksiyonun diferansiyelidir, bu yüzden $\gamma$ boyunca integrali $0$'dır. $\omega(x_0)$ sabit formunu çıkarın:
$$ \Big| \int_\gamma \omega \Big| = \Big| \int_\gamma \big( \omega - \omega(x_0) \big) \Big| \le L_\omega \, \ell^2 . $$
Bu yüzden $i > N$ olan kapalı yolların katkısı, her $j$ için en çok
$$ L_\omega \sum_{i > N} \ell_{j,i}^2 \le L_\omega \, \ell_{j,N+1} \, K' \le \frac{L_\omega K'^2}{N + 1} $$
kadardır. $\gamma_i$'nin uzunluğu en çok $\liminf_j \ell_{j,i}$'dir. Toplamlar için Fatou lemması gereğince $\sum_i \operatorname{length}(\gamma_i) \le K'$ olur ve aynı sınır limitlerin kuyruğu için de geçerlidir.

*Son.* $T'$, en çok $\frac12 K'$ yolun limitlerinin ve bütün $[\![\gamma_i]\!] = \gamma_{i\#} [\![0, 1]\!]$ akımlarının toplamı olsun. Bu toplam, kütle anlamında yakınsar. Madde 3 gereğince $j \to \infty$ ve $N \to \infty$ limitlerinin sırası değiştirilebilir, bu yüzden $P_j \to T'$ ve $T = T'$ olur. Her terim @prop:curr-rectifiable-image gereğince doğrultulabilirdir, bu yüzden $T$ doğrultulabilirdir. $\gamma_i$'ler kapalıdır, bu yüzden $\partial T$, diğer yolların sonlu sayıdaki uç noktalarının işaretleriyle toplamıdır. Bu yüzden $T$ integraldir.

Küçük kapalı yollar ancak sayıları ve toplam uzunlukları büyük kalsaydı dağılıp çözülebilirdi. Ama $\ell$ uzunluğundaki kapalı bir yol yalnızca $\ell^2$ ile sayılır ve limitte yok olmalarının nedeni budur.
:::

::: solution exr:fefl-two-fillings
1. $A$, $\langle T, x_3, t \rangle = 0$ olan $t \in (0, h)$ sayılarının kümesi olsun ve $A$'nın sıfır ölçülü bir küme olmadığını varsayalım. O zaman $T_1 = T \llcorner \{x_3 \le t\}$ akımının normal olduğu bir $t \in A$ vardır. Sınırı $(\partial T) \llcorner \{x_3 \le t\}$, yani işaretiyle birlikte alt çemberdir. Bu yüzden $T - T_1$ üst çemberi doldurur. $\pm dx^1 \wedge dx^2$ kalibrasyonu gereğince, yatay bir düzlemdeki bir birim çemberin bir dolgusunun kütlesi en az $\pi$'dir. Bu yüzden $\mathbf{M}(T) = \mathbf{M}(T_1) + \mathbf{M}(T - T_1) \ge 2 \pi$ olur; bu bir çelişkidir.

2. $0 < s < \frac h2$ için $T_s = T \llcorner \{ |x_3 - \frac h2| < s \}$ olsun ve $\ell(s)$, $\frac h2 + s$ ve $\frac h2 - s$'deki dilimlerin kütlelerinin toplamı olsun. Hemen hemen her $s$ için bu dilimler $1$ boyutlu integral akımlardır ve $\partial T_s$ onların farkıdır. Bunlar devirdir, çünkü $\partial T$, $x_3 = 0$ ve $x_3 = h$ düzlemlerinde yaşar. @thm:fefl-isoperimetric gereğince, kütleleri birlikte en çok $c^2 \ell(s)^2$ olan dolguları vardır. $T_s$'nin yerine bu dolguların farkını koyarsak $S_h$'nin başka bir dolgusunu elde ederiz. $T$ en küçük kütleye sahip olduğundan
$$ g(s) \le c^2 \, \ell(s)^2 . $$
@thm:curr-slicing gereğince hemen hemen her $s$ için $\ell(s) \le g'(s)$ olur. Madde 1 gereğince hemen her yerde $\ell > 0$'dır, bu yüzden $s > 0$ için $g(s) \ge \int_0^s \ell > 0$ olur. Bu yüzden $\frac{g'}{\sqrt g} \ge \frac1c$ olur; bu da hemen her yerde $(\sqrt g)' \ge \frac{1}{2c}$ demektir. $\sqrt g$ fonksiyonu artandır, bu yüzden en az türevinin integrali kadar büyür. Dolayısıyla $\sqrt{g(s)} \ge \frac{s}{2c}$ ve $\delta = \frac{1}{4c^2}$ olur.

3. $H$, $2\pi$ kütleli iki diskin kütleyi en küçüklediği $h > 0$ sayılarının kümesi olsun.

*$H$ boş değildir ve alttan $1$ ile sınırlıdır.* $h < 1$ için silindirin alanı $2 \pi h < 2 \pi$'dir, bu yüzden $h \notin H$ olur. $h \notin H$ olsun. @thm:fefl-plateau gereğince en küçük kütleli bir $T$ dolgusu vardır ve $\mathbf{M}(T) < 2\pi$ olur. $s \to \frac h2$ ile madde 2'den $\frac{\delta h^2}{4} \le 2 \pi$ elde ederiz. Bu yüzden her $h > \sqrt{8 \pi / \delta}$, $H$'ye aittir.

*$H$'nin en küçük elemanı vardır.* $h_j \in H$ ve $h_j \to h > 0$ olsun. $h_j$ için diskler, $h$ için disklere zayıf yakınsar. @cor:fefl-limits gereğince bunlar kütleyi en küçükler, bu yüzden $h \in H$ olur. Bu yüzden $H$, $(0, \infty)$ içinde kapalıdır ve bir en küçük elemanı $h_0 \ge 1$ vardır.

*İki dolgu.* $h_j \to h_0$ olan $h_j < h_0$ sayıları alın ve $T_j$, $S_{h_j}$'nin kütleyi en küçükleyen dolguları olsun. $h_j \notin H$ olduğundan $\mathbf{M}(T_j) < 2\pi$ olur. Destekler çemberlerin dışbükey örtülerinin içinde, dolayısıyla ortak bir yuvarın içindedir. @thm:fefl-compactness gereğince bir alt dizi, $\partial T = S_{h_0}$ olan bir $T$ integral akımına yakınsar. @cor:fefl-limits gereğince bu akım kütleyi en küçükler ve $\mathbf{M}(T_j) \to \mathbf{M}(T)$ olur. $h_0 \in H$ olduğundan $\mathbf{M}(T) = 2\pi$'dir.

$A$, bu yuvarın içindeki $\{ |x_3 - \frac{h_0}{2}| \le \frac{h_0}{4} \}$ kapalı kümesi olsun. Büyük $j$ için $\operatorname{supp} T_j$'nin $|x_3 - \frac{h_j}{2}| < \frac{h_0}{8}$ olan kısmını içerir. Bu yüzden madde 2 gereğince $\lVert T_j \rVert(A) \ge \frac{\delta h_0^2}{64}$ olur. @exr:curr-semicontinuity gereğince zayıf yıldız anlamında $\lVert T_j \rVert \to \lVert T \rVert$ olur ve @prop:hcov-weak-limits önermesinin 2. maddesi şunu verir:
$$ \lVert T \rVert(A) \ge \limsup_j \lVert T_j \rVert(A) \ge \frac{\delta h_0^2}{64} > 0 . $$
İki diskin $A$ içinde kütlesi yoktur. Bu yüzden $T$, $S_{h_0}$'ın en küçük kütleli, yani $2 \pi$ kütleli ikinci bir dolgusudur.
:::

::: solution exr:fefl-lean
Mathlib, `IsTotallyUnimodular` tanımını satırların ve sütunların birebir seçimleriyle yapar ve `isTotallyUnimodular_iff_fintype` birebir sözcüğünü kaldırır. `fromRows_one_isTotallyUnimodular_iff` lemması, birim matrisin satırlarının eklenebileceğini söyler. Ek matrisin bir elemanı böyle satırların bir determinantıdır, bu yüzden $0$ veya $\pm 1$'dir. $A$'nın determinantı $\pm 1$'dir, tersi de öyledir.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.TotallyUnimodular
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse

open Matrix

/-- An entry of the adjugate is a minor of `A` with the rows of `1` added. -/
theorem adjugate_mem {n : Type*} [Fintype n] [DecidableEq n]
    {A : Matrix n n ℤ} (hA : A.IsTotallyUnimodular) (i j : n) :
    A.adjugate i j ∈ Set.range SignType.cast := by
  have hB := (fromRows_one_isTotallyUnimodular_iff A).mpr hA
  have h : A.updateRow j (Pi.single i 1) =
      (fromRows A (1 : Matrix n n ℤ)).submatrix
        (fun k => if k = j then Sum.inr i else Sum.inl k) id := by
    ext k l
    by_cases hk : k = j
    · have h1 : (1 : Matrix n n ℤ) i l = if i = l then 1 else 0 :=
        Matrix.one_apply
      simp [hk, h1, Pi.single_apply, eq_comm]
    · simp [hk]
  rw [adjugate_apply, h]
  exact (isTotallyUnimodular_iff_fintype _).mp hB n _ _

theorem inv_entries {n : Type*} [Fintype n] [DecidableEq n]
    {A : Matrix n n ℤ} (hA : A.IsTotallyUnimodular) (hd : A.det ≠ 0)
    (i j : n) : A⁻¹ i j = 0 ∨ A⁻¹ i j = 1 ∨ A⁻¹ i j = -1 := by
  obtain ⟨s, hs⟩ := (isTotallyUnimodular_iff_fintype A).mp hA n id id
  obtain ⟨t, ht⟩ := adjugate_mem hA i j
  rw [submatrix_id_id] at hs
  have hu : A.det = 1 ∨ A.det = -1 := by
    rw [← hs] at hd ⊢
    cases s <;> simp at hd ⊢
  have h1 : Ring.inverse A.det * A.det = 1 :=
    Ring.inverse_mul_cancel _ (Int.isUnit_iff.mpr hu)
  have h2 : Ring.inverse A.det = 1 ∨ Ring.inverse A.det = -1 := by
    generalize Ring.inverse A.det = r at h1 ⊢
    rcases hu with h | h <;> rw [h] at h1 <;> omega
  have h3 : A⁻¹ i j = Ring.inverse A.det * A.adjugate i j := by
    rw [inv_def]
    rfl
  rw [h3, ← ht]
  rcases h2 with h | h <;> rw [h] <;> cases t <;> simp
```
:::

::: solution exr:fefl-lagrangian
$v_1, \dots, v_m$, $\mathbb{R}^{2m}$ içinde ortonormal olsun ve $A$, sütunları bunlar olan karmaşık $m \times m$ matris olsun. O zaman $\langle dz_1 \wedge \dots \wedge dz_m, v_1 \wedge \dots \wedge v_m \rangle = \det A$ olur, bu yüzden $\langle \phi, v_1 \wedge \dots \wedge v_m \rangle = \operatorname{Re} \det A$ olur.

*Kalibrasyon.* Sütunlara $\mathbb{C}$ üzerinde Gram-Schmidt yöntemini uygulayın. Yöntem her sütundan önceki sütunların bir kombinasyonunu çıkarır ve bu, determinantı değiştirmez. Yeni $w_j$ sütunları Hermitsel çarpım için ortogonaldir ve $|w_j| \le |v_j| = 1$ olur. Sütunları bunlar olan $W$ matrisi $|\det W|^2 = \det(W^* W) = \prod_j |w_j|^2$ eşitliğini sağlar. Bu yüzden $|\det A| = \prod_j |w_j| \le 1$ ve $\operatorname{Re} \det A \le 1$ olur. $\phi$ formunun katsayıları sabittir, bu yüzden kapalıdır.

*Eşitlik.* $\operatorname{Re} \det A = 1$ olsun. $|\det A| \le 1$ olduğundan $\det A = 1$ ve bütün $|w_j| = 1 = |v_j|$ olur. $v_j$ sütunu, $w_j$ ile ona ortogonal bir vektörün toplamıdır, bu yüzden $w_j = v_j$ olur. Dolayısıyla $v_j$'ler Hermitsel çarpım için ortonormaldir. Bu yüzden $A$, $\det A = 1$ olan üniter bir matristir ve $Ae_1, \dots, Ae_m$ yönlendirmesiyle $V = A(\mathbb{R}^m)$ olur.

Tersine, $U$ üniter, $\det U = 1$ ve $V = U(\mathbb{R}^m)$ olsun. Gerçek skaler çarpım, Hermitsel çarpımın gerçek kısmıdır. Bu yüzden $U$'nun sütunları $V$'nin bir ortonormal tabanıdır ve $\phi$'nin değeri $\operatorname{Re} \det U = 1$ olur.

$\phi$ için kalibre edilmiş akımlara *özel Lagranjiyen* denir. Bunları Harvey ve Lawson [@harveylawson1982] çalışmasında tanıttı.
:::
