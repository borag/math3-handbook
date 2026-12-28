---
title: "Çözümler"
source: content/N11-elliptic-equations/06-schauder-estimates/solutions.md
source_hash: "47911430"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:esc-opening
1. Orada $r g' = -1$, $0$'a gitmez. Laplasyen $-\frac{4xy}{r^2}$'dir. Sınırlıdır, ama $0$'da limiti yoktur.
2. $x_3$ ekseninin yakınında, $r^2 = x_1^2 + x_2^2$ ile $u(x_1, x_2, x_3) = x_1 x_2 \sqrt{-\log r}$.
3. Hayır. Köşegen üzerinde $\eta$ yaklaşık $\frac{1}{2s} = \frac{1}{2 |\log r|}$'dir ve hiçbir $\gamma > 0$ için bu en çok $C r^\gamma$ değildir.
4. $\partial_{11}(xy \, g) = 3xy \, \frac{g'}{r} + \frac{x^3 y}{r} \big( \frac{g'}{r} \big)'$. Eksen üzerinde $0$'dır. Köşegen üzerinde ve her yerde en çok $C s^{-1/2}$'dir. Demek ki sınırlıdır ve $0$'a gider. Yalnızca karışık türev sınırsızdır.
:::

::: answer chk:esc-spaces
1. $m = 0$ ve $m = 1$ için bütün $\gamma \le 1$'lerde, $m = 2$ için $\gamma \le \frac12$'de. $m$ mertebeli türevler $\frac52 - m$ dereceden homojendir.
2. Bir sabit. Bütün türevleri vardır ve $0$'dır.
3. $G_{r/\lambda}$ üzerinde $v(x) = u(\lambda x)$ olsun ve $\delta$'nın yerine $\delta / \lambda$ koyun. Birinci eşitsizliğin bütün terimleri $\lambda$, ikincinin bütün terimleri $\lambda^2$ çarpanını alır.
4. Son adım. $\beta = \gamma$ için supremumun $1 - \frac\beta\gamma$ üssü $0$'dır, dolayısıyla sınır küçülmez.
:::

::: answer chk:esc-campanato
1. Ortalama $0$'dır ve $J = \frac{|p|^2}{n} \int_{B_r} |x|^2 \, dx = \frac{\omega_n}{n+2} |p|^2 r^{n+2}$'dir. Üs $\gamma = 1$'dir.
2. $r < \frac12 |y|$ ise $\log |x|$'in gradyanı yuvar üzerinde en çok $\frac{2}{|y|}$'dir, dolayısıyla $\big| \log|x| - \log|y| \big| \le 1$ ve $J \le \omega_n r^n$'dir. $r \ge \frac12 |y|$ ise $B_r(y) \subset B_{3r}(0)$ ve $J \le (3r)^n J(\log|x|, B_1)$'dir.
3. Bir sabit. $r \le R_0$ için koşul $J \le M^2 R_0^{2(\gamma - 1)} r^{n+2}$ verir. $1$ üssüyle teorem gereğince $u$, küçük yuvarlar üzerinde $C M R_0^{\gamma - 1}$ sabitiyle Lipschitz'dir; $R_0 \to 0$ alın.
4. Bir sivri noktada $U_r(x)$'in ölçüsü fazla küçüktür, dolayısıyla $J$ kötü bir fonksiyon için küçüktür. $\{ 0 < x_1 < 1, \ 0 < x_2 < x_1^m \}$'de $x_1^{-\epsilon}$ fonksiyonu için $0$'da $J \le C r^{m + 1 - 2\epsilon}$'dur. $m \ge 1 + 2\gamma + 2\epsilon$ için bu en çok $C r^{2 + 2\gamma}$'dır, ama fonksiyon sınırlı değildir.
:::

::: answer chk:esc-decay
1. $\frac\pi4 r^4$ ve $\frac\pi6 r^6$. $n + 2 = 4$ olduğundan bunu birincisi gösterir.
2. $\varphi \in H_0^1(B_R)$ için, sabit bir alan çarpı $\nabla \varphi$'nin integrali $0$'dır. Demek ki $F$ ve $F$ eksi onun ortalaması aynı denklemi verir.
3. Evet. $A \theta^a \le \frac1{10}$ olan bir $\theta$ seçin. O zaman $\varphi(\theta R) \le \frac15 \varphi(R)$ ve $\varphi(\theta^k R) \le 5^{-k} \varphi(R)$'dir. Ama $r$'nin kuvveti $b$'den küçük olabilir.
4. Evet. Sabit bir matrisin çarpık kısmı zayıf biçimden düşer, dolayısıyla $A_0$'ın yerine simetrik kısmını koyabiliriz.
:::

