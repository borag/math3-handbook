---
title: Roth lemması
source: content/T8-diophantine-approximation/08-roth/06-drot-lemma.md
source_hash: "f45a8058"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Planın 3. adımı, katsayıları çok büyük olmayan bir tam sayı katsayılı polinomun, paydaları büyük olan bir rasyonel noktada küçük bir indekse sahip olduğunu göstermelidir. Bir değişkende bu, Gauss lemmasıdır. İki değişkende Bölüm 7, türevlerden oluşan bir determinant kullandı (@lem:dsie-nonvanishing). $m$ değişken için Roth, karışık türevli determinantlar ve $m$ üzerinde bir tümevarım kullandı.

## Genelleştirilmiş Wronskiyenler

$K$, karakteristiği $0$ olan bir cisim ve $\varphi_1, \dots, \varphi_l \in K[x_1, \dots, x_k]$ olsun.

::: definition def:drot-wronskian (Genelleştirilmiş Wronskiyen)
$J_1, \dots, J_l$, $\mathbb{Z}_{\geq0}^k$ içinde çoklu indisler olsun ve her $i$ için $\lvert J_i\rvert \leq i - 1$ olsun. $\varphi_1, \dots, \varphi_l$ polinomlarının $J_1, \dots, J_l$ için **genelleştirilmiş Wronskiyen**i (generalized Wronskian) şu determinanttır:
$$ \det\bigl(\partial_{J_i}\varphi_\nu\bigr)_{1\leq i,\nu\leq l} . $$ {#eq:drot-wronskian}
:::

$k = 1$ ve $J_i = i - 1$ için bu, bölünmüş türevlerden gelen sıfırdan farklı bir sabit çarpan farkıyla, tek değişkenli Wronskiyendir. Birden fazla değişken için birçok [[generalized-wronskian|genelleştirilmiş Wronskiyen]] vardır.

::: example ex:drot-wronskian-xy (1, x ve y polinomları)
$k = 2$ ve $(\varphi_1, \varphi_2, \varphi_3) = (1, x, y)$ olsun. $J_1 = (0, 0)$, $J_2 = (1, 0)$ ve $J_3 = (0, 1)$ için satırlar $(1, x, y)$, $(0, 1, 0)$ ve $(0, 0, 1)$ olur, determinant da $1 \neq 0$ olur. $J_2 = (1, 0)$ ve $J_3 = (2, 0)$ alınırsa son satır $0$'dır, determinant da öyledir.
:::

::: lemma lem:drot-wronskian (Wronskiyenler bağımsızlığı test eder) {lean="none: Mathlib has only Polynomial.wronskian for two polynomials"}
$K$'nin karakteristiği $0$ olsun ve $\varphi_1, \dots, \varphi_l \in K[x_1, \dots, x_k]$ olsun. $\varphi_1, \dots, \varphi_l$, ancak ve ancak genelleştirilmiş Wronskiyenlerinden en az biri $0$ değilse $K$ üzerinde doğrusal bağımsızdır.
:::

Roth lemması “bağımsızlık, sıfırdan farklı bir Wronskiyen gerektirir” yönünü kullanır. Biz her iki yönü de ispatlıyoruz.

::: proof
*Bağımlılık sıfır verir.* Hepsi birden $0$ olmayan $c_\nu \in K$ sabitleriyle $\sum_\nu c_\nu\varphi_\nu = 0$ olsun. $\partial_J$ uygulamak, her $J$ için $\sum_\nu c_\nu\partial_J\varphi_\nu = 0$ verir. Böylece @eq:drot-wronskian içindeki sütunlar bu bağıntıyı sağlar ve her determinant $0$ olur.

*Bağımsızlık sıfırdan farklı bir determinant verir.* $F = K(x_1, \dots, x_k)$ ve $\Phi = (\varphi_1, \dots, \varphi_l) \in F^l$ olsun. $\partial_J\varphi_\nu$ türevlerinden oluşan vektör için $\partial_J\Phi$ yazalım ve $D_h = \partial/\partial x_h$ olsun. Bu, $F$'nin bir türetimidir. $s \geq 0$ için $W_s \subseteq F^l$, $\lvert J\rvert \leq s$ olan $\partial_J\Phi$ vektörlerinin $F$ üzerindeki germesi olsun.

*Adım 1: zincir.* $D_h\partial_J = (j_h + 1)\partial_{J+e_h}$ olur, burada $e_h$, $h$ numaralı birim vektördür. $W_{s+1} = W_s$ olduğunu varsayalım. $\lvert J\rvert = s + 2$ olsun ve $\lvert J'\rvert = s + 1$ olmak üzere $J = J' + e_h$ yazalım. O zaman $g_I \in F$ ve $\lvert I\rvert \leq s$ olmak üzere $\partial_{J'}\Phi = \sum_Ig_I\partial_I\Phi$ olur ve şunu elde ederiz:
$$ (j'_h + 1)\,\partial_J\Phi = D_h\partial_{J'}\Phi = \sum_I(D_hg_I)\,\partial_I\Phi + \sum_Ig_I\,(i_h + 1)\,\partial_{I+e_h}\Phi . $$
İlk toplam $W_s$ içinde, ikincisi $W_{s+1} = W_s$ içindedir. $K$ içinde $j'_h + 1 \neq 0$ olduğundan $\partial_J\Phi \in W_s$ buluruz. Böylece $W_{s+2} = W_{s+1}$ olur: $W_0 \subseteq W_1 \subseteq \dots$ zinciri, büyümediği ilk $s$'den itibaren sabittir. $\dim W_0 = 1$ olduğundan, zincir durana kadar $\dim W_s \geq s + 1$ olur. $W$ son uzay, yani bütün $\partial_J\Phi$ vektörlerinin germesi olsun.

*Adım 2: $W = F^l$.* Böyle olmadığını varsayalım. O zaman bütün $J$ için $\sum_\nu g_\nu\partial_J\varphi_\nu = 0$ koşulunu sağlayan bütün $g \in F^l$ vektörlerinin $V$ uzayı $0$ değildir. Bu uzay her $D_h$ altında kapalıdır: $J$ için olan bağıntıya $D_h$ uygulayın ve $J + e_h$ için olan bağıntıyı kullanın; $\sum_\nu(D_hg_\nu)\,\partial_J\varphi_\nu = -\sum_\nu g_\nu\,(j_h + 1)\,\partial_{J+e_h}\varphi_\nu = 0$ elde edilir. Sıfırdan farklı koordinatlarının sayısı en az olan bir $g \in V$, $g \neq 0$ seçelim ve onu bu koordinatlardan birine bölelim, öyle ki $g_\mu = 1$ olsun. O zaman $D_hg \in V$ vektörünün $\mu$'deki koordinatı $D_h1 = 0$ olur ve $g$'nin sıfırdan farklı koordinatının olmadığı yerlerde onun da sıfırdan farklı koordinatı yoktur. $g$'nin seçimi gereğince bütün $h$ için $D_hg = 0$ olur.

*Adım 3: sabitler.* Bütün $h$ için $D_hg_\nu = 0$ olan bir $g_\nu \in F$ rasyonel fonksiyonu $K$ içindedir. $L = K(x_2, \dots, x_k)$ yazalım, böylece $F = L(x_1)$ olur. Ayrıca aralarında asal $u, v \in L[x_1]$ ile, $v$ monik olmak üzere, $g_\nu = u/v$ yazalım. O zaman $D_1u\cdot v = u\cdot D_1v$ olur, bu yüzden $v$, $u\,D_1v$ çarpımını ve dolayısıyla $D_1v$'yi böler. $D_1v$'nin derecesi daha küçük olduğundan $D_1v = 0$ olur ve karakteristik $0$ iken bu $v = 1$ verir. O zaman $D_1u = 0$ ve aynı yolla $u \in L$ olur. Böylece $g_\nu \in K(x_2, \dots, x_k)$ olur ve bu cisimde $x_2$ ile devam ederiz. $k$ adımdan sonra $g_\nu \in K$ olur.

Böylece $g \in K^l$, $0$ değildir ve $J = 0$ için bağıntısı $\sum_\nu g_\nu\varphi_\nu = 0$ olur. Bu, bağımsızlıkla çelişir. Dolayısıyla $W = F^l$ olur.

*Adım 4: satırların seçimi.* $J_1 = 0$ alalım. $s = 1, 2, \dots$ için listeyi, $\lvert J\rvert = s$ olan $J$ çoklu indisleriyle, listedeki $\partial_J\Phi$ vektörleri $W_s$'nin bir tabanını oluşturacak şekilde genişletelim. Bu mümkündür, çünkü $W_s$, $W_{s-1}$ ile $\lvert J\rvert = s$ olan $\partial_J\Phi$ vektörleri tarafından gerilir. $W = F^l$ olduğundan liste $l$ çoklu indisle biter. $J_i$'nin mertebesi $s \geq 1$ ise, $J_i$ listeye $W_{s-1}$'in bir tabanından sonra eklenmiştir, bu yüzden $i > \dim W_{s-1} \geq s$ olur. Dolayısıyla $\lvert J_i\rvert \leq i - 1$ olur. $\partial_{J_1}\Phi, \dots, \partial_{J_l}\Phi$ vektörleri $F^l$'nin bir tabanıdır, bu yüzden determinantları $0$ değildir.
:::

Bir değişkende ispat $J_i = i - 1$ seçer, bu yüzden bağımsız polinomların olağan Wronskiyeni $0$ değildir. Adım 1 ve 3, karakteristiğin $0$ olmasını kullandı. Karakteristik $p$ iken lemma geçerli değildir (@exr:drot-char-p).

## Teoremin ifadesi

Schmidt'in kitabındaki ispatı [@schmidt1980, Bölüm V] kendi sabitlerimizle izliyoruz.

::: theorem thm:drot-roth-lemma (Roth lemması) {lean="none: Mathlib has no generalized Wronskians"}
$m \geq 1$ olsun, $\omega$ bir gerçek sayı olsun, $d_1, \dots, d_m$ pozitif tam sayılar olsun ve $p_1/q_1, \dots, p_m/q_m$, $q_h \geq 1$ olan en sade biçimde kesirler olsun. $P \in \mathbb{Z}[x_1, \dots, x_m]$, $P \neq 0$ polinomunun $x_h$'ye göre derecesi en çok $d_h$ olsun. Şunları varsayalım:

1. $0 < \omega \leq 10^{-2^{m-1}}$;
2. $1 \leq h < m$ için $d_{h+1} \leq \omega d_h$;
3. $1 \leq h \leq m$ için $q_h^{d_h} \geq q_1^{d_1}$, ve $q_1^\omega \geq 64$;
4. $H(P) \leq q_1^{\omega d_1}$.

O zaman $P$'nin $r = (p_1/q_1, \dots, p_m/q_m)$ noktasında $1/d_1, \dots, 1/d_m$ ağırlıklarıyla indeksi şunu sağlar:
$$ \operatorname{ind}P \leq 10\,\omega^{2^{1-m}} . $$ {#eq:drot-roth-lemma}
:::

Bu teoreme **Roth lemması** (Roth's lemma) denir. Varsayım 1 gereğince @eq:drot-roth-lemma eşitsizliğinin sağ tarafı en çok $1$'dir. Derecelerin hızla düştüğünü söyleyen varsayım 2 atılamaz: $d_1 = d_2 = d$ ile $(x_1 - x_2)^d$ polinomunun $(\frac pq, \frac pq)$ noktasındaki indeksi $1$'dir ve katsayıları küçüktür (@exr:drot-decreasing-degrees).

## İspat

İspat $m$ üzerinde tümevarımladır ve @fig:drot-induction bir adımı gösterir.

::: figure fig:drot-induction {fig=t8-drot-induction width=0.95}
Roth lemmasındaki tümevarım adımı. $P$'nin ayrılışının $W$ Wronskiyeni, bir sabit farkıyla $U(x_1, \dots, x_{m-1})V(x_m)$ çarpımıdır. $m - 1$ için lemma $U$'nun indeksini, Gauss lemması da $V$'nin indeksini sınırlar. $P$'nin indeksi, $W$'nin indeksini alttan sınırlar.
:::

::: proof
*$m = 1$ durumu.* $k$, $P$'nin $p_1/q_1$'deki sıfırının mertebesi olsun, böylece $\operatorname{ind}P = k/d_1$ olur. $(q_1x - p_1)^k$ polinomu $P$'yi $\mathbb{Q}[x]$ içinde böler ve ilkeldir, çünkü $\gcd(p_1, q_1) = 1$ olur ve ilkel polinomların kuvvetleri ilkeldir (@thm:pring-gauss-lemma). Bu yüzden $P$'yi $\mathbb{Z}[x]$ içinde böler (@lem:pring-divides-primitive) ve $q_1^k$, $P$'nin baş katsayısını böler. Dolayısıyla $q_1^k \leq H(P) \leq q_1^{\omega d_1}$ olur. $q_1 \geq 64^{1/\omega} > 1$ olduğundan $k \leq \omega d_1$ ve $\operatorname{ind}P \leq \omega \leq 10\omega$ buluruz.

*Tümevarım adımı.* $m \geq 2$ olsun ve lemmanın $m - 1$ değişken için geçerli olduğunu varsayalım. $r$ noktasında $\theta = \operatorname{ind}P$ olsun. $x' = (x_1, \dots, x_{m-1})$ ve $D = d_1 + \dots + d_m$ yazalım, $x_m$'ye göre $k$ mertebeli bölünmüş türev için de $\partial_m^{(k)}$ yazalım.

*Adım 1: ayrılış.* $P = \sum_{k=0}^{d_m}P_k(x')x_m^k$ yazalım. $l$, $P_0, \dots, P_{d_m}$ polinomlarının $\mathbb{Q}$ üzerindeki germesinin boyutu olsun ve $P_k$'ler arasından bir $\varphi_1, \dots, \varphi_l$ tabanı seçelim. Her $P_k$ bir $\sum_\nu b_{k\nu}\varphi_\nu$ rasyonel kombinasyonudur ve şu geçerlidir:
$$ P = \sum_{\nu=1}^l\varphi_\nu(x')\,\psi_\nu(x_m), \qquad \psi_\nu = \sum_{k=0}^{d_m}b_{k\nu}x_m^k . $$ {#eq:drot-split}
Burada $1 \leq l \leq d_m + 1$ olur, $\varphi_\nu$'lerin katsayıları tam sayıdır, $x_h$'ye göre dereceleri en çok $d_h$'dir ve $\mathbb{Q}$ üzerinde bağımsızdırlar. $P_k$'ler $l$ boyutlu bir uzayı gerdiğinden $(b_{k\nu})$ matrisinin rankı $l$'dir, bu yüzden $\psi_\nu$'ler de bağımsızdır.

*Adım 2: Wronskiyen.* @lem:drot-wronskian gereğince $m - 1$ değişkende, $\lvert J_i\rvert \leq i - 1$ ve $U_0 = \det\bigl(\partial_{J_i}\varphi_\nu\bigr)_{i,\nu} \neq 0$ olan $J_1, \dots, J_l$ çoklu indisleri vardır, bir değişkende de $V_0 = \det\bigl(\partial_m^{(k-1)}\psi_\nu\bigr)_{\nu,k} \neq 0$ olur. Şöyle tanımlayalım:
$$ W = \det\bigl(\partial_{J_i}\partial_m^{(k-1)}P\bigr)_{1\leq i,k\leq l} . $$ {#eq:drot-w}
@eq:drot-split gereğince bu matris iki matrisin çarpımıdır ve $W = U_0V_0 \neq 0$ olur.

*Adım 3: tam sayı çarpanlar.* $W \in \mathbb{Z}[x]$ olur. Rasyonel $u, v$ ve ilkel, yani katsayıları aralarında asal tam sayılar olan $U \in \mathbb{Z}[x']$, $V \in \mathbb{Z}[x_m]$ ile $U_0 = uU$ ve $V_0 = vV$ yazalım. Değişkenler ayrık olduğundan $UV$'nin katsayıları, $U$'nun bir katsayısı ile $V$'nin bir katsayısının çarpımlarıdır. Bütün bu çarpımları bölen bir asal, $U$'nun bütün katsayılarını ya da $V$'nin bütün katsayılarını böler. Bu yüzden $UV$ ilkeldir ve $W = uv\,UV$'nin katsayıları tam sayı olduğundan $uv$ sıfırdan farklı bir tam sayıdır. Dolayısıyla $H(U)\,H(V) = H(UV) \leq H(W)$ olur.

*Adım 4: $W$'nin büyüklüğü.* @eq:drot-w içindeki her elemanın $x_h$'ye göre derecesi en çok $d_h$'dir, bu yüzden en çok $2^D$ tek terimlisi vardır. @eq:drot-divided-monomial formülünün ikinci sonucu gereğince katsayıları en çok $2^DH(P)$'dir. $A$ ve $B$ polinomları için, $A$'nın $a$ tek terimlisi varsa $H(AB) \leq aH(A)H(B)$ olur. Bu yüzden determinanttaki $l!$ çarpımın her birinin katsayıları en çok $2^{D(l-1)}(2^DH(P))^l$ olur. $l! \leq l^l \leq (d_m + 1)^l \leq 2^{Dl}$ ile şunu elde ederiz:
$$ H(W) \leq l!\,2^{D(l-1)}\,2^{Dl}H(P)^l \leq \bigl(8^DH(P)\bigr)^l . $$
Varsayım 2 gereğince $D \leq d_1(1 + \omega + \omega^2 + \dots) \leq 2d_1$ olur, bu yüzden varsayım 3 gereğince $8^D \leq 64^{d_1} \leq q_1^{\omega d_1}$ olur. Varsayım 4 ile $H(W) \leq q_1^{2\omega ld_1}$ olur.

*Adım 5: tümevarımla $U$'nun indeksi.* $U \neq 0$ polinomunun katsayıları tam sayıdır ve $h < m$ için $x_h$'ye göre derecesi en çok $ld_h$'dir, çünkü $U_0$'ın her elemanının derecesi en çok $d_h$'dir. $m - 1$ değişken için lemmayı $d'_h = ld_h$ dereceleri, $\omega' = 2\omega$ sayısı ve $p_1/q_1, \dots, p_{m-1}/q_{m-1}$ kesirleriyle uygulayalım. Varsayımları sağlanır:

1. $\omega' \leq 2\cdot10^{-2^{m-1}} \leq 10^{-2^{m-2}}$, çünkü $2 \leq 10^{2^{m-2}}$;
2. $d'_{h+1} \leq \omega ld_h \leq \omega'd'_h$;
3. $q_h^{d'_h} = (q_h^{d_h})^l \geq (q_1^{d_1})^l = q_1^{d'_1}$, ve $q_1^{\omega'} \geq q_1^\omega \geq 64$;
4. adım 3 ve 4 gereğince $H(U) \leq H(W) \leq q_1^{2\omega ld_1} = q_1^{\omega'd'_1}$.

Böylece $U$'nun $1/(ld_h)$ ağırlıklarıyla indeksi en çok $10(2\omega)^{2^{2-m}}$ olur. $1/d_h$ ağırlıklarıyla her ağırlık $l$ katına çıkar ve $\operatorname{ind}U \leq 10\,l\,(2\omega)^{2^{2-m}}$ olur.

*Adım 6: $V$'nin indeksi.* $V \in \mathbb{Z}[x_m]$ polinomu $0$ değildir. $k$, onun $p_m/q_m$'deki sıfırının mertebesi olsun. $m = 1$ durumundaki gibi, adım 3 ve 4 ile varsayım 3 gereğince $q_m^k \leq H(V) \leq q_1^{2\omega ld_1} \leq q_m^{2\omega ld_m}$ olur. Bu yüzden $k \leq 2\omega ld_m$ olur ve $1/d_m$ ağırlığıyla $\operatorname{ind}V \leq 2\omega l$ buluruz.

*Adım 7: $W$'nin indeksi için alt sınır.* Dereceler azalır, bu yüzden $h < m$ için $d_h \geq d_{m-1}$ olur ve $J_i$'nin ağırlığı en çok $\lvert J_i\rvert/d_{m-1} \leq (i - 1)/d_{m-1}$ olur. @prop:drot-index-rules içindeki kural 3 gereğince @eq:drot-w matrisinin $(i, k)$ elemanının indeksi en az $\max(0, \theta - \frac{k-1}{d_m}) - \frac{i-1}{d_{m-1}}$ olur. Determinantın bir terimi her satırdan ve her sütundan bir eleman alır. Kural 1 ve 2 gereğince şu geçerlidir:
$$ \operatorname{ind}W \geq \sum_{k=0}^{l-1}\max\Bigl(0, \theta - \frac k{d_m}\Bigr) - \frac{l(l-1)}{2d_{m-1}} . $$
$l - 1 \leq d_m \leq \omega d_{m-1}$ olduğundan son terim en çok $\frac{l\,d_m}{2d_{m-1}} \leq \frac{l\omega}2$ olur. $\theta > 0$ varsayabiliriz, çünkü $\theta = 0$ için ispatlanacak bir şey yoktur. $s$ toplamı için, $d = d_m$ olmak üzere, iki durum vardır. $\theta d \geq l - 1$ ise bütün terimler $\theta - k/d$ olur ve $s = l\theta - \frac{l(l-1)}{2d} \geq \frac{l\theta}2$ olur. $\theta d < l - 1$ ise $K = \lfloor\theta d\rfloor$ olsun. Sıfırdan farklı terimler için $k \leq K$ olur ve $s = (K + 1)(\theta - \frac K{2d}) \geq (K + 1)\frac\theta2 > \frac{\theta^2d}2 \geq \frac{l\theta^2}4$ olur, çünkü $K \leq \theta d < K + 1$ ve $l \leq d + 1 \leq 2d$. Her iki durumda $s \geq \frac l4\min(\theta, \theta^2)$ olur ve şunu elde ederiz:
$$ \operatorname{ind}W \geq \frac l4\min(\theta, \theta^2) - \frac{l\omega}2 . $$ {#eq:drot-ind-w}

*Adım 8: son.* $uv$ sıfırdan farklı bir sabit olduğundan, kural 2 gereğince $\operatorname{ind}W = \operatorname{ind}U + \operatorname{ind}V$ olur. Adım 5 ve 6 ile @eq:drot-ind-w eşitsizliğinden, $\frac l4$'e böldükten sonra şunu buluruz:
$$ \min(\theta, \theta^2) \leq 40\,(2\omega)^{2^{2-m}} + 8\omega + 2\omega \leq 80\,\omega^{2^{2-m}} + 10\,\omega^{2^{2-m}} = 90\,\omega^{2^{2-m}} . $$
Burada $2^{2^{2-m}} \leq 2$ olur, $\omega < 1$ ve $2^{2-m} \leq 1$ olduğundan da $\omega \leq \omega^{2^{2-m}}$ olur. Varsayım 1 gereğince $\omega^{2^{2-m}} = (\omega^{2^{1-m}})^2 \leq \frac1{100}$ olur, bu yüzden sağ taraf en çok $0.9$'dur. $\theta \geq 1$ olsaydı sol taraf $\theta \geq 1$ olurdu. Demek ki $\theta < 1$ olur, sol taraf $\theta^2$'dir ve $\theta \leq \sqrt{90}\,\omega^{2^{1-m}} < 10\,\omega^{2^{1-m}}$ olur. Bu, $m$ değişken için @eq:drot-roth-lemma eşitsizliğidir.
:::

Her adım sonunda bir karekök alır ve bu, varsayım 1'deki $\omega$'nın büyüklüğünü zorunlu kılar. Sayma lemmasının ikinci dereceden bir sayı ve $\varepsilon = \frac1{10}$ için verdiği değer olan $m = 139$ için bu, $10^{-2^{138}}$ olur. Kısım 8.7 o lemmayı $\frac\varepsilon{12}$ ile kullanır, bu yüzden oradaki $m$ çok daha büyüktür. Demek ki ispat, her türlü hesabın çok ötesinde kesirlere ihtiyaç duyar.

::: check chk:drot-lemma
1. $\mathbb{Q}[x, y]$ içindeki $1$, $x$ ve $x^2 + y$ polinomlarının sıfırdan farklı bir genelleştirilmiş Wronskiyenini bulun.
2. Adım 1'de $P = x_1x_2 + x_1 + 2x_2 + 2$ olsun. $l$'yi, $\varphi_\nu$'leri ve $\psi_\nu$'leri bulun.
3. $m = 2$ için varsayım 1'in izin verdiği en büyük $\omega$ nedir ve @eq:drot-roth-lemma bunun için ne verir?
:::
