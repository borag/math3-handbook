---
title: "Çözümler"
source: content/G12-lie-groups/09-weyl-formulas/solutions.md
source_hash: "044b9c28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wint-opening
1. $n = 1$ için izin mutlak değeri $1$'dir, dolayısıyla bütün ortalamalar $1$'dir.
2. $\mathbb{C}^n$, $U(n)$ altında indirgenemezdir. Demek ki bir $m_V$ $1$, ötekiler $0$'dır ve $M_1(n) = 1$'dir.
3. $c \in U(1)$ olsun. Haar ölçüsü $g \mapsto cg$ altında değişmezdir. Demek ki $(\operatorname{tr} g)^k$'nin $m$ ortalaması her $c$ için $m = c^km$'yi sağlar. $k = 1$ ve $k = 2$ için bu, $m = 0$ verir.
:::

::: answer chk:wint-integration
1. $J = |e^{i\theta_1} - e^{i\theta_2}|^2\,|e^{i\theta_1} - e^{i\theta_3}|^2\,|e^{i\theta_2} - e^{i\theta_3}|^2$. Açıların toplamı üzerindeki koşul yalnızca simidi değiştirir.
2. $|\operatorname{tr} g|^2 = 2 + 2\cos\psi$'dir. $c = \cos\psi$ yazın. Ortalama, $4(1 + c)^2(1 - c) = 4(1 + c - c^2 - c^3)$'ün çember üzerindeki ortalamasıdır; bu da $4(1 - \frac12) = 2$'dir.
3. O zaman $G/T$ bir noktadır, $|W| = 1$'dir ve çarpım boştur. Formül $\int_G f = \int_T f$ der.
:::

::: answer chk:wint-weights
1. $i \le j$ olan $e_ie_j$ çarpımlarının ağırlıkları $\theta_i + \theta_j$'dir. Altısı da birbirinden farklıdır. En büyüğü $2\theta_1$'dir.
2. $U(2)$ için $\rho = \frac12(\theta_1 - \theta_2)$'dir ve bu, $X^*(T)$'de değildir. $U(3)$ için $\rho = \theta_1 - \theta_3 \in X^*(T)$'dir.
3. Merkez, $c^3 = 1$ olan $cI$'lerden oluşur. Orada $e^{\omega_1} = c$ ve $e^{\omega_2} = c^2 = c^{-1}$'dir. Demek ki koşul $c^{a - b} = 1$'dir; bu, $a - b$'nin $3$'e bölünmesi demektir. Bunlar $\mathbb{Z}\Phi$'deki ağırlıklardır.
:::

::: answer chk:wint-character
1. $e^{\alpha/2}(d(t)) = e^{it}$'dir. Demek ki $\chi_V = \dfrac{e^{i(m+1)t} - e^{-i(m+1)t}}{e^{it} - e^{-it}} = e^{imt} + e^{i(m-2)t} + \dots + e^{-imt}$'dir.
2. $V$ indirgenemez temsillerin bir toplamıdır ve en yüksek ağırlığı $\lambda$ olan her parçanın katkısı $A_{\lambda + \rho}$'dur. Demek ki $c_\nu$, en yüksek ağırlığı $\nu - \rho$ olan temsilin katlılığıdır.
3. Hayır. $A_\rho$ ile çarpım $A_{\theta_1 + \rho} - A_\rho$'dur ve bir katlılık $-1$ olamaz. Fonksiyon iki karakterin farkıdır.
:::

::: answer chk:wint-highest-weight
1. $d_V = 1$ ise biricik ağırlık olan $\lambda$, $W$ altında değişmezdir. Demek ki bütün $\lambda_j$'ler eşittir ve $V(\lambda)$ determinantın bir kuvvetidir. Tersine, bu kuvvetlerin boyutu $1$'dir.
2. Ağırlıklar, her biri bir kez olmak üzere, $i < j$ olan $\theta_i + \theta_j$'lerdir. $SU(4)$ üzerinde $\theta_1 + \theta_2 + \theta_3 + \theta_4 = 0$'dır, dolayısıyla öteki iki indisle $-(\theta_i + \theta_j) = \theta_k + \theta_l$'dir. Dualin ağırlıkları aynıdır, dolayısıyla iki temsil izomorftur.
3. $\rho = \alpha_1 + \alpha_2$ en büyük köktür, dolayısıyla bu, $\operatorname{Ad}$ ile $V(1, 1) = \mathfrak{g}_{\mathbb{C}}$'dir. Sıfır ağırlık uzayı, boyutu $2$ olan $\mathfrak{t}_{\mathbb{C}}$'dir.
:::

