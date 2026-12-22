---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/solutions.md
source_hash: "d1fa38e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bpq-opening
1. $30 = 2 \cdot 3 \cdot 5$ ve $42 = 2 \cdot 3 \cdot 7$ mertebeleri. Bir sonraki $60$'tır.
2. $g = (1\ 2)(3\ 4)$'ün sınıfında $1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$ karakterleri $1, 1, 2, -1, -1$ değerlerini alır. Demek ki $\sum_\chi \chi(1)\chi(g) = 1 + 1 + 4 - 3 - 3 = 0$ olur. $3 \nmid \chi(1)$ olan karakterler $1$, $\operatorname{sgn}$ ve $\chi_2$'dir ve üçü için de $|\chi(g)| = \chi(1)$'dir.
3. A3, @prop:act-p-group-center gereğince $Z(G) \ne 1$'dir. $Z(G) \ne G$ ise bu, $1$'den ve $G$'den farklı bir normal alt gruptur. $Z(G) = G$ ise $G$ değişmelidir ve mertebesi $p$ olan bir alt grup normaldir; $a \ge 2$ olduğundan da bu alt grup ne $1$ ne de $G$'dir.
:::

::: answer chk:bpq-integers
1. $x = \sqrt 2 + i$ olsun. O zaman $(x - \sqrt 2)^2 = -1$, dolayısıyla $x^2 + 3 = 2\sqrt 2\,x$ olur. Kare almak $x^4 + 6x^2 + 9 = 8x^2$ verir, dolayısıyla $x^4 - 2x^2 + 9 = 0$ olur.
2. Evet: $\frac{3 + \sqrt 5}{2}$, $x^2 - 3x + 1$'in bir köküdür. Hayır: $\frac{1 + \sqrt 3}{2}$'nin minimal polinomu $x^2 - x - \frac12$'dir ve bunun katsayılarından biri tam sayı değildir; dolayısıyla @prop:bpq-rational önermesinin 1. maddesi gereğince bu sayı bir cebirsel tam sayı değildir.
3. O zaman $\chi(g) = \frac32$, @prop:bpq-character-values gereğince rasyonel bir cebirsel tam sayıdır, dolayısıyla @prop:bpq-rational gereğince bir tam sayıdır. Ama $\frac32$ bir tam sayı değildir.
:::

::: answer chk:bpq-degrees
1. $\omega_{\chi_4} = 1, 0, 5, -3, -3$'tür, çünkü $15 \cdot 0/4 = 0$, $20 \cdot 1/4 = 5$ ve $12 \cdot (-1)/4 = -3$'tür.
2. $3$ derecesi olanaklıdır: $3 \mid 12$ ve $9 < 12$'dir, $A_4$'ün de böyle bir karakteri vardır. $4$ derecesi olanaklı değildir, çünkü $4^2 > 12$, @cor:chor-sum-squares ile çelişir.
3. @cor:bpq-center-degree gereğince her derece $4$'ü böler. Her $z \in Z(G)$, mutlak değeri $1$ olan bir skaler olarak etki eder (@cor:rgal-center-scalar), dolayısıyla $|\chi(z)| = \chi(1)$ ve $1 = \langle \chi, \chi \rangle \ge |Z(G)|\chi(1)^2/|G|$ olur. Demek ki $\chi(1)^2 \le 4$'tür ve dereceler $1$ ya da $2$'dir.
:::

::: answer chk:bpq-class-lemma
1. Yoldaşlar $(1 + i)/2$ ve $(1 - i)/2$'dir ve polinomları $x^2 - x + \frac12$'dir. $\alpha$ bir cebirsel tam sayı olsaydı @thm:bpq-ring gereğince $\alpha^8 = (i/2)^4 = \frac1{16}$ da bir cebirsel tam sayı olurdu. Bu, @prop:bpq-rational ile çelişir. Demek ki $\alpha$ bir cebirsel tam sayı değildir.
2. $(1\ 2)(3\ 4)$'ün büyüklüğü $3$ olan sınıfında $2$ derecesinin hücresinde $2$ vardır. $(1\ 2\ 3)$'ün büyüklüğü $8$ olan sınıfında, derecesi $3$ olan iki karakterin hücrelerinde $0$ vardır.
3. Hayır. $\gcd(12, 5) = 1$ olduğundan @thm:bpq-class-lemma $\chi(g) = 0$ ya da $|\chi(g)| = 5$ verir.
:::

