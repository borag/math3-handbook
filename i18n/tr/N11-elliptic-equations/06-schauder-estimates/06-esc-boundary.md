---
title: "Sınıra kadar"
source: content/N11-elliptic-equations/06-schauder-estimates/06-esc-boundary.md
source_hash: "2703ed2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yansıtma

$\{ x_n = 0 \}$ düzleminin bir $y$ noktası için $B_R^+(y) = \{ x \in B_R(y) : x_n > 0 \}$ olsun ve bu yarım yuvarın düz yüzü üzerinde $u = 0$ olsun. $u$ düz yüze kadar ne kadar pürüzsüzdür? Harmonik fonksiyonlar için cevap bir yansıtmadır: $u$'nun tek fonksiyon olarak genişletilmişi bütün yuvarda harmoniktir. Demek ki azalma lemması yarım yuvarlarda geçerlidir. Yalnızca yansıtmanın gradyana ne yaptığını görmemiz gerekir (@fig:esc-reflection).

::: figure fig:esc-reflection {fig=n11-esc-reflection width=0.9}
Üst yarım diskte $v = x_2 (1 + x_1 + \frac12 x_1^2 - \frac16 x_2^2)$ harmonik fonksiyonunun ve alt yarıda onun tek fonksiyon olarak yansıtılmışının düzey eğrileri. (a) $v$; pozitif düzeyler kesiksiz, negatif olanlar kesikli çizilmiştir. (b) Yine tek fonksiyon olan $\partial_1 v$. (c) Çift fonksiyon olan $\partial_2 v$; bu yüzden düz yüzde küçük olması gerekmez.
:::

Şekilde düz yüz üzerinde $\partial_1 v = 0$'dır, ama $\partial_2 v$ değildir. Demek ki $\nabla v$'nin karşılaştırılacağı doğru sabitler $e_n$'nin katlarıdır. Değerleri $\mathbb{R}^n$'de olan $g \in L^2(E)$ için $J_n(g, E)$ şöyle tanımlansın:
$$ J_n(g, E) = \min_{m \in \mathbb{R}} \int_E |g - m e_n|^2 \, dx = \sum_{i<n} \int_E g_i^2 \, dx + J(g_n, E) . $$ {#eq:esc-oscillation-flat}
O zaman $J(g, E) \le J_n(g, E)$'dir ve @eq:esc-oscillation-rules kuralları $J_n$ için de geçerlidir.

::: lemma lem:esc-half-decay (Yarım yuvarlarda azalma)
$A_0$, @lem:esc-comparison lemmasındaki gibi sabit ve simetrik bir matris olsun. Değerleri $\mathbb{R}^n$'de olan $F \in L^2(B_R^+)$ olsun ve $w \in H^1(B_R^+)$'nın düz yüz üzerindeki izi $0$ olsun ve bu fonksiyon $B_R^+$'da $-\operatorname{div}(A_0 \nabla w) = -\operatorname{div} F$'yi sağlasın. O zaman $0 < r \le R$ için
$$ J_n(\nabla w, B_r^+) \le C \Big( \frac rR \Big)^{n+2} J_n(\nabla w, B_R^+) + C \, J(F, B_R^+) , $$ {#eq:esc-half-decay}
burada $C$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.
:::

::: proof
*Sağ tarafı olmayan Laplace operatörü.* $A_0 = I$ ve $F = 0$ olsun ve fonksiyona $v$ deyin. Onu $v(x', -x_n) = -v(x', x_n)$ ile genişletin. İz $0$ olduğundan genişletilmişi $H^1(B_R)$'dedir. $\varphi \in C_c^\infty(B_R)$ için $\varphi^*(x) = \varphi(x', x_n) - \varphi(x', -x_n)$ olsun. Bu, düz yüz üzerinde $0$'dır, dolayısıyla $H_0^1(B_R^+)$'dadır ve
$$ \int_{B_R} \nabla v \cdot \nabla \varphi \, dx = \int_{B_R^+} \nabla v \cdot \nabla \varphi^* \, dx = 0 . $$
Demek ki $v$, $B_R$'de harmoniktir. $i < n$ için $\partial_i v$ fonksiyonu $x_n$'ye göre tek fonksiyondur, dolayısıyla her $B_r$ yuvarı üzerindeki ortalaması $0$'dır ve $\int_{B_r^+} |\partial_i v|^2 \, dx = \frac12 J(\partial_i v, B_r)$'dir. $\partial_n v$ çift fonksiyondur, dolayısıyla $B_r$ ve $B_r^+$ üzerindeki ortalamaları eşittir ve $J(\partial_n v, B_r^+) = \frac12 J(\partial_n v, B_r)$'dir. Şimdi $\nabla v$ için @lem:esc-decay, $F = 0$ ile @eq:esc-half-decay eşitsizliğini verir.

*Sağ tarafı olmayan genel bir matris.* $S A_0 S^T = I$ olan ve $\{ x_n > 0 \}$ yarı uzayını kendisine götüren bir $S$ doğrusal dönüşümü vardır: $A_0^{-1/2}$'yi ve sonra bir döndürmeyi alın. Demek ki bir $\sigma > 0$ ile $S^T e_n = \sigma e_n$'dir. $v(x) = \tilde v(Sx)$ olsun. O zaman @eq:edq-transformed gereğince $\tilde v$ harmoniktir ve $\nabla v - m e_n = S^T \big( \nabla \tilde v - \frac m\sigma e_n \big)$'dir. $S$ dönüşümünün ve tersinin normları en çok $\frac1\kappa$'dır; burada $\kappa \in (0, 1)$ yalnızca $a_0$ ve $a_1$'e bağlıdır. Demek ki $B_{\kappa r}^+ \subset S(B_r^+) \subset B_{r/\kappa}^+$'dır. $r \le \kappa^2 R$ için $\tilde v$'nin $B_{r/\kappa}^+ \subset B_{\kappa R}^+$ üzerindeki sonucu, $v$ için olan sonucu verir. $r > \kappa^2 R$ için sonuç $C = \kappa^{-2(n+2)}$ ile geçerlidir.

*Sağ taraf ile.* @lem:esc-comparison lemmasının ispatını $z \in H_0^1(B_R^+)$ ve $v = w - z$ ile yineleyin. $v$ fonksiyonunun düz yüz üzerindeki izi $0$'dır.
:::

## Yarım yuvar

::: lemma lem:esc-half-ball (Yarım yuvarda Schauder kestirimi)
$L$'nin $B_1^+$ üzerindeki sınırları $a_0$, $\Lambda$ olsun ve $f \in C^{0,\gamma}(\bar B_1^+)$ olsun. $u \in C^2(\bar B_1^+)$, $B_1^+$'da $Lu = f$'yi ve düz yüz üzerinde $u = 0$'ı sağlasın. O zaman $u \in C^{2,\gamma}(\bar B_{1/2}^+)$'dır ve
$$ \lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2}^+)} \le C \big( \sup |u| + \lVert f \rVert_{C^{0,\gamma}(\bar B_1^+)} \big) , $$
burada $C$ yalnızca $n$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır.
:::

