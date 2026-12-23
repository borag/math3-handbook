---
title: "Çözümler"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/solutions.md
source_hash: "51ce4dca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cw-examples
1. $0$-hücreler olarak $1$'in üç küpkökünü alın. Aralarındaki üç açık yay $1$-hücrelerdir, bu yüzden üç $1$-hücreye ihtiyaç vardır. Alterne sayım $3 - 3 = 0$'dır.
2. $x = \frac12$ için formül $h(\frac12) = (\sin(\pi / 2), \cos(\pi / 2)) = (1, 0)$ verir. $(0, 1)$ kuzey kutbu $h(0)$'dır ve $D^1$'in iki $\pm 1$ ucu $(0, -1)$ güney kutbuna gider.
3. Uçlar iki noktadaysa sonuç, $I$'ya homeomorf bir yaydır. İki uç da aynı $p$ noktasındaysa sonuç, $p$'den geçen bir çember ile yalıtılmış bir nokta olarak öteki noktadır.
:::

::: answer chk:cw-complexes
1. Köşeler $v_0$, $v_1$, $v_2$ ve kapalı ayrıtlar $E_{01}$, $E_{12}$, $E_{20}$ olsun. Bir açık ayrıtı içeren bir alt kompleks onun iki ucunu da içerir. Bağlantılı alt kompleksler üç köşe, üç kapalı ayrıt, iki kapalı ayrıtın üç birleşimi ve çemberin tamamıdır. Bunlar $10$ alt komplekstir.
2. $e$'nin $\mathbb{R}P^2$ içindeki kapanışı $\mathbb{R}P^1$'dir ve bu, $\mathbb{R}P^0$ $0$-hücresini de içerir. Demek ki $e$ kapalı değildir. $e$'yi içeren en küçük alt kompleks $\mathbb{R}P^1 = e^0 \cup e$'dir.
3. $g(\frac12, 0) = [\frac12, 0, \frac{\sqrt{3}}{2}]$; bu, başlangıç noktasından ve $(1, 0, \sqrt{3})$ noktasından geçen doğrudur.
:::

::: answer chk:cw-properties
1. $0$, $1$, $2$ köşeleri ve $(-1, 0)$, $(0, 1)$, $(1, 2)$, $(2, 3)$ açık ayrıtları. Bunlar $7$ hücredir; @thm:cw-compact-finite teoreminin söylediği gibi sonlu bir sayıdır.
2. $A$, $I$'ya homeomorftur, bu yüzden büzülebilirdir. $X/A$ bölüm uzayının tek bir köşesi, yani $A$'nın görüntüsü, ve tek bir ayrıtı vardır, bu yüzden bir çemberdir. Önerme, $X \to X/A$ bölüm dönüşümünün bir homotopi denkliği olduğunu söyler.
3. $s(e_1) = e_2$'dir, bu yüzden $F(e_1, \frac12) = (\frac12 e_1 + \frac12 e_2) / |\frac12 e_1 + \frac12 e_2| = (e_1 + e_2)/\sqrt{2}$ olur.
:::

::: answer chk:cw-fundamental-group
1. Ağaç tek köşedir, bu yüzden @prop:cw-presentation $\langle a, b, c \mid a b c, a c b \rangle$ verir. Birinci bağıntı $c = b^{-1} a^{-1}$ verir. O zaman ikincisi $a b^{-1} a^{-1} b = 1$ olur, bu yüzden $a$ ile $b$ değişmelidir. Grup $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$'dir ve bu değişmelidir.
2. Yapının bir $0$-hücresi ve bir $n$-hücresi vardır. $n \ge 3$ için $2$-iskelet tek bir noktadır; bu basit bağlantılıdır ve @thm:cw-two-skeleton $\pi_1(S^n) = 1$ verir. $n = 2$ için $1$-hücre yoktur, bu yüzden @prop:cw-presentation üreteçsiz bir sunum verir ve grup aşikârdır.
3. Yeni ağacın dışındaki ayrıtlar $h_{10}$, $h_{11}$, $u_{01}$, $u_{10}$ ve $u_{11}$'dir. Üreteçler bu beş ayrıttır.
:::

