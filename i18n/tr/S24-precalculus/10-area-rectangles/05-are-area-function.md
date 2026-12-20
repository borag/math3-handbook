---
title: "Fonksiyon olarak alan"
source: content/S24-precalculus/10-area-rectangles/05-are-area-function.md
source_hash: "da3b12cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar $[a, b]$ aralığı sabitti ve alan bir sayıydı. Şimdi sol uç $a$'yı sabit tutun ve sağ ucun hareket etmesine izin verin. O zaman alan sağ uca bağlı olur ve bir fonksiyon hâline gelir. Bu fonksiyon, bölümün en derin gerçeğini saklar: eğimi, eğrinin yüksekliğidir.

## Alan fonksiyonu

::: definition def:are-area-function (Alan fonksiyonu)
$f$, $a$'yı içeren bir aralıkta tanımlı bir fonksiyon olsun. $f$'nin $a$'dan başlayan **alan fonksiyonu**, $x \ge a$ için $A(x)$ değeri, $f$'nin grafiği ile $x$ ekseni arasında $a$'dan $x$'e kadar kalan işaretli alan olan $A$ fonksiyonudur. $A(a) = 0$ alırız.
:::

Çizerken $f$'nin değişkenini $t$ diye yazarız ve $x$ harfini hareket eden sağ uç için ayırırız, @fig:are-area-function içindeki gibi. Önceki kısımlar, birçok fonksiyonun alan fonksiyonunu bir arada verir.

| $f(t)$ | başlangıç $a$ | $A(x)$ | gerekçe |
|---|---|---|---|
| $c$ (sabit, $c \ge 0$) | 0 | $cx$ | bir dikdörtgen |
| $t$ | 0 | $\frac{x^2}{2}$ | bir üçgen |
| $t^2$ | 0 | $\frac{x^3}{3}$ | @thm:are-powers |
| $t^3$ | 0 | $\frac{x^4}{4}$ | @thm:are-powers |
| $\frac1t$ | 1 | $\ln x$ | @sec:are-sums |
| $9.8\,t$ | 0 | $4.9\,x^2$ | @ex:are-galileo |

Bir işaretli hız için, başlangıçtan itibaren alan fonksiyonu, $x$ anına kadar konumdaki değişimdir. Yani bir işaretli hızın alan fonksiyonu, başlangıçtan ölçülen konumdur. Bir akış hızı için ise depodaki hacimdir. Alan fonksiyonu, yol sayacının göstergesi gibi biriken bir toplamdır.

::: figure fig:are-area-function {fig=s24-are-area-function width=0.8}
Solda, $f(t) = t^2$ eğrisinin altında 0'dan $x$'e kadar uzanan bölge; alanı $A(x) = \frac{x^3}{3}$'tür. Sağda, $A$'nın grafiği ve ona $x = 1$ noktasında değen doğru. Bu doğrunun eğimi 1'dir, yani $f(1)$'dir.
:::

## Alan fonksiyonunun eğimi

Tabloya yeniden bakın: $t^2$'nin alan fonksiyonu $\frac{x^3}{3}$, $t^3$'ün alan fonksiyonu $\frac{x^4}{4}$'tür. $f$'nin büyük olduğu yerde $A$ hızlı büyür, $f$'nin küçük olduğu yerde $A$ yavaş büyür. $f$'nin negatif olduğu yerde $A$ azalır. $A$, $x$'te ne kadar hızlı büyür? Sağ ucu küçük bir $h > 0$ için $x$'ten $x + h$'ye götürün. Alan, bölgenin $x$ ile $x + h$ arasındaki ince şeridi kadar artar ve bu şerit, yüksekliği $f(x)$ ve genişliği $h$ olan bir dikdörtgene yaklaşık eşittir:
$$ A(x + h) - A(x) \approx f(x)\,h, \qquad \text{yani} \qquad \frac{A(x + h) - A(x)}{h} \approx f(x). $$
Sol taraf, @sec:sec-average-rate kısmındaki gibi, $A$'nın grafiğinin $x$'ten $x + h$'ye kirişinin eğimidir. Sonraki teorem, artan bir $f$ için “yaklaşık”ı kesinleştirir.

::: theorem thm:are-slope-height (Alanın eğimi yüksekliktir)
$f \ge 0$ bir aralıkta artan olsun, $A$ onun $a$'dan başlayan alan fonksiyonu olsun ve $x$ ile $x + h$ aralıkta yer alsın, $h > 0$ olsun. O zaman
$$ f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h). $$
Dolayısıyla $h$ küçüldükçe $f(x + h)$ istediğimiz kadar $f(x)$'e yaklaşıyorsa, $A$'nın $x$'ten $x + h$'ye kirişinin eğimi $f(x)$'e yakınsar.
:::

