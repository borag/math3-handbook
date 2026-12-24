---
title: Yerel bir test
source: content/G17-geometric-group-theory/09-cat-zero-spaces/04-catz-link.md
source_hash: "c796974c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çokgenlerden oluşan uzaylar için yalnızca köşelere bakan bir test vardır. İki teoremi ispatsız ifade ediyor ve gruplar için kullanıyoruz.

Bir çokgenler kompleksi, $E^2$ içindeki dışbükey çokgenlerden, kenarların izometriler boyunca yapıştırılmasıyla ortaya çıkan bağlantılı bir $K$ uzayıdır. İki noktanın uzaklığı, sonlu sayıda doğru parçasından oluşan yolların uzunluklarının en büyük alt sınırıdır. $K$'nin çokgenleri sonlu sayıda çokgene eş ise $K$'nin sonlu sayıda şekli vardır deriz. O zaman $K$ tam bir jeodezik uzaydır [@bridsonhaefliger1999, Teorem I.7.50].

::: definition def:catz-link (Bir köşenin linki)
$v$, çokgenlerden oluşan bir $K$ kompleksinin bir köşesi olsun. $v$'nin linki bir çizgedir. Köşeleri, $K$'nin ayrıtlarının $v$'deki uçlarıdır. Bir çokgenin $v$'deki her köşesi için linkin bir ayrıtı vardır ve bu ayrıt, bu köşedeki iki kenarın uçlarını birleştirir. Bu ayrıtın uzunluğu, köşenin açısıdır.
:::

$K$'nin her iki ucu da $v$'de olan bir ayrıtı, linkin iki köşesini verir (@fig:catz-links).

::: figure fig:catz-links {fig=g17-catz-links width=1.0}
Üç kompleks (üstte) ve bir köşenin linki (altta). (a) Karşılıklı kenarları yapıştırılmış bir kare bir simittir. Linki dört ayrıtlı bir ilmektir. (b) Bir küpün köşesinde üç kare buluşur ve ilmeğin uzunluğu yalnızca $\frac{3\pi}{2}$ olur. (c) Kenarları $x_i, x_{i+1}, x_{i+3}$ olan yedi üçgen; bunlardan ikisi çizilmiştir. Linkin $14$ köşesi (bir $x_i$ ayrıtının başlangıcı için içi boş) ve uzunluğu $\frac\pi3$ olan $21$ ayrıtı vardır; en kısa ilmekleri altı ayrıtlıdır.
:::

::: definition def:catz-nonpositive (Pozitif olmayan eğrilik)
Her $x \in X$ noktasının, $X$'in uzaklığına göre CAT(0) uzayı olan, $r > 0$ yarıçaplı bir $B(x, r)$ yuvarı varsa $X$ metrik uzayı pozitif olmayan eğriliklidir.
:::

Bir çember pozitif olmayan eğriliklidir, çünkü küçük yuvarları doğru parçalarıdır. Ama bir CAT(0) uzayı değildir.

::: theorem thm:catz-link-condition (Link koşulu)
$K$, sonlu sayıda şekli olan bir çokgenler kompleksi olsun. $K$, ancak ve ancak her $v$ köşesi için $v$'nin linkindeki her birebir ilmeğin uzunluğu en az $2\pi$ ise pozitif olmayan eğriliklidir.
:::

Bu, boyutu $2$ olan kompleksler için **link koşulu**dur (link condition). Bunu ispatlamıyoruz. Kaynak, çokyüzlülerden oluşan kompleksleri de ele alan [@bridsonhaefliger1999, Teorem II.5.5 ve Lemma II.5.6] kaynağıdır.

::: theorem thm:catz-cartan-hadamard (Metrik uzaylar için Cartan ve Hadamard)
$X$, pozitif olmayan eğrilikli, tam ve bağlantılı bir metrik uzay olsun. O zaman evrensel örtüsü, @cor:qiso-universal-cover içindeki gibi yolların uzunluklarından gelen uzaklıkla, bir CAT(0) uzayıdır.
:::

Bu da ispatsız ifade edilmiştir [@bridsonhaefliger1999, Teorem II.4.1]. Manifoldlar için teorem G8'dedir.

::: corollary cor:catz-complexes (Komplekslerin grupları)
$K$, link koşulunu sağlayan sonlu bir çokgenler kompleksi olsun. O zaman evrensel örtüsü $\widetilde K$ büzülebilir bir CAT(0) uzayıdır, $\pi_1(K)$ onun üzerinde geometrik olarak etki eder ve $\pi_1(K)$ burulmasızdır. Dolayısıyla bu grup sonsuz ya da aşikârdır.
:::

