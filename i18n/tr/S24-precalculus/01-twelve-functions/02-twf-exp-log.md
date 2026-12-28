---
title: "Üstel fonksiyon, logaritma ve tavanlı büyüme"
source: content/S24-precalculus/01-twelve-functions/02-twf-exp-log.md
source_hash: "52150057"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım büyümeyi anlatan üç fonksiyonu ele alır: $e^x$, $\ln x$ ve bir tavana doğru büyüyen yeni bir fonksiyon.

## Üstel fonksiyon ve logaritma

S18'deki $e^x$ fonksiyonu her gerçek sayı $x$ için tanımlıdır ve değerleri pozitiftir. Bütün sayı doğrusunda artandır. Grafiği $y$ eksenini $(0, 1)$ noktasında keser, çünkü $e^0 = 1$. Ayrıca $(1, e)$ noktasından geçer; burada $e \approx 2.718$. Çok solda değerler 0'a yaklaşır. Çok sağda değerler sınırsız ve hızlı büyür: $e^{10} \approx 22\,026$.

Doğal logaritma $\ln x$, $e^x$ fonksiyonunun tersidir. $x > 0$ için $\ln x$ sayısı, $e^y = x$ olacak şekildeki $y$ üssüdür. Bu yüzden $\ln x$ yalnızca $x > 0$ için tanımlıdır ve her gerçek değeri alır. Grafiği $x$ eksenini $(1, 0)$ noktasında keser, çünkü $\ln 1 = 0$. Ayrıca $(e, 1)$ noktasından geçer.

::: proposition prop:twf-mirror (Simetrik grafikler)
$(a, b)$ noktası, ancak ve ancak $(b, a)$ noktası $y = \ln x$ grafiği üzerindeyse $y = e^x$ grafiği üzerindedir. Yani iki grafik, $y = x$ doğrusuna göre birbirinin simetriğidir.
:::

::: proof
$(a, b)$ noktası, $b = e^a$ olduğunda $e^x$ grafiği üzerindedir. O zaman $b > 0$ olur ve $a$, $e$ sayısını $b$ yapan üstür, yani $a = \ln b$. Bu, $(b, a)$ noktasının $\ln x$ grafiği üzerinde olduğunu söyler. Tersine, $b > 0$ için $a = \ln b$ ise logaritmanın tanımı gereği $e^a = b$ olur. $y = x$ doğrusuna göre yansıma her $(a, b)$ noktasını $(b, a)$ noktasına götürür, dolayısıyla bir grafiği ötekinin üzerine taşır.
:::

@fig:twf-exp-log çifti gösteriyor. Bir grafiğin her özelliğinin öbür grafikte bir simetrik karşılığı vardır. Üstel fonksiyon solda $x$ eksenine yaklaşır. Logaritma ise aşağıdan $y$ eksenine yaklaşır. Üstel fonksiyon sağda hızlı büyür, logaritma yavaş büyür. 10 değerine ulaşmak için logaritmanın $x = e^{10} \approx 22\,026$ olması gerekir.

::: figure fig:twf-exp-log {fig=s24-twf-exp-log width=0.6}
$y = e^x$ ve $y = \ln x$ grafikleri, kesikli $y = x$ doğrusuna göre birbirinin simetriğidir. $(0, 1)$ ile $(1, 0)$ noktaları karşılıklıdır, $(1, e)$ ile $(e, 1)$ noktaları da öyle.
:::

İki fonksiyon da ne çifttir ne tek. Logaritma ne çift ne tek olabilir, çünkü tanım kümesi 0'a göre simetrik değildir. Üstel fonksiyon da ne çift ne tektir, çünkü $e^{-1} \approx 0.368$ sayısı ne $e^1$ ne de $-e^1$'dir.

