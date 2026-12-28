---
title: "Cebirin çözemediği denklemler"
source: content/S24-precalculus/12-ready-for-calculus/02-rfc-equations.md
source_hash: "bf176995"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir logaritma $2^x = 8$ denklemini çözer, ama hiçbir düzenleme $2^x = x + 2$ denklemini çözmez: bilinmeyen aynı anda hem bir üste hem de bir toplamın içinde durur. Aynısı $\cos x = x$ ve $x e^x = 1$ için de geçerlidir. Bunların çözümlerini iki araçla, istediğimiz kadar ondalık basamağa kadar buluruz: çözümlerin nerede olduğunu gösteren bir grafik ve her çözümü yakalayan bir işaret değişimi.

## Çözümleri grafikle sayın

Denklemi $f(x) = g(x)$ biçiminde yazın, iki grafiği de çizin ve kesişimleri sayın. @fig:rfc-crossings içindeki resim üç denklemimizi gösteriyor.

::: figure fig:rfc-crossings {fig=s24-rfc-crossings width=1}
(a) $y = x$ doğrusu $y = \cos x$ eğrisini bir kez keser, $x = 0.74$ civarında. (b) $y = x + 2$ doğrusu $y = 2^x$ eğrisini iki kez keser: $x = -1.69$ civarında ve $x = 2$ noktasında. (c) $x > 0$ için $y = e^x$ eğrisi $y = \frac{1}{x}$ eğrisini bir kez keser, $x = 0.57$ civarında.
:::

Bir çizimin iskeleti, resmi çözüm sayısının ispatına dönüştürür.

::: example ex:rfc-count (Kaç çözüm var?)
*$\cos x = x$.* $x > 1$ için $\cos x \le 1 < x$. $x < -1$ için $\cos x \ge -1 > x$. Yani her çözüm $[-1, 1]$ içindedir. $[-1, 0]$ üzerinde kosinüs pozitiftir ve $x$ pozitif değildir, dolayısıyla orada çözüm yoktur. $[0, 1]$ üzerinde $\cos x$ azalır ve $x$ artar, bu yüzden $\cos x - x$ farkı azalır ve en çok bir kez sıfır olur. Çözüm varsa tam olarak bir tanedir.

*$x e^x = 1$.* $x \le 0$ için sol taraf en çok 0'dır. $x > 0$ için iki çarpan da artar, bu yüzden sol taraf artar ve 1 değerini en çok bir kez alır.

*$2^x = x + 2$.* Burada $x = 2$ bir çözümdür: $4 = 4$. Solda, $x = -2$ noktasında eğri doğrunun üstündedir ($\frac14 > 0$), $x = -1$ noktasında ise altındadır ($\frac12 < 1$). Yani grafikler $-2$ ile $-1$ arasında kesişir. Şekil 12.4 başka kesişim olmadığını gösterir; bunun ispatı N1'dedir.
:::

Son gerekçe ikinci araçtır: $2^x - x - 2$ farkı $-2$ ile $-1$ arasında işaret değiştirir.

## İşaret değişimi teoremi

S17, polinomlar için @thm:pgr-ivt teoremini kullandı: işaret değiştiren bir polinomun arada bir sıfırı vardır. Grafiği bu anlamda kopukluk içermeyen her fonksiyon için aynısı geçerlidir. $[a, b]$ içindeki bir $x_n$ dizisi $c$'ye her yakınsadığında $f(x_n)$ değerleri de $f(c)$'ye yakınsıyorsa $f$ fonksiyonu $[a, b]$ üzerinde *sürekli*dir. Bölüm 1'deki temel fonksiyonlardan, tam değer fonksiyonu dışında, toplamlarla, çarpımlarla, bölümlerle ve bileşkelerle kurulan her fonksiyon, tanım kümesinin her noktasında bu özelliğe sahiptir. Tam değer fonksiyonu bu özelliğe sahip değildir: $\lfloor x \rfloor$ her tam sayıda sıçrar.

::: theorem thm:rfc-sign-change (Bir işaret değişimi bir sıfırı yakalar)
$f$, $[a, b]$ üzerinde sürekli olsun ve $f(a)$ ile $f(b)$ zıt işaretli olsun. O zaman $a < c < b$ olan bir $c$ için $f(c) = 0$ olur.
:::

