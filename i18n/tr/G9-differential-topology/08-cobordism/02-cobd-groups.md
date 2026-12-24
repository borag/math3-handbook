---
title: Gruplar
source: content/G9-differential-topology/08-cobordism/02-cobd-groups.md
source_hash: "0b40e6e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde kapalı manifold, sınırı olmayan kompakt manifold demektir. Hepsi aynı boyutta olan sonlu sayıda bileşeni olabilir ve boş da olabilir. Boş küme her boyutta bir manifolddur ve tek bir yönlendirmesi vardır.

## Tanım

::: definition def:cobd-cobordism (Kobordizm) {lean="none: Mathlib has only SingularManifold for the objects of a bordism theory, and no cobordism relation"}
$M$ ve $M'$ kapalı $n$-manifoldlar olsun. Bir $\partial W \cong M \sqcup M'$ difeomorfizması ile birlikte verilen kompakt bir $(n+1)$-manifold $W$'ye $M$'den $M'$'ye bir **kobordizm** (cobordism) denir. Böyle bir kobordizm varsa $M$ ve $M'$ *kobordant*tır.

$M$ ve $M'$ yönlendirilmiş olsun. $M$'den $M'$'ye bir *yönlü kobordizm*, yönlendirmeyi koruyan bir $\partial W \cong (-M) \sqcup M'$ difeomorfizması ile birlikte verilen kompakt yönlendirilmiş bir $(n+1)$-manifold $W$'dir; burada $\partial W$ üzerinde [[boundary-orientation|sınır yönlendirmesi]] vardır. $\partial W = M' - M$ yazarız. Böyle bir kobordizm varsa $M$ ve $M'$ *yönlü kobordant*tır.
:::

Bir manifold boş manifolda kobordant ise, yani kompakt bir manifoldun sınırı ise, bu manifold *sınırdır* deriz. Yönlendirmelerle çalışırken $\partial W = M$ olan kompakt yönlendirilmiş bir $W$ isteriz.

İlk örnek $W = [0, 1] \times M$ silindiridir. Dışa yönelen vektör $t = 1$'de $\partial_t$, $t = 0$'da $-\partial_t$ olur ve ilk sırada gelir. Buna göre Bölüm 4'teki gibi $\partial W = \{1\} \times M - \{0\} \times M$ olur ve $W$, $M$'den $M$'ye bir yönlü kobordizmdir. Aynı $W$ manifoldu $M \sqcup M$'den $\emptyset$'ye bir kobordizmdir de. *Her manifold, kendisinin ikinci bir kopyasıyla birlikte sınırdır.* Yönlendirmelerle çalışırken sınır olan $M \sqcup (-M)$'dir. Hangi uca başlangıç dendiği bir adlandırma meselesidir, ama işaret de onunla birlikte gider.

::: pitfall pit:cobd-coarse (Kobordant, neredeyse eşit demek değildir)
Kobordant manifoldların homolojileri, homotopi tipleri ya da bileşen sayıları aynı olmak zorunda değildir. Ayrıca bağıntı kompakt bir $W$ ister. Her kapalı $M$, kompakt olmayan $[0, 1) \times M$ manifoldunun sınırıdır; bu yüzden bu sözcük olmasaydı bütün manifoldlar kobordant olurdu.
:::

## Toplam ve çarpım

::: theorem thm:cobd-group (Kobordizm grupları ve halkaları) {lean="none: Mathlib has no cobordism relation"}
1. Kobordant olmak kapalı $n$-manifoldlar üzerinde, yönlü kobordant olmak da kapalı yönlendirilmiş $n$-manifoldlar üzerinde bir denklik bağıntısıdır. Difeomorf manifoldlar kobordanttır; yönlendirmelerle de, difeomorfizma onları koruyorsa aynısı geçerlidir. Sınıflar her iki durumda da bir küme oluşturur. $[M]$ sınıflarının kümesi yönlendirme olmadan $\mathfrak{N}_n$, yönlendirme ile $\Omega_n$'dir.
2. $[M] + [N] = [M \sqcup N]$ ile her iki küme de değişmeli gruptur. Sıfır, sınır olan bütün manifoldların sınıfı olan $[\emptyset]$'dir. $\Omega_n$ içinde $-[M] = [-M]$ olur. $\mathfrak{N}_n$ içinde her $M$ için $2[M] = 0$ olur.
3. $[M] \cdot [N] = [M \times N]$ ile $\mathfrak{N}_* = \bigoplus_n \mathfrak{N}_n$ ve $\Omega_* = \bigoplus_n \Omega_n$ direkt toplamları birleşmeli dereceli halkalardır ve nokta birim elemandır. $\mathfrak{N}_*$ değişmelidir. $\Omega_*$ içinde $x \in \Omega_m$ ve $y \in \Omega_n$ için $xy = (-1)^{mn} yx$ olur.
:::

