---
title: Cayley-Klein geometrileri
source: content/G2-classical-geometry/12-erlangen/04-erl-cayley-klein.md
source_hash: "fc7ccdda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'da $\kappa(x) = (x_1 / x_3, x_2 / x_3)$ merkezî izdüşümü $\mathbf{H}^2$'yi açık birim diskin üzerine, doğrularını da kirişlerin üzerine götürmüştü (@sec:hyb-parallels). Şimdi bu resmi $\mathbb{RP}^2$ içinde okuyoruz; uzaklık bir çapraz orandan elde edilir. Cayley bu uzaklığı 1859'da buldu [@cayley1859], Klein de 1871'de bunun hiperbolik düzlemi verdiğini gördü [@klein1871].

Bu kısım boyunca $\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$ Lorentz formu, $J = \operatorname{diag}(1, 1, -1)$ de onun matrisidir. @def:pmap-projective-conic tanımındaki $C = \{[x] : \langle x, x \rangle = 0\}$ koniği, $z \ne 0$ haritasının birim çemberidir. $z = 0$ doğrusu üzerinde hiçbir noktası yoktur, çünkü $x_3 = 0$ ve $x_1^2 + x_2^2 = 0$ ise $x = 0$ olur.

::: definition def:erl-klein-model (Klein modeli)
Haritada $\{u \in \mathbb{R}^2 : |u| < 1\}$ olan $D = \{[x] \in \mathbb{RP}^2 : \langle x, x \rangle < 0\}$ açık birim diskine hiperbolik düzlemin **Klein modeli** (Klein model) denir. Doğruları kirişler, yani $\mathbb{RP}^2$'nin $\ell$ doğruları için boş olmayan $D \cap \ell$ kümeleridir. Hareketleri, $C$'yi kendi üzerine götüren $\mathbb{RP}^2$ projektif dönüşümleridir.
:::

::: lean def:erl-klein-model
:::

$D$'nin bir $P$ noktasından geçen bir doğru $C$ çemberini tam iki noktada, yani uçlarında keser. İki noktanın uzaklığı, @fig:erl-klein-model içindeki resimde olduğu gibi, kirişlerinin iki ucunu kullanır.

::: definition def:erl-cayley-klein-distance (Cayley-Klein uzaklığı) {lean="none: the definition uses the cross ratio of four points of a line in the projective plane, which this library has not defined yet"}
$P \ne Q$, $D$'nin noktaları olsun ve $A$ ile $B$, $PQ$ doğrusunun $C$'yi kestiği iki nokta olsun. Şu sayıya $P$ ile $Q$'nun **Cayley-Klein uzaklığı** (Cayley-Klein distance) denir:
$$d_K(P, Q) = \tfrac12 \left| \log (A, B; P, Q) \right|,$$
ayrıca $d_K(P, P) = 0$ alınır.
:::

$A$ ile $B$'nin yerlerini değiştirmek çapraz oranı çarpmaya göre tersine çevirir (@thm:pmap-six-values); bu yalnızca logaritmanın işaretini değiştirir, bu yüzden $d_K$ uçların adlarına bağlı değildir. $A, P, Q, B$ doğru üzerinde bu sırayla, $a < p < q < b$ koordinatlarıyla yer alıyorsa, @lem:pmap-cross-ratio-coordinates gereğince
$$(A, B; P, Q) = \frac{(p - a)(b - q)}{(b - p)(q - a)},$$
olur ve bu $0$ ile $1$ arasında bir sayıdır. $Q$, $B$'ye doğru hareket ettikçe $b - q$ çarpanı $0$'a yakınsar ve uzaklık sınırsız büyür.

::: figure fig:erl-klein-model {fig=g2-erl-klein-model width=0.55}
Klein modeli. $P = (-0.2, 0.1)$ ve $Q = (0.5, 0.3)$ noktalarından geçen kiriş, $C$ çemberi üzerindeki $A$ ve $B$ noktalarında biter. $(A, B; P, Q)$ çapraz oranı $0.196$'dır, dolayısıyla $d_K(P, Q) = \tfrac12 \left| \log 0.196 \right| = 0.815$ olur.
:::

::: theorem thm:erl-klein-distance (Klein uzaklığı hiperbolik uzaklıktır) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
$\mathbf{H}^2$ içindeki her $x$ ve $y$ için $d(x, y) = d_K(\kappa(x), \kappa(y))$ olur.
:::

