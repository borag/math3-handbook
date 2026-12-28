---
title: "Harnack eşitsizliği"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/04-edg-harnack.md
source_hash: "d66b87fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u \ge 0$ harmonik fonksiyonları için N9, kompakt bir kümedeki en büyük ve en küçük değerin oranının sınırlı olduğunu ispatladı (@thm:plp-harnack). İspat ortalama değer özelliğini kullanıyordu. Moser yalnızca test fonksiyonları kullanan ve bu yüzden bütün katsayılar için işleyen bir ispat buldu. Bu kısımda sağ taraf $0$'dır ve $n \ge 3$ için $\chi = \frac{n}{n - 2}$'dir. $n = 2$ için $\chi > 1$, sabitlerin bağlı olabileceği herhangi bir sayı olsun.

## Bütün kuvvetler birden

$u \ge \varepsilon > 0$ olsun. @eq:edg-mean formülünü negatif $p$ ile de okursak $m_p(u, B)$ ortalamaları bütün $p \ne 0$ için anlamlıdır. $p = -\infty$'daki $\inf_B u$'dan $p = \infty$'daki $\sup_B u$'ya artarlar. Harnack eşitsizliği iki ucun karşılaştırılabilir olduğunu söyler. Bir uçtan ötekine yürürüz (@fig:edg-powers).

::: figure fig:edg-powers {fig=n11-edg-powers width=0.85}
Pozitif bir fonksiyonun $1$ ile $16$ arasındaki değerleri için $m_p(u, B)$ ortalaması, $p$'ye karşı. $p$'nin ölçeği, iki uç da görünsün diye sıkıştırılmıştır. Oklar ispatın yürüyüşünü gösterir: $-p_0$'dan $-\infty$'a ve $p_0$'dan sağa Moser yinelemesi ve $-p_0$ ile $p_0$ arasında, @lem:ecz-exponential lemmasının kurduğu köprü.
:::

::: proposition prop:edg-moser (Pozitif bir fonksiyonun kuvvetleri)
Bir $\varepsilon > 0$ için $u \ge \varepsilon$ ile $u \in H^1(B_R)$ olsun. $C$ sabitleri yalnızca $n$, $a_0$ ve $a_1$'e, söylendiği yerde $p$ ve $\bar p$'ye de bağlıdır.

1. $-\operatorname{div}(A \nabla u) \le 0$ ve $p > 1$ ise $\sup_{B_{R/2}} u \le C \, m_p(u, B_R)$'dir; burada $C$, $p$'ye de bağlıdır.
2. $-\operatorname{div}(A \nabla u) \ge 0$ ve $p > 0$ ise $\sup_{B_{R/2}} u^{-p} \le \frac{C}{|B_R|} \int_{B_R} u^{-p} \, dx$'tir.
3. $-\operatorname{div}(A \nabla u) \ge 0$ ve $0 < p < \bar p < \chi$ ise $m_{\bar p}(u, B_{R/2}) \le C \, m_p(u, B_R)$'dir; burada $C$, $p$ ve $\bar p$'ye de bağlıdır.
:::

::: proof
$R = 1$ olsun.