::: answer chk:wint-dimension
1. $\lambda = \rho$ için her çarpan $(2\rho, \alpha)/(\rho, \alpha) = 2$'dir.
2. İkisi de $8$'dir. Formül yalnızca $\lambda_j$'lerin farklarını içerir ve $V(5, 4, 3) = V(2, 1, 0) \otimes \det^3$'tür.
3. $(\alpha, \alpha) = 1$ alın. O zaman $(\rho, \alpha) = \frac12$ ve $(\lambda + \rho, \alpha) = \frac{m + 1}2$'dir. $t = \frac s4$ ile $\frac{\sin(m+1)t}{\sin t}$ elde ederiz. Boyutu $1$ olan bir simit için eğri simidin tamamıdır, dolayısıyla bu, karakterin tamamıdır.
:::

::: answer chk:wint-unitary
1. İkinci satır olan $(p, q)$, $1 \ge p \ge 0 \ge q \ge -1$'i sağlar. Bu, boyutları $2, 3, 1, 2$ olan $V(1, 0)$, $V(1, -1)$, $V(0, 0)$ ve $V(0, -1)$'i verir. $V(1, 0, -1) = V(2, 1, 0) \otimes \det^{-1}$ olduğundan desenlerin bütün elemanları $1$ eksiktir.
2. İkinci satır $(1, 1, 0)$ ya da $(1, 0, 0)$'dır. Bunların her birinin $3$ deseni vardır, dolayısıyla $6$ desen vardır. Temsil, en yüksek ağırlığı $\theta_1 + \theta_2$ ve boyutu $6$ olan $\Lambda^2\mathbb{C}^4$'tür.
3. $|\lambda| = 3$ ve $\lambda_2 \ge 0$ olan baskın ağırlıklar, $f = 1$ ile $(3, 0)$ ve $f = 2$ ile $(2, 1)$'dir. Demek ki $M_3(2) = 1 + 4 = 5$'tir.
:::

::: answer chk:wint-laplacian
1. $\lambda = l\alpha$ ve $\rho = \frac\alpha2$, $(2l + 1)^2$ katlılığıyla $c_\lambda = (l + \frac12)^2 - \frac14 = l(l + 1)$ verir.
2. $\Gamma(0) \cong V(0)$'ın boyutu $1$'dir. Sabitleri içerir, dolayısıyla sabitlerden oluşur.
3. $X_k/\sqrt s$ vektörleri yeni iç çarpım için ortonormal bir tabandır. Demek ki $\Omega$ ve bütün $c_\lambda$'lar $s$'ye bölünür.
:::

::: answer chk:wint-computing
1. $n$ tablosunun değeri $m\frac\alpha2$'de $1$, $-(m + 2)\frac\alpha2$'de $-1$'dir. Doğru boyunca toplamlar $m\frac\alpha2, (m - 2)\frac\alpha2, \dots, -m\frac\alpha2$'de $1$, sonra $0$'dır.
2. $V(1, 0)$'ın ağırlıkları programın koordinatlarıyla $(1, 0)$, $(-1, 1)$ ve $(0, -1)$'dir. $\mu + \rho = (2, 1)$ ile $x = (3, 1)$, $(1, 2)$ ve $(2, 0)$ elde ederiz. Sonuncusu hiçbir şey vermez. Parçalar $V(2, 0)$ ve $V(0, 1)$'dir.
3. Döngü birinci çarpanın ağırlıklarını dolaşır, dolayısıyla küçük bir tablo daha hızlıdır. Sonuç çarpanların sırasına bağlı değildir.
:::

