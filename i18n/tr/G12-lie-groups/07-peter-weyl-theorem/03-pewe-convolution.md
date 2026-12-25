---
title: "Evrişim operatörleri"
source: content/G12-lie-groups/07-peter-weyl-theorem/03-pewe-convolution.md
source_hash: "d151da9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ grubu, $G$ üzerindeki fonksiyonlara iki taraftan etki eder. $a \in G$ için şunları koyun:
$$ (L_ah)(g) = h(a^{-1}g) , \qquad (R_ah)(g) = h(ga) . $$ {#eq:pewe-translations}
O zaman $L_aL_b = L_{ab}$ ve $R_aR_b = R_{ab}$'dir ve her $L_a$ her $R_b$ ile değişmelidir. $\mu_G$ iki taraftan da değişmez olduğundan bu dönüşümler $L^2(G)$'de üniterdir.

::: definition def:pewe-regular (Düzenli temsil) {lean="none: this library has the action only on functions, not on the square integrable classes"}
$G$'nin $R_a$ dönüşümleriyle etkisine **$L^2(G)$ üzerinde düzenli temsil** (regular representation on $L^2(G)$) denir. Sol düzenli temsil, $L_a$ dönüşümleriyle etkidir.
:::

Bu etkiler süreklidir: her $h \in L^2(G)$ için $G$'den $L^2(G)$'ye $a \mapsto R_ah$ dönüşümü süreklidir. Sürekli bir $h$ için bu, maksimum normunda bile, $h$'nin kompakt $G$ uzayı üzerindeki düzgün sürekliliğinden çıkar. Herhangi bir $h$ ve $\varepsilon > 0$ için $\lVert h - h_1 \rVert < \varepsilon$ olan sürekli bir $h_1$ alın (@thm:rmk-cc-dense). O zaman $\lVert R_ah - R_bh \rVert \le 2\varepsilon + \lVert R_ah_1 - R_bh_1 \rVert$ olur ve $b$, $a$'ya yakınsa son terim $\varepsilon$'dan küçüktür.

## Evrişim

::: definition def:pewe-convolution (Evrişim)
$f, h \in L^2(G)$ için şu fonksiyona **kompakt grup üzerinde evrişim** (convolution on a compact group) denir:
$$ (f * h)(g) = \int_G f(x)\,h(x^{-1}g) \, dx = \int_G f(gy^{-1})\,h(y) \, dy . $$ {#eq:pewe-convolution}
:::

::: lean def:pewe-convolution
:::

İkinci biçim $x = gy^{-1}$'den gelir ve bu değişken değiştirme $\mu_G$'yi korur. $f, h \ge 0$, $G$'nin bağımsız iki rastgele elemanı olan $g_2$ ve $g_1$'in yoğunlukları ise $f * h$, $g_2g_1$'in yoğunluğudur.

::: proposition prop:pewe-convolution (Evrişim kuralları) {lean="none: this library has the convolution, but not these rules"}
$f, h, k \in L^2(G)$ olsun.

1. İntegral her $g$ için vardır, $f * h$ fonksiyonu süreklidir ve $\lVert f * h \rVert_\infty \le \lVert f \rVert\,\lVert h \rVert$'dir.
2. $(f * h) * k = f * (h * k)$'dir.
3. $a \in G$ için $L_a(f * h) = (L_af) * h$ ve $R_a(f * h) = f * (R_ah)$'dir.
4. $f^*(g) = \overline{f(g^{-1})}$ ile $\langle f * h, k \rangle = \langle h, f^* * k \rangle$'dir.
5. $V$ ve $V'$ indirgenemez olsun. $v, w \in V$ ve $v', w' \in V'$ için $\varphi_{v,w} * \varphi_{v',w'}$ evrişimi, $V \not\cong V'$ ise $0$'dır. $V = V'$ ise şudur:
$$ \varphi_{v,w} * \varphi_{v',w'} = \frac{\langle v', w \rangle}{d_V}\,\varphi_{v,w'} . $$ {#eq:pewe-coefficient-convolution}
:::

::: proof
1\. $x \mapsto h(x^{-1}g)$ fonksiyonunun normu $h$'ninkiyle aynıdır. Demek ki Cauchy-Schwarz eşitsizliği integrali ve sınırı verir. $f$ sürekli ise, @eq:pewe-convolution içindeki ikinci biçim ve $f$'nin düzgün sürekliliği $f * h$'nin sürekli olduğunu gösterir. Herhangi bir $f$ için, $L^2(G)$'de $f_n \to f$ olan sürekli $f_n$'ler seçin. O zaman sınır gereğince $f_n * h \to f * h$ yakınsaması düzgündür, dolayısıyla limit süreklidir.

2\. Sürekli fonksiyonlar için iki tarafın $g$'deki değeri de, @thm:fub-fubini ve $y \to xy$ değişken değiştirmesi gereğince, $f(x)\,h(x^{-1}y)\,k(y^{-1}g)$'nin iki katlı integralidir. 1\. madde gereğince iki taraf da $f, h, k \in L^2(G)$'ye sürekli bağlıdır ve sürekli fonksiyonlar yoğundur.

3\. $y = ax$ ile $(f * h)(a^{-1}g) = \int f(x)\,h(x^{-1}a^{-1}g) \, dx = \int f(a^{-1}y)\,h(y^{-1}g) \, dy$'dir. İkinci kural, $g$ yerine $ga$ konmuş tanımdır.

4\. Fonksiyonları sürekli alabiliriz. $g = xy$ ile sol taraf, $\overline{h(y)}\;\overline{f(x)}\,k(xy)$'nin iki katlı integralidir. $x$ yerine $x^{-1}$ koyun. O zaman $x$ üzerinden integral $\int f^*(x)\,k(x^{-1}y) \, dx = (f^* * k)(y)$'dir.

5\. $\langle v', x^{-1}gw' \rangle = \langle xv', gw' \rangle = \overline{\langle gw', xv' \rangle}$ olduğundan $g$'deki değer $\int \overline{\langle gw', xv' \rangle}\,\langle v, xw \rangle \, dx$'tir. Şimdi @thm:pewe-orthogonality teoremini uygulayın.
:::

5\. madde, $1/d_V$ çarpanı farkıyla, matris çarpımıdır. $\chi_V = \sum_i \varphi_{e_i,e_i}$ ile şunu verir:
$$ \chi_V * \varphi = \varphi * \chi_V = \frac{1}{d_V}\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \chi_V * \varphi = \varphi * \chi_V = 0 \quad (\varphi \in \mathcal{M}(V'), \; V' \not\cong V) . $$ {#eq:pewe-character-convolution}
Demek ki $h \mapsto d_V \, h * \chi_V$, $\mathcal{M}(V)$'yi korur ve $V' \not\cong V$ olan her $\mathcal{M}(V')$'yü yok eder.

## Dar bir fonksiyon hemen hemen birim dönüşümdür

$k \ge 0$'ın integrali $1$ ise $(k * h)(g)$, $h$'nin değerlerinin bir ortalamasıdır. $k$, $e$'nin küçük bir komşuluğunun dışında $0$ ise yalnızca $g$'ye yakın değerler sayılır (@fig:pewe-kernel).

::: figure fig:pewe-kernel {fig=g12-pewe-kernel width=1.0}
Çember üzerinde evrişim. Solda: $e$'nin iki yanındaki $30^\circ$'lik yayların dışında $0$ olan, integrali $1$ olan bir $k \ge 0$ fonksiyonu. Sağda: bir $h$ basamağı (kesikli) ve sürekli $k * h$ fonksiyonu. İkisi yalnızca basamağın sıçramalarının yakınında farklıdır.
:::

::: lemma lem:pewe-narrow (Dar fonksiyonlar) {lean="none: the proof is long and is left to a later pass"}
$h \in C(G)$ ve $\varepsilon > 0$ için, $\int_G k \, dg = 1$ ve $k(g^{-1}) = k(g)$ olan sürekli bir $k \ge 0$ vardır ki $\lVert k * h - h \rVert_\infty \le \varepsilon$'dur.
:::

::: proof
$x \mapsto L_xh$ dönüşümü maksimum normu için süreklidir. Demek ki öyle bir $r > 0$ vardır ki, $d$ $G$'nin metriği olmak üzere, $d(x, e) < r$ ya da $d(x^{-1}, e) < r$ ise $\lVert L_xh - h \rVert_\infty \le \varepsilon$'dur. $k_0(x) = \max(0, r - d(x, e))$ olsun ve $k$, $k_0(x) + k_0(x^{-1})$'in kendi integraline bölünmüşü olsun. O zaman $\lVert L_xh - h \rVert_\infty \le \varepsilon$ olmadıkça $k(x) = 0$'dır. Demek ki $|(k * h)(g) - h(g)| \le \int k(x)\,|h(x^{-1}g) - h(g)| \, dx \le \varepsilon$'dur.
:::

## Sürekli bir fonksiyonun operatörü

$k \in C(G)$ için $T_k \colon L^2(G) \to L^2(G)$, $T_kh = k * h$ operatörü olsun. Bir [[compact-operator|kompakt operatör]] her sınırlı diziyi, yakınsak bir alt dizisi olan bir diziye götürür.

::: lemma lem:pewe-compact (Evrişim operatörleri kompakttır) {lean="none: Mathlib has compact operators, but not the compactness of convolution operators on a compact group"}
$k \in C(G)$ olsun. O zaman $T_k$'nin değerleri sürekli fonksiyonlardır, bütün $a \in G$ için $T_kR_a = R_aT_k$'dir ve $T_k$ kompakt bir operatördür. $k(g^{-1}) = \overline{k(g)}$ ise $T_k$ öz-eşleniktir.
:::

::: proof
İlk iki iddia ile sonuncusu, @prop:pewe-convolution önermesinin 1., 3. ve 4. maddeleridir. Kompaktlık için $K(g, y) = k(gy^{-1})$ ile $(T_kh)(g) = \int K(g, y)\,h(y) \, dy$ yazın. Bu çekirdek, kompakt $G \times G$ metrik uzayı üzerinde süreklidir. $u_i, v_i \in C(G)$ olan $\sum_i u_i(g)\,v_i(y)$ sonlu toplamları bir cebir oluşturur. Bu cebir sabitleri ve her elemanın eşleniğini içerir. $C(G)$, $G$'nin noktalarını ayırdığından bu cebir noktaları ayırır. Demek ki Stone ile Weierstrass'ın teoremi (@thm:sw-complex) gereğince, bu türden, $\lVert K_n - K \rVert_\infty \to 0$ olan $K_n$ toplamları vardır.

Çekirdeği $K_n = \sum_i u_iv_i$ olan operatör $h$'yi $\sum_i \big( \int v_ih \, dy \big)u_i$'ye götürür. Görüntüsü sonlu boyutludur, dolayısıyla kompakttır. Operatör normunda $T_k$'ye uzaklığı en çok $\lVert K_n - K \rVert_\infty$'dur. Demek ki $T_k$ kompakt operatörlerin bir limitidir ve @prop:fred-ideal gereğince kompakttır.
:::

Kompakt öz-eşlenik operatörler için spektral teorem (@thm:cst-spectral) $T_k$'ye uygulanır. Demek ki $L^2(G)$, $T_k$'nin çekirdeği ile $\lambda \ne 0$ özdeğerlerine ait, sonlu boyutlu özuzayların ortogonal toplamıdır. $T_k$ bütün $R_a$'larla değişmeli olduğundan her özuzay bunların hepsi altında değişmezdir.

$k$ ayrıca bir sınıf fonksiyonu ise özdeğerleri biliriz. $\varphi = \varphi_{v,w} \in \mathcal{M}(V)$ için, $B = \int \overline{k(x)}\,x|_V \, dx$ olmak üzere, $(k * \varphi)(g) = \int k(x)\,\langle xv, gw \rangle \, dx = \langle Bv, gw \rangle$'dir. Bu $B$, $G$ ile değişmelidir. İndirgenemez bir $V$ için $B$, izi $\int \overline{k}\,\chi_V \, dg$ olan bir skalerdir. Demek ki
$$ k * \varphi = \lambda_V\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \lambda_V = \frac{1}{d_V}\int_G k\,\overline{\chi_V} \, dg . $$ {#eq:pewe-eigenvalue}
Boyutu $d_V^2$ olan $\mathcal{M}(V)$ uzayı $\lambda_V$ özdeğerine aittir.

::: example ex:pewe-eigenvalues ($SO(3)$ üzerinde özdeğerler)
$SO(3)$ üzerinde, $\theta$ dönmenin açısı ve $c$ integrali $1$ yapan sayı olmak üzere, $k = c\cos^{2m}\frac\theta2$ sınıf fonksiyonunu alın. $SU(2)$ üzerinde $(2\cos\frac\theta2)^{2m}$ fonksiyonu, $V_1 = \mathbb{C}^2$'nin $2m$ kopyasının tensör çarpımının karakteridir. Elemanları $e^{\pm i\theta/2}$ olan köşegen matrisin orada $e^{ij\theta}$ özdeğeri tam olarak $\binom{2m}{m-j}$ kez bulunur. Demek ki $l \le m$ için $V_{2l}$ uzayı $\binom{2m}{m-l} - \binom{2m}{m-l-1} = \frac{2l+1}{m+l+1}\binom{2m}{m-l}$ kez bulunur. $2l + 1$'e bölün, sonra da $\int k = 1$'e ait olan $l = 0$ değerine bölün. Demek ki
$$ \lambda_{2l} = \frac{m!\,(m + 1)!}{(m - l)!\,(m + l + 1)!} \quad (l \le m) , \qquad \lambda_{2l} = 0 \quad (l > m) . $$ {#eq:pewe-lambda}
$m = 4$ için özdeğerler $1$, $\frac23$, $\frac27$, $\frac1{14}$ ve $\frac1{126}$, katlılıkları $1$, $9$, $25$, $49$ ve $81$'dir (@fig:pewe-eigen). $T_k$'nin görüntüsünün boyutu $165$'tir. Daha büyük bir $m$ için $k$ fonksiyonu daha dardır ve sabit tutulan $l$ için, $m \to \infty$ iken $\lambda_{2l} \to 1$ olur.
:::

::: figure fig:pewe-eigen {fig=g12-pewe-eigen width=0.95}
$L^2(SO(3))$ üzerindeki $T_k$ operatörünün, $k = c\cos^{2m}\frac\theta2$ için $m = 4$ (dolu noktalar) ve $m = 20$ (içi boş noktalar) ile $\lambda_{2l}$ özdeğerleri. Sayılar, $\mathcal{M}(V_{2l})$ uzaylarının $(2l + 1)^2$ boyutlarıdır.
:::

::: check chk:pewe-convolution
1. $1$ sabit fonksiyon olsun. $1 * h$ nedir?
2. $G$, $N$ elemanlı sonlu bir grup olsun ve $k$, $e$'de $N$, öteki bütün noktalarda $0$ olsun. $T_k$ nedir? Bu neden kompaktlıkla çelişmez?
3. Bütün $h \in L^2(G)$ için $\chi_V * h = h * \chi_V$ olduğunu gösterin.
:::
