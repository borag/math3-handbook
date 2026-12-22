---
title: Klasik kesikli dağılımlar
source: content/P1-probability/05-discrete-distributions/index.md
source_hash: "1fbc799f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1875'ten 1894'e kadar Prusya ordusu, her ordu birliği ve her yıl için bir at tekmesiyle ölen askerlerin sayısını kaydetti. Böyle bir ölüm nadirdir ve kimse onu önceden kestiremez. Yine de sayılar bir yasaya uyar. 1898'de Ladislaus von Bortkiewicz bu birlik-yıllarından 200 tanesini aldı ve kaç tanesinde hiç ölüm olmadığını, kaç tanesinde bir ölüm, iki ölüm ve daha fazlası olduğunu saydı [@bortkiewicz1898]. @fig:dl-rare-events onun saydıklarını, $\lambda = 0.61$ için $200 \, e^{-\lambda} \lambda^k / k!$ formülünün tahminleriyle karşılaştırıyor. İki çubuk kümesi birbirine neredeyse eşittir.

::: figure fig:dl-rare-events {fig=p1-rare-events width=1}
At tekmesi verileri. (a) 0, 1, 2, 3 ve 4 ölümlü birlik-yıllarının sayısı (çubuklar) ve ortalaması 0.61 olan Poisson dağılımının tahmin ettiği sayı (noktalar). (b) Aynı karşılaştırma, 200 birlik-yılının oranları olarak ve küçük hücrelerin görünmesini sağlayan bir ölçekte.
:::

Bu formül Poisson dağılımıdır ve bu bölüm onun neden uyduğunu açıklar. Her askerin bir yıl içinde ölme şansı küçüktür ve asker sayısı çoktur. Çok sayıda bağımsız şans arasında seyrek olayların sayısı, şansların ayrıntısı ne olursa olsun, Poisson dağılımına yakındır. Aynı dağılım bir sayfadaki yazım hatalarını, bir yardım hattına bir dakikada gelen çağrıları ve bir saniyedeki atom bozunmalarını da sayar.

Poisson dağılımı, altı klasik kesikli dağılımdan biridir. Hepsi tek bir basit modelden doğar: her biri başarı ya da başarısızlık olan bir deneme dizisi. Bernoulli dağılımı tek bir denemeyi anlatır. Binom dağılımı $n$ bağımsız denemedeki başarıları sayar. Geometrik dağılım ve negatif binom dağılımı, ilk başarıya ya da $r$'inci başarıya kadar yapılan denemeleri sayar. Hipergeometrik dağılım, bir torbadan geri koymadan çektiğimizde başarıları sayar. Poisson dağılımı, denemeler çok ve başarılar nadir olduğunda binom dağılımının limitidir. Bölüm 3 bu dağılımlardan dördünü örnek olarak gördü (@ex:rv-pmf-examples). Burada her birinin beklenen değeri, varyansı, şekli ve anlattığı durumlar verilir. Sonunda bir tablo hepsini bir araya toplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir deneyin tarifinde Bernoulli, binom, geometrik, negatif binom, hipergeometrik ve Poisson dağılımlarını tanımak;
- her biri için olasılıkları, beklenen değerleri ve varyansları hesaplamak ve beklenen değer ile varyans formüllerini ispatlamak;
- geometrik dağılımın belleksiz olma özelliğini ispatlamak ve bunun bir bekleme süresi için ne anlama geldiğini açıklamak;
- hipergeometrik dağılımın binom dağılımına ne zaman yakın olduğuna karar vermek ve limiti ispatlamak;
- $np \to \lambda$ olan binom dağılımlarının, ortalaması $\lambda$ olan Poisson dağılımına yakınsadığını ispatlamak ve seyrek olaylar için Poisson dağılımını kullanmak;
- at tekmesi verileri gibi sayımlara bir Poisson dağılımı uydurmak ve uyumu değerlendirmek.

## Ön koşullar

Bölüm 2'den bağımsız olayları ve sonsuz yazı tura atma modelini bilmeniz gerekir (@def:mutually-independent, @thm:cp-coin-tossing). Bölüm 3'ten kesikli rastgele değişkenleri ve olasılık kütle fonksiyonlarını bilmeniz gerekir (@def:rv-discrete, @def:pmf). Bölüm 4'ten beklenen değeri, doğrusallığı, varyansı ve kuyruk formülünü bilmeniz gerekir (@def:expectation-discrete, @thm:linearity-expectation, @prop:variance-formula, @prop:tail-formula). Analiz dersinden geometrik seriyi (@eq:ser-geometric), kuvvet serilerinin türevini (@thm:power-series-differentiable), binom serisini (@thm:binomial-series) ve $(1 + x/n)^n \to e^x$ limitini (@prop:elem-exp-limit) bilmeniz gerekir.
