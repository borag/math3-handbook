---
title: "G13'ün A7'den, F6'dan ve G7'den hatırlattıkları"
source: content/G13-schemes/00-front/03-g13-recall.md
source_hash: "fac7ca80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap, A7'nin, F6'nın, G7'nin ve kapanışının geri kalanının ispatladıklarını yeniden ispatlamaz. Bu sayfa, ilk dört bölümün hatırlattıklarını, her düşünce grubu için kısa bir paragrafla ve bölümlerin onları ilk kullandığı sırayla listeler. Her paragraf önceki ciltlerin etiketlerini verir, dolayısıyla tanımın ya da teoremin kendisini açabilirsiniz. Bölüm 5'ten itibaren her bölüm, gerektirdiği şeyi gerektirdiği yerde hatırlatır. Birçok bölümde geri gelen şemalar @sec:g13-how-to-use kısmındadır.

## Bölüm 1'den itibaren kullanılanlar

**Demetler.** Bir $X$ uzayı üzerindeki bir ön demet, her $U$ açık kümesi için bir $F(U)$ kümesi ve her kapsama için bir kısıtlama dönüşümü verir (@def:shv-presheaf). Her uyumlu kesit ailesi yalnız bir kesite yapıştığında bir demettir (@def:shv-sheaf). Bu koşul belirli bir diyagramın bir eşitleyici olduğunu söyler (@thm:shv-equalizer). Bölüm 1 halka ve modül demetlerini alır ve koşulu açık kümelerden oluşan bir taban üzerinde test eder.

**Saplar.** $F_x$ sapı, $F(U)$ kümelerinin $x$'i içeren $U$ açık kümeleri üzerinden filtreli kolimitidir ve bir kesitin onun içindeki görüntüsü o kesitin filizidir (@def:shv-stalk). Bir filtreli kolimitin her elemanı bir aşamadan gelir ve iki eleman, daha sonraki bir aşamada eşit olduğunda eşittir (@prop:lim-filtered-set). Bir demetin aynı filizlere sahip iki kesiti eşittir (@prop:shv-germs-equal). Demetlerin bir morfizması, ancak ve ancak her sap üzerinde birebir örten ise bir izomorfizmadır (@thm:shv-stalks-iso).