::: answer chk:cw-surfaces
1. $a b c a^{-1} b^{-1} c^{-1}$ kelimesi için $V = 2$ ve $\chi = 2 - 3 + 1 = 0$'dır ve kelime yönlendirilebilirdir. $a b c a b c$ kelimesi için $V = 3$ ve $\chi = 3 - 3 + 1 = 1$'dir ve kelime yönlendirilebilir değildir.
2. Burada $A = b$ ve $B = b$'dir, bu yüzden lemma $y y b b^{-1}$ verir. @prop:cw-sum-words gereğince bu $X_{y y} \# X_{b b^{-1}} \cong \mathbb{R}P^2 \# S^2$'dir. Bir açık diski çıkarılmış küre bir kapalı disktir, bu yüzden $S^2$ ile bağlantılı toplam yine $\mathbb{R}P^2$'yi verir.
3. @prop:cw-sum-words gereğince kelime $a b a^{-1} b^{-1} c d c^{-1} d^{-1} e e$'dir. Bütün köşeleri tek bir sınıftadır, bu yüzden $\chi = 1 - 5 + 1 = -3$ olur.
:::

::: answer chk:cw-classification
1. @chk:cw-surfaces, $V = 2$ ve $\chi = 0$ buldu ve kelime yönlendirilebilirdir, bu yüzden $M_1$ simididir. Hamlelerle, @lem:cw-moves lemmasının kulp hamlesini, $P$ ve $R$ boş, $Q = c$ ve $S = c^{-1}$ olmak üzere $a$ ve $b$'ye uygulayın. Yeni $e$ ve $f$ harfleriyle sonuç $e f e^{-1} f^{-1} c c^{-1}$'dir. $c c^{-1}$'i sadeleştirin; $e f e^{-1} f^{-1}$, yani simit elde edilir.
2. $M_2 \# \mathbb{R}P^2$ yönlendirilebilir değildir ve $\chi = -2 + 1 - 2 = -3$'tür, bu yüzden $N_5$'tir. $N_3 \# T^2$ için $\chi = -1 + 0 - 2 = -3$'tür ve yüzey yönlendirilebilir değildir, bu yüzden bu da $N_5$'tir.
3. $\mathbb{Z}/2$ burulması, @prop:cw-surface-groups gereğince, yüzeyin yönlendirilebilir olmadığını gösterir. O zaman $1 - \chi = 3$ olur, bu yüzden $\chi = -2$'dir ve yüzey $N_4$'tür.
:::

## Alıştırmalar

::: solution exr:cw-product-cells
Çarpım hücreleri, birinci çemberin bir hücresi ile ikincinin bir hücresinin çarpımlarıdır. İki köşenin $m n$ çarpımı, bir köşe ile bir ayrıtın $m n + m n = 2 m n$ çarpımı ve iki ayrıtın $m n$ çarpımı vardır. Alterne sayım $m n - 2 m n + m n = 0$'dır. @fig:cw-skeleta içindeki $4$, $8$ ve $4$ hücreli yapıda $m = n = 2$'dir.
:::

::: solution exr:cw-genus-two-word
@prop:cw-sum-words gereğince $w = a b a^{-1} b^{-1} c d c^{-1} d^{-1}$ için $M_2 \cong X_w$ olur. Köşeleri $v_0, \ldots, v_7$ diye numaralayın. $a$ harfi $v_0$'ı $v_3$'e ve $v_1$'i $v_2$'ye yapıştırır. $b$ harfi $v_1$'i $v_4$'e ve $v_2$'yi $v_3$'e yapıştırır. $c$ harfi $v_4$'ü $v_7$'ye ve $v_5$'i $v_6$'ya, $d$ ise $v_5$'i $v_0$'a ve $v_6$'yı $v_7$'ye yapıştırır. Demek ki sekiz köşenin hepsi tek bir sınıftadır ve $\chi = 1 - 4 + 1 = -2$ olur. Maksimal ağaç tek köşedir, bu yüzden şu elde edilir:
$$ \pi_1(M_2) \cong \langle a, b, c, d \mid a b a^{-1} b^{-1} c d c^{-1} d^{-1} \rangle . $$
:::

::: solution exr:cw-rp2-cells
$0$-hücre $[1, 0, 0]$ doğrusudur. $1$-hücre, $x_2 \neq 0$ olan $[x_1, x_2, 0]$ doğrularının kümesidir; bunlar $x_3 = 0$ düzlemindeki, birinciden başka doğrulardır. $2$-hücre, $x_3 \neq 0$ olan $[x_1, x_2, x_3]$ doğrularının kümesidir. Yapıştırma dönüşümü $(\cos \theta, \sin \theta) \mapsto [\cos \theta, \sin \theta]$ bölüm dönüşümüdür; bu, $e^{i \theta} \mapsto e^{2 i \theta}$, yani $z \mapsto z^2$ olur. $1$-iskelet, bir köşeli ve bir $a$ ayrıtlı bir çemberdir ve yapıştırma ilmeği onun çevresinde iki kez dolanır. Demek ki $\pi_1(\mathbb{R}P^2) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$ olur.
:::

