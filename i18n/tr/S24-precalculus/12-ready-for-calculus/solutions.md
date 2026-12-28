---
title: Çözümler
source: content/S24-precalculus/12-ready-for-calculus/solutions.md
source_hash: "109ff18b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rfc-sketch
1. Tanım kümesi bütün doğrudur, tek sıfır 0'dır ve $f$, $x$ ile aynı işarete sahiptir. @prop:rfc-ends gereğince $x$ büyürken $f(x) \to 0$ olur. $x \le -1$ için $f(x) \le -e^{|x|}$ olduğundan $f$ her düzeyin altına düşer.
2. $g(-x) = g(x)$ olduğundan $g$ çifttir: $x \ge 0$ için çizin ve yansıtın.
3. $30^5 = 24\,300\,000$, oysa $e^{30} = 1.07 \cdot 10^{13}$. Yani $e^x$ daha büyüktür ve @prop:rfc-ends gereğince baskın çıkar.
4. Kutu $|x| \le 4$, $|y| \le 1$ ile verilir, tepe noktaları $(\pm 4, 0)$ ve $(0, \pm 1)$'dir, odaklar da $(\pm\sqrt{15}, 0)$'dır.
:::

::: answer chk:rfc-equations
1. $f(x) = x^3 + x - 1$ için $f(0) = -1$ ve $f(1) = 1$'dir. Sonra $f(0.5) = -0.375$ ve $f(0.75) = 0.172$ olur, yani çözüm $[0.5, 0.75]$ aralığındadır. Çözüm $0.6823$'tür.
2. $\frac{1}{2^{n+1}} < 0.001$ olmalı, yani $2^{n+1} > 1000$. $2^{10} = 1024$ olduğundan $n = 9$ adım gerekir.
3. Evet. $\tan x$ fonksiyonunun $\frac{\pi}{2}$ ve $\frac{3\pi}{2}$ noktalarındaki kopuklukları $[2, 4]$ aralığının dışındadır, bu yüzden işaret değişimi bir sıfırın varlığını ispatlar: $x = \pi$.
4. İki tane. $k(x) = \ln x - x + 2$ için $k(0.1) < 0 < k(1)$ ve $k(3) > 0 > k(4)$ olur, bu da $0.159$ ve $3.146$ değerlerini verir. @lem:rfc-log-bounds gereğince $k$, $(0, 1]$ üzerinde artar, sonra azalır, bu yüzden başka çözüm yoktur.
:::

::: answer chk:rfc-slope-area
1. $\frac{3^{0.01} - 1}{0.01} = 1.1047$, $\ln 3 = 1.0986$ değerinin biraz üstündedir.
2. $L_2 = \frac12\left(1 + \sqrt2\right) = 1.2071$ ve $R_2 = \frac12\left(\sqrt2 + 2\right) = 1.7071$.
3. Hesap makinesi $2^h$ değerini yaklaşık 16 basamakla saklar. $h = 10^{-15}$ için $2^h - 1$ yaklaşık $7 \cdot 10^{-16}$'dır ve basamaklarının yalnızca bir ya da ikisi kalır.
4. Kesen eğimi $6 + h$'dir ve 6'ya yakınsar. Bu, $y = 2x$ doğrusunun 3'teki yüksekliğidir.
:::

::: answer chk:rfc-approximation
1. $\sqrt{25 + h} \approx 5 + \frac{h}{10}$, bu yüzden $\sqrt{26} \approx 5.1$ olur. Hata en çok $5 \cdot \frac18 \cdot \frac{1}{25^2} = 0.001$'dir (gerçek değer $5.0990$).
2. $0.99^{20} \approx 0.8$ (gerçek değer $0.8179$) ve $e^{-0.03} \approx 0.97$ (gerçek değer $0.97045$).
3. Sinüs: hatası $\frac{0.2^3}{2} = 0.004$'ün altındadır, oysa $e^x$ için sınır $\frac{0.04}{0.8} = 0.05$'tir.
4. $\ln x \approx x - 1$, bu yüzden $\ln 0.98 \approx -0.02$ olur (gerçek değer $-0.0202$).
:::

::: answer chk:rfc-review
1. $0 \le t \le 2\pi$ için $x = 2\cos t$, $y = 2\sin t$ ve kutupsal koordinatlarda $r = 2$.
2. $\pi \cdot 5 \cdot 4 = 20\pi = 62.83$.
3. Grafikler için Bölüm 1-2, kosinüs tuşu için Bölüm 8, ikiye bölme için bu bölüm.
:::

## Alıştırmalar

::: solution exr:rfc-sketch-xex
Tanım kümesi bütün doğrudur, sıfır $x = 0$'dır ve $y$, $x$ ile aynı işarete sahiptir. @prop:rfc-ends gereğince grafik sağda $x$ eksenine yaklaşır, solda her düzeyin altına düşer. Tablo:

