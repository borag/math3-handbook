---
title: Birbirine ait iki dizi
source: content/P5-information-theory/09-channel-coding/02-ccth-joint.md
source_hash: "fe2b2735"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çözücü bir $y^n$ kelimesi görür ve elinde olası girdi kelimelerinin bir listesi vardır. Bunların her biri için şunu sorar: bu $y^n$, bu $x^n$'nin gürültülü kopyası olabilir mi? Bu kısım soruyu kesinleştirir. Bunun için ortak bir dağılıma ve @sec:aepr-typical kısmının yöntemine ihtiyaç vardır.

$(X, Y)$, değerleri $\mathcal{X} \times \mathcal{Y}$'de olan ve ortak dağılımı $p(x, y)$ olan bir çift olsun. $X$'in dağılımı için $p(x)$, $Y$'nin dağılımı için $q(y)$ yazarız. $(X_1, Y_1), \ldots, (X_n, Y_n)$ bu dağılıma sahip bağımsız çiftler olsun ve şunları yazalım:
$$ p(x^n, y^n) = \prod_{i=1}^n p(x_i, y_i) , \qquad p(x^n) = \prod_{i=1}^n p(x_i) , \qquad q(y^n) = \prod_{i=1}^n q(y_i) . $$

::: definition def:ccth-jointly-typical (Ortak tipik) {lean="none: not in Mathlib"}
$\varepsilon > 0$ ve $n \ge 1$ olsun. $p(x^n, y^n) > 0$ ise ve aşağıdaki üç sayı en çok $\varepsilon$ ise $x^n$ ve $y^n$ kelimelerine **ortak tipik diziler** (jointly typical sequences) denir:
$$ \Big| \frac1n \log \frac1{p(x^n)} - H(X) \Big| , \quad \Big| \frac1n \log \frac1{q(y^n)} - H(Y) \Big| , \quad \Big| \frac1n \log \frac1{p(x^n, y^n)} - H(X, Y) \Big| $$ {#eq:ccth-jointly-typical}
Bütün bu çiftlerin kümesi $A_\varepsilon^n$'dir.
:::

$p(x^n, y^n) > 0$ ise $p(x^n) > 0$ ve $q(y^n) > 0$ olur, bu yüzden logaritmalar sonludur. $p(x, y) = 0$ olan bir harf çifti, ortak tipik bir kelime çiftinde hiçbir zaman bulunmaz. İlk iki koşul, her kelimenin @def:aepr-typical anlamında kendi başına tipik olduğunu söyler. Üçüncüsü ikisinin birbirine uyduğunu söyler.

::: example ex:ccth-joint-bsc (Gürültülü bir kopya)
$X$ hilesiz bir bit, $Y$ de onun 0.1 gürültülü kopyası olsun. Her $x^n$ kelimesinin olasılığı $2^{-n}$'dir, her $y^n$ kelimesininki de öyledir. Demek ki ilk iki koşul her zaman geçerlidir. $x^n$ ve $y^n$ kelimeleri $t$ yerde farklıysa
$$ p(x^n, y^n) = 2^{-n} \, 0.1^t \, 0.9^{n-t} , \qquad \frac1n \log \frac1{p(x^n, y^n)} - H(X, Y) = \Big( \frac tn - 0.1 \Big) \log 9 . $$
$\frac tn$, 0.1'e yakınsa çift ortak tipiktir. $n = 1000$ ve $\varepsilon = 0.1$ için bu $69 \le t \le 131$ demektir. Gürültülü bir kopya bunu 0.9991 olasılıkla sağlar.

Şimdi birbiriyle hiçbir ilgisi olmayan iki kelime alın: hilesiz bir paranın iki kez 1000 atışı. Bunlar yaklaşık 500 yerde farklıdır. 69 ile 131 arası sayıda yerde farklı olmaları olasılığı $2^{-444}$'tür.
:::

Demek ki test gerçek çiftleri neredeyse her zaman bulur ve bir yabancıya neredeyse hiç aldanmaz. Sonraki teorem bunu genel olarak söyler. Birinci madde için $V_X$, $V_Y$ ve $V_{XY}$; $X$'in, $Y$'nin ve $(X, Y)$'nin dağılımlarının varentropileri (@def:aepr-varentropy) olsun. İspat $I(X; Y) = H(X) + H(Y) - H(X, Y)$ bilgisini kullanır.

::: theorem thm:ccth-joint-aep (Ortak eşbölüşüm) {lean="none: not in Mathlib"}
$\varepsilon > 0$ ve $n \ge 1$ olsun ve $(X^n, Y^n)$, dağılımı $p(x, y)$ olan $n$ bağımsız çift olsun.

1. $(X^n, Y^n)$ çifti en az $1 - \frac{V_X + V_Y + V_{XY}}{n \varepsilon^2}$ olasılıkla ortak tipiktir.
2. $A_\varepsilon^n$ kümesinde en çok $2^{n (H(X, Y) + \varepsilon)}$ çift vardır.
3. $\tilde X^n$ ve $\tilde Y^n$, dağılımları $p(x^n)$ ve $q(y^n)$ olan bağımsız kelimeler olsun. O zaman
$$ \mathbb{P}\big( (X^n, Y^n) \in A_\varepsilon^n \big) \, 2^{-n (I(X; Y) + 3 \varepsilon)} \le \mathbb{P}\big( (\tilde X^n, \tilde Y^n) \in A_\varepsilon^n \big) \le 2^{-n (I(X; Y) - 3 \varepsilon)} . $$ {#eq:ccth-stranger}
:::

::: proof
*Madde 1.* 1 olasılıkla $p(X^n, Y^n) > 0$'dır. @eq:aepr-chebyshev gereğince @eq:ccth-jointly-typical içindeki birinci koşul en çok $\frac{V_X}{n \varepsilon^2}$ olasılıkla bozulur. $(X_i, Y_i)$ çiftleri $\mathcal{X} \times \mathcal{Y}$ alfabesinden bağımsız harflerdir, bu yüzden aynı sınır $V_{XY}$ ile üçüncü koşul için de geçerlidir. İkincinin sınırı $V_Y$ iledir. Birleşim sınırı (@thm:union-bound) bu üç olasılığı toplar.

*Madde 2.* $A_\varepsilon^n$'deki her çiftin olasılığı en az $2^{-n (H(X, Y) + \varepsilon)}$'dur ve bütün bu olasılıkların toplamı en çok 1'dir.

*Madde 3.* $A_\varepsilon^n$'deki bir çift için şu sayıya bakın:
$$ \frac1n \log \frac{p(x^n) \, q(y^n)}{p(x^n, y^n)} = \frac1n \log \frac1{p(x^n, y^n)} - \frac1n \log \frac1{p(x^n)} - \frac1n \log \frac1{q(y^n)} . $$
Bunun $H(X, Y) - H(X) - H(Y) = - I(X; Y)$'den farkı en çok $3 \varepsilon$'dur. Demek ki $A_\varepsilon^n$'deki her çift için
$$ 2^{-n (I(X; Y) + 3 \varepsilon)} \, p(x^n, y^n) \le p(x^n) \, q(y^n) \le 2^{-n (I(X; Y) - 3 \varepsilon)} \, p(x^n, y^n) . $$ {#eq:ccth-pointwise}
Bu eşitsizlikleri $A_\varepsilon^n$'deki bütün çiftler üzerinden toplayın. Ortadaki terim bağımsız kelimeler için olasılığı verir; $p(x^n, y^n)$'nin toplamı ise gerçek çift için olasılıktır ve en çok 1'dir.
:::

Üç madde de her $n$ için geçerlidir. Yalnızca birincinin işe yaraması için büyük bir $n$ gerekir. @ex:ccth-joint-bsc için bu $V_X = V_Y = 0$ ve $V_{XY} = 0.1 \cdot 0.9 \cdot \log^2 9 = 0.904$ verir. Demek ki $n = 1000$ ve $\varepsilon = 0.1$ için kaçırma olasılığı en çok 0.0904'tür, kesin olasılık ise 0.0009'dur. $I(X; Y) = 0.531$ olduğundan madde 3'teki sınır $2^{-231}$'dir. Gerçek üs olan 444 daha büyüktür, çünkü burada $3 \varepsilon$ cömerttir.

## Çiftlerin bir resmi

Bir tablo düşünün. Satırları tipik $x^n$ kelimeleridir, bunlardan yaklaşık $2^{n H(X)}$ tane vardır; sütunları tipik $y^n$ kelimeleridir, bunlardan yaklaşık $2^{n H(Y)}$ tane vardır. İki kelimenin ortak tipik olduğu yere bir nokta koyun. Yaklaşık $2^{n H(X, Y)}$ nokta vardır. Demek ki, madde 3'ün söylediği gibi, yerlerin yaklaşık
$$ \frac{2^{n H(X, Y)}}{2^{n H(X)} \cdot 2^{n H(Y)}} = 2^{-n I(X; Y)} $$
kadarlık bir payında nokta vardır. Bir sütunda ortalama $2^{n H(X \mid Y)}$ nokta vardır: bu çıktıya yol açmış olabilecek girdiler. @fig:ccth-joint bu türden küçük bir tablo gösteriyor.

::: figure fig:ccth-joint {fig=p5-ccth-joint width=0.8}
Satırlar, tam olarak iki tane bir içeren 6 harfli girdi kelimeleri, sütunlar ise bu türden çıktı kelimeleridir. Bir nokta, iki yerde farklı olan iki kelimeyi işaretler. Her satırda 15 sütun içinde 8 nokta vardır.
:::

Bir kod bazı satırları seçer. Çözücü bir sütun alır ve o sütunda noktası olan seçilmiş bir satır arar. Yalnızca seçilmiş $2^{nR}$ satır hesaba katılıyorsa ve bütün yerlerin $2^{-n I(X; Y)}$ kadarlık bir payında nokta varsa bir sütunda yanlış bir nokta bulunması olasılığı yaklaşık $2^{-n (I(X; Y) - R)}$'dir. Bu, $R < I(X; Y)$ için küçüktür. Sonraki kısım bu cümleyi bir ispata dönüştürür.

::: remark rem:ccth-many (Üç ve daha çok dizi)
Bir $(X, Y, Z)$ üçlüsü için $|\frac1n \log \frac1{p(\cdot)} - H(\cdot)| \le \varepsilon$ koşulunu $X$, $Y$, $Z$, $(X, Y)$, $(X, Z)$, $(Y, Z)$ ve $(X, Y, Z)$ yedi grubunun her biri için isteyin. O zaman madde 1'de yedi varyans bulunur ve madde 2 önceki gibi geçerlidir. Bölüm 12 bunu birkaç gönderici için kullanır.
:::

::: check chk:ccth-joint
1. $X$ hilesiz bir bit ve $Y = X$ olsun. Hangi kelime çiftleri ortak tipiktir? Madde 3 ne söyler ve iki bağımsız kelime için kesin olasılık nedir?
2. $X$ ve $Y$ bağımsız olsun. Madde 3'ün iki sınırı bağımsız kelimeler hakkında ne söyler?
3. $\varepsilon = 0.01$ ve $n = 10$ için, ikisi de tipik olan ama birlikte ortak tipik olmayan $x^n$ ve $y^n$ kelimelerine sahip bir ortak dağılım bulun.
4. Madde 3'ün ispatı, $p(x^n, y^n) = 0$ olan bir çiftin kümede olmadığını nerede kullanır?
:::
