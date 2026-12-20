---
title: "Bir eğrinin altında ne kadar alan var? Dikdörtgenleri toplamak"
source: content/S24-precalculus/10-area-rectangles/index.md
source_hash: "8a797aab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köşeleri $(0, 0)$ ve $(1, 1)$ olan birim kareyi ve onun içindeki $y = x^2$ parabolünü çizin. Parabol kareyi iki parçaya böler. Karenin ne kadarı parabolün altında kalır? $y = x$ köşegeni parabolün üstündedir, bu yüzden parabolün altındaki bölge, köşegenin altındaki üçgenden küçüktür ve bu üçgenin alanı $\frac12$'dir. Peki ne kadar küçüktür? Okuldan bilinen hiçbir formül, kenarlarından biri eğri olan bir bölgenin alanını vermez. Tek istisna dairedir ve onun formülü bile bir limite ihtiyaç duymuştur. Arşimet bu soruyu iki bin yıldan daha uzun zaman önce cevapladı. Cevap tam olarak $\frac13$'tür ve bu bölüm bunun nedenini gösteriyor.

::: figure fig:are-opening {fig=s24-are-opening width=0.42}
Birim karenin içindeki $y = x^2$ parabolü. Altındaki bölge boyalıdır ve kesik çizgiyle gösterilen köşegen kareyi ikiye böler. Boyalı alan kaçtır?
:::

@fig:are-opening içindeki resim soruyu gösteriyor. Cevabın fikri eski ve sadedir: bölgeyi ince şeritlere kesin, her şeridi bir dikdörtgenle değiştirin ve dikdörtgenlerin alanlarını toplayın. Toplam alanın kendisi değildir ama ona yaklaşır ve şeritler inceldikçe daha da yaklaşır. S20'deki kareler ve küpler toplamı formülleriyle ve Bölüm 8'deki limitlerle “yaklaşır” sözünü kesin bir değere çevireceğiz. Aynı toplamlar, bir hız göstergesinden alınan yolu ve $\ln 2$ sayısını da hesaplar.

::: note {for=teachers}
@sec:are-rectangles sol ve sağ toplamları tanımlar, bunların artan bir fonksiyonun alanını aralarına aldığını gösterir ve aralarındaki farkın $\frac{(f(b) - f(a))(b - a)}{n}$ olduğunu ispatlar. @sec:are-sums, $x^2$ ve $x^3$ eğrilerinin altındaki alanları kesin olarak bulmak için S20'deki kareler ve küpler toplamını ve Bölüm 8'deki sıkıştırmayı kullanır. Parabol kesiti için Arşimet teoremini ispatlar ve 1'den 2'ye kadar $\frac1x$ eğrisinin altındaki alanı $\ln 2$ olarak bulur. @sec:are-midpoint-trapezoid, hataları $\frac{1}{n^2}$ gibi küçülen orta nokta ve yamuk toplamlarını karşılaştırır. @sec:are-distance, bir hız grafiğinin altındaki alanı yol olarak okur ve işaretli alanı tanıtır. @sec:are-area-function sağ uç noktayı hareket ettirir ve alan fonksiyonunun eğiminin eğrinin yüksekliği olduğunu gösterir. Bölümde “integral” ya da “ters türev” sözcükleri hiç kullanılmaz: bu N1'in işidir. Bir eğriyle sınırlanan bir bölgenin, S3'teki iki özellikle birlikte bir alanı olduğunu kabul ederiz. Sık yapılan hatalar, sol toplamı her fonksiyon için bir alt sınır saymak ve yamuk toplamının uçlarını tam ağırlıkla saymaktır. Öğrenciler ayrıca işaretli alanı toplam yolla karıştırır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $n$ şeritle bir aralıkta bir fonksiyonun sol ve sağ toplamlarını hesaplamak ve artan ya da azalan bir fonksiyon için her birinin hatasını sınırlamak;
2. $x$, $x^2$ ve $x^3$ eğrilerinin altındaki alanları toplamların limiti olarak kesin olarak bulmak ve parabol kesitinin alanı için Arşimet teoremini ispatlamak;
3. orta nokta ve yamuk toplamlarını hesaplamak ve hatalarının sol ve sağ toplamların hatalarından neden çok daha hızlı küçüldüğünü açıklamak;
4. bir hız grafiğinden ya da bir tablodan yolu bulmak ve işaretli alanı toplam alandan ayırt etmek;
5. bir eğrinin alan fonksiyonunu anlatmak ve $x$ noktasındaki eğiminin eğrinin $x$ noktasındaki yüksekliği olduğunu açıklamak.

## Başlamadan önce

S3'ten [[area|alan]] gerekir: bir bölge başka bir bölgenin içindeyse alanı ondan fazla olamaz ve parçaların alanları toplanır. S9'dan [[speed|hız]] ve [[distance-time-graph|yol-zaman grafikleri]] gerekir. S7'den [[trapezoid|yamuk]] ve alanı gerekir: paralel kenarların ortalaması çarpı yükseklik. S18'den [[natural-log|doğal logaritma]] ve çarpım kuralı @thm:logl-product gerekir. S20'den [[sigma-notation|toplam sembolü]] @def:sig-sigma, [[telescoping-sum|teleskopik toplam]] @thm:sig-telescope, @prop:gau-first-n içindeki $1 + 2 + \dots + n$ toplamı, [[square-pyramidal-number|kareler toplamı]] @thm:sqc-squares ve küpler toplamı @thm:sqc-cubes gerekir. Bölüm 8'den [[limit-of-sequence-school|dizinin limiti]] @def:sql-limit, kurallar @thm:sql-rules ve sıkıştırma @thm:sql-squeeze gerekir.
