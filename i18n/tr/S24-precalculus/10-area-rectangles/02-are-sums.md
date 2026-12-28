---
title: "Toplamlardan kesin alanlar"
source: content/S24-precalculus/10-area-rectangles/02-are-sums.md
source_hash: "32ea1c4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:are-rectangles kısmındaki tablo, $x^2$ eğrisinin altında 0 ile 1 arasındaki alanın $\frac13$ olduğunu düşündürüyor. Bölüm 8'in uyardığı gibi, bir tablo bunu ispatlayamaz. Ama $x^2$ için $L_n$ ve $R_n$ toplamlarının, S20'deki kareler toplamı sayesinde kapalı bir biçimi vardır. Sonra Bölüm 8'deki limitler işi tamamlar.

## Bir kuvvetin altındaki alan

İlk $n$ doğal sayının, karelerin ve küplerin toplamları, @prop:gau-first-n, @thm:sqc-squares ve @thm:sqc-cubes uyarınca şöyledir:
$$ \sum_{k=1}^{n} k = \frac{n(n + 1)}{2}, \qquad \sum_{k=1}^{n} k^2 = \frac{n(n + 1)(2n + 1)}{6}, \qquad \sum_{k=1}^{n} k^3 = \left(\frac{n(n + 1)}{2}\right)^2. $$

::: theorem thm:are-powers (x, x kare ve x küpün altındaki alanlar)
$b > 0$ olsun. $x$, $x^2$ ve $x^3$ eğrilerinin altında 0 ile $b$ arasındaki alanlar şunlardır:
$$ \frac{b^2}{2}, \qquad \frac{b^3}{3} \qquad \text{ve} \qquad \frac{b^4}{4}. $$
:::

::: proof
Ortadakini ispatlayalım. $A$, $x^2$ eğrisinin altında 0 ile $b$ arasındaki alan olsun. $n$ şeritle $\Delta x = \frac{b}{n}$ ve $x_k = \frac{kb}{n}$ olur. Sağ toplam şudur:
$$ R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^2 b^2}{n^2} = \frac{b^3}{n^3} \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{b^3}{6}\left(1 + \frac1n\right)\left(2 + \frac1n\right). $$
Sol toplamın terimleri $k = 0, \dots, n - 1$ içindir. İlk terimi $f(0)\,\Delta x = 0$ olduğu için, sol toplam, sağ toplamın son terimi $\frac{b}{n} \cdot b^2$ çıkarılmış hâlidir:
$$ L_n = R_n - \frac{b^3}{n} = \frac{b^3}{6}\left(1 - \frac1n\right)\left(2 - \frac1n\right). $$
Son adım kısa bir hesaptır: iki taraf da $\frac{b^3}{6}\left(2 - \frac3n + \frac{1}{n^2}\right)$ değerine eşittir. $\frac1n \to 0$ olduğundan @thm:sql-rules kuralları şunu verir:
$$ L_n \to \frac{b^3}{6} \cdot 1 \cdot 2 = \frac{b^3}{3} \qquad \text{ve} \qquad R_n \to \frac{b^3}{3}. $$
@prop:are-between uyarınca her $n$ için $L_n \le A \le R_n$ olur. $A, A, A, \dots$ sabit dizisi, limiti $\frac{b^3}{3}$ olan iki dizi arasında sıkışmıştır. Bu dizinin limiti $A$'dır, bu yüzden @thm:sql-squeeze gereğince $A = \frac{b^3}{3}$ olur.

$x^3$ için aynı adımlar $R_n = \frac{b^4}{n^4} \cdot \frac{n^2(n + 1)^2}{4} = \frac{b^4}{4}\left(1 + \frac1n\right)^2 \to \frac{b^4}{4}$ ve $L_n = R_n - \frac{b^4}{n} \to \frac{b^4}{4}$ sonucunu verir. $x$ için bölge, tabanı $b$ ve yüksekliği $b$ olan bir üçgendir ve toplamlar aynı $\frac{b^2}{2}$ cevabını verir (@exr:are-line).
:::

Demek ki @fig:are-opening içindeki boyalı alan tam olarak $\frac13$'tür: parabol birim karenin üçte birini, üstündeki bölge ise üçte ikisini kaplar. Teoremin örüntüsü açıktır: $x^m$ eğrisinin altında 0 ile $b$ arasındaki alan, $m = 1, 2, 3$ için $\frac{b^{m+1}}{m + 1}$ değerindedir. Bu, her doğal sayı $m$ için geçerlidir ve @exr:are-fourth bunu $m = 4$ için ispatlar.

