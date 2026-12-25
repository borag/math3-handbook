---
title: Lie grupları
source: content/G4-manifolds/12-lie-groups/01-lgp-lie-groups.md
source_hash: "e7e46638"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$ birim çemberi hem bir manifolddur hem de bir gruptur. İki nokta karmaşık sayılar olarak çarpılır, $(e^{is}, e^{it}) \mapsto e^{i(s + t)}$, ve $z$'nin tersi $\bar{z}$'dir. $z = x + iy$, $w = u + iv$ gerçek koordinatlarında çarpım $(xu - yv, xv + yu)$ olur. Bu bir polinom dönüşümdür ve ters alma $(x, y) \mapsto (x, -y)$ dönüşümüdür. İkisi de pürüzsüzdür. Grup yapısı ile pürüzsüz yapı birbirine uyar ve bu kısım bu fikri bir tanıma dönüştürür.

::: definition def:lgp-lie-group (Lie grubu)
Çarpma $m \colon G \times G \to G$, $m(g, h) = gh$, ve ters alma $i \colon G \to G$, $i(g) = g^{-1}$, pürüzsüz dönüşümler olacak biçimde pürüzsüz bir manifold yapısı taşıyan bir $G$ grubuna **Lie grubu** (Lie group) denir.
:::

::: lean def:lgp-lie-group
:::

Pürüzsüz dönüşümler sürekli olduğundan, bir Lie grubu @def:spq-topological-group anlamında bir topolojik gruptur. Birim elemanı $e$ ile gösteririz. İki koşul birlikte kontrol edilebilir. $(g, h) \mapsto gh^{-1}$ pürüzsüz ise, $g \mapsto g^{-1}$ bunun $\{ e \} \times G$ üzerine kısıtlaması olarak pürüzsüzdür ve $gh = g (h^{-1})^{-1}$ pürüzsüz dönüşümlerin bileşkesidir.

## Örnekler

Aşağıdaki örnekler bölümün her kısmında yeniden karşımıza çıkar.