::: solution exr:cw-lean-closed-cell
Mathlib'in `isCompact_closedCell` lemması bu ifadedir.

```lean
example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  exact isCompact_closedCell
```

Elle yapılan bir ispat, kapalı hücrenin, bir kapalı yuvarın, üzerinde sürekli olan karakteristik dönüşüm altındaki görüntüsü olmasını kullanır: `(isCompact_closedBall _ _).image_of_continuousOn (continuousOn n i)`.
:::

::: solution exr:cw-sphere-word
$|x| < 1$ için $\rho > 0$'dır ve $f$ orada süreklidir. $(\pm 1, 0)$'ın yakınında $f(x, y)$'nin $(\pm 1, 0, 0)$'a uzaklığı en çok $|x \mp 1| + \rho$'dur ve bu $0$'a yakınsar. Demek ki $f$ süreklidir. $x^2 + \rho^2 = 1$ olduğundan $f$'nin değerleri $S^2$ içindedir. $S^2$'nin $|x| < 1$ olan bir $(x, u, v)$ noktası için, $-\pi \le \varphi \le \pi$ ile $(u, v) = \rho (\cos \varphi, \sin \varphi)$ yazın. O zaman $y = \rho \varphi / \pi$ için $|y| \le \rho$ olur, bu yüzden $(x, y) \in D^2$ ve $f(x, y) = (x, u, v)$ olur. Demek ki $f$ örtendir. $f$'nin birinci koordinatı $x$'tir ve sabit $x$ için $y \mapsto \varphi = \pi y / \rho$ dönüşümü $[-\rho, \rho]$ üzerinde birebirdir. İki $\varphi = \pm \pi$ ucu aynı noktayı verir. Bu uçlar $S^1$'in $(x, \pm \rho) = z, \bar{z}$ noktalarıdır. Demek ki $f$ tam olarak $z$'yi $\bar{z}$'ye yapıştırır ve @lem:cw-recognize $X_{a a^{-1}} \cong S^2$ verir.
:::

::: solution exr:cw-cpn-cells
$(z_0, z_1)$'in yerine $(\lambda z_0, \lambda z_1)$ koymak payı ve paydayı $|\lambda|^2$ ile çarpar, bu yüzden dönüşüm iyi tanımlıdır. $\mathbb{C}^2 \setminus \{ 0 \}$ üzerindeki sürekli bir dönüşümden geldiği için süreklidir. Değerleri $S^2$ içindedir, çünkü şu geçerlidir:
$$ |2 z_0 \bar{z}_1|^2 + (|z_0|^2 - |z_1|^2)^2 = (|z_0|^2 + |z_1|^2)^2 . $$
$|z_0|^2 + |z_1|^2 = 1$ olan temsilciler alın. $S^2$'nin bir $(w, t)$ noktası $|z_0|^2 = (1 + t)/2$, $|z_1|^2 = (1 - t)/2$ ve $z_0 \bar{z}_1 = w / 2$ olmasını zorunlu kılar. $t = -1$ için tek nokta $[0, 1]$'dir. $t > -1$ için, $z_0 > 0$ olacak biçimde mutlak değeri $1$ olan bir sayıyla çarpın. O zaman $z_0 = \sqrt{(1 + t)/2}$ ve $z_1 = \bar{w} / (2 z_0)$ olur ve $|w|^2 = 1 - t^2$ olduğundan bu değerler üç denklemi sağlar. Demek ki dönüşüm birebir örtendir. Kompakt $\mathbb{C}P^1$ uzayından Hausdorff $S^2$ uzayı üzerine sürekli ve birebir örten bir dönüşüm bir homeomorfizmadır. $4$-hücrenin yapıştırma dönüşümü, $S^3 \to \mathbb{C}P^1$ bölüm dönüşümü ile ardından gelen bu homeomorfizmanın bileşkesidir:
$$ (z_0, z_1) \mapsto \bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr) . $$
Bölüm dönüşümü ve homeomorfizma örten olduğundan bu dönüşüm örtendir.
:::

