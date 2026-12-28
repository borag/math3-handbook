---
title: "Basit rastgele örneklemler ve tabakalar"
source: content/S22-statistics/01-studies-experiments/02-sty-random.md
source_hash: "9bbd81a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öğretmenin 30 öğrencilik bir sınıfı var ve bunlardan 5'ine ödev hakkında soru sormak istiyor. Ön sırada oturan 5 öğrenciye sorabilir. Ama ön sırada oturan öğrenciler diğerlerinden farklı olabilir ve öğretmen istemeden bazı öğrencileri kayırabilir. Yansız bir yöntem, öğretmenin kendi seçimini sürecin dışına çıkarır. Öğretmen 30 ismi eşit kartlara yazar, bir kutuda karıştırır ve 5 kart çeker. Bu, S13'teki rastgele örneklemdir (@def:smp-random). Bu kısımda ona bir ad veriyoruz ve bu yöntemin her üyeye aynı şansı verdiğini ispatlıyoruz.

## Basit rastgele örneklem

::: definition def:sty-srs (Basit rastgele örneklem)
$N$ üyeli bir evrenden, $n$ üyeli $\binom{N}{n}$ grubun her birinin örneklem olma olasılığı aynı olacak biçimde seçilen $n$ üyeli örnekleme **basit rastgele örneklem** denir.
:::

Kartlar eşitse ve iyi karıştırılmışsa, kutudan çekilen isimler basit rastgele örneklem verir. 1'den $N$'ye kadar $n$ farklı sayı çeken bir bilgisayar da verir. Yukarıdaki sınıfta 5 kişilik $\binom{30}{5} = 142\,506$ olası grup vardır ve her biri $\frac{1}{142\,506}$ olasılıkla örneklem olur.

::: proposition prop:sty-srs-chance (Her üyenin şansı aynıdır)
$N$ üyeli bir evrenden alınan $n$ üyeli basit rastgele örneklemde, evrenin her üyesi $\frac{n}{N}$ olasılıkla örneklemde yer alır.
:::

::: proof
Bir $M$ üyesini sabitleyin. $M$'yi içeren $n$ üyeli bir grup, $M$'den ve diğer $N - 1$ üyeden seçilen $n - 1$ üyeden oluşur. Bu yüzden böyle $\binom{N-1}{n-1}$ grup vardır. Her grup aynı olasılıkla örneklem olur, bu yüzden $M$'nin örneklemde olma olasılığı şudur:
$$ \frac{\binom{N-1}{n-1}}{\binom{N}{n}} = \frac{(N-1)\cdots(N-n+1)}{(n-1)\cdots 1} \cdot \frac{n \cdots 1}{N (N-1)\cdots(N-n+1)} = \frac{n}{N} . $$
:::

Sınıfta her öğrenciye sorulma olasılığı $\frac{5}{30} = \frac{1}{6}$'dır. Gerçekten de 142 506 grubun $\binom{29}{4} = 23\,751$ tanesi belirli bir öğrenciyi içerir ve $\frac{23\,751}{142\,506} = \frac{1}{6}$'dır.

Önermenin karşıtı yanlıştır. Bir yöntem her üyeye aynı şansı verip yine de basit rastgele örneklem olmayabilir. 30 öğrenciyi 5'erli 6 sıraya dizin ve bir zar atarak bir sıra seçin. Her öğrenci $\frac16$ olasılıkla seçilir, ama farklı sıralardan gelen 5 kişilik bir grup asla örneklem olamaz. Sonraki bölümlerin formülleri bu tür tasarımlar için değil, basit rastgele örneklemler içindir.

## Örnekleme çerçevesi

Kutudan isim çekmek için evrenin her üyesi için bir kart gerekir. Örneklemin çekildiği listenin kendi adı vardır.

::: definition def:sty-frame (Örnekleme çerçevesi)
Örneklemin çekildiği birimlerin listesine (isim, adres ya da telefon numarası listesi gibi) anketin **örnekleme çerçevesi** denir.
:::

Mükemmel bir ankette çerçeve evrenin kendisidir. Uygulamada ikisi farklıdır ve @fig:sty-frame bunu gösteriyor. Bir telefon numarası listesi telefonu olmayan kişileri dışarıda bırakır. Bir adres listesi evsizleri dışarıda bırakır ve boş evler içerebilir. Basit rastgele örneklem, çerçevedeki her üyeye aynı şansı verir, ama çerçevenin dışarıda bıraktığı üyelere ulaşamaz. Bu üyeler diğerlerinden farklıysa, örneklem ilk soru sorulmadan önce yanlıdır. Sonraki kısım bu konuya geri döner.

::: figure fig:sty-frame {fig=s22-sty-frame width=1}
Evren ve örnekleme çerçevesi. Çerçeveden alınan bir örneklem, evrenin yalnızca boyalı kısmına ulaşır.
:::

## Tabakalı örneklemler

Bir okuldan alınan basit rastgele örneklem, şans eseri bir sınıf düzeyinden az öğrenci içerebilir. @fig:sty-samples (a) böyle bir durumu gösteriyor: 10, 20 ve 30 kişilik üç gruptan oluşan 60 kişilik bir evren ve bu üç gruptan sırasıyla 4, 3 ve 5 üyeli 12 kişilik bir basit rastgele örneklem. Gruplar birbirinden farklıysa bu dengesizlik tahminin hatasına eklenir. Tabakalı örneklem bunu önler.

