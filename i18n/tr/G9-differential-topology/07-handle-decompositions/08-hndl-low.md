---
title: Boyut 3 ve 4
source: content/G9-differential-topology/07-handle-decompositions/08-hndl-low.md
source_hash: "02070adc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boyut $3$'te bir kulp ayrışımı, bir yüzey üzerindeki eğrilerin resmidir. Boyut $4$'te ise uzaydaki bir kenedin tam sayılarla birlikte resmidir. Bu kısım, homolojiyi ve kesişim formunu böyle resimlerden okur.

## İki tane kulplu cisim

$V_g$ kulplu cismi, $1$ indeksli $g$ kulpu olan bir yuvardır (@ex:hndl-solid). Sınırı, cinsi $g$ olan yüzeydir.

::: definition def:hndl-heegaard (Heegaard ayrışımı) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$M$ kapalı, bağlantılı, yönlendirilmiş bir 3-manifold olsun. $M$'nin $g$ cinsli bir **Heegaard ayrışımı** (Heegaard splitting), $M$'yi, ortak sınırı $\Sigma$ olan $g$ cinsli iki tane kulplu cisme bölen kapalı bir $\Sigma \subset M$ yüzeyidir.
:::

::: proposition prop:hndl-heegaard (Heegaard ayrışımları vardır) {lean="none: Mathlib has no Morse functions"}
Kapalı, bağlantılı, yönlendirilmiş her 3-manifoldun bir Heegaard ayrışımı vardır.
:::

::: proof
Bir 0-kulpu ve bir 3-kulpu olan, indekse göre sıralanmış bir ayrışım alalım (@prop:hndl-one-zero-handle). $H_1 = W_{(1)}$ olsun; bu, 0-kulp ile $1$ indeksli $g$ kulpun tümüdür. $M$ yönlendirilebilir olduğu için $H_1$ de yönlendirilebilirdir. Demek ki @ex:hndl-solid gereğince $H_1 \cong V_g$. $H_2$ geri kalan kısım, yani 2-kulplar ve 3-kulp olsun. Dual ayrışımda (@prop:hndl-dual) bu, $1$ indeksli $g'$ kulpu olan bir 0-kulptur. Demek ki $H_2 \cong V_{g'}$. Her ikisinin de sınırı aynı $\Sigma$'dır ve $\chi(\Sigma) = 2 - 2g = 2 - 2g'$. Dolayısıyla $g = g'$.
:::

Ayrışımı $\Sigma$ üzerindeki iki eğri kümesi betimler: 1-kulpların $H_1$ içinde disk sınırlayan kuşak çemberleri ve 2-kulpların $H_2$ içinde disk sınırlayan yapıştırma çemberleri. $g = 1$ için bunlar, @fig:hndl-heegaard içindeki gibi, bir simit üzerindeki iki eğridir.

::: figure fig:hndl-heegaard {fig=g9-hndl-heegaard width=0.85}
Cinsi $1$ olan bir ayrışım. Kare, karşılıklı kenarları özdeşleştirilmiş $\Sigma$ simididir. Düşey doğru, 1-kulpun kuşak çemberi $B$'dir. Öbür eğri, $L(5, 2)$ mercek uzayı için 2-kulpun yapıştırma çemberi $S$'dir. İki eğri beş noktada kesişir.
:::

::: example ex:hndl-genus-one (Cins $1$)
@ex:tubn-solid-tori gereğince iki dolu simit $S^3$, $S^2 \times S^1$ ya da $p \geq 2$ olan bir $L(p, q)$ mercek uzayı verir. İşaret farkıyla, $S^3$ için $D_2 = (1)$, $S^2 \times S^1$ için $D_2 = (0)$ ve $L(p, q)$ için $D_2 = (p)$ olur. Bu, bütün işaretlerin eşit olduğu @fig:hndl-heegaard içinde $S \cap B$ kümesinin nokta sayısıdır. $1$ ve $2$ indeksli bir standart çift, her ayrışımın cinsini $1$ artırır (@prop:hndl-standard-pair).
:::

## Cerrahi

Bir kulp sınırı değiştirir. Bu değişimi, alttaki manifold olmadan betimlemek yararlıdır.

