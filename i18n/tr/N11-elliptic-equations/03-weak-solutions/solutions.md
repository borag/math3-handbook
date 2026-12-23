---
title: "Çözümler"
source: content/N11-elliptic-equations/03-weak-solutions/solutions.md
source_hash: "0f338877"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ewk-opening
1. Direnç $\frac58 + \frac12 = \frac98$'dir, dolayısıyla $q = \frac89$'dur.
2. $u = 1 - x$. Akısı birinci katmanda $1$, ikincide $4$'tür. Demek ki ek yerinde yoktan ısı var olması gerekirdi.
3. $A u'$ sabittir, dolayısıyla $q = \big( \int_0^1 \frac{dt}{A(t)} \big)^{-1}$ ile $u(x) = 1 - q \int_0^x \frac{dt}{A(t)}$'dir.
:::

::: answer chk:ewk-definition
1. $A\xi \cdot \xi = |\xi|^2$'dir, çünkü çarpık simetrik kısım $0$ verir. Demek ki $a_0 = 1$'dir. $|A\xi|^2 = 10 |\xi|^2$'den $a_1 = \sqrt{10}$ elde ederiz.
2. Hayır. $0$'ın yakınında $|x| \ge a_0$ olan bir $a_0 > 0$ yoktur.
3. Evet, çünkü $\nabla u = 0$'dır. Sınırlı $U$ için sabitlerden yalnızca $0$, $H_0^1(U)$'dadır (@exr:esb-one), dolayısıyla başka hiçbir sabit Dirichlet problemini çözmez.
4. $U_i$'deki diverjans teoremi, $\partial U_i$'nin tamamı üzerinde bir integral verir. $\partial U$ üzerindeki parça $0$'dır, çünkü $\varphi$ orada $0$'dır.
:::

::: answer chk:ewk-dual
1. $v(0) = \int_{-1}^0 v' \, dx$'tir, dolayısıyla $F = \mathbf{1}_{(-1, 0)}$'dır. Çözüm $u = \frac{1 - |x|}{2}$'dir.
2. $a < 1$ için. $H_0^1(-1, 1)$'deki fonksiyonlar $C \lVert v \rVert_{H^1}$ ile sınırlıdır ve $|x|^{-a}$ integrallenebilirdir. $a \ge 1$ için integral $v = 1 - |x|$ için ıraksar.
3. $-\Delta u$ fonksiyonelinin $u$'daki değeri $\int_U \nabla u \cdot \nabla u \, dx$'tir. Normunun tanımını kullanın.
:::

::: answer chk:ewk-existence
1. $\beta = \frac92$'dir. Ama $u \in H_0^1(0, 1)$ için $\int_0^1 u' u \, dx = 0$'dır, dolayısıyla $a(u, u) = \lVert u' \rVert^2$'dir ve kaydırma gerekmez.
2. Bir $\varphi \ne 0$ test fonksiyonu için $u_R(x) = \varphi(\frac xR)$ olsun. O zaman $\lVert \Delta u_R \rVert_{H^{-1}} \le \lVert \nabla u_R \rVert = \frac1R R^{n/2} \lVert \nabla \varphi \rVert$, ama $\lVert u_R \rVert = R^{n/2} \lVert \varphi \rVert$'dir. $R \to \infty$ olsun.
3. $w = u_1 - u_2$'nin denklemini $w$ ile test edin: $a_0 \lVert \nabla w \rVert^2 \le \lVert f_1 - f_2 \rVert \lVert w \rVert \le \lVert f_1 - f_2 \rVert \, \frac d\pi \lVert \nabla w \rVert$. Demek ki $\lVert \nabla w \rVert \le \frac{d}{\pi a_0} \lVert f_1 - f_2 \rVert$'dir.
:::

::: answer chk:ewk-fredholm
1. Sağ tarafı $0$ olan denklemin çözümleri $\sin 2\pi x$'in katlarıdır. Bunlar $m \ne 2$ için $\sin m\pi x$'e ortogonaldir. Demek ki $2$ dışındaki bütün $m$'ler için.
2. Evet, çünkü $\dim N^* = \dim N$'dir.
3. $H_0^1(U)$'nun $L^2(U)$ içine içermesinin kompakt olması için.
4. $u \in N$ ise $0 = a(u, u) = \lVert u' \rVert^2$'dir, dolayısıyla $u = 0$'dır. @thm:ewk-fredholm teoreminin birinci iddiasını kullanın.
:::

