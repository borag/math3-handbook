---
title: "Çözümler"
source: content/N11-elliptic-equations/12-elliptic-systems/solutions.md
source_hash: "fe360019"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:esy-opening
1. $-\mu \, \Delta u^1 - (\lambda + \mu) \, \partial_1 (\partial_1 u^1 + \partial_2 u^2) = f^1$ ve $-\mu \, \Delta u^2 - (\lambda + \mu) \, \partial_2 (\partial_1 u^1 + \partial_2 u^2) = f^2$.
2. Öteleme için ikisi de $0$'dır. $u = \varepsilon x$ için $e(u) = \varepsilon I$ ve $\sigma(u) = (3\lambda + 2\mu) \, \varepsilon I$'dır; bu, bütün yönlerde aynı olan bir basınç ya da çekmedir.
3. $-\Delta u^1 = f^1 - \operatorname{div} F^1$ ve $-\Delta u^2 = f^2 - \operatorname{div} F^2$. İkisi birbirine bağlı değildir.
:::

::: answer chk:esy-ellipticity
1. $|t| < 4$ için. $p \otimes q$ üzerinde ikinci terim $t \, p^1 q_1 p^2 q_2$'dir ve $|p^1 p^2| \le \frac12 |p|^2$, $|q_1 q_2| \le \frac12 |q|^2$'dir. Legendre koşulu $|t| < 2$ gerektirir. Determinantla, Legendre-Hadamard koşulu bütün $t$'ler için sağlanır.
2. $\sum_k |\nabla (\zeta_k u)|^2$'deki karışık terimler, $\sum_k \zeta_k^2$'nin gradyanının yarısı olan $\sum_k \zeta_k \nabla \zeta_k$'yı içerir. Bu $0$'dır.
3. Hayır. $u = (x_1, -x_2)$ ve $t = 3$ için form her noktada $2 - 3 = -1$'dir. Sınır değerleri vazgeçilmezdir.
:::

::: answer chk:esy-elasticity
1. $\nabla u = D^2 \psi$ simetriktir, dolayısıyla $e(u) = \nabla u$'dur. Özdeşlik, $\int |D^2 \psi|^2 \, dx$'in $\frac12 \int |D^2 \psi|^2 \, dx + \frac12 \int (\Delta \psi)^2 \, dx$'e eşit olduğunu söyler. Oran $1$'dir.
2. Sınır değerleri sıfır değildir.
3. $\lambda = \mu$ için $\nu = \frac14$ ve $E = \frac52 \mu$'dür. $\lambda = 0$ için $\nu = 0$ ve $E = 2\mu$ elde ederiz: çubuk incelmez.
:::

::: answer chk:esy-linear
1. \(a) durumunda hiçbir yerde, çünkü @eq:esy-legendre her noktada geçerlidir. (b) durumunda $\int A G : G \, dx$'in alt sınırı için: @eq:esy-garding-constant yalnızca $H_0^1$'deki fonksiyonlar için geçerlidir ve $G$, $\zeta w$'nin gradyanıdır.
2. @thm:esc-global global kestirimi, $\sup |u|$'nun sağ tarafta bulunmadığı, $c \ge 0$ için olan biçimiyle. @prop:emx-bound önermesini kullanır. Sistemler için, teklik bilinmedikçe, sağ tarafta $u$'nun bir normu kalır.
3. Sabit bir matrisin diverjansı $0$'dır. Zayıf biçimde, $\varphi \in H_0^1(B_R; \mathbb{R}^N)$ için $\int M : \nabla \varphi \, dx = 0$'dır.
4. $n$ yerine $n - 2\delta$ verir. Bu, Adım 2'de $\nabla u$'nun sınırlı olduğunu göstermeye yeter ve o zaman Adım 3'te üs $n$'dir.
:::

::: answer chk:esy-counterexample
1. $1.1362 \cdot 1.8638 = 2.1176$ ve $2.1176 \cdot 17 = 36.0 = 3^2 \cdot 2^2$.
2. Gradyanının büyüklüğü $r^{-(n - \gamma)}$'dır ve $2(n - \gamma) > n$'dir. Demek ki enerji sonsuzdur ve bu fonksiyon @eq:esy-dg-energy sınıfında değildir.
3. Hayır. $\omega$ yönündeki ışın üzerinde $B$ matrisi sabittir ve $\omega$'ya bağlıdır.
4. $p \gamma < 3$ için, yani $p < 2.64$ için. @lem:esy-meyers gereğince sistemler için de geçerli olan Meyers teoremi bir $p > 2$ verir. Burada her $p$'yi veremeyeceğini görüyoruz.
:::

::: answer chk:esy-giusti-miranda
1. $|\nabla u|^2 = \frac{1}{r^2} |I - \omega \otimes \omega|^2 = \frac{n-1}{r^2}$. $\int_0^1 r^{n-3} \, dr$ integrali $n \ge 3$ için sonludur.
2. $p = 1$ ve $q = \frac{2}{n-2}$: iki taraf da $2$'dir.
3. $\frac{|z \otimes z|}{1 + |z|^2} \le 1$ olduğundan $|B(z)| \le \sqrt n + \frac{4}{n-2}$'dir. Demek ki $a_1 = 1 + \big( \sqrt n + \frac{4}{n-2} \big)^2$'dir.
:::