$\mathfrak{N}_n$ ve $\Omega_n$'ye sırasıyla yönlendirmesiz ve yönlendirmeli $n$'inci **kobordizm grubu** (cobordism group), $\mathfrak{N}_*$ ve $\Omega_*$ halkalarına da sırasıyla yönlendirmesiz ve yönlendirmeli **kobordizm halkası** (cobordism ring) deriz.

::: proof
*Madde 1.* Yönlendirilmiş durumu yazıyoruz; öbürü için işaretleri atın. $\varphi \colon M \to M'$ yönlendirmeyi koruyan bir difeomorfizma olsun. O zaman $0$'da özdeşlik, $1$'de $\varphi$ ile birlikte $[0, 1] \times M$, $M$'den $M'$'ye bir kobordizmdir. $\varphi = \mathrm{id}$ için bu, yansıma özelliğidir. $\partial W = M' - M$ ise $\partial(-W) = M - M'$ olur, dolayısıyla bağıntı simetriktir. $\partial W = M' - M$ ve $\partial W' = M'' - M'$ olsun. $W$ ile $W'$'yi $M'$ boyunca yapıştırın (@prop:tubn-gluing). Bu parça $\partial W$ içinde $M'$'nin yönlendirmesini, $\partial W'$ içinde ise ters yönlendirmeyi taşır. Buna göre yapıştırma dönüşümü sınır yönlendirmelerini ters çevirir ve o önermenin 4. maddesi $W \cup W'$ üzerinde her ikisini de genişleten bir yönlendirme verir. Sınır $M'' - M$'dir.

@thm:msrd-whitney gereğince her kapalı $n$-manifold, $\mathbb{R}^{2n+1}$'in bir altmanifolduna difeomorftur. Dolayısıyla her sınıf $\mathbb{R}^{2n+1}$'in bir altmanifoldunu içerir; yönlendirilmiş durumda bu altmanifoldun bir yönlendirmesi vardır. Bunlar bir küme oluşturur, sınıflar da bir küme oluşturur.

*Madde 2.* $\partial W = M' - M$ ve $\partial V = N' - N$ ise $\partial(W \sqcup V) = M' \sqcup N' - M \sqcup N$ olur. Dolayısıyla toplam iyi tanımlıdır. Toplam birleşmeli ve değişmelidir, sıfırı da $[\emptyset]$'dir, çünkü ayrık birleşim bir difeomorfizma farkıyla böyledir. $[M] = 0$ olması tam olarak $M$'nin sınır olması demektir. Silindirin sınırı $M \sqcup (-M)$, yönlendirmeler olmadan ise $M \sqcup M$'dir. Bu, son iki iddiayı verir.

*Madde 3.* $\partial W = M' - M$ ve $N$ kapalı olsun. $W \times N$'nin dışa yönelen vektörleri $W$'ninkilerdir ve ilk sırada gelirler, dolayısıyla $\partial(W \times N) = \partial W \times N = M' \times N - M \times N$ olur. $\partial V = N' - N$ olsun. $M \times V$'nin bir sınır noktasında ($TM$'nin tabanı, dışa yönelen vektör, $T\partial V$'nin tabanı) biçiminde pozitif bir taban vardır. Dışa yönelen vektörü en öne getirmek için $m = \dim M$ yer değiştirme gerekir. Dolayısıyla $\partial(M \times V) = (-1)^m M \times \partial V$ olur ve $(-1)^m (M \times V)$, $M \times N$'den $M \times N'$'ye bir yönlü kobordizmdir. Dolayısıyla çarpım iyi tanımlıdır. Çarpım dağılmalı ve birleşmelidir, çünkü bu yasalar kümeler için geçerlidir; $+1$ işaretli nokta da birim elemandır. $M \times N \to N \times M$ yer değiştirmesi, yönlendirmeyi $(-1)^{mn}$ ile çarpan bir difeomorfizmadır.
:::

