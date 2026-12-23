---
title: "Bir galeri"
source: content/G13-schemes/02-spectrum-of-a-ring/06-aff-gallery.md
source_hash: "6aaa2084"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sekiz afin şema

@fig:aff-gallery sekiz spektrum çizer ve tablo onların noktalarını verir. Tabloda $R$, kesirler cismi $K$ ve kalan sınıfı cismi $k_R$ olan bir [[discrete-valuation-ring|ayrık değerleme halkasıdır]], örneğin $\mathbb{Z}_{(p)}$; $k$ ise bir cisimdir.

::: figure fig:aff-gallery {fig=g13-aff-gallery width=0.95}
Sekiz spektrum. Dolu bir nokta bir kapalı noktadır, içi boş bir nokta kapalı olmayan bir noktadır. Bir noktadaki geniş bir çubuk, sapının sıfırdan farklı nilpotent elemanları olduğu anlamına gelir. Son resimde çizgiler bir noktadan özelleşmelerine gider: düzlemin jenerik noktası, orijinden geçen sonsuz sayıda eğriden üçü ve orijin.
:::

| halka | noktalar | kalan sınıfı cisimleri | nilpotent fonksiyonlar |
| --- | --- | --- | --- |
| $k$ | bir | $k$ | yalnızca $0$ |
| $k[\varepsilon]$ | bir | $k$ | bütün $b\varepsilon$'lar |
| $R$ | bir kapalı, bir açık | $k_R$ ve $K$ | yalnızca $0$ |
| $\mathbb{Z}$ | $(p)$ ve $(0)$ | $\mathbb{F}_p$ ve $\mathbb{Q}$ | yalnızca $0$ |
| $\mathbb{Z}[i]$ | $(\pi)$ ve $(0)$ | sonlu cisimler ve $\mathbb{Q}(i)$ | yalnızca $0$ |
| $\mathbb{Z}/12$ | iki, ikisi de hem açık hem kapalı | $\mathbb{F}_2$ ve $\mathbb{F}_3$ | $0$ ve $6$ |
| $k[x] \times k$ | bir doğru ve bir nokta daha | doğrununkiler ve $k$ | yalnızca $0$ |
| $k[x, y]_{(x, y)}$ | orijin, eğriler, jenerik nokta | $k$, eğrilerin fonksiyon cisimleri, $k(x, y)$ | yalnızca $0$ |

*Bir ayrık değerleme halkası.* Asallar maksimal ideal ve $(0)$'dır. Açık kümeler, halkaları $0$, $K$ ve $R$ olan $\varnothing$, $\{\eta\}$ ve bütün uzaydır. Bu uzay pürüzsüz bir eğrinin küçük bir parçasıdır: tek bir $s$ noktası ve jenerik nokta.

*Tam sayılar ve Gauss tam sayıları.* İki halka da esas ideal bölgesidir ve $\pi$ Gauss asalları @thm:ufd-gaussian-primes teoreminde listelenmiştir. Boş olmayan bir açık küme sonlu sayıda kapalı noktayı dışarıda bırakır. $\operatorname{Spec}\mathbb{Z}$'nin $(p)$'deki sapı $\mathbb{Z}_{(p)}$, $(0)$'daki sapı $\mathbb{Q}$'dur.

*Bir Artin halkası.* @thm:rcrt-crt gereğince $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$'tür. Spektrum iki noktadır ve her biri açıktır. Halkaları $\mathbb{Z}/4$ ve $\mathbb{Z}/3$ saplarıdır (@prop:lclz-z12). Genel olarak bir Artin halkası, yerel Artin halkalarının sonlu bir çarpımıdır (@thm:nart-structure). Demek ki spektrumu ayrık topolojili sonlu bir kümedir ve her nokta kendi yerel halkasını taşır.

*Bir çarpım.* $k[x] \times k$'nin $e = (1, 0)$ elemanı bir idempotenttir, dolayısıyla uzay bağlantılı değildir (@prop:lrs-idempotents). @exr:aff-product alıştırmasında herhangi iki halka için ispatladığınız gibi, bir doğru ile bir noktanın ayrık birleşimidir. Boş olmayan sonsuz sayıda afin şemanın ayrık birleşimi afin değildir, çünkü kuazi kompakt değildir.

*Bir noktanın yakınında bir düzlem.* $A = k[x, y]_{(x, y)}$'nin asalları, $k[x, y]$'nin $(x, y)$'nin içindeki asallarıdır (@thm:lclz-prime-correspondence). Bunlar $(0)$, $f$ indirgenemez ve $f(0, 0) = 0$ olan $(f)$ asalları ve $(x, y)$'dir. Demek ki bu uzayın tek bir kapalı noktası vardır ve boş olmayan her kapalı küme onu içerir. Orijinden geçen eğriler oradadır, ama öteki kapalı noktalarının hiçbiri orada değildir.

## Afin olmayan bir açık küme

