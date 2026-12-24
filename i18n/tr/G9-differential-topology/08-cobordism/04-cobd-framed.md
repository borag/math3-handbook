---
title: Çatılı manifoldlar
source: content/G9-differential-topology/08-cobordism/04-cobd-framed.md
source_hash: "d86bba7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4'te, yönlendirilmiş bir $n$-manifold üzerindeki bir $M \to S^n$ dönüşümü, işaretli noktalardan oluşan sonlu bir kümeye dönüştü. İşaret, dönüşümün noktanın çevresindeki küçük bir yuvarı nasıl döndürdüğünü söyler. Daha küçük boyutlu bir küreye giden bir dönüşümde bir noktanın ters görüntüsü bir altmanifolddur ve işaretin yerini bir çatı alır. Bu kısımda $M$, boyutu $m$ olan kapalı bir manifolddur ve $k \geq 1$'dir.

## Çatılar ve bir küreye giden dönüşümler

::: definition def:cobd-framed (Çatılı altmanifold ve çatılı kobordizm) {lean="none: Mathlib has no normal bundle of a submanifold"}
$M$'nin koboyutu $k$ olan bir **çatılı altmanifold**u (framed submanifold) bir $(S, v)$ ikilisidir. Burada $S \subseteq M$, boyutu $m - k$ olan, boş da olabilen kapalı bir altmanifolddur. $v = (v_1, \dots, v_k)$ ise $S$ boyunca $v_i(x) \in T_xM$ vektörlerinin pürüzsüz alanlarıdır ve bunların sınıfları her $x \in S$ noktasında $T_xM / T_xS$'nin bir tabanını oluşturur.