::: answer chk:bpq-milestone
1. $72 = 2^3 \cdot 3^2$, $100 = 2^2 \cdot 5^2$ ve $200 = 2^3 \cdot 5^2$'yi kapsar. $120 = 2^3 \cdot 3 \cdot 5$'i ve $360 = 2^3 \cdot 3^2 \cdot 5$'i kapsamaz; $A_6$'nın mertebesi $360$'tır ve $A_6$ basittir.
2. $3$ ve $8 = 2^3$ büyüklükleri asal kuvvetlerdir. Büyüklüğü $3$ olan sınıf ile $1$ birlikte $V_4$'ü oluşturur. Büyüklüğü $8$ olan sınıf, $A_4$'ü üreten $3$-devirlerden oluşur.
3. $g \in Z(Q)$ için $Q$'nun tamamı $g$ ile değişmelidir, dolayısıyla $|C|$, $[G : Q] = p^a$'yı böler. $q$ mertebeli keyfî bir eleman için sınıfın büyüklüğü $q$'nun bir katı olabilir ve o zaman bir asal kuvvet olmak zorunda değildir.
:::

::: answer chk:bpq-frobenius
1. $D_5$, bir beşgenin beş köşesi üzerinde etki eder. Bir yansıma tek bir köşeyi sabit bırakır, $1$'den farklı bir dönme hiçbir köşeyi sabit bırakmaz. Demek ki $1$'den farklı hiçbir eleman iki noktayı sabit bırakmaz ve $D_5$, $H$ bir köşenin $\langle s \rangle$ sabitleyeni olmak üzere bir Frobenius grubudur. Çekirdek, $C_5$ dönme grubudur.
2. Hayır. $H = S_3$, $4$'ün sabitleyeni ve $g = (3\ 4) \notin H$ olsun. $gHg^{-1}$ grubu $3$'ün sabitleyenidir ve $(1\ 2)$ her ikisindedir.
3. $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 3\ 2)$'nin sınıflarında $\theta_\psi = 1, 1, \omega, \omega^2$'dir. Bu, çekirdeği $V_4$ olan bir doğrusal karakterdir.
:::

## Alıştırmalar

::: solution exr:bpq-golden
$\varphi = (1 + \sqrt 5)/2$ sayısı $x^2 - x - 1$'in bir köküdür. $\frac12$ sayısı rasyoneldir ve bir tam sayı değildir, dolayısıyla @prop:bpq-rational gereğince bir cebirsel tam sayı değildir. $\beta = (1 + \sqrt 5)/4$ için $(4\beta - 1)^2 = 5$ buluruz, dolayısıyla $\beta$, $x^2 - \frac12x - \frac14$'ün bir köküdür. $\beta$ irrasyonel olduğundan bu polinom $\mathbb{Q}$ üzerinde indirgenemezdir, dolayısıyla $\beta$'nın minimal polinomudur. Katsayılarından bazıları tam sayı değildir, dolayısıyla @prop:bpq-rational önermesinin 1. maddesi gereğince $\beta$ bir cebirsel tam sayı değildir.
:::

