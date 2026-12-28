---
title: "Tek bir ölçekten bütün ölçeklere"
source: content/N11-elliptic-equations/10-krylov-safonov/05-eks-covering.md
source_hash: "7a70fb6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir örtü lemması

Ölçü kestirimi tek bir küpe ve tek bir yüksekliğe bakar. Onu küçük küpler üzerinde ve $M$, $M^2$, $M^3$ ve böyle devam eden yüksekliklerle kullanmak istiyoruz. Kümeler hakkında bir lemma küçük küpleri bir araya getirir.

$Q_1$'i $2^n$ eşit küpe bölün, bunların her birini $2^n$ eşit küpe bölün ve böyle devam edin. $Q_1$'in kendisiyle birlikte, ortaya çıkan bütün küpler $Q_1$'in *dyadik küpleridir*. Her $Q \ne Q_1$ dyadik küpü, kenarı iki kat olan tek bir küpün bölünmesiyle elde edilmiştir; bu küp onun *öncülüdür*.

::: lemma lem:eks-covering (Öncüllerle örtme)
$E \subset G \subset Q_1$ ölçülebilir, $0 < \delta < 1$ ve $|E| \le \delta$ olsun. $|E \cap Q| > \delta \, |Q|$ olan her $Q \ne Q_1$ dyadik küpü için $Q$'nun öncülünün $G$'nin içinde olduğunu varsayın. O zaman $|E| \le \delta \, |G|$'dir.
:::

::: proof
$Q_1$ üzerindeki $\mathbf{1}_E$ fonksiyonu ve $\delta \ge |E|$ yüksekliği için @lem:ecz-stopping-cubes lemmasının durma küplerini alın. Onun ispatındaki kuruluş gereğince bunlar, ortak iç noktası olmayan $Q_1', Q_2', \dots$ dyadik küpleridir ve her biri, ortalaması en çok $\delta$ olan bir küpün bölünmesiyle elde edilmiştir. Her birinde $|E \cap Q_k'| > \delta \, |Q_k'|$'dür ve onların dışında hemen her yerde $\mathbf{1}_E \le \delta < 1$'dir. Demek ki $E$'nin hemen her noktası bu küplerden birindedir. $|E| \le \delta$ olduğundan hiçbiri $Q_1$ değildir. Demek ki her birinin bir $P_k$ öncülü vardır. Varsayım gereğince $P_k \subset G$'dir. $P_k$ küpü bölünmüştür, dolayısıyla $\mathbf{1}_E$'nin onun üzerindeki ortalaması $\delta$'dan büyük değildi: $|E \cap P_k| \le \delta \, |P_k|$.

$P_k$'lerin ikisi eşit olabilir ya da biri bir başkasının içinde olabilir. Yalnızca daha büyük bir öncülün içinde olmayanları, her birini bir kez olmak üzere, tutun. Bunların ortak iç noktaları yoktur ve yine de $E$'nin hemen hemen tamamını örterler. Demek ki
$$ |E| \le \sum_P |E \cap P| \le \delta \sum_P |P| \le \delta \, |G| . $$
:::

@fig:eks-covering, üç parçalı bir $E$ kümesi için küpleri ve öncüllerini gösteriyor.

::: figure fig:eks-covering {fig=n11-eks-covering width=0.9}
$\delta = \frac12$ ile örtü lemması. (a) Birim karedeki $E$ kümesi. (b) $E$'nin yarısından çoğunu doldurduğu en büyük dyadik küpler, çerçeveleriyle, ve öncüllerinin $G$ birleşimi, açık renkte. Lemma $|E| \le \frac12 |G|$ der.
:::

Lemma, neredeyse dolu olan küpler hakkındaki bilgiyi bir kazanca çevirir. $E$ kümesi $Q$'da yoğunsa bütün öncül, daha büyük olan $G$ kümesinin içindedir. Demek ki $G$, $E$'den sabit bir çarpanla daha büyüktür.

## Büyük değerlerin azalması

