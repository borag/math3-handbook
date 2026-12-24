---
title: Thom'un yapısı
source: content/G9-differential-topology/08-cobordism/05-cobd-thom.md
source_hash: "355fd8b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çatılı bir altmanifold küreye bir dönüşüm verir. Çatı olmadan da bir normal demet vardır ve yönü ne olursa olsun her normal uzayı kabul eden bir hedefe ihtiyacımız vardır. Thom bu hedefi buldu. Bu hedef, bütün kapalı manifoldların kobordizm farkıyla sınıflandırılmasını bir homotopi teorisi problemine dönüştürür.

## Thom uzayları

::: definition def:cobd-thom-space (Thom uzayı) {lean="none: Mathlib has the one-point compactification and vector bundles, but no Thom space"}
$E \to B$, kompakt bir uzay üzerinde, liflerinde bir $|v|$ uzunluğu olan bir vektör demeti olsun. $D(E)$ ve $S(E)$ sırasıyla $|v| \leq 1$ ve $|v| = 1$ olan kısımlar olsun. $E$'nin **Thom uzayı** (Thom space) $\mathrm{Th}(E) = D(E)/S(E)$ uzayıdır. $S(E)$'den gelen nokta $\infty$ ile yazılır. Rank $0$ için $S(E)$ kümesi boştur ve $\mathrm{Th}(E)$, $B$ ile fazladan bir yalıtılmış $\infty$ noktasından oluşur.
:::

$v \mapsto v/(1 - |v|^2)$ dönüşümü açık disk demetinden $E$ üzerine bir homeomorfizmadır. Dolayısıyla $\mathrm{Th}(E)$ aynı zamanda $E \cup \{\infty\}$ [[one-point-compactification|tek nokta kompaktlaştırması]]dır ve onu bu biçimde kullanırız. $B \subset E$ sıfır kesiti $\mathrm{Th}(E)$ içinde yatar. Pürüzsüz bir demetin Thom uzayı $\infty$ dışında bir manifolddur.

$B$ bir nokta ise $\mathrm{Th}(\mathbb{R}^k) = S^k$ olur. Daha genel olarak $\mathrm{Th}(B \times \mathbb{R}^k)$, $B \times \{\infty\}$ kısmı bir noktaya büzülmüş $B \times S^k$ uzayıdır. $E$, $\mathbb{R}P^n$ üzerindeki $\gamma^1_n$ [[tautological-bundle|totolojik demet]]i ise $D(E)$, $\mathbb{R}P^n$'nin $\mathbb{R}P^{n+1}$ içindeki bir tüpüdür. Tüpün tümleyeni bir yuvardır, dolayısıyla $\mathrm{Th}(\gamma^1_n) = \mathbb{R}P^{n+1}$ olur.