::: solution exr:bpq-order-15
@thm:bpq-degree-divides gereğince her derece $15$'i böler ve @cor:chor-sum-squares gereğince karesi en çok $15$'tir. Demek ki dereceler $1$ ve $3$'tür. $\ell$ doğrusal karakterlerin, $k$ da derecesi $3$ olanların sayısı olsun. O zaman $15 = \ell + 9k$ olur. @prop:rgal-linear-abelianization gereğince $\ell$, değişmeli $G/G'$ grubunun doğrusal karakterlerinin sayısıdır; bu da @thm:rgal-abelian-degree-one gereğince $[G : G']$'dür. Demek ki $\ell$, $15$'i böler. Burada $k = 1$, $15$'i bölmeyen $\ell = 6$'yı verir. Demek ki $k = 0$, $\ell = 15$ ve $G' = 1$ olur.
:::

::: solution exr:bpq-order-8
$p = 2$ ile @cor:bpq-order-p2, $p^2 = 4$ doğrusal karakter ve derecesi $p = 2$ olan $p - 1 = 1$ karakter verir. Demek ki dereceler $1, 1, 1, 1, 2$'dir ve $4 \cdot 1 + 4 = 8$ olur. Bölüm 4'teki $D_4$ ve $Q_8$ tablolarının dereceleri bunlardır.
:::

::: solution exr:bpq-determinant
$m$, $m_i$'lerin sütun vektörü ve $A = (a_{ij})$ olsun. O zaman $(\alpha I - A)m = 0$ olur. $1 \in M$, $m_i$'lerin tam sayı katsayılı bir bileşimi olduğundan en az bir $m_i \ne 0$'dır, dolayısıyla $m \ne 0$ olur. Çekirdeğinde sıfırdan farklı bir vektör bulunan bir kare matrisin determinantı $0$'dır, dolayısıyla $\det(\alpha I - A) = 0$ olur. $f(x) = \det(xI - A)$'yı Leibniz formülüyle açın. Her terim, $x\delta_{ij} - a_{ij}$ elemanlarının bir çarpımıdır, dolayısıyla $f \in \mathbb{Z}[x]$ olur. Yalnızca köşegen elemanlarının çarpımının derecesi $r$'dir, dolayısıyla $f$, derecesi $r$ olan monik bir polinomdur. Demek ki $\alpha$, monik $f$ polinomunun bir köküdür.
:::

::: solution exr:bpq-rational-root
$\gcd(a, b) = 1$ ve $b \ge 1$ olmak üzere $\alpha = a/b$, $c_i \in \mathbb{Z}$ olan $x^n + c_{n-1}x^{n-1} + \dots + c_0$'ın bir kökü olsun. $b^n$ ile çarpın:
$$ a^n = -b\bigl(c_{n-1}a^{n-1} + c_{n-2}a^{n-2}b + \dots + c_0b^{n-1}\bigr) . $$
Demek ki $b \mid a^n$ olur. Bir $r$ asalı $b$'yi bölüyorsa $r \mid a^n$ ve $r \mid a$ olur; bu, $\gcd(a, b) = 1$ ile çelişir. Demek ki $b = 1$'dir ve $\alpha = a$ bir tam sayıdır.
:::

::: solution exr:bpq-order-p3
A3, @prop:act-p-group-center gereğince $Z(G) \ne 1$'dir; ayrıca $Z(G) \ne G$'dir. $|Z(G)| = p^2$ olduğunu varsayın. O zaman $G/Z(G)$'nin mertebesi $p$'dir ve bir $xZ(G)$ tarafından üretilir. $G$'nin her elemanı, $z \in Z(G)$ olmak üzere $x^iz$'dir ve böyle iki eleman birbiriyle değişmelidir. Demek ki $G$ değişmelidir; bu ise yanlıştır. Demek ki $|Z(G)| = p$ ve $[G : Z(G)] = p^2$ olur.

Her $z \in Z(G)$, @cor:rgal-center-scalar gereğince bir $c$ skaleri olarak etki eder ve $z$'nin mertebesi sonlu olduğundan $|c| = 1$'dir. Demek ki $|\chi(z)| = \chi(1)$ ve
$$ 1 = \langle \chi, \chi \rangle \ge \frac{1}{|G|}\sum_{z \in Z(G)} |\chi(z)|^2 = \frac{|Z(G)|\,\chi(1)^2}{|G|} . $$
Demek ki $\chi(1)^2 \le [G : Z(G)] = p^2$ olur. @cor:bpq-center-degree gereğince $\chi(1)$, $p^2$'yi böler, dolayısıyla $\chi(1) \in \{1, p\}$ olur.
:::

::: solution exr:bpq-mobius
$\gcd(a, b) = 1$ olsun ve $\varepsilon$ ile $\eta$ sırasıyla ilkel $a$. ve $b$. birim kökleri olsun. $(\varepsilon\eta)^k = 1$ ise $\varepsilon^k = \eta^{-k}$ hem bir $a$. hem de bir $b$. birim köküdür, dolayısıyla mertebesi $\gcd(a, b) = 1$'i böler. Demek ki $a \mid k$ ve $b \mid k$ olur ve $\varepsilon\eta$ bir ilkel $ab$. birim köküdür. Aynı argüman, $\varepsilon\eta = \varepsilon'\eta'$ eşitliğinin $\varepsilon = \varepsilon'$ ve $\eta = \eta'$ olmasını zorunlu kıldığını gösterir. $\omega$ bir ilkel $ab$. birim kökü olsun ve $ua + vb = 1$ olan $u, v$ seçin. O zaman $\omega = \omega^{vb}\omega^{ua}$ olur. Burada $\omega^b$'nin mertebesi $a$'dır ve $v$, $a$ ile aralarında asaldır, dolayısıyla $\omega^{vb}$ bir ilkel $a$. birim köküdür. Aynı şekilde $\omega^{ua}$ bir ilkel $b$. birim köküdür. Demek ki $(\varepsilon, \eta) \mapsto \varepsilon\eta$ birebir örten bir dönüşümdür ve $r_{ab}(1) = r_a(1)r_b(1)$ olur.

Bütün $m$. birim köklerinin toplamı $m = 1$ için $1$, $m > 1$ için $0$'dır. İlkel $p^e$. birim kökleri, $p^{e-1}$. birim kökü olmayan $p^e$. birim kökleridir. Demek ki $r_p(1) = 0 - 1 = -1$ ve $e \ge 2$ için $r_{p^e}(1) = 0 - 0 = 0$ olur. Şimdi $n$'yi asal kuvvetlerin çarpımı olarak yazın ve ilk paragrafı kullanın.
:::

::: solution exr:bpq-pq
@thm:bpq-degree-divides gereğince her derece $pq$'yu böler ve karesi en çok $pq < q^2$'dir. Demek ki dereceler $1$ ve $p$'dir. $\ell$ doğrusal karakterlerin, $k$ da derecesi $p$ olanların sayısı olsun. O zaman $pq = \ell + kp^2$ olur ve $\ell = [G : G']$, @exr:bpq-order-15 alıştırmasındaki gibi $pq$'yu böler. $\ell = p(q - kp)$ olduğundan $p \mid \ell$, dolayısıyla $\ell = p$ ya da $\ell = pq$ olur. $\ell = p$ ise $q - kp = 1$ ve $p \mid q - 1$ olur; bu durum dışlanmıştır. Demek ki $\ell = pq$ ve $G' = 1$ olur. A3'teki Cauchy teoremi gereğince $G$'nin, mertebesi $p$ olan bir $x$ ve mertebesi $q$ olan bir $y$ elemanı vardır. Bunlar birbiriyle değişmelidir, dolayısıyla $xy$'nin mertebesi $pq$'dur ve $G$ devirlidir.
:::