::: answer chk:ewk-conditions
1. $f |B_R| + |\partial B_R| = 0$, $f = -\frac nR$ verir. Çözümler $u = \frac{|x|^2}{2R} + t$'dir.
2. $u = \frac{x(1 - x)}{2} + \frac{1}{2\kappa}$. $\kappa \to \infty$ için bu, Dirichlet probleminin çözümüne yakınsar. $\kappa \to 0$ için sınırsız büyür, çünkü Neumann probleminin $f = 1$ için çözümü yoktur.
3. $f$'nin yuvarların her biri üzerindeki integrali $0$ olmalıdır.
:::

::: answer chk:ewk-energy
1. $\ell(u) = a(u, u)$'dur, dolayısıyla $J(u) = -\frac12 a(u, u) \le 0$'dır.
2. İspat $a_0 \lVert \nabla (u_k - u) \rVert \le \lVert (A - A_k) \nabla u \rVert = \delta_k \lVert \nabla u \rVert$ verir.
3. Cauchy-Schwarz eşitsizliği gereğince $1 = \big( \int_0^1 A^{1/2} A^{-1/2} \, dy \big)^2 \le \int_0^1 A \, dy \cdot \frac{1}{A_h}$'dir. Eşitlik yalnızca $A$ hemen her yerde sabitse sağlanır.
:::

::: answer chk:ewk-plate
1. $|D^2 u|^2 = 8$ ve $\Delta u = 0$'dır, dolayısıyla integraller $8\pi$ ve $0$'dır. $u$ fonksiyonu diskin $H_0^2$ uzayında değildir.
2. $24 u'' = 2 - 12x + 12x^2$, $x = \frac12 \pm \frac{\sqrt3}{6}$ için, yani $0.211$ ve $0.789$'da $0$'dır.
3. Evet. $n = 2$ için $H_0^2(U)$'daki fonksiyonlar süreklidir ve $\sup |v| \le C \lVert v \rVert_{H^2(U)}$'dur (@thm:esm-embedding). Demek ki bir levha tek bir noktada yük taşıyabilir.
:::

::: answer chk:ewk-fem
1. $e = u - u_V$ olsun. $\varphi_i$ taban fonksiyonu için $0 = \int_0^1 e' \varphi_i' \, dx = \frac{e(p_i) - e(p_{i-1})}{p_i - p_{i-1}} - \frac{e(p_{i+1}) - e(p_i)}{p_{i+1} - p_i}$ elde ederiz. Demek ki $e$'nin doğrusal interpolasyonunun eğimi bütün aralıklarda aynıdır. İki uçta da $0$'dır, dolayısıyla $0$'dır.
2. Köşegende $4$, eksenler yönündeki dört komşu için $-1$ ve karelerin köşegeni boyunca olan iki komşu için $0$.
3. $D(u - u_\mathcal{T}, u_\mathcal{T}) = 0$'dır, dolayısıyla $\lVert \nabla u \rVert^2 = \lVert \nabla u_\mathcal{T} \rVert^2 + \lVert \nabla (u - u_\mathcal{T}) \rVert^2$'dir.
:::

## Alıştırmalar

::: solution exr:ewk-form
$a(u, v) = \int_{B_1} \big( \nabla u \cdot \nabla v + (x \cdot \nabla u) v + 2uv \big) \, dx$ ve her $v \in H_0^1(B_1)$ için $a(u, v) = \int_{B_1} fv \, dx$. Test fonksiyonları için $\int (x \cdot \nabla u) u \, dx = \frac12 \int x \cdot \nabla (u^2) \, dx = -\frac n2 \int u^2 \, dx$'tir ve yoğunluk gereğince bu $H_0^1(B_1)$'de geçerlidir. Demek ki $a(u, u) = \lVert \nabla u \rVert^2 + (2 - \frac n2) \lVert u \rVert^2$'dir. $n \le 4$ için bu en az $\lVert \nabla u \rVert^2$'dir. @eq:ewk-poincare eşitsizliğini kullanın.
:::

