---
title: Gerçek sayılardan oluşan küçük kümelerin birleşimleri
source: content/F9-forcing/09-martins-axiom/03-itma-category-measure.md
source_hash: "8b3a534b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Analizde, gerçek sayılardan oluşan küçük bir küme için iki kavram vardır. [[meagre-set|Birinci kategoriden]] bir küme, [[nowhere-dense-set|hiçbir yerde yoğun olmayan]] kümelerin sayılabilir bir birleşimidir (@def:baire-meagre). [[measure-zero|Sıfır ölçülü]] bir kümenin, toplam uzunluğu istenildiği kadar küçük olan açık aralıklarla örtüleri vardır (@def:leb-measure-zero). Her iki kavram da sayılabilir birleşimler altında kapalıdır ve bütün doğru bu iki anlamın hiçbirinde küçük değildir (@thm:baire-category, @thm:leb-interval-not-null). $\mathrm{MA}(\kappa)$ altında bu kavramlar $\kappa$ tane kümenin birleşimleri altında kapalıdır.

## $\kappa$ nokta için bir örtü

Önce Kısım 9.1'deki örneği tamamlayalım. $\varepsilon > 0$ olsun ve $\mathbb{I}_\varepsilon$, uç noktaları rasyonel olan açık aralıkların toplam uzunluğu $\varepsilon$'dan küçük bütün sonlu birleşimlerinin kümesi olsun; burada $p \le q$, ancak ve ancak $p \supseteq q$ ise geçerlidir. En büyük koşul $\emptyset$ kümesidir.

::: example ex:itma-intervals (Sonlu birleşimlerin açık kümesi)
$\mathbb{I}_\varepsilon$ kısmi sıralı kümesi sayılabilirdir, dolayısıyla ccc özelliğini taşır. $\mathrm{MA}(\kappa)$ varsayılsın ve $X$, en çok $\kappa$ gerçek sayıdan oluşan bir küme olsun. $x \in X$ için $D_x = \{p : x \in p\}$ kümesi yoğundur. $G$, her $D_x$ ile kesişen bir filtre olsun ve $U = \bigcup G$ olsun. O zaman $U$ açıktır ve $X \subseteq U$ olur.

$U$ başka neyi örter? Sıfır ölçülü *kompakt* bir $C$ kümesi için $D_C = \{p : C \subseteq p\}$ kümesi de yoğundur. $C$'yi toplam uzunluğu küçük olan açık aralıklarla örteriz ve bunların sonlu tanesi yeterlidir. Böylece sıfır ölçülü $\kappa$ tane kompakt kümeyi aynı anda örtebiliriz. Ama $N$, $\mathbb{Q}$ gibi, $\mathbb{R}$ içinde yoğun olan sıfır ölçülü bir küme olsun. Hiçbir koşul $N$'yi içermez, çünkü yoğun bir kümeyi içeren sonlu bir aralık birleşiminin toplam uzunluğu sonsuzdur. $N = \mathbb{Q}$ için bunun bir zararı yoktur, çünkü noktaları tek tek ele alabiliriz. $2^{\aleph_0}$ noktalı bir $N$ kümesi için buna izin yoktur: $D_x$ kümeleri fazla sayıdadır.
:::

Demek ki sıfır ölçülü genel kümeler için daha büyük koşullara ihtiyacımız var. Aralıkların sonsuz birleşimlerini alırız. O zaman kısmi sıralı küme sayılabilir değildir ve ccc bir ispat gerektirir.

## Ölçü

Açık bir $p \subseteq \mathbb{R}$ kümesi ve $\varepsilon > 0$ için, $p$ kümesi $\sum_k |J_k| < \varepsilon$ olan $J_0, J_1, \dots$ açık aralıklarıyla örtülebiliyorsa $p$'ye *$\varepsilon$-küçük* deriz. (Boş aralıklara izin verilir.) Ölçü teorisinin diliyle, $p$'nin Lebesgue ölçüsü $\varepsilon$'dan küçüktür. Bize yalnızca örtüler gerekir.

::: lemma lem:itma-open-sets (Küçük örtüleri olan açık kümeler)
$\varepsilon > 0$ olsun ve $\mathbb{A}_\varepsilon$, bütün $\varepsilon$-küçük açık kümelerin kümesi olsun; burada $p \le q$, ancak ve ancak $p \supseteq q$ ise geçerlidir.

1. $\mathbb{A}_\varepsilon$ ccc özelliğini taşır.
2. $G$, $\mathbb{A}_\varepsilon$ üzerinde bir filtre ise $U = \bigcup G$ kümesi, toplam uzunluğu en çok $\varepsilon$ olan açık aralıklarla örtülebilir.
:::