::: theorem thm:eks-weak-harnack (Zayıf Harnack eşitsizliği)
Şu özelliği olan $\varepsilon \in (0, 1)$ ve $C$ evrensel sabitleri vardır. $R > 0$ ve $Q_{4 \sqrt n R}(x_0) \subset U$ olsun. $u \in W^{2,n}_{\mathrm{loc}}(U)$, $f_- \in L^n(Q_{4 \sqrt n R}(x_0))$ olmak üzere, $Q_{4 \sqrt n R}(x_0)$'da hemen her yerde $u \ge 0$ ve $-A : D^2 u \ge f$ ile verilsin. $N$ şöyle tanımlansın:
$$ N = \min_{Q_{3R}(x_0)} u + R \, \lVert f_- \rVert_{L^n(Q_{4 \sqrt n R}(x_0))} . $$ {#eq:eks-n}
O zaman her $t > 0$ için
$$ |\{ x \in Q_R(x_0) : u(x) > t \}| \le C \, |Q_R| \, \Big( \frac Nt \Big)^\varepsilon . $$ {#eq:eks-decay}
:::

::: proof
*Normalleştirilmiş durum.* Önce, @lem:eks-measure lemmasındaki gibi, $x_0 = 0$, $R = 1$, $\min_{Q_3} u \le 1$ ve $\lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$ olsun. Tümevarımla şunu gösteririz:
$$ |\{ x \in Q_1 : u(x) > M^k \}| \le (1 - \mu)^k \qquad (k = 1, 2, \dots) . $$ {#eq:eks-induction}
$k = 1$ için bu, @eq:eks-measure eşitsizliğinden çıkar. $k \ge 2$ olsun ve bu, $k - 1$ için doğru olsun. @lem:eks-covering lemmasını şunlarla kullanırız:
$$ E = \{ x \in Q_1 : u > M^k \} , \qquad G = \{ x \in Q_1 : u > M^{k-1} \} , \qquad \delta = 1 - \mu . $$
$E \subset G$ ve $|E| \le |\{ x \in Q_1 : u > M \}| \le \delta$'dır.

$i \ge 1$ ile $Q = Q_{2^{-i}}(y_0)$, $|E \cap Q| > \delta |Q|$ olan bir dyadik küp olsun ve $P$ onun öncülü olsun. $P$'nin $G$'nin içinde olmadığını, dolayısıyla bir $z \in P$ için $u(z) \le M^{k-1}$ olduğunu varsayın. $Q$'ya bir büyüteçle bakarız. $v$ şöyle tanımlansın:
$$ v(y) = M^{-(k-1)} \, u(y_0 + 2^{-i} y) . $$ {#eq:eks-rescaled}
$y \mapsto y_0 + 2^{-i} y$ dönüşümü $Q_1$'i $Q$'ya götürür. $Q_3$'ü, $P$'yi içeren bir küpe götürür, dolayısıyla $\min_{Q_3} v \le 1$'dir. $Q_{4 \sqrt n}$'yi $Q_{4 \sqrt n}$'nin içine götürür, çünkü $\frac12 + 2^{-i} \cdot 2 \sqrt n \le \frac12 + \sqrt n \le 2 \sqrt n$'dir. Demek ki $v$ orada tanımlıdır ve $\ge 0$'dır. Matrisi, aynı sınırlarla, $A(y_0 + 2^{-i} y)$, sağ tarafı $\tilde f(y) = 2^{-2i} M^{-(k-1)} f(y_0 + 2^{-i} y)$'dir. Değişken değiştirme şunu verir:
$$ \lVert \tilde f_- \rVert_{L^n(Q_{4 \sqrt n})} \le 2^{-2i} \, 2^i \, M^{-(k-1)} \lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0 . $$ {#eq:eks-rescaled-norm}
Demek ki @lem:eks-measure $v$ için geçerlidir ve $|\{ y \in Q_1 : v \ge M \}| \le 1 - \mu$'dür. Eski değişkenlerle $|\{ x \in Q : u > M^k \}| \le \delta |Q|$'dur. Bu, $Q$'nun seçimiyle çelişir, dolayısıyla $P \subset G$'dir. Lemma $|E| \le \delta |G| \le (1 - \mu)^k$ verir.

*Bir kuvvet.* $\varepsilon = - \frac{\log(1 - \mu)}{\log M}$ olsun, yani $M^{-\varepsilon} = 1 - \mu$ olsun. $\mu \le \frac12$ ve $M \ge 2$ olduğundan $0 < \varepsilon \le 1$'dir. $s \ge 1$ için $M^k \le s < M^{k+1}$ olan bir $k \ge 0$ alın. O zaman
$$ |\{ x \in Q_1 : u > s \}| \le (1 - \mu)^k = \frac{M^{-\varepsilon (k+1)}}{1 - \mu} \le 2 s^{-\varepsilon} . $$ {#eq:eks-decay-one}
$s < 1$ için sağ taraf $1 = |Q_1|$'den büyüktür, dolayısıyla @eq:eks-decay-one her $s > 0$ için geçerlidir.

*Genel durum.* $N > 0$ ve $N' = (1 + \frac{1}{\varepsilon_0}) N$ olsun. $v(y) = \frac{1}{N'} u(x_0 + Ry)$ fonksiyonu $\min_{Q_3} v \le 1$'i sağlar. Sağ tarafı $\frac{R^2}{N'} f(x_0 + Ry)$'dir ve bunun negatif kısmının normu $\frac{R}{N'} \lVert f_- \rVert_{L^n(Q_{4 \sqrt n R}(x_0))} \le \varepsilon_0$'dır. Demek ki @eq:eks-decay-one $v$ için geçerlidir. $t = N' s$ ile bu, $C = 2 (1 + \frac{1}{\varepsilon_0})^\varepsilon$ olan @eq:eks-decay eşitsizliğidir. $N = 0$ ise aynı uslamlamayı herhangi bir $N > 0$ sayısıyla kullanın ve onu $0$'a götürün.
:::

Teoremde $\varepsilon$'u küçültebiliriz, çünkü $N > t$ için sınır aşikârdır. Demek ki $\varepsilon < 1$ bir kısıtlama değildir. İspat, $n$ üssünün burada da $f$ için neden doğru üs olduğunu gösterir: @eq:eks-rescaled-norm gereğince $f$'nin $L^n$'deki normu küçük küplerde $2^{-i}$ çarpanıyla küçülür. Ölçek değiştirmek zarar vermez.

Ad şu biçimden gelir. Harnack eşitsizliği $\sup u$'yu $\inf u$ ile sınırlar. Bir üst çözüm için yalnızca küçük bir kuvvetin bir ortalama değerini elde ederiz. $q = \frac\varepsilon2$ ile $u^q$'ya uygulanan katmanlı pasta formülü (@prop:fub-layer-cake) gereğince ve $t \le N$ için $|\{ u > t \}| \le |Q_R|$ ile
$$ \frac{1}{|Q_R|} \int_{Q_R(x_0)} u^q \, dx \le N^q + C \int_N^\infty q \, t^{q-1} \Big( \frac Nt \Big)^{2q} dt = (1 + C) \, N^q . $$ {#eq:eks-mean}

::: example ex:eks-tiny (Sabitlerin büyüklüğü)
$n = 2$ ve $a_0 = a_1 = 1$ olsun. O zaman $\alpha = 2$, $K = 20.57$ ve $M = 985$'tir. $0$'da $-\Delta \varphi = 63\,195$'tir ve bu $C_\varphi$'dir. $C_* = \frac{4 \sqrt2}{2 \sqrt\pi} = 1.596$ ile ispat $\mu = (2 \cdot 1.596 \cdot 63\,195)^{-2} = 2.46 \cdot 10^{-11}$ ve $\varepsilon = 3.6 \cdot 10^{-12}$ verir. $-\Delta$ ve $f = 0$ için bir ortalama değerler zinciri $\varepsilon = 1$ verir. Demek ki ispat, $\varepsilon$'un pozitif olduğunu gösterir, daha fazlasını değil.
:::

::: example ex:eks-decay (Üs küçük olmak zorundadır)
Küçük $\varepsilon$ yalnızca ispatın bir zayıflığı değildir. $n \ge 2$ olsun ve $A(x)$'in $x$ yönünde $a_0$ özdeğeri, ortogonal yönlerde $a_1$ özdeğeri olsun. $q = (n - 1) \frac{a_1}{a_0} - 1 > 0$ ve $\delta > 0$ ile $u(x) = (|x|^2 + \delta^2)^{-q/2}$ olsun. $u$'nun ikinci türevleri şunu verir:
$$ A : D^2 u = q \, (|x|^2 + \delta^2)^{-\frac q2 - 2} \big( (q + 2) a_0 |x|^2 - (a_0 + (n - 1) a_1) (|x|^2 + \delta^2) \big) . $$
$(q + 2) a_0 = a_0 + (n-1) a_1$ olduğundan bu negatiftir. Demek ki $u$ pozitif bir üst çözümdür ve her $\delta$ için $\min_{Q_3} u \le (\frac{9n}{4})^{-q/2}$'dir. Ama $\delta \to 0$ ve büyük $t$ için $\{ u > t \}$ kümesi, yarıçapı $t^{-1/q}$ ve ölçüsü $\omega_n \, t^{-n/q}$ olan bir yuvara yakınsar. Demek ki @eq:eks-decay ancak $\varepsilon \le \frac nq$ ile geçerli olabilir ve bu sınır, $\frac{a_1}{a_0} \to \infty$ iken $0$'a yakınsar. @fig:eks-decay üç durumu gösteriyor.
:::

::: figure fig:eks-decay {fig=n11-eks-decay width=0.8}
Düzlemde $a_0 = 1$, $a_1 = k$ ve $\delta = 0.001$ ile @ex:eks-decay örneğindeki fonksiyonlar için $\{ u > t \} \cap Q_1$'in ölçüsü, $t$'ye karşı. Logaritmik ölçeklerde eğimler $-\frac{2}{k-1}$'dir: $k = 2$ için $-2$, $k = 3$ için $-1$ ve $k = 5$ için $-\frac12$.
:::

::: check chk:eks-covering
1. @lem:eks-covering lemmasında $\delta = \frac12$ ve $E = [0, \frac14]$ olsun; boyut $1$'dir ve $Q_1$'in yerine $[0, 1]$ konmuştur. İzin verilen en küçük $G$ kümesi hangisidir?
2. @thm:eks-weak-harnack teoreminin ispatı @lem:eks-measure lemmasına neden yalnızca verilen $A$ için değil, aynı sınırları olan bütün matrisler için gerek duyar?
3. $Q_{4 \sqrt n}$'de $-A : D^2 u \ge 0$ ile $u \ge 0$ olsun ve bir $x \in Q_3$ için $u(x) = 0$ olsun. @thm:eks-weak-harnack $Q_1$'de $u$ hakkında ne söyler?
:::
