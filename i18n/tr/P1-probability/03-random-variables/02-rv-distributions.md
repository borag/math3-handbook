---
title: Dağılımlar
source: content/P1-probability/03-random-variables/02-rv-distributions.md
source_hash: "251313f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zarın toplamı $S$'ye geri dönelim. Her $B$ sayı kümesi için $\mathbb{P}(S \in B)$ değerini sorabiliriz. Cevap yalnızca $k = 2, \ldots, 12$ için $\mathbb{P}(S = k)$ olan on bir sayıya bağlıdır. @fig:rv-pushforward bu sayıların nasıl ortaya çıktığını gösteriyor: 36 sonucun her biri $\frac{1}{36}$ kütle taşır ve $S$ bu kütleyi doğrunun $S(\omega)$ noktasına taşır. Toplamı 7 olan altı sonuç, 7 noktasına $\frac{6}{36}$ kütle koyar.

::: figure fig:rv-pushforward {fig=p1-distribution-pushforward width=1.0}
İki zarın toplamı $S$'nin dağılımı. (a) Her biri $\frac{1}{36}$ olasılıklı 36 sonuç; toplamı 7 olan altı sonuç vurgulu renktedir. (b) Toplam, her sonucun kütlesini $S(\omega)$ noktasına taşır, böylece $k$ noktası $\frac{6 - \lvert k - 7 \rvert}{36}$ kütle alır.
:::

Bu taşımadan sonra sonuçlara artık ihtiyaç yoktur. $\mathbb{P}(4.5 < S \le 7)$ değerini bulmak için 5, 6 ve 7 noktalarının kütlelerini toplarız ve $\frac{4 + 5 + 6}{36} = \frac{15}{36}$ buluruz. Izgaraya bir daha bakmayız. Doğru üzerindeki bu yeni olasılık, $S$'nin dağılımıdır.

## Bir rastgele değişkenin dağılımı

::: definition def:distribution (Dağılım)
$X$, $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde bir rastgele değişken olsun. $X$'in **dağılım**ı (distribution), Borel kümeleri üzerinde şöyle tanımlanan $\mu_X$ fonksiyonudur:
$$ \mu_X(B) = \mathbb{P}(X \in B) = \mathbb{P}\big(X^{-1}(B)\big), \qquad B \in \mathcal{B}(\mathbb{R}) . $$
Bu fonksiyona $X$'in yasası (law) da denir. $\mu_X = \mu$ olduğunda $X$'in $\mu$ dağılımına sahip olduğunu söyler ve $X \sim \mu$ yazarız.
:::

::: lean def:distribution
:::

$\mu_X(B)$ değerleri vardır, çünkü $X$ ölçülebilirdir: her $X^{-1}(B)$ bir olaydır. @sec:rv-random-variables kısmındaki tanımın ikinci nedeni budur.

::: proposition prop:rv-distribution-is-probability (Dağılım, doğru üzerinde bir olasılıktır)
Bir $X$ rastgele değişkeninin $\mu_X$ dağılımı, $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ üzerinde bir olasılık ölçüsüdür.
:::

::: proof
Her $\mu_X(B)$ değeri bir olasılıktır, bu yüzden $[0, 1]$ içindedir. Sonra, $\mu_X(\mathbb{R}) = \mathbb{P}(X^{-1}(\mathbb{R})) = \mathbb{P}(\Omega) = 1$. $B_1, B_2, \ldots$ ikişerli ayrık Borel kümeleri olsun. Bunların ters görüntüleri de ikişerli ayrıktır: $X^{-1}(B_j) \cap X^{-1}(B_k)$ içindeki bir $\omega$ sonucu için $X(\omega)$, $B_j \cap B_k = \varnothing$ içinde olurdu. Bir birleşimin ters görüntüsü, ters görüntülerin birleşimidir. Böylece $\mathbb{P}$'nin sayılabilir toplamsallığı şunu verir:
$$ \mu_X\Big(\bigcup_n B_n\Big) = \mathbb{P}\Big(\bigcup_n X^{-1}(B_n)\Big) = \sum_n \mathbb{P}\big(X^{-1}(B_n)\big) = \sum_n \mu_X(B_n) . $$
Bunlar @def:probability-space tanımındaki iki aksiyomdur.
:::

