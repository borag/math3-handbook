---
title: "Suita sanısı"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/06-otex-suita.md
source_hash: "9452fa80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 1$ için genişletme teoremi tek bir noktadan başlar. Bu durum, düzlem bölgeleri üzerine bir soruyu cevaplar ve onu bir dairesel halka üzerinde test ediyoruz. Sonra karmaşık bir doğrudan genişletiyor ve Bergman çekirdeğinin bir sınırın yakınında nasıl büyüdüğünü görüyoruz.

## Kapasite ve Bergman çekirdeği

$K_D(a, a)$'nın, normu en çok 1 olan $F \in A^2(D)$ için $\lvert F(a) \rvert^2$'nin en büyük değeri olduğunu anımsayın (@thm:berg-kernel).

::: corollary cor:otex-suita (Suita eşitsizliği) {lean="none: not in Mathlib"}
$D \subset \mathbb{C}$ sınırlı bir bölge ve $a \in D$ olsun. O zaman şu geçerlidir:
$$ c_D(a)^2 \le \pi \, K_D(a, a) . $$ {#eq:otex-suita}
:::

::: proof
$a = 0$ alabiliriz. @thm:otex-extension teoremini $n = 1$, $\Omega = D$ ve $\varphi = 0$ için, 0 noktasındaki 1 değeriyle kullanıyoruz. Teorem, $F(0) = 1$ ve $\lVert F \rVert^2 \le \pi / c_D(0)^2$ olan bir $F \in \mathcal{O}(D)$ verir. Demek ki $K_D(0, 0) \ge \lvert F(0) \rvert^2 / \lVert F \rVert^2 \ge c_D(0)^2 / \pi$'dir.
:::

Suita 1972'de bunun geçerli olup olmadığını sordu [@suita1972]. Bu ifadeye **Suita sanısı** (Suita conjecture) dendi. Błocki onu 2013'te sınırlı düzlem bölgeleri için ispatladı [@blocki2013].

::: example ex:otex-disc-equality (Diskte eşitlik)
$D = \Delta$ için @eq:otex-disc-capacity gereğince $c_\Delta(a) = (1 - \lvert a \rvert^2)^{-1}$'dir ve $K_\Delta(a, a) = \frac{1}{\pi} (1 - \lvert a \rvert^2)^{-2}$'dir. Demek ki @eq:otex-suita her noktada bir eşitliktir.
:::

Guan ve Zhou bütün eşitlik durumlarını buldu [@guanzhou2015]. Teoremlerini sınırlı bölgeler için ifade ediyoruz. En az bir $a$ noktasında $c_D(a)^2 = \pi K_D(a, a)$ ise $D$'den $\Delta \setminus E$ üzerine biholomorf bir dönüşüm vardır. Burada $E$, $\Delta$'nın kapalı bir alt kümesidir. $E$'nin her noktasının bağlantılı bir $U$ komşuluğu ve $U$ üzerinde, $E \cap U$ üzerinde $v = -\infty$ olan bir $v \not\equiv -\infty$ alt harmonik fonksiyonu vardır. $E$ kümesi boş olabilir ve karşıtı da doğrudur.

## Bir dairesel halka

$0 < r < 1$ ve $A = \{ r < \lvert z \rvert < 1 \}$ olsun. Çekirdeği @eq:berg-annulus formülünden biliyoruz. Kapasite için Green fonksiyonuna ihtiyacımız var. $q = r^2$ ve şunu alalım:
$$ P(x) = (1 - x) \prod_{k=1}^\infty (1 - q^k x) \Bigl( 1 - \frac{q^k}{x} \Bigr) , \qquad x \in \mathbb{C} \setminus \{0\} . $$
Çarpım yerel düzgün yakınsar ve $P$ yalnızca $j \in \mathbb{Z}$ olan $q^j$ kuvvetlerinde 0'dır. Çarpanları bir yer kaydırırsak şunu buluruz:
$$ P(1/x) = - \frac{P(x)}{x} , \qquad P(q x) = - \frac{P(x)}{x} . $$ {#eq:otex-shift}

::: proposition prop:otex-annulus (Bir dairesel halkanın Green fonksiyonu) {lean="none: not in Mathlib"}
$a \in A$ için şunlar geçerlidir:
$$ G_A(z, a) = \log \Bigl\lvert \frac{P(z / a)}{P(\bar a z)} \Bigr\rvert + \log \lvert a \rvert - \frac{\log \lvert a \rvert}{\log r} \, \log \lvert z \rvert , $$ {#eq:otex-annulus-green}
$$ c_A(a) = \exp \Bigl( \frac{(\log \lvert a \rvert)^2}{\log (1/r)} \Bigr) \; \frac{\prod_{k=1}^\infty (1 - q^k)^2}{P(\lvert a \rvert^2)} . $$ {#eq:otex-annulus-capacity}
:::

::: proof
$\Gamma$, @eq:otex-annulus-green eşitliğinin sağ tarafı olsun. $z \in \overline{A}$ için $q < \lvert \bar a z \rvert < 1$'dir, dolayısıyla $P(\bar a z) \ne 0$'dır. Ayrıca $z \in A$ için $r < \lvert z / a \rvert < 1/r$'dir, dolayısıyla $P(z/a) = 0$ yalnızca $z = a$'da olur ve bu sıfır basittir. O hâlde $\Gamma$, $\overline{A} \setminus \{a\}$ üzerinde süreklidir, $A \setminus \{a\}$ üzerinde harmoniktir ve $\Gamma - \log \lvert z - a \rvert$, $a$ yakınında harmoniktir.

*Sınır değerleri.* $\lvert P(\bar x) \rvert = \lvert P(x) \rvert$ ve @eq:otex-shift eşitliklerini kullanıyoruz. $\lvert z \rvert = 1$ için $z = 1/\bar z$'dir, dolayısıyla şu geçerlidir:
$$ \lvert P(z/a) \rvert = \lvert P(1/(\bar a z)) \rvert = \lvert P(\bar a z) \rvert / \lvert a \rvert , $$
ve $\Gamma(z) = 0$'dır. $\lvert z \rvert = r$ için $z = q / \bar z$'dir, dolayısıyla $x = 1/(\bar a z)$ ile $\lvert P(z/a) \rvert = \lvert P(q x) \rvert$'dir. Bu, $\lvert P(x) \rvert / \lvert x \rvert = \lvert P(1/x) \rvert = \lvert P(\bar a z) \rvert$'dir. Yine $\Gamma(z) = 0$'dır.

*Karşılaştırma.* Maksimum ilkesi gereğince $\Gamma \le 0$'dır, dolayısıyla $\Gamma \in \mathcal{G}_a$'dır. $v \in \mathcal{G}_a$ ve $0 < \varepsilon < 1$ için $v - (1 - \varepsilon) \Gamma$ fonksiyonu $a$'da $-\infty$'a gider ve sınırdaki üst limitleri en çok 0'dır. Demek ki en çok 0'dır ve $\varepsilon \to 0$, $v \le \Gamma$ verir.

*Kapasite.* $z \to a$ için $\lvert P(z/a) \rvert / \lvert z - a \rvert$ oranı $\lvert a \rvert^{-1} \prod (1 - q^k)^2$'ye yaklaşır. Bu, @eq:otex-annulus-capacity eşitliğini verir.
:::

::: example ex:otex-annulus (Sayılar)
$\lvert a \rvert = \sqrt{r}$ ve $r = 0.1$ alın. Elle hesaplarsak @eq:otex-annulus-capacity içindeki üstel çarpan $10^{1/4} = 1.77828$, pay $0.97990$ ve $P(0.1) = 0.80836$'dır. Demek ki $c_A(a) = 2.15564$'tür ve karesi $4.6468$'dir. Programımız şunları bulur:

| $r$ | $c_A(a)^2$ | $\pi K_A(a, a)$ | oran |
|---|---|---|---|
| 0.2 | 4.76261 | 4.76297 | 0.99992 |
| 0.1 | 4.64677 | 4.66085 | 0.99698 |
| 0.01 | 10.40608 | 12.89817 | 0.80679 |

@fig:otex-suita içinde $r = 0.1$ için iki eğriyi birbirinden ayırt edemiyoruz. $r = 0.01$ için ortada bir aralık vardır.
:::

::: figure fig:otex-suita {fig=n15-otex-suita width=0.95 panels=2}
Logaritmik ölçeklerde, $\lvert a \rvert$'ya karşı $c_A(a)^2$ ve $\pi K_A(a, a)$ sayıları. Solda: $r = 0.1$. Sağda: $r = 0.01$.
:::

## Bir sınırın yakınında çekirdek

Sınırlı bir $\Omega$ açık kümesinin sınırı, her $p \in \partial \Omega$'nın bir $U$ komşuluğu ve $U$ üzerinde $\nabla \rho \ne 0$ ve $\Omega \cap U = \{ \rho < 0 \}$ olan gerçek bir $\rho \in C^1(U)$ varsa *$C^1$ sınıfındandır*. $d(z)$, $z$'nin $\partial \Omega$'ya uzaklığı olsun.

::: corollary cor:otex-blowup (Çekirdeğin büyümesi) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$ sınırlı, sözde dışbükey ve sınırı $C^1$ olsun. O zaman şunu sağlayan bir $c > 0$ vardır:
$$ K_\Omega(z, z) \ge \frac{c}{d(z)^2} \qquad \text{şu noktaların hepsi için: } z \in \Omega . $$ {#eq:otex-blowup}
:::

::: proof
**Adım 1: dışarıdaki koniler.** Şunu iddia ediyoruz: öyle bir $r_0 > 0$ ve her $p \in \partial \Omega$ için öyle bir $\nu(p)$ birim vektörü vardır ki aşağıdaki koşullar sağlandığında $x \notin \Omega$'dır:
$$ 0 < \lvert x - p \rvert < r_0 \quad \text{ve} \quad \operatorname{Re} \langle x - p , \nu(p) \rangle \ge \tfrac12 \lvert x - p \rvert . $$ {#eq:otex-cone}
Her $b \in \partial \Omega$ için yukarıdaki gibi bir $\rho$ ve üzerinde $\lvert \nabla \rho(x) - \nabla \rho(b) \rvert \le \frac14 \lvert \nabla \rho(b) \rvert$ olan bir $B(b, 2 s) \subseteq U$ yuvarı alın. Sonlu sayıda $B(b, s)$ yuvarı $\partial \Omega$'yı örter ve $r_0$'ı bunların yarıçaplarının en küçüğü alıyoruz. $p \in B(b, s) \cap \partial \Omega$ için $\nu(p) = \nabla \rho(b) / \lvert \nabla \rho(b) \rvert$ olsun. O zaman $\rho(p) = 0$'dır. @eq:otex-cone içindeki gibi bir $x$ için $\nabla \rho$'nun $p$'den $x$'e giden doğru parçası boyunca integralini alıyoruz:
$$ \rho(x) \ge \lvert \nabla \rho(b) \rvert \bigl( \tfrac12 - \tfrac14 \bigr) \lvert x - p \rvert > 0 . $$

**Adım 2: dışarıda bir disk.** $d = d(z) < r_0 / 7$ olsun. $\lvert z - p \rvert = d$ olan bir $p \in \partial \Omega$ alın ve $\nu = \nu(p)$ olsun. $B(z + 5 d \nu, d/2)$ yuvarının $\Omega$ ile kesişmediğini iddia ediyoruz. Bu yuvarın bir $x$ noktası, $\lvert e \rvert < d/2$ ile, $p + (z - p) + 5 d \nu + e$'dir. Demek ki $\operatorname{Re} \langle x - p, \nu \rangle \ge 5 d - \frac32 d = \frac72 d$ ve $\lvert x - p \rvert \le \frac{13}{2} d < r_0$'dır. Bu, @eq:otex-cone içindeki durumdur.

**Adım 3: doğru üzerinde bir fonksiyon.** $E$, $z + \tau \nu \in \Omega$ olan bütün $\tau \in \mathbb{C}$'lerin açık kümesi olsun. 2. adım gereğince $f(\tau) = (5 d)^2 / (\tau - 5 d)^2$ fonksiyonu $E$ üzerinde holomorftur ve $f(0) = 1$'dir. $5 d$ çevresindeki kutupsal koordinatlarda şu geçerlidir:
$$ \int_E \lvert f \rvert^2 \, d\lambda \le 625 \, d^4 \int_{d/2}^\infty \frac{2 \pi \varrho}{\varrho^4} \, d\varrho = 2500 \, \pi d^2 . $$

**Adım 4: genişletme.** Bir ötelemeden ve üniter bir koordinat değişikliğinden sonra $z = 0$'dır ve $\nu$ birinci birim vektördür. @thm:berg-transform gereğince bu, $K_\Omega(z, z)$'yi değiştirmez. $R$, $\Omega$'nın çapı olsun. @cor:otex-point sonucunun ispatındaki gibi $f$'yi $n - 1$ adımda genişletiyoruz ve her adım $\pi R^2$ çarpanına mal olur. Elde edilen $F \in \mathcal{O}(\Omega)$ için $F(z) = 1$'dir. Demek ki şu geçerlidir:
$$ K_\Omega(z, z) \ge \frac{1}{\lVert F \rVert^2} \ge \frac{1}{(\pi R^2)^{n-1} \; 2500 \, \pi \, d(z)^2} . $$
$d(z) \ge r_0 / 7$ için 1 sabit fonksiyonu $K_\Omega(z, z) \ge 1/\lambda(\Omega)$ verir ve bu en az $(r_0/7)^2 / (\lambda(\Omega) \, d(z)^2)$'dir.
:::

Demek ki $\log K_\Omega(z, z)$, bütün sınırda $\infty$'a giden çoklu alt harmonik bir fonksiyondur. Diskte $\pi K_\Delta(z, z) = (1 - \lvert z \rvert^2)^{-2}$ sınırın yakınında yaklaşık $1/(4 d(z)^2)$'dir, dolayısıyla $n = 1$ için 2 üssü doğrudur.

::: check chk:otex-suita
1. @cor:otex-suita neden $D$'nin sınırı üzerinde hiçbir varsayıma gerek duymaz?
2. $D = \Delta \setminus \{0\}$ ve $a \in D$ olsun. @eq:otex-suita, $a$'da bir eşitlik midir?
3. $A$ dairesel halkası için $c_A(a) = c_A(r/a)\, r / \lvert a \rvert^2$ olduğunu gösterin. Bunu hangi dönüşüm verir?
:::