::: answer chk:esc-interior
1. @lem:esc-iteration $b < a$ gerektirir ve burada $a = n$ ve $b = n - 2\delta$'dır.
2. $w$'nin denkleminde: $\partial_k$ türevi $a_{ij}(x_0)$'ın ötesine geçirilir.
3. $\mathbb{R}^n$ üzerinde $[D^2 u]_\gamma \le C [f]_\gamma$. Operatörün düşük mertebeli terimleri yoktur, dolayısıyla kestirim bütün $R$'ler için geçerlidir. $R^{2+\gamma}$'ya bölün.
4. $L = -\Delta$ için $u = 1$ ya da $u = x_1$.
:::

::: answer chk:esc-boundary
1. $\partial_n u$ düz yüz üzerinde $0$ değildir ve oradaki değerlerini bilmeyiz. Demek ki yansıtma onun için olanaklı değildir. Denklem $\partial_{nn} u$'yu ötekilerden verir.
2. $i, j < n$ olanlar.
3. $\tilde b_k$'ler. Bunlar, yalnızca sınırlı olan $\partial_{ij} \Psi_k$'yi içerir.
4. Uzunluğu $\ell$ olan bir aralık üzerinde $\lVert u \rVert_{C^{2,\gamma}} \le C ( \lVert f \rVert_{C^{0,\gamma}} + \lVert G \rVert_{C^{2,\gamma}} )$. $v = u - G$ için $h = f + G''$ ile $-v'' = h$'dir. Rolle teoremi gereğince $v'$'nün bir sıfırı vardır, dolayısıyla $|v'| \le \ell \sup |h|$ ve $|v| \le \ell^2 \sup |h|$'dir.
:::

::: answer chk:esc-continuity
1. Kısmi toplamları $X$'te bir Cauchy dizisi oluşturan Neumann serisinde.
2. Hayır, varsayımlardan çıkar. $L_0$, $\lVert x \rVert \le K \lVert L_0 x \rVert$ olan sınırlı, birebir ve örten bir dönüşümdür. Demek ki $Y$'deki bir Cauchy dizisi $X$'teki bir Cauchy dizisinden gelir ve yakınsar.
3. Evet. Karmaşık fonksiyonları ve $L_\tau u = -u'' - 20 \tau u$'yu alın ve $\tau$, $0$'dan $1$'e karmaşık düzlemde $\frac{\pi^2}{20}$ noktasının çevresinden dolaşarak gitsin. Bu yol üzerinde bütün $L_\tau$'ların tersi vardır ve tersin normu kompakt bir küme üzerinde sürekli bir fonksiyondur.
4. $L_t$'nin son katsayısı $(1 - t) \cdot 0 + tc$'dir.
:::

::: answer chk:esc-bootstrap
1. $\Delta \log |x| = \frac{n-2}{|x|^2}$ ve $e^u = |x|^{-2}$'dir. $|\nabla u| = \frac{2}{|x|}$'in karesi ancak ve ancak $n \ge 3$ ise integrallenebilirdir. $B_\varepsilon$'un dışındaki kısmi integrasyonda kürenin katkısı en çok $C \varepsilon^{n-1} \cdot \frac1\varepsilon \to 0$'dır.
2. $u \ne 0$ olan yerde $f$ fonksiyonu pürüzsüzdür, dolayısıyla $u$ pürüzsüzdür. $u$'nun bir sıfırının yakınında $u \in C^{1,\gamma}$ olduğunu biliriz, dolayısıyla $f(u)$, $C^{0,1/2}$'dedir ve $u \in H^2$, @exr:esc-strong gereğince $C^{2,1/2}$ sınıfındandır. Merdiven orada biter.
3. $e_n$ yönündeki kaydırma yarım yuvarın dışına çıkar ve $D_n^h w$ düz yüz üzerinde $0$ değildir.
4. Altı: $C^{1,\gamma}$, $C^{3,\gamma}$, $C^{5,\gamma}$, $C^{7,\gamma}$, $C^{9,\gamma}$, $C^{11,\gamma}$.
:::

::: answer chk:esc-computing
1. $1$ ve $\frac12$. Bir sabit salınımı değiştirmez.
2. $r \to 0$ için salınım pozitif bir sayıya gider. Demek ki oran $1$'e, logaritması $0$'a gider.
3. $L_{t+d} = L_t - d (L_0 - L_1) = (I - dE) L_t$. Tersini alın ve $(I - dE)^{-1}$ için Neumann serisini kullanın.
4. Sonuncusu dışında her adımın uzunluğu en az $\frac{1}{2M}$'dir. Demek ki en çok $2M + 1$ adım.
:::

