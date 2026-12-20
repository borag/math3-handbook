---
title: Çözümler
source: content/S24-precalculus/10-area-rectangles/solutions.md
source_hash: "f843f101"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:are-rectangles
1. $\Delta x = \frac12$, bu yüzden $L_4 = \frac12(0 + \frac12 + 1 + \frac32) = 1.5$ ve $R_4 = \frac12(\frac12 + 1 + \frac32 + 2) = 2.5$. Üçgenin alanı 2'dir, yani iki toplamın ortalamasıdır.
2. $\Delta x = 1$, bu yüzden $L_2 = f(0) + f(1) = 1 + 2 = 3$ ve $R_2 = f(1) + f(2) = 2 + 9 = 11$. Fonksiyon artandır, bu yüzden $R_2$ alandan büyüktür.
3. Fark $\frac{(8 - 0) \cdot 2}{n} = \frac{16}{n}$ olur ve bu fark $n \ge 1600$ için en çok $0.01$'dir.
4. $\frac1x$ azalandır, bu yüzden sol toplam daha büyüktür: $L_2 = 1 + \frac12 = 1.5$ ve $R_2 = \frac12 + \frac13 = 0.833$.
:::

::: answer chk:are-sums
1. $\frac{27}{3} = 9$ ve $\frac{27 - 8}{3} = \frac{19}{3}$.
2. $\frac{16 - 1}{4} = \frac{15}{4}$.
3. $x^2 = 2x + 3$ denkleminden $x = -1$ ve $x = 3$ bulunur. Genişlik 4'tür, bu yüzden alan $\frac{4^3}{6} = \frac{32}{3}$'tür.
4. @prop:are-stretch içinde $c = 3$ ve $t = 2$ alın: 3 ile 6 arasındaki alan, 1 ile 2 arasındaki alana eşittir.
:::

::: answer chk:are-midpoint-trapezoid
1. $\Delta x = 1$ ve orta noktalar $\frac12$ ile $\frac32$'dir, bu yüzden $M_2 = \frac18 + \frac{27}{8} = 3.5$. $T_2 = \frac02 + 1 + \frac82 = 5$. Alan olan 4, bu ikisinin arasındadır: $M_2$ değeri $0.5$ kadar küçük, $T_2$ değeri $1$ kadar büyüktür.
2. $T_4 = 1 \cdot \left(\frac32 + 5 + 6 + 6 + \frac42\right) = 20.5$.
3. $\frac{1}{12n^2} < 10^{-6}$ eşitsizliği $n^2 > 83\,333.3$ iken sağlanır, yani $n \ge 289$.
4. Grafik bir doğrudur, bu yüzden @prop:are-lines geçerlidir. $M_1 = 5 \cdot f(2.5) = 5 \cdot 6 = 30$, bu da $\frac{1 + 11}{2} \cdot 5$ ile bulunan yamuğun alanıdır.
:::

::: answer chk:are-distance
1. $20 \cdot 30 + 25 \cdot 40 = 1600$ metre. Grafik, 20 ve 25 yüksekliklerinde iki yatay parçadan oluşur.
2. $\Delta t = 5$ ile $L_3 = 5(2 + 3 + 5) = 50$ ve $R_3 = 5(3 + 5 + 6) = 70$. Alınan yol 50 m ile 70 m arasındadır.
3. İşaretli hız $t = 2$'ye kadar negatiftir ve eksenin altında alanı $\frac12 \cdot 2 \cdot 2 = 2$ olan bir üçgen vardır. Sonrasında işaretli hız pozitiftir ve eksenin üstünde alanı $\frac12 \cdot 4 \cdot 4 = 8$ olan bir üçgen vardır. Konum değişimi $8 - 2 = 6$ m, alınan yol $8 + 2 = 10$ m'dir.
4. İşaretli hız $t = 2$'de 0'dır, bu yüzden top $\frac12 \cdot 2 \cdot 20 = 20$ m yükselir. $t = 2$ ile $4$ arasında işaretli hız negatiftir ve alanı $\frac12 \cdot 2 \cdot 20 = 20$'dir. $t = 4$'te top başlangıç yüksekliğine geri dönmüştür.
:::

::: answer chk:are-area-function
1. $x \ge 1$ için $A(x) = 3(x - 1)$, yani bir dikdörtgendir. $A(x) = x^2$, tabanı $x$ ve yüksekliği $2x$ olan bir üçgendir.
2. $\frac{81}{4} - \frac{16}{4} = \frac{65}{4}$.
3. $\frac{(x + h)^2 - x^2}{2h} = \frac{2xh + h^2}{2h} = x + \frac{h}{2}$ olur ve bu $x$'e yakınsar.
4. $A(2) = 12 - 8 = 4$, bu yüzden cisim başlangıç noktasının 4 birim ilerisindedir. 2 ile $2 + h$ arasındaki kirişin eğimi $\frac{A(2 + h) - 4}{h} = -3h - h^2$ olur ve bu 0'a yakınsar. Demek ki $x = 2$'de işaretli hız 0'dır: cisim bir an durur, sonra $A$ azalır, yani cisim geri gider.
:::

