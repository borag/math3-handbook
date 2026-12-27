---
title: Her şeyin bir iyi sıralaması
source: content/F9-forcing/03-choice-gch-in-l/02-gchl-order.md
source_hash: "ac55a020"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kütüphane her yeni kitabı geldiği anda bir rafa koyar. İki kitap aynı gün gelirse, bunlar başlığın uzunluğuna göre, sonra da harflere göre sıralanır. Bir süre sonra kütüphanenin elinde bütün kitaplarının bir listesi olur ve hiç kimsenin bir şey seçmesi gerekmemiştir. $\mathbf{L}$'nin aşamaları da aynı yolla bir listeye konabilir. Gün, aşamadır. Başlık, parametreleriyle birlikte bir formüldür.

Bu kısım ZF içinde çalışır. Seçim aksiyomunu kullanmayız ve onu sonda $\mathbf{V} = \mathbf{L}$'den ispatlarız.

## Yeni kümeler için adlar

@def:cstr-def gereğince $L_{\alpha + 1}$'in her elemanı şu biçimdedir:
$$ D(L_\alpha, \varphi, a) = \{b \in L_\alpha : (L_\alpha, \in) \models \varphi[a[0 \mapsto b]]\} , $$
burada $\varphi$ bir formülün kodu, $a$ ise formülün öbür serbest değişkenlerinin bir atamasıdır. Yalnızca normal biçimdeki atamaları kullanabiliriz. $\alpha \ge 1$ olsun, böylece $L_\alpha$ boş değildir. $\varphi$'nin değişkenleri $x_0, \dots, x_n$ arasındaysa, $x_1, \dots, x_n$ değişkenlerinden henüz değeri olmayan her birine $\emptyset$ değerini veririz. Bu, $D$ kümesinde hiçbir şeyi değiştirmez. Böylece $a$, $L_\alpha$'nın elemanlarından oluşan sonlu bir $(a_1, \dots, a_n)$ dizisi olur ve $x_i$'nin değeri $a_i$'dir. $\alpha = 0$ için boş dizi yeterlidir.

Bir kümenin bu türden birçok adı vardır. En küçüğünü alabilmek için adların bir sıralamasına ihtiyacımız var.

*Kodlar.* Bütün kodlar $V_\omega$'dadır. Ackermann'ın birebir örten fonksiyonu her $x \in V_\omega$ için bir $\#x = \sum_{y \in x} 2^{\#y}$ doğal sayısı verir (@thm:zfc-ackermann). Kodları bu sayılara göre sıralarız.

*Parametreler.* $<$, bir $A$ kümesinin bir iyi sıralaması olsun. $A$'nın elemanlarından oluşan sonlu dizileri sıralarız. Daha kısa bir dizi daha uzun bir diziden önce gelir. Aynı uzunlukta iki farklı dizi için, dizilerin farklı olduğu ilk yere bakın; oradaki terimi daha küçük olan dizi önce gelir. Bu bir iyi sıralamadır. Dizilerden oluşan boş olmayan bir kümenin en küçük bir uzunluğu vardır. Bu uzunluktaki diziler arasından ilk terimi en küçük olanları, bunların arasından ikinci terimi en küçük olanları alın ve böyle devam edin. Sonlu sayıda adımdan sonra geriye tek bir dizi kalır.