$\mathrm{Gr} = \mathrm{Gr}(k, \mathbb{R}^N)$ [[grassmannian|Grassmann manifoldu]] ve $\gamma$ onun totolojik demeti olsun. $\gamma$'nın bir noktası, bir $P \subseteq \mathbb{R}^N$ $k$-düzlemi ile bir $v \in P$ vektöründen oluşan bir $(P, v)$ ikilisidir. Şöyle yazarız:
$$ T_{k,N} = \mathrm{Th}(\gamma) = \gamma \cup \{\infty\} . $$ {#eq:cobd-universal}

*Manifolddan dönüşüme.* $M \subset \mathbb{R}^{n+k} \subset S^{n+k}$ kapalı bir $n$-manifold ve $N \geq n + k$ olsun. Her $x \in M$ noktasında $\nu_x$ normal uzayı $\mathbb{R}^{n+k} \subseteq \mathbb{R}^N$ içinde bir $k$-düzlemdir. $e$, $M$'nin bir tüpü olsun; onu öyle ölçekleyelim ki $|v| < 1$ olan vektörlerden bir komşuluk üzerine bir difeomorfizma, $|v| \leq 1$ olanlardan da kompakt bir küme üzerine bir difeomorfizma olsun. Şu dönüşümü alalım:
$$ c_M \colon S^{n+k} \to T_{k,N} , \qquad c_M(e(x, v)) = \Bigl( \nu_x , \ \frac{v}{1 - |v|^2} \Bigr) , \qquad c_M = \infty \ \text{ tüpün dışında} . $$ {#eq:cobd-thom-map}
Bu dönüşüme $M$'nin **Pontryagin-Thom yapısı** (Pontryagin-Thom construction) denir. Dönüşüm süreklidir ve $M$ sıfır kesitinin ters görüntüsüdür. Değerin $\nu_x$ taban noktası, $M$'nin $x$ noktasında nasıl yöneldiğini söyler, bkz. @fig:cobd-collapse. Normal demetin bir çatısı varsa $\nu_x$'i bu çatıyla $\mathbb{R}^k$'ye gönderebiliriz. Bu, hedef $S^k = \mathrm{Th}(\mathbb{R}^k)$ olmak üzere yine @eq:cobd-collapse-map dönüşümünü verir.

::: figure fig:cobd-collapse {fig=g9-cobd-collapse width=0.95}
$S^2$ küresi içindeki bir $M$ çemberi için yapı. $M$'nin tüpü Thom uzayına gider, her normal doğru parçası bir $\nu_x$ doğrusuna gider. Tüpün dışındaki bütün noktalar $\infty$'a gider. Sağda yalnızca $M$'nin görüntüsü üzerindeki doğruları görüyoruz ve tek olan $\infty$ noktası iki kez çizilmiştir. Manifold, $\mathrm{Gr}$ sıfır kesitinin ters görüntüsü olarak geri gelir.
:::

## Teorem

Kompakt bir manifolddan giden bir $F \colon X \to T_{k,N}$ dönüşümü $F^{-1}(\mathrm{Gr})$ yakınında pürüzsüzse ve orada $F$ ile $\partial F$, $\mathrm{Gr}$ sıfır kesitine transversal ise bu dönüşüme *iyi* deriz. O zaman $F^{-1}(\mathrm{Gr})$, koboyutu $k$ olan ve $\partial W = W \cap \partial X$ eşitliğini sağlayan kompakt bir $W$ altmanifoldudur. $\infty$ noktasının manifold olmayan bir komşuluğu vardır. Sonraki lemma bunun bir engel çıkarmadığını söyler.

::: lemma lem:cobd-good (İyi dönüşümler) {lean="none: Mathlib has no Thom space and no transversality"}
$X$ kompakt bir manifold, $C \subseteq X$ kapalı olsun ve $F \colon X \to T_{k,N}$ sürekli, $C$'nin bir komşuluğunda da iyi olsun. O zaman $F$, $C$ yakınında sabit olan bir homotopiyle iyi bir dönüşüme homotoptur.
:::

::: proof
$C'$, $C$'nin üzerinde $F$'nin iyi olduğu kapalı bir komşuluğu olsun. $C'$ kompakt olduğundan öyle bir $r > 0$ sayısı vardır ki $F$, $C'$ kümesinin $|F| < r$ olan noktalarında pürüzsüzdür ve $\mathrm{Gr}$'ye transversaldir. $X' = \{ |F| < r \}$ kümesi $X$ içinde açıktır ve $F$ onu $\gamma$ manifolduna götürür. @thm:trnv-whitney-approximation ve @thm:trnv-extension gereğince, $F$'de başlayan, $C \cap X'$ yakınında sabit olan, $F$'ye istediğimiz kadar yakın kalan ve $\mathrm{Gr}$'ye transversal pürüzsüz bir dönüşümde biten bir $H_t \colon X' \to \gamma$, $0 \leq t \leq 1$, homotopisi vardır. Onu o kadar yakın alalım ki $|H_t(x)| \geq r/8$ eşitsizliği $r/4 \leq |F(x)| \leq r/2$ olan yerlerde sağlansın. $\mu \colon X \to [0, 1]$ sürekli olsun; $|F| \leq r/4$ olan yerde $\mu = 1$, $|F| \geq r/2$ olan yerde $\mu = 0$ olsun. $X'$ üzerinde $(x, s) \mapsto H_{s\mu(x)}(x)$ olan ve geri kalanda $F(x)$ ile devam ettirilen homotopi süreklidir. $s = 1$ için sonuç, $|F| \leq r/4$ olan yerde $H_1$'dir. Başka yerlerde uzunluğu en az $r/8$'dir, dolayısıyla $\mathrm{Gr}$ üzerinde değildir. O hâlde sonuç iyidir.
:::

::: theorem thm:cobd-thom (Thom teoremi) {lean="none: Mathlib has no cobordism groups and no Thom space"}
$n \geq 0$, $k \geq n + 2$ ve $N \geq n + k + 1$ olsun. Sürekli bir $S^{n+k} \to T_{k,N}$ dönüşümü için homotopi sınıfında iyi bir $f$ dönüşümü seçin. $[f^{-1}(\mathrm{Gr})] \in \mathfrak{N}_n$ sınıfı bu seçime bağlı değildir ve bu, $S^{n+k} \to T_{k,N}$ dönüşümlerinin homotopi sınıfları ile $\mathfrak{N}_n$ arasında birebir örten bir eşleme verir.
:::

İspat, @thm:cobd-pontryagin ispatındaki üç adımdan oluşur. $k$ ve $N$ üzerindeki koşullar boyut sayımlarıdır: $k \geq n + 2$, $W$'nin bir gömmesi için yer sağlar; $N \geq n + k + 1$ ise normal uzayları için yer sağlar.

::: proof (Adım 1 ve 2. İyi tanımlı ve örten)
$f_0$ ve $f_1$ iyi ve homotop olsun. $t = 0$ yakınında ve $t = 1$ yakınında $t$'ye göre sabit olan bir homotopi alalım. Bu homotopi oralarda iyidir. @lem:cobd-good gereğince onu, uçların yakınında değiştirmeden, $[0, 1] \times S^{n+k}$ üzerinde iyi bir $F$ dönüşümü yapabiliriz. O zaman $F^{-1}(\mathrm{Gr})$, sınırı $f_0^{-1}(\mathrm{Gr}) \sqcup f_1^{-1}(\mathrm{Gr})$ olan kompakt bir manifolddur, dolayısıyla iki sınıf eşittir.

$M$ kapalı bir $n$-manifold olsun. $n + k \geq 2n + 2$ olduğundan, @thm:msrd-whitney gereğince onu $\mathbb{R}^{n+k}$ içine gömebiliriz. $c_M$ dönüşümü iyidir ve $[M]$ sınıfını verir.
:::

::: lemma lem:cobd-same-normal (Lif ve normal dönüşümü, dönüşümü belirler) {lean="none: Mathlib has no Thom space"}
$f, g \colon X \to T_{k,N}$, kapalı bir manifold üzerinde $f^{-1}(\mathrm{Gr}) = g^{-1}(\mathrm{Gr}) = M$ eşitliğini sağlayan iyi dönüşümler olsun. $M$ üzerinde $f = g$ olduğunu ve her $x \in M$ için $df$ ile $dg$'nin $T_xX/T_xM$ normal uzayından $P_x = f(x)$ düzlemine aynı izomorfizmayı verdiğini varsayalım. O zaman $f$ ve $g$ homotoptur.
:::

::: proof
$s > 0$ için $\theta_s \colon T_{k,N} \to T_{k,N}$, bütün vektörlerin $s$ ile çarpılması olsun ve $\theta_s(\infty) = \infty$ olsun. Ortak izomorfizmaya $\ell_x \colon \nu_x \to P_x$ diyelim ve $e$, $M$'nin bir tüpü olsun. @eq:cobd-blow-up eşitliğinde olduğu gibi, $|v| \leq \varepsilon$ olan $v \in \nu_x$ için
$$ f_t(e(v)) = \theta_{1/t} \, f(e(tv)) \quad (0 < t \leq 1) , \qquad f_0(e(v)) = (P_x, \ell_x(v)) $$
noktaları $t$ ve $v$'ye sürekli olarak bağlıdır ve yalnızca $v = 0$ için $\mathrm{Gr}$ üzerindedir. @lem:cobd-same-frame ispatında olduğu gibi, $f$'yi tüpün içinde bir homotopiyle, $|v| \leq \varepsilon/2$ için $(P_x, \ell_x(v))$ olan ve $f'^{-1}(\mathrm{Gr}) = M$ eşitliğini sağlayan bir $f'$ dönüşümüne dönüştürürüz. Aynısını $g$ için yaparız. Artık $|v| \leq \varepsilon/2$ için $f' = g'$ olur.

$\mathrm{Gr}$ dışında bütün vektörler $\infty$'a kadar uzatılabilir. $z \in T_{k,N} \setminus \mathrm{Gr}$ için $0 \leq r < 1$ iken $\kappa_r(z) = \theta_{1/(1-r)}(z)$ ve $\kappa_1(z) = \infty$ olsun. Bu, $(r, z)$'ye göre süreklidir. $\mu \colon X \to [0, 1]$ sürekli, $M$ yakınında $0$ ve $|v| < \varepsilon/2$ tüpünün dışında $1$ olsun. $M$ yakınında değeri $f'(x)$ olan $x \mapsto \kappa_{r\mu(x)}(f'(x))$, $0 \leq r \leq 1$, dönüşümleri $f'$'de başlayan bir homotopidir. $r = 1$ için sonuç, $\mu = 1$ olan yerde $\infty$'dur ve geri kalanda yalnızca $f' = g'$ dönüşümüne bağlıdır. O hâlde $f'$ ve $g'$ aynı dönüşüme homotoptur.
:::

::: proof (Adım 3. Birebir)
$f_0$ ve $f_1$ iyi olsun ve $W$, $M_0 = f_0^{-1}(\mathrm{Gr})$ manifoldundan $M_1 = f_1^{-1}(\mathrm{Gr})$ manifolduna bir kobordizm olsun. $f_0$'dan $f_1$'e bir homotopi arıyoruz.

*$W$'yi yerleştirme.* $[0, \varepsilon) \times M_0$ ve $(1 - \varepsilon, 1] \times M_1$ yakaları üzerinde $(t, x)$ olan bir $W \to [0, 1] \times S^{n+k}$ dönüşümü vardır. Gerçekten de $M_0 \cup M_1$ kürenin bir noktasını içermez ve $\mathbb{R}^{n+k}$'ye giden bir dönüşüm genişletilebilir. $[0, 1]$'e giden fonksiyon, $\partial W$'den uzakta $(0, 1)$ içinde değerler alabilir. Boyut $n + k + 1 \geq 2(n + 1) + 1$'dir. Dolayısıyla, ispatı bu koşul altında herhangi boyutta kompakt bir manifold için geçerli olan @prop:trnv-discs gereğince, uçların yakınında değiştirmeden dönüşümü bir gömme olarak alabiliriz. @lem:cobd-one-circle ispatında olduğu gibi onu, $W$'nin iki ince yakası çıkarılmış hâli için kullanırız; bu da sınırı olmayan $(0, 1) \times S^{n+k}$ manifolduna gider.

*Normal uzaylarını yerleştirme.* $\nu$, $W$'nin normal demeti olsun; liflerinin boyutu $k$'dir. İki yaka üzerinde $df_0$ ve $df_1$, $\nu_x \to P_x \subset \mathbb{R}^N$ doğrusal dönüşümlerini verir ve bunlar birebirdir. Bütün $x \in W$ için birebir olan, $x$'e pürüzsüz biçimde bağlı olan ve uçların yakınında verilenlerle uyuşan $L_x \colon \nu_x \to \mathbb{R}^N$ doğrusal dönüşümlerine ihtiyacımız var. Birimin bir ayrışımıyla, ortada belki birebir olmayan $L_x$ dönüşümleri elde ederiz. $\iota_x \colon \nu_x \to \mathbb{R}^q$ doğrusal, birebir ve $x$'e göre pürüzsüz olsun; $\beta \colon W \to [0, 1]$ pürüzsüz, uçların yakınında $0$ ve $L_x$'in birebir olmadığı yerde pozitif olsun. Bir $N \times q$ matrisi $A$ için şunu ele alalım:
$$ (x, u) \mapsto L_x(u) + \beta(x) A \iota_x(u) \in \mathbb{R}^N , \qquad |u| = 1 , \ \beta(x) > 0 . $$ {#eq:cobd-general-planes}
$\iota_x(u) \neq 0$ olduğundan $A$'ya göre türev örtendir. @thm:trnv-parametric gereğince hemen her $A$ için dönüşüm $0$'a transversaldir. $(x, u)$ ikilileri, boyutu $(n + 1) + (k - 1) = n + k < N$ olan bir manifold oluşturur. Dolayısıyla dönüşümün sıfırı yoktur. Böyle bir $A$ için $L_x + \beta(x) A \iota_x$ dönüşümleri bütün $x$ için birebirdir. Onlara yine $L_x$ deriz.

*Çökertme.* @thm:cobd-pontryagin ispatının Adım 3'ünde olduğu gibi, $W$'ye iki uç üzerindeki çarpımları ekleyelim ve $L_x$ orada $t$'ye göre sabit olsun. Sonuç olan $W^+ \subset \mathbb{R} \times S^{n+k}$, sınırı olmayan kapalı bir alt kümedir. $e$, $W^+$'nın @thm:tubn-tubular içindeki iki özelliği taşıyan bir tüpü olsun. Özellik 2 gereğince $e$, $\{ |v| \leq 1 \}$ kümesini kapalı bir küme üzerine götürür. Dolayısıyla $\mathbb{R} \times S^{n+k}$ üzerinde, $|v| < 1$ için $G(e(x, v)) = \bigl( L_x(\nu_x), \ L_x(v)/(1 - |v|^2) \bigr)$ ve başka yerlerde $G = \infty$ olan $G$ dönüşümü süreklidir. $0 \leq t \leq 1$ için bu, $G_0$'dan $G_1$'e bir homotopidir. Özellik 1 gereğince $G_0$'ın $x \in M_0$ noktasındaki normal dönüşümü $L_x$'tir. O hâlde $f_0$ ve $G_0$ için $\mathrm{Gr}$'nin ters görüntüsü aynı $M_0$'dır ve normal dönüşümleri de aynıdır. @lem:cobd-same-normal gereğince $f_0 \simeq G_0$ olur. Aynı biçimde $f_1 \simeq G_1$, dolayısıyla $f_0 \simeq f_1$ olur.
:::

Bu birebir örten eşleme toplamlara saygı gösterir. $S^{n+k}$'nin ayrık yuvarları içindeki iki manifold $[M] + [M']$ toplamını verir ve G10'da böyle bir birleşim $\pi_{n+k}(T_{k,N})$ homotopi grubundaki toplamdır. $T_{k,N}$ basit bağlantılı olduğundan taban noktasının orada bir rolü yoktur. Gerçekten de iyi bir ilmek, iyi bir nokta gibi, koboyutu $k \geq 2$ olan $\mathrm{Gr}$ ile kesişmez ve $\kappa_r$ dönüşümleri onu $\infty$'a taşır. $k$-düzlemlerin yerine yönlendirilmiş $k$-düzlemler konduğunda aynı ispat $\Omega_n$'yi betimler. Hedef $\mathrm{Th}(\mathbb{R}^k) = S^k$ ise Pontryagin'in küre için teoremine geri döneriz.

## Thom ne buldu

Teorem gereğince $\mathfrak{N}_n$ ve $\Omega_n$, açıkça verilen uzayların homotopi gruplarıdır. Homotopi gruplarını hesaplamak zordur ve küreler için hepsini bilen kimse yoktur. Bu Thom uzayları için hesap başarılı olur, ama Steenrod işlemleriyle birlikte Grassmann manifoldlarının kohomolojisini gerektirir. Sonucu ifade ediyoruz ve ispatlamıyoruz.

::: theorem thm:cobd-ring (Kobordizm halkaları: Thom, ispatsız ifade edilmiştir) {lean="none: Mathlib has no cobordism ring"}
1. $\mathfrak{N}_*$ bir $\mathbb{F}_2[x_2, x_4, x_5, x_6, x_8, \dots]$ polinom halkasıdır; $2^j - 1$ biçiminde olmayan her $i \geq 1$ için bir $x_i \in \mathfrak{N}_i$ üreteci vardır. Çift $i$ için $x_i = [\mathbb{R}P^i]$ alabiliriz.
2. $\Omega_n$ grupları sonlu üreteçlidir ve $4$, $n$'yi bölmüyorsa sonludur. $\Omega_* \otimes \mathbb{Q}$ halkası, $\mathbb{Q}$ üzerinde $\mathbb{C}P^2, \mathbb{C}P^4, \mathbb{C}P^6, \dots$ sınıfları üzerindeki polinom halkasıdır.
3. $\Omega_3 = 0$ ve $\Omega_4 \cong \mathbb{Z}$ olur; üreteç $[\mathbb{C}P^2]$'dir.
:::

Üç maddenin hepsi [@thom1954] içindedir. $\Omega_3 = 0$ eşitliği daha eskidir ve Rokhlin'den gelir [@rohlin1951]; madde 2'nin bir ispatı [@milnorstasheff1974, Kısım 17 ve 18] içinde vardır. Demek ki her kapalı 3-manifold bir sınırdır, bir yönlendirmesi varsa yönlendirmesiyle birlikte. Bağlantılı ve yönlendirilmiş bir 3-manifold için bu 4-manifold, @thm:hndl-lickorish-wallace gereğince, $2$ indeksli kulplar eklenmiş bir yuvar bile olabilir. $\mathfrak{N}_n \neq 0$ olan ilk tek $n$ sayısı $5$'tir. Dold, listedeki her tek $i$ için $x_i$'ye karşılık gelen bir manifold verdi [@dold1956].

::: example ex:cobd-dim-four (Boyut 4)
Madde 1 gereğince $\mathfrak{N}_4$ grubunun bir tabanı $x_4 = [\mathbb{R}P^4]$ ve $x_2^2 = [\mathbb{R}P^2 \times \mathbb{R}P^2]$ elemanlarından oluşur. Dolayısıyla dört elemanı vardır. Madde 3 gereğince her kapalı yönlendirilmiş 4-manifold, $\mathbb{C}P^2$ kopyalarının ya da $-\mathbb{C}P^2$ kopyalarının ayrık bir birleşimine yönlendirilmiş kobordanttır. Kaç kopya? Sonraki kısım bu sayıyı bulur: sayı, imzadır.
:::

::: check chk:cobd-thom
1. Bir çember üzerindeki aşikâr doğru demetinin ve Möbius demetinin Thom uzayı nedir?
2. @eq:cobd-thom-map içindeki manifold bir $S^n \subset \mathbb{R}^{n+1} \subset \mathbb{R}^{n+k}$ küresi olsun. $k \geq n + 2$ ise $c_M$ sabit bir dönüşüme homotop mudur?
3. @thm:cobd-thom ispatı $k \geq n + 2$ koşulunu nerede, $N \geq n + k + 1$ koşulunu nerede kullanır?
:::