::: proof
Sıfırı ikiye bölerek kurarız. $a_0 = a$ ve $b_0 = b$ alalım. İşaret değiştiren bir $[a_n, b_n]$ verildiğinde onun $m$ orta noktasını alalım. $f(m) = 0$ ise işimiz biter. Değilse $f(m)$, $f(a_n)$'in ya da $f(b_n)$'in işaretine zıt işaretlidir. İşaretin değiştiği yarıyı tutalım ve ona $[a_{n+1}, b_{n+1}]$ diyelim.

Süreç hiç durmazsa sol uçlar $a_n$ hiç azalmaz ve en çok $b$'dir, bu yüzden @thm:sql-monotone gereğince bir $c$ sayısına yakınsarlar. Uzunluklar $b_n - a_n = \frac{b - a}{2^n}$ olur ve 0'a yakınsar, bu yüzden $b_n$ de $c$'ye yakınsar. $f(a_n)$ değerlerinin hepsi bir işarettedir, $f(b_n)$ değerlerinin hepsi öbür işarettedir. Süreklilikten hem $f(a_n)$ hem $f(b_n)$ değerleri $f(c)$'ye yakınsar. Hepsi en az 0 olan sayıların limiti en az 0'dır, hepsi en çok 0 olan sayıların limiti de en çok 0'dır. Yani $f(c) = 0$ olur ve $c$, $f$'nin sıfır olmadığı $a$ ya da $b$ değildir. N1, sürekliliğin anlamını tamamlar ve temel fonksiyonlarla ilgili iddiayı denetler.
:::

İspat aynı zamanda bir tariftir ve yalnızca $f$'nin bir noktadaki işaretini gerektirir.

::: definition def:rfc-bisection (İkiye bölme yöntemi)
$f$, $[a, b]$ üzerinde sürekli olsun ve işaret değiştirsin. Şu adımı tekrar tekrar uygulayan yönteme **ikiye bölme yöntemi** denir: o anki aralığın $m$ orta noktasını alın, $f(m)$'nin işaretini bulun ve işaretin değiştiği yarıyı tutun. Yöntem, $n$ adımdan sonra son aralığın orta noktasını verir.
:::

::: proposition prop:rfc-halving (Yarılama sınırı)
İkiye bölme yönteminin $[a, b]$ üzerinde $n$ adımından sonra aralığın uzunluğu $\frac{b - a}{2^n}$ olur ve aralık $f$'nin bir $c$ sıfırını içerir. Aralığın $m_n$ orta noktası şu eşitsizliği sağlar:
$$ |m_n - c| \le \frac{b - a}{2^{n+1}}. $$
:::

::: proof
Her adım uzunluğu yarıya indirir, bu yüzden $n$ adımdan sonra uzunluk $\frac{b - a}{2^n}$ olur. Tutulan her aralıkta bir işaret değişimi vardır, bu yüzden @thm:rfc-sign-change gereğince aralık bir $c$ sıfırı içerir. Bir aralığın herhangi bir noktası orta noktaya en çok uzunluğun yarısı kadar uzaktır.
:::

Sınır $f$'ye bağlı değildir, bu yüzden kaç adım gerektiğini önceden biliriz. $[0, 1]$ üzerinde altı ondalık basamak için $\frac{1}{2^{n+1}} < 0.000\,000\,5$ yani $2^{n+1} > 2\,000\,000$ gerekir. $2^{21} = 2\,097\,152$ olduğundan yirmi adım yeter.

::: example ex:rfc-bisect ($x e^x = 1$ için ikiye bölme)
$f(x) = x e^x - 1$ olsun. O zaman $f(0) = -1$ ve $f(1) = e - 1 = 1.718$, yani $[0, 1]$ içinde bir sıfır vardır ve @ex:rfc-count örneğine göre tek sıfır odur. @fig:rfc-bisection içindeki resim ilk adımları gösteriyor.

| adım | aralık | orta nokta $m$ | $f(m)$ | tutulan |
|---|---|---|---|---|
| 1 | $[0, 1]$ | 0.5 | $-0.176$ | sağ yarı |
| 2 | $[0.5, 1]$ | 0.75 | $+0.588$ | sol yarı |
| 3 | $[0.5, 0.75]$ | 0.625 | $+0.168$ | sol yarı |
| 4 | $[0.5, 0.625]$ | 0.5625 | $-0.013$ | sağ yarı |
| 5 | $[0.5625, 0.625]$ | 0.59375 | $+0.075$ | sol yarı |
| 6 | $[0.5625, 0.59375]$ | 0.578125 | $+0.031$ | sol yarı |

