---
title: Tamamlama yoluyla sonlu örtüler
source: content/G17-geometric-group-theory/11-cube-complexes/06-spcc-completion.md
source_hash: "66cbafdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_\Gamma$'ya bir yerel izometrisi olan sonlu bir kompleks, bazı parçaları eksik olan bir örtüdür. Eksik ayrıtları yeni köşe eklemeden ekleriz. Bu, $A_\Gamma$'nın verilen bir eleman için yapılmış sonlu bölümlerini verir. Bir örnek @fig:spcc-completion içindedir.

::: definition def:spcc-separable (Ayrılabilir alt grup)
Bir $G$ grubunun bir $H$ alt grubu verilsin. Her $g \in G \setminus H$ için $G$'de sonlu indeksli, $H \leq K$ ve $g \notin K$ olan bir $K$ alt grubu varsa $H$'ye **ayrılabilir alt grup** (separable subgroup) denir.
:::

$K$ böyle bir alt grup olsun. $G$'nin sonlu $G/K$ kümesi üzerindeki etkisi, sonlu bir gruba giden bir $\varphi$ homomorfizmasıdır. $H$'nin elemanları $K$ yan kümesini sabit bırakır, $g$ ise bırakmaz; bu yüzden $\varphi(g) \notin \varphi(H)$ olur. Tersine, sonlu bir gruba giden ve $\varphi(g) \notin \varphi(H)$ olan bir $\varphi$ homomorfizması $K = \varphi^{-1}(\varphi(H))$ alt grubunu verir. Demek ki $H$, ancak ve ancak sonlu bölümler her $g \notin H$ için $g \notin H$ olduğunu gösterebiliyorsa ayrılabilirdir. Aşikâr alt grup, ancak ve ancak $G$ rezidüel sonlu ise ayrılabilirdir (@def:wmet-residually-finite).

## Tamamlama

::: theorem thm:spcc-completion (Tamamlama)
$X$, $N$ köşeli kompakt bir küp kompleksi ve $\varphi \colon X \to S_\Gamma$ bir yerel izometri olsun. O zaman $X$, $S_\Gamma$'nın $N$ yapraklı bağlantılı bir $\bar S$ örtü uzayının bir alt kompleksidir. $\bar S$'nin bütün köşeleri $X$'tedir ve örtü dönüşümü $\varphi$'yi genişletir.
:::

::: figure fig:spcc-completion {fig=g17-spcc-completion width=1.0}
(a) $a, b, c$ yolu için iki kareden oluşan altı köşeli bir $X$ kompleksi; harfler ayrıtlarının üzerindedir. (b), (c), (d) Sırayla üç harf. Düz çizgili oklar $X$'tedir, kesikli oklar ise her en uzun yolu kapatır. Tek köşeden oluşan bir yol bir ilmek alır. Her harf, altı köşenin bir permütasyonu olur.
:::

::: proof
*Kısmi oklar.* $P$, $X$'in köşelerinin kümesi olsun. Bir $x$ harfi için, $x$ harfli bir ayrıt $p$'den $q$'ya gidiyorsa $\sigma_x(p) = q$ olsun. Yerel izometrinin birinci özelliği gereğince $\sigma_x$, $P$'nin bir parçasından $P$'ye bir dönüşümdür. Birebirdir ve tersi $\sigma_{x^{-1}}$'dir. $v \in V$ için $v$'nin okları döngüler ve yollar oluşturur. Bir *$v$-yolu*, $\sigma_v(p_{i-1}) = p_i$ olan ve döngü olmayan en uzun bir $p_0, \dots, p_k$ dizisidir. Bu yüzden $v$'nin hiçbir oku $p_0$'da bitmez ve hiçbir oku $p_k$'de başlamaz. $k = 0$ durumu, $v$'nin oku olmayan bir köşedir. Şöyle tanımlayalım:
$$ \tau_v(p) = \sigma_v(p) \ \text{ eğer bu tanımlıysa,} \qquad \tau_v(p_k) = p_0 \ \text{ her } v\text{-yolu için: } p_0, \dots, p_k . $$
O zaman $\tau_v$, $P$'nin bir permütasyonudur. $u$ ile $v$ bir ayrıtla bağlı olsun. $\tau_u\tau_v = \tau_v\tau_u$ olduğunu gösterelim.

