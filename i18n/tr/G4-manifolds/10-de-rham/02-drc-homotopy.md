---
title: Homotopi değişmezliği ve Poincaré lemması
source: content/G4-manifolds/10-de-rham/02-drc-homotopy.md
source_hash: "2ec110e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Delinmiş düzlemde orijin etrafında bir kez dolanan bir döngü, orijinden geçmeden birim çembere taşınabilir. Kapalı bir $1$-formun integrali bu taşımada değişmez, çünkü döngüler, üzerinde Stokes teoreminin uygulandığı bir şeridi sınırlar (@exr:df-annulus). @fig:drc-homotopy böyle iki döngüyü ve aralarındaki şeridi gösteriyor. Bu kısım genel ifadeyi ispatlar: pürüzsüz homotop dönüşümler, de Rham kohomolojisinde aynı dönüşümleri indükler.

::: figure fig:drc-homotopy {fig=g4-drc-homotopy width=1.0}
Delinmiş düzlemde bir homotopi. (a) Birim çember ve orijin etrafında bir kez dolanan ikinci bir döngü; ikisi, beş farklı $t$ anında çizilen pürüzsüz bir $H(\cdot, t)$ homotopisiyle birleştirilmiştir. (b) $H$'nin tanımlı olduğu $S^1 \times [0, 1]$ silindiri ve iki sınır çemberi. Kapalı bir $1$-formun $H^*\omega$ geri çekmesi silindirde kapalıdır ve Stokes teoremi iki çember üzerinde aynı integrali verir.
:::

## Homotopi operatörü

$M$ bir manifold olsun ve $i_t \colon M \to M \times \mathbb{R}$, $i_t(p) = (p, t)$ ile verilen dönüşüm olsun. $\partial_t$, $M \times \mathbb{R}$ üzerinde $\mathbb{R}$ çarpanı boyunca giden vektör alanı olsun. Akışı $\theta_s(p, t) = (p, t + s)$ olur ve $i_{t+s} = \theta_s \circ i_t$ eşitliği geçerlidir.

