---
title: "Paralel eğrilik"
source: content/G8-riemannian-geometry/11-symmetric-spaces/03-rsym-local.md
source_hash: "a644701c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p$'deki simetri $R$ eğrilik tensörünü ve onun $\nabla R$ türevini korur. Ama $\nabla R$ dört vektörü bir vektöre götürür ve beşinin hepsinde $-1$ bir işaret verir. Demek ki $\nabla R = 0$'dır. Bu kısım $\nabla R = 0$'ın her noktanın yakınında, $M$ tam ve basit bağlantılı ise $M$'nin tamamında da yettiğini gösterir.

::: definition def:rsym-locally-symmetric (Yerel simetrik uzay)
Her $p \in M$'nin, üzerinde $\exp_p(v) \mapsto \exp_p(-v)$'nin bir izometri olduğu bir normal yuvarı varsa $M$ Riemann manifolduna **yerel simetrik uzay** (locally symmetric space) denir.
:::

::: theorem thm:rsym-parallel-curvature (Simetri ve paralel eğrilik)
Bir $M$ Riemann manifoldu için aşağıdaki ifadeler denktir.

1. $M$ yerel simetriktir.
2. $\nabla R = 0$'dır.
3. $X, Y, Z$ bir jeodezik boyunca paralel alanlarsa $R(X, Y)Z$ paraleldir.

Bunlar geçerliyse $\exp_p(v) \mapsto \exp_p(-v)$, $p$ çevresindeki her normal yuvarın bir izometrisidir.
:::

$\nabla R = 0$'dan bir izometriye geçiş, @thm:jac-cartan teoreminin yöntemini iki manifold için kullanır. Bütün $u, v, w$ için $I(R(u, v)w) = \bar{R}(Iu, Iv)Iw$ ise bir $I \colon T_xM \to T_{\bar{x}}\bar{M}$ doğrusal izometrisi *eğriliği korur* diyelim.

::: lemma lem:rsym-local-map (Bir normal yuvara genişletme)
$M$ ve $\bar{M}$ için $\nabla R = 0$ ve $\nabla \bar{R} = 0$ olsun ve $I \colon T_qM \to T_{\bar{q}}\bar{M}$, eğriliği koruyan bir doğrusal izometri olsun. $B = \exp_q(B_\rho(0))$ bir normal yuvar olsun ve $\exp_{\bar{q}}$, $B_\rho(0)$ üzerinde tanımlı olsun. O zaman
$$ \varphi = \exp_{\bar{q}} \circ I \circ (\exp_q|_{B_\rho(0)})^{-1} \colon B \to \bar{M} $$
bir yerel izometridir ve her $x \in B$ için $d\varphi_x$ eğriliği korur.
:::

::: proof
$v \in B_\rho(0) \subset T_qM$ olsun ve $0 \le t \le 1$ için $\gamma(t) = \exp_q(tv)$ ve $\bar{\gamma}(t) = \exp_{\bar{q}}(tIv)$ olsun. $P_t$ ve $\bar{P}_t$ bunlar boyunca $0$ anından $t$'ye paralel taşımalar olsun ve $I_t = \bar{P}_t \, I \, P_t^{-1}$ olsun. $\nabla R = 0$ ve $\nabla \bar{R} = 0$ olduğundan paralel taşımalar eğriliği korur. Demek ki $I_t$, eğriliği koruyan bir doğrusal izometridir ve $I_t \gamma'(t) = \bar{\gamma}'(t)$'dir.