::: proof
*Madde 1.* $(p_\alpha)_{\alpha < \omega_1}$ bir koşullar ailesi olsun. Her $\alpha$ için $p_\alpha$'nın toplam uzunluğu $\varepsilon$'dan küçük olan bir $(J^\alpha_k)_{k \in \omega}$ örtüsünü seçelim. Aralıkları biraz uzatabiliriz, bu yüzden uç noktalarının rasyonel olduğunu varsayabiliriz. Her $n$ için ilk $n$ aralığın toplam uzunluğu bir $\ell_n < \varepsilon$ sayısıdır. $n$ büyürken $\varepsilon - \ell_n$ pozitif bir sayının üstünde kalır ve öteki aralıkların toplam uzunluğu $0$'a yakınsar. Dolayısıyla şunu sağlayan bir $n = n_\alpha$ vardır:
$$ \sum_{k \ge n} |J^\alpha_k| < \tfrac{1}{2} \Bigl( \varepsilon - \sum_{k < n} |J^\alpha_k| \Bigr) . $$
Sonlu $(J^\alpha_k)_{k < n_\alpha}$ listesi, uç noktaları rasyonel olan aralıklardan oluşur. Böyle listelerden yalnızca sayılabilir tane vardır. Dolayısıyla listeleri aynı olan $\alpha \ne \beta$ vardır. Bu listenin toplam uzunluğu $\ell$ olsun. $p_\alpha \cup p_\beta$ açık kümesi bu liste, $\alpha$ için geri kalan aralıklar ve $\beta$ için geri kalan aralıklar tarafından örtülür. Toplam uzunluk şu sayıdan küçüktür:
$$ \ell + \tfrac{1}{2} (\varepsilon - \ell) + \tfrac{1}{2} (\varepsilon - \ell) = \varepsilon . $$
Demek ki $p_\alpha \cup p_\beta$ bir koşuldur ve $p_\alpha$ ile $p_\beta$ bağdaşır.

*Madde 2.* $U$ açık kümesi, sayılabilir tane ikişer ikişer ayrık $I_0, I_1, \dots$ açık aralığının, yani bileşenlerinin birleşimidir. Her $n$ için $\sum_{i < n} |I_i| \le \varepsilon$ olduğunu gösterelim. O zaman $I_i$ aralıkları istediğimiz örtüdür.

$i < n$ için $K_i \subset I_i$ kapalı ve sınırlı bir aralık olsun. Kompakt $K = \bigcup_{i < n} K_i$ kümesi $G$'deki açık kümelerle örtülür. Dolayısıyla bunların sonlu tanesi onu örter. $G$ bir filtre olduğundan, bir $p \in G$ bu sonlu sayıdaki kümeyi içerir. Demek ki $K \subseteq p$ olur ve $K$'nin, toplam uzunluğu $\varepsilon$'dan küçük olan $J_0, J_1, \dots$ açık aralıklarıyla bir örtüsü vardır. $\sum_{i < n} |K_i| < \varepsilon$ olduğunu iddia ediyoruz. $[a, b]$, $K$'yi içeren en küçük kapalı aralık olsun. Bu aralık, $J_k$ aralıkları ve komşu $K_i$ kümeleri arasındaki açık boşluklar tarafından örtülür. @thm:leb-interval-not-null gereğince bu uzunlukların toplamı en az $b - a$'dır ve $b - a$, $|K_i|$ sayıları ile boşlukların uzunluklarının toplamıdır. Boşluklar sadeleşir ve iddia elde edilir. $K_i$ aralıklarının uzunlukları $|I_i|$'ye istediğimiz kadar yakın olabilir (ya da $I_i$ sınırsızsa istediğimiz kadar büyük olabilir). Dolayısıyla $\sum_{i < n} |I_i| \le \varepsilon$ olur.
:::

Örtünün sonlu listeden sonra geri kalanı, serbest uzunluğun yarısı kadar uzun olabilir. İki geri kalanın birlikte sığmasının nedeni budur. @fig:itma-null, listeleri aynı olan iki koşulu gösterir.

::: figure fig:itma-null {fig=f9-itma-null width=0.95}
Toplam uzunluğu $\varepsilon$'dan küçük olan iki koşul. Uzun aralıkları ortaktır ve bunlar sayılabilir bir listeler kümesinden gelir. Kısa geri kalanlar farklıdır. Her geri kalan, serbest uzunluğun yarısından kısadır, bu yüzden iki koşulun birleşimi yine bir koşuldur.
:::

