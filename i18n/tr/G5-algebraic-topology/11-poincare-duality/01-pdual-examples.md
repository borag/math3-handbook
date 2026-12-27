---
title: "Dual hücreler"
source: content/G5-algebraic-topology/11-poincare-duality/01-pdual-examples.md
source_hash: "074f8a28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, üçgenlenmiş yüzeyler için dualiteyi Poincaré'nin dual hücreleriyle ispatlar. İspat kısadır ve Bölüm 9'daki devrik sınır matrislerinin neden ortaya çıktığını gösterir. Daha yüksek boyutlardaki boşluğu, sonraki kısımların tekil yöntemlerine götürür.

## Bir yüzeyin dual hücreleri

$\mathcal{K}$, çokyüzlüsü kapalı bir $M$ yüzeyi olan sonlu bir simpleksel kompleks (@def:shom-simplicial-complex) olsun. Her ayrıtın tam olarak iki üçgende bulunduğunu ve her $v$ köşesindeki üçgenlerin, iki komşunun $v$'de bir ayrıtı paylaştığı tek bir çevrim oluşturduğunu varsayıyoruz. Bölüm 5 ve 6'daki bütün üçgenlemelerin bu iki özelliği vardır. Bir $s$ simpleksinin ağırlık merkezi için $b(s)$ yazın. $\mathcal{K}$'nin barisentrik altbölüntüsünün (@def:exc-subdivision) simpleksleri, $s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_m$ olmak üzere $[b(s_0), \ldots, b(s_m)]$'dir.

::: definition def:pdual-dual-cells (Dual hücreler) {lean="none: the definition uses the barycentric subdivision of a simplicial complex, which Mathlib does not have"}
$\mathcal{K}$'nin bir $s$ simpleksinin $s^\vee$ dual hücresi, barisentrik altbölüntünün, $s_0 = s$ olan $[b(s_0), \ldots, b(s_m)]$ simplekslerinin birleşimidir. $s^\vee$ hücreleri $M$'nin **dual hücre ayrışımı**nı (dual cell decomposition) oluşturur.
:::

Bir yüzey üzerinde üç durum vardır.

- Bir $t$ üçgeninin dual hücresi $b(t)$ noktasıdır.
- Bir $e$ ayrıtının dual hücresi, $t$ ve $t'$ $e$'deki iki üçgen olmak üzere, $b(t)$'den $b(e)$ üzerinden $b(t')$'ye giden yoldur. $e$'yi bir kez, orta noktasında keser.
- Bir $v$ köşesinin dual hücresi, $v \in e \subset t$ olan küçük $[b(v), b(e), b(t)]$ üçgenlerinin birleşimidir. Bu, $v$'nin çevresinde, $v$'deki her üçgen için bir $b(t)$ köşesi ve $v$'deki her ayrıt için bir kenarı olan bir çokgendir.

Demek ki $d$ ayrıtı olan bir köşe, $d$ kenarlı bir çokgen verir. @fig:pdual-opening içindeki simit üzerinde her köşenin $6$ ayrıtı vardır ve köşelerin dual hücreleri altıgendir.

::: proposition prop:pdual-dual-surface (Üçgenlenmiş bir yüzey için dualite) {lean="none: the statement uses dual cells, which this library has not defined yet"}
$\mathcal{K}$, yukarıdaki gibi, kapalı bir $M$ yüzeyini $V$ köşe, $E$ ayrıt ve $F$ üçgenle üçgenlesin.