::: example ex:twf-exp-fast (Üstel fonksiyon küpü geçer)
$e^x$ ile $x^3$ fonksiyonlarını karşılaştırın. $x = 2$ için $e^2 \approx 7.39 < 8$, $x = 4$ için $e^4 \approx 54.6 < 64$ buluruz. Ama $x = 5$ için $e^5 \approx 148.4 > 125$ ve $x = 10$ için $e^{10} \approx 22\,026 > 1000$ olur. $x = 5$'ten sonra üstel fonksiyon önde kalır. N1 Analiz, $e^x$ fonksiyonunun sonunda $x$'in her kuvvetini, ne kadar yüksek olursa olsun, geçtiğini ispatlar. Bu kitapta Bölüm 8 bunu tablolarla gösterir.
:::

## Tavanlı büyüme

1000 öğrencili bir okulda bir dedikodu yayılıyor. Başlangıçta bir öğrenci dedikoduyu biliyor. Her gün, dedikoduyu bilen her öğrenci onu başkalarına anlatıyor. Başta, dedikoduyu bilen öğrenci sayısı üstel fonksiyon gibi büyür, çünkü her yeni dinleyici yeni bir anlatıcı olur. Ama okulda yalnızca 1000 öğrenci var. Birkaç gün sonra, dedikoduyu anlatan birinin karşılaştığı kişilerin çoğu dedikoduyu zaten bilir ve büyüme yavaşlar. Dedikoduyu bilen öğrenci sayısı 1000'i geçemez.

Hiçbir kuvvet, üstel fonksiyon ya da logaritma böyle davranmaz. Başta $e^x$ gibi büyüyen, sonra bir tavanın altında düzleşen bir fonksiyona ihtiyacımız var.

::: definition def:twf-logistic (Lojistik fonksiyon)
Şu fonksiyona **lojistik fonksiyon** denir:
$$ L(x) = \frac{1}{1 + e^{-x}}. $$
:::

Her $x$ için $1 + e^{-x}$ paydası 1'den büyüktür, bu yüzden $L(x)$ tanımlıdır ve 0 ile 1 arasındadır. $x = 0$ için $L(0) = \frac{1}{1 + 1} = \frac{1}{2}$ buluruz. Bazı değerler:

| $x$ | $-4$ | $-2$ | $-1$ | 0 | 1 | 2 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $L(x)$ | $0.0180$ | $0.1192$ | $0.2689$ | $0.5$ | $0.7311$ | $0.8808$ | $0.9820$ |

$x$ büyüdükçe $e^{-x}$ sayısı 0'a yaklaşır, bu yüzden $L(x)$ sayısı $\frac{1}{1 + 0} = 1$ değerine yaklaşır. $x$ çok sola gittikçe $e^{-x}$ sınırsız büyür, bu yüzden $L(x)$ sayısı 0'a yaklaşır. $y = 0$ ve $y = 1$ doğruları, S17'deki anlamda grafiğin yatay asimptotlarıdır. $x$ arttıkça $e^{-x}$ azalır, payda azalır ve kesir artar. Yani $L$ bütün sayı doğrusunda artandır.

::: proposition prop:twf-logistic (Lojistik fonksiyonun simetrisi)
Her gerçek $x$ için $L(-x) = 1 - L(x)$ olur. Yani $L$ grafiği, $(0, \frac{1}{2})$ noktası etrafındaki yarım dönüşle kendi üzerine gider.
:::

::: proof
$L(-x) = \frac{1}{1 + e^{x}}$ kesrinin payını ve paydasını $e^{-x}$ ile çarpın:
$$ L(-x) = \frac{e^{-x}}{e^{-x} + 1} = \frac{(1 + e^{-x}) - 1}{1 + e^{-x}} = 1 - \frac{1}{1 + e^{-x}} = 1 - L(x). $$
$(0, \frac{1}{2})$ etrafındaki yarım dönüş $(x, y)$ noktasını $(-x, 1 - y)$ noktasına götürür. $y = L(x)$ ise özdeşlik gereği $1 - y = L(-x)$ olur, bu yüzden görüntü nokta yine grafik üzerindedir.
:::