::: solution exr:cw-s-infinity
1. Bir $\gamma \colon I \to S^\infty$ ilmeğinin görüntüsü kompakttır. @thm:cw-compact-finite gereğince yalnızca sonlu sayıda açık hücreyle kesişir, bu yüzden sonlu bir iskeletin, yani bir $S^n$'nin içindedir. O zaman $\gamma$ aynı zamanda $S^{n+1}$ içindedir ve @prop:fgrp-sphere gereğince orada sıfıra homotoptur. Homotopi $S^\infty$'da da bir homotopidir. İki nokta, $n \ge 1$ olan ortak bir $S^n$ içindedir, bu yüzden $S^\infty$ aynı zamanda yol bağlantılıdır.
2. $x_k$, $x$'in sıfırdan farklı ilk koordinatı olsun. $O(x)$'in $k$. koordinatı tek $k$ için $0$'dır, çift $k$ için de $k/2 < k$ olduğundan $x_{k/2} = 0$'dır. Demek ki $(1 - t) x + t O(x)$'in $k$. koordinatı $(1 - t) x_k$'dir ve bu, $t < 1$ için sıfırdan farklıdır. $t = 1$ için vektör $O(x)$'tir; bu bir birim vektördür. $O(x)$'in birinci koordinatı $0$'dır, bu yüzden $O(x)$, $e_1$'e diktir. Böylece $|\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1|^2 = \cos^2(\pi t / 2) + \sin^2(\pi t / 2) = 1$ olur.
3. $F'(x, t)$, madde 2'deki birinci vektörün uzunluğuna bölünmüş hâli ve $G'(x, t) = \cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$ olsun. O zaman $F'$, birim dönüşümden $O$'ya bir homotopidir ve $G'$, $O$'dan $e_1$'deki sabit dönüşüme bir homotopidir. $S^n \times I$ üzerinde iki formül de $S^{2n+1}$'e giden sürekli dönüşümler ile ardından gelen, $S^{2n+1}$'in $S^\infty$'a içerme dönüşümünün bileşkesidir. Kürenin $S^{2n+1}$ olmasının nedeni, $O$'nun $n + 1$ numaralı koordinatı $2n + 2$ numaralı yere taşımasıdır. @def:cw-complex tanımının 3. koşulu ve @lem:htpy-quotient-product gereğince, @prop:cw-s-infinity önermesinin ispatındaki gibi, $S^\infty \times I$ üzerinde süreklidirler. Birleştirildiklerinde $S^\infty$'u büzerler.
:::

::: solution exr:cw-name-words
$a b c d a^{-1} b^{-1} c^{-1} d^{-1}$ kelimesinin tek bir köşe sınıfı vardır, bu yüzden $\chi = 1 - 4 + 1 = -2$ olur. Yönlendirilebilirdir, bu yüzden $M_2$'dir. $a b c a^{-1} c b$ kelimesi için $V = 2$'dir, bu yüzden $\chi = 2 - 3 + 1 = 0$ olur. $b$ ve $c$ çiftleri bükülmüştür, bu yüzden $N_2$, yani Klein şişesidir. $a b a c b c$ kelimesinin tek bir köşe sınıfı vardır, bu yüzden $\chi = 1 - 3 + 1 = -1$ olur. Üç çiftin hepsi bükülmüştür, bu yüzden $N_3$'tür. `Classify`; `M_2`, `N_2` ve `N_3` döndürür.
:::

::: solution exr:cw-rpn-subcomplexes
$\mathbb{R}P^n$'nin $k$-hücresinin kapanışı $\mathbb{R}P^k$'dir ve bu, boyutu en çok $k$ olan bütün hücreleri içerir. Demek ki en yüksek boyutlu hücresinin boyutu $k$ olan bir alt kompleks $\mathbb{R}P^k$'dir. Alt kompleksler $\emptyset, \mathbb{R}P^0, \ldots, \mathbb{R}P^n$'dir; bunlar $n + 2$ kümedir. $S^n$ üzerinde iki $k$-hücrenin kapanışları, $S^k$'nin $D^k_+$ ve $D^k_-$ kapalı yarım küreleridir ve her biri $S^{k-1}$'i içerir. Demek ki en yüksek boyutlu hücresinin boyutu $k$ olan bir alt kompleks $D^k_+$, $D^k_-$ ya da $S^k$'dir. Boş kümeyle birlikte $S^n$'nin $1 + 3 (n + 1) = 3 n + 4$ alt kompleksi vardır.
:::