::: proof
@thm:esc-interior teoreminin ispatını $\frac12 \le s < t \le \frac78$, $N_t = \sup_{B_t^+} (|u| + |\nabla u| + |D^2 u|)$ ile izleriz ve $Q = [f]_\gamma + N_t$ koyarız. Oradaki gibi şunu gösteririz:
$$ [D^2 u]_{\gamma; B_s^+} \le C_1 (t - s)^{-\gamma} \, Q . $$ {#eq:esc-one-pair-half}
O zaman “Yutma” adımı sözcüğü sözcüğüne işler, çünkü @lem:esc-interpolation yarım yuvarlar üzerinde geçerlidir.

*Düz yüzde teğet türevler.* $k < n$ ve $w = \partial_k u$ olsun. O zaman düz yüz üzerinde $w = 0$'dır. $y$, $B_s^+$'nın düz yüzünün bir noktası olsun ve katsayıları $y$'de dondurun. @thm:esc-interior teoremindeki gibi $w$, $R \le R_0 = t - s$ için $J(F, B_R^+(y)) \le C R^{n+2\gamma} Q^2$ ile, $B_R^+(y)$'de @lem:esc-half-decay lemmasının denklemini sağlar. @lem:esc-iteration gereğince
$$ J_n \big( \nabla w, B_r^+(y) \big) \le C \, \frac{r^{n+2\gamma}}{R_0^{2\gamma}} \, Q^2 \qquad (r \le R_0) . $$ {#eq:esc-flat-point}

*Öteki noktalarda teğet türevler.* $x_0 \in B_s^+$'nın düz yüze uzaklığı $d$, bu yüz üzerindeki izdüşümü $y$ olsun ve $r \le \frac12 R_0$ olsun. $d \le r$ ise $B_r(x_0) \cap B_1^+ \subset B_{2r}^+(y)$'dir ve @eq:esc-flat-point, $J(\nabla w, B_r(x_0) \cap B_1^+)$'yı $C r^{n+2\gamma} R_0^{-2\gamma} Q^2$ ile sınırlar. $r < d$ ise $\rho = \min(d, \frac12 R_0)$ olsun. $B_\rho(x_0)$ yuvarı yarım yuvarın içindedir. Bu yuvar üzerinde iç akıl yürütme şunu verir:
$$ J \big( \nabla w, B_r(x_0) \big) \le C \Big( \frac r\rho \Big)^{n+2\gamma} J \big( \nabla w, B_\rho(x_0) \big) + C r^{n+2\gamma} Q^2 . $$
$\rho = d$ ise $2d \le R_0$ ile $B_d(x_0) \subset B_{2d}^+(y)$'dir ve @eq:esc-flat-point birinci terimi sınırlar. $\rho = \frac12 R_0$ ise $J \le C R_0^n Q^2$'yi kullanın. Bütün durumlarda $J(\nabla w, B_r(x_0) \cap B_1^+) \le C r^{n+2\gamma} R_0^{-2\gamma} Q^2$'dir. $U = B_1^+$ kümesi dışbükeydir, dolayısıyla @thm:esc-campanato, $V = B_s^+$ ile uygulanır ve $k < n$ olan bütün $\partial_{ik} u$'lar için @eq:esc-one-pair-half eşitsizliğini verir.

*Son türev.* Denklem şunu verir:
$$ \partial_{nn} u = -\frac{1}{a_{nn}} \Big( f + \sum_{(i,j) \ne (n,n)} a_{ij} \, \partial_{ij} u - b \cdot \nabla u - cu \Big) , \qquad a_{nn} \ge a_0 . $$ {#eq:esc-last}
@prop:esc-rules gereğince sağ tarafın $B_s^+$ üzerindeki yarı normu en çok $C (t - s)^{-\gamma} Q$'dur.
:::

## Global kestirim

$n \ge 2$ için $U$ sınırlı olsun. @def:esb-lipschitz-domain içindeki $\psi$ fonksiyonları $C^{m,\gamma}$ sınıfından seçilebiliyorsa sınır *$C^{m,\gamma}$ sınıfındandır*. $n = 1$ için her sınırlı aralığın bu özelliği vardır.

::: theorem thm:esc-global (Global Schauder kestirimi)
$U$ sınırlı ve sınırı $C^{2,\gamma}$ sınıfından olsun ve $L$'nin $U$ üzerindeki sınırları $a_0$, $\Lambda$ olsun. $f \in C^{0,\gamma}(\bar U)$ ve $G \in C^{2,\gamma}(\bar U)$ olsun ve $u \in C^2(\bar U)$ şunu sağlasın:
$$ Lu = f \ \text{\ şurada: } U , \qquad u = G \ \text{ \ şunun üzerinde: } \partial U . $$
O zaman $u \in C^{2,\gamma}(\bar U)$'dır ve
$$ \lVert u \rVert_{C^{2,\gamma}(\bar U)} \le C \big( \sup_U |u| + \lVert f \rVert_{C^{0,\gamma}(\bar U)} + \lVert G \rVert_{C^{2,\gamma}(\bar U)} \big) , $$ {#eq:esc-global}
burada $C$ yalnızca $U$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır. $c \ge 0$ ise $\sup_U |u|$ terimi atılabilir.
:::

İspat $\bar U$'yu, @fig:esc-cover içindeki gibi, iki türden küçük kümelerle örter.

::: figure fig:esc-cover {fig=n11-esc-cover width=0.6}
İspattaki örtü. Yarım yuvarların görüntüleri sınırın bir komşuluğunu, $U$'nun içindeki yuvarlar geri kalanı örter. Her küme, kestirimin geçerli olduğu yarı büyüklükte çizilmiştir; her türden birinin çevresindeki kesikli eğri tam büyüklüğü gösterir.
:::

::: proof
*Sınır değeri 0.* $u - G$ fonksiyonu, sağ tarafı $f - LG$ olan denklemi çözer; bunun $C^{0,\gamma}(\bar U)$'daki normu @prop:esc-rules gereğince en çok $\lVert f \rVert + C \lVert G \rVert_{C^{2,\gamma}}$'dır, çünkü @thm:esm-embedding gereğince $G$ ve $\nabla G$, $C^{0,\gamma}(\bar U)$'dadır. Demek ki $G = 0$ olsun.

*Düzleştirme.* $x_0 \in \partial U$ olsun. @eq:edq-flatten içindeki $\Phi$ dönüşümü ve $\Psi = \Phi^{-1}$ tersi $C^{2,\gamma}$ sınıfındandır. Bir öteleme ve bir ölçek değişikliğinden sonra $\Phi$, $\Phi(0) = x_0$ ile $\bar B_1$ üzerinde tanımlıdır, $\bar B_1^+$'yı $\bar U$'nun içine gönderir ve düz yüz $\partial U$'ya gider. $w = u \circ \Phi$ olsun, dolayısıyla $u = w \circ \Psi$'dir. Zincir kuralı gereğince
$$ \partial_{ij} u = \sum_{k,l} (\partial_{kl} w \circ \Psi) \, \partial_i \Psi_k \, \partial_j \Psi_l + \sum_k (\partial_k w \circ \Psi) \, \partial_{ij} \Psi_k . $$ {#eq:esc-chain}
Demek ki $\tilde L w = f \circ \Phi$'dir; burada
$$ \tilde a_{kl} = \Big( \sum_{i,j} a_{ij} \, \partial_i \Psi_k \, \partial_j \Psi_l \Big) \circ \Phi , \qquad \tilde b_k = \Big( \sum_i b_i \, \partial_i \Psi_k - \sum_{i,j} a_{ij} \, \partial_{ij} \Psi_k \Big) \circ \Phi , \qquad \tilde c = c \circ \Phi . $$ {#eq:esc-flat-operator}
Sınırın neden $C^{2,\gamma}$ sınıfından olması gerektiğini burada görürüz: $\Psi$'nin ikinci türevleri katsayıların içindedir. @prop:esc-rules gereğince $\tilde L$'nin, yalnızca $U$, $a_0$ ve $\Lambda$'ya bağlı $\tilde a_0$, $\tilde \Lambda$ sınırları vardır. @lem:esc-half-ball gereğince $w$, $C^{2,\gamma}(\bar B_{1/2}^+)$'da $C (\sup |u| + \lVert f \rVert_{C^{0,\gamma}})$ ile sınırlıdır. @eq:esc-chain gereğince $\Phi(B_{1/2}^+)$ üzerinde $u$ da öyledir.

*Örtü.* Sonlu sayıda $\Phi(B_{1/2})$ kümesi kompakt $\partial U$ kümesini örter ve $B_R(x) \subset U$ olan $B_{R/2}(x)$ yuvarlarıyla birlikte $\bar U$'yu örter. Yuvarlar üzerinde @eq:esc-interior-scaled eşitsizliğini kullanın. Öyle bir $\delta > 0$ sayısı vardır ki $\bar U$'nun, aralarındaki uzaklık $\delta$'dan küçük olan iki noktası örtünün aynı kümesindedir. Böyle noktalar için $D^2 u$'nun yarı normunu yerel kestirimler sınırlar. $|x - y| \ge \delta$ için $|D^2 u(x) - D^2 u(y)| \le 2 \delta^{-\gamma} \sup |D^2 u| \, |x - y|^\gamma$'yı kullanın. Bu, @eq:esc-global eşitsizliğini ispatlar.

*$c \ge 0$ durumu.* @prop:emx-bound gereğince, yalnızca $U$, $a_0$ ve $\Lambda$'ya bağlı bir $C$ ile, $\sup_U |u| \le \sup_{\partial U} |G| + C \sup_U |f|$'dir.
:::

$\sup |u|$ teriminin her $c$ için atılabileceği doğru değildir. $\lambda_1$, $-\Delta$'nın birinci özdeğeri ve $u_1$ onun özfonksiyonuysa $-\Delta u - \lambda_1 u = 0$'ın bütün $t$'ler için $t u_1$ çözümleri vardır (@exr:esc-uniqueness-needed). Genel olarak terim, ancak ve ancak homojen problemin $0$ olmayan bir çözümü varsa gereklidir.

::: check chk:esc-boundary
1. @lem:esc-half-ball lemmasının ispatı neden azalma lemmasıyla yalnızca $k < n$ olan $\partial_k u$'ları ele alır?
2. Düz yüz üzerinde $u = 0$ olsun. $\partial_{ij} u$ ikinci türevlerinden hangileri orada $0$'dır?
3. Bir bölgenin sınırı $C^{1,1}$ sınıfındandır, ama $C^2$ sınıfından değildir. $\tilde L$'nin hangi katsayıları Hölder sürekli değildir?
4. @eq:esc-global eşitsizliğini $n = 1$, $L u = -u''$ için yazın ve doğrudan ispatlayın.
:::