::: definition def:drc-homotopy-operator (Homotopi operatörü) {lean="none: this library has no homotopy operator yet"}
$M$'nin **homotopi operatörü** (homotopy operator), $k \ge 1$ için şu formülle verilen $K \colon \Omega^k(M \times \mathbb{R}) \to \Omega^{k-1}(M)$ doğrusal dönüşümüdür:
$$ K\omega = \int_0^1 i_t^* \big( i_{\partial_t} \omega \big) \, dt . $$ {#eq:drc-homotopy-operator}
$k = 0$ için $K\omega = 0$ alırız.
:::

İntegral noktasal alınır: $p \in M$ noktasında ve $v_1, \dots, v_{k-1}$ teğet vektörleri için $K\omega$'nın değeri $\int_0^1 \omega_{(p, t)}(\partial_t, v_1, \dots, v_{k-1}) \, dt$ olur. İntegrand $(p, t)$'de pürüzsüzdür, bu yüzden $K\omega$ pürüzsüz bir formdur. $M$ üzerinde $x$ yerel koordinatlarında $\omega = \sum_I a_I \, dx^I + \sum_J b_J \, dt \wedge dx^J$ yazın. O zaman $K\omega = \sum_J \big( \int_0^1 b_J(x, t) \, dt \big) dx^J$ olur.

::: lemma lem:drc-homotopy-formula (Homotopi formülü) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
$M \times \mathbb{R}$ üzerindeki her $k$-form $\omega$ için
$$ i_1^*\omega - i_0^*\omega = d(K\omega) + K(d\omega) . $$ {#eq:drc-homotopy-formula}
:::

::: proof
$i_{t+s} = \theta_s \circ i_t$ olduğundan $i_{t+s}^*\omega = i_t^*(\theta_s^*\omega)$ elde ederiz. $s = 0$'da türev alın. $\theta_s^*\omega$'nın $s = 0$'daki türevi Lie türevi $\mathcal{L}_{\partial_t}\omega$'dır (@def:tlie-lie-derivative), dolayısıyla $\frac{d}{dt} i_t^*\omega = i_t^*(\mathcal{L}_{\partial_t}\omega)$ olur. Cartan formülü @eq:dfm-cartan şunu verir:
$$ \frac{d}{dt} i_t^*\omega = i_t^* \, d(i_{\partial_t}\omega) + i_t^* \, i_{\partial_t}(d\omega) = d\big( i_t^* i_{\partial_t}\omega \big) + i_t^* i_{\partial_t}(d\omega) . $$
$t = 0$'dan $t = 1$'e integral alın. Sol tarafın integrali, her noktada analizin temel teoremi gereğince $i_1^*\omega - i_0^*\omega$ olur. Sağ tarafta $d$, $t$ üzerindeki integralle değişmelidir, çünkü koordinatlarda $d$ katsayıların $x$'e göre türevini alır ve integral işareti altında türev alabiliriz. Bu, @eq:drc-homotopy-formula eşitliğini verir.
:::

## Homotopi değişmezliği

$F$'den $G$'ye pürüzsüz bir homotopinin, $H \circ i_0 = F$ ve $H \circ i_1 = G$ olan pürüzsüz bir $H \colon M \times \mathbb{R} \to N$ dönüşümü olduğunu hatırlayın (@def:pou-smooth-homotopy).

::: theorem thm:drc-homotopy-invariance (Homotopi değişmezliği) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$F, G \colon M \to N$ pürüzsüz homotop dönüşümler olsun. O zaman her $k$ için $H^k(N) \to H^k(M)$ dönüşümleri olarak $F^* = G^*$ olur.
:::

::: proof
$H$, $F$'den $G$'ye pürüzsüz bir homotopi olsun ve $\omega$, $N$ üzerinde kapalı bir $k$-form olsun. O zaman $H^*\omega$, $M \times \mathbb{R}$ üzerinde kapalıdır. @eq:drc-homotopy-formula gereğince
$$ G^*\omega - F^*\omega = i_1^* H^*\omega - i_0^* H^*\omega = d\big( K H^*\omega \big) + K\big( H^* d\omega \big) = d\big( K H^*\omega \big) . $$
Yani $G^*\omega$ ile $F^*\omega$ kohomologdur.
:::

Bu teorem, de Rham kohomolojisinin **homotopi değişmezliği**dir (homotopy invariance). $G \circ F$, $\mathrm{id}_M$'ye ve $F \circ G$, $\mathrm{id}_N$'ye pürüzsüz homotop olacak şekilde pürüzsüz bir $G \colon N \to M$ dönüşümü varsa, pürüzsüz bir $F \colon M \to N$ dönüşümüne homotopi denkliği denir. O zaman $F^* \circ G^* = \mathrm{id}$ ve $G^* \circ F^* = \mathrm{id}$ olur, dolayısıyla $F^*$ her derecede bir izomorfizmadır. Homotopi denk olan manifoldların de Rham grupları, boyutları farklı olsa bile izomorftur.

::: example ex:drc-punctured (Delinmiş uzay)
$\iota \colon S^{n-1} \to \mathbb{R}^n \setminus \{0\}$ içerme dönüşümü ve $r(x) = x/|x|$ olsun. O zaman $r \circ \iota = \mathrm{id}$ olur ve $\iota \circ r$, @eq:pou-step ile verilen $h$ basamak fonksiyonuyla $H(x, t) = (1 - h(t)) \, x/|x| + h(t) \, x$ homotopisi ile birim dönüşüme pürüzsüz homotoptur. $h(t) \in [0, 1]$ olduğundan bu ifade $x$'in pozitif bir katıdır, yani asla $0$ olmaz. Böylece
$$ H^k(\mathbb{R}^n \setminus \{0\}) \cong H^k(S^{n-1}) \quad \text{şu değerlerin her biri için: } k . $$ {#eq:drc-punctured}
$n = 2$ için $H^1(\mathbb{R}^2 \setminus \{0\}) \cong H^1(S^1) \cong \mathbb{R}$ olur; bu grup açı formunun sınıfı tarafından gerilir. @exr:df-annulus alıştırmasındaki $1 < |x| < 2$ dairesel halkasının grupları da aynı homotopi gereğince aynıdır.
:::

## Poincaré lemması

Her $x \in U$ ve her $t \in [0, 1]$ için $tx \in U$ ise $U \subseteq \mathbb{R}^n$ kümesi $0$'a göre yıldız biçimlidir. $0$ merkezli bir yuvar, $0$'ı içeren bir dışbükey küme ve tepesi $0$ olan bir koni yıldız biçimlidir. Dairesel halka yıldız biçimli değildir. @fig:drc-star, homotopi operatörünün integral aldığı ışınları gösteriyor.

::: figure fig:drc-star {fig=g4-drc-star width=1.0}
Poincaré lemması. (a) $\mathbb{R}^2$'de dışbükey olmayan yıldız biçimli bir açık küme ve $0$ merkezinden birkaç noktaya giden doğru parçaları. Kapalı bir $1$-formun $f(x) = \int_0^1 \omega_{tx}(x) \, dt$ ilkeli bu doğru parçaları boyunca integral alır. (b) Dairesel halka yıldız biçimli değildir: $0$'dan bir noktaya giden doğru parçası kümenin içinde kalmaz ve halkadaki açı formunun ilkeli yoktur.
:::

::: theorem thm:drc-poincare-lemma (Poincaré lemması) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$U \subseteq \mathbb{R}^n$, $0$'a göre yıldız biçimli bir açık küme olsun. O zaman $H^0(U) \cong \mathbb{R}$ ve $k \ge 1$ için $H^k(U) = 0$ olur.
:::

::: proof
$h$, @eq:pou-step ile verilen pürüzsüz basamak fonksiyonu olsun: $t \le 0$ için $h(t) = 0$, $t \ge 1$ için $h(t) = 1$ ve değerleri $[0, 1]$ içindedir. $U$ yıldız biçimli olduğundan $H(x, t) = h(t) \, x$ dönüşümü $U \times \mathbb{R}$'yi $U$'ya gönderir. Bu, $c(x) = 0$ sabit dönüşümünden birim dönüşüme giden pürüzsüz bir homotopidir. $c$ dönüşümü tek noktalı $\{0\}$ manifoldundan geçer ve bir noktanın pozitif dereceli formu yoktur. Bu yüzden $k \ge 1$ olan her $k$-form $\omega$ için $c^*\omega = 0$ olur. @thm:drc-homotopy-invariance gereğince, $k \ge 1$ için $U$ üzerindeki her kapalı $k$-form $\omega$, $[\omega] = \mathrm{id}^*[\omega] = c^*[\omega] = 0$ eşitliğini sağlar. $0$ derecesinde ise $U$, $0$'dan geçen doğru parçalarının birleşimi olduğundan bağlantılıdır ve @prop:drc-h0 uygulanır.
:::

İspat açık bir ilkel verir: $\omega = d(KH^*\omega)$. Kapalı bir $1$-form $\omega = \sum_i a_i \, dx^i$ için $H^*\omega = \sum_i a_i(h(t)x) \big( h(t) \, dx^i + h'(t) \, x^i \, dt \big)$ olur ve $s = h(t)$ yerine koyması şunu verir:
$$ KH^*\omega = \int_0^1 \sum_{i=1}^n a_i(h(t) x) \, x^i \, h'(t) \, dt = \int_0^1 \sum_{i=1}^n a_i(s x) \, x^i \, ds . $$ {#eq:drc-ray-primitive}
Bu, $\omega$'nın $0$'dan $x$'e giden doğru parçası boyunca eğrisel integralidir. Aynı yerine koyma her $k$ derecesinde $KH^*\omega$'yı N2'deki koni operatörüne dönüştürür. Böylece @thm:drc-poincare-lemma, N2'nin ispatsız ifade ettiği @thm:poincare-lemma-forms teoremini ispatlar. Bir manifoldun her noktasının bir yuvarın üzerine giden bir haritası vardır, dolayısıyla pozitif dereceli her kapalı form, her noktanın yakınında tamdır. De Rham grupları, yerel ilkellerin birbirine yapıştırılamamasını ölçer.

::: check chk:drc-homotopy
1. Her $k$ için $H^k(\mathbb{R}^n)$ grubunu ve bir açık yuvarın $H^k$ grubunu bulun.
2. $\mathbb{R}^3 \setminus \{0\}$ ile $S^2$'nin de Rham gruplarının aynı olduğunu gösterin. $\mathbb{R}^3 \setminus \{0\}$ üzerindeki hangi form, $S^2$'nin alan formuna kısıtlanır?
3. $M = \mathbb{R}$ ve $x$ koordinatıyla $\mathbb{R} \times \mathbb{R}$ üzerindeki $\omega = t \, dt \wedge dx$ $2$-formunun $K$'sını hesaplayın.
:::