::: proof
$K$ uzayı kompakt, tam ve jeodeziktir. İki teorem gereğince $\widetilde K$ CAT(0)'dır ve @prop:catz-geodesics gereğince büzülebilirdir. @cor:qiso-universal-cover gereğince güverte grubu geometrik olarak etki eder ve bu etki serbesttir. @lem:catz-proper gereğince $\widetilde K$ tamdır, bu yüzden @thm:catz-fixed-point gereğince yalnızca aşikâr sonlu alt grup mümkündür.
:::

::: example ex:catz-cones (Koniler)
$k$ tane çeyrek düzlemi ortak bir köşe çevresinde bir döngü hâlinde yapıştırın. Sonuç, tepe noktasındaki toplam açısı $\theta = \frac{k\pi}{2}$ olan bir konidir (@fig:catz-cones).

1. $k = 3$ olsun. Tepe noktasına uzaklıkları $1$ olan ve aralarındaki açı her iki yanda $\frac{3\pi}{4}$ olan iki nokta, uzunluğu $2\sin\frac{3\pi}{8} = 1.848$ olan iki jeodezikle birleştirilir. Dolayısıyla koni bir CAT(0) uzayı değildir.
2. $k = 5$ olsun. Çeyrek düzlemleri birim karelere bölün. Tepe noktasının linki, uzunluğu $\frac{5\pi}{2}$ olan bir ilmektir; diğer bütün linkler, uzunluğu $2\pi$ olan ilmeklerdir. Koni basit bağlantılıdır, dolayısıyla bir CAT(0) uzayıdır.
:::

::: figure fig:catz-cones {fig=g17-catz-cones width=1.0}
Toplam açıları $\frac{3\pi}{2}$, $2\pi$ ve $\frac{5\pi}{2}$ olan, kesilip açılmış koniler. Bir kesikteki iki kenar yapıştırılır. (a) resminde iki jeodezik $p$ ile $q$'yu birleştirir ve ikincisi kesiği geçer. (c) resminde koni düzleme sığmaz, bu yüzden bir çeyrek ayrı çizilmiştir. $p$'den $q$'ya giden jeodezik tepe noktasından geçer.
:::

::: example ex:catz-seven (Yedi üreteçli bir grup)
$G$'nin üreteçleri $x_0, \dots, x_6$, bağıntıları da $x_i x_{i+1} x_{i+3} = 1$ olsun; burada $i = 0, \dots, 6$'dır ve indisler mod $7$ alınır. Kenarı $1$ olan yedi eşkenar üçgeni bu kelimeler boyunca yapıştırın. $K$ kompleksinin bir köşesi, yedi ayrıtı ve yedi üçgeni vardır ve $\pi_1(K) = G$ olur.

Linkin $14$ köşesi vardır: $x_i$ ayrıtının başlangıcı ve sonu olan $x_i^-$ ve $x_i^+$. $x_i$ ile $x_{i+1}$ arasındaki köşe, $x_i^+$ ile $x_{i+1}^-$ köşelerini birleştirir. Diğer iki köşeyle birlikte, $x_j^+$ köşesinin $x_{j+1}^-$, $x_{j+2}^-$ ve $x_{j+4}^-$ köşelerine bağlı olduğunu görürüz. $1, 2, 4$ sayılarından ikisinin altı farkı, mod $7$ alındığında $1, \dots, 6$ sayılarının altısını da verir ve her biri bir kez ortaya çıkar. Dolayısıyla farklı iki $x_j^+$ ve $x_k^+$ köşesinin tek bir ortak komşusu vardır. Bu yüzden iki ya da dört ayrıtlı ilmek yoktur. Her ilmeğin ayrıt sayısı çifttir, dolayısıyla uzunluğu en az $6 \cdot \frac\pi3 = 2\pi$ olur.

@cor:catz-complexes gereğince $G$ grubu sonsuz ya da aşikârdır. Aşikâr değildir, çünkü
$$ (1,0,0),\ (0,1,0),\ (0,0,1),\ (1,1,0),\ (0,1,1),\ (1,1,1),\ (1,0,1) \in (\mathbb{Z}/2)^3 $$
vektörleri bu sırayla yedi bağıntıyı sağlar. Dolayısıyla $G$ burulmasız sonsuz bir gruptur. Bölüm 8 aynı grubu aynı çizgeyle inceler.
:::

::: check chk:catz-link
1. Bir düzgün dörtyüzlünün dört yüzü bir üçgenler kompleksi oluşturur. Bir köşenin linkinin uzunluğunu hesaplayın. Aynı yapıştırmayla başka üçgenlerin hiçbir seçimi neden link koşulunu sağlayamaz?
2. $BS(1, 2)$ grubunun $tat^{-1}a^{-2} = 1$ bağıntısı, kenarları yapıştırılmış bir düzgün beşgen verir. Linkinde üç ayrıtlı bir ilmek bulun ve uzunluğunu $2\pi$ ile karşılaştırın.
:::