1. Dual hücreler, $M$ üzerinde $0$ boyutlu $F$, $1$ boyutlu $E$ ve $2$ boyutlu $V$ hücresi olan bir CW yapısının hücreleridir.
2. $\mathbb{Z}/2$ katsayılarıyla, dual yapının hücresel zincir kompleksi, $\mathcal{K}$'nin dereceleri ters çevrilmiş simpleksel kozincir kompleksidir: $s^\vee \mapsto s^*$, $C_{2-k}$'yi $C^k$ üzerine ve sınırı kosınır üzerine gönderir.
3. Üçgenlerin, her ayrıttaki iki üçgen o ayrıt üzerinde ters yönlendirmeler indükleyecek biçimde yönlendirilebildiğini varsayın. O zaman aynısı $\mathbb{Z}$ üzerinde şu matrislerle geçerlidir:
$$ \partial^\vee_1 = \partial_2^T , \qquad \partial^\vee_2 = - \partial_1^T . $$ {#eq:pdual-dual-matrices}

Demek ki böyle her $M$ için $H_{2-k}(M; \mathbb{Z}/2) \cong H^k(M; \mathbb{Z}/2)$'dir ve 3. durumda $H_{2-k}(M) \cong H^k(M)$'dir.
:::

::: proof
1. $s^\vee$'nin içi, $s^\vee$'den $s$'yi içeren ayrıtların ve üçgenlerin hücreleri çıkarılınca kalan kümedir. Bu bir nokta, açık bir yay ya da açık bir disktir. Her $[b(s_0), \ldots, b(s_m)]$ simpleksi $s_0^\vee$'dedir ve iç noktaları yalnızca $s_0^\vee$'nin içine aittir. Demek ki dual hücrelerin içleri $M$'nin bir parçalanışını oluşturur. $e^\vee$'nin sınırı $\{ b(t), b(t') \}$'dür, $v^\vee$'nin sınırı ise $v$'deki $e$ ayrıtları için $e^\vee$ hücrelerinin birleşimidir. Demek ki dual hücreler bir CW yapısı oluşturur.
2. $e^\vee$ hücresi, $e$'deki iki üçgenin $b(t)$ ve $b(t')$ noktalarında biter. $v^\vee$ çokgeni, $v \in e$ olan her $e^\vee$ kenarı boyunca bir kez gider. Demek ki hücresel sınırın $(t^\vee, e^\vee)$'deki elemanı ancak ve ancak $e \subset t$ ise, $(e^\vee, v^\vee)$'deki elemanı ancak ve ancak $v \in e$ ise $\pm 1$'dir (@def:cell-degree). $2$ modülünde bunlar $\partial_2^T$ ve $\partial_1^T$'nin elemanlarıdır; bu matrisler de @eq:coh-coboundary ve @alg:coh-coboundary gereğince kosınırların matrisleridir.
3. $e^\vee$'yi, $e$'ye $-1$ işaretini veren üçgenden $+1$ işaretini veren üçgene doğru yönlendirin. O zaman $\partial e^\vee = \sum_t [\partial t : e] \, t^\vee$'dir, dolayısıyla $\partial^\vee_1 = \partial_2^T$'dir. Her $v^\vee$ çokgenini $v$'deki üçgenlerin yönünde yönlendirin. $v$'yi başlangıç noktasında, $v$'deki üçgenleri saat yönünün tersine ve bir $e$ ayrıtını pozitif gerçek eksenin bir $a$ noktasından $v$'ye çizin. $e$'ye $+1$ işaretini veren üçgen $e$ boyunca $a$'dan $v$'ye gider, dolayısıyla eksenin altındadır. O zaman $e^\vee$ ekseni aşağı doğru keser; bu, $v$'nin çevresinde saat yönüdür. Demek ki $e^\vee$, $\partial v^\vee$'ye $- [\partial e : v]$ işaretiyle girer ve $\partial^\vee_2 = - \partial_1^T$'dir. O zaman $v^\vee \mapsto - v^*$, $e^\vee \mapsto e^*$ ve $t^\vee \mapsto t^*$ dönüşümleri zincir komplekslerinin bir izomorfizmasını oluşturur.

@thm:cell-cellular-singular gereğince iki CW yapısı da $H_\bullet(M)$'yi, @prop:coh-cellular gereğince simpleksel kozincirler $H^\bullet(M)$'yi hesaplar. Bu, son ifadeyi verir.
:::

Madde 3'ün koşulu, bir işaret seçimi için $\sum_t t$'nin bir çevrim olduğunu söyler. Kısım 11.3, bunun $M$'nin bir yönlendirmesi olduğunu ve çevrimin temel sınıf olduğunu gösterir. Evrensel katsayı teoremiyle, @eq:coh-uct-z biçiminde, $H^k(M) \cong \mathbb{Z}^{b_k} \oplus T_{k-1}$'dir. Demek ki, $T_0 = 0$ olduğundan, madde 3 $b_0 = b_2$ ve serbest bir $H_1(M)$ grubu verir.

## Bilgisayarla dual hücreler

Go paketi `duality`, bir üçgenler listesinin dual kompleksini kurar.

::: algorithm alg:pdual-dual-complex (Bir yüzeyin dual kompleksi)
1. girdi: $0, \ldots, V - 1$ diye numaralanmış köşelerin üçlüleri olarak $\mathcal{K}$'nin üçgenleri
2. ayrıtları listeleyin ve her ayrıtın tam olarak iki üçgende bulunduğunu ve her köşedeki üçgenlerin tek bir çevrim oluşturduğunu kontrol edin
3. bir üçgeni yönlendirin ve yönlendirmeyi, ortak ayrıt ters işaretler alacak biçimde her komşuya geçirin; bu bir çelişkiyle karşılaşırsa $2$ modülünde çalışın
4. her $e$ ayrıtına, $-1$ işaretli üçgeninden $+1$ işaretli üçgenine giden dual ayrıtı verin; böylece $\partial^\vee_1 = \partial_2^T$ olur
5. her $v$ köşesi için, $v^\vee$'nin kenarlarını sırayla elde etmek üzere üçgenlerinin çevrimini dolaşın; böylece $\partial^\vee_2 = - \partial_1^T$ olur
6. $\partial^\vee_1 \partial^\vee_2 = 0$ olduğunu kontrol edin ve dual kompleksin homolojisini Smith normal biçimiyle hesaplayın (@thm:shom-snf-homology)
7. hücre sayılarını, iki matrisi ve çokgenleri döndürün
:::

