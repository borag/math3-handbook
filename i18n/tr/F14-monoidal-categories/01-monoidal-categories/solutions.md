---
title: Çözümler
source: content/F14-monoidal-categories/01-monoidal-categories/solutions.md
source_hash: "9e478ee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mnct-opening
1. Beş çarpım $((ab)c)d$, $(a(bc))d$, $(ab)(cd)$, $a((bc)d)$ ve $a(b(cd))$ çarpımlarıdır. Bir adımda $(a(bc))d$ ve $(ab)(cd)$ çarpımlarına ulaşırsınız.
2. $p_6 = 1 \cdot 14 + 1 \cdot 5 + 2 \cdot 2 + 5 \cdot 1 + 14 \cdot 1 = 42$.
3. Kısa yolda $c^2$ çarpanı, uzun yolda $c^3$ çarpanı vardır. Bunlar $c = 0$ ve $c = 1$ için aynıdır. $c = 0$ için $c \alpha$ dönüşümü bir izomorfizma değildir, bu yüzden geriye yalnızca $\alpha$'nın kendisi kalır.
:::

::: answer chk:mnct-examples
1. $I \times I$'nın iki alt kümesi vardır: boş bağıntı $\varnothing$ ve özdeşlik bağıntısı $\{(\ast, \ast)\}$. Bir bileşke, yalnızca her iki bağıntı da özdeşlik ise özdeşliktir, aksi hâlde $\varnothing$'dir.
2. Derecesi $0$ olan parça $V_0 \otimes V_0 \oplus V_1 \otimes V_1$'dir ve boyutu $4 + 1 = 5$'tir. Derecesi $1$ olan parça $V_0 \otimes V_1 \oplus V_1 \otimes V_0$'dır ve boyutu $2 + 2 = 4$'tür.
3. $g \mapsto \chi(g) \psi(g)$ homomorfizması, çünkü $g(v \otimes w) = \chi(g) v \otimes \psi(g) w$.
:::

::: answer chk:mnct-unit
1. Her iki tarafın sağındaki $\alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B)$ bileşkesini sadeleştirdiğimizde.
2. Var olan tek dönüşüm, yani $\ast \mapsto 0$.
3. Üçgenin her iki tarafı da $(v \otimes c) \otimes w$'yu $2c \, v \otimes w$'ya gönderir. $\lambda'(u(c) \otimes v) = cv$ koşulu $2 u(c) = c$ der, dolayısıyla $u(c) = c/2$.
:::

::: answer chk:mnct-scalars
1. Sağ birim kuralı $s \star 1_I = s$ için. $\rho$'nun doğallığı bu kuralı $\rho_I$ ile verir, $\star$ çarpımı ise $\lambda_I$ ile tanımlanır.
2. $a \cdot b = ab$ olsun; $a \star b$ de $a = b$ ise $1$, aksi hâlde $0$ olsun. Her ikisinin de birimi $1$'dir. $(0 \star 0) \cdot (0 \star 1) = 1 \cdot 0 = 0$ olur, ama $(0 \cdot 0) \star (0 \cdot 1) = 0 \star 0 = 1$.
3. Matris halkasının merkezi skaler matrislerin kümesidir, bu yüzden @prop:mnct-center gereğince $\operatorname{End}(I) \cong K$.
:::

::: answer chk:mnct-functors
1. Güçlü değildir, çünkü $m, n \ge 1$ için $4mn \neq 2mn$. $\varphi((v, v') \otimes (w, w')) = (v \otimes w, v' \otimes w')$ ve $\varphi_0(c) = (c, c)$ ile gevşektir. İki bileşenin her birinde @eq:mnct-lax-assoc ve @eq:mnct-lax-unit, birim funktörün denklemleridir.
2. Bir $K \to V$ morfizması dereceleri korur ve $K$'nin derecesi $1$'dir. Dolayısıyla bir nokta, $V_1$'in bir vektörüdür; burada $1$, $G$'nin etkisiz elemanıdır.
3. $K^{(X)}$'in $u = \sum_x u_x e_x$ elemanı ile $K^{(Y)}$'nin $v = \sum_y v_y e_y$ elemanından oluşan bir ikili önce $u \otimes v$'ye, sonra $\sum_{x, y} u_x v_y \, e_{(x, y)}$'ye gider.
:::