::: solution exr:cw-compute-words
1. Program şu adımları yazdırır. $a b c d a^{-1} b^{-1} c^{-1} d^{-1}$ için: `efEFcdCD` sonucuna giden bir kulp hamlesi ve $M_2$ normal biçimi. $a b c a^{-1} c b$ için: iki köşe hamlesi ve bir sadeleştirme; bunlar `ddee` ile biter ve bu, adları değiştirilerek `aabb`, yani $N_2$ olur. $a b a c b c$ için: `aabbcc`, yani $N_3$ ile biten iki bükülmüş çift hamlesi. $a b a^{-1} c b^{-1} c^{-1}$ için: `aDBdbA` sonucuna giden bir köşe hamlesi, `DBdb` sonucuna giden bir sadeleştirme ve `abAB` simidi.
2. $n = 1$ için: $S^2$ bir kez ve $N_1$ bir kez. $n = 2$ için: $S^2$ iki kez, $M_1$ bir kez, $N_1$ beş kez ve $N_2$ dört kez. $n = 3$ için: $S^2$ beş kez, $M_1$ on kez, $N_1$ $22$ kez, $N_2$ $42$ kez ve $N_3$ $41$ kez. $n = 4$ için: $S^2$ $14$ kez, $M_1$ $70$ kez, $M_2$ $21$ kez, $N_1$ $93$ kez, $N_2$ $304$ kez, $N_3$ $690$ kez ve $N_4$ $488$ kez. $n = 4$ için toplam $1680$'dir.
3. Hiçbir iki çiftin çaprazlaşmadığı yönlendirilebilir bir kelimede en içteki bir çift, $x x^{-1}$ komşuları olarak durur. Onu sadeleştirin ve tümevarım kullanın: kelime $a a^{-1}$ olur ve bu $S^2$'dir. Tersine, bükülmüş bir çifti olan bir kelime yönlendirilebilir değildir. Bükülmemiş iki çift çaprazlaşırsa kulp hamlesi $c d c^{-1} d^{-1} u$ verir. $u$ boşsa bu simittir. Değilse, @prop:cw-sum-words gereğince $T^2 \# X_u$'dur. Her kelime için $\chi \le 2$'dir, çünkü $1$-iskeleti $V \le E + 1$ olan bağlantılı bir çizgedir. Demek ki $\chi \le 2 - 2 = 0$ olur ve yüzey $S^2$ değildir. Çaprazlaşan çifti olmayan kelimeler, bir çemberin çevresindeki $2n$ noktayı çaprazlaşmayan kirişlerle eşler. İlk nokta, geri kalanı böyle iki eşlemeye bölen bir noktayla eşlenir, bu yüzden bunların $C_n$ sayısı $C_n = \sum_{i=0}^{n-1} C_i C_{n-1-i}$ eşitliğini sağlar. Bu, $1, 2, 5, 14$ Catalan sayılarını verir.
:::

::: solution exr:cw-earring
Farklı iki $C_m$ ve $C_n$ çemberi yalnızca $0$'da kesişir. Her $C_n \setminus \{ 0 \}$ kümesi bağlantılıdır ve $H \setminus \{ 0 \}$ içinde kapalıdır. $\bigcup_{m \neq n} C_m \setminus \{ 0 \}$ tümleyeni de $H \setminus \{ 0 \}$ içinde kapalıdır, çünkü sonsuz sayıda farklı çemberin noktalarının bir limiti $0$'dır. Demek ki $C_n \setminus \{ 0 \}$ kümeleri açık ve kapalıdır ve sonsuz sayıda bileşendir.

$X$ sonlu bir CW kompleksi ve $x \in X$ olsun. O zaman $X \setminus \{ x \}$, $x$'i içermeyen açık hücreler ile, $x$'i içeren $e$ hücresi için $e \setminus \{ x \}$'in birleşimidir. Her açık hücre bağlantılıdır ve $e \setminus \{ x \}$'in en çok iki bileşeni vardır. Demek ki $X \setminus \{ x \}$, bağlantılı kümelerin sonlu bir birleşimidir. Her bileşen bunların bazılarının birleşimidir, bu yüzden sonlu sayıda bileşen vardır.

$H$ kümesi $\mathbb{R}^2$ içinde kapalı ve sınırlıdır, bu yüzden kompakttır. $H$ bir $X$ CW kompleksine homeomorf olsaydı, $X$ kompakt ve @thm:cw-compact-finite gereğince sonlu olurdu. O zaman $H \setminus \{ 0 \}$'ın sonlu sayıda bileşeni olurdu; bu yanlıştır.
:::

::: solution exr:cw-hep-deformation
$Y = D^n \times \{ 0 \} \cup S^{n-1} \times I$ olsun. $H_s(y, t) = (1 - s)(y, t) + s \, r(y, t)$ homotopisi dışbükey $D^n \times I$ kümesinde kalır. Birim dönüşümde başlar, $r$'de biter ve $r$, $Y$'yi sabit bıraktığından $Y$'yi sabit bırakır. Demek ki $Y$, $D^n \times I$'nın bir deformasyon retraktıdır.