## Alıştırmalar

::: solution exr:are-four-sums
$\Delta x = \frac12$ ve $0, \frac12, 1, \frac32, 2$ noktalarındaki değerler $1, 1.25, 2, 3.25, 5$'tir. Bu yüzden $L_4 = \frac12(1 + 1.25 + 2 + 3.25) = 3.75$ ve $R_4 = \frac12(1.25 + 2 + 3.25 + 5) = 5.75$. $T_4 = 4.75$ olur. $\frac14, \frac34, \frac54, \frac74$ orta noktalarıyla $M_4 = \frac12(1.0625 + 1.5625 + 2.5625 + 4.0625) = 4.625$ bulunur. Alan $\frac83 + 2 = \frac{14}{3} = 4.667$'dir. Fonksiyon artandır ve grafiği yukarı doğru eğridir, bu yüzden $L_4$ ve $M_4$ alanın altında, $R_4$ ve $T_4$ üstündedir.
:::

::: solution exr:are-line
@prop:gau-first-n gereğince $R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{kb}{n} = \frac{b^2}{n^2} \cdot \frac{n(n + 1)}{2} = \frac{b^2}{2}\left(1 + \frac1n\right)$. Sol toplam, sağ toplamdan son terim $\frac{b}{n} \cdot b$ çıkarılarak bulunur, bu yüzden $L_n = \frac{b^2}{2}\left(1 + \frac1n\right) - \frac{b^2}{n} = \frac{b^2}{2}\left(1 - \frac1n\right)$. İkisi de tabanı $b$ ve yüksekliği $b$ olan üçgenin alanı $\frac{b^2}{2}$'ye yakınsar.
:::

::: solution exr:are-how-many
(a) Fark $\frac{e - 1}{n} \le 0.001$ olur, bu da $n \ge 1719$ demektir. (b) Fonksiyon azalandır ve fark $\frac{(1 - 0.1) \cdot 9}{n} = \frac{8.1}{n}$'dir, bu yüzden $n \ge 8100$. (c) Fark $\frac{(8 - 1) \cdot 1}{n} = \frac7n$'dir, bu yüzden $n \ge 7000$.
:::

::: solution exr:are-areas
(a) $\frac{6^3}{3} = 72$. (b) $\frac{2^4}{4} = 4$. (c) $y = x$ doğrusunun altındaki üçgenden $x^2$'nin altındaki bölge çıkarılır: $\frac12 - \frac13 = \frac16$. (d) $3x^2 + 2$ için her toplam, $x^2$ için aynı toplamın 3 katı artı $2 \cdot 1$'dir, çünkü $2\,\Delta x$ terimleri toplandığında 2 eder. @thm:sql-rules gereğince toplamlar $3 \cdot \frac13 + 2 = 3$'e yakınsar ve sıkıştırma alanın 3 olduğunu verir.
:::

::: solution exr:are-segment
(a) $x^2 = x + 2$ denkleminden $x = -1$ ve $x = 2$ bulunur, bu yüzden genişlik 3 ve alan $\frac{27}{6} = \frac92$'dir. (b) $x^2 = 4$ denkleminden $x = \pm 2$ bulunur, bu yüzden alan $\frac{4^3}{6} = \frac{32}{3}$'tür.
:::

::: solution exr:are-braking
Hız azalmaktadır, bu yüzden 2 saniyelik her aralıkta hız, iki uçtaki okumaların arasındadır. Bu yüzden alınan yol, $R_4 = 2(26 + 20 + 12 + 0) = 116$ m ile $L_4 = 2(30 + 26 + 20 + 12) = 176$ m arasındadır. Yamuk toplamı $T_4 = 146$ m verir. Bu sınırlar yalnızca hız okumalar arasında sürekli azalıyorsa geçerlidir.
:::

::: solution exr:are-negative
$a < 0 < b$ olsun. $y$ eksenine göre yansıma, $a$ ile 0 arasında $x^2$'nin altındaki bölgeyi 0 ile $-a$ arasındaki bölgeye taşır, bu yüzden alanı $\frac{(-a)^3}{3} = -\frac{a^3}{3}$'tür. 0 ile $b$ arasındaki alan eklenirse $\frac{b^3}{3} - \frac{a^3}{3}$ bulunur. $a < b \le 0$ olsun. Yansıma, $a$ ile $b$ arasındaki bölgeyi $-b$ ile $-a$ arasındaki bölgeye taşır ve $0 \le -b < -a$ olur. Alanı $\frac{(-a)^3 - (-b)^3}{3} = \frac{b^3 - a^3}{3}$'tür.
:::