Altı adımdan sonra sıfır, uzunluğu $\frac{1}{64}$ olan $[0.5625, 0.578125]$ aralığındadır. İki adım daha $[0.5664, 0.5703]$ verir, yani iki ondalık basamağa kadar $x = 0.57$. Yirmi adım $x = 0.567\,143$ verir.
:::

::: figure fig:rfc-bisection {fig=s24-rfc-bisection width=0.65}
$[0, 1]$ üzerinde $y = x e^x - 1$ grafiği ve ikiye bölme yönteminin 0'dan başlayarak numaralanmış ilk beş aralığı. Her çubuk bir üstündekinin yarısıdır ve her çubuk, kesikli çizgiyle işaretlenmiş $0.567$ civarındaki sıfırı içerir.
:::

$\cos x - x$ için $[0, 1]$ üzerinde yirmi adım, @prop:sql-cos önermesindeki kosinüs tuşunun sayısı olan $0.739\,085$ değerini verir. $[-2, -1]$ üzerinde $2^x = x + 2$ için $-1.690\,093$ verir.

## Yineleme, bir kez daha

Bölüm 8 ikinci bir yöntem göstermişti. $x = g(x)$ denklemini çözmek için bir $x_0$ tahmininden başlayarak $x_{n+1} = g(x_n)$ işlemini yineleyin. Terimler $L$'ye yakınsıyorsa ve $g$ sürekliyse $L = g(L)$ olur ve $L$, @def:sql-cobweb tanımındaki örümcek ağının gösterdiği gibi bir [[fixed-point-of-function|sabit noktadır]].

::: example ex:rfc-iterate (Bir denklem, iki düzenleme)
$2^x = x + 2$ denklemi $x = 2^x - 2$ biçiminde ya da $x > -2$ için $x = \log_2(x + 2)$ biçiminde yazılabilir.

$g(x) = 2^x - 2$ ve $x_0 = 0$ ile terimler şunlardır:
$$ 0, \quad -1, \quad -1.5, \quad -1.646, \quad -1.681, \quad -1.688, \quad -1.690, \ldots $$
Sol çözüm olan $-1.690$'a yaklaşırlar. $x_0 = 2.1$ ile başlarsa kaçıp giderler: $2.287$, $2.881$, $5.365$, $39.2$. Öbür çözüm olan 2, onları iter.

$g(x) = \log_2(x + 2)$ ve $x_0 = 1$ ile terimler $1.585$, $1.842$, $1.942$, $1.979$, $1.992$ olur. İlk düzenlemenin ulaşamadığı çözüm olan 2'ye yaklaşırlar.
:::

2'deki kesişimde $2^x - 2$ grafiği $y = x$ doğrusundan daha diktir ve örümcek ağı dışarı doğru gider. $\log_2(x + 2)$ grafiği orada daha yataydır ve örümcek ağı içeri doğru kapanır. N1, $g$'nin eğiminin mutlak değerce 1'den küçük olduğu bir sabit noktanın yakınında yinelemenin yakınsadığını ispatlar. İkiye bölme yalnızca bir işaret değişimi ister ve hiç başarısız olmaz, ama adım başına yalnızca bir ikili basamak kazandırır.

::: pitfall pit:rfc-false-change (Bir boşluğu aşan işaret değişimi ya da bir değmede işaret değişiminin olmaması)
$\frac{1}{x}$ fonksiyonu $-1$'de $-1$, $1$'de $1$ değerini alır, ama sıfırı yoktur: 0'da tanımlı değildir ve ikiye bölme boşluğa doğru daralır. Bir işaret değişimine güvenmeden önce tanım kümesini kontrol edin. Ters yönde, $(x - 1)^2 e^x = 0$ denkleminin çözümü, grafiğin eksene kesmeden değdiği yerdedir. İşaret değişimi yoktur ve ikiye bölme onu bulamaz.
:::

::: check chk:rfc-equations
1. $x^3 + x = 1$ denkleminin $[0, 1]$ içinde bir çözümü olduğunu gösterin ve ikiye bölme yönteminin iki adımını yapın.
2. $[2, 3]$ üzerinde ikiye bölmenin kaç adımı hatanın $0.001$'in altında olmasını garanti eder?
3. $\tan x$ fonksiyonu $x = 2$'de negatif, $x = 4$'te pozitiftir. $\tan x = 0$ denkleminin $(2, 4)$ içinde bir çözümü var mı? İşaret değişimi bunu ispatlar mı?
4. $\ln x = x - 2$ denkleminin çözümlerini bir grafikle sayın.
:::
