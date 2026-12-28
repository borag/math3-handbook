---
title: "Tanjantın grafiği"
source: content/S19-trigonometry/07-waves/04-wav-tangent.md
source_hash: "67e6d4c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\tan x = \frac{\sin x}{\cos x}$ tanjantı, $\cos x = 0$ olan noktalarda, yani $x = \frac{\pi}{2} + k\pi$ için tanımsızdır. Bu noktaların yakınında kosinüs 0'a yakındır ve tanjantın mutlak değeri çok büyüktür. Bu kısımda grafiği çizeriz ve S17'deki tanımla grafiğin düşey asimptotları olduğunu ispatlarız.

## Periyot, sıfırlar ve simetri

::: proposition prop:wav-tan-period (Tanjantın periyodu $\pi$'dir)
Tanjant tek fonksiyondur ve periyodu $\pi$ olan periyodik bir fonksiyondur. Tanjant yalnızca $k$ bir tam sayı olmak üzere $x = k\pi$ noktalarında 0 olur.
:::

::: proof
Tanjantın tanım kümesi, $x \ne \frac{\pi}{2} + k\pi$ olan bütün $x$ değerlerinin kümesidir. $x$ tanım kümesindeyse $x + \pi$ ve $x - \pi$ de tanım kümesindedir. @prop:rad-repeat ile $\tan(x + \pi) = \tan x$ olur. Demek ki $\pi$ bir periyottur. $0 < p < \pi$ olsun. O zaman 0 tanım kümesindedir ve $\tan(0 + p)$ ya tanımsızdır ya da $\sin p > 0$ olmak üzere $\frac{\sin p}{\cos p}$'ye eşittir. Her iki durumda da bu değer $\tan 0 = 0$ değildir. Yani $(0, \pi)$ aralığındaki hiçbir sayı periyot değildir ve $\pi$ en küçük periyottur.

Tanjant tek fonksiyondur, çünkü @prop:rad-symmetry ile $\tan(-x) = \frac{-\sin x}{\cos x} = -\tan x$ olur. Son olarak, $\tan x = 0$ eşitliği ancak ve ancak $\sin x = 0$ ise sağlanır. Bu da @prop:wav-zeros önermesine göre $x = k\pi$ demektir.
:::

Demek ki tanjant, sinüsün iki katı sıklıkta kendini tekrar eder. Grafiğini çizmek için tanjantı uzunluğu $\pi$ olan tek bir aralıkta bilmek yeter. Tanımsız olduğu iki nokta arasında kalan $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığını seçeriz.

## Bir kol

::: theorem thm:wav-tangent (Tanjant bir periyotta)
(a) $-\frac{\pi}{2} < a < b < \frac{\pi}{2}$ ise $\tan a < \tan b$ olur.

(b) Her $m$ gerçek sayısı için, $-\frac{\pi}{2} < t < \frac{\pi}{2}$ ve $\tan t = m$ olan tek bir $t$ vardır.
:::

::: proof
(a) $0 < a < b$ ise ikisi de dar açıdır ve @prop:rtt-increasing ile $\tan a < \tan b$ olur. $a = 0$ ise $\sin b > 0$ ve $\cos b > 0$ olduğundan $\tan b > 0 = \tan a$ olur. $a < b \le 0$ için, @prop:wav-increasing önermesinin ispatındaki gibi, tanjantın tek fonksiyon olmasını kullanın. $a < 0 < b$ ise $\tan a < 0 < \tan b$ olur.

(b) $r = \sqrt{1 + m^2}$ ve $Q = \left(\frac{1}{r}, \frac{m}{r}\right)$ olsun. Uzaklık formülüyle $OQ = \frac{\sqrt{1 + m^2}}{r} = 1$ olur. Yani $Q$ birim çember üzerindedir ve birinci koordinatı pozitiftir. @prop:wav-range önermesinin ispatındaki gibi, $-\frac{\pi}{2} < t < \frac{\pi}{2}$ olan bir $t$ sayısı için $Q = P(t)$ olur. O zaman $\tan t = \frac{m/r}{1/r} = m$ olur. (a) maddesine göre aralıktaki iki farklı sayının tanjantları farklıdır, bu yüzden $t$ tektir.
:::

\(b) maddesi @prop:uci-slope önermesinden de çıkar: orijinden geçen $y = mx$ doğrusunun eğim açısı $\alpha$ için $m = \tan\alpha$'dır. $\alpha < \frac{\pi}{2}$ ise $t = \alpha$, $\alpha > \frac{\pi}{2}$ ise $t = \alpha - \pi$ alınır. Yani tanjantın değerleri, sinüsün ve kosinüsün değerlerinden farklı olarak, bütün sayı doğrusunu doldurur.

Derece cinsinden (a) maddesi, tanjantın $(-90^\circ, 90^\circ)$ aralığında arttığını söyler. Bölüm 9'da bu, bu aralıktaki iki açıyı tanjantlarıyla karşılaştırmamızı sağlar.

## Asimptotlar

::: theorem thm:wav-asymptote (Tanjantın asimptotları)
Her $k$ tam sayısı için $x = \frac{\pi}{2} + k\pi$ doğrusu, $y = \tan x$ grafiğinin bir düşey asimptotudur.
:::

::: proof
@prop:wav-tan-period ile $k = 0$ için, yani $a = \frac{\pi}{2}$ noktasında ispatlamak yeter. Tanjant, $0 < |x - a| < \pi$ olan her $x$ için tanımlıdır. $0 < |x - a| < \frac{\pi}{3}$ olsun. O zaman $\frac{\pi}{6} < x < \frac{5\pi}{6}$ olur.

Önce $\sin x > \frac12$ olur. $\frac{\pi}{6} < x \le \frac{\pi}{2}$ için bu, $\sin\frac{\pi}{6} = \frac12$ olduğundan @prop:wav-increasing ile doğrudur. $\frac{\pi}{2} < x < \frac{5\pi}{6}$ için $\sin x = \sin(\pi - x)$ eşitliğini kullanın; burada $\pi - x$, $\frac{\pi}{6}$ ile $\frac{\pi}{2}$ arasındadır.

İkinci olarak, @prop:rad-symmetry ile $\cos x = \sin\left(\frac{\pi}{2} - x\right)$ olur. Böylece @cor:rad-sin-bound ile $|\cos x| \le |x - a|$ olur ve $\cos x \ne 0$ olur. Dolayısıyla şu eşitsizlik geçerlidir:
$$ |\tan x| = \frac{\sin x}{|\cos x|} > \frac{1}{2|x - a|} . $$
Şimdi $M > 0$ olsun ve $\delta$, $\frac{\pi}{3}$ ile $\frac{1}{2M}$ sayılarından küçüğü olsun. $0 < |x - a| < \delta$ ise $|\tan x| > \frac{1}{2\delta} \ge M$ olur. Bu, @def:rfn-vertical tanımıdır.
:::

$x$, $\frac{\pi}{2}$'ye soldan yaklaşırken kosinüs pozitiftir ve tanjant istenildiği kadar büyür. Sağdan yaklaşırken tanjant negatiftir ve mutlak değeri istenildiği kadar büyür. @fig:wav-tangent içindeki resim grafiğin üç kolunu gösteriyor. Her kol, solundaki asimptottan sağındaki asimptota doğru yükselir ve merkezinde bir sıfırdan geçer.

::: figure fig:wav-tangent {fig=s19-wav-tangent width=0.7}
$-\frac{3\pi}{2} < x < \frac{3\pi}{2}$ için $y = \tan x$ grafiği; asimptotlar kesikli çizgiyle gösterilmiştir. Üç kol, $\pi$ kadar ötelenmiş birbirinin kopyalarıdır.
:::

::: example ex:wav-tan-solve (Bütün çözümler)
$\tan x = 1$ olan bütün $x$ değerlerini bulun.

@thm:wav-tangent ile $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında tek bir çözüm vardır ve bu çözüm $\frac{\pi}{4}$'dir. $\pi$ periyoduyla, çözümler $k$ tam sayıları için $x = \frac{\pi}{4} + k\pi$ olur. Grafiğin her kolu $y = 1$ doğrusuyla yalnızca bir kez kesişir.
:::

::: pitfall pit:wav-tan-connect (Kolları birleştirmeyin)
Grafik çizen bir program $x = \frac{\pi}{2}$ noktasında, bir kolun tepesinden sonraki kolun dibine kadar neredeyse düşey bir doğru çizebilir. Bu doğru grafiğin parçası değildir. Tanjant $\frac{\pi}{2}$ noktasında tanımsızdır ve orada çok büyük pozitif değerlerden, mutlak değeri çok büyük negatif değerlere geçer.
:::

::: check chk:wav-tangent
1. $\tan x = 0$ olan bütün $x$ değerlerini ve $\tan x = -\sqrt3$ olan bütün $x$ değerlerini bulun.
2. $y = \tan 3x$ fonksiyonunun periyodu kaçtır? Asimptotları nerededir?
3. $\tan 1.5$ ve $\tan(-1.5)$ sayılarından hangisi büyüktür? $\tan 1.5$ ve $\tan 1.6$ sayılarından hangisi büyüktür? Grafikle açıklayın.
:::