| $x$ | $-1$ | 0 | 0.5 | 1 | 2 | 3 | 5 |
|---|---|---|---|---|---|---|---|
| $y$ | $-2.718$ | 0 | 0.303 | 0.368 | 0.271 | 0.149 | 0.034 |

En yüksek nokta, $k = 1$ ile @exr:rfc-hump-general alıştırmasına göre $(1, \frac1e)$'dir.
:::

::: solution exr:rfc-sketch-rational
$f(-x) = \frac{-x}{x^2 + 1} = -f(x)$, bu yüzden $f$ tek fonksiyondur. $x \ne 0$ için $f(x) = \frac{1}{x + 1/x}$ olur ve $x + \frac1x$ iki uçta da sınırsız büyür, bu yüzden $f$ sıfıra yakınsar. Son olarak $\frac12 - \frac{x}{x^2 + 1} = \frac{(x - 1)^2}{2(x^2 + 1)} \ge 0$ olur ve eşitlik yalnızca $x = 1$'de sağlanır. Teklikten $f \ge -\frac12$ çıkar ve eşitlik yalnızca $x = -1$'de sağlanır. Grafik solda eksenin hemen altından gelir, $(-1, -\frac12)$ noktasına düşer, orijinden geçerek $(1, \frac12)$ noktasına çıkar ve yeniden eksene doğru iner.
:::

::: solution exr:rfc-domain-hunt
Tanım kümesi $-2 < x < 2$ ve $x \ne 1$'dir. Pay, $4 - x^2 = 1$ olduğunda, yani $x = \pm\sqrt3 = \pm 1.732$ iken 0'dır. $|x| < \sqrt3$ için pozitif, $\sqrt3 < |x| < 2$ için negatiftir. $x - 1$ işaretiyle birlikte işaret tablosu şunu verir: $f > 0$ aralıkları $(-2, -\sqrt3)$ ve $(1, \sqrt3)$, $f < 0$ aralıkları $(-\sqrt3, 1)$ ve $(\sqrt3, 2)$'dir. $x = -2$ yakınında pay her düzeyin altına düşer ve payda $-3$ civarındadır, bu yüzden $f$ sınırsız büyür. $x = 2$ yakınında $f$ her düzeyin altına düşer. $x = 1$ yakınında pay $\ln 3$ civarındadır, bu yüzden $f$ solda sınırsız azalır, sağda sınırsız artar: bir düşey asimptot.
:::

::: solution exr:rfc-ellipse-hyperbola
$\frac{x^2}{9} = 1 + \frac{y^2}{4} \ge 1$ olduğundan eğri $|x| \ge 3$ olan yerde bulunur ve $y$ herhangi bir sayı olabilir. Tepe noktaları $(\pm 3, 0)$'dır ve $y$ ekseni üzerinde hiç nokta yoktur. Eğri iki eksene göre simetriktir. $y = \frac23\sqrt{x^2 - 9}$ ile $x = 3, 4, 5, 6$ için tablo $y = 0, 1.764, 2.667, 3.464$ verir. Elips bir kutunun içinde kalır, ama hiperbolün her kutudan çıkan iki kolu vardır ve bu kollar $y = \pm\frac23 x$ doğrularına yakın gider.
:::

::: solution exr:rfc-bisect-cubic
$f(x) = x^3 - x - 1$ ile $f(1) = -1$ ve $f(2) = 5$'tir. $1.5$, $1.25$, $1.375$, $1.3125$, $1.34375$ orta noktaları $f = 0.875$, $-0.297$, $0.225$, $-0.052$, $0.083$ değerlerini verir. Çözüm $[1.3125, 1.34375]$ aralığındadır. Çözüm $1.3247$'dir.
:::

::: solution exr:rfc-steps
$\frac{4}{2^{n+1}} < 10^{-4}$ olmalı, yani $2^{n+1} > 40\,000$. $2^{16} = 65\,536$ ve $2^{15} = 32\,768$ olduğundan $n = 15$. $10^{-8}$ için $2^{n+1} > 4 \cdot 10^8$ gerekir ve $2^{29} = 536\,870\,912$ olduğundan $n = 28$.
:::

::: solution exr:rfc-count-roots
$h(x) = e^x - 3x$ olsun. $x \le 0$ için $h(x) > 0$'dır. $s < t$ için @lem:rfc-exp-line, $e^t - e^s = e^s\left(e^{t-s} - 1\right) \ge e^s(t - s)$ ve $e^t - e^s = e^t\left(1 - e^{-(t-s)}\right) \le e^t(t - s)$ verir. Böylece $t < \ln 3$ iken $h(t) - h(s) \le (e^t - 3)(t - s) < 0$, $s > \ln 3$ iken $h(t) - h(s) \ge (e^s - 3)(t - s) > 0$ olur. Yani $h$, $(-\infty, \ln 3]$ üzerinde azalır, sonra artar ve $h(\ln 3) = 3 - 3\ln 3 = -0.30$'dur. Tam olarak iki çözüm vardır. $h(0.6) = 0.022$, $h(0.7) = -0.086$, $h(1.5) = -0.018$ ve $h(1.6) = 0.153$ olduğundan çözümler $[0.6, 0.7]$ ve $[1.5, 1.6]$ aralıklarındadır. Bunlar $0.619$ ve $1.512$'dir.
:::

