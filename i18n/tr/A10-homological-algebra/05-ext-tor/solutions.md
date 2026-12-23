---
title: "Çözümler"
source: content/A10-homological-algebra/05-ext-tor/solutions.md
source_hash: "30571dd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exto-opening
1. $\mathbb{Z}/5$ üzerinde $6$ ile çarpma birim dönüşümdür, dolayısıyla çekirdeği $0$'dır. $\operatorname{Hom}(\mathbb{Z}/5, \mathbb{Z}/6) = 0$'dır, dolayısıyla koçekirdeği de $0$'dır.
2. $\mathbb{Z}/6$ üzerinde $6$ ile çarpma $0$'dır, dolayısıyla çekirdeğin $6$ elemanı vardır. $\operatorname{Hom}(\mathbb{Z}/6, \mathbb{Z}/6)$'nın $6$ elemanının hepsi yitirilir. $g = 1$ için $E$ grubu, $6$ modülünde $y \equiv a$ olan $(y, a)$ çiftlerinden oluşur, dolayısıyla $E \cong \mathbb{Z}$'dir.
:::

::: answer chk:exto-tor
1. ${}_{12}(\mathbb{Z}/8) \oplus {}_{12}\mathbb{Z} \cong \mathbb{Z}/4$'tür.
2. $0 \to I \to R \to R/I \to 0$ ve $N = R/J$ için @eq:exto-tor-long-first dizisini kullanın. Grup, $I \otimes_R R/J = I/IJ \to R/J$'nin çekirdeğidir ve bu $(I \cap J)/IJ$'dir.
3. $0$ derecesindeki $M$, $M$'nin bir düz çözülümüdür. @thm:exto-tor-balance teoremini kullanın.
:::

::: answer chk:exto-ext
1. Birinci grup $(\mathbb{Z}/18)/12(\mathbb{Z}/18) \cong \mathbb{Z}/6$'dır. İkincisi $\mathbb{Z}/6 \oplus \mathbb{Z}/18$'dir.
2. İlk gruplar bütün $i \geq 0$ için $\mathbb{Z}/2$'dir, çünkü @ex:exto-tor-z4 örneğindeki çözülüm için $\operatorname{Hom}(P, \mathbb{Z}/2)$'nin bütün dönüşümleri $0$'dır. İkincisi için $\operatorname{Hom}(P, \mathbb{Z}/4)$, işaretler farkıyla, $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \cdots$'dir. Demek ki grup $i = 0$ için $\mathbb{Z}/2$, $i > 0$ için $0$'dır.
3. Bölünebilir bir grup injektiftir (@thm:injf-pid-divisible). Kendisinin injektif çözülümüdür.
:::

::: answer chk:exto-extensions
1. $\gcd(6, 4) = 2$ sınıf vardır. $k = 0$ için grup $\mathbb{Z}/6 \oplus \mathbb{Z}/4$'tür. $k = 1$ için $\gcd(6, 4, 1) = 1$'dir, dolayısıyla grup $\mathbb{Z}/24$'tür.
2. $2$ sınıfı. Genişleme, $\pm 1 \in \operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}) = \mathbb{Z}/6$ sınıfının $g$ boyunca geri çekmesidir. Çözülümler üzerinde $g$, $0$ derecesinde $3$'e ve $1$ derecesinde $2$'ye kaldırılır, çünkü $3 \cdot 4 = 6 \cdot 2$'dir. Demek ki $g^\ast$, $1$'i $2$'ye gönderir.
3. $\operatorname{Ext}^1(A, B) = 0$'dır, dolayısıyla $B$ ile her genişleme parçalanır ve $E \cong A \oplus B$'dir.
:::