## Alıştırmaların çözümleri

::: solution exr:esc-root
$0 \le s \le t$ için $t^\gamma - s^\gamma \le (t - s)^\gamma$'dır: $\lambda = \frac st$ ile bu, $1 \le \lambda^\gamma + (1 - \lambda)^\gamma$'dır ve $\lambda^\gamma \ge \lambda$ olduğundan geçerlidir. Demek ki $\big| |x|^\gamma - |y|^\gamma \big| \le \big| |x| - |y| \big|^\gamma \le |x - y|^\gamma$'dır. Birinci adımdaki eşitlik $\lambda = 0$ ya da $\lambda = 1$ gerektirir. Demek ki $x \ne y$ için oran, ancak ve ancak noktalardan biri $0$ ise $1$'dir.
:::

::: solution exr:esc-log
$u' = \log |x| + 1$ bütün $p < \infty$ için $L^p(-1, 1)$'dedir. Hölder eşitsizliği gereğince $|u(x) - u(y)| \le \int_y^x |u'| \, dt \le |x - y|^{1 - 1/p} \lVert u' \rVert_{L^p}$'dir. $p = \frac{1}{1 - \gamma}$ alın. Ama $\frac{u(x) - u(0)}{x} = \log |x|$ sınırlı değildir, dolayısıyla $u$ Lipschitz değildir.
:::

::: solution exr:esc-composition
$|f(u(x)) - f(u(y))| \le [f]_\beta |u(x) - u(y)|^\beta \le [f]_\beta \, [u]_\gamma^\beta \, |x - y|^{\beta\gamma}$. $[-1, 1]$ üzerinde $u = |x|^\gamma$ ve $f(s) = \min(|s|^\beta, 1)$ için $f(u) = |x|^{\beta\gamma}$ elde ederiz; @exr:esc-root ve bunun $0$'daki değeri gereğince daha büyük hiçbir üs olanaklı değildir.
:::

::: solution exr:esc-not-dense
$x > 0$ ve $0$ noktalarını karşılaştırın: $[u - v]_\gamma \ge x^{-\gamma} \, |x^\gamma - (v(x) - v(0))| \ge 1 - x^{-\gamma} |v(x) - v(0)|$. $|v(x) - v(0)| \le x \sup |v'|$ olduğundan sağ taraf $x \to 0$ için $1$'e gider. Demek ki $C^{0,\gamma}[-1, 1]$'de $u$ çevresindeki $1$ yarıçaplı yuvar $C^1$ sınıfından hiçbir fonksiyon içermez ve pürüzsüz fonksiyonlar yoğun değildir.
:::

