---
title: Digama fonksiyonu
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/03-gmfn-digamma.md
source_hash: "962d7ac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Seri

Çarpımların türevini almak zor, toplamlarınkini almak kolaydır. Logaritmik türev, $\Gamma$'nın çarpımını bir toplama çevirir. @cor:gz-gamma-no-zeros gereğince $\Gamma$'nın sıfırı yoktur, dolayısıyla sıradaki tanımdaki oran holomorftur.

::: definition def:gmfn-digamma (Digama fonksiyonu) {lean="none: the tie to Complex.digamma comes with the Lean module"}
Şu fonksiyona **digama fonksiyonu** (digamma function) denir:
$$ \psi(z) = \frac{\Gamma'(z)}{\Gamma(z)} , \qquad z \in \mathbb{C} \setminus \{0, -1, -2, \dots\} . $$ {#eq:gmfn-digamma}
Türevleri olan $\psi', \psi'', \dots$ fonksiyonlarına **poligama fonksiyonu** (polygamma functions) denir. $m \ge 1$ mertebeli türevi $\psi^{(m)}$ ile gösteririz. Birincisi olan $\psi'$, *trigama fonksiyonu* adını taşır.
:::

::: theorem thm:gmfn-digamma-series (Digama fonksiyonunun serisi) {lean="none: Mathlib has only part 3, as Complex.digamma_apply_add_one"}
$z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$ olsun.

1. $\gamma$ Euler sabiti olmak üzere
$$ \psi(z) = -\gamma - \frac1z + \sum_{n=1}^{\infty} \Big( \frac1n - \frac{1}{n + z} \Big) . $$ {#eq:gmfn-digamma-series}
2. Her $m \ge 1$ tam sayısı için
$$ \psi^{(m)}(z) = (-1)^{m+1} \, m! \sum_{n=0}^{\infty} \frac{1}{(n + z)^{m+1}} . $$ {#eq:gmfn-polygamma}
3. $\psi(z + 1) = \psi(z) + \frac1z$.

Madde 1 ve 2'deki seriler mutlak yakınsar ve tanım kümesinin her kompakt alt kümesi üzerinde düzgün yakınsar.
:::

::: proof
*Yakınsaklık.* $K$ tanım kümesinin kompakt bir alt kümesi olsun ve $K$ üzerinde $|z| \le R$ olsun. $n \ge 2R$ ve $z \in K$ için $|n + z| \ge \frac n2$'dir, dolayısıyla
$$ \Big| \frac1n - \frac{1}{n + z} \Big| = \frac{|z|}{n |n + z|} \le \frac{2R}{n^2} , \qquad \frac{1}{|n + z|^{m+1}} \le \frac{2^{m+1}}{n^{m+1}} . $$
$n < 2R$ olan sonlu sayıda terim $K$ üzerinde sınırlıdır. Demek ki M-testi (@prop:nsp-m-test) $K$ üzerinde mutlak ve düzgün yakınsaklığı verir.

*Toplam.* $P_N(z) = z e^{\gamma z} \prod_{n=1}^{N} (1 + \frac zn) e^{-z/n}$ olsun. @eq:gz-weierstrass gereğince $\mathbb{C}$ üzerinde yerel düzgün olarak $P_N \to 1/\Gamma$'dır, dolayısıyla @thm:cif-weierstrass gereğince $P_N' \to (1/\Gamma)'$'dür. Tanım kümesinde $1/\Gamma$'nın sıfırı yoktur, bu yüzden $P_N'/P_N \to (1/\Gamma)' / (1/\Gamma) = -\psi$'dir. Sonlu çarpımın logaritmik türevi şudur:
$$ \frac{P_N'(z)}{P_N(z)} = \frac1z + \gamma + \sum_{n=1}^{N} \Big( \frac{1}{n + z} - \frac1n \Big) . $$
$N \to \infty$ alır ve işareti değiştiririz. Bu, madde 1'dir.

*Türevler.* Holomorf fonksiyonların yerel düzgün limitinin terim terim türevi alınabilir (@thm:cif-weierstrass). $-\frac{1}{n + z}$'nin $m$. mertebeden türevi $(-1)^{m+1} m! \, (n + z)^{-m-1}$'dir. $-\frac1z$ terimi, @eq:gmfn-polygamma içindeki $n = 0$ terimidir.

*İndirgeme bağıntısı.* $\Gamma(z + 1) = z \Gamma(z)$'nin türevi $\Gamma'(z + 1) = \Gamma(z) + z \Gamma'(z)$'dir. $\Gamma(z + 1) = z \Gamma(z)$'ye böleriz.
:::

Serinin başka bir biçimi sık sık işe yarar. $\frac{1}{N + 1} \to 0$ olduğundan, @eq:gmfn-digamma-series serisinin $N$ terimli kısmi toplamları şunu gösterir:
$$ \psi(z) + \gamma = \sum_{n=0}^{\infty} \Big( \frac{1}{n + 1} - \frac{1}{n + z} \Big) . $$ {#eq:gmfn-digamma-shifted}

::: example ex:gmfn-digamma-values (Tam sayılardaki ve yarımdaki değerler)
$z = 1$'de @eq:gmfn-digamma-shifted serisinin bütün terimleri 0'dır, dolayısıyla $\psi(1) = -\gamma$'dır. İndirgeme bağıntısı, $H_n = 1 + \frac12 + \dots + \frac1n$ harmonik sayısıyla $\psi(n + 1) = H_n - \gamma$ verir. Örneğin $\psi(2) = 1 - \gamma = 0.4227843$'tür.

$z = \frac12$'de terimler $\frac{1}{n + 1} - \frac{2}{2n + 1} = 2 \big( \frac{1}{2n + 2} - \frac{1}{2n + 1} \big)$'dir. Toplamları $-2 \big( 1 - \frac12 + \frac13 - \frac14 + \cdots \big) = -2 \ln 2$'dir. Demek ki
$$ \psi \big( \tfrac12 \big) = -\gamma - 2 \ln 2 = -1.9635100 . $$ {#eq:gmfn-digamma-half}
:::

Madde 2 gereğince $x > 0$ için $\psi'(x) = \sum_{n \ge 0} (n + x)^{-2} > 0$'dır. Demek ki $\ln \Gamma$'nın ikinci türevi pozitiftir ve $\Gamma$'nın logaritmik dışbükey olduğunu yeniden görürüz. @fig:gmfn-digamma, $\psi$'yi gerçek sayı doğrusu üzerinde gösterir. Fonksiyon ardışık iki kutup arasında $-\infty$'dan $\infty$'a artar.

::: figure fig:gmfn-digamma {fig=n23-gmfn-digamma width=0.72}
$(-4, 4)$ üzerinde digama fonksiyonu. Kesikli doğrular $0, -1, -2, -3$ kutuplarında ve $\pm 4$'tedir. $\psi(x)$, her $-n$ kutbunun yakınında $-\frac{1}{x + n}$'ye yakındır. Yuvarlak nokta, tek pozitif sıfır olan $x_0 = 1.4616$'dır. Kare, $(1, -\gamma)$ noktasıdır.
:::

::: example ex:gmfn-gamma-minimum (Gama fonksiyonunun en küçük değeri)
$(0, \infty)$ üzerinde $\psi$ fonksiyonu kesin artandır, $\psi(1) = -\gamma < 0$ ve $\psi(2) = 1 - \gamma > 0$'dır. Demek ki $\psi$'nin orada tam olarak bir $x_0$ sıfırı vardır ve bu sıfır $(1, 2)$ içindedir. $\Gamma' = \psi \, \Gamma$ olduğundan $\Gamma$, $(0, x_0]$ üzerinde azalır ve $[x_0, \infty)$ üzerinde artar. $x = 1.5$'ten başlayan $x \mapsto x - \psi(x)/\psi'(x)$ Newton yöntemi şunu verir:
$$ x_0 = 1.4616321450 , \qquad \Gamma(x_0) = 0.8856031944 . $$
Bu, $\Gamma$'nın $(0, \infty)$ üzerindeki en küçük değeridir.
:::

## Yansıma ve gama fonksiyonunun logaritması

::: proposition prop:gmfn-digamma-reflection (Digama fonksiyonu için yansıma) {lean="none: the tie to Complex.digamma_one_sub comes with the Lean module"}
$z \in \mathbb{C} \setminus \mathbb{Z}$ için
$$ \psi(1 - z) - \psi(z) = \pi \cot \pi z . $$ {#eq:gmfn-digamma-reflection}
:::

::: proof
$\Gamma(z) \Gamma(1 - z) = \pi / \sin \pi z$ eşitliğinin (@thm:gz-reflection) iki tarafının logaritmik türevini alın. Sol taraf $\psi(z) - \psi(1 - z)$, sağ taraf $-\pi \cot \pi z$ verir.
:::

$\psi$'nin bu formüldeki iki serisi de kesirlerden oluşan serilerdir ve birlikte kotanjantın basit kesirlerini verirler (@prop:ent-cotangent).

Şimdi karmaşık düzlemde $\Gamma$'nın bir logaritması gerekir. $\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemindeki $z$ için şu olsun:
$$ \operatorname{Log} \Gamma(z) = -\gamma z - \operatorname{Log} z + \sum_{k=1}^{\infty} \Big( \frac zk - \operatorname{Log} \Big( 1 + \frac zk \Big) \Big) . $$ {#eq:gmfn-log-gamma}
$|z| \le R$ ve $k \ge 2R$ için $k$ numaralı terim, @prop:cps-log-series gereğince, mutlak değerce en çok $|z/k|^2 \le R^2/k^2$'dir. Demek ki seri yerel düzgün yakınsar ve toplamı yarıklı düzlemde holomorftur. Toplam, $z > 0$ için gerçektir. @eq:gz-weierstrass gereğince üsteli $\Gamma(z)$, @eq:gmfn-digamma-series gereğince türevi $\psi(z)$'dir. Bu yüzden $z > 0$ için toplam $\ln \Gamma(z)$'dir. Şu eşitlik
$$ \operatorname{Log} \Gamma(z + 1) = \operatorname{Log} \Gamma(z) + \operatorname{Log} z $$ {#eq:gmfn-log-gamma-shift}
$z > 0$ için geçerlidir ve özdeşlik teoremi gereğince yarıklı düzlemde de geçerlidir.

$\operatorname{Log} \Gamma(z)$ fonksiyonu, $\Gamma(z)$ sayısının esas logaritması değildir. $z = 1 + 5i$ için bir hesap şunu verir:
$$ \operatorname{Log} \Gamma(1 + 5i) = -6.13032 + 3.81590 \, i , \qquad \operatorname{Log} \big( \Gamma(1 + 5i) \big) = -6.13032 - 2.46729 \, i . $$ {#eq:gmfn-two-logs}
İki sayının farkı $2\pi i$'dir. Birinci fonksiyon holomorftur, dolayısıyla sanal kısmı $\pi$'den sıçramadan geçer. İkincisi orada sıçrar.

::: proposition prop:gmfn-taylor (1'deki kuvvet serisi) {lean="none: Mathlib has no holomorphic logarithm of the gamma function"}
$|z| < 1$ için, $\zeta(k) = \sum_{n \ge 1} n^{-k}$ zeta fonksiyonuyla,
$$ \operatorname{Log} \Gamma(1 + z) = -\gamma z + \sum_{k=2}^{\infty} \frac{(-1)^k \zeta(k)}{k} \, z^k . $$ {#eq:gmfn-taylor}
:::

::: proof
$g(z) = \operatorname{Log} \Gamma(1 + z)$ fonksiyonu $|z| < 1$ için holomorftur, çünkü $\operatorname{Re}(1 + z) > 0$'dır. Demek ki orada Taylor serisinin toplamıdır (@thm:cif-analytic). $g(0) = 0$ ve $g'(0) = \psi(1) = -\gamma$'dır. $k \ge 2$ için, $m = k - 1$ ile @eq:gmfn-polygamma şunu verir: $g^{(k)}(0) = \psi^{(k-1)}(1) = (-1)^k (k - 1)! \, \zeta(k)$. $k!$'e böleriz.
:::

Aynı ispat her $c \ge 1$ tam sayısında geçerlidir. Fonksiyon $|w| < c$ için holomorftur ve
$$ \operatorname{Log} \Gamma(c + w) = \ln (c - 1)! + (H_{c-1} - \gamma) w + \sum_{k=2}^{\infty} \frac{(-1)^k w^k}{k} \sum_{j=c}^{\infty} \frac{1}{j^k} , \qquad |w| < c . $$ {#eq:gmfn-taylor-integer}

::: example ex:gmfn-taylor-half (Bilinen bir sayı için bir seri)
@eq:gmfn-taylor içinde $z = -\frac12$ koyun. Sol taraf $\ln \Gamma(\frac12) = \frac12 \ln \pi$'dir. Demek ki
$$ \frac{\ln \pi}{2} = \frac{\gamma}{2} + \sum_{k=2}^{\infty} \frac{\zeta(k)}{k \, 2^k} . $$
$k = 10$'a kadar olan terimlerle sağ taraf $0.5722826$'dır, kesin değer ise $0.5723649$'dur. Sonraki her terim, kendinden öncekinin yaklaşık yarısıdır.
:::

## Parametreli bir integral

::: example ex:gmfn-digamma-integral (Digama fonksiyonu için bir integral)
$\operatorname{Re} z > 0$ için
$$ \psi(z) + \gamma = \int_0^1 \frac{1 - t^{z - 1}}{1 - t} \, dt . $$ {#eq:gmfn-digamma-integral}
$0 < t < 1$ için $\frac{1}{1 - t} = \sum_{n \ge 0} t^n$ açılımını kullanırız. $n$ numaralı terimin integrali $\int_0^1 (t^n - t^{n + z - 1}) \, dt = \frac{1}{n + 1} - \frac{1}{n + z}$'dir ve @eq:gmfn-digamma-shifted gereğince bu sayıların toplamı $\psi(z) + \gamma$'dır. Geriye toplam ile integralin sırasını değiştirmek kalır. Mutlak değerlerin toplamı şudur:
$$ \sum_{n=0}^{\infty} \int_0^1 t^n \big| 1 - t^{z - 1} \big| \, dt = \int_0^1 \frac{|1 - t^{z - 1}|}{1 - t} \, dt , $$
Bu eşitlik @prop:mct-series gereğince geçerlidir. Toplam sonludur: $t^{z - 1}$'in $t = 1$'de türevi olduğundan oran $t = 1$ yakınında sınırlıdır, $t = 0$ yakınında ise en çok bir sabit çarpı $1 + t^{\operatorname{Re} z - 1}$'dir. Demek ki @cor:mct-series-signed sıranın değiştirilmesine izin verir.
:::

Bu cildin birçok fonksiyonu, integrandı karmaşık bir $z$ sayısına bağlı olan ve yarı doğru üzerinde alınan integrallerdir. N5'te kompakt bir aralık üzerindeki integraller için bir önerme vardır (@prop:cif-integral-holomorphic). Bize gereken biçim şudur.

::: lemma lem:gmfn-parameter (Yarı doğru üzerinde holomorf integraller) {lean="none: Mathlib has a form with a bound for the derivative"}
$D \subseteq \mathbb{C}$ açık olsun. $f \colon (0, \infty) \times D \to \mathbb{C}$ ölçülebilir olsun ve her $t > 0$ için $z \mapsto f(t, z)$, $D$ üzerinde holomorf olsun. Her $K \subset D$ kompakt kümesi için şunu sağlayan integrallenebilir bir $g_K \colon (0, \infty) \to [0, \infty)$ fonksiyonunun bulunduğunu varsayın:
$$ |f(t, z)| \le g_K(t) \qquad \text{şu değerlerin her biri için: } t > 0 \text{ ve } z \in K . $$
O zaman $F(z) = \int_0^\infty f(t, z) \, dt$, $D$ üzerinde holomorftur ve her $n \ge 1$ için
$$ F^{(n)}(z) = \int_0^\infty \frac{\partial^n f}{\partial z^n}(t, z) \, dt , $$ {#eq:gmfn-parameter}
burada integral mutlak yakınsar.
:::

::: proof
$a \in D$ olsun ve merkezi $a$, yarıçapı $r > 0$ olan $K$ kapalı diski $D$'nin içinde kalsın.

*$F$ fonksiyonu süreklidir.* Her $t$ için integrand $z$'ye göre süreklidir ve $z \in K$ için integrallenebilir $g_K(t)$ sınırı vardır. Demek ki @thm:mct-parameter-continuity gereğince $F$, $K$ üzerinde süreklidir.

*$F$ fonksiyonu holomorftur.* $T$, $K$'nin içinde kapalı bir üçgen olsun ve $\partial T$ sınır eğrisinin uzunluğu $\ell$ olsun. $|f(t, z)|$ fonksiyonunun $(0, \infty) \times \partial T$ üzerinde $g_K(t)$ sınırı vardır ve bu sınırın integrali $\ell \int g_K < \infty$'dur. Demek ki Fubini teoremi (@thm:fub-fubini) şunu verir:
$$ \oint_{\partial T} F(z) \, dz = \int_0^\infty \oint_{\partial T} f(t, z) \, dz \, dt = 0 , $$
çünkü Cauchy teoremi gereğince içteki integral 0'dır. Morera teoremi (@thm:cif-morera) gereğince $F$, $K$'nin içinde holomorftur.

*Türevler.* $C$, $|\zeta - a| = r$ çemberi olsun. Türevler için Cauchy formülünü (@thm:cif-derivative-formula) $F$ ve $f(t, \cdot)$ için, bu ikisi arasında da Fubini teoremini $g_K(t) \, r^{-n-1}$ sınırıyla kullanırız:
$$ F^{(n)}(a) = \frac{n!}{2\pi i} \oint_C \frac{F(\zeta) \, d\zeta}{(\zeta - a)^{n+1}} = \int_0^\infty \frac{n!}{2\pi i} \oint_C \frac{f(t, \zeta) \, d\zeta}{(\zeta - a)^{n+1}} \, dt = \int_0^\infty \frac{\partial^n f}{\partial z^n}(t, a) \, dt . $$
Fubini teoremi ayrıca son integralin mutlak yakınsadığını söyler.
:::

Yarı doğru yalnızca $dt$ ölçüsü üzerinden işe karışır. Lemma ve ispatı, $(0, \infty)$ yerine herhangi bir aralık alındığında aynı kalır; onu $(0, 1)$, $(x, \infty)$ ve $\mathbb{R}$ için kullanırız.

::: example ex:gmfn-gamma-derivatives (Gama fonksiyonunun türevleri)
$D$, $\operatorname{Re} z > 0$ yarı düzlemi ve $f(t, z) = e^{-t} t^{z - 1}$ olsun. Kompakt bir $K \subset D$ kümesi üzerinde, $0 < a \le b$ ile $a \le \operatorname{Re} z \le b$'dir, dolayısıyla $|f(t, z)| \le e^{-t} (t^{a - 1} + t^{b - 1})$'dir ve bu integrallenebilirdir. Lemma, $\Gamma$'nın $\operatorname{Re} z > 0$ için holomorf olduğunu yeniden verir ve
$$ \Gamma^{(n)}(z) = \int_0^\infty e^{-t} t^{z - 1} (\ln t)^n \, dt , \qquad \operatorname{Re} z > 0 , \; n \ge 0 . $$ {#eq:gmfn-gamma-derivatives}
:::

::: check chk:gmfn-digamma
1. $\psi(\frac52)$'yi @eq:gmfn-digamma-half eşitliğinden hesaplayın.
2. $\psi'(1)$'i ve bir $n \ge 0$ tam sayısı için $\psi$'nin $-n$ noktasındaki rezidüsünü bulun.
3. $t > 0$ ve $z \in \mathbb{C}$ için $f(t, z) = z \, e^{-t z^2}$ olsun. Gerçek $z$ için $(0, \infty)$ üzerindeki integral vardır. @lem:gmfn-parameter lemmasının hangi hipotezi $z = 0$ yakınında sağlanmaz ve integral nedir?
:::
