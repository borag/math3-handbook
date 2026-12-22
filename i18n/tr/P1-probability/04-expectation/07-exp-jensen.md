---
title: Jensen eşitsizliği
source: content/P1-probability/04-expectation/07-exp-jensen.md
source_hash: "9973f4da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Varyans en az 0'dır, bu yüzden $\mathbb{E}[X^2] \ge \mathbb{E}[X]^2$ olur (@prop:variance-formula). $\varphi(x) = x^2$ alın. O zaman eşitsizlik $\mathbb{E}[\varphi(X)] \ge \varphi(\mathbb{E}[X])$ der: karelerin ortalaması, ortalamanın karesinden küçük değildir. Aynısı $|x|$ için, $e^x$ için ve her başka dışbükey fonksiyon için de geçerlidir. İki değer alan bir değişken için bu, dışbükeyliğin tanımıdır: kiriş grafiğin üstünde kalır. Bu kısım eşitsizliği bütün rastgele değişkenler için ispatlar.

## Destek doğruları

Bir fonksiyon açık bir aralıkta dışbükeyse, grafiğinin her noktası için o noktadan geçen ve grafiğin altında kalan bir doğru vardır. Türevlenebilir bir fonksiyon için bunu teğet doğru sağlar (@prop:convex-second-derivative). $|x|$ fonksiyonunun 0'da teğeti yoktur, ama $-1 \le c \le 1$ olan her $cx$ doğrusu grafiğin altında kalır ve grafiğe 0'da değer. Kirişlerin eğimlerini, yani $s(x, y) = \frac{\varphi(y) - \varphi(x)}{y - x}$ ifadesini kullanırız, tıpkı @lem:mvt-three-chords lemmasındaki gibi.

::: lemma lem:exp-supporting-line (Destek doğrusu)
$\varphi$, açık bir $I$ aralığında dışbükey olsun (@def:convex-function) ve $m \in I$ olsun. Şu eşitsizliği sağlayan bir $c$ sayısı vardır:
$$ \varphi(x) \ge \varphi(m) + c (x - m) \quad \text{şu değerlerin her biri için: } x \in I . $$
:::

::: proof
$x < m < y$ olacak biçimde $I$ içinde noktalar alın. $I$ açık olduğu için bunlar vardır. @lem:mvt-three-chords gereğince $s(x, m) \le s(x, y) \le s(m, y)$ olur. Bu yüzden $x < m$ olan her $s(x, m)$ eğimi, $y > m$ olan her $s(m, y)$ eğiminden küçük ya da ona eşittir. $x < m$ için $s(x, m)$ eğimlerinin kümesi boş değildir ve üstten sınırlıdır, bu yüzden bir supremumu $c$ vardır ve her $y > m$ için $c \le s(m, y)$ olur.

$x < m$ için: $s(x, m) \le c$ demek $\varphi(m) - \varphi(x) \le c (m - x)$ demektir, yani $\varphi(x) \ge \varphi(m) + c(x - m)$. $y > m$ için: $s(m, y) \ge c$ demek $\varphi(y) - \varphi(m) \ge c (y - m)$ demektir, yani aynı eşitsizlik $y$ noktasında. $x = m$ için bu bir eşitliktir.
:::

::: lean lem:exp-supporting-line
:::

## Eşitsizlik

::: theorem thm:jensen (Jensen eşitsizliği)
$\varphi$, açık bir $I$ aralığında dışbükey olsun. $X$, değerleri $I$ içinde olan ve $\varphi(X)$ de integrallenebilir olacak biçimde integrallenebilir bir rastgele değişken olsun. O zaman $\mathbb{E}[X] \in I$ olur ve şu eşitsizlik geçerlidir:
$$ \varphi\big(\mathbb{E}[X]\big) \le \mathbb{E}\big[\varphi(X)\big] . $$
İçbükey bir $\varphi$ için eşitsizlik yön değiştirir: $\varphi(\mathbb{E}[X]) \ge \mathbb{E}[\varphi(X)]$.
:::

::: proof
Önce $m = \mathbb{E}[X]$ değerinin $I = (\alpha, \beta)$ içinde olduğunu gösterelim. $\beta$ sonlu olsun. O zaman $X < \beta$ olur, bu yüzden monotonluktan $m \le \beta$ çıkar. $m = \beta$ ise $Y = \beta - X > 0$ için $\mathbb{E}[Y] = 0$ olur. Markov eşitsizliğine göre her $n$ için $\mathbb{P}(Y \ge \frac1n) \le n \, \mathbb{E}[Y] = 0$ olur ve olasılığın sürekliliğinden $\mathbb{P}(Y > 0) = 0$ çıkar. Bu, $Y > 0$ ile çelişir. Demek ki $m < \beta$ olur. $\alpha$ sonlu ise aynı biçimde $m > \alpha$ bulunur.

Şimdi $m$ noktası için @lem:exp-supporting-line lemmasındaki $c$ sayısını alın. Her sonuçta $\varphi(X) \ge \varphi(m) + c(X - m)$ olur. İki taraf da integrallenebilirdir, bu yüzden monotonluk ve doğrusallık (@thm:linearity-expectation) şunu verir:
$$ \mathbb{E}[\varphi(X)] \ge \varphi(m) + c \, (\mathbb{E}[X] - m) = \varphi(m) . $$
İçbükey bir $\varphi$ için bunu dışbükey $-\varphi$ fonksiyonuna uygulayın.
:::

