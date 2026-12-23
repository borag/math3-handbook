---
title: "Zayıf maksimum ilkesi"
source: content/N11-elliptic-equations/05-maximum-principles/02-emx-weak.md
source_hash: "bcb9a4ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Diverjans dışı biçim

$U$ üzerindeki $a_{ij} = a_{ji}$, $b_i$, $c$ fonksiyonları için
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + c u $$ {#eq:emx-operator}
operatörü **diverjans dışı biçim**dedir (nondivergence form). $C^2$ sınıfından fonksiyonlara etki eder. $A = (a_{ij})$ yazarız ve her zaman $L$'nin düzgün eliptik olduğunu, yani @eq:ewk-elliptic koşulunun her $x \in U$ noktasında sağlandığını varsayarız. Katsayıların sürekli olması gerekmez. $A$, $C^1$ sınıfındansa [[divergence-form-operator|diverjans biçimindeki]] bir operatör de, $\frac12 (A + A^T)$ matrisi ve $b_j - \sum_i \partial_i a_{ij}$ sürüklenmesiyle, @eq:emx-operator biçimindedir.

$C^2$ sınıfından bir $u$ fonksiyonu, $U$'da $Lu \le f$ ise $Lu = f$'nin bir **alt çözüm**ü (subsolution), $U$'da $Lu \ge f$ ise bir **üst çözüm**üdür (supersolution). $L = -\Delta$ ve $f = 0$ için alt çözümler N9'un alt harmonik fonksiyonlarıdır.

::: theorem thm:emx-weak (Zayıf maksimum ilkesi)
$U$ sınırlı olsun, $L$, diverjans dışı biçimde, $b$ sınırlı olmak üzere düzgün eliptik olsun ve $u$, $U$ üzerinde $C^2$ sınıfından, $\bar U$ üzerinde sürekli ve $U$'da $Lu \le 0$ olsun.

1. $U$'da $c = 0$ ise $\displaystyle \max_{\bar U} u = \max_{\partial U} u$'dur.
2. $U$'da $c \ge 0$ ise $\displaystyle \max_{\bar U} u \le \max_{\partial U} u_+$'dır.
:::

::: proof
*Kesin bir eşitsizlik.* $c = 0$ olsun ve $w$, $U$ üzerinde $C^2$ sınıfından ve $U$'da $Lw < 0$ olsun. $w$'nin $x_0 \in U$'da bir yerel maksimumu olduğunu varsayın. O zaman $\nabla w(x_0) = 0$'dır ve $D^2 w(x_0)$ matrisi negatif yarı tanımlıdır. Özvektörlerin bir $e_k$ ortonormal tabanı ve $\kappa_k > 0$ özdeğerleriyle $A(x_0) = \sum_k \kappa_k \, e_k e_k^T$ yazın. O zaman
$$ \sum_{i,j} a_{ij} \, \partial_{ij} w = \sum_k \kappa_k \, \big( D^2 w \, e_k \cdot e_k \big) \le 0 \qquad \text{şu noktada: } x_0 , $$ {#eq:emx-trace}
dolayısıyla $Lw(x_0) \ge 0$'dır, bir çelişki. Demek ki $w$'nin $U$'da yerel maksimumu yoktur.

*Madde 1.* $k > \lVert b \rVert_\infty / a_0$ olsun. $a_{11} \ge a_0$ olduğundan
$$ L e^{k x_1} = \big( -a_{11} k^2 + b_1 k \big) e^{k x_1} \le -k \big( a_0 k - \lVert b \rVert_\infty \big) e^{k x_1} < 0 . $$ {#eq:emx-exponential}
$\varepsilon > 0$ için $w = u + \varepsilon e^{k x_1}$ olsun. O zaman $U$'da $Lw < 0$'dır. Sürekli $w$ fonksiyonunun kompakt $\bar U$ kümesi üzerinde bir maksimumu vardır ve birinci adım gereğince bu, $\partial U$ üzerindedir. Demek ki $\max_{\bar U} u \le \max_{\partial U} u + \varepsilon \max_{\bar U} e^{k x_1}$'dir. $\varepsilon \to 0$ alın.

*Madde 2.* $U$ üzerinde $u \le 0$ ise ispatlanacak bir şey yoktur. Değilse $V = \{ x \in U : u(x) > 0 \}$ sınırlı açık küme olsun ve $L_0 = L - c$, son terimi olmayan operatör olsun. $V$'de $L_0 u = Lu - cu \le 0$'dır. 1. madde gereğince $u(x_0) = \max_{\bar V} u > 0$ olan bir $x_0 \in \partial V$ noktası vardır. $x_0$, $U$'da olsaydı süreklilik gereğince $u(x_0) = 0$ olurdu. Demek ki $x_0 \in \partial U$ ve $u(x_0) \le \max_{\partial U} u_+$'dır.
:::

Bu, zayıf biçimiyle **eliptik operatörler için maksimum ilkesi**dir (maximum principle for elliptic operators). Zayıftır, çünkü içeride bir maksimumu yasaklamaz. $Lu \ge 0$ için teoremi $-u$'ya uygulayın. O zaman $c \ge 0$ ise $\min_{\bar U} u \ge -\max_{\partial U} u_-$'dir. $Lu = 0$ için iki iddia da geçerlidir, dolayısıyla $\max_{\bar U} |u| = \max_{\partial U} |u|$'dur.

::: pitfall pit:emx-negative-maximum (Negatif bir maksimum)
2\. maddede $\max_{\partial U} u_+$'nın yerine $\max_{\partial U} u$ yazamayız. $(-1, 1)$ üzerindeki $u = -\cosh x$ fonksiyonu $-u'' + u = 0$'ı sağlar. Maksimumu $-1$'dir ve ortadadır, uçlarda ise fonksiyon $-1.543$'tür.
:::

## Karşılaştırma

::: corollary cor:emx-comparison (Karşılaştırma ve teklik)
$U$ ve $L$, @thm:emx-weak teoremindeki gibi ve $c \ge 0$ olsun. $u$ ve $v$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun. $U$'da $Lu \le Lv$ ve $\partial U$ üzerinde $u \le v$ ise $U$'da $u \le v$'dir. Özel olarak, $U$'da $Lu = f$, $\partial U$ üzerinde $u = g$ probleminin bu sınıfta en çok bir çözümü vardır.
:::

::: proof
$w = u - v$ fonksiyonu $U$'da $Lw \le 0$'ı ve $\partial U$ üzerinde $w_+ = 0$'ı sağlar. Demek ki @thm:emx-weak gereğince $w \le 0$'dır. İki çözüm için bunu iki yönde de kullanın.
:::

Bu, **karşılaştırma ilkesi**dir (comparison principle). Her üst çözümü bir sınıra dönüştürür. $Lu = f$'nin bir çözümünü üstten sınırlamak için, $\partial U$ üzerinde yeterince büyük olan ve $Lv \ge f$'yi sağlayan bir $v$ fonksiyonu arayın.

::: proposition prop:emx-bound (Verilerle bir sınır)
$U$, aralarındaki uzaklık $d$ olan iki paralel düzlem arasında sınırlı bir açık küme olsun ve $L$, @thm:emx-weak teoremindeki gibi ve $c \ge 0$ olsun. $u$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun ve sınırlı bir $f$ fonksiyonu için $U$'da $Lu \le f$ olsun. O zaman
$$ \max_{\bar U} u \le \max_{\partial U} u_+ + C \sup_U f_+ , \qquad C = \frac{e^{kd} - 1}{a_0} , \quad k = 1 + \frac{\lVert b \rVert_\infty}{a_0} . $$ {#eq:emx-bound}
$Lu = f$ ise $\max_{\bar U} |u| \le \max_{\partial U} |u| + C \sup_U |f|$'dir.
:::

::: proof
Koordinatların bir döndürülmesi ve ötelenmesi, ortogonal bir $Q$ matrisiyle, $A$'yı $Q A Q^T$'ye ve $b$'yi $Qb$'ye dönüştürür. $a_0$ ve $\lVert b \rVert_\infty$ sınırları değişmez. Demek ki $U$'da $0 < x_1 < d$ olduğunu varsayabiliriz. $L_0 = L - c$ olsun ve şunu alın:
$$ z(x) = \frac{e^{kd} - e^{k x_1}}{a_0} . $$ {#eq:emx-barrier}
O zaman $U$'da $0 \le z \le C$'dir ve @eq:emx-exponential gereğince $L_0 z \ge k ( k - \lVert b \rVert_\infty / a_0 ) \, e^{k x_1} = k e^{k x_1} \ge 1$'dir.

$v = \max_{\partial U} u_+ + z \sup_U f_+$ olsun. $v \ge 0$ ve $c \ge 0$ olduğundan $Lv \ge L_0 v \ge \sup_U f_+ \ge Lu$ elde ederiz ve $\partial U$ üzerinde $v \ge u$'dur. Demek ki @cor:emx-comparison gereğince $u \le v$'dir. Son iddia için sonucu $u$ ve $-u$ için kullanın.
:::

$C$ sabiti yalnızca $d$'ye, $a_0$'a ve $\lVert b \rVert_\infty$'a bağlıdır; $c \ge 0$'a, $a_1$'e ya da $U$'nun biçimine bağlı değildir. $d = 1$'e ölçeklemek $\frac{d^2}{a_0} \big( e^{1 + d \lVert b \rVert_\infty / a_0} - 1 \big)$ sabitini verir; bunun büyüklüğü dar bölgeler için doğru olan $d^2$'dir.

::: example ex:emx-ball (Birim yuvarın karşılaştırma fonksiyonu)
$U = B_1$'de $z = \frac{1}{2n} (1 - |x|^2)$ olsun. O zaman $-\Delta z = 1$'dir ve $\partial B_1$ üzerinde $z = 0$'dır. Demek ki $\partial B_1$ üzerinde $u = 0$ ile $-\Delta u = f$, $f = 1$ için eşitlikle, $|u| \le z \, \sup |f|$ verir. Bu, @prop:plp-bound önermesidir.

Bir sürüklenme sabiti değiştirir. Merkezden sınıra doğru eserse sınırın soğuğunu dışarıda tutar ve o zaman $u$, $\lVert b \rVert_\infty$'un bir üsteli gibi büyüyebilir (@ex:emx-outward).
:::

::: check chk:emx-weak
1. @thm:emx-weak teoreminin ispatı $U$'nun sınırlı olduğunu nerede kullanır?
2. $c \ge 0$ ile $Lu = 0$ ve $\partial U$ üzerinde $-3 \le u \le 2$ olsun. $U$'da hangi sınırlar geçerlidir? $c = 0$ ise hangileri daha iyidir?
3. $(-1, 1)$ üzerinde $u = 1 - x^4$ ve $x \ne 0$ için $b(x) = x / |x|$, $a(x) = \frac13 |x|$ olsun; ayrıca $b(0) = 0$ ve $a(0) = 1$ olsun. $-a u'' + b u' = 0$ olduğunu gösterin. $u$'nun maksimumu içeridedir. Hangi varsayım sağlanmaz?
4. $U$'da $-\Delta u + u^3 = 0$ olsun. $u$, $c \ge 0$ olan hangi doğrusal denklemi sağlar? $\max |u|$ için ne çıkar?
:::
