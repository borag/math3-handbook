---
title: "Çözülebilirlik için Cartan ölçütü"
source: content/A9-lie-algebras/04-killing-form/04-kill-solvability.md
source_hash: "888850f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan sonra $k$, $\mathbb{C}$'nin bir alt cismidir. Operatörlerden oluşan bir $L$ Lie cebirinin ne zaman çözülebilir olduğunu soruyoruz. Lie teoremi, çözülebilir bir $L$'nin $\mathbb{C}$ üzerinde üçgen olduğunu söyler. Üçgen bir tabanda $[L, L]$'nin bir elemanı kesin üçgendir, dolayısıyla $L$'nin herhangi bir elemanıyla çarpımının izi $0$'dır. Cartan ölçütü bu sıfır izlerin yeterli olduğunu söyler.

## İz lemması

::: lemma lem:kill-trace-lemma (İz lemması) {lean="none: Mathlib has only an auxiliary form of the trace lemma for Cartan's criterion"}
$V$, $\mathbb{C}$ üzerinde sonlu boyutlu bir vektör uzayı ve $A \subseteq B$, $\mathfrak{gl}(V)$'nin alt uzayları olsun. Şu kümeyi tanımlayın:
$$ M = \{x \in \mathfrak{gl}(V) : [x, B] \subseteq A\} . $$
$x \in M$ ise ve bütün $y \in M$ için $\operatorname{tr}(xy) = 0$ ise $x$ nilpotenttir.
:::

::: proof
$V \neq 0$ alabiliriz. @thm:minp-jordan-chevalley gereğince, $s$ köşegenleştirilebilir, $n$ nilpotent ve $sn = ns$ olmak üzere $x = s + n$'dir. $V$'nin, $s = \operatorname{diag}(a_1, \dots, a_m)$ olan bir tabanını seçin. Her $a_i$'nin $0$ olduğunu gösteririz. $E \subseteq \mathbb{C}$, $a_1, \dots, a_m$'nin $\mathbb{Q}$ üzerinde gerdiği uzay olsun. Her $\mathbb{Q}$-doğrusal $f \colon E \to \mathbb{Q}$ dönüşümünün $0$ olduğunu göstermek yeter.