$J$, $\gamma$ boyunca $J(0) = 0$ olan bir Jacobi alanı olsun. $\bar{J}(t) = I_t J(t)$ alın. $I_t$ dönüşümü paralel alanları paralel alanlara götürür, dolayısıyla $\bar{J}'' = I_t J'' = -I_t(R(J, \gamma')\gamma') = -\bar{R}(\bar{J}, \bar{\gamma}')\bar{\gamma}'$'dür. Demek ki $\bar{J}$, $\bar{J}(0) = 0$ ve $\bar{J}'(0) = I J'(0)$ olan bir Jacobi alanıdır. @prop:jac-dexp gereğince $J(1) = d(\exp_q)_v J'(0)$ ve $\bar{J}(1) = d(\exp_{\bar{q}})_{Iv} I J'(0)$'dır. Dolayısıyla $d\varphi(J(1)) = \bar{J}(1) = I_1 J(1)$'dir. $J(1)$ vektörleri $x = \gamma(1)$'deki teğet uzayı doldurur, çünkü $\exp_q$, $v$'nin yakınında bir difeomorfizmadır. Demek ki $d\varphi_x = I_1$'dir.
:::

::: proof (@thm:rsym-parallel-curvature teoreminin ispatı)
*1'den 2 çıkar.* $s$, $p$'nin yakınındaki, $ds_p = -1$ olan izometri olsun. $\nabla R$'yi korur, dolayısıyla $p$'de $-(\nabla_u R)(v, w)z = (\nabla_{-u} R)(-v, -w)(-z) = (\nabla_u R)(v, w)z$'dir. Demek ki $p$'de $\nabla R = 0$'dır.

*2 ve 3 denktir.* $\gamma$ boyunca paralel $X, Y, Z$ için $R(X, Y)Z$'nin türevi $(\nabla_{\gamma'} R)(X, Y)Z$'dir. Bir noktadaki bütün sıralı vektör takımları bu biçimde ortaya çıkar.

*2'den 1 çıkar.* $\bar{M} = M$, $\bar{q} = q = p$ ve $I = -1$ alın. Bu $I$ eğriliği korur, çünkü $R(-u, -v)(-w) = -R(u, v)w$'dir. @lem:rsym-local-map gereğince $\exp_p(v) \mapsto \exp_p(-v)$ dönüşümü her $B$ normal yuvarının bir yerel izometrisidir ve $B$'nin kendisi üzerine birebir örten bir dönüşümüdür.
:::

::: example ex:rsym-constant (Sabit eğrilik)
$K$, bir $k$ sabiti ise @eq:rcur-constant gereğince $R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$'dir. Paralel $X, Y, Z$ için bu paraleldir. Demek ki sabit eğrilikli her manifold yerel simetriktir; örneğin $K = -1$ olan, cinsi $2$ olan bir yüzey böyledir. Bir yüzey üzerinde $\nabla R = 0$, aynı formülle $dK = 0$ verir. Demek ki bağlantılı bir yüzey ancak ve ancak $K$ sabitse yerel simetriktir.
:::

## Yerelden globale

Tam ve basit bağlantılı bir manifold üzerinde lemmanın dönüşümü bütün eğriler boyunca sürer ve son değer eğriye bağlı değildir.

::: theorem thm:rsym-global (Global izometriler)
$M$ ve $\bar{M}$ tam ve bağlantılı yerel simetrik uzaylar olsun ve $M$ basit bağlantılı olsun. $L \colon T_pM \to T_{\bar{p}}\bar{M}$, eğriliği koruyan bir doğrusal izometri olsun. O zaman $\Phi(p) = \bar{p}$ ve $d\Phi_p = L$ olan tam olarak bir $\Phi \colon M \to \bar{M}$ yerel izometrisi vardır. $\Phi$ bir örtüdür. $\bar{M}$ de basit bağlantılı ise $\Phi$ bir izometridir.

Özel olarak her tam ve basit bağlantılı yerel simetrik uzay bir simetrik uzaydır.
:::

*Plan:* $d\Phi_x$'in bütün $x$'ler için olanaklı değerleri $M$'nin bir örtü uzayını oluşturur. Basit bağlantılı bir uzayın, örtülerinin her noktasından geçen bir kesiti vardır.

::: proof
$E$, $x \in M$, $\bar{x} \in \bar{M}$ ve eğriliği koruyan bir $I \colon T_xM \to T_{\bar{x}}\bar{M}$ doğrusal izometrisi ile bütün $(x, \bar{x}, I)$ üçlülerinin kümesi olsun. $\pi(x, \bar{x}, I) = x$ olsun.