## Alıştırmalar

::: solution exr:wint-so3-means
@ex:wint-so3 gereğince bir sınıf fonksiyonunun ortalaması $\frac1\pi\int_0^\pi f(R(\theta))(1 - \cos\theta) \, d\theta$'dır ve $c = \cos\theta$ olmak üzere $\operatorname{tr} R(\theta) = 1 + 2c$'dir. $c$, $c^2$, $c^3$, $c^4$'ün $[0, \pi]$ üzerindeki ortalamaları $0$, $\frac12$, $0$, $\frac38$'dir. Demek ki
$$ (1 + 2c)(1 - c) = 1 + c - 2c^2 , \quad (1 + 2c)^2(1 - c) = 1 + 3c - 4c^3 , \quad (1 + 2c)^3(1 - c) = 1 + 5c + 6c^2 - 4c^3 - 8c^4 $$
ifadelerinin ortalamaları $0$, $1$ ve $1 + 3 - 3 = 1$'dir. @cor:pewe-characters gereğince $(\operatorname{tr} g)^k$'nin ortalaması, aşikâr temsilin $(\mathbb{C}^3)^{\otimes k}$'deki katlılığıdır. $k = 2$ için değişmez eleman iç çarpımdır, $k = 3$ için determinanttır.
:::

::: solution exr:wint-torus
Burada $W$ aşikârdır, $\Phi$ boştur ve $\rho = 0$'dır. Demek ki $A_\nu = e^\nu$'dür ve karakter formülü $\chi_V = e^\lambda$ der. Her $\lambda \in X^*(T)$ baskındır, dolayısıyla indirgenemez temsiller, her $\lambda \in X^*(T)$ için bir tane olmak üzere, $e^\lambda \colon T \to U(1)$ homomorfizmalarıdır. Boyut, boş çarpım olan $1$'dir.
:::

::: solution exr:wint-su3-dimensions
@eq:wint-su3-dimension gereğince: $\frac12 \cdot 4 \cdot 1 \cdot 5 = 10$, $\frac12 \cdot 3 \cdot 2 \cdot 5 = 15$ ve $\frac12 \cdot 3 \cdot 3 \cdot 6 = 27$.
:::

::: solution exr:wint-dominant-lists
*$SO(3)$.* $l \ge 0$ tam sayılarıyla $\lambda = l\alpha$ (@ex:wint-lattices) ve $\dim = (l + \frac12)/\frac12 = 2l + 1$.

*$SO(4)$.* Pozitif kökler $\theta_1 - \theta_2$ ve $\theta_1 + \theta_2$'dir (@prop:mtor-classical) ve $X^*(T)$, $m_1, m_2 \in \mathbb{Z}$ olan $m_1\theta_1 + m_2\theta_2$'lerden oluşur. İki eş kök üzerindeki değerler $m_1 - m_2$ ve $m_1 + m_2$'dir. Demek ki koşul $m_1 \ge |m_2|$'dir ve $\dim = (m_1 - m_2 + 1)(m_1 + m_2 + 1)$'dir, çünkü $\rho = \theta_1$'in değerleri $1$ ve $1$'dir.

*$U(2)$.* $m_1 \ge m_2$ tam sayıları; $\dim = m_1 - m_2 + 1$'dir.
:::

::: solution exr:wint-fourth-moment
@eq:wint-paths eşitliğini $k = 2$ için kullanın. $n \ge 2$ için ağırlıklar, her biri $f^\lambda = 1$ ile, $(2, 0, \dots)$ ve $(1, 1, 0, \dots)$'dır. Demek ki ortalama $2$'dir. $n = 1$ için yalnızca $(2)$ vardır ve ortalama $1$'dir. Bu, @exr:lhaa-unitary-moments ile uyuşur.

