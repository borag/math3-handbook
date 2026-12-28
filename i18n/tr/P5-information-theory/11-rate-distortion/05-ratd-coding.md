---
title: Teorem
source: content/P5-information-theory/11-rate-distortion/05-ratd-coding.md
source_hash: "c3ced809"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karşıt bir sınır verir. Şimdi kodların ona ulaştığını gösteriyoruz. Bölüm 9'daki gibi kod rastgele bir tablodur, ama satırları kod kelimeleri değil cevaplardır. Kodlayıcı, kaynak kelimesine uyan bir satır arar ve onun numarasını gönderir. @fig:ratd-codebook bu aramayı gösteriyor.

::: figure fig:ratd-codebook {fig=p5-ratd-codebook width=1.0}
12 hilesiz bitlik 16 kelimeden oluşan rastgele bir tabloda bir arama. Boyalı bir hücre 1'dir. Kodlayıcı, üstteki kaynak kelimesini satırlarla karşılaştırır ve en yakın olanın numarasını gönderir. Sağdaki sayılar yanlış bitleri sayar.
:::

## Birbirine uyan çiftler

“Uymak” ne demektir? Kelime çifti, en iyi test kanalından gelen bir çift gibi görünmelidir. @def:ccth-jointly-typical tanımındaki ortak tipik kelimeleri kullanır ve bozulma üzerine bir koşul ekleriz.

