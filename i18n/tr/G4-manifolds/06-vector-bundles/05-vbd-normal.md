---
title: Normal demetler ve tüpler
source: content/G4-manifolds/06-vector-bundles/05-vbd-normal.md
source_hash: "97a1fce8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içinde kapalı bir eğri alın ve eğrinin her noktasında, eğriye dik duran küçük bir daire alın. Daireler eğrinin çevresinde ince bir tüpü doldurur ve farklı daireler kesişmez. Bir noktadaki daire, o noktadaki normal vektörlerin düzleminde yer alır. Bu düzlemler eğri üzerinde bir demet oluşturur ve tüp, uzunluğu yarıçaptan küçük olan vektörlerin bir kopyasıdır. Bu kısım resmi kesin hâle getirir.

## Normal demet

::: definition def:vbd-normal-bundle (Normal demet)
$M \subseteq \mathbb{R}^n$, $m$ boyutlu gömülü bir altmanifold olsun. $p \in M$ noktasındaki normal uzay $N_pM = (T_pM)^\perp$ ile tanımlanır. Bu, $T_pM$'nin $\mathbb{R}^n$ içindeki ortogonal tümleyenidir. $M$'nin **normal demet**i (normal bundle) şudur:
$$ NM = \{ (p, v) \in M \times \mathbb{R}^n : v \perp T_pM \} , \qquad (p, v) \mapsto p . $$ {#eq:vbd-normal-bundle}
:::

::: proposition prop:vbd-normal-subbundle (Normal demet bir demettir)
$NM$ normal demeti, $M \times \mathbb{R}^n$ demetinin rankı $n - m$ olan bir altdemetidir ve $TM \oplus NM \cong M \times \mathbb{R}^n$ olur.
:::

::: proof
$p_0 \in M$ olsun. @thm:sie-slice-chart gereğince, $\mathbb{R}^n$ içinde $p_0$ noktasında $M \cap W = \{ y = 0 \}$ olacak biçimde bir $(W, (x, y))$ dilim haritası vardır. $F = y \colon W \to \mathbb{R}^{n - m}$ dönüşümü bir batırmadır ve $M \cap W = F^{-1}(0)$ olur. @thm:sie-regular-level-set gereğince, $p \in M \cap W$ için $T_pM = \ker dF_p$ olur. $DF(p)$ Jacobi matrisinin çekirdeği, satırlarının, yani $\nabla F^1(p), \dots, \nabla F^{n - m}(p)$ gradyanlarının ortogonal tümleyenidir. Bu gradyanlar $N_pM$'yi gerer ve $DF(p)$'nin rankı $n - m$ olduğu için doğrusal bağımsızdır. Bunlar $M \cap W$ üzerinde $M \times \mathbb{R}^n$'nin pürüzsüz kesitleridir ve her $N_pM$'nin bir tabanıdır, dolayısıyla $NM$ rankı $n - m$ olan bir altdemettir. Her $\mathbb{R}^n$ lifi $T_pM \oplus N_pM$ ortogonal toplamıdır ve @lem:vbd-fibrewise-iso gereğince $(p, w, u) \mapsto (p, w + u)$ dönüşümü $TM \oplus NM$ ile $M \times \mathbb{R}^n$ arasında bir izomorfizmadır.
:::

İspattaki gradyanlar işe yarar bir kural verir. $c$, $F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$ için regüler bir değer olmak üzere $M = F^{-1}(c)$ ise, $\nabla F^1, \dots, \nabla F^{n - m}$ gradyanları $NM$'nin global bir çatısıdır ve $NM$ aşikârdır (@exr:vbd-normal-level-set). $F = x^2 + y^2 + z^2$ olmak üzere $S^2 = F^{-1}(1)$ küresi için çatı $\nabla F = 2p$ olur ve @ex:vbd-sum-tangent-normal içindeki gibi $NS^2 = \{ (p, tp) \}$ aşikârdır.

Aynı tanım bir manifoldun içinde de işe yarar. $S \subseteq M \subseteq \mathbb{R}^n$ gömülü altmanifoldlar ise, $S$'nin $M$ içindeki $p$ noktasındaki normal uzayı $T_pM \cap (T_pS)^\perp$ olur. Aynı ispat, $M$'nin dilim haritalarıyla, bunun $TM|_S$'nin bir altdemeti olduğunu gösterir. Sıradaki örnek, aşikâr olmayan bir normal demettir.

::: example ex:vbd-mobius-core (Bir Möbius şeridinin çekirdek çemberi)
$M$, $\mathbb{R}^3$ içinde
$$ \mathbf{x}(t, s) = \big( (2 + s\cos\tfrac{t}{2}) \cos t, \ (2 + s\cos\tfrac{t}{2}) \sin t, \ s\sin\tfrac{t}{2} \big) , \qquad \lvert s \rvert < 1 , $$ {#eq:vbd-mobius-surface}
ile verilen Möbius yüzeyi olsun ve $C = \{ \mathbf{x}(t, 0) \}$ onun yarıçapı $2$ olan çekirdek çemberi olsun. $C$ boyunca
$$ \mathbf{x}_t(t, 0) = (-2\sin t, \, 2\cos t, \, 0) , \qquad \mathbf{n}(t) = \mathbf{x}_s(t, 0) = \big( \cos\tfrac{t}{2}\cos t, \, \cos\tfrac{t}{2}\sin t, \, \sin\tfrac{t}{2} \big) $$
vektörleri ortogonaldir ve $T_pM$'yi gerer. Yani $\mathbf{n}(t)$, $C$'nin $M$ içindeki normal doğrusunu gerer. $t$ bir kez dolanırken $\mathbf{n}(t)$ yarım tur döner: $\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$. @ex:vbd-mobius-band içindeki Möbius demeti $E_1$'den gelen $[t, v] \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$ dönüşümü iyi tanımlıdır, çünkü $[t + 2\pi, -v]$, $-v\,\mathbf{n}(t + 2\pi) = v\,\mathbf{n}(t)$ noktasına gider. Dönüşüm pürüzsüzdür, çünkü @eq:vbd-mobius-chart haritasında $(t, v) \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$ biçiminde yazılır. Her lifte doğrusal ve bire bir örtendir, bu yüzden @lem:vbd-fibrewise-iso gereğince $C$'nin $M$ içindeki normal demeti $E_1$'e izomorftur ve aşikâr değildir.
:::

@fig:vbd-normal iki durumu gösteriyor: $\mathbb{R}^3$ içindeki düğümlü bir eğri boyunca normal düzlemleri ve Möbius yüzeyinin çekirdeği boyunca normal doğruları.

::: figure fig:vbd-normal {fig=g4-vbd-normal width=1.0}
(a) $\mathbb{R}^3$ içinde bir yonca düğümü, on altı noktada bir normal çatı ve çevresindeki yarıçapı $0.3$ olan tüp. Çatı bir tur sonra kendine döner. (b) @eq:vbd-mobius-surface Möbius yüzeyinin çekirdek çemberi ve @ex:vbd-mobius-core içindeki $\mathbf{n}(t)$ normal vektörü. Bir tur sonra $\mathbf{n}$, $-\mathbf{n}$ olarak geri gelir.
:::

## Tüp komşuluk teoremi

$\varepsilon > 0$ için $NM_\varepsilon = \{ (p, v) \in NM : \lvert v \rvert < \varepsilon \}$ olsun ve $U_\varepsilon$, $\mathbb{R}^n$ içinde $M$'ye uzaklığı $\varepsilon$'dan küçük olan noktaların kümesi olsun. Uç nokta dönüşümü şudur:
$$ E \colon NM \to \mathbb{R}^n , \qquad E(p, v) = p + v . $$ {#eq:vbd-endpoint}

::: theorem thm:vbd-tubular (Tüp komşuluk teoremi)
$M \subseteq \mathbb{R}^n$ kompakt gömülü bir altmanifold olsun. Öyle bir $\varepsilon > 0$ vardır ki $E$, $NM_\varepsilon$'u $U_\varepsilon$ üzerine difeomorfik olarak götürür.
:::

$U_\varepsilon$ kümesine $M$'nin bir **tüp komşuluk**u (tubular neighbourhood) denir. İspattan önce küreye bakın. Burada $E(p, tp) = (1 + t)p$ olur. $\lvert t \rvert < 1$ için bu, $NS^2_1$'in $0 < \lvert x \rvert < 2$ kabuğu üzerine bir difeomorfizmasıdır ve tersi $x \mapsto (x / \lvert x \rvert, \, x - x / \lvert x \rvert)$ ile verilir. Yani $\varepsilon = 1$ işe yarar. Daha büyük hiçbir $\varepsilon$ işe yaramaz. $0 < \delta < \min(1, \varepsilon - 1)$ alın. O zaman $E(p, -(1 + \delta)p) = -\delta p = E(-p, (1 - \delta)p)$ olur ve iki normal vektörün de uzunluğu $\varepsilon$'dan küçüktür. $\delta = 0.2$ için bu, $E(p, -1.2p) = -0.2p = E(-p, 0.8p)$ olur. Karşıt noktalardan çıkan normaller merkezde kesişir. Bir eğri için, yakın noktalardan çıkan normaller eğrilik yarıçapı uzaklığında kesişir ve $\varepsilon$ en çok en küçük eğrilik yarıçapı kadar olabilir. @fig:vbd-tubular bunu bir elips için gösteriyor.

::: figure fig:vbd-tubular {fig=g4-vbd-tubular width=1.0}
$x^2/4 + y^2 = 1$ elipsi ve iki yanındaki $\varepsilon$ uzunluğundaki normal doğru parçaları. En küçük eğrilik yarıçapı, uzun eksenin uçlarında $b^2/a = 0.5$'tir. (a) $\varepsilon = 0.4$ için doğru parçaları kesişmez ve tüpü doldurur. (b) $\varepsilon = 0.9$ için iç doğru parçaları iki ucun yakınında kesişir ve $E$ bire bir değildir.
:::

::: proof
$NM$ toplam uzayı $m + (n - m) = n$ boyutlu bir manifolddur ve $E$ pürüzsüzdür. Bunu dört adımda yaparız.

1. Diferansiyel, sıfır kesiti üzerinde bir izomorfizmadır. $(p, 0)$ noktasında, $NM$'nin teğet uzayı sıfır kesitinin teğet vektörlerini içerir ve $E(q, 0) = q$ olduğundan $dE$ bunları $T_pM$'ye gönderir. Teğet uzay ayrıca lifin teğet vektörlerini de içerir ve $E(p, v) = p + v$ olduğundan $dE$ bunları $N_pM$'ye gönderir. Yani $dE_{(p, 0)}$'nın görüntüsü $T_pM + N_pM = \mathbb{R}^n$ olur. Boyut sayımıyla $dE_{(p, 0)}$ bir izomorfizmadır.
2. Diferansiyel, sıfır kesitinin yakınında bir izomorfizmadır. $dE$'nin tersinir olduğu küme açıktır, çünkü yerel koordinatlarda bir determinantın sıfır olmadığı yerdir. Bu küme, $M$'nin bir kopyası ve kompakt olan sıfır kesitini içerir. Dolayısıyla bir $\delta > 0$ için $NM_\delta$'yı içerir. İçermeseydi, $\lvert v_k \rvert \to 0$ olacak ve $dE$'nin tersinir olmadığı $(p_k, v_k)$ noktaları olurdu. $p_k$'nin bir alt dizisi bir $p$ noktasına yakınsar, dolayısıyla $(p_k, v_k)$ noktalarının bir alt dizisi $(p, 0)$'a yakınsar. $dE$'nin tersinir olmadığı küme kapalıdır, bu yüzden sıfır kesitinin bir noktası olan $(p, 0)$'ı içerir. Bu bir çelişkidir. @thm:tgt-inverse-function gereğince $E$, $NM_\delta$ üzerinde bir yerel difeomorfizmadır.
3. $E$, küçük bir $\varepsilon \le \delta$ için $NM_\varepsilon$ üzerinde bire birdir. Değilse, $\lvert v_k \rvert, \lvert w_k \rvert < 1/k$ ve $p_k + v_k = q_k + w_k$ olacak biçimde $(p_k, v_k) \ne (q_k, w_k)$ ikilileri vardır. $p_k \to p$ ve $q_k \to q$ olacak alt dizilere geçin. O zaman $p = \lim (p_k + v_k) = \lim (q_k + w_k) = q$ olur. İki ikili dizisi de $(p, 0)$'a yakınsar ve @thm:tgt-inverse-function gereğince $E$, $(p, 0)$'ın bir komşuluğunda bire birdir. Büyük $k$ için iki ikili de bu komşulukta yer alır, bu bir çelişkidir.
4. Görüntü $U_\varepsilon$'dur. $E(p, v)$'den $M$'ye uzaklık en çok $\lvert v \rvert < \varepsilon$'dur. Tersine, $x \in U_\varepsilon$ olsun. Kompakt $M$ kümesi üzerinde $q \mapsto \lvert x - q \rvert^2$ fonksiyonu en küçük değerini bir $p$ noktasında alır ve $\lvert x - p \rvert < \varepsilon$ olur. $M$ içinde $c(0) = p$ olan her $c$ eğrisi için, $\lvert x - c(t) \rvert^2$'nin $t = 0$'daki türevi $-2 \langle x - p, c'(0) \rangle = 0$ olur. Yani $x - p \perp T_pM$ ve $x = E(p, x - p)$ olur.

Böylece $E$, $NM_\varepsilon$'un $U_\varepsilon$ üzerine bire bir örten bir yerel difeomorfizmasıdır. Tersi pürüzsüzdür, çünkü her noktanın yakınında ters fonksiyon teoreminin yerel tersidir.
:::

İspat, teoremin söylediğinden fazlasını verir. 4. adımdaki $p$ noktası, bire birlik nedeniyle $M$'nin $x$'e en yakın tek noktasıdır, bu yüzden en yakın nokta dönüşümü $U_\varepsilon \to M$, $x \mapsto p$, pürüzsüzdür. Bu bir retraksiyondur: $M$'nin noktalarını sabit bırakır. Teorem kompakt olmayan $M$ için de geçerlidir. Bu durumda sabitin yerine, birimin ayrışımı yoluyla pozitif bir $\varepsilon(p)$ fonksiyonu kullanılır.

## Kapalı bir eğrinin tüpü

$C \subseteq \mathbb{R}^3$ kapalı bir eğri, yani bir $S^1 \to \mathbb{R}^3$ gömmesinin görüntüsü olsun. Normal demetinin rankı $2$'dir ve aşikârdır: @exr:vbd-tube-curve, $NC$'nin global bir $V, Z$ çatısını kurar. Çatı ortonormal olduğunda, bir $NC \cong C \times \mathbb{R}^2$ aşikârlaştırması $NC_\varepsilon$'u $C \times \{ \text{yarıçapı } \varepsilon \text{ olan daire} \}$ kümesine gönderir. Dolayısıyla @thm:vbd-tubular gereğince, her düğüm için $U_\varepsilon$ tüpü, @fig:vbd-normal içindeki gibi $S^1 \times D^2$'ye, yani dolu bir simide difeomorftur. Möbius yüzeyinde ise durum farklıdır. Yüzey içinde çekirdek çemberinin çevresindeki ince bir şerit $\{ \lvert s \rvert < \varepsilon \}$ kümesidir. Bu, $E_1$ demeti için $(NC)_\varepsilon$'un bir kopyasıdır ve bir dairesel halka değil, bir Möbius şeridi olur.

::: check chk:vbd-normal
1. $\mathbb{R}^3$ içindeki bir eğrinin ve $\mathbb{R}^4$ içindeki bir yüzeyin normal demetinin rankı kaçtır?
2. $\mathbb{R}^2$ içindeki $x^2 + y^2 = 1$ çemberi için $NS^1$'in global bir çatısını verin ve @thm:vbd-tubular teoreminin geçerli olduğu en büyük $\varepsilon$ değerini bulun.
3. @ex:vbd-mobius-core içindeki $\mathbf{n}$ vektörü için $\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$ olduğunu kontrol edin.
:::