*Kareler.* $x$, $u$ ya da $u^{-1}$ olsun; $y$ de $v$ ya da $v^{-1}$ olsun. $\sigma_x(p)$ ve $\sigma_y(p)$ tanımlıysa, ikinci özellik gereğince iki ayrıt bir karenin kenarlarıdır. Karşılıklı kenarların harfi aynıdır. Bu yüzden $\sigma_y\sigma_x(p)$ ve $\sigma_x\sigma_y(p)$ tanımlı ve eşittir.

*Yollardan yollara.* $O$, $v$'nin bir döngüsü ya da bir yolu olsun ve $\sigma_x(p)$ bir $p \in O$ için tanımlı olsun. Bir önceki adım gereğince $p$'nin $O$ içindeki komşuları için de tanımlıdır, dolayısıyla $O$'nun tamamında tanımlıdır ve $\sigma_x$, $v$'nin oklarını $v$'nin oklarına gönderir. Buna göre $\sigma_x(O)$ aynı bir $O'$ döngüsünün ya da yolunun içindedir. Aynısı $\sigma_{x^{-1}}$ ve $O'$ için de geçerlidir. Demek ki $\sigma_x \colon O \to O'$, okları her iki yönde koruyan birebir örten bir dönüşümdür. Bir yol aynı uzunlukta bir yola, ilk köşe ilk köşeye, son köşe son köşeye gönderilir. Böylece şunu buluruz:
$$ \sigma_x\tau_v = \tau_v\sigma_x \ \text{ şunun üzerinde: } O , \qquad \text{ve } \sigma_x \text{'in tanım kümesi şu kümelerin bir birleşimidir: } O . $$ {#eq:spcc-orbits}

*$u$'nun yeni okları.* $p_0, \dots, p_k$ bir $u$-yolu olsun. $x = u$ için @eq:spcc-orbits gereğince $\sigma_u\tau_v(p_{i-1}) = \tau_v(p_i)$ olur. $p_k$ köşesi $\sigma_u$'nun tanım kümesinde değildir. Bu tanım kümesi $O$ kümelerinin bir birleşimidir, bu yüzden $\tau_v(p_k)$'yi içermez. Aynı şekilde $\tau_v(p_0)$, $\sigma_{u^{-1}}$'in tanım kümesinde değildir. Demek ki $\tau_v(p_0), \dots, \tau_v(p_k)$ yine bir $u$-yoludur ve şu geçerlidir:
$$ \tau_u\tau_v(p_k) = \tau_v(p_0) = \tau_v\tau_u(p_k) . $$
Diğer bütün köşelerde $\tau_u = \sigma_u$'dur ve iddiayı @eq:spcc-orbits verir.

*Örtü.* @thm:pres-dyck gereğince $A_\Gamma$ grubu $P$ üzerinde sağdan $p \cdot v = \tau_v(p)$ ile etki eder. Her $p \in P$ ve $\Gamma$'nın her $\sigma$ kliği için bir $[0, 1]^\sigma$ küpü alın. Küpün, koordinatları $\varepsilon_v \in \{0, 1\}$ olan köşesini $p \cdot \prod_{v \in \sigma} v^{\varepsilon_v}$ köşesine yapıştırın; burada sıra önemli değildir. $v$ yönündeki yüzlerini, $\sigma \setminus \{v\}$ kliği için $p$'nin ve $p \cdot v$'nin küplerine yapıştırın. Bu bir $\bar S$ küp kompleksidir ve $p$'yi unutmak bir $\bar S \to S_\Gamma$ dönüşümü verir. $\bar S$'nin her köşesinde, $S_\Gamma$'nın bir küpünün her köşesinin tek bir yükseltmesi vardır. Demek ki dönüşüm, $|P| = N$ yapraklı bir örtü dönüşümüdür.

*Gömme.* $X$'in bir küpünün, ikişer ikişer bağlı $v \in \sigma$ harfleri ve ayrıtlarının $v^{-1}$ değil $v$ harfleriyle başladığı bir $p$ köşesi vardır. Bu küpü $\bar S$'nin $p$ ve $\sigma$ için olan küpüne gönderin. $X$'in aynı $p$ ve $\sigma$'ya sahip iki küpünün $p$'deki ayrıtları aynıdır, bu yüzden bu küpler eşittir, çünkü $p$'nin linki simpleksel bir komplekstir. Buna göre $X$, $\bar S$'nin bir alt kompleksidir. Bağlantılıdır ve bütün köşeleri içerir, bu yüzden $\bar S$ bağlantılıdır.
:::

Linkler üzerindeki görüntünün tam olması, karelerle ilgili adımda kullanıldı. Bu olmadan, kapatılmış okların değişmeli olması gerekmez.

## Bir elemanı bir alt gruptan ayırmak

$g$'yi $H$'den ayırmak için $g$'ye ait bir yol içeren bir komplekse ihtiyacımız vardır. Ayrıtları birbiri ardına ekleriz.

::: lemma lem:spcc-attach (Ayrıt eklemek)
$\varphi \colon X \to S_\Gamma$ bir yerel izometri ve $X$ kompakt olsun. $q$, $X$'in bir köşesi, $z$ de $q$'da $z$ harfli hiçbir ayrıtın başlamadığı bir harf olsun. O zaman $X$, $S_\Gamma$'ya $\varphi$'yi genişleten bir yerel izometrisi olan kompakt bir $X'$ küp kompleksinin bir alt kompleksidir. $X'$'te $z$ harfli bir ayrıt $q$'da başlar ve $X$, $X'$'ün bir deformasyon retraktıdır.
:::

::: proof
$X$'in, harflerinin hepsi $z$'ye bağlı olan küplerini bütün köşelerle birlikte alın. $Z$, bu alt komplekste $q$'nun bileşeni olsun. $Z \times [0, 1]$'i $X$'e $Z \times \{0\} = Z$ boyunca yapıştırın. Bu, $X'$'tür. $\{p\} \times [0, 1]$ ayrıtları $z$ harfini alır, $Z \times \{1\}$ içindeki ayrıtlar ise harflerini korur. $[0, 1]$'i $0$'a itmek $X'$'ü $X$'e büzer.

$X$'in $z$ harfli hiçbir ayrıtı $Z$'nin bir $p$ köşesinde başlamaz. Aksi hâlde bir önceki ispattaki karelerle ilgili adım, $Z$ içinde $p$'den $q$'ya giden bir yol boyunca, $q$'da böyle bir ayrıt verir. Ayrıca $z^{\pm1}$, $z$'ye bağlı değildir, bu yüzden $Z$'nin bir harfi değildir. Demek ki $X'$'ün her köşesinde farklı ayrıtların harfleri farklıdır.

Harfleri bağlı olan iki ayrıt $X'$'ün bir köşesinde başlasın. Her ikisi de $X$'teyse, $X$'in bir karesinin kenarlarıdır. Biri $p \in Z$'deki yeni ayrıtsa, diğeri $X$'in, harfi $z$'ye bağlı olan bir $f$ ayrıtıdır. Bu yüzden $f$, $Z$'dedir ve her ikisi $f \times [0, 1]$'in kenarlarıdır. Bir $(p, 1)$ köşesinde, $Z \times \{1\}$'in harfleri bağlı olan iki ayrıtı bir karenin kenarlarıdır, çünkü bu $X$'te geçerlidir ve kare $Z$'dedir. $p$'ye geri giden ayrıt ile bir $f \times \{1\}$ ayrıtı, $f \times [0, 1]$'in kenarlarıdır.

Yeni linkler bayrak kompleksidir: $(p, 1)$'in linki, $p$'nin $Z$'deki linki üzerinde bir konidir. $p$'nin $X'$'teki linki, $X$'teki linke böyle bir koninin eklenmiş hâlidir ve $p$'nin $Z$'deki linki, $X$'teki linkin bir tam alt kompleksidir.
:::

::: corollary cor:spcc-separable (Ayrılabilir alt gruplar)
$X$, $\varphi \colon X \to S_\Gamma$ yerel izometrisi olan kompakt bir küp kompleksi ve $x$ bir köşe olsun.

1. $H = \varphi_*\pi_1(X, x)$ alt grubu $A_\Gamma$'da ayrılabilirdir.
2. $A_\Gamma$ rezidüel sonludur. Bu yüzden alt gruplarının her biri rezidüel sonludur; örneğin kompakt bir özel küp kompleksinin temel grubu böyledir.
:::

::: proof
1\. $g \notin H$ olsun ve $w$, $g$'nin bir kelimesi olsun. $w$'yi $x$'ten başlayarak okuruz. Bir ayrıt eksikse onu @lem:spcc-attach ile ekleriz. Sonlu sayıda adımdan sonra, $S_\Gamma$'ya bir yerel izometrisi olan ve $x$'ten bir $y$ köşesine giden $w$ kelimeli bir ayrıt yolu içeren kompakt bir $Y \supseteq X$ kompleksi elde ederiz. $X$, $Y$'nin bir deformasyon retraktı olduğundan $\pi_1(Y, x)$'in görüntüsü hâlâ $H$'dir. $g \notin H$ olduğundan yol kapalı değildir, dolayısıyla $y \neq x$ olur. Şimdi $Y$'yi @thm:spcc-completion ile tamamlayın ve $K$, $A_\Gamma$'nın sonlu köşe kümesi üzerindeki etkisinde $x$'in sabitleyeni olsun. İndeksi sonludur. $H$'yi içerir, çünkü $Y$'deki ilmeklerin kelimeleri $x$'ten $x$'e götürür. Ayrıca $x \cdot g = y$'dir, bu yüzden $g \notin K$ olur.

2\. $X$ tek bir köşe olsun. O zaman $H = 1$ olur. Rezidüel sonlu bir grubun bir alt grubu, homomorfizmaların kısıtlanmasıyla, rezidüel sonludur.
:::

$X$'in evrensel örtüsü, $X_\Gamma$'nın, üzerinde $H$'nin kompakt bir bölümle etki ettiği dışbükey bir alt kompleksidir. Bu yüzden bu alt gruplara *dışbükey eşkompakt* denir. Serbest bir grupta sonlu üreteçli her alt grup bu türdendir.

::: example ex:spcc-free (Serbest gruplar)
$\Gamma$'nın hiç ayrıtı olmasın; o zaman $A_\Gamma = F_n$'dir ve $S_\Gamma$, $n$ çemberden oluşan bir bukettir. $H$ sonlu sayıda kelime tarafından üretilsin. Her kelime için, hepsi $x$'te başlayan birer kapalı yol alın. Aynı harfli iki ayrıt bir köşede başlıyorsa onları birbirine yapıştırın. $x$'teki kapalı yolların kelimeleri hâlâ $H$'yi verir, çünkü $e$'nin ucundan $e'$'nün ucuna atlayan bir yol bunun yerine, kelimesi $y^{-1}y$ olan $\bar e\,e'$ dolambacından geçebilir. Ayrıt sayısı azalır, bu yüzden bu işlem, yerel izometrinin birinci özelliğini taşıyan sonlu bir çizgeyle biter; ikinci özellik ise boştur. Demek ki serbest bir grubun sonlu üreteçli her alt grubu ayrılabilirdir.
:::

::: example ex:spcc-ab (Serbest grupta bir tamamlama)
$H = \langle a^2, b \rangle \leq F_2$ olsun. $X$ kompleksinin $0$ ve $1$ olmak üzere iki köşesi, $a$'nın $0 \to 1 \to 0$ okları ve $0$'da $b$ ilmeği vardır.

1. *$X$'in tamamlaması.* Yalnızca $b$'nin $1$'deki oku eksiktir. Bu ok bir ilmek olur, bu yüzden $\tau_a = (0\ 1)$ ve $\tau_b = \operatorname{id}$ olur. $0$'ın $K$ sabitleyeni, $a^{\pm1}$ harflerinin sayısı çift olan kelimelerden oluşur. İndeksi $2$'dir, $H$'yi içerir ve $ab$'yi içermez. Demek ki $ab \notin H$.
2. *$H$'nin indeksi sonsuzdur.* $k \neq l$ için indirgenmiş $a\,b^{k-l}a^{-1}$ kelimesi $X$'ten $1$ köşesinde çıkar. @cor:spcc-embedding gereğince $H$'de değildir, bu yüzden $Hab^k$ yan kümeleri farklıdır.
3. *Daha büyük bir indeks.* $aba^{-1}$ elemanı $H$'de değildir. Ama indeksi $2$ olan bir $K \geq H$ alt grubu normaldir ve $b$'yi içerir, bu yüzden $aba^{-1}$'i içerir. Kelimeyi okuruz: $a$ bizi $1$'e götürür; $b$'nin $1$'den $2$'ye bir okunu ve $a$'nın $3$'ten $2$'ye bir okunu ekleriz. Tamamlamada $\tau_a = (0\ 1)(2\ 3)$ ve $\tau_b = (1\ 2)$ olur. İndeksi $4$'tür ve kelime $0$'dan $3$'e götürür. En küçük indeks $3$'tür; bunun için $\tau_a = (0\ 1)$ ve $\tau_b = (1\ 2)$ alınır.
:::

::: check chk:spcc-completion
1. @fig:spcc-completion içindeki (b), (c) ve (d) resimlerinde üç permütasyonu devirlerin çarpımı olarak yazın. $a$ ile $b$'ninkilerin değişmeli olduğunu kontrol edin. $a$ ile $c$'ninkiler de değişmeli midir?
2. $X$, $a$ harfli tek ayrıttan oluşan bir yol ve $\Gamma$ tek bir köşe olsun. Tamamlama nedir?
:::