*$E$, $M$'nin bir örtüsüdür.* @lem:rgeo-uniformly-normal gereğince $M$'nin her noktasının öyle bir $W$ komşuluğu ve öyle bir $\varepsilon > 0$ vardır ki her $q \in W$ için $\exp_q(B_\varepsilon(0))$ kümesi, $W$'yi içeren bir normal yuvardır. $W$'yi bağlantılı alabiliriz. $q \in W$ ile $e = (q, \bar{q}, I) \in E$ olsun. @lem:rsym-local-map gereğince $\varphi_e(q) = \bar{q}$ ve $d(\varphi_e)_q = I$ olan bir $\varphi_e \colon W \to \bar{M}$ yerel izometrisi vardır. Bu, $W$ üzerinde $\sigma_e(y) = (y, \varphi_e(y), d(\varphi_e)_y)$ kesitini verir. $\sigma_e$ ve $\sigma_{e'}$, $W$'nin tek bir noktasında bile uyuşursa @thm:rgeo-isometry-rigidity gereğince $\varphi_e = \varphi_{e'}$'dür. Demek ki $\sigma_e(W)$ kümelerinin herhangi ikisi ya eşittir ya da kesişmez ve hepsi birlikte $\pi^{-1}(W)$'dir. $E$'ye, bütün bu $\sigma_e$'lerin açık kümeler üzerine homeomorfizma olduğu topolojiyi verin. Aynı rijitlik gereğince farklı $W$'ler için topolojiler uyuşur. O zaman $\pi$ bir örtüdür.

*Kesit.* $M$ basit bağlantılı olduğundan @cor:covr-simply-connected-lift, $\mathrm{id} \colon M \to M$'yi $\sigma(p) = (p, \bar{p}, L)$ olan sürekli bir $\sigma \colon M \to E$'ye yükseltir. Her noktanın yakınında $\sigma$, $\sigma_e$ kesitlerinden biridir. Demek ki $\sigma$'nın ikinci bileşeni, $d\Phi_p = L$ olan bir $\Phi$ yerel izometrisidir. @thm:rgeo-isometry-rigidity gereğince biriciktir ve @thm:hori-covering gereğince bir örtüdür. Basit bağlantılı bir uzayın bağlantılı bir uzayla örtüsü bir homeomorfizmadır.

Son ifade için $\bar{M} = M$, $\bar{p} = p$ ve $L = -1$ alın.
:::

Demek ki tam bir yerel simetrik uzayın evrensel örtüsü bir simetrik uzaydır. Basit bağlantılı bir simetrik uzayda $p$'yi sabit bırakan izometriler, $T_pM$'nin $R_p$'yi koruyan doğrusal izometrilerine karşılık gelir.

::: example ex:rsym-lens (Yalnızca yerel simetrik olan bir uzay)
$p \ge 3$ ve $\omega = e^{2\pi i/p}$ olsun ve $L(p, 1)$, $S^3 \subset \mathbb{C}^2$'nin $x \mapsto \omega x$'e göre bölüm uzayı olsun. $K = 1$'dir, dolayısıyla yerel simetriktir. $\mathrm{U}(2)$ grubu $\omega$ ile değişmelidir ve $S^3$ üzerinde geçişlidir, dolayısıyla $L(p, 1)$ homojendir.

Simetrik değildir. $x \in S^3$'ün sınıfında bir simetrisi olduğunu varsayın. Bu dönüşüm, $S^3$'ün, $S(x) = x$ olan ve $x$'teki türevi $-1$ olan bir $S$ izometrisine yükselir, dolayısıyla $S(y) = 2\langle x, y \rangle x - y$'dir. $S$ bir yükseltme olduğundan $\omega$'nın her yörüngesini bir yörüngeye götürür. $S(\omega x) = 2\cos(\frac{2\pi}{p})x - \omega x = \bar{\omega}x$'tir. Süreklilik gereğince öyle tek bir $k$ vardır ki bütün $y \in S^3$ için $S(\omega y) = \omega^k S(y)$'dir ve $y = x$, $\omega^k = \bar{\omega}$ verir. Şimdi $y$, $x$'e ve $ix$'e ortogonal olsun. O zaman $S(y) = -y$ ve $S(\omega y) = -\omega y = \omega S(y)$'dir. Demek ki $\omega = \bar{\omega}$'dır; bu bir çelişkidir.
:::

::: check chk:rsym-local
1. $-1$ ile aynı akıl yürütme $R = 0$ olduğunu gösterir mi?
2. $M = L(5, 1)$ ve $L = -1$ için @thm:rsym-global teoreminin hangi varsayımı sağlanmaz?
3. $K = -1$ olan, cinsi $2$ olan kompakt bir yüzey bir simetrik uzay mıdır?
:::
