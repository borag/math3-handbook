---
title: "Krylov ve Safonov teoremi"
source: content/N11-elliptic-equations/10-krylov-safonov/06-eks-harnack.md
source_hash: "ef2beb56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Harnack eşitsizliği

Şimdiye kadar $u$ bir üst çözümdü. $u$ bir çözümse azalma $u$ için ve $\ge 0$ olan her $K - u$ fonksiyonu için de geçerlidir. İkisi birlikte her noktada bir sınır verir.

::: theorem thm:eks-harnack (Krylov ve Safonov'un Harnack eşitsizliği)
Şu özelliği olan bir $C$ evrensel sabiti vardır. $B_{2R}(x_0) \subset U$ olsun ve $u \in W^{2,n}_{\mathrm{loc}}(U)$, $B_{2R}(x_0)$'da $u \ge 0$ ve, $f \in L^n(B_{2R}(x_0))$ olmak üzere, $B_{2R}(x_0)$'da hemen her yerde $-A : D^2 u = f$ ile verilsin. O zaman
$$ \sup_{B_R(x_0)} u \le C \Big( \inf_{B_R(x_0)} u + R \, \lVert f \rVert_{L^n(B_{2R}(x_0))} \Big) . $$ {#eq:eks-harnack}
:::

Bu ve @thm:eks-holder birlikte **Krylov-Safonov teoremi**ni (Krylov-Safonov theorem) oluşturur. Harmonik fonksiyonlar için böyle bir eşitsizlik ortalama değer formülünden, pürüzsüz katsayılar için Bölüm 6'nın kestirimlerinden çıkar. Yeni olgu, $C$'nin yalnızca $n$, $a_0$ ve $a_1$'i bilmesidir.

::: proof
*Normalleştirilmiş bir küp.* Şunu öne sürüyoruz: $Q_{4 \sqrt n} \subset U$, $Q_{4 \sqrt n}$'de $u \ge 0$ ve $-A : D^2 u = f$, $\min_{Q_3} u \le 1$ ve $\lVert f \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$ ise $\max_{Q_{1/2}} u \le M_0$ olacak biçimde evrensel bir $M_0$ vardır. Bu koşullar altında @eq:eks-decay-one, her $s > 0$ için $|\{ u > s \} \cap Q_1| \le 2 s^{-\varepsilon}$ der.

*Büyük bir değer daha büyük bir değer doğurur.* $\nu > 1$, $(2(\nu - 1))^\varepsilon \le \frac16$ olacak kadar $1$'e yakın olsun. Bir $z \in Q_{3/4}$ ve büyük bir $h$ için $u(z) = h$ olduğunu varsayın. $r$ şu sayı olsun:
$$ r^n = 6 \, \Big( \frac h2 \Big)^{-\varepsilon} . $$ {#eq:eks-radius}
$h \ge M_0$ ise ve $M_0$ yeterince büyükse $r \le \frac14$ ve $(\nu - 1) h \ge 1$'dir. Şunu gösteririz:
$$ \max_{Q_{4 \sqrt n \, r}(z)} u > \nu h . $$ {#eq:eks-growth}
Böyle olmadığını varsayın. $\frac38 + \frac{\sqrt n}{2} \le 2 \sqrt n$ olduğundan $Q_r(z) \subset Q_1$ ve $Q_{4 \sqrt n \, r}(z) \subset Q_{4 \sqrt n}$'dir. @eq:eks-decay-one gereğince
$$ \big| \{ u > \tfrac h2 \} \cap Q_r(z) \big| \le 2 \, \Big( \frac h2 \Big)^{-\varepsilon} = \frac{r^n}{3} . $$ {#eq:eks-large-part}
Şimdi $u$'ya yukarıdan bakın.
$$ v(y) = \frac{\nu h - u(z + ry)}{(\nu - 1) h} $$
fonksiyonu $Q_{4 \sqrt n}$ üzerinde $\ge 0$'dır ve $v(0) = 1$'dir. Sağ tarafının normu, @eq:eks-rescaled-norm içindeki gibi, $\frac{r}{(\nu - 1) h} \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(z))} \le \varepsilon_0$'dır. Demek ki @eq:eks-decay-one $v$ için geçerlidir. $u(z + ry) \le \frac h2$ ise $v(y) \ge \frac{\nu - 1/2}{\nu - 1} > \frac{1}{2(\nu - 1)}$'dir. Demek ki
$$ \big| \{ u \le \tfrac h2 \} \cap Q_r(z) \big| \le r^n \cdot 2 \, \big( 2 (\nu - 1) \big)^\varepsilon \le \frac{r^n}{3} . $$ {#eq:eks-small-part}
Bu iki küme, ölçüsü $r^n$ olan $Q_r(z)$'yi örter. Bu bir çelişkidir ve @eq:eks-growth geçerlidir.

*Tekrarlayın.* Bir $z_0 \in Q_{1/2}$ için $u(z_0) = h_0 > M_0$ olduğunu varsayın. $z_j \in Q_{3/4}$ olduğu sürece @eq:eks-growth şunları sağlayan bir $z_{j+1}$ noktası verir:
$$ h_{j+1} = u(z_{j+1}) > \nu h_j , \qquad |z_{j+1} - z_j|_\infty \le 2 \sqrt n \, r_j , \qquad r_j^n \le 6 \, \Big( \frac{\nu^j M_0}{2} \Big)^{-\varepsilon} . $$
$r_j$ sayıları, $\nu^{-\varepsilon/n}$ çarpanı evrensel olan bir geometrik dizinin terimlerinden büyük değildir. Demek ki $M_0$ yeterince büyükse $2 \sqrt n \sum_j r_j \le \frac18$'dir. O zaman bütün $z_j$'ler $Q_{3/4}$'tedir ve $u(z_j) \to \infty$'dur. Ama $u$, kompakt $Q_{3/4}$ kümesi üzerinde süreklidir. Demek ki böyle bir $z_0$ yoktur ve öne sürdüğümüz şey ispatlanmıştır.

*Herhangi bir büyüklükte bir küp.* $Q_{4 \sqrt n \, r}(x) \subset U$ ve orada $u \ge 0$ olsun. $N = \min_{Q_{3r}(x)} u + r \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(x))} > 0$ için, $N' = (1 + \frac{1}{\varepsilon_0}) N$ ile $\frac{1}{N'} u(x + ry)$ hakkındaki aynı iddia şunu verir:
$$ \max_{Q_{r/2}(x)} u \le C_H \, \Big( \min_{Q_{3r}(x)} u + r \, \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(x))} \Big) . $$ {#eq:eks-harnack-cube}
$N = 0$ için, son ispattaki gibi, küçük $N > 0$ sayıları kullanın.

*Küplerden yuvarlara.* $r = \frac{R}{4n}$ ve $x \in B_R(x_0)$ olsun. $Q_{4 \sqrt n \, r}(x)$'in noktalarının $x$'e uzaklığı en çok $2 \sqrt n \, r \cdot \sqrt n = \frac R2$'dir, dolayısıyla bu küp $B_{2R}(x_0)$'ın içindedir. $y \in B_R(x_0)$ için $x$'ten $y$'ye giden doğru parçasını $x = z_0, z_1, \dots, z_{8n} = y$ noktalarıyla $8n$ eşit parçaya bölün. Her birinin uzunluğu en çok $\frac{2R}{8n} = r$'dir, dolayısıyla $z_{i+1} \in Q_{3r}(z_i)$'dir ve @eq:eks-harnack-cube gereğince, $F = \lVert f \rVert_{L^n(B_{2R}(x_0))}$ ile, $u(z_i) \le C_H (u(z_{i+1}) + r F)$'dir. $8n$ adım sonra
$$ u(x) \le C_H^{8n} \, u(y) + 8n \, C_H^{8n} \, r F , $$
olur; burada $C_H \ge 1$ aldık. Bu, @eq:eks-harnack eşitsizliğidir.
:::

$h$'den $\nu h$'ye giden adım, iki kestirim arasında bir düellodur. $u$'nun büyük olduğu küme küçüktür, çünkü $u$ bir yerde en çok $1$'dir. $u$'nun büyük olmadığı küme küçüktür, çünkü $u$, $z$'de $h$ ve onun çevresinde en çok $\nu h$'dir. Bir küp, her biri onun en çok üçte biri olan iki kümenin birleşimi değildir.

## Hölder sürekliliği

::: theorem thm:eks-holder (Krylov ve Safonov'un Hölder kestirimi)
Şu özelliği olan $\gamma \in (0, 1)$ ve $C$ evrensel sabitleri vardır. $B_{2R}(x_0) \subset U$ olsun ve $u \in W^{2,n}_{\mathrm{loc}}(U)$, $f \in L^n(B_{2R}(x_0))$ ile $B_{2R}(x_0)$'da hemen her yerde $-A : D^2 u = f$'yi sağlasın. O zaman her $x, y \in B_R(x_0)$ için
$$ |u(x) - u(y)| \le C \, \Big( \frac{|x - y|}{R} \Big)^\gamma \Big( \sup_{B_{2R}(x_0)} |u| + R \, \lVert f \rVert_{L^n(B_{2R}(x_0))} \Big) . $$ {#eq:eks-holder}
:::

::: proof
$\sup_{B_{2R}(x_0)} |u| < \infty$ ve $F = \lVert f \rVert_{L^n(B_{2R}(x_0))}$ olsun. $x \in B_R(x_0)$ ve $0 < s \le R$ için $\omega(s)$, $u$'nun, $B_{2R}(x_0)$'ın bir alt kümesi olan $B_s(x)$ üzerindeki $\sup u - \inf u$ [[oscillation|salınımı]] olsun.

*İki ölçek.* $0 < s \le \frac R2$ olsun ve $m$ ile $M$, $u$'nun $B_{2s}(x)$ üzerindeki infimumu ile supremumu olsun. $u - m$ ve $M - u$ fonksiyonları orada $\ge 0$'dır ve denklemi $f$ ve $-f$ ile çözer. @thm:eks-harnack teoremindeki $C$ ile
$$ \sup_{B_s(x)} u - m \le C \big( \inf_{B_s(x)} u - m + sF \big) , \qquad M - \inf_{B_s(x)} u \le C \big( M - \sup_{B_s(x)} u + sF \big) . $$
Bunların toplamı $\omega(s) + \omega(2s) \le C (\omega(2s) - \omega(s)) + 2CsF$'dir. Demek ki
$$ \omega(s) \le \theta \, \omega(2s) + 2sF , \qquad \theta = \max \Big( \frac{C-1}{C+1} , \frac34 \Big) < 1 . $$ {#eq:eks-osc}

*Bütün ölçekler.* $s = 2^{-1} R$'den $s = 2^{-k} R$'ye kadar inerken bu şunu verir:
$$ \omega(2^{-k} R) \le \theta^k \, \omega(R) + 2RF \sum_{j=1}^k \theta^{k-j} 2^{-j} \le \theta^k \big( \omega(R) + 4RF \big) , $$ {#eq:eks-osc-all}
çünkü $\frac{1}{2 \theta} \le \frac23$'tür ve $\frac23$'ün kuvvetlerinin toplamı $2$'dir.

*İki nokta.* $\gamma = \log_2 \frac1\theta$ olsun, yani $0 < \gamma < 1$'dir. $0 < |x - y| < R$ ise $2^{-k-1} R \le |x - y| < 2^{-k} R$ olan $k \ge 0$'ı alın. O zaman
$$ |u(x) - u(y)| \le \omega(2^{-k} R) \le 2^{-k \gamma} \big( \omega(R) + 4RF \big) \le \Big( \frac{2 |x - y|}{R} \Big)^\gamma \big( 2 \sup_{B_{2R}(x_0)} |u| + 4RF \big) . $$
$|x - y| \ge R$ ise sol taraf en çok $2 \sup |u|$'dur ve gösterilecek bir şey yoktur.
:::

Fikir, yarıçap her yarıya indiğinde salınımın sabit bir parçasının yitirilmesidir. $\frac{a_1}{a_0}$ büyükse $C$ büyüktür, $\theta$ $1$'e yakındır ve $\gamma$ küçüktür.

Bölüm 9'da diverjans biçimi için aynı iki önerme vardır: @thm:edg-harnack ve @thm:edg-holder. İspatların sonları aynı biçimdedir, başlangıçlarında ise ortak hiçbir şey yoktur. Orada enerji, $\{ u > k \}$ düzey kümeleri için $L^2$'de bir eşitsizlik verir. Burada temas kümesi $L^n$'de bir eşitsizlik verir. İki teoremin hiçbiri ötekinden çıkmaz, çünkü genel olarak bir biçimdeki ölçülebilir katsayılı bir operatör öteki biçimde yazılamaz.

::: example ex:eks-power-holder (Açılıştaki fonksiyon)
$A$ ve $\gamma$, @prop:eks-nonuniqueness önermesindeki gibi olsun. $|x|^\gamma$ fonksiyonu $W^{2,n}(B_1)$'de değildir, dolayısıyla @thm:eks-holder ona uygulanmaz. Ama $u_\delta = (|x|^2 + \delta^2)^{\gamma/2}$'nin limitidir ve bu fonksiyonlar pürüzsüzdür. @ex:eks-decay örneğindeki formül, $q$, $a_0$ ve $a_1$'in yerine $-\gamma$, $1 + b$ ve $1$ konarak geçerlidir. $(2 - \gamma)(1 + b) = n + b$ olduğundan şunu verir:
$$ A : D^2 u_\delta = \gamma \, (n + b) \, \delta^2 \, (|x|^2 + \delta^2)^{\frac\gamma2 - 2} . $$ {#eq:eks-power-delta}
$\delta \to 0$ iken bu, her $x \ne 0$'da $0$'a yakınsar. $L^n(B_1)$'deki normu, limiti pozitif olan bir sayı çarpı $\delta^{\gamma - 1}$'dir ve $\infty$'a ıraksar. Demek ki @cor:eks-uniqueness sonucunun tekliği ile örnek bağdaşır: $L^n$'de bakıldığında $u_\delta$, sağ tarafı $0$ olan bir çözümden uzaktır.
:::

Kestirim pürüzsüz katsayılar için de yararlıdır. Ortak $a_0$ ve $a_1$ sınırlarıyla hemen her yerde $A_k \to A$ ise $u_k$ çözümlerinin $U$ içinde ortak bir süreklilik modülü vardır. Demek ki bir alt dizi kompakt kümeler üzerinde düzgün yakınsar. Pürüzlü bir $A$ için böyle bir limit genelleştirilmiş bir çözüm olarak alınabilir. Bu limit alt diziye bağlı olabilir: Nadirashvili, iki farklı limiti olan sınırlı ölçülebilir bir $A$ buldu [@nadirashvili1997].

::: check chk:eks-harnack
1. @eq:eks-growth eşitsizliğinin ispatı neden $u$'nun yalnızca bir üst çözüm değil, bir çözüm olmasını gerektirir?
2. @thm:eks-harnack teoreminin bir matris sınıfı için $C = 9$ ile geçerli olduğunu varsayın. @thm:eks-holder teoreminin ispatı hangi $\gamma$ üssünü verir?
3. $u \ge 0$, $\mathbb{R}^n$'de $A : D^2 u = 0$'ı ve $u(0) = 0$'ı sağlasın. $u = 0$ olduğunu gösterin.
:::