$n \ge 2$ olsun. $\lambda = 2\theta_1$ için @eq:wint-un-dimension içinde yalnızca $(1, k)$ ikilileri $1$'den farklı çarpanlar verir ve $\dim V(\lambda) = \prod_{k=2}^n \frac{k + 1}{k - 1} = \frac{n(n + 1)}2$'dir. Bu $\dim S^2\mathbb{C}^n$'dir. $\lambda = \theta_1 + \theta_2$ için $k \ge 3$ olan $(1, k)$ ve $(2, k)$ ikilileri şunu verir:
$$ \prod_{k=3}^n \frac{k}{k - 1} \cdot \prod_{k=3}^n \frac{k - 1}{k - 2} = \frac n2\,(n - 1) = \dim\Lambda^2\mathbb{C}^n . $$
İki uzayın maksimal ağırlıkları $2\theta_1$ ve $\theta_1 + \theta_2$'dir. Demek ki bunlar $V(2\theta_1)$ ve $V(\theta_1 + \theta_2)$'yi içerir ve boyutlardan dolayı onlara eşittir.
:::

::: solution exr:wint-angle-densities
*$Sp(1)$*, $SU(2)$'ye izomorftur ve @ex:wint-so3, $[0, \pi]$ üzerinde $\frac2\pi\sin^2t$ verir. *$SO(3)$* aynı örnektedir: $[0, \pi]$ üzerinde $\frac1\pi(1 - \cos\theta)$.

*$SO(4)$.* Pozitif kökler $\theta_1 \pm \theta_2$'dir ve $|1 - e^{-ix}|^2 = 4\sin^2\frac x2$'dir. Demek ki
$$ J = 16\sin^2\tfrac{\theta_1 - \theta_2}2\,\sin^2\tfrac{\theta_1 + \theta_2}2 = 4(\cos\theta_1 - \cos\theta_2)^2 . $$
Weyl grubunun $4$ elemanı vardır. Demek ki $(-\pi, \pi]^2$ üzerindeki yoğunluk $\frac14 \cdot \frac{1}{4\pi^2}J = \frac{1}{4\pi^2}(\cos\theta_1 - \cos\theta_2)^2$'dir. Burada açı ikilisi, $W$ altındaki yörüngesinde rastgele seçilir. Bir test olarak, $(\cos\theta_1 - \cos\theta_2)^2$'nin simit üzerindeki ortalaması $\frac12 + \frac12 = 1$'dir.
:::

::: solution exr:wint-eight-eight
$V(1, 1)$'in $\nu$ ağırlıkları $(2, -1)$, $(-1, 2)$, $(1, 1)$, bunların negatifleri ve iki kez $(0, 0)$'dır. $\mu + \rho = (2, 2)$'yi ekler ve şunları elde ederiz:
$$ (4, 1), \; (1, 4), \; (3, 3), \; (0, 3), \; (3, 0), \; (1, 1), \; (2, 2) \text{ iki kez} . $$
Bunlardan ikisinin bir koordinatı $0$'dır ve hiçbir şey vermezler. $\rho = (1, 1)$ çıkarıldıktan sonra parçalar $V(3, 0)$, $V(0, 3)$, $V(2, 2)$, $V(0, 0)$ ve iki kez $V(1, 1)$'dir. Boyutlar $10 + 10 + 27 + 1 + 8 + 8 = 64$'tür.
:::

::: solution exr:wint-powers
$e_1, \dots, e_n$ standart taban olsun.

*$1 \le k \le n$ olan $\Lambda^k\mathbb{C}^n$.* $e_{i_1} \wedge \dots \wedge e_{i_k}$ çarpımlarının ağırlıkları, indisleri birbirinden farklı olan ve her biri bir kez geçen $\theta_{i_1} + \dots + \theta_{i_k}$'lerdir. $S_n$ grubu bunları geçişli olarak permüte eder, dolayısıyla bunlardan yalnızca biri baskındır: $\theta_1 + \dots + \theta_k$. Her indirgenemez parçanın baskın bir ağırlığı vardır. Bu ağırlık yalnızca bir kez geçer, dolayısıyla yalnızca bir parça vardır.