::: answer chk:esy-partial
1. Uzunluğu pozitif olan bir eğri için $\mathcal{H}^1(S) > 0$'dır, dolayısıyla $S$ kümesi olamaz. Boyutu $\frac12$ olan bir Cantor kümesi için $\mathcal{H}^1(S) = 0$'dır. Teorem onu dışlamaz.
2. $E(0, r) = r^{2-n} \, \omega_n r^n \, |M|^2 = \omega_n |M|^2 r^2$.
3. $\int \chi(g)^2 |\nabla u|^2 \, dx$ için Hölder eşitsizliğinde. $p = 2$ için $\chi(g)$'nin supremumuna ihtiyacımız olurdu ve bu küçük değildir.
4. Katsayılar $m$ ortalamasında dondurulur ve $m$ için bir sınırımız yoktur. Bütün $z$'ler için bir tek modülle $\varepsilon$ ve $R_0$ sayıları $m$'ye bağlı olmaz.
:::

::: answer chk:esy-plane
1. $|u| = r^{1 - \gamma} = r^{0.4472}$'dir, dolayısıyla üs $0.4472$'dir. Burada $p < \frac2\gamma = 3.62$ için $\nabla u \in L^p$'dir ve $p \to \frac2\gamma$ için $1 - \frac2p$, $1 - \gamma$'ya yakınsar.
2. $\Delta u = \Delta v \, (-\sin v, \cos v) - |\nabla v|^2 \, u$ ve $|\nabla u|^2 = |\nabla v|^2$'dir. Demek ki $-\Delta u = |\nabla u|^2 u$ ancak ve ancak $\Delta v = 0$ ise geçerlidir.
3. $r^{2 - 2\gamma}$'nın bir katıdır, dolayısıyla azalır. Formül, $|u| = 1$ ile $\int |\nabla u|^2 \, dx$'i en küçük yapanlar için geçerlidir. De Giorgi'nin alanı başka bir enerjiyi en küçük yapar ve bu enerjinin katsayıları $x$'e bağlıdır.
:::

::: answer chk:esy-computing
1. $u$'nun türevleri $0$'ın yakınında büyür: her biri bir $\frac{1}{|x|}$ çarpanı getirir. $h = 10^{-3} |x|$ ile bağıl hata bütün $x$'ler için aynıdır ve kuralın noktaları $0$'dan uzak kalır.
2. $n = 3$ için $4 (3 - 2p)^2 - p (3 - p)$'nin $p$'ye göre türevi $-16 (3 - 2p) - (3 - 2p) = -17 \, (3 - 2p)$'dir. $\gamma$'da bu, $-17 \cdot 0.7276 = -12.37$'dir. Tabloda $\frac{0.2542 + 0.2406}{0.04} = 12.37$ vardır.
3. Çarpan $2^{2\gamma - 2} = 2^{0.2724} = 1.208$'dir ve $1.208 \cdot 61.43 = 74.2$'dir.
:::

## Alıştırmaların çözümleri

::: solution exr:esy-count
*Madde 1.* $3^4 = 81$. *Madde 2.* Boyutu $9$ olan bir uzayın simetrik bir dönüşümünün $\frac{9 \cdot 10}{2} = 45$ serbest elemanı vardır. *Madde 3.* Simetrik matrislerin boyutu $6$'dır, dolayısıyla $\frac{6 \cdot 7}{2} = 21$ sayı vardır. Hiçbir yön yeğlenmiyorsa iki tane kalır: $\lambda$ ve $\mu$.
:::

::: solution exr:esy-rotation-part
*Madde 1.* $u = (w_2 x_3 - w_3 x_2, \ w_3 x_1 - w_1 x_3, \ w_1 x_2 - w_2 x_1)$'den şunu elde ederiz:
$$ \nabla u = \begin{pmatrix} 0 & -w_3 & w_2 \\ w_3 & 0 & -w_1 \\ -w_2 & w_1 & 0 \end{pmatrix} . $$
Bu matris antisimetriktir. Demek ki $e(u) = 0$, $\operatorname{div} u = 0$ ve $\sigma(u) = 0$'dır.

*Madde 2.* $\nabla u = R - I$ ve $e(u) = (\cos\theta - 1) I$'dır. $\theta = 0.01$ için bu $-0.00005 \, I$, $\theta = \frac\pi2$ için $-I$'dır. Gerçek bir dönme hiçbir uzunluğu değiştirmez, dolayısıyla gerinim $0$ olmalıdır. Hata $\theta$'ya göre ikinci mertebedendir. @eq:esy-strain küçük gradyanlar için yapılmıştır.
:::

::: solution exr:esy-rank-one
*Madde 1.* $\det(p \otimes q) = p^1 q_1 \, p^2 q_2 - p^1 q_2 \, p^2 q_1 = 0$.