::: solution exr:bpq-half-sums
$\eta = \varepsilon$ ise ortalama $\varepsilon$'dur. $\eta = -\varepsilon$ ise $0$'dır. İkisi de cebirsel tam sayıdır.

Tersine, $\xi = \varepsilon\eta^{-1}$ ve $\beta = (1 + \xi)/2$ olsun; o zaman $(\varepsilon + \eta)/2 = \eta\beta$ olur. $\eta\beta$ bir cebirsel tam sayı ise @thm:bpq-ring gereğince $\beta = \eta^{-1}(\eta\beta)$ da bir cebirsel tam sayıdır. $\beta$ sayısı $1$ ve $\xi$ $n$. birim köklerinin ortalamasıdır ve yoldaşları $\beta_j = (1 + \xi^j)/2$'dir. $\xi = 2\beta - 1$ olduğundan
$$ \beta_j = \frac{1 + (2\beta - 1)^j}{2} = \frac{1 + (-1)^j}{2} + \sum_{i=1}^j \binom{j}{i}2^{i-1}(-1)^{j-i}\beta^i . $$
İlk terim $0$ ya da $1$'dir, dolayısıyla $\beta_j \in \mathbb{Z}[\beta]$ olur. @thm:bpq-ring gereğince $\mathbb{Z}[\beta]$'nın her elemanı bir cebirsel tam sayıdır. @lem:bpq-average gereğince $\beta = 0$ ya da $|\beta| = 1$ olur. $\beta = 0$ ise $\xi = -1$'dir. $|1 + \xi| = 2$ ise $\xi = 1$'dir. Demek ki $\eta = \pm\varepsilon$ olur.
:::