$Y_{-1} = R$ olmak üzere $Y_n = R \cup X^n \times I$ olsun. $A$'da olmayan her $\alpha$ $n$-hücresi için $D^{(n)}_s(\Phi_\alpha(y), t) = (\Phi_\alpha \times \mathrm{id})(H_s(y, t))$ olsun ve $D^{(n)}_s$, $Y_n$'nin geri kalanı üzerinde birim dönüşüm olsun. $H_s$, $Y$'yi sabit bıraktığından bu iyi tanımlıdır ve @lem:cw-topology ve @lem:htpy-quotient-product gereğince süreklidir. Bu, $Y_n$'nin $Y_{n-1}$ üzerine bir deformasyon retraksiyonudur. $\lambda_n(s)$, $s \le 2^{-n-1}$ için $0$, $s \ge 2^{-n}$ için $1$ ve arada doğrusal olsun. $D^{(n)}_0$, $X \times I$'nın birim dönüşümü olsun. Şunu tanımlayın:
$$ \Theta_s = D^{(0)}_{\lambda_0(s)} \circ D^{(1)}_{\lambda_1(s)} \circ D^{(2)}_{\lambda_2(s)} \circ \cdots . $$
$Y_n$ üzerinde $D^{(n)}$'den sonraki bütün çarpanlar birim dönüşümdür, bu yüzden bileşke orada sonludur. $\lambda_{n-1}(s) > 0$ olduğunda $\lambda_n(s) = 1$ olur, bu yüzden nokta zaten $D^{(n-1)}$'in tanımlı olduğu $Y_{n-1}$ içindedir. Demek ki $\Theta$ iyi tanımlıdır ve her $X^n \times I \times I$ üzerinde süreklidir. @lem:htpy-quotient-product gereğince, @sec:cw-complexes kısmındaki gibi, bu kümeler $X \times I \times I$'ya topolojisini verir. Ayrıca $\Theta_0$ birim dönüşümdür, her $\Theta_s$, $R$'yi sabit bırakır ve $\Theta_1$, $X \times I$'yı $Y_{-1} = R$'nin içine gönderir.
:::

::: solution exr:cw-reduce-by-hand
Köşeleri $v_0, \ldots, v_5$ diye numaralayın. $a$ harfi $v_0$'ı $v_3$'e ve $v_1$'i $v_2$'ye yapıştırır. $b$ harfi $v_1$'i $v_5$'e ve $v_2$'yi $v_4$'e yapıştırır. $c$ harfi $v_3$'ü $v_0$'a ve $v_4$'ü $v_5$'e yapıştırır. Demek ki sınıflar $C = \{ v_0, v_3 \}$ ve $C' = \{ v_1, v_2, v_4, v_5 \}$'tir; $V = 2$ ve $\chi = 0$'dır. Hiçbir iki komşu sadeleşmez, bu yüzden adım 1 hiçbir şey yapmaz.

Adım 2, iki köşeli $C$ sınıfını kullanır. $v_0$ köşesi $c^{-1}$ ile $a$ arasındadır ve ondan sonra $v_1 \in C'$ gelir. Kelimeyi $c^{-1} a b a^{-1} c b^{-1}$'e kaydırın ve $x = c^{-1}$ olsun. Kelime, $U = b a^{-1} x^{-1} b^{-1}$ ile $x a U$'dur, bu yüzden $U_1 = b a^{-1}$ ve $U_2 = b^{-1}$'dir. @lem:cw-moves lemmasının 3. maddesi, birinci durumunda, $a d^{-1} b^{-1} d b a^{-1}$ verir. Şimdi $C$'nin, $a^{-1}$ ile $a$ arasında, tek bir köşesi vardır. Adım 1 bu çifti @lem:cw-moves lemmasının 1. maddesiyle sadeleştirir ve geriye $d^{-1} b^{-1} d b$ kalır. Adlar değiştirildikten sonra bu $a b a^{-1} b^{-1}$, yani simittir. Adım 3, 4 ve 5 hiçbir şey yapmaz.
:::