::: theorem thm:itma-null (MA ve sıfır ölçü)
$\mathrm{MA}(\kappa)$ varsayılsın. O zaman gerçek sayılardan oluşan sıfır ölçülü $\kappa$ tane kümenin birleşimi sıfır ölçülüdür.
:::

::: proof
$\xi < \kappa$ olmak üzere $N_\xi$ kümeleri sıfır ölçülü olsun ve $\varepsilon > 0$ olsun. $\xi < \kappa$ için şöyle tanımlayalım:
$$ D_\xi = \{p \in \mathbb{A}_\varepsilon : N_\xi \subseteq p\} . $$
Bu küme yoğundur. $q \in \mathbb{A}_\varepsilon$ koşulunun toplam uzunluğu $t < \varepsilon$ olan bir örtüsü olsun. $N_\xi$ sıfır ölçülü olduğundan, toplam uzunluğu $\varepsilon - t$'den küçük olan açık aralıklarla bir örtüsü vardır. $r$ bu aralıkların birleşimi olsun. O zaman $q \cup r$, $q$'nun altında bir koşuldur ve $D_\xi$'nin içindedir.

@lem:itma-open-sets gereğince $\mathbb{A}_\varepsilon$ kısmi sıralı kümesi ccc özelliğini taşır. Dolayısıyla $\mathrm{MA}(\kappa)$, her $D_\xi$ ile kesişen bir $G$ filtresi verir. $U = \bigcup G$ kümesi her $N_\xi$'yi içerir ve toplam uzunluğu en çok $\varepsilon$ olan açık aralıklarla örtülebilir. Bu, her $\varepsilon > 0$ için geçerlidir. Demek ki $\bigcup_\xi N_\xi$ sıfır ölçülüdür.
:::

Bir noktalı bir küme sıfır ölçülüdür. Dolayısıyla $\mathrm{MA}(\kappa)$ altında $\kappa$ gerçek sayıdan oluşan her küme sıfır ölçülüdür ve hem MA hem de CH'nin değillemesi varsayıldığında Kısım 9.1'deki soru 1'in cevabı evettir. Teorem, soru 2'yi cevaplar.

## Kategori

Hiçbir yerde yoğun olmayan kümeler için sözler başka türdendir. Sayılabilir tane yoğun açık $U_0, U_1, \dots$ kümesi kurarız. Bir koşul, belirli aralıkların belirli $U_n$ kümelerine ait olduğunu söyler ve bazı $U_n$ kümelerinin belirli kapalı kümelerle hiçbir zaman kesişmeyeceğine söz verir.

::: theorem thm:itma-meager (MA ve kategori)
$\mathrm{MA}(\kappa)$ varsayılsın. O zaman gerçek sayılardan oluşan birinci kategoriden $\kappa$ tane kümenin birleşimi birinci kategoridendir.
:::

::: proof
Hiçbir yerde yoğun olmayan bir kümenin kapanışı da hiçbir yerde yoğun olmayan bir kümedir. Dolayısıyla birinci kategoriden her küme, hiçbir yerde yoğun olmayan kapalı kümelerin sayılabilir bir birleşimi tarafından içerilir. $\kappa \cdot \aleph_0 = \kappa$ olduğundan şunu göstermek yeterlidir: $\xi < \kappa$ olmak üzere $N_\xi$ kümeleri hiçbir yerde yoğun olmayan kapalı kümeler ise $\bigcup_\xi N_\xi$, birinci kategoriden bir küme tarafından içerilir.