::: lean thm:jensen
:::

@fig:exp-jensen ispatı gösteriyor. Ortalamadaki destek doğrusu grafiğin altında kalır. $\varphi(X)$'in ortalaması, doğrunun ortalamasından küçük değildir. Doğrunun ortalaması da doğrunun $\mathbb{E}[X]$ noktasındaki değeridir, yani $\varphi(\mathbb{E}[X])$.

::: figure fig:exp-jensen {fig=p1-jensen width=0.85}
$\varphi(x) = e^x$ ve $\{0, 1, 2\}$ üzerinde düzgün $X$ için Jensen eşitsizliği. Üç $(x, e^x)$ noktasının ortalaması (açık nokta) grafiğin üstündedir ve yüksekliği $\mathbb{E}[e^X] \approx 3.70$'tir. Grafiğin $\mathbb{E}[X] = 1$ ortalamasındaki yüksekliği $e \approx 2.72$'dir. 1'deki destek doğrusu teğettir ve grafiğin altında kalır.
:::

## Örnekler

::: example ex:exp-jensen-examples (Jensen eşitsizliğinin sonuçları)
1. $\varphi(x) = x^2$: $\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$, varyans en az 0'dır.
2. $\varphi(x) = |x|$: $|\mathbb{E}[X]| \le \mathbb{E}[|X|]$, @sec:exp-linearity kısmındaki gibi.
3. $\varphi(x) = e^{tx}$: $e^{t \, \mathbb{E}[X]} \le \mathbb{E}[e^{tX}]$. Bölüm 10 bu biçimi kuyruklar için üstel sınırlarda kullanır.
4. $(0, \infty)$ üzerinde $\varphi(x) = \frac1x$: $X > 0$ için $\frac{1}{\mathbb{E}[X]} \le \mathbb{E}\big[\frac1X\big]$. Bu, @pit:exp-g-of-mean içindeki arabayı açıklar: her kilometre için ortalama süre, ortalama hızdaki süreden kısa değildir.
:::

::: example ex:exp-am-gm (Çözümlü bir örnek: pozitif sayıların ortalamaları)
$a_1, \ldots, a_n > 0$ olsun ve $X$, her $a_k$ değerini $\frac1n$ olasılıkla alsın. $\ln$ fonksiyonu $(0, \infty)$ üzerinde içbükeydir, bu yüzden içbükey fonksiyonlar için Jensen eşitsizliği şunu verir:
$$ \ln\Big(\frac{a_1 + \cdots + a_n}{n}\Big) = \ln \mathbb{E}[X] \ge \mathbb{E}[\ln X] = \frac{\ln a_1 + \cdots + \ln a_n}{n} = \ln \sqrt[n]{a_1 \cdots a_n} . $$
$\exp$ artan olduğu için aritmetik ortalama, geometrik ortalamadan küçük değildir. Sonlu bir $X$ için bu aynı zamanda, $t_k = \frac1n$ ağırlıklarıyla @prop:jensen-finite önermesidir.
:::

Örnek olmayan bir durum: dışbükeylik olmadan eşitsizlik iki yönde de bozulabilir. $\mathbb{R}$ üzerinde $\varphi(x) = x^3$ alın. Bu fonksiyon $(-\infty, 0)$ üzerinde dışbükey değildir. $X$, eşit olasılıkla $\pm 1$ değerini alıyorsa $\varphi(\mathbb{E}[X]) = 0 = \mathbb{E}[X^3]$ olur. $X$ eşit olasılıkla $-1$ ya da $-3$ değerini alıyorsa $\varphi(\mathbb{E}[X]) = -8$ ve $\mathbb{E}[X^3] = -14$ olur, bu yüzden eşitsizlik bozulur. $X$ eşit olasılıkla $1$ ya da $3$ değerini alıyorsa eşitsizlik geçerlidir.

::: pitfall pit:exp-jensen-direction (Hangi taraf daha büyük?)
Jensen eşitsizliğinin yönünü yanlış çevirmek kolaydır. Hızlı bir deneme: $\varphi(x) = x^2$ ve $X = \pm 1$ alın. O zaman $\varphi(\mathbb{E}[X]) = 0$ ve $\mathbb{E}[\varphi(X)] = 1$ olur. Yani dışbükey bir $\varphi$ için ortalamanın fonksiyonu küçük taraftır. Ayrıca $\varphi$'nin, yalnızca ortalamanın yakınında değil, $X$'in bütün değerlerini içeren bir aralıkta dışbükey olduğunu kontrol edin.
:::

::: check chk:exp-jensen
1. $X \ge 0$ için $\mathbb{E}[\sqrt X]$ ile $\sqrt{\mathbb{E}[X]}$ değerlerini Jensen eşitsizliğiyle karşılaştırın.
2. $\{1, 2, 3, 4\}$ üzerinde düzgün $X$ için, $\varphi(x) = x^2$ ile Jensen eşitsizliğinin iki tarafını da hesaplayın.
3. $\varphi(x) = |x|$ için $m = 2$ ve $m = -1$ noktalarında @lem:exp-supporting-line lemmasındaki $c$ sayısını bulun. $m = 0$ noktasında hangi $c$ sayıları işe yarar?
:::