*Madde 2.* Determinant $0$ ise satırlar doğrusal bağımlıdır. Demek ki ikisi de, $p^1$ ve $p^2$ çarpanlarıyla, tek bir $q$ vektörünün katlarıdır.

*Madde 3.* Form, tam olarak determinantı $0$ olan matrisler için $t$'ye bağlı değildir ve bunlar $p \otimes q$ matrisleridir. Orada değeri $|p|^2 |q|^2$'dir. Demek ki Legendre-Hadamard koşulu $t$'yi göremez.
:::

::: solution exr:esy-hedgehog-power
@chk:esy-giusti-miranda sorusundaki gibi, alanı $n \omega_n s^{n-1}$ olan $s$ yarıçaplı küre üzerinde $|\nabla u|^2 = \frac{n-1}{s^2}$'dir. Demek ki
$$ \int_{B_r} |\nabla u|^2 \, dx = (n - 1) \, n \omega_n \int_0^r s^{n-3} \, ds = \frac{(n-1) n \omega_n}{n - 2} \, r^{n-2} , \qquad E(0, r) = \frac{(n-1) n \omega_n}{n - 2} . $$
$n = 3$ için bu $2 \cdot 3 \cdot \frac{4\pi}{3} \, r = 8\pi r$'dir. $n = 4$ için $\frac{3 \cdot 4}{2} \cdot \frac{\pi^2}{2} \, r^2 = 3\pi^2 r^2$'dir.
:::

::: solution exr:esy-separate-proof
*Madde 1.* $\pm 2 \det \xi = \pm 2 (\xi_1^1 \xi_2^2 - \xi_2^1 \xi_1^2) \le |\xi|^2$'dir, çünkü fark şudur:
$$ |\xi|^2 \mp 2 \det \xi = (\xi_1^1 \mp \xi_2^2)^2 + (\xi_2^1 \pm \xi_1^2)^2 \ge 0 . $$
Üstteki işaretle eşitlik $\xi_1^1 = \xi_2^2$, $\xi_2^1 = -\xi_1^2$ için, yani dönmelerin katları için geçerlidir. Alttaki işaretle yansımaların katlarını elde ederiz.

*Madde 2.* 1\. madde gereğince $|\xi| = 1$ için $|\xi|^2 + t \det \xi$'nin en küçük değeri $1 - \frac{|t|}{2}$'dir ve bu değer alınır. Bu, birinci iddiadır. $p \otimes q$ üzerinde form, @exr:esy-rank-one gereğince $|p \otimes q|^2 = |p|^2 |q|^2$'dir ve bu, ikinci iddiadır. Üçüncüsü için $u \in C_c^\infty(U; \mathbb{R}^2)$ olsun. O zaman
$$ \det \nabla u = \partial_1 u^1 \, \partial_2 u^2 - \partial_2 u^1 \, \partial_1 u^2 = \partial_1 (u^1 \, \partial_2 u^2) - \partial_2 (u^1 \, \partial_1 u^2) , $$
ve kompakt destekli bir fonksiyonun bir türevinin integrali $0$'dır. $|\det \xi - \det \eta| \le |\xi - \eta| (|\xi| + |\eta|)$ olduğundan iki taraf da $H^1$'de süreklidir. Demek ki iddia $H_0^1(U; \mathbb{R}^2)$'de geçerlidir.
:::

::: solution exr:esy-rigid
*Madde 1.* $\nabla u = W$ ve $W + W^T = 0$.

*Madde 2.* Sağ taraf $\frac12 (\partial_i \partial_j u^k + \partial_i \partial_k u^j) + \frac12 (\partial_j \partial_i u^k + \partial_j \partial_k u^i) - \frac12 (\partial_k \partial_i u^j + \partial_k \partial_j u^i)$'dir. Dört terim birbirini götürür.

*Madde 3.* Bir $B \Subset U$ yuvarı üzerinde $u_\delta$, $u$'nun bir yumuşatması olsun. O zaman $e(u_\delta) = 0$'dır ve 2. madde gereğince $u_\delta$'nın bütün ikinci türevleri $B$ üzerinde $0$'dır. Demek ki $\nabla u_\delta$, $B$ üzerinde sabittir ve $\delta \to 0$ için $\nabla u$ da öyledir. Buradan her $\partial_i u^k$'nin $U$'daki zayıf gradyanının $0$ olduğu çıkar. @prop:esb-constant gereğince $\nabla u = W$, $U$'da sabittir. $e(u) = 0$'dan $W$ matrisi antisimetriktir ve $u - Wx$'in gradyanı $0$'dır, dolayısıyla bir $b$ sabitidir.

*Madde 4.* $n + \frac{n(n-1)}{2} = \frac{n(n+1)}{2}$. Bu, düzlemde $3$, uzayda $6$'dır.
:::

