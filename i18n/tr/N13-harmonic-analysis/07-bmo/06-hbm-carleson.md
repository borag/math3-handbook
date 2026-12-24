---
title: "Carleson ölçüleri"
source: content/N13-harmonic-analysis/07-bmo/06-hbm-carleson.md
source_hash: "907f77c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u$, $f \in L^p(\mathbb{R}^n)$'nin $\{(y, t) : y \in \mathbb{R}^n, \ t > 0\}$ yarı uzayına Poisson genişlemesi olsun. Yarı uzay üzerindeki hangi $\mu$ ölçüleri için $\int |u|^p \, d\mu \le C \lVert f \rVert_p^p$'dir? $B$, $r$ yarıçaplı bir yuvar olmak üzere $f = 1_B$ için $u$ fonksiyonu, $B_t(y)$ gölgesi $B$'nin içinde olan $(y, t)$ noktalarında küçük değildir. Demek ki $\mu$'nün bu kümedeki değeri en çok $|B|$'nin bir sabit katı olmalıdır. Carleson teoremi gereğince bu koşul aynı zamanda yeterlidir.

Bir $O \subseteq \mathbb{R}^n$ açık kümesi için $O$ üzerindeki *çadır* $\mathcal{T}(O) = \{ (y, t) : t > 0, \ B_t(y) \subseteq O \}$'dur. Bir yuvar için bu bir konidir: $\mathcal{T}(B_r(x)) = \{ (y, t) : t > 0, \ |y - x| + t \le r \}$. @fig:hbm-tent solda $n = 1$ durumunu gösteriyor.