::: solution exr:cw-step-four
1. Bir blok, komşu kenarlardan oluşan bir dizidir: $x x$ için iki, $c d c^{-1} d^{-1}$ için dört kenar. $a$ bükülmemiş olduğundan ve ikinci türden bir bloğun parçası olmadığından blok $a$'yı içermez. $a$'yı ve $a^{-1}$'i içermeyen bir komşu kenarlar dizisi ya $P$'nin ya da $Q$'nun içindedir.
2. Köşeleri, $v_0$, $a$'nın başlangıcı olmak üzere $v_0, \ldots, v_{2E-1}$ diye numaralayın ve $v_s$, $a^{-1}$'in başlangıcı olsun. $a$ çifti $v_1$'i $v_s$'ye ve $v_0$'ı $v_{s+1}$'e yapıştırır. İki kenarı da $P$'de olan bir çift, $v_1, \ldots, v_s$ arasındaki köşeleri, iki kenarı da $Q$'da olan bir çift ise ötekiler arasındaki köşeleri yapıştırır. Demek ki $v_1, \ldots, v_s$, $v_0$'ı içermeyen bir sınıflar birleşimi oluşturur ve $V \ge 2$ olur. Böylece bir $b$ çiftinin bir kenarı $P$'de, öteki kenarı $Q$'dadır. Madde 1 gereğince bir bloğun parçası değildir, bu yüzden bükülmemiştir.
3. Kelimeyi, @lem:cw-moves lemmasının 2. maddesindeki gibi, $a P' b Q' a^{-1} R b^{-1} S$ olarak yazın. Hamle $\chi$'yi ve çiftlerin $E$ sayısını korur, bu yüzden $V = \chi + E - 1$, $1$ olarak kalır. Hiçbir blok $a$'yı ya da $b$'yi içermez, bu yüzden, madde 1'deki gibi, her blok $P'$, $Q'$, $R$ ya da $S$'nin içindedir. Bu alt kelimeler $c d c^{-1} d^{-1} R Q' P' S$ içinde değişmeden bulunur. Demek ki her hamle eski blokları korur ve iki çiftli yeni bir blok ekler. Böylece en çok $E / 2$ hamle vardır.
4. Kelimeyi $a b c d a^{-1} b^{-1} c^{-1} d^{-1} x x$'e kaydırın. $a$ ve $b$ çiftleriyle $P'$ ve $R$ boştur, $Q' = c d$ ve $S = c^{-1} d^{-1} x x$'tir. Kulp hamlesi $e f e^{-1} f^{-1} c d c^{-1} d^{-1} x x$ verir, bu yüzden bütün çiftler bloklardadır. Adım 5, $R = c d c^{-1} d^{-1}$ ile $x x e f e^{-1} f^{-1} R$'ye uygulanır ve üç bükülmüş blok ile $R$ ya da $R^{-1}$'i verir. Adım 5'in bir kez daha uygulanması beş bükülmüş blok, yani $N_5$ verir. Kontrol: kelime için $V = 1$ ve $E = 5$'tir, bu yüzden $\chi = 1 - 5 + 1 = -3 = 2 - 5$ olur ve kelime yönlendirilebilir değildir.
:::

::: solution exr:cw-klein-diagonal
Köşeleri $v_0, \ldots, v_3$ diye numaralayın. $c$ köşegeni $v_0$'dan $v_2$'ye gider. $a b \cdot a b^{-1}$'i kesmek $a b c^{-1}$ ve $c a b^{-1}$ üçgenlerini verir. İkinci üçgende $a$'nın üssü birincideki gibidir, bu yüzden onun yerine tersini, $b a^{-1} c^{-1}$'i koyun ve onu $a^{-1} c^{-1} b$'ye kaydırın. $a \cdot b c^{-1}$ ile $a^{-1} \cdot c^{-1} b$'yi yapıştırmak $b c^{-1} c^{-1} b$ verir. Onu $b b c^{-1} c^{-1}$'e kaydırın ve $c$ harfinin tersini alın. Sonuç, $x = b$ ve $y = c^{-1}$ ile $x x y y$'dir. @prop:cw-sum-words gereğince $K \cong X_{x x y y} \cong X_{x x} \# X_{y y} = \mathbb{R}P^2 \# \mathbb{R}P^2$ olur.
:::

::: solution exr:cw-handle-crosscap
@prop:cw-sum-words gereğince listedeki yüzeylerin bağlantılı bir toplamının kelimesi, onların kelimelerini birleştiren kelimedir. Devirli bir kaydırma, toplananların sırasının önemli olmadığını gösterir.

Madde 1 ve 2. Önce $T^2 \# N_h \cong T^2 \# \mathbb{R}P^2 \# N_{h-1}$ olur. @prop:cw-three-crosscaps gereğince bu $N_3 \# N_{h-1} \cong N_{h+2}$'dir; burada $N_0$, bu toplananın bulunmadığı anlamına gelir. O ispatın, kelimenin geri kalanı da varken yapılan hamleleri, @thm:cw-classification teoreminin ispatının 5. adımındaki gibi, üç bükülmüş blok ile geri kalanı ya da onun tersini verir. Şimdi $g$ üzerinde tümevarım kullanın. $g = 1$ durumu yukarıdaki iddiadır. $g \ge 2$ için $M_g \# N_h \cong M_{g-1} \# (T^2 \# N_h) \cong M_{g-1} \# N_{h+2}$ olur ve bu, tümevarımla $N_{2(g-1) + h + 2} = N_{2g + h}$'dir. Madde 1, $h = 1$ durumudur.

