---
title: Özel küp kompleksleri
source: content/G17-geometric-group-theory/11-cube-complexes/05-spcc-special.md
source_hash: "0a588374"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_\Gamma$'da hiperdüzlemler ile harfler aynı şeydir. Başka hangi küp komplekslerinde hiperdüzlemleri harf olarak kullanabiliriz? Haglund ve Wise, dört resmin ortaya çıkmaması gerektiğini buldu (@fig:spcc-pathologies).

::: figure fig:spcc-pathologies {fig=g17-spcc-pathologies width=1.0}
Yasak olan dört resim. (a) ve (b) resimlerinde aynı oku taşıyan ayrıtlar yapıştırılır. (a) Bir hiperdüzlem kendisiyle kesişir. (b) Bir hiperdüzlemin yalnız bir tarafı vardır. (c) Bir hiperdüzlem kendisine doğrudan teğet olur: iki paralel ayrıt aynı köşede, siyah noktada başlar. Oklar paralel ayrıtlardır. (d) İki hiperdüzlem bir karede kesişir ve siyah noktada teğet olur: orada, ortak bir kareyi sınırlamayan ayrıtları vardır. (c) resmindeki şeritte (d) kusuru da vardır.
:::

::: definition def:spcc-special (Özel küp kompleksi)
Pozitif olmayan eğrilikli bir $X$ küp kompleksi şu özellikleri taşıyorsa ona **özel küp kompleksi** (special cube complex) denir.

1. Hiçbir hiperdüzlem kendisiyle kesişmez.
2. Her hiperdüzlemin iki tarafı vardır.
3. Hiçbir hiperdüzlem kendisine doğrudan teğet olmaz: iki farklı paralel yönlü ayrıt hiçbir zaman aynı köşede başlamaz.
4. Hiçbir iki hiperdüzlem hem kesişip hem teğet olmaz. $H$ ile $K$ kesişsin ve $e$, $f$, sırasıyla $H$ ve $K$'ye dual olan ve aynı $x$ köşesinde başlayan yönlü ayrıtlar olsun. O zaman $e$ ile $f$, $x$'in linkinde birleştirilmiştir. Yani bunlar, bir köşesi $x$'te olan bir karenin kenarlarıdır.
:::

Bu, [@haglundwise2008, Tanım 3.2] tanımıdır; orada kullanılan ad “A-special” biçimindedir. $H$'nin bir ayrıtı, paralel bir ayrıtın başladığı yerde bitebilir. Bu, *dolaylı* bir kendine teğetliktir ve buna izin verilir.

::: example ex:spcc-special-salvetti (Salvetti kompleksi özeldir)
$S_\Gamma$'nın bir karesinde karşılıklı kenarlar, aynı yönü taşıyan aynı ilmektir. Bu yüzden yönlü $v$ ilmeği yalnızca kendisine paraleldir ve her $v \in V$ için bir hiperdüzlem vardır. Bir $uv$ ayrıtının karesinin kenarları, $u \neq v$ olmak üzere $u$ ve $v$'dir; bu, 1'i verir. Ayrıca $v$, $\bar v$'ye paralel değildir; bu, 2'yi verir. $v$'nin başka paralel ayrıtı olmadığından 3 de sağlanır. $u$ ve $v$'nin hiperdüzlemleri kesişiyorsa $uv$, $\Gamma$'nın bir ayrıtıdır. Dört $u^{\pm}, v^{\pm}$ ikilisinin hepsi bu ayrıtın karesinin köşeleridir; bu, 4'ü verir. Ayrıca $v$ ilmeği başladığı yerde biter, bu yüzden dolaylı kendine teğetlikler ortaya çıkar.
:::

$a\,a\,b\,b$ kelimesiyle verilen Klein şişesi, @ex:spcc-klein gereğince özel değildir.

## Yerel izometriler

