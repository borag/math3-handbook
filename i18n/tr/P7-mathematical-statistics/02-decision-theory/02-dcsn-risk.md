---
title: Kayıp ve risk
source: content/P7-mathematical-statistics/02-decision-theory/02-dcsn-risk.md
source_hash: "815366c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kestirimde ve bir testte bir kişi verileri görür, sonra bir şey yapar ve bunun maliyeti gerçek dağılıma bağlıdır.

## Problem ve kuralları

::: definition def:dcsn-problem (Karar problemi ve karar kuralı)
Bir **istatistiksel karar problemi**nin (statistical decision problem) üç parçası vardır:

1. bir Öklid uzayının bir $\mathcal{X}$ Borel alt kümesi üzerinde bir $\{P_\theta : \theta \in \Theta\}$ [[statistical-model|modeli]];
2. bir Öklid uzayının boş olmayan bir $A$ Borel alt kümesi, yani *eylemler kümesi*;
3. $a \mapsto L(\theta, a)$ her $\theta$ için ölçülebilir olacak şekilde bir $L \colon \Theta \times A \to [0, \infty)$ [[loss-function|kaybı]].

Ölçülebilir bir $\delta \colon \mathcal{X} \to A$ dönüşümüne **karar kuralı** (decision rule) denir. $\mathcal{X}$'ten $A$'ya bir $\delta(x, da)$ [[probability-kernel|olasılık çekirdeği]]ne ise **rastgeleleştirilmiş karar kuralı** (randomized decision rule) denir.
:::

Rastgeleleştirilmiş kuralı olan bir kişi $x$'i görür ve sonra $\delta(x, \cdot)$ dağılımından bir eylem çeker. Bir karar kuralı, $\delta(x, \cdot)$'nin $\delta(x)$ noktasındaki nokta kütlesi olduğu özel durumdur. “Kural” sözcüğü iki türü de kapsar ve rastgele çekim içermeyen bir kurala *rastgeleleştirilmemiş* denir.