**Bir ön demetin demeti.** Her $F$ ön demetinin, sapları aynı olan bir $F^{\#}$ demetleştirmesi vardır ve $F$'den bir demete giden her morfizma onun üzerinden yalnız bir biçimde çarpanlanır (@def:shv-sheafification, @thm:shv-sheafification). Sabit demet, bir sabit ön demetten bu yolla elde edilir (@def:shv-constant, @prop:shv-constant). Bir $x$ noktasındaki gökdelen demetinin değeri, $x$'i içeren her açık küme üzerinde aynıdır (@def:shv-skyscraper).

**Demetlerin tam dizileri.** Bir uzay üzerindeki değişmeli grup demetleri bir Abel kategorisi oluşturur ve bunların bir dizisi, ancak ve ancak her sap üzerinde tam ise tamdır (@thm:shv-abelian). Bir demet üzerine örten bir dönüşüm, global kesitler üzerinde örten olmak zorunda değildir (@prop:shv-exponential). Bölüm 1 ve Bölüm 8 iki olguyu da kullanır.

**Direkt ve ters görüntü.** Sürekli bir $f : X \to Y$ dönüşümü için $f_\ast F$ demetinin $V$ üzerindeki kesitleri $F(f^{-1}(V))$'dir ve $f^{-1}G$, $G$'nin görüntünün yakınındaki kesitlerinden kurulur (@def:shv-images). $f^{-1}$ funktörü $f_\ast$'ın sol eşleniğidir (@thm:shv-image-adjunction). Bölüm 1 bunu, bir halka demeti dönüşümünü iki yolla yazmak için kullanır.

## Bölüm 2'den itibaren kullanılanlar

**Bir halkanın spektrumu.** $\operatorname{Spec} A$, $A$'nın asal ideallerinin kümesidir (@def:prsp-spectrum). Kapalı kümeleri, bir $I$ idealini içeren asalların $V(I)$ kümeleridir (@def:prsp-zariski, @prop:prsp-closed-sets). Radikal idealler kapalı kümelere karşılık gelir (@thm:prsp-correspondence). Bir $A \to B$ halka dönüşümü sürekli bir $\operatorname{Spec} B \to \operatorname{Spec} A$ dönüşümü verir (@prop:prsp-functorial). $\operatorname{Spec} A$'nın her açık örtüsünün sonlu bir alt örtüsü vardır (@prop:prsp-quasi-compact). Hem açık hem kapalı olan alt kümeler, $A$'nın idempotentlerine aittir (@prop:prsp-idempotents). $\mathbb{Z}[x]$'in asalları dört türdür: $(0)$, $(p)$, $(f)$ ve $(p, g)$ (@exr:prsp-dim-zx). Burada $p$ bir asal sayıdır, $f$ ilkeldir, indirgenemezdir ve derecesi pozitiftir, $g$ ise moniktir ve $p$ modülünde indirgenemezdir.

**Jenerik noktalar ve bileşenler.** İndirgenemez kapalı kümeler $V(\mathfrak{p})$ kümeleridir ve $\mathfrak{p}$, $V(\mathfrak{p})$'nin biricik jenerik noktasıdır (@def:prsp-generic-point, @thm:prsp-irreducible). Her asal bir minimal asal içerir (@prop:prsp-minimal-exist) ve minimal asallar indirgenemez bileşenlere aittir (@cor:prsp-minimal-components). Bir Noether halkasının spektrumunun sonlu sayıda bileşeni vardır (@prop:prsp-noetherian-space, @thm:prsp-components).

**Yerelleştirme.** $A_f$, $a/f^n$ kesirlerinin halkasıdır (@def:lclz-away) ve $A[x]/(fx - 1)$'e izomorftur (@prop:lclz-away-quotient). Bir $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$, $s \notin \mathfrak{p}$ olan $a/s$ kesirlerinin yerel halkasıdır (@def:lclz-at-prime, @prop:lclz-local). $A$'dan çıkan ve paydaları tersinir elemanlara gönderen bir dönüşüm, kesirlere yalnız bir biçimde genişler (@thm:lclz-universal). $S^{-1}A$'nın asalları, $A$'nın $S$ ile kesişmeyen asallarıdır (@thm:lclz-prime-correspondence). Bölüm 2, $A_f$'yi $D(f)$ üzerindeki fonksiyonlar olarak, $A_{\mathfrak{p}}$'yi ise bir sap olarak okur.

**Yerel sorular.** Yerelleştirme tamlığı korur (@prop:injf-localization-exact). Bölüm modülü almayla ve iki alt modülün toplamı ve kesişimiyle değişmelidir (@prop:lclz-operations). Bir modülün $0$, bir dönüşümün birebir ya da örten, bir dizinin tam olması için, bunun her maksimal idealde geçerli olması yeter (@prop:lclz-exact-local). Bir halka, ancak ve ancak bütün yerel halkaları indirgenmiş ise indirgenmiştir (@prop:lclz-reduced-local).

**Kalan sınıfı cisimleri ve lifler.** Bir asalın kalan sınıfı cismi $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$'dir (@def:lclz-residue-field). Bir $A \to B$ halka dönüşümü için $B$'nin $\mathfrak{p}$ üzerindeki asalları, $B \otimes_A k(\mathfrak{p})$'nin asallarıdır (@thm:lclz-fibre). Bölüm 2 bu cisme $\kappa(x)$ der, Bölüm 4 ise lifi bir şema yapar.

**Az sayıda asalı olan halkalar.** Bir cisim üzerinde sonlu boyutlu bir cebir bir Artin halkasıdır (@prop:nart-finite-algebra) ve bir Artin halkası, yerel Artin halkalarının bir çarpımıdır (@thm:nart-structure). İkişer ikişer aralarında asal idealler için Çin kalan teoremi bir bölüm halkasını bir çarpım olarak yazar (@thm:rcrt-crt). Bölüm 2 bunlarla sonlu halkaların spektrumlarını bulur.

**Denklikler ve eşlenik funktörler.** Bir funktör, ancak ve ancak tam sadık ise ve her nesne onun görüntüsündeki bir nesneye izomorfsa bir kategori denkliğidir (@thm:eqv-criterion). İzomorfizmaları, monomorfizmaları ve ilk ve son nesneleri korur (@prop:eqv-preserves). Bir dual denklik okları ters çevirir (@def:eqv-dual). Bir funktörün iki sol eşleniği, birimlere uyan yalnız bir biçimde izomorftur (@def:adj-adjunction, @thm:adj-unique). Abel kategorileri arasındaki toplamsal funktörler için bir sol eşlenik sağdan tam, bir sağ eşlenik soldan tamdır (@prop:abc-adjoint-exact). Bölüm 2, halkalar ile afin şemaların dual denk olduğunu ispatlar.

**Bir afin varyetenin sözlüğü.** Cebirsel kapalı bir cisim üzerinde, bir $X$ afin varyetesinin noktaları $k[X]$'in maksimal idealleridir (@thm:avar-dictionary). Demek ki $X$, $\operatorname{Spec} k[X]$'in kapalı noktalarının uzayıdır (@prop:avar-closed-points). $X \to Y$ polinom dönüşümleri, $k$-cebirlerinin $k[Y] \to k[X]$ homomorfizmalarına karşılık gelir (@thm:avar-pullback). Kuazi projektif bir $X$ varyetesi için $k[X]$'in yerini $X$ üzerindeki regüler fonksiyonların halkası alır (@prop:mrat-to-affine). Bölüm 2 bunu, herhangi bir yerel halkalı uzaydan bir afin şemaya giden dönüşümler için ispatlar.

## Bölüm 3'ten itibaren kullanılanlar

**Bir cisim üzerinde projektif uzay.** $\mathbb{P}^n$'nin noktaları, $k^{n + 1}$'in orijinden geçen doğrularıdır (@def:pvar-space) ve $\mathbb{P}^n$, $n + 1$ standart afin parçayla örtülür (@def:pvar-piece). $q$ elemanlı bir cisim üzerinde $1 + q + \dots + q^n$ noktası vardır (@prop:pvar-count-space). Bölüm 3 aynı parçaları herhangi bir halka üzerinde yapıştırır.

**Yapıştırılmış uzaylar olarak varyeteler.** Fonksiyonlu bir uzayın her açık küme üzerinde, $k$'ye giden fonksiyonlardan oluşan bir halkası vardır (@def:vspc-space). Afin varyeteler ön varyetelere yapıştırılır (@def:vspc-prevariety, @thm:vspc-gluing). Bir varyete, köşegeni kapalı olan bir ön varyetedir (@def:vspc-variety). Bölüm 3 bir varyeteyi bir şemaya dönüştürür, Bölüm 6 ise köşegen üzerindeki koşulu yeniden ele alır.

**Sonlu tipli cebirlerin kapalı noktaları.** $k$ üzerinde bir cebir olarak sonlu sayıda elemanla üretilen bir cisim, $k$'nin sonlu bir genişlemesidir (@thm:nlst-zariski). Demek ki $k$ üzerindeki bir afin cebirin her maksimal idealinin kalan sınıfı cismi $k$ üzerinde sonludur (@prop:nlst-residue-fields). Böyle bir cebirde ve $\mathbb{Z}$ üzerinde sonlu tipli bir cebirde her asal, maksimal ideallerin bir kesişimidir (@prop:nlst-jacobson). İkinci durumda maksimal ideallerin kalan sınıfı cisimleri sonludur (@prop:nlst-z-residue).

## Bölüm 4'ten itibaren kullanılanlar

**Geri çekmeler.** $X \to Z$ ve $Y \to Z$'nin bir geri çekmesi, ikisinin de üzerinde olan ve böyle her başka nesnenin üzerinden yalnız bir biçimde çarpanlandığı bir $P$ nesnesidir (@def:lim-pullback). Yan yana iki geri çekme karesi bir geri çekme dikdörtgeni oluşturur (@prop:lim-pasting). $Z$ bir son nesne, yani her nesneden yalnız bir morfizma alan bir nesne olduğunda (@def:lim-terminal), geri çekme çarpımdır. Şemaların bir lif çarpımı, şemalar kategorisinde bir geri çekmedir.

**Cebirlerin tensör çarpımları.** İki $R$-cebirinin tensör çarpımı bir $R$-cebiridir. Değişmeli $A$, $B$ ve $C$ için, $R$-cebirlerinin $A \to C$ ve $B \to C$ dönüşümleri yalnız bir $A \otimes_R B \to C$ dönüşümünden gelir (@thm:tnsm-algebra). $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ halkası $\mathbb{C} \times \mathbb{C}$'dir (@prop:tnsm-cc), dolayısıyla iki noktanın bir çarpımının iki noktası olabilir. $M \otimes_R -$ funktörü sağdan tamdır (@thm:tnsm-right-exact).

**Temsil edilebilir funktörler.** Bir funktör, bir $A$ nesnesi için $\operatorname{Hom}(-, A)$'ya ya da $\operatorname{Hom}(A, -)$'ye izomorf olduğunda temsil edilebilirdir (@def:yon-representable). Yoneda lemması gereğince $\operatorname{Hom}(-, X)$'ten $F$'ye giden doğal dönüşümler $F(X)$'in elemanlarıdır (@thm:yon-lemma). Demek ki bir nesne, ona giden bütün dönüşümler bilindiğinde bilinir (@cor:yon-iso). Bir temsil, bir evrensel elemanla aynı şeydir (@def:yon-universal-element, @prop:yon-universal). Bölüm 4 bunu bir lif çarpımına giden dönüşümler için kullanır, Bölüm 12 ise bunun üzerine bir teori kurar.

**Projektif uzayların çarpımları.** Segre gömmesi $\mathbb{P}^n \times \mathbb{P}^m$'yi bir projektif varyete yapar (@prop:mrat-segre). Bölüm 7 bunu herhangi bir taban üzerinde ispatlar.
