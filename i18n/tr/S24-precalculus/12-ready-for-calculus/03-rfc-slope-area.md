---
title: "Eğim ve alan, yan yana"
source: content/S24-precalculus/12-ready-for-calculus/03-rfc-slope-area.md
source_hash: "89dd1756"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analiz, bir eğri hakkındaki iki soruyla başlar. Eğri bir noktada ne kadar diktir? Eğrinin altında ne kadar alan vardır? Bir eğri için iki cevap da bir limit ister. Bu kısımda iki soruyu da $y = 2^x$ için cevaplıyoruz ve iki sorunun birbirinin tersi olduğunu görüyoruz.

## 2 üzeri x'in 0'daki eğimi

$y = 2^x$ grafiği $(0, 1)$ noktasından geçer. $(0, 1)$ noktasından ve grafiğin ikinci bir noktası $(h, 2^h)$ üzerinden geçen doğru bir *kesendir* ve eğimi şudur:
$$ s(h) = \frac{2^h - 1}{h}, \qquad h \ne 0. $$
$h$ küçüldükçe kesen, eğriye $(0, 1)$ noktasında değen doğruya doğru döner. @fig:rfc-secants içindeki resim üç kesen ve $s(h)$ değerlerini gösteriyor.

| $h$ | 1 | 0.5 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|---|
| $s(h)$ | 1 | 0.8284 | 0.7177 | 0.69556 | 0.69339 |
| $s(-h)$ | 0.5 | 0.5858 | 0.6697 | 0.69075 | 0.69291 |

İki satır, tek bir sayıya iki yandan yaklaşır. Bu sayı $0.693\,1\ldots$ değeridir ve S18'de $\ln 2 = 0.693\,147\ldots$ olarak karşımıza çıkmıştı.

::: figure fig:rfc-secants {fig=s24-rfc-secants width=1}
(a) $y = 2^x$ eğrisi ve $(0, 1)$ noktasından $h = 1$, $h = \frac12$ ve $h = -1$ için çizilen kesenler. $(0, 1)$ noktasından geçen kesikli doğrunun eğimi $\ln 2$'dir. (b) $-1 \le h \le 1$ için kesen eğimi $s(h)$. $h = 0$'da tanımlı değildir. Orada $\ln 2$ yüksekliğinde içi boş bir nokta durur.
:::