*Bir kuvvetin enerjisi.* $s \ne 0, 1$ olsun. 1. maddede $s > 1$, 2. ve 3. maddede $s < 1$ olsun. Test fonksiyonu, $\eta \in C_c^\infty(B_1)$, $0 \le \eta \le 1$ ile $\eta^2 u^{s-1}$'dir. Buna izin vardır, çünkü $u$ alttan sınırlıdır ve 1. maddede @thm:edg-bounded gereğince $\eta$'nın desteği üzerinde sınırlıdır. Şunu elde ederiz:
$$ (s - 1) \int \eta^2 u^{s-2} A \nabla u \cdot \nabla u + 2 \int \eta \, u^{s-1} A \nabla u \cdot \nabla \eta \ \le 0 \ \text{ ya da } \ge 0 . $$
İki durumda da $s - 1$'in işareti doğru olandır ve
$$ |s - 1| \, a_0 \int \eta^2 u^{s-2} |\nabla u|^2 \, dx \le 2 a_1 \int \eta \, u^{s-1} |\nabla u| |\nabla \eta| \, dx . $$
Cauchy ve Schwarz eşitsizliği gereğince
$$ \int \eta^2 u^{s-2} |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2 (s - 1)^2} \int u^s |\nabla \eta|^2 \, dx . $$ {#eq:edg-power}
$\nabla u^{s/2} = \frac s2 u^{s/2 - 1} \nabla u$ olduğundan $\eta u^{s/2}$ fonksiyonunun enerjisi en çok $C \big( 1 + \frac{s^2}{(s-1)^2} \big) \int u^s |\nabla \eta|^2$'dir.

*Tek bir adım.* $\frac12 \le \rho < r \le 1$ olsun ve $B_\rho$ üzerinde $\eta = 1$, desteği $B_r$'de ve $|\nabla \eta| \le \frac{C}{r - \rho}$ olsun. O zaman $2\chi$ üssüyle @lem:edg-volume şunu verir:
$$ \Big( \int_{B_\rho} u^{s\chi} \, dx \Big)^{1/\chi} \le \frac{C}{(r - \rho)^2} \Big( 1 + \frac{s^2}{(s - 1)^2} \Big) \int_{B_r} u^s \, dx . $$ {#eq:edg-moser-step}
$s$ kuvveti, daha küçük bir yuvarda, daha büyük $s \chi$ kuvveti olmuştur.

*Madde 1 ve 2.* 1. maddede $s_0 = p$, 2. maddede $s_0 = -p$ olsun ve $s_j = \chi^j s_0$ olsun. O zaman $\frac{s_j}{s_j - 1}$, 1. maddede en çok $\frac{p}{p-1}$, 2. maddede en çok $1$'dir. $r_j = \frac12 + 2^{-j-1}$ ile
$$ Y_j = \Big( \int_{B_{r_j}} u^{s_j} \, dx \Big)^{\chi^{-j}} \qquad \text{için şu geçerlidir: } \qquad Y_{j+1} \le \big( C 4^j \big)^{\chi^{-j}} Y_j . $$
$\chi^{-j}$ ve $j \chi^{-j}$'nin toplamları yakınsar, dolayısıyla bütün $j$'ler için $Y_j \le C Y_0 = C \int_{B_1} u^{s_0} \, dx$'tir. $g = u^{s_0}$ ve $T < \sup_{B_{1/2}} g$ olsun. $\{ g > T \} \cap B_{1/2}$ kümesinin pozitif bir $\mu$ ölçüsü vardır ve $Y_j \ge \mu^{\chi^{-j}} T \to T$'dir. Demek ki $\sup_{B_{1/2}} g \le C Y_0$'dır.

*Madde 3.* $s_0 = \chi^{-l} \bar p \le p$ olan bir $l \ge 1$ tam sayısı seçin. $j < l$ için $s_j = \chi^j s_0$ kuvvetleri en çok $\frac{\bar p}{\chi} < 1$'dir. Demek ki yarıçapları $1$ ile $\frac12$ arasında olan $l$ adım $s_0$'dan $\bar p$'ye götürür ve $m_{s_0} \le m_p$'dir.
:::

Bu, **Moser yinelemesi**dir (Moser iteration). $p = 2$ ile 1. madde @thm:edg-bounded teoreminin sınırını yeniden verir, ama ispatımız $u$'nun sınırlı olduğunu bilmek için o teoremi kullandı.

Yineleme negatif kuvvetlerden pozitif kuvvetlere geçemez: $s = 0$'da kuvvet sabittir ve bize hiçbir şey söylemez. Ama @eq:edg-power $s = 0$ için hâlâ geçerlidir. Logaritma için bir kestirim olur: $u \ge \varepsilon$ ve $-\operatorname{div}(A \nabla u) \ge 0$ ise
$$ \int \eta^2 \, |\nabla \log u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int |\nabla \eta|^2 \, dx . $$ {#eq:edg-log}
Sağ taraf $u$'yu içermez.

::: example ex:edg-log (Bir logaritma)
$n \ge 3$ olsun ve $u = |x|^{2-n}$ olsun; bu, $0$'ın dışında harmoniktir. Burada $w = \log u = -(n - 2) \log |x|$'tir ve
$$ \int_{B_r} |\nabla w|^2 \, dx = (n - 2)^2 \int_{B_r} \frac{dx}{|x|^2} = (n - 2) \, n \omega_n \, r^{n-2} . $$
Bu, $B_r$ üzerinde $\eta = 1$ için @eq:edg-log kestiriminin izin verdiği büyüklüktür. $w$ fonksiyonu sınırsızdır, ama bir sabite karesel ortalama uzaklığı bütün $B_r$ yuvarlarında aynıdır, çünkü $w(rx)$ ile $w(x)$'in farkı bir sabittir. $u_\varepsilon = (|x|^2 + \varepsilon^2)^{(2-n)/2}$ sınırlı fonksiyonları $-\Delta u_\varepsilon = n (n - 2) \, \varepsilon^2 (|x|^2 + \varepsilon^2)^{-(n+2)/2} \ge 0$'ı sağlar. $\varepsilon \to 0$ için $B_{1/2}$ üzerindeki infimumları sınırlı kalır, $m_p(u_\varepsilon, B_{1/2})$ ise yalnızca $p < \frac{n}{n-2}$ için sınırlı kalır. Demek ki sonraki teoremdeki aralık en iyisidir.
:::

## Ortalamadan minimuma

::: theorem thm:edg-weak-harnack (Zayıf Harnack eşitsizliği)
$B_R$'de $u \ge 0$ ve $-\operatorname{div}(A \nabla u) \ge 0$ ile $u \in H^1(B_R)$ olsun ve $0 < p < \chi$ ($n = 2$ için: $0 < p < \infty$) olsun. O zaman
$$ m_p(u, B_{R/2}) \le C \inf_{B_{R/2}} u , $$ {#eq:edg-weak-harnack}
burada $C$ yalnızca $n$, $a_0$, $a_1$ ve $p$'ye bağlıdır.
:::

::: proof
$u$ yerine $u + \varepsilon$ koyabilir ve sonunda $\varepsilon \to 0$ alabiliriz. Demek ki $u \ge \varepsilon > 0$ olsun ve $w = \log u$ olsun.

*Köprü.* $\rho = \frac{R}{3\sqrt n}$ olsun ve $Q_0$, merkezi $0$ ve kenarı $2\rho$ olan küp olsun. $Q \subset Q_0$, merkezi $z$ ve kenarı $l \le 2\rho$ olan bir küp olsun. O zaman $Q \subset B_{\sqrt n \, l/2}(z)$ ve $B_{\sqrt n \, l}(z) \subset B_{3 \sqrt n \rho} = B_R$'dir. @eq:edg-log kestirimini $Q$ üzerinde $\eta = 1$, $B_{\sqrt n \, l}(z)$'de destek ve $|\nabla \eta| \le \frac Cl$ ile kullanırız. Kenarı $l$ olan bir küpe ölçeklenmiş @thm:esm-poincare-wirtinger ile birlikte
$$ \frac{1}{|Q|} \int_Q |w - w_Q| \, dx \le m_2(w - w_Q, Q) \le C l \, m_2(|\nabla w|, Q) \le M , $$
burada $M$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır. Demek ki $w$, @lem:ecz-exponential lemmasının varsayımını sağlar. $p_0 = c_n / (2M)$ ile lemma şunu verir:
$$ \frac{1}{|Q_0|} \int_{Q_0} u^{p_0} \, dx \cdot \frac{1}{|Q_0|} \int_{Q_0} u^{-p_0} \, dx \le 9 . $$ {#eq:edg-bridge}

*Yürüyüş.* $B_\rho \subset Q_0$'dır, dolayısıyla @eq:edg-bridge, daha büyük bir sabitle, $B_\rho$ için geçerlidir. $B_\rho$'da @prop:edg-moser önermesinin 2. maddesi gereğince
$$ m_{p_0}(u, B_\rho)^{p_0} \le C \Big( \frac{1}{|B_\rho|} \int_{B_\rho} u^{-p_0} \, dx \Big)^{-1} \le C \inf_{B_{\rho/2}} u^{p_0} . $$
3\. madde, $p > p_0$ ise $m_p(u, B_{\rho/2}) \le C \, m_{p_0}(u, B_\rho)$ verir. ($n = 2$ için $\chi > p$ seçin.) $p \le p_0$ için bu, Hölder eşitsizliğinden çıkar. Demek ki @eq:edg-weak-harnack, iki tarafta da $B_{R/2}$ yerine $B_{\kappa R}$ ile geçerlidir; burada $\kappa = \frac{1}{6 \sqrt n}$'dir.

*Daha büyük yuvar.* $x \in B_{R/2}$ için $D(x) = B_{\kappa R/2}(x)$ olsun. Sonucu $B_{R/2}(x) \subset B_R$'ye uygularız: $u^p$'nin $D(x)$ üzerindeki ortalaması en çok $C \inf_{D(x)} u^p$'dir. $|x - y| \le \frac{\kappa R}{2}$ ise $D(x) \cap D(y)$, $\frac{\kappa R}{4}$ yarıçaplı bir yuvar içerir. Demek ki $D(x) \cap D(y)$ üzerindeki ortalama, $D(y)$ üzerindeki ortalamanın en çok $C$ katıdır ve
$$ \inf_{D(x)} u^p \le C \inf_{D(y)} u^p . $$
$B_{R/2}$'nin herhangi iki noktasını en çok $\frac2\kappa + 1$ adımlık bir zincirle birleştiririz. Demek ki bu eşitsizlik, daha büyük bir $C$ ile, bütün $x, y \in B_{R/2}$ için geçerlidir. $B_{R/2}$'yi, sayısı yalnızca $n$'ye bağlı olan $D(x_i)$ kümeleriyle örtün. $u^p$'nin $B_{R/2}$ üzerindeki integrali her $y \in B_{R/2}$ için en çok $C R^n \inf_{D(y)} u^p$'dir ve iddia budur.
:::

**Zayıf Harnack eşitsizliği** (weak Harnack inequality), belirli büyüklükte bir küme üzerinde büyük olan bir üst çözümün her yerde büyük olduğunu söyler. Bu, sayılarla bir güçlü maksimum ilkesidir. Onu @lem:edg-oscillation ile karşılaştırın: orada $1 - w$, yuvarın bir parçası üzerinde en az $1$ olan bir üst çözümdür.

::: theorem thm:edg-harnack (Zayıf çözümler için Harnack eşitsizliği)
$U$ açık ve bağlantılı olsun ve $K \subset U$ kompakt ve boş olmayan bir küme olsun. $U$'da $\operatorname{div}(A \nabla u) = 0$'ın $u \ge 0$ olan her $u \in H^1(U)$ zayıf çözümü için, yalnızca $n$, $a_0$, $a_1$, $U$ ve $K$'ye bağlı bir $C$ sabitiyle
$$ \max_K u \le C \min_K u $$ {#eq:edg-harnack}
$U = B_R$ ve $K = \bar B_{R/2}$ için sabit yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.
:::

::: proof
@thm:edg-holder gereğince $u$ süreklidir. $p = \frac{1 + \chi}{2}$ olsun, böylece $1 < p < \chi$'dir ve $B_{4r}(x) \subset U$ olsun. $u + \varepsilon$ için @prop:edg-moser önermesinin 1. maddesi ve sonra $B_{4r}(x)$'te @thm:edg-weak-harnack şunu verir:
$$ \sup_{B_r(x)} u \le C \, m_p(u, B_{2r}(x)) \le C \inf_{B_{2r}(x)} u . $$ {#eq:edg-harnack-local}
$|x - y| \le r$ ve $B_{4r}(y) \subset U$ olsun. O zaman $B_r(y) \subset B_{2r}(x)$'tir ve böylece $\inf_{B_{2r}(x)} u \le \sup_{B_r(y)} u \le C \inf_{B_{2r}(y)} u$'dur. $U$'da $K$'yi içeren bağlantılı kompakt bir küme, $B_{4r} \subset U$ olan, aynı $r$ yarıçaplı sonlu sayıda $B_r$ yuvarıyla örtülür. Demek ki $K$'nin herhangi iki noktası, adımları $\le r$ olan ve adım sayısı sınırlı bir zincirle birleşir. $U = B_R$ ve $K = \bar B_{R/2}$ için $r = \frac R8$ ve doğru parçaları üzerinde en çok $8$ adımlı zincirler alın.
:::

Bu, **zayıf çözümler için Harnack eşitsizliği**dir (Harnack's inequality for weak solutions). @thm:edg-holder teoremindeki azalmayı, sağ taraf olmadan, yeniden verir. $\omega(R)$, $u$'nun $B_R$'deki salınımı olsun. $\sup_{B_R} u - u$ da $u - \inf_{B_R} u$ da $B_R$'de $\ge 0$ olan çözümlerdir. @eq:edg-harnack eşitsizliğini $K = \bar B_{R/2}$ ile ikisine de uygular ve iki eşitsizliği toplarız. Sonuç şudur:
$$ \omega(R) + \omega(\tfrac R2) \le C \big( \omega(R) - \omega(\tfrac R2) \big) , \qquad \text{dolayısıyla } \quad \omega(\tfrac R2) \le \frac{C - 1}{C + 1} \, \omega(R) . $$ {#eq:edg-harnack-decay}

::: corollary cor:edg-liouville (Liouville teoremi)
$A$, $\mathbb{R}^n$ üzerinde @eq:ewk-elliptic koşulunu sağlasın ve $u$, her $B$ yuvarı için $H^1(B)$'de olsun ve $\mathbb{R}^n$'de $\operatorname{div}(A \nabla u) = 0$ olsun. $u$ alttan sınırlıysa $u$ sabittir.
:::

::: proof
$v = u - \inf u \ge 0$ olsun. @thm:edg-harnack gereğince $\sup_{B_{R/2}} v \le C \inf_{B_{R/2}} v$'dir ve $C$, $R$'ye bağlı değildir. Sağ taraf $R \to \infty$ için $0$'a gider.
:::

::: pitfall pit:edg-harnack (Yuvarlar arasındaki boşluk)
@eq:edg-harnack $K$'deki değerleri karşılaştırır ve $K$'nin $\partial U$'ya uzaklığı pozitiftir. $K$, $\partial U$'ya yaklaştığında sabit büyümelidir: $(0, 1)^2$'deki $u = x_1$ fonksiyonu pozitif bir çözümdür ve $\inf u = 0$'dır. İşaret de önemlidir. $B_1$'de $u = x_1$ için hiçbir sabit işe yaramaz.
:::

::: check chk:edg-harnack
1. İspat, @prop:edg-moser önermesinin hangi maddeleri için $p = 1$'e izin verir?
2. $u \ge 0$, $B_R$'de bir üst çözüm olsun ve $B_{R/2}$'nin yarısı üzerinde $u \ge 1$ olsun. Yalnızca $n$, $a_0$ ve $a_1$'e bağlı bir $c > 0$ ile $B_{R/2}$'de $u \ge c$ olduğunu gösterin.
3. $u \ge 0$, $B_R$'de bir çözüm ve $u(0) = 0$ olsun. $u$ nedir?
4. $(-1, 1)$ üzerinde $u'' = 0$, $u \ge 0$ ve $K = [-\frac12, \frac12]$ için $\max_K u \le C \min_K u$ içindeki en iyi sabiti bulun.
:::