::: solution exr:rfc-iterate
Terimler $0.6065$, $0.5452$, $0.5797$, $0.5601$, $0.5712$, $0.5649$'dur. Sırayla $0.567$ değerinin üstünde ve altında yer alırlar. $e^{-x}$ grafiği $y = x$ doğrusunu kestiği yerde azalır, bu yüzden örümcek ağı, kosinüs tuşunda olduğu gibi, kesişme noktasının çevresinde kare biçimli bir sarmal çizer.
:::

::: solution exr:rfc-secant-3x
$s(0.1) = 1.1612$, $s(-0.1) = 1.0404$, $s(0.01) = 1.1047$ ve $s(-0.01) = 1.0926$. @prop:rfc-secant önermesinin ispatının ilk kısmı 2 yerine 3 ile de geçerlidir, bu yüzden eğim $1.0926$ ile $1.1047$ arasındadır. Eğim $\ln 3 = 1.0986$'dır.
:::

::: solution exr:rfc-secant-sym
$\frac12\left(s(h) + s(-h)\right) = \frac{(2^h - 1) + (1 - 2^{-h})}{2h} = \frac{2^h - 2^{-h}}{2h}$. $h = 0.1$ için bu $0.69370$'tir ve $\ln 2 = 0.69315$ değerinden en çok $0.0006$ uzaktadır. Oysa $s(0.1)$ ve $s(-0.1)$ sırasıyla $0.025$ ve $0.023$ kadar sapar. @prop:rfc-secant gereğince iki hatanın işareti zıttır ve mutlak değerleri hemen hemen aynıdır, bu yüzden ortalamada neredeyse birbirini götürürler.
:::

::: solution exr:rfc-area-x2
$R_n = \frac1n \sum_{k=1}^{n} \left(\frac{k}{n}\right)^2 = \frac{n(n + 1)(2n + 1)}{6n^3} = \frac13\left(1 + \frac1n\right)\left(1 + \frac{1}{2n}\right)$ ve bu $\frac13$'e yakınsar. $A$ fonksiyonunun $x$ noktasındaki kesen eğimi $\frac{(x + h)^3 - x^3}{3h} = x^2 + xh + \frac{h^2}{3}$ olur ve $x^2$'ye yakınsar. $[0, 1]$ üzerinde $x^2$ eğrisinin altındaki alan $A(1) - A(0) = \frac13$'tür ve sonuçlar uyuşur.
:::

::: hint exr:rfc-area-ex
$e^{k/n}$ terimleri, oranı $e^{1/n}$ olan bir geometrik dizi oluşturur. Limit için $n\left(e^{1/n} - 1\right)$ ifadesini 4. maddeyle sınırlayın.
:::

::: solution exr:rfc-area-ex
$L_n = \frac1n \sum_{k=0}^{n-1} e^{k/n} = \frac1n \cdot \frac{e - 1}{e^{1/n} - 1}$. @thm:rfc-five teoreminin 4. maddesi, $x = \frac1n$ ile $n \ge 2$ için $\frac1n \le e^{1/n} - 1 \le \frac1n + \frac{1}{n(n - 1)}$ verir, bu yüzden $1 \le n\left(e^{1/n} - 1\right) \le 1 + \frac{1}{n - 1}$ olur. Ortadaki ifade 1'e yakınsar ve $L_n$, $e - 1 = 1.718$ değerine yakınsar.
:::

::: solution exr:rfc-approx-mental
$\sqrt{4.2} = 2\sqrt{1.05} \approx 2.05$ (gerçek değer $2.04939$). $\sqrt{8.9} = 3\sqrt{1 - \frac{1}{90}} \approx 3 - \frac{1}{60} = 2.98333$ (gerçek değer $2.98329$). $1.003^{10} \approx 1.03$ (gerçek değer $1.03041$). $e^{-0.02} \approx 0.98$ (gerçek değer $0.98020$). $\ln 0.97 \approx -0.03$ (gerçek değer $-0.03046$). $\sin 0.05 \approx 0.05$ (gerçek değer $0.049979$).
:::