::: solution exr:esy-korn-sharp
*Madde 1.* $\psi \in C_c^\infty(U)$, $0$ olmayan bir fonksiyon olsun. $w = (\partial_2 \psi, -\partial_1 \psi, 0, \dots, 0)$ alanı için $\operatorname{div} w = 0$'dır. Bu alan $0$ değildir: yoksa $\psi$, $x_1$'e bağlı olmazdı, oysa desteği kompakttır.

*Madde 2.* @eq:esy-korn-identity gereğince oran en çok $2$'dir ve $|\operatorname{sym} \xi| \le |\xi|$ olduğundan en az $1$'dir. $w$'yi 1. maddedeki gibi, desteği küçük bir yuvarda olacak biçimde alın ve başka bir yuvarda $\chi \in C_c^\infty$, $\chi \ne 0$ ile $v = \nabla \chi$ alın. $0 \le s \le 1$ için $u_s = (1 - s) v + s w$ alanları $0$ değildir. Oran $s$'ye göre süreklidir. @chk:esy-elasticity gereğince $s = 0$ için $1$, $s = 1$ için $2$'dir.
:::

::: solution exr:esy-triangular
*Madde 1.* $N = 1$ ile @cor:esy-existence gereğince birinci denklemin yalnız bir $u^1 \in H_0^1(U)$ çözümü vardır. O zaman $F = -c \nabla u^1$, $L^2$'dedir ve $-\operatorname{div}(b \nabla u^2) = f^2 - \operatorname{div} F$'nin yalnız bir $u^2$ çözümü vardır.

*Madde 2.* $c_1$, $|c|$'nin $c_1 \ge a_0$ olan bir sınırı olsun ve $w = \frac1K u^2$ olsun. İkinci denklemi $K$'ye bölün. Yeni sistemin formu şudur:
$$ a \xi^1 \cdot \xi^1 + b \xi^2 \cdot \xi^2 + \tfrac1K c \xi^1 \cdot \xi^2 \ge a_0 |\xi|^2 - \frac{c_1}{K} |\xi^1| |\xi^2| \ge \Big( a_0 - \frac{c_1}{2K} \Big) |\xi|^2 . $$
$K = \frac{c_1}{a_0}$, $\frac{a_0}{2}$ sabitini verir. Demek ki koşul, bilinmeyenleri ölçtüğümüz birimlere bağlıdır.

*Madde 3.* $u^1$ için bu, @thm:edg-holder teoremidir. $a$ Hölder sürekliyse, küçük yuvarlarda kullanılan @thm:esc-divergence gereğince $\nabla u^1$ kompakt alt kümeler üzerinde sınırlıdır. Demek ki her $B \Subset U$ yuvarı üzerinde $F = -c \nabla u^1 \in L^\infty(B)$'dir ve @thm:edg-holder, $B$'de $-\operatorname{div}(b \nabla u^2) = -\operatorname{div} F$'ye uygulanır.
:::

::: solution exr:esy-density-curve
*Madde 1.* $x \ne 0$ için $g$ fonksiyonu $x$'in yakınında sınırlıdır ve integral en çok $C r^n$'dir. Demek ki bütün $s < n$ için $x \notin S$'dir. $0$'da $r^{-s} \int_{B_r} g \, dy = \frac{n \omega_n}{n - a} \, r^{n - a - s}$'dir. Demek ki $n - a \le s < n$ için $S = \{0\}$'dır ve daha küçük $s$ için $S$ boştur. Burada $s > 0$'dır, dolayısıyla, lemmanın söylediği gibi, $\mathcal{H}^s(\{0\}) = 0$'dır.

*Madde 2.* Doğru parçasının dışındaki noktalar, 1. maddedeki gibi, $S$'de değildir. Parçanın bir $x$ noktasında yuvar, kenarı $\sqrt2 \, r$ olan bir kareyi içerir ve kenarı $2r$ olan bir karenin içindedir. Demek ki $\int_{B_r(x)} g \, dy$, $r \int_0^r t^{-a} \, dt = \frac{r^{2-a}}{1 - a}$ sayısının iki ayrı sabitle çarpımları arasındadır. Buradan $2 - a \le s < 2$ için $S$'nin doğru parçası olduğu çıkar. Bu $s$'ler $1$'den büyüktür ve o zaman bir doğru parçasının $\mathcal{H}^s$ ölçüsü $0$'dır.

*Madde 3.* $s = 1 < n$ ile lemma gereğince $S$ kümesi için $\mathcal{H}^1(S) = 0$'dır. Uzunluğu pozitif olan bir eğri için $\mathcal{H}^1(\Gamma) > 0$'dır, dolayısıyla eğri $S$'nin bir alt kümesi değildir.
:::

::: solution exr:esy-giusti-miranda-proof
*Madde 1.* $\nabla u = \frac1r (I - \omega \otimes \omega)$'dır. Bu matrisin $\omega \otimes \omega$ ile çarpımı $0$, $I$ ile çarpımı $\frac{n-1}{r}$'dir. Demek ki $B : \nabla u = \frac{(n-1) p}{r}$'dir ve akı $r^{-1} (a I + b \, \omega \otimes \omega)$'dır; burada
$$ a = 1 + (n - 1) p^2 , \qquad b = (n - 1) pq - 1 . $$
$\gamma = 1$ ile @eq:esy-dg-divergence gereğince diverjans $r^{-2} \big( -a + (n - 2) b \big) \omega$'dır ve
$$ -a + (n - 2) b = (n - 1) \big( (n - 2) pq - p^2 - 1 \big) . $$
Bu, ancak ve ancak @eq:esy-gm-condition geçerliyse $0$'dır.