::: lean prop:rv-distribution-is-probability
:::

Demek ki bir rastgele değişken, $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayını yeni bir $(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu_X)$ olasılık uzayına taşır. Yalnızca $X$ hakkında olan her soru, $\mu_X$ hakkında bir sorudur. “$X < Y$ mi?” gibi iki rastgele değişken hakkında aynı anda sorulan sorular daha fazlasını ister: Bölüm 7 bunları inceler.

::: example ex:rv-distributions (Dağılımlar)
1. $X$, hilesiz bir madenî paranın üç atışındaki tura sayısı olsun. Dağılımı 0, 1, 2 ve 3 noktalarına $\frac18$, $\frac38$, $\frac38$ ve $\frac18$ kütle koyar ve $\mu_X(B)$, $B$'nin noktalarının kütlelerinin toplamıdır. Örneğin $\mu_X([1.5, 10]) = \frac38 + \frac18 = \frac12$.
2. $\omega$, $[0, 1]$ üzerinde düzgün olsun ve $X(\omega) = \omega$ olsun. O zaman $0 \le c \le d \le 1$ için $\mu_X([c, d]) = d - c$ olur. Yani $\mu_X$, $[0, 1]$ üzerindeki düzgün olasılıktır; şimdi $\mathbb{R}$ üzerinde bir olasılık olarak görülür ve $\mathbb{R} \setminus [0, 1]$ kümesine 0 olasılığı verir.
3. Aynı $\omega$ ile $Y(\omega) = 1 - \omega$ olsun. $0 \le c \le d \le 1$ için $\{c \le Y \le d\}$ olayı, uzunluğu $d - c$ olan $\{1 - d \le \omega \le 1 - c\}$ olayıdır. Böylece, $\omega \ne \frac12$ olan her $\omega$ için $Y(\omega) \ne X(\omega)$ olsa da $Y$, $X$ ile aynı dağılıma sahiptir.
:::

Örnek 3 önemli bir noktayı gösterir. Aynı dağılıma sahip iki rastgele değişkene aynı dağılımlı denir. Eşit olmaları gerekmez, hatta hiçbir zaman eşit olmayabilirler. Üç atıştaki tura sayısı $X$ ile yazı sayısı $Y$ aynı dağılıma sahiptir, ama $X + Y = 3$ tek sayıdır, bu yüzden $\mathbb{P}(X = Y) = 0$.

## Her dağılım bir rastgele değişkenden gelir

Şimdi tersinden başlayalım: $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ üzerinde bir $\mu$ olasılık ölçüsü verilsin. $\mu$ dağılımlı bir rastgele değişken var mıdır? Evet ve kurulum kısadır.

::: proposition prop:rv-canonical (Kanonik rastgele değişken)
$\mu$, $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ üzerinde bir olasılık ölçüsü olsun. $(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu)$ olasılık uzayında, $X(\omega) = \omega$ birim fonksiyonu $X \sim \mu$ olan bir rastgele değişkendir.
:::

::: proof
Her Borel kümesi $B$ için $X^{-1}(B) = B$ ters görüntüsü $\mathcal{B}(\mathbb{R})$ içindedir, bu yüzden $X$ ölçülebilirdir ve $\mu_X(B) = \mu(X^{-1}(B)) = \mu(B)$ olur.
:::

::: lean prop:rv-canonical
:::

Bu yüzden bir olasılık kitabı, bir olasılık uzayı adı vermeden “$\mu$ dağılımlı bir $X$ rastgele değişkeni olsun” diyebilir: böyle bir uzay her zaman vardır. @sec:rv-quantiles kısmında, bir bilgisayarın kullanabileceği, düzgün $[0, 1]$ uzayı üzerinde başka bir tane kurarız.