::: proof
$A(x + h) - A(x)$ farkı, bölgenin $x$ ile $x + h$ arasındaki şeridinin alanıdır. Bu, tek şeritli @prop:are-between önermesidir: şerit, ikisinin de genişliği $h$ olan, yüksekliği $f(x)$ olan dikdörtgenle yüksekliği $f(x + h)$ olan dikdörtgenin arasında kalır. Yani $f(x)\,h \le A(x + h) - A(x) \le f(x + h)\,h$. $h > 0$ sayısına bölün. İkinci iddia için $h = \frac1n$ alın. Bölüm, $f(x)$ ile $f\big(x + \frac1n\big)$ arasında sıkışır. Bu yüzden $f\big(x + \frac1n\big) \to f(x)$ olduğunda @thm:sql-squeeze gereğince $f(x)$'e yakınsar.
:::

Aynısı, eşitsizlikler ters çevrilerek azalan bir $f$ için ve $h < 0$ için de geçerlidir. Bu kitaptaki fonksiyonlar için $f(x + h)$ üzerindeki koşul sağlanır. Grafiğinde sıçrama olan bir fonksiyon bu koşulu bozar ve N1 bunu süreklilik adıyla inceler.

::: example ex:are-cube-slope (x küpün üçte birinin eğimi)
$t^2$'nin alan fonksiyonu olan $A(x) = \frac{x^3}{3}$ için kirişin eğimi şudur:
$$ \frac{A(x + h) - A(x)}{h} = \frac{(x + h)^3 - x^3}{3h} = \frac{3x^2 h + 3x h^2 + h^3}{3h} = x^2 + xh + \frac{h^2}{3}. $$
$h = \frac1n \to 0$ iken bu, @thm:sec-power teoreminin öngördüğü gibi $x^2 = f(x)$'e yakınsar. $x = 1$ için eğim 1'dir. @fig:are-area-function bunu, $A$'nın grafiğine $\left(1, \frac13\right)$ noktasında değen doğru olarak gösterir.
:::

## Eğimlerden alanlara

Teorem iki yönde de işler. Alanlardan eğimleri hesaplar, eğimlerden de alanları hesaplar. Bir $f$'nin alan fonksiyonunu aradığımızı ve her $x$'te eğimi $f(x)$ olan bir $G$ fonksiyonu tahmin ettiğimizi varsayın. O zaman alan fonksiyonu $A$ ile tahminimiz $G$'nin her yerde aynı eğimi vardır. Her yerde aynı eğime sahip iki fonksiyon bir sabit kadar farklıdır ve bunu N1 ispatlar. $A(a) = 0$ olduğundan şunlar elde edilir:
$$ A(x) = G(x) - G(a), \qquad \text{ve } a \text{ ile } b \text{ arasındaki alan: } G(b) - G(a). $$

::: example ex:are-fourth-power (t'nin dördüncü kuvvetinin altındaki alan)
$f(t) = t^4$ için $G(x) = \frac{x^5}{5}$ tahmin edin. Kirişinin eğimi, binom teoremi gereğince şudur:
$$ \frac{(x + h)^5 - x^5}{5h} = x^4 + 2x^3 h + 2x^2 h^2 + x h^3 + \frac{h^4}{5}, $$
ve bu, $h \to 0$ iken $x^4$'e yakınsar. Yani $t^4$'ün altında 1'den 2'ye kadar alan $\frac{32}{5} - \frac15 = \frac{31}{5} = 6.2$'dir. On şeritli bir orta nokta toplamı $6.1883$ verir ve bu uyuşur.
:::

Bu, Bölüm 9'un ve bu bölümün iki sorusu arasındaki bağdır. Bölüm 9 bir eğrinin eğimini, bu bölüm eğrinin altındaki alanı sorar. Teorem, bu iki sorunun birbirinin tersi olduğunu söyler: alan fonksiyonunun eğimi, ilk fonksiyondur. Analiz bu bağ üzerine kuruludur ve N1 onu tam genellikle ispatlar.

::: pitfall pit:are-start (Başlangıç önemlidir)
Alan fonksiyonu başlangıcına bağlıdır. $t$'nin 0'dan başlayan alan fonksiyonu $\frac{x^2}{2}$, 2'den başlayan alan fonksiyonu $\frac{x^2}{2} - 2$'dir. İkisinin de $x$'teki eğimi $x$'tir. Farklı başlangıçlar, bir sabit kadar farklı fonksiyonlar verir ve bu fark, iki başlangıç arasındaki alandır. Bir alanı $G(b) - G(a)$ diye hesaplarken, doğru eğime sahip her $G$ tahmini işe yarar, çünkü sabit sadeleşir.
:::

::: check chk:are-area-function
1. $f(t) = 3$ fonksiyonunun $a = 1$'den, $f(t) = 2t$ fonksiyonunun $a = 0$'dan başlayan alan fonksiyonunu yazın.
2. Tabloyu kullanarak $t^3$'ün altında 2'den 3'e kadar alanı bulun.
3. $A(x) = \frac{x^2}{2}$ için $x$'ten $x + h$'ye kirişin eğimini ve $h \to 0$ iken limitini hesaplayın.
4. Bir $v$ işaretli hızının 0'dan başlayan alan fonksiyonu $0 \le x \le 3$ için $A(x) = 3x^2 - x^3$'tür. Cisim $x = 2$ anında nerededir? $x = 2$ anında ileri doğru mu hareket ediyor?
:::