::: answer chk:mnct-equivalence
1. Hayır. Serbest vektör uzayı funktörü güçlüdür, sağ eşleniği olan kümelere unutkan funktör ise yalnızca gevşektir. $U(V) \times U(W) \to U(V \otimes W)$ dönüşümü $V = W = K$ için birebir örten değildir, çünkü $(0, 0)$ ile $(0, 1)$'in görüntüsü aynıdır.
2. @thm:adj-adjoint-equivalence gereğince $\eta$ ve $\varepsilon$'u, $G$ bir eşlenik kuazi ters olacak şekilde seçebiliriz. @thm:mnct-equivalence gereğince $G$'nin güçlü bir monoidal yapısı vardır ve bir kuazi ters olarak $G$ bir kategori denkliğidir.
3. Burada $(f \boxtimes 1)(2i + k) = 2 f(i) + k$, dolayısıyla $0, 1, 2, 3$ sırasıyla $2, 3, 0, 1$'e gider.
:::

::: answer chk:mnct-cocycle
1. Denklem $\omega(1, 1, 1) \, \omega(0, 0, 1) \, \omega(0, 1, 1) = \omega(0, 1, 0) \, \omega(1, 1, 1)$, yani $(-1) \cdot 1 \cdot 1 = 1 \cdot (-1)$ denklemidir.
2. O zaman $-1 = 1$ olur, dolayısıyla $\omega$ sabit $1$'dir. Bu, $\beta = 1$ için $\partial \beta$'dır.
3. Denklem $(-1)^3 = (-1)^2$ der. Dolayısıyla bu, yalnızca $K$'nin karakteristiği $2$ ise bir koçevrimdir. Bu, @sec:mnct-opening kısmındaki $-\alpha$ dönüşümüdür.
:::

## Alıştırmalar

::: solution exr:mnct-pentagon-sets
Kısa yol $(((x, y), z), t) \mapsto ((x, y), (z, t)) \mapsto (x, (y, (z, t)))$ yoludur. Uzun yol $(((x, y), z), t) \mapsto ((x, (y, z)), t) \mapsto (x, ((y, z), t)) \mapsto (x, (y, (z, t)))$ yoludur. Üçgen için, önce $\alpha$ sonra $1 \times \lambda$ uygulamak $((x, \ast), y) \mapsto (x, (\ast, y)) \mapsto (x, y)$ verir, $\rho \times 1$ ise $(x, y)$'yi doğrudan verir.
:::

::: solution exr:mnct-rho-unit
$\rho$'nun $\rho_A \colon A \otimes I \to A$ morfizması için doğallığı $\rho_A \circ \rho_{A \otimes I} = \rho_A \circ (\rho_A \otimes 1_I)$ der. $\rho_A$ bir izomorfizma olduğundan onu sadeleştirebiliriz. İkinci denklem $\lambda_A$ ile aynı şekilde elde edilir. Yalnızca $\rho$ ve $\lambda$'nın doğal izomorfizmalar olmasına ihtiyacımız vardır; ne beşgene ne de üçgene ihtiyacımız vardır.
:::

::: solution exr:mnct-end-unit
Kümelerin çarpımı için bir tane $\{\ast\} \to \{\ast\}$ dönüşümü, ayrık birleşim için bir tane $\varnothing \to \varnothing$ dönüşümü vardır. $K$-uzayları için her $K \to K$ doğrusal dönüşümü, $K$'nin bir elemanıyla çarpmadır. Dereceli uzaylar için birim nesne, derecesi $1$ olan $K$'dir ve bütün bu dönüşümler dereceyi korur. Dolayısıyla sayılar $1$, $1$, $q$ ve $q$'dur.
:::

::: solution exr:mnct-power-set
1. @eq:mnct-lax-assoc denkleminin her iki tarafı da $((S, T), U)$'yu $S \times (T \times U)$'ya gönderir, çünkü $(S \times T) \times U$'nun $\alpha$ altındaki görüntüsü bu kümedir. Birim için $(\ast, S) \mapsto \{\ast\} \times S$ olur ve bunun $\lambda$ altındaki görüntüsü $S$'dir. $\rho$ için denklem benzerdir.
2. Güçlü bir funktörde $\varphi_0$, $\{\ast\}$'dan $P(\{\ast\})$'a birebir örten bir dönüşümdür. Ama bu kümenin iki elemanı vardır: $\varnothing$ ve $\{\ast\}$.
3. $S$ ve $T$ boş değilse, $S \times T$'nin izdüşümleri $S$ ve $T$'dir, dolayısıyla sonuç $(S, T)$'dir. Bunlardan biri boşsa $S \times T = \varnothing$ olur ve sonuç $(\varnothing, \varnothing)$'dir.
:::

