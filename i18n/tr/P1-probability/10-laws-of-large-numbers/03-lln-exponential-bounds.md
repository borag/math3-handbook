---
title: Chernoff sınırları ve Hoeffding eşitsizliği
source: content/P1-probability/10-laws-of-large-numbers/03-lln-exponential-bounds.md
source_hash: "f8c4ad20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı 100 kez atın. 60 ya da daha fazla tura gelme olasılığı nedir? Chebyshev eşitsizliği $|S_{100} - 50| \ge 10$ ve $\operatorname{Var}(S_{100}) = 25$ olduğundan $\frac{25}{100} = 0.25$ sınırını verir. Kesin değer $0.028$'dir. 1000 atışta 600 ya da daha fazla tura için Chebyshev $0.025$ verir, kesin değer ise yaklaşık $1.4 \cdot 10^{-10}$'dur. Sınır zayıftır ve $n$ büyüdükçe daha da kötüleşir: $\frac1n$ gibi azalır, gerçek olasılık ise üstel olarak azalır. Bu kısım, doğru üstel türden sınırlar verir.

## Chernoff yöntemi

Markov eşitsizliği $X$'e uygulanırsa zayıf bir sınır verir, $(X - \mu)^2$'ye uygulanırsa Chebyshev sınırını verir, daha yüksek bir kuvvete uygulanırsa büyük sapmalar için daha iyi bir sınır verir. En iyi seçim üstel fonksiyondur. Her $t > 0$ için $x \mapsto e^{tx}$ dönüşümü artandır, dolayısıyla $\{X \ge a\} = \{e^{tX} \ge e^{ta}\}$.

::: theorem thm:chernoff-bound (Chernoff sınırı)
$X$ bir rastgele değişken olsun, $a \in \mathbb{R}$ olsun ve $M(t) = \mathbb{E}[e^{tX}]$ onun moment üreten fonksiyonu olsun (@def:mgf). $M(t) < \infty$ olan her $t \ge 0$ için,
$$ \mathbb{P}(X \ge a) \le e^{-ta} M(t) , \qquad \text{yani} \qquad \mathbb{P}(X \ge a) \le \inf_{t \ge 0} e^{-ta} M(t) . $$
$S_n$, $X$'in $n$ bağımsız ve aynı dağılımlı kopyasının toplamı olsun. O zaman
$$ \mathbb{P}(S_n \ge na) \le \Big( \inf_{t \ge 0} e^{-ta} M(t) \Big)^n . $$
:::

::: proof
$t = 0$ için sınır $1$'dir. $t > 0$ için Markov eşitsizliğini (@thm:markov-inequality) $e^{tX} > 0$ değişkenine ve $e^{ta}$ sayısına uygulayın:
$$ \mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta}) \le \frac{\mathbb{E}[e^{tX}]}{e^{ta}} = e^{-ta} M(t) . $$
Sol taraf $t$'ye bağlı değildir, bu yüzden $t$ üzerindeki infimumdan büyük olamaz. Toplam için $S_n$'nin moment üreten fonksiyonu $M(t)^n$'dir (@thm:mgf-sum-independent). Böylece her $t \ge 0$ için $\mathbb{P}(S_n \ge na) \le e^{-tna} M(t)^n = (e^{-ta} M(t))^n$ olur ve infimumu kuvvetin içine alırız.
:::

::: lean thm:chernoff-bound
:::

$S_n$ için sınır $e^{-n I(a)}$ biçimindedir; burada $I(a) = -\ln \inf_{t \ge 0} e^{-ta} M(t)$. $a > \mathbb{E}[X]$ ise ve $M$ 0'ın yakınında sonluysa $I(a) > 0$ olduğu gösterilebilir, yani sınır $n$ ile üstel olarak azalır.

