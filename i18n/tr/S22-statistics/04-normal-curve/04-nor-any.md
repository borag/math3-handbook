---
title: "Herhangi bir ortalama ve standart sapmaya sahip normal eğriler"
source: content/S22-statistics/04-normal-curve/04-nor-any.md
source_hash: "95337742"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:nor-opening içindeki yazı tura atışlarının çanının tepesi 50'dedir ve çan, standart normal eğriden çok daha geniş ve alçaktır. Bu kısımda böyle bir çanı, S17'deki iki dönüşümle, yani bir uzatma ve bir ötelemeyle standart eğriden elde ediyoruz.

## Standart eğriyi hareket ettirmek

::: definition def:nor-normal (Normal eğri)
$\mu$ bir sayı ve $\sigma > 0$ olsun. Ortalaması $\mu$ ve standart sapması $\sigma$ olan **normal eğri**, şu fonksiyonun grafiğidir:
$$ f(x) = \frac{1}{\sigma} \, \varphi\left(\frac{x - \mu}{\sigma}\right) = \frac{1}{\sigma\sqrt{2\pi}} \, e^{-(x - \mu)^2/(2\sigma^2)} . $$
$\mu = 0$ ve $\sigma = 1$ için bu, standart normal eğridir. Bir veri dağılımı ya da rastgele bir niceliğin dağılımı, yoğunluk eğrisi bir normal eğri olduğunda normaldir.
:::

Eğrinin “ortalama” ve “standart sapma” adları verilerden gelir. Uzun bir listenin histogramı bu eğriyi izlediğinde, listenin ortalaması $\mu$'ye, standart sapması $\sigma$'ya yakındır. Analizle bir yoğunluk eğrisinin ortalaması ve standart sapması tanımlanır ve bunlar tam olarak $\mu$ ve $\sigma$'dır (@rem:nor-mean).

::: theorem thm:nor-any (Her normal eğri standart eğriden gelir)
$f$, ortalaması $\mu$ ve standart sapması $\sigma$ olan normal eğri olsun. O zaman:

1. $(z, q)$ noktası standart normal eğri üzerindedir ancak ve ancak $\left(\mu + \sigma z, \frac{q}{\sigma}\right)$ noktası $f$'nin grafiği üzerindedir;
2. $f$, $x = \mu$ doğrusuna göre simetriktir, $x = \mu$ noktasında en yüksek değerini $\frac{1}{\sigma\sqrt{2\pi}}$ yüksekliğiyle alır ve $\mu$'nün iki yanında da düşer;
3. her $x$ için, $f$'nin grafiğinin altında $x$'in solunda kalan alan $\Phi\left(\frac{x - \mu}{\sigma}\right)$'dir. Özellikle toplam alan 1'dir.
:::

::: proof
1. @thm:tr-combined teoremini $\varphi$ fonksiyonuna $a = \frac{1}{\sigma}$, $b = \frac{1}{\sigma}$, $h = \mu$ ve $k = 0$ ile uygulayın. O zaman $g(x) = a\varphi\big(b(x - h)\big) + k$ fonksiyonu $f$ olur. Teorem, $(z, q)$ noktasının $\varphi$'nin grafiği üzerinde olmasının, $\left(\frac{z}{b} + h, aq + k\right) = \left(\sigma z + \mu, \frac{q}{\sigma}\right)$ noktasının $f$'nin grafiği üzerinde olmasına denk olduğunu söyler.

2. Her $t$ için $f(\mu + t) = \frac{1}{\sigma}\varphi\left(\frac{t}{\sigma}\right)$ ve $f(\mu - t) = \frac{1}{\sigma}\varphi\left(-\frac{t}{\sigma}\right)$ olur. Bunlar @thm:nor-shape teoreminin 2. maddesi gereğince eşittir. Standart eğrinin en yüksek noktası $(0, \varphi(0))$, 1. madde gereğince $\left(\mu, \frac{\varphi(0)}{\sigma}\right)$ noktasına gider. $z \mapsto \mu + \sigma z$ dönüşümü, $\sigma > 0$ olduğu için sayıların sırasını korur. Bu yüzden eğri, $\varphi$'nin 0'ın iki yanında düşmesi gibi $\mu$'nün iki yanında da düşer.

3. $z = \frac{x - \mu}{\sigma}$ alın, böylece $x = \mu + \sigma z$ olur. 1. madde gereğince $(u, y) \mapsto \left(\mu + \sigma u, \frac{y}{\sigma}\right)$ dönüşümü, standart eğrinin altında $z$'nin solunda kalan bölgeyi, $f$'nin altında $x$'in solunda kalan bölgenin üzerine gönderir. Bu dönüşüm her genişliği $\sigma$ ile, her yüksekliği $\frac{1}{\sigma}$ ile çarpar, sonra öteler. Dolayısıyla kenarları eksenlere paralel olan ve kenar uzunlukları $w$ ile $v$ olan bir dikdörtgeni, kenarları $\sigma w$ ve $\frac{v}{\sigma}$ olan bir dikdörtgene gönderir ve bunun alanı yine $wv$'dir. Bir eğrinin altındaki bölge, bir histogramın sütunları gibi ince dikdörtgenlerle, alandaki hata istediğimiz kadar küçük olacak biçimde doldurulabilir. Her dikdörtgen alanını koruduğu için bölge de alanını korur. Böylece $x$'in solundaki alan $\Phi(z)$'dir. $x$ büyüdükçe $z$ büyür ve $\Phi(z)$ istediğimiz kadar 1'e yaklaşır, bu yüzden toplam alan 1'dir.
:::

