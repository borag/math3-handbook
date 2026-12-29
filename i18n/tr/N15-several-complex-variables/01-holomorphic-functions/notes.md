---
title: "Notlar"
source: content/N15-several-complex-variables/01-holomorphic-functions/notes.md
source_hash: "93c4fddf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

William Osgood 1899'da, sınırlı bir fonksiyonun, her değişkene göre analitikse analitik olduğunu ispatladı. Sınırlılığın gerekli olup olmadığını açık bıraktı [@osgood1899]. Cevabı Kısım 4.3 verir.

Henri Poincaré 1907'de, $\mathbb{C}^2$ içindeki iki bölgeden birinin öteki üzerine gönderilmesinin her zaman mümkün olmadığını gösterdi. Yuvarın grubunu da buldu [@poincare1907a]. Yöntemi, dönüşümlerin sınırda da düzenli olduğunu varsayar. Karl Reinhardt 1921'de buna dikkat çekti ve bu varsayım olmadan ilerledi. Reinhardt'ın makalesi yuvarı ve bidiski ayırır [@reinhardt1921].

Henri Cartan'ın 1931 tarihli uzun makalesi, teklik teoremini yinelemelerle ispatlar ve ondan sınırlı çembersel simetrik bölgeler üzerine teoremi (@cor:hsev-circular) elde eder; ikisi de iki değişkenlidir. Bir dipnot, çembersel simetrik bölgeler için bu ispatın 1930 tarihli notunda zaten bulunduğunu söyler. Dipnot, Cartan teoremi duyurduğunda Heinrich Behnke'nin bu bölgelerin bir kısmı için bir ispat yayımladığını da ekler [@cartan1931].

## Buradan nereye

Bölüm 2, yalnızca koordinatların mutlak değerlerine bağlı bölgeleri ve $n = 1$ için yanlış olan ilk teoremi inceler: bir delik kaybolabilir. Bölüm 5 ve 6 $\bar\partial$-denklemini çözer. Bölüm 8 sıfır kümelerine ve birebir dönüşümlere geri döner. Bölüm 11 bölgeleri Bergman metriğiyle ölçer.

Sınırlı bir bölgenin otomorfizma grubu küçüktür: bir otomorfizma, bir noktadaki değeri ve türeviyle belirlenir. $\mathbb{C}^2$'nin grubu çok daha büyüktür, bkz. @exr:hsev-shears. Jean-Pierre Rosay ve Walter Rudin, $\mathbb{C}^n$'nin kendi içine dönüşümlerini inceler [@rosayrudin1988].

## Başka kitaplar

Lars Hörmander [@hormander1990], R. Michael Range [@range1986] ve Steven Krantz [@krantz2001] çok değişkenli karmaşık analiz üzerine ders kitapları yazdı.

## Lean

Mathlib'de bir simit üzerindeki integral `torusIntegral` olarak, analitik fonksiyonlar için özdeşlik teoremi, maksimum ilkesi ve Liouville teoremi vardır [@mathlib2026]. Bir polidisk üzerinde Cauchy formülünü, Osgood lemmasını ya da formlar üzerindeki $\bar\partial$ operatörünü orada bulamadık. @exr:hsev-lean içindeki ifade karmaşık türevlenebilirlikten başlar ve eksik formülün yerini dilimler alır.