::: example ex:lln-chernoff-coin (Para atışı için Chernoff sınırı)
$X$, $\mathbb{P}(X = 1) = p$ olan bir Bernoulli değişkeni olsun; yani $M(t) = 1 - p + p e^t$. $p < a < 1$ olsun. $g(t) = -ta + \ln(1 - p + pe^t)$ fonksiyonunu en küçük yaparız. Türev
$$ g'(t) = -a + \frac{pe^t}{1 - p + pe^t} $$
$pe^t (1 - a) = a(1 - p)$ olduğunda, yani $e^t = \frac{a(1-p)}{p(1-a)}$ noktasında 0'dır. $a > p$ olduğundan bu değer 1'den büyüktür. Orada $1 - p + pe^t = \frac{1-p}{1-a}$ olur ve
$$ e^{-ta} M(t) = \Big(\frac{p}{a}\Big)^{a} \Big(\frac{1-p}{1-a}\Big)^{1-a} = e^{-D(a \,\|\, p)}, \qquad D(a \,\|\, p) = a \ln \frac{a}{p} + (1 - a) \ln \frac{1-a}{1-p} . $$
Böylece $n$ denemedeki başarı sayısı $S_n$ için $\mathbb{P}(S_n \ge na) \le e^{-n D(a \,\|\, p)}$ olur. Hilesiz bir para ve $a = 0.6$ için $D(0.6 \,\|\, 0.5) = 0.6 \ln 1.2 + 0.4 \ln 0.8 \approx 0.0201$. Dolayısıyla $\mathbb{P}(S_{100} \ge 60) \le e^{-2.01} \approx 0.13$ ve $\mathbb{P}(S_{1000} \ge 600) \le e^{-20.1} \approx 1.8 \cdot 10^{-9}$.
:::

$D(a \,\|\, p)$ sayısı, tura olasılığı $a$ olan paranın, tura olasılığı $p$ olan paraya göre göreli entropisidir. İstatistikte ve bilgi teorisinde yeniden karşımıza çıkar. @fig:lln-chernoff sınırları kesin kuyruk olasılığıyla karşılaştırır. Logaritmik ölçekte kesin kuyruk ve Chernoff sınırı neredeyse paralel doğrulardır: aynı üstel hızla azalırlar ve sınır yalnızca $\sqrt n$ gibi büyüyen bir çarpanla farklıdır.

::: figure fig:lln-chernoff {fig=p1-chebyshev-vs-chernoff width=1}
Hilesiz bir paranın $n$ atışı için $\mathbb{P}(S_n \ge 0.6\,n)$ olasılığı, logaritmik ölçekte, $n$ 10'dan 1000'e giderken. Kesin değer (vurgulu noktalar), Chernoff sınırı $e^{-n D(0.6 \| 0.5)}$ (düz çizgi), Hoeffding sınırı $e^{-0.02\,n}$ (kesikli çizgi) ve Chebyshev sınırı $\frac{25}{n}$ (gri). İlk üçü neredeyse aynı üstel hızla düşer ve iki sınır neredeyse çakışır. Chebyshev sınırı $\frac1n$ gibi düşer.
:::

## Hoeffding eşitsizliği

Chernoff sınırı moment üreten fonksiyona ihtiyaç duyar ve infimumu hesaplamak çoğu zaman zordur. Sınırlı değişkenler için, bütün dağılımlarda aynı anda geçerli olan basit bir sınır vardır. Bu sınır, sınırlı tek bir değişken hakkındaki bir lemmaya dayanır.

::: lemma lem:lln-hoeffding-lemma (Hoeffding lemması)
$X$, $a \le X \le b$ ve $\mathbb{E}[X] = 0$ olan bir rastgele değişken olsun. O zaman her $t \in \mathbb{R}$ için,
$$ \mathbb{E}[e^{tX}] \le e^{t^2 (b - a)^2 / 8} . $$
:::