Bağlantılı toplam yeni bir şey vermez. $M \mathbin{\#} N$, $M \sqcup N$'den, yönlendirmelere uyan disk gömmeleriyle iki nokta üzerinde cerrahi yapılarak elde edilir (@def:tubn-connected-sum, @def:hndl-surgery). Cerrahi, iki parçanın arasına bir $[-1, 1] \times S^{n-1}$ tüpü koyar. Bu tüp bir yakadır, bu yüzden sonuç doğrudan yapıştırmaya difeomorftur. @prop:hndl-trace gereğince bu cerrahinin izi bir yönlü kobordizmdir. Dolayısıyla $n \geq 2$ boyutlu bağlantılı yönlendirilmiş manifoldlar için şu geçerlidir:
$$ [M \mathbin{\#} N] = [M] + [N] \quad \text{şurada: } \Omega_n , $$ {#eq:cobd-sum}
yönlendirmeler olmadan da aynısı, disklerin her seçimi için $\mathfrak{N}_n$ içinde geçerlidir.

## 0, 1 ve 2 boyutları

::: proposition prop:cobd-low (Düşük boyutlarda gruplar) {lean="none: Mathlib has no cobordism relation and no classification of surfaces"}
1. Noktaların işaretlerinin toplamı ile $\Omega_0 \cong \mathbb{Z}$, noktaların sayısı ile $\mathfrak{N}_0 \cong \mathbb{Z}/2$ olur.
2. $\Omega_1 = 0$ ve $\mathfrak{N}_1 = 0$.
3. $\Omega_2 = 0$ ve $\mathfrak{N}_2 \cong \mathbb{Z}/2$ olur; ikincisinin üreteci $[\mathbb{R}P^2]$'dir.
:::

::: proof
*Madde 1.* Kapalı yönlendirilmiş bir 0-manifold, işaretli noktalardan oluşan sonlu bir kümedir. Kompakt yönlendirilmiş bir 1-manifoldun sınırının işaretleri toplamı $0$'dır (@eq:oint-sum-zero). Dolayısıyla işaretlerin toplamı bir $s \colon \Omega_0 \to \mathbb{Z}$ homomorfizmasıdır ve örtendir. $s = 0$ ise noktaları ters işaretli ikililere ayırın. Her ikili bir aralığın sınırıdır, dolayısıyla sınıf $0$'dır. İşaretler olmadan, @prop:pou-one-manifolds gereğince sonlu bir küme ancak ve ancak noktalarının sayısı çift ise sınırdır.

*Madde 2.* @prop:pou-one-manifolds gereğince kapalı bir 1-manifold, çemberlerin sonlu bir birleşimidir. Her çember bir diskin sınırıdır ve diskin uygun yönlendirmesiyle bu, çemberin her iki yönlendirmesi için de doğrudur.

*Madde 3.* $S^2$ küresi yuvarın, $T^2 = S^1 \times S^1$ simidi de $D^2 \times S^1$'in sınırıdır; bu, her yönlendirme için geçerlidir. @thm:hndl-surfaces gereğince bağlantılı, kapalı, yönlendirilmiş bir yüzey $S^2$ ya da $\#^g \, T^2$'dir ve @eq:cobd-sum eşitliği $[\#^g \, T^2] = g [T^2] = 0$ verir. Dolayısıyla $\Omega_2 = 0$ olur. Yönlendirmesi olmayan bağlantılı kapalı bir yüzey $\#^h \, \mathbb{R}P^2$'dir ve sınıfı $\mathfrak{N}_2$ içinde $h [\mathbb{R}P^2]$'dir. $2[\mathbb{R}P^2] = 0$ olduğundan $\mathfrak{N}_2$ grubunun en çok iki elemanı vardır: $0$ ve $[\mathbb{R}P^2]$. Bu ikisi farklıdır, çünkü $\chi(\mathbb{R}P^2) = 1$ tektir ve bir sınırın Euler karakteristiği çifttir (@eq:hndl-euler-boundary).
:::

İspat, kapalı bir yüzeyin $\mathfrak{N}_2$ içindeki sınıfının nasıl okunacağını da gösterir: bu sınıf, $2$ modunda $\chi$'dir.

::: example ex:cobd-klein (Klein şişesi sınırdır)
@ex:tubn-rp2-sum gereğince Klein şişesi $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$'dir. Dolayısıyla sınıfı $2[\mathbb{R}P^2] = 0$ olur. Sınırı bu olan bir 3-manifoldu da görebiliriz. $[0, 1] \times D^2$'yi alın ve iki ucu diskin bir yansımasıyla yapıştırın. Bu *dolu Klein şişesi*nin sınırı, uçları çemberin bir yansımasıyla yapıştırılmış $[0, 1] \times S^1$'dir ve bu, Klein şişesidir. Klein şişesi yalnızca yönlendirme olmadan sınırdır, çünkü kendisinin bir yönlendirmesi yoktur.
:::

::: example ex:cobd-rp3 (3 boyutlu projektif uzay sınırdır)
$E = \{ (x, v) \in S^2 \times \mathbb{R}^3 : x \cdot v = 0 \}$ kürenin teğet demeti, $D(E)$ de bunun $|v| \leq 1$ olan parçası olsun. Bu, kompakt bir 4-manifolddur, çünkü $1$, $|v|^2$'nin $E$ üzerinde bir regüler değeridir. Sınırı, ortogonal birim vektör ikililerinin kümesidir. $(x, v) \mapsto (x, v, x \times v)$ dönüşümü bu kümeden $SO(3)$'e bir difeomorfizmadır; burada üç vektör sütunlardır. @thm:lgp-su2-so3 gereğince $SO(3) \cong \mathbb{R}P^3$ olur. Dolayısıyla $\mathbb{R}P^3$, $S^2$ üzerinde bir çember demetinin toplam uzayıdır ve disk demetinin sınırıdır. $E$ bir manifold olarak yönlendirilebilirdir: $T_xS^2$'nin pozitif bir tabanı $T_xS^2 \oplus E_x$'in bir tabanını verir ve iki seçim aynı yönlendirmeyi verir. Dolayısıyla $\Omega_3$ içinde de $[\mathbb{R}P^3] = 0$ olur.
:::

Projektif düzlem farklıdır. Kısım 8.6'da, $k \geq 0$ olmak üzere hiçbir $\mathbb{R}P^{2k}$'nin sınır olmadığını göreceğiz.

## Ok olarak kobordizmler

Bir kobordizmi $M$'den $M'$'ye bir ok olarak kullanabilir ve okları art arda yapıştırabiliriz. $M$'den $M'$'ye iki yönlü kobordizm, aralarında sınır üzerinde özdeşlik olan bir difeomorfizma varsa aynı oku verir. @prop:tubn-gluing içindeki 3. madde gereğince yapıştırılmış manifold yakalara bağlı değildir, dolayısıyla bileşke iyi tanımlıdır. Bileşke birleşmelidir ve silindir özdeşliktir. Böyle bir bileşkesi olan nesneler ve oklar bir *kategori* oluşturur. Burada nesneler kapalı yönlendirilmiş $n$-manifoldlardır ve ayrık birleşim nesneleri ve okları yan yana koyar.

Atiyah [@atiyah1988], bir *topolojik alan teorisi*ni bu türden aksiyomlarla betimledi. Bizim sözlerimizle bu, her nesneye sonlu boyutlu bir karmaşık vektör uzayı ve her oka bir doğrusal dönüşüm veren bir $Z$ kuralıdır. Kural bileşkelere ve özdeşliklere uyar, ayrık birleşimleri tensör çarpımlarına dönüştürür ve $Z(\emptyset) = \mathbb{C}$ olur. Böyle bir $Z$ her kapalı $(n+1)$-manifolda bir sayı verir, çünkü kapalı bir manifold $\emptyset$'den $\emptyset$'ye bir oktur.

$n = 1$ için bütün nesneler çemberlerin birleşimleridir. $A = Z(S^1)$ olsun. İki çemberden bir çembere doğru okunan pantolon yüzeyi, bir $m \colon A \otimes A \to A$ doğrusal dönüşümü verir. $\emptyset$'den $S^1$'e bir ok olarak okunan disk, bir $1 \in A$ elemanı verir. Diski pantolonun iki girişinden birine yapıştırın; sonuç bir silindirdir. Dolayısıyla $1$, $m$ çarpımı için birim elemandır. İki pantolon yüzeyini olası iki yolla yapıştırın. Her iki sonuç da dört diski çıkarılmış bir küredir ve yüzeylerin sınıflandırılması aralarında dört çembere uyan bir difeomorfizma verir. Dolayısıyla $m$ birleşmelidir ve aynı yolla değişmelidir. Öbür yöndeki disk bir $\varepsilon \colon A \to \mathbb{C}$ doğrusal dönüşümü verir. İki çemberden $\emptyset$'ye doğru okunan silindir $(a, b) \mapsto \varepsilon(ab)$ formunu verir ve bu form dejenere değildir. Dolayısıyla 2 boyutlu bir teori, böyle bir $\varepsilon$ dönüşümü olan sonlu boyutlu değişmeli bir $A$ cebiri verir ve cebir yasaları yüzey resimleridir.

Bu dili bir daha kullanmayacağız. $\mathfrak{N}_n$ ve $\Omega_n$ grupları daha basit bir soru sorar: kaç ok olduğunu değil, bir ok olup olmadığını.

::: check chk:cobd-groups
1. $M$, yönlendirmeyi ters çeviren bir $M \to M$ difeomorfizması olan kapalı yönlendirilmiş bir manifold olsun. $\Omega_n$ içinde $2[M] = 0$ olduğunu gösterin.
2. $\Omega_*$ içinde $xy$ ve $yx$ için verilen kural, $x$'in derecesi tek ise $x^2$ hakkında ne söyler?
3. $T^2 \mathbin{\#} \mathbb{R}P^2$'nin ve üç Klein şişesi ile beş projektif düzlemin ayrık birleşiminin $\mathfrak{N}_2$ içindeki sınıfını hesaplayın.
:::