*Madde 2.* $\frac{z \otimes z}{1 + |z|^2}$'nin elemanları pürüzsüzdür ve mutlak değerleri en çok $1$'dir, dolayısıyla katsayılar pürüzsüz ve sınırlıdır. Form $|\xi|^2 + (B(z) : \xi)^2 \ge |\xi|^2$'dir. $z = u(x)$'te $p = 1$ ve $q = \frac{2}{n-2}$'dir ve 1. madde $x \ne 0$ için $\operatorname{div}(A(u) \nabla u) = 0$ verir. @exr:esy-hedgehog-power gereğince ve @prop:esb-powers önermesinin ispatındaki gibi $u$, $H^1(B_1; \mathbb{R}^n)$'dedir. $0$ noktası @thm:esy-de-giorgi teoreminin ispatındaki gibi ele alınır: $0$'ın yakınında $0$ olan test fonksiyonları $H_0^1(B_1; \mathbb{R}^n)$'de yoğundur.
:::

::: solution exr:esy-plancherel
*Madde 1.* $\zeta \in C_c^\infty(U)$, $\zeta \ne 0$ olsun ve $u$ alıştırmadaki fonksiyon olsun. O zaman
$$ \nabla u = -k \, \zeta \sin(k q \cdot x) \, p \otimes q + \cos(k q \cdot x) \, p \otimes \nabla \zeta . $$
Bunu @eq:esy-garding-constant eşitsizliğinde yerine koyun, $k^2$'ye bölün ve $k \to \infty$ alın. $\nabla \zeta$'lı bütün terimler $0$'a yakınsar. $I_k = \int \zeta^2 \sin^2 (k q \cdot x) \, dx$ ile geri kalan $I_k \, A(p \otimes q) : (p \otimes q) \ge a_0 I_k |p|^2 |q|^2 - \frac{C}{k}$'dir. $q \ne 0$ için $\sin^2 s = \frac12 - \frac12 \cos 2s$'dir ve iki kısmi integrasyon $\int \zeta^2 \cos(2k q \cdot x) \, dx \to 0$ olduğunu gösterir. Demek ki $I_k \to \frac12 \int \zeta^2 \, dx > 0$'dır.

*Madde 2.* $\widehat{\partial_j u^\beta} = 2\pi i \xi_j \hat u^\beta$ ve $A \nabla u : \nabla u = \lambda (\operatorname{div} u)^2 + 2\mu |e(u)|^2$'den şunu elde ederiz:
$$ \int A \nabla u : \nabla u \, dx = 4\pi^2 \int \big( \mu |\xi|^2 |\hat u|^2 + (\lambda + \mu) |\xi \cdot \hat u|^2 \big) \, d\xi , $$
çünkü karmaşık $\hat u$ için de $2 |\operatorname{sym}(\hat u \otimes \xi)|^2 = |\hat u|^2 |\xi|^2 + |\xi \cdot \hat u|^2$'dir. Cauchy-Schwarz eşitsizliği gereğince $|\xi \cdot \hat u|^2 \le |\xi|^2 |\hat u|^2$'dir. Demek ki parantez en az $\min(\mu, \lambda + 2\mu) \, |\xi|^2 |\hat u|^2$'dir ve $4\pi^2 \int |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2 \, dx$'tir.
:::

::: solution exr:esy-no-maximum
*Madde 1.* $j \ge 2$ için $x_1 x_j$ fonksiyonları harmoniktir, dolayısıyla $\Delta u = -2n \, e_1$'dir. Ayrıca $\operatorname{div} u = -2x_1 + k (n - 1) x_1$'dir. Denklem $2n\mu - (\lambda + \mu) \big( k (n - 1) - 2 \big) = 0$'dır, dolayısıyla
$$ k = \frac{d}{n - 1} , \qquad d = 2 + \frac{2n\mu}{\lambda + \mu} = \frac{2 \big( (n + 1) \mu + \lambda \big)}{\lambda + \mu} . $$

*Madde 2.* $u^1 = 1 - |x|^2$, $\partial B_1$ üzerinde $0$, $0$'da $1$'dir.

*Madde 3.* $\partial B_1$ üzerinde $|u|^2 = k^2 x_1^2 (1 - x_1^2)$'dir. Maksimum, $x_1^2 = \frac12$'de, $\frac{k^2}{4}$'tür. Varsayım altında $\lambda > 0$, dolayısıyla $d > 0$'dır. O zaman $\frac k2 < 1$, $d < 2 (n - 1)$, yani $(n + 1) \mu + \lambda < (n - 1)(\lambda + \mu)$ demektir ve bu $2\mu < (n - 2) \lambda$'dır. Demek ki $\max_{\partial B_1} |u| < 1 = |u(0)|$'dır. $n = 3$ ve $\lambda = 8\mu$ için $d = \frac83$'tür ve küre üzerindeki maksimum $\frac23$'tür.

