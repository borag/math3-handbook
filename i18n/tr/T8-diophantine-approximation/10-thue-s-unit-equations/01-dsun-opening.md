---
title: Az sayıda kafes noktası olan bir eğri
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/01-dsun-opening.md
source_hash: "96fac32b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam sayı koordinatlı kaç nokta şu eğrinin üzerindedir:
$$ x^3 + x^2y - 2xy^2 - y^3 = 1 ? $$ {#eq:dsun-nine}
$\lvert x\rvert, \lvert y\rvert \leq 400$ karesindeki bir arama dokuz nokta bulur: $(1, 0)$, $(0, -1)$, $(-1, 1)$, $(-1, -1)$, $(2, -1)$, $(-1, 2)$, $(5, 4)$, $(4, -9)$ ve $(-9, 5)$ (@fig:dsun-cubic). Bir arama, çok uzaklarda başka nokta bulunmadığını gösteremez. Bu bölüm bu noktaların sonlu sayıda olduğunu ispatlar ve hepsini bulan bir yöntem verir.

::: figure fig:dsun-cubic {fig=t8-dsun-cubic width=0.85}
@eq:dsun-nine ile verilen eğri, dokuz kafes noktası ve üç asimptotu $x = \theta_iy$ ile birlikte. Burada $\theta_1 = 1.2470$, $\theta_2 = -0.4450$ ve $\theta_3 = -1.8019$ sayıları $t^3 + t^2 - 2t - 1$ polinomunun kökleridir.
:::

@eq:dsun-nine eşitliğinin sol tarafı $(x - \theta_1y)(x - \theta_2y)(x - \theta_3y)$ çarpımıdır. $\theta_k = 2\cos(2\pi k/7)$ sayıları, T2'deki diskriminantı $49$ olan kübik cismi üretir (@ex:unth-real-cubic). Çok uzaklarda bir çarpan küçük olmak zorundadır, bu yüzden eğri asimptotlarına sokulur.

Pell denklemi $x^2 - 2y^2 = 1$ farklı davranır (@fig:dsun-pell). Sonsuz sayıda çözümü vardır. İşaret farkıyla, $3 + 2\sqrt2$ sayısının her kuvveti için bir çözüm vardır (@thm:pell-all-solutions).

## Bir çarpanın büyüklüğü

Hiperbol üzerinde küçük çarpanın büyüklüğü $1/\lvert y\rvert$ kadardır ve her karesel irrasyonelin, hatası $1/y^2$ mertebesinde olan sonsuz sayıda kesri vardır (@thm:cfr-error). Kübik eğri üzerinde iki çarpanın büyüklüğü yaklaşık $\lvert y\rvert$ kadardır, bu yüzden üçüncünün büyüklüğü $1/y^2$ kadardır ve $\lvert\theta_i - x/y\rvert$ farkı $\lvert y\rvert^{-3}$ mertebesindedir. Liouville'in $3$ derecesi için verdiği sınır (@prop:dsie-liouville) tam bu mertebedeki hatalara izin verir. $3$'ün altında bir üs gerekir ve Kısım 7.6'daki Thue teoreminde böyle bir üs vardır.

$F(x, y) = a_0x^n + a_1x^{n-1}y + \dots + a_ny^n$ tam sayı katsayılı bir ikili form olsun. Bir $m \neq 0$ tam sayısı için, $x, y$ tam sayılarındaki $F(x, y) = m$ denklemine, $F$ formu $\mathbb{Q}$ üzerinde indirgenemez ve $n \geq 3$ dereceli olduğunda **Thue denklemi** (Thue equation) denir.

::: theorem thm:dsun-thue (Denklemler üzerine Thue teoremi) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
$F$, derecesi $n \geq 3$ olan, tam sayı katsayılı ve $\mathbb{Q}$ üzerinde indirgenemez bir ikili form, $m \neq 0$ da bir tam sayı olsun. O zaman $F(x, y) = m$ denkleminin $x, y$ tam sayılarında yalnızca sonlu sayıda çözümü vardır.
:::

İspatın planı:

1. $F$'yi $\mathbb{C}$ üzerinde çarpanlarına ayırın ve çarpanı en küçük olan $\alpha_i$ kökünü alın.
2. Öteki çarpanların büyüklüğü yaklaşık $\lvert y\rvert$ kadardır, bu yüzden bu çarpan $\lvert y\rvert^{1-n}$ mertebesindedir.
3. $\alpha_i$ gerçek değilse $y$ sınırlıdır.
4. $\alpha_i$ gerçekse Thue teoremi, büyük $\lvert y\rvert$ için $x/y$ kesrini yasaklar.

::: proof
$a_0$ katsayısı $0$ değildir, çünkü aksi hâlde $y$, $F$'yi böler. Demek ki $F(t, 1)$ indirgenemezdir, derecesi $n$'dir ve $\alpha_1, \dots, \alpha_n$ kökleri basittir. Böylece $F(x, y) = a_0(x - \alpha_1y)\cdots(x - \alpha_ny)$ olur ve $\gamma = \min_{i\neq j}\lvert\alpha_i - \alpha_j\rvert$ pozitiftir. $M = (\lvert m\rvert/\lvert a_0\rvert)^{1/n}$ koyalım.

*$y = 0$ olan çözümler.* Bu durumda $a_0x^n = m$ olur ve bunun en çok iki çözümü vardır.

*En küçük çarpan.* $(x, y)$, $y \neq 0$ olan bir çözüm, $i$ de $\lvert x - \alpha_iy\rvert$ değerini en küçük yapan bir indis olsun. $n$ çarpanın çarpımı $\lvert m\rvert/\lvert a_0\rvert$ olduğundan en küçüğü en çok $M$'dir. Demek ki $\lvert x - \alpha_jy\rvert \geq \gamma\lvert y\rvert - M$ eşitsizliği $j \neq i$ için sağlanır. $\lvert y\rvert \geq 2M/\gamma$ olduğunu varsayalım. O zaman öteki $n - 1$ çarpanın her biri en az $\gamma\lvert y\rvert/2$ olur ve şunu elde ederiz:
$$ \lvert x - \alpha_iy\rvert \leq \frac{\lvert m\rvert}{\lvert a_0\rvert}\Bigl(\frac2{\gamma\lvert y\rvert}\Bigr)^{n-1} = \frac{c_1}{\lvert y\rvert^{n-1}} , \qquad c_1 = \frac{2^{n-1}\lvert m\rvert}{\lvert a_0\rvert\gamma^{n-1}} . $$ {#eq:dsun-small-factor}

*Gerçek olmayan bir kök.* $\alpha_i \notin \mathbb{R}$ ise $\lvert x - \alpha_iy\rvert \geq \lvert\operatorname{Im}\alpha_i\rvert\lvert y\rvert$ olur, çünkü $x$ ve $y$ gerçektir. Bu, @eq:dsun-small-factor ile birlikte $\lvert y\rvert^n \leq c_1/\lvert\operatorname{Im}\alpha_i\rvert$ verir.

*Gerçek bir kök.* $\alpha_i \in \mathbb{R}$ olsun. Derecesi $n$'dir, bu yüzden irrasyoneldir. $x/y = p/q$ kesrini $q \geq 1$ olacak şekilde en sade biçimde yazalım. Böylece $q \leq \lvert y\rvert$ olur. O zaman @eq:dsun-small-factor eşitsizliğinden $\lvert\alpha_i - p/q\rvert \leq c_1\lvert y\rvert^{-n} \leq c_1q^{-n}$ elde ederiz. @thm:dsie-thue içinde $\varepsilon = \frac{n-2}4$ alalım. Üs $\kappa = \frac n2 + 1 + \varepsilon = \frac{3n+2}4 < n$ olur. $q^{n-\kappa} > c_1$ ise $\lvert\alpha_i - p/q\rvert < q^{-\kappa}$ olur ve bunu yalnızca sonlu sayıda kesir sağlar. $q^{n-\kappa} \leq c_1$ ve $\lvert\alpha_i - p/q\rvert \leq c_1$ olan kesirler de sonlu sayıdadır. Demek ki çözümlerin $x/y$ kesirleri sonlu bir kümededir.

*Her kesir az sayıda çözüm verir.* $x/y = p/q$ olan çözümler, $k \neq 0$ bir tam sayı ve $k^nF(p, q) = m$ olmak üzere $(kp, kq)$ ikilileridir. Bu yüzden $k$'nin en çok iki değeri ortaya çıkar.

$\lvert y\rvert < 2M/\gamma$ ise $x$ de sınırlıdır, çünkü en küçük çarpan en çok $M$'dir. Bu, teoremi ispatlar.
:::

İspat etkin değildir, çünkü yaklaşım üzerine Thue teoremi istisna olan kesirler için bir sınır vermez (@sec:dsie-ineffective). Kısım 10.2 bu kusuru giderir.

## İndirgenebilir formlar

$F$ indirgenebilirse ya da derecesi $1$ veya $2$ ise ne olur?

::: proposition prop:dsun-thue-condition (Bir form bir değeri ne zaman sonsuz kez alır) {lean="none: Mathlib has no theorem on the integer values of binary forms"}
$F \neq 0$, tam sayı katsayılı ve pozitif dereceli bir ikili form olsun. $F(x, y) = m$ denkleminin her $m \neq 0$ tam sayısı için sonlu sayıda tam sayı çözümü vardır; yalnızca şu iki durum bunun dışındadır:

1. $F$, bir doğrusal formun bir kuvvetinin bir sabit katıdır;
2. $F$, $\mathbb{Q}$ üzerinde indirgenemez olan belirsiz bir kuadratik formun bir kuvvetinin bir sabit katıdır.

Her iki durumda da sonsuz sayıda çözümü olan bir $m \neq 0$ vardır.
:::

::: proof
*İki durum.* $L = ax + by$ ve $\gcd(a, b) = 1$ olmak üzere $F = cL^k$ ise, Bézout özdeşliği gereğince $L = 1$ sonsuz kez gerçekleşir. $F = cQ^k$ ise Pell denklemi, $Q(x, y) = a$ denkleminin sonsuz sayıda çözümünü verir. Burada $a$, $x^2$'nin katsayısıdır. @exr:dsun-reducible bu hesabı ister.

*Bütün öteki formlar.* $F = c\,G_1^{e_1}\cdots G_s^{e_s}$ biçiminde çarpanlara ayıralım. Burada $c$ bir tam sayıdır, $G_j$'ler de tam sayı katsayılı, indirgenemez, ilkel ve herhangi ikisi orantılı olmayan formlardır (@thm:pring-gauss-lemma). $F(x, y) = m$ denkleminin bir çözümü için her $G_j(x, y)$, $m$'yi böler. Bu yüzden, verilen $m_j \neq 0$ sayılarıyla her $G_j(x, y) = m_j$ ($j = 1, \dots, s$) sisteminin sonlu sayıda çözümü olduğunu göstermek yeter.

- Bir $G_j$'nin derecesi en az $3$'tür. O zaman @thm:dsun-thue, $G_j$'ye uygulanır.
- $s \geq 2$. Formlardan ikisinin, dereceleri $d$ ve $e$ olan $G$ ve $H$'nin, birim çember üzerinde ortak sıfırı yoktur, bu yüzden orada $\max(\lvert G\rvert, \lvert H\rvert) \geq \delta > 0$ olur. $0$'dan $r$ uzaklığında $r^d\delta \leq \lvert G\rvert$ ya da $r^e\delta \leq \lvert H\rvert$ elde ederiz, bu yüzden $r$ sınırlıdır.
- $F = cG^k$ ve $G$, derecesi $2$ olan belirli bir formdur. O zaman çember üzerinde $\lvert G\rvert \geq \delta > 0$ olur ve $r$ yine sınırlıdır.

Kapsanmayan formlar tam olarak iki durumdaki formlardır.
:::

Demek ki $xy(x + y)$ ve $x^2(x^2 - 2y^2)$ her $m \neq 0$ değerini yalnızca sonlu kez alır, $(x - 2y)^3$ ise $1$ değerini sonsuz kez alır.

::: example ex:dsun-nine (Dokuz çözüm)
@eq:dsun-nine denkleminin çözümleri tam olarak yukarıda listelenen dokuz çözümdür. Ljunggren bunu 1942'de ifade etti, Baulin de $p$-adik bir yöntemle ispatladı; bkz. [@bennett2001b, Kısım 1], orada $y$ ters işaretlidir. Kısım 10.3'teki yöntem de, @prop:unth-real-cubic içindeki $\theta$ ve $1 + \theta$ temel birimleriyle, küçük $\lvert y\rvert$ için doğrudan bir aramadan sonra bunu verir. Bu denklem, Thomas'ın incelediği $x^3 - (n - 1)x^2y - (n + 2)xy^2 - y^3 = 1$ ailesinin $n = 0$ durumudur [@thomas1990].
:::

Mertebesi $3$ olan $(x, y) \mapsto (y, -x - y)$ dönüşümü @eq:dsun-nine eşitliğinin sol tarafını değiştirmez. Bu yüzden çözümler üçerli üç grup hâlinde gelir; örneğin $(5, 4) \mapsto (4, -9) \mapsto (-9, 5)$.

::: check chk:dsun-opening
1. $(5, 4)$ ve $(-9, 5)$ ikililerinin @eq:dsun-nine denklemini sağladığını kontrol edin.
2. @thm:dsun-thue ispatı, $n = 4$ için Thue teoreminin hangi üssünü kullanır? Bu üs $4$'ün altında mıdır?
3. $(x + y)^2(2x + 3y)$ bir $m \neq 0$ değerini sonsuz kez alır mı? @prop:dsun-thue-condition ispatındaki hangi durumun geçerli olduğunu söyleyin.
:::