3. Birleştirilmiş kelime bükülmüş bir çift içerir, bu yüzden yönlendirilebilir değildir. Euler karakteristiği $\chi(M_g) + \chi(N_h) - 2 = (2 - 2g) + (2 - h) - 2 = 2 - (2g + h)$'dir. Demek ki @thm:cw-classification yine $N_{2g+h}$ verir.
:::

::: solution exr:cw-dehn1907
1. $x x$, $x x y y$ ve $H_g$'nin tek bir sınıfı olduğundan $x x H_g$ ve $x x y y H_g$ kelimelerinin her birinin tek bir köşe sınıfı vardır. Demek ki $\chi(x x H_g) = 1 - (1 + 2g) + 1 = 1 - 2g$ ve $\chi(x x y y H_g) = 1 - (2 + 2g) + 1 = -2g$ olur. İki kelime de yönlendirilebilir değildir. @thm:cw-classification gereğince bunlar $N_{2g+1}$ ve $N_{2g+2}$'dir. Demek ki tek sayı olan bir $h$ sayısı $g = (h - 1)/2$ ile birinci biçimi, çift sayı olan bir $h$ sayısı $g = (h - 2)/2$ ile ikinci biçimi gerektirir. Biçimlerin $\chi$'leri farklı olduğundan başka hiçbir biçim $N_h$ vermez.
2. Her kelimenin tek bir köşesi vardır, bu yüzden bütün harfler üreteçtir. Gruplar $\langle x, c_i, d_i \mid x^2 \prod [c_i, d_i] \rangle$ ve $\langle x, y, c_i, d_i \mid x^2 y^2 \prod [c_i, d_i] \rangle$'dir. Değişmelileştirmede komütatörler sıfır olur ve bağıntılar $2x = 0$ ve $2(x + y) = 0$ olur. $x + y$, $y$, $c_i$, $d_i$ tabanıyla değişmelileştirmeler, @prop:cw-surface-groups önermesinin söylediği gibi, $\mathbb{Z}^{2g} \oplus \mathbb{Z}/2$ ve $\mathbb{Z}^{2g+1} \oplus \mathbb{Z}/2$'dir.
3. @prop:cw-sum-words gereğince $X_{x x y y H_g} \cong X_{x x y y} \# X_{H_g}$ olur. @lem:cw-twisted gereğince, @fig:cw-normal-form içindeki resimden önceki paragraftaki gibi, $X_{x x y y} \cong K$ olur. Demek ki yüzey $K \# M_g$'dir.
:::

::: solution exr:cw-brahana1921
1. $j < F$ olmak üzere $T_1, \ldots, T_j$ üçgenlerinin seçildiğini varsayın. Başka hiçbir üçgen onlarla bir harf paylaşmıyorsa, @lem:cw-one-polygon lemmasının ispatındaki gibi, $X_W$ boş olmayan iki kapalı kümenin ayrık birleşimidir. Demek ki bir üçgen onlarla bir harf paylaşır ve bu $T_{j+1}$'dir.
2. $T_{j+1}$'i $T_1, \ldots, T_j$'nin kelimesine, ortak bir harf boyunca, @lem:cw-cut-paste ile yapıştırın. Harfin üssü ikisinde de aynıysa önce $T_{j+1}$'in yerine tersini koyun. Her yapıştırma iki kenar kaldırır ve üç kenar ekler, bu yüzden uzunluk $1$ artar. $F - 1$ yapıştırmadan sonra uzunluk $3 + F - 1 = F + 2$'dir.
3. Yapıştırma ne uzayı ne de köşelerin yapıştırılmasını değiştirir, bu yüzden $V$ aynı kalır. Yeni kelimenin $E - (F - 1)$ harfi ve bir çokgeni vardır. Demek ki Euler karakteristiği $V - (E - F + 1) + 1 = V - E + F = \chi(W)$'dir.
4. Burada $F = 14$'tür, bu yüzden kelimenin uzunluğu $16$'dır ve $8$ harfi vardır. $V = 7$ ile $\chi = 7 - 8 + 1 = 0$ elde ederiz. Yüzey simittir.
:::