::: definition def:dcsn-risk (Risk fonksiyonu)
Bir $\delta$ kuralının **risk fonksiyonu** (risk function) şudur:
$$ R(\theta, \delta) = E_\theta L(\theta, \delta(X)) = \int_{\mathcal{X}} \int_A L(\theta, a) \, \delta(x, da) \, P_\theta(dx) , \quad \theta \in \Theta , $$ {#eq:dcsn-risk}
Değerleri $[0, \infty]$ içindedir.
:::

$\mathbb{R}^k$ içindeki bir parametreyi kestirmek için $A = \mathbb{R}^k$ alın. $L(\theta, a) = \lvert a - \theta \rvert^2$ kare kaybı için risk, [[mean-squared-error|hata kareler ortalaması]]dır. $\Theta_1 = \Theta \setminus \Theta_0$'a karşı $\Theta_0$'ın bir testi için $A = \{0, 1\}$ alın; burada $1$, $\Theta_0$'ı reddettiğimiz anlamına gelir. Kayıp, yanlış bir karar için $1$, doğru bir karar için $0$ olsun. O zaman bir kural, bir $\phi(x) = \delta(x, \{1\})$ fonksiyonudur: $x$'i gördükten sonra reddetme olasılığımız. Bu bir [[randomized-test|rastgeleleştirilmiş test]]tir ve şunlar geçerlidir:
$$ \begin{aligned} R(\theta, \phi) &= E_\theta \, \phi(X) \ \text{ şunun için: } \theta \in \Theta_0 , \\ R(\theta, \phi) &= 1 - E_\theta \, \phi(X) \ \text{ şunun için: } \theta \in \Theta_1 . \end{aligned} $$ {#eq:dcsn-test-risk}

::: definition def:dcsn-admissible (Daha iyi kurallar ve kabul edilebilir kurallar)
Bütün $\theta \in \Theta$ için $R(\theta, \delta') \le R(\theta, \delta)$ ise ve en az bir $\theta$ için eşitsizlik kesinse, $\delta'$ kuralı $\delta$ kuralından *daha iyidir*. Rastgeleleştirilmiş olsun ya da olmasın hiçbir kuralın kendisinden daha iyi olmadığı bir kurala **kabul edilebilir kural** (admissible rule) denir. Öteki kurallara *kabul edilemez* denir.
:::

Kabul edilebilir bir kural yararsız olabilir. $X$'in dağılımı, $\theta \in \mathbb{R}$ olmak üzere $N(\theta, 1)$ olsun ve kayıp kare hata olsun. Sabit $\delta = 3$ kuralı verileri yok sayar. Bir $\delta'$ kuralı için bütün $\theta$ değerlerinde $R(\theta, \delta') \le R(\theta, 3)$ olduğunu varsayın. $\theta = 3$ noktasında bu $R(3, \delta') = 0$ verir, dolayısıyla $P_3$ altında hemen hemen kesin olarak $\delta'(X) = 3$ olur. Bütün $N(\theta, 1)$ dağılımlarının sıfır kümeleri aynıdır. Demek ki her $P_\theta$ altında hemen hemen kesin olarak $\delta'(X) = 3$'tür ve $\delta'$ daha iyi değildir.

## Dışbükey kayıplar rastgele çekim gerektirmez

P2, @thm:pest-rao-blackwell teoremini gerçek değişkenler ve kare kayıp için ispatlar. Teorem vektörler için ve her dışbükey kayıp için geçerlidir. Yalnızca dışbükey bir küme üzerinde tanımlı bir fonksiyon için Jensen eşitsizliğine ihtiyacımız var.

::: lemma lem:dcsn-jensen (Vektörler için Jensen eşitsizliği) {lean="none: Mathlib has ConvexOn.map_integral_le, for a continuous function on a closed convex set"}
$A \subseteq \mathbb{R}^k$ dışbükey bir Borel kümesi, $Z$ de değerleri $A$'da olan ve $\mathbb{E} \lvert Z \rvert < \infty$ koşulunu sağlayan bir rastgele vektör olsun.

1. $m = \mathbb{E} Z$ ortalaması $A$'dadır.
2. $\phi \colon A \to [0, \infty)$ ölçülebilir ve dışbükeyse $\phi(m) \le \mathbb{E} \, \phi(Z)$ olur.
3. $\phi$ kesin dışbükeyse ve $\phi(m) = \mathbb{E} \, \phi(Z) < \infty$ ise hemen hemen kesin olarak $Z = m$'dir.
:::

::: proof
$H$, $\mathbb{R}^k$'nin $\mathbb{P}(Z \in H) = 1$ koşulunu sağlayan, boyutu en küçük bir afin alt uzayı olsun. $Z$ için hemen hemen kesin olarak geçerli olan doğrusal bir denklem ortalaması için de geçerlidir, dolayısıyla $m \in H$ olur. $H$ tek bir noktaysa hemen hemen kesin olarak $Z = m$'dir ve üç ifadenin hepsi geçerlidir. $\dim H = r \ge 1$ olsun. $C = A \cap H$ kümesi dışbükeydir ve $\mathbb{P}(Z \in C) = 1$'dir. $H$'nin seçimi gereğince boyutu daha küçük hiçbir afin alt uzay $C$'yi içermez. Demek ki $C$, $H$'yi geren $r + 1$ nokta ve onlarla birlikte bir simpleks içerir. Dolayısıyla $C$'nin $H$ içindeki $C^\circ$ içi boş değildir.

*Ortalama $C^\circ$ içindedir.* Olmadığını varsayın. $C^\circ$ ve $\{m\}$ kümeleri dışbükey ve ayrıktır ve $C^\circ$, $H$ içinde açıktır. @thm:hahn-separation-open gereğince $H - m$ uzayı üzerinde, bütün $z \in C^\circ$ için $\ell(z - m) < 0$ olan bir $\ell$ doğrusal fonksiyonu vardır. Her $z \in C$ noktası, $z$'yi $C^\circ$'nin bir noktasına birleştiren doğru parçası üzerinde, $C^\circ$'nin noktalarının bir limitidir. Dolayısıyla $C$ üzerinde $\ell(z - m) \le 0$ olur. $\ell(Z - m)$ değişkeni en çok $0$'dır ve ortalaması $0$'dır, dolayısıyla hemen hemen kesin olarak $0$'dır. O zaman $Z$ hemen hemen kesin olarak daha küçük $\{z \in H : \ell(z - m) = 0\}$ alt uzayındadır; bu, $H$'nin seçimine aykırıdır. Bu, $m \in C^\circ \subseteq A$ olduğunu ispatlar.

*$\phi$'nin altında bir afin fonksiyon.* $H \times \mathbb{R}$ içindeki $G = \{(z, s) : z \in C, \, s \ge \phi(z)\}$ dışbükey kümesini ele alın. Yukarıdaki simpleks üzerinde $\phi$, köşelerdeki en büyük $M$ değerinden büyük değildir. Demek ki $G$ açık bir küme içerir: $z$'nin simpleksin bir iç noktası olduğu ve $s > M$ olan $(z, s)$ noktaları. $(m, \phi(m))$ noktası $G$'nin bir iç noktası değildir, çünkü $s < \phi(m)$ için $(m, s) \notin G$'dir. Önceki gibi @thm:hahn-separation-open, $H - m$ üzerinde doğrusal bir $\ell$ ve bir $b$ sayısı verir; ikisi birden $0$ değildir ve şu geçerlidir:
$$ \ell(z - m) + b \, (s - \phi(m)) \le 0 \qquad \text{şu noktaların hepsi için: } (z, s) \in G . $$
Burada $s$ istenildiği kadar büyük olabilir, dolayısıyla $b \le 0$'dır. $b = 0$ ise $C$ üzerinde $\ell(z - m) \le 0$ olur; $C$, $H$'nin $m$ çevresindeki bir yuvarını içerdiğinden $\ell = 0$ da olur. Bu dışlanmıştır, dolayısıyla $b < 0$'dır. $\lvert b \rvert$ ile bölün ve $s = \phi(z)$ alın. $\ell' = \ell/\lvert b \rvert$ ile şu elde edilir:
$$ \phi(z) \ge \phi(m) + \ell'(z - m) \qquad \text{şu noktaların hepsi için: } z \in C . $$ {#eq:dcsn-support}
$z = Z$ koyun ve ortalama alın: $\mathbb{E} \, \phi(Z) \ge \phi(m)$.

*Eşitlik.* $\phi$ kesin dışbükey olsun ve $z \in C$, $z \ne m$ olsun. Orta noktada @eq:dcsn-support gereğince $\phi(m) + \frac12 \ell'(z - m) \le \phi(\frac{z + m}{2}) < \frac12 \phi(z) + \frac12 \phi(m)$ olur. Demek ki @eq:dcsn-support içindeki eşitsizlik $z \ne m$ için kesindir. $z = Z$ için iki tarafın ortalaması aynı ve sonluysa hemen hemen kesin olarak $Z = m$'dir.
:::

::: theorem thm:dcsn-rao-blackwell (Dışbükey kayıplar için Rao-Blackwell teoremi) {lean="none: Mathlib has no decision rule that is the mean of a kernel"}
$A \subseteq \mathbb{R}^k$ eylemler kümesi dışbükey olsun ve $a \mapsto L(\theta, a)$ her $\theta$ için dışbükey olsun.

1. $\delta$, her $\theta$ için $\int \int \lvert a \rvert \, \delta(x, da) \, P_\theta(dx) < \infty$ koşulunu sağlayan rastgeleleştirilmiş bir kural olsun. $a_0 \in A$ sabitleyin. $\int \lvert a \rvert \, \delta(x, da) < \infty$ olan yerde $\bar\delta(x) = \int a \, \delta(x, da)$, başka yerlerde $\bar\delta(x) = a_0$ olsun. O zaman $\bar\delta$ rastgeleleştirilmemiş bir kuraldır ve bütün $\theta$ değerleri için $R(\theta, \bar\delta) \le R(\theta, \delta)$ olur.
2. $T$ bir [[sufficient-statistic|yeterli istatistik]] olsun ve $\delta$, her $\theta$ için $E_\theta \lvert \delta(X) \rvert < \infty$ koşulunu sağlayan rastgeleleştirilmemiş bir kural olsun. O zaman ölçülebilir bir $\eta \colon \mathcal{T} \to A$ vardır ki her $\theta$ için $P_\theta$'ya göre hemen hemen kesin olarak $\eta(T) = E_\theta(\delta(X) \mid T)$ ve bütün $\theta$ değerleri için $R(\theta, \eta(T)) \le R(\theta, \delta)$ olur.
3. Madde 2'de $L(\theta, \cdot)$ kesin dışbükey olsun ve bir $\theta$ için $R(\theta, \delta) < \infty$ olsun. $R(\theta, \eta(T)) = R(\theta, \delta)$ ise $P_\theta$'ya göre hemen hemen kesin olarak $\delta(X) = \eta(T)$'dir.
:::

::: proof
*Madde 1.* $x \mapsto \int \lvert a \rvert \, \delta(x, da)$ fonksiyonu ölçülebilirdir, $\bar\delta$ da öyledir. @lem:dcsn-jensen gereğince her $x$ için $\bar\delta(x) \in A$'dır. $\bar\delta(x) = a_0$ değerinin elle konduğu küme her $P_\theta$ için bir sıfır kümesidir. Öteki bütün $x$'ler için lemma $L(\theta, \bar\delta(x)) \le \int L(\theta, a) \, \delta(x, da)$ verir. $P_\theta$'ya göre integral alın.

*Madde 2.* $\kappa$, @def:smod-sufficient içindeki, bütün $\theta$ değerleri için aynı olan çekirdek olsun. $\kappa_\delta(t, B) = \kappa(t, \delta^{-1}(B))$ alın. Bu, her $P_\theta$ altında $\delta(X)$'in $T$ verildiğinde düzenli bir koşullu dağılımıdır. $a = \delta(X)$'in $\lvert a \rvert$ ve $L(\theta, a)$ fonksiyonları için @thm:cexp-disintegration gereğince şunlar geçerlidir:
$$ \begin{aligned} E_\theta \lvert \delta(X) \rvert &= \int \int \lvert a \rvert \, \kappa_\delta(t, da) \, P_\theta^T(dt) , \\ R(\theta, \delta) &= \int \int L(\theta, a) \, \kappa_\delta(t, da) \, P_\theta^T(dt) . \end{aligned} $$ {#eq:dcsn-rb-proof}
Demek ki $\kappa_\delta$, verisi $T$ olan problem için rastgeleleştirilmiş bir kuraldır ve riski $\delta$'nınkiyle aynıdır. $\eta$, 1. maddedeki gibi onun ortalaması olsun; o maddenin ispatı, herhangi bir ölçülebilir uzaydaki veri için geçerlidir. Bu, riskler için eşitsizliği verir. Her koordinat için @thm:cexp-disintegration, $\eta(T)$'nin $E_\theta(\delta(X) \mid T)$'nin bir sürümü olduğunu söyler.

*Madde 3.* İki risk eşit ve sonluysa $\int L(\theta, a) \, \kappa_\delta(t, da) - L(\theta, \eta(t))$, $t$'nin, $\ge 0$ olan ve $P_\theta^T$'ye göre integrali $0$ olan bir fonksiyonudur. Dolayısıyla hemen her $t$ için $0$'dır. Lemmanın 3. maddesi gereğince bu $t$'ler için $\kappa_\delta(t, \cdot)$, $\eta(t)$ noktasındaki nokta kütlesidir. O zaman $P_\theta(\delta(X) \ne \eta(T)) = \int \kappa_\delta(t, A \setminus \{\eta(t)\}) \, P_\theta^T(dt) = 0$ olur.
:::

Bu, [[rao-blackwell-theorem|Rao-Blackwell teoremi]]nin genel biçimidir. Kayıp kesin dışbükey olsun. $\delta$'nın riski $\theta$ noktasında sonluysa ve $P_\theta$ altında $\delta(X)$'in hemen hemen kesin olarak $T$'nin bir fonksiyonu olduğu doğru değilse, $\eta(T)$'nin bu $\theta$ noktasındaki riski kesin olarak daha küçüktür.

Dışbükeylik gereklidir. Tek dağılım, $X = \pm 1$ değerlerinin her birine $\frac12$ olasılık veren dağılım olsun ve kayıp $\lvert a \rvert \ge 1$ için $0$, aksi hâlde $1$ olsun. $X$ kuralının riski $0$'dır. Burada sabit bir istatistik yeterlidir ve $\eta = 0$ ortalamasının riski $1$'dir.

## Her kayıp için: yeterlilik yeter

::: proposition prop:dcsn-sufficient-rules (Yalnızca $T$'yi kullanan kurallar) {lean="none: Mathlib has no sufficient statistics"}
$T$, çekirdeği $\kappa$ olan bir yeterli istatistik olsun ve $\delta$, keyfî bir kayıp için bir kural olsun. O zaman
$$ \delta'(t, B) = \int_{\mathcal{X}} \delta(x, B) \, \kappa(t, dx) $$ {#eq:dcsn-delta-prime}
yalnızca $t = T(x)$'i kullanan rastgeleleştirilmiş bir kuraldır ve her $\theta \in \Theta$ için $R(\theta, \delta') = R(\theta, \delta)$ olur.
:::

::: proof
Her $B$ için $t \mapsto \delta'(t, B)$ fonksiyonu ölçülebilirdir ve $\delta'(t, \cdot)$, $A$ üzerinde bir olasılıktır. Demek ki $\delta'$ bir çekirdektir. Bir gösterge fonksiyonu için, sonra da $A$ üzerindeki her ölçülebilir $f \ge 0$ için @eq:dcsn-delta-prime, $\int f(a) \, \delta'(t, da) = \int \int f(a) \, \delta(x, da) \, \kappa(t, dx)$ verir. $f = L(\theta, \cdot)$ alın ve $t$ üzerinden integral alın. @thm:cexp-disintegration gereğince şu geçerlidir:
$$ R(\theta, \delta') = \int \int \Big( \int L(\theta, a) \, \delta(x, da) \Big) \kappa(t, dx) \, P_\theta^T(dt) = R(\theta, \delta) . $$
:::

Bir kişi $\delta'$'yü @prop:smod-simulate ile uygulayabilir: $T(X)$'ten ve bir rastgele sayıdan, dağılımı $P_\theta$ olan yeni $X'$ verisi üretir ve sonra $X'$'ye $\delta$'yı uygular. Demek ki her karar probleminde verinin yerine yeterli bir istatistik koyabiliriz.

::: check chk:dcsn-risk
1. $X$, $n$ atıştaki tura sayısı olsun ve $p > \frac12$'ye karşı $p \le \frac12$'nin bir testi $X = n$ olduğunda reddetsin. Bu testin $0$ ya da $1$ kaybı için risk fonksiyonunu yazın.
2. $n$ atış için $\delta$, $p$'nin bir kestirimi olarak ilk atışın sonucu, yani $1$ ya da $0$ olsun. @thm:dcsn-rao-blackwell teoreminin 2. maddesi, tura sayısı $T = X$ için hangi kuralı verir? Riskleri kare kayıp için karşılaştırın.
3. Kare kayıp için bir kuralın riski bütün $\theta$ değerleri için sonludur. @thm:dcsn-rao-blackwell teoreminin 1. maddesi ona neden uygulanır?
:::
