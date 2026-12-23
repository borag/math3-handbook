---
title: "Maksimal fonksiyon belirler"
source: content/N13-harmonic-analysis/08-hardy-spaces/04-hhs-maximal.md
source_hash: "93200aa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiç atom verilmemişse $f \in L^1(\mathbb{R}^n)$'nin $H^1$'de olduğunu nasıl görebiliriz? @lem:hhs-dyadic, $f$'nin değerlerinin birbirini götürebildiği $|f_R|$ ortalamalarını kullanır. $\mathbb{R}^n$'nin tümü için bütün ölçeklerde pürüzsüz ağırlıklarla ortalamalar alırız.

$L = 3n + 2$ olsun. $\varphi \in C^\infty(\mathbb{R}^n)$ için şöyle olsun:
$$ \lVert \varphi \rVert_{(L)} = \max_{|\gamma| \le L} \sup_x \, (1 + |x|)^L \, |\partial^\gamma \varphi(x)| . $$ {#eq:hhs-weight-size}
Bu sayı her Schwartz fonksiyonu için sonludur.

::: definition def:hhs-grand (Grand maksimal fonksiyon) {lean="none: Mathlib has no maximal functions over families of kernels"}
$f \in L^1(\mathbb{R}^n)$ için şu fonksiyona **grand maksimal fonksiyon** (grand maximal function) denir:
$$ \mathcal{G} f(x) = \sup \{ |f * \varphi_t(x)| : t > 0, \; \varphi \in C^\infty(\mathbb{R}^n), \; \lVert \varphi \rVert_{(L)} \le 1 \} . $$ {#eq:hhs-grand}
$\lVert \Phi \rVert_{(L)} < \infty$ ve $\int \Phi \, dx = 1$ olan tek bir $\Phi \in C^\infty(\mathbb{R}^n)$ fonksiyonu için $M_\Phi f(x) = \sup_{t > 0} |f * \Phi_t(x)|$ olsun.
:::

Her $f * \varphi_t$ süreklidir, çünkü $f \in L^1$'dir ve $\varphi_t$ sınırlı ve düzgün süreklidir. Demek ki $\{\mathcal{G} f > \alpha\}$ açık kümelerin bir birleşimidir ve $\mathcal{G} f$ bir Borel fonksiyonudur. Aynısı $M_\Phi f$ için de geçerlidir. @thm:hmx-majorant gereğince ikisi de en çok $C Mf$'dir. $t \to 0$ iken $L^1$'de $f * \Phi_t \to f$ olduğundan bir dizi hemen her yerde yakınsar ve
$$ |f| \le M_\Phi f \le \lVert \Phi \rVert_{(L)} \, \mathcal{G} f \qquad \text{hemen her yerde.} $$ {#eq:hhs-below}

::: theorem thm:hhs-maximal (Maksimal fonksiyonlar ve $H^1$) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
$f \in L^1(\mathbb{R}^n)$ olsun ve $\Phi$, @def:hhs-grand tanımındaki gibi olsun. Şunlar denktir.

1. $f \in H^1(\mathbb{R}^n)$.
2. $M_\Phi f \in L^1(\mathbb{R}^n)$.
3. $\mathcal{G} f \in L^1(\mathbb{R}^n)$.

$\lVert f \rVert_{H^1}$, $\lVert M_\Phi f \rVert_1$ ve $\lVert \mathcal{G} f \rVert_1$ sayıları, yalnızca $n$ ve $\Phi$'ye bağlı sabitlerle, denktir.
:::

Demek ki tek bir $\Phi$ çekirdeği yeter ve bütün $\Phi$'ler aynı uzayı verir. $1 \Rightarrow 3$, $2 \Rightarrow 3$ ve $3 \Rightarrow 1$'i ispatlarız; $3 \Rightarrow 2$ ise @eq:hhs-below eşitsizliğidir. Bu kısımda $C$ yalnızca $n$ ve $\Phi$'ye bağlıdır.

::: proof
*$1 \Rightarrow 3$.* $a$, merkezi $z$ olan $Q$ üzerinde bir atom olsun ve $\lVert \varphi \rVert_{(L)} \le 1$ olsun. $\lVert \varphi \rVert_1 \le C$ olduğundan $|a * \varphi_t| \le \frac{C}{|Q|}$'dur. $x \notin Q^*$ olsun. $y \in Q$ olmak üzere $x - z$'den $x - y$'ye giden bir doğru parçasının her $w$ noktası için $|w| \ge \frac12 |x - z|$ ve $|\nabla \varphi_t(w)| \le C t^{-n-1} (1 + |w| / t)^{-n-1} \le C |w|^{-n-1}$'dir. $\int a = 0$ olduğundan
$$ |a * \varphi_t(x)| = \Big| \int_Q a(y) \big( \varphi_t(x - y) - \varphi_t(x - z) \big) \, dy \Big| \le C \, \frac{\ell(Q)}{|x - z|^{n+1}} . $$ {#eq:hhs-atom-grand}
Birinci sınırın $Q^*$ üzerinden, ikincisinin onun dışında integralini alırız ve $\lVert \mathcal{G} a \rVert_1 \le C$ elde ederiz. $L^1$'de $f = \sum_j c_j a_j$ ise her noktada $f * \varphi_t = \sum_j c_j \, a_j * \varphi_t$'dir. Demek ki $\mathcal{G} f \le \sum_j |c_j| \, \mathcal{G} a_j$ ve $\lVert \mathcal{G} f \rVert_1 \le C \sum_j |c_j|$'dir.
:::

## Tek bir çekirdekten bütün çekirdeklere

::: lemma lem:hhs-one-kernel (Tek bir çekirdek hepsini denetler) {lean="none: new; Mathlib has no maximal functions over families of kernels"}
$f \in L^1(\mathbb{R}^n)$ olsun. Her $x \in \mathbb{R}^n$ için
$$ \mathcal{G} f(x) \le C \, \big( M \big( (M_\Phi f)^{1/2} \big)(x) \big)^2 . $$ {#eq:hhs-one-kernel}
:::

$M_\Phi f \in L^1$ ise $(M_\Phi f)^{1/2} \in L^2$'dir ve $M$, $L^2$ üzerinde sınırlıdır. Demek ki @prop:ldiff-maximal-lp gereğince lemma $\lVert \mathcal{G} f \rVert_1 \le C \lVert M_\Phi f \rVert_1$'i verir ve bu $2 \Rightarrow 3$'tür.

Fikir: her $\varphi$'yi, küçük ölçeklerde $\Phi$ ile evrişimlerin ve hızla azalan ağırlıkların bir toplamı olarak yazarız.

::: proof
$N = 2n + 1$ olsun.

*Adım 1: $\varphi$'nin bir ayrışımı.* $\lVert \varphi \rVert_{(L)} < \infty$ olsun. Şunu sağlayan $\eta^k$ fonksiyonlarının olduğunu gösteririz:
$$ \varphi = \sum_{k=0}^\infty \eta^k * \Phi_{2^{-k}} , \qquad |\eta^k(x)| \le C \, \lVert \varphi \rVert_{(L)} \, 2^{-kN} (1 + |x|)^{-N} , $$ {#eq:hhs-kernel-sum}
burada seri düzgün yakınsar. $(1 + |x|)^N |\Phi|$ integrallenebilir olduğundan $\hat\Phi$'nin, mertebesi en çok $N$ olan, sınırlı ve sürekli türevleri vardır. Ayrıca $\hat\Phi(0) = 1$'dir, dolayısıyla bir $|\xi| \le \rho$ yuvarı üzerinde $|\hat\Phi| \ge \frac12$'dir. $\psi_0 \in C_c^\infty$, $|\xi| \le \frac\rho2$ için $1$, $|\xi| \ge \rho$ için $0$ olsun ve $k \ge 1$ için $\psi_k(\xi) = \psi_0(2^{-k} \xi) - \psi_0(2^{1-k} \xi)$ olsun. O zaman $\sum_k \psi_k = 1$'dir. $\eta^k$'yi $\widehat{\eta^k}(\xi) = \psi_k(\xi) \, \hat\varphi(\xi) / \hat\Phi(2^{-k} \xi)$ ile tanımlayın.

$\psi_k$'nin desteği üzerinde payda en az $\frac12$'dir ve $\psi_k$ ile $\hat\Phi(2^{-k} \xi)$'nin türevleri $k$'ye göre düzgün sınırlıdır. $|\gamma| \le N$ ve $|\beta| \le L$ için $\partial^\beta (x^\gamma \varphi)$ fonksiyonu en çok $C \lVert \varphi \rVert_{(L)} (1 + |x|)^{N - L}$'dir. $L - N = n + 1$ olduğundan bu integrallenebilirdir. Demek ki $|\partial^\gamma \hat\varphi(\xi)| \le C \lVert \varphi \rVert_{(L)} (1 + |\xi|)^{-L}$'dir. $k \ge 1$ için $\psi_k$'nin desteği üzerinde $|\xi| \ge \frac14 \rho \, 2^k$'dir ve desteğin ölçüsü en çok $C 2^{kn}$'dir. Buradan bütün $|\gamma| \le N$ için $\int |\partial^\gamma \widehat{\eta^k}| \, d\xi \le C \lVert \varphi \rVert_{(L)} 2^{-k(L-n)} \le C \lVert \varphi \rVert_{(L)} 2^{-kN}$'dir. Fourier evirme formülü gereğince bu, $|x^\gamma \eta^k(x)|$'i sınırlar ve @eq:hhs-kernel-sum içindeki sınırı elde ederiz. Demek ki seri düzgün olarak ve $L^1$'de yakınsar. Toplamının dönüşümü $\sum_k \psi_k \hat\varphi = \hat\varphi$'dir, dolayısıyla toplam $\varphi$'dir.

*Adım 2: sonlu bir nicelik.* Sabit tutulan $x$ ve $t > 0$ için şöyle olsun:
$$ \Lambda = \sup_{y \in \mathbb{R}^n, \, k \ge 0} |f * \Phi_{2^{-k} t}(x - y)| \, 2^{-kN} \, \Big( 1 + \frac{|y|}{t} \Big)^{-N} . $$
$|f * \Phi_{2^{-k} t}| \le C (2^{-k} t)^{-n} \lVert f \rVert_1$ ve $N > n$ olduğundan $\Lambda$ sonludur. $h = (M_\Phi f)^{1/2}$ olsun. $M_\Phi f \le C Mf$ olduğundan, @thm:ldiff-maximal-inequality ve @prop:hmx-kolmogorov gereğince $h$ yerel integrallenebilirdir. $w_k = f * \Phi_{2^{-k} t}$ yazarız. Üssün yarısını ayırırız ve bütün $y$ ve $k$ için şunu elde ederiz:
$$ |w_k(x - y)| \, 2^{-kN} \Big( 1 + \frac{|y|}{t} \Big)^{-N} \le \Lambda^{1/2} \; h(x - y) \; 2^{-kN/2} \Big( 1 + \frac{|y|}{t} \Big)^{-N/2} . $$ {#eq:hhs-half}

*Adım 3: $\Lambda$ için kendisiyle bir sınır.* @eq:hhs-kernel-sum eşitliğini $\varphi = \Phi$ için, $2^{-j} t$ ölçeğinde ve $x - y$ noktasında kullanırız. Evrişimde $u = y + v$ değişken değiştirmesiyle
$$ |w_j(x - y)| \le C \sum_{k=0}^\infty 2^{-kN} \int \frac{2^{jn}}{t^n} \Big( 1 + \frac{2^j |u - y|}{t} \Big)^{-N} |w_{j+k}(x - u)| \, du . $$
$2^{-jN} (1 + |y| / t)^{-N}$ ile çarparız. $(1 + |y| / t)(1 + 2^j |u - y| / t) \ge 1 + |u| / t$ olduğundan, $j + k$ ve $u$ ile @eq:hhs-half şunu verir:
$$ |w_j(x - y)| \, 2^{-jN} \Big( 1 + \frac{|y|}{t} \Big)^{-N} \le C \Lambda^{1/2} \sum_{k=0}^\infty 2^{jn - (j + k)N/2} \int t^{-n} \Big( 1 + \frac{|u|}{t} \Big)^{-N/2} h(x - u) \, du . $$
$\frac N2 > n$ olduğundan $2$'nin kuvvetlerinin toplamı, $j$'ye göre düzgün olarak, en çok $C$'dir. $(1 + |u|)^{-N/2}$ fonksiyonu radyal, azalan ve integrallenebilirdir. Demek ki @thm:hmx-majorant gereğince integral en çok $C \, Mh(x)$'tir. $y$ ve $j$ üzerinden supremum $\Lambda \le C \Lambda^{1/2} Mh(x)$ verir. $\Lambda < \infty$ olduğundan bölebiliriz ve $\Lambda \le C (Mh(x))^2$'dir.

*Adım 4: bütün çekirdekler.* $\lVert \varphi \rVert_{(L)} \le 1$ olsun. @eq:hhs-kernel-sum eşitliğini $\varphi$ için, $t$ ölçeğinde ve $x$ noktasında kullanırız. Aynı biçimde, $j = 0$ ve $y = 0$ ile, $|f * \varphi_t(x)| \le C \Lambda^{1/2} Mh(x) \le C (Mh(x))^2$'dir.
:::

## Bir fonksiyonu atomlara kesmek

$3 \Rightarrow 1$ için @lem:hhs-dyadic lemmasının ispatını izleriz. $O_k = \{\mathcal{G} f > 2^k\}$ açık kümeleri küplerle birlikte gelmez. Bu yüzden onları küplere böleriz ve küplerin gösterge fonksiyonlarının yerine pürüzsüz fonksiyonlar kullanırız.

::: lemma lem:hhs-whitney (Whitney küpleri) {lean="none: Mathlib has no decomposition into Whitney cubes"}
$O \subset \mathbb{R}^n$ açık olsun, boş olmasın ve $\mathbb{R}^n$ olmasın. Birleşimi $O$ olan ve şu özellikleri taşıyan ayrık dyadik $Q_1, Q_2, \dots$ küpleri vardır. $d_j$, $Q_j$'nin çapı, $\ell_j$ kenarı olsun.

1. $x \in \frac54 Q_j$ için $x$'in $\mathbb{R}^n \setminus O$'ya uzaklığı $3 d_j$ ile $12 d_j$ arasındadır. Her $x \in O$, $\frac54 Q_j$ küplerinin en çok $C_n$ tanesinin içindedir.
2. $0 \le \eta_j \le 1$, $O$ üzerinde $\sum_j \eta_j = 1$, $\int \eta_j \ge \frac{1}{C_n} |Q_j|$ ve $|\partial^\gamma \eta_j| \le C_{n, \gamma} \, \ell_j^{-|\gamma|}$ olan $\eta_j \in C_c^\infty(\frac54 Q_j)$ fonksiyonları vardır.
:::

::: proof
*Madde 1.* $E = \mathbb{R}^n \setminus O$ olsun. $O$'nun içinde $\operatorname{dist}(Q, E) \ge 4 \operatorname{diam} Q$ olan maksimal dyadik $Q$ küplerini alırız. Her $x \in O$ bu türden küçük bir küpün içindedir ve $x$'teki böyle küplerin çapları en çok $\frac14 \operatorname{dist}(x, E)$'dir. Demek ki maksimal küpler vardır, ayrıktır ve birleşimleri $O$'dur. $Q_j$'nin $Q'$ öncülünün çapı $2 d_j$'dir ve $\operatorname{dist}(Q', E) < 8 d_j$'dir. Demek ki $Q'$'nün her noktasının $E$'ye uzaklığı $10 d_j$'nin altındadır. Bir $x \in \frac54 Q_j$ noktasının $Q_j$'ye uzaklığı en çok $\frac18 d_j$'dir ve $E$'ye $D$ uzaklığı $(4 - \frac18) d_j$ ile $(10 + \frac18) d_j$ arasındadır.

$x \in \frac54 Q_j$ ise $\frac{D}{12} \le d_j \le \frac D3$'tür. Demek ki $Q_j$, $x$ çevresindeki $D$ yarıçaplı yuvarın içindedir ve $|Q_j| \ge c_n D^n$'dir. $Q_j$'ler ayrıktır, dolayısıyla bunlardan en çok $C_n$ tane vardır.

*Madde 2.* $0 \le \theta \le 1$ olan $\theta \in C_c^\infty$, merkezi $0$ ve kenarı $1$ olan $q$ küpü üzerinde $1$, $\frac65 q$'nun dışında $0$ olsun. $z_j$, $Q_j$'nin merkezi olmak üzere $\theta_j(x) = \theta((x - z_j) / \ell_j)$ ve $O$ üzerinde $\eta_j = \theta_j / \sum_i \theta_i$ olsun. 1. madde gereğince $O$ üzerinde $1 \le \sum_i \theta_i \le C_n$'dir. $\frac54 Q_i$ ile $\frac54 Q_j$ kesişirse $d_i \le 4 d_j$ ve $d_j \le 4 d_i$'dir. Demek ki $\frac54 Q_j$ üzerinde bütün terimlerin türevlerinin sınırı $C \ell_j^{-|\gamma|}$'dır ve oranın da böyle bir sınırı vardır. $Q_j$ üzerinde $\eta_j \ge \frac{1}{C_n}$'dir.
:::

::: proof (@thm:hhs-maximal teoreminin ispatı)
*$3 \Rightarrow 1$.* $\mathcal{G} f \in L^1$ olsun. $k \in \mathbb{Z}$ için $O_k = \{\mathcal{G} f > 2^k\}$ kümesi açıktır ve $|O_k| \le 2^{-k} \lVert \mathcal{G} f \rVert_1 < \infty$'dur. $O_k$ boş değilse $Q_{k,j}$ ve $\eta_{k,j}$, onun @lem:hhs-whitney lemmasındaki küpleri ve fonksiyonları olsun (@fig:hhs-levels).

*Ortalamalar.* $\eta = \eta_{k,j}$ olsun ve $\zeta$, $1$ ya da bir $\eta_{k-1,i}$ fonksiyonu olsun. O zaman
$$ \Big| \frac{\int f \eta \zeta \, dx}{\int \eta \, dx} \Big| \le C \, 2^k . $$ {#eq:hhs-means}
Bunu görmek için $Q_{k,j}$'ye uzaklığı en çok $12 d$ olan bir $x_0 \notin O_k$ seçin; burada $d$, $Q_{k,j}$'nin çapı, $\ell$ kenarıdır. Oran, $\varphi(v) = \ell^n \, (\eta \zeta)(x_0 - \ell v) / \int \eta$ ile, $f * \varphi_\ell(x_0)$'dır. Bu $\varphi$, yarıçapı yalnızca $n$'ye bağlı bir yuvarın dışında $0$'dır. $\frac54 Q_{k,j}$ ile $\frac54 Q_{k-1,i}$ bir $x$ noktasında kesişirse $O_k \subseteq O_{k-1}$ şunu verir:
$$ 3 d \le \operatorname{dist}(x, \mathbb{R}^n \setminus O_k) \le \operatorname{dist}(x, \mathbb{R}^n \setminus O_{k-1}) \le 12 \operatorname{diam} Q_{k-1,i} . $$ {#eq:hhs-sizes}
Demek ki $\ell \le 4 \ell(Q_{k-1,i})$'dir ve $\zeta$'nın türevleri de en çok $C \ell^{-|\gamma|}$'dır. Buradan $\lVert \varphi \rVert_{(L)} \le C$'dir ve oran en çok $C \mathcal{G} f(x_0) \le C 2^k$'dir.

*İyi parçalar.* $c_{k,j} = \int f \eta_{k,j} / \int \eta_{k,j}$ ve $b_{k,j} = (f - c_{k,j}) \eta_{k,j}$ olsun, böylece $\int b_{k,j} = 0$'dır. Şöyle olsun:
$$ g_k = f - \sum_j b_{k,j} = f \, 1_{\mathbb{R}^n \setminus O_k} + \sum_j c_{k,j} \, \eta_{k,j} . $$ {#eq:hhs-good}
@eq:hhs-below ve @eq:hhs-means gereğince hemen her yerde $|g_k| \le C 2^k$'dir. $O_k$ boşsa $g_k = f$'dir. Demek ki $k \to -\infty$ iken $g_k$ düzgün olarak $0$'a yakınsar. $O_k$'ler azalır ve $k \to \infty$ iken $|O_k| \to 0$'dır, dolayısıyla hemen her yerde $g_k \to f$'dir. Buradan hemen her yerde $f = \sum_{k \in \mathbb{Z}} (g_{k+1} - g_k)$'dir.

*Farkların bölünmesi.* $g_{k+1} - g_k = \sum_j b_{k,j} - \sum_i b_{k+1,i}$'dir. Bir $b_{k+1,i}$ parçası $k$ düzeyinin birkaç küpüyle kesişebilir. $O_{k+1}$ üzerinde $\sum_j \eta_{k,j} = 1$ olduğundan bu parça $\sum_j b_{k+1,i} \eta_{k,j}$'dir. Bu terimlerin integrallerinin $0$ olması gerekmez, bu yüzden onları şu sayılarla düzeltiriz:
$$ c_{k,j,i} = \frac{\int b_{k+1,i} \, \eta_{k,j} \, dx}{\int \eta_{k+1,i} \, dx} , \qquad \sum_j c_{k,j,i} = \frac{\int b_{k+1,i} \, dx}{\int \eta_{k+1,i} \, dx} = 0 . $$
Şöyle olsun:
$$ A_{k,j} = b_{k,j} - \sum_i \big( b_{k+1,i} \, \eta_{k,j} - c_{k,j,i} \, \eta_{k+1,i} \big) . $$ {#eq:hhs-pieces}
$\sum_j |c_{k,j,i}| \int \eta_{k+1,i} \le \int |b_{k+1,i}|$ ve $\sum_i \int |b_{k+1,i}| \, dx \le \int_{O_{k+1}} |f| \, dx + C 2^k |O_{k+1}| < \infty$ olduğundan $i$ ve $j$ üzerinden çift seri $L^1$'de mutlak yakınsar. Demek ki $\int A_{k,j} = 0$'dır, $\sum_j c_{k,j,i} = 0$ gereğince düzeltmeler $j$ üzerinden toplamda birbirini götürür ve $\sum_j A_{k,j} = g_{k+1} - g_k$'dir.

*Destek ve büyüklük.* $\frac54 Q_{k,j}$ ile $\frac54 Q_{k+1,i}$ kesişmezse $c_{k,j,i}$ sayısı $0$'dır. Kesişirlerse @eq:hhs-sizes, $Q_{k+1,i}$'nin kenarının $Q_{k,j}$'nin kenarının en çok $4$ katı olduğunu gösterir. Demek ki $12 Q_{k,j}$'nin dışında $A_{k,j} = 0$'dır. $A_{k,j}$'de, $O_{k+1}$'in içinde $f$ içeren bütün terimler birbirini götürür:
$$ A_{k,j} = f \, 1_{\mathbb{R}^n \setminus O_{k+1}} \, \eta_{k,j} - c_{k,j} \, \eta_{k,j} + \sum_i \big( c_{k+1,i} \, \eta_{k,j} + c_{k,j,i} \big) \, \eta_{k+1,i} . $$
$O_{k+1}$'in dışında $|f| \le C 2^{k+1}$'dir. $k + 1$ düzeyi için @eq:hhs-means gereğince $|c_{k+1,i}| \le C 2^k$ ve $|c_{k,j,i}| \le C 2^k$'dir. Demek ki $|A_{k,j}| \le C 2^k$'dir.

*Toplam.* Buradan $A_{k,j}$, $12 Q_{k,j}$ üzerindeki bir atomun $C 2^k |Q_{k,j}|$ katıdır. Katsayıların toplamı şudur:
$$ C \sum_{k \in \mathbb{Z}} 2^k \sum_j |Q_{k,j}| = C \sum_{k \in \mathbb{Z}} 2^k |O_k| = C \int \sum_{k \, : \, 2^k < \mathcal{G} f(x)} 2^k \, dx \le 2C \, \lVert \mathcal{G} f \rVert_1 . $$
Demek ki bütün $A_{k,j}$'lerin serisi $L^1$'de yakınsar. Toplamı $f$'dir ve $\lVert f \rVert_{H^1} \le C \lVert \mathcal{G} f \rVert_1$'dir.
:::

::: figure fig:hhs-levels {fig=n13-hhs-levels width=0.95}
Düzlemde bir $f$ fonksiyonu ve $k = -3$ için, $f$'nin bir maksimal fonksiyonunun $2^k$'nin üstünde ve $2^{k+1}$'in üstünde olduğu kümeler. @eq:hhs-grand içindeki bütün $\varphi_t$'lerin yerine sonlu bir pürüzsüz çekirdekler kümesi konmuştur. Kareler, $E$ tümleyen olmak üzere, $\operatorname{dist}(Q, E) \ge \operatorname{diam} Q$ olan ve kenarı en az $\frac{1}{16}$ olan maksimal dyadik karelerdir. İspattaki $4$ çarpanıyla görülemeyecek kadar küçük olurlardı.
:::

::: check chk:hhs-maximal
1. $f = 1_{[0, 1]} - 1_{[1, 2]}$ ve $|x| \to \infty$ için $\mathcal{G} f(x)$ ne kadar hızlı azalır?
2. @lem:hhs-one-kernel lemmasının ispatı $f \in L^1$'i nerede kullanır?
3. @eq:hhs-pieces içindeki $c_{k,j,i}$ sayıları neden gereklidir?
:::
