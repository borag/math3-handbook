---
title: Hiperdüzlemler
source: content/G17-geometric-group-theory/11-cube-complexes/03-spcc-hyperplanes.md
source_hash: "d601f3e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küpte her ayrıtın paralel ayrıtları vardır. Onları küpten küpe izleriz.

Yönlendirilmiş iki ayrıt, bir karenin aynı yönlü karşı kenarlarıysa o karede *karşılıklıdır*. $X$'in yönlendirilmiş iki $e$ ve $e'$ ayrıtına, $e_{i-1}$ ile $e_i$'nin $X$'in bir karesinde karşılıklı olduğu bir $e = e_0, e_1, \dots, e_k = e'$ dizisi varsa *paralel* denir. $[0, 1]^n$'nin bir *orta küpü*, bir $i$ için $x_i = \frac12$ olan noktaların kümesidir. Bu, $n - 1$ boyutlu bir küptür ve $i$ yönündeki ayrıtlarla onların orta noktalarında kesişir.

::: definition def:spcc-hyperplane (Hiperdüzlem)
$e$, $X$'in bir ayrıtı olsun. $X$'in küplerinin, $e$'ye ya da $\bar e$'ye paralel bir ayrıtla kesişen bütün orta küplerinin birleşimine $X$ **küp kompleksinin hiperdüzlemi** (hyperplane of a cube complex) denir; bu hiperdüzlem $e$'ye *dual*dir. Bir kenarı $H$'ye, sonraki kenarı $K$'ye dual olan bir kare varsa $H \neq K$ hiperdüzlemleri *kesişir*. Ardışık iki kenarı bir hiperdüzleme dual olan bir kare varsa bu hiperdüzlem *kendisiyle kesişir*. Bir hiperdüzleme dual olan hiçbir yönlendirilmiş ayrıt kendi tersine paralel değilse bu hiperdüzlemin *iki yanı vardır*.
:::

Bir küpün herhangi iki yönü bir kare gerer, bu yüzden kareler bütün kesişmeleri görür. Bir hiperdüzlem de yine küplerin yapıştırılmasıyla oluşur. Bir ayrıt yolu, $H$'ye dual bir ayrıttan her geçişinde $H$'yi *geçer*.

::: example ex:spcc-klein (Simit ve Klein şişesi)
1. $a\,b\,a^{-1}b^{-1}$ kelimeli simidin, $a$'ya ve $b$'ye dual olan iki hiperdüzlemi vardır. Her biri bir çemberdir ve bunlar kesişir.
2. $a\,a\,b\,b$ kelimeli Klein şişesinde birinci kenar üçüncü kenarın karşısındadır ve sınır boyunca iki yön birbirine terstir. Dolayısıyla $a$, $\bar b$'ye paraleldir; ikinci ve dördüncü kenar da aynı sonucu verir. Bir tane hiperdüzlem vardır. İki yanı vardır, çünkü $a$ yalnızca $\bar b$'ye paraleldir. Kendisiyle kesişir, çünkü karenin ilk iki kenarının her ikisi de ona dualdir.
:::

İlmeksiz bir uzayda bir hiperdüzlem kendisine geri dönemez.

::: theorem thm:spcc-hyperplanes (Sageev)
$X$, basit bağlantılı ve pozitif olmayan eğrilikli bir küp kompleksi olsun.

1. Hiçbir hiperdüzlem kendisiyle kesişmez, her hiperdüzlemin iki yanı vardır ve her $H$ hiperdüzlemi için $X \setminus H$ kümesinin tam olarak iki bileşeni vardır.
2. Bir ayrıt yolu, uçları aynı olan bütün ayrıt yolları arasında en küçük uzunluğa ancak ve ancak her hiperdüzlemi en çok bir kez geçiyorsa sahiptir.
:::

Bu teoremi ispatsız veriyoruz. Teorem Sageev'e aittir [@sageev1995], başka bir ispat da şuradadır: [@farley2016, Teorem 1.1 ve Önerme 5.5]. Dolayısıyla $x$'ten $y$'ye giden en kısa bir yolun ayrıt sayısı, $x$'i $y$'den ayıran hiperdüzlemlerin sayısıdır (@fig:spcc-hyperplanes). Ağaçlarda ve iki ağacın çarpımlarında kısa bir ispat vardır.