::: answer chk:exto-yoneda
1. Tamlık gereğince $B \to X_1$, sıfır dönüşümünün çekirdeğine, yani $X_1$'e bir izomorfizmadır ve $X_0 \to A$ bir izomorfizmadır. $A$'nın birim dönüşümü $X_0$'a kaldırılır, dolayısıyla ilk bağlantı morfizması onun üzerinde $0$'dır ve $c(X) = 0$'dır.
2. $\operatorname{Ext}_{\mathbb{Z}}^2(A, B) = 0$'dır, dolayısıyla bir tek sınıf vardır.
3. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$. @ex:exto-algebras örneğindeki gibi $P_2 \to \mathbb{Z}/2$ genişletme dönüşümü kaldırmanın bir parçasıdır ve bir kosınır değildir, çünkü $\operatorname{Hom}(P, \mathbb{Z}/2)$'nin bütün diferansiyelleri $0$'dır.
:::

::: answer chk:exto-koszul
1. $e_1, e_2, e_3$ ve $e_{12}, e_{13}, e_{23}$ tabanlarında matrisler şunlardır:
$$ \begin{pmatrix} a & b & c \end{pmatrix}, \qquad \begin{pmatrix} -b & -c & 0 \\ a & 0 & -c \\ 0 & a & b \end{pmatrix}, \qquad \begin{pmatrix} c \\ -b \\ a \end{pmatrix} . $$
2. $H_0 = \mathbb{Z}/2$ ve $H_1 = \{0, 2\} \cong \mathbb{Z}/2$'dir. Demek ki $2$, $\mathbb{Z}/4$ üzerinde düzenli değildir.
3. $1 = \sum_i a_ix_i$ yazın. Her $x_i$ homoloji üzerinde $0$ olarak etki eder, dolayısıyla $1$ de $0$ olarak etki eder.
:::

::: answer chk:exto-global
1. Bunlar $2$, $0$ ve $1$'dir.
2. $k[x, y]/(x)$'in $S \xrightarrow{x} S$ çözülümü vardır. Bu modül projektif değildir, çünkü $x$ onu sıfırlar ve $S$'nin sıfır böleni yoktur.
3. $k[x]/(x^2)$ üzerindeki bir modül, $k[x]$ üzerinde bir modüldür ve orada uzunluğu $1$ olan bir serbest çözülümü vardır. Ama bu çözülümün $k[x]$ terimleri $k[x]/(x^2)$ üzerinde modül değildir.
:::

::: answer chk:exto-hilbert
1. Çözülüm $0 \to S(-a) \xrightarrow{f} S$'dir ve serisi $(1 - u^a)/(1 - u)^n$'dir.
2. $\beta_{ii} = \binom{3}{i}$'dir, yani $1, 3, 3, 1$; ötekilerin hepsi $0$'dır.
3. $\beta_{00} = 1$, $\beta_{12} = 3$ ve $\beta_{23} = 2$.
:::

::: answer chk:exto-kunneth
1. $n = 0, 1, 2$ için $H_n(C \otimes \mathbb{Z}/2) = \mathbb{Z}/2$'dir; sonuncusu $\operatorname{Tor}_1(\mathbb{Z}/2, \mathbb{Z}/2)$'dir. Kohomolojide $H^0 = \mathbb{Z}$, $H^1 = 0$ ve $H^2 = \operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}) = \mathbb{Z}/2$'dir. Öteki grupların hepsi $0$'dır.
2. $0$'dır, çünkü $\mathbb{Z}/3$ ve $\mathbb{Z}/5$'in tensör çarpımı ve $\operatorname{Tor}_1$'i $0$'dır.
3. Düz modüllerin alt modülleri düzdür ve projektif modüllerin alt modülleri projektiftir. Demek ki $B$ ve $Z$ düzdür ya da projektiftir ve $H(C)$'nin uzunluğu $1$ olan bir çözülümünü verirler.
:::

## Alıştırmalar

::: solution exr:exto-table
@prop:exto-tor-z ve @eq:exto-ext-cyclic kullanın. $(\mathbb{Z}/12, \mathbb{Z}/18)$ için $\operatorname{Tor}_0$, $\operatorname{Tor}_1$, $\operatorname{Ext}^0$ ve $\operatorname{Ext}^1$ gruplarının hepsi $\mathbb{Z}/6$'ya izomorftur. $(\mathbb{Z}/12, \mathbb{Z})$ için $\operatorname{Tor}_0 = \mathbb{Z}/12$, $\operatorname{Tor}_1 = 0$, $\operatorname{Ext}^0 = 0$ ve $\operatorname{Ext}^1 = \mathbb{Z}/12$'dir. $(\mathbb{Z}, \mathbb{Z}/12)$ için $\operatorname{Tor}_0 = \operatorname{Ext}^0 = \mathbb{Z}/12$'dir. Öteki grupların hepsi $0$'dır.
:::