::: example ex:rv-first-head (Çözümlü bir örnek: ilk tura)
Bir para her atışta $p \in (0, 1)$ olasılığıyla tura gelir ve atışlar, @thm:cp-coin-tossing teoremindeki sonsuz para atışı modelinde olduğu gibi, bağımsızdır. $T$, ilk turanın geldiği atışın numarası olsun. İlk tura ancak ve ancak ilk $n - 1$ atış yazı ve $n$'inci atış tura ise $n$'inci atışta gelir. Bu yüzden $n = 1, 2, \ldots$ için $\mathbb{P}(T = n) = (1 - p)^{n-1} p$ olur. “Hiç tura gelmemesi” olayının olasılığı, Bölüm 1'deki gibi, 0'dır. Bu olay üzerinde $T = 0$ alırız, böylece $T$ her yerde gerçek bir değere sahip olur. Her $\{T = n\}$ kümesi bir olaydır ve $\{T \le x\}$ bu tür kümelerin sayılabilir bir birleşimidir, bu yüzden $T$ bir rastgele değişkendir. Her Borel kümesi $B$ için sayılabilir toplamsallık şunu verir:
$$ \mu_T(B) = \sum_{n \in B, \, n \ge 1} (1 - p)^{n-1} p . $$
Örneğin $B = [5, \infty)$ ile $\mu_T(B) = \sum_{n \ge 5} (1 - p)^{n-1} p = (1 - p)^4$ buluruz; bu, ilk dört atışın yazı gelme olasılığıdır. Hilesiz bir para için bu değer $\frac{1}{16}$'dır.
:::

$\mu_X$ ve $\mu_Y$ dağılımları, $X$ ile $Y$'nin birbirine nasıl bağlı olduğunu bize söylemez. En basit durum hiç bağımlılık olmamasıdır. Aynı olasılık uzayındaki $X_1, \ldots, X_n$ rastgele değişkenlerine, $\{X_1 \le x_1\}, \ldots, \{X_n \le x_n\}$ olayları bütün $x_1, \ldots, x_n$ gerçek sayıları için karşılıklı bağımsız olduğunda bağımsız deriz. $n$ zarın gösterdiği sayılar ya da @thm:cp-coin-tossing modelindeki $n$ atışın sonuçları bu anlamda bağımsızdır. Bölüm 7 tanımı inceler ve $B_i$ Borel kümeleri için $\{X_i \in B_i\}$ olaylarının da o zaman karşılıklı bağımsız olduğunu gösterir. Bu bölümde yalnızca tanımı, bazı örneklerde ve alıştırmalarda kullanırız.

::: pitfall pit:rv-distribution-not-variable (Dağılım değişkeni belirlemez)
$X$'in dağılımı, değerlerin her kümesinin ne kadar olası olduğunu söyler. Hangi sonucun hangi değeri verdiği hakkında hiçbir şey söylemez. Bu yüzden “$X$ ve $Y$ aynı dağılıma sahip” bilgisinden $X = Y$ sonucunu, $X + Y = 2X$ sonucunu ya da $X$ ile $Y$'nin birbiriyle ilişkili olduğunu çıkaramazsınız. Üç atıştaki tura ve yazı sayıları için $X + Y = 3$ iken $2X$, 0, 2, 4 ve 6 değerlerini alır.
:::

::: check chk:rv-distributions
1. $S$, iki zarın toplamı olsun. $\mu_S(\{2, 3, 12\})$ ve $\mu_S([0, 4.5])$ değerlerini bulun.
2. $\omega$, $[0, 1]$ üzerinde düzgün olsun ve $X(\omega) = 2\omega$ olsun. $\mu_X([0.5, 1])$ ve $\mu_X([1, 5])$ değerlerini bulun. $\mu_X$, $[0, 2]$ üzerindeki düzgün olasılık mıdır?
3. Bir zar atışının örnek uzayında, aynı dağılıma sahip ama farklı fonksiyonlar olan iki rastgele değişken verin.
:::
