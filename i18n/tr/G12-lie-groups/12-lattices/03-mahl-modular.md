---
title: "Modüler grup"
source: content/G12-lie-groups/12-lattices/03-mahl-modular.md
source_hash: "93280875"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G = SL(n, \mathbb{R})$ ve $\Gamma = SL(n, \mathbb{Z})$ olsun. Bu kısım $n = 2$ için $G/\Gamma$'yı betimler ve eş hacmi hesaplar. Önce $G$ üzerinde Haar ölçüsünün kolay olduğu koordinatlara ihtiyacımız vardır ve onları bütün $n$'ler için bir kerede alıyoruz. $K = SO(n)$ olsun, $A$, $a_i > 0$ ve $\det a = 1$ olan $a = \operatorname{diag}(a_1, \dots, a_n)$ köşegen matrislerinin grubu olsun ve $N$, köşegeninde $1$'ler olan üst üçgen matrislerin grubu olsun.

::: lemma lem:mahl-kan ($KAN$ koordinatlarında Haar ölçüsü) {lean="none: the proof is long and is left to a later pass"}
Her $g \in SL(n, \mathbb{R})$, $k \in K$, $a \in A$, $n \in N$ ile tek bir biçimde $g = kan$'dir. $(k, a, n) \mapsto kan$ dönüşümü, $K \times A \times N$'den $G$'ye bir homeomorfizmadır. $G$'nin bir Haar ölçüsü şudur:
$$ d\mu_G(kan) = \rho(a) \, dk \, da \, dn , \qquad \rho(a) = \prod_{i < j} \frac{a_i}{a_j} , $$ {#eq:mahl-kan}
burada $dk$ ve $da$, $K$ ve $A$'nın Haar ölçüleridir ve $dn = \prod_{i < j} dn_{ij}$'dir.
:::

::: proof
$v_1, \dots, v_n$, $g$'nin sütunları olsun. Gram-Schmidt yöntemi, şunu sağlayan ortonormal $k_1, \dots, k_n$ vektörlerini ve $a_i > 0$, $n_{ij}$ sayılarını verir:
$$ v_j = a_jk_j + \sum_{i < j} a_in_{ij}k_i . $$ {#eq:mahl-gram}
Bu, $g = kan$'dir. Çarpanlar biriciktir ve $g$'ye sürekli olarak bağlıdır. Ayrıca $\det k = \pm 1$'in işareti $\det g = 1$'in işaretidir, dolayısıyla $k \in K$ ve $\det a = 1$'dir.

$B = AN$ olsun. $K \times B$ grubu $G$ üzerinde $(k, b)\cdot g = kgb^{-1}$ ile etki eder. Birinci kısım gereğince bu etki geçişlidir ve yalnızca birim elemanın bir sabit noktası vardır, dolayısıyla $G$ üzerinde bir çarpan farkıyla bir tek değişmez Radon ölçüsü vardır. $G$ grubu unimodülerdir (@prop:lhaa-unimodular), dolayısıyla $\mu_G$ böyle bir ölçüdür. $\rho(a) \, dk \, da \, dn$'nin de böyle bir ölçü olduğunu gösteriyoruz. $K$ altında değişmezdir. $n' \in N$ ile sağdan çarpma, $n$'nin yerine $nn'$ koyar. Yeni $n_{ij} + n'_{ij} + \sum_{i < l < j} n_{il}n'_{lj}$ elemanı, $n_{ij}$ ile, aynı satırda köşegene daha yakın olan elemanların bir fonksiyonunun toplamıdır, dolayısıyla $dn$ değişmez. $a' \in A$ ile sağdan çarpma $kana' = k(aa')(a'^{-1}na')$ verir. $n_{ij}$ elemanı $a'_j/a'_i$ çarpanını, dolayısıyla $dn$, $\rho(a')^{-1}$ çarpanını alır ve $\rho(aa') = \rho(a)\rho(a')$ onu götürür.
:::

$1 \le i < n$ için $t_i = a_i/a_{i + 1}$ sayıları $A$ üzerinde koordinatlardır. $A$'yı $n - 1$ tane $(0, \infty)$ grubunun çarpımıyla özdeşlerler, dolayısıyla $da = \prod_i dt_i/t_i$ alabiliriz. $\rho$'da $t_l$ sayısı, $i \le l < j$ olan her çift için bir kez ortaya çıkar, dolayısıyla $\rho(a) = \prod_l t_l^{l(n - l)}$'dir.

Şimdi $n = 2$ olsun. $x = n_{12}$ ve $y = a_2/a_1 = 1/t_1$ yazın. $a_1a_2 = 1$ olduğundan $a_1 = y^{-1/2}$ ve $a_2 = y^{1/2}$'dir. Dolayısıyla
$$ d\mu_G = t_1 \, dk \, \frac{dt_1}{t_1} \, dx = dk \, \frac{dx \, dy}{y^2} , $$ {#eq:mahl-hyperbolic}
burada $K$'nin kütlesi $1$'dir. Taban $v_1 = y^{-1/2}k_1$, $v_2 = y^{-1/2}(xk_1 + yk_2)$'dir. Vektörleri karmaşık sayılar olarak okursak $v_2/v_1 = x + iy$'dir. Demek ki üst yarı düzlemin $\tau(g) = v_2/v_1$ noktası tabanın biçimidir ve $K$ tabanı döndürür.

$\gamma = \begin{pmatrix} p & q \\ r & s \end{pmatrix} \in \Gamma$ olsun. $g\gamma$'nın sütunları $pv_1 + rv_2$ ve $qv_1 + sv_2$'dir, dolayısıyla
$$ \tau(g\gamma) = \frac{s\,\tau(g) + q}{r\,\tau(g) + p} . $$ {#eq:mahl-moebius}
Böylece $\tau \mapsto (s\tau + q)/(r\tau + p)$ dönüşümlerinin yarı düzlemdeki yörüngeleri, $g\mathbb{Z}^2$ kafeslerinin biçimleridir. Böyle her $\Lambda$'nın tek bir yörüngesi vardır ve problem, her yörüngede tek bir nokta seçmektir. @fig:mahl-modular bu seçimi gösterir.

::: theorem thm:mahl-modular (Modüler grup bir kafestir) {lean="none: Mathlib has the fundamental domain, but not its finite measure"}
$\mathcal{F} = \{ \tau : \operatorname{Im}\tau > 0, \; |\tau| \ge 1, \; |\operatorname{Re}\tau| \le \frac12 \}$ olsun.

1. $SL(2, \mathbb{Z})$'nin üst yarı düzlemdeki her yörüngesi $\mathcal{F}$ ile kesişir.
2. $\tau$, $\mathcal{F}$'nin bir iç noktasıysa ve $\gamma \in SL(2, \mathbb{Z})$ altındaki görüntüsü $\mathcal{F}$'deyse $\gamma = \pm I$'dır.
3. $\mathcal{F}$'nin $dx \, dy/y^2$'ye göre alanı $\pi/3$'tür.
4. $SL(2, \mathbb{Z})$, $SL(2, \mathbb{R})$'de bir kafestir. @eq:mahl-hyperbolic ölçüsüyle eş hacmi $\pi/6$'dır. Kafes kokompakt değildir.
:::

::: figure fig:mahl-modular {fig=g12-mahl-modular width=0.86}
$\mathcal{F}$ bölgesi (koyu) ve $SL(2, \mathbb{Z})$ altındaki görüntülerinden bazıları. Oklar, $\mathcal{F}$'nin sınırının nasıl yapıştırıldığını gösterir: kenarlarda $\tau \mapsto \tau + 1$, yayda $\tau \mapsto -1/\tau$.
:::

::: proof
1\. $\Lambda = g\mathbb{Z}^2$ olsun ve $w_1$, $\Lambda$'nın sıfırdan farklı en kısa vektörlerinden biri olsun. İlkeldir, dolayısıyla $\Lambda$'nın bir $w_1, w_2$ tabanının birinci vektörüdür (bu, @lem:gexp-discrete lemmasının ispatında gösterilmiştir). Yönlendirme negatifse $w_2$'nin işaretini değiştirin. Sonra $\tau' = w_2/w_1$ için $|\operatorname{Re}\tau'| \le \frac12$ olacak biçimde $w_2$'ye $w_1$'in bir katını ekleyin. $|w_2| \ge |w_1|$ olduğundan $|\tau'| \ge 1$'dir, dolayısıyla $\tau' \in \mathcal{F}$'dir. $\Lambda$'nın iki pozitif tabanından biri ötekinden $SL(2, \mathbb{Z})$'nin bir elemanıyla elde edilir.

2\. $v_1 = 1$ ve $v_2 = \tau$ olsun. $|\tau| > 1$ ve $|\operatorname{Re}\tau| < \frac12$ olduğundan $m$ ve $k \ne 0$ tam sayıları için
$$ |m + k\tau|^2 = m^2 + 2mk\operatorname{Re}\tau + k^2|\tau|^2 > m^2 - |mk| + k^2 \ge 1 . $$ {#eq:mahl-form-bound}
Demek ki $\mathbb{Z} + \mathbb{Z}\tau$ kafesinin en kısa vektörleri yalnızca $\pm 1$'dir. $w_1, w_2$, $\gamma$'nın verdiği taban olsun ve $\tau' = w_2/w_1 \in \mathcal{F}$ olsun. $>$ yerine $\ge$ konarak yapılan aynı hesap gereğince $w_1$ vektörü, $\tau'$ biçimi için en kısa vektörlerden biridir. Dolayısıyla $w_1 = \pm 1$'dir. O zaman $m \in \mathbb{Z}$ ile $w_2 = \pm(\tau + m)$ ve $\tau' = \tau + m$'dir. $|\operatorname{Re}\tau| < \frac12$ ve $|\operatorname{Re}\tau'| \le \frac12$ olduğundan $m = 0$ elde ederiz. Demek ki $\gamma = \pm I$'dır.

3\. Alan şudur:
$$ \int_{-1/2}^{1/2} \int_{\sqrt{1 - x^2}}^\infty \frac{dy}{y^2} \, dx = \int_{-1/2}^{1/2} \frac{dx}{\sqrt{1 - x^2}} = 2\arcsin\tfrac12 = \frac\pi3 . $$ {#eq:mahl-area}

4\. $F = \{ g : \tau(g) \in \mathcal{F} \}$ olsun. Madde 1 gereğince her yan kümeyle kesişir. Madde 2 gereğince, biçimi $\mathcal{F}$'nin ya da görüntülerinin sınırında olmayan bir yan küme $F$ ile tam olarak iki $\pm g$ noktasında kesişir. Sınırın ve onun sayılabilir sayıdaki görüntüsünün ölçüsü $0$'dır. Demek ki @lem:mahl-count, $\operatorname{covol}(\Gamma) = \mu_G(F)/2 = \pi/6$'yı verir.

$G/\Gamma$ kompakt olsaydı $C\Gamma = G$ olan kompakt bir $C$ kümesi olurdu. (Kapanışı kompakt olan açık kümelerin sonlu sayıda görüntüsü bölüm uzayını örter.) $|gv| \ge |v|/\lVert g^{-1} \rVert$ olduğundan, $g \in C$ ve $v \in \mathbb{Z}^2 \setminus \{0\}$ ile $|gv|$ sayılarının bir $c > 0$ alt sınırı vardır. O zaman eş hacmi $1$ olan her kafesin sıfırdan farklı bütün vektörlerinin uzunluğu $\ge c$ olurdu. Ama $\operatorname{diag}(1/t, t)\mathbb{Z}^2$'nin uzunluğu $1/t$ olan bir vektörü vardır.
:::

::: example ex:mahl-special-points (İki özel biçim)
$\mathbb{Z}^2$ kare kafesinin biçimi $\tau = i$'dir. $90°$ dönmesi, $SL(2, \mathbb{Z})$'de $i$'yi sabit bırakan, mertebesi $4$ olan bir eleman verir. *Altıgen kafesin* biçimi, $\mathcal{F}$'nin köşesi olan $\tau = \frac12 + \frac{\sqrt3}{2}i$'dir. $60°$ dönmesi mertebesi $6$ olan bir eleman verir. Öteki $-\frac12 + \frac{\sqrt3}{2}i$ köşesi, başka bir tabanla aynı kafestir. $\mathcal{F}$'nin öteki bütün noktalarında noktayı yalnızca $\pm I$ sabit bırakır (@exr:mahl-hexagonal).
:::

Kısım 12.1'in rastgele kafesinin şimdi kesin bir anlamı vardır. $X_2$ üzerindeki değişmez olasılık ölçüsü, $\lambda$ ölçüsünün $6/\pi$ katıdır. Biçiminin $\mathcal{F}$ üzerindeki yoğunluğu $\frac{3}{\pi} \, dx \, dy/y^2$'dir; yönü ise düzgün dağılımlıdır ve biçimden bağımsızdır.

::: check chk:mahl-modular
1. @eq:mahl-moebius içinde $\tau \mapsto \tau + 1$ ve $\tau \mapsto -1/\tau$ için matrisleri bulun.
2. Bütün kafeslerin ne kadarının biçimi için $\operatorname{Im}\tau > 2$'dir?
3. 2. maddenin ispatı nerede yalnızca $|\tau| \ge 1$'i değil, $|\tau| > 1$'i gerektirir?
:::
