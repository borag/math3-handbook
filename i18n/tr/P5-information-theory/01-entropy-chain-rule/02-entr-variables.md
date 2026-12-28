---
title: Alfabeler, dağılımlar ve kelimeler
source: content/P5-information-theory/01-entropy-chain-rule/02-entr-variables.md
source_hash: "7e6a9e8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yarışın kazananı rastgele bir attır ve at bir sayı değildir. P1'de rastgele değişken gerçek değerler alır. Bilgi teorisi harflerden, kelimelerden, renklerden ve atlardan söz eder; entropi ise yalnızca olasılıklara bağlıdır. Bu kısım, bütün kitap için kullanılacak sözcükleri belirler.

::: definition def:entr-law (Alfabe, dağılım, destek) {lean="none: Mathlib has it as PMF"}
Alfabe, boş olmayan sonlu bir $\mathcal{X}$ kümesidir ve elemanları onun harfleridir. $\mathcal{X}$ üzerinde bir dağılım, $\sum_{x \in \mathcal{X}} p(x) = 1$ koşulunu sağlayan bir $p : \mathcal{X} \to [0, 1]$ fonksiyonudur. $p$'nin desteği, $p(x) > 0$ olan $x$ harflerinin kümesidir. Değerleri $\mathcal{X}$ içinde olan bir $X$ rastgele değişkeninin dağılımı $p_X(x) = \mathbb{P}(X = x)$ olur.
:::

Harflerin sayısı için $|\mathcal{X}|$ yazarız. Düzgün dağılım her harfe $1/|\mathcal{X}|$ olasılığını verir. Hangi değişkeni kastettiğimiz açık olduğunda $p_X(x)$ yerine $p(x)$, $p_Y(y)$ yerine $p(y)$ yazarız.

Bu, P1 ile uyuşur. Harfleri birebir bir $\nu : \mathcal{X} \to \{1, \ldots, |\mathcal{X}|\}$ dönüşümüyle numaralayın. O zaman $\nu(X)$, @def:rv-discrete içindeki anlamda kesikli bir rastgele değişkendir ve kütle fonksiyonu $\nu(x)$ noktasında $p_X(x)$ değerini alır. $\{X = x\}$ olayı $\{\nu(X) = \nu(x)\}$ olayıdır, bu yüzden olaylar hakkında söylediğimiz hiçbir şey numaralamaya bağlı değildir. Böylece P1'in kesikli değişkenler hakkındaki her sonucu, değerleri harfler olan değişkenler için de geçerlidir.

Bazı örnekler sonsuz bir alfabe gerektirir; ilk turaya kadar yapılan atışların sayısı böyledir. Bunu her seferinde söyleriz: sayılabilir alfabe, sonlu ya da sayılabilir sonsuz bir kümedir ve tanımlar aynı kalır. O zaman iki olguyu sürekli kullanırız. Terimleri negatif olmayan bir serinin $[0, \infty]$ içinde bir toplamı vardır (@prop:ser-nonneg-bounded) ve bu toplam terimlerin sırasına bağlı değildir. Terimleri gruplar hâlinde de toplayabiliriz: önce her grubun içinde, sonra gruplar üzerinden. Her iki yol da, @sec:exp-discrete kısmındaki gibi, aynı sonlu toplamların en küçük üst sınırını verir.

## İkililer

Değişkenlerden oluşan bir $(X, Y)$ ikilisi, değerleri $\mathcal{X} \times \mathcal{Y}$ çarpımında olan bir değişkendir. Onun $p(x, y) = \mathbb{P}(X = x, Y = y)$ dağılımı ortak dağılımdır. $X$ ve $Y$'nin dağılımları, @prop:jd-marginal-pmf içindeki gibi, bunun satır ve sütun toplamlarıdır: $p(x) = \sum_y p(x, y)$ ve $p(y) = \sum_x p(x, y)$. $p(x) > 0$ olan her $x$ için, $X = x$ verildiğinde $Y$'nin koşullu dağılımı $p(y \mid x) = p(x, y)/p(x)$ olur. Bu, $\mathcal{Y}$ üzerinde bir dağılımdır. $p(x) = 0$ için onu tanımlamayız ve bu kitabın hiçbir formülü onu orada kullanmaz. $X$ ve $Y$ değişkenleri ancak ve ancak bütün $x$ ve $y$ için $p(x, y) = p(x) p(y)$ ise bağımsızdır. Bu, @def:independent-random-variables ile verilen tanımdır: çarpımları, verilen iki kümedeki harfler üzerinden toplayın.