Bir *kübik dönüşüm* $\varphi \colon Y \to X$, $Y$'nin her küpünü $X$'in aynı boyutlu bir küpünün üzerine bir izometriyle örten olarak gönderir. Bir $y$ köşesindeki yönlü ayrıtları $\varphi(y)$'deki yönlü ayrıtlara gönderir.

::: definition def:spcc-local-isometry (Yerel izometri)
$X$ ve $Y$ pozitif olmayan eğrilikli küp kompleksleri olsun. Bir $\varphi \colon Y \to X$ kübik dönüşümü, $Y$'nin her $y$ köşesi için aşağıdaki iki özelliği taşıyorsa ona **küp komplekslerinin yerel izometrisi** (local isometry of cube complexes) denir:

1. $y$'de başlayan yönlü ayrıtlar birbirinden farklıysa görüntüleri de farklıdır;
2. $e$ ve $f$, $y$'de başlıyorsa ve görüntüleri $\varphi(y)$'nin linkinde birleştirilmişse, $e$ ile $f$ de $y$'nin linkinde birleştirilmiştir.
:::

Yani $y$'nin linki, $\varphi(y)$'nin linkinin dolu bir alt kompleksi üzerine birebir olarak gönderilir. Ad, böyle bir dönüşümün küçük uzaklıkları korumasından gelir. Biz yalnızca bu iki özelliği kullanırız. Örtü dönüşümleri yerel izometrilerdir; dolu bir alt çizge için $S_\Delta \to S_\Gamma$ içerme dönüşümü de öyledir.

Hedef $S_\Gamma$ olduğunda bir kübik dönüşüm bir etiketlemedir. $Y$'nin her yönlü ayrıtı bir harf alır ve $\bar e$ ters harfi alır. Bir karenin karşılıklı kenarları aynı harfi, ardışık kenarları ise birleştirilmiş harfler taşır. Tersine, böyle bir etiketleme bir dönüşüm verir: bir $n$-küpün yönlerinin ikişer ikişer birleştirilmiş $n$ harfi vardır, bu yüzden küpün bir görüntüsü vardır. O zaman iki özellik şunu söyler:

- her köşede, verilen bir harfle en çok bir ayrıt başlar;
- bir köşede birleştirilmiş harflerle başlayan iki ayrıt bir karenin kenarlarıdır.

::: theorem thm:spcc-special (Haglund ve Wise)
$X$, sonlu sayıda hiperdüzlemi olan pozitif olmayan eğrilikli bir küp kompleksi olsun. $\Gamma$, köşeleri $X$'in hiperdüzlemleri olan ve iki hiperdüzlemin ancak ve ancak kesişiyorlarsa birleştirildiği çizge olsun.