::: solution exr:ewk-matrix
Özdeğerler $(1, 1)$ için $3$ ve $(1, -1)$ için $1$'dir. $A$ simetriktir, dolayısıyla $a_0 = 1$ ve $a_1 = 3$'tür. Elipsin yarı eksenleri $(1, 1)$ boyunca $\frac{1}{\sqrt3}$ ve $(1, -1)$ boyunca $1$'dir. $\nabla u$, $(1, 1)$'e paralelse akı en büyüktür ve eğimin üç katıdır.
:::

::: solution exr:ewk-three-layers
Dirençler $0.2$, $5$ ve $0.2$'dir, toplam $5.4$. Demek ki $q = \frac{20}{5.4} = 3.70$ W/m²'dir. Sıcaklık her tuğla katmanında $0.74$ düşer. Ek yerleri $19.26$ ve $0.74$ derecedir. Yalnızca tuğladan bir duvarın kalınlığı $5.4 \cdot 0.5 = 2.7$ m olmalıdır.
:::

::: solution exr:ewk-neumann-line
Koşul $\frac13 + k + 1 = 0$'dır, dolayısıyla $k = -\frac43$'tür. O zaman $u' = \frac{4x - x^3}{3}$'tür, $x = 1$'de $1$'dir ve herhangi bir $t$ sabitiyle $u = \frac{2x^2}{3} - \frac{x^4}{12} + t$'dir.
:::

::: solution exr:ewk-classical
$v \in C_c^\infty(U)$ için kısmi integrasyon $\int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx$ verir. Demek ki her $v$ için $\int_U (Lu - f) \, v \, dx = 0$'dır. @prop:lcvx-function-determined gereğince hemen her yerde $Lu - f = 0$'dır. Bu fonksiyon süreklidir, dolayısıyla her yerde $0$'dır.
:::

::: solution exr:ewk-drift
$u \in C_c^\infty(U)$ için $\int_U (b \cdot \nabla u) \, u \, dx = \frac12 \int_U b \cdot \nabla(u^2) \, dx = -\frac12 \int_U (\operatorname{div} b) \, u^2 \, dx$'tir. İki taraf da $H^1(U)$'da süreklidir, dolayısıyla bu $u \in H_0^1(U)$ için geçerlidir. Buradan
$$ a(u, u) \ge a_0 \lVert \nabla u \rVert^2 + \int_U \big( c - \tfrac12 \operatorname{div} b \big) u^2 \, dx \ge a_0 \lVert \nabla u \rVert^2 . $$
@eq:ewk-poincare ile form koersiftir ve @thm:hilb-lax-milgram uygulanır. $\operatorname{div} b = 0$ olan bir akış hacimleri korur. Isıyı başka yerlere taşır, ama $u^2$'nin integralini değiştirmez.
:::

::: solution exr:ewk-dual
*Madde 1.* Sınırlı $U$ için $D$ iç çarpımı, @eq:ewk-poincare gereğince, $H_0^1(U)$ üzerinde $H^1(U)$ normuna denk olan bir norm verir. Demek ki $H_0^1(U)$, $D$ ile bir Hilbert uzayıdır ve $\ell$ onun üzerinde sınırlıdır. @thm:hilb-riesz-frechet gereğince öyle bir $w$ vardır ki her $v$ için $\ell(v) = D(w, v)$ olur. $F = \nabla w$ alın.

*Madde 2.* $\ell(v) = D(w, v)$ denklemi $-\Delta w = \ell$ olduğunu söyler. Başka herhangi bir $F$ için $\lVert \nabla w \rVert^2 = \ell(w) = \int_U F \cdot \nabla w \, dx \le \lVert F \rVert \, \lVert \nabla w \rVert$'dir. Demek ki $\lVert \nabla w \rVert \le \lVert F \rVert$'dir.
:::