::: definition def:sty-stratified (Tabakalı örneklem)
Bir evreni, birbiriyle kesişmeyen ve birlikte her üyeyi içeren gruplara bölün. Bu gruplara **tabaka** denir. Her tabakadan ayrı ayrı ve birbirinden bağımsız çekilen basit rastgele örneklemlerden oluşan örnekleme **tabakalı örneklem** denir. Örneklemin her tabakadan gelen kısmının büyüklüğü tabakanın büyüklüğüyle orantılıysa, örneklemde **orantılı dağıtım** vardır.
:::

Orantılı dağıtımla, 60 kişilik evrenden alınan 12 kişilik örneklem her tabakanın $\frac{12}{60} = \frac15$ kadarını alır: @fig:sty-samples (b) içindeki gibi 2, 4 ve 6 üye.

::: figure fig:sty-samples {fig=s22-sty-samples width=1}
10, 20 ve 30 üyeli üç tabakadan oluşan 60 kişilik bir evren; her 10 üye için bir nokta sırası. Dolu noktalar 12 kişilik örneklemdir. (a) Basit rastgele örneklem. (b) Orantılı dağıtımlı tabakalı örneklem.
:::

::: proposition prop:sty-strata (Orantılı dağıtım)
$N$ üyeli bir evren, $N_1, \ldots, N_k$ üyeli tabakalara bölünmüştür. Orantılı dağıtımlı bir tabakalı örneklem, $h$ tabakasından $n_h = \frac{n N_h}{N}$ üye alır. Burada $n = n_1 + \cdots + n_k$ ve her $n_h$ bir doğal sayıdır. O zaman:

1. evrenin her üyesi $\frac{n}{N}$ olasılıkla örneklemde yer alır;
2. $\bar{x}_h$, bir değişkenin örneklemin $h$ tabakasından gelen kısmındaki ortalaması ise, bütün örneklemin ortalaması $\sum_{h=1}^{k} \frac{N_h}{N}\, \bar{x}_h$ olur.
:::

::: proof
1. $h$ tabakasının bir üyesi örnekleme yalnızca, kendi tabakasının $N_h$ üyesinden alınan $n_h$ üyeli basit rastgele örneklem yoluyla girebilir. @prop:sty-srs-chance gereğince olasılığı $\frac{n_h}{N_h} = \frac{n N_h}{N} \cdot \frac{1}{N_h} = \frac{n}{N}$'dir.

2. $h$ tabakasından gelen kısım, ortalaması $\bar{x}_h$ olan $n_h$ değer içerir, bu yüzden bunların toplamı $n_h \bar{x}_h$'dir. Bütün $n$ değerin toplamı $\sum_h n_h \bar{x}_h$ olur ve ortalama şudur:
$$ \frac{1}{n} \sum_{h=1}^{k} n_h \bar{x}_h = \frac{1}{n} \sum_{h=1}^{k} \frac{n N_h}{N}\, \bar{x}_h = \sum_{h=1}^{k} \frac{N_h}{N}\, \bar{x}_h . $$
:::

Önermenin 2. maddesi, örneklem ortalamasının her tabakayı evrendeki payıyla ağırlıklandırdığını söyler. S13'teki @prop:smp-parts gereğince evrenin ortalaması $\sum_h \frac{N_h}{N} \mu_h$'dir ve burada $\mu_h$, $h$ tabakasının ortalamasıdır. Böylece örneklemin her kısmı, evrenin kendi kısmını doğru ağırlıkla tahmin eder.

::: example ex:sty-strata (Bir okulda okuma süresi)
Bir okulda alt sınıflarda 200, orta sınıflarda 300, üst sınıflarda 500 öğrenci var. Okul 50 kişilik bir örneklem istiyor. Orantılı dağıtım her tabakanın $\frac{50}{1000} = \frac{1}{20}$ kadarını alır: 10, 15 ve 25 öğrenci. Üç kısmın haftalık ortalama okuma sürelerini 90, 70 ve 40 dakika olarak bildirdiğini varsayın. Bu sayılar gerçek değildir, örnek için seçilmiştir. Okul ortalamasının tahmini şudur:
$$ 0.2 \cdot 90 + 0.3 \cdot 70 + 0.5 \cdot 40 = 18 + 21 + 20 = 59 \text{ dakika}. $$
:::

@fig:sty-samples (b) içindeki tabakalı örneklem, basit rastgele örneklem gibi her üyeye $\frac15$ şans verir. Ama bu bir basit rastgele örneklem değildir: ilk tabakadan hiç üye içermeyen 12 kişilik bir grubun olasılığı 0'dır. Tasarımın amacı budur. Bir tabakanın içindeki üyeler birbirine benziyorsa ve tabakalar birbirinden farklıysa, farklı yaşlardaki öğrencilerde olduğu gibi, tabakalar yararlıdır.

::: check chk:sty-random
1. Bir kulübün 40 üyesi var ve 8 kişilik bir basit rastgele örneklem seçiliyor. Belirli bir üyenin seçilme olasılığı nedir? Kaç olası örneklem vardır? Cevabı bir binom katsayısı olarak verin.
2. Bir firmanın 120 büro çalışanı ve 480 fabrika çalışanı var. Orantılı dağıtımlı 50 kişilik bir tabakalı örneklem istiyor. Her türden kaç çalışana soru sorar?
3. Bir şehir, örnekleme çerçevesi olarak sabit telefon hattı olan bütün hanelerin listesini alıyor. Evrende bu çerçevenin dışarıda bıraktığı bir grubu söyleyin.
:::