::: solution exr:exto-sums
$Q \to N$ bir projektif çözülüm olsun. O zaman kompleksler olarak $M \otimes_R Q \cong \bigoplus_a (M_a \otimes_R Q)$'dur (@prop:tnsm-direct-sums). Komplekslerin bir direkt toplamının çekirdekleri ve görüntüleri direkt toplamlardır, dolayısıyla homoloji direkt toplamları korur. $M = R$ için kompleks $Q$'dur; $\operatorname{Tor}_0 = N$ ve $i > 0$ için $\operatorname{Tor}_i = 0$'dır. Demek ki $J$ tabanlı serbest bir modül için $0$ derecesinde $\bigoplus_J N$, öteki derecelerde $0$ elde ederiz.
:::

::: solution exr:exto-koszul-two
Kompleks, $d(e_{12}) = xe_2 - ye_1$, $d(e_1) = x$ ve $d(e_2) = y$ ile $S \to S^2 \to S$'dir. Demek ki $d^2(e_{12}) = xy - yx = 0$'dır.

$M = S/(xy)$ olsun. O zaman $H_0 = M/(x, y)M = k$'dir. $xm = ym = 0$ olan bir $m$ elemanı $0$'dır: $xf$ ve $yf$, $(xy)$'deyse $y \mid f$ ve $x \mid f$'dir. Demek ki $H_2 = 0$'dır. @cor:exto-koszul-tor gereğince $H_1 = \operatorname{Tor}_1^S(k, M)$'dir ve $M$'nin $S \xrightarrow{xy} S$ çözülümü $k$ verir. Bir çevrim $ye_1$'dir, çünkü $M$'de $d(ye_1) = xy = 0$'dır. Bu bir sınır değildir: sınırlar $c(xe_2 - ye_1)$ elemanlarıdır ve $c$'nin sabit terimi $-1$ olurdu; bu da $cxe_2 \neq 0$ verir. $xe_2$ de aynı sınıfta bir çevrimdir.
:::

::: solution exr:exto-free-quotient
$\mathbb{Z}$ projektiftir, dolayısıyla $\operatorname{Ext}^1(\mathbb{Z}, B) = 0$'dır ve bütün genişlemeler parçalanır. $\mathbb{Z}/m$'nin $B$ ile genişlemelerinin sınıfları $B/mB$'nin elemanlarıdır. Demek ki $B = \mathbb{Z}$ için $m$ sınıf, $B = \mathbb{Q}$ için tek bir sınıf ve $B = \mathbb{Z}/m$ için $m$ sınıf vardır.
:::

::: solution exr:exto-filtered
$P \to M$ bir düz çözülüm olsun ve $N$, $N_\lambda$ modüllerinin filtreli kolimiti olsun. Tensör çarpımı kolimitleri korur, dolayısıyla $P \otimes_R N$, $P \otimes_R N_\lambda$ komplekslerinin filtreli kolimitidir. @prop:lexh-filtered gereğince homoloji filtreli kolimitleri korur. Demek ki @thm:exto-tor-balance gereğince $\operatorname{Tor}_i^R(M, N)$, $\operatorname{Tor}_i^R(M, N_\lambda)$ gruplarının kolimitidir. Bütün $N_\lambda$'lar düzse bütün $M$ için $\operatorname{Tor}_1^R(M, N) = 0$'dır ve @thm:exto-flat gereğince $N$ düzdür.
:::

::: solution exr:exto-four
@ex:exto-cyclic gereğince $k$ için grup, $g = \gcd(m, n, k)$ olmak üzere $\mathbb{Z}/g \oplus \mathbb{Z}/(mn/g)$'dir.