::: solution exr:mnct-topological-group
1. $H$, $f$'den $f'$'ne bir ilmek homotopisi, $H'$ de $g$'den $g'$'ne bir ilmek homotopisi olsun. $G$'nin çarpımı süreklidir ve $ee = e$'dir. Dolayısıyla $(t, s) \mapsto H(t, s) H'(t, s)$, $t \mapsto f(t) g(t)$'den $t \mapsto f'(t) g'(t)$'ye bir ilmek homotopisidir. Sabit ilmek $c_e$, $f(t) e = f(t) = e f(t)$ eşitliğini sağlar, dolayısıyla $[c_e]$, $\star$ için bir birimdir. İlmeklerin çarpımı için de $\pi_1(G, e)$ grubunun birimidir.
2. $t \mapsto f(t) g(t)$ ve $t \mapsto f'(t) g'(t)$ ilmekleri art arda alındığında şu ilmeği verir:
$$ t \mapsto \begin{cases} f(2t) \, g(2t) & \text{eğer } t \le 1/2 , \\ f'(2t - 1) \, g'(2t - 1) & \text{eğer } t \ge 1/2 . \end{cases} $$
Bu aynı zamanda $f * f'$ ile $g * g'$'nün noktasal çarpımıdır. Dolayısıyla @eq:mnct-two-products sağlanır ve teorem iki çarpımın eşit ve değişmeli olduğunu söyler.
3. Yalnızca çarpımın sürekli olduğunu ve $e$'nin iki yanlı bir birim olduğunu. Birleşme kuralı ve tersler gerekli değildir.
:::

::: solution exr:mnct-invariants
Bir $f \colon V \to W$ morfizması $V^G$'yi $W^G$'ye gönderir, çünkü $g f(v) = f(gv) = f(v)$. Dolayısıyla bir funktörümüz vardır. $v \in V^G$ ve $w \in W^G$ için $g(v \otimes w) = v \otimes w$ olur, dolayısıyla $V^G \otimes W^G \to V \otimes W$ içermesinin görüntüsü $(V \otimes W)^G$'nin içindedir. Bu, $\varphi_{V, W}$'dur. Birebirdir, çünkü $V^G$'nin bir tabanı ile $W^G$'nin bir tabanı $V$ ve $W$'nun tabanlarına genişler. $\varphi_0 \colon K \to K^G = K$ dönüşümü özdeşliktir. Bütün dönüşümler vektör uzaylarının dönüşümlerinin kısıtlamalarıdır, dolayısıyla @eq:mnct-lax-assoc ve @eq:mnct-lax-unit sağlanır.

Boyut $1$ iken $V^G$ uzayı, $\chi = 1$ ise $V$, aksi hâlde $0$'dır. Dolayısıyla $V^G \otimes W^G$'nin boyutu ancak ve ancak $\chi = \psi = 1$ ise $1$'dir, $(V \otimes W)^G$'nin boyutu da ancak ve ancak $\chi \psi = 1$ ise $1$'dir. $\varphi_{V, W}$ dönüşümü, $\chi \psi = 1$ ve $\chi \neq 1$ olan durum dışında bir izomorfizmadır.
:::

::: solution exr:mnct-graded-characters
$\theta$, birim funktörün bir doğal dönüşümü olsun. $K_a$ üzerinde bu, bir $\chi(a) \in K$ skaleridir. Bir $v \in V_a$ vektörü için $K_a \to V$, $1 \mapsto v$ morfizmasını alın. Doğallıktan $\theta_V(v) = \chi(a) v$ olur. Tersine, her $\chi \colon G \to K$ dönüşümü için bu formül bir doğal dönüşüm tanımlar. @eq:mnct-transformation içindeki ilk denklem $\theta_{V \otimes W} = \theta_V \otimes \theta_W$ der. $K_a \otimes K_b$ üzerinde bu, $\chi(ab) = \chi(a) \chi(b)$ demektir ve bu, bütün $V$ ve $W$ için yeterlidir. İkinci denklem $\chi(1) = 1$ der. Dolayısıyla $\chi(a) \chi(a^{-1}) = 1$ olur ve $\chi$, $K^\times$'e bir homomorfizmadır.