::: definition def:hbm-carleson-measure (Carleson ölçüsü) {lean="none: Mathlib has no Carleson measures"}
Yarı uzay üzerindeki bir $\mu$ Borel ölçüsü şunu sağlıyorsa $\mu$'ye, $A$ sabitiyle, bir **Carleson ölçüsü** (Carleson measure) denir:
$$ \mu(\mathcal{T}(B)) \le A \, |B| \qquad \text{şu yuvarların hepsi için: } B \subset \mathbb{R}^n . $$ {#eq:hbm-carleson-measure}
:::

$\{t = t_0\}$ düzlemi üzerindeki Lebesgue ölçüsü $A = 1$ ile bir Carleson ölçüsüdür. $n = 1$ için $\{(0, t) : t > 0\}$ düşey doğrusu üzerindeki uzunluk da öyledir, çünkü $(x - r, x + r)$ üzerindeki çadır onun en çok $r$ uzunluğundaki bir parçasını içerir. Ama $\frac1t \, dy \, dt$ öyle değildir, çünkü her çadır üzerindeki integrali $t = 0$'da ıraksar.

::: figure fig:hbm-tent {fig=n13-hbm-tent width=0.95}
Solda: bir $B$ aralığı ve üzerindeki çadır. Çadırın bir $(y, t)$ noktasının $(y - t, y + t)$ gölgesi $B$'nin içindedir. Sağda: @thm:hbm-carleson teoreminin ispatı. Küçük çadırlar seçilen aralıkların üzerinde durur ve uzunluğu dört katı olan aralıkların üzerindeki çadırlar $|F| > \alpha$ olan kümeyi örter.
:::

Yarı uzay üzerindeki bir $F$ fonksiyonu için $NF(x) = \sup_{|y - x| < t} |F(y, t)|$, tepesi $x$ olan koni üzerindeki supremum olsun. $\{NF > \alpha\}$ kümesi, $|F(y, t)| > \alpha$ olan $B_t(y)$ yuvarlarının birleşimidir, dolayısıyla açıktır.

::: theorem thm:hbm-carleson (Carleson gömme teoremi) {lean="none: new; Mathlib has no Carleson measures"}
$\mu$, yarı uzay üzerinde bir Borel ölçüsü olsun.

1. $\mu$, $A$ sabitiyle bir Carleson ölçüsü olsun. Her $F$ Borel fonksiyonu, bütün $\alpha > 0$ ve bütün $0 < p < \infty$ için
$$ \mu\{ |F| > \alpha \} \le 4^n A \, |\{ NF > \alpha \}| , \qquad \int |F|^p \, d\mu \le 4^n A \int_{\mathbb{R}^n} (NF)^p \, dx . $$ {#eq:hbm-carleson-general}
2. $\mu$, $A$ sabitiyle bir Carleson ölçüsü ve $1 < p < \infty$ olsun. Yalnızca $n$ ve $p$'ye bağlı öyle bir $C$ vardır ki her $f \in L^p(\mathbb{R}^n)$'nin $u$ Poisson genişlemesi şunu sağlar:
$$ \int |u|^p \, d\mu \le C A \, \lVert f \rVert_p^p . $$ {#eq:hbm-carleson}
3. $1 < p < \infty$ ise ve bütün $f \in L^p(\mathbb{R}^n)$'ler için $\int |u|^p \, d\mu \le A' \lVert f \rVert_p^p$ ise $\mu$, $A' c_0^{-p}$ sabitiyle bir Carleson ölçüsüdür; burada $c_0 = \int_{|z| < 1} P_1(z) \, dz$'dir.
:::

Fikir, çadırlar için bir örtü lemmasıdır. $|F(y, t)| > \alpha$ olan noktaları, toplam ölçüsünü bildiğimiz yuvarların üzerindeki çadırlarla örteriz.

::: proof
*Madde 1.* $E = \{|F| > \alpha\}$ ve $O = \{NF > \alpha\}$ olsun. $|O| < \infty$ olduğunu varsayabiliriz. $(y, t) \in E$ için $B_t(y) \subseteq O$'dur, dolayısıyla $t$, $E$ üzerinde sınırlıdır. $R_1$ bu $t$'lerin supremumu olsun ve $t_1 \ge \frac23 R_1$ olan bir $(y_1, t_1) \in E$ seçin. $B_t(y)$'si $B_{t_1}(y_1)$ ile kesişen bütün $(y, t)$ noktalarını $E$'den çıkarın. Kalanda aynı biçimde $(y_2, t_2)$'yi seçin ve nokta kaldığı sürece böyle devam edin.

$B_k = B_{t_k}(y_k)$ yuvarları ayrıktır ve $O$'nun içindedir. Demek ki $\sum_k |B_k| \le |O| < \infty$'dur ve yuvarlar sonsuz çoklukta ise $t_k \to 0$'dır. Buradan her $(y, t) \in E$ bir $k$ adımında çıkarılır, çünkü $(y, t)$ kaldığı sürece $t_k \ge \frac23 t$'dir. Bu adımda $t \le \frac32 t_k$'dir ve $B_t(y)$, $B_k$ ile kesişir. Demek ki $|y - y_k| + t < (t + t_k) + t \le 4 t_k$'dir ve $(y, t)$, $B_{4 t_k}(y_k)$ üzerindeki çadırın içindedir. Bu yüzden $\mu(E) \le \sum_k A \, 4^n |B_k| \le 4^n A \, |O|$'dur. İkinci eşitsizlik, @eq:hmx-layer-cake gereğince, birincisinin $p \alpha^{p-1} d\alpha$'ya göre integralidir. Yarı uzay çadırların sayılabilir bir birleşimidir, dolayısıyla $\mu$, $\sigma$-sonludur.

*Madde 2.* $\beta = 1$ ile @eq:hmx-cone-maximal gereğince $Nu \le 2^{n+1} Mf$'dir. Şimdi 1. maddeyi ve @prop:ldiff-maximal-lp önermesini kullanın.

*Madde 3.* $B$ bir yuvar ve $f = 1_B$ olsun. $(y, t) \in \mathcal{T}(B)$ için $u(y, t) \ge \int_{B_t(y)} P_t(y - z) \, dz = c_0$'dır. Demek ki $c_0^p \, \mu(\mathcal{T}(B)) \le A' \, |B|$'dir.
:::

## Poisson genişlemesinin gradyanı

BMO fonksiyonları Carleson ölçüleri verir. $b \in \mathrm{BMO}(\mathbb{R}^n)$ olsun. $\delta = 1$ ile @eq:hbm-growth gereğince $u(x, t) = \int P_t(x - z) \, b(z) \, dz$ integrali yakınsar. Poisson çekirdeği için
$$ |\nabla P_t(w)| \le C \, (|w| + t)^{-n-1} , \qquad \nabla = (\partial_{w_1}, \dots, \partial_{w_n}, \partial_t) , $$ {#eq:hbm-poisson-gradient}
çünkü $t \, (t^2 + |w|^2)^{-(n+1)/2}$'nin her türevi en çok $(n + 2) (t^2 + |w|^2)^{-(n+1)/2}$'dir. Demek ki integral işaretinin altında türev alabiliriz ve $b$'ye bir sabit eklersek $\nabla u$ değişmez.

$f \in L^2$ için $n + 1$ türevin hepsini içeren kare fonksiyonuna ihtiyacımız vardır. @eq:hlp-g-l2 içinde yalnızca $\partial_t$ vardı. $\partial_{x_i} u(\cdot, t)$'nin dönüşümü $2 \pi i \xi_i e^{-2\pi t|\xi|} \hat f(\xi)$'dir. Demek ki $x$'e göre türevlerin birlikte $L^2$'deki normu $\partial_t u(\cdot, t)$'ninkiyle aynıdır ve
$$ \int_0^\infty \! \int_{\mathbb{R}^n} |\nabla u|^2 \, t \, dx \, dt = \int |\hat f(\xi)|^2 \int_0^\infty 8 \pi^2 |\xi|^2 e^{-4 \pi t |\xi|} \, t \, dt \, d\xi = \frac12 \lVert f \rVert_2^2 . $$ {#eq:hbm-full-gradient}

::: theorem thm:hbm-bmo-carleson (BMO ve Carleson ölçüleri) {lean="none: new; Mathlib has neither BMO nor Carleson measures"}
$b \in \mathrm{BMO}(\mathbb{R}^n)$ olsun ve $u$ onun Poisson genişlemesi olsun. O zaman $|\nabla u(x, t)|^2 \, t \, dx \, dt$, $C \lVert b \rVert_{\mathrm{BMO}}^2$ sabitiyle bir Carleson ölçüsüdür; burada $C$ yalnızca $n$'ye bağlıdır.
:::

::: proof
$B = B_r(x_0)$ olsun ve $Q$, merkezi $x_0$ ve kenarı $4r$ olan küp olsun. $f_1 = (b - b_Q) 1_Q$ ve $f_2 = (b - b_Q) 1_{\mathbb{R}^n \setminus Q}$ ile $b = b_Q + f_1 + f_2$ yazın ve $f_1$ ile $f_2$'nin Poisson genişlemeleri $u_1$ ile $u_2$ olsun. O zaman $\nabla u = \nabla u_1 + \nabla u_2$'dir.

*Yakın parça.* @eq:hbm-full-gradient ve $p = 2$ ile @cor:hbm-lp-norms gereğince
$$ \int_{\mathcal{T}(B)} |\nabla u_1|^2 \, t \, dx \, dt \le \frac12 \int_Q |b - b_Q|^2 \, dx \le C |Q| \, \lVert b \rVert_{\mathrm{BMO}}^2 = C' |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 . $$

*Uzak parça.* $(x, t) \in \mathcal{T}(B)$ ve $z \notin Q$ olsun. O zaman $|x - x_0| \le r$ ve $|z - x_0| \ge 2r$'dir, dolayısıyla $|x - z| \ge \frac12 |z - x_0|$'dır. @eq:hbm-poisson-gradient ve $\delta = 1$ ile @lem:hbm-tail gereğince
$$ |\nabla u_2(x, t)| \le C \int_{\mathbb{R}^n \setminus Q} \frac{|b(z) - b_Q|}{|z - x_0|^{n+1}} \, dz \le \frac{C'}{r} \, \lVert b \rVert_{\mathrm{BMO}} . $$
Çadır $B \times (0, r]$'nin içindedir ve $\int_0^r t \, dt = \frac12 r^2$'dir. Demek ki $|\nabla u_2|^2 t$'nin çadır üzerindeki integrali en çok $C |B| \, \lVert b \rVert_{\mathrm{BMO}}^2$'dir. Şimdi $|\nabla u|^2 \le 2 |\nabla u_1|^2 + 2 |\nabla u_2|^2$'yi kullanın.
:::

Karşıtı da doğrudur. $f(x) (1 + |x|)^{-n-1}$ integrallenebilirse, $u$, $f$'nin Poisson genişlemesiyse ve $|\nabla u|^2 \, t \, dx \, dt$ bir Carleson ölçüsüyse $f \in \mathrm{BMO}$'dur [@stein1993, Bölüm IV].

$n = 1$ ve $b = \operatorname{sgn}$ için $u(x, t) = \frac2\pi \arctan \frac xt$ ve $|\nabla u|^2 = \frac{4}{\pi^2 (x^2 + t^2)}$'dir. Kutupsal koordinatlarda, $|\nabla u|^2 \, t$'nin $(-r, r)$ üzerindeki çadır üzerinden integralinin $\frac{2r}{\pi}$ olduğu bulunur. $t$ çarpanı olmadan bu integral sonsuzdur.

::: check chk:hbm-carleson
1. $t^a \, dy \, dt$ hangi gerçek $a$'lar için bir Carleson ölçüsüdür?
2. @thm:hbm-carleson teoreminin 1. maddesinin ispatı $|O|$'nun sonlu olmasını nerede kullanır?
3. $f \in L^2(\mathbb{R}^n)$ olsun. $|\nabla u|^2 \, t \, dx \, dt$ her zaman bir Carleson ölçüsü müdür?
:::