1. İki sınıf vardır. $k = 0$ için $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, $k = 1$ için $\mathbb{Z}/8$ elde ederiz.
2. $\operatorname{Ext}^1 \cong \mathbb{Z}/4$ ile dört sınıf vardır. $k = 0$ için grup $\mathbb{Z}/4 \oplus \mathbb{Z}/4$, $k = 1$ ve $k = 3$ için $\mathbb{Z}/16$, $k = 2$ için $\mathbb{Z}/2 \oplus \mathbb{Z}/8$'dir. $k = 2$ sınıfının mertebesi $2$'dir ve mertebesi $2$ olan yalnız odur. Grubu $\mathbb{Z}/16$ olan iki genişlemenin toplamı, iki sınıf eşit olduğunda $k = 2$'ye, eşit olmadığında $k = 0$'a sahiptir. Demek ki grubu $\mathbb{Z}/2 \oplus \mathbb{Z}/8$ ya da $\mathbb{Z}/4 \oplus \mathbb{Z}/4$'tür.
:::

::: solution exr:exto-truncated
$k$'nin çözülümünde bütün $n \geq 0$ için $P_n = R$'dir; $n$ tek sayıysa $d_n = x$, $n > 0$ çift sayıysa $d_n = x^2$'dir. $\operatorname{Hom}(P, k)$'nin bütün dönüşümleri $0$'dır, dolayısıyla her $n \geq 0$ için $\operatorname{Ext}_R^n(k, k) = k$'dir. $\pi_n \in \operatorname{Ext}^n$, $P_n = R \to k$ genişletme dönüşümünün sınıfı olsun ve $\xi = \pi_1$, $\eta = \pi_2$ koyun.

$P_{n+2} \to P_n$ birim dönüşümleri, $\eta$'nın üzerinde bir $\tilde\eta\colon P \to P[2]$ morfizması oluşturur. Demek ki $\pi_n\eta = \pi_{n+2}$'dir ve $\eta^m = \pi_{2m}$ ve $\xi\eta^m = \pi_{2m+1}$'dir.

$\xi$'nin bir $\tilde\xi\colon P \to P[1]$ kaldırması, $s_0 = 1$ ve $s_{n-1}d_{n+1} = -d_ns_n$ olan $s_n\colon P_{n+1} \to P_n$'lerden oluşur, çünkü $P[1]$'in diferansiyeli $-d$'dir. $n$ çift sayıysa $s_n = 1$, $n$ tek sayıysa $s_n = -x$ alabiliriz: tek sayı olan $n$ için iki taraf da $x^2$'dir, çift sayı olan $n > 0$ için iki taraf da $-x^2$'dir. Demek ki $\xi\xi$, $P_2 \xrightarrow{-x} P_1 \to k$'nin sınıfıdır ve bu $0$'dır. $\eta\xi$ ise $P_3 \xrightarrow{1} P_2 \to k$'nin sınıfıdır ve bu $\pi_3 = \xi\eta$'dır. Demek ki Ext cebirinin, $\xi^2 = 0$ ve $\xi\eta = \eta\xi$ ile, $\eta^m, \xi\eta^m$ tabanı vardır. Bu, $k[\xi, \eta]/(\xi^2)$'dir.
:::

::: solution exr:exto-order
$R$'nin sıfır böleni yoktur, dolayısıyla $x$, $R$ üzerinde birebirdir. $R/(x) = k[y, z]$ üzerinde öteki iki eleman $y$ ve $z$ olarak etki eder ve bunlar bir düzenli dizi oluşturur. Öteki sırada $z(1 - x) \cdot y = z \cdot y(1 - x)$, $R/(y(1 - x))$'te $0$'dır ve $y$ orada $0$ değildir. Demek ki ikinci eleman birebir değildir ve dizi düzenli değildir.

İki Koszul kompleksi izomorftur, çünkü çarpanların sırası önemli değildir. @thm:exto-koszul-regular gereğince homoloji pozitif derecelerde $0$'dır. $0$ derecesinde $R/(x, y(1 - x), z(1 - x)) = R/(x, y, z) = k$'dir.
:::