Her $D(f)$ temel açık kümesi bir afin şemadır. $k$ üzerindeki doğruda her açık küme bir $D(f)$'dir, çünkü bütün idealler esastır. Şimdi $U$, orijini çıkarılmış düzlem olsun. $x$ ve $y$'nin ikisini de yalnızca orijin içerdiğinden, $D(x)$ ve $D(y)$'nin birleşimidir (@fig:aff-punctured). Bir rasyonel fonksiyonun kutupları bütün bir eğri boyuncadır ve bir eğri orijine sığmaz. Bu yüzden $U$ üzerindeki bütün fonksiyonların polinom olmasını bekleriz.

::: figure fig:aff-punctured {fig=g13-aff-punctured width=0.95}
İki temel açık kümenin birleşimi olarak, orijini çıkarılmış düzlem. $D(x)$ üzerindeki fonksiyonların paydası $x$'in bir kuvveti, $D(y)$ üzerindekilerin paydası $y$'nin bir kuvveti olabilir. Birleşim üzerindeki bir fonksiyon iki halkadadır ve o zaman paydası yoktur.
:::

::: proposition prop:aff-punctured (Delinmiş düzlem afin değildir) {lean="none: the proof is long and is left to a later pass"}
$k$ bir cisim, $X = \operatorname{Spec} k[x, y]$, $o$ noktası $(x, y)$ ve $U = X \setminus \{o\}$, $\mathcal{O}_U = \mathcal{O}_X|_U$ demetiyle birlikte olsun.

1. $k[x, y] = \Gamma(X, \mathcal{O}_X) \to \Gamma(U, \mathcal{O}_U)$ kısıtlaması bir izomorfizmadır.
2. $U$ bir afin şema değildir.
:::

::: proof
$x$ ve $y$'yi içeren bir asal, $(x, y)$ maksimal idealidir. Demek ki $\{o\}$ kapalı kümesi $V(x, y)$'dir ve $U = D(x) \cup D(y)$'dir.

1. Demet koşulu gereğince $U$ üzerindeki bir fonksiyon, $D(x)$ üzerindeki bir $g$ fonksiyonu ile $D(y)$ üzerindeki, $D(xy)$'ye kısıtlaması aynı olan bir $h$ fonksiyonunun ikilisidir. $k[x, y]_{xy}$ halkasının $k$ üzerindeki bir tabanı, $i, j \in \mathbb{Z}$ olan $x^iy^j$ tek terimlileridir. $k[x, y]_x$ alt halkası $j \ge 0$ olan tek terimlilerle, $k[x, y]_y$ ise $i \ge 0$ olanlarla gerilir. Demek ki $k[x, y]_{xy}$'deki $g = h$, $i \ge 0$ ve $j \ge 0$ olan tek terimlilerin gerdiği uzaydadır ve bu $k[x, y]$'dir. Bu yüzden $U$ üzerindeki her fonksiyon bir polinomun kısıtlamasıdır. Kısıtlaması aynı olan iki polinom, $k[x, y]$'yi içeren $k[x, y]_{xy}$'de eşittir, dolayısıyla eşittir.

2. $U$'nun bir afin şema olduğunu varsayalım. $j : U \to X$ içermesi afin şemaların bir morfizmasıdır ve global fonksiyonlar üzerinde birinci maddedeki kısıtlamadır, yani bir izomorfizmadır. @cor:aff-duality gereğince $j$ bir izomorfizmadır ve o zaman noktalar üzerinde birebir örtendir. Ama $o$, $U$'da değildir. Bu bir çelişkidir.
:::

$U$'nun fonksiyonlar halkası bütün düzlemin halkasıdır ve bu halkanın $\operatorname{Spec}$'i orijini geri koyar: @cor:aff-canonical-map içindeki $u_U$ kanonik dönüşümü $U \to X$ içermesidir. G7'de aynı akıl yürütme, delinmiş düzlemin bir afin varyete olmadığını gösterdi (@prop:mrat-punctured). @exr:aff-punctured-ring alıştırmasında aynısını keyfî bir $A$ halkası üzerinde yaparsınız.

Bir afin şema üzerinde, ortak sıfırı olmayan fonksiyonlar birim ideali üretir. $U$ üzerinde $x$ ve $y$ fonksiyonlarının ortak sıfırı yoktur, ama $1 = cx + dy$'nin $c, d \in k[x, y]$ ile çözümü yoktur. G14 bunun geçersiz oluşunu kohomoloji gruplarıyla ölçer.

::: check chk:aff-gallery
1. $\operatorname{Spec}\mathbb{Z}/30$'un ve $\operatorname{Spec} k[x]/(x^2(x - 1))$'in noktalarını ve açık kümelerini bulun. Sıfırdan farklı nilpotent fonksiyonlar nerededir?
2. $V(xy)$ kapalı kümesi çıkarılmış $\operatorname{Spec} k[x, y]$'nin afin olduğunu gösterin ve halkasını bulun.
3. @prop:aff-punctured önermesinin 1. maddesini doğru için, yani $D(x) \subseteq \operatorname{Spec} k[x]$ için tekrarlarsanız hangi halkayı elde edersiniz?
4. $\operatorname{Spec}\mathbb{Z}[x]$'te $D(2)$ ve $D(3)$'ün birleşimi bir afin şema mıdır?
:::