@fig:nor-moves iki sayının etkisini gösteriyor. $\mu$'nün değişmesi eğriyi sola ya da sağa öteler ve biçimini değiştirmez. Daha büyük bir $\sigma$, eğriyi $\sigma$ çarpanı kadar genişletir ve aynı çarpan kadar alçaltır, böylece alan 1 olarak kalır.

::: figure fig:nor-moves {fig=s22-nor-moves width=0.95}
Üç normal eğri. Kesik çizgili eğri standart normal eğridir. $\mu = 3$ ve $\sigma = 1$ olan eğri, aynı eğrinin 3 birim sağa ötelenmiş hâlidir. $\mu = 0$ ve $\sigma = 2$ olan eğrinin genişliği iki katı, yüksekliği yarısıdır.
:::

## Alanlar standart eğriden

@thm:nor-any teoreminin 3. maddesi, bir normal dağılımla ilgili her sorunun aracıdır. Bir oran bulmak için her $x$ değerini $z = \frac{x - \mu}{\sigma}$ sayısına çevirin. Bu, $x$'ten ortalamaya kaç standart sapma olduğunu verir. Sonra $\Phi$'yi ve @prop:nor-rules kurallarını kullanın.

::: example ex:nor-rice (Pirinç torbaları)
Bir makine pirinç torbalarını dolduruyor. Torbaların kütleleri, ortalaması 1000 g ve standart sapması 8 g olan bir normal eğriyi izliyor. Bu sayılar gerçek değildir, örnek için seçilmiştir.

(a) Torbaların hangi oranı 990 g'dan azdır? Burada $z = \frac{990 - 1000}{8} = -1.25$ ve $\Phi(-1.25) = 1 - \Phi(1.25) = 1 - 0.8944 = 0.1056$'dır. Torbaların yaklaşık %10.6'sı 990 g'ın altındadır.

(b) Hangi oran 990 g ile 1010 g arasındadır? İki değer için $z = -1.25$ ve $z = 1.25$'tir, bu yüzden oran $2\Phi(1.25) - 1 = 0.7887$, yani yaklaşık %79'dur.

(c) Hangi oran 1016 g'dan fazladır? Burada $z = \frac{16}{8} = 2$ ve $1 - \Phi(2) = 0.0228$, yani yaklaşık %2.3'tür.
:::

## 68-95-99.7 kuralı

::: corollary cor:nor-rule (Bir, iki ve üç standart sapma içinde)
Ortalaması $\mu$ ve standart sapması $\sigma$ olan bir normal dağılım için ve $k > 0$ olmak üzere, $\mu - k\sigma$ ile $\mu + k\sigma$ arasındaki oran $2\Phi(k) - 1$'dir. $k = 1, 2, 3$ için bu oran $0.6827$, $0.9545$ ve $0.9973$'tür.
:::

::: proof
İki uç için $z = \frac{(\mu \pm k\sigma) - \mu}{\sigma} = \pm k$ olur. @thm:nor-any teoreminin 3. maddesi ve @prop:nor-rules önermesinin 4. maddesi gereğince aralarındaki oran $\Phi(k) - \Phi(-k) = 2\Phi(k) - 1$'dir. Üç değer, @ex:nor-middle örneğindeki gibi, $\Phi(1)$, $\Phi(2)$ ve $\Phi(3)$ değerlerinin daha çok basamakla yazılmasından gelir.
:::

Yuvarlak sayılarla bu, **68-95-99.7 kuralı**dır: bir normal dağılımın yaklaşık %68'i ortalamadan en çok bir standart sapma, yaklaşık %95'i en çok iki standart sapma ve yaklaşık %99.7'si en çok üç standart sapma uzakta yer alır (@fig:nor-rule). Bu kural, ortalaması ve standart sapması ne olursa olsun her normal eğri için geçerlidir.

::: figure fig:nor-rule {fig=s22-nor-rule width=0.95}
68-95-99.7 kuralı. Ortalamadan en çok bir standart sapma uzaktaki en koyu şerit alanın %68'ini içerir. Alanın %95'i en çok iki, %99.7'si en çok üç standart sapma uzakta yer alır.
:::

::: example ex:nor-rule-rice (Pirinç için kural)
@ex:nor-rice örneğindeki torbaların yaklaşık %68'inin kütlesi 992 g ile 1008 g arasındadır, yaklaşık %95'inin kütlesi ise 984 g ile 1016 g arasındadır. Kalan %5 dışarıda kalır ve simetri gereği yarısı her yandadır, bu yüzden torbaların yaklaşık %2.5'i 1016 g'dan fazladır. @ex:nor-rice örneğinin (c) maddesi %2.3 verdi, çünkü %95, 0.9545'in yuvarlanmış değeridir.
:::

::: pitfall pit:nor-ninety-five (İki mi, 1.96 mı)
Kural “2 standart sapma içinde yaklaşık %95” der. 2 standart sapma içindeki tam oran 0.9545'tir. Tam olarak %95 veren standart sapma sayısı 1.96'dır, çünkü $2\Phi(1.96) - 1 = 0.95$'tir. Hızlı bir tahmin için 2'yi kullanın. Bölüm 9'daki güven aralıkları için 1.96'yı kullanın.
:::

::: check chk:nor-any
1. Büyük bir grupta boy uzunlukları, ortalaması 170 cm ve standart sapması 7 cm olan bir normal eğriyi izliyor. Grubun hangi oranı 184 cm'den uzundur? 68-95-99.7 kuralını kullanın.
2. Aynı grup için 163 cm ile 180.5 cm arasındaki oranı tabloyla bulun.
3. $\sigma = 0.5$ olan normal eğrinin tepesi $\frac{2}{\sqrt{2\pi}} \approx 0.80$ yüksekliğindedir. Bunun, standart eğrinin tepesinden büyük olmasına rağmen neden bir hata olmadığını açıklayın.
:::