::: solution exr:are-sqrt-exact
$[0, 4] \times [0, 2]$ dikdörtgeninin alanı 8'dir. $y = \sqrt x$ grafiği onu, grafiğin altındaki bölgeye ve $0 \le y \le 2$, $0 \le x \le y^2$ koşullarını sağlayan noktaların bölgesine ayırır. $x$ ile $y$'nin rolleri değiştirilince ikinci bölge, 0 ile 2 arasında $y^2$'nin altındaki bölge olur ve alanı $\frac83$'tür. Bu yüzden $\sqrt x$'in altındaki alan $8 - \frac83 = \frac{16}{3}$'tür.
:::

::: solution exr:are-signed-cube
Grafik, $-1$ ile 0 arasında eksenin altında, 0 ile 2 arasında üstündedir. Alttaki parça, 0 ile 1 arasında $x^3$'ün altındaki bölgenin orijine göre yansımasıdır, bu yüzden alanı $\frac14$'tür. Üstteki parçanın alanı $\frac{16}{4} = 4$'tür. İşaretli alan $4 - \frac14 = \frac{15}{4}$'tür ve bu $\frac{16 - 1}{4}$'e eşittir. Toplam alan $4 + \frac14 = \frac{17}{4}$'tür.
:::

::: solution exr:are-sketch
$0 \le x \le 2$ için bölge, paralel kenarları 2 ve $2 - x$, genişliği $x$ olan bir yamuktur, bu yüzden $A(x) = \frac{(2 + 2 - x)\,x}{2} = 2x - \frac{x^2}{2}$. $2 < x \le 4$ için eksenin altında alanı $\frac{(x - 2)^2}{2}$ olan bir üçgen vardır, bu yüzden yine $A(x) = 2 - \frac{(x - 2)^2}{2} = 2x - \frac{x^2}{2}$ olur. Grafik bir parabol kemeridir. $f > 0$ olan $[0, 2]$ aralığında alan eklendiği için $A$ artar, $f < 0$ olan $[2, 4]$ aralığında alan çıkarıldığı için azalır. En büyük değerini $x = 2$'de alır: $A(2) = 2$ ve $A(4) = 0$.
:::

::: hint exr:are-simpson
Dört kuvvetin her biri için iki tarafı da hesaplayın. Son kısımda alanın, toplamların ve kuralın fonksiyonların katlarına ve toplamlarına uyduğuna dikkat edin.
:::

::: solution exr:are-simpson
$f = 1$ için: $\frac b6(1 + 4 + 1) = b$. $f = x$ için: $\frac b6\left(0 + 2b + b\right) = \frac{b^2}{2}$. $f = x^2$ için: $\frac b6\left(0 + b^2 + b^2\right) = \frac{b^3}{3}$. $f = x^3$ için: $\frac b6\left(0 + \frac{b^3}{2} + b^3\right) = \frac{b^4}{4}$. Dördü de @thm:are-powers ile uyuşur. $f = px^3 + qx^2 + rx + s$ için $f$'nin her sol ya da sağ toplamı, $x^3$ toplamının $p$ katı artı $x^2$ toplamının $q$ katı ve böyle devam eder. @thm:sql-rules gereğince $f$'nin alanı $p\frac{b^4}{4} + q\frac{b^3}{3} + r\frac{b^2}{2} + sb$ olur. $\frac b6\left(f(0) + 4f\left(\frac b2\right) + f(b)\right)$ kuralı da aynı biçimde ayrışır, bu yüzden aynı sayıyı verir.
:::

::: hint exr:are-fourth
Sağ toplamı, dördüncü kuvvetler toplamının $\frac{b^5}{n^5}$ katı olarak yazın ve formüldeki her çarpanı $n$'ye bölün.
:::

::: solution exr:are-fourth
$R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^4 b^4}{n^4} = \frac{b^5}{30}\left(1 + \frac1n\right)\left(2 + \frac1n\right)\left(3 + \frac3n - \frac{1}{n^2}\right)$ olur ve bu $\frac{b^5}{30} \cdot 1 \cdot 2 \cdot 3 = \frac{b^5}{5}$'e yakınsar. Sol toplam $L_n = R_n - \frac{b^5}{n}$'dir ve limiti aynıdır. @prop:are-between ve sıkıştırmayla alan $\frac{b^5}{5}$'tir. $b = 2$ ve $b = 1$ ile bu, @ex:are-fourth-power içindeki $\frac{31}{5}$ alanını verir.
:::

