---
title: "Ortalama değerler"
source: content/T3-analytic-number-theory/01-dirichlet-series/07-ands-mean-values.md
source_hash: "9ee7e7d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$h = f * g$ ise $\sum_{n \le x} h(n)$, $ab \le x$ olan $(a, b)$ kafes noktaları üzerinden $f(a) g(b)$'nin toplamıdır. T1 böyle noktaları $f = g = \mathbf{1}$ için, $\sqrt x$'te tek bir kesimle saydı (@prop:arf-hyperbola). Bize iki fonksiyon ve seçebileceğimiz bir kesim gerekir.

::: lemma lem:ands-hyperbola (Hiperbol yöntemi)
$f$ ve $g$, toplamları $F(x) = \sum_{n \le x} f(n)$ ve $G(x) = \sum_{n \le x} g(n)$ olan aritmetik fonksiyonlar olsun. $y, z \ge 1$ gerçek sayılar ve $x = yz$ olsun. O zaman
$$ \sum_{n \le x} (f * g)(n) = \sum_{a \le y} f(a)\, G\Big( \frac xa \Big) + \sum_{b \le z} g(b)\, F\Big( \frac xb \Big) - F(y)\, G(z) . $$ {#eq:ands-hyperbola}
:::

::: proof
Sol taraf, $ab \le x$ olan pozitif tam sayı ikilileri üzerinden $f(a) g(b)$'nin toplamıdır. Böyle bir ikili için $a \le y$ ya da $b \le z$'dir, çünkü aksi hâlde $ab > yz = x$ olurdu. $a \le y$ olan ikililer birinci toplamı verir, çünkü $b$, $\frac xa$'ya kadar gider. $b \le z$ olan ikililer ikinci toplamı verir. Hem $a \le y$ hem $b \le z$ olan bir ikili için $ab \le x$'tir ve bu ikili iki kez sayılır. Bu ikililerin toplamı $F(y) G(z)$'dir.
:::

@fig:ands-hyperbola, $x = 30$ için iki şeridi gösterir.

::: figure fig:ands-hyperbola {fig=t3-ands-hyperbola width=0.8}
$ab \le 30$ olan kafes noktaları. Lemmanın birinci toplamı, burada $y = 5$ ile, $a \le 5$ düşey şeridindeki noktaları alır. İkincisi, $b \le 6$ yatay şeridindeki noktaları alır. Dikdörtgendeki noktalar (koyu) ikisinde de vardır.
:::

Bir bilgisayar yalnızca $F$ ve $G$ toplamlarının yaklaşık $y + z$ noktadaki değerlerine ihtiyaç duyar. $y = z = 10^3$ ile $D(10^6) = 13\,970\,034$ değerini 2000 terimden bulur. Serbest bir kesim, Bölüm 3 ve 9'da olduğu gibi, toplamlardan biri hakkında daha çok şey bildiğimizde yararlıdır.

## Bir fonksiyonun ortalama değeri

$x \to \infty$ iken $\frac1x \sum_{n \le x} f(n)$'nin bir limiti varsa, bu limite $f$ için **aritmetik fonksiyonun ortalama değeri** (mean value of an arithmetic function) denir. $\mu(n)^2$ için bu, tam sayıların karesiz olan kesridir. Tam sayıların dörtte biri 4'e, dokuzda biri 9'a bölünür ve böyle gider. Bu koşullar bağımsız olsaydı cevap $\prod_p (1 - \frac{1}{p^2}) = \frac{1}{\zeta(2)} = 0.6079$ olurdu. Sonraki teorem bunu ispatlar.

::: theorem thm:ands-mean-value (Bir evrişimin ortalama değeri)
$\sum_{n = 1}^\infty \frac{\lvert g(n) \rvert}{n} < \infty$ olmak üzere $f = \mathbf{1} * g$ olsun. O zaman $f$'nin ortalama değeri $\sum_{n = 1}^\infty \frac{g(n)}{n}$'dir.
:::

::: proof
$f(n) = \sum_{d \mid n} g(d)$'dir ve $d$'nin $x$'e kadar $\lfloor \frac xd \rfloor$ katı vardır. Demek ki
$$ \sum_{n \le x} f(n) = \sum_{d \le x} g(d) \Big\lfloor \frac xd \Big\rfloor = x \sum_{d \le x} \frac{g(d)}{d} + O\Big( \sum_{d \le x} \lvert g(d) \rvert \Big) . $$ {#eq:ands-mean-sum}
$x$'e bölün. Birinci terim $\sum \frac{g(d)}{d}$'ye yakınsar. Hata terimi için toplamı $\sqrt x$'te kesin. $d \le \sqrt x$ için $\frac1x \le \frac{1}{\sqrt x} \cdot \frac1d$, $\sqrt x < d \le x$ için ise $\frac1x \le \frac1d$'dir. Demek ki hata en çok $\frac{1}{\sqrt x} \sum_d \frac{\lvert g(d) \rvert}{d} + \sum_{d > \sqrt x} \frac{\lvert g(d) \rvert}{d}$'dir ve iki parça da 0'a yakınsar.
:::

Fonksiyonlarla söylersek, $G$, $g$'nin serisi olmak üzere $\sum f(n) n^{-s} = \zeta(s)\, G(s)$'dir ve ortalama değer $G(1)$'dir. $f(n) = \mu(n)^2$ için @sec:ands-euler-product kısmındaki tablo $G(s) = \frac{1}{\zeta(2s)}$ verir.

::: corollary cor:ands-squarefree (Karesiz sayılar)
$x \ge 1$ için $\sum_{n \le x} \mu(n)^2 = \frac{6}{\pi^2}\, x + O(\sqrt x)$'tir.
:::

::: proof
$\frac{1}{\zeta(2s)} = \sum \mu(d) d^{-2s}$'den $g(d^2) = \mu(d)$ olduğunu ve $n$ bir kare değilse $g(n) = 0$ olduğunu okuruz. Biriciklik gereğince $\mu^2 = \mathbf{1} * g$'dir. Demek ki
$$ \sum_{n \le x} \mu(n)^2 = \sum_{d \le \sqrt x} \mu(d) \Big\lfloor \frac{x}{d^2} \Big\rfloor = x \sum_{d \le \sqrt x} \frac{\mu(d)}{d^2} + O(\sqrt x) . $$ {#eq:ands-squarefree-count}
@prop:ands-first-series gereğince bütün $d$'ler üzerinden toplam $\frac{6}{\pi^2}$'dir. Eksik parça en çok $\frac1x + \int_{\sqrt x}^\infty \frac{du}{u^2} = \frac1x + \frac{1}{\sqrt x}$'tir. Bu, $x$ ile çarpılınca $O(\sqrt x)$'tir.
:::

| $x$ | karesiz $n \le x$ | $\frac{6}{\pi^2} x$ | hata |
| --- | --- | --- | --- |
| $10^2$ | 61 | 60.79 | 0.21 |
| $10^4$ | 6083 | 6079.27 | 3.73 |
| $10^6$ | 607 926 | 607 927.10 | $-1.10$ |

## Bölen problemi

$\tau = \mathbf{1} * \mathbf{1}$ için teorem uygulanamaz, çünkü $\sum \frac1n$ ıraksar. $\tau$'nun ortalamasının limiti yoktur. Yalnızca $\sum_{a \le x} \lfloor \frac xa \rfloor$ toplamını kullanırsak her $a$ için bir $O(1)$ hatası yaparız ve bu toplamda $O(x)$'tir. $\sqrt x$'teki kesimle, böyle yalnızca $2 \sqrt x$ hata vardır.

::: theorem thm:ands-divisor (Dirichlet'nin bölen teoremi)
$x \ge 1$ için
$$ D(x) = \sum_{n \le x} \tau(n) = x \log x + (2\gamma - 1)\, x + O(\sqrt x) . $$ {#eq:ands-divisor}
:::

::: proof
@lem:ands-hyperbola içinde $f = g = \mathbf{1}$ ve $y = z = \sqrt x$ alın. O zaman $F(u) = G(u) = \lfloor u \rfloor$ ve $D(x) = 2 \sum_{a \le \sqrt x} \lfloor \frac xa \rfloor - \lfloor \sqrt x \rfloor^2$ olur. Tam kısımlar kaldırılınca birinci toplam her $a$ için en çok 1 kadar değişir. $\lfloor \sqrt x \rfloor = \sqrt x + O(1)$'in karesi $x + O(\sqrt x)$'tir. $\sqrt x$ noktasında @eq:ands-harmonic ile
$$ D(x) = 2x \Big( \log \sqrt x + \gamma + O\Big( \frac{1}{\sqrt x} \Big) \Big) - x + O(\sqrt x) = x \log x + (2\gamma - 1)\, x + O(\sqrt x) . $$
:::

| $x$ | $D(x)$ | ana terimler | hata | hatanın $\sqrt x$'e oranı |
| --- | --- | --- | --- | --- |
| $10^2$ | 482 | 475.96 | 6.04 | 0.604 |
| $10^4$ | 93 668 | 93 647.72 | 20.28 | 0.203 |
| $10^6$ | 13 970 034 | 13 969 941.89 | 92.11 | 0.092 |

Son sütun küçülür, dolayısıyla $\frac12$ üssü büyük olasılıkla fazla büyüktür. $O(x^\theta)$'da hangi $\theta$ üsleri olanaklıdır? Bu, **Dirichlet bölen problemi**dir (Dirichlet divisor problem). Hata hiçbir $\theta < \frac14$ için $O(x^\theta)$ değildir ve her $\theta > \frac14$'ün olanaklı olduğu, çözülmemiş bir sanıdır [@titchmarsh1986, Bölüm 12]. Bölüm 9'da üstel toplamlarla $O(x^{1/3} \log x)$'i ispatlıyoruz.

## Çember problemi

Kaç $(a, b)$ tam sayı ikilisi için $a^2 + b^2 \le x$'tir? Bu sayı, $r_2(n)$, $a^2 + b^2 = n$ olan ikililerin sayısı olmak üzere, $\sum_{0 \le n \le x} r_2(n)$'dir. Toplam burada $n = 0$'dan başlar ve $r_2(0) = 1$ orijini sayar.

$x = 10^4$ için 31 417 ikili vardır ve $\pi x = 31\,415.93$'tür. $x = 10^6$ için 3 141 549 ikili vardır ve $\pi x$ bundan $43.65$ fazladır.

::: proposition prop:ands-circle (Bir diskteki kafes noktaları)
$x \ge 1$ için $\sum_{0 \le n \le x} r_2(n) = \pi x + O(\sqrt x)$'tir. Kestirim, $n = 1$'den başlayan toplam için de doğrudur.
:::

Fikir @fig:ands-circle içindedir. Diskin her kafes noktasının çevresine kenarı 1 olan bir kare koyun. Karelerin toplam alanı, istediğimiz sayıdır. Birleşimleri neredeyse $\sqrt x$ yarıçaplı disktir. @exr:ands-circle ispatı tamamlamanızı ister.

::: figure fig:ands-circle {fig=t3-ands-circle width=0.6}
$a^2 + b^2 \le 20$ olan 69 kafes noktasının çevresindeki birim kareler. Kareler, yarıçapı $\sqrt{20} - \frac{\sqrt2}{2}$ olan iç çemberi örter ve yarıçapı $\sqrt{20} + \frac{\sqrt2}{2}$ olan dış çemberin içindedir. Ortadaki çemberin yarıçapı $\sqrt{20}$'dir.
:::

**Gauss çember problemi** (Gauss circle problem) bu hata terimindeki en iyi üssü sorar. Sanı yine $\frac14$'tür. İki problem yakın akrabadır.

::: example ex:ands-two-squares (Hiperbol yöntemiyle çember)
@prop:sqs-r2 gereğince $n \ge 1$ için $r_2(n) = 4 \sum_{d \mid n} \chi(d)$'dir. Burada $\chi(d)$, $d = 4k + 1$ için $1$'dir, $d = 4k + 3$ için $-1$'dir ve $d$ çift sayıysa 0'dır. Demek ki $r_2 = 4\, (\mathbf{1} * \chi)$'dir ve $\chi$'nin toplamları yalnızca 0 ve 1'dir. $f = \mathbf{1}$, $g = \chi$ ve $y = z = \sqrt x$ ile lemmada birinci toplam ve çarpım $O(\sqrt x)$'tir. Demek ki
$$ \sum_{1 \le n \le x} \frac{r_2(n)}{4} = \sum_{b \le \sqrt x} \chi(b) \Big\lfloor \frac xb \Big\rfloor + O(\sqrt x) = x \sum_{b \le \sqrt x} \frac{\chi(b)}{b} + O(\sqrt x) . $$
$1 - \frac13 + \frac15 - \cdots$ serisinin toplamı $\frac\pi4$'tür (@prop:leibniz-pi) ve $\sqrt x$'ten sonra eksik kalan en çok $\frac{1}{\sqrt x}$'tir. Demek ki yine $\frac{\pi x}{4} + O(\sqrt x)$ elde ederiz.
:::

::: check chk:ands-mean-values
1. $D(10)$'u bulmak için @lem:ands-hyperbola lemmasını $y = 2$ ve $z = 5$ ile kullanın.
2. $g(1) = 1$, $g(2) = -1$ ve öteki $n$'ler için $g(n) = 0$ olsun. $\mathbf{1} * g$ hangi $f$'dir ve ortalama değeri nedir?
3. $\log n$ fonksiyonunun ortalama değeri yoktur. $\Lambda(n)$'nin var mıdır? Chebyshev sınırları size ne söyler?
:::