::: definition def:ratd-typical-pair (Bozulma tipik çift) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $W$ bir test kanalı ve $(X, \hat X)$, dağılımı $p(x) W(\hat x \mid x)$ olan çift olsun. $\varepsilon > 0$ ve $\eta > 0$ olsun. $x^n$ ve $\hat x^n$ kelimeleri bu dağılım için $\varepsilon$ sayısıyla ortak tipikse ve aşağıdaki koşul geçerliyse bu iki kelimeye bir **bozulma tipik çift** (distortion typical pair) denir:
$$ d(x^n, \hat x^n) \le \mathbb{E} \, d(X, \hat X) + \eta . $$ {#eq:ratd-typical-pair}
Bu çiftlerin kümesi için $T^n$ yazarız.
:::

::: lemma lem:ratd-typical-pair (Gerçek çiftler uyar) {lean="none: not in Mathlib"}
$(X^n, \hat X^n)$, dağılımı $p(x) W(\hat x \mid x)$ olan $n$ bağımsız çift olsun. O zaman $(X^n, \hat X^n) \notin T^n$ olması olasılığı en çok şudur:
$$ \beta_n = \frac{V_X + V_{\hat X} + V_{X \hat X}}{n \varepsilon^2} + \frac{\operatorname{Var} d(X, \hat X)}{n \eta^2} , $$ {#eq:ratd-beta}
burada $V$ sayıları üç dağılımın varentropileridir.
:::

::: proof
Birinci terim @thm:ccth-joint-aep, madde 1 sonucudur. $d(X^n, \hat X^n)$ sayısı, dağılımları $d(X, \hat X)$'inki olan $n$ bağımsız değişkenin ortalamasıdır. @thm:chebyshev-inequality gereğince bu sayının kendi ortalamasını $\eta$'dan fazla aşması olasılığı en çok $\frac{\operatorname{Var} d(X, \hat X)}{n \eta^2}$'dir. İki olasılığı toplarız.
:::

Gerçek bir çift neredeyse her zaman uyar. Ama tablonun satırları $x^n$'den üretilmez. Ona bakılmadan çekilirler ve böyle bir satır yalnızca yaklaşık $2^{-n I}$ olasılıkla uyar. Demek ki bir tanesinin uyması için yaklaşık $2^{nI}$ satır gerekir. Sonraki eşitsizlik bunu kesinleştirir.

::: lemma lem:ratd-many-trials (Çok sayıda deneme) {lean="none: a new tie, see the exercises"}
$0 \le a \le 1$, $0 \le b \le 1$ ve $M \ge 1$ bir tam sayı olsun. O zaman
$$ (1 - ab)^M \le 1 - a + e^{-bM} . $$ {#eq:ratd-many-trials}
:::

::: proof
Sabit bir $b$ için $a \mapsto (1 - ab)^M$ fonksiyonu $[0, 1]$ üzerinde dışbükeydir. Demek ki uç noktalarından geçen doğrunun altında kalır:
$$ (1 - ab)^M \le (1 - a) \cdot 1 + a (1 - b)^M \le 1 - a + (1 - b)^M . $$
Ayrıca $1 - b \le e^{-b}$, $(1 - b)^M \le e^{-bM}$ verir.
:::

$ab$'yi bir satırın uyması olasılığı olarak okuyun. $a = 1$ ise $M$ satırın hiçbirinin uymaması olasılığı en çok $e^{-bM}$'dir ve bu, $M$, $\frac1b$'den çok daha büyük olur olmaz çok küçüktür. $a$ çarpanı, kaynak kelimesinin kendisinin ne kadar iyi olduğunu ölçer.

## İspat

::: theorem thm:ratd-coding (Oran-bozulma teoremi) {lean="none: not in Mathlib"}
Kaynak harfleri bağımsız ve $\mathcal{X}$ üzerindeki dağılımları $p$ olsun, $d$ de bir bozulma fonksiyonu olsun. Her $D \ge D_{\min}$, her $\delta > 0$ ve her $R > R(D)$ için öyle bir $n_0$ sayısı vardır ki her $n \ge n_0$ için bir $(n, M)$ kodunda $M \le 2^{nR}$ ve ortalama bozulma en çok $D + \delta$'dır.
:::

Planın dört adımı vardır.

1. $D$ için en iyi bir $W$ test kanalı alın. Satırları, çıktısının $r$ dağılımından çekin.
2. Bir satırın $x^n$'ye uyması olasılığı, $W$'nin çıktısının uyması olasılığının en az $2^{-n (I + 3 \varepsilon)}$ katıdır.
3. $2^{nR}$ satır ve $R > I$ ile, @lem:ratd-many-trials gereğince neredeyse her zaman bir satır uyar.
4. Hiçbir satır uymazsa hasar en çok $d$'nin en büyük değeridir. Bu o kadar seyrek olur ki maliyeti $\frac\delta2$'den azdır.

::: proof
*Tablo.* $W$, $D$ için en iyi bir test kanalı, $I = I(p, W) = R(D)$ ve $r$, çıktısının dağılımı olsun. $I + 3 \varepsilon < R$ olan bir $\varepsilon > 0$ seçin ve $\eta = \frac\delta2$ koyun. $M$, $M \le 2^{nR}$ olan en büyük tam sayı olsun, demek ki $M \ge \frac12 \cdot 2^{nR}$'dir. $nM$ harfin hepsi bağımsız ve dağılımları $r$ olmak üzere, $n$ uzunluğunda $M$ kelimelik bir tablo çekin. Kodlayıcı, $(x^n, \hat x^n) \in T^n$ olan ilk $\hat x^n$ satırının numarasını gönderir. Böyle bir satır yoksa 1 numarasını gönderir.

*Bir satır.* $p(x^n) > 0$ olan bir $x^n$ kelimesini sabitleyin. $a(x^n)$, $W(\hat x^n \mid x^n)$'nin $(x^n, \hat x^n) \in T^n$ olan bütün $\hat x^n$ üzerinden toplamı olsun. Bu, $x^n$ girdisi için $W$'nin çıktısının uyması olasılığıdır. $T^n$'deki bir çift için @eq:ccth-pointwise sınırı şunu söyler:
$$ p(x^n) \, r(\hat x^n) \ge 2^{-n (I + 3 \varepsilon)} \, p(x^n) \, W(\hat x^n \mid x^n) . $$
$p(x^n)$'ye böler ve uyan $\hat x^n$ kelimeleri üzerinden toplarız. Demek ki tablonun bir satırı en az $a(x^n) \, b$ olasılıkla uyar; burada $b = 2^{-n (I + 3 \varepsilon)}$'dur.

*Bütün satırlar.* Satırlar bağımsızdır. @lem:ratd-many-trials gereğince hiçbirinin uymaması olasılığı en çok şudur:
$$ \big( 1 - a(x^n) \, b \big)^M \le 1 - a(x^n) + e^{-bM} . $$
Şimdi kaynak kelimesi üzerinden ortalama alın. $a(X^n)$'nin ortalaması gerçek bir çiftin uyması olasılığıdır, bu yüzden @lem:ratd-typical-pair gereğince $1 - \mathbb{E} \, a(X^n) \le \beta_n$'dir. Tablo ve kaynak kelimesi üzerinden, hiçbir satırın uymaması olasılığı en çok şudur:
$$ F_n = \beta_n + \exp \big( {-\tfrac12} \cdot 2^{n (R - I - 3 \varepsilon)} \big) , $$ {#eq:ratd-failure}
ve $F_n \to 0$'dır.

*Bozulma.* Bir satır uyarsa bozulma en çok $D + \frac\delta2$'dir. Aksi durumda en çok $d_{\max}$'tır; bu, $d$'nin en büyük değeridir. Demek ki tablo ve kaynak kelimesi üzerinden ortalama en çok $D + \frac\delta2 + d_{\max} F_n$'dir. Bütün büyük $n$'ler için bu en çok $D + \delta$'dır. Sonlu sayıda tablo vardır ve ortalama, bunlar üzerinden bir ortalamadır. Demek ki en az bir tablonun kaynak kelimesi üzerinden ortalama bozulması en çok $D + \delta$'dır.
:::

İspatın parçaları @thm:ccth-coding ispatınınkilerle aynıdır, ama tehlike başkadır. Orada uyan yanlış bir satır zarar verir, bu yüzden tablo küçük olmalıdır. Burada uyan hiçbir satırı olmayan bir tablo zarar verir, bu yüzden tablo büyük olmalıdır. Sınır iki durumda da $2^{nI}$'dır.

::: corollary cor:ratd-achievable (Fazladan terim olmadan) {lean="none: not in Mathlib"}
$D > D_{\min}$ ve $R > R(D)$ olsun. Bütün büyük $n$'ler için, $M \le 2^{nR}$ olan ve ortalama bozulması en çok $D$ olan bir $(n, M)$ kodu vardır.
:::

::: proof
$R(\cdot)$ fonksiyonu $D$'de süreklidir (@thm:ratd-function). Demek ki $D - \delta \ge D_{\min}$ ve $R(D - \delta) < R$ olan bir $\delta > 0$ vardır. @thm:ratd-coding teoremini $D - \delta$ ve $\delta$ için kullanın.
:::

@thm:ratd-converse ile birlikte bu, $R(D)$'ye anlamını verir. $D > D_{\min}$ için $R(D)$, ortalama bozulması en çok $D$ olan bütün kodların oranlarının infimumudur.

$D = D_{\min}$'de fazladan $\delta$ gerekebilir. $p = 0.1$ olan para ve hataların payı için $R(0) = h(0.1) = 0.469$'dur. Ortalama bozulması tam 0 olan bir kod $2^n$ kelimenin hepsini geri vermelidir, bu yüzden oranı 1'dir. Hatalarının payı çok küçük olan bir kodun oranı, Bölüm 4'teki gibi, 0.469'a yakın olabilir.

## Kelimeler ne kadar uzun olmalıdır?

Açılıştaki tablo bunu, hilesiz para ve her bit için yarım bit durumunda cevaplar. Hataların ortalama payı $n = 1000$ için 0.1117'dir ve her uzunluk için geçerli olan sınır 0.1100'dür. Demek ki bu uzunluktaki rastgele bir tablo $\%1.5$ kaybeder. $n = 10$ için pay 0.1845'tir ve kayıp büyüktür.

İspatın kendisi daha zayıf sayılar verir. $D = 0.11$ olsun, demek ki $R(D) = 0.5001$'dir; $n = 1000$, $\delta = 0.04$ ve $\varepsilon = 0.06$ alın. Burada $V_X = V_{\hat X} = 0$, $V_{X \hat X} = 0.891$ ve $\operatorname{Var} d = 0.0979$'dur, bu yüzden $\beta_n = 0.247 + 0.245 = 0.492$'dir. $R = 0.7$ için $F_n$'nin ikinci terimi $10^{-1000}$'in altındadır. Ortalama bozulma için sınır $0.11 + 0.02 + 0.49$'dur ve bu, körlemesine bir tahminden daha kötüdür. İspat iyi sayılar için değil, limit için yapılmıştır. Kesin @eq:ratd-random-table toplamı daha iyidir, çünkü kaynağın özel biçimini kullanır.

::: check chk:ratd-coding
1. @thm:ratd-coding ispatı $R > R(D)$ eşitsizliğini nerede kullanır?
2. $a = \frac12$, $b = \frac12$ ve $M = 2$ için @eq:ratd-many-trials eşitsizliğinin iki tarafını hesaplayın.
3. İspattaki kodlayıcı, uyan ilk satırı gönderir. Bunun yerine bozulması en küçük olan bir satırı gönderirse ispatta ne değişir?
4. Satırları neden genel olarak kaynağın $p$ dağılımından çekemeyiz?
:::