::: hint exr:are-log3
$\frac1x$ grafiği yukarı doğru eğridir, bu yüzden @sec:are-midpoint-trapezoid hangi toplamın küçük kaldığını söyler.
:::

::: solution exr:are-log3
$\Delta x = \frac12$. Orta noktalar $1.25, 1.75, 2.25, 2.75$'tir, bu yüzden $M_4 = \frac12(0.8 + 0.5714 + 0.4444 + 0.3636) = 1.0898$. Uç noktalar $T_4 = \frac12\left(\frac12 + \frac23 + \frac12 + \frac25 + \frac16\right) = 1.1167$ verir. Grafik yukarı doğru eğridir, bu yüzden $M_4 \le \ln 3 \le T_4$ olur ve gerçekten $\ln 3 = 1.0986$'dır. 1 ile 9 arasındaki bölge, 1 ile 3 arasındaki bölgeden ve 3 ile 9 arasındaki bölgeden oluşur. @prop:are-stretch içinde $c = 3$ ve $t = 3$ alınırsa ikincisinin alanı birincisininkiyle aynıdır.
:::

::: hint exr:are-harmonic
$H_n$, $[1, n + 1]$ üzerinde genişliği 1 olan şeritlerle $\frac1x$'in sol toplamıdır ve $H_n - 1$, $[1, n]$ üzerindeki sağ toplamdır.
:::

::: solution exr:are-harmonic
$\frac1x$ fonksiyonu azalandır, bu yüzden @prop:are-between gereğince $[1, n + 1]$ üzerindeki sol toplam alandan küçük değildir: $H_n \ge \ln(n + 1)$. İlk dikdörtgen eğrinin üstüne taştığı için bu eşitsizlik kesindir. $[1, n]$ üzerindeki sağ toplam en çok alan kadardır: $\frac12 + \dots + \frac1n \le \ln n$, bu yüzden $H_n \le 1 + \ln n$. Verilen bir $M$ düzeyi için $n + 1 > e^M$ iken $\ln(n + 1) > M$ olur, bu yüzden $H_n \to \infty$. $n = 1000$ için: $6.909 < H_{1000} \le 7.908$. Gerçekte $H_{1000} = 7.485$'tir.
:::

::: hint exr:are-circle
Fonksiyon $[0, 1]$ üzerinde 1'den 0'a azalır, bu yüzden toplamların farkı $\frac1n$'dir, $\pi$ için ise $\frac4n$'dir.
:::

::: solution exr:are-circle
$\frac14, \frac12, \frac34, 1$ noktalarındaki değerler $0.9682, 0.8660, 0.6614, 0$'dır. Bu yüzden $R_4 = \frac14 \cdot 2.4956 = 0.6239$ ve $L_4 = R_4 + \frac14 = 0.8739$. 4 ile çarpmak $2.496 < \pi < 3.496$ verir. $\pi$ için fark $\frac4n \le 0.01$ olur, bu da $n \ge 400$ demektir. Grafik aşağı doğru eğridir, bu yüzden orta nokta toplamı fazla çıkar ama çok daha yakındır: $4M_4 = 3.184$ ve $4M_{20} = 3.1454$. Çemberin $x = 1$'de düşey bir teğeti olduğu için hatası burada $\frac{1}{n^2}$'den daha yavaş küçülür.
:::

::: hint exr:are-exp
Sağ toplam $h\left(e^h + e^{2h} + \dots + e^{nh}\right)$'dir, yani oranı $e^h$ olan bir geometrik seridir. Limit için @prop:enum-chord, $e^h$ ile $\frac{e^h - 1}{h}$'i sıkıştırır.
:::

::: solution exr:are-exp
$h = \frac1n$ ile $R_n = h \sum_{k=1}^{n} e^{kh} = h\,e^h \cdot \frac{e^{nh} - 1}{e^h - 1} = (e - 1) \cdot \frac{h\,e^h}{e^h - 1}$ olur, çünkü $e^{nh} = e$. @prop:enum-chord gereğince $n \ge 2$ için $1 + h < e^h < \frac{1}{1 - h}$, bu yüzden sıkıştırmayla $e^h \to 1$. Ayrıca $1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$, bu yüzden $\frac{e^h - 1}{h} \to 1$. @thm:sql-rules gereğince $R_n \to (e - 1) \cdot \frac{1}{1} = e - 1$. Sol toplam $R_n - (e - 1)h$'dir ve limiti aynıdır, bu yüzden alan $e - 1$'dir. 0'dan başlayan alan fonksiyonu $e^x - 1$'dir ve @thm:are-slope-height gereğince $x$'teki eğimi, eğrinin yüksekliği olan $e^x$'tir.
:::
