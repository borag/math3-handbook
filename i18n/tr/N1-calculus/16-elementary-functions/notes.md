---
title: Notlar
source: content/N1-calculus/16-elementary-functions/notes.md
source_hash: "812630dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sinüs, kosinüs ve arktanjant serileri ilk olarak Hindistan'ın güneyindeki Kerala'da, yaklaşık 1350 ile 1425 yılları arasında yaşamış olan Madhava tarafından bulundu. Madhava, arktanjant serisinde $x = 1$ alarak $\pi/4$ için @prop:leibniz-pi içindeki seriyi elde etti. Bu, Gregory ve Leibniz'in aynı seriyi Avrupa'da yeniden bulmasından iki yüz yıldan fazla önceydi [@oconnor2000m]. Arşimet, @sec:elem-irrational içindeki çokgenleri 96 kenara kadar elle hesapladı. Her karekök için dikkatli sınırlar kullandı ve *Measurement of a circle* adlı eserinde $3\tfrac{10}{71} < \pi < 3\tfrac17$ eşitsizliğini ifade etti [@heath1921].

Leonhard Euler bu fonksiyonları analizin merkezine koydu. 1748 tarihli *Introduction to the analysis of the infinite* adlı kitabı, üstel fonksiyonu, logaritmayı, sinüsü ve kosinüsü artık bir şekildeki uzunluklar olarak değil, serilerle verilen fonksiyonlar olarak ele alır. Euler $e$ ve $\pi$ harflerini de yerleştirdi [@oconnor1998e]. Aynı kitap $e^{ix} = \cos x + i \sin x$ formülünü verir. Bu formül $\exp$, $\sin$ ve $\cos$ serilerini karmaşık sayılar aracılığıyla birleştirir. Bu cilt gerçek sayılarla kalır, bu yüzden formül burada yer almaz. Formül, $\sin$ ve $\cos$ serilerinin neden $\exp$ serisinin parçalarına benzediğini ve @sec:elem-hyperbolic içinde aynı özdeşliklerin neden başka işaretlerle bulunduğunu açıklar.

Johann Heinrich Lambert 1768'de $\pi$ sayısının irrasyonel olduğunu ispatladı. Tanjantı sürekli kesir olarak açtı ve sıfırdan farklı her rasyonel $x$ için $\tan x$ sayısının irrasyonel olduğunu gösterdi. $\tan(\pi/4) = 1$ olduğundan $\pi/4$ sayısı rasyonel değildir [@oconnor2004l]. @thm:pi-irrational içindeki kısa ispat, onu 1947'de tek sayfada yayımlayan Ivan Niven'e aittir [@niven1947]. @prop:e-irrational içinde $e$ sayısının irrasyonel olduğunun ispatı Euler ve Fourier'ye dayanır. Hermite 1873'te $e$ sayısının, Lindemann ise 1882'de $\pi$ sayısının aşkın olduğunu ispatladı: ikisi de tam sayı katsayılı bir polinomun kökü değildir.

## Buradan nereye

Bölüm 17'de $\exp$, $\sin$ ve $\cos$ fonksiyonları, $y' = ky$ ve $y'' = -y$ diferansiyel denklemlerinin çözümleri olarak yeniden karşımıza çıkar. @exr:elem-exp-unique, o bölümdeki teklik teoreminin ilk durumudur. $\pi = 4\int_0^1 dt/(1 + t^2)$ integrali, sonraki bölümlerdeki sayısal integrasyon için bir deneme örneğidir. Machin formülü (@alg:machin), arktanjant serisinden $\pi$ sayısını bin basamağa kadar hesaplar. N2, Bölüm 3, bir eğrinin uzunluğunu tanımlar ve $(1, 0)$ noktasından $(\cos t, \sin t)$ noktasına kadar birim çemberin yayının uzunluğunun $t$ olduğunu ispatlar. Böylece $\pi$ sayısı çemberin uzunluğunun yarısıdır. Karmaşık üstel fonksiyon ve onunla birlikte $e^{ix} = \cos x + i \sin x$ formülü, karmaşık analiz cildinde gelir. Orada $\exp$, $\sin$ ve $\cos$ fonksiyonlarının serileri burada olduğu gibidir.

## Başka kitaplar

Rudin [@rudin1976, Bölüm 8], $\exp$, $\ln$, $\sin$ ve $\cos$ fonksiyonlarını bu bölümün yaptığı gibi kuvvet serilerinden kurar. Ancak baştan karmaşık sayılarla çalışır, böylece tek bir seri hepsini verir. Spivak [@spivak2008, Bölüm 15 ile 20 arası] ters yoldan gider. $\pi$ sayısını ve trigonometrik fonksiyonları alanlar ve integraller aracılığıyla, $\ln$ fonksiyonunu bir integral olarak, $\exp$ fonksiyonunu da onun tersi olarak tanımlar. $\pi$ ve $e$ sayılarının irrasyonel olduğunu Bölüm 16 ve 20'de ispatlar. Hairer ve Wanner [@hairer2008] tarihi izler; Euler ve Madhava serilerini ve çok sayıda tabloyu verir. Abbott [@abbott2015] kuvvet serilerini özenle ele alır ve bu fonksiyonların çoğunu alıştırmalara bırakır.
