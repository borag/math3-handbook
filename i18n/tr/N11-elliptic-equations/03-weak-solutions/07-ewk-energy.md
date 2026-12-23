---
title: "Enerji ve değişken katsayılar"
source: content/N11-elliptic-equations/03-weak-solutions/07-ewk-energy.md
source_hash: "0fb2f955"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En küçük enerji

Simetrik $A$ için zayıf çözüm, Dirichlet ilkesindeki gibi (@thm:pne-weak), yine enerjisi en küçük olan fonksiyondur.

::: proposition prop:ewk-minimum (Enerjinin minimumu)
$U$ sınırlı, $A$ simetrik, $b = 0$ ve $c \ge 0$ olsun. $\ell \in H^{-1}(U)$ ve $g \in H^1(U)$ olsun ve $u$, $Lu = \ell$'nin $u - g \in H_0^1(U)$ olan zayıf çözümü olsun. $v - g \in H_0^1(U)$ olan $v \in H^1(U)$ için şu olsun:
$$ J(v) = \frac12 a(v, v) - \ell(v - g) . $$ {#eq:ewk-energy-functional}
O zaman $J(v) = J(u) + \frac12 a(v - u, v - u)$'dur. Demek ki $u$, $J$'nin biricik minimumudur.
:::

::: proof
$w = v - u \in H_0^1(U)$ olsun. $a$ simetrik olduğundan $\frac12 a(u + w, u + w) = \frac12 a(u, u) + a(u, w) + \frac12 a(w, w)$'dir. Burada $a(u, w) = \ell(w)$ ve $\ell(v - g) = \ell(u - g) + \ell(w)$'dir. Çıkarın. Son terim, @eq:ewk-poincare gereğince $w \ne 0$ için pozitiftir.
:::

$A$ simetrik değilse ya da $b \ne 0$ ise genel olarak böyle bir enerji yoktur: $\frac12 a(v, v) - \ell(v)$'nin bir minimumunda $a$'nın yalnızca simetrik kısmı ortaya çıkar. Demek ki Lax-Milgram, doğrudan yöntemden daha fazlasını verir. Doğrudan yöntem başka bir yönde daha fazlasını verir: ikinci dereceden olmayan enerjiler için de işler (@prop:wtop-direct-method ve N17).

## Katsayılar yakınsadığında

$A$'yı kesin olarak ölçemeyiz. $A$'daki küçük bir hata $u$'da küçük bir hataya mı yol açar?

::: proposition prop:ewk-stability (Kararlılık)
$U$ sınırlı ve $\ell \in H^{-1}(U)$ olsun. $A_k$'ler, her $k$ için aynı $a_0$, $a_1$ ile @eq:ewk-elliptic koşulunu sağlasın ve hemen her yerde $A_k \to A$ olsun. $u_k, u \in H_0^1(U)$, $-\operatorname{div}(A_k \nabla u_k) = \ell$ ve $-\operatorname{div}(A \nabla u) = \ell$'nin zayıf çözümleri olsun. O zaman $H^1(U)$'da $u_k \to u$ olur.
:::

::: proof
$A$ limiti de @eq:ewk-elliptic koşulunu sağlar. $v \in H_0^1(U)$ için hem $\int_U A_k \nabla u_k \cdot \nabla v \, dx$ hem $\int_U A \nabla u \cdot \nabla v \, dx$, $\ell(v)$'dir. Demek ki
$$ \int_U A_k \nabla (u_k - u) \cdot \nabla v \, dx = \int_U (A - A_k) \nabla u \cdot \nabla v \, dx . $$
$v = u_k - u$ alın. Buradan $a_0 \lVert \nabla (u_k - u) \rVert \le \lVert (A - A_k) \nabla u \rVert$ çıkar. Sağ taraf, $2a_1 |\nabla u|$ sınırıyla, baskın yakınsaklık gereğince $0$'a yakınsar. @eq:ewk-poincare eşitsizliğini kullanın.
:::

Bu, sonraki bölümler için bir araçtır. Sınırlı ölçülebilir bir $A$, $U$ dışında $A = a_0 I$ olmak üzere, sınırları aynı olan pürüzsüz $A_k = A * \rho_{1/k}$ matrislerinin hemen her yerde limitidir. Demek ki pürüzsüz katsayılar için, yalnızca $a_0$ ve $a_1$'e bağlı sabitlerle ispatlanan bir kestirim bütün katsayılara geçer.

## Katsayılar salındığında

$A_k$'nin daha zayıf bir yakınsaması yetmez. En iyi örnek, ince katmanlı bir malzemedir.

::: proposition prop:ewk-harmonic-mean (İnce katmanlar)
$A \colon \mathbb{R} \to [a_0, a_1]$ ölçülebilir ve $1$ periyotlu olsun ve $\frac{1}{A_h} = \int_0^1 \frac{dy}{A(y)}$ olsun. $f \in L^2(0, 1)$ ve $\varepsilon > 0$ için $u_\varepsilon \in H_0^1(0, 1)$, şu denklemin zayıf çözümü olsun:
$$ -\big( A(\tfrac x\varepsilon) \, u_\varepsilon' \big)' = f . $$ {#eq:ewk-thin-layers}
$\varepsilon \to 0$ iken $u_\varepsilon$, düzgün olarak ve $H^1(0, 1)$'de zayıf olarak, $-A_h u'' = f$'nin $u \in H_0^1(0, 1)$ çözümüne yakınsar. $A(\frac x\varepsilon) \, u_\varepsilon'$ akıları $A_h u'$'ye düzgün yakınsar.
:::

::: proof
*Bir ortalama.* $B(y) = \frac{1}{A(y)}$ ve $m = \int_0^1 B \, dy = \frac{1}{A_h}$ olsun. $g \in L^1(0, 1)$ için şunu ileri sürüyoruz:
$$ \int_0^x g(t) \, B(\tfrac t\varepsilon) \, dt \to m \int_0^x g(t) \, dt \qquad \text{şu kümede düzgün: } x \in [0, 1] . $$ {#eq:ewk-average}
$g$ bir aralığın gösterge fonksiyonu olsun. Uzunluğu $s$ olan bir aralık, uzunluğu $\varepsilon$ olan tam periyotlardan ve $\varepsilon$'dan kısa bir artandan oluşur. Demek ki $B(\frac t\varepsilon)$'un bu aralık üzerindeki integrali $ms$'den en çok $\frac{\varepsilon}{a_0}$ kadar farklıdır. Bu, iddiayı basamak fonksiyonları için ispatlar. $0 < B \le \frac{1}{a_0}$ olduğundan ve basamak fonksiyonları $L^1(0, 1)$'de yoğun olduğundan iddia her $g$ için geçerlidir.

*Çözüm.* $F(x) = \int_0^x f \, dt$ olsun. @eq:ewk-thin-layers denklemi, bir $c_\varepsilon$ sabitiyle $A(\frac x\varepsilon) \, u_\varepsilon' = c_\varepsilon - F$ olduğunu söyler. Demek ki
$$ u_\varepsilon(x) = \int_0^x (c_\varepsilon - F(t)) \, B(\tfrac t\varepsilon) \, dt , $$
ve $u_\varepsilon(1) = 0$, $c_\varepsilon$'u verir. $g = F$ ve $g = 1$ için @eq:ewk-average gereğince $c_\varepsilon \to c = \int_0^1 F \, dt$ ve $u(x) = m \int_0^x (c - F) \, dt$ ile düzgün olarak $u_\varepsilon \to u$ olur. Bu $u$, $u(0) = u(1) = 0$'ı ve $A_h u' = c - F$'yi sağlar, dolayısıyla $-A_h u'' = f$'dir. Akı $c_\varepsilon - F$'dir ve $c - F = A_h u'$'ye düzgün yakınsar.

*Zayıf yakınsama.* $u_\varepsilon'$ türevleri $L^2(0, 1)$'de sınırlıdır ve $\varphi$ test fonksiyonları için $\int_0^1 u_\varepsilon' \varphi \, dx = -\int_0^1 u_\varepsilon \varphi' \, dx \to \int_0^1 u' \varphi \, dx$ olur. Test fonksiyonları $L^2(0, 1)$'de yoğundur, dolayısıyla $u_\varepsilon' \rightharpoonup u'$ olur.
:::

$A_h$ sayısı, $A$'nın harmonik ortalamasıdır. @eq:ewk-average için verilen ispat $B$'nin yerine $A$ konunca da işler, dolayısıyla $A(\frac x\varepsilon)$ katsayıları aritmetik ortalamaya zayıf yakınsar ve çözümler bunu görmez.

::: example ex:ewk-means (İki ortalama)
Her periyodun bir yarısında $A = 1$, öteki yarısında $A = 4$ olsun. O zaman $\frac{1}{A_h} = \frac12 (1 + \frac14) = \frac58$'dir, dolayısıyla $A_h = 1.6$'dır. Bu, @ex:ewk-wall örneğindeki akıdır. Aritmetik ortalama $2.5$'tir. $f = 1$ için limit $u = \frac{x(1 - x)}{3.2}$'dir ve en büyük değeri $0.078$'dir. Aritmetik ortalama $0.05$ verirdi (@fig:ewk-homogenization). Böyle katmanlardan oluşan bir blok, katmanlara dik yönde $1.6$ ile iletir. Katmanlar boyunca $u = x_2$ fonksiyonu denklemi çözer ve akısının ortalaması $2.5$'tir. Demek ki $A = k_i I$ olan iki malzemenin ince bir karışımı, $A$'nın $I$'nın bir katı olmadığı bir malzeme gibi davranır.
:::

::: figure fig:ewk-homogenization {fig=n11-ewk-homogenization width=0.95}
@eq:ewk-thin-layers denkleminin, $f = 1$, @ex:ewk-means örneğindeki katmanlar ve $\varepsilon = \frac14, \frac18, \frac1{16}$ için çözümleri ve bunların macenta renkli limiti. (a) Fonksiyonlar. Kesikli eğri aritmetik ortalamaya aittir. (b) $\varepsilon = \frac18$ için ve limitte türevler. Ortadan uzakta birbirlerine yaklaşmazlar, ama ortalamaları yaklaşır.
:::

::: check chk:ewk-energy
1. $A$ simetrik, $g = 0$, $b = 0$ ve $c \ge 0$ olsun ve $u$ zayıf çözüm olsun. $J(u)$'yu $a(u, u)$ ile ifade edin. İşareti nedir?
2. @prop:ewk-stability önermesinde, $\delta_k > 0$ ve $\delta_k \to 0$ olmak üzere $A_k = A + \delta_k I$ olsun. $\lVert \nabla(u_k - u) \rVert$'yi $|\delta_k| \lVert \nabla u \rVert$ ile kestirin.
3. $A_h$'nin en çok aritmetik ortalama olduğunu gösterin. Ne zaman eşittirler?
:::