1. $X$ özelse bir $X \to S_\Gamma$ yerel izometrisi vardır.
2. Bir sonlu $\Gamma'$ çizgesi için $X$'ten $S_{\Gamma'}$'ne bir yerel izometri varsa $X$ özeldir.
:::

::: proof
1\. @def:spcc-special içindeki özellik 2 gereğince, bir $H$ hiperdüzlemine dual olan yönlü ayrıtlar iki paralel ayrıt sınıfı oluşturur ve yönü ters çevirmek sınıfı değiştirir. Her $H$ için bir sınıf seçelim. Bu sınıfın ayrıtları $H$ harfini, tersleri de $H^{-1}$ harfini alır. Bir karenin karşılıklı kenarları aynı harfi taşır. Bir karenin ardışık kenarları, kesişen hiperdüzlemlere dualdir. Bunlar özellik 1 gereğince farklıdır, dolayısıyla $\Gamma$'da birleştirilmiştir. Bu, bir $\varphi \colon X \to S_\Gamma$ kübik dönüşümü verir.

Aynı harfi taşıyan iki ayrıt $x$'te başlıyorsa bunlar paraleldir, dolayısıyla özellik 3 gereğince eşittir. Birleştirilmiş harfler taşıyan iki ayrıt $x$'te başlıyorsa hiperdüzlemleri kesişir, dolayısıyla özellik 4 gereğince bir karenin kenarlarıdır. O hâlde $\varphi$ bir yerel izometridir.

2\. Harfleri $S_{\Gamma'}$'nden alalım. Paralel ayrıtlar aynı harfi taşır. Bir karenin ardışık kenarları birleştirilmiş harfler taşır ve bu harfler $\Gamma'$'nün farklı köşelerine aittir. Demek ki bu kenarlar aynı hiperdüzleme dual değildir; bu, özellik 1'dir. Bir harf kendi tersi değildir; bu, özellik 2'yi verir. Bir köşede başlayan iki farklı ayrıt farklı harfler taşır; bu, özellik 3'ü verir. $H$ ile $K$ kesişiyorsa harfleri birleştirilmiştir, çünkü bu, kesiştikleri karede geçerlidir. Demek ki onlara dual olan ve bir köşede başlayan iki ayrıt bir karenin kenarlarıdır; bu, özellik 4'tür.
:::

Şimdi grupları karşılaştıralım. $X$'teki bir ilmek bir ayrıt yoluna deforme edilebilir ve bu yol boyunca okunan harfler ilmeğin $A_\Gamma$'daki görüntüsünü verir.

::: lemma lem:spcc-lift (Kelimeler üzerindeki hamleler yükselir)
$\varphi \colon X \to S_\Gamma$ bir yerel izometri olsun ve $p$, $X$'te kelimesi $w$ olan bir ayrıt yolu olsun. $w'$, $w$'den bir yer değiştirme ya da bir sadeleşme ile elde ediliyorsa, kelimesi $w'$ olan, uçları aynı olan ve $p$'ye homotop olan bir ayrıt yolu vardır.
:::

::: proof
$p$ önce $e$'den, sonra $f$'den geçsin; bunların harfleri $x$ ve $y$ olsun ve $q$ aralarındaki köşe olsun. $\bar e$ ve $f$ ayrıtları $q$'da $x^{-1}$ ve $y$ harfleriyle başlar.

$x$ ile $y$ birleştirilmiş olsun. O zaman $\bar e$ ve $f$ bir karenin kenarlarıdır. $e, f$ yerine bu karenin öbür iki kenarını koyalım. Karşılıklı kenarlar aynı harfleri taşır, bu yüzden yeni kelime $y\,x$'tir. Şimdi $y = x^{-1}$ olsun. O zaman $\bar e$ ve $f$, $q$'da aynı harfle başlar, dolayısıyla $f = \bar e$ olur ve ikisini de silebiliriz.
:::

::: corollary cor:spcc-embedding (Gömme)
$\varphi \colon X \to S_\Gamma$ bir yerel izometri ve $x$, $X$'in bir köşesi olsun. O zaman $\varphi_* \colon \pi_1(X, x) \to A_\Gamma$ birebirdir. Bir $g$ elemanı ancak ve ancak $g$'nin bir indirgenmiş kelimesi $x$'teki kapalı bir ayrıt yolunun kelimesi ise görüntüdedir ve o zaman $g$'nin her indirgenmiş kelimesi böyledir.

Demek ki sonlu sayıda hiperdüzlemi olan, örneğin kompakt olan, bir özel küp kompleksinin temel grubu bir dik açılı Artin grubunun alt grubudur. Bu grubun burulması yoktur.
:::

::: proof
$x$'teki kapalı bir ayrıt yolunun kelimesi $w$ olsun ve $A_\Gamma$'da $w = 1$ olsun. @thm:spcc-normal-form gereğince yer değiştirmeler ve sadeleşmeler $w$'den boş kelimeye götürür. @lem:spcc-lift gereğince yol, sabit yola homotoptur. $g$ kapalı bir yolun görüntüsüyse aynı hamleler, kelimesi $g$'nin bir indirgenmiş kelimesi olan kapalı bir yol verir. Yeni yer değiştirmeler bütün indirgenmiş kelimeleri verir. Son iddia, @thm:spcc-special ve @cor:spcc-subgroups sonuçlarından çıkar.
:::

İspat hiçbir uzaklık kullanmaz. Pozitif olmayan eğrilikli küp kompleksleri arasındaki genel bir yerel izometri de gruplar üzerinde birebirdir. Bunun ispatı @thm:catz-cartan-hadamard teoremini kullanır, çünkü bir CAT(0) uzayında yerel jeodezikler jeodeziktir.

::: example ex:spcc-genus-two (Cinsi 2 olan bir yüzey)
$\Theta$, iki köşesi ve bunların arasında üç ayrıtı olan çizge olsun. $\Theta \times \Theta$'da $1, 3, 5$ birinci çarpanın, $2, 4, 6$ ise ikinci çarpanın ayrıtları olsun. $1 \times 2$, $3 \times 2$, $3 \times 4$, $5 \times 4$, $5 \times 6$ ve $1 \times 6$ karelerini, yani altı kareyi alalım; bunlar $6$ modülüne göre $i$ ve $i + 1$'dir (@fig:spcc-special). Bu kareler $\Theta \times \Theta$'nın $4$ köşesinin hepsini ve $12$ ayrıtının hepsini içerir.

Her köşede, her $i$ için bir tane olmak üzere altı ayrıt başlar ve $i$, $i + 1$ ile birleştirilmiştir. Demek ki link, altı ayrıtlı bir ilmektir. O hâlde kareler, pozitif olmayan eğrilikli ve $\chi(X) = 4 - 12 + 6 = -2$ olan bir kapalı $X$ yüzeyi oluşturur. Her kareyi iki çarpanın sıralarıyla yönlendirelim. Komşu iki kare karşıt yönlendirmeler alır, bu yüzden yönlendirmeleri ikinci, dördüncü ve altıncı karede değiştirelim. Yüzey yönlendirilebilirdir ve cinsi $2$'dir.

$i$ numaralı iki ayrıt paraleldir, bu yüzden altı hiperdüzlem $H_1, \dots, H_6$ vardır ve hepsi uzunluğu $2$ olan çemberlerdir. Burada $H_i$ ile $H_{i+1}$ kesişir. @def:spcc-special içindeki bütün koşullar sağlanır, çünkü her $H_i$'nin verilen bir köşede başlayan yalnız bir ayrıtı vardır ve $i$, $i + 1$ her linkte birleştirilmiştir. Demek ki $\Gamma$ altı köşeli döngüdür ve yüzeyin grubu $A_\Gamma$'nın bir alt grubudur.
:::

::: figure fig:spcc-special {fig=g17-spcc-special width=1.0}
(a) @ex:spcc-genus-two içindeki altı kare, basamaklı bir sıra hâlinde. Sayılar ayrıtları adlandırır; aynı sayıyı ve aynı oku taşıyan ayrıtlar yapıştırılır. Renkli çizgiler hiperdüzlemlerdir. (b) Hiperdüzlemlerin kesişme çizgesi altı köşeli bir döngüdür.
:::

Kompakt bir $X$ küp kompleksinin bir sonlu örtüsü özelse $X$'e *sanal özel* denir. O zaman $\pi_1(X)$'in, bir dik açılı Artin grubunun alt grubu olan sonlu indeksli bir alt grubu vardır.

::: check chk:spcc-special
1. Bir simit, $[a, b]$ kelimesini taşıyan bir karedir. Bu simit özel midir ve $\Gamma$ nedir?
2. Bir çizgede (boyutu $1$ olan bir küp kompleksinde) dört koşuldan hangileri bozulabilir? @thm:spcc-special sonlu bir çizge için hangi $A_\Gamma$ grubunu verir?
:::