*$S^k\mathbb{C}^n$.* $e_i$'lerin derecesi $k$ olan tek terimlilerinin ağırlıkları, her biri bir kez olmak üzere, $m_i \ge 0$ ve $m_1 + \dots + m_n = k$ olan $m_1\theta_1 + \dots + m_n\theta_n$'lerdir. Maksimal olanı $k\theta_1$'dir. Demek ki $S^k\mathbb{C}^n$, $V(k\theta_1)$'i içerir. Üst satırı $(k, 0, \dots, 0)$ olan bir desende her satır $(p, 0, \dots, 0)$'dır ve ilk bileşenler $k \ge p_{n-1} \ge \dots \ge p_1 \ge 0$'ı sağlar. Komşuların farkları, toplamı $k$ olan, $\ge 0$ olan $n$ sayıdır. Demek ki $\binom{n + k - 1}k$ desen vardır. Bu, tek terimlilerin sayısıdır, dolayısıyla $S^k\mathbb{C}^n = V(k\theta_1)$'dir.
:::

::: solution exr:wint-sp2
@prop:mtor-classical gereğince pozitif kökler $\theta_1 - \theta_2$, $\theta_1 + \theta_2$, $2\theta_1$ ve $2\theta_2$'dir. Toplamlarının yarısı $\rho = 2\theta_1 + \theta_2$'dir. Ortonormal tabanı $\theta_1, \theta_2$ olan ve $W$'nin koruduğu iç çarpımı kullanırız. $\lambda + \rho = (\lambda_1 + 2, \lambda_2 + 1)$ için dört oran şunlardır:
$$ \frac{\lambda_1 - \lambda_2 + 1}1 , \quad \frac{\lambda_1 + \lambda_2 + 3}3 , \quad \frac{\lambda_1 + 2}2 , \quad \frac{\lambda_2 + 1}1 . $$
Çarpımları formüldür. Bu, $(1, 0)$ için $4$, $(1, 1)$ için $5$, $(2, 0)$ için $10$, $(2, 2)$ için $14$ ve $(2, 1)$ için $16$ verir. Birincisi $\mathbb{C}^4 = \mathbb{H}^2$'dir; boyutu $10$ olan ise, en büyük kökü $2\theta_1$ olan $\mathfrak{g}_{\mathbb{C}}$'dir.
:::

::: solution exr:wint-so5-so4
Grupların maksimal simidi aynıdır. $SO(5)$ için pozitif kökler $\theta_1 \pm \theta_2$, $\theta_1$ ve $\theta_2$'dir ve $\rho = \frac12(3\theta_1 + \theta_2)$'dir. Boyut formülü $\lambda = \theta_1$ için $\frac21 \cdot \frac32 \cdot \frac53 \cdot 1 = 5$, $\theta_1 + \theta_2$ için $1 \cdot \frac42 \cdot \frac53 \cdot 3 = 10$ verir. Bunlar $\mathbb{C}^5$ ve $\Lambda^2\mathbb{C}^5$'in maksimal ağırlıklarıdır, dolayısıyla $\mathbb{C}^5 = V(\theta_1)$ ve $\Lambda^2\mathbb{C}^5 = V(\theta_1 + \theta_2)$'dir.

$SO(4)$ altında $\mathbb{C}^5 = \mathbb{C}^4 \oplus \mathbb{C}$'dir, dolayısıyla $5 = 4 + 1$'dir. Ayrıca $\Lambda^2(\mathbb{C}^4 \oplus \mathbb{C}) = \Lambda^2\mathbb{C}^4 \oplus \mathbb{C}^4$'tür. $\Lambda^2\mathbb{C}^4$'ün ağırlıkları $\pm\theta_1 \pm \theta_2$ ve iki kez $0$'dır. $SO(4)$ için $\theta_1 + \theta_2$ ve $\theta_1 - \theta_2$'nin ikisi de maksimal ağırlıktır ve @exr:wint-dominant-lists gereğince iki temsilin de boyutu $3$'tür. Demek ki $10 = 3 + 3 + 4$'tür.
:::