::: solution exr:ewk-disc
İki fonksiyon da harmoniktir. Çember üzerinde süreklilik $\gamma = 1 + \beta$ verir. Radyal türevler içeride $\gamma \cos \theta$, dışarıda $(1 - \beta) \cos \theta$'dır, dolayısıyla $k\gamma = 1 - \beta$'dır. Buradan
$$ \gamma = \frac{2}{1 + k} , \qquad \beta = \frac{1 - k}{1 + k} . $$
@prop:ewk-transmission gereğince $u$, $R > 1$ olan her $B_R$ yuvarında bir zayıf çözümdür. Diskteki akı, uzaktaki akının $k\gamma = \frac{2k}{1 + k}$ katıdır. $k \to \infty$ için bu çarpan $2$'ye yakınsar. O zaman diskin sıcaklığı sabit ve $0$'dır ve akı çizgileri diske dik açıyla ulaşır.
:::

::: solution exr:ewk-compact-solution
$w_k = u_k - u$ olsun. Zayıf yakınsak diziler sınırlıdır, dolayısıyla @thm:ewk-fredholm teoreminin son iddiası gereğince $\lVert w_k \rVert_{H^1(U)} \le C \lVert f_k - f \rVert \le C'$'dür. Her alt dizinin, $H_0^1(U)$'da zayıf olarak ve $L^2(U)$ normunda bir $w$'ye yakınsayan bir alt dizisi vardır. $v \in H_0^1(U)$ için $a(w_k, v) = \int_U (f_k - f) v \, dx \to 0$'dır, dolayısıyla $a(w, v) = 0$ ve $w = 0$'dır. Demek ki bütün dizi için $L^2(U)$'da $w_k \to 0$ olur. @lem:ewk-energy gereğince
$$ \frac{a_0}{2} \lVert \nabla w_k \rVert^2 \le \int_U (f_k - f) \, w_k \, dx + \beta \lVert w_k \rVert^2 \to 0 . $$
:::

::: solution exr:ewk-mixed
*Madde 1.* Böyle bir $C$ yoksa $\lVert v_j \rVert = 1$ ve $\lVert \nabla v_j \rVert \to 0$ olan $v_j \in V$'ler vardır. @thm:esm-rellich-kondrachov gereğince bir alt dizi $L^2(U)$'da yakınsar. $\nabla v_j \to 0$ olduğundan bu alt dizi $H^1(U)$'da, $\nabla v = 0$ ve $\lVert v \rVert = 1$ olan bir $v$ fonksiyonuna yakınsar. $U$ bağlantılıdır, dolayısıyla $v$ bir $t \ne 0$ sabitidir. İz süreklidir, dolayısıyla $\Gamma_0$ üzerinde hemen her yerde $t = Tv = 0$'dır. Bu bir çelişkidir.

*Madde 2.* $T$ sürekli olduğundan $V$, $H^1(U)$'nun kapalı bir alt uzayıdır. Form, 1. madde gereğince $V$ üzerinde koersiftir ve sağ taraf @thm:esb-trace gereğince sınırlı bir fonksiyoneldir. @thm:hilb-lax-milgram teoremini kullanın. Pürüzsüz bir çözüm $\Gamma_0$ üzerinde $u = 0$'ı ve $\partial U$'nun geri kalanında $A \nabla u \cdot \nu = h$'yi sağlar.
:::

::: solution exr:ewk-robin
*Madde 1.* $u \in H^1(U)$ için $\lVert u \rVert^2 \le C \big( \lVert \nabla u \rVert^2 + \int_{\partial U} \kappa u^2 \, dS \big)$ olduğunu göstermek yeterlidir. Aksi hâlde, parantezi $0$'a yakınsatan ve $\lVert v_j \rVert = 1$ olan $v_j$'ler vardır. @exr:ewk-mixed alıştırmasındaki gibi bir alt dizi $H^1(U)$'da bir $t \ne 0$ sabitine yakınsar. O zaman $t^2 \int_{\partial U} \kappa \, dS = 0$'dır, dolayısıyla hemen her yerde $\kappa = 0$'dır; bu bir çelişkidir.

