---
title: Silindirin hacmi
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/04-cyl-cylinder-volume.md
source_hash: "f455e9a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir konserve kutusu, bir su borusu, bir madenî para ve yuvarlak bir kule birer silindirdir. Bu kısımda Cavalieri ilkesiyle bir silindiri bir kutuyla karşılaştıracak ve hacmini bulacağız.

## Silindirin parçaları

Bir [[cylinder|silindir]]in paralel düzlemlerde duran ve eş iki daire olan iki ucu ile bunları birleştiren eğri bir yanal yüzeyi vardır. Silindirin $r$ yarıçapı, uçlardan birinin yarıçapıdır. İki ucun merkezlerinden geçen doğruya eksen denir. $h$ yüksekliği, iki ucun düzlemleri arasındaki uzaklıktır ve bu düzlemlere dik olarak ölçülür.

@fig:cyl-parts-cylinder (a) içindeki gibi dik bir silindirde eksen uçlara diktir. O zaman yükseklik eksenin uzunluğudur. (b) içindeki gibi eğik bir silindirde eksen eğiktir ve yükseklik ana doğrudan kısadır.

::: figure fig:cyl-parts-cylinder {fig=s12-cyl-parts-cylinder width=0.8}
(a) Yarıçapı $r$ ve yüksekliği $h$ olan dik bir silindir. Kesikli eksen iki ucun merkezlerini birleştirir. (b) Eğik bir silindir. $h$ yüksekliği, üst uçtan alt ucun düzlemine dik olarak ölçülen uzaklıktır.
:::

Silindir bir prizma değildir, çünkü uçları çokgen değildir. Ama kesitleri bir prizmanın kesitleri gibi davranır. Uçlara paralel bir düzlem silindiri, @fig:cyl-cross-section (b) içinde gördüğünüz gibi, uçlar gibi yarıçapı $r$ olan bir dairede keser. Nedeni @prop:cyl-same-section içindeki ile aynıdır: kesit, alt uca tek bir öteleme uygulanarak elde edilen bir kopyadır.

## Dairenin alanı, bir kez daha

S7, Bölüm 9'da yarıçapı $r$ olan bir daireyi birçok eş daire dilimine kesmiş ve bunları, uçları sırayla yukarı ve aşağı bakacak biçimde @fig:cyl-disc (a) içindeki gibi yan yana dizmiştiniz. Dilimler, hemen hemen bir dikdörtgen olan bir şekil oluşturur. Yüksekliği $r$, uzunluğu çemberin uzunluğunun yarısı olan $\pi r$'dir. Dilim sayısı arttıkça şekil dikdörtgene yaklaşır. Böylece @prop:disc-area içinde söylendiği gibi dairenin alanı $\pi r \times r = \pi r^2$ olur.

::: figure fig:cyl-disc {fig=s12-cyl-disc width=0.9}
(a) Yarıçapı $r$ olan bir daire 16 dilime kesilince uzunluğu $\pi r$, yüksekliği $r$ olan, hemen hemen bir dikdörtgen oluşur. (b) Yarıçapı $r$ olan bir silindir ile tabanı $\pi r \times r$ boyutlarında bir dikdörtgen olan bir kutu aynı zemin üzerinde durur ve yükseklikleri aynıdır. Bir düzlem ikisini de alanı $\pi r^2$ olan şekillerde keser (koyu).
:::

## Hacim

::: theorem thm:cyl-cylinder-volume (Silindirin hacmi)
Yarıçapı $r$ ve yüksekliği $h$ olan bir **silindirin hacmi** şudur:
$$V = \pi r^2 h.$$
Bu, dik ve eğik silindirler için doğrudur.
:::

::: proof
Silindiri bir ucu üzerinde, bir zemine oturtun. Yanına, yüksekliği $h$ olan ve tabanı $\pi r \times r$ boyutlarında bir dikdörtgen olan @fig:cyl-disc (b) içindeki gibi bir kutu koyun. Zemine paralel ve zeminle $h$ yüksekliği arasında kalan her düzlem silindiri, alanı $\pi r^2$ olan, yarıçapı $r$ olan bir dairede keser. Kutuyu ise $\pi r \times r$ boyutlarında, alanı $\pi r \times r = \pi r^2$ olan bir dikdörtgende keser. Cavalieri ilkesine göre iki cismin hacimleri eşittir. Kutunun hacmi $\pi r \times r \times h = \pi r^2 h$'dir.
:::

Silindirin tabanının alanı $B = \pi r^2$'dir. Böylece silindirin kuralı yine prizmanın kuralıdır: hacim, taban alanı çarpı yüksekliktir.

