---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/05-serre-duality/solutions.md
source_hash: "b65830c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdua-opening

1. $m = -2, \dots, 2$ için $h^0 = 0, 0, 1, 3, 6$ ve $h^1 = 6, 3, 1, 0, 0$'dır. $h^1(\mathcal{O}_C(m))$ ve $h^0(\mathcal{O}_C(-m))$ sayıları uyuşur, dolayısıyla $m' = -m$'dir.
2. $X$, $\mathbb{P}^3$'te derecesi $2$ olan bir yüzeydir. Demek ki @thm:cpsp-intersection gereğince her $q$ için $h^1(\mathcal{O}_X(-q)) = 0$'dır.
3. $\mathcal{O}(-q)$'nun doğru üzerinde sıfırdan farklı kesiti yoktur, nokta üzerinde ise boyutu $1$ olan bir kesit uzayı vardır. Demek ki bütün $q \geq 1$'ler için $h^0(\mathcal{O}_X(-q)) = 1$'dir. Böyle bir $\omega$ yoktur, çünkü @thm:sfin-serre gereğince bütün büyük $q$'lar için $h^1(\omega(q)) = 0$'dır.
:::

::: answer chk:sdua-ext

1. $0 \to \mathcal{O}(-1) \to \mathcal{O} \to k(Q) \to 0$'dan $\mathcal{O} \to \mathcal{O}(1)$ kompleksini elde ederiz. Birebirdir ve koçekirdeği $k(Q)$'dur. Demek ki $\mathcal{E}xt^1(k(Q), \mathcal{O}) \cong k(Q)$'dur ve ötekiler $0$'dır. @eq:sdua-local-global gereğince bütün $m$'ler için $\operatorname{Ext}^1(k(Q), \mathcal{O}(m))$'nin boyutu $1$'dir ve öteki gruplar $0$'dır. Burgu hiçbir şeyi değiştirmez, çünkü $\mathcal{O}(m)$, $Q$'nun yakınında $\mathcal{O}$'ya izomorftur.
2. $L$'nin denklemi $\mathcal{O}_{L'} \to \mathcal{O}_{L'}(1)$ kompleksini verir. Birebirdir ve koçekirdeği, $L \cap L'$'nün $Q$ noktası için $k(Q)$'dur. Demek ki yalnızca $\mathcal{E}xt^1$, $0$ değildir ve boyutlar $0, 1, 0$'dır.
3. Sol taraf $H^1(\mathcal{O}(m))$, sağ taraf $0$'dır. Demek ki $m_0 = -1$'dir.
:::

::: answer chk:sdua-projective-space

1. $\mathcal{O}_Z(m) \cong \mathcal{O}_Z$ için $h^0 = s$'dir ve başka kohomoloji yoktur. Demek ki $\operatorname{Ext}^n$'nin boyutu $s$'dir ve öteki gruplar $0$'dır. $n = 2$ için @ex:sdua-ext-point örneğindeki tablonun son satırı, $s$ noktanın her birinde $\mathcal{E}xt^2(k(P), \omega) \cong k(P)$'yi verir ve ötekiler $0$'dır.
2. İspat, $\mathcal{O}(-m)$ demetlerinin bir $\mathcal{E}$ toplamı için $H^{n-i}(P, \mathcal{E}) = 0$ olmasını gerektirir. $m = 0$ ve $i = n$ için bu grup $H^0(\mathcal{O}^r) \neq 0$'dır.
3. Yalnızca $i = 2$. Koszul kompleksinin dualinin son dönüşümü $\omega(1)^2 \to \omega(2)$'dir ve koçekirdeği $\omega(2)|_L = \mathcal{O}_L(-2)$'dir.
:::

::: answer chk:sdua-dualizing

1. @eq:sdua-hypersurface gereğince $\omega^\circ_X \cong \mathcal{O}_X(-2)$'dir, dolayısıyla $h^0(\omega^\circ_X(2)) = h^0(\mathcal{O}_X) = 1$'dir. Ama $\omega_{Y_i}(2) \cong \mathcal{O}_{Y_i}(-1)$'in sıfırdan farklı kesiti yoktur. Demek ki iki demet izomorf değildir.
2. Bu grup $H^n(X, \mathcal{F})$'nin dualidir. Bu $0$'dır, çünkü $\mathcal{F}$, boyutu $n$'den küçük olan desteği üzerindeki bir demettir (@prop:drvf-closed, @thm:shfc-vanishing).
3. Burada $N = 1$ ve $d = 2$'dir. Demek ki $\omega^\circ_X \cong \mathcal{O}_X(0) = \mathcal{O}_X$'tir ve $H^0(X, \mathcal{O}_X)$'in boyutu $2$'dir.
:::

::: answer chk:sdua-cohen-macaulay

1. Madde 2 gösterir. Halkanın boyutu $1$'dir ve $(x, y)$, $x \neq 0$'ın sıfırlayanıdır. Demek ki $\dim B/(x, y) = 0$ olan bir ilişkili asaldır.
2. $x + y + z$ elemanı hiçbir eksenin üzerinde $0$ değildir ve halka indirgenmiştir, dolayısıyla bu eleman sıfır bölen değildir. Bölüm halkasında $z = -x - y$'dir ve bağıntılar $xy = 0$, $y^2 = 0$, $x^2 = 0$ olur. Demek ki $1, x, y$ bir tabandır ve boyut $3$'tür.
3. Evet. Birleşim bir denklemle, iki doğrusal denklemin çarpımıyla verilir. Demek ki @prop:sdua-cm-rules önermesinin 3. maddesi uygulanır.
:::

::: answer chk:sdua-duality

1. Bileşenlerin boyutları $1$ ve $0$'dır. Nokta nedeniyle $H^0(X, \mathcal{O}_X(-q))$ grubu $0$ değildir.
2. Bunlar sırasıyla $H^2(X, \mathcal{L}^\vee \otimes \omega^\circ_X)$, $H^1(X, \mathcal{L}^\vee \otimes \omega^\circ_X)$ ve $H^0(X, \mathcal{L}^\vee \otimes \omega^\circ_X)$'in dualidir.
3. $D$ birleşimi, $\mathcal{O}(D) \cong \mathcal{O}(2)$ olan bir efektif bölendir ve bu demet boldur. Demek ki $D$ bağlantılıdır. Ayrık iki doğru, boş olmayan ve ayrık iki kapalı alt kümenin birleşimi olurdu.
:::

::: answer chk:sdua-computed

1. $r = 3$ ve $d_1 + d_2 + d_3 = 5$ gerekir. Demek ki tipler, sıra farkıyla, $(1, 1, 3)$ ve $(1, 2, 2)$'dir.
2. $\omega_X \cong \mathcal{O}_X(4 - 4) = \mathcal{O}_X$'tir. Demek ki $h^2(\mathcal{O}_X) = h^0(\omega_X) = 1$'dir ve @prop:cpsp-hypersurface gereğince $h^1(\mathcal{O}_X) = 0$'dır.
3. $f_\ast\mathcal{O}(-2)$'nin rankı $2$'dir, sıfırdan farklı kesiti yoktur ve $h^1 = 1$'dir. Demek ki $\mathcal{O}(-2) \oplus \mathcal{O}(-1)$'dir. Öteki taraf $\mathcal{H}om(\mathcal{O} \oplus \mathcal{O}(-1), \mathcal{O}(-2)) = \mathcal{O}(-2) \oplus \mathcal{O}(-1)$'dir.
:::

::: answer chk:sdua-residues

1. $\frac{dz}{z} + \frac{dz}{z - 1}$. Her toplananın $\infty$'daki rezidüsü $-1$'dir.
2. $\frac{dz}{z} = \frac{du}{2z^2} = \frac{du}{2u}$'dur, dolayısıyla iz $2 \cdot \frac{du}{2u} = \frac{du}{u}$'dur. $\frac{dz}{z}$'nin $0$'ın üstündeki biricik noktadaki rezidüsü $1$'dir ve $\frac{du}{u}$'nun rezidüsü de $1$'dir.
3. Bütün global $\mathcal{O}_C \to \Omega_C$ homomorfizmaları $\omega$'nın katlarıdır. $P$'de, $c \neq 0$ ile $\omega = (c + \cdots)dt$ yazın. Koşul $-2 + ac = 0$'dır. Demek ki böyle tam olarak bir $a$ vardır: $a = 2/c$.
:::

::: answer chk:sdua-grothendieck

1. Burada $f^!k = \omega_X[n]$'dir ve formül $R\Gamma(X, \mathcal{E}^\vee \otimes \omega_X)[n] \cong \operatorname{Hom}_k(R\Gamma(X, \mathcal{E}), k)$ biçimini alır. $-i$ derecesinde bu, $H^{n-i}(X, \mathcal{E}^\vee \otimes \omega_X) \cong H^i(X, \mathcal{E})^\vee$'dir.
2. $g^!k = \omega_P[N]$'dir ve $i_\ast i^!$, $R\mathcal{H}om(\mathcal{O}_X, -)$'dir. Demek ki $j$ derecesindeki kohomoloji demeti $\mathcal{E}xt^{N+j}_P(\mathcal{O}_X, \omega_P)$'dir. Yalnızca $-n \leq j \leq 0$ için sıfırdan farklı olabilir ve $-n$ derecesinde $\omega^\circ_X$'tir.
:::

## Alıştırmalar

::: solution exr:sdua-quintic
*Madde 1.* @eq:sdua-hypersurface gereğince $\omega^\circ_C \cong \mathcal{O}_C(5 - 3) = \mathcal{O}_C(2)$'dir. Demek ki $H^1(\mathcal{O}_C(m))$, $H^0(\mathcal{O}_C(2 - m))$'nin dualidir ve $m' = 2 - m$'dir.

*Madde 2.* @thm:cpsp-intersection gereğince $h^0(\mathcal{O}_C(m))$, $m$. dereceden formların uzayının boyutu eksi $m - 5$. dereceden formların uzayının boyutudur. $m = 0, 1, 2, 3, 4$ için bu $1, 3, 6, 10, 15$'tir. $m \geq 3$ için $\binom{m+2}{2} - \binom{m-3}{2} = 5m - 5$'tir; burada ikinci terim $m = 3$ ve $m = 4$ için $0$'dır. $m < 0$ için $0$'dır. 1. madde gereğince $h^1(\mathcal{O}_C(m)) = h^0(\mathcal{O}_C(2 - m))$'dir. Bu, $m \geq 3$ için $0$'dır, sonra $m = 2, 1, 0$ için $1, 3, 6$ ve $m \leq -1$ için $5(2 - m) - 5 = 5 - 5m$'dir.
:::

::: solution exr:sdua-point-extension
*Madde 1.* $\operatorname{Ext}^i(k(P), \omega_C)$, $H^{1-i}(k(P))$'nin dualidir. Demek ki boyutlar $i = 0$ için $0$, $i = 1$ için $1$'dir.

*Madde 2.* $\mathcal{O}_C(-P)$ demeti tersinirdir. Demek ki $\mathcal{O}_C \to \mathcal{O}_C(P)$ kompleksini, yani içermeyi elde ederiz. Dolayısıyla $\mathcal{E}xt^1(k(P), \mathcal{O}_C) = \mathcal{O}_C(P)/\mathcal{O}_C$'dir; bu $k(P)$'ye izomorftur ve öteki demetler $0$'dır. $i = 0, 1$ için $\operatorname{Ext}^i$ gruplarının boyutları $0$ ve $1$'dir. $P$'nin yakınında $\omega_C \cong \mathcal{O}_C$ olduğundan bu, 1. maddeyle uyuşur.

*Madde 3.* $0 \to \mathcal{O}_C \to \mathcal{O}_C(P) \to k(P) \to 0$. $\mathcal{O}_C(P)$ burulmasız olduğu, $k(P)$ ise olmadığı için parçalanmaz.
:::

::: solution exr:sdua-quadric
*Madde 1.* $\omega^\circ_Q \cong \mathcal{O}_Q(-2)$'dir. $m \geq 0$ için $h^0(\mathcal{O}_Q(m)) = \binom{m+3}{3} - \binom{m+1}{3} = (m + 1)^2$'dir, $m < 0$ için ise $0$'dır. Bütün $h^1$'ler $0$'dır. Dualite gereğince $h^2(\mathcal{O}_Q(m)) = h^0(\mathcal{O}_Q(-2 - m))$'dir. Bu, $m \leq -2$ için $(m + 1)^2$, $m \geq -1$ için $0$'dır.

*Madde 2.* @exr:smo-products gereğince $\Omega_Q$, $\mathcal{O}(-2)$'nin iki geri çekmesinin toplamıdır, dolayısıyla $\omega_Q \cong \mathcal{O}(-2, -2)$'dir. Bu $\mathcal{O}_Q(-2)$'dir. @thm:cech-kunneth gereğince $m \geq 0$ için $h^0(\mathcal{O}(m, m)) = h^0(\mathcal{O}(m))^2 = (m + 1)^2$ ve $m \leq -2$ için $h^2(\mathcal{O}(m, m)) = h^1(\mathcal{O}(m))^2 = (-m - 1)^2$'dir. Ayrıca çarpanlardan biri her zaman $0$ olduğundan $h^1(\mathcal{O}(m, m)) = 2h^0(\mathcal{O}(m))h^1(\mathcal{O}(m)) = 0$'dır.

*Madde 3.* Hiçbiri. 1. madde yalnızca denklemin derecesini kullanır.
:::

::: solution exr:sdua-dimension-zero
*Madde 1.* $X$, $k$ üzerinde sonludur, dolayısıyla projektiftir ve $n = 0$'dır. $X$ üzerindeki bir koherent demet, $k$ üzerinde sonlu boyutlu bir $M$ $B$-modülüdür. $\varphi \mapsto (m \mapsto \varphi(m)(1))$ ile verilen $\operatorname{Hom}_B(M, B^\vee) \to \operatorname{Hom}_k(M, k)$ dönüşümü, tanımdaki dönüşümdür. Tersi, $\mu$'yü $m \mapsto (b \mapsto \mu(bm))$ homomorfizmasına gönderir. Demek ki eşleme mükemmeldir.

*Madde 2.* $\lambda(x^{e-1}) = 1$ ve $j < e - 1$ için $\lambda(x^j) = 0$ olsun. O zaman $(x^i\lambda)(x^j)$, $i + j = e - 1$ için $1$, yoksa $0$'dır. Demek ki $x^i\lambda$'lar, ters sırada, dual tabandır ve $b \mapsto b\lambda$ bir $B \to B^\vee$ izomorfizmasıdır.

*Madde 3.* $\mathfrak{n} = (x, y)$ olsun. $b \mapsto (xb, yb)$ olan $B \to B^2$ dönüşümünün devriği, görüntüsü $\mathfrak{n}B^\vee$ olan $(\lambda, \mu) \mapsto x\lambda + y\mu$ dönüşümüdür. Demek ki $B^\vee/\mathfrak{n}B^\vee$, $B \to B^2$'nin çekirdeğinin dualidir. Bu çekirdeği $x$ ve $y$ gerer. Demek ki $B^\vee/\mathfrak{n}B^\vee$'nin boyutu $2$, $B/\mathfrak{n}B$'nin boyutu ise $1$'dir.
:::

::: solution exr:sdua-simple-poles
*Madde 1.* $\frac{dz}{z}$'nin rezidüleri $0$'da $1$ ve $\infty$'da $-1$'dir. $\frac{dz}{z^2 + 1}$ formunun rezidüleri $i$'de $\frac{1}{2i}$ ve $-i$'de $-\frac{1}{2i}$'dir. $\infty$'da, $u = 1/z$ ile, $-\frac{du}{1 + u^2}$'dir, dolayısıyla kutup yoktur.

*Madde 2.* @thm:sdua-residues gereğince toplam $0$ olmalıdır. Karşıtı için, $P_i \neq \infty$ olan bütün noktalar üzerinden $\sum \frac{c_i\,dz}{z - P_i}$'yi alın. Bu noktalardaki rezidüleri doğrudur. $\infty$'da en çok basit bir kutbu vardır ve rezidüsü, aynı $i$'ler üzerinden, $-\sum c_i$'dir. $\infty$ verilen noktalardan biri ise bu doğru sayıdır, değilse $0$'dır. O zaman $\infty$'da kutup yoktur. Böyle iki formun farkının yalnızca rezidüsü $0$ olan basit kutupları vardır, dolayısıyla kutbu yoktur. Ayrıca $H^0(\mathbb{P}^1, \Omega) = H^0(\mathcal{O}(-2)) = 0$'dır.
:::

::: solution exr:sdua-splitting
*Madde 1.* İki taraf da direkt toplamlar için toplamsaldır, dolayısıyla $\mathcal{E} = \mathcal{O}(a)$ olsun. O zaman $\mathcal{E}^\vee(-2) = \mathcal{O}(-a - 2)$'dir. @cor:cpsp-numbers gereğince $h^1(\mathcal{O}(a))$, $a \leq -2$ için $-a - 1$, yoksa $0$'dır. $h^0(\mathcal{O}(-a - 2))$ de $a \leq -2$ için $-a - 1$, yoksa $0$'dır.

*Madde 2.* $\mathcal{E} = \Omega(-D)$ olsun. O zaman $\mathcal{E}^\vee \otimes \Omega = \mathcal{O}(D)$'dir. Bunun kesitleri, $z$'ye göre derecesi en çok $a$ olan polinomlardır; tabanı $1, z, \dots, z^a$'dır. $z^i$ ile $z^{-j-1}dz$'nin sınıfının eşlemesi $\operatorname{Res}_0(z^{i-j-1}dz)$'dir. Bu, $i = j$ için $1$, yoksa $0$'dır. Demek ki $a + 1$ sınıf doğrusal bağımsızdır. 1. madde gereğince $h^1(\Omega(-D)) = h^0(\mathcal{O}(D)) = a + 1$'dir. Demek ki bir taban oluştururlar ve $1, z, \dots, z^a$ dual tabandır.
:::

::: solution exr:sdua-embedded-point
*Madde 1.* $\mathcal{O}_X \to \mathcal{O}_L$'nin çekirdeği $x_0$ ile üretilir. $x_1 \neq 0$ haritası üzerinde $X$'in ideali $x_0/x_1$'i içerir, dolayısıyla orada çekirdek $0$'dır. $x_0 \neq 0$ haritası üzerinde $X$ şeması boştur. $x_2 = 1$ haritası üzerinde halka, $A = k[x_0, x_1]$ ile $A/(x_0^2, x_0x_1)$'dir. Orada $ax_0 \in (x_0^2, x_0x_1)$ olması ancak ve ancak $a \in (x_0, x_1)$ ise geçerlidir. Demek ki çekirdek $A/(x_0, x_1)$, yani $k(P)$ demetidir.

*Madde 2.* $-q$ ile burgu $k(P)$'yi değiştirmez. $H^0(\mathcal{O}_L(-q)) = 0$ olduğundan $h^0(\mathcal{O}_X(-q)) = h^0(k(P)) = 1$ elde ederiz. Demek ki @thm:sdua-duality teoreminin 2. koşulu $n = 1$ ile geçerli değildir ve $X$ Cohen-Macaulay değildir. $P$ dışında $X$, $L$ doğrusudur. Demek ki $P$'deki yerel halka, yani $k[x, y]/(x^2, xy)$'nin orijindeki yerel halkası, Cohen-Macaulay değildir.

*Madde 3.* $L$ için $0$ olmayan biricik demet $\mathcal{E}xt^1(\mathcal{O}_L, \omega) = \mathcal{O}_L(1 - 3) = \mathcal{O}_L(-2)$, $P$ için ise $\mathcal{E}xt^2(k(P), \omega) \cong k(P)$'dir. @eq:sdua-ext-long uzun tam dizisi $\mathcal{E}xt^1(\mathcal{O}_X, \omega) \cong \mathcal{O}_L(-2)$ ve $\mathcal{E}xt^2(\mathcal{O}_X, \omega) \cong k(P)$'yi verir. Demek ki $\omega^\circ_X \cong \mathcal{O}_L(-2)$'dir ve $0$ olarak etki edenler tam olarak $x_0$'ın katlarıdır.
:::

::: solution exr:sdua-quartic-cone
*Madde 1.* $p = s^3t$ ve $r = st^3$ olsun. O zaman $pr = s^4t^4$, $p^4 = (s^4)^3t^4$ ve $r^4 = s^4(t^4)^3$'tür. Demek ki $B/(s^4, t^4)$'ü $1, p, p^2, p^3, r, r^2, r^3$'ün sınıfları gerer.

*Madde 2.* $t^4 \cdot (s^3t)^2 = s^6t^6 = s^4 \cdot (st^3)^2 \in s^4B$'dir. Ama $(s^3t)^2 = s^4 \cdot s^2t^2$ ve $s^2t^2 \notin B$'dir. 1. maddenin denklemleri gereğince $B$, $k[s^4, t^4]$ polinom halkası üzerinde sonludur, dolayısıyla $\dim B = 2$'dir. $B$ afin bir tamlık bölgesi ve $\mathfrak{n}$ maksimal olduğundan $\dim B_\mathfrak{n} = 2$'dir (@prop:nlst-catenary). 1. madde gereğince $B_\mathfrak{n}/(s^4, t^4)$'ün boyutu $0$'dır. $B_\mathfrak{n}$ Cohen-Macaulay olsaydı $s^4, t^4$, @prop:sdua-cm-rules gereğince bir düzenli dizi olurdu. Demek ki $(s^3t)^2$, $s^4B_\mathfrak{n}$'de olurdu. O zaman sabit terimi $c \neq 0$ olan bir $g$ için $g \cdot (s^3t)^2 \in s^4B$ olurdu. $s^4B$ idealini tek terimliler gerer. $g \cdot (s^3t)^2$'nin $8$ dereceli parçası $c\,s^6t^2$'dir, dolayısıyla $s^6t^2 \in s^4B$ olurdu; bu bir çelişkidir.

*Madde 3.* $s^4$ ve $t^4$'ü içeren bir $\mathfrak{p}$ maksimal ideali, 1. maddenin denklemleri gereğince $p$ ve $r$'yi içerir, dolayısıyla $\mathfrak{n}$'dir. $B[1/s^4]$'te $t/s = s^3t/s^4$'tür. Demek ki $B[1/s^4] = k[s^4, s^{-4}, t/s]$'dir ve bu, iki değişkenli bir polinom halkasının bir yerelleştirmesidir. Aynısı $t^4$ için de geçerlidir. Demek ki öteki bütün yerel halkalar düzenlidir ve düzenli yerel halkalar Cohen-Macaulay'dir.
:::

::: solution exr:sdua-product
*Madde 1.* @exr:smo-products gereğince $\Omega_Z \cong p^\ast\Omega_X \oplus q^\ast\Omega_Y$'dir. Bir direkt toplamın en yüksek dış kuvveti, en yüksek dış kuvvetlerin tensör çarpımıdır.

*Madde 2.* @thm:shfc-vanishing gereğince Künneth formülünün $m + n$ derecesindeki biricik toplananı $H^m(X, \omega_X) \otimes H^n(Y, \omega_Y) \cong H^{m+n}(Z, \omega_Z)$'dir. Demek ki doğrusal form tanımlıdır. $\mathcal{F} = p^\ast\mathcal{E} \otimes q^\ast\mathcal{E}'$ olsun. O zaman $\operatorname{Hom}(\mathcal{F}, \omega_Z)$, $p^\ast(\mathcal{E}^\vee \otimes \omega_X) \otimes q^\ast(\mathcal{E}'^\vee \otimes \omega_Y)$'nin $H^0$ uzayıdır ve bu $\operatorname{Hom}(\mathcal{E}, \omega_X) \otimes \operatorname{Hom}(\mathcal{E}', \omega_Y)$'dir. Ayrıca $H^{m+n}(Z, \mathcal{F}) = H^m(X, \mathcal{E}) \otimes H^n(Y, \mathcal{E}')$'dür. Eşleme $(\varphi \otimes \varphi', \alpha \otimes \beta)$'yı $\operatorname{tr}_X(\varphi_\ast\alpha)\operatorname{tr}_Y(\varphi'_\ast\beta)$'ya gönderir. Dual tabanlarda gördüğümüz gibi, sonlu boyutlu uzayların iki mükemmel eşlemesinin tensör çarpımı mükemmeldir.

*Madde 3.* $\mathcal{O}_Z$ için $h^0 = 1$'dir ve başka kohomoloji yoktur. @cor:sdua-hodge-symmetry gereğince $\omega_Z$ için yalnızca $h^2 = 1$, $0$ değildir. $\Omega_Z = \mathcal{O}(-2, 0) \oplus \mathcal{O}(0, -2)$ için ise yalnızca $h^1 = 1 + 1 = 2$, $0$ değildir.
:::

::: solution exr:sdua-omega-endomorphisms
*Madde 1.* $\mathcal{F} = \omega^\circ_X$ ile @def:sdua-dualizing gereğince $\operatorname{Hom}(\omega^\circ_X, \omega^\circ_X)$ uzayı $H^n(X, \omega^\circ_X)$'in dualidir. $\mathcal{F} = \mathcal{O}_X$ ve $i = n$ ile @thm:sdua-duality gereğince $\operatorname{Ext}^n(\mathcal{O}_X, \omega^\circ_X) = H^n(X, \omega^\circ_X)$ uzayı $H^0(X, \mathcal{O}_X)$'in dualidir.

*Madde 2.* 1. madde gereğince dönüşümün birebir olduğunu göstermek yeter. $a \in H^0(X, \mathcal{O}_X)$, $\omega^\circ_X$ üzerinde $0$ olarak etki etsin. O zaman $H^n(X, \omega^\circ_X)$ üzerinde de $0$ olarak etki eder. $H^0(X, \mathcal{O}_X)$ ile dualite $\mathcal{F} = \mathcal{O}_X$'e göre doğaldır, dolayısıyla $H^0(X, \mathcal{O}_X)$ üzerinde $a$ ile çarpma $0$'dır. $1$'i $a$'ya gönderir, dolayısıyla $a = 0$'dır.

*Madde 3.* Orada $\omega^\circ_X \cong \mathcal{O}_L(-2)$'dir ve $\operatorname{Hom}(\omega^\circ_X, \omega^\circ_X) = H^0(L, \mathcal{O}_L)$'nin boyutu $1$'dir. Ama @exr:sdua-embedded-point alıştırmasındaki dizi ve $H^1(k(P)) = 0$ gereğince $H^0(X, \mathcal{O}_X)$'in boyutu $2$'dir.
:::

::: solution exr:sdua-torsion-free
*Madde 1.* $\eta$ jenerik nokta ve $\mathcal{T}$, $\omega^\circ_X$'ten, onun $\eta$'daki sapının sabit demetine giden dönüşümün çekirdeği olsun. Bu koherent bir demettir; $a \neq 0$ ile $as = 0$ ise $a$, $\eta$'da tersinir olduğundan $s \in \mathcal{T}(U)$'dur. $\mathcal{T}_\eta$ sapı $0$'dır, dolayısıyla $\mathcal{T}$'nin desteği, boyutu $n$'den küçük olan bir kapalı kümedir. @chk:sdua-dualizing içindeki ikinci soru gereğince $\operatorname{Hom}(\mathcal{T}, \omega^\circ_X) = 0$'dır. Demek ki $\mathcal{T} \to \omega^\circ_X$ içermesi $0$'dır ve $\mathcal{T} = 0$'dır.

*Madde 2.* $f$'nin görüntüsü, boyutu $n$ olan bir kapalı kümedir, dolayısıyla $f$ örtendir. $\xi$, $\mathbb{P}^n_k$'nin jenerik noktası ve $F = k(\mathbb{P}^n_k)$ olsun. $\xi$ üzerindeki lif yalnızca $X$'in jenerik noktasıdır, çünkü daha küçük bir kapalı alt kümenin görüntüsünün boyutu $n$'den küçüktür. Demek ki $(f_\ast\mathcal{O}_X)_\xi = K$'dir ve bu, $F$'nin sonlu bir genişlemesidir. @prop:sdua-finite gereğince $\omega^\circ_X$'in jenerik noktadaki sapı $\operatorname{Hom}_F(K, \omega_\xi) \cong \operatorname{Hom}_F(K, F)$'dir. Bunun $F$ üzerindeki boyutu $[K : F]$'dir, dolayısıyla $K$ üzerindeki boyutu $1$'dir.
:::

::: solution exr:sdua-divisors-quadric
*Madde 1.* $0 \to \mathcal{O}(-a, -b) \to \mathcal{O}_X \to \mathcal{O}_D \to 0$ dizisini kullanırız. $D \neq \varnothing$ olduğundan $(a, b) \neq (0, 0)$ ve $h^0(\mathcal{O}(-a, -b)) = 0$'dır. @thm:cech-kunneth gereğince $h^0(\mathcal{O}_X) = 1$ ve $h^1(\mathcal{O}_X) = 0$'dır. Demek ki $h^0(\mathcal{O}_D) = 1 + h^1(\mathcal{O}(-a, -b))$'dir. $a, b \geq 1$ için Künneth formülü $h^1 = 0$'ı verir ve $h^0(\mathcal{O}_D) = 1$'dir. $b = 0$ için $h^1 = h^1(\mathcal{O}(-a)) = a - 1$'i verir ve $h^0(\mathcal{O}_D) = a$'dır. $a = 0$ için $h^0(\mathcal{O}_D) = b$ elde ederiz.

*Madde 2.* $D$ ve $D'$ kesişmiyorsa $D + D'$ onların ayrık birleşimidir, dolayısıyla $h^0(\mathcal{O}_{D+D'}) \geq 2$'dir. 1. madde gereğince $a + a' = 0$ ya da $b + b' = 0$'dır. Demek ki tipler $(a, 0), (a', 0)$ ya da $(0, b), (0, b')$'dür. Bunların hepsi ortaya çıkar: farklı iki lifin katlarını alın.

*Madde 3.* $a, b \geq 1$ olan bölenleri kapsar, çünkü bu $\mathcal{O}(a, b)$'ler boldur. Koşul gerekli değildir. Bir lifin tipi $(1, 0)$'dır ve lif bağlantılıdır.
:::

::: solution exr:sdua-monomial-ideals
*Madde 1.* Önce Taylor kompleksinin neden bir çözülüm olduğunu görürüz. $c \geq 0$ olan $c \in \mathbb{Z}^n$ dereceli parçasında, $m_T$'nin $x^c$'yi böldüğü her $T$ için bir taban vektörü vardır. Bunlar, $m_i \mid x^c$ olan $i$'lerin kümesinin bütün alt kümeleridir. Bu küme boş değilse elimizdeki, dolu bir simpleksin kompleksidir ve tamdır. Boşsa yalnızca $e_\varnothing$ kalır ve $x^c \notin I$'dır.

Dual kompleksin $-m_T$ derecesinde $e_T^\vee$ taban vektörü vardır. Demek ki $a$ dereceli parçasında, $a + m_T$'nin negatif girdisi olmayan her $T$ için bir $x^{a + m_T}e_T^\vee$ taban vektörü vardır. Burada $m_T$ üssü de gösterir. Diferansiyel $T$'den $T \cup \{i\}$ kümelerine, bir simpleksel kompleksin işaretleriyle gider. $a \geq 0$ ise bütün $T$'ler ortaya çıkar ve kompleks $r \geq 1$ için tamdır.

*Madde 2.* Program bu kompleksi her $a$ için hesaplar ve sonuçları toplar. `cech.Cohomology` fonksiyonu Bölüm 2'dekidir.

```go file=examples/G14/duality/duality.go region=ext
// Ext returns the dimensions over F_p of the parts of degree d of Ext^i_A(A/I, A) for i = 0, 1, ..., where I is
// generated by the monomials with the given exponents.
func Ext(p, d int, ideal [][]int) []int {
    h := make([]int, len(ideal)+1)
    low, high := lowest(ideal), make([]int, len(ideal[0]))
    for j := range high {
        high[j] = d - sum(low) + low[j]
    }
    walk(low, high, func(a []int) {
        if sum(a) == d {
            for i, dim := range part(p, a, ideal) {
                h[i] += dim
            }
        }
    })
    return h
}

// part returns the part of the exponent a. The Taylor resolution of A/I has a generator e_T for each set T of monomials,
// in the degree of their least common multiple. The part a of its dual has a basis vector for each T such that a plus
// the exponent of the least common multiple has no negative entry.
func part(p int, a []int, ideal [][]int) []int {
    if slices.Min(a) >= 0 {
        return nil // each set T occurs, also the empty one, and the complex is exact
    }
    return append([]int{0}, cech.Cohomology(p, len(ideal), func(set int) bool {
        for j := range a {
            lcm := 0
            for i, g := range ideal {
                if set&(1<<i) != 0 {
                    lcm = max(lcm, g[j])
                }
            }
            if a[j]+lcm < 0 {
                return false
            }
        }
        return true
    })...)
}
```

$-6 \leq d \leq 0$ dereceleri hangi modüllerin $0$ olduğunu gösterir. 1. madde gereğince $a$ dereceli parça yalnızca $\min(a_i, 0)$ sayılarına bağlıdır ve bir $-a_i$, $x_i$'nin $m_T$'lerdeki bütün üslerinden büyükse $0$'dır. İdeallerimiz için $a_i$ sayıları ilk iki idealde en az $-2$, ötekilerde en az $-1$'dir. Demek ki $0$ olmayan bir modülün bu aralıkta sıfırdan farklı bir parçası vardır. Program $\mathbb{F}_2$ ve $\mathbb{F}_5$ üzerinde $-6 \leq d \leq 3$ için çalıştı ve sonuçlar aynıydı.

| ideal | $\dim B$ | $\operatorname{Ext}^i_A(B, A) \neq 0$ | $d$ derecesindeki boyut |
| --- | --- | --- | --- |
| $(x^2, xy)$ | $1$ | $i = 1$ | $d \geq -1$ için $1$ |
| | | $i = 2$ | $d = -3$ için $1$ |
| $(x^2, xy, y^2)$ | $0$ | $i = 2$ | $d = -3$ için $2$, $d = -2$ için $1$ |
| $(xy, yz, zx)$ | $1$ | $i = 2$ | $d = -3$ için $2$, $d \geq -2$ için $3$ |
| $(xz, xw, yz, yw)$ | $2$ | $i = 2$ | $d \geq -2$ için $2(d + 3)$ |
| | | $i = 3$ | $d = -4$ için $1$ |
| $(ab, bc, cd, de, ea)$ | $2$ | $i = 3$ | $d = -5$ için $1$, $d \geq -4$ için $5(d + 5)$ |

Satırlar metinle uyuşur. Birincisi @exr:sdua-embedded-point alıştırmasının yerel durumudur. İkincisi @exr:sdua-dimension-zero alıştırmasında, üçüncüsü @ex:sdua-three-axes örneğinde, dördüncüsü @eq:sdua-planes-omega eşitliklerindedir.

*Madde 3.* $N$ değişkenlerin sayısı olsun. Orijinde $B$, ancak ve ancak orada $i > N - \dim B$ için $\operatorname{Ext}^i_A(B, A) = 0$ ise Cohen-Macaulay'dir (@thm:sdua-cm-ext). $0$ olmayan bir dereceli modül orijinde de $0$ değildir. Demek ki ikinci, üçüncü ve beşinci halka Cohen-Macaulay'dir, birinci ve dördüncü değildir.
:::

::: solution exr:sdua-finite-free
*Madde 1.* $M \neq 0$ olsun. @thm:sdua-cm-ext teoreminin ispatında, matrislerinin elemanları $\mathfrak{m}$ maksimal idealinde olan, sonlu uzunluklu bir $0 \to F_p \to \cdots \to F_0 \to M \to 0$ serbest çözülümü bulduk. $F_p \neq 0$ olsun. $p > 0$ ise $\operatorname{Ext}^p_A(M, A)$, $F_{p-1}^\vee \to F_p^\vee$'nin koçekirdeğidir. Görüntü $\mathfrak{m}F_p^\vee \neq F_p^\vee$'dedir. Demek ki $\operatorname{Ext}^p_A(M, A) \neq 0$'dır; bu, varsayıma aykırıdır. Demek ki $p = 0$ ve $M \cong F_0$'dır.

*Madde 2.* @prop:sfin-ample-finite gereğince $\mathcal{L} = \pi^\ast\mathcal{O}(1)$ boldur ve @thm:lbd-ample gereğince bir $m \geq 1$ için $\mathcal{L}^m$ çok boldur. Demek ki $X$, $\mathcal{O}_X(1) = \mathcal{L}^m$ olacak biçimde bir $\mathbb{P}^N_k$'nin kapalı bir alt şemasıdır. $\mathcal{E} = \pi_\ast\mathcal{O}_X$ olsun. @cor:cech-affine-morphism ve izdüşüm formülü (@prop:cech-projection) gereğince
$$ H^i(X, \mathcal{L}^{-mq}) \cong H^i(P, \mathcal{E}(-mq)) . $$
@thm:sdua-projective-space gereğince bu, $\operatorname{Ext}^{n-i}_P(\mathcal{E}(-mq), \omega_P)$'nin dualidir. @prop:sdua-ext-twist gereğince bütün büyük $q$'lar için bu $H^0(P, \mathcal{E}xt^{n-i}(\mathcal{E}, \omega_P)(mq))$'dur. Büyük $q$ için burgulanmış bu demet global üreteçlidir. Demek ki grup, ancak ve ancak $\mathcal{E}xt^{n-i}(\mathcal{E}, \omega_P) = 0$ ise bütün büyük $q$'lar için $0$'dır. $j > n$ için $\mathcal{E}xt^j(\mathcal{E}, \omega_P)$ demeti her zaman $0$'dır, çünkü aynı yolla $\operatorname{Ext}^{j}_P(\mathcal{E}(-mq), \omega_P) = 0$'dır.

@thm:sdua-duality gereğince $X$ ancak ve ancak bu, her $i < n$ için geçerli ise, yani her $j > 0$ için $\mathcal{E}xt^j(\mathcal{E}, \omega_P) = 0$ ise Cohen-Macaulay'dir. Saplar, $A = \mathcal{O}_{P, y}$ düzenli yerel halkalarıyla, $\operatorname{Ext}^j_A(\mathcal{E}_y, A)$ gruplarıdır. 1. madde gereğince bunlar bütün $j > 0$ ve bütün $y$'ler için ancak ve ancak bütün $\mathcal{E}_y$'ler serbest ise $0$'dır. Bir koherent demet için bu, $\mathcal{E}$'nin yerel serbest olduğu anlamına gelir.

*Madde 3.* Nokta $X$ üzerinde olmadığından $X$'in denklemi $c \neq 0$ ile $cx_{n+1}^d + \cdots$'dir. $\mathbb{P}^n_k$'nin $x_i \neq 0$ haritası üzerinde $X$ şeması, $w = x_{n+1}/x_i$ ile $\operatorname{Spec} R[w]/(g)$'dir; burada $R$ haritanın halkasıdır ve $g$, derecesi $d$ olan monik bir polinomun $c$ katıdır. Demek ki $1, w, \dots, w^{d-1}$, $R$ üzerinde bir tabandır. $x_{n+1}^j$ ile çarpma global bir $\mathcal{O}(-j) \to \pi_\ast\mathcal{O}_X$ dönüşümüdür ve harita üzerinde $x_i^{-j}$ üretecini $w^j$'ye gönderir. Demek ki $0 \leq j < d$ için bu dönüşümlerin toplamı bir izomorfizmadır.
:::

::: solution exr:sdua-normal-surface
*Madde 1.* @thm:lbd-ample gereğince bir $m \geq 1$ için $\mathcal{L}^m$ çok boldur. Demek ki $X$, $\mathcal{O}_X(1) = \mathcal{L}^m$ olacak biçimde bir $\mathbb{P}^N_k$'nin kapalı bir alt şemasıdır. $0 \leq b < m$ ile $q = ma + b$ yazın. O zaman $\mathcal{L}^{-q} = \mathcal{L}^{-b} \otimes \mathcal{O}_X(-a)$'dır. @cor:sdua-enriques-severi sonucunu $m$ tane $\mathcal{E} = \mathcal{L}^{-b}$ demetine uygularız. Büyük $q$ için $a$ sayısı her $b$ için yeterince büyüktür.

*Madde 2.* $0 \to \mathcal{L}^{-q} \to \mathcal{O}_X \to \mathcal{O}_{D_q} \to 0$ dizisi, çekirdeğin $H^1(X, \mathcal{L}^{-q})$'nun bir bölüm uzayı olduğunu gösterir. Bu, büyük $q$ için $0$'dır.

*Madde 3.* @eq:sdua-planes-numbers gereğince bütün $q \geq 1$'ler için $h^1(\mathcal{O}_X(-q)) = 1$'dir. Yüzey normal değildir, çünkü ortak noktadaki yerel halka bir tamlık bölgesi değildir.
:::

::: solution exr:sdua-double-cover
*Madde 1.* $u$, $Q$'da bir parametre olsun. $Q$'nun üstünde iki nokta varsa ikisi için de $e_P = 1$'dir ve $u$ ikisinde de bir parametredir. Demek ki iki rezidü de $\operatorname{Res}_Q\theta$'dır. Bir $P$ noktası varsa bir $t$ parametresi ve $v(0) \neq 0$ ile $u = t^2v$'dir. $\operatorname{char} k \neq 2$ olduğundan $v$'nin $k[[t]]$'de bir karekökü vardır. Demek ki $t$'yi $u = t^2$ olacak biçimde seçebiliriz. O zaman $u^jdu = 2t^{2j+1}dt$'dir. Rezidüsü $j = -1$ için $2$, öteki bütün $j$'ler için $0$'dır.

*Madde 2.* $K$ cisminin $k(x)$ üzerindeki tabanı $1, y$'dir ve $dx$, $\Omega_K$'yi üretir. Demek ki $a, b \in k(x)$ ile $\omega = (a + by)dx$'tir. O zaman $\mathbb{P}^1_k$ üzerinde $\theta = 2a\,dx$ ile $\omega + \sigma^\ast\omega = 2a\,dx = \pi^\ast\theta$'dır. $\operatorname{Res}_P(\sigma^\ast\omega) = \operatorname{Res}_{\sigma(P)}\omega$'dır, dolayısıyla $\omega$ ile $\sigma^\ast\omega$'nın rezidü toplamları aynıdır. 1. madde gereğince
$$ 2\sum_P\operatorname{Res}_P\omega = \sum_P\operatorname{Res}_P\pi^\ast\theta = 2\sum_Q\operatorname{Res}_Q\theta = 0 , $$
ve $2$, $k$'de tersinirdir.

*Madde 3.* $a$'nın üstünde $y = b$ ve $y = -b$ olan iki nokta vardır ve $x - a$ ikisinde de bir parametredir. Rezidüler $1/y$'nin değerleri, yani $\frac{1}{b}$ ve $-\frac{1}{b}$'dir.
:::

::: solution exr:sdua-gap-surface
*Madde 1.* @prop:smo-permanence gereğince $\mathbb{P}^1_k \times \mathbb{P}^1_k$, $k$ üzerinde pürüzsüzdür, dolayısıyla @cor:sdua-smooth gereğince $X$ Cohen-Macaulay'dir. Segre gömmesi $\mathcal{O}(1)$'i $\mathcal{O}(1, 1)$'e geri çeker ve $i^\ast\mathcal{O}(1) = \mathcal{O}(4)$'tür. Demek ki $\mathcal{O}_X(m) \cong \mathcal{O}(4m, m)$'dir. Künneth formülü gereğince
$$ h^1(\mathcal{O}(4m, m)) = h^0(\mathcal{O}(4m))h^1(\mathcal{O}(m)) + h^1(\mathcal{O}(4m))h^0(\mathcal{O}(m)) . $$
$m \geq 0$ için sağdaki iki $h^1$ de $0$'dır, $m < 0$ için ise iki $h^0$ da $0$'dır.

*Madde 2.* @eq:sfin-gap gereğince $h^1(\mathcal{I}(m))$, $m$. dereceden formların kısıtlamalarının $H^0(\mathcal{O}(4m, m))$'deki koboyutudur. Kısıtlama $\mathbb{P}^3_k \times \mathbb{P}^1_k$ üzerinden geçer. Orada $m$ tane $z_{ij} = x_iy_j$ koordinatının çarpımları, $x_i$'lerdeki $m$. dereceden bir tek terimli ile $y_j$'lerdeki bir tanesinin bütün çarpımlarını verir. Demek ki görüntü $V_m \otimes H^0(\mathcal{O}(m))$'dir; burada $V_m \subseteq H^0(\mathbb{P}^1, \mathcal{O}(4m))$, $\mathbb{P}^3_k$ üzerindeki $m$. dereceden formların görüntüsüdür. Koboyut $h^1(\mathcal{I}_{C_4}(m)) \cdot h^0(\mathcal{O}(m))$'dir. $C_4$ için birinci çarpan $m = 1$ için $1$, öteki bütün $m$'ler için $0$'dır (Kısım 4.1). Demek ki $h^1(\mathcal{I}(1)) = 2$ ve $m \neq 1$ için $h^1(\mathcal{I}(m)) = 0$'dır.

*Madde 3.* $T$, $\bigoplus_m H^0(\mathcal{O}(4m, m))$'nin bir alt halkasıdır, dolayısıyla bir tamlık bölgesidir. $0$, $X$'in bir rasyonel noktasının ideali ve $\mathfrak{n}$ bir asal zinciridir, dolayısıyla $\dim T_\mathfrak{n} \geq 2$'dir. $s \in H^0(X, \mathcal{O}_X(1))$, $T_1$'de olmayan bir kesit olsun. 2. madde gereğince $T_2 = H^0(X, \mathcal{O}_X(2))$'dir, dolayısıyla her $z$ koordinatı için $z s \in T$'dir. $T$'deki sınıfı $0$ olmayan bir $x$ koordinatı seçin. $xs \in T$ elemanı $xT$'de değildir ve bütün $z$'ler için $z \cdot xs = x \cdot zs \in xT$'dir. Demek ki $\mathfrak{n}$, $T/xT$'nin sıfırdan farklı bir elemanını sıfırlar. Bu, $\mathfrak{n}$'de de geçerli kalır. Demek ki $T_\mathfrak{n}$'nin $x$ düzenli dizisi devam ettirilemez. @lem:sdua-depth lemmasının 2. maddesi gereğince uzunluğu $2$ olan bir düzenli dizi yoktur ve $T_\mathfrak{n}$ Cohen-Macaulay değildir.
:::

::: solution exr:sdua-linkage
Bütün burgular, $X$, $C$ ve $C'$'ye kısıtlanmış $\mathcal{O}_P(1)$ iledir. @eq:sdua-complete-intersection gereğince $\omega^\circ_X \cong \mathcal{O}_X(e)$'dir. Buradaki bütün şemaların boyutu $1$'dir. Bileşenlerinin boyutu $1$ olan bir $D$ Cohen-Macaulay şeması için @thm:sdua-duality, $h^i(\omega^\circ_D(m)) = h^{1-i}(\mathcal{O}_D(-m))$'yi verir, dolayısıyla $\chi(\omega^\circ_D(m)) = -\chi(\mathcal{O}_D(-m))$'dir.

*Madde 1.* $C \to X$ içermesi için @prop:sdua-finite gereğince $\omega^\circ_C = \mathcal{H}om_X(\mathcal{O}_C, \omega^\circ_X) \cong \mathcal{J}'(e)$'dir.

*Madde 2.* $X \neq C$ olduğundan $\mathcal{J} \neq 0$'dır, dolayısıyla $\mathcal{J}' \neq \mathcal{O}_X$ ve $C' \neq \varnothing$'dir. $x \in C'$ kapalı bir nokta, $A = \mathcal{O}_{X, x}$ ve $J, J' \subseteq A$ ideallerin sapları olsun. $A$ halkası, boyutu $1$ olan bir Cohen-Macaulay halkasıdır, dolayısıyla maksimal ideali sıfır bölen olmayan bir $u$ içerir. $J'$, $J$'nin sıfırlayanı olduğundan, $a \mapsto (c \mapsto ac)$ ile verilen $A/J' \to \operatorname{Hom}_A(J, A)$ dönüşümü birebirdir. Şimdi $u$, $\operatorname{Hom}_A(J, A)$ üzerinde, dolayısıyla $A/J'$ üzerinde de sıfır bölen değildir. Demek ki $\mathcal{O}_{C', x} = A/J'$, boyutu $1$ olan bir Cohen-Macaulay halkasıdır.

Birinci madde gereğince $\mathcal{J}' \neq 0$'dır, dolayısıyla $C' \neq X$'tir. $0 \to \mathcal{J}' \to \mathcal{O}_X \to \mathcal{O}_{C'} \to 0$ dizisi ve 1. madde şunu verir:
$$ \chi(\mathcal{O}_{C'}(m)) = \chi(\mathcal{O}_X(m)) - \chi(\omega^\circ_C(m - e)) = \chi(\mathcal{O}_X(m)) + \chi(\mathcal{O}_C(e - m)) . $$
$C''$, $X$ aracılığıyla $C'$ ile bağlaşık olan şema olsun. İdeali $\mathcal{J}'$'nün sıfırlayanıdır, dolayısıyla $\mathcal{J}$'yi içerir ve $C'' \subseteq C$'dir. Formülü iki kez uygularız:
$$ \chi(\mathcal{O}_{C''}(m)) = \chi(\mathcal{O}_X(m)) + \chi(\mathcal{O}_X(e - m)) + \chi(\mathcal{O}_C(m)) = \chi(\mathcal{O}_C(m)) . $$
Burada ilk iki terim, $X$ üzerindeki dualite gereğince birbirini götürür. Demek ki $\mathcal{O}_C \to \mathcal{O}_{C''}$'nün $\mathcal{K}$ çekirdeği için bütün $m$'lerde $\chi(\mathcal{K}(m)) = 0$'dır. Büyük $m$ için bu $h^0(\mathcal{K}(m))$'dir ve $\mathcal{K}(m)$ global üreteçlidir. Demek ki $\mathcal{K} = 0$ ve $C'' = C$'dir.

*Madde 3.* @thm:cpsp-intersection teoremindeki $\chi(\mathcal{O}_X(m)) = \binom{m+3}{3} - \binom{m-a+3}{3} - \binom{m-b+3}{3} + \binom{m-a-b+3}{3}$ polinomunun doğrusal terimi $abm$'dir. Dualite gereğince $m \mapsto e - m$ altında işaret değiştirir. Demek ki $\chi(\mathcal{O}_X(m)) = ab\bigl(m - \frac{e}{2}\bigr)$'dir. Bunu $\chi(\mathcal{O}_{C'}(m))$ formülünde yerine koyar ve katsayıları karşılaştırırız. Doğrusal terimler $\deg C' = ab - \deg C$'yi verir. Sabit terimler $1 - p_a(C') = -\frac{abe}{2} + e\deg C + 1 - p_a(C)$'yi verir. Demek ki $p_a(C) - p_a(C') = \frac{e}{2}(2\deg C - ab) = \frac{e}{2}(\deg C - \deg C')$'dür.

*Madde 4.* @thm:cpsp-intersection gereğince $X$ üzerindeki $m$. dereceden bütün formlar $P$'den gelir. Demek ki @eq:sfin-gap gereğince $H^1(\mathcal{I}_C(m))$, $\rho : H^0(\mathcal{O}_X(m)) \to H^0(\mathcal{O}_C(m))$ kısıtlamasının koçekirdeğidir. Aynı biçimde $H^1(\mathcal{I}_{C'}(e - m))$, $H^0(\mathcal{O}_X(e - m)) \to H^0(\mathcal{O}_{C'}(e - m))$'nin koçekirdeğidir. Uzun tam dizi gereğince bu, $H^1(\mathcal{J}'(e - m)) \to H^1(\mathcal{O}_X(e - m))$'nin çekirdeğidir. 1. madde gereğince bu, $\varphi \mapsto \varphi(1)$'den gelen
$$ \epsilon : H^1(\omega^\circ_C(-m)) \to H^1(\omega^\circ_X(-m)) $$
dönüşümüdür. @prop:sdua-finite gereğince $\operatorname{tr}_C$, bu dönüşümden sonra $\operatorname{tr}_X$'tir. Demek ki $s \in H^0(\mathcal{O}_X(m))$ ve $\alpha \in H^1(\omega^\circ_C(-m))$ için $\operatorname{tr}_C(\rho(s)\alpha) = \operatorname{tr}_X(s\,\epsilon(\alpha))$'dır. Bu, $C$ ve $X$'in dualiteleri altında $\epsilon$'un, $\rho$'nun devriği olduğunu söyler. Demek ki $\epsilon$'un çekirdeği $\rho$'nun koçekirdeğinin dualidir.

*Madde 5.* Burada $e = 1$, $\deg C = 4$ ve $p_a(C) = 0$'dır. Demek ki $\deg C' = 2$'dir ve $0 - p_a(C') = \frac{1}{2}(4 - 2)$, $p_a(C') = -1$'i verir. 4. madde gereğince $h^1(\mathcal{I}_{C'}(m)) = h^1(\mathcal{I}_{C_4}(1 - m))$'dir. Bu, $m = 0$ için $1$, öteki bütün $m$'ler için $0$'dır. Ayrık iki doğrunun sayıları bunlardır. Bir örnek için $X$'i $x_0x_3 = x_1x_2$ ve $x_0x_2^2 = x_1^2x_3$ denklemleriyle alın. Kuadrik üzerinde, $(p : q), (r : s) \in \mathbb{P}^1$ ile $x_0 = pr$, $x_1 = ps$, $x_2 = qr$, $x_3 = qs$'dir. İkinci denklem $pq(qr^3 - ps^3) = 0$ olur. Demek ki $X$, $C_4$ ile $x_0 = x_1 = 0$ ve $x_2 = x_3 = 0$ doğrularının birleşimidir.

Bu alıştırma, Migliore ve Nagel'in notlarının Kısım 5'ini izler [@migliorenagel2002]. 3. maddenin formülü onların Açıklama 5.14'ü, örnek ise oradaki Örnek 5.15'tir. Onlar dereceli halkalarla çalışır. Dualleyici demetle verilen ispat bizimdir.
:::

::: solution exr:sdua-lean
Kâğıt üzerinde: $fa = 0$, $a = 0$'ı gerektiriyorsa $c \mapsto (-gc, fc)$ birebirdir. $fa + gb = 0$ olsun. O zaman $gb = f \cdot (-a)$'dır, dolayısıyla bir $c$ için $b = fc$'dir. Şimdi $f(a + gc) = 0$'dır, dolayısıyla $a = -gc$'dir. Polinom halkası için $x_1a = x_0b$ olsun. $x_0$ elemanı asaldır ve $x_1$'i bölmez, dolayısıyla $a$'yı böler. Lean ispatının adımları aynıdır.

```lean
import Mathlib.RingTheory.Regular.RegularSequence
import Mathlib.Algebra.MvPolynomial.Division
import Mathlib.Algebra.Exact.Basic
import Mathlib.Tactic.LinearCombination

open RingTheory.Sequence MvPolynomial

theorem weaklyRegular_pair {R : Type*} [CommRing R] {f g : R} :
    IsWeaklyRegular R [f, g] ↔
      (∀ a, f * a = 0 → a = 0) ∧ ∀ a b, g * a = f * b → ∃ c, a = f * c := by
  rw [isWeaklyRegular_cons_iff, isWeaklyRegular_cons_iff]
  simp only [IsWeaklyRegular.nil, and_true]
  refine and_congr (by rw [isSMulRegular_iff_right_eq_zero_of_smul]; rfl) ?_
  rw [isSMulRegular_quotient_iff_mem_of_smul_mem]
  simp only [Submodule.mem_smul_pointwise_iff_exists, Submodule.mem_top, true_and,
    smul_eq_mul]
  constructor
  · intro h a b hab
    obtain ⟨c, hc⟩ := h a ⟨b, hab.symm⟩
    exact ⟨c, hc.symm⟩
  · rintro h a ⟨b, hb⟩
    obtain ⟨c, hc⟩ := h a b hb.symm
    exact ⟨c, hc.symm⟩

theorem koszul_exact {R : Type*} [CommRing R] {f g : R}
    (h : IsWeaklyRegular R [f, g]) :
    Function.Injective (fun c : R => (-(g * c), f * c)) ∧
      Function.Exact (fun c : R => (-(g * c), f * c))
        (fun p : R × R => f * p.1 + g * p.2) := by
  obtain ⟨hf, hg⟩ := weaklyRegular_pair.mp h
  constructor
  · intro c c' hc
    have h2 : f * c = f * c' := congrArg Prod.snd hc
    exact sub_eq_zero.mp (hf _ (by rw [mul_sub, h2, sub_self]))
  · rintro ⟨a, b⟩
    constructor
    · intro hab
      change f * a + g * b = 0 at hab
      obtain ⟨c, rfl⟩ := hg b (-a) (by linear_combination hab)
      have ha : a + g * c = 0 := hf _ (by linear_combination hab)
      exact ⟨c, Prod.ext (by linear_combination -ha) rfl⟩
    · rintro ⟨c, hc⟩
      obtain ⟨rfl, rfl⟩ := Prod.ext_iff.mp hc
      change f * -(g * c) + g * (f * c) = 0
      ring

theorem X_X_weaklyRegular (K : Type*) [Field K] :
    IsWeaklyRegular (MvPolynomial (Fin 2) K) [(X 0 : MvPolynomial (Fin 2) K), X 1] := by
  refine weaklyRegular_pair.mpr ⟨fun a ha => ?_, fun a b hab => ?_⟩
  · exact (mul_eq_zero.mp ha).resolve_left (X_ne_zero (R := K) (0 : Fin 2))
  · have hp : Prime (X 0 : MvPolynomial (Fin 2) K) := prime_X
    refine (hp.dvd_or_dvd ⟨b, hab⟩).resolve_left fun hd => ?_
    have h1 := (X_dvd_X (R := K) (i := (0 : Fin 2)) (j := 1)).mp hd
    exact absurd h1 (by decide)
```

Üç teorem, Mathlib'in sabitlenmiş sürümünde `sorry` olmadan denetimden geçer.
:::