1. Toplamayla birlikte $\mathbb{R}^n$ uzayı bir Lie grubudur, çünkü $(x, y) \mapsto x - y$ doğrusaldır.
2. Yukarıdaki hesaba göre $S^1$ çemberi. $S^1 \subset \mathbb{R}^2$ üzerindeki çarpım, $\mathbb{R}^2 \times \mathbb{R}^2 \to \mathbb{R}^2$ biçimindeki bir polinom dönüşümün kısıtlamasıdır. Değerleri gömülü $S^1$ altmanifoldunda olan, $\mathbb{R}^2$'ye giden pürüzsüz bir dönüşüm, $S^1$'e giden bir dönüşüm olarak da pürüzsüzdür (@thm:sie-immersed-smooth).
3. İki Lie grubunun çarpımı, @prop:smf-product içindeki çarpım yapısıyla ve her çarpandaki çarpımla birlikte bir Lie grubudur. Bu yüzden @ex:smf-torus içindeki $T^n = S^1 \times \dots \times S^1$ simidi, $S^1$ gibi değişmeli bir Lie grubudur.
4. Tersinir matrisler $\mathrm{GL}_n(\mathbb{R})$, $M(n, \mathbb{R}) = \mathbb{R}^{n^2}$ içinde bir açık küme oluşturur (@ex:smf-gl). $AB$'nin elemanları, $A$ ile $B$'nin elemanlarının polinomlarıdır. Cramer kuralına göre $A^{-1}$'in elemanları, $\mathrm{GL}_n(\mathbb{R})$ üzerinde sıfır olmayan $\det A$'ya bölünmüş polinomlardır. Böylece $\mathrm{GL}_n(\mathbb{R})$, boyutu $n^2$ olan bir Lie grubudur ve aynı biçimde $\mathrm{GL}_n(\mathbb{C})$ boyutu $2n^2$ olan bir Lie grubudur.
5. Doğrunun afin grubu $\mathrm{Aff}^+(\mathbb{R})$, doğrunun $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinden oluşur. Dönüşümü, $a > 0$ açık yarı düzlemindeki $(a, b)$ ikilisi olarak yazarız. Bileşke şunu verir:
$$ (a, b)(c, d) = (ac, ad + b) , \qquad (a, b)^{-1} = (1/a, -b/a) , $$ {#eq:lgp-affine}
ikisi de pürüzsüzdür. Birim eleman $(1, 0)$'dır. Grup değişmeli değildir: $(2, 0)(1, 1) = (2, 2)$ iken $(1, 1)(2, 0) = (2, 1)$. Bir matris grubu olarak, $a > 0$ olan $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$ matrislerinin kümesidir, çünkü bu matris $(x, 1)$'i $(ax + b, 1)$'e gönderir.

Bu listenin son örneği için Hamilton'ın kuaterniyonları gerekir [@hamilton1844]. Bir kuaterniyon, $\mathbb{R}^4$ içinde $q = a + bi + cj + dk$ vektörüdür ve şu kurallarla çarpılır:
$$ i^2 = j^2 = k^2 = ijk = -1 , $$ {#eq:lgp-hamilton}
bu kurallar $ij = k = -ji$, $jk = i = -kj$ ve $ki = j = -ik$ eşitliklerini verir. Çarpım çift doğrusal ve birleşmelidir ama değişmeli değildir. Bu çarpımla birlikte $\mathbb{R}^4$'ü $\mathbb{H}$ ile gösteririz. $q$'nun eşleniği $\bar{q} = a - bi - cj - dk$'dir ve $q \bar{q} = \bar{q} q = a^2 + b^2 + c^2 + d^2 = |q|^2$. Birimler üzerinde doğrudan bir kontrol $\overline{pq} = \bar{q} \bar{p}$ verir. O zaman
$$ |pq|^2 = pq \, \overline{pq} = p q \bar{q} \bar{p} = |q|^2 p \bar{p} = |p|^2 |q|^2 , $$
yani bir çarpımın uzunluğu, uzunlukların çarpımıdır.

6. Birim kuaterniyonlar $S^3 \subset \mathbb{R}^4$ küresini oluşturur. $|pq| = |p||q|$ eşitliği gereğince bunlardan ikisinin çarpımı yine bir birim kuaterniyondur ve $q \in S^3$'ün tersi $\bar{q}$'dür. Çarpım, $\mathbb{R}^4$'ün çift doğrusal bir dönüşümünün kısıtlamasıdır. Bu yüzden $S^3$, boyutu $3$ olan bir Lie grubudur ve **birim kuaterniyonlar grubu** (group of unit quaternions) olarak adlandırılır. $ij = -ji$ olduğundan değişmeli değildir.

Her manifoldun bir Lie grubu olduğu doğru değildir. Aşağıdaki @prop:lgp-orientable, bir Lie grubunun teğet demetinin aşikâr olduğunu gösterir. Bu yüzden sıfırsız vektör alanı olmayan $S^2$ (@prop:drc-hairy-ball) hiçbir Lie grubu yapısı taşımaz. Yönlendirilebilir olmayan $\mathbb{R}P^2$ de taşımaz. Küreler arasında yalnızca $S^0$, $S^1$ ve $S^3$ Lie grubudur. Bu teoremi G12 açıklar.

@fig:lgp-opening bölümün üç Lie grubunu gösterir: çember, birim kuaterniyonların $S^3$ küresi ve @prop:smf-so3-ball içindeki yuvar olarak dönme grubu $SO(3)$.

## Ötelemeler

Bir Lie grubunda her eleman, çarpma yoluyla bütün grubu yerinden oynatır.

::: definition def:lgp-left-translation (Sol öteleme)
$g \in G$ için $g$ ile sol öteleme, $L_g \colon G \to G$, $L_g(h) = gh$ dönüşümüdür ve sağ öteleme $R_g(h) = hg$'dir.
:::

::: lean def:lgp-left-translation
:::

$L_g$ dönüşümü, $h \mapsto (g, h)$ ile $m$'nin bileşkesi olarak pürüzsüzdür. Pürüzsüz tersi $L_{g^{-1}}$'dir, dolayısıyla bir difeomorfizmadır ve $L_g \circ L_h = L_{gh}$. $e$'yi $g$'ye gönderir, bu yüzden diferansiyeli $d(L_g)_e \colon T_eG \to T_gG$ doğrusal bir izomorfizmadır. Ötelemeler, bir Lie grubunun her noktasının yakınında aynı görünmesini sağlar.

$S^1$ üzerinde $L_{e^{is}}$ dönüşümü $s$ açısıyla dönmedir. $\mathrm{GL}_n(\mathbb{R})$ üzerinde $L_A(B) = AB$ dönüşümü, $M(n, \mathbb{R})$'nin doğrusal bir dönüşümünün kısıtlamasıdır, dolayısıyla diferansiyeli aynı doğrusal dönüşümdür: $d(L_A)_B(X) = AX$. Afin grup üzerinde @eq:lgp-affine eşitliği, Jacobi matrisi $c I$ olan $L_{(c, d)}(a, b) = (ca, cb + d)$ verir.

Ötelemeler teğet demetinin bir çatısını verir. $T_eG$'nin bir $v_1, \dots, v_n$ tabanını seçin ve $E_k(g) = d(L_g)_e v_k$ koyun. Afin grup üzerinde, $(1, 0)$ noktasında $v_1 = \partial/\partial a$ ve $v_2 = \partial/\partial b$ alınırsa $E_1 = a \, \partial/\partial a$ ve $E_2 = a \, \partial/\partial b$ bulunur.

::: proposition prop:lgp-orientable (Lie grupları paralelleştirilebilirdir) {lean="none: this library has not stated it yet"}
$G$, $T_eG$'nin bir $v_1, \dots, v_n$ tabanı olan bir Lie grubu olsun. $E_k(g) = d(L_g)_e v_k$ alanları pürüzsüzdür ve her $g$ noktasında $T_gG$'nin bir tabanıdır. Bu yüzden $G$ paralelleştirilebilirdir ve özellikle yönlendirilebilirdir.
:::

::: proof
Sabit bir $v \in T_eG$ için $m$'nin $(g, e)$ noktasındaki diferansiyeli $(0, v)$ yönünde $d(L_g)_e v$'dir, çünkü $m(g, \cdot) = L_g$. Böylece $E_k(g) = dm\big( (g, 0), (e, v_k) \big)$ olur. Burada $dm \colon TG \times TG \to TG$, $m$'nin global diferansiyelidir (@prop:tgt-global-differential). $g \mapsto \big( (g, 0), (e, v_k) \big)$ dönüşümü pürüzsüzdür, bu yüzden $E_k$ pürüzsüzdür. Her $g$ noktasında $E_k(g)$ vektörleri, bir tabanın $d(L_g)_e$ izomorfizması altındaki görüntüleridir. Yani $E_1, \dots, E_n$ global bir çatıdır, @thm:vbd-frame-trivial gereğince $TG$ aşikârdır ve $E_1, \dots, E_n$'nin dual koçatısı $\theta^1, \dots, \theta^n$, $\theta^1 \wedge \dots \wedge \theta^n$ hacim formunu verir. Dolayısıyla @thm:stk-volume-form-orientable gereğince $G$ yönlendirilebilirdir.
:::

$S^3$ üzerinde $v_1 = i$, $v_2 = j$, $v_3 = k$ için çatı $qi$, $qj$, $qk$ olur. @prop:vbd-ts3-trivial içindeki $iq$, $jq$, $kq$ çatısı da aynı biçimde sağ ötelemelerden gelir. $T^n$ gibi değişmeli bir grupta iki çatı aynıdır.

::: check chk:lgp-lie-groups
1. $(x, y, z) \in \mathbb{R}^3$ için $\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$ matrislerinin grubunun bir Lie grubu olduğunu gösterin ve $(x, y, z)$ koordinatlarında çarpımı ve tersi bulun.
2. $\mathbb{H}$ içinde $(1 + i)(1 + j)$ ve $(1 + j)(1 + i)$ çarpımlarını hesaplayın ve bunlar için $|pq| = |p||q|$ eşitliğini kontrol edin.
3. $\mathbb{R}_{>0} \times \mathbb{R}_{>0}$ çarpımsal grubu üzerinde, $(1, 1)$ noktasındaki $\partial/\partial x$, $\partial/\partial y$ tabanıyla @prop:lgp-orientable içindeki $E_1$, $E_2$ çatısını bulun.
:::