Diğer aralıklardaki alanlar, parçaların alanlarının toplandığı kuraldan çıkar. $x^2$ eğrisinin altında 0 ile 2 arasındaki bölge, 0 ile 1 arasındaki bölgeden ve 1 ile 2 arasındaki bölgeden oluşur. Böylece 1 ile 2 arasındaki alan $\frac83 - \frac13 = \frac73$ olur. Aynı şekilde $0 \le a < b$ için şunu buluruz:
$$ \text{alan, } x^2 \text{ eğrisinin altında } a \text{ ile } b \text{ arasında: } \frac{b^3 - a^3}{3}. $$
Parabol $y$ eksenine göre simetriktir. Bu yüzden $x^2$ eğrisinin altında $-1$ ile $0$ arasındaki alan, 0 ile 1 arasındaki alana, yani $\frac13$'e eşittir. Bununla $\frac{b^3 - a^3}{3}$ formülü, $a$ negatif olduğunda da her $a < b$ için geçerlidir (@exr:are-negative).

## Arşimet'in parabol kesiti

Bir parabolü iki noktada kesen doğru, bir *parabol kesiti* ayırır: kiriş ile parabol yayı arasındaki bölge. Arşimet, bu bölgenin alanını üçgenlerle yaptığı uzun bir akıl yürütmeyle buldu. $x^2$ eğrisinin altındaki alanın formülüyle onu birkaç satırda buluruz.

::: proposition prop:are-archimedes (Arşimet'in teoremi)
$a < b$ olsun ve $(a, a^2)$ noktasından $(b, b^2)$ noktasına çizilen kiriş, $y = x^2$ parabolünden bir kesit ayırsın. O zaman kesitin alanı $\frac{(b - a)^3}{6}$ olur. Köşeleri kirişin uçları ile parabolün $m = \frac{a + b}{2}$ apsisli noktası olan üçgenin alanı $\frac{(b - a)^3}{8}$ olur. Yani kesit, üçgenin $\frac43$ katıdır.
:::

::: proof
$a$ ile $b$ arasında kirişin altındaki bölge, paralel kenarları $a^2$ ve $b^2$, genişliği $b - a$ olan bir yamuktur. Kesit, bu yamuktan parabolün altındaki bölgenin çıkarılmasıyla elde edilir. Bu yüzden alanı şudur:
$$ \frac{(b - a)(a^2 + b^2)}{2} - \frac{b^3 - a^3}{3} = (b - a)\left(\frac{a^2 + b^2}{2} - \frac{a^2 + ab + b^2}{3}\right) = (b - a) \cdot \frac{a^2 - 2ab + b^2}{6} = \frac{(b - a)^3}{6}, $$
burada $b^3 - a^3 = (b - a)(a^2 + ab + b^2)$ eşitliğini kullandık. Üçgen için $x = m$ düşey doğrusu kirişi, iki uç yüksekliğin ortalaması olan $\frac{a^2 + b^2}{2}$ yüksekliğinde keser ve parabolü $m^2 = \frac{(a + b)^2}{4}$ yüksekliğinde keser. İkisi arasındaki düşey doğru parçasının uzunluğu şudur:
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(b - a)^2}{4}. $$
Bu doğru parçası üçgeni, bu ortak kenara sahip iki üçgene böler. Bu üçgenlerin yatay olarak ölçülen yükseklikleri $m - a$ ve $b - m$ olur ve toplamları $b - a$'dır. Böylece üçgenin alanı $\frac12 \cdot \frac{(b - a)^2}{4} \cdot (b - a) = \frac{(b - a)^3}{8}$ olur. Son olarak $\frac{(b - a)^3}{6} = \frac43 \cdot \frac{(b - a)^3}{8}$ elde edilir.
:::

@fig:are-parabola, $a = -1$ ve $b = 2$ durumunu gösteriyor. Kirişin altındaki yamuğun alanı $\frac{3(1 + 4)}{2} = \frac{15}{2}$, parabolün altındaki bölgenin alanı $\frac{8 - (-1)}{3} = 3$ ve kesitin alanı $\frac{15}{2} - 3 = \frac92 = \frac{3^3}{6}$ olur. Kesitin alanı yalnızca $b - a$ genişliğine bağlıdır, başka hiçbir şeye bağlı değildir. Genişliği 3 olan bir kiriş, parabolün neresinde olursa olsun $\frac92$ alan ayırır.

::: figure fig:are-parabola {fig=s24-are-parabola width=0.45}
$y = x^2$ parabolünden $(-1, 1)$ noktasından $(2, 4)$ noktasına çizilen kirişle ayrılan parabol kesiti. Kesikli çizgili üçgenin üçüncü köşesi parabol üzerinde $x = \frac12$ noktasındadır. Kesitin alanı $\frac92$, üçgenin alanı $\frac{27}{8}$ ve $\frac92 = \frac43 \cdot \frac{27}{8}$ olur.
:::

## 1/x eğrisinin altındaki alan