::: definition def:gchl-order (L'nin kanonik iyi sıralaması)
Özyinelemeyle $L_\alpha$ kümesinin bir $<_\alpha$ sıralamasını tanımlarız. $<_0$ boş olsun.

*Ardıl adımı.* $<_\alpha$ verilmiş olsun. Her $x \in L_{\alpha + 1} \setminus L_\alpha$ için $\varphi_x$, en az bir sonlu $a$ dizisi için $x = D(L_\alpha, \varphi, a)$ olacak şekildeki ilk $\varphi$ kodu olsun. $a_x$ ise, dizilerin $<_\alpha$ ile verilen sıralamasında, $\varphi = \varphi_x$ için böyle dizilerin ilki olsun. $x, y \in L_{\alpha + 1}$ için, şu durumlardan biri geçerliyse $x <_{\alpha + 1} y$ olsun:

1. $x, y \in L_\alpha$ ve $x <_\alpha y$;
2. $x \in L_\alpha$ ve $y \notin L_\alpha$;
3. $x, y \notin L_\alpha$ ve $\varphi_x$, $\varphi_y$'den önce gelir;
4. $x, y \notin L_\alpha$ ve $\varphi_x = \varphi_y$, ayrıca $a_x$, $a_y$'den önce gelir.

*Limit adımı.* Bir $\lambda$ limit ordinali için $<_\lambda$, $\alpha < \lambda$ olan $<_\alpha$ sıralamalarının birleşimi olsun.

$x <_{\mathbf{L}} y$ bağıntısı $\mathbf{L}$ üzerinde şunu söyler: öyle bir $\alpha$ vardır ki $x <_\alpha y$ olur. Bu bağıntıya **L'nin kanonik iyi sıralaması** (canonical well-order of L) denir.
:::

Kısaca: *önce aşama, sonra formül, sonra parametreler*. @fig:gchl-order bu üç karşılaştırmayı gösteriyor.

::: figure fig:gchl-order {fig=f9-gchl-order width=0.95}
İki farklı $x$ ve $y$ kümesinin nasıl karşılaştırıldığı. Farklı aşamalarda yeniyseler, daha önceki aşama kazanır. Aynı aşamada yeniyseler, $x$'i tanımlayan ilk formül, $y$'yi tanımlayan ilk formülle karşılaştırılır. Formül aynıysa, ilk parametreler karar verir. Bunlar, sıralamanın bilindiği bir alttaki aşamanın elemanlarıdır.
:::

Sıralama, formülleri kümeler olarak nasıl yazdığımıza bağlıdır. Başka bir kodlama başka bir sıralama verir. Bundan sonra gelen her şey, sabit tutulan her kodlama için doğrudur ve biz @sec:absm-recursion kısmındaki kodlamayı kullanmayı sürdürürüz.

::: proposition prop:gchl-order-basic (Bu bir iyi sıralamadır)
ZF şunları ispatlar:

1. her $\alpha$ için $<_\alpha$ bağıntısı $L_\alpha$'nın bir iyi sıralamasıdır;
2. $\beta \le \alpha$ için $<_\alpha$ sıralaması $<_\beta$ ile $L_\beta$ üzerinde aynıdır ve $L_\beta$, $L_\alpha$'nın bir başlangıç dilimidir;
3. $<_{\mathbf{L}}$, $\mathbf{L}$ sınıfının bir iyi sıralamasıdır, her aşama bir başlangıç dilimidir ve her $x \in \mathbf{L}$ için $\{z : z <_{\mathbf{L}} x\}$ sınıfı bir kümedir.
:::

::: proof
Madde 1 ve 2'yi birlikte, $\alpha$ üzerinde tümevarımla ispatlarız. $\alpha = 0$ için yapılacak bir şey yoktur.

*Ardıl adımı.* İddialar $\alpha$ için geçerli olsun. $x = D(L_\alpha, \varphi_x, a_x)$ olduğundan $(\varphi_x, a_x)$ ikilisi $x$'i belirler. Dolayısıyla $x \mapsto (\varphi_x, a_x)$, $L_{\alpha + 1} \setminus L_\alpha$ kümesinden, bir kod ile bir sonlu diziden oluşan ikililerin kümesine birebir bir fonksiyondur. Durum 3 ve 4 ikililerin sözlük sıralamasını verir ve bu bir iyi sıralamadır. Demek ki yeni elemanlar iyi sıralanmıştır. Durum 1 ve 2 gereğince eski elemanlar, $<_\alpha$ sırasıyla, bunlardan önce gelir. Dolayısıyla $<_{\alpha + 1}$, bir iyi sıralama ile onun ardından gelen başka bir iyi sıralamadan oluşur. Bu bir iyi sıralamadır ve $L_\alpha$ onun bir başlangıç dilimidir. $\beta < \alpha$ için $L_\beta$ kümesi $L_\alpha$'nın, dolayısıyla $L_{\alpha + 1}$'in bir başlangıç dilimidir.

*Limit adımı.* $\lambda$ bir limit ordinal olsun. $\lambda$'nın altında madde 2 gereğince $<_\alpha$ sıralamaları birbirini genişletir. Dolayısıyla birleşim $L_\lambda$'nın bir tam sıralamasıdır ve $\alpha < \lambda$ olan her $L_\alpha$ bir başlangıç dilimidir. $S \subseteq L_\lambda$ boş olmayan bir küme olsun. O zaman en az bir $\alpha < \lambda$ için $S \cap L_\alpha$ boş değildir. Bunun $<_\alpha$ için en küçük elemanı $S$'nin en küçük elemanıdır, çünkü $S$'nin $L_\alpha$ dışındaki bütün elemanları $L_\alpha$'daki elemanlarından sonra gelir.

*Madde 3.* Limit adımındaki akıl yürütme, bütün ordinaller üzerinden alınan birleşim için de işler. $x \in L_\alpha$ ise bütün $z <_{\mathbf{L}} x$ elemanları $L_\alpha$'dadır, dolayısıyla ayırma gereğince bir küme oluştururlar.
:::

::: example ex:gchl-two-reals (İki gerçek sayı, iki formül)
$E$, çift sayıların kümesi olsun. Bir $s \subseteq n + 1$ kümesine, $0 \in s$, $n \in s$ ise ve her $k < n$ için $k$ ile $k + 1$ sayılarından yalnız biri $s$'deyse, $n$ için bir *merdiven* deyin. $L_\omega$ üzerinde $E$ kümesi şu formülle tanımlanır: “$x_0$ bir doğal sayıdır ve $x_0$ için bir merdiven vardır”. Formül parametre gerektirmez ve $E \in L_{\omega + 1}$ olur. $E$ kümesi sonsuz olduğundan $L_\omega$'da değildir. Dolayısıyla $E$'nin inşa mertebesi $\omega$'dır.

İkinci gerçek sayı $\mathrm{Tr}$ kümesidir. Formülü $L_{\omega + 1}$ hakkında konuşur (@prop:cstr-arithmetical). Bu formül, $x_0$'ın aritmetiğin bir cümlesinin kodu olduğunu ve bir kod ile bir atamadan oluşan ikililerin bir $S$ kümesinin $(x_0, \emptyset)$ ikilisini içerdiğini söyler. Bu $S$ kümesi, $x_0$'ın alt formülleri için doğruluğun maddelerine uymalıdır. $\mathrm{Tr}$ kümesinin inşa mertebesi $\omega + 1$'dir. Dolayısıyla $E <_{\mathbf{L}} \mathrm{Tr}$ olur ve formüllere bakmamız gerekmedi.

Şimdi $E$'yi tek sayıların $O$ kümesiyle karşılaştırın. Her ikisi de $L_{\omega + 1}$'de yenidir. $E$ için yukarıdaki formül, $E$ için *bir* formüldür; tanım ise *ilk* formülü ister. Yukarıdaki formül $\varphi_E$ için yalnızca bir üst sınırdır. $E$ ile $O$'dan hangisinin önce geldiğini bulmak için iki sınırın altındaki bütün kodları test etmemiz gerekirdi. Sıralama bütünüyle belirlidir ve çoğu durumda cevabı hiç kimse bilmez.
:::

Küçük sonlu aşamalarda ilk formülleri bulabiliriz. @exr:gchl-order-v3 bunu $V_3$ için yapar; Kısım 3.9 ise daha kısa bir formül listesi için 65 536 kümeyi bir programla sıralar.

## Bir aşamanın içindeki sıralama

Aşağıdaki ispatlarda bir $L_\delta$ kümesinin içinde çalışır ve orada $<_{\mathbf{L}}$ hakkında konuşuruz. $L_\delta$, @def:gchl-order içindeki özyinelemeyi yapmaya yetecek kadar aksiyomu sağlıyorsa buna izin vardır.

::: proposition prop:gchl-order-absolute (Sıralama mutlaktır)
Kümeler teorisinin parametresiz öyle bir $\vartheta(x, y)$ formülü ve kuvvet kümesi aksiyomu olmadan ZF'nin aksiyomlarından oluşan öyle bir sonlu liste vardır ki şu geçerlidir. $M$, bu aksiyomların doğru olduğu geçişken bir sınıf ise, her $\alpha \in M$ ordinali için $<_\alpha$ kümesi $M$'dedir ve bütün $x, y \in M$ için şu geçerlidir:
$$ \vartheta^M(x, y) \quad \text{ancak ve ancak şu durumda:} \quad x <_\alpha y \ \text{ en az bir ordinal için: } \alpha \in M . $$ {#eq:gchl-theta}
:::

::: proof
$\vartheta(x, y)$, “$x <_\alpha y$ olacak şekilde bir $\alpha$ ordinali vardır” formülü olsun; burada $<_\alpha$, özyinelemesiyle açık olarak yazılmıştır.

Özyinelemenin adımının mutlak olduğunu kontrol edelim. Bu adım $\alpha$ ve $<_\alpha$'dan $<_{\alpha + 1}$'i yapar. $L_\alpha$ kümesini (@prop:cstr-l-absolute), kodların kümesini, bir kümede sağlamayı ve $x \in V_\omega$ için $\#x$ sayılarını kullanır (bunların hepsi @prop:absm-recursive-notions gereğince mutlaktır). $L_\alpha$'nın elemanlarından oluşan sonlu dizilerin kümesini de kullanır; bu küme $L_\alpha^n$ kümelerinin birleşimidir. Bunlar $n$ üzerinde bir özyinelemeyle verilir, dolayısıyla bu küme de mutlaktır. “İlk kod” ve “ilk dizi”, bu kümeler üzerindeki niceleyicilerle tanımlanır. Bir limitte adım bir birleşim alır. Bunların hiçbiri kuvvet kümesi aksiyomunu gerektirmez: $<_{\alpha + 1}$, $L_{\alpha + 1} \times L_{\alpha + 1}$'in bir alt kümesidir ve ayırmayla verilir.

Dolayısıyla @thm:absm-recursion gereğince $\alpha \mapsto {<_\alpha}$ fonksiyonu, kuvvet kümesi aksiyomu olmadan ZF'nin doğru olduğu her geçişken sınıf için mutlaktır ve $\alpha \in M$ için değerleri $M$'dedir. @rem:absm-finite-list içindeki gibi, ispat yalnızca sonlu sayıda aksiyom kullanır.
:::

*Sıralama ve $\sigma$ cümlesi.* @eq:cstr-sigma ile verilen $\sigma$ cümlesi, aksiyomlardan oluşan sonlu bir $\Lambda_\sigma$ listesinin ve $\mathbf{V} = \mathbf{L}$'nin tümel evetlemesidir. Kısım 2.6'da bu listeye @prop:gchl-order-absolute için gereken aksiyomları koyduk. Bu mümkündü, çünkü sıralamanın özyinelemesi kuvvet kümesi aksiyomunu kullanmaz. Dolayısıyla önerme, $\sigma$'nın doğru olduğu her geçişken $M$ kümesi için geçerlidir.

$\sigma$, $L_\delta$'da doğru olsun. O zaman $\delta$ bir limit ordinaldir ve @eq:gchl-theta gereğince $\vartheta$ formülü, $<_\delta$ sıralamasını $(L_\delta, \in)$ içinde parametresiz olarak tanımlar. *Sıralama $L_\delta$ üzerinde tanımlanabilirdir* derken kastettiğimiz budur. Formül bütün bu $\delta$'lar için aynıdır. Kaç niceleyicisi olduğunu bilmemiz gerekmez. @prop:cstr-l-kappa gereğince her ordinalin üstünde böyle $\delta$'lar vardır ve sayılamaz her düzenli kardinal bunlardan biridir.

## L'de seçim aksiyomu

::: theorem thm:gchl-choice (Gödel: seçim L'de geçerlidir)
ZF şunları ispatlar:

1. $\vartheta(x, y)$ formülü $\mathbf{L}$ sınıfının bir $<_{\mathbf{L}}$ iyi sıralamasını tanımlar ve bunun bütün öz başlangıç dilimleri kümedir;
2. $\mathbf{V} = \mathbf{L}$ ise parametresiz bir bağıntı evreni iyi sıralar ve seçim aksiyomu doğrudur.
:::

::: proof
Madde 1, @prop:gchl-order-basic önermesidir. $\mathbf{V} = \mathbf{L}$ olsun. O zaman $<_{\mathbf{L}}$ bütün kümelerin bir iyi sıralamasıdır. $F$, boş olmayan kümelerden oluşan bir küme olsun. $u \in F$ için $f(u)$, $u$'nun $<_{\mathbf{L}}$ için en küçük elemanı olsun. $f$ fonksiyonu yerine koyma gereğince bir kümedir ve her $u \in F$ için $f(u) \in u$ olur. Bu bir seçim fonksiyonudur, dolayısıyla [[axiom-of-choice|seçim aksiyomu]] doğrudur.
:::

@cor:cstr-v-equals-l seçimi zaten vermişti; her küme için bir iyi sıralama vardı ve bunların arasında bir bağlantı yoktu. Teorem daha fazlasını söyler. Aynı formül *bütün* kümelerden aynı anda seçer. $\mathbf{V} = \mathbf{L}$ altındaki bir ispat “bu özelliği taşıyan bir küme seçin” derse, her zaman şu cevabı verebiliriz: ilkini. Bunu @sec:gchl-diamond kısmında kullanırız; orada küçük bir aşamadaki ilk seçim, büyük dünyadaki ilk seçimle uyuşmalıdır.

::: example ex:gchl-choices (Hiç kimsenin yapması gerekmeyen seçimler)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayın. Gerçek sayılardan oluşan boş olmayan her $u$ kümesinin ilk elemanı $f(u)$, $\mathcal{P}(\omega)$'nın boş olmayan bütün alt kümeleri üzerinde, tanımı olan bir fonksiyon verir. ZFC'de böyle bir fonksiyonun var olduğunu biliriz ama bir tanesini yazamayız.

Gerçek sayıların, tanımı olan bir iyi sıralaması vardır: $<_{\mathbf{L}}$'nin kısıtlaması. $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde bir vektör uzayı olarak ilk tabanını, $\omega$ üzerindeki temel olmayan ilk ultrafiltreyi ve sayılabilir her $\alpha \geq \omega$ ordinali için $\omega$'dan $\alpha$'ya ilk birebir örten fonksiyonu alabiliriz. Bu nesnelerin her biri artık belirli bir kümedir.
:::

$\mathbf{V} \ne \mathbf{L}$ ise $<_{\mathbf{L}}$ evrenin yalnızca bir parçasını sıralar. Genel olarak, parametresiz hiçbir formül bütün kümelerin bir iyi sıralamasını vermez. Evrenin, ordinal parametreli bir formülle verilen bir iyi sıralaması yalnızca her küme ordinal tanımlanabilir ise vardır (@sec:cstr-hod).

::: pitfall
“Gerçek sayıların tanımlanabilir bir iyi sıralaması vardır” önermesi, ZFC tutarlı ise, ZFC'nin bir teoremi değildir. $\mathbf{V} = \mathbf{L}$ altında geçerlidir. ZFC bir iyi sıralamanın var olduğunu ispatlar. Zorlama, Bölüm 4'ten itibaren, parametresiz hiçbir formülün böyle bir sıralama tanımlamadığı ZFC modelleri verir.
:::

::: check chk:gchl-order
1. $<_{\mathbf{L}}$ sıralamasında $\mathbf{L}$'nin ilk elemanı hangi kümedir? İkinci ve üçüncü elemanlar hangileridir?
2. @def:gchl-order, $<_\alpha$'nın zaten bilindiğini nerede kullanır?
3. $x$, $L_{\alpha + 1}$'de yeni olsun. $\{z : z <_{\mathbf{L}} x\}$ kümesi her zaman $L_{\alpha + 1}$'in bir elemanı mıdır? Bir alt kümesi midir?
4. Kodların sıralamasında daha kısa olan formül her zaman ilk midir? İspatlar için neye ihtiyacımız var?
:::