::: proposition prop:rfc-secant (2 üzeri x'in kesen eğimleri)
$0 < h \le 1$ için şu eşitsizlikler geçerlidir:
$$ s(-h) < \ln 2 < s(h) \qquad\text{ve}\qquad s(h) - s(-h) < h. $$
Yani hem $s(h)$ hem $s(-h)$, $\ln 2$'ye $h$'den daha yakındır ve $h$ her iki yandan 0'a yaklaşırken $s(h)$, $\ln 2$'ye yakınsar.
:::

::: proof
$2^h = e^{h \ln 2}$ yazın ve $y = h \ln 2 > 0$ alın. @lem:rfc-exp-line gereğince $e^y > 1 + y$ olur, yani $2^h - 1 > h \ln 2$ ve $s(h) > \ln 2$. $y$ yerine $-y$ alınca $e^{-y} > 1 - y$ olur, yani $1 - 2^{-h} < h \ln 2$ ve $s(-h) = \frac{1 - 2^{-h}}{h} < \ln 2$.

Sonra $1 - 2^{-h} = 2^{-h}(2^h - 1)$ olduğundan $s(-h) = 2^{-h} s(h)$ olur ve şu eşitlik geçerlidir:
$$ s(h) - s(-h) = s(h)\left(1 - 2^{-h}\right) = h \, s(h) \, s(-h) = h \cdot 2^h s(-h)^2. $$
$2^h \le 2$ ve $s(-h) < \ln 2$ olduğundan son çarpan $2(\ln 2)^2 = 0.96 < 1$ sayısından küçüktür. Böylece $s(h) - s(-h) < h$ olur. $\ln 2$ sayısı $s(-h)$ ile $s(h)$ arasında bulunur, bu yüzden ikisi de ona $h$'den daha yakındır.
:::

$\ln 2$ sayısı, $y = 2^x$ eğrisinin $(0, 1)$ noktasındaki *eğimidir*. @sec:sec-shrinking kısmında bu ad her eğri için kesinleşir: bir noktadaki [[slope-of-curve|eğrinin eğimi]], kesen eğimlerinin yakınsadığı sayıdır. $(0, 1)$ noktasından geçen ve bu eğime sahip $y = 1 + x \ln 2$ doğrusu teğettir, yani @fig:rfc-secants içindeki kesikli doğrudur.

$y = b^x$ için aynı ispat $(0, 1)$ noktasında $\ln b$ eğimini verir. Böylece $y = e^x$, $y$ eksenini tam olarak 1 eğimle kesen tek $y = b^x$ eğrisidir.

::: pitfall pit:rfc-tiny-h (h'yi 0 yapmayın ve h'yi çok da küçültmeyin)
$h = 0$ için kesen eğimi $\frac{0}{0}$ olur ve bir değeri yoktur. Eğrinin eğimi, kesen eğimlerinin yakınsadığı sayıdır. Hesap makinesi ikinci bir tuzak kurar: yaklaşık 16 basamak tutar ve çok küçük $h$ için $2^h - 1$ bunların çoğunu kaybeder. Çift duyarlıkta $h = 10^{-12}$ için $0.69322$, $h = 10^{-15}$ için $0.66613$, $h = 10^{-16}$ için $0$ çıkar.
:::

## 2 üzeri x'in altındaki alan

Şimdi ikinci soru: $[0, 1]$ üzerinde $y = 2^x$ eğrisinin altındaki alan nedir? $[0, 1]$ aralığını genişliği $\frac1n$ olan $n$ şeride bölün. Eğri yükseldiği için, yüksekliği şeridin sol ucundaki değer olan dikdörtgen eğrinin altında kalır, yüksekliği sağ ucundaki değer olan dikdörtgen ise eğriyi örter. Toplayınca *sol toplam* $L_n$ ve *sağ toplam* $R_n$ elde edilir:
$$ L_n = \frac1n \sum_{k=0}^{n-1} 2^{k/n}, \qquad R_n = \frac1n \sum_{k=1}^{n} 2^{k/n}. $$
$A$ alanı bunların arasında yer alır. @fig:rfc-rectangles içindeki resim $n = 4$ durumunu gösteriyor.

::: figure fig:rfc-rectangles {fig=s24-rfc-rectangles width=1}
$[0, 1]$ üzerinde $y = 2^x$ eğrisinin altında dört şerit. (a) Sol yüksekliklerle çizilen dikdörtgenler eğrinin altında kalır ve toplam alanları $L_4 = 1.321$ olur. (b) Sağ yüksekliklerle çizilen dikdörtgenler bölgeyi örter ve toplam alanları $R_4 = 1.571$ olur.
:::

| $n$ | 4 | 10 | 100 | 1000 |
|---|---|---|---|---|
| $L_n$ | 1.3213 | 1.3933 | 1.4377 | 1.44220 |
| $R_n$ | 1.5713 | 1.4933 | 1.4477 | 1.44320 |

$R_n - L_n$ farkı $\frac{2 - 1}{n} = \frac1n$ olur, çünkü iki toplam ilk ve son terim dışında bütün terimleri paylaşır. Terimler bir [[geometric-sequence|geometrik dizi]] oluşturur ve bu dizinin toplamı limiti adlandırır.

::: proposition prop:rfc-area (2 üzeri x'in altındaki alan)
Sol ve sağ toplamlar $L_n = \frac{1}{s(1/n)}$ ve $R_n = \frac{1}{s(-1/n)}$ eşitliklerini sağlar ve ikisi de $\frac{1}{\ln 2} = 1.4427\ldots$ değerine yakınsar. Yani $[0, 1]$ üzerinde $y = 2^x$ eğrisinin altındaki alan $\frac{1}{\ln 2}$'dir.
:::

::: proof
$L_n$ toplamının terimleri, ilk terimi 1 ve oranı $q = 2^{1/n}$ olan bir geometrik dizi oluşturur ve $q^n = 2$'dir. Toplamı $\frac{q^n - 1}{q - 1} = \frac{1}{2^{1/n} - 1}$ olduğundan şu eşitlik geçerlidir:
$$ L_n = \frac{1}{n\left(2^{1/n} - 1\right)} = \frac{1}{s(1/n)}. $$
$R_n$ toplamının her terimi, $L_n$ toplamının bir teriminin $q$ katıdır, yani $R_n = 2^{1/n} L_n$. @prop:rfc-secant ispatında $s(-h) = 2^{-h} s(h)$ olduğunu görmüştük, bu yüzden $R_n = \frac{1}{s(-1/n)}$ olur. @prop:rfc-secant gereğince hem $s(1/n)$ hem $s(-1/n)$, $\ln 2$'ye yakınsar; bu yüzden limit kuralları (@thm:sql-rules) gereğince iki toplam da $\frac{1}{\ln 2}$'ye yakınsar. Alan her $n$ için $L_n$ ile $R_n$ arasında olduğundan bu limite eşittir.
:::

Demek ki alan, 0'daki eğimin çarpmaya göre tersidir. Bu, $2 - 1 = 1$ olmasından gelir: $3^x$ için alan $\frac{2}{\ln 3}$'tür. Her eğri için geçerli olan bağ sırada.

## İki soru nasıl birbirinin tersidir

@prop:rfc-area önermesinin ispatı her $x > 0$ için $[0, x]$ üzerinde de işler. Genişliği $\frac{x}{n}$ olan $n$ şeritle sol toplam $\frac{x}{n} \cdot \frac{2^x - 1}{2^{x/n} - 1} = \frac{2^x - 1}{s(x/n)}$ olur ve bu, $\frac{2^x - 1}{\ln 2}$ değerine yakınsar. Böylece $t = 0$ ile $t = x$ arasında $y = 2^t$ eğrisinin altındaki alan şudur:
$$ A(x) = \frac{2^x - 1}{\ln 2}. $$
Bu, $x$'in yeni bir fonksiyonudur: *alan fonksiyonu*. Eğimi nedir? $A$ fonksiyonunun $x$'teki kesen eğimi şudur:
$$ \frac{A(x + h) - A(x)}{h} = \frac{2^x \left(2^h - 1\right)}{h \ln 2} = 2^x \cdot \frac{s(h)}{\ln 2}, $$
bu da $h$, 0'a yaklaşırken $2^x$'e yakınsar. Alan fonksiyonunun $x$'teki eğimi, eğrinin $x$'teki yüksekliğidir. @fig:rfc-strip içindeki resim bunun yalnızca $2^x$ için değil, yükselen her eğri için neden geçerli olduğunu gösteriyor.

::: figure fig:rfc-strip {fig=s24-rfc-strip width=0.65}
Yükselen bir eğrinin $x$'e kadar altındaki $A(x)$ alanı ve $x$ ile $x + h$ arasındaki ince şerit $A(x + h) - A(x)$. Şerit, yüksekliği $f(x)$ olan bir dikdörtgenle yüksekliği $f(x + h)$ olan bir dikdörtgen arasında kalır. Bunlar kesikli doğrularla işaretlenmiştir.
:::

::: proposition prop:rfc-strip (Alanın eğimi yüksekliktir)
$f$ sürekli ve artan olsun ve $A(x)$, sabit bir noktadan $x$'e kadar $y = f(t)$ eğrisinin altındaki alan olsun. $h > 0$ için şu eşitsizlikler geçerlidir:
$$ f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h). $$
Yani $h$, 0'a yaklaşırken $A$ fonksiyonunun $x$'teki kesen eğimleri $f(x)$'e yakınsar.
:::

::: proof
$A(x + h) - A(x)$ farkı, $x$ ile $x + h$ arasında eğrinin altındaki şeridin alanıdır. $f$ artan olduğundan şerit, genişliği $h$ ve yüksekliği $f(x)$ olan dikdörtgeni içerir ve genişliği $h$, yüksekliği $f(x + h)$ olan dikdörtgenin içinde kalır. Üç alanı $h$'ye bölün. $h$, 0'a yaklaşırken $x + h$, $x$'e yakınsar ve süreklilik gereğince $f(x + h)$, $f(x)$'e yakınsar. Bu yüzden sıkıştırma teoremi (@thm:sql-squeeze) limiti verir. $h < 0$ için aynı akıl yürütme, $x$ ile $x + h$ yer değiştirerek işler.
:::

Bölüm 10, @thm:are-slope-height teoreminde aynı hikâyeyi başka eğriler için anlatır: önce alanı, sonra eğimi almak eğriyi geri verir. N1, eğime *türev*, alana *integral* der ve bu bağı, yani analizin temel teoremini her sürekli fonksiyon için ispatlar. Bu teoremle bir alan, eğimi eğri olan bir fonksiyondan elde edilir; @exr:rfc-area-x2 alıştırmasında olduğu gibi.

::: check chk:rfc-slope-area
1. $h = 0.01$ için $\frac{3^h - 1}{h}$ kesen eğimini hesaplayın ve $\ln 3$ ile karşılaştırın.
2. $[0, 1]$ üzerinde $2^x$ eğrisinin altındaki alan için $L_2$ ve $R_2$ değerlerini hesaplayın.
3. Hesap makinesi neden $h = 10^{-15}$ için $h = 10^{-3}$'e göre daha kötü bir eğim verir?
4. 0 ile $x$ arasında $y = 2x$ eğrisinin altındaki alan $A(x) = x^2$'dir. $A$ fonksiyonunun $x = 3$'teki eğimi nedir ve bu eğim, $y = 2x$ doğrusunun orada aldığı yükseklikle nasıl karşılaştırılır?
:::
