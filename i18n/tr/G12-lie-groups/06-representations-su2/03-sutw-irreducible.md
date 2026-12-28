---
title: "V_m temsilleri"
source: content/G12-lie-groups/06-representations-su2/03-sutw-irreducible.md
source_hash: "96330558"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SU(2)$ grubu şu matrislerden oluşur:
$$ g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} , \qquad |a|^2 + |b|^2 = 1 . $$ {#eq:sutw-element}
$\mathbb{C}^2$'nin $z = (z_1, z_2)$ sütun vektörleri üzerinde, dolayısıyla $z$'nin fonksiyonları üzerinde etki eder. $m \ge 0$ için $V_m$, $z_1, z_2$'nin $m$ dereceli homojen polinomlarının uzayı olsun; etki şudur:
$$ (gp)(z) = p(g^{-1}z) = p(\bar a z_1 - bz_2, \; \bar b z_1 + az_2) . $$ {#eq:sutw-action}
Bu temsille @ex:lcor-su2-reps örneğinde karşılaştık. Boyutu $m + 1$'dir. Şu tabanı alırız:
$$ p_j = \frac{z_2^{m - j}(-z_1)^j}{\sqrt{(m - j)! \, j!}} , \qquad j = 0, 1, \dots, m . $$ {#eq:sutw-basis}

$d(t) = \operatorname{diag}(e^{it}, e^{-it})$ köşegen matrisleri $SU(2)$'de bir $T$ çemberi oluşturur. @eq:sutw-action gereğince
$$ d(t)p_j = e^{i(m - 2j)t}p_j . $$ {#eq:sutw-torus-action}
$m, m - 2, \dots, -m$ sayıları $V_m$'nin [ağırlık]{.idx}larıdır ve $p_j$, ağırlığı $m - 2j$ olan bir ağırlık vektörüdür.

## Lie cebirinin etkisi

$X \in \mathfrak{su}(2)$ ve bir temsildeki $v$ için, $\exp(tX)v$'nin $t = 0$'daki türevini $Xv$ ile gösteririz. Bu, $\mathfrak{su}(2)$'nin bir [[lie-representation|temsilidir]]. $\mathfrak{sl}(2, \mathbb{C})$'deki her matris, biricik $X, Y \in \mathfrak{su}(2)$ ile $X + iY$'dir (@eq:gliea-skew-hermitian) ve $(X + iY)v = Xv + i(Yv)$ ile $\mathfrak{sl}(2, \mathbb{C})$ cebiri de etki eder. $V_m$ üzerinde zincir kuralı, @eq:lgp-sl2-brackets içindeki $H, E, F$ matrisleri için şunu verir:
$$ H = -z_1\frac{\partial}{\partial z_1} + z_2\frac{\partial}{\partial z_2} , \qquad E = -z_2\frac{\partial}{\partial z_1} , \qquad F = -z_1\frac{\partial}{\partial z_2} . $$ {#eq:sutw-operators}
Bunu tabana uygular ve şunu elde ederiz:
$$ Hp_j = (m - 2j)p_j , \quad Ep_j = \sqrt{j(m - j + 1)}\,p_{j-1} , \quad Fp_j = \sqrt{(j + 1)(m - j)}\,p_{j+1} , $$ {#eq:sutw-ladder}
burada $p_{-1} = p_{m+1} = 0$'dır (@fig:sutw-weights). @eq:sutw-basis içindeki işaret ve kök, bu çarpanları pozitif ve $E$ ile $F$ için eşit yapar.

::: figure fig:sutw-weights {fig=g12-sutw-weights width=0.9}
$V_4$'ün ağırlıkları bir doğru üzerinde. $E$ iki adım yukarı, $F$ iki adım aşağı gider. Sayılar @eq:sutw-ladder içindeki çarpanlardır.
:::

::: proposition prop:sutw-scalar-product (İç çarpım) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
$V_m$ üzerinde, $p_0, \dots, p_m$'yi bir ortonormal taban yapan iç çarpım $SU(2)$ altında değişmezdir.
:::

::: proof
@eq:sutw-ladder gereğince $H$ öz-eşleniktir ve $E^* = F$'dir. $\mathfrak{su}(2)$'deki bir matris, $s \in \mathbb{R}$ ve $\beta \in \mathbb{C}$ olmak üzere $X = isH + \beta E - \bar\beta F$'dir. Demek ki $V_m$ üzerinde $X^* = -isH + \bar\beta F - \beta E = -X$'tir. O hâlde $\exp X$ üniter bir dönüşümle etki eder. Bu üstel elemanlar bağlantılı $SU(2)$ grubunu üretir (@lem:lgp-generated).
:::

## Sınıflandırma

::: theorem thm:sutw-irreducible (İndirgenemez temsiller) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
1. Her $V_m$, $SU(2)$'nin indirgenemez bir temsilidir.
2. $SU(2)$'nin sonlu boyutlu her indirgenemez karmaşık temsili yalnız bir $V_m$'ye izomorftur.
3. $V_m$ temsili ancak ve ancak $m$ çift sayıysa $SO(3)$'ün bir temsilinden gelir. $l \ge 0$ olmak üzere boyutu $2l + 1$ olan $V_{2l}$ uzayları, $SO(3)$'ün sonlu boyutlu bütün indirgenemez karmaşık temsilleridir.
:::

::: proof
*Madde 1.* $U \ne 0$, $V_m$'nin değişmez bir alt uzayı olsun. $u \in U$ için $Xu$, yani $U$'daki bir eğrinin türevi, $U$'dadır. Demek ki $H$, $E$ ve $F$, $U$'yu korur. O hâlde $U$, $H$'nin bir özvektörünü içerir; $m - 2j$ özdeğerleri farklı olduğundan bu, bir çarpan farkıyla bir $p_j$'dir. @eq:sutw-ladder gereğince $E$ ve $F$, $p_j$'den bütün öteki $p_k$'lere götürür. Demek ki $U = V_m$'dir.

*Madde 2.* $V$ indirgenemez ve sonlu boyutlu olsun. $SU(2) \to GL(V)$ homomorfizması pürüzsüzdür (@thm:gexp-continuous-smooth), dolayısıyla $\mathfrak{sl}(2, \mathbb{C})$, $V$ üzerinde etki eder. Bu cebir bir $U$ alt uzayını koruyorsa, $X \in \mathfrak{su}(2)$ olan her $\exp X$ de $U$'yu korur. Bu elemanlar bağlantılı $SU(2)$ grubunu üretir, dolayısıyla $U = 0$ ya da $U = V$'dir. O hâlde $V$, $\mathfrak{sl}(2, \mathbb{C})$'nin indirgenemez bir modülüdür. 1. maddenin ispatı $V_m$ için aynısını gösterir. @thm:sltw-classification gereğince izomorfizma farkıyla her boyutta yalnız bir indirgenemez modül vardır. Demek ki $m = \dim V - 1$ ile, cebirle değişmeli olan doğrusal bir birebir örten $A \colon V_m \to V$ dönüşümü vardır. O zaman $A$, $X \in \mathfrak{su}(2)$ için $\exp X$ ile, dolayısıyla bütün $SU(2)$ ile değişmelidir. Farklı $m$'ler farklı boyutlar verir.

*Madde 3.* $\rho \colon SU(2) \to SO(3)$ homomorfizması örtendir ve çekirdeği $\{1, -1\}$'dir (@thm:lgp-su2-so3). $-1$ elemanı $V_m$ üzerinde $p(z) \mapsto p(-z) = (-1)^mp(z)$ ile etki eder. $g$'nin etkisi yalnızca $\rho(g)$'ye bağlıysa $-1$, $1$ olarak etki eder, dolayısıyla $m$ çift sayıdır. Tersine, $m$ çift sayı olsun. O zaman $\rho(g) \mapsto (g \text{'nin şu uzaydaki etkisi: } V_m)$ iyi tanımlı bir homomorfizmadır. $SO(3)$, $SU(2)/\{1, -1\}$ bölümü olduğundan bu homomorfizma süreklidir. $SO(3)$'ün bir temsili ile bunun $\rho$ ile bileşkesinin değişmez alt uzayları aynıdır, dolayısıyla 2. madde son iddiayı verir.
:::

@cor:lhaa-complete-reducibility gereğince $SU(2)$'nin sonlu boyutlu her $V$ temsili $V_m$ uzaylarının bir toplamıdır. $a_m$, $V_m$'nin katlılığı olmak üzere $V \cong \bigoplus_m a_mV_m$ yazarız.

## Dönmeler

$\rho$ dönüşümünü sabitleriz. $(x, y, z) \in \mathbb{R}^3$ noktasına şu matris karşılık gelir:
$$ M(x, y, z) = \begin{pmatrix} iz & -y + ix \\ y + ix & -iz \end{pmatrix} \in \mathfrak{su}(2) , \qquad M(\rho(g)v) = g\,M(v)\,g^{-1} . $$ {#eq:sutw-rotation}
Bu, sanal kuaterniyonların sağ elli $-k, j, i$ ortonormal tabanı için @thm:lgp-su2-so3 teoremindeki dönüşümdür: $M(x, y, z)$, @eq:lgp-quaternion-matrix içinde $-xk + yj + zi$ kuaterniyonunun matrisidir. Demek ki $\cos\frac\theta2 + \sin\frac\theta2\,\mathbf{n}$, $\mathbf{n}$ çevresinde $\theta$ açılı dönmeye gider. Özel olarak
$$ \begin{aligned} d(t) &\mapsto \text{açısı } 2t \text{ olan, } z\text{ ekseni çevresindeki dönme} , \\ r(\beta) = \begin{pmatrix} \cos\frac\beta2 & -\sin\frac\beta2 \\ \sin\frac\beta2 & \cos\frac\beta2 \end{pmatrix} &\mapsto \text{açısı } \beta \text{ olan, } y\text{ ekseni çevresindeki dönme} . \end{aligned} $$ {#eq:sutw-turns}

::: pitfall pit:sutw-half-angle (2 çarpanı)
$d(t)$'nin $t$ parametresi, dönmenin $\theta = 2t$ açısının yarısıdır. Demek ki $d(t)$, $p_j$ üzerinde $e^{i(m - 2j)t} = e^{i(m/2 - j)\theta}$ ile etki eder ve $m/2 - j$ ancak ve ancak $m$ çift sayıysa tam sayıdır.
:::

::: example ex:sutw-small ($V_1$ ve $V_2$)
$m = 1$ için taban $p_0 = z_2$, $p_1 = -z_1$'dir. @eq:sutw-action gereğince $gp_0 = \bar bz_1 + az_2 = ap_0 - \bar bp_1$ ve $gp_1 = bp_0 + \bar ap_1$'dir. Demek ki $g$'nin matrisi $g$'nin kendisidir ve $V_1 \cong \mathbb{C}^2$'dir.

$m = 2$ için $V_2$ uzayı, $\rho(g)$ dönmeleriyle birlikte $\mathbb{C}^3$'e izomorftur. $\mathbb{R}^3$ üzerindeki doğrusal fonksiyonlar olarak yazıldığında taban şudur:
$$ p_0 = -\tfrac{1}{\sqrt2}(x - iy) , \qquad p_1 = z , \qquad p_2 = \tfrac{1}{\sqrt2}(x + iy) . $$ {#eq:sutw-linear-functions}
$z$ ekseni çevresinde $\theta$ açılı dönme $x - iy$ fonksiyonunu $e^{i\theta}(x - iy)$'ye götürür, dolayısıyla ağırlığı $2$'dir. Demek ki uzay $m \ge 2$ olan bir $V_m$ içerir ve boyutu $3$ olduğundan $V_2$'dir. $F$ operatörü, @eq:sutw-ladder içinde olduğu gibi $Fp_0 = \sqrt2\,p_1$ ve $Fp_1 = \sqrt2\,p_2$ verir.
:::

::: check chk:sutw-irreducible
1. Hangi $V_m$'ler $SO(3)$'ün temsilidir ve boyutları nedir?
2. $V_3$'ün ağırlıklarını bulun ve $EFp_0$'ı hesaplayın.
3. $z_1, z_2$'nin $m$ dereceli gerçek polinomlarının gerçek uzayı $SU(2)$ altında değişmez midir?
:::