::: solution exr:wint-zero-weight
$\lambda = (a + b, b, 0)$, $U(3)$'ün bir ağırlığı olsun. $SU(3)$ üzerinde bu, $a\omega_1 + b\omega_2$'dir. $U(3)$'ün bir $\mu$ ağırlığı, $SU(3)$'ün simidi üzerinde ancak ve ancak $\mu = (m, m, m)$ ise $0$'dır ve o zaman $3m = |\lambda| = a + 2b$'dir. Demek ki $a - b$, $3$'e bölünmüyorsa katlılık $0$'dır.

Şimdi $m = \frac13(a + 2b)$ bir tam sayı olsun ve önce $a \ge b$ olsun. Satırları $(a + b, b, 0)$, $(p, q)$, $(m)$ olan ve $p + q = 2m$'yi sağlayan desenleri sayarız. Koşullar $a + b \ge p \ge b \ge q \ge 0$ ve $p \ge m \ge q$'dur. $p = 2m - q$ ile bunların hepsi $0 \le q \le b$'den çıkar: $q \le b \le m$'dir, dolayısıyla $p \ge m \ge b$'dir; ayrıca $p \le 2m \le a + b$'dir, çünkü $a + b - 2m = \frac13(a - b) \ge 0$'dır. Demek ki $b + 1$ desen vardır. $V(a, b)$'nin duali $V(b, a)$'dır ve $0$ ağırlığının oradaki katlılığı aynıdır. Demek ki genel durumda katlılık $\min(a, b) + 1$'dir.
:::

::: solution exr:wint-quotient-group
$G/Z$'nin bir temsili, $G$'nin, üzerinde $Z$'nin birim dönüşüm olarak etki ettiği bir temsiliyle aynı şeydir ve değişmez alt uzayları aynıdır. Schur lemması gereğince $z \in Z$, $V(\lambda)$ üzerinde bir sayıyla etki eder. @cor:mtor-center gereğince $Z \subseteq T$'dir ve ağırlığı $\lambda$ olan bir vektör üzerinde bu sayı $e^\lambda(z)$'dir. Demek ki koşul, $Z$ üzerinde $e^\lambda = 1$ olmasıdır. $SU(3)$'ün merkezi için bu, Kısım 9.3'teki “Kendinizi sınayın” kutusunun üçüncü sorusudur: $a - b$, $3$'e bölünür. En küçük örneklerin boyutları $1$, $8$, $10$, $10$ ve $27$'dir.
:::

::: solution exr:wint-cartan-product
*Madde 1.* Çarpımın ağırlıkları, bir $\kappa \le \lambda$ ağırlığı ile bir $\kappa' \le \mu$ ağırlığının $\kappa + \kappa'$ toplamlarıdır. Demek ki hepsi $\le \lambda + \mu$'dür ve $\lambda + \mu$ yalnızca $\kappa = \lambda$ ve $\kappa' = \mu$ için, $1 \cdot 1$ katlılığıyla ortaya çıkar. Bir parçanın $\nu$ en yüksek ağırlığı çarpımın bir ağırlığıdır, dolayısıyla $\nu \le \lambda + \mu$'dür. Ağırlığı $\lambda + \mu$ olan vektör tek bir parçadadır. Bu parçanın en yüksek ağırlığı $\ge \lambda + \mu$'dür, dolayısıyla $\lambda + \mu$'dür. Her $V(\lambda + \mu)$ parçası bu ağırlığı kullanır, dolayısıyla yalnızca bir tane vardır.

*Madde 2.* Aşikâr temsilin katlılığı $\int \chi_\lambda\chi_\mu \, dg = \int \overline{\chi_{V(\lambda)^*}}\,\chi_\mu \, dg$'dir. @cor:pewe-characters gereğince bu, $V(\mu) \cong V(\lambda)^*$ ise $1$, değilse $0$'dır. Kısım 9.5'e göre birinci durum, $\mu$'nün $-\lambda$'nın yörüngesinin baskın elemanı olması demektir.
:::

