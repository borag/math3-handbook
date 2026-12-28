---
title: "Jacobi ters çevirmesi"
source: content/G6-riemann-surfaces/07-abel-jacobi/06-ajac-inversion.md
source_hash: "b6492fb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Abel teoremi, $A$ dönüşümünün derecesi $0$ olan bölenler üzerindeki çekirdeğini betimler. Görüntü Jacobi varyetesinin tamamıdır ve derecesi $g$ olan efektif bölenler yeterlidir. Önce bu bölenleri karmaşık bir manifold yaparız.

## Simetrik kuvvet

$d \geq 1$ olsun. $S_d$ simetrik grubu $X^d$ üzerinde koordinatların permütasyonlarıyla etki eder. Bir yörünge, derecesi $d$ olan bir $p_1 + \dots + p_d$ efektif böleniyle aynı şeydir.

::: definition def:ajac-symmetric-power (Simetrik kuvvet)
Bir $X$ yüzeyi için $d$. mertebeden **yüzeyin simetrik kuvveti** (symmetric power of a surface), bölüm topolojisiyle $\operatorname{Sym}^d X = X^d / S_d$ uzayıdır. Noktaları $X$ üzerindeki, derecesi $d$ olan efektif bölenlerdir.
:::

::: lean def:ajac-symmetric-power
:::

İki bileşeni eşit olan bir noktada $X^d$'nin koordinatları harita vermez. $X = \mathbb{C}$ ve $d = 2$ için, $z_1 + z_2$ ve $z_1 z_2$ bilindiğinde sırasız $\{z_1, z_2\}$ ikilisi de bilinir. Bu fikir genel olarak işe yarar.