@fig:pdual-opening içindeki simit için program $14$, $21$ ve $7$ dual hücre, $7$ altıgen ve $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ homolojisini bulur. Böyle iki simidin, $11$ köşesi, $39$ ayrıtı ve $26$ üçgeni olan bağlantılı toplamı olan, cinsi $2$ olan yüzey için $26$, $39$ ve $11$ hücre ve $\mathbb{Z}, \mathbb{Z}^4, \mathbb{Z}$ homolojisini bulur. $6$ köşeli $\mathbb{R}P^2$ için 3. adım bir çelişkiyle karşılaşır. $2$ modülünde dualin $10$ köşesi, $15$ ayrıtı ve $6$ beşgeni vardır ve $H_1 \cong \mathbb{Z}/2$'dir.

## Betti sayılarının simetrisi

@prop:pdual-dual-surface önermesinin 3. maddesi, simit ve $M_g$ yüzeyleri için $b_k = b_{2-k}$ verir. Aynı simetri, @fig:pdual-betti içindeki gibi, başka kapalı ve yönlendirilebilir manifoldlar için de geçerlidir. $\mathbb{R}P^3$ gerçek projektif uzayı için @prop:cell-rpn gereğince $H_\bullet = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$'dir, dolayısıyla Betti sayıları $1, 0, 0, 1$'dir. $\mathbb{C}P^2$ uzayınınkiler @prop:cell-cpn gereğince $1, 0, 1, 0, 1$'dir.

::: figure fig:pdual-betti {fig=g5-pdual-betti width=0.85}
Bazı kapalı manifoldların $b_0, \ldots, b_n$ Betti sayıları, çubuklar olarak. $S^2$, simit, $M_2$, $\mathbb{R}P^3$ ve $\mathbb{C}P^2$ için baştan ve sondan aynı okunurlar. $\mathbb{R}P^2$ için $1, 0, 0$ tam sayı katsayılı Betti sayıları simetrik değildir, ama $\mathbb{Z}/2$ üzerindeki $1, 1, 1$ boyutları simetriktir.
:::

Projektif düzlem için bu geçerli değildir, çünkü üçgenleri madde 3'teki gibi yönlendirilemez. $\mathbb{Z}/2$ üzerinde böyle bir koşul yoktur ve $H_\bullet(\mathbb{R}P^2; \mathbb{Z}/2)$'nin boyutları $1, 1, 1$'dir (@prop:coh-rpn).

## Poincaré'nin düşüncesi ve boşluğu

$n$ boyutunda, bir $k$-simpleksin dual hücresinin boyutu $n - k$'dir. Demek ki dual yapının $C_{n-k}$'si $C^k(\mathcal{K})$'dir ve Poincaré sınır matrislerinin, işaret farkıyla, devrik matrisler olmasını bekliyordu [@poincare1899b]. Bu, $b_k = b_{n-k}$ verir.

Boşluk 1. maddededir. $s$'nin dual hücresi, $s$'nin linkinin, yani $s$'den ayrık olan ve onunla birlikte bir simpleks geren simplekslerin birleşiminin, bir altbölüntüsü üzerindeki bir konidir. Link bir küre iken bu bir hücredir; bir yüzey için link böyledir. Daha yüksek boyutlarda bir simpleksin linkinin homolojisi bir küreninkidir, ama linkin bir küre olması gerekmez ve bazı manifoldların üçgenlemesi yoktur. Sonraki kısımlar üçgenlemelerden kaçınır ve tekil homolojiyle çalışır.

::: check chk:pdual-examples
1. Bir dörtyüzlünün sınırı, $4$ köşesi, $6$ ayrıtı ve $4$ üçgeni olan bir küredir. Dual hücrelerini betimleyin ve yüzeyini oluşturdukları cismin adını verin.
2. Üçgenlenmiş bir yüzeyin bir köşesi $5$ ayrıtın üzerindedir. Dual hücresinin kaç kenarı vardır ve bu hücre kaç üçgenle kesişir?
3. @prop:pdual-dual-surface önermesinin 2. maddesi neden üçgenlerin bir yönlendirmesini gerektirmez?
:::