$(S_0, v)$'den $(S_1, v')$'ye bir **çatılı kobordizm** (framed cobordism) bir $(W, w)$ ikilisidir. Burada $W \subseteq [0, 1] \times M$, koboyutu $k$ olan kompakt bir altmanifolddur ve $w = (w_1, \dots, w_k)$ yukarıdaki gibi bir çatıdır, ama bu kez $T([0, 1] \times M)/TW$ içindir. Bir $\varepsilon > 0$ için bu ikili, $t \leq \varepsilon$ iken $([0, \varepsilon] \times S_0, v)$'dir ve $t \geq 1 - \varepsilon$ iken $([1 - \varepsilon, 1] \times S_1, v')$'dir. $W$'nin sınırı $W \cap (\{0, 1\} \times M)$'dir.
:::

$S$'den $S'$'ye ve $S'$'den $S''$'ye birer çatılı kobordizm varsa bunları üst üste koyun ve aralığı kısaltın. Uçlardaki çarpımlar birbirine uyar. $t \mapsto 1 - t$ yansıması $S'$'den $S$'ye bir kobordizm verir. Demek ki çatılı kobordizm bir denklik bağıntısıdır. Yalnızca $v_i(x)$ vektörlerinin mod $T_xS$ sınıfları önemlidir. Bunu görmek için $u_i(x) \in T_xS$ olsun. $v$'den $v + u$'ya, çatısı $v + \eta(t) u$ olan $[0, 1] \times S$ çatılı kobordizmi vardır; burada $\eta$ pürüzsüzdür, $0$ yakınında $0$ ve $1$ yakınında $1$'dir. Çatıların bir homotopisi de, onu pürüzsüz ve uçlarının yakınında sabit yaptıktan sonra, aynı şekilde bir çatılı kobordizmdir.

*Dönüşümlerden çatılara.* $S^k \subset \mathbb{R}^{k+1}$ küresini $p = (1, 0, \dots, 0)$ noktasıyla birlikte kullanıyoruz. $T_pS^k$'nin $b = (\mathbf{e}_2, \dots, \mathbf{e}_{k+1})$ tabanı pozitiftir, çünkü dışa yönelen $\mathbf{e}_1$ vektörü başa gelir. $f \colon M \to S^k$ pürüzsüz olsun, $y$ bir regüler değer olsun ve $b'$, $T_yS^k$'nin pozitif bir tabanı olsun. O zaman $S = f^{-1}(y)$, $df(v_i) = b_i'$ olan $v$ çatısını alır. $M$ yönlendirilmişse $S$, Bölüm 4'teki ters görüntü yönlendirmesini taşır: önce $v_1, \dots, v_k$, sonra $T_xS$'nin pozitif bir tabanı yazılınca $T_xM$'nin pozitif bir tabanı elde edilir. Yönlendirilmiş bir manifoldun çatılı bir altmanifoldu bu kuralla yönlendirilir.

*Çatılardan dönüşümlere.* $s \colon [0, \infty) \to [0, 1]$ pürüzsüz olsun; $0$ yakınında $s(r) = r$, $[0, 1)$ üzerinde $s' > 0$ ve $[1, \infty)$ üzerinde $s = 1$ olsun. Şu dönüşüm
$$ c \colon \mathbb{R}^k \to S^k , \qquad c(\mathbf{x}) = \Bigl( \cos(\pi s(|\mathbf{x}|)) , \ \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|} \Bigr) $$ {#eq:cobd-collapse}
@eq:oint-collapse içindeki dönüşüm gibidir, ama şimdi merkezi $p$'dedir. Açık birim yuvarı $S^k \setminus \{-p\}$ üzerine difeomorfik olarak götürür ve bütün öbür noktaları $-p$'ye gönderir. Ayrıca $c(\mathbf{0}) = p$'dir ve $dc_{\mathbf{0}}$ standart tabanı $\pi b$'ye götürür. Şimdi $(S, v)$ çatılı bir altmanifold olsun. @thm:tubn-tubular ve çatı gereğince, $S \times \mathbb{R}^k$'den $S$'nin bir komşuluğu üzerine öyle bir $e$ difeomorfizması vardır ki $e(x, \mathbf{0}) = x$ olur ve $(x, \mathbf{0})$ noktasında mod $TS$ olarak $\partial e / \partial u_i = v_i$ olur. Şöyle tanımlayalım:
$$ f_{S, v}(e(x, \mathbf{u})) = c(\mathbf{u}) , \qquad f_{S, v} = -p \ \text{ tüpün dışında} . $$ {#eq:cobd-collapse-map}
Bu dönüşüm pürüzsüzdür, çünkü $e(S \times \{ |\mathbf{u}| \leq 1 \})$ kümesi kompakttır. Bir tüpün tümleyenini tek bir noktaya çökertir. $f_{S,v}^{-1}(p) = S$'dir ve çatı, $\pi$ çarpanı farkıyla $v$'dir. @fig:cobd-framed bir yüzeydeki noktalar durumunu gösterir.

::: figure fig:cobd-framed {fig=g9-cobd-framed width=0.95}
Bir yüzeyde çatılı üç nokta ve $S^2$'ye giden $f$ dönüşümü. Her disk küreyi bir kez örter; merkezi $p$'ye, sınırı $-p$'ye gider. Boyalı geri kalan kısım $-p$'ye gider. $x_1$ ve $x_2$'deki çatılar pozitif, $x_3$'teki çatı negatiftir ve derece $1$'dir.
:::

::: theorem thm:cobd-pontryagin (Pontryagin teoremi) {lean="none: Mathlib has no regular values of maps between manifolds and no framed submanifolds"}
$M$ kapalı bir manifold ve $k \geq 1$ olsun. Sürekli bir $M \to S^k$ dönüşümü için homotopi sınıfında pürüzsüz bir $f$ dönüşümü, $f$'nin bir $y$ regüler değerini ve $T_yS^k$'nin pozitif bir tabanını seçin. $f^{-1}(y)$'nin çatısıyla birlikte sınıfı bu seçimlere bağlı değildir ve bu, şu iki küme arasında birebir örten bir eşleme verir:

- $M \to S^k$ dönüşümlerinin homotopi sınıfları ve
- $M$'nin koboyutu $k$ olan çatılı altmanifoldlarının çatılı kobordizm sınıfları.
:::

$M$ manifoldunun bir yönlendirmeye ihtiyacı yoktur. İspatın özü bir sonraki lemmadır. Bu lemma, bir dönüşümün, bir lifte birinci mertebeden yaptığı şeyle homotopi farkıyla belirlendiğini söyler.

::: lemma lem:cobd-same-frame (Dönüşümü çatılı bir lif belirler) {lean="none: Mathlib has no regular values of maps between manifolds"}
$f, g \colon M \to S^k$ pürüzsüz olsun, $p$ ikisinin de regüler değeri olsun ve lifleri aynı $S = f^{-1}(p) = g^{-1}(p)$ olsun. Bütün $x \in S$ için $df_x = dg_x$ ise $f$ ve $g$ homotoptur.
:::

::: proof
*$S$ yakınında.* $\zeta \colon S^k \setminus \{-p\} \to \mathbb{R}^k$, $-p$'den stereografik izdüşüm olsun; öyleyse $\zeta(p) = \mathbf{0}$'dır. $f$ ve $\zeta$'nın tanımladığı çatı için bir $e \colon S \times \mathbb{R}^k \to M$ tüpü seçin; böylece $\mathbf{u} \mapsto \zeta(f(e(x, \mathbf{u})))$ dönüşümünün $\mathbf{0}$'daki türevi birim dönüşüm olur. $\varepsilon > 0$ sayısı küçükse $|\mathbf{u}| \leq \varepsilon$ için $f(e(x, \mathbf{u})) \neq -p$ olur, çünkü $S$ kompakttır. Bu $\mathbf{u}$'lar ve $0 < t \leq 1$ için şöyle tanımlayalım:
$$ F_t(x, \mathbf{u}) = \tfrac{1}{t} \, \zeta\bigl( f(e(x, t\mathbf{u})) \bigr) , \qquad F_0(x, \mathbf{u}) = \mathbf{u} . $$ {#eq:cobd-blow-up}
$F$ dönüşümü $(t, x, \mathbf{u})$'ya göre pürüzsüzdür, çünkü pürüzsüz bir $A$ matrisi ile $\zeta(f(e(x, \mathbf{u}))) = A(x, \mathbf{u}) \mathbf{u}$ ve $A(x, \mathbf{0}) = I$'dır. $\mathbf{u} \neq \mathbf{0}$ ve bütün $t$'ler için değeri $\mathbf{0}$ değildir, çünkü $f^{-1}(p) = S$'dir. $\eta \colon [0, \varepsilon] \to [0, 1]$ sürekli olsun, $[0, \varepsilon/2]$ üzerinde $0$ ve $\varepsilon$'da $1$ olsun. $f$'yi $|\mathbf{u}| \leq \varepsilon$ tüpünde $\zeta^{-1}(F_{\eta(|\mathbf{u}|)}(x, \mathbf{u}))$ olarak değiştirin. $\eta$'nın yerine $(1 - s) + s\eta$, $0 \leq s \leq 1$, konularak elde edilen dönüşümler, $f$'den yeni $f'$ dönüşümüne bir homotopidir. Bu homotopi tüpün dışında sabittir ve $f'^{-1}(p) = S$'dir. $|\mathbf{u}| \leq \varepsilon/2$ için $f'(e(x, \mathbf{u})) = \zeta^{-1}(\mathbf{u})$ olur. Aynısını $g$ ile, aynı tüp ve ortak bir $\varepsilon$ kullanarak yapın. Bu mümkündür, çünkü $S$ üzerinde $dg = df$'dir. Artık yarıçapı $\varepsilon/2$ olan tüp üzerinde $f' = g'$'dir.

*$S$'den uzakta.* $M$'nin geri kalanı olan $M_0$ üzerinde her iki dönüşüm de $p$ değerini almaz. $S^k \setminus \{p\}$ kümesi $\mathbb{R}^k$'ye difeomorftur. $\mathbb{R}^k$'de $f'$ ve $g'$'nin değerleri arasındaki doğru parçaları bir homotopi verir ve bu homotopi, dönüşümlerin eşit olduğu $\partial M_0$ üzerinde sabittir. Demek ki $f' \simeq g'$'dir.
:::

::: proof (Teoremin ispatı)
*Adım 1. Sınıf iyi tanımlıdır.* $f$ ve $g$ pürüzsüz ve homotop olsun, ikisinin de regüler değeri $y$ olsun ve $y$'de aynı tabanı alalım. @cor:trnv-smooth-homotopy gereğince pürüzsüz bir $F \colon [0, 1] \times M \to S^k$ homotopisi vardır ve onu $t = 0$ yakınında ve $t = 1$ yakınında $t$'ye göre sabit alabiliriz. Orada $F$, $y$'ye transversaldir. @thm:trnv-extension gereğince $F$'yi uçlardan uzakta öyle değiştiririz ki $F$ ve $\partial F$ her yerde $y$'ye transversal olur. @thm:trnv-preimage-boundary gereğince $W = F^{-1}(y)$, $\partial W = W \cap (\{0,1\} \times M)$ olan kompakt bir altmanifolddur. $F$'nin tabana götürdüğü çatıyla birlikte $W$ bir çatılı kobordizmdir.

$y$'deki iki pozitif taban, tabanlardan oluşan bir yolla birbirine bağlanır. Bu yol, $[0, 1] \times f^{-1}(y)$ boyunca çatıların bir homotopisini verir. Son olarak $y'$ başka bir regüler değer olsun. $SO(k+1)$ içinde, birim dönüşümden $R_1(y) = y'$ olan bir dönmeye giden pürüzsüz bir $R_t$ yolu vardır. $f$ ve $R_1 \circ f$ dönüşümleri homotoptur ve $(R_1 \circ f)^{-1}(y') = f^{-1}(y)$'dir; $dR_1(b')$ tabanı için çatı da aynıdır. Demek ki $f$'nin $y'$'de verdiği sınıf, $R_1 \circ f$'nin orada verdiği sınıftır ve bu da $f$'nin $y$'deki sınıfıdır.

*Adım 2. Örten.* $(S, v)$'nin sınıfı $f_{S,v}$ dönüşümünden gelir.

*Adım 3. Birebir.* $f$ ve $g$, çatılı lifleri kobordant olan pürüzsüz dönüşümler olsun. Adım 1'deki gibi bir dönmeyle her iki lifi de $p$'de, $b$ tabanıyla alabiliriz. Bunlara $(S_0, v)$ ve $(S_1, v')$ diyelim ve $(W, w)$ bir çatılı kobordizm olsun. $W$'ye $(-\infty, 0] \times S_0$ ve $[1, \infty) \times S_1$ çarpımlarını ekleyin. Elde edilen $W^+$, $\mathbb{R} \times M$'nin sınırı olmayan çatılı bir altmanifoldudur. Kompakt değildir ama kapalı bir alt kümedir. $\mathbb{R} \times M$'yi bir $\mathbb{R} \times \mathbb{R}^K$ içinde görüyoruz. $e_0 \colon \nu_{W^+} \to \mathbb{R} \times M$, @thm:tubn-tubular içindeki iki özelliği taşıyan bir tüp olsun, $\bar{w}_i(x)$, $w_i(x)$'in $W^+$'ya normal olan kısmı olsun ve şöyle tanımlayalım:
$$ e \colon W^+ \times \mathbb{R}^k \to \mathbb{R} \times M , \qquad e(x, \mathbf{u}) = e_0 \Bigl( x , \ \pi \sum_{i=1}^{k} u_i \bar{w}_i(x) \Bigr) . $$
Kompakt bir kümenin dışında $W^+$ bir çarpımdır ve orada $\bar{w}_i$ alanları $t$'ye bağlı değildir. Bu yüzden uzunlukları sınırlıdır ve $e$, $\{ |\mathbf{u}| \leq 1 \}$ kümesini kapalı bir tüpün kapalı bir alt kümesi üzerine götürür. Özellik 2 gereğince bu görüntü $\mathbb{R} \times M$'de kapalıdır. Dolayısıyla @eq:cobd-collapse-map, $G^{-1}(p) = W^+$ olan pürüzsüz bir $G \colon \mathbb{R} \times M \to S^k$ dönüşümü verir. Özellik 1 gereğince $e$'nin $(x, \mathbf{0})$'da $u_i$'ye göre türevi $\pi \bar{w}_i(x)$'tir ve $dc_{\mathbf{0}}$ standart tabanı $\pi b$'ye götürür. Demek ki $dG(w_i) = dG(\bar{w}_i) = b_i$'dir.

$G$'nin $\{0\} \times M$ ve $\{1\} \times M$'ye $G_0$ ve $G_1$ kısıtlamaları homotoptur. $t = 0$'daki $w_i = v_i$ vektörleri $\{0\} \times M$'ye teğettir. Bu yüzden $p$, $G_0$'ın regüler değeridir ve çatılı lifi, $f$'ninkiyle aynı olan $(S_0, v)$'dir. $df$ ve $dG_0$, $TS_0$ üzerinde $0$ olduğundan $S_0$'ın noktalarında eşittir. @lem:cobd-same-frame gereğince $f \simeq G_0$ ve aynı şekilde $g \simeq G_1$'dir. Demek ki $f \simeq g$'dir.
:::

$k > m$ için her iki kümenin de tek bir elemanı vardır. $k = m$ için, $M$ bağlantılı ve yönlendirilmişse çatılı altmanifoldlar işaretli noktalardan oluşan sonlu kümelerdir. @thm:oint-hopf-degree gereğince sınıf işaretlerin toplamıdır, yani derecedir. $M$ bağlantılıysa ve yönlendirmesi yoksa bir nokta, çatısını ters çeviren bir ilmek boyunca dolaşabilir. O zaman yalnızca noktaların sayısının mod $2$ değeri kalır. @exr:cobd-points, $m \geq 2$ için her ikisini de bu kısmın teoreminden ispatlar.

::: pitfall pit:cobd-frame (Çatı verinin bir parçasıdır)
Boş küme ile $S^3$'teki bir çember çatılı kobordant olabilir de olmayabilir de. Bu, çemberin çatısına bağlıdır ve çemberin bir resmi bunu göstermez. Ayrıca $\partial W = S$ olan kompakt bir $W$, $[S, v] = 0$ için yeterli değildir. $W$ manifoldu $[0, 1] \times M$ içinde bulunmalı ve çatı onun üzerine genişlemelidir.
:::

## Hopf değişmezi bir kenetlenme sayısıdır

$n \geq 2$ ve $f \colon S^{2n-1} \to S^n$ olsun. İki regüler değerin lifleri, boyutu $2(n-1) + 1$ olan bir küre içinde boyutu $n - 1$ olan ayrık çatılı altmanifoldlardır. Bu, iki manifoldun kenetlendiği boyuttur. G5'te $f$ için başka bir sayı vardır: $C_f = S^n \cup_f D^{2n}$ uzayında $a \in H^n(C_f)$ üretecinin karesi $a \smile a = H(f) \, b$'dir (@def:cup-hopf-invariant). Bu iki sayı eşittir.

*Bir kürede kenetlenme.* $K, L \subset S^{2n-1}$, boyutu $n - 1$ olan ayrık, kapalı, yönlendirilmiş altmanifoldlar olsun. Her ikisinin de dışında bir $z$ noktası ve yönü koruyan bir $S^{2n-1} \setminus \{z\} \to \mathbb{R}^{2n-1}$ difeomorfizması seçin; bu, $z$'den bir stereografik izdüşümdür, gerekirse bir yansımayla birlikte. $\operatorname{lk}(K, L)$, görüntülerin kenetlenme sayısı olsun (@def:oint-linking-number). Başka bir $z'$ noktası aynı sayıyı verir. Gerçekten de $K \cup L$'nin koboyutu $n \geq 2$'dir, bu yüzden @prop:trnv-complement gereğince tümleyeninde $z$'den $z'$'ye bir yol vardır. Dönmeler izdüşümleri bu yol boyunca taşır ve tanımdaki derece değişmez. Aynı nedenle $K$ ve $L$ ayrık kalarak hareket ederse $\operatorname{lk}(K, L)$ değişmez.

*$b$ üreteci.* $b$'nin işareti bir seçimdir. $D^{2n}$'yi $\mathbb{R}^{2n}$'nin bir alt kümesi olarak, $S^{2n-1}$'i de onun sınırı olarak yönlendiriyoruz. Bu yönlendirmeyle $D^{2n}$ hücresi üzerinde $1$ olan $b \in H^{2n}(C_f) \cong \mathbb{Z}$ üretecini alıyoruz.

::: proposition prop:cobd-hopf-linking (Hopf değişmezi kenetlenmeleri sayar) {lean="none: Mathlib has no Hopf invariant and no linking number"}
$n \geq 2$ olsun, $f \colon S^{2n-1} \to S^n$ pürüzsüz olsun ve $y \neq y'$ regüler değerler olsun. Ters görüntü yönlendirmeleri ve yukarıdaki $b$ üreteci ile şu geçerlidir:
$$ H(f) = \operatorname{lk}\bigl( f^{-1}(y), f^{-1}(y') \bigr) . $$ {#eq:cobd-hopf-linking}
:::

Demek ki bu kenetlenme sayısı bir homotopi değişmezidir. İspat için $\omega$ ve $\omega'$, $S^n$ üzerinde integrali $1$ olan $n$-formlar olsun. $H^n(S^{2n-1}) = 0$ olduğundan $S^{2n-1}$ üzerinde $d\alpha = f^*\omega$ olan bir $(n-1)$-form $\alpha$ vardır. Şöyle tanımlayalım:
$$ J(\omega, \omega') = \int_{S^{2n-1}} \alpha \wedge f^*\omega' . $$ {#eq:cobd-hopf-integral}
Başka bir $\alpha$ seçimi kapalı bir form kadar farklıdır ve bu form, $H^{n-1}(S^{2n-1}) = 0$ olduğundan tamdır. Stokes teoremi gereğince integral değişmez.

::: proof (Adım 1. İntegral $H(f)$'dir)
*$C_f$ yerine bir manifold.* Formlara ihtiyacımız var ve $C_f$ bir manifold değildir. Büyük bir $N$ için $S^{2n-1} \subset S^{N-1}$ standart küre olsun ve $S^{2n-1}$'i $x \mapsto (f(x), x)$ ile $S^n \times S^{N-1}$'in içine gömün. Görüntünün normal demeti, $f^*TS^n$ artı rankı $N - 2n \geq 1$ olan aşikâr bir demettir. $TS^n$ demeti artı aşikâr bir doğru demeti aşikârdır, bu yüzden normal demet aşikârdır. Dolayısıyla $S^n \times D^N$'ye bu küre boyunca $2n$ indeksli bir kulp yapıştırabiliriz. @lem:hndl-core gereğince elde edilen $X$, özü yapıştırılmış $S^n \times D^N$'ye homotopi denktir. $D^N$'yi merkezine büzün: bu, $S^n$ üzerinde $i(y) = (y, \mathbf{0})$ olan bir $C_f \simeq X$ homotopi denkliği verir. $D^{2n}$ üzerinde bu, $\Psi|_{S^{2n-1}} = i \circ f$ olan bir $\Psi$ dönüşümüdür. @thm:trnv-whitney-approximation gereğince $\Psi$'yi pürüzsüz alırız ve sınırın yakınında değiştirmeyiz; orada $\Psi$, $1$ yakınında $0$ olan bir $r$ fonksiyonu ile $(f(x/|x|), r(|x|) \, x)$'tir.

*Kare.* $A$, $X$'in içi üzerinde, sınıfı $a$'ya karşılık gelen kapalı bir $n$-form olsun. Kısıtlaması olan $\omega = i^*A$'nın integrali $1$'dir ve $\beta = \Psi^*A$, $D^{2n}$ üzerinde, sınırda $\beta = f^*\omega$ olan kapalı bir formdur. De Rham teoremi (@thm:drc-de-rham) $a \smile a$'yı $A \wedge A$'ya çevirir. $H_{2n}(C_f)$'nin, üzerinde $b$'nin $1$ olduğu üreteci, $D^{2n}$ hücresinden ve $S^n$ içindeki bir $2n$-zincirden oluşan bir çevrimin sınıfıdır. Derecesi $2n$ olan bir form $S^n$ üzerinde $0$'dır. Demek ki $H(f) = \int_{D^{2n}} \beta \wedge \beta$'dır. $D^{2n}$ büzülebilir olduğundan $\beta = d\hat\alpha$'dır. O zaman $\beta \wedge \beta = d(\hat\alpha \wedge \beta)$ olur ve Stokes teoremi $H(f) = J(\omega, \omega)$ verir.

*Başka formlar.* $\omega_1 = \omega + d\xi$ olsun. O zaman $\omega_1$'e $\alpha + f^*\xi$ karşılık gelir ve $\int f^*\xi \wedge f^*\omega' = \int f^*(\xi \wedge \omega') = 0$'dır, çünkü $2n - 1$ derecesi $n$'den büyüktür. Demek ki $J$ birinci forma bağlı değildir. Stokes teoremi gereğince, $d\alpha' = f^*\omega'$ olmak üzere $J(\omega, \omega') = (-1)^n \int f^*\omega \wedge \alpha'$'dür ve bu, yalnızca $n$'ye bağlı bir işaret farkıyla $J(\omega', \omega)$'dır. Demek ki $J$ ikinci forma da bağlı değildir ve integrali $1$ olan bütün $\omega$, $\omega'$ için $J(\omega, \omega') = H(f)$'dir.
:::

::: proof (Adım 2. İntegral bir kenetlenme sayısıdır)
$K = f^{-1}(y)$ ve $K' = f^{-1}(y')$ olsun. Bunlardan biri boşsa, noktasının çevresindeki küçük bir diskin dışında $0$ olan bir formun geri çekmesi $0$'dır ve her iki taraf da $0$'dır. Her ikisi de boş olmasın. $y$ ve $y'$ çevresinde ayrık küçük $B$ ve $B'$ diskleri ile $B$ ve $B'$'nin dışında $0$ olan $\omega$ ve $\omega'$ formlarını seçin. $B'$ küçükse $f^{-1}(B')$, $K'$'nin bir tüpüdür ve $f$ bu tüp üzerinde $B'$'ye izdüşümdür (@thm:tubn-ehresmann). Demek ki $f^*\omega'$, Kısım 4.6'daki anlamda $K'$'nin bir dual formudur. Bu tüp üzerinde $d\alpha = f^*\omega = 0$'dır. Tüp için @prop:oint-dual-form gereğince ve $\alpha \wedge f^*\omega' = (-1)^{n(n-1)} f^*\omega' \wedge \alpha = f^*\omega' \wedge \alpha$ ile şunu buluruz:
$$ J(\omega, \omega') = \int_{K'} \alpha . $$ {#eq:cobd-period}

*İki homomorfizma.* $E = S^{2n-1} \setminus f^{-1}(\operatorname{int} B)$ olsun; burada $f^{-1}(B)$, $K$'nin kapalı bir tüpüdür. $E$ üzerinde $\alpha$ formu kapalıdır, bu yüzden $z \mapsto \int_z \alpha$ bir $H_{n-1}(E) \to \mathbb{R}$ homomorfizmasıdır. $K$ ile kenetlenme sayısı bir başkasıdır. Bunu görmek için bir noktayı çıkarın, bu $H_{n-1}(E)$'yi değiştirmez, ve $\mu$, $S^{2n-2}$ üzerinde integrali $1$ olan bir form olsun. Kenetlenme sayısı bir $\psi \colon K \times L \to S^{2n-2}$ dönüşümünün derecesidir (@def:oint-linking-number), bu yüzden $K \times L$'nin her bileşeninde @lem:oint-degree-homology gereğince $\int_{K \times L} \psi^*\mu$'dür. Önce $K$ üzerinde integral alırsak geriye $K$'nin tümleyeni üzerinde, $L$'ye bağlı olmayan kapalı bir $(n-1)$-form kalır. Demek ki $\operatorname{lk}(K, L)$ bu formun $L$ üzerindeki integralidir.

*Küçük küreler üzerinde denemek yeter.* $H_{n-1}(E)$ grubu, $K$'nin her bileşeni için bir tane olmak üzere, normal disklerin $\partial D_j$ sınırları tarafından üretilir. Bunu görmek için $(S^{2n-1}, E)$ çiftinin tam dizisine bakın. $H_{n-1}(S^{2n-1}) = 0$ olduğundan $H_n(S^{2n-1}, E) \to H_{n-1}(E)$ dönüşümü örtendir. Eksizyon (@thm:exc-excision) gereğince birinci grup $H_n(K \times (D^n, S^{n-1})) \cong H_0(K)$'dir ve normal disklerin sınıfları bir tabandır.

*Deneme.* $D_j$, $K$'nin bir normal diski olsun ve $f \colon D_j \to B$'nin yönü koruduğu yönlendirmeyi taşısın. O zaman $\int_{\partial D_j} \alpha = \int_{D_j} f^*\omega = 1$'dir. $D_j$ diski $K$ ile tek bir $x$ noktasında kesişir ve ters görüntü kuralı gereğince önce $T_xD_j$, sonra $T_xK$ yazılınca kürenin yönlendirmesi elde edilir. Demek ki @prop:oint-linking-bound $\operatorname{lk}(\partial D_j, K) = (-1)^n$ verir. @eq:oint-linking-swap gereğince $\operatorname{lk}(K, \partial D_j) = (-1)^{n \cdot n} (-1)^n = 1$'dir. İki homomorfizma üreteçler üzerinde aynı değerleri alır, bu yüzden eşittir. $K'$ için bu, $\int_{K'} \alpha = \operatorname{lk}(K, K')$ demektir.
:::

Tek $n$ için her iki taraf da $0$'dır. $a$'nın karesi kendi ters işaretlisine eşittir ve $\operatorname{lk}(K', K) = -\operatorname{lk}(K, K')$'dür; öte yandan $S^n$'nin bir dönmesi $y$ ile $y'$'nin yerlerini değiştirir.

::: example ex:cobd-hopf (Hopf dönüşümü)
$h \colon S^3 \to S^2 = \mathbb{C}P^1$, $h(z_1, z_2) = [z_1 : z_2]$, @eq:cup-hopf-map içindeki dönüşüm olsun. Lifler $\{ e^{i\theta} (z_1, z_2) \}$ çemberleridir. $\nu$, bir $x \in S^3$ noktasındaki dışa yönelen vektör olsun. $x$'in karmaşık doğrusunun pozitif tabanı $(\nu, i\nu)$'dür. $dh$ türevi bu doğrunun $\mathbb{C}^2$'deki tümleyenini $T\mathbb{C}P^1$'e götürür ve karmaşık yönlendirmeyi korur. Demek ki önce normal uzay, sonra lif sırası, lif üzerinde $i\nu$ yönünü verir: lif, artan $\theta$ ile ilerler.

$K = \{ z_2 = 0 \}$ ve $K' = \{ z_1 = 0 \}$ alın. $z_1 = x_1 + ix_2$ ve $z_2 = x_3 + ix_4$ olsun. $\mathbf{e}_4$ noktasından $(x_1, x_2, x_3)/(1 - x_4)$ izdüşümü yönü korur. $K$'yi düzlemin birim çemberine, saat yönünün tersine gönderir. $K'$ yukarı yönlü üçüncü eksene gider ve $\mathbf{e}_4$ noktası $K'$ üzerindedir. $K'$'yi kendisine yakın bir life kaydırın. Görüntü, birim diskin içinden bir kez yukarı doğru geçen büyük bir çemberdir. Demek ki $\operatorname{lk}(K, K') = 1$'dir. Bu, çemberlerden biri öbür yönde alınmış olarak @ex:oint-hopf-link içindeki kenettir ve @fig:cobd-hopf onu gösterir. Dolayısıyla $H(h) = 1$'dir ve bu @thm:cup-hopf-map ile uyuşur: hücre, karmaşık yönlendirmesiyle $\mathbb{C}P^2$'nin bir parçasıdır ve orada $a \smile a$ pozitif üreteçtir.
:::

::: figure fig:cobd-hopf {fig=g9-cobd-hopf width=0.8}
Bir stereografik izdüşümden sonra Hopf dönüşümünün iki lifi. $K$ lifi birim çemberdir ve düz $D$ diskini sınırlar. $K'$ lifi $D$'nin içinden bir kez, yukarı doğru geçer. Demek ki kenetlenme sayısı $1$'dir.
:::

## Bir küreden boyutu bir eksik olan küreye dönüşümler

Şimdi $n \geq 2$ için $S^{n+1} \to S^n$ dönüşümlerinin bütün homotopi sınıflarını buluyoruz. @thm:cobd-pontryagin gereğince bunlar çatılı kenetlerin sınıflarıdır: $S^{n+1}$ içinde, $n$ vektörlük bir çatı taşıyan ayrık çember birleşimleri. G10, $\pi_m(S^k)$ grubunu tanımlar ve $k \geq 2$ için elemanlarının $S^m \to S^k$ dönüşümlerinin homotopi sınıfları olduğunu gösterir. Bu grupta iki çatılı kenedin toplamı, onları iki ayrık yuvarın içine taşıdıktan sonraki birleşimleridir. Bu toplamla birlikte sınıflar kümesi için $\pi_{n+1}(S^n)$ gösterimini kullanıyoruz.

*Bir çatının dönüşleri.* $K$, pozitif bir $v$ çatısı taşıyan bir çember olsun; yani $(v, \text{teğet vektör})$ pozitif olsun. Bir $g \colon K \to SO(n)$ ilmeği yeni bir $v \cdot g$ çatısı verir. $v \cdot g$'nin homotopi farkıyla sınıfı, $g$'nin $\pi_1(SO(n))$ içindeki sınıfına bağlıdır. Bu gruba ihtiyacımız var.

::: lemma lem:cobd-rotations (Dönmelerin ilmekleri) {lean="none: Mathlib has no fundamental group of the rotation groups"}
$\pi_1(SO(2)) = \mathbb{Z}$'dir ve $n \geq 3$ için $\pi_1(SO(n)) = \mathbb{Z}/2$'dir. $SO(n) \to SO(n+1)$ içerme dönüşümü $\pi_1$ üzerinde $n \geq 2$ için örtendir ve $n \geq 3$ için bir izomorfizmadır. Demek ki bir düzlemdeki bir tam dönüş bu grupların her birini üretir.
:::

::: proof
$SO(2)$ bir çemberdir. @prop:covr-so3 gereğince $\pi_1(SO(3)) = \mathbb{Z}/2$'dir ve aşikâr olmayan sınıf, bir eksen çevresindeki tam dönüştür. Dolayısıyla $\pi_1(SO(2)) \to \pi_1(SO(3))$ örtendir.

$n \geq 3$ olsun ve $q \colon SO(n+1) \to S^n$, $A$'yı $A\mathbf{e}_{n+1}$'e göndersin. Bu bir batırmadır ve $q^{-1}(\mathbf{e}_{n+1}) = SO(n)$'dir. $S^n \setminus \{-\mathbf{e}_{n+1}\}$ üzerinde pürüzsüz bir $\sigma$ kesiti vardır: $\sigma(y)$, $\mathbf{e}_{n+1}$ ve $y$'nin düzleminde $\mathbf{e}_{n+1}$'i $y$'ye götüren dönme olsun ve $\sigma(\mathbf{e}_{n+1}) = I$ olsun. Demek ki $(y, B) \mapsto \sigma(y)B$, $(S^n \setminus \{-\mathbf{e}_{n+1}\}) \times SO(n)$'den $SO(n+1) \setminus Z$ üzerine bir difeomorfizmadır; burada $Z = q^{-1}(-\mathbf{e}_{n+1})$'dir. Birinci çarpan büzülebilirdir, bu yüzden $SO(n) \to SO(n+1) \setminus Z$, $\pi_1$ üzerinde bir izomorfizmadır. $Z$'nin koboyutu $n \geq 3$'tür. @prop:trnv-complement gereğince $SO(n+1) \setminus Z \to SO(n+1)$ de $\pi_1$ üzerinde bir izomorfizmadır.
:::

*Çatılar biri dışında bütün çemberlerden genişler.* $P \subset [0, 1] \times S^{n+1}$, $K$ kenedinden $K'$ kenedine, uçların yakınında bir çarpım olan kompakt, yönlendirilmiş bir yüzey olsun. $P$'nin her bileşeninin $K'$ ile kesiştiğini varsayalım. O zaman *$K$'nin her pozitif çatısı $P$'nin bir çatısına genişler*. $P$ yönlendirilmiş olduğundan normal demetinin pozitif çatıları anlamlıdır. $P$'nin bir bileşeni $K$ ile kesişmiyorsa, üzerinde herhangi bir çatı bulunan küçük bir diski ondan çıkarın. @prop:hndl-one-zero-handle gereğince geri kalan kısım, $K$'nin ve bu küçük disklerin çemberlerinin bir yakasından $1$ indeksli kulplarla elde edilir. Bir diskin normal çatısı vardır. Bir $D^1 \times D^1$ kulbu üzerinde çatı iki uçta verilmiştir ve $SO(n)$ bağlantılı olduğundan genişler. Demek ki çatılı kobordizmler kurmak kolaydır. $S^{n+1}$ içindeki yuvarlak bir çember olan *aşikâr çember* $U$'yu kullanıyoruz.

::: lemma lem:cobd-one-circle (Bir çember yeter) {lean="none: Mathlib has no framed submanifolds"}
$n \geq 2$ olsun. $S^{n+1}$ içindeki her çatılı kenet, bir pozitif çatı taşıyan aşikâr $U$ çemberine çatılı kobordanttır.
:::

::: proof
Boş kenetten $U$'ya, $[0, 1] \times S^{n+1}$ içinde bir disk olan kobordizm vardır. Öyleyse $K \neq \emptyset$ olsun. Çatılarla ilgili açıklama gereğince, $K$'den $U$'ya, her bileşeni $U$ ile kesişen yönlendirilmiş bir $P$ yüzeyine ihtiyacımız var.

$n \geq 3$ olsun. $P$, açık diskleri çıkarılmış bir küre olsun; $K$'nin her bileşeni için bir ve $U$ için bir sınır çemberi bulunsun. $S^{n+1}$ basit bağlantılı olduğundan çemberlerin içerme dönüşümleri bir $P \to S^{n+1}$ dönüşümüne genişler. Bu, $[0, 1]$'e giden ve $\partial P$'den uzakta değerleri $(0, 1)$'de olan bir fonksiyonla birlikte $[0, 1] \times S^{n+1}$'e bir dönüşümdür. Onu uçların yakınında gömülü bir çarpım yaparız. $P_0$, iki ince yakası çıkarılmış $P$ olsun. Dönüşüm $P_0$'ı, boyutu $n + 2 \geq 5$ olan ve sınırı olmayan $(0, 1) \times S^{n+1}$ manifolduna gönderir. @prop:trnv-discs gereğince, iki yaka için onun ikinci kısmıyla birlikte, dönüşümün $P_0$ üzerinde ve $\partial P_0$'dan uzakta küçük bir değişikliği onu yakalarla kesişmeyen bir gömme yapar.

$n = 2$ olsun. Önce iki bileşeni, $K_1$ ile $K_2$'yi, bir bantla birleştiririz. $S^3$ içinde $K_1$'den $K_2$'ye, $K$ ile bir daha kesişmeyen gömülü bir yay ve onun boyunca dar bir bant alın. Bant, uçlarında $K_1$ ve $K_2$ boyunca, birinin yönüne ters ve öbürünün yönüne ters olarak durur. Bandı yayın çevresinde döndürerek bunun her iki uçta da doğru olmasını sağlayabiliriz. Bandı $[0, \tfrac12] \times K$'ye $\tfrac12$ düzeyinde ekleyin. Yeni üst sınır, bileşen sayısı bir eksik olan bir kenettir. Sonlu sayıda banttan sonra $K$ bir düğümdür. @lem:hndl-seifert gereğince düğüm $S^3$ içinde kompakt, yönlendirilmiş bir yüzeyi sınırlar. $F$, yüzeyin bu sınırı taşıyan bileşeni olsun ve $F$'den küçük bir disk çıkarın. Diskin sınırı küçük bir çemberdir ve onu $U$'ya taşıyabiliriz. $t$, $F$'nin geri kalanı üzerinde, $K$ üzerindeki $0$'dan küçük çember üzerindeki $1$'e yükselen, her ikisinin yakınında kritik noktası olmayan bir fonksiyon olsun. $(t(x), x)$ noktaları, uçların yakınında onu orada bir çarpım yapan bir değişiklikten sonra $P$ yüzeyini oluşturur.
:::

$U$'nun, $[0, 1] \times S^{n+1}$ içinde sınırı $\{0\} \times U$ olan bir disk üzerine genişleyen pozitif bir $u_0$ çatısını sabit tutalım. Demek ki $(U, u_0)$ sabit dönüşüme aittir. Lemma gereğince her çatılı kenet, bir $g$ ilmeği için $(U, u_0 \cdot g)$'ye çatılı kobordanttır ve sınıf yalnızca $[g] \in \pi_1(SO(n))$'ye bağlıdır. @fig:cobd-twist ilk iki çatıyı gösterir.

::: figure fig:cobd-twist {fig=g9-cobd-twist width=0.95}
Uzayda aşikâr bir çemberin iki çatısı. Yalnızca birinci $v_1$ vektörünü ve uçlarının oluşturduğu paralel $U^+$ eğrisini çiziyoruz. (a) $U^+$ eğrisi $U$ ile kenetlenmemiştir ve çember sabit dönüşüme aittir. (b) Çatı bir dönüş yapar, $\operatorname{lk}(U, U^+) = 1$'dir ve çember Hopf dönüşümüne aittir.
:::

::: theorem thm:cobd-hopf-classes (Bir sonraki boyutun küresinden dönüşümler) {lean="none: Mathlib has no higher homotopy groups of spheres"}
1. Hopf değişmezi ile $\pi_3(S^2) \cong \mathbb{Z}$'dir. Çatılı bir $K$ kenedinin sınıfı $\operatorname{lk}(K, K^+)$ kenetlenme sayısıdır; burada $K^+$, $v_1$ boyunca biraz itilmiş $K$'dir. Hopf dönüşümü bir üreteçtir.
2. $n \geq 3$ için $\pi_{n+1}(S^n) \cong \mathbb{Z}/2$'dir. Sıfır olmayan sınıf, çatısı bir dönüş yapan $U$ çemberidir.
:::

::: proof (Madde 1)
$f \colon S^3 \to S^2$ pürüzsüz olsun ve $K = f^{-1}(y)$, $v$ çatısını taşısın. $y$'ye $b_1'$ yönünde yakın olan $y'$ için $f^{-1}(y')$ lifi, $K$'nin tümleyenindeki küçük bir hareket farkıyla $K^+$'dır, çünkü $f$, $K$ yakınında bir $K \times D^2$ tüpünün izdüşümüdür. Demek ki @prop:cobd-hopf-linking gereğince $H(f) = \operatorname{lk}(K, K^+)$'dır. Bu sayı yalnızca $f$'nin homotopi sınıfına, dolayısıyla yalnızca $K$'nin çatılı kobordizm sınıfına bağlıdır.

@lem:cobd-one-circle gereğince, $g_d$ ilmeği $d$ dönüş yapmak üzere $(U, u_0 \cdot g_d)$'nin sayısını bulmak yeter. $d = 0$ için bu sayı $0$'dır, çünkü sabit dönüşüm için $H = 0$'dır. $v_1$, $d$ dönüş daha yaparsa paralel $U^+$ eğrisi, $U$'nun çevresindeki küçük simitte $U$'nun çevresini $d$ kez daha dolanır. $H_1(S^3 \setminus U)$ içindeki sınıfı, $U$'nun çevresindeki küçük çemberin $d$ katı kadar değişir. @prop:cobd-hopf-linking için verilen ispatta $\operatorname{lk}(U, \cdot)$'nin bu çember üzerinde $\pm 1$ değerini alan bir homomorfizma olduğunu gördük. Demek ki sayı $\pm d$'dir ve dönüşler doğru sayılırsa $d$'dir. Dolayısıyla $H$ birebirdir ve her tam sayı değerini alır. Ayrık yuvarlardaki iki kenet için sayılar toplanır, çünkü ayrık yuvarlardaki eğrilerin kenetlenme sayısı $0$'dır. Hopf dönüşümü için $H = 1$'dir.
:::

$n \geq 3$ için lemma geriye en çok iki sınıf bırakır. Bunların farklı olduğunu görmek için bir değişmeze ihtiyacımız var. $K$, $S^{n+1}$ içinde çatılı bir kenet olsun. Kürenin $K$ üzerinde olmayan bir $\infty$ noktasını alın ve $K$'yi $\mathbb{R}^{n+1} = S^{n+1} \setminus \{\infty\}$ içinde görün. Bir $K_j$ bileşeninin her noktasında $v$ çatısı ve teğet vektör birlikte $\mathbb{R}^{n+1}$'in pozitif bir tabanıdır. Gram ve Schmidt'in yöntemiyle bu, $SO(n+1)$ içinde bir matris olur. $\delta_j \in \pi_1(SO(n+1)) = \mathbb{Z}/2$ bu ilmeğin sınıfı olsun ve şöyle tanımlayalım:
$$ \delta(K, v) = \sum_j (\delta_j + 1) \in \mathbb{Z}/2 . $$ {#eq:cobd-delta}
$K$'nin tümleyeni @prop:trnv-complement gereğince bağlantılıdır, bu yüzden $\infty$ noktasının seçiminin bir rolü yoktur. Neden her çember için bir $1$ var? Bir düzlemdeki bir çemberin teğet vektörü kendisi bir dönüş yapar ve bu dönüşün çatıyla bir ilgisi yoktur.

::: proof (Madde 2)
*$\delta$ sayısı bir değişmezdir.* $(P, w)$, $(K, v)$'den $(K', v')$'ye bir çatılı kobordizm olsun. $P$'nin boyutu $2 < n + 1$'dir, bu yüzden $P$'nin içi ve $\partial P$ için @cor:msrd-dense gereğince $S^{n+1}$'in, $P$'nin görüntüsünde olmayan bir noktası vardır. Onu $\infty$ noktası olarak alırız. Demek ki $P \subset [0, 1] \times \mathbb{R}^{n+1}$'dir. $P$'nin kapalı bileşenlerinin bir rolü yoktur. Geri kalanını çatıyla yönlendirin. $r$, sınır çemberlerinin sayısı olsun. Sınırı boş olmayan $P$ yüzeyinin, $TP$'nin pozitif bir $(a_1, a_2)$ tabanı, yani teğet demetin bir çatısı vardır: $P$, $1$ indeksli kulplar yapıştırılmış bir disktir ve $SO(2)$ bağlantılıdır. $(w, a_1, a_2)$ tabanı bir $P \to SO(n+2)$ dönüşümü verir. Yönlendirilmiş $\partial P$ sınırı üzerinde ilmeklerinin sınıflarının toplamı $0$'dır. Gerçekten de $\pi_1(SO(n+2))$ değişmelidir, bu yüzden $H_1(SO(n+2))$'dir ve $[\partial P]$, $H_1(P)$ içinde $0$'dır.

Bir sınır çemberi üzerinde $(a_1, a_2)$'yi, dışa yönelen vektör ve teğet vektör olan $(o, \tau)$ ile karşılaştırın. $\rho_j$, $(o, \tau)$'nun $(a_1, a_2)$'ye göre dönüş sayısı olsun. $(w, o, \tau)$ tabanı $(w, a_1, a_2)$'den bir düzlemdeki $\rho_j$ dönüş kadar farklıdır. Uçlarda $o = \pm \partial_t$ sabittir. Demek ki $(w, o, \tau)$'nun $SO(n+2)$ içindeki ilmeği, tabanın sabit bir değişimi farkıyla, $(v, \tau)$'nun $SO(n+1)$ içindeki ilmeğinin görüntüsüdür. @lem:cobd-rotations gereğince sınıfı $\delta_j$'dir ve $\tau$'nun yönünün işaretinin $\mathbb{Z}/2$'de bir rolü yoktur. Dolayısıyla mod $2$ olarak $\sum_j \delta_j = \sum_j \rho_j$'dir.

*Dönüşler.* $P$'nin her sınır çemberine bir disk yapıştırın. Bu, kapalı, yönlendirilmiş bir $\hat P$ yüzeyi verir. $\partial P$ üzerindeki $o$ alanı, $\hat P$ üzerinde yalıtılmış sıfırları olan bir alana genişler: her diskin içine $-\mathbf{x}$ alanıyla, $P$'nin içine de $(a_1, a_2)$ ve @thm:trnv-extension yardımıyla. Her diskte indis $1$'dir. $P$'de indislerin toplamı, @thm:oint-boundary gereğince, $o$'nun $(a_1, a_2)$ tabanında yazılmış olarak $\partial P$ üzerindeki derecesidir. Bu, $\sum_j \rho_j$'dir. @thm:oint-poincare-hopf gereğince $r + \sum_j \rho_j = \chi(\hat P)$'dir ve bu, kapalı, yönlendirilmiş bir yüzey için çifttir. Demek ki $\sum_j (\delta_j + 1) = 0$'dır. $K$ ve $K'$'nin çemberleri birlikte $\mathbb{Z}/2$'de $\delta(K, v) + \delta(K', v') = 0$ verir.

*İki sınıf.* Sabit dönüşüm için $\delta = 0$'dır, bu yüzden $\delta(U, u_0) = 0$'dır. Çatı bir dönüş daha yaparsa @lem:cobd-rotations gereğince $\delta_j$ üreteç kadar değişir. Demek ki $\delta(U, u_0 \cdot g_1) = 1$'dir. Ayrık yuvarlardaki kenetler için $\delta$ toplamsaldır.
:::

::: example ex:cobd-two-turns (İki dönüş geri açılabilir)
$S^4$'te, iki dönüş yapan üç vektörlük bir çatı taşıyan $U$ çemberini alın. Teorem gereğince bu çember bir sınırdır: $[0, 1] \times S^4$ içinde, sınırı bu çember olan çatılı bir yüzey vardır. $S^3$'te bu yanlıştır, çünkü orada dönüş sayısı $\operatorname{lk}(U, U^+) = 2$'dir. Üçüncü normal vektör, iki dönüşü geri açmak için yer sağlar. Bu bölümün Projesi bunu bir kemerle dener.
:::

Bir sonraki grup daha zordur. Bir $S^{n+2} \to S^n$ dönüşümü çatılı bir yüzeydir ve $n \geq 4$ için @exr:cobd-arf, bu yüzeyin bir sınır olup olmadığına karar veren değişmezi bulur.

::: check chk:cobd-framed
1. $S^3$'ün koboyutu $2$ olan hangi çatılı altmanifoldu sabit dönüşüme aittir? Boş olan bir tane ve boş olmayan bir tane söyleyin.
2. $f \colon S^3 \to S^2$ dönüşümünün, $K_1$, $K_2$ olmak üzere iki bileşenli ve $\operatorname{lk}(K_1, K_2) = 1$ olan bir lifi vardır. Çatı her ikisi için $\operatorname{lk}(K_i, K_i^+) = -1$ verir. $f$ sabit bir dönüşüme homotop mudur?
3. $\mathbb{R}^2 \subset \mathbb{R}^4$ düzlemindeki yuvarlak bir çemberin çatısı $(\mathbf{x}, \mathbf{e}_3, \mathbf{e}_4)$'tür. $\delta_1$'ini ve $\delta$'sını bulun. İkinci sayıyı hangi disk açıklar?
:::
