---
title: "Kapalı biçimde çekirdekler"
source: content/N15-several-complex-variables/11-bergman-kernel/03-berg-examples.md
source_hash: "516e5eb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çoğu bölge için hiç kimse bir ortonormal sistemi açıkça yazamaz. Bir Reinhardt bölgesi için tek terimliler ortogonaldir ve çekirdek bir kuvvet serisidir.

::: proposition prop:berg-reinhardt (Bir Reinhardt bölgesi üzerinde tek terimliler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ bir Reinhardt bölgesi olsun ve $\Lambda$, $z^\nu$'nün $\Omega$ üzerinde holomorf olduğu ve $L^2(\Omega)$'da bulunduğu bütün $\nu \in \mathbb{Z}^n$'lerin kümesi olsun. O zaman $\nu \in \Lambda$ olan $z^\nu$ tek terimlileri ortogonaldir ve normlarına bölündükten sonra $A^2(\Omega)$'nın bir tam ortonormal sistemidir. Demek ki şu geçerlidir:
$$ K_\Omega(z, w) = \sum_{\nu \in \Lambda} \frac{z^\nu \, \overline{w}^{\, \nu}}{\lVert z^\nu \rVert^2} . $$ {#eq:berg-monomials}
:::

::: proof
$f \in A^2(\Omega)$ ve @thm:hart-laurent teoreminin verdiği Laurent serisi $f = \sum_\nu c_\nu z^\nu$ olsun. En az bir $z_j = 0$ olan noktaların ölçüsü 0'dır. Her değişken için $z_j = \rho_j e^{i\theta_j}$ kutupsal koordinatlarıyla, $h \ge 0$ için ve integrallenebilir $h$ için şu geçerlidir:
$$ \int_\Omega h \, d\lambda = \int_{\lvert \Omega \rvert^*} \Bigl( \int_{[0, 2\pi]^n} h(\rho_1 e^{i\theta_1}, \ldots, \rho_n e^{i\theta_n}) \, d\theta \Bigr) \rho_1 \cdots \rho_n \, d\rho $$ {#eq:berg-polar}
Sabit $\rho \in \lvert \Omega \rvert^*$ için Laurent serisi $T_\rho$ simidi üzerinde düzgün yakınsar. Demek ki terim terim integral alabiliriz:
$$ \int \lvert f \rvert^2 \, d\theta = (2\pi)^n \sum_\nu \lvert c_\nu \rvert^2 \rho^{2\nu} , \qquad \int \overline{z^\nu} f \, d\theta = (2\pi)^n c_\nu \, \rho^{2\nu} . $$
@eq:berg-polar ile birinci formül $\lVert f \rVert^2 = \sum_\nu \lvert c_\nu \rvert^2 \lVert z^\nu \rVert^2$ verir. Demek ki yalnızca $\nu \in \Lambda$ için $c_\nu \ne 0$ olabilir. $\Omega$'nın $z_j = 0$ olan bir noktası varsa @thm:hart-laurent teoreminin 2. maddesi gereğince hiçbir negatif $\nu_j$ ortaya çıkmaz. İkinci formül, $\nu \in \Lambda$ için $(z^\nu, f) = c_\nu \lVert z^\nu \rVert^2$ verir. $f = z^\mu$ için bu, ortogonalliktir. İki formül birlikte @thm:hilb-parseval teoreminin 3. maddesidir, dolayısıyla sistem tamdır.
:::

## Yuvar ve polidisk

::: proposition prop:berg-ball (Yuvar ve polidisk) {lean="none: not in Mathlib"}
$n \ge 1$ olsun. $\alpha \in \mathbb{N}_0^n$ için $B_n$ birim yuvarı üzerinde $\lVert z^\alpha \rVert^2 = \frac{\pi^n \alpha!}{(\lvert \alpha \rvert + n)!}$'dir ve şu geçerlidir:
$$ K_{B_n}(z, w) = \frac{n!}{\pi^n} \, \frac{1}{(1 - \langle z, w \rangle)^{n+1}} , \qquad K_{\Delta^n}(z, w) = \prod_{j=1}^n \frac{1}{\pi (1 - z_j \bar w_j)^2} . $$ {#eq:berg-ball}
:::

::: proof
*Yuvar üzerindeki normlar.* $n = 1$ için bu, @eq:berg-disc-norm eşitliğidir. $n \ge 2$, $z = (z', z_n)$ ve $\alpha = (\alpha', a)$ olsun. Sabit $z_n$ için $z'$ noktası, $\mathbb{C}^{n-1}$'deki $\sqrt{1 - \lvert z_n \rvert^2}$ yarıçaplı yuvarı tarar. $b = \lvert \alpha' \rvert + n - 1$ ile, bir genleşme ve tümevarım şunu verir:
$$ \lVert z^\alpha \rVert^2 = \int_\Delta \lvert z_n \rvert^{2a} (1 - \lvert z_n \rvert^2)^b \, d\lambda \cdot \frac{\pi^{n-1} \alpha'!}{b!} = \pi \int_0^1 x^a (1 - x)^b \, dx \cdot \frac{\pi^{n-1} \alpha'!}{b!} . $$
$b$ kez kısmi integrasyon $\int_0^1 x^a (1-x)^b \, dx = \frac{a! \, b!}{(a + b + 1)!}$ verir. İddia budur, çünkü $a + b + 1 = \lvert \alpha \rvert + n$'dir.

*Toplam.* $t = \langle z, w \rangle$ alın; demek ki $\lvert t \rvert < 1$'dir. Çok terimli teoremi gereğince $\sum_{\lvert \alpha \rvert = m} \frac{m!}{\alpha!} z^\alpha \bar w^\alpha = t^m$'dir. O hâlde @eq:berg-monomials şudur:
$$ \frac{1}{\pi^n} \sum_{m=0}^\infty \frac{(m + n)!}{m!} \, t^m = \frac{n!}{\pi^n} \sum_{m=0}^\infty \binom{m+n}{n} t^m = \frac{n!}{\pi^n (1 - t)^{n+1}} . $$

*Polidisk.* Burada $\lVert z^\alpha \rVert^2 = \prod_j \frac{\pi}{\alpha_j + 1}$'dir ve seri, $n$ tane @eq:berg-disc-kernel serisinin çarpımıdır.
:::

Her iki durumda da çekirdeğin $0$'daki değeri 1 bölü hacimdir. $\mathbb{C}^2$'nin $(\frac12, 0)$ noktasında şunu elde ederiz:
$$ K_{B_2} = \frac{2}{\pi^2 (3/4)^3} = 0.4803 , \qquad K_{\Delta^2} = \frac{1}{\pi^2 (3/4)^2} = 0.1801 . $$ {#eq:berg-half}
@fig:berg-levels iki bölge üzerinde $K_\Omega(z, z)$'nin değerlerini gösteriyor. Yuvarda bir seviye kümesi bir küredir ve çekirdek bütün sınırda sonsuza gider. Bidiskte seviye kümelerinin denklemi $(1 - \lvert z \rvert^2)(1 - \lvert w \rvert^2) = c$'dir ve bunlar köşeye yaklaşır.

::: figure fig:berg-levels {fig=n15-berg-levels width=0.95 panels=2}
$\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde $K_\Omega((z, w), (z, w))$'nin, $k = 2, \ldots, 7$ olmak üzere $2^k / \pi^2$ değerleri için seviye kümeleri. Solda: yuvar. Sağda: bidisk.
:::

## Bir elipsoit

::: example ex:berg-ellipsoid ($\lvert z \rvert^2 + \lvert w \rvert^4 < 1$'in çekirdeği)
$E = \{ \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \} \subset \mathbb{C}^2$ olsun. Önce $z$ üzerinden integral alıyor, sonra $t = \lvert w \rvert^4$ koyuyoruz:
$$ \lVert z^a w^b \rVert^2 = \frac{\pi}{a+1} \int_{\Delta} \lvert w \rvert^{2b} (1 - \lvert w \rvert^4)^{a+1} \, d\lambda(w) = \frac{\pi^2}{2(a+1)} \int_0^1 t^{\frac{b-1}{2}} (1 - t)^{a+1} \, dt . $$ {#eq:berg-ellipsoid-norm}
$c = \frac{b+3}{2}$ ve beta integrali (@prop:gz-beta-gamma) ile bu, $\frac{\pi^2 \, a! \, \Gamma(c)}{(b+1) \, \Gamma(a + 1 + c)}$'dir. $a = b = 0$ için hacimdir: $\frac23 \pi^2 = 6.580$. İki $(z, w)$ ve $(z', w')$ noktası için $x = z \overline{z'}$ ve $y = w \overline{w'}$ ile @eq:berg-monomials serisini önce $a$ üzerinden topluyoruz. Binom serisi gereğince $\sum_a \frac{\Gamma(a + 1 + c)}{a! \, \Gamma(c)} x^a = c \, (1 - x)^{-c-1}$'dir. $s = \sqrt{1 - x}$, gerçek kısmı pozitif olan kök ve $q = y / s$ olsun. O zaman şu geçerlidir:
$$ K_E = \frac{1}{2\pi^2 s^5} \sum_{b=0}^\infty (b+1)(b+3) \, q^b = \frac{1}{2\pi^2 s^5} \cdot \frac{3 - q}{(1 - q)^3} = \frac{3 s - y}{2 \pi^2 s^3 (s - y)^3} . $$ {#eq:berg-ellipsoid}
Burada $\lvert q \rvert < 1$'dir, çünkü $\lvert w \rvert^4 \lvert w' \rvert^4 < (1 - \lvert z \rvert^2)(1 - \lvert z' \rvert^2) \le \lvert 1 - x \rvert^2 = \lvert s \rvert^4$'tür.

Köşegen üzerinde $K_E$ merkezde $0.1520$, $\lvert z \rvert^2 = \frac14$, $w = 0$ için $0.3120$ ve $z = 0$, $\lvert w \rvert^2 = \frac14$ için $0.3302$'dir.
:::

## Delikleri olan bölgeler

::: example ex:berg-annulus (Bir dairesel halka)
$0 < r < 1$ ve $A = \{ r < \lvert z \rvert < 1 \}$ olsun. $k \in \mathbb{Z}$ olan bütün $z^k$ kuvvetleri $A^2(A)$'dadır. $k \ne -1$ için $\lVert z^k \rVert^2 = \pi \frac{1 - r^{2k+2}}{k+1}$'dir ve istisna şudur:
$$ \lVert z^{-1} \rVert^2 = 2\pi \int_r^1 \frac{d\varrho}{\varrho} = 2\pi \log \frac1r . $$
$t = z \bar w$ alın ve $k \ge 1$ için $k - 1$ ile $-k - 1$ kuvvetlerini bir araya getirin. Bu, şunu verir:
$$ \pi t \, K_A(z, w) = \frac{1}{2 \log(1/r)} + \sum_{k=1}^\infty \frac{k}{1 - r^{2k}} \Bigl( t^k + \Bigl( \frac{r^2}{t} \Bigr)^{k} \Bigr) . $$ {#eq:berg-annulus}
@fig:berg-annulus $r = 0.1$ için köşegeni gösteriyor. $\lvert z \rvert = 0.8$ için dairesel halkanın ve diskin değerleri $2.575$ ve $2.456$'dır. Deliğin yakınında dairesel halkanın çekirdeği çok daha büyüktür: $\lvert z \rvert = 0.15$'te $23.8$'dir, diskinki ise $0.33$'tür.
:::

::: figure fig:berg-annulus {fig=n15-berg-annulus width=0.75}
$0.1 < \lvert z \rvert < 1$ dairesel halkası (düz çizgi) ve disk (kesikli) için, $\lvert z \rvert$'ye karşı $K(z, z)$ çekirdeği.
:::

Diskin yalnızca merkezini çıkarırsak çekirdek değişmez. $\Delta \setminus \{0\}$ üzerinde holomorf olan ve $\lvert f \rvert^2$'nin integrali sonlu olan bir $f$ fonksiyonunun Laurent serisinde negatif kuvvet yoktur, çünkü $k \ge 1$ için $\int \lvert z \rvert^{-2k} \, d\lambda = \infty$'dur (@exr:berg-punctured).

::: example ex:berg-triangle (Hartogs üçgeni)
$T = \{ (z, w) : \lvert z \rvert < \lvert w \rvert < 1 \}$ olsun. $F(z, w) = (z / w, w)$ dönüşümü, $T$'den $\Delta \times (\Delta \setminus \{0\})$ üzerine biholomorftur ve $\det F' = \frac1w$'dir. @prop:berg-reinhardt ve son açıklama gereğince görüntünün çekirdeği bidiskinkidir. Demek ki @thm:berg-transform şunu verir:
$$ K_T\bigl( (z, w), (z', w') \bigr) = \frac{1}{w \overline{w'}} \cdot \frac{1}{\pi^2 \bigl( 1 - \frac{z \overline{z'}}{w \overline{w'}} \bigr)^2 (1 - w \overline{w'})^2} = \frac{w \overline{w'}}{\pi^2 (w \overline{w'} - z \overline{z'})^2 (1 - w \overline{w'})^2} . $$ {#eq:berg-triangle}
$z = 0$ olan köşegen üzerinde bu, $\frac{1}{\pi^2 \lvert w \rvert^2 (1 - \lvert w \rvert^2)^2}$'dir.
:::

## Sıfırlar

Yuvar, polidisk ve $E$ elipsoidi üzerinde çekirdeğin sıfırı yoktur. @thm:berg-transform gereğince bu özellik biholomorf dönüşümler altında değişmez. Demek ki düzlemdeki basit bağlantılı her $D \ne \mathbb{C}$ bölgesinin çekirdeği sıfırsızdır, çünkü bölge $\Delta$'nın bir kopyasıdır (@thm:rmt-riemann-mapping).

Dairesel halka farklıdır. $r = \frac{1}{10}$ ve $w = -z$ için $t = -\lvert z \rvert^2$ sayısı negatiftir ve @eq:berg-annulus eşitliğinin sağ tarafı gerçektir. $\lvert z \rvert^2 = 0.1$ için $0.050$'dir ve $\lvert z \rvert \to 1$ için $-0.053$'e yaklaşır. Demek ki $K_A(z, -z) = 0$ olan bir $z$ vardır; bu, $\lvert z \rvert = 0.568$ yakınındadır. @exr:berg-annulus-zeros bunu bütün $r \le \frac1{10}$'lar için ispatlar. Çekirdeğin bir sıfırı, $K_z$ ve $K_{-z}$ fonksiyonlarının $A^2(A)$'da ortogonal olduğunu söyler.

::: check chk:berg-examples
1. $K_{B_2}$'yi $(\frac12, 0)$ ve $(0, \frac12)$ nokta çiftinde ve $(\frac12, 0)$ ve $(\frac i2, 0)$ çiftinde hesaplayın.
2. $z^{-1}$, $T$ Hartogs üçgeni üzerinde $w^{-1}$ biçiminde $A^2(T)$'de olduğu hâlde, neden $A^2(\Delta \setminus \{0\})$'da değildir?
3. $B_2$, $\Delta^2$, $E$, $T$ bölgelerinin hangilerinde $K_\Omega(z, z)$ en az bir sınır noktasının yakınında sınırlıdır?
:::