*Madde 4.* O zaman sistem $-\mu \, \Delta u = 0$'dır. Her bileşen harmoniktir ve onun için bir maksimum ilkesi vardır; @exr:esy-diagonal gereğince $|u|$ için de vardır.
:::

::: solution exr:esy-diagonal
*Madde 1.* $t^\alpha = \frac{u^\alpha}{v}$ olsun, dolayısıyla $\sum_\alpha (t^\alpha)^2 \le 1$'dir. $s \mapsto \sqrt{\varepsilon^2 + |s|^2}$ fonksiyonu pürüzsüzdür ve türevleri sınırlıdır. @prop:esb-chain önermesindeki gibi, $N$ değişkenli bir fonksiyon için, $v \in H^1(U)$ ve $\nabla v = \sum_\alpha t^\alpha \nabla u^\alpha$'dır. Aynı biçimde $t^\alpha$ sınırlıdır ve $\nabla t^\alpha = \frac1v (\nabla u^\alpha - t^\alpha \nabla v)$ ile $H^1(U)$'dadır. $\varphi \in C_c^\infty(U)$, $\varphi \ge 0$ olsun. $\alpha$ denklemini $\varphi t^\alpha$ ile test edin ve toplayın:
$$ 0 = \int a \nabla v \cdot \nabla \varphi \, dx + \int \frac{\varphi}{v} \Big( \sum_\alpha a \nabla u^\alpha \cdot \nabla u^\alpha - a \nabla v \cdot \nabla v \Big) \, dx . $$
$|w|_a^2 = a w \cdot w$ formu bir normun karesidir. Demek ki $|\nabla v|_a \le \sum_\alpha |t^\alpha| \, |\nabla u^\alpha|_a \le \big( \sum_\alpha |\nabla u^\alpha|_a^2 \big)^{1/2}$'dir ve son parantez negatif değildir. Buradan $\int a \nabla v \cdot \nabla \varphi \, dx \le 0$ çıkar.

*Madde 2.* $\varepsilon \to 0$ için $L^2$'de $v \to |u|$'dur ve $|\nabla v|$, $L^2$'de sınırlıdır. Demek ki bir dizi boyunca zayıf olarak $\nabla v \to \nabla |u|$'dur ve eşitsizlik limitte doğru kalır. Sınır, $|u|$ alt çözümü için @thm:edg-bounded teoremidir. Bu, bir tek fonksiyon hakkında bir önermedir, dolayısıyla $C$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.

*Madde 3.* Bu, $|u|$ alt çözümü ve $k_0 = K$ için @thm:emx-weak-solutions teoremidir. Her denklem tek başına yalnızca $|u^\alpha| \le K$ verdiği halde, $u$'nun değerleri $K$ yarıçaplı yuvardan çıkamaz.

*Madde 4.* Toplamda: $\sum_\alpha t^\alpha a \nabla u^\alpha = a \nabla v$. Farklı $a^\alpha$ matrisleriyle birinci integral $\nabla v$'den fazlasına bağlıdır. @thm:edg-bounded gereğince her bileşen yine sınırlıdır, ama $|u|$ için bir maksimum ilkesi olmayabilir.
:::

::: solution exr:esy-harmonic-map
*Madde 1.* Küçük $|t|$ için $|u + t\varphi|^2 = 1 + 2t \, u \cdot \varphi + t^2 |\varphi|^2 \ge \frac14$'tür ve $u_t$; $u$, $\varphi$ ve $t$'nin pürüzsüz bir fonksiyonudur. Demek ki $\nabla u_t$, $t$'ye göre $3$. dereceden bir polinomun $|u + t\varphi|$'nin kuvvetlerine bölümüdür ve katsayıları en çok $C (1 + |\nabla u|)$'dur. İntegral altında türev alabiliriz. $t = 0$'da $u_t$'nin türevi $\psi = \varphi - (u \cdot \varphi) u$'dur, dolayısıyla $|\nabla u_t|^2$'nin türevi $2 \, \nabla u : \nabla \psi$'dir. $|u|^2 = 1$'den $\sum_\alpha u^\alpha \nabla u^\alpha = 0$ elde ederiz ve bu nedenle
$$ \nabla u : \nabla \big( (u \cdot \varphi) u \big) = (u \cdot \varphi) |\nabla u|^2 + \sum_\alpha u^\alpha \, \nabla u^\alpha \cdot \nabla (u \cdot \varphi) = |\nabla u|^2 \, u \cdot \varphi . $$
Demek ki $\int \nabla u : \nabla \psi \, dx = 0$, @eq:esy-harmonic-map denklemidir.