$\mathbb{Z}/2$ için $\chi(1)^2 = 1$ gerekir, dolayısıyla $\chi(1) = \pm 1$. Bunlar iki dönüşümdür; $K$'nin karakteristiği $2$ ise bir dönüşümdür.
:::

::: solution exr:mnct-one-object
1. Bir monoidal yapı varsa birim nesne $\ast$'dır ve $\operatorname{End}(\ast) = M$, @cor:mnct-scalars gereğince değişmelidir. Tersine, $M$ değişmeli olsun ve $m \otimes n = mn$ olsun. Yer değiştirme yasası $(m' m)(n' n) = (m' n')(m n)$ der ve bu doğrudur. $\alpha = \lambda = \rho = 1$ ile bütün aksiyomlar sağlanır.
2. $a$, $\alpha$ elemanı olsun. O zaman $1 \otimes a = a = a \otimes 1$, dolayısıyla beşgen $a^3 = a^2$ der. $a$ tersinir olduğundan $a = 1$. Üçgen $\lambda = \rho$ der. Tersinir bir $u$ elemanı için $\lambda = \rho = u$ dönüşümleri doğaldır, çünkü $M$ değişmelidir, ve üçgen sağlanır.
:::

::: solution exr:mnct-equivalence-compose
$F$ ve $F'$, kuazi tersleri $G$ ve $G'$ olan monoidal denklikler olsun. @prop:mnct-compose gereğince $F' \circ F$ güçlü monoidaldir. Kuazi tersi $G \circ G'$ olan bir denkliktir, çünkü $G G' F' F \cong G F \cong 1$ ve $F' F G G' \cong F' G' \cong 1$. Birim funktör bir monoidal denkliktir, dolayısıyla bağıntı yansıyandır. Bağıntı @thm:mnct-equivalence gereğince simetrik, ilk kısım gereğince geçişkendir.
:::

::: solution exr:mnct-identity-endomorphisms
1. @prop:mnct-center gereğince bunlar merkezin elemanlarıdır. Merkez, $\mathbb{Z}$ için $\mathbb{Z}$'dir; $M_n(K)$ için ise skaler matrislerin kümesidir, yani $K$'nin bir kopyasıdır. $K[S_3]$'ün bir $\sum_g x_g g$ elemanı, ancak ve ancak $x_g$ eşlenik sınıfları üzerinde sabit ise merkezdedir. $S_3$ grubunun $3$ sınıfı vardır, dolayısıyla merkezin boyutu $3$'tür.
2. $\theta$ doğal olsun. $\mathbb{Z}/n$'nin bir endomorfizması, bir $c_n \in \mathbb{Z}/n$ ile çarpmadır. $\mathbb{Z}/n \to \mathbb{Z}/m$ bölüm dönüşümü için doğallık, $c_n$ ve $c_m$ üzerindeki koşulu verir. $x \in A$'nın mertebesi $n$ ise $\mathbb{Z}/n \to A$, $1 \mapsto x$ homomorfizması $\theta_A(x) = c_n x$ verir. Dolayısıyla $\theta$'yı aile belirler. Tersine, bir aile verilsin ve $nx = 0$ olan herhangi bir $n$ için $\theta_A(x) = c_n x$ koyalım. Koşul gereğince bu, $n$'ye bağlı değildir. $x, y \in A$ ve $n = \lvert A \rvert$ için $\theta_A(x + y) = \theta_A(x) + \theta_A(y)$ elde ederiz ve $\theta$ homomorfizmalarla değişmelidir.

$m$ tek olmak üzere $n = 2^k m$ için $c_n$, $c_n \equiv 0 \pmod{2^k}$ ve $c_n \equiv 1 \pmod m$ olan sınıf olsun. Bu sınıflar koşulu sağlar. Bir $c$ tam sayısı bu aileyi verseydi, $2$'nin bütün kuvvetlerine bölünürdü, dolayısıyla $c = 0$ olurdu. Ama $c \equiv 1 \pmod 3$. Bu dönüşüm, sonlu bir değişmeli grubun, mertebesi tek olan parçasına izdüşümüdür.
:::

::: solution exr:mnct-normalize
1. @eq:mnct-coboundary formülünü, $\partial \beta(b, c, d) \, \partial \beta(a, bc, d) \, \partial \beta(a, b, c)$ ifadesinde, yani @eq:mnct-cocycle denkleminin sol tarafında yerine koyarız. $\beta(bc, d)$, $\beta(b, c)$ ve $\beta(a, bc)$ çarpanları sadeleşir ve sonuç şudur:
$$ \frac{\beta(c, d) \, \beta(b, cd) \, \beta(a, bcd)}{\beta(abc, d) \, \beta(ab, c) \, \beta(a, b)} . $$
Sağ taraftaki $\partial \beta(a, b, cd) \, \partial \beta(ab, c, d)$ ifadesinde $\beta(ab, cd)$ çarpanı sadeleşir ve sonuç aynıdır.
2. $a = b = c = d = 1$ için @eq:mnct-cocycle denklemi $\omega(1, 1, 1)^3 = \omega(1, 1, 1)^2$ der.
3. $\partial \beta(a, 1, b) = \beta(1, b)/\beta(a, 1)$ olur. $\beta(a, 1) = \omega(a, 1, 1)$ ve $\beta(1, b) = \omega(1, 1, b)^{-1}$ olsun; $a \neq 1$ ve $b \neq 1$ ise $\beta(a, b) = 1$ olsun. $a = b = 1$ için iki kural, madde 2 gereğince aynı değeri verir. $(a, 1, 1, b)$ için denklem $\omega(a, 1, b) = \omega(a, 1, 1) \, \omega(1, 1, b)$ verir. Dolayısıyla $\omega(a, 1, b) \, \partial \beta(a, 1, b) = 1$. Madde 1 gereğince $\omega \cdot \partial \beta$ bir koçevrimdir ve normalleştirilmiştir.
:::

::: solution exr:mnct-z3
1. $\zeta^n = 1$ olduğundan $a$'nın yerine, $n$ modülüne göre aynı sınıftaki herhangi bir sayıyı koyabiliriz. Dolayısıyla @eq:mnct-cocycle denkleminin sol tarafının sağ tarafına bölümü $\zeta^x$'tir; burada
$$ x = b \kappa(c, d) + a \kappa([b + c], d) + a \kappa(b, c) - a \kappa(b, [c + d]) - (a + b) \kappa(c, d) . $$
Önünde $b$ olan terimler sadeleşir. Geriye $a$ ile şu ifadenin çarpımı kalır:
$$ \kappa([b + c], d) + \kappa(b, c) - \kappa(b, [c + d]) - \kappa(c, d) . $$
Bu $0$'dır, çünkü $\kappa([b + c], d) + \kappa(b, c)$ ve $\kappa(b, [c + d]) + \kappa(c, d)$ toplamlarının her ikisi de $(b + c + d - [b + c + d])/n$'ye eşittir. Koçevrim normalleştirilmiştir, çünkü $\kappa(0, c) = 0$.
2. @eq:mnct-coboundary gereğince
$$ N(\partial \beta) = \prod_{j} \frac{\beta(j, 1) \, \beta(1, j + 1)}{\beta(1 + j, 1) \, \beta(1, j)} = 1 , $$
çünkü $j$, $\mathbb{Z}/n$'yi tararken $j + 1$ de $\mathbb{Z}/n$'yi tarar. $N(\omega_\zeta)$ içinde yalnızca $j = n - 1$ olan çarpan $1$'den farklı olabilir ve bu çarpan $\zeta^{\kappa(n - 1, 1)} = \zeta$'dır.
3. @prop:mnct-coboundary gereğince funktör ancak ve ancak $\omega_\xi/\omega_\zeta$ bir kosınır ise vardır. Bu bölüm $\omega_{\xi/\zeta}$'dır. Bu bir kosınır ise madde 2 gereğince $1 = N(\omega_{\xi/\zeta}) = \xi/\zeta$ olur.
:::

::: solution exr:mnct-cyclic-classes
@eq:mnct-cocycle denklemi $(a, b, j, 1)$ için $\omega(b, j, 1) \, \omega(a, b + j, 1) \, \omega(a, b, j) = \omega(a, b, j + 1) \, \omega(a + b, j, 1)$ denklemidir. Bütün $j \in \mathbb{Z}/n$ üzerinden çarparız. $\omega(a, b, j)$'lerin ve $\omega(a, b, j + 1)$'lerin çarpımları sadeleşir ve $F(b) F(a) = F(a + b)$ elde ederiz. Dolayısıyla $F$ bir homomorfizmadır ve $N(\omega) = F(1)$, $N(\omega)^n = 1$ eşitliğini sağlar. $N$ dönüşümü çarpımsaldır ve @exr:mnct-z3 gereğince kosınırlar üzerinde $1$'dir. Dolayısıyla sınıflar üzerinde tanımlıdır. Aynı alıştırma gereğince $n$ birim kökün hepsini değer olarak alır.

Geriye, $N(\omega) = 1$ ise $\omega$'nın bir kosınır olduğunu göstermek kalır. @exr:mnct-normalize gereğince $\omega$'yı normalleştirilmiş alabiliriz. Kosınırlar $N$'yi değiştirmez. $F(1) = 1$ olduğundan bütün $a$ için $F(a) = 1$ olur. $0 \le b < n$ için $\beta(a, b) = \prod_{j = 0}^{b - 1} \omega(a, j, 1)$ olsun. O zaman $\beta(a, b + 1) = \omega(a, b, 1) \, \beta(a, b)$ eşitliği bütün $b \in \mathbb{Z}/n$ için sağlanır; $b = n - 1$ için bu, $F(a) = 1$ eşitliğini kullanır. Ayrıca $\beta(a, 1) = \omega(a, 0, 1) = 1$. Dolayısıyla $\partial \beta(a, b, 1) = \beta(a, b + 1)/\beta(a, b) = \omega(a, b, 1)$. $\omega' = \omega/\partial \beta$ koçevrimi bütün $a$ ve $b$ için $\omega'(a, b, 1) = 1$ eşitliğini sağlar. $(a, b, c, 1)$ için denklem şimdi $\omega'(a, b, c) = \omega'(a, b, c + 1)$ der. Dolayısıyla $\omega'(a, b, c) = \omega'(a, b, 1) = 1$ ve $\omega = \partial \beta$.
:::

::: solution exr:mnct-compute-z4
1. `Pentagon(Cyclic(4), Carry(4, k), 4)` her $k$ için true döndürür ve `Invariant(4, Carry(4, k), 4)` $k$'dir. @exr:mnct-z3 gereğince dört koçevrim dört farklı sınıftadır.
2. Tam $11$ denklem bozulur. @eq:mnct-cocycle denkleminin beş çarpanından her biri $4$ dörtlü için $\omega(1, 1, 1)$'dir, bu da $20$ durum verir. $(0, 1, 1, 1)$, $(1, 0, 1, 1)$, $(1, 1, 0, 1)$ ve $(1, 1, 1, 0)$ için değiştirilen değer her iki taraftadır ve sadeleşir. Bu, $8$ durumu eksiltir. $(1, 1, 1, 1)$ için bu değer sol tarafta iki kez bulunur ve o taraf $i^2 = -1$ çarpanıyla değişir. Öbür $10$ dörtlüde bu değer bir kez bulunur.
:::

::: solution exr:mnct-lean-units
İspat, @thm:mnct-kelly ispatının son kısmını izler. `h1` adımı $\lambda_{I \otimes I} = 1_I \otimes \lambda_I$, `h2` adımı $\lambda_I \otimes 1_I = \rho_I \otimes 1_I$ eşitliğidir. `leftUnitor_tensor_hom` lemması @eq:mnct-kelly-left eşitliğidir, `whiskerRight_iff` ise birimin sadeleştirilmesidir.

```lean
import Mathlib.CategoryTheory.Monoidal.Category
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] :
    (λ_ (𝟙_ C)).hom = (ρ_ (𝟙_ C)).hom := by
  have h1 : (λ_ (𝟙_ C ⊗ 𝟙_ C)).hom = 𝟙_ C ◁ (λ_ (𝟙_ C)).hom :=
    ((cancel_mono _).1 (leftUnitor_naturality (λ_ (𝟙_ C)).hom)).symm
  have h2 : (λ_ (𝟙_ C)).hom ▷ 𝟙_ C = (ρ_ (𝟙_ C)).hom ▷ 𝟙_ C := by
    rw [← MonoidalCategory.triangle, ← h1, leftUnitor_tensor_hom, Iso.hom_inv_id_assoc]
  exact (whiskerRight_iff _ _).1 h2
```
:::