*Madde 2.* $a(u, v) = \int_U A \nabla u \cdot \nabla v \, dx$ olsun. $1$ sabiti için 1. madde gereğince şu koşulu sağlayan bir $\gamma > 0$ vardır:
$$ a(v, v) + \int_{\partial U} v^2 \, dS \ge \gamma \lVert v \rVert_{H^1(U)}^2 , \qquad v \in H^1(U) . $$
$\kappa \ge 1$ için $u_\kappa$ test fonksiyonu $\gamma \lVert u_\kappa \rVert_{H^1(U)}^2 \le \lVert f \rVert \lVert u_\kappa \rVert$ verir. Demek ki $u_\kappa$'lar $H^1(U)$'da sınırlıdır ve $\kappa \int_{\partial U} u_\kappa^2 \, dS \le C$'dir. Herhangi bir $\kappa \to \infty$ dizisi alın. $u_\kappa$'nın bir alt dizisi bir $u$'ya zayıf yakınsar ve izler $Tu$'ya zayıf yakınsar. Ama izler $0$'a yakınsar, dolayısıyla $u \in H_0^1(U)$'dur. $v \in H_0^1(U)$ için $a(u_\kappa, v) = \int_U fv \, dx$'tir ve limitte $a(u, v) = \int_U fv \, dx$ olur. Demek ki $u$ Dirichlet problemini çözer. $w = u_\kappa - u$ olsun. $a(u_\kappa, u) = a(u, u) = \int_U fu \, dx$ ile
$$ a(w, w) + \kappa \int_{\partial U} u_\kappa^2 \, dS = \int_U f u_\kappa \, dx - a(u, u_\kappa) \to \int_U fu \, dx - a(u, u) = 0 . $$
Soldaki iki terim de en az $0$'dır ve $Tw = Tu_\kappa$'dır. Demek ki $\gamma \lVert w \rVert_{H^1(U)}^2 \to 0$ olur. Limit her dizi için aynıdır.
:::

::: solution exr:ewk-weak-coefficients
*Madde 1.* @eq:ewk-average için verilen ispat, $B$'nin yerine konan her sınırlı periyodik fonksiyon için işler. Ortalaması $0$ olan $\sin 2\pi y$ için $A_k \rightharpoonup 1$ verir. Şimdi @prop:ewk-harmonic-mean önermesini $\varepsilon = \frac1k$ ve $A(y) = 1 + \frac12 \sin 2\pi y$ ile kullanın. Burada
$$ \frac{1}{A_h} = \int_0^1 \frac{dy}{1 + \frac12 \sin 2\pi y} = \frac{1}{\sqrt{1 - \frac14}} = \frac{2}{\sqrt3} . $$

*Madde 2.* $L^2(0, 1)$'de $u_k' \to u'$ olsun. Her sürekli $g$ için
$$ \int_0^1 A_k u_k' g \, dx = \int_0^1 A_k (u_k' - u') g \, dx + \int_0^1 A_k u' g \, dx \to \int_0^1 u' g \, dx . $$
Ama düzgün olarak $A_k u_k' \to \frac{\sqrt3}{2} u'$ olur. Demek ki $u' = \frac{\sqrt3}{2} u'$'dür, buradan $u' = 0$, $u = 0$ ve $f = 0$ çıkar.
:::

::: solution exr:ewk-critical-potential
*Madde 1.* $2^* = \frac{2n}{n - 2}$ olsun. O zaman $\frac2n + \frac{1}{2^*} + \frac{1}{2^*} = 1$'dir. Hölder eşitsizliği ve $0$ ile genişletmeler için @thm:esm-sobolev, $\int_U |cuv| \, dx \le \lVert c \rVert_{L^{n/2}} \lVert u \rVert_{L^{2^*}} \lVert v \rVert_{L^{2^*}} \le K^2 \lVert c \rVert_{L^{n/2}} \lVert \nabla u \rVert \lVert \nabla v \rVert$ verir.