::: example ex:cyl-can (Bir konserve kutusu)
@fig:cyl-can-pipe (a) içindeki kutu 7 cm genişliğinde ve 11 cm yüksekliğindedir. Yarıçapı genişliğin yarısıdır: $r = 3.5$ cm. Buna göre
$$V = \pi \times 3.5^2 \times 11 = \pi \times 12.25 \times 11 = 134.75\pi \approx 423\ \text{cm}^3.$$
Bu yaklaşık $423$ mL eder. Kutunun etiketinde 400 mL yazar, çünkü bir kutu ağzına kadar doldurulmaz.
:::

::: figure fig:cyl-can-pipe {fig=s12-cyl-can-pipe width=0.75}
(a) 7 cm genişliğinde ve 11 cm yüksekliğinde bir kutu. (b) 50 cm uzunluğunda bir su borusu parçası. Dış yarıçap 5 cm, iç yarıçap 4 cm olduğu için borunun kesiti bir halkadır.
:::

::: example ex:cyl-tank (Bir su deposu)
Dik bir su deposunun yarıçapı 0.5 m, yüksekliği 1.2 m'dir. Deponun aldığı su şudur:
$$V = \pi \times 0.5^2 \times 1.2 = 0.3\pi \approx 0.942\ \text{m}^3.$$
Bir metreküp 1000 litre olduğu için depo yaklaşık 942 litre alır.
:::

::: example ex:cyl-tank-height (Eksik bir yükseklik)
Bir aile yarıçapı 0.5 m olan ve 1000 litre, yani $1\ \text{m}^3$ alan bir depo istiyor. Depo ne kadar yüksek olmalıdır? Tabanın alanı $\pi \times 0.5^2 = 0.25\pi \approx 0.785\ \text{m}^2$'dir. Yüksekliğe $h$ deyin. O zaman $0.785h = 1$ olur, yani $h = \frac{1}{0.785} \approx 1.27$ m.
:::

::: example ex:cyl-pipe (Bir boru)
@fig:cyl-can-pipe (b) içindeki boru 50 cm uzunluğundadır. Enine kesiti bir halkadır: yarıçapı 5 cm olan bir daireden yarıçapı 4 cm olan bir daire çıkarılmıştır. Halkanın alanı şudur:
$$\pi \times 5^2 - \pi \times 4^2 = 25\pi - 16\pi = 9\pi \approx 28.3\ \text{cm}^2.$$
Böylece borunun plastiğinin hacmi $9\pi \times 50 = 450\pi \approx 1414\ \text{cm}^3$ olur. İç boşluk, yarıçapı 4 cm olan bir silindirdir. Bu silindir $16\pi \times 50 = 800\pi \approx 2513\ \text{cm}^3$ su alır, yani yaklaşık 2.5 litre.
:::

$V = \pi r^2 h$ ifadesinde yarıçap karesiyle yer alır. Bu yüzden bir silindirin yarıçapını iki katına çıkarıp yüksekliğini korursanız hacim $2^2 = 4$ katına çıkar. Yüksekliği iki katına çıkarıp yarıçapı korursanız hacim yalnızca 2 katına çıkar.

::: pitfall pit:cyl-diameter (Yarıçapı kullanın)
Kim, @ex:cyl-can içindeki kutunun hacmini yarıçap yerine 7 cm genişliği kullanarak buluyor: $\pi \times 7^2 \times 11 \approx 1693\ \text{cm}^3$. Bu, olması gerekenin 4 katıdır. Bir problem çapı veriyorsa önce onu 2'ye bölün.
:::

::: pitfall pit:cyl-square-pi (Yarıçapın karesini alın, pi sayısının değil)
$\pi r^2 h$ formülü yalnızca $r$'nin karesini alır. $(\pi r)^2 h$ sayısı, olması gerekenin yaklaşık $\pi$ katıdır. Önce $r^2$'yi hesaplayın, sonra $\pi$ ile ve $h$ ile çarpın.
:::

::: check chk:cyl-cylinder-volume
1. Yarıçapı 2 cm ve yüksekliği 10 cm olan bir silindirin hacmini bulun. Tam cevabı $\pi$ ile, ayrıca onda birler basamağına yuvarlanmış cevabı yazın.
2. Bir bardak, iç yarıçapı 3 cm olan bir silindirdir. Bardak $200\ \text{cm}^3$ su alıyorsa suyun yüksekliği kaçtır?
3. Eğik bir silindirin yarıçapı 1 m'dir. Üst ucu zeminden 3 m yüksekte, ana doğrusu 3.5 m uzunluğundadır. Hacmini bulun.
:::