::: solution exr:bpq-frobenius-count
$h \in H$ ve $x \in N$, ikisi de $1$'den farklı ve $hx = xh$ olsun. O zaman $h = xhx^{-1} \in H \cap xHx^{-1}$ olur. $N \cap H = 1$ olduğundan $x \notin H$, dolayısıyla $H \cap xHx^{-1} = 1$'dir; bu bir çelişkidir. @thm:bpq-frobenius-kernel gereğince $N$ normaldir, dolayısıyla $H$, $N \setminus \{1\}$ üzerinde eşleme ile etki eder. Her noktanın sabitleyeni $1$'dir, dolayısıyla her yörüngede $|H|$ eleman vardır ve $|H|$, $|N| - 1$'i böler. $S_3$, $A_4$ ve $F_{20}$ için $(|H|, |N| - 1)$ ikilileri $(2, 2)$, $(3, 3)$ ve $(4, 4)$'tür.
:::

::: solution exr:bpq-compute
`examples/A8/algint/algint_test.go` içindeki `TestS5` ve `TestGL2F3` testleri bunu `Central` ve `ClassLemma` ile yapar. $S_5$ için, büyüklükleri $1, 10, 20, 15, 30, 20, 24$ olan $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ ve $5$ tiplerindeki sınıflarda, $1, 1, 4, 4, 5, 5, 6$ dereceleri için $\omega$'nın satırları şunlardır:
$$ \begin{gathered} 1, 10, 20, 15, 30, 20, 24; \quad 1, -10, 20, 15, -30, -20, 24; \\ 1, 5, 5, 0, 0, -5, -6; \quad 1, -5, 5, 0, 0, 5, -6; \quad 1, 2, -4, 3, -6, 4, 0; \\ 1, -2, -4, 3, 6, -4, 0; \quad 1, 0, 0, -5, 0, 0, 4 . \end{gathered} $$
Hepsi tam sayıdır. Hücreler şunlardır: büyüklüğü $15$ olan $2^2\,1$ sınıfında $4$ derecesi, iki kez; büyüklüğü $24$ olan $5$ sınıfında $5$ derecesi, iki kez. Her birinde $0$ vardır. Son satır $5$-devirler üzerinde $\omega = 24 \cdot 1/6 = 4$ verir.

$\mathrm{GL}_2(\mathbb{F}_3)$ için, mertebeleri $1, 2, 4, 3, 6, 2, 8, 8$ olan elemanların büyüklükleri $1, 1, 6, 8, 8, 12, 6, 6$ olan sınıflarında, derecesi $2$ olan sadık karakterler $\omega = 1, -1, 0, -4, 4, 0, \pm 3i\sqrt 2, \mp 3i\sqrt 2$ verir ve öteki değerler tam sayıdır. Dört hücre, büyüklüğü $8$ olan iki sınıfta derecesi $3$ olan iki karakterin hücreleridir ve her birinde $0$ vardır.
:::

::: solution exr:bpq-lean
```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) :=
  ((ρ.isIntegral_character g).mul (ρ.isIntegral_character h)).add
    (ρ.isIntegral_character (g * h))
```
`Representation.isIntegral_character` lemması, herhangi bir $k$ cismi ve herhangi bir sonlu grup için, her değerin $\mathbb{Z}$ üzerinde integral olduğunu verir. Sonra `IsIntegral.mul` ve `IsIntegral.add`, integral elemanlar kümesinin çarpma ve toplama altında kapalı olduğunu verir.
:::