::: example ex:entr-table (Bu bölümün tablosu)
$X$ değişkeni $a$ ve $b$ değerlerini, $Y$ değişkeni 1, 2 ve 3 değerlerini alsın ve ortak dağılım şu olsun:

| | $Y = 1$ | $Y = 2$ | $Y = 3$ | $p(x)$ |
| --- | --- | --- | --- | --- |
| $X = a$ | 0.3 | 0.1 | 0.1 | 0.5 |
| $X = b$ | 0.05 | 0.25 | 0.2 | 0.5 |
| $p(y)$ | 0.35 | 0.35 | 0.3 | 1 |

$Y = 1$ verildiğinde $a$ harfinin olasılığı $0.3/0.35 = \frac67$ olur. $Y = 2$ verildiğinde bu olasılık $0.1/0.35 = \frac27$, $Y = 3$ verildiğinde ise $0.1/0.3 = \frac13$ olur. Değişkenler bağımsız değildir: $p(a, 1) = 0.3$, ama $p(a) p(1) = 0.175$.
:::

Bir $f : \mathcal{X} \to \mathcal{Z}$ fonksiyonu yeni bir $f(X)$ değişkeni oluşturur; bunun dağılımı $p_{f(X)}(z) = \sum_{x : f(x) = z} p(x)$ olur. Gerçek değerli bir $g$ fonksiyonu için beklenen değer $\mathbb{E}[g(X)] = \sum_x p(x) g(x)$ olur (@thm:lotus). $g$'nin desteğin dışında sonlu bir değeri yoksa toplam, destek üzerinden alınır. $X$ değişkeni 1 olasılıkla desteğinin içindedir, bu yüzden bu hiçbir beklenen değeri değiştirmez.

## Kelimeler

Uzunluğu $n$ olan bir kelime, harflerden oluşan bir $x_1 x_2 \ldots x_n$ listesidir. Onun için $x^n$, $x_i x_{i+1} \ldots x_j$ parçası için de $x_i^j$ yazarız. Aynı şekilde $X^n$, $X_1 X_2 \ldots X_n$ rastgele kelimesidir ve değerleri $\mathcal{X}^n$ alfabesinde olan bir değişkendir. $x^0$ kelimesi boştur. $x^{i-1}$ ifadesini “$i$ yerinin geçmişi” diye okuyun.

$p(x^n) > 0$ ise kelimenin her parçasının da olasılığı pozitiftir ve koşullu dağılımın tanımı adım adım şunu verir:
$$ p(x^n) = p(x_1) \, p(x_2 \mid x_1) \, p(x_3 \mid x_1 x_2) \cdots p(x_n \mid x^{n-1}) = \prod_{i=1}^{n} p(x_i \mid x^{i-1}) . $$ {#eq:entr-word}
$i = 1$ için çarpan $p(x_1)$ olur, çünkü boş geçmiş hiçbir şey söylemez. $X_i$'ler $X$'in bağımsız kopyalarıysa $p(x^n) = p(x_1) p(x_2) \cdots p(x_n)$ olur.

::: example ex:entr-word (Bir kelimenin olasılığı)
Harfler bağımsız olsun ve $p(a) = \frac23$ ile $p(b) = \frac13$ olsun. $aab$ kelimesinin olasılığı $\frac23 \cdot \frac23 \cdot \frac13 = \frac4{27}$ olur; $aba$ ve $baa$ kelimelerininki de aynıdır. Aynı uzunluktaki kelimeler arasında, bir kelimenin olasılığı yalnızca içindeki $b$ harflerinin sayısına bağlıdır.
:::

::: check chk:entr-variables
1. @ex:entr-table içinde, $X = a$ verildiğinde $Y$'nin koşullu dağılımını hesaplayın.
2. $\mathcal{X}$ alfabesinin tek bir harfi olsun. $\mathcal{X}$ üzerindeki dağılımlar nelerdir? Böyle bir değişken, diğer her değişkenden bağımsız mıdır?
3. @eq:entr-word için $p(x^n) > 0$ koşulu neden gereklidir?
:::
