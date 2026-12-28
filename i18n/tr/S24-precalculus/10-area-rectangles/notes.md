---
title: Notlar
source: content/S24-precalculus/10-area-rectangles/notes.md
source_hash: "32866fd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arşimet, MÖ üçüncü yüzyılda, *Parabolün Dörtgenleştirilmesi* adlı eserinde parabol kesitinin alanını buldu. Kesiti üçgenlerle doldurdu: önce bir büyük üçgen, sonra boşluklara iki küçük üçgen, sonra dört üçgen ve böyle devam etti. Her yeni sıranın alanı bir önceki sıranın alanının $\frac14$ kadarıdır. Bu yüzden toplam alan, büyük üçgenin alanının $1 + \frac14 + \frac{1}{16} + \dots = \frac43$ katıdır [@heath1897]. Sonucu olmayana ergi yoluyla ispatladı. Bu yönteme tüketme yöntemi denir.

On yedinci yüzyılda bu bölümdeki toplamlar bir yönteme dönüştü. Bonaventura Cavalieri bölgeleri dilim dilim karşılaştırdı. Pierre de Fermat, genişlikleri bir geometrik dizi oluşturan dikdörtgenlerle her üs için $x^m$ eğrisinin altındaki alanı buldu. Bu yol, kuvvet toplamları için formüllere ihtiyaç bırakmaz [@fermat1679]. John Wallis, 1656 tarihli *Arithmetica Infinitorum* adlı eserinde büyük $n$ için $\frac{0^m + 1^m + \dots + n^m}{(n + 1)\,n^m}$ oranlarını hesapladı ve bu oranların $\frac{1}{m + 1}$ değerine yakınsadığını tahmin etti [@wallis1656]. Grégoire de Saint-Vincent ve Alphonse Antonio de Sarasa, 1650 dolaylarında $\frac1x$ hiperbolünün altındaki alanların logaritma gibi davrandığını fark etti. Bu, @prop:are-stretch önermesindeki sonuçtur [@maor1994].

Isaac Newton ve Gottfried Wilhelm Leibniz, 1660'lı ve 1670'li yıllarda, alan fonksiyonunun eğiminin eğrinin yüksekliği olduğunu birbirinden bağımsız olarak keşfetti. Bu, @sec:are-area-function kısmındaki bağlantıdır. Bu keşif, alan bulmanın zor işini, verilen bir eğime sahip bir fonksiyonu tahmin etmenin daha kolay işine çevirdi. Buna *analizin temel teoremi* denir [@stillwell2010]. Alanın toplamların limiti olarak tanımı daha sonra geldi. Augustin-Louis Cauchy 1823'te alanı sol toplamlarla tanımladı. Bernhard Riemann ise 1854'te her şeridin herhangi bir noktasını kullanan genel tanımı verdi [@riemann1867; @grabiner1983].

## Buradan nereye

N1 Analiz, bir fonksiyonun *integralini*, bu bölümdekilere benzer toplamların limiti olarak tanımlar. Bu toplamlarda şeritlerin genişlikleri herhangi bir değer olabilir ve her şeritte herhangi bir nokta alınabilir. Her sürekli fonksiyon için limitin var olduğunu ispatlar. @thm:are-slope-height teoremindeki bağlantıyı analizin temel teoremi olarak genel durumda ispatlar ve eğimi $f$ olan bir $G$ fonksiyonuna $f$'nin *ters türevi* der. Orta nokta, yamuk ve Simpson kuralları sayısal analizde yeniden karşımıza çıkar. $\frac1x$ eğrisinin altındaki alan, birçok kitapta $\ln$ fonksiyonunun tanımı olur. Bölüm 12, eğimi ve alanı bir kez daha yan yana koyar.

## Başka kitaplar

Courant ve Robbins [@courant1996], alanı toplamların limiti olarak ve eğimlerle alanlar arasındaki bağlantıyı tarihçeyle birlikte, ağır bir gösterim kullanmadan açıklar. Simmons [@simmons1981] ve Spivak [@spivak2008] integrali analize giriş dersinde ele alır. Spivak bunu tam ispatlarla yapar. Stillwell [@stillwell2010] ve Maor [@maor1994], hiperbolün altındaki alanın ve logaritmanın hikâyesini anlatır. Heath'in Arşimet yayımı [@heath1897], *Parabolün Dörtgenleştirilmesi* eserini İngilizce olarak içerir.