::: proof
$\kappa(x)$ noktası, $\mathbb{RP}^2$'nin $[x]$ noktasının haritadaki hâlidir. Dolayısıyla $\mathrm{O}^+(2,1)$ içindeki $A$ için, $f_A$, $A$'nın projektif dönüşümü olmak üzere $\kappa(A x) = f_A(\kappa(x))$ olur. $\langle A x, A x \rangle = \langle x, x \rangle$ olduğundan $f_A$, $C$'yi $C$'nin üzerine götürür. Böylece $\kappa(x)$ ile $\kappa(y)$'den geçen doğruyu ve onun iki ucunu, $\kappa(A x)$ ile $\kappa(A y)$'den geçen doğruya ve onun iki ucuna götürür. @thm:pmap-cross-ratio-invariant gereğince
$$d_K(\kappa(A x), \kappa(A y)) = d_K(\kappa(x), \kappa(y)).$$
Sol taraftaki $d(x, y)$ de değişmezdir. Bu yüzden @prop:erl-invariants-pairs önermesinin 1. maddesi gereğince $t = d(x, y) > 0$ olmak üzere $x = e_3$ ve $y = (\sinh t, 0, \cosh t)$ alabiliriz. O zaman $\kappa(x) = (0, 0)$ ve $\kappa(y) = (\tanh t, 0)$ olur. Kiriş birinci eksendir, uçları $a = -1$ ve $b = 1$ koordinatlarındadır ve şu eşitlik geçerlidir:
$$(A, B; P, Q) = \frac{(0 + 1)(1 - \tanh t)}{(1 - 0)(\tanh t + 1)} = \frac{\cosh t - \sinh t}{\cosh t + \sinh t} = e^{-2t}.$$
Böylece $d_K(\kappa(x), \kappa(y)) = \tfrac12 \cdot 2t = t$ olur.
:::

Taban noktasından formül $d_K(0, u) = \operatorname{artanh} |u|$ biçimini alır. Yani $(\tfrac12, 0)$ noktası merkeze $\operatorname{artanh} \tfrac12 = \tfrac12 \log 3 \approx 0.549$ uzaklıktadır.

::: theorem thm:erl-klein-isometric (Klein modeli hiperbolik düzlemdir) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
1. $\kappa$ dönüşümü $\mathbf{H}^2$'den $D$'nin üzerine birebir örtendir. $\mathbf{H}^2$'nin her doğrusunu bir kirişin üzerine götürür ve her kiriş bir doğrunun görüntüsüdür.
2. $\mathbb{RP}^2$'nin bir $f$ projektif dönüşümü, ancak ve ancak $\mathrm{O}^+(2,1)$ içindeki bir $A$ için $f = f_A$ ise $C$'yi kendi üzerine götürür ve bu $A$ tektir.
3. Dolayısıyla $\kappa$, $\mathbf{H}^2$'den $(D, d_K)$'nin üzerine bir izometridir ve $\mathbf{H}^2$'nin izometrilerini Klein modelinin hareketlerine taşır.
:::