::: solution exr:wint-multiplicity
$m(\kappa) = \dim V(\lambda)_\kappa$ yazın. $\chi_\lambda A_{\mu + \rho} = \sum_\nu n_\nu A_{\nu + \rho}$ fonksiyonu alternedir ve @lem:wint-alternating gereğince $n_\nu$, onun $e^{\nu + \rho}$'daki katsayısıdır. Çarpım $\sum_{w, \kappa} \det(w)\,m(\kappa)\,e^{\kappa + w(\mu + \rho)}$'dur. Demek ki
$$ n_\nu = \sum_{w \in W} \det(w)\,m\big( \nu + \rho - w(\mu + \rho) \big) = \sum_{w \in W} \det(w)\,m\big( w^{-1}(\nu + \rho) - (\mu + \rho) \big) , $$
çünkü $W$ katlılıkları korur. Şimdi determinantı aynı olan $w^{-1}$ yerine $w$ yazın.

Bütün $\mu + \kappa$'lar baskın ise @eq:wint-tensor içindeki her $A_{\mu + \kappa + \rho}$ terimi baskın bir ağırlığa aittir ve farklı $\kappa$'lar farklı ağırlıklar verir. Demek ki $n_{\mu + \kappa} = m(\kappa)$'dır.
:::

::: solution exr:wint-permutations
*Madde 1.* $n \ge k$ için @eq:wint-paths içindeki ağırlıklar $k$'nin bütün bölüntüleridir, çünkü $k$'nin bir bölüntüsünün en çok $k$ parçası vardır. Bütün sayıların bölüntülerinin sonlu formal toplamlarını düşünün. $U\lambda$, $\lambda$'dan bir parçaya $1$ ekleyerek elde ettiğimiz bölüntülerin toplamı olsun; burada yeni bir $1$ parçasına izin vardır. $D\lambda$, bir parçadan $1$ çıkararak elde ettiklerimizin toplamı olsun. O zaman $U^k(0) = \sum_{|\lambda| = k} f^\lambda\lambda$'dır.

$DU\lambda$ ile $UD\lambda$'yı karşılaştırın. $\mu \ne \lambda$ bunlardan birinde geçiyorsa $\mu$, bir parçasına $1$ eklenmiş ve başka bir parçasından $1$ çıkarılmış $\lambda$'dır. $e_i$, $i$ yerinde $1$, başka yerlerde $0$ olan dizi olsun; dolayısıyla $i \ne j$ olmak üzere $\mu = \lambda + e_i - e_j$'dir. İki adımın iki sırası da yalnızca bölüntülerden geçer. Çünkü $\lambda + e_i$ bir bölüntü değilse $\lambda_{i-1} = \lambda_i$'dir ve $\mu$'de $i$ bileşeni $i - 1$ bileşeninden büyük olurdu. $\lambda - e_j$ bir bölüntü değilse $\lambda_{j+1} = \lambda_j$'dir ve $\mu$'de $j + 1$ bileşeni $j$ bileşeninden büyük olurdu. Demek ki her $\mu \ne \lambda$'nın katsayısı iki toplamda da $1$'dir. $\lambda$'nın $DU\lambda$'daki katsayısı, $1$ ekleyebildiğimiz yerlerin sayısıdır. $\lambda$'nın pozitif parçalarının $r$ farklı değeri varsa bu $r + 1$'dir: her değerin ilk parçasında ve yeni bir parça olarak. $UD\lambda$'daki katsayı $r$'dir: her değerin son parçasında. Demek ki $DU - UD = 1$'dir.

Bundan, tümevarımla, $DU^k = U^kD + kU^{k-1}$ çıkar. $D(0) = 0$ olduğundan $DU^k(0) = kU^{k-1}(0)$ ve $D^kU^k(0) = k!\,(0)$ elde ederiz. Bölüntüleri ortonormal bir taban olarak alın. O zaman $D$, $U$'nun transpozudur ve
$$ \sum_{|\lambda| = k} (f^\lambda)^2 = \langle U^k(0), U^k(0) \rangle = \langle (0), D^kU^k(0) \rangle = k! . $$