::: solution exr:exto-product-ring
$R \times R'$ üzerindeki bir modül, bir $R$-modülünün ve bir $R'$-modülünün, $(1, 0)$ ve $(0, 1)$ idempotentleriyle verilen bir $M \oplus M'$ direkt toplamıdır. Homomorfizmalar, homomorfizma çiftleridir. Demek ki $M \oplus M'$, ancak ve ancak $M$ ve $M'$ projektif ise projektiftir ve çözülümler çözülüm çiftleridir. Dolayısıyla $\operatorname{pd}(M \oplus M') = \max(\operatorname{pd} M, \operatorname{pd} M')$'dir. Bütün çiftler üzerinden supremum alın.
:::

::: solution exr:exto-two-quadrics
1. $q_1$ ve $q_3$ polinomları indirgenemezdir ve orantılı değildir; $S$'de çarpanlama tek türlüdür. Demek ki $q_3f \in (q_1)$, $f \in (q_1)$ verir ve $q_1, q_3$ bir düzenli dizidir. @thm:exto-koszul-regular gereğince çözülüm $0 \to S(-4) \to S(-2)^2 \to S$'dir ve minimaldir. Seri $(1 - 2u^2 + u^4)/(1 - u)^4 = (1 + u)^2/(1 - u)^2$'dir.
2. $(1 + u)^2/(1 - u)^2$'nin katsayıları $j = 0$ için $1$, $j \geq 1$ için $(j + 1) + 2j + (j - 1) = 4j$'dir. $3j + 1$'den farkı $j \geq 1$ için $j - 1$'dir. $y = z = 0$ doğrusu $q_1$ ve $q_3$'ün sıfır kümesindedir, ama $q_2 = xw$ onun üzerinde $0$ değildir. Bir doğrunun $j$ dereceli $j + 1$ tek terimlisi vardır. Bu doğru kübikle $(1 : 0 : 0 : 0)$ ve $(0 : 0 : 0 : 1)$ noktalarında, iki noktada buluşur ve $j - 1 = (j + 1) - 2$'dir.
:::

::: solution exr:exto-yoneda-product
*Madde 1.* Çarpım $\mathsf{K}$'de bir bileşkedir ve $\alpha \mapsto \tilde\alpha$ grupların bir izomorfizmasıdır. Demek ki çarpım iki çarpanda da toplamsaldır. $\gamma \in \operatorname{Ext}^r(C, D)$ olsun ve bir $U \to C$ projektif çözülümü için $\tilde\beta\colon Q \to U[q]$, $\beta$'nın üzerinde olsun. O zaman $\tilde\beta[p]\tilde\alpha$, $\beta\alpha$'nın üzerindedir. Demek ki $(\gamma\beta)\alpha$ ve $\gamma(\beta\alpha)$'nın ikisi de $\gamma[p + q]\,\tilde\beta[p]\,\tilde\alpha$'nın sınıfıdır. $P$'nin birim dönüşümü $1_A$'nın üzerindedir, dolayısıyla $\alpha 1_A = \alpha$'dır. $1_B$ elemanı $Q \to B$ genişletme dönüşümüdür ve $\tilde\alpha$ ile bileşkesi $\alpha$'dır. Demek ki $1_B\alpha = \alpha$'dır.

*Madde 2.* $\varphi\colon P \to X$ ve $\psi\colon Q \to Y$ kaldırmalar olsun. Demek ki $\varphi_p\colon P_p \to B$ ve $\psi_q\colon Q_q \to C$'dir ve @lem:exto-yoneda-class gereğince $c(X) = \varepsilon_p[\varphi_p]$ ve $c(Y) = \varepsilon_q[\psi_q]$'dur. $\varphi_pd = 0$ olduğundan ve $P_{p+j}$'ler projektif olduğundan, $\varepsilon t_0 = \varphi_p$ ve $dt_j = t_{j-1}d$ olan $t_j\colon P_{p+j} \to Q_j$'ler vardır.

$Q[p]$ kompleksinin diferansiyeli $(-1)^pd$'dir. Demek ki $(-1)^{pj}t_j$ dönüşümleri, $[\varphi_p]$'nin üzerinde bir $P \to Q[p]$ morfizması oluşturur. Dolayısıyla
$$ c(Y)c(X) = \varepsilon_p\varepsilon_q(-1)^{pq}[\psi_qt_q] . $$
Öte yandan $\varphi_0, \dots, \varphi_{p-1}, \psi_0t_0, \dots, \psi_{q-1}t_{q-1}, \psi_qt_q$, $Y \circ X$ için bir kaldırmadır. Yeni olan tek koşul ek yerindedir: $Y_0 \to B \to X_{p-1}$ dönüşümü $\psi_0t_0$'ı, $\varepsilon t_0 = \varphi_p$'nin $X_{p-1}$'deki görüntüsüne gönderir ve bu $\varphi_{p-1}d$'dir. Demek ki $c(Y \circ X) = \varepsilon_{p+q}[\psi_qt_q]$'dur. İki sonuç uyuşur, çünkü
$$ \frac{(p + q)(p + q + 1)}{2} = \frac{p(p + 1)}{2} + \frac{q(q + 1)}{2} + pq . $$
:::

::: solution exr:exto-multiplicity
$K$, $x$'in $M$ üzerindeki çekirdeği olsun. $K$ sonlu üreteçlidir. Sonlu üreteçli bir modülün uzunluğu, ancak ve ancak sıfırlayanını içeren her asal ideal maksimal ise sonludur. Bir $\mathfrak{p}$ asal ideali $K$'nin sıfırlayanını içeriyorsa $x \in \mathfrak{p}$ ve $M_{\mathfrak{p}} \neq 0$'dır. Nakayama lemması gereğince $(M/xM)_{\mathfrak{p}} \neq 0$'dır, dolayısıyla $\mathfrak{p}$ maksimaldir. Demek ki $K$'nin uzunluğu sonludur.

$T_n$, $x^n$'nin $M$ üzerindeki çekirdeği olsun. $T_n$'ler artar, dolayısıyla bütün büyük $n$'ler için $T_n = T$'dir. $x^n$ ile çarpma örten bir $M/xM \to x^nM/x^{n+1}M$ dönüşümü verir. Bir $m$ elemanı, $x^nm = x^{n+1}m'$ olduğunda, yani $m \in T_n + xM$ olduğunda onun çekirdeğindedir. Demek ki çekirdek $(T + xM)/xM \cong T/(T \cap xM)$'dir. $xm \in T$ ise $m \in T_{n+1} = T$'dir, dolayısıyla $T \cap xM = xT$'dir. Bundan şu çıkar:
$$ \ell(M/x^{n+1}M) - \ell(M/x^nM) = \ell(x^nM/x^{n+1}M) = \ell(M/xM) - \ell(T/xT) . $$
Bu uzunlukların hepsi, $n$ üzerinde tümevarımla, sonludur. $T$ modülünün uzunluğu sonludur: her $T_{i+1}/T_i$, $x^i$ ile $K$'nin içine gömülür. Demek ki $x$'in $T$ üzerindeki $K$ çekirdeğinin ve $T/xT$ koçekirdeğinin uzunluğu aynıdır. Son olarak $H_0(x; M) = M/xM$ ve $H_1(x; M) = K$'dir.
:::

::: solution exr:exto-flat-sequences
1. $M \otimes_R N' \to M \otimes_R N$'nin çekirdeği, @eq:exto-tor-long gereğince $\operatorname{Tor}_1^R(M, N'') = 0$'ın bir bölüm grubudur. Aynı dizide $\operatorname{Tor}_2^R(M, N'') = 0 \to \operatorname{Tor}_1^R(M, N') \to \operatorname{Tor}_1^R(M, N) \to 0$ vardır. Demek ki ikisinden biri, ancak ve ancak öteki bütün $M$ için $0$ ise bütün $M$ için $0$'dır.
2. $Z^i$ koçevrimler olsun. $C$ asiklik olduğundan $0 \to Z^i \to C^i \to Z^{i+1} \to 0$ tamdır. Büyük $i$'ler için $Z^i = 0$'dır. Azalan tümevarımla ve madde 1 gereğince bütün $Z^i$'ler düzdür ve bu diziler $M \otimes_R -$'den sonra tam kalır. Demek ki $M \otimes_R C$ kısa tam dizilerden oluşur ve asikliktir.
3. $R = \mathbb{Z}/4$ ve $d = 2$ ile bütün $i \in \mathbb{Z}$ için $C^i = R$ olsun. Bu asikliktir. $\mathbb{Z}/2$ ile tensör çarpımından sonra bütün diferansiyeller $0$'dır.
:::