*Madde 2.* $c_k$, $|c| > k$ olan yerde $c$, başka yerde $0$ olsun. Baskın yakınsaklık gereğince $\lVert c_k \rVert_{L^{n/2}} \to 0$ olur. Demek ki
$$ \int_U |c| u^2 \, dx \le \int_U |c_k| u^2 \, dx + k \lVert u \rVert^2 \le K^2 \lVert c_k \rVert_{L^{n/2}} \lVert \nabla u \rVert^2 + k \lVert u \rVert^2 . $$
$k$'yi $K^2 \lVert c_k \rVert_{L^{n/2}} \le \varepsilon$ olacak biçimde seçin ve $C_\varepsilon = k$ alın. $\varepsilon = \frac{a_0}{2}$ için $\beta = C_\varepsilon$ ile @eq:ewk-energy eşitsizliğini elde ederiz. @thm:ewk-fredholm teoreminin ispatı yalnızca bu kestirimi ve formun sınırlılığını kullanır, dolayısıyla geçerli kalır.

*Madde 3.* $|x|^{-s} \in L^{n/2}(B_1)$, ancak ve ancak $\frac{sn}{2} < n$, yani $s < 2$ ise sağlanır.
:::

::: solution exr:ewk-poisson-ratio
*Madde 1.* $V$, $H^2(U)$'nun kapalı bir alt uzayıdır ve form sınırlıdır. $u \in V$ ve $v \in C_c^\infty(U)$ için $\int_U \nabla u \cdot \nabla v \, dx = -\int_U v \, \Delta u \, dx$'tir ve yoğunluk gereğince bu $v = u$ için geçerlidir. Demek ki $\lVert \nabla u \rVert^2 \le \lVert u \rVert \lVert \Delta u \rVert \le \frac d\pi \lVert \nabla u \rVert \lVert \Delta u \rVert$'dur. $|\Delta u| \le \sqrt2 \, |D^2 u|$ ve @eq:ewk-poincare ile birlikte bu, $\lVert u \rVert_{H^2(U)}$'yu $C \lVert D^2 u \rVert$ ile sınırlar. Formun $(u, u)$'daki değeri en az $(1 - \sigma) \lVert D^2 u \rVert^2$'dir. Demek ki koersiftir ve @thm:hilb-lax-milgram uygulanır.

*Madde 2.* $v \in V$, $\bar U$ üzerinde pürüzsüz olsun. İki kez kısmi integrasyon yapın. Çember üzerinde $v = 0$'dır, dolayısıyla orada $\nabla v = v_r \nu$'dür ve
$$ \int_U \big( \sigma \Delta u \Delta v + (1 - \sigma) D^2 u : D^2 v \big) \, dx = \int_U v \, \Delta^2 u \, dx + \int_{\partial U} \big( \sigma \Delta u + (1 - \sigma) u_{rr} \big) v_r \, dS . $$
Test fonksiyonları $\Delta^2 u = 1$ verir. O zaman çember üzerindeki integral her $v$ için $0$'dır. $r = 1$'de $\Delta u = u_{rr} + u_r$ ile koşul $u_{rr} + \sigma u_r = 0$'dır. $\Delta^2 u = 1$'in $0$'da pürüzsüz olan radyal çözümleri $\frac{r^4}{64} + \gamma r^2 + \delta$'dır. Koşul $\frac{12}{64} + 2\gamma + \sigma (\frac{4}{64} + 2\gamma) = 0$'dır, dolayısıyla $\gamma = -\frac{3 + \sigma}{32 (1 + \sigma)}$'dır. $u(1) = 0$ ile
$$ u = \frac{1}{64} \Big( r^4 - \frac{2(3 + \sigma)}{1 + \sigma} \, r^2 + \frac{5 + \sigma}{1 + \sigma} \Big) . $$
Demek ki çözüm budur, çünkü varsayım gereğince çözüm pürüzsüzdür.

*Madde 3.* Ankastre levha için $u = \frac{(1 - r^2)^2}{64}$'tür ve merkezdeki değeri $\frac{1}{64}$'tür. $\sigma = 0.3$ için mesnetli levhanın oradaki değeri $\frac{5.3}{1.3} \cdot \frac{1}{64}$'tür; bu, ötekinin $4.08$ katıdır.
:::

::: solution exr:ewk-lax-milgram
*Madde 1.* Form $\int_U uv \, dx + h \, a(u, v)$'dir. @lem:ewk-energy gereğince $(u, u)$'daki değeri en az $(1 - h\beta) \lVert u \rVert^2 + \frac{h a_0}{2} \lVert \nabla u \rVert^2$'dir, dolayısıyla $H_0^1(U)$ üzerinde koersiftir. $u$ çözümü $(1 - h\beta) \lVert u \rVert^2 \le \int_U f u \, dx \le \lVert f \rVert \lVert u \rVert$'yi sağlar.