$B_0, B_1, \dots$, uç noktaları rasyonel olan boş olmayan açık aralıkların bir listesi olsun. Bir koşul, bir $p = (s, F)$ ikilisidir. Burada $s$, doğal sayılardan oluşan $(n, m)$ ikililerinin sonlu bir kümesidir ve $F$, $n \in \omega$ ve $\xi < \kappa$ olan $(n, \xi)$ ikililerinin sonlu bir kümesidir; öyle ki şu sağlanır:
$$ \text{eğer } (n, m) \in s \text{ ve } (n, \xi) \in F, \text{ ise } B_m \cap N_\xi = \emptyset . $$ {#eq:itma-promise}
$(n, m) \in s$ ikilisi “$B_m$, $U_n$'nin bir parçasıdır” der. $(n, \xi) \in F$ ikilisi “$U_n$, $N_\xi$ ile kesişmez” der. $s \subseteq s'$ ve $F \subseteq F'$ ise $(s', F') \le (s, F)$ olsun. En büyük koşul $(\emptyset, \emptyset)$ ikilisidir.

*ccc.* $(s, F)$ ve $(s, F')$ aynı $s$ ile iki koşul ise $(s, F \cup F')$ bir koşuldur ve her ikisini de genişletir. Yalnızca sayılabilir tane sonlu $s$ kümesi vardır. Dolayısıyla sayılamaz tane koşul arasında bağdaşan iki koşul bulunur.

*Her $N_\xi$ bir söz alır.* $\xi < \kappa$ için $D_\xi$, en az bir $n$ için $(n, \xi) \in F$ olan $(s, F)$ koşullarının kümesi olsun. Bu küme yoğundur: $(s, F)$ verildiğinde, $s$'de geçmeyen bir $n$ alın ve $(n, \xi)$ ikilisini $F$'ye ekleyin. O zaman @eq:itma-promise yeni bir şey istemez.

*Her $U_n$ yoğundur.* $n, k \in \omega$ için $E_{n, k}$, en az bir $m$ için $(n, m) \in s$ ve $B_m \subseteq B_k$ olan $(s, F)$ koşullarının kümesi olsun. Bu küme yoğundur. $(s, F)$ verildiğinde, $\xi_1, \dots, \xi_r$, $(n, \xi_i) \in F$ olan ordinaller olsun. $N_{\xi_1}$ kümesi kapalıdır ve hiçbir yerde yoğun olmayan bir kümedir, bu yüzden $B_k \setminus N_{\xi_1}$ açıktır ve boş değildir. $N_{\xi_2}$ ile devam ederiz ve $r$ adımdan sonra $B_k \setminus (N_{\xi_1} \cup \dots \cup N_{\xi_r})$ açıktır ve boş değildir. Dolayısıyla bu küme bir $B_m$ içerir ve $(s \cup \{(n, m)\}, F)$ bir koşuldur.

$G$, bu $\kappa + \aleph_0 = \kappa$ tane yoğun kümeyle kesişen bir filtre olsun. $U_n$, en az bir $(s, F) \in G$ için $(n, m) \in s$ olan bütün $B_m$ aralıklarının birleşimi olsun. Bu küme açıktır ve $G$ her $E_{n, k}$ ile kesiştiği için yoğundur. $\xi < \kappa$ olsun. O zaman en az bir $n$ için $(n, \xi) \in F$ olan bir $(s, F) \in G$ vardır. $U_n \cap N_\xi = \emptyset$ olduğunu iddia ediyoruz. $(s', F') \in G$ olmak üzere $(n, m) \in s'$ olsun. $(s, F)$ ile $(s', F')$ koşullarının ortak bir genişlemesi her iki ikiliyi de içerir, dolayısıyla @eq:itma-promise gereğince $B_m \cap N_\xi = \emptyset$ olur.

Demek ki her $N_\xi$, $\mathbb{R} \setminus U_n$ kümelerinden biri tarafından içerilir. Bunlar sayılabilir tane, hiçbir yerde yoğun olmayan kapalı kümedir ve birleşimleri birinci kategoridendir.
:::

İspat yalnızca $\mathbb{R}$'nin açık kümelerden oluşan sayılabilir bir tabanı olduğunu kullanır. Dolayısıyla teorem, sayılabilir tabanı olan her metrik uzayda, örneğin $2^\omega$ ve $\omega^\omega$ içinde doğrudur.

::: remark rem:itma-baire (Daha güçlü bir kategori teoremi)
@thm:baire-category gereğince doğru, birinci kategoriden değildir. Dolayısıyla $\mathrm{MA}(\kappa)$ altında doğru, birinci kategoriden $\kappa$ tane kümenin birleşimi değildir. Ama doğru, $2^{\aleph_0}$ noktanın birleşimidir. $\kappa < 2^{\aleph_0}$ olduğunu yeniden buluruz.
:::

::: check chk:itma-category-measure
1. Ortak parça olarak yalnızca sonlu listeleri değil de örtülerin tamamını alırsak, $\mathbb{A}_\varepsilon$'un ccc özelliğini taşıdığının ispatı nerede bozulur?
2. @thm:itma-meager ispatında neden her $N_\xi$ ile kesişimi boş olan tek bir yoğun açık $U$ kümesi kurmuyoruz?
3. $\mathrm{MA}(\kappa)$ varsayılsın. $X$, $\kappa$ gerçek sayıdan oluşan bir küme olsun. Şunlardan hangileri doğrudur: $X$ birinci kategoridendir; $X$ hiçbir yerde yoğun olmayan bir kümedir; $X$ sıfır ölçülüdür; $\mathbb{R} \setminus X$ yoğundur?
4. @lem:itma-open-sets içindeki madde 1'in ispatında, $\frac{1}{2}$ çarpanı olmazsa son toplamda ne ters gider?
:::