::: solution exr:exto-p-inverted
$F$, $e_0, e_1, \dots$ tabanıyla, $F'$ de $f_0, f_1, \dots$ tabanıyla serbest olsun. O zaman
$$ 0 \to F' \to F \to \mathbb{Z}[1/p] \to 0, \qquad f_n \mapsto e_n - pe_{n+1}, \quad e_n \mapsto p^{-n} , $$
dizisi tamdır. Birinci dönüşüm birebirdir, çünkü görüntünün son katsayısı, elemanın son katsayısının $-p$ katıdır. Görüntüsü modülünde $F$'nin her elemanı, bir tek taban elemanının bir $ae_N$ tam sayı katıdır ve $ap^{-N} = 0$ yalnızca $a = 0$ için doğrudur.

Demek ki $\operatorname{Ext}^1(\mathbb{Z}[1/p], \mathbb{Z})$, bütün tam sayı dizilerinin grubu üzerinde $(a_n) \mapsto (a_n - pa_{n+1})$ dönüşümünün koçekirdeğidir. Bir $(c_n)$ dizisini, $\mathbb{Z}$ modülünde $\sum_n p^nc_n \in \mathbb{Z}_p$'ye gönderin. Bu örtendir, çünkü her $p$-adik tam sayının böyle bir açılımı vardır. $c_n = a_n - pa_{n+1}$ için kısmi toplamlar $a_0 - p^{N+1}a_{N+1}$'dir, dolayısıyla toplam $a_0 \in \mathbb{Z}$'dir. Tersine, $\sum_n p^nc_n = a_0$ bir tam sayı olsun. O zaman $a_0 - c_0 - pc_1 - \dots - p^nc_n$, $p^{n+1}$'in $\mathbb{Z}_p$'de böldüğü bir tam sayıdır, dolayısıyla $\mathbb{Z}$'de de böler. $a_{n+1}$ bu bölmenin sonucu olsun. O zaman bütün $n$ için $c_n = a_n - pa_{n+1}$'dir. Demek ki çekirdek, görüntüdür ve koçekirdek $\mathbb{Z}_p/\mathbb{Z}$'dir.
:::