*Madde 2.* 1\. maddeyi $h = \frac tm$ ile $m$ kez kullanın. Sınır $e^{\beta t} \lVert u_0 \rVert$'a yakınsar.

*Madde 3.* Burada $\beta = 0$'dır. $(1 + hL) w_k = (1 + h\lambda_k) w_k$'den $(1 + hL)^{-1} w_k = \frac{w_k}{1 + h\lambda_k}$ elde ederiz. Operatör sınırlıdır, dolayısıyla $u_m = \sum_k (1 + \frac{t\lambda_k}{m})^{-m} (u_0, w_k) \, w_k$'dir. Parseval özdeşliği gereğince $r = \frac{t\lambda_k}{m} > 0$ için şunu göstermek yeterlidir:
$$ 0 \le (1 + r)^{-m} - e^{-rm} \le \frac4m . $$
$q = \frac{1}{1 + r}$ ve $p = e^{-r}$ olsun. O zaman $p \le q$ ve $q - p \le q - (1 - r) = \frac{r^2}{1 + r}$'dir. Demek ki $q^m - p^m \le m (q - p) q^{m-1} \le m r^2 (1 + r)^{-m}$'dir. $m \ge 2$ için $(1 + r)^m \ge \frac{m(m - 1)}{2} r^2$'dir ve sınır $\frac{2}{m - 1} \le \frac4m$ olur. $m = 1$ için fark en çok $1$'dir.
:::

::: solution exr:ewk-garding
*Madde 1.* $\hat u(\xi) = \int u(x) e^{-2\pi i x \cdot \xi} \, dx$ ile Plancherel teoremi, $|\alpha| = |\gamma| = m$ için $\int \partial^\alpha u \, \partial^\gamma u \, dx = (2\pi)^{2m} \int \xi^{\alpha + \gamma} |\hat u|^2 \, d\xi$ verir. Demek ki $a(u, u) \ge (2\pi)^{2m} a_0 \int |\xi|^{2m} |\hat u|^2 \, d\xi$'dir. Şimdi $|\xi|^{2m} = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \xi^{2\alpha} \ge \sum_{|\alpha| = m} \xi^{2\alpha}$'dır ve bu, $a_0 |u|_m^2$'yi verir.

*Madde 2.* $K$, mertebesi $m$ olan çoklu indislerin sayısı olsun. Katsayılar düzgün süreklidir. Demek ki $|x - y| \le 2r$ için $|a_{\alpha\gamma}(x) - a_{\alpha\gamma}(y)| \le \frac{a_0}{2K}$ olan bir $r$ vardır. $y$, $u$'nun desteğinin bir noktası olsun ve katsayıların yerine $y$'deki değerlerini koyun. $a(u, u)$'daki değişim en çok $\frac{a_0}{2K} \big( \sum_\alpha \lVert \partial^\alpha u \rVert \big)^2 \le \frac{a_0}{2} |u|_m^2$'dir. 1. maddeyi kullanın.

*Madde 3.* Plancherel teoremi gereğince $\lVert u \rVert_{H^{m-1}}^2 = \int P |\hat u|^2 \, d\xi$ ve $|u|_m^2 = \int Q |\hat u|^2 \, d\xi$'dir; burada $P$, derecesi $2m - 2$ olan bir polinomdur ve $Q(\xi) \ge \sum_i \xi_i^{2m} \ge n^{1 - m} |\xi|^{2m}$'dir. Demek ki $|\xi| \to \infty$ iken $\frac PQ \to 0$ olur ve $P \le \varepsilon Q + C_\varepsilon$'dur.