$D = m_1 p_1 + \dots + m_r p_r$, farklı $p_i$ noktalarıyla ve $m_i \geq 1$ ile, olsun. $p_i$'lerin çevresinde, $z_i$ haritalarıyla ayrık $U_i$ harita diskleri seçin. $\mathcal{U}$, $\operatorname{Sym}^d X$'teki, her $i$ için $U_i$'de tam olarak $m_i$ noktası olan bölenlerin kümesi olsun. $x_1, \dots, x_{m_i}$, böyle bir $E$ böleninin $U_i$'deki noktalarıysa $P_i$ şöyle tanımlansın:
$$ P_i(T) = \prod_{k=1}^{m_i} \big( T - z_i(x_k) \big) = T^{m_i} - s_{i1} T^{m_i - 1} + \dots + (-1)^{m_i} s_{i m_i} . $$ {#eq:ajac-symmetric-chart}
$s_{i1}, \dots, s_{i m_i}$ sayıları koordinatların temel simetrik fonksiyonlarıdır. Bütün $i$'ler için birlikte bunlar $d$ sayıdır.

::: proposition prop:ajac-symmetric-power (Simetrik kuvvet bir manifolddur) {lean="none: Mathlib has no manifold structure on the quotient of a manifold by a finite group with fixed points"}
1. $\operatorname{Sym}^d X$ kompakt, bağlantılı bir Hausdorff uzayıdır. $\mathcal{U}$ kümelerinin $E \mapsto (s_{ik})$ dönüşümleri, onu $d$ boyutlu karmaşık bir manifold yapan haritalardır. $X^d \to \operatorname{Sym}^d X$ bölüm dönüşümü holomorftur.
2. $A_d(p_1 + \dots + p_d) = A(p_1) + \dots + A(p_d)$ ile verilen $A_d \colon \operatorname{Sym}^d X \to \operatorname{Jac} X$ dönüşümü holomorftur.
:::

::: proof
*Uzay.* $\operatorname{Sym}^d X$ bölüm uzayı, $X^d$ öyle olduğu için, kompakt ve bağlantılıdır. Farklı iki yörünge, $X^d$ Hausdorff uzayında ayrık sonlu kümelerdir. Bunların ayrık açık komşulukları vardır ve bu komşulukların bütün permütasyonlar altındaki görüntülerinin kesişimleri ayrık, açık ve değişmezdir. Demek ki bölüm uzayı Hausdorff'tur.

*Haritalar homeomorfizmadır.* $X^d$'nin, $U_i$'de $m_i$ koordinatı olan noktalarının kümesi açıktır, dolayısıyla $\mathcal{U}$ açıktır. $\mathcal{U}$, $U_i^{m_i}/S_{m_i}$ uzaylarının çarpımıyla özdeşleştirilir. O hâlde tek bir $U = \{ |z| < 1 \}$ diskini ve tek bir $m$ sayısını ele alın. $(z_1, \dots, z_m)$'yi temel simetrik fonksiyonlarına gönderen $s \colon \mathbb{C}^m \to \mathbb{C}^m$ dönüşümü süreklidir. Başkatsayısı $1$ olan her polinom doğrusal çarpanların çarpımı olduğundan örtendir ve lifleri $S_m$'nin yörüngeleridir. Bir polinomun kökleri katsayıları cinsinden sınırlıdır, dolayısıyla kompakt bir kümenin ters görüntüsü kompakttır. Bu yüzden $s$ kapalı bir dönüşümdür ve bir $\mathbb{C}^m/S_m \to \mathbb{C}^m$ homeomorfizması verir. $U^m$ kümesi açık ve değişmezdir, dolayısıyla görüntüsü açıktır ve $s$'nin kısıtlaması $U^m/S_m$'den bu görüntü üzerine bir homeomorfizmadır.

*Geçişler holomorftur.* $F$, bir $q \in U_i$ noktasının bir komşuluğu üzerinde holomorf olan bir fonksiyon ve $V \subset U_i$, $q$ çevresinde, kapanışı üzerinde $F$'nin holomorf olduğu küçük bir disk olsun. Verilen bir $E$'nin yakınındaki bütün $E'$ bölenleri için, $E$'nin hiçbir noktası $\partial V$ çemberi üzerinde olmamak üzere, rezidü teoremi
$$ \sum_{x \in E', \, x \in V} F(x) = \frac{1}{2 \pi i} \int_{\partial V} F(z) \, \frac{P_i'(z)}{P_i(z)} \, dz , $$ {#eq:ajac-power-sum}
verir; burada bir nokta katlılığına göre tekrarlanır ve $z = z_i$'dir. $P_i$'nin katsayıları $E'$'nin $\pm s_{ik}$ koordinatlarıdır ve $P_i$'nin $\partial V$ üzerinde sıfırı yoktur. Demek ki sağ taraf bu koordinatların holomorf bir fonksiyonudur. Şimdi $z'_j$, ikinci bir sistemin $U'_j$ üzerindeki haritası olsun. $E$ iki sistemde de bulunan bir bölen olsun ve $E$'nin $U'_j$'deki noktalarının çevresinde küçük $V$ diskleri alın. $F = (z'_j)^n$ ile @eq:ajac-power-sum eşitliğinin bu $V$'ler üzerinden toplamı, $U'_j$'deki noktaların $z'_j$ koordinatlarının kuvvet toplamlarının, $E$ yakınında eski koordinatların holomorf fonksiyonları olduğunu gösterir. Newton özdeşlikleri gereğince temel simetrik fonksiyonlar kuvvet toplamlarının polinomlarıdır. Demek ki haritaların değişmesi holomorftur.

*İki dönüşüm.* Haritalarda bölüm dönüşümü $s_{ik}$ polinomlarıyla verilir. $A_d$ için, $H_i$, $U_i$ üzerinde $\omega_1, \dots, \omega_g$'nin, $A = H_i \bmod \Lambda$ olan ilkellerinin vektörü olsun. O zaman $E$ yakınında $A_d(E') = \sum_i \sum_{x \in E', \, x \in U_i} H_i(x) \bmod \Lambda$'dır ve toplam @eq:ajac-power-sum gereğince holomorftur.
:::

@fig:ajac-symmetric-square $d = 2$ durumunu gösterir. $D$'nin noktaları birbirinden farklıysa bütün $m_i$'ler $1$'dir ve haritanın koordinatları $z_i(x_i)$ sayılarının kendileridir.

::: figure fig:ajac-symmetric-square {fig=g6-ajac-symmetric-square width=0.9}
Simetrik kare. (a) Bir eğrinin kendisiyle çarpımı, gerçek koordinatlı bir kare olarak çizilmiştir. $(x_1, x_2)$ ve $(x_2, x_1)$ ikilileri ayna konumlarındadır ve köşegen sabittir. (b) $s_1 = x_1 + x_2$ ve $s_2 = x_1 x_2$ koordinatlarında görüntü. Köşegen $s_1^2 = 4 s_2$ parabolüne gider. Gerçek ikililerin görüntüsü orada biter. Parabolün ötesinde eşlenik karmaşık sayı ikilileri vardır.
:::

## Teorem

::: theorem thm:ajac-inversion (Jacobi ters çevirme teoremi) {lean="none: the proof uses the symmetric power as a manifold and the theorem of Abel, which Mathlib does not have"}
$X$, cinsi $g \geq 1$ olan kompakt bir Riemann yüzeyi olsun. $A_g \colon \operatorname{Sym}^g X \to \operatorname{Jac} X$ dönüşümü örtendir. Demek ki her $x \in \operatorname{Jac} X$ için şu eşitliği sağlayan $p_1, \dots, p_g \in X$ noktaları vardır:
$$ A(p_1) + \dots + A(p_g) = x . $$ {#eq:ajac-inversion}
:::

Bu, **Jacobi ters çevirme teoremi**dir (Jacobi inversion theorem).

::: proof
*Adım 1. Genel noktalar.* $p_1, \dots, p_g$ noktalarını, sıfırdan farklı hiçbir $\omega \in \Omega(X)$ bunların hepsinde birden sıfır olmayacak biçimde seçeriz. $\Omega_k$, $\Omega_0 = \Omega(X)$ ile, $p_1, \dots, p_k$'de sıfır olan bütün $\omega \in \Omega(X)$'lerin uzayı olsun. $\Omega_k \neq 0$ ise onda sıfırdan farklı bir form ve bu formun $0$ olmadığı bir $p_{k+1}$ noktası seçin. Bir haritada $p_{k+1}$'deki değerler, sıfırdan farklı bir $\Omega_k \to \mathbb{C}$ doğrusal dönüşümüdür, dolayısıyla $\dim \Omega_{k+1} = \dim \Omega_k - 1$'dir. Buradan $\Omega_g = 0$ çıkar. Noktalar birbirinden farklıdır, çünkü $p_{k+1}$ için seçilen form önceki noktalarda sıfırdır.

*Adım 2. Görüntüde açık bir küme.* $D_0 = p_1 + \dots + p_g$ olsun. $D_0$ yakınında $\operatorname{Sym}^g X$'in koordinatları, $p_i$'deki $z_i$ haritalarıyla, $(z_1, \dots, z_g)$'dir. $p_i$ yakınında $\omega_j = h_{ij}(z_i) \, dz_i$ olsun. @eq:ajac-derivative gereğince $A_g$'nin $j$. bileşeninin $D_0$'da $z_i$'ye göre türevi $h_{ij}(p_i)$'dir. Bütün $i$'ler için $\sum_j h_{ij}(p_i) \, t_j = 0$ olan bir $t$ vektörü bir $\sum_j t_j \omega_j \in \Omega_g = 0$ formu verir, dolayısıyla $t = 0$'dır. Demek ki matris tersinirdir ve @thm:inverse-function gereğince $A_g$'nin görüntüsü, $A_g(D_0) \in W$ olan bir $W$ açık kümesini içerir.

*Adım 3. Bütün noktalar.* $x \in \operatorname{Jac} X$, $v \in \mathbb{C}^g$'nin sınıfı olsun. Büyük bir $N$ tam sayısı için $A_g(D_0) + (v/N \bmod \Lambda)$ noktası $W$'dedir. Demek ki bu nokta, derecesi $g$ olan bir $D_1$ efektif böleni için $A_g(D_1)$'dir. $E = N (D_1 - D_0) + g \, p_0$ böleninin derecesi $g$'dir ve $A(p_0) = 0$ olduğundan $A(E) = N \cdot (v/N \bmod \Lambda) = x$'tir. @thm:rroc-riemann-roch gereğince $l(E) \geq g + 1 - g = 1$'dir. Sıfırdan farklı bir $f \in L(E)$, derecesi $g$ olan $D = E + \operatorname{div} f$ efektif bölenini verir. @thm:ajac-abel gereğince $A(\operatorname{div} f) = 0$'dır, dolayısıyla $A_g(D) = A(E) = x$'tir.
:::

::: proposition prop:ajac-classes (Bölen sınıfları ve Jacobi varyetesi) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi olsun. $A$ dönüşümü bir $\operatorname{Cl}^0(X) \cong \operatorname{Jac} X$ grup izomorfizması doğurur. $g \geq 1$ ve derecesi $g$ olan bir $D$ efektif böleni için $A_g$'nin $D$'den geçen lifi $|D|$ doğrusal sistemidir. Bu lifin birden fazla noktası, ancak ve ancak sıfırdan farklı bir $\omega \in \Omega(X)$, $D$ üzerinde sıfır oluyorsa, yani $\operatorname{div} \omega \geq D$ ise vardır.
:::

::: proof
@thm:ajac-abel gereğince $A$, $\operatorname{Cl}^0(X)$ üzerinde iyi tanımlı ve birebirdir. $g = 0$ için iki grup da aşikârdır. $g \geq 1$ ve $x \in \operatorname{Jac} X$ için $A_g(D) = x$ olan bir $D$ alın. O zaman $D - g \, p_0$'ın derecesi $0$, görüntüsü $x$'tir. Derecesi $g$ olan iki efektif bölenin $A_g$ altındaki görüntüleri ancak ve ancak bunlar doğrusal denkse aynıdır. $l(D) = 1$ ise $|D| = \{D\}$'dir. $l(D) \geq 2$ ise $|D|$'nin birden fazla noktası vardır, çünkü bölenleri aynı olan iki fonksiyon bir sabit çarpan kadar farklıdır. @thm:rroc-riemann-roch gereğince $l(D) = 1 + l(K - D)$'dir ve $l(K - D)$, $\operatorname{div} \omega \geq D$ olan $\omega \in \Omega(X)$'ler ile $0$'ın oluşturduğu uzayın boyutudur.
:::

$A_g$ dönüşümü birebir olmayabilir. $g = 2$ için efektif kanonik bölenler $|K|$ sistemini oluşturur; $l(K) = 2$ olduğundan bu, $\operatorname{Sym}^2 X$ içinde $\mathbb{P}^1$'in bir kopyasıdır. $A_2$ dönüşümü $|K|$'nin tamamını tek bir noktaya gönderir. $y^2 = x^5 - 1$ üzerinde bu kopya $p + \sigma(p)$ ikililerinden oluşur.

## Cins 1

::: theorem thm:ajac-genus-one (Cinsi 1 olan yüzeyler simittir) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
$X$, cinsi $1$ olan kompakt bir Riemann yüzeyi olsun; sıfırdan farklı bir $\omega \in \Omega(X)$ ve bunun $\Lambda$ periyot kafesi verilsin. $A \colon X \to \mathbb{C}/\Lambda$ Abel-Jacobi dönüşümü biholomorftur.
:::

::: proof
$A$, @thm:ajac-embedding gereğince holomorf ve birebirdir. Sabit değildir, dolayısıyla @prop:rsurf-onto gereğince örtendir. Türevi hiçbir yerde $0$ değildir, dolayısıyla ters dönüşüm holomorftur.
:::

@eq:ajac-change gereğince $X$'in bütün kanonik tabanlarının $\tau$ sayıları $\operatorname{SL}_2(\mathbb{Z})$'nin tek bir yörüngesini oluşturur. Biholomorf bir dönüşüm kanonik tabanları kanonik tabanlara götürür, dolayısıyla bu yörünge biholomorf yüzeyler için aynıdır. $X \cong \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ olduğundan, cinsi $1$ olan iki yüzey ancak ve ancak yörüngeleri aynıysa biholomorftur. Teorem her kübik için de bir kafes verir.

::: example ex:ajac-cubic (Bir kübiğin kafesi)
$a, b \in \mathbb{C}$, $4x^3 - ax - b$'nin kökleri birbirinden farklı olacak biçimde olsun, $X$, kompakt $y^2 = 4x^3 - ax - b$ yüzeyi olsun ve $\omega = dx/y$ ile $p_0 = \infty$ alın. $\Lambda$, $\omega$'nın periyotlarının kafesi ve $z$, $\mathbb{C}/\Lambda$'nın koordinatı olsun. @thm:ajac-genus-one gereğince $x$ ve $y$, $\mathbb{C}/\Lambda$ üzerinde $z$'nin fonksiyonlarıdır ve $A^* dz = \omega$, $x'(z) = y$ verir. Demek ki $x'^2 = 4x^3 - ax - b$'dir. $x$ fonksiyonunun, $z = 0$'da, mertebesi $2$ olan yalnız bir kutbu vardır. $\sigma(x, y) = (x, -y)$ için $\sigma^* \omega = - \omega$ olduğundan ve $\sigma$, $\infty$'u sabit bıraktığından $x$ çift fonksiyondur. $c \neq 0$ ile $x = c z^{-2} + k + O(z^2)$'yi denklemde yerine koyun. $z^{-6}$'lı terimler $4c^2 = 4c^3$ verir, dolayısıyla $c = 1$'dir. $z^{-4}$'lü terimler $0 = 12 k$ verir. Demek ki $x - \wp$'nin kutbu yoktur ve $z = 0$'daki değeri $0$'dır. Bu fark $0$'dır ve @thm:ell-differential-equation gereğince $x = \wp(z)$, $y = \wp'(z)$, $a = g_2(\Lambda)$ ve $b = g_3(\Lambda)$'dır. Parametrelendirmenin tersi, periyotlar farkıyla, $z = \int_\infty^{(x, y)} dx/y$ eliptik integralidir.
:::

::: check chk:ajac-inversion
1. $\operatorname{Sym}^3 \mathbb{C}$'nin hangi böleninin koordinatları $s_1 = 3$, $s_2 = 3$, $s_3 = 1$'dir? $\mathbb{C}^3 \to \operatorname{Sym}^3 \mathbb{C}$ bölüm dönüşümü, onun üzerindeki bir noktanın yakınında birebir midir?
2. @thm:ajac-inversion teoreminin ispatının Adım 3'ünde neden $D = E$ almayız?
3. $p_0 = \infty$ ile $y^2 = x^5 - 1$ üzerinde, derecesi $2$ olan ve $A_2(D) = 0$ koşulunu sağlayan bütün $D$ efektif bölenlerini bulun.
:::