::: solution exr:exto-whitehead
$A' \subseteq A$ olsun. @eq:exto-ext-long-first ve @cor:exto-pid gereğince $\operatorname{Ext}^1(A, \mathbb{Z}) \to \operatorname{Ext}^1(A', \mathbb{Z})$ dönüşümü örtendir. Demek ki her alt grup için $\operatorname{Ext}^1(A', \mathbb{Z}) = 0$'dır. $A$'nın mertebesi $n > 1$ olan bir elemanı olsaydı $\operatorname{Ext}^1(\mathbb{Z}/n, \mathbb{Z}) = \mathbb{Z}/n$, $0$ olurdu. Demek ki $A$ burulmasızdır ve sonlu üreteçli burulmasız gruplar serbesttir.

Sayılabilir $A$ için cevap, Stein'ın bir teoremi gereğince evettir. Shelah, kümeler teorisinin alışılmış aksiyomlarının $\aleph_1$ elemanlı gruplar için soruyu karara bağlamadığını gösterdi [@shelah1974]. Gödel'in $V = L$ aksiyomuyla böyle her grup serbesttir. Martin aksiyomuyla ve süreklilik hipotezinin değiliyle, serbest olmayan bir grup vardır.
:::

::: solution exr:exto-monomial
$(x_1 \cdots x_d)^t \in (x_1^{t+1}, \dots, x_d^{t+1})$ olduğunu varsayın. $M = R/(x_2^{t+1}, \dots, x_d^{t+1})$'de bir $m \in M$ için $x_1^t(x_2 \cdots x_d)^t = x_1^{t+1}m$'dir. $x_1$ elemanı $M$ üzerinde düzenlidir, çünkü $x_2^{t+1}, \dots, x_d^{t+1}, x_1$ bir düzenli dizidir. Demek ki $(x_2 \cdots x_d)^t \in x_1M$'dir; bu, $(x_2 \cdots x_d)^t \in (x_1, x_2^{t+1}, \dots, x_d^{t+1})$ demektir. Bunu $x_2$ ile yineleyin ve böyle sürdürün. $d$ adımdan sonra $1 \in (x_1, \dots, x_d)$ olur; bu bir çelişkidir.

Bir *büyük Cohen-Macaulay modülü*, $M \neq (x_1, \dots, x_d)M$ olan ve üzerinde $x_1, \dots, x_d$'nin bir düzenli dizi olduğu bir $M$ modülüdür; sonlu üreteçli olması gerekmez. Kuvvetler de $M$ üzerinde her sırada düzenli olduğunda argüman $R$ yerine $M$ ile işler ve bu, tamlamayla sağlanabilir. Demek ki sanı, böyle modüllerin varlığından çıkar. Hochster bunları, bir cisim içeren halkalar için kurdu. André, tek terimli sanısına denk olan direkt çarpan sanısını bütün halkalar için ispatladı ve karma karakteristikte büyük Cohen-Macaulay cebirleri buldu [@andre2018].
:::

::: solution exr:exto-cycles
$p = 2$ ve $p = 3$ için program aynı $\beta_{ij}$ sayılarını verir. Burada $\beta_{00} = 1$'dir ve sıfırdan farklı öteki sayılar tablodadır.

| $n$ | $\beta_{ij}$ |
| --- | --- |
| 3 | $\beta_{12} = 3$, $\beta_{23} = 2$ |
| 4 | $\beta_{12} = 4$, $\beta_{23} = 4$, $\beta_{34} = 1$ |
| 5 | $\beta_{12} = 5$, $\beta_{23} = 5$, $\beta_{35} = 1$ |
| 6 | $\beta_{12} = 6$, $\beta_{23} = 6$, $\beta_{24} = 3$, $\beta_{35} = 6$, $\beta_{46} = 2$ |
| 7 | $\beta_{12} = 7$, $\beta_{23} = 7$, $\beta_{24} = 7$, $\beta_{35} = 14$, $\beta_{46} = 7$, $\beta_{57} = 1$ |
| 8 | $\beta_{12} = 8$, $\beta_{23} = 8$, $\beta_{24} = 12$, $\beta_{35} = 24$, $\beta_{46} = 12$, $\beta_{58} = 1$ |

Son modül $n = 4, 5, 7, 8$ için $S(-n)$'dir. $n = 3$ ve $n = 6$ için $S(-n)^2$'dir. Bu, istisnaların $3$'ün katları olduğunu düşündürür.
:::

::: solution exr:exto-lean
`ZMod n` grubu devirlidir ve Mathlib, sonlu bir devirli grup üzerinde $m$ ile çarpmanın çekirdeğini sayar. Gerisi `ZMod n`'nin büyüklüğü ve gcd içindeki iki sayının sırasıdır.

```lean
import Mathlib

theorem card_ker (m n : ℕ) [NeZero n] :
    Nat.card {x : ZMod n // m • x = 0} = Nat.gcd m n := by
  have h := IsAddCyclic.card_nsmulAddMonoidHom_ker (G := ZMod n) m
  rw [Nat.card_zmod] at h
  rw [Nat.gcd_comm, ← h]
  rfl
```
:::