::: solution exr:bpq-kronecker
$s$, $n$ ile aralarında asal olan $j$'lerin sayısı, $\alpha_j = c(\zeta^j)$ olsun. $m \ge 1$ için $\alpha^m = c(\zeta)^m$ sayısının, $c(x)^m$ polinomuna göre yoldaşları $\alpha_j^m$'lerdir. @lem:bpq-average lemmasının ispatındaki gibi $P_m(x) = \prod_j (x - \alpha_j^m)$ polinomunun katsayıları @lem:bpq-galois-average gereğince rasyoneldir. @thm:bpq-ring gereğince bunlar cebirsel tam sayılardır, dolayısıyla tam sayılardır. $x^{s-k}$'nin katsayısı, mutlak değeri en çok $1$ olan sayıların $\binom{s}{k}$ tane çarpımının bir toplamıdır, dolayısıyla mutlak değeri en çok $\binom{s}{k}$'dir. Demek ki yalnızca sonlu sayıda $P_m$ polinomu ortaya çıkar ve bunların kökleri sonlu bir $R$ kümesi oluşturur. Her $\alpha^m$, $R$'dedir, dolayısıyla $m < m'$ olan en az bir $m, m'$ ikilisi için $\alpha^m = \alpha^{m'}$ olur. $\alpha \ne 0$ olduğundan $\alpha^{m' - m} = 1$'dir.
:::

::: solution exr:bpq-class-center
$\rho$'nun karakteri $\chi$ olsun. @thm:bpq-class-lemma gereğince $|\chi(g)| = \chi(1)$'dir, dolayısıyla @prop:chor-basic önermesinin 4. maddesi gereğince $\rho(g) = cI$ olur. Her $h \in G$ için $\rho(ghg^{-1}h^{-1}) = cI\rho(h)c^{-1}I\rho(h)^{-1} = I$'dır. Demek ki $ghg^{-1}h^{-1} \in K$'dir ve $gK$ her $hK$ ile değişmelidir.

$G$ basit ve değişmeli olmayan bir grup, $\chi \ne 1$ olsun. O zaman $K$, $G$'den farklı bir normal alt gruptur, dolayısıyla $K = 1$ olur. $\chi(g) \ne 0$ ise $g$, $G$'den farklı bir normal alt grup olan $Z(G)$'dedir, dolayısıyla $g = 1$ olur. $A_5$'te @fig:bpq-a5-check içindeki beş hücrede, bunun öngördüğü gibi, $0$ vardır.
:::

::: solution exr:bpq-minimal-normal
@thm:bpq-burnside gereğince $G$ çözülebilirdir; A3, @thm:solv-closure gereğince $N$ de öyledir. $x \in G$ ile eşleme $N$'yi $N$ üzerine ve komütatörleri komütatörlere götürür, dolayısıyla $N'$'yü $N'$ üzerine götürür ve $N'$, $G$'de normaldir. $N \ne 1$ çözülebilir olduğundan $N' \ne N$'dir. Minimallik gereğince $N' = 1$'dir, dolayısıyla $N$ değişmelidir.

$r \in \{p, q\}$, $|N|$'yi bölsün. $N$ değişmeli olduğundan, $N$'nin mertebesi $r$'nin bir kuvveti olan elemanları bir alt grup oluşturur. $G$ ile eşleme onu kendisine götürür ve Cauchy teoremi gereğince bu alt grup $1$ değildir. Demek ki $N$'nin kendisidir ve $N$ bir $r$-grubudur. Aynı şekilde $x^r = 1$ olan $x \in N$ elemanları, $G$'nin $1$'den farklı bir normal alt grubunu oluşturur, dolayısıyla $N$'yi doldurur ve $1$'den farklı her elemanın mertebesi $r$'dir.
:::

::: solution exr:bpq-frobenius-abelian
$H$ değişmeli olduğundan her $\psi \in \operatorname{Irr}(H)$ doğrusaldır (@thm:rgal-abelian-degree-one), dolayısıyla $\theta_\psi(1) = 1$ olur. $\psi, \psi'$ için hem $\theta_\psi\theta_{\psi'}$ hem $\theta_{\psi\psi'}$, $N$ üzerinde $1$'dir ve $h \ne 1$ olan $h \in H$'nin her eşleniğinde $\psi(h)\psi'(h)$ değerini alır. Her eleman $N$'de ya da $H$'nin bir eşleniğindedir, dolayısıyla iki fonksiyon aynıdır. $\theta_\psi$'nin $H$'ye kısıtlaması $\psi$'dir, dolayısıyla $\psi \mapsto \theta_\psi$ birebirdir. $G = NH$ ve $N \cap H = 1$ olduğundan $H$'den $G/N$'ye giden $h \mapsto hN$ dönüşümü örtendir ve çekirdeği $1$'dir, dolayısıyla $G/N \cong H$ olur. $F_{20}$ ve $\psi_k(x \mapsto 2x) = i^k$ için, $1$, $x + 1$, $4x$, $2x$ ve $3x$'in sınıflarında
$$ \theta_{\psi_k} = 1, 1, (-1)^k, i^k, (-i)^k \qquad (k = 0, 1, 2, 3), $$
olur; bunlar Bölüm 5'in dört doğrusal karakteridir.
:::

::: solution exr:bpq-tate
$\rho_m(g_1, \dots, g_m) = \rho(g_1) \otimes \dots \otimes \rho(g_m)$ olsun. Karakteri $\chi(g_1)\cdots\chi(g_m)$'dir ve bu, @prop:ctab-direct-product ile $m$ üzerinde tümevarım gereğince indirgenemezdir. @cor:rgal-center-scalar gereğince her $z \in Z$, $\lambda(z)I$ olarak etki eder ve $\lambda(zz') = \lambda(z)\lambda(z')$ olur. $z_1 \cdots z_m = 1$ olan $D$ alt grubundaki $(z_1, \dots, z_m)$ için
$$ \rho_m(z_1, \dots, z_m) = \lambda(z_1)\cdots\lambda(z_m)I = \lambda(z_1 \cdots z_m)I = I . $$
$D$ alt grubu merkezîdir, dolayısıyla normaldir ve $\rho_m$, $G^m/D$'nin aynı görüntülü bir temsilini tanımlar. Bu temsil indirgenemezdir, çünkü değişmez alt uzayları aynıdır. Derecesi $d^m$'dir ve $|G^m/D| = |G|^m/|Z|^{m-1} = [G : Z]^m|Z|$'dir. @thm:bpq-degree-divides gereğince $d^m$, $[G : Z]^m|Z|$'yi böler.

$t = [G : Z]$ olsun ve $t/d = u/v$'yi en sade biçimde yazın. O zaman her $m$ için $[G : Z]^m|Z|/d^m = (u/v)^m|Z|$ bir tam sayıdır, dolayısıyla her $m$ için $v^m$, $|Z|$'yi böler. Demek ki $v = 1$'dir ve $d$, $t$'yi böler.
:::

::: solution exr:bpq-matsuyama
1. Bir has alt grubun mertebesi $p^{a'}q^{b'} < |G|$'dir, dolayısıyla çözülebilirdir. $1 \ne N \ne G$ normal olsaydı aynı nedenle $N$ ve $G/N$ çözülebilir olurdu; A3, @thm:solv-closure gereğince $G$ de çözülebilir olurdu. Demek ki $G$ basittir; ayrıca $G \ne 1$'dir. Değişmeli bir grup çözülebilirdir, dolayısıyla $G$ değişmeli değildir. $a = 0$ ise A3, @prop:act-p-group-center gereğince $Z(G) \ne 1$, dolayısıyla $Z(G) = G$ olur ve $G$ değişmelidir; bu ise yanlıştır. Demek ki $a \ge 1$'dir ve aynı şekilde $b \ge 1$'dir.
2. Lagrange teoremi gereğince $P \cap Q = 1$'dir. $x, x' \in P$ ve $y, y' \in Q$ olmak üzere $xy = x'y'$ ise $x'^{-1}x = y'y^{-1} \in P \cap Q$, dolayısıyla $x = x'$ ve $y = y'$ olur. Demek ki $PQ$'nun $|P||Q| = |G|$ elemanı vardır.
3. $Q \le C_G(g)$ olduğundan $|C| = [G : C_G(g)]$, $p^a$'yı böler. $|C| = 1$ ise $Z(G) \ne 1$, dolayısıyla $Z(G) = G$ olur; bu ise yanlıştır. Demek ki $k \ge 1$ olmak üzere $|C| = p^k$'dir. 2\. madde gereğince her $y \in G$, $x \in P$ ve $q \in Q$ olmak üzere $xq$'dur ve $ygy^{-1} = xqgq^{-1}x^{-1} = xgx^{-1}$ olur. Demek ki $C = \{xgx^{-1} : x \in P\}$'dir.
4. $C$ tarafından üretilen alt grup normaldir ve $1$ değildir, dolayısıyla $G$'dir. 3\. madde gereğince üreteçleri, $x \in P$ olan $xgx^{-1}$'lerdir. $|C| > 1$ olduğundan $C_G(g) \ne G$'dir, dolayısıyla 1. madde gereğince çözülebilirdir ve $Q$'yu içerir.
:::