*Madde 2.* $\Delta (x_\alpha r^{-1}) = x_\alpha \Delta r^{-1} + 2 \, \partial_\alpha r^{-1} = (3 - n) x_\alpha r^{-3} - 2 x_\alpha r^{-3} = -(n - 1) \, r^{-2} \, \frac{x_\alpha}{r}$ ve $|\nabla u|^2 = (n - 1) r^{-2}$.

*Madde 3.* @exr:esy-hedgehog-power gereğince enerji sonludur ve $u \in H^1(B_1; \mathbb{R}^3)$'tür. $0$'ın yakınında $0$ olan $\varphi \in C_c^\infty(B_1; \mathbb{R}^3)$ için 2. madde ve bir kısmi integrasyon @eq:esy-harmonic-map denklemini verir. Genel bir $\varphi$ için, @exr:esb-point-capacity alıştırmasındaki gibi, $0 \le \xi_k \le 1$, $0$'ın yakınında $\xi_k = 1$, $\lVert \nabla \xi_k \rVert \to 0$ ve hemen her yerde $\xi_k \to 0$ olan $\xi_k$ fonksiyonlarını alın. Denklemi, bir yumuşatmadan sonra, $(1 - \xi_k) \varphi$ için kullanın. $L^2$'de $\nabla(\xi_k \varphi) \to 0$ olduğundan sol taraf, $|\nabla u|^2 \sup |\varphi|$ sınırıyla baskın yakınsaklık gereğince de sağ taraf yakınsar.
:::

::: solution exr:esy-degiorgi
*Madde 1.* @eq:esy-dg-gradient içindeki gibi $c = p (n - \gamma) + q (1 - \gamma)$ ile $B : \nabla u = c \, r^{-\gamma}$'dır. Akı için $a = 1 + cp$ ve $b = cq - \gamma$'dır. @eq:esy-dg-divergence gereğince diverjans ancak ve ancak şu geçerliyse $0$'dır:
$$ \big( p (n - \gamma) + q (1 - \gamma) \big) \, \big( (n - 1 - \gamma) q - \gamma p \big) = \gamma (n - \gamma) . $$
$\gamma < \frac n2$ için enerji sonludur ve $0$ noktası @thm:esy-de-giorgi teoreminin ispatındaki gibi ele alınır. $\gamma = 1$ için bu, @eq:esy-gm-condition koşuludur.

*Madde 2.* Bu $B$ için iki çarpan da $K (n - 1)(n - 2\gamma)$'dır. Demek ki
$$ K^2 = \frac{\gamma (n - \gamma)}{(n - 1)^2 (n - 2\gamma)^2} . $$
Sağ taraf $(0, \frac n2)$ üzerinde $0$'dan $\infty$'a artar, dolayısıyla $\gamma$ ve $K$ birbirini belirler. Çözüm $\gamma > 1$ için sınırsızdır ve bu $K > \frac{1}{(n - 2) \sqrt{n - 1}}$ demektir. De Giorgi'nin sisteminde $K = 1$'dir. Düzlemde bu sınır, @cor:esy-plane ile uyumlu olarak, sonsuzdur.

*Madde 3.* Burada $a_0 = 1$ ve $a_1 = 1 + K^2 n^2 (n - 1)$'dir. Sınırsız çözümler için $\frac{a_1}{a_0} > 1 + \frac{n^2}{(n - 2)^2}$'dir ve böyle her sayı ortaya çıkar. Sınır $n = 3$ için $10$'dur ve $n \to \infty$ için $2$'ye yakınsar. @rem:esy-close gereğince $1$'in üstünde, altında bunun olamayacağı bir sayı bulunmalıdır.

*Madde 4.* İntegrant, @eq:esy-dg-energy içindeki gibi, gradyanın, katsayıları $x$'e bağlı olan bir kuadratik formudur. Karşılaştırılacak teorem, bir tek fonksiyon için ekstremallerin sürekliliğidir [@degiorgi1957]. Makaledeki üssü @eq:esy-dg-exponent ile karşılaştırın ve makalenin üç sayfa olduğuna dikkat edin.
:::

::: solution exr:esy-giusti-miranda-paper
*Madde 1.* $A_k(y) = A \big( x_k + R_k y, \, m_k + \varepsilon_k v_k(y) \big)$ ile $B_1$'de $\operatorname{div}(A_k \nabla v_k) = 0$'dır. İntegral $\frac{R_k^2}{\varepsilon_k^2} R_k^{-n} \int_{B_{R_k}(x_k)} |\nabla u_k|^2 \, dx = 1$'dir.

*Madde 2.* $v_k$'nın ortalaması $0$'dır, dolayısıyla @eq:esy-poincare gereğince dizi $H^1(B_1; \mathbb{R}^N)$'de sınırlıdır. @thm:esm-rellich-kondrachov gereğince bir alt dizi $L^2$'de ve hemen her yerde $v$'ye yakınsar ve $L^2$'de zayıf olarak $\nabla v_k \to \nabla v$'dir. $A(x_k, m_k)$ dönüşümleri $a_1$ ile sınırlıdır, dolayısıyla bir alt dizi için, sabitleri aynı olan sabit bir $A_0$ dönüşümüne yakınsarlar. @eq:esy-modulus gereğince hemen her yerde $|A_k(y) - A(x_k, m_k)| \le \chi(R_k^2 + \varepsilon_k^2 |v_k(y)|^2) \to 0$'dır. Bir $\varphi$ test fonksiyonu için $A_k^T \nabla \varphi$ fonksiyonları baskın yakınsaklık gereğince $L^2$'de yakınsar ve $\nabla v_k$ zayıf olarak yakınsar. Demek ki $\int A_0 \nabla v : \nabla \varphi \, dy = 0$'dır.