::: figure fig:spcc-hyperplanes {fig=g17-spcc-hyperplanes width=0.95}
$2$ boyutlu, basit bağlantılı bir küp kompleksi ve hiperdüzlemleri (renkli çizgiler). $x$'ten $y$'ye giden kalın ayrıt yolunun $7$ ayrıtı vardır ve bu yol $7$ farklı hiperdüzlemi geçer, dolayısıyla olabildiğince kısadır. Kesikli yolun $9$ ayrıtı vardır ve bu yol bir hiperdüzlemi iki kez geçer.
:::

::: proposition prop:spcc-trees (Ağaçlar ve iki ağacın çarpımları)
@thm:spcc-hyperplanes, $X$ bir ağaçsa geçerlidir; iki ağaç için $X = T_1 \times T_2$ ise de geçerlidir.
:::

::: proof
$X$ bir ağaç olsun. Hiç kare yoktur, bu yüzden bir $e$ ayrıtına dual olan hiperdüzlem bu ayrıtın orta noktasıdır. Bu nokta olmadan ağaç iki bileşene ayrılır. $e\bar e$ biçiminde bir geri dönüş içermeyen bir ayrıt yolu, geri dönüşler farkıyla, aynı uçlara sahip biricik ayrıt yoludur. Hiçbir ayrıttan iki kez geçmez ve en kısadır. Geri dönüş içeren bir yol en kısa değildir ve $e$'nin orta noktasını iki kez geçer.

$X = T_1 \times T_2$ olsun. Kareler, $T_1$'in bir $e$ ayrıtı ile $T_2$'nin bir $f$ ayrıtının $e \times f$ çarpımlarıdır. Böyle bir karede, $f$'nin iki ucu $y, y'$ için $e \times \{y\}$ ve $e \times \{y'\}$ karşılıklıdır. $T_2$ bağlantılı olduğundan, yönlendirilmiş $e \times \{y\}$ ayrıtına paralel olan ayrıtlar, $T_2$'nin bütün $z$ köşeleri için aynı yönlü $e \times \{z\}$ ayrıtlarıdır. $m_e$, $e$'nin orta noktası olsun. Dolayısıyla hiperdüzlemler $\{m_e\} \times T_2$ ve $T_1 \times \{m_f\}$ kümeleridir. Her birinin iki yanı vardır ve hiçbiri kendisiyle kesişmez. $\{m_e\} \times T_2$'nin tümleyeni $(T_1 \setminus m_e) \times T_2$ kümesidir ve iki bileşeni vardır.

$p$, $(x, y)$'den $(x', y')$'ye giden bir ayrıt yolu olsun. $p$'nin $T_1$ yönündeki ayrıtları, $T_1$'de $x$'ten $x'$'ne giden bir $p_1$ ayrıt yolu oluşturur. Ötekiler $T_2$'de $y$'den $y'$'ne giden bir $p_2$ yolu oluşturur. $p$'nin uzunluğu $p_1$ ile $p_2$'nin uzunluklarının toplamıdır ve $p_1$, $p_2$ bu uçlara sahip herhangi iki yol olabilir. Dolayısıyla $p$, ancak ve ancak $p_1$ ve $p_2$ en kısa ise en kısadır. İlk kısma göre bu, ancak ve ancak $p_1$ her $e$ ayrıtından, $p_2$ de her $f$ ayrıtından en çok bir kez geçiyorsa geçerlidir. Ama $p$ yolu $\{m_e\} \times T_2$'yi, $p_1$'in $e$'den geçtiği kadar geçer.
:::

Hiperdüzlemler gruplardan küp komplekslerine de götürür. $G$ sonlu üreteçli bir grup, $H$ de bir alt grubu olsun; öyle ki $H$'nin bir komşuluğu $G$'nin Cayley çizgesini iki büyük parçaya kessin. Sageev böyle alt gruplardan, $G$'nin üzerinde etki ettiği bir CAT(0) küp kompleksi kurdu; bu komplekste kesimlerin ötelemeleri hiperdüzlemlere dönüşür [@sageev1995]. Kısım 11.7 bu türden bir kompleks kullanır.

::: check chk:spcc-hyperplanes
1. Köşeleri $\mathbb{Z}^2$'de olan $\mathbb{R}^2$ düzlemi iki ağacın çarpımıdır. Hiperdüzlemleri nelerdir ve kaç tanesi $(0, 0)$'ı $(3, -2)$'den ayırır?
2. Bir Möbius şeridi, $a\,b\,a\,c$ kelimeli bir karedir. Hiperdüzlemlerini bulun. Hangisinin yalnız bir yanı vardır?
:::