::: solution exr:esc-product-laplacian
$\Delta(Hg) = g \, \Delta H + 2 \nabla H \cdot \nabla g + H \, \Delta g$. Burada $\Delta H = 0$'dır. $\nabla g = g' \frac xr$ ve Euler kuralı gereğince $x \cdot \nabla H = mH$ olduğundan ikinci terim $\frac{2m}{r} g' H$'dir. Üçüncüsü $H \big( g'' + \frac{n-1}{r} g' \big)$'dir. Düzlemde $H = xy$ için $n = m = 2$ ve $n - 1 + 2m = 5$'tir.

$n \ge 2$ için $r = |x|$ ile $H = x_1 x_2$ ve $g = (-\log r)^{1/2}$ alın. @prop:esc-counterexample önermesinin ispatındaki formüller gereğince $s = -\log r$ ile $|g''| + \frac1r |g'| \le C r^{-2} s^{-1/2}$'dir. Demek ki $\Delta(Hg)$, $0$'da $0$'a gider. $\partial_{12}(Hg)$'de $g$ terimi sınırsızdır, ötekilerin hepsi ise $g'$ ya da $g''$ içerir ve en çok $C s^{-1/2}$'dir.
:::

::: solution exr:esc-no-solution
$v$, $\rho \le \frac14$ ile böyle bir fonksiyon olsun. O zaman bütün $\varphi \in C_c^\infty(B_\rho)$ için $\int v \, \Delta \varphi \, dx = -\int f \varphi \, dx$'tir. @prop:esc-counterexample gereğince aynısı $u$ için de geçerlidir. Demek ki $\int (u - v) \, \Delta \varphi \, dx = 0$'dır ve Weyl lemması (@thm:plp-weyl) gereğince $u - v$, $B_\rho$'da harmoniktir. O zaman $\partial_{12} u = \partial_{12} v + \partial_{12}(u - v)$, $0$'ın yakınında sınırlıdır. Bu yanlıştır.
:::

::: solution exr:esc-interpolation-line
1. $x \in I$ olsun ve $[p, p + \delta] \subset \bar I$, $x$'i içersin. Ortalama değer teoremi gereğince onun içinde $|u'(\xi)| = \frac1\delta |u(p + \delta) - u(p)| \le \frac2\delta M_0$ olan bir $\xi$ vardır. O zaman $|u'(x)| \le |u'(\xi)| + \delta M_2$'dir. Aynı biçimde $|u''(\xi)| \le \frac2\delta M_1$ olan bir $\xi$ vardır ve $|u''(x) - u''(\xi)| \le \delta^\gamma [u'']_\gamma$'dır.
2. Birinci eşitsizliği $\delta$'nın yerine $\frac\delta4$ koyarak kullanın: $M_1 \le \frac8\delta M_0 + \frac\delta4 M_2$. O zaman ikincisi $M_2 \le \frac{16}{\delta^2} M_0 + \frac12 M_2 + \delta^\gamma [u'']_\gamma$ verir. $\frac12 M_2$'yi sola geçirin.
:::

::: solution exr:esc-liouville
Ölçeklenmiş $v(y) = u(Ry)$ fonksiyonu aynı denklemi sağlar, çünkü $A$ sabittir ve düşük mertebeli terim yoktur. Demek ki @thm:esc-interior, $v$ için, $R$'ye bağlı olmayan bir sabitle geçerlidir ve bu, $f = 0$ ile @eq:esc-interior-scaled eşitsizliğidir. Onu bir $\gamma \in (\beta, 1)$ üssüyle kullanın:
$$ [D^2 u]_{\gamma; B_{R/2}} \le C R^{-2-\gamma} \sup_{B_R} |u| \le C K R^{-2-\gamma} (1 + R)^{2 + \beta} \to 0 \qquad (R \to \infty) . $$
Demek ki $\mathbb{R}^n$ üzerinde $[D^2 u]_\gamma = 0$'dır. İkinci türevler sabittir ve $u$, derecesi en çok $2$ olan bir polinomdur.
:::

::: solution exr:esc-harmonic-decay
1. $\Delta(v^2) = 2 |\nabla v|^2 \ge 0$. Bir alt harmonik fonksiyonun $0$ çevresindeki küreler üzerindeki ortalamaları yarıçapla artar ve yuvarlar üzerindeki ortalamaları da öyle.
2. $s'(r) = \int 2 w \, \partial_r w \, d\theta = 2 r^{1-n} \int_{\partial B_r} w \, \partial_r w \, dS = 2 r^{1-n} \int_{B_r} |\nabla v|^2 \, dx$'tir, çünkü $\operatorname{div}(w \nabla w) = |\nabla v|^2$'dir. Her $\partial_i v$ harmoniktir. Demek ki 1. madde gereğince $q(r) = r^{-n} \int_{B_r} |\nabla v|^2 \, dx$ artandır ve $s'(r) = 2 r q(r)$'dir. $s(0) = 0$ olduğundan $\frac{s(r)}{r^2} = 2 \int_0^1 \tau \, q(\tau r) \, d\tau$ artandır.
3. Ortalama değer özelliği gereğince $v(0)$, $v$'nin $B_r$ üzerindeki ortalamasıdır. Demek ki
$$ J(v, B_r) = \int_0^r \rho^{n-1} s(\rho) \, d\rho = r^{n+2} \int_0^1 \tau^{n+1} \, \frac{s(\tau r)}{(\tau r)^2} \, d\tau , $$
ve son integral $r$'ye göre artandır. Ancak $q$ sabitse sabittir. O zaman $|\nabla v|^2$'nin $B_r$ üzerindeki bütün ortalamaları eşittir, dolayısıyla $\Delta |\nabla v|^2 = 2 |D^2 v|^2$, $0$'dır ve $v$, derecesi en çok $1$ olan bir polinomdur.
:::

::: solution exr:esc-uniqueness-needed
1. $t u_1$ fonksiyonlarının verileri $f = 0$ ve $G = 0$'dır, ama normları sınırlı değildir.
2. @eq:esc-global gereğince $\sup |u| \le C ( \lVert f \rVert + \lVert G \rVert )$ olduğunu göstermek yeter. Bu yanlışsa, $\sup |u_j| = 1$ olan ve $f_j$, $G_j$ verilerinin normları $0$'a giden $u_j$'ler vardır. @eq:esc-global gereğince $u_j$, $C^{2,\gamma}(\bar U)$'da sınırlıdır. @prop:esc-compact gereğince bir alt dizi $C^2(\bar U)$'da, $Lu = 0$, $\partial U$ üzerinde $u = 0$ ve $\sup |u| = 1$ olan bir $u$ fonksiyonuna yakınsar. @thm:esc-global gereğince $u \in C^{2,\gamma}(\bar U)$'dır. Bu bir çelişkidir.
:::

::: solution exr:esc-dini
1. @thm:edq-interior gereğince $u$, kompakt alt kümeler üzerinde $H^2$'dedir. $w = \partial_k u$ fonksiyonu zayıf anlamda $-\Delta w = -\operatorname{div}(-f e_k)$'yi sağlar. $J(f e_k, B_R) \le \omega_n R^n \omega(R)^2$ olduğundan @lem:esc-comparison, $k$ üzerinden toplandıktan sonra iddiayı verir.
2. $r = \theta R$ koyun ve $|B_r|$'ye bölün. O zaman $h_1^2 \le C_1 \theta^2 h_0^2 + C \theta^{-n} \omega(R)^2$'dir. $C_1 \theta^2 \le \frac14$ olan bir $\theta \le \frac12$ alın. Aynısı her $k$ için geçerlidir. Toplamak $\sum_{k \ge m} h_k \le 2 h_m + C \sum_{k \ge m} \omega(\theta^k R)$ verir. Sağdaki toplam, integral için bir toplamdır: $\omega(\theta^k R) \log \frac1\theta \le \int_{\theta^k R}^{\theta^{k-1} R} \frac{\omega(r)}{r} \, dr$. Demek ki yakınsar.
3. $K$, $B_1$'de kompakt olsun ve bütün $x_0 \in K$ için aynı $R$'yi seçin. $m_k(x_0)$ ortalama olsun. @thm:esc-campanato teoreminin ispatındaki gibi $|m_{k+1} - m_k| \le \theta^{-n/2} h_k$'dir. $h_0$ sayıları $K$ üzerinde sınırlıdır. İndirgeme bağıntısı gereğince $h_m \le 2^{-m} h_0 + C \sum_{j < m} 2^{j - m} \omega(\theta^j R)$'dir ve bu, düzgün olarak $0$'a gider. Demek ki 2. madde gereğince $\sum_{k \ge m} h_k$ kuyrukları $K$ üzerinde düzgün olarak $0$'a gider. Her $m_k$, $x_0$'a göre süreklidir, dolayısıyla limit süreklidir. Lebesgue teoremi gereğince limit hemen her yerde $D^2 u$'dur. Demek ki $u$'nun ikinci mertebeden zayıf türevleri süreklidir. Yumuşatarak $u \in C^2$ elde edilir.
:::

::: solution exr:esc-fredholm
@thm:esc-solvability gereğince $L + \sigma$, $X = \{ u \in C^{2,\gamma}(\bar U) : u = 0 \text{ şunun üzerinde: } \partial U \}$'dan $Y$'ye birebir ve örtendir ve $S \colon Y \to X$ sınırlıdır.

*$S$, $Y$ üzerinde kompakttır.* $f_j$'ler $Y$'de sınırlı olsun. O zaman $S f_j$, $C^{2,\gamma}(\bar U)$'da sınırlıdır ve bir alt dizi $C^2(\bar U)$'da yakınsar. Demek ki her $p$ için $W^{1,p}(U)$'da yakınsar. $1 - \frac np \ge \gamma$ için @thm:esm-embedding gereğince $C^{0,\gamma}(\bar U)$'da yakınsar.

*Denklem.* $u \in X$ için $Lu = f$, $(L + \sigma) u = f + \sigma u$, yani $u - \sigma S u = S f$ demektir. Tersine, bu denklemi sağlayan her $u \in Y$, $X$'tedir, çünkü $S$'nin değerleri $X$'tedir. Demek ki homojen problemin çözümleri $I - \sigma S$'nin $Y$ üzerindeki çekirdeğidir ve @thm:fred-alternative gereğince bunun boyutu sonludur.

*Alternatif.* Çekirdek $\{0\}$ ise $I - \sigma S$ örtendir. Demek ki her $f \in Y$ için $Lu = f$'nin $X$'te yalnız bir çözümü vardır. $G$ sınır değerleri için $L v = f - LG$'yi $v \in X$ ile çözün ve $u = v + G$ koyun. Çekirdek $\{0\}$ değilse teklik bütün veriler için bozulur. Demek ki iki durumdan tam olarak biri geçerlidir.
:::

::: solution exr:esc-strong
$x_0 \in B_{3/4}$'ü sabit tutun ve $g = f + \sum_{i,j} (a_{ij} - a_{ij}(x_0)) \, \partial_{ij} u$ olsun. @thm:esc-interior teoreminin ispatındaki gibi $w = \partial_k u \in H^1(B_1)$, $-\operatorname{div}(A_0 \nabla w) = -\operatorname{div}(-g e_k)$'yi sağlar. İki kısmi integrasyona, yaklaşım yoluyla, $u \in H^2$ için izin vardır. $x_0$ çevresindeki yuvarlar üzerinde
$$ J(g e_k, B_R) \le C R^{n + 2\gamma} [f]_\gamma^2 + C R^{2\gamma} \int_{B_R} |D^2 u|^2 \, dx . $$
Bu, $\nabla u$'nun yerinde $D^2 u$ olan @eq:esc-frozen-error eşitsizliğidir. $\varphi(r) = \int_{B_r} |D^2 u|^2 \, dx$ ve $\psi(r) = J(D^2 u, B_r)$ olsun ve $K = \lVert D^2 u \rVert_{L^2(B_1)} + \lVert f \rVert_{C^{0,\gamma}}$ olsun. @lem:esc-comparison lemmasının iki eşitsizliğini $k$ üzerinden toplayın. @thm:esc-divergence teoreminin ispatının 1, 2 ve 3. adımları artık sözcüğü sözcüğüne uygulanır. Önce $\varphi(r) \le C K^2 r^{n - 2\delta}$'yı, sonra $D^2 u$'nun $B_{3/4}$'te sınırlı ve sürekli olduğunu, sonra da $x_0 \in B_{1/2}$ için $\psi(r) \le C K^2 r^{n + 2\gamma}$'yı verirler. Demek ki $D^2 u$, $\bar B_{1/2}$ üzerinde $\gamma$ üssüyle Hölder süreklidir.
:::

::: solution exr:esc-neumann
1. $\varphi \in C_c^\infty(B_R)$ için $\varphi^*(x) = \varphi(x', x_n) + \varphi(x', -x_n)$ olsun. Yuvarlak parçanın yakınında sıfırdır, dolayısıyla ona izin vardır ve $\int_{B_R} \nabla v \cdot \nabla \varphi \, dx = \int_{B_R^+} \nabla v \cdot \nabla \varphi^* \, dx = 0$'dır. Çift fonksiyon olarak genişletilmişi $H^1(B_R)$'dedir, dolayısıyla @thm:plp-weyl gereğince harmoniktir.
2. Şimdi $i < n$ için $\partial_i v$ çift, $\partial_n v$ ise tek fonksiyondur. Demek ki $J(\partial_i v, B_r^+) = \frac12 J(\partial_i v, B_r)$ ve $\int_{B_r^+} |\partial_n v|^2 \, dx = \frac12 J(\partial_n v, B_r)$'dir. $\nabla v$ için @lem:esc-decay lemmasını kullanın.
3. $k < n$ ve $w = \partial_k u$ olsun. Yuvarlak parçanın yakınında sıfır olan, ama düz yüz üzerinde sıfır olmayan $\varphi$ için, düz yüze paralel olan $e_k$ yönünde kısmi integrasyon uygulayın. Bu, düz yüz üzerinde $\partial_n u = 0$ olduğundan, $\int \nabla w \cdot \nabla \varphi \, dx = -\int f \, \partial_k \varphi \, dx$ verir. Demek ki $w$, $F = -f e_k$ alanıyla zayıf Neumann koşulunu sağlar. Karşılaştırmada $z$'yi, $H^1(B_R^+)$'daki, yuvarlak parça üzerindeki izi $0$ olan fonksiyonların uzayında alın. $k < n$ olduğundan $F$'den $e_k$'nin sabit bir katı yine çıkarılabilir. Poincaré eşitsizliği bu uzayda geçerlidir: $z$'yi yansıtmayla $H_0^1(B_R)$'nin bir fonksiyonuna genişletin. $J_n$'nin yerine $J'$ konunca geri kalanı aynıdır. Düz yüzden uzaktaki yuvarlar değişiklik gerektirmez ve $\partial_{nn} u = -f - \sum_{k<n} \partial_{kk} u$'dur.
:::

::: solution exr:esc-potential
1. $\nabla \Phi(x) = -\frac{1}{n \omega_n} |x|^{-n} x$, dolayısıyla $K(x) = -\frac{1}{n \omega_n} |x|^{-n} \big( \delta_{ij} - n \frac{x_i x_j}{|x|^2} \big)$'dir. $\frac{x_i x_j}{|x|^2}$'nin bir küre üzerindeki ortalaması $\frac{\delta_{ij}}{n}$'dir.
2. $\partial_{ij} u(x) = \int \partial_i \Phi(x - y) \, \partial_j f(y) \, dy$. $B_\varepsilon(x)$'in dışında kısmi integrasyon uygulayın. Bu, $\int_{|x - y| > \varepsilon} K(x - y) f(y) \, dy$'yi ve küre üzerinde bir integrali verir. Sonuncusu $f(x)$ çarpı $\int_{\partial B_1} \partial_i \Phi \, \nu_j \, dS = -\frac{\delta_{ij}}{n}$'ye gider. 1\. madde gereğince, $R$'si büyük olan her $B_R(x)$ yuvarında $f(y)$'nin yerine $f(y) - f(x)$ koyabiliriz ve o zaman $|K(x - y)| \, |f(y) - f(x)| \le C |x - y|^{1-n}$ olduğundan $\varepsilon \to 0$'a izin vardır.
3. $\rho = |x - x'|$ ve $H = [f]_\gamma$ olsun. Son terim en çok $H \rho^\gamma$ değişir. İki integralde de $B_{2\rho}(x)$ üzerindeki parça en çok $C H \int_0^{3\rho} s^{-n + \gamma} s^{n-1} \, ds = C H \rho^\gamma$'dır; $\gamma > 0$ burada gereklidir. $x'$'teki integralde $B_R(x')$'nün yerine $B_R(x)$ koyun. Hata $R \to \infty$ için $0$'a gider, çünkü yuvarların, ölçüsü en çok $C \rho R^{n-1}$ olan farkı üzerinde $|K| \le C R^{-n}$'dir. $B_{2\rho}(x)$'in dışındaki parçaların farkı şudur:
$$ \int_{2\rho < |x - y| < R} \big( K(x - y) - K(x' - y) \big) \big( f(y) - f(x') \big) \, dy + \big( f(x') - f(x) \big) \int_{2\rho < |x - y| < R} K(x - y) \, dy . $$
Son integral $0$'dır. Birincisinde $K$'li parantez en çok $C \rho |x - y|^{-n-1}$'dir ve $|f(y) - f(x')| \le C H |x - y|^\gamma$'dır. Demek ki en çok $C H \rho \int_{2\rho}^\infty s^{\gamma - 2} \, ds = C H \rho^\gamma$'dır; $\gamma < 1$ burada gereklidir.
:::

::: solution exr:esc-kellogg
1. $z = |z| e^{i\theta}$ olsun. Poisson formülü gereğince $P = \frac{1 - |z|^2}{|e^{i(\theta + t)} - z|^2}$ ile $u(z) = \frac{1}{2\pi} \int P(z, t) \, g(\theta + t) \, dt$'dir. $\theta$ sabit tutulmak üzere $P$'nin $z$'ye göre gradyanı, $|t| \le \pi$ için en çok $C (d + |t|)^{-2}$'dir. $P$'nin $t$ üzerinden integrali $z$'ye bağlı değildir, dolayısıyla $g(\theta)$'yı çıkarabiliriz:
$$ |\nabla u(z)| \le C [g]_\gamma \int_{-\pi}^\pi \frac{|t|^\gamma}{(d + |t|)^2} \, dt \le C [g]_\gamma \, d^{\gamma - 1} . $$
Cauchy-Riemann denklemleri gereğince $|F'| = |\nabla u|$'dur.
2. $\rho = |z - z'|$ olsun. $\rho \ge \frac14$ ise iki noktayı da $0$ ile karşılaştırın. $\rho < \frac14$ ise iki noktayı da $0$'a doğru $\rho$ kadar, daha yakınsalar $0$'a taşıyın. Böyle bir yol üzerinde $|F'|$'nün integrali en çok $C [g]_\gamma \int_0^\rho t^{\gamma - 1} \, dt = C [g]_\gamma \rho^\gamma$'dır. Yeni noktaların çembere uzaklığı $d \ge \rho$, birbirlerine uzaklığı en çok $3\rho$'dur. Aralarındaki doğru parçası üzerinde $|F'| \le C [g]_\gamma \rho^{\gamma - 1}$'dir.
3. $\partial_\theta^2 u$ fonksiyonu harmoniktir ve sınır değerleri $g''$'dür. $\partial_\theta F = i z F'$ olduğundan bu fonksiyon $F_2 = -z (z F')'$'nün gerçek kısmıdır. 2\. madde gereğince $F_2$, çembere kadar $\gamma$ üssüyle Hölder süreklidir. Demek ki $|z| \ge \frac12$ için $(zF')' = -\frac{F_2}{z}$'nin de bu özelliği vardır. O zaman $zF'$ orada Lipschitz'dir, dolayısıyla $F'' = \frac1z \big( (zF')' - F' \big)$ Hölder süreklidir. $u$'nun ikinci türevleri $\pm \operatorname{Re} F''$ ve $-\operatorname{Im} F''$'dür.
:::

::: solution exr:esc-gradient-exponent
1. Denklem $\frac1r (r A g')' = \frac{A g}{r^2}$'dir. $m_j = 1 + \frac j2$ olsun. $r^{j/2 - 1}$'in katsayıları $m_j ( m_j \alpha_j + m_{j-1} \alpha_{j-1} ) = \alpha_j + \alpha_{j-1}$ verir, dolayısıyla
$$ \alpha_j = \frac{1 - m_j m_{j-1}}{m_j^2 - 1} \, \alpha_{j-1} , \qquad \alpha_1 = -\frac25 , \quad \alpha_2 = \frac{4}{15} . $$
Demek ki $\partial_1 u = g' \cos^2 \theta + \frac gr \sin^2 \theta = 1 - \frac25 r^{1/2} \big( 1 + \frac12 \cos^2 \theta \big) + \dots$'dır. Gradyanın üssü, @thm:esc-divergence teoremindeki gibi, katsayının $\frac12$ üssüdür ve daha büyük bir üs yoktur.
2. Serinin $60$ terimiyle:

| $k$ | $2$ | $4$ | $6$ | $8$ | $10$ | $12$ |
| --- | --- | --- | --- | --- | --- | --- |
| üs | $0.324$ | $0.398$ | $0.445$ | $0.471$ | $0.485$ | $0.493$ |

Limit $\frac12$'dir, ama yakınsama yavaştır. Serinin bir sonraki terimi yalnızca $r^{1/2}$ çarpanıyla daha küçüktür. Demek ki $2^{-k}$ ölçeğindeki hata yaklaşık $2^{-k/2}$ çarpı bir sabittir ve $k = 4$ için $0.1$'dir. $k$'den $k + 2$'ye geçerken hata neredeyse $2$'ye bölünür. Bu, limiti tek bir değerden daha iyi gösterir.
:::

::: solution exr:esc-lean-scales
$C = y_0 + \frac{B}{\sigma - \theta}$ olsun. O zaman $\theta C + B \le \sigma C$'dir ve iddia tümevarımla çıkar.

```lean
import Mathlib

theorem scales_decay {y : ℕ → ℝ} {θ σ B : ℝ} (hθ : 0 ≤ θ) (hσ : θ < σ)
    (hB : 0 ≤ B) (h₀ : 0 ≤ y 0) (h : ∀ k, y (k + 1) ≤ θ * y k + B * σ ^ k) (k : ℕ) :
    y k ≤ (y 0 + B / (σ - θ)) * σ ^ k := by
  have hd : 0 < σ - θ := sub_pos.mpr hσ
  have hs : 0 < σ := hθ.trans_lt hσ
  have hq : 0 ≤ B / (σ - θ) := div_nonneg hB hd.le
  have hC : θ * (y 0 + B / (σ - θ)) + B ≤ (y 0 + B / (σ - θ)) * σ := by
    have e : B / (σ - θ) * (σ - θ) = B := div_mul_cancel₀ B hd.ne'
    nlinarith [mul_nonneg h₀ hd.le]
  induction k with
  | zero => simpa using hq
  | succ k ih =>
    calc y (k + 1) ≤ θ * y k + B * σ ^ k := h k
      _ ≤ θ * ((y 0 + B / (σ - θ)) * σ ^ k) + B * σ ^ k := by gcongr
      _ = (θ * (y 0 + B / (σ - θ)) + B) * σ ^ k := by ring
      _ ≤ (y 0 + B / (σ - θ)) * σ * σ ^ k := by gcongr
      _ = (y 0 + B / (σ - θ)) * σ ^ (k + 1) := by ring
```
:::