::: definition def:hndl-surgery (Küre üzerinde cerrahi) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$M$ sınırı olmayan bir $m$-manifold, $0 \leq \lambda \leq m + 1$ ve $\varphi \colon S^{\lambda-1} \times D^{m-\lambda+1} \to M$ bir gömme olsun. $S^{\lambda-1} \times S^{m-\lambda}$ boyunca yapıştırılmış
$$ M_\varphi = \bigl( M \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{m-\lambda+1}) \bigr) \cup_{\varphi} \bigl( D^\lambda \times S^{m-\lambda} \bigr) , $$ {#eq:hndl-surgery}
manifoldu, $M$'den $\lambda - 1$ boyutlu bir **küre üzerinde cerrahi** (surgery on a sphere) ile elde edilir. Kulpu $M \times 1$ üzerinde olan $(m+1)$-boyutlu $M \times [0, 1] \cup_\varphi (D^\lambda \times D^{m+1-\lambda})$ manifolduna **cerrahinin izi** (trace of a surgery) denir.
:::

Yani bir tüp gider ve aynı sınıra sahip bir tüp gelir. $\lambda = 0$ için $M$'nin yanında yeni bir $S^m$ küresi ortaya çıkar, $\lambda = m + 1$ için ise bir $S^m$ küresi yok olur. $m = 2$ ve $\lambda = 1$ için bir yüzeyin iki diski yerine bir tüp konur.

::: proposition prop:hndl-trace (Cerrahinin izi) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$M$ ve $M'$ kapalı $m$-manifoldlar olsun.

1. $M$'den $M_\varphi$'ye bir cerrahinin izinin sınırı $M \sqcup M_\varphi$'dir. Bu iz üzerinde, tek bir kritik noktası olan, bu noktanın indeksi $\lambda$ olan ve $M$ üzerinde ve $M_\varphi$ üzerinde sabit olan bir Morse fonksiyonu vardır.
2. $0 \times S^{m-\lambda} \subset M_\varphi$ kuşak küresi üzerinde, $D^\lambda \times S^{m-\lambda}$ tüpüyle yapılan cerrahi $M$'yi geri verir. Bunun izi, ilk cerrahinin baş aşağı çevrilmiş izidir.
3. $\partial W \cong M \sqcup M'$ olan kompakt bir $W$ manifoldu ancak ve ancak $M'$, difeomorfizma farkıyla, $M$'den sonlu sayıda cerrahiyle elde ediliyorsa vardır.
4. $M$ yönlendirilmiş olsun. $\lambda \neq 1$ için izin, $M \times [0, 1]$ üzerinde çarpım yönlendirmesi olan bir yönlendirmesi vardır. $\lambda = 1$ için bu, ancak ve ancak $\varphi$ iki $\pm 1 \times D^m$ diskinden birinde yönü koruyor ve öbüründe yönü değiştiriyorsa doğrudur.
:::

::: proof
*Madde 1.* @lem:hndl-side içindeki madde 1 gereğince üst sınır $M_\varphi$'dir; kenardaki yakalar @prop:tubn-gluing içindeki gibidir. Fonksiyon, @prop:hndl-function içindeki fonksiyonun bir kulp için olanıdır.

*Madde 2.* @prop:hndl-dual gereğince iz, aynı zamanda $M_\varphi$'nin $m + 1 - \lambda$ indeksli bir kulpu olan bir yakasıdır. Bu kulpun yapıştırma küresi kuşak küresidir, yapıştırma dönüşümü de $D^\lambda \times S^{m-\lambda}$ çarpımının içerme dönüşümüdür. Bu kulp için madde 1, öbür ucun, yani $M$'nin, $M_\varphi$'den bu cerrahiyle elde edildiğini söyler.

*Madde 3.* Cerrahiler varsa izlerini üst üste koyalım (@prop:tubn-gluing). $W$ verilmişse $M$'ye göre bir kulp ayrışımı alalım (@cor:hndl-existence). Madde 1 gereğince her kulp üst sınırı bir cerrahiyle değiştirir. $M$ ile başlar, $M'$ ile bitiririz.

*Madde 4.* @lem:hndl-side içindeki madde 5 gereğince $\varphi$, tuğlanın yan yüzünün yönlendirmesini ters çevirmelidir. $\lambda = 0$ için yan yüz yoktur. $\lambda \geq 2$ için yan yüz bağlantılıdır ve tuğlanın iki yönlendirmesinden biri doğru olandır. $\lambda = 1$ için iki $\pm 1 \times D^m$ diskinin sınır yönlendirmeleri, tuğlanın her iki yönlendirmesi için de birbirine zıttır.
:::

::: example ex:hndl-surgery-sphere (3-küre üzerinde bir cerrahi)
$S^3$ içinde çatılaması $0$ olan aşikâr düğümü ve $\lambda = 2$ alalım. Geri kalan $S^3 \setminus \varphi_0(S^1 \times \operatorname{int} D^2)$, $z_1 = 0$ çemberinin çevresindeki dolu simittir. @eq:hndl-unknot-framing gereğince bunun meridyenleri, $|w| = 1$ olan $\varphi_0(S^1 \times w)$ paralel düğümleridir. Yeni $D^2 \times S^1$ parçasının meridyenleri $S^1 \times w$'dir ve $\varphi_0$ onları bu eğrilere yapıştırır. @ex:tubn-solid-tori gereğince sonuç $S^2 \times S^1$'dir.
:::

## Çatılı kenetler

$L = K_1 \sqcup \dots \sqcup K_c$, $S^3$ içinde bir kenet, yani her birinin bir yönlendirmesi olan düğümlerin ayrık birleşimi olsun. Her $K_i$'ye bir çatılama verelim. @eq:hndl-framing-number gereğince çatılama bir $n_i = \operatorname{lk}(K_i, K_i')$ tam sayısıdır. $D^4$'e $L$ boyunca, bu çatılamalarla $2$ indeksli $c$ kulp yapıştıralım ve sonuca $W_L$ diyelim. $W_L$ yönlendirilebilirdir ve $D^4 \subset \mathbb{C}^2$ yönlendirmesini genişleten yönlendirmeyi seçeriz. Bir 0-kulpu ve $2$ indeksli $c$ kulpu olan bir ayrışımı vardır. Demek ki $H_2(W_L) = \mathbb{Z}^c$ olur, tabanı yönlendirilmiş özlerin $e_i$ tabanıdır ve $H_1(W_L) = H_3(W_L) = 0$. $\partial W_L$ sınırı kapalı, bağlantılı bir 3-manifolddur ve $S^3$'ten $c$ cerrahiyle elde edilir.