::: proof
1. $\kappa$'nın tersi $u \mapsto (u_1, u_2, 1) / \sqrt{1 - |u|^2}$ dönüşümüdür. Uzay benzeri bir $n$ için $L_n$ doğrusu (@prop:hyb-line-normal), $\langle x, n \rangle = 0$ olan noktaların kümesidir ve $n_1 x_1 + n_2 x_2 - n_3 x_3 = 0$ olan $[x]$ noktalarının $\ell$ doğrusu için $D \cap \ell$ kümesine gider. Tersine, $\ell$, haritanın $D$'yi kesen $\alpha u + \beta v = \gamma$ doğrusu olsun. Onun $0$'a uzaklığı olan $|\gamma| / \sqrt{\alpha^2 + \beta^2}$, $1$'den küçüktür, bu yüzden $n = (\alpha, \beta, \gamma)$ uzay benzeridir ve $D \cap \ell = \kappa(L_n)$ olur. $z = 0$ doğrusu $D$'yi kesmez.
2. $\mathrm{O}(2,1)$ içindeki her $A$ için $f_A$'nın $C$'yi koruduğunu gördük. Tersine, $f = f_M$, $C$'yi korusun ve $S = M^{\mathsf T} J M$ olsun. O zaman $x = (\cos \theta, \sin \theta, 1)$ ve her $\theta$ için $x^{\mathsf T} S x = \langle M x, M x \rangle = 0$ olur. $\cos^2 \theta = (1 + \cos 2\theta)/2$ ve $\sin^2 \theta = (1 - \cos 2\theta)/2$ ile bu şu biçimi alır:
$$\tfrac12 (s_{11} + s_{22}) + s_{33} + \tfrac12 (s_{11} - s_{22}) \cos 2\theta + s_{12} \sin 2\theta + 2 s_{13} \cos \theta + 2 s_{23} \sin \theta = 0.$$
$1$, $\cos \theta$, $\sin \theta$, $\cos 2\theta$ ve $\sin 2\theta$ fonksiyonları doğrusal bağımsızdır, bu yüzden $s_{12} = s_{13} = s_{23} = 0$ ve $s_{11} = s_{22} = -s_{33} = \lambda$, yani $S = \lambda J$ olur. $M$ tersinir olduğundan $\lambda \ne 0$'dır. $S$ formu $J$'ye kongrüenttir, bu yüzden @thm:form-sylvester gereğince bir negatif karesi vardır; $\lambda < 0$ için $\lambda J$'nin ise iki negatif karesi vardır. Böylece $\lambda > 0$ olur ve $A = \pm M / \sqrt{\lambda}$ için $A^{\mathsf T} J A = J$ ve $f_A = f_M$ sağlanır. İşareti $a_{33} > 0$ olacak biçimde seçin; o zaman @lem:hyb-keep-sheet gereğince $A$, $\mathrm{O}^+(2,1)$ içindedir. $\mathrm{O}^+(2,1)$ içindeki bir $A'$ için ayrıca $f_{A'} = f_A$ ise $A' = c A$ ve $c^2 = 1$ olur, $a_{33}$'ün işareti de $c = 1$ verir.
3. Bu, @thm:erl-klein-distance teoreminden, 2. maddeden ve @thm:hyb-isometries teoreminden çıkar.
:::

Demek ki hiperbolik geometri, Cayley'nin mutlak dediği sabit bir koniğe sahip projektif düzlemin geometrisidir. Klein modelinde doğrular gerçek doğrulardır ama açılar gerçek açılar değildir: iki kiriş yalnızca merkezde gerçek açıyla kesişir. Bölüm 11 aynı düzlemi, açıların gerçek ama doğruların yay olduğu Poincaré diskinde çizer. Klein modelinden Poincaré diskine giden dönüşüm, @exr:erl-klein-to-poincare alıştırmasında görüldüğü gibi, $u \mapsto u / (1 + \sqrt{1 - |u|^2})$ dönüşümüdür. @fig:erl-klein-disc içindeki resim iki resmi karşılaştırır.

::: figure fig:erl-klein-disc {fig=g2-erl-klein-disc width=0.9}
$\mathbf{H}^2$'nin bir $P$ noktasından geçen aynı üç doğrusu ve onları kesmeyen dördüncü bir doğru; Klein modelinde (solda) ve Bölüm 11'in Poincaré diskinde (sağda). Diskte doğrular, sınırı dik açıyla kesen çember yaylarıdır. Sınır çemberi üzerindeki uçlar ikisinde de aynıdır.
:::

## Eliptik düzlem ve Öklid düzlemi

Cayley'nin yapısı başka koniklerle de işler. $x_1^2 + x_2^2 + x_3^2 = 0$ koniğinin gerçek noktası yoktur, ama her gerçek doğru onu iki karmaşık noktada keser. O zaman çapraz oran bir karmaşık sayıdır ve argümanı eliptik düzlemin uzaklığını verir (@def:sph-elliptic-plane).

::: proposition prop:erl-elliptic-cayley-klein (Çapraz oran olarak eliptik uzaklık) {lean="none: the statement uses the cross ratio of complex points, which this library has not defined yet"}
$P = [x]$ ve $Q = [y]$, $\mathbb{RP}^2$'nin eliptik uzaklığı $\theta = \arccos \left( |x \cdot y| / (|x|\,|y|) \right)$ olan farklı noktaları olsun. $PQ$ doğrusu $x_1^2 + x_2^2 + x_3^2 = 0$ koniğini iki karmaşık $A$ ve $B$ noktasında keser ve $(A, B; P, Q) = e^{\pm 2 i \theta}$ olur. Dolayısıyla, argüman $(-\pi, \pi]$ içinde alınmak üzere, $\theta = \tfrac12 \left| \arg (A, B; P, Q) \right|$ olur.
:::

::: proof
$x$ ve $y$'yi $x \cdot y \ge 0$ olan birim vektörlere ölçekleyin; $e = x$ ve $f$, gerdikleri uzayın, $0 < \theta \le \pi/2$ olmak üzere $y = \cos \theta \, e + \sin \theta \, f$ olan bir ortonormal tabanı olsun. Doğrunun $\mathbb{C}$ üzerindeki noktaları, $w \in \mathbb{C}$ için $[e + w f]$ noktaları ve $[f]$'dir. O zaman $P$'nin koordinatı $w = 0$, $Q$'nunki ise $w = \tan \theta$'dır ($\theta = \pi/2$ ise $\infty$). $[e + w f]$ noktası ancak ve ancak $(e + w f) \cdot (e + w f) = 1 + w^2 = 0$, yani $w = \pm i$ ise konik üzerindedir; $[f]$ ise konik üzerinde değildir. $a = i$ ve $b = -i$ ile, her cisim üzerinde geçerli olan @lem:pmap-cross-ratio-coordinates şunu verir:
$$(A, B; P, Q) = \frac{(0 - i)(\tan \theta + i)}{(0 + i)(\tan \theta - i)} = -\frac{\sin \theta + i \cos \theta}{\sin \theta - i \cos \theta} = -\frac{i e^{-i\theta}}{-i e^{i\theta}} = e^{-2 i \theta}.$$
$\theta = \pi/2$ için $\infty$ içeren çarpanlar düşer ve değer $(0 - i)/(0 + i) = -1 = e^{-i\pi}$ olur. $A$ ile $B$'nin yerlerini değiştirmek $e^{2 i \theta}$ verir.
:::

Cayley iki durumu tek bir formülle yazdı. Uzaklık, mutlakla alınan bir çapraz oranın logaritmasının bir sabit katıdır; çarpan hiperbolik düzlem için $\tfrac12$, eliptik düzlem için $\tfrac{1}{2i}$'dir. Öklid düzlemi bu şemaya, mutlakın sonsuza gittiği bir limit olarak uyar.

::: proposition prop:erl-euclidean-limit (Limit olarak Öklid düzlemi) {lean="none: this library has not stated it yet"}
$R > 0$ için, $A$ ve $B$, $PQ$ kirişinin $|u| = R$ çemberi üzerindeki uçları olmak üzere $d_R(P, Q) = \tfrac{R}{2} \left| \log (A, B; P, Q) \right|$ olsun. $\mathbb{R}^2$'nin sabit $P$ ve $Q$ noktaları için $R \to \infty$ iken $d_R(P, Q) \to |PQ|$ olur.
:::

::: proof
$R > c = \max(|P|, |Q|)$ olsun ve doğru üzerinde, $a < p < q < b$ ve $\delta = q - p = |PQ|$ olacak biçimde yay uzunluğu koordinatını kullanın. O zaman şu eşitlik geçerlidir:
$$-\log (A, B; P, Q) = \log \frac{q - a}{p - a} + \log \frac{b - p}{b - q} = \log \Big(1 + \frac{\delta}{p - a}\Big) + \log \Big(1 + \frac{\delta}{b - q}\Big).$$
Burada $A$ ve $B$ yarıçapı $R$ olan çemberin üzerinde olduğundan $p - a = |PA|$ ve $b - q = |QB|$, $R - c$ ile $R + c$ arasındadır. Böylece $R / (p - a) \to 1$ olur ve $s \to 0$ iken $\log(1 + s) / s \to 1$ olduğundan birinci terimin $R/2$ katı $\delta / 2$'ye yakınsar. İkinci terim için de aynısı geçerlidir ve toplam $\delta$'ya yakınsar.
:::

$u \mapsto u / R$ dönüşümü çapraz oranları korur, bu yüzden yarıçapı $R$ olan ve $d_R$ ile donatılmış disk, bütün uzaklıkları $R$ ile çarpılmış hiperbolik düzlemdir. @thm:pdh-area-defect gereğince $\mathbf{H}^2$'nin bir üçgeninin alanı onun eksikliğidir, dolayısıyla ölçeklenmiş düzlemde bir üçgenin açı toplamı $\pi - \text{area} / R^2$'dir. $R$ büyüdükçe eksiklikler $0$'a yakınsar ve sabit bir bölgenin geometrisi Öklid geometrisine yakınsar. Aynı biçimde yarıçapı $R$ olan küre de düzleme yakınsar.

::: check chk:erl-cayley-klein
1. Klein modelinde $d_K(0, (0.6, 0))$ değerini bulun.
2. Diskin $u \mapsto -u$ dönüşümü Klein modelinin bir hareketi midir? $\mathrm{O}^+(2,1)$'in hangi matrisi onu verir?
3. $[1 : 0 : 0]$ ile $[1 : 1 : 0]$'ın eliptik uzaklığını ve @prop:erl-elliptic-cayley-klein önermesindeki çapraz oranı bulun.
:::
