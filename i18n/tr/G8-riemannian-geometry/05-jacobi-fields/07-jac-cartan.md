---
title: "Eğrilik metriği ne zaman belirler?"
source: content/G8-riemannian-geometry/05-jacobi-fields/07-jac-cartan.md
source_hash: "7f4dedcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Minding teoremi, sabit eğrilikleri aynı olan iki yüzeyin yerel olarak izometrik olduğunu söyler (@thm:ccs-minding). Sabit olmayan bir eğrilik için ve $n$ boyutta doğru ifade nedir? @eq:jac-polar gereğince $p$'den çıkan ışınlar boyunca Jacobi alanları $p$ yakınındaki metriği verir. Denklemleri yalnızca $R$'yi içerir. Demek ki ışınlar boyunca paralel çatılardaki $R$, metriği belirlemelidir. Bunu **yerel izometriler üzerine Cartan teoremi** (Cartan's theorem on local isometries) kesinleştirir.

$M$ ve $\bar{M}$, aynı boyutlu, eğrilik tensörleri $R$ ve $\bar{R}$ olan Riemann manifoldları olsun. $p \in M$ ve $\bar{p} \in \bar{M}$ olsun ve $L \colon T_pM \to T_{\bar{p}}\bar{M}$ bir doğrusal izometri olsun. $\rho > 0$'ı, $\exp_p$ ve $\exp_{\bar{p}}$, $0$ çevresindeki $\rho$ yarıçaplı yuvarları $B_\rho(p)$ ve $B_\rho(\bar{p})$ normal yuvarları üzerine difeomorf olarak götürecek ölçüde küçük seçin. O zaman
$$ \varphi = \exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1} \colon B_\rho(p) \to B_\rho(\bar{p}) $$ {#eq:jac-cartan-map}
bir difeomorfizmadır. @eq:rgeo-exp-isometry gereğince $\varphi(p) = \bar{p}$ ve $d\varphi_p = L$ olan bir izometri için biricik aday budur.

$|v| < \rho$ olan $q = \exp_p(v)$ için $P_q \colon T_pM \to T_qM$, $0 \le t \le 1$ olmak üzere $t \mapsto \exp_p(tv)$ ışını boyunca paralel taşıma olsun. $\bar{P}_q \colon T_{\bar{p}}\bar{M} \to T_{\varphi(q)}\bar{M}$, karşılık gelen $t \mapsto \exp_{\bar{p}}(tLv)$ ışını boyunca taşıma olsun. O zaman
$$ I_q = \bar{P}_q \circ L \circ P_q^{-1} \colon T_qM \to T_{\varphi(q)}\bar{M} $$ {#eq:jac-transport-isometry}
bir doğrusal izometridir ve $I_p = L$'dir.

::: theorem thm:jac-cartan (Cartan)
Her $q \in B_\rho(p)$ ve her $X, Y, Z \in T_qM$ için şunu varsayın:
$$ I_q \big( R(X, Y) Z \big) = \bar{R}(I_q X, I_q Y) \, I_q Z . $$ {#eq:jac-cartan}
O zaman $\varphi$, $B_\rho(p)$'den $B_\rho(\bar{p})$'ye bir izometridir ve her $q \in B_\rho(p)$ için $d\varphi_q = I_q$'dur.
:::

::: proof
Önce $0 < |v| < \rho$ ile $q = \exp_p(v)$ olsun. $0 \le t \le 1$ için $\gamma(t) = \exp_p(tv)$ ve $\bar{\gamma}(t) = \exp_{\bar{p}}(tLv)$, ayrıca $I_t = I_{\gamma(t)}$ koyun. Tanımı gereğince $I_t$, $\gamma$ boyunca paralel alanları $\bar{\gamma}$ boyunca paralel alanlara götürür. Özel olarak $I_t \gamma'(t) = \bar{\gamma}'(t)$'dir, çünkü iki hız vektörü de paraleldir ve $L \gamma'(0) = Lv = \bar{\gamma}'(0)$'dır.

$w \in T_pM$ olsun ve $J$, $\gamma$ boyunca $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı olsun. $V(t) = I_t J(t)$ olsun. $\gamma$ boyunca paralel bir $(E_i)$ çatısında $J = J^i E_i$ yazın. O zaman $I_t E_i$ paralel alanlarıyla $V = J^i \, I_t E_i$'dir, dolayısıyla $V'' = I_t J''$'dür. @eq:jac-cartan ile
$$ V'' = -I_t \big( R(J, \gamma')\gamma' \big) = -\bar{R}(V, \bar{\gamma}')\bar{\gamma}' . $$
Demek ki $V$, $\bar{\gamma}$ boyunca $V(0) = 0$ ve $V'(0) = Lw$ olan bir Jacobi alanıdır. @prop:jac-dexp gereğince
$$ J(1) = d(\exp_p)_v(w) , \qquad V(1) = d(\exp_{\bar{p}})_{Lv}(Lw) . $$
@eq:jac-cartan-map içindeki zincir kuralı $d\varphi_q(J(1)) = V(1) = I_q(J(1))$ verir. $d(\exp_p)_v$ tersinir olduğundan $T_qM$'nin her vektörü bir $w$ için $J(1)$'dir. Demek ki $d\varphi_q = I_q$'dur ve bu bir doğrusal izometridir.

$p$'de, $\exp_p$ ve $\exp_{\bar{p}}$'nin $0$'daki türevleri birim dönüşümlerdir (@prop:rgeo-exp-local), dolayısıyla $d\varphi_p = L = I_p$'dir. Demek ki $\varphi$ difeomorfizması her noktada bir izometridir.
:::

Tersine, bir izometri ışınları ışınlara, paralel alanları paralel alanlara ve $R$'yi $\bar{R}$'ye götürür. Demek ki @eq:jac-cartan aynı zamanda gereklidir. İspat onu yalnızca $Y = Z = \gamma'$ için, yani ışınlar boyunca $R_\gamma$ için kullanır.

::: theorem thm:jac-local-isometry (Sabit eğrilik)
$M$ ile $\bar{M}$'nin boyutları aynı ve sabit eğrilikleri aynı $k$ olsun. $p \in M$, $\bar{p} \in \bar{M}$ olsun ve $L \colon T_pM \to T_{\bar{p}}\bar{M}$ bir doğrusal izometri olsun. Yukarıdaki gibi her $\rho$ için $\varphi(p) = \bar{p}$ ve $d\varphi_p = L$ olan tek bir $\varphi \colon B_\rho(p) \to B_\rho(\bar{p})$ izometrisi vardır.
:::

::: proof
@eq:rcur-constant gereğince $R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$'dir ve aynı formül $\bar{R}$ için de geçerlidir. Bir $I_q$ doğrusal izometrisi iç çarpımları korur, dolayısıyla @eq:jac-cartan sağlanır. @thm:jac-cartan gereğince @eq:jac-cartan-map dönüşümü, $d\varphi_p = L$ olan bir izometridir. Bir yuvar bağlantılı olduğundan @thm:rgeo-isometry-rigidity gereğince başka böyle izometri yoktur.
:::

Demek ki sabit eğriliği $1$, $0$ ya da $-1$ olan bir manifold sırasıyla $S^n$'ye, $\mathbb{R}^n$'ye ya da $\mathbb{H}^n$'ye yerel olarak izometriktir. $k = 0$ için bu @thm:rcur-flat, $n = 2$ için @thm:ccs-minding teoremidir. Bölüm 10 bu türden bütün tam manifoldları bulur.

::: example ex:jac-cartan-product (Hangi $L$'lere izin vardır?)
$M = \bar{M} = S^2 \times \mathbb{R}$ ve $p = \bar{p}$ olsun. $R$'nin kovaryant türevi $0$'dır, çünkü tensör çarpanların tensörlerinin bir toplamıdır ve ikisinin de eğriliği sabittir. Dolayısıyla paralel taşıma $p$'deki $R$'yi $q$'daki $R$'ye götürür ve @eq:jac-cartan, $p$'de sağlanır sağlanmaz her $q$ için sağlanır. $R(X, \cdot) = 0$ olan $X \in T_pM$ vektörleri $\partial_z$'nin katlarıdır. Dolayısıyla $p$'de @eq:jac-cartan eşitliğini sağlayan bir $L$ doğrusal izometrisi için $L\partial_z = \pm\partial_z$'dir ve böyle her $L$'ye izin vardır. Başka her $L$, örneğin $\partial_z$'nin doğrusunu değiştiren bir dönme, izometri olmayan bir $\varphi$ dönüşümü verir.
:::

::: pitfall pit:jac-cartan (Eşit sayılar yetmez)
Yüzeyler arasında, her $q$ için $\bar{K}(\varphi(q)) = K(q)$ olan bir $\varphi$ difeomorfizması bir izometri olmak zorunda değildir. Düzlemde her difeomorfizma bu özelliği taşır. Teorem tek bir özel dönüşümden, @eq:jac-cartan-map dönüşümünden söz eder.
:::

::: check chk:jac-cartan
1. $n = 2$ için @thm:jac-cartan teoremini $K$ ve $\bar{K}$ fonksiyonları üzerinde bir koşul olarak yazın.
2. Sabit $p$ için ve bir noktanın yakınındaki bütün $\bar{p}$'ler için, @thm:jac-local-isometry içindeki $\varphi$ izometrilerinin ailesinin kaç parametresi vardır?
3. İspatta $\exp_p$ neden yuvar üzerinde bir difeomorfizma olmalıdır?
:::
