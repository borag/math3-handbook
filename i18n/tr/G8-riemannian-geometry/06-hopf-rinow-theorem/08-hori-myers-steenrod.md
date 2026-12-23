---
title: "Uzaklıkları koruyan dönüşümler"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/08-hori-myers-steenrod.md
source_hash: "4b8fac1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann manifoldlarının bir izometrisi eğrilerin uzunluklarını ve uzaklıkları korur. Şimdi bir dönüşüm bütün uzaklıkları korusun ve türevinin olduğunu varsaymayalım. Bu bir izometri midir? Önce $p$'nin yakınındaki uzaklıkları teğet uzaydaki uzaklıklarla karşılaştırıyoruz.

::: lemma lem:hori-two-vectors (İki kısa jeodezik)
$M$ bağlantılı, $p \in M$ ve $v, w \in T_pM$ olsun. O zaman
$$ \lim_{t \to 0, \, t > 0} \frac{d(\exp_p(tv), \exp_p(tw))}{t} = |v - w| . $$ {#eq:hori-two-vectors}
:::

::: proof
$p$'de, $g_{ij}(0) = \delta_{ij}$ olan $x$ normal koordinatlarını kullanın (@prop:rgeo-normal-coordinates). $0 < \eta < 1$ olsun. Öyle bir $\rho > 0$ vardır ki $B_\rho(p)$ normal yuvarı üzerinde bir teğet vektörün normu, koordinatlardaki Öklid normunun $1 - \eta$ katı ile $1 + \eta$ katı arasındadır. $R > \max(|v|, |w|)$ ve $3Rt < \rho$ olsun. Koordinatlarda noktalar $tv$ ve $tw$'dir. Aralarındaki doğru parçası $B_\rho(p)$'nin içindedir, dolayısıyla $d \le (1 + \eta) t|v - w|$'dir. Bunlar arasında $B_{3Rt}(p)$'den çıkan bir eğrinin uzunluğu en az $4Rt$'dir, $p$'den geçen bir yol gereğince ise $d \le 2Rt$'dir. Demek ki $d$ için yalnızca $B_\rho(p)$ içindeki eğriler önemlidir ve bunların uzunluğu en az $(1 - \eta)t|v - w|$'dir. $\eta$ istenildiği kadar küçük bir sayı olabildiğinden limit elde edilir.
:::

::: theorem thm:hori-myers-steenrod (Myers ve Steenrod)
$M$ ve $N$ bağlantılı Riemann manifoldları olsun. $\varphi \colon M \to N$, $M$'den $N$ üzerine, şu koşulu sağlayan bir dönüşüm olsun:
$$ d_N(\varphi(x), \varphi(y)) = d_M(x, y) \qquad \text{şu noktaların her biri için: } x, y \in M . $$ {#eq:hori-keeps}
O zaman $\varphi$ pürüzsüz bir difeomorfizma ve Riemann manifoldlarının bir izometrisidir.
:::

Bu, **Myers-Steenrod teoremi**dir (Myers-Steenrod theorem).

::: proof
@eq:hori-keeps gereğince $\varphi$ sürekli ve birebirdir. Örtendir, dolayısıyla bir tersi vardır ve $\varphi^{-1}$ de uzaklıkları korur.

*Jeodezikler.* $p \in M$'yi sabit tutun ve $p' = \varphi(p)$ olsun. $\exp_p$ ve $\exp_{p'}$, $\varepsilon$ yarıçaplı yuvarlardan normal yuvarlar üzerine difeomorfizma olacak biçimde bir $\varepsilon > 0$ seçin. $|v| < \varepsilon$ olan $v \in T_pM$ olsun ve $0 \le t \le 1$ için $c(t) = \exp_p(tv)$ olsun. @cor:rgeo-shortest-is-geodesic gereğince, birbirine yakın $s$, $t$ için $d(c(s), c(t)) = |s - t||v|$'dir. Dolayısıyla $\varphi \circ c$ aynı özelliği taşır ve @lem:hori-metric-geodesic gereğince $N$'nin hızı $|v|$ olan bir jeodeziğidir. $A(v) \in T_{p'}N$ onun $0$'daki hız vektörü olsun. O zaman $|A(v)| = |v|$'dir ve
$$ \varphi(\exp_p v) = \exp_{p'}(A(v)) \qquad (|v| < \varepsilon) . $$ {#eq:hori-conjugate}
$0 \le s \le 1$ olmak üzere $sv$ için eğri $t \mapsto c(st)$'dir, dolayısıyla $A(sv) = sA(v)$'dir. Demek ki $A$'nın $T_pM$'ye, bütün $s \ge 0$ için $A(sv) = sA(v)$ olan yalnız bir genişlemesi vardır. Bunun için de $|A(v)| = |v|$'dir.

*İç çarpımlar.* $v, w \in T_pM$ olsun. @eq:hori-conjugate ve @eq:hori-keeps gereğince, küçük $t > 0$ için $\exp_p(tv)$ ile $\exp_p(tw)$ noktalarının uzaklığı, $\exp_{p'}(tA(v))$ ile $\exp_{p'}(tA(w))$ noktalarının uzaklığıyla aynıdır. $t$'ye bölün ve $t \to 0$ alın. @lem:hori-two-vectors, $|v - w| = |A(v) - A(w)|$ verir. $A$ normları koruduğundan $|v - w|^2 = |v|^2 - 2\langle v, w\rangle + |w|^2$ eşitliği $\langle A(v), A(w) \rangle = \langle v, w \rangle$ olduğunu gösterir.

*$A$ doğrusaldır.* $a, b \in \mathbb{R}$ ve $u = av + bw$ olsun. $|A(u) - aA(v) - bA(w)|^2$ sayısı, $A(u)$, $A(v)$, $A(w)$'nin iç çarpımlarının bir bileşimidir. Bunlar $u$, $v$, $w$'nin iç çarpımlarına eşittir, dolayısıyla sayı $|u - av - bw|^2 = 0$'dır. Demek ki $A$ doğrusaldır ve birebirdir. Dolayısıyla $\dim M \le \dim N$'dir. $\varphi^{-1}$ için aynı akıl yürütme $\dim N \le \dim M$ verir, dolayısıyla $A$ bir izomorfizmadır.

*$\varphi$ pürüzsüzdür.* @eq:hori-conjugate gereğince $B_\varepsilon(p)$ yuvarı üzerinde $\varphi = \exp_{p'} \circ A \circ \exp_p^{-1}$'dir. Bu, pürüzsüz dönüşümlerin bir bileşkesidir. $p$'deki türevi, iç çarpımları koruyan $A$'dır. $p$ herhangi bir nokta olduğundan $\varphi$ bir yerel izometridir. Birebir örtendir, dolayısıyla bir difeomorfizmadır.
:::

İspat, $\varphi$'nin örten olduğunu iki kez kullanır: eşit boyutlar için ve sonda ters dönüşüm için. Bu koşul olmadan, $\mathbb{R}$'den $\mathbb{R}^2$'ye $x \mapsto (x, 0)$ dönüşümü uzaklıkları korur ve bir izometri değildir.

::: pitfall pit:hori-two-isometries (İzometrik sözcüğünün iki anlamı)
$|dF v| = |v|$ olan pürüzsüz bir $F$ dönüşümü eğrilerin uzunluklarını korur. Uzaklıkları korumak zorunda değildir. Örneğin birim çemberin iki antipodal noktasının uzaklığı çember üzerinde $\pi$, düzlemde $2$'dir.
:::

## İzometri grubu

$M$'nin izometrileri bileşke işlemiyle bir gruptur; bu gruba **Riemann manifoldunun izometri grubu** (isometry group of a Riemannian manifold) denir. $\operatorname{Iso}(M)$ yazar ve kompakt-açık topolojiyi kullanırız. Kompakt $M$ için bu, $D(\varphi, \psi) = \max_x d(\varphi(x), \psi(x))$ uzaklığının topolojisidir.

Her bağlantılı $M$ için $\operatorname{Iso}(M)$ grubunun, $M$ üzerinde pürüzsüz olarak etki eden bir Lie grubu olduğunu ispatsız ifade ediyoruz [@myerssteenrod1939]; ayrıca bkz. [@kobayashinomizu1963]. Bir izometri, tek bir noktanın ve tek bir ortonormal tabanın görüntüsünden bilinir (@thm:rgeo-isometry-rigidity). Dolayısıyla $n = \dim M$ için $\operatorname{Iso}(M)$'nin boyutu en çok $n + \frac{1}{2} n(n - 1) = \frac{1}{2} n(n + 1)$'dir. $\mathbb{R}^n$, $S^n$ ve $\mathbb{H}^n$ uzayları bu sayıya ulaşır.

::: proposition prop:hori-isometry-compact (Kompakt izometri grupları)
$M$ kompakt ve bağlantılı ise $\operatorname{Iso}(M)$ kompakt bir topolojik gruptur.
:::

::: proof
İzometriler $d$'yi korur, dolayısıyla $\alpha, \beta \in \operatorname{Iso}(M)$ için $D(\alpha\varphi\beta, \alpha\psi\beta) = D(\varphi, \psi)$'dir. Dolayısıyla $D(\varphi\psi, \varphi_0\psi_0) \le D(\varphi, \varphi_0) + D(\psi, \psi_0)$ ve $D(\varphi^{-1}, \psi^{-1}) = D(\psi, \varphi)$'dir. Demek ki çarpımlar ve tersler süreklidir.

$(\varphi_k)$, $\operatorname{Iso}(M)$'de bir dizi olsun ve $\iota \colon M \to \mathbb{R}^N$'yi ve $\Lambda$'yı @thm:hori-closed-geodesic teoreminin ispatındaki gibi alın. $\iota \circ \varphi_k$ dönüşümleri sınırlıdır ve $|\iota(\varphi_k(x)) - \iota(\varphi_k(y))| \le \Lambda \, d(x, y)$'dir. Dolayısıyla @thm:fsp-ascoli gereğince bir alt dizi düzgün yakınsar. O ispattaki gibi, alt dizi için $D(\varphi_k, \varphi) \to 0$ olan bir $\varphi \colon M \to M$ dönüşümü vardır. Limitte $d(\varphi(x), \varphi(y)) = d(x, y)$'dir.

$\varphi$ dönüşümü örtendir. $y \in M$ ve $y = \varphi_k(x_k)$ olsun. O zaman $d(y, \varphi(x_k)) \le D(\varphi_k, \varphi) \to 0$'dır. $\varphi(M)$ kümesi kompakttır, dolayısıyla $y \in \varphi(M)$'dir. @thm:hori-myers-steenrod gereğince $\varphi$ bir izometridir. Demek ki $\operatorname{Iso}(M)$'deki her dizinin, limiti $\operatorname{Iso}(M)$'de olan bir alt dizisi vardır ve bu metrik uzay kompakttır.
:::

Örneğin $\operatorname{Iso}(S^n) = O(n + 1)$'dir. $\mathbb{R}^n$'nin grubu ötelemeleri içerir ve kompakt değildir.

::: check chk:hori-myers-steenrod
1. $\varphi \colon \mathbb{R}^n \to \mathbb{R}^n$ Öklid uzaklıklarını korusun ve örten olsun. Teorem ne söyler ve bundan $\varphi$ için hangi formül çıkar?
2. $M$ kompakt olsun ve $\varphi \colon M \to M$ uzaklıkları korusun. $\varphi$'nin örten olduğunu gösterin.
3. Kompaktlık ispatının hangi adımı $M = \mathbb{R}^n$ için bozulur?
:::