*Madde 4.* $\bar U$'yu $r$ yarıçaplı sonlu sayıda yuvarla örtün. Birimin bir ayrışımı, $\bar U$'nun yakınında kareleri toplamının kareköküne bölününce, $\eta_j$'leri verir. Leibniz kuralı gereğince $\lVert R_{j\alpha} \rVert \le C \lVert u \rVert_{H^{m-1}}$ olmak üzere $\eta_j \partial^\alpha u = \partial^\alpha (\eta_j u) - R_{j\alpha}$'dır. $S = \sum_j |\eta_j u|_m^2$ olsun. Her $\delta > 0$ için bu şunu verir:
$$ |u|_m^2 = \sum_{j, \alpha} \lVert \eta_j \partial^\alpha u \rVert^2 \le (1 + \delta) S + C_\delta \lVert u \rVert_{H^{m-1}}^2 . $$
Aynı yolla, her $\eta_j u$ için 2. madde ile,
$$ a(u, u) = \sum_{j, \alpha, \gamma} \int_U a_{\alpha\gamma} \, \eta_j \partial^\alpha u \; \eta_j \partial^\gamma u \, dx \ge \sum_j a(\eta_j u, \eta_j u) - \delta S - C_\delta \lVert u \rVert_{H^{m-1}}^2 \ge \Big( \frac{a_0}{2} - \delta \Big) S - C_\delta \lVert u \rVert_{H^{m-1}}^2 . $$
Küçük $\delta$ için buradan $a(u, u) \ge \frac{3 a_0}{8} |u|_m^2 - C \lVert u \rVert_{H^{m-1}}^2$ çıkar. Şimdi 3. madde, küçük bir $\varepsilon$ ile, iddiayı test fonksiyonları için verir. İki taraf da $H^m(U)$'da süreklidir.
:::

::: solution exr:ewk-fem-order
`examples/N11/fem` paketindeki `Corner` fonksiyonu L biçimli bölgenin ağını kurar. Artışların $\frac{E_{2m} - E_m}{E_{4m} - E_{2m}}$ oranları şunlardır:

| $m$ | kare | L biçimli bölge |
| --- | --- | --- |
| $4$ | $3.61$ | $3.39$ |
| $8$ | $3.87$ | $3.35$ |
| $16$ | $3.96$ | $3.21$ |

$\lVert \nabla u \rVert^2 - E_m = \lVert \nabla (u - u_\mathcal{T}) \rVert^2$'dir. Bu, $\gamma h^2$'ye yakın olduğunda oran $4$'e yakındır. Karede oran $4$'e yakınsar. L biçimli bölgede ise düşer. Bu, hatanın $h$ mertebesinden daha büyük olduğunu ve $u$'nun $H^2$'de olmadığını düşündürür: iç köşenin yakınında $u$, Bölüm 4'ün gösterdiği gibi, $r^{2/3}$ gibi davranır. Böyle bir parçanın, karesi $h^{4/3}$ mertebesinde olan bir hatası vardır, dolayısıyla sonunda oran $2^{4/3} = 2.52$'ye yakınsar. Bu ağlarda pürüzsüz parça hâlâ baskındır.
:::

::: solution exr:ewk-lean-energy
Birinci iddia, bir karenin pozitif bir sayıya bölümüdür. İkincisi, birincisini $s = G$, $t = Bm$ ve $\varepsilon = a_0$ ile kullanır.

```lean
import Mathlib

theorem weighted_mean {s t ε : ℝ} (hε : 0 < ε) :
    s * t ≤ ε / 2 * s ^ 2 + 1 / (2 * ε) * t ^ 2 := by
  have h : ε / 2 * s ^ 2 + 1 / (2 * ε) * t ^ 2 - s * t
      = (ε * s - t) ^ 2 / (2 * ε) := by
    field_simp
    ring
  have : 0 ≤ (ε * s - t) ^ 2 / (2 * ε) := by positivity
  linarith

theorem energy_estimate {a₀ B G m a : ℝ} (h₀ : 0 < a₀)
    (ha : a₀ * G ^ 2 - B * G * m ≤ a) :
    a₀ / 2 * G ^ 2 ≤ a + B ^ 2 / (2 * a₀) * m ^ 2 := by
  have h := weighted_mean (s := G) (t := B * m) h₀
  have e : 1 / (2 * a₀) * (B * m) ^ 2 = B ^ 2 / (2 * a₀) * m ^ 2 := by ring
  nlinarith [h, e, ha]
```
:::