::: proof
$a = b$ ise $X = 0$ olur ve iki taraf da 1'dir. $a < b$ olsun. $\mathbb{E}[X] = 0$ olduğundan $a \le 0 \le b$ olur. $x \mapsto e^{tx}$ fonksiyonu dışbükeydir, bu yüzden $[a, b]$ üzerinde kirişinin altında kalır:
$$ e^{tx} \le \frac{b - x}{b - a} e^{ta} + \frac{x - a}{b - a} e^{tb} \qquad (a \le x \le b) . $$
$x = X$ koyun ve beklenen değer alın. $\mathbb{E}[X] = 0$ ve $p = \frac{-a}{b - a} \in [0, 1]$ ile şu eşitsizlik elde edilir:
$$ \mathbb{E}[e^{tX}] \le (1 - p) e^{ta} + p e^{tb} = e^{ta} (1 - p + p e^{t(b - a)}) . $$
$h = t(b - a)$ olsun. O zaman $ta = -ph$ olur ve sağ taraf $L(h) = -ph + \ln(1 - p + pe^h)$ olmak üzere $e^{L(h)}$'dir. $L(0) = 0$ olur ve türevler şunlardır:
$$ L'(h) = -p + q(h), \qquad L''(h) = q(h)\big(1 - q(h)\big), \qquad \text{burada } q(h) = \frac{pe^h}{1 - p + pe^h} \in [0, 1] . $$
Böylece $L'(0) = 0$ ve her $q \in [0, 1]$ için $q(1 - q) \le \frac14$ olduğundan $L''(h) \le \frac14$. Lagrange kalanlı Taylor teoremine (@thm:taylor-lagrange) göre, 0 ile $h$ arasında bir $\xi$ için $L(h) = L(0) + L'(0) h + \frac12 L''(\xi) h^2 \le \frac{h^2}{8}$. Dolayısıyla $\mathbb{E}[e^{tX}] \le e^{h^2/8} = e^{t^2 (b-a)^2/8}$.
:::

::: lean lem:lln-hoeffding-lemma
:::

::: theorem thm:hoeffding (Hoeffding eşitsizliği)
$X_1, \ldots, X_n$, $a_i \le X_i \le b_i$ olan bağımsız rastgele değişkenler olsun ve $S_n = X_1 + \cdots + X_n$ olsun. O zaman her $s > 0$ için,
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le \exp\Big( -\frac{2 s^2}{\sum_{i=1}^n (b_i - a_i)^2} \Big) , $$
ve aynı sınır $\mathbb{P}(S_n - \mathbb{E}[S_n] \le -s)$ için de geçerlidir. Özel olarak, $X_i$ değişkenleri $[a, b]$ aralığında değer alan, ortalaması $\mu$ olan bağımsız ve aynı dağılımlı değişkenlerse, her $\varepsilon > 0$ için,
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le 2 \exp\Big( -\frac{2 n \varepsilon^2}{(b - a)^2} \Big) . $$
:::

::: proof
$Y_i = X_i - \mathbb{E}[X_i]$ olsun. O zaman $\mathbb{E}[Y_i] = 0$ olur ve $Y_i$, uzunluğu $b_i - a_i$ olan bir aralıkta kalır. $Y_i$ değişkenleri bağımsızdır, bu yüzden @thm:expectation-product-independent ve @lem:lln-hoeffding-lemma ile $t > 0$ için,
$$ \mathbb{E}\big[e^{t(S_n - \mathbb{E}[S_n])}\big] = \prod_{i=1}^n \mathbb{E}[e^{tY_i}] \le \exp\Big( \frac{t^2}{8} \sum_{i=1}^n (b_i - a_i)^2 \Big) . $$
$c = \sum_i (b_i - a_i)^2$ yazalım. @thm:chernoff-bound ispatındaki gibi,
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le e^{-ts} \, e^{t^2 c / 8} . $$
$-ts + \frac{t^2 c}{8}$ üssü $t = \frac{4s}{c}$ noktasında en küçüktür ve orada $-\frac{2s^2}{c}$'ye eşittir. Alt kuyruk için bunu $-X_i$ değişkenlerine uygulayın. Ortalama için $s = n\varepsilon$ ve $c = n(b-a)^2$ alın ve iki kuyruğun sınırlarını toplayın.
:::

::: lean thm:hoeffding
:::

Hilesiz bir para için $a = 0$, $b = 1$ ve $\varepsilon = 0.1$ ile $\mathbb{P}(S_n \ge 0.6\,n) \le e^{-0.02\,n}$ bulunur. Bu, @fig:lln-chernoff içindeki kesikli çizgidir; Chernoff sınırının biraz üstündedir ve aynı türden bir azalma gösterir.

## Bir ortalama için hata çubukları

