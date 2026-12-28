---
title: "Poincaré dualitesi"
source: content/G5-algebraic-topology/11-poincare-duality/05-pdual-duality.md
source_hash: "e9afa79a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım dualite teoremini ispatlar. Kapalı ve yönlendirilmiş bir manifold için dönüşüm $a \mapsto a \frown [M]$'dir. İspat, kompakt olmayan açık alt kümeler üzerinden ilerler, dolayısıyla kompakt destekli kohomoloji gerektirir, bu da direkt limitler gerektirir.

## Direkt limitler

$I$ bir [[directed-set|yönlendirilmiş küme]] olsun.

::: definition def:pdual-direct-limit (Direkt limit)
Değişmeli grupların $I$ üzerinde bir **yönlendirilmiş sistem**i (directed system), $f_{ii} = \mathrm{id}$ ve $f_{jk} f_{ij} = f_{ik}$ olmak üzere, $G_i$ gruplarının ve $i \le j$ için $f_{ij} \colon G_i \to G_j$ homomorfizmalarının bir ailesidir. Bunun $\varinjlim G_i$ **direkt limit**i (direct limit), $\bigoplus_i G_i$'nin, $a - f_{ij}(a)$ elemanlarının ürettiği alt gruba göre bölüm grubudur. İndüklenen dönüşümler için $g_i \colon G_i \to \varinjlim G_i$ yazın.
:::

::: lean def:pdual-direct-limit
:::

::: lemma lem:pdual-direct-limit (Direkt limitler) {lean="none: this library has not stated it yet"}
1. $\varinjlim G_i$'nin her elemanı, bir $i$ ve bir $a \in G_i$ için $g_i(a)$'dır ve ancak ve ancak bir $j \ge i$ için $f_{ij}(a) = 0$ ise $g_i(a) = 0$'dır.
2. $f_{ij}$'lerle değişmeli dönüşümlerle, $A_i \to B_i \to C_i$ tam dizilerinin bir direkt limiti tamdır. İzomorfizmaların bir direkt limiti bir izomorfizmadır.
3. $u \colon J \to I$, yönlendirilmiş kümelerin, sırayı koruyan ve görüntüsü kofinal olan bir dönüşümü olsun: her $i$ bir $u(j)$'nin altındadır. O zaman indüklenen $\varinjlim_J G_{u(j)} \to \varinjlim_I G_i$ dönüşümü bir izomorfizmadır.
4. $X$, $U_1 \subseteq U_2 \subseteq \cdots$ açık kümelerinin birleşimi olsun. O zaman $\varinjlim H_k(U_m; R) \to H_k(X; R)$ bir izomorfizmadır.
:::