::: solution exr:rfc-cube-root
$\left(1 + \frac{x}{3}\right)^3 = 1 + x + \frac{x^2}{3} + \frac{x^3}{27}$ ve bu, $1 + x$ ifadesinden $x^2$ büyüklüğünde bir terimle ayrılır. Yani küçük $x > 0$ için $1 + \frac{x}{3}$, $1 + x$ sayısının küpkökünün biraz üstündedir. Sonra $\sqrt[3]{28} = 3\sqrt[3]{1 + \frac{1}{27}} \approx 3\left(1 + \frac{1}{81}\right) = 3.0370$ (gerçek değer $3.0366$) ve $\sqrt[3]{1.06} \approx 1.02$ (gerçek değer $1.0196$).
:::

::: solution exr:rfc-tangent-at-4
$\sqrt{4 + h} = 2\sqrt{1 + \frac{h}{4}} \approx 2 + \frac{h}{4}$, bu yüzden doğru $L(x) = 2 + \frac{x - 4}{4}$ olur. @thm:rfc-five teoreminin 1. maddesi hatayı $2 \cdot \frac18\left(\frac{h}{4}\right)^2 = \frac{h^2}{64}$ ile sınırlar. $h = 0.41$ için tahmin $2.1025$'tir ve gerçek değer $2.1$'dir: $0.0025$ hatası $\frac{0.41^2}{64} = 0.0026$ değerinin altındadır.
:::

::: hint exr:rfc-rule-70
$\frac{x}{1 + x} \le \ln(1 + x) \le x$ eşitsizliğinde $x = \frac{r}{100}$ koyun ve çarpmaya göre tersleri alın.
:::

::: solution exr:rfc-rule-70
$x = \frac{r}{100}$ ile @lem:rfc-log-bounds, $\frac{1}{x} \le \frac{1}{\ln(1 + x)} \le \frac{1 + x}{x} = \frac1x + 1$ verir. $\ln 2$ ile çarpın: $\frac{100\ln 2}{r} \le n \le \frac{100\ln 2}{r} + \ln 2$ olur ve $100\ln 2 = 69.3$, $\ln 2 = 0.693 < 0.7$'dir. $r = 2, 5, 10$ için gerçek değerler $35.0$, $14.2$ ve $7.27$'dir, $\frac{70}{r}$ değerleri ise $35$, $14$ ve $7$'dir.
:::

::: hint exr:rfc-hump-general
@prop:rfc-hump önermesinin ispatını 2 yerine $k$ ile izleyin: $k\ln\frac{t}{s}$ ile $t - s$ değerlerini karşılaştırın.
:::

::: solution exr:rfc-hump-general
$0 < s < t$ için $\ln\frac{f(t)}{f(s)} = k\ln\frac{t}{s} - (t - s)$ olur. @prop:rfc-hump önermesindeki gibi $\frac{t - s}{t} < \ln\frac{t}{s} < \frac{t - s}{s}$ geçerlidir. $t \le k$ ise $k\ln\frac{t}{s} > \frac{k}{t}(t - s) \ge t - s$ olur, bu yüzden $f$ artar. $s \ge k$ ise $k\ln\frac{t}{s} < \frac{k}{s}(t - s) \le t - s$ olur, bu yüzden $f$ azalır. Zirve değerleri $x = 1, 2, 3$ noktalarında $\frac1e = 0.368$, $\frac{4}{e^2} = 0.541$ ve $\frac{27}{e^3} = 1.344$'tür. Üç eğri de orijinden başlar ve sağda eksene doğru alçalır. $k$ ne kadar büyükse zirve o kadar geç ve o kadar yüksektir.
:::

::: hint exr:rfc-log-area
$q^k$ ile $q^{k+1}$ arasındaki şeridin genişliği $q^k(q - 1)$'dir. Bunu $q^{-k}$ ve $q^{-k-1}$ yükseklikleriyle çarpın.
:::

::: solution exr:rfc-log-area
$q^k$ ile $q^{k+1}$ arasındaki şeritte $\frac1x$ eğrisi $q^{-k}$ değerinden $q^{-k-1}$ değerine düşer. Sağ yüksekliğe sahip dikdörtgenin alanı $q^k(q - 1) \cdot q^{-k-1} = 1 - \frac1q$'dur, sol yüksekliğe sahip olanın alanı ise $q - 1$'dir. Bunların her biri $n$ şeridin hepsi için aynıdır, bu yüzden toplamlar $n\left(1 - 2^{-1/n}\right) = s\left(-\frac1n\right)$ ve $n\left(2^{1/n} - 1\right) = s\left(\frac1n\right)$ olur. $\frac1x$ azaldığı için alan bu ikisinin arasındadır ve @prop:rfc-secant gereğince ikisi de $\ln 2$'ye yakınsar. Yani 1'den 2'ye kadar $\frac1x$ eğrisinin altındaki alan $\ln 2$'dir. Bu, logaritmanın N1'de kullanılan ikinci bir tanımının başlangıcıdır.
:::
