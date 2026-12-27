---
title: Hipergeometrik yöntem
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/04-dsun-hypergeometric.md
source_hash: "b265dbc2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı Thue denklemleri için Thue'nun daha eski bir fikri, logaritmalarda doğrusal formlardan çok daha fazlasını verir. $0$ yakınındaki bir rasyonel $z$ noktasında $(1-z)^{1/3}$ fonksiyonunun Padé yaklaşımları, bir küpköke yakın kesirler verir ve bunlarla birlikte, açık sabitlerle $3$'ün altında bir üs elde edilir. Bu yönteme **hipergeometrik yöntem** (hypergeometric method) denir; adını, yaklaşımların geldiği Gauss serisinden alır.

## Küpkökün yaklaşımları

Gerçek $x$ için $\binom{x}{k} = x(x-1)\cdots(x-k+1)/k!$ yazın. $r \geq 0$ için şunu tanımlayın:
$$ X_r(z) = \sum_{k=0}^{r}\binom{r+\frac13}{k}\binom{2r-k}{r}(-z)^k , $$ {#eq:dsun-pade-x}
ve $U_r(z)$, $(1-z)^{-1/3}X_r(z)$ fonksiyonunun kuvvet serisindeki derecesi en çok $r$ olan terimlerin toplamı olsun.

::: proposition prop:dsun-pade-root (Küpkökün Padé yaklaşımları) {lean="none: Mathlib has no approximants of Padé"}
$r \geq 0$ ve $\lvert z\rvert < 1$ için $E_r(z) = X_r(z) - (1-z)^{1/3}U_r(z)$ olsun.

1. $E_r$'nin kuvvet serisi $e_rz^{2r+1}$ terimiyle başlar; burada $e_r = \frac{1}{(2r+1)!}\prod_{i=0}^{r}(i+\frac13)\prod_{i=1}^{r}(i-\frac13) > 0$.
2. $0 < z < 1$ için şu eşitlik sağlanır:
$$ E_r(z) = \frac{(2r+1)!\,e_r}{(r!)^2}\,z^{2r+1}\int_0^1 t^r(1-t)^r(1-zt)^{-r-2/3}\,dt . $$ {#eq:dsun-pade-integral}
3. $X_rU_{r+1} - X_{r+1}U_r = e_r\binom{2r+2}{r+1}z^{2r+1}$.
4. $0 \leq k \leq r$ için, $z^k$'nin $X_r$ içindeki ve $U_r$ içindeki katsayıları $3^{k+v_3(k!)}$ ile çarpıldığında tam sayı olur.
:::

İspatın planı: (1) maddesinde binom katsayılarının bir toplamı sadeleşir. (2) maddesinde bir boyut sayımı, integral ile $E_r$'nin orantılı olduğunu gösterir. (3) maddesi (1) maddesinden çıkar, (4) maddesi ise asal çarpanları sayar.

::: proof
(1) $z^m$'nin $(1-z)^{-1/3}X_r$ içindeki katsayısı şudur:
$$ c_m = (-1)^m\sum_{k=0}^{\min(r,m)}\binom{a}{k}\binom{b}{m-k}p(k), \qquad a = r + \tfrac13,\quad b = -\tfrac13,\quad p(k) = \binom{2r-k}{r} . $$
Burada $p$, $k = r+1, \dots, 2r$ için sıfır olan, $r$. dereceden bir polinomdur. $p(k) = \sum_{j\leq r}p_j\,k(k-1)\cdots(k-j+1)$ yazın. $k(k-1)\cdots(k-j+1)\binom{a}{k} = a(a-1)\cdots(a-j+1)\binom{a-j}{k-j}$ ile birlikte Vandermonde özdeşliği şunu verir:
$$ \sum_{k=0}^{m}\binom{a}{k}\binom{b}{m-k}p(k) = \sum_{j\leq r}p_j\,a(a-1)\cdots(a-j+1)\binom{r-j}{m-j} , $$ {#eq:dsun-vandermonde}
çünkü $a + b = r$. $m > r$ için sağ taraf $0$'dır. $r < m \leq 2r$ için soldaki $k > r$ terimleri $0$'dır, dolayısıyla $c_m = 0$. $m = 2r+1$ için sol tarafta $k = 2r+1$'de bir terim daha vardır ve $p(2r+1) = (-1)^r$. Böylece $c_{2r+1} = (-1)^r\binom{r+1/3}{2r+1} = e_r$. $E_r = (1-z)^{1/3}\bigl((1-z)^{-1/3}X_r - U_r\bigr) = (1-z)^{1/3}\sum_{m>2r}c_mz^m$ olduğundan bu, (1) maddesidir.

(2) $V$, dereceleri en çok $r$ olan ve $A - (1-z)^{1/3}B$ serisi $z^{2r+1}$'de ya da daha sonra başlayan $(A, B)$ polinom ikililerinin uzayı olsun. $\dim V \leq 1$ olduğunu gösteririz. $(A, B) \in V$ ve $A(0) = 0$ olsun. O zaman $B(0) = 0$ olur, dolayısıyla dereceleri en çok $r - 1$ olan polinomlarla $A = zA_1$ ve $B = zB_1$ yazılır ve $G = A_1 - (1-z)^{1/3}B_1$, $z^{2r}$'de başlar. Leibniz kuralı gereğince, derecesi en çok $r - 1$ olan bir $Q$ polinomuyla $G^{(r)} = -(1-z)^{1/3-r}Q$ olur. $G^{(r)}$, $z^r$'de başladığından $Q = 0$. Böylece $(1-z)^{1/3}B_1$ bir polinomdur. $(1-z)^{1/3}$ bir rasyonel fonksiyon olmadığından ($(1-z)R^3 = P^3$ eşitliğindeki dereceler $3$ modülünde farklıdır) $B_1 = 0$ ve ardından $A_1 = 0$ olur. Böylece $A(0)$ ikiliyi belirler ve $\dim V \leq 1$.

$I(z)$, @eq:dsun-pade-integral içindeki integral olsun. $\lvert z\rvert < 1$ için bu, $z$'nin bir kuvvet serisidir ve $I(0) = \int_0^1t^r(1-t)^r\,dt = (r!)^2/(2r+1)!$. $(1-zt)^{-2/3}$'ün $t$'ye göre $r$. türevi $\frac23\cdot\frac53\cdots\frac{3r-1}{3}\,z^r(1-zt)^{-r-2/3}$'tür. Böylece sınır terimi içermeyen $r$ kısmi integrasyon $I(z)$'yi, $r$. dereceden bir $P$ polinomuyla, bir sabit çarpı $z^{-r}\int_0^1P(t)(1-zt)^{-2/3}\,dt$ biçimine dönüştürür. $u = 1 - zt$ ile, bir $\alpha_k$ sayısı ve $k$. dereceden bir $\beta_k$ polinomu için $\int_0^1t^k(1-zt)^{-2/3}\,dt = z^{-k-1}\bigl(\alpha_k - (1-z)^{1/3}\beta_k(z)\bigr)$ olur. Dolayısıyla $(A, B) \in V$ olmak üzere $z^{2r+1}I(z) = A - (1-z)^{1/3}B$. (1) maddesi gereğince $(X_r, U_r) \in V$ olduğundan iki ikili orantılıdır ve $z^{2r+1}$ katsayılarının karşılaştırılması @eq:dsun-pade-integral eşitliğini verir.

(3) Sol taraf $E_rU_{r+1} - E_{r+1}U_r$'ye eşittir. Bu, derecesi en çok $2r+1$ olan bir polinomdur ve (1) maddesi gereğince $z^{2r+1}$'de başlar. $z^{2r+1}$ katsayısı $e_rU_{r+1}(0) = e_r\binom{2r+2}{r+1}$'dir.

(4) $3^kk!\binom{r+1/3}{k} = \prod_{i=0}^{k-1}(3r+1-3i)$ sayısı, ortak farkı $-3$ olan bir aritmetik dizinin $k$ teriminin çarpımıdır. Bir $p \neq 3$ asalı için, ardışık her $p^e$ terim $p^e$'nin bir katını içerir, dolayısıyla çarpımda en az $k!$ içindeki kadar $p$ çarpanı vardır. Böylece $3^{k+v_3(k!)}\binom{r+1/3}{k}$ bir tam sayıdır ve aynı şekilde $3^{j+v_3(j!)}\binom{-1/3}{j}$ de bir tam sayıdır. $v_3(k!) + v_3(j!) \leq v_3((k+j)!)$ olduğundan bu, iddiayı verir.
:::

## 2'nin küpkökü için Baker sınırı

$z = \frac{3}{128}$ alın. O zaman $4\sqrt[3]{2}\,(1-z)^{1/3} = 5$. $N_r = 128^r\,3^{v_3(r!)}$, $a_r = 4N_rX_r(\frac{3}{128})$ ve $b_r = 5N_rU_r(\frac{3}{128})$ olsun. @prop:dsun-pade-root önermesinin (4) maddesi ve $v_3(k!) \leq v_3(r!)$ gereğince $a_r$ ve $b_r$ sayıları tam sayıdır ve şu eşitlik sağlanır:
$$ a_r\sqrt[3]{2} - b_r = 4\sqrt[3]{2}\,N_rE_r(\tfrac{3}{128}) . $$ {#eq:dsun-pade-form}
İlk ikililer $(4, 5)$, $(1008, 1270)$ ve $(382\,520, 481\,945)$ ikilileridir (@fig:dsun-pade).

::: figure fig:dsun-pade {fig=t8-dsun-pade width=0.85}
$\sqrt[3]{2}$'nin ilk yaklaşımları, logaritmik ölçekte. Noktalar $r = 0, \dots, 12$ için $\log_{10}a_r$ ve $\log_{10}\lvert a_r\sqrt[3]{2} - b_r\rvert$ değerlerini verir; doğrular ise @thm:dsun-cube-root ispatındaki $k_0Q^r$ ve $l_0E^r$ sınırlarıdır.
:::

::: theorem thm:dsun-cube-root (2'nin küpkökü için Baker sınırı) {lean="none: rests on Padé approximants, which Mathlib does not have"}
$q \geq 1$ olmak üzere bütün $p$ ve $q$ tam sayıları için şu eşitsizlik sağlanır:
$$ \Bigl\lvert\sqrt[3]{2} - \frac pq\Bigr\rvert > \frac{10^{-5}}{q^{2.95}} . $$
:::

İspatın planı: $a_r$'yi ve @eq:dsun-pade-form ile verilen hatayı geometrik dizilerle sınırlarız. Verilen bir $p/q$ için $r$'yi, $r$'deki hata $\frac{1}{2q}$'dan küçük olacak şekilde seçeriz. (3) maddesi gereğince $r$ ve $r+1$'den biri $p/q$'dan farklı bir kesir verir. İki kesir arasındaki uzaklık $\sqrt[3]{2}$'yi $p/q$'dan uzak tutar.

::: proof
$z = \frac{3}{128}$ ve $s = \sqrt{1-z} = 0.98821\ldots$ olsun. $[0, 1]$ üzerinde $t(1-t)/(1-zt)$ fonksiyonu $(1+s)^{-2}$ maksimumunu $t = 1/(1+s)$ noktasında alır. @eq:dsun-pade-integral içinde integralin önündeki çarpan $\frac13\prod_{i=1}^{r}(1 - \frac{1}{9i^2}) \leq \frac13$ sınırını sağlar ve integrali alınan fonksiyon $\bigl(t(1-t)/(1-zt)\bigr)^r(1-zt)^{-2/3}$'tür. Böylece $0 < E_r(z) \leq \frac13z^{2r+1}(1+s)^{-2r}(1-z)^{-2/3}$. Ardından, $\binom{2r-k}{r}$, $w^{r-k}$'nin $(1-w)^{-r-1}$ içindeki katsayısıdır, dolayısıyla $X_r(z)$, $w^r$'nin $(1-zw)^{r+1/3}(1-w)^{-r-1}$ içindeki katsayısıdır. $\lvert w\rvert = \rho = 1/(1+s)$ çemberi üzerinde $\lvert 1-zw\rvert/\lvert 1-w\rvert = \lvert z + (1-z)/(1-w)\rvert \leq (1-z\rho)/(1-\rho)$ olur. Cauchy kestirimi $\lvert X_r(z)\rvert \leq (1-z\rho)^{r+1/3}(1-\rho)^{-r-1}\rho^{-r} = s^{-2/3}(1+s)^{2r+1}$ sonucunu verir. $3^{v_3(r!)} \leq 3^{r/2}$ ile $\lvert a_r\rvert \leq k_0Q^r$ ve $\lvert a_r\sqrt[3]{2} - b_r\rvert \leq l_0E^r$ elde ederiz; burada $k_0 = 4s^{-2/3}(1+s) = 8.016\ldots$, $Q = 877 > 128\sqrt3\,(1+s)^2 = 876.39\ldots$, $l_0 = \frac43\sqrt[3]{2}\,z(1-z)^{-2/3} = \frac{1}{25}$ ve $E = 9\sqrt3/(128(1+s)^2) = 0.030808\ldots$.

$\kappa = 1 + \log Q/\log(1/E) = 2.9472\ldots$ olsun. $p/q$ verilsin ve $r \geq 0$, $l_0E^r < \frac{1}{2q}$ koşulunu sağlayan en küçük tam sayı olsun. (3) maddesi gereğince $a_rb_{r+1} - a_{r+1}b_r = 20N_rN_{r+1}e_r\binom{2r+2}{r+1}z^{2r+1} \neq 0$. Böylece $j = r$ ya da $j = r+1$ için $a_jp - b_jq \neq 0$ olur. Bu $j$ için şu eşitsizlikler sağlanır:
$$ \frac1q \leq \Bigl\lvert a_j\frac pq - b_j\Bigr\rvert \leq \lvert a_j\rvert\Bigl\lvert\sqrt[3]{2} - \frac pq\Bigr\rvert + \lvert a_j\sqrt[3]{2} - b_j\rvert < \lvert a_j\rvert\Bigl\lvert\sqrt[3]{2} - \frac pq\Bigr\rvert + \frac{1}{2q} , $$
dolayısıyla $\lvert\sqrt[3]{2} - p/q\rvert > 1/(2q\lvert a_j\rvert) \geq 1/(2qk_0Q^{r+1})$. $r \geq 1$ ise $r$'nin seçimi gereğince $l_0E^{r-1} \geq \frac{1}{2q}$ olur, dolayısıyla $Q^{r-1} = E^{-(r-1)(\kappa-1)} \leq (2l_0q)^{\kappa-1}$. $r = 0$ ise aynı sınır geçerlidir, çünkü $Q(2l_0)^{\kappa-1} = 6.41\ldots \geq 1$. Her iki durumda şu elde edilir:
$$ \Bigl\lvert\sqrt[3]{2} - \frac pq\Bigr\rvert > \frac{1}{2k_0Q^2(2l_0)^{\kappa-1}q^{\kappa}} = \frac{1.109\ldots\cdot10^{-5}}{q^{\kappa}} \geq \frac{10^{-5}}{q^{2.95}} . $$
:::

Bu sınır etkindir. 1964'te Baker $2.955$ üssünü ve $10^{-6}$ sabitini elde etmişti [@baker1964]. Bennett daha sonra aynı yöntemle ve yaklaşımların daha keskin bir seçimiyle $\lvert\sqrt[3]{2} - p/q\rvert \geq 1/(4q^{5/2})$ eşitsizliğini ispatladı [@bennett1997].

::: example ex:dsun-cube-two (x³ - 2y³ = 1 denklemi)
Bu denklemin tam sayı çözümleri $(1, 0)$ ve $(-1, -1)$'dir.

$(x, y)$, $y \neq 0$ olan bir çözüm ve $\alpha = \sqrt[3]{2}$ olsun. O zaman $x - \alpha y = 1/(x^2 + \alpha xy + \alpha^2y^2)$ olur ve payda $\geq \frac34\alpha^2y^2$ sınırını sağlar. Böylece $\lvert x/y - \alpha\rvert \leq 4/(3\alpha^2\lvert y\rvert^3) < 0.84\,\lvert y\rvert^{-3}$. @thm:dsun-cube-root ile $10^{-5}\lvert y\rvert^{-2.95} < 0.84\,\lvert y\rvert^{-3}$ olur, dolayısıyla $\lvert y\rvert^{0.05} < 84\,000$ ve $\lvert y\rvert < 84\,000^{20} < 10^{99}$.

$\lvert y\rvert \geq 2$ ise $0.84\,\lvert y\rvert^{-3} < 1/(2y^2)$ olur ve $x/y$ en sade biçimdedir. Böylece Legendre ölçütü (@thm:cfr-legendre-criterion) gereğince $q = \lvert y\rvert$ olmak üzere $x/y = p/q$, $\alpha$'nın bir yakınsayanıdır ve $p^3 - 2q^3 = \pm1$. Program, paydaları $10^{99}$'dan küçük olan $181$ yakınsayanı, $\alpha$'nın $400$ doğru basamağından hesaplar. Yalnızca $1/1$, $\pm1$ verir. $\lvert y\rvert = 1$ için $x^3 = 1 \pm 2$ gerekir, dolayısıyla $(x, y) = (-1, -1)$ olur; $y = 0$ ise $(1, 0)$ çözümünü verir.
:::

$ax^n - by^n$ ailesi için yöntem daha fazlasını verir.

::: theorem thm:dsun-bennett (Bennett, ispatsız) {lean="none: rests on the hypergeometric method and a large computation, which Mathlib does not have"}
$a$, $b$ ve $n$, $n \geq 3$ olan pozitif tam sayılar olsun. O zaman $\lvert ax^n - by^n\rvert = 1$ denkleminin pozitif $x$ ve $y$ tam sayılarında en çok bir çözümü vardır.
:::

Bennett hipergeometrik yöntemi, logaritmalarda doğrusal formlarla ve büyük bir hesaplamayla birleştirir [@bennett2001]. $x^3 - 2y^3 = \pm1$ için tek bir pozitif çözüm vardır, o da $(1, 1)$'dir.

::: check chk:dsun-hypergeometric
1. $X_1$ ve $U_1$'i hesaplayın ve $a_1 = 1008$ ve $b_1 = 1270$ olduğunu kontrol edin.
2. @thm:dsun-cube-root biçimindeki hiçbir sınır, $2$'nin altında bir üsle neden geçerli olamaz?
3. @thm:dsun-cube-root ispatı, @prop:dsun-pade-root önermesinin (3) maddesini nerede kullanır?
:::