*Madde 3.* Bütün yuvarların merkezi $0$'dır ve $m$, $v$'nin $B_{2\tau}$ üzerindeki ortalamasıdır. @lem:esy-caccioppoli (a) gereğince
$$ \int_{B_\tau} |\nabla v_k|^2 \, dy \le \frac{C}{\tau^2} \int_{B_{2\tau}} |v_k - m|^2 \, dy \to \frac{C}{\tau^2} \int_{B_{2\tau}} |v - m|^2 \, dy \le C \int_{B_{2\tau}} |\nabla v|^2 \, dy \le C \tau^n . $$
Son adım, $\int_{B_1} |\nabla v|^2 \, dy \le 1$ ile @eq:esy-decay eşitsizliğidir. Varsayım $\tau^{2-n} \int_{B_\tau} |\nabla v_k|^2 \, dy > K \tau^2$ der. $k \to \infty$ için $K \le C$ elde ederiz. Demek ki $K > C$ için bu olanaksızdır: $R$ ve $E(x_0, R)$ yeterince küçükse $E(x_0, \tau R) \le K \tau^2 E(x_0, R)$'dir ve bu, @lem:esy-small-energy lemmasının ispatının tekrarladığı adımdır.

*Madde 4.* Önce katsayılar üzerine varsayımlarını yazın ve onları @thm:esy-partial teoremininkilerle karşılaştırın. Sonra yinelemenin başında bir yuvar üzerinde küçük olan büyüklüğü ve onun küçük olmadığı kümeyi ölçen lemmayı arayın. [@giaquinta1983, Bölüm IV ve VI] bu alıştırmanın dolaylı yöntemini ve @sec:esy-partial kısmının dolaysız yöntemini içerir.
:::

::: solution exr:esy-residual-compute
*Madde 1.* $p = \gamma \pm 0.02$ ve $\gamma \pm 0.05$ için değerler @ex:esy-residual-table örneğindedir. @eq:esy-dg-polynomial içindeki çarpanın işareti $p < \gamma$ için pozitiftir ve orada artık $0$'dan uzağa yönelir. $p > \gamma$ için $0$'a doğru yönelir.

*Madde 2.* $[0.1, \frac n2]$ aralığıyla ve tek bir $x$ noktasıyla başlayın ve aralığı, artığın $x$ ile çarpımının işaretine göre ikiye bölün. Sonuçlar $B$'nin satırındadır.

*Madde 3.* $K = \frac12$, $1$ ve $2$ ile @exr:esy-degiorgi gereğince kesin değerler $\frac n2 \Big( 1 - \frac{1}{\sqrt{4K^2 (n-1)^2 + 1}} \Big)$'dir. Program aynı sayıları bulur:

| bağlaşım | $n = 3$ | $n = 4$ | $n = 5$ |
| --- | --- | --- | --- |
| $\frac12 B$ | $0.8292$ | $1.3675$ | $1.8937$ |
| $B$ | $1.1362$ | $1.6712$ | $2.1899$ |
| $2B$ | $1.3139$ | $1.8339$ | $2.3441$ |

$n = 3$ ve $\frac12 B$ için olan dışında bütün çözümler sınırsızdır. Orada $|u| = |x|^{0.1708}$'dir ve çözüm Hölder süreklidir.
:::

::: solution exr:esy-lean-exponent
Kök yerine $\frac1s$ ile $\gamma (n - \gamma) = \frac{n^2}{4} \big( 1 - \frac{1}{s^2} \big)$'dir. $s^2$ ile çarpın ve $s^2 - 1 = (2n - 2)^2$'yi yerine koyun.

```lean
import Mathlib

/-- The exponent of De Giorgi's example. -/
theorem de_giorgi_exponent (n s γ : ℝ) (hs : 0 < s) (h : s ^ 2 = (2 * n - 2) ^ 2 + 1)
    (hγ : γ = n / 2 * (1 - 1 / s)) :
    γ * (n - γ) * ((2 * n - 2) ^ 2 + 1) = n ^ 2 * (n - 1) ^ 2 := by
  have h1 : γ * (n - γ) * s ^ 2 = n ^ 2 / 4 * (s ^ 2 - 1) := by
    rw [hγ]
    field_simp
    ring
  rw [← h, h1, h]
  ring

/-- The number s of the text is a square root. -/
example (n : ℝ) : √((2 * n - 2) ^ 2 + 1) ^ 2 = (2 * n - 2) ^ 2 + 1 :=
  Real.sq_sqrt (by positivity)
```
:::