*Madde 2.* $k = n + 1$ için $k$'nin yalnızca bir bölüntüsünün $n$'den çok parçası vardır, o da $(1, \dots, 1)$'dir ve onun için $f^\lambda = 1$'dir. Demek ki toplam $k! - 1$'dir. Bu, Rains'in teoremiyle uyuşur: uzunluğu $k$ olan bir artan alt dizisi yalnızca birim permütasyonun vardır.

*Madde 3.* $U(1) \times SU(2) \to U(2)$, $(c, u) \mapsto cu$ dönüşümü örten bir homomorfizmadır, dolayısıyla çarpımın Haar ölçüsünü $U(2)$'nin Haar ölçüsüne götürür. $|\operatorname{tr} cu| = |\operatorname{tr} u|$ olduğundan ve $\operatorname{tr} u$ gerçek olduğundan $M_k(2) = \int_{SU(2)} (\operatorname{tr} u)^{2k} \, du$'dur. @exr:sutw-catalan gereğince bu, Catalan sayısıdır.
:::

::: solution exr:wint-power-traces
*Madde 1.* $T$ üzerinde $p_j = \sum_i e^{j\theta_i}$'dir. $W$ grubu $\theta_i$'leri permüte eder, dolayısıyla $p_jA_\rho = \sum_{w, i} \det(w)\,e^{w\rho + jw\theta_i} = \sum_i A_{\rho + j\theta_i}$'dir. @prop:wint-schur önermesinin ispatındaki gibi $\rho$ yerine $\delta = (n - 1, \dots, 1, 0)$ alabiliriz. $\delta + j\theta_i$'de $n - i$ bileşeninin yerine $n - i + j$ gelir. $n - i + j \le n - 1$ ise bu sayı aynı zamanda başka bir bileşendir, bir transpozisyon, vektörü sabit bırakır ve alterne toplam $0$'dır. $n - i + j \ge n$ ise bütün bileşenler birbirinden farklıdır ve toplam, $\nu$'nün bileşenleri azalan sırada olmak üzere $\pm A_\nu$'dür. Farklı $i$'ler için $\nu$'ler farklıdır, çünkü $\delta$'nın tam olarak $n - i$ değerli bileşeni eksiktir. $i \le j$ koşulu $i$'nin $\min(j, n)$ değeri için geçerlidir. Demek ki @lem:wint-alternating gereğince
$$ \int_{U(n)} |p_j|^2 \, dg = \frac{1}{|W|}\int_T |p_jA_\rho|^2 \, dt = \min(j, n) . $$

*Madde 2.* $c \in U(1)$ için $p_j(cg) = c^jp_j(g)$'dir. Demek ki $p_j\overline{p_k}$'nin $m$ ortalaması her $c \in U(1)$ için $m = c^{j - k}m$'yi sağlar ve $j \ne k$ için $m = 0$'dır.

*Madde 3.* $Z$'nin yoğunluğu $\frac1\pi e^{-|z|^2}$'dir. $s = |z|^2$ olmak üzere kutupsal koordinatlarda $|Z|^{2k}$'nin ortalaması $\int_0^\infty s^ke^{-s} \, ds = k!$'dir. @exr:wint-permutations alıştırmasının 1. maddesine göre bu, $n \ge k$ için $M_k(n)$'dir.
:::

::: solution exr:wint-count
$292$ tane vardır. `examples/G12/weyl` paketinin `Count` fonksiyonu, $\frac12(a + 1)(b + 1)(a + b + 2) \le 1000$ olan bütün $(a, b)$ ikililerini dolaşır. Boyut $a$ ile ve $b$ ile büyür, dolayısıyla arama sona erer. $100$ sınırı için sayı $50$'dir.
:::

::: solution exr:wint-even
$a$ ya da $b$ tek sayı ise $a + 1$ ya da $b + 1$ çift sayıdır. İkisi de çift sayı ise $a + b + 2$ çift sayıdır.

```lean
import Mathlib.Algebra.Group.Nat.Even
import Mathlib.Tactic.Tauto

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  have h : Even 2 := ⟨1, rfl⟩
  simp only [Nat.even_mul, Nat.even_add, Nat.not_even_one, h]
  tauto
```
:::