::: proof
1. Toplamın bir elemanı sonlu sayıda indis içerir. Bunların hepsinin üzerinde bir $j$ alın. Her $a \in G_i$'nin sınıfı $f_{ij}(a)$'nınkiyle aynıdır, dolayısıyla elemanın sınıfı $G_j$'nin bir elemanının sınıfıdır. Şimdi $g_i(a) = 0$ olsun. O zaman $a$, $b - f_{kl}(b)$ elemanlarının sonlu bir toplamıdır. $i$'nin ve bu toplamdaki bütün indislerin üzerinde bir $j$ alın ve iki tarafa $\sum_m f_{mj}$ dönüşümünü uygulayın. Her $b - f_{kl}(b)$, $f_{kj}(b) - f_{lj} f_{kl}(b) = 0$'a gider, dolayısıyla $f_{ij}(a) = 0$'dır.
2. $g_i(b)$, $0$'a gitsin. Madde 1 gereğince $b$'nin $C_i$'deki görüntüsü bir $C_j$'de $0$'a gider. Demek ki $f_{ij}(b)$, $C_j$'de $0$'a gider ve $A_j$'den gelir. İkinci ifade aynı biçimde madde 1'den çıkar.
3. Her $a \in G_i$'nin sınıfı $f_{i, u(j)}(a)$'nınkidir, dolayısıyla dönüşüm örtendir. $a \in G_{u(j)}$, $0$'a gidiyorsa bir $i$ için $f_{u(j), i}(a) = 0$'dır. $u(j') \ge i$ olan bir $j' \ge j$ alın. O zaman $a$, $G_{u(j')}$'de $0$'a gider.
4. $X$'in bir zinciri de, sınırı verilmiş bir zincir de sonlu sayıda simpleks kullanır. Bunların görüntüleri kompakttır, dolayısıyla, $U_m$'ler arttığından, bir $U_m$'nin içindedir. Demek ki madde 1 gereğince dönüşüm örten ve birebirdir.
:::

## Kompakt destekli kohomoloji

$M$ bir $n$-manifold olsun. İçermeyle sıralanan kompakt alt kümeleri yönlendirilmiş bir küme oluşturur, çünkü iki kompakt kümenin birleşimi kompakttır. $K \subseteq L$ için $(M, M \setminus L) \to (M, M \setminus K)$ içerme dönüşümü $H^k(M \mid K; R) \to H^k(M \mid L; R)$ kısıtlamalarını verir.

::: definition def:pdual-compact-supports (Kompakt destekli kohomoloji) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$M$'nin **kompakt destekli kohomoloji**si (cohomology with compact supports) şudur:
$$ H^k_c(M; R) = \varinjlim_K H^k(M \mid K; R) , $$
yani $K \subseteq M$ kompakt kümeleri üzerinden alınan direkt limittir.
:::

$M$ kompakt ise en büyük kompakt küme $M$'dir ve @lem:pdual-direct-limit lemmasının 3. maddesi gereğince $H^k_c(M; R) = H^k(M; R)$'dir. $M = \mathbb{R}^n$ için $0$ merkezli $\bar{D}_r$ kapalı yuvarları kofinaldir. @lem:pdual-convex gereğince $H_\bullet(\mathbb{R}^n \mid \bar{D}_r)$, $n$ derecesinde $\mathbb{Z}$, öteki derecelerde $0$'dır ve @thm:coh-uct gereğince aynısı, $\mathbb{Z}$ yerine $R$ ile, $H^\bullet(\mathbb{R}^n \mid \bar{D}_r; R)$ için de geçerlidir. Kısıtlamalar izomorfizmadır, dolayısıyla
$$ H^n_c(\mathbb{R}^n; R) \cong R , \qquad H^k_c(\mathbb{R}^n; R) = 0 \quad (k \ne n) . $$ {#eq:pdual-hc-rn}
Demek ki $H^\bullet_c$ bir homotopi değişmezi değildir: $\mathbb{R}^n$ ile bir nokta farklıdır.

$U \subseteq V$ açık kümeleri ve kompakt bir $K \subseteq U$ için eksizyon $H^k(V \mid K; R) \cong H^k(U \mid K; R)$ verir. Bu izomorfizmanın tersi, ardından $g_K$ ile, bir $H^k_c(U; R) \to H^k_c(V; R)$ genişleme dönüşümü indükler. $V$, $U_1 \subseteq U_2 \subseteq \cdots$ açık kümelerinin birleşimi ise bu dönüşümler bir $\varinjlim H^k_c(U_m; R) \cong H^k_c(V; R)$ izomorfizması verir. Gerçekten, her kompakt $K \subseteq V$ bir $U_m$'nin içindedir ve @lem:pdual-direct-limit lemmasının 1. maddesi 4. maddedeki gibi uygulanır.

## Dualite dönüşümü

$M$, Kısım 11.3'teki $\mu_K \in H_n(M \mid K; R)$ sınıflarıyla, $R$-yönlendirilmiş olsun. @eq:pdual-cap-relative gereğince $a \mapsto a \frown \mu_K$, $H^k(M \mid K; R)$'yi $H_{n-k}(M; R)$'ye gönderir. $K \subseteq L$ için $a'$, $a$'nın $L$'ye kısıtlaması olsun. $\mu_L$ sınıfının kısıtlaması $\mu_K$'dir, dolayısıyla $(M, M \setminus L) \to (M, M \setminus K)$ birim dönüşümü için doğallık (@prop:pdual-cap-cup) gereğince $a' \frown \mu_L = a \frown \mu_K$'dir.

::: definition def:pdual-duality-map (Dualite dönüşümü) {lean="none: the definition uses cohomology with compact supports, which Mathlib does not have"}
$R$-yönlendirilmiş bir $M$ $n$-manifoldunun **Poincaré dualite dönüşümü** (Poincaré duality map) şu homomorfizmadır:
$$ D_M \colon H^k_c(M; R) \to H_{n-k}(M; R) , \qquad D_M(g_K(a)) = a \frown \mu_K . $$ {#eq:pdual-duality-map}
:::

Kısıtlanmış yönlendirmesiyle açık bir $U \subseteq M$ için, $U$'nun $\mu_K$ sınıfı eksizyon altında $M$'nin $\mu_K$ sınıfına gider. Demek ki doğallık, $D_M$'nin genişleme dönüşümüyle bileşkesinin, $D_U$ ve ardından içerme dönüşümü olduğunu gösterir.

::: theorem thm:pdual-duality (Poincaré dualitesi) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
$M$, $R$-yönlendirilmiş bir $n$-manifold olsun. O zaman $D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$ her $k$ için bir izomorfizmadır.
:::

İspat $M$'yi dışbükey parçalardan kurar. Dört adımı vardır.

1. $\mathbb{R}^n$'nin *dışbükey açık kümeleri*, doğrudan bir hesapla.
2. Dışbükey açık kümelerin *sonlu birleşimleri*, @lem:pdual-mv ile tümevarımla.
3. *$\mathbb{R}^n$'nin açık kümeleri*, sonlu birleşimlerin direkt limitleri olarak.
4. *Bütün manifoldlar*, harita tanım kümelerinin birleşimleri olarak, yine @lem:pdual-mv ve direkt limitlerle.

Bir sonraki alt kısım @lem:pdual-mv lemmasını ispatlar, ondan sonraki alt kısım dört adımı gerçekleştirir.

## Mayer-Vietoris adımı

::: lemma lem:pdual-mv (Dualite ve Mayer-Vietoris) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
$U$ ve $V$ açık olmak üzere $M = U \cup V$ olsun. Şu tam dizi vardır:
$$ \cdots \to H^k_c(U \cap V) \to H^k_c(U) \oplus H^k_c(V) \to H^k_c(M) \to H^{k+1}_c(U \cap V) \to \cdots , $$ {#eq:pdual-hc-mv}
burada katsayılar $R$'dedir. $D_{U \cap V}$, $(D_U, - D_V)$ ve $D_M$ dönüşümleri onu, $n - k$ derecelerinde, @thm:exc-mayer-vietoris teoremindeki Mayer-Vietoris dizisine gönderir ve kareler işaret farkıyla değişmelidir. Demek ki $D_U$, $D_V$ ve $D_{U \cap V}$ bütün derecelerde izomorfizma ise $D_M$ de öyledir.
:::

::: proof
1. *Kompakt kümeleri ayırma.* Kompakt bir $C \subseteq M$'nin her noktasının, $U$'nun içinde ya da $V$'nin içinde kompakt bir komşuluğu vardır ve bunların sonlu sayıda tanesi $C$'yi örter. $K$, $C$'nin, $U$'nun içindeki komşulukların birleşimiyle kesişimi olsun; $L$, $V$ için aynısı olsun. O zaman $K \subseteq U$ ve $L \subseteq V$ kompakt olmak üzere $C = K \cup L$'dir. Demek ki $K \subseteq U$ ve $L \subseteq V$ kompakt kümelerinin $(K, L)$ ikilileri üzerinde, $K \cup L$ kümeleri $M$'de, $K \cap L$ kümeleri $U \cap V$'de kofinaldir.
2. *Bir ikili.* @lem:pdual-relative-mv lemmasının kohomoloji dizisini $M$'deki $K$ ve $L$ için alın ve eksizyonla $H^k(M \mid K \cap L)$, $H^k(M \mid K)$ ve $H^k(M \mid L)$'nin yerine $H^k(U \cap V \mid K \cap L)$, $H^k(U \mid K)$ ve $H^k(V \mid L)$'yi koyun. Onu homoloji dizisine, $\mu_{K \cap L}$ ile, $(\mu_K, - \mu_L)$ ile ve $\mu_{K \cup L}$ ile kap çarpımlarıyla gönderin (@fig:pdual-mv-induction). İlk iki kare doğallık gereğince değişmelidir, çünkü her $\mu$ sınıfı daha küçük olanlara kısıtlanır. Adım 3, üçüncü karenin $(-1)^{k+1}$ işareti farkıyla değişmeli olduğunu gösterir.
3. *Bağlantı dönüşümleri.* $\varphi$, $M \setminus (K \cup L)$'deki zincirler üzerinde $0$ olan bir $k$-koçevrim olsun. $\varphi_K$, $K$ ile kesişen simpleksler üzerinde $\varphi$ ile aynı, ötekiler üzerinde $0$ olsun ve $\varphi_L = \varphi_K - \varphi$ olsun. O zaman $\varphi_L$, $M \setminus L$'deki zincirler üzerinde $0$'dır ve $\delta \varphi_K = \delta \varphi_L$, $M \setminus K$'deki ve $M \setminus L$'deki zincirler üzerinde $0$'dır. Demek ki $\delta [\varphi] = [\delta \varphi_K]$'dir. $\mu_{K \cup L}$'yi, $z_1$ $U \setminus L$'de, $z_2$ $U \cap V$'de ve $z_3$ $V \setminus K$'de olmak üzere $z = z_1 + z_2 + z_3$ ile temsil etmek için altbölüntü alın (@prop:exc-small-chains). Bu üç açık küme $M$'yi örter. O zaman
$$ \varphi \frown z = x - y , \qquad x = \varphi_K \frown (z_1 + z_2) , \quad y = \varphi_L \frown (z_2 + z_3) , $$
çünkü $\varphi_K \frown z_3 = 0$ ve $\varphi_L \frown z_1 = 0$'dır. Burada $x$, $U$'da ve $y$, $V$'de bir zincirdir, dolayısıyla $\partial [\varphi \frown z] = [\partial x]$'tir. $\partial(z_1 + z_2) = \partial z - \partial z_3$ zinciri $M \setminus K$'dedir ve $\delta \varphi_K \frown z_1 = 0$'dır, dolayısıyla @eq:pdual-cap-boundary şunu verir:
$$ \partial x = (-1)^{k+1} \, \delta \varphi_K \frown z_2 . $$
$z_2$ zinciri $U \cap V$'dedir, sınırı $K \cap L$'nin dışındadır ve $z - z_2$, $M \setminus (K \cap L)$'dedir. Demek ki $z_2$, $H_n(U \cap V \mid K \cap L)$'de $\mu_{K \cap L}$'yi temsil eder ve $\partial D [\varphi] = (-1)^{k+1} D \delta [\varphi]$'dir.
4. *Limitler.* $(K, L)$ büyürken 2. adımın dizileri ve kap çarpımları uyumludur. @lem:pdual-direct-limit lemmasının 2. ve 3. maddeleri ve adım 1 gereğince bunların limiti, homoloji dizisine gönderilen @eq:pdual-hc-mv tam dizisidir. Kareleri değişmeli yapmak için uygun derecelerde $D$'nin işaretini değiştirin ve beş lemmasını (@prop:exc-five-lemma) uygulayın.
:::

::: figure fig:pdual-mv-induction {fig=g5-pdual-mv-induction width=0.85}
Mayer-Vietoris adımı. Manifold, $K \subseteq U$ ve $L \subseteq V$ kompakt kümeleriyle, $U$ ve $V$ açık kümelerinin birleşimidir. $K \cup L$ üzerindeki temel sınıf $U \setminus L$'de, $U \cap V$'de ve $V \setminus K$'de olan parçalara ayrılır. Ortadaki parça $K \cap L$ üzerindeki sınıftır.
:::

## İspat

::: proof (@thm:pdual-duality ispatı)
$M$'nin yönlendirmesini sabitleyin ve her açık alt kümeye kısıtlanmış yönlendirmeyi verin.

1. *Dışbükey açık kümeler.* $U \subseteq \mathbb{R}^n$ açık ve dışbükey olsun. Kompakt bir $K \subseteq U$'nun dışbükey örtüsü kompakttır ve $U$'nun içindedir, dolayısıyla kompakt ve dışbükey $C$ kümeleri kofinaldir. @eq:pdual-hc-rn için olduğu gibi, $k \ne n$ için $H^k(U \mid C; R)$ grubu $0$'dır ve tam sayı katsayılı $g$ üreteci üzerindeki değerlendirme gereğince $H^n(U \mid C; R) \cong R$'dir. $U$ büzülebilir olduğundan $H_{n-k}(U; R)$, genişletme dönüşümü gereğince, $k \ne n$ için $0$ ve $k = n$ için $R$'dir. $\mu_C$ sınıfı, $R$'nin tersinir bir $u$ elemanı için $u \, g$'dir. $\varphi(g) = 1$ ise @eq:pdual-cap-top gereğince $\varepsilon(\varphi \frown \mu_C) = u$'dur. Demek ki $D_U$ bir üreteci bir üretece gönderir.
2. *Sonlu birleşimler.* Her $U_i$, $\mathbb{R}^n$'de açık ve dışbükey olmak üzere $U = U_1 \cup \cdots \cup U_m$ olsun. $m$ üzerinde tümevarımı ve $U_1 \cup \cdots \cup U_{m-1}$ ile $U_m$ için @lem:pdual-mv lemmasını kullanın. Bunların kesişimi, $m - 1$ dışbükey açık $U_i \cap U_m$ kümesinin birleşimidir (@fig:pdual-convex-union).
3. *$\mathbb{R}^n$'nin açık kümeleri.* Açık bir $U \subseteq \mathbb{R}^n$, $U$'daki, merkezleri ve yarıçapları rasyonel olan sayılabilir sayıda $B_1, B_2, \ldots$ açık yuvarının birleşimidir. $W_m = B_1 \cup \cdots \cup B_m$ olsun. O zaman $D_{W_m}$, adım 2 gereğince bir izomorfizmadır. $U$'nun $H^k_c$ ve $H_{n-k}$'sinin ikisi de $W_m$'ler üzerinden alınan direkt limitlerdir ve $D$ dönüşümleri limit dönüşümleriyle değişmelidir. Demek ki @lem:pdual-direct-limit lemmasının 2. maddesi gereğince $D_U$ bir izomorfizmadır.
4. *Bütün manifoldlar.* @def:ury-manifold gereğince $M$'nin sayılabilir bir tabanı vardır. Harita tanım kümelerinin içinde olan taban kümeleri $M$'yi örter, dolayısıyla $M$, sayılabilir sayıda $U_1, U_2, \ldots$ harita tanım kümesinin birleşimidir. $U_i$'nin her açık alt kümesi $\mathbb{R}^n$'nin bir açık kümesine homeomorftur, dolayısıyla adım 3 ona uygulanır. $W_m = U_1 \cup \cdots \cup U_m$ olsun. Tümevarım ve $W_{m-1}$, $U_m$ ve $W_{m-1} \cap U_m$ ile @lem:pdual-mv gereğince her $D_{W_m}$ bir izomorfizmadır. Adım 3'teki gibi, $m$ üzerinden limit ispatı tamamlar.
:::

::: figure fig:pdual-convex-union {fig=g5-pdual-convex-union width=0.75}
İspatın 2. adımı. Düzlemde üç dışbükey $U_1$, $U_2$, $U_3$ açık kümesi. $U_1 \cup U_2$ ile $U_3$'ün kesişimi, $U_1 \cap U_3$ ve $U_2 \cap U_3$ dışbükey kümelerinin birleşimidir, dolayısıyla tümevarım ona uygulanır.
:::

## Kapalı manifoldlar

::: theorem thm:pdual-closed (Kapalı manifoldlar için Poincaré dualitesi) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$M$, temel sınıfı $[M]$ olan kapalı ve $R$-yönlendirilmiş bir $n$-manifold olsun. O zaman
$$ D \colon H^k(M; R) \to H_{n-k}(M; R) , \qquad D(a) = a \frown [M] , $$ {#eq:pdual-closed}
her $k$ için bir izomorfizmadır. $R = \mathbb{Z}/2$ ile bu, her kapalı manifold için geçerlidir.
:::

::: proof
En büyük kompakt küme $M$'dir, dolayısıyla $H^k_c(M; R) = H^k(M; R)$ ve $\mu_M = [M]$'dir. @thm:pdual-duality teoremini uygulayın. Son ifade @prop:pdual-z2-orientable önermesinden çıkar.
:::

Bu, Poincaré'nin 1895'te ifade ettiği teoremdir. Kısım 11.4'ün hesapladığı gibi, simit üzerinde $D$, $\alpha$'yı $[b]$'ye, $\beta$'yı $- [a]$'ya ve $2$ dereceli sınıfı bir noktaya gönderir. Kompakt olmayan durum daha fazlasını verir. $M$ bağlantılı ve yönlendirilmiş ise ve kompakt değilse her kompakt $K$, $M$'nin bir noktasını içermez, dolayısıyla $H^0(M \mid K) = 0$'dır. O zaman @thm:pdual-duality gereğince $H_n(M) \cong H^0_c(M) = 0$'dır. @exr:pdual-noncompact, $H_n(M) = 0$'ı yönlendirme olmadan ispatlar.

::: check chk:pdual-duality
1. Bütün $k$'ler için $H^k_c(\mathbb{R}; \mathbb{Z})$'yi bulun ve $M = \mathbb{R}$ için @thm:pdual-duality teoremini kontrol edin.
2. $M$, $H_1(M) \cong \mathbb{Z}$ olan kapalı ve yönlendirilebilir bir $3$-manifold olsun. $H^2(M)$ ve $H_2(M)$'yi bulun.
3. $M = \mathbb{R}^n$ ve $k = n$ için $H^k_c(M) = H^k(M)$ neden geçerli değildir?
:::