Çatılı kenedin *kenetlenme matrisi* şu simetrik matristir:
$$ Q_L = (q_{ij}) , \qquad q_{ij} = \operatorname{lk}(K_i, K_j) \ \text{ eğer } i \neq j , \qquad q_{ii} = n_i . $$ {#eq:hndl-linking-matrix}
@fig:hndl-link bir örnek gösterir. İki araç bu matrisi kesişim formuna bağlar.

::: lemma lem:hndl-seifert (Bir düğüm bir yüzeyi sınırlar) {lean="none: Mathlib has no regular values of maps between manifolds"}
Yönlendirilmiş her $K \subset S^3$ düğümü, kompakt, yönlendirilmiş bir $F \subset S^3$ yüzeyinin yönlendirilmiş sınırıdır. $K$'nin küçük bir tüpü üzerinde bu yüzey, çatılama sayısı $0$ olan bir paralel düğüm boyunca bir dairesel halkadır.
:::

::: proof
Düğüm kürenin bir noktasından geçmez, bu yüzden $\mathbb{R}^3$ içinde çalışırız. @eq:oint-gauss içindeki integral, yalnızca ikinci eğri $K$ üzerinden alınınca, $\mathbb{R}^3 \setminus K$ üzerinde bir $\omega$ $1$-formu verir; her kapalı $\gamma$ eğrisi için $\int_\gamma \omega = \operatorname{lk}(\gamma, K)$ olur. Kenetlenme sayısı bir homotopi değişmezidir, bu yüzden $\omega$ kapalıdır. Bütün periyotları tam sayıdır.

*Düğümün yakınında.* $K$'nin, koordinatları $(z, y)$ olan ve çatılama sayısı $0$ olan bir çatıyla verilen bir $S^1 \times D^2$ tüpünü alalım. $\omega$'nın $S^1 \times w_0$ ve $z_0 \times S^1$ eğrileri üzerindeki periyotları $0$ ve $\pm 1$'dir. Bu iki eğri $S^1 \times (D^2 \setminus 0)$ uzayının birinci homolojisini üretir. Demek ki bu küme üzerinde, pürüzsüz bir $h$ fonksiyonuyla, $\omega = \pm \frac{1}{2\pi} d(\arg y) + dh$ olur. $\rho$, $K$ yakınında $1$ olan ve desteği tüpün içinde bulunan pürüzsüz bir fonksiyon olsun ve $\omega$ yerine $\omega - d(\rho h)$ koyalım. Periyotlar aynı kalır.

*Çembere bir dönüşüm.* Bir $x_0$ noktasını sabit tutalım. Periyotlar tam sayı olduğu için $g(x) = \int_{x_0}^x \omega$, $dg = \omega$ olan iyi tanımlı, pürüzsüz bir $\mathbb{R}^3 \setminus K \to \mathbb{R}/\mathbb{Z}$ dönüşümüdür. Büyük $|x|$ için form, $|x|^{-2}$'nin bir katıyla sınırlıdır. Demek ki $g$'nin sonsuzda bir $g_\infty$ limiti vardır. @thm:pou-sard gereğince bir $c \neq g_\infty$ regüler değeri vardır. $F = g^{-1}(c) \cup K$ olsun. Bu küme sınırlı ve kapalıdır. $K$'nin dışında sınırı olmayan yönlendirilmiş bir yüzeydir; $K$ yakınında ise $\arg y$'nin sabit bir değer aldığı küme ile $K$'nin birleşimidir. Demek ki $F$, sınırı $\pm K$ olan kompakt, yönlendirilmiş bir yüzeydir. İşaret $-1$ ise $F$'nin yönlendirmesini değiştirelim.
:::

::: lemma lem:hndl-form-count (Form kesişmeleri sayar) {lean="none: Mathlib has no intersection numbers of submanifolds"}
$W$ kompakt, yönlendirilmiş bir $4k$-manifold, $k \geq 1$ ve $S, T \subset \operatorname{int} W$ boyutu $2k$ olan kapalı, yönlendirilmiş altmanifoldlar olsun. $a, b \in H^{2k}(W, \partial W)$ için $H_{2k}(W)$ içinde $D(a) = [S]$ ve $D(b) = [T]$ olsun. O hâlde $Q_W(a, b) = S \cdot T$.
:::

::: proof
$X$, $W$'nin çiftlenmişi olsun (@def:tubn-double); $X$ kapalıdır ve $i \colon \operatorname{int} W \to X$ yönü koruyacak şekilde yönlendirilmiştir. $\partial W = \emptyset$ ise $X = W$ olsun. Sıfırla genişletme bir $e \colon H^{2k}(W, \partial W) \cong H^{2k}_c(\operatorname{int} W) \to H^{2k}(X)$ dönüşümüdür. Bunun $\operatorname{int} W$'ye kısıtlaması $j^*$'dır ve kap çarpımının doğallığı gereğince $D_X(e(b)) = i_* D(b) = [T]$.

$\mathbb{R}$ üzerinde çalışalım ve @thm:drc-de-rham teoremini kullanalım. $\eta_T$, $T$'nin $X$ içindeki dual formu olsun. @prop:oint-dual-form gereğince kapalı her $\omega$ $2k$-formu için $\langle \omega, [T] \rangle = \int_X \eta_T \wedge \omega = \langle \omega, D_X[\eta_T] \rangle$ olur. Demek ki $D_X[\eta_T] = [T]$ ve @thm:pdual-closed gereğince $H^{2k}(X; \mathbb{R})$ içinde $[\eta_T] = e(b)$. @prop:hndl-radical içindeki madde 1 ve formun simetrisi gereğince şu elde edilir:
$$ Q_W(a, b) = \langle j^*b, D(a) \rangle = \langle e(b), i_*[S] \rangle = \int_S \eta_T = S \cdot T , $$
burada son adım @thm:oint-intersection-form teoremidir.
:::

::: proposition prop:hndl-linking-matrix (Kenetlenme matrisi) {lean="none: Mathlib has no intersection form of a manifold"}
$L \subset S^3$, kenetlenme matrisi $Q_L$ olan çatılı bir kenet olsun.

1. $H^2(W_L, \partial W_L)$ grubunun $D^{-1}(e_1), \dots, D^{-1}(e_c)$ tabanında $W_L$'nin kesişim formunun matrisi $Q_L$'dir.
2. $H_1(\partial W_L) \cong \mathbb{Z}^c / Q_L \mathbb{Z}^c$. Demek ki bu grup ancak ve ancak $\det Q_L \neq 0$ ise sonludur ve bu durumda $|\det Q_L|$ elemanı vardır.
3. $\partial W_L$'nin homolojisi ancak ve ancak $\det Q_L = \pm 1$ ise $S^3$'ün homolojisidir.
:::

::: proof
*Madde 1.* $\overline{F}_i$, $S^3$ içinde sınırı $K_i$ olan kompakt, yönlendirilmiş bir yüzey olsun (@lem:hndl-seifert). Kapalı bir $\Sigma_i \subset W_L$ yüzeyini üç parçadan kurarız. Birincisi $h_i$ kulpunun özüdür. İkincisi, $D^4$ içinde $x \in K_i$ ve $r_i \leq r \leq 1$ olan $rx$ noktalarının oluşturduğu dairesel halkadır. Üçüncüsü, yarıçapı $r_i < 1$ olan küre içindeki $r_i \overline{F}_i$ yüzeyidir. Yüzeyi $r_iK_i$ kenarı boyunca yuvarlarız. $\Sigma_i$'yi, öz üzerinde özün yönlendirmesine sahip olacak şekilde yönlendirelim. O zaman $H_2(W_L) \cong H_2(W_L, D^4)$ içindeki sınıfı $e_i$'dir. Özün sınırında, özün dışa doğru vektörü $D^4$'ün içine bakar. Demek ki dairesel halka üzerinde $(-\partial_r, \dot{K}_i)$ pozitiftir. Dairesel halkanın öbür ucundaki dışa doğru vektörü $-\partial_r$'dir, bu yüzden orada $\Sigma_i$, $r_iK_i$ üzerinde $\overline{F}_i$ tarafından, $\overline{F}_i$'nin sınır yönlendirmesinin tersini oluşturmalıdır. Dolayısıyla $\Sigma_i$, üçüncü parça üzerinde $\overline{F}_i$'nin yönlendirmesinin tersine sahiptir.

$i \neq j$ olsun ve $r_i < r_j$ seçelim. İki öz ayrıktır, düğümler ayrıktır ve $r_i \overline{F}_i$ yüzeyi $\Sigma_j$'nin tamamından daha derindedir. Demek ki $\Sigma_i$ ve $\Sigma_j$ yalnızca yarıçapı $r_j$ olan kürede kesişir; orada $K_i$ üzerindeki dairesel halka $r_j \overline{F}_j$'nin içinden geçer. $K_i$'nin $\overline{F}_j$'ye transversal olduğunu varsayabiliriz. Bir kesişmedeki işaret, şu tabanın işaretidir:
$$ \bigl( (-\partial_r, \dot{K}_i), \, -T\overline{F}_j \bigr) \ \sim \ \bigl( \partial_r, \dot{K}_i, T\overline{F}_j \bigr) , $$
burada iki işaret birbirini götürür. $S^3$ yuvarın sınırı olduğu için bu, $(\dot{K}_i, T\overline{F}_j)$'nin $S^3$ içindeki işaretidir. $\overline{F}_j$'nin boyutu çift olduğu için bu, $(T\overline{F}_j, \dot{K}_i)$'nin işaretine eşittir. @prop:oint-linking-bound gereğince toplam $\operatorname{lk}(K_j, K_i)$'dir. Demek ki $\Sigma_i \cdot \Sigma_j = q_{ij}$.

$i = j$ için $\Sigma_i'$, $h_i$ içindeki $D^2 \times w_0$ paralel diskinden, $K_i'$ paralel düğümünden ve $K_i'$'nün sınırladığı bir yüzeyden aynı yolla elde ettiğimiz yüzey olsun. Paralel disk kulpun içinde öze homotop olduğu için bunun sınıfı da $e_i$'dir. Aynı sayım $\Sigma_i \cdot \Sigma_i' = \operatorname{lk}(K_i', K_i) = n_i$ verir. Şimdi @lem:hndl-form-count lemmasını kullanalım.

*Madde 2.* $W = W_L$ olsun. Çiftin dizisi şunu içerir:
$$ H^2(W, \partial W) \xrightarrow{j^*} H^2(W) \to H^2(\partial W) \to H^3(W, \partial W) \cong H_1(W) = 0 . $$ {#eq:hndl-boundary-sequence}
@thm:coh-uct gereğince, $e_i$'lerin dual tabanıyla, $H^2(W) = \operatorname{Hom}(H_2(W), \mathbb{Z}) = \mathbb{Z}^c$ olur. $\langle j^*D^{-1}(e_j), e_i \rangle = Q_W(D^{-1}(e_j), D^{-1}(e_i)) = q_{ij}$ olduğu için $j^*$'ın matrisi $Q_L$'dir. Demek ki $H^2(\partial W) \cong \mathbb{Z}^c / Q_L\mathbb{Z}^c$ ve @thm:pdual-closed gereğince $H^2(\partial W) \cong H_1(\partial W)$. Eleman sayısı Smith normal biçiminden gelir (@thm:fab-smith).

*Madde 3.* $\det Q_L = \pm 1$ ise $H_1(\partial W) = 0$. Dualite gereğince $H_2(\partial W) \cong H^1(\partial W) = \operatorname{Hom}(H_1(\partial W), \mathbb{Z}) = 0$. Öbür yön madde 2'dir.
:::

::: figure fig:hndl-link {fig=g9-hndl-link width=0.95}
Üç bileşenli çatılı bir kenet ve kenetlenme matrisi. Zincirdeki komşular bir kez kenetlenmiştir, ilk düğüm ile son düğüm ise kenetlenmemiştir.
:::

$h_i$, $h_j$ üzerinden $m$ işaretiyle kayarsa $H_2(W_L)$'nin $e_i$ taban elemanının yerine $e_i + m e_j$ gelir. Demek ki şu olur:
$$ Q_L' = P^{\mathsf{T}} Q_L P , \qquad n_i' = n_i + n_j + 2m \operatorname{lk}(K_i, K_j) . $$ {#eq:hndl-slide-form}

## Örnekler

::: example ex:hndl-framed-unknot (Çatılaması $n$ olan aşikâr düğüm)
$W_n$, @eq:hndl-unknot-framing içindeki $\varphi_n$ boyunca bir 2-kulp yapıştırılmış $D^4$ olsun. Formu $(n)$'dir ve $H_1(\partial W_n) = \mathbb{Z}/n$. Daha fazlasını söyleyebiliriz: $\partial W_n$ şudur:

- $n = 0$ için $S^2 \times S^1$ ve $n = \pm 1$ için $S^3$;
- $|n| \geq 2$ için, iki yönlendirmesinden biriyle, $L(|n|, 1)$ mercek uzayı.

*İspat.* Yeni sınır, kulptan gelen ve koordinatları $(x, y)$ olan $V_1 = D^2 \times S^1$ ile $V_2 = S^3 \setminus \varphi_n(S^1 \times \operatorname{int} D^2)$ dolu simidinden oluşur. $V_2$ içinde diskin koordinatı, bir çarpan farkıyla, $z_1$'dir ve çemberin koordinatı $z_2/|z_2|$'dir. $|x| = |y| = 1$ olan $(x, y)$ noktası $\varphi_n(x, y)$'ye yapıştırılır; burada $z_1$, $x$ yönünde ve $z_2$, $yx^n$ yönündedir. Açılarla bu şudur:
$$ (\alpha, \beta) \mapsto (\alpha, \ \beta + n\alpha) , \qquad A = \begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix} . $$ {#eq:hndl-unknot-gluing}
Şimdi @ex:tubn-solid-tori, $c = n$ ve $a = 1$ ile, listeyi verir. @eq:tubn-lens-matrix gereğince $L(m, r)$ için $m$ modülüne göre $a \equiv \pm r$ olur, bu yüzden $r = 1$.

*$1$ çatılaması.* @ex:mrse-cpn gereğince bir açık yuvarı çıkarılmış $\mathbb{C}P^2$, $p_0$ çevresinde bir 2-kulpu olan bir yuvardır. Kulpun özü, $p_0$ ve $p_1$ noktalarından geçen $z_2 = 0$ karmaşık doğrusunun içindedir. Bu doğru, $p_0$ çevresindeki küçük bir küreyi $\{(z, 0)\}$ biçiminde bir çemberde keser, bu yüzden yapıştırma küresi aşikâr düğümdür. Kapalı $\Sigma_1$ yüzeyi bu doğruya homologdur ve @ex:oint-projective-plane gereğince karmaşık yönlendirmede öz kesişimi $1$'dir. Demek ki çatılama $1$'dir: $W_1$, bir yuvarı çıkarılmış $\mathbb{C}P^2$'dir ve $W_{-1}$, öbür yönlendirmeyle aynı manifolddur.
:::

::: example ex:hndl-hopf-link (Çatılamaları $0$, $0$ olan Hopf kenedi)
$S^2 \times S^2$'nin her çarpanını iki diske keselim: $S^2 = D_- \cup D_+$. Bu, dört parça verir. $D_- \times D_-$ parçası bir yuvardır (@ex:tubn-disc-product). $D_+ \times D_-$ parçası, yapıştırma küresi $\partial D_- \times 0$ olan bir 2-kulptur; $D_- \times D_+$ ise yapıştırma küresi $0 \times \partial D_-$ olan bir 2-kulptur. Son parça $D_+ \times D_+$ bir 4-kulptur. Çatılı bir kenet ayrık tüpler gerektirir. Bu yüzden iki 2-kulpun tüplerini biraz inceltir ve geri kalanını 4-kulpa veririz. Dolayısıyla bir açık yuvarı çıkarılmış $S^2 \times S^2$, iki aşikâr düğümden oluşan bir $L$ kenedi için $W_L$'dir; bu düğümler $D_- \times D_-$'nin sınırındaki $\{(z_1, 0)\}$ ve $\{(0, z_2)\}$ çemberleridir. Bu, @ex:hndl-unknot-framings içindeki gibi, Hopf kenedidir.

Matrisi $W_L$ içindeki yüzeylerden okuruz. $S^2 \times 0$ küresi, birinci kulpun özü ile yuvarın $D_- \times 0$ diskinin birleşimidir, bu yüzden sınıfı $e_1$'dir. $w \in \operatorname{int} D_-$, $w \neq 0$ için $S^2 \times w$ küresinin sınıfı aynıdır ve bu küre $S^2 \times 0$'dan ayrıktır. Demek ki @lem:hndl-form-count ve @prop:hndl-linking-matrix gereğince $n_1 = 0$ ve aynı nedenle $n_2 = 0$. $S^2 \times 0$ ve $0 \times S^2$ küreleri tek bir noktada, transversal olarak kesişir. Demek ki $q_{12} = \pm 1$ ve ikinci çemberi bu sayı $1$ olacak şekilde yönlendiririz:
$$ Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$ {#eq:hndl-hopf-matrix}
Sınır $S^3$'tür; bu, $\det Q = -1$ ve madde 3 ile uyumludur. İmza $0$'dır.
:::

::: example ex:hndl-e8 (Sekiz düğüm ve $E_8$ matrisi)
$E_8$ çizgesi sekiz köşeli bir ağaçtır: uzunlukları $1$, $2$ ve $4$ olan üç kolu bulunan bir köşe. Her köşe için çatılaması $2$ olan bir aşikâr düğüm alalım. Ortadaki köşeden başlayalım ve kollar boyunca dışarıya doğru gidelim. Her yeni köşenin düğümü, kendinden önceki köşenin düğümünün çevresinde küçük bir çemberdir ve ikisi ayrıt boyunca küçük bir Hopf kenedi oluşturur. Demek ki iki düğüm, köşeleri bir ayrıtla birleştirilmişse bir kez kenetlenmiştir, aksi hâlde hiç kenetlenmemiştir. Çizge bir ağaç olduğu için düğümleri, ayrıtlar boyunca kenetlenme sayıları $1$ olacak şekilde birbiri ardına yönlendirebiliriz. O zaman $Q$'nun köşegendeki elemanları $2$, her ayrıt için elemanı $1$ ve öbür yerlerdeki elemanları $0$'dır.

*Determinant.* Bir kolu ucundan başlayarak yok edelim. Bir kol boyunca pivotlar $2$, $2 - \frac12 = \frac32$, $2 - \frac23 = \frac43$, $\frac54$'tür, bu yüzden uzunluğu $k$ olan bir kolun çarpımı $k + 1$'dir ve bu kol ortadaki köşenin köşegen elemanından $\frac{k}{k+1}$ çıkarır. Son pivot şudur:
$$ 2 - \tfrac12 - \tfrac23 - \tfrac45 = \tfrac{1}{30} , \qquad \det Q = 2 \cdot 3 \cdot 5 \cdot \tfrac{1}{30} = 1 . $$ {#eq:hndl-e8-determinant}
Bütün pivotlar pozitiftir. Demek ki $Q$ pozitif tanımlıdır ve $W$ 4-manifoldunun imzası $8$'dir. @prop:hndl-linking-matrix gereğince $\partial W$ 3-manifoldunun homolojisi $S^3$'ün homolojisidir. Bu manifold $S^3$ değildir: Poincaré'nin 1904'te bulduğu manifolddur ve temel grubunun $120$ elemanı vardır [@gompfstipsicz1999]. @exr:hndl-poincare-sphere bu manifoldu inceler. @sec:hndl-computing kısmındaki program determinantı ve koçekirdeği bir kez daha hesaplar.
:::

## Kenetler hakkında iki teorem

Hangi kapalı 3-manifoldlar böyle bir $W_L$'nin sınırıdır? Ve iki çatılı kenet ne zaman aynı manifoldu verir?

::: theorem thm:hndl-lickorish-wallace (Lickorish ve Wallace) {lean="none: Mathlib has no surgery on manifolds"}
Kapalı, bağlantılı, yönlendirilmiş her 3-manifold, $S^3$ içindeki çatılı bir $L$ kenedi için $\partial W_L$'ye difeomorftur.
:::

Bunu ispatlamıyoruz [@lickorish1962; @wallace1960]. Lickorish'in ispatı bir Heegaard ayrışımından başlar ve yüzeyin yapıştırma dönüşümünü, eğriler boyunca burmaların bir çarpımı olarak yazar. Her burma, bir eğri üzerinde çatılaması $\pm 1$ olan bir cerrahidir. Bu burmaların yapıştırma dönüşümleri grubunu ürettiği, yüzeyler hakkında bu kitabın içermediği bir teoremdir.

::: theorem thm:hndl-kirby (Kirby) {lean="none: Mathlib has no surgery on manifolds"}
$L$ ve $L'$, $S^3$ içinde çatılı kenetler olsun. $\partial W_L$'den $\partial W_{L'}$'ye yön koruyan bir difeomorfizma ancak ve ancak kenetlerden biri öbüründen izotopilerle ve iki türden sonlu sayıda hamleyle elde ediliyorsa vardır. Birinci tür, bir kürenin geri kalandan ayırdığı, çatılaması $\pm 1$ olan bir aşikâr düğüm ekler ya da çıkarır. İkinci tür, bir 2-kulpu bir başkasının üzerinden kaydırır.
:::

Bir yönü gördük. Bir kaydırma, difeomorfizma farkıyla, $W_L$'yi değiştirmez. Birinci hamle, @ex:hndl-framed-unknot içindeki $W_{\pm 1}$'in bir kopyasını bir sınır bağlantılı toplamıyla ekler ve $\partial W_{\pm 1} = S^3$. Öbür yönü ispatlamıyoruz [@kirby1978]. Bu yön, kritik noktaların doğduğu ve öldüğü fonksiyon aileleri gerektirir ve bunun için araçlarımız yok.

::: check chk:hndl-low
1. $S^3$'ün, iki kritik noktalı fonksiyondan gelen ayrışımının cinsi nedir? Peki $1$, $2$ indeksli bir standart çift ekledikten sonra?
2. $S^2$'nin iki noktası üzerinde bir cerrahi yapın. Olası sonuçlar nelerdir?
3. Çatılamaları $2$ ve $3$ olan Hopf kenedi için $H_1(\partial W_L)$'yi hesaplayın.
4. $W_L$'nin sınırı $S^2 \times S^1$'dir. $\det Q_L$ nedir?
5. Çatılamaları $0$, $0$ olan Hopf kenedinin bir bileşenini öbürünün üzerinden kaydırın. Yeni matris nedir?
:::