*Test operatörü.* $f$ verildiğinde aynı tabanda $y = \operatorname{diag}(f(a_1), \dots, f(a_m))$ koyun. Matris birimleri için
$$ [s, E_{ij}] = (a_i - a_j)E_{ij}, \qquad [y, E_{ij}] = (f(a_i) - f(a_j))E_{ij} . $$ {#eq:kill-test}
$f$ doğrusal olduğundan $f(a_i) - f(a_j) = f(a_i - a_j)$ yalnızca $a_i - a_j$ sayısına bağlıdır. İnterpolasyonla öyle bir $r \in \mathbb{C}[t]$ polinomu vardır ki bütün $i$ ve $j$'ler için $r(a_i - a_j) = f(a_i - a_j)$ olur. $i = j$ durumu $r(0) = 0$ verir. @eq:kill-test gereğince $\operatorname{ad} y = r(\operatorname{ad} s)$'dir.

*$y$ operatörü $M$'nin içindedir.* $\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$'dir. $\operatorname{ad} s$ dönüşümü @eq:kill-test gereğince köşegenleştirilebilirdir ve $\operatorname{ad} n$, @lem:nsol-ad-of-nilpotent gereğince nilpotenttir. $[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$ olduğundan birbirleriyle değişmelidirler. Demek ki bu, $\operatorname{ad} x$'in Jordan-Chevalley ayrışımıdır ve bir $p$ polinomu için $\operatorname{ad} s = p(\operatorname{ad} x)$'tir. İki tarafı da $x$'e uygulayın. $[s, x] = 0$ ve $[x, x] = 0$ olduğundan $0 = p(0)x$ elde ederiz. $x = 0$ ise ispatlanacak bir şey yoktur, değilse $p(0) = 0$'dır. Demek ki $\operatorname{ad} y = r(p(\operatorname{ad} x))$, $\operatorname{ad} x$'in sabit terimi olmayan bir polinomudur. $x \in M$ olduğundan $\operatorname{ad} x$, $B$'yi $A \subseteq B$'nin içine gönderir; $j \ge 1$ olan her $(\operatorname{ad} x)^j$ kuvveti de öyle yapar. Böylece $[y, B] \subseteq A$ ve $y \in M$'dir.

*İz.* İnterpolasyonla $y$, $s$'nin bir polinomudur, dolayısıyla $y$, $n$ ile değişmelidir ve $ny$ nilpotenttir, izi $0$'dır. Varsayım şunu verir:
$$ 0 = \operatorname{tr}(xy) = \operatorname{tr}(sy) = \sum_{i=1}^{m} a_i f(a_i) . $$
$f(a_i)$ sayıları rasyoneldir. Demek ki $\mathbb{Q}$-doğrusal $f$ dönüşümünü bu toplama uygulayabilir ve $\sum_i f(a_i)^2 = 0$ elde edebiliriz. Böylece bütün $i$'ler için $f(a_i) = 0$'dır ve $E$ üzerinde $f = 0$'dır.
:::

$f$ dönüşümü karmaşık eşleniğin işini yapar ve karakteristiği $0$ olan her cisimde vardır.

::: example ex:kill-trace-lemma (Bir test operatörü)
$x = \operatorname{diag}(\sqrt2, 1, -1 - \sqrt2)$ olsun. $E$ uzayının $\mathbb{Q}$ üzerindeki tabanı $1, \sqrt2$'dir. $f(1) = 0$ ve $f(\sqrt2) = 1$ olan $f$'yi alın. O zaman $y = \operatorname{diag}(1, 0, -1)$ ve $\operatorname{tr}(xy) = 1 + 2\sqrt2 \neq 0$'dır. $f$'yi bu ize uygulamak $2 = 1^2 + 0^2 + (-1)^2$'yi, yani ispattaki karelerin toplamını verir.
:::

## Ölçüt

::: theorem thm:kill-cartan-solvable (Çözülebilirlik için Cartan ölçütü) {lean="none: Mathlib has only an auxiliary form of Cartan's criterion, not the criterion for solvability"}
$V$, $k \subseteq \mathbb{C}$ üzerinde sonlu boyutlu bir vektör uzayı ve $L$, $\mathfrak{gl}(V)$'nin bir Lie alt cebiri olsun. Bütün $x \in [L, L]$ ve $y \in L$ için $\operatorname{tr}(xy) = 0$ ise $L$ çözülebilirdir.
:::

Bu teoreme **çözülebilirlik için Cartan ölçütü** (Cartan's criterion for solvability) denir.

::: proof
$V \neq 0$ alabiliriz. Her $x \in [L, L]$'nin nilpotent olduğunu gösteririz. O zaman $[L, L]$, @cor:nsol-strict-triangular gereğince nilpotent bir Lie cebiridir, dolayısıyla @prop:nsol-nilpotent-solvable gereğince çözülebilirdir. $L/[L, L]$ değişmeli olduğundan @prop:nsol-solvable-closed gereğince $L$ çözülebilirdir.

Önce $k = \mathbb{C}$ olsun. $A = [L, L]$ ve $B = L$ ile @lem:kill-trace-lemma lemmasını kullanın. O zaman $M = \{z : [z, L] \subseteq [L, L]\}$, $L$'yi içerir, dolayısıyla $x$'i içerir. Her $z \in M$ için $\operatorname{tr}(xz) = 0$ olduğunu göstermeliyiz. Burada $M$, $L$'den büyük olabilir. Ama $x$, $u, v \in L$ olan $[u, v]$ parantezlerinin bir toplamıdır ve $\mathfrak{gl}(V)$ üzerindeki iz formu değişmezdir: $\operatorname{tr}([u, v]z) = \operatorname{tr}(u[v, z])$. Burada $[v, z] = -[z, v] \in [L, L]$ ve $u \in L$'dir, dolayısıyla varsayım bunun $0$ olduğunu söyler. Lemma gereğince $x$ nilpotenttir.

Şimdi $k$, $\mathbb{C}$'nin herhangi bir alt cismi olsun. $V$'nin bir tabanı, $L$'yi $k$ üzerindeki matrislerden oluşan bir Lie cebiri yapar. $L' \subseteq \mathfrak{gl}_m(\mathbb{C})$, $L$'nin elemanlarının bütün karmaşık doğrusal bileşimlerinin kümesi olsun. Bu bir Lie cebiridir ve parantez çift doğrusal olduğundan $[L', L']$, $[L, L]$'nin karmaşık germesidir. Aynı nedenle $x \in [L', L']$ ve $y \in L'$ için $\operatorname{tr}(xy) = 0$'dır. Birinci durum gereğince her $x \in [L, L] \subseteq [L', L']$ nilpotenttir.
:::

@fig:kill-proof-chain adımları ve A2 ile Bölüm 3'ün ispata giren sonuçlarını gösterir.

::: figure fig:kill-proof-chain {fig=a9-kill-proof-chain width=0.95}
@thm:kill-cartan-solvable teoreminin ispatı, yukarıdan aşağıya, oklarla birleştirilmiş beş kutu olarak; her adımın kullandığı sonuç sağdadır. Kenarı kesikli olan kutu, Lie teoremini kullanan karşıttır.
:::

::: corollary cor:kill-solvable-killing (Killing formundan çözülebilirlik)
$L$, $k \subseteq \mathbb{C}$ üzerinde bir Lie cebiri olsun. Bütün $x \in [L, L]$ ve $y \in L$ için $\kappa(x, y) = 0$ ise $L$ çözülebilirdir. Özel olarak $\kappa = 0$ olduğunda $L$ çözülebilirdir.
:::

::: proof
$\operatorname{ad} L \subseteq \mathfrak{gl}(L)$ cebirinin türetilmiş cebiri $\operatorname{ad} [L, L]$'dir ve $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = \kappa(x, y)$'dir. Demek ki @thm:kill-cartan-solvable gereğince $\operatorname{ad} L$ çözülebilirdir. $\operatorname{ad}$'in çekirdeği, değişmeli olan $Z(L)$'dir ve $L/Z(L) \cong \operatorname{ad} L$'dir. Demek ki @prop:nsol-solvable-closed gereğince $L$ çözülebilirdir.
:::

::: lean cor:kill-solvable-killing
:::

Lie teoremi karşıtta işe karışır. Karşıt her modül için geçerlidir.

::: proposition prop:kill-solvable-converse (Çözülebilir bir cebirin iz formları) {lean="none: needs Lie's theorem in flag form, which Mathlib does not state"}
$L$, $k \subseteq \mathbb{C}$ üzerinde çözülebilir bir Lie cebiri ve $V$ bir $L$-modülü olsun. O zaman bütün $x \in [L, L]$ ve $y \in L$ için $\beta_V(x, y) = 0$'dır. Özel olarak $L$, ancak ve ancak $\kappa([L, L], L) = 0$ ise çözülebilirdir.
:::

::: proof
$V \neq 0$ alabiliriz. $L$'nin $\mathfrak{gl}(V)$'deki görüntüsü @prop:nsol-solvable-closed gereğince çözülebilirdir. $V$'nin bir tabanında bu görüntü, $k$ üzerindeki matrislerden oluşan bir Lie cebiridir. $L' \subseteq \mathfrak{gl}_m(\mathbb{C})$ onun karmaşık germesi olsun. $L'$'nün türetilmiş serisi, görüntünün türetilmiş serisinin terimlerinin karmaşık germelerinden oluşur, dolayısıyla $L'$ çözülebilirdir. @cor:nsol-triangular gereğince, $P^{-1}L'P$'nin her matrisi üst üçgen olacak biçimde tersinir bir karmaşık $P$ matrisi vardır. İki üst üçgen matrisin komütatörü kesin üst üçgendir. Demek ki $x \in [L, L]$ ve $y \in L$ için $P^{-1}x_Vy_VP$ matrisi, kesin üst üçgen bir matris ile üst üçgen bir matrisin çarpımıdır. Köşegeni $0$'dır ve $\beta_V(x, y) = 0$'dır. Son iddia, @cor:kill-solvable-killing ile birlikte, bunun $V = L$ için olan durumudur.
:::

$\mathfrak{b}_2$ üzerinde $\kappa$ formu, olması gerektiği gibi, $[L, L] \times L$ üzerinde sıfırdır, ama $L \times L$ üzerinde sıfır değildir. Demek ki çözülebilir bir cebir için $\kappa \neq 0$ olabilir. Her nilpotent cebir için $\kappa = 0$'dır (@exr:kill-heisenberg).

::: pitfall
İz lemması karakteristik $p > 0$ iken geçerli değildir. $K$, karakteristiği $p$ olan bir cisim olsun. $V = K^p$, $A = 0$ ve $B = \mathfrak{gl}(V)$ alın. O zaman $M$, skaler matrislerin doğrusudur ve bütün $c$'ler için $\operatorname{tr}(I \cdot cI) = pc = 0$'dır. Ama $I$ nilpotent değildir.
:::

::: check chk:kill-solvability
1. İz lemmasının ispatında $x = \operatorname{diag}(2, -2)$ olsun. Hangi $f$'ler olanaklıdır ve $f(2) = 1$ için $y$ nedir?
2. $\mathfrak{gl}_2$'deki köşegen matrisler değişmeli bir $L$ Lie cebiri oluşturur. $L \times L$ üzerinde $\operatorname{tr}(xy) = 0$ mıdır? Bu, @prop:kill-solvable-converse ile çelişir mi?
3. $n \ge 2$ için $\mathfrak{sl}_n$'nin çözülebilir olmadığını $\kappa$'nın tek bir değeriyle gösterin.
:::