Demek ki lojistik fonksiyon ne çifttir ne tek, ama kendine özgü bir simetrisi vardır: grafiği, orta noktası etrafında yarım dönüşten sonra aynı görünür. @fig:twf-logistic S biçimini gösteriyor. $x$, 0'ın çok altındayken $e^{-x}$ terimi 1'den çok büyüktür, bu yüzden $L(x) = \frac{1}{1 + e^{-x}}$ sayısı $\frac{1}{e^{-x}} = e^x$ sayısına yakındır. Çok solda lojistik eğri ile üstel eğri neredeyse çakışır. Tavan, $x = 0$ yakınında devreye girer.

::: figure fig:twf-logistic {fig=s24-twf-logistic width=0.85}
$L(x) = \frac{1}{1 + e^{-x}}$ lojistik fonksiyonu, $y = 0$ ve $y = 1$ asimptotları arasında kalır ve $(0, \frac{1}{2})$ noktasından geçer. İnce $y = e^x$ eğrisi solda onu izler ve $x = -1$ yakınında ondan ayrılır.
:::

::: example ex:twf-rumour (Dedikodu)
Dedikodu için bir model şudur:
$$ N(t) = \frac{1000}{1 + 999 e^{-t}}, $$
burada $N(t)$, $t$ gün sonra dedikoduyu bilen öğrenci sayısıdır. Başlangıçta $N(0) = \frac{1000}{1000} = 1$ olur. Yuvarlanmış bazı değerler:

| $t$ (gün) | 0 | 2 | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $N(t)$ | 1 | 7.3 | 51.8 | 287.7 | 749.0 | 956.6 | 993.9 |
| $e^t$ | 1 | 7.4 | 54.6 | 403.4 | 2981 | 22026 | 162755 |

İlk dört gün $N(t)$ ile $e^t$ birbirine yakındır. Sonra üstel fonksiyon kaçıp gider, $N(t)$ ise 1000'in altında düzleşir. Okulun yarısı dedikoduyu $999 e^{-t} = 1$ olduğunda, yani $t = \ln 999 \approx 6.9$ günde bilir. Bölüm 2, $N(t) = 1000\,L(t - \ln 999)$ olduğunu gösterir: $N$ grafiği, $L$ grafiğinin $\ln 999$ kadar sağa ötelenip 1000 çarpanıyla yukarı doğru uzatılmış hâlidir.
:::

Lojistik eğriler, büyüyüp sonra duran birçok süreci anlatır: yiyeceği sınırlı bir adadaki hayvan nüfusu, yeni bir telefonun satışları, bir kasabada bir hastalığın yayılması. Biyolojide tavana taşıma kapasitesi denir. Her durumda erken büyüme üstel görünür ve üstel fonksiyonla yapılan bir tahmin gerçeği aşar.

::: pitfall pit:twf-never-reaches (Tavana hiç ulaşılmaz)
Her $x$ için $L(x) < 1$ olur, çünkü $1 + e^{-x}$ paydası her zaman 1'den büyüktür. Bu yüzden $L(10) \approx 0.99995$ olsa bile “lojistik fonksiyon $x = 10$ noktasında 1'e ulaşır” cümlesi yanlıştır. Dedikodu modelinde $N(t)$ sayısı 1000'e yaklaşır ama ona hiç eşit olmaz. Gerçek bir okul farklıdır: birkaç gün sonra her öğrenci dedikoduyu bilir. Model eğilimi anlatır, son öğrenciyi değil.
:::

::: check chk:twf-exp-log
1. $e^x = 5$ ve $\ln x = -2$ denklemlerini çözün. İki cevabı @fig:twf-exp-log içindeki grafiklerde işaretleyin.
2. $L(3)$ ve $L(-3)$ değerlerini dört ondalık basamağa kadar hesaplayın ve toplamlarının 1 olduğunu kontrol edin.
3. $L(x) = \frac{e^x}{e^x + 1}$ olduğunu gösterin.
4. Dedikodu modelinde kaç gün sonra 900 öğrenci dedikoduyu bilir?
:::