Kuvvetlerin toplamları tam formüller verdi. $[1, 2]$ aralığında $f(x) = \frac1x$ için $\sum \frac{1}{1 + k/n}$ toplamının böyle bir formülü yoktur ama toplamlar yine de alanı sınırlar. Fonksiyon azalan olduğu için @prop:are-between uyarınca $R_n \le A \le L_n$ olur. @prop:are-gap ile aynı akıl yürütmeyle fark $\frac{(1 - \frac12) \cdot 1}{n} = \frac{1}{2n}$ olur. @fig:are-one-over-x, $n = 5$ için toplamları gösteriyor.

::: figure fig:are-one-over-x {fig=s24-are-one-over-x width=0.5}
$y = \frac1x$ eğrisinin altında 1 ile 2 arasındaki bölge ve beş şerit. Boyalı dikdörtgenler $R_5 = 0.6456$ sağ toplamını, çerçeveli olanlar $L_5 = 0.7456$ sol toplamını oluşturur.
:::

Bir hesap tablosu daha fazlasını verir:

| $n$ | $R_n$ | $L_n$ |
|---:|---:|---:|
| 5 | 0.645\,635 | 0.745\,635 |
| 10 | 0.668\,771 | 0.718\,771 |
| 100 | 0.690\,653 | 0.695\,653 |
| 1000 | 0.692\,897 | 0.693\,397 |

Demek ki alan $0.6928$ ile $0.6934$ arasındadır. Hesap makinesi, S18'deki doğal logaritma olan $\ln 2 = 0.693\,147\ldots$ değerini verir. Bu bir rastlantı değildir.

::: proposition prop:are-stretch (1/x eğrisinin altındaki bölgeyi genişletmek)
$c > 0$ ve $t > 1$ olsun. $\frac1x$ eğrisinin altında $c$ ile $ct$ arasındaki alan, $\frac1x$ eğrisinin altında 1 ile $t$ arasındaki alana eşittir.
:::

::: proof
İki bölgenin de $n$ şeritli sağ toplamlarını alın. 1 ile $t$ arasındaki bölge için genişlik $\Delta x = \frac{t - 1}{n}$ ve noktalar $x_k = 1 + k\,\Delta x$ olur. $c$ ile $ct$ arasındaki bölge için genişlik $c\,\Delta x$ ve noktalar $c x_k$ olur. İkinci toplamın $k$. dikdörtgeninin alanı şudur:
$$ \frac{1}{c x_k} \cdot c\,\Delta x = \frac{1}{x_k}\,\Delta x, $$
bu da birinci toplamın $k$. dikdörtgeninin alanıyla aynıdır. Bu yüzden iki sağ toplam her $n$ için eşittir, iki sol toplam da öyle. İki alan da aynı iki sayı arasında yer alır ve bu sayıların farkı $\frac{(1 - 1/t)(t - 1)}{n}$, 0'a yakınsar. Böylece iki alan eşittir.
:::

Uzatma bir resimde açıktır: bütün genişlikleri $c$ ile, bütün yükseklikleri $\frac1c$ ile çarpın, hiçbir alan değişmez. Şimdi $F(t)$, $\frac1x$ eğrisinin altında 1 ile $t$ arasındaki alan olsun. 1 ile $st$ arasındaki bölge, 1 ile $s$ arasındaki bölgeden ve $s$ ile $st$ arasındaki bölgeden oluşur. @prop:are-stretch uyarınca ikincisinin alanı $F(t)$'dir. Böylece şu eşitlik geçerlidir:
$$ F(st) = F(s) + F(t). $$
Bu, bir logaritmanın çarpım kuralıdır, yani @thm:logl-product. Örneğin $F(4) = 2F(2) = 1.386$ ve gerçekten $\ln 4 = 1.386\,29\ldots$ olur. N1'de her $t > 1$ için $F(t) = \ln t$ olduğunu ispatlıyoruz: $\frac1x$ eğrisinin altında 1 ile $e$ arasındaki alan tam olarak 1'dir. Burada bunu tabloların verdiği kanıta dayanarak kabul ediyoruz ve @sec:are-area-function kısmında kullanacağız.

::: check chk:are-sums
1. $x^2$ eğrisinin altında 0 ile 3 arasındaki ve 2 ile 3 arasındaki alanı bulun.
2. $x^3$ eğrisinin altında 1 ile 2 arasındaki alanı bulun.
3. $y = x^2$ parabolünden $y = 2x + 3$ doğrusuyla ayrılan kesitin alanını bulun. (Önce doğrunun parabolü nerede kestiğini bulun.)
4. @prop:are-stretch ile $\frac1x$ eğrisinin altında 3 ile 6 arasındaki alanın, 1 ile 2 arasındaki alana eşit olduğunu gösterin.
:::