Hoeffding eşitsizliği bir hata çubuğuna dönüşür. $X_i$ değişkenleri $[a, b]$ aralığında değer alan bağımsız ve aynı dağılımlı değişkenler olsun. @thm:hoeffding teoremindeki sağ tarafı bir $\delta$ riskine eşitleyin ve $\varepsilon$ için çözün:
$$ \varepsilon_n = (b - a) \sqrt{\frac{\ln(2/\delta)}{2n}} . $$
O zaman $\mathbb{P}(|\overline{X}_n - \mu| < \varepsilon_n) \ge 1 - \delta$ olur. $(\overline{X}_n - \varepsilon_n, \overline{X}_n + \varepsilon_n)$ aralığı veriden hesaplanır ve bilinmeyen $\mu$ ortalamasını en az $1 - \delta$ olasılıkla içerir. Bu bir güven aralığıdır; Bölüm 11 ve P2 İstatistik bu kavramı geliştirir. @fig:lln-hoeffding-band, bir koşu boyunca bu tür aralıkları gösterir.

::: figure fig:lln-hoeffding-band {fig=p1-hoeffding-band width=1}
Başarı olasılığı $0.3$ olan $n$ denemelik bir koşu, $n$ 2000'e kadar. Vurgulu eğri başarı oranı $\overline{X}_n$'dir. Renkli bant, $\delta = 0.05$ ile Hoeffding eşitsizliğinden gelen $\overline{X}_n \pm \varepsilon_n$ bandıdır. Kesikli gri eğriler, aynı riskle Chebyshev eşitsizliğinden gelen daha geniş banttır. Yatay çizgi gerçek ortalama $0.3$'tür.
:::

Aynı risk için iki sınırı karşılaştırın. $\sigma^2 \le \frac{(b-a)^2}{4}$ ile Chebyshev eşitsizliği $\frac{b-a}{2\sqrt{n\delta}}$ yarı genişliğini verir. $\delta = 0.05$ için $\frac{b-a}{\sqrt n}$ çarpanı Chebyshev'de $2.24$, Hoeffding'de $1.36$'dır. $\delta = 0.001$ için Chebyshev'de $15.8$, Hoeffding'de $1.95$'tir. Hoeffding ile küçük risklerin maliyeti azdır, çünkü risk $\frac{1}{\sqrt\delta}$ ile değil $\sqrt{\ln(2/\delta)}$ ile girer.

::: example ex:lln-poll-hoeffding (Yine anket)
@ex:lln-poll örneğindeki anket için her cevap $[0, 1]$ aralığındadır. $\varepsilon = 0.03$ ve $\delta = 0.05$ ile Hoeffding eşitsizliği şunu ister:
$$ 2 e^{-2n \cdot 0.03^2} \le 0.05 , \qquad n \ge \frac{\ln 40}{2 \cdot 0.0009} \approx 2049.4 , $$
yani 2050 kişi yeter; Chebyshev'de bu sayı 5556'ydı. Bölüm 11'deki merkezî limit teoremi bunu yaklaşık 1068'e indirir.
:::

::: pitfall pit:lln-fixed-n (Bir aralık, bir n)
“Aralık $\mu$'yü en az $1 - \delta$ olasılıkla içerir” garantisi, önceden sabitlenmiş tek bir $n$ için geçerlidir. Aralığı her $n$ için izler ve sonucu beğendiğiniz ilk $n$'de durursanız garanti kaybolur. Birçok $n$ üzerinden bakıldığında aralığın $\mu$'yü en az bir anda kaçırma olasılığı $\delta$'dan çok daha büyüktür. Koşulları da kontrol edin: Hoeffding eşitsizliği sınırları bilinen sınırlı değişkenler ister, Chernoff sınırı ise sonlu bir moment üreten fonksiyon ister.
:::

::: check chk:lln-exponential-bounds
1. Hilesiz bir paranın 1000 atışında en çok 450 tura gelme olasılığını Hoeffding eşitsizliğiyle sınırlayın.
2. @thm:chernoff-bound ispatı neden $t \ge 0$ ister? Aynı yöntem $t < 0$ ile ne verir?
3. Bir Monte Carlo programı $[0, 1]$ aralığındaki $n$ değerin ortalamasını alıyor. Hoeffding eşitsizliğine göre $10^{-6}$ riskiyle $\pm 0.001$ hata çubuğu için $n$ ne kadar büyük olmalıdır?
:::
