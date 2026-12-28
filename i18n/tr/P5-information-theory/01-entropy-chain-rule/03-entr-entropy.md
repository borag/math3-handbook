---
title: Entropi
source: content/P5-information-theory/01-entropy-chain-rule/03-entr-entropy.md
source_hash: "2a082a42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $x$ harfi göründüğünde ne kadar şaşırırsınız? Kesin olan bir harf hiç şaşırtmaz. Olasılığı $\frac12$ olan bir harf, bir madenî paranın bir kez atılması kadar şaşırtır; olasılığı $\frac1{64}$ olan bir harf ise hepsi tahmininize uyan altı atış kadar şaşırtır. $\log(1/p(x))$ sayısı bunu her olasılık için söyler. Entropi bu sayının beklenen değeridir.

::: definition def:entr-entropy (Entropi) {lean="none: Mathlib has the summand as Real.negMulLog, with the natural logarithm, and no name for the sum"}
$X$, değerleri sonlu veya sayılabilir bir alfabede olan ve dağılımı $p$ olan bir rastgele değişken olsun. $X$'in ya da $p$'nin **Shannon entropisi** (Shannon entropy) şudur:
$$ H(X) = H(p) = \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} . $$
:::

$p(x) \le 1$ olduğundan her terim en az 0'dır. Bu yüzden toplamın, her sıralamada, $[0, \infty]$ içinde bir değeri vardır. Sonlu bir alfabe için bu değer sonludur. Desteğin dışındaki harfler hiçbir şey eklemez ve bunu $0 \log 0 = 0$ kuralı olarak yazarız. Kural $t \log(1/t)$ fonksiyonuna uyar. $s > 0$ için $\ln s \le s - 1 < s$ olduğundan (@prop:log-rules), $0 < t \le 1$ için, $s = 1/\sqrt t$ alarak şunu elde ederiz:
$$ 0 \le t \ln \frac1t = 2 t \ln \frac1{\sqrt t} \le 2 \sqrt t . $$ {#eq:entr-small}
Demek ki $t \to 0$ iken $t \log(1/t)$ 0'a yakınsar ve bu fonksiyon, 0'daki değeri 0 alınınca, $[0, 1]$ üzerinde sürekli bir fonksiyondur.

Entropi bir beklenen değerdir: $H(X) = \mathbb{E}\big[\log(1/p(X))\big]$; burada $p(X)$, görünen harfin olasılığıdır. Entropi yalnızca olasılıklara bağlıdır. Harflere yeni adlar verirseniz entropi aynı kalır.

Birim, **bilgi biti** (bit of information) adını alır: hilesiz bir madenî paranın bir kez atılmasının entropisi $\frac12 \log 2 + \frac12 \log 2 = 1$ olur. Bir bilgisayardaki 0 veya 1 harfine de bit denir. Onun entropisi yalnızca her iki değer de eşit olasılıklı olduğunda bir bittir. Başka bir tabanla yalnızca birim değişir, çünkü $\log t = \log e \cdot \ln t$.

@fig:entr-surprise toplamın terimlerini gösterir.

::: figure fig:entr-surprise {fig=p5-entr-surprise width=0.9}
Olasılığı $p$ olan bir harfin şaşkınlığı $\log(1/p)$. Bir harf, entropiye kendi dikdörtgeninin alanını ekler. $p = \frac18$ için alan $\frac38$, $p = \frac12$ için $\frac12$, $p = 0.9$ için ise yalnızca 0.137'dir.
:::

Programda tanım tek bir döngüdür.

```go file=examples/P5/entropy/entropy.go region=entropy
// H is the entropy of the law p in bits. A letter with chance 0 adds nothing.
func H(p []float64) float64 {
    sum := 0.0
    for _, px := range p {
        if px > 0 {
            sum += px * math.Log2(1/px)
        }
    }
    return sum
}
```

## Örnekler

Olasılıkları $p$ ve $1 - p$ olan iki harf için entropi, $p$ sayısının bir fonksiyonudur. Bu, ikili entropi fonksiyonudur:
$$ h(p) = p \log \frac1p + (1 - p) \log \frac1{1 - p} , \qquad 0 \le p \le 1 . $$
O hâlde $h(0) = h(1) = 0$ ve $h(\frac12) = 1$, ayrıca $h(1 - p) = h(p)$ olur. @fig:entr-binary grafiği gösterir. On atışta bir kez tura gösteren bir madenî paranın entropisi $h(0.1) = 0.469$'dur. 0 yakınında grafik diktir. 0.01 olasılıkla bozulan bir lambanın entropisi 0.081'dir, yani olasılığın kendisinin sekiz katıdır.

::: figure fig:entr-binary {fig=p5-entr-binary width=0.8}
İkili entropi fonksiyonu. İşaretli değerler $h(0.1) = 0.469$, $h(0.2) = 0.722$ ve $h(0.5) = 1$'dir. Grafik $\frac12$ etrafında simetriktir ve iki uçtaki teğetleri düşeydir.
:::

::: example ex:entr-dice (İki zar)
Hilesiz iki zar atın ve toplam $S$ olsun. $S$, 2 ile 12 arasındaki değerleri $\frac1{36}, \frac2{36}, \ldots, \frac6{36}, \ldots, \frac1{36}$ olasılıklarıyla alır. Entropi $H(S) = 3.274$ bittir. On bir toplam eşit olasılıklı olsaydı entropi $\log 11 = 3.459$ bit olurdu. İki zarın kendisi 36 ikili üzerinde düzgün bir değişkendir ve entropisi $\log 36 = 5.170$'tir. Toplam, hangi zarın ne gösterdiğini unutur ve bunun bedeli 1.896 bittir.
:::

::: example ex:entr-first-success (İlk tura)
Hilesiz bir madenî parayı ilk turaya kadar atın ve atış sayısı $T$ olsun. O zaman $k = 1, 2, \ldots$ için $\mathbb{P}(T = k) = 2^{-k}$ olur; bu, @def:geometric içindeki geometrik dağılımın parametresi $\frac12$ olan hâlidir. Dolayısıyla
$$ H(T) = \sum_{k=1}^{\infty} 2^{-k} \log 2^k = \sum_{k=1}^{\infty} k \, 2^{-k} = \mathbb{E}[T] = 2 . $$
Alfabe sonsuzdur ve entropi 2 bittir. $T$'nin değerini “1 mi?”, “2 mi?” gibi sorularla öğrenebilirsiniz. Bunun için $T$ soru gerekir, yani ortalama 2 soru.
:::

::: example ex:entr-copies (Bağımsız kopyalar)
$H(X)$ sonlu olsun ve $X_1, \ldots, X_n$, $X$'in bağımsız kopyaları olsun. O zaman $p(X^n) = p(X_1) \cdots p(X_n)$ olur, bu yüzden $\log(1/p(X^n))$, $\log(1/p(X_i))$ sayılarının toplamıdır. Doğrusallıkla (@thm:linearity-expectation) beklenen değeri alın: $H(X^n) = n H(X)$. Olasılığı 0.1 olan madenî paranın 1000 atışından oluşan bir kelimenin entropisi 469 bittir.
:::

## Gibbs eşitsizliği

Harflerin olasılıklarının $q(x)$ olduğunu düşünüyorsunuz, ama gerçek olasılıklar $p(x)$. O zaman $x$ karşısındaki şaşkınlığınız $\log(1/q(x))$, bunun beklenen değeri de $\sum p(x) \log(1/q(x))$ olur. Yanlış bir inanç, ortalama şaşkınlığı büyütür. Bu kitabın birçok eşitsizliği bu olguya dayanır.

::: lemma lem:entr-gibbs (Gibbs eşitsizliği) {lean="none: planned, from Real.log_le_sub_one_of_pos"}
$p$, sonlu veya sayılabilir bir $\mathcal{X}$ alfabesi üzerinde bir dağılım olsun ve $q : \mathcal{X} \to [0, \infty)$, $\sum_x q(x) \le 1$ koşulunu sağlayan bir fonksiyon olsun. O zaman
$$ \sum_{x} p(x) \log \frac1{p(x)} \le \sum_{x} p(x) \log \frac1{q(x)} , $$
burada her iki toplam da $p$'nin desteği üzerinden alınır ve $q(x) = 0$ olan bir terim $\infty$'dur. Sol taraf sonluysa, eşitlik ancak ve ancak $\mathcal{X}$ içindeki her $x$ için $q(x) = p(x)$ ise geçerlidir.
:::

Bu eşitsizliğe **Gibbs eşitsizliği** (Gibbs' inequality) denir. $q(x) \le 1$ olduğundan iki taraftaki bütün terimler en az 0'dır, bu yüzden her iki toplamın da bir anlamı vardır. İspat, @prop:log-rules içindeki madde 4'ü kullanır: $t > 0$ için $\ln t \le t - 1$ olur ve eşitlik yalnızca $t = 1$'de geçerlidir.

::: proof
$S$, $p$'nin desteği olsun. En az bir $x \in S$ için $q(x) = 0$ ise sağ taraf $\infty$'dur ve eşitsizlik geçerlidir. Bu durumda $q \ne p$ olur ve sol taraf sonlu olduğunda eşitlik yoktur.

Şimdi her $x \in S$ için $q(x) > 0$ olsun. $\ln t \le t - 1$ eşitsizliğinde $t = q(x)/p(x)$ alın ve $p(x) \log e$ ile çarpın. Bu, $p(x) \log \frac{q(x)}{p(x)} \le (\log e)\big(q(x) - p(x)\big)$ verir, yani
$$ p(x) \log \frac1{p(x)} + (\log e) \, p(x) \le p(x) \log \frac1{q(x)} + (\log e) \, q(x) . $$ {#eq:entr-gibbs-term}
Eşitlik yalnızca $q(x) = p(x)$ ise geçerlidir. Dört terimin hepsi en az 0'dır, bu yüzden $S$ sonsuz olduğunda da $S$ üzerinden toplayabiliriz. $A$ ve $B$ lemmanın sol ve sağ tarafı olsun, $q(S)$ de $q$'nun $S$ üzerindeki toplamı olsun. O zaman
$$ A + \log e \le B + (\log e) \, q(S) \le B + \log e . $$
Sonlu $\log e$ sayısını çıkarın: $A \le B$. Bu, $A = \infty$ için de geçerlidir ve o zaman $B = \infty$ olur.

$A$ sonlu ve $A = B$ olsun. O zaman yukarıdaki bütün toplamlar sonludur ve her iki eşitsizlik de birer eşitliktir. @eq:entr-gibbs-term eşitsizliğinin iki tarafının farkları en az 0'dır ve toplamları 0'dır, bu yüzden her biri 0'dır ve $S$ üzerinde $q(x) = p(x)$ olur. Dolayısıyla $q(S) = 1$. $q$'nun toplamı en çok 1 olduğundan, $q$ fonksiyonu $S$'nin dışında 0'dır; orada $p$ de 0'dır. Demek ki $q = p$. Tersine, $q = p$ için iki taraf aynı toplamdır.
:::

Lemma, $q$'nun toplamının 1'in altında olmasına izin verir. Bu hemen işe yarar.

::: example ex:entr-no-fewer (Hiçbir yöntem daha az soru sormaz)
Bir evet-hayır soruları yöntemi, kazanan $X$'i bulur ve kazanan $x$ ise $d(x)$ soru sorar. $\mathbb{E}[d(X)] \ge H(X)$ olduğunu iddia ediyoruz.

Bir yöntemin sonraki sorusu yalnızca o ana kadarki cevaplara bağlıdır, durma kararı da öyledir. Cevapları arkadaşınızın yerine hilesiz bir madenî para versin. İlk $d(x)$ atış, $q(x) = 2^{-d(x)}$ olasılıkla $x$ atı için doğru olan $d(x)$ cevaptır. İki at için bu olaylar birbirini dışlar: aynı cevaplar aynı sorulara götürür ve yöntem sonunda bir atın adını söyler. (Atışlar hiçbir ata uymayabilir de.) Dolayısıyla $\sum_x q(x) \le 1$ olur ve Gibbs eşitsizliği şunu verir:
$$ H(X) \le \sum_x p(x) \log \frac1{q(x)} = \sum_x p(x) \, d(x) = \mathbb{E}[d(X)] . $$
Eşitlik ancak ve ancak $p(x) > 0$ olan her at için $d(x) = \log(1/p(x))$ ise geçerlidir. @sec:entr-opening kısmındaki yarış için sınır 2'dir ve B yöntemi ona ulaşır.
:::

## En büyük ve en küçük entropi

::: theorem thm:entr-bounds (Entropinin sınırları) {lean="none: planned; for two letters Mathlib has it as Real.binEntropy_le_log_two"}
$X$'in değerleri sonlu bir $\mathcal{X}$ alfabesinde olsun. O zaman
$$ 0 \le H(X) \le \log |\mathcal{X}| . $$
Sol taraf ancak ve ancak bir harfin olasılığı 1 ise bir eşitliktir. Sağ taraf ancak ve ancak $X$'in dağılımı düzgün ise bir eşitliktir.
:::

::: proof
$p(x) > 0$ olan her $p(x) \log(1/p(x))$ terimi en az 0'dır ve yalnızca $p(x) = 1$ için 0'dır. Dolayısıyla $H(X) \ge 0$. $H(X) = 0$ ise desteğin her harfinin olasılığı 1'dir, bu yüzden böyle tek bir harf vardır. Karşıtı $1 \cdot \log 1 = 0$ eşitliğidir.

Üst sınır için @lem:entr-gibbs içinde $q(x) = 1/|\mathcal{X}|$ alın:
$$ H(X) \le \sum_x p(x) \log |\mathcal{X}| = \log |\mathcal{X}| . $$
Sol taraf sonludur, bu yüzden eşitlik ancak ve ancak $p = q$ ise geçerlidir.
:::

Alt sınır ve onun eşitlik durumu, aynı ispatla, sayılabilir alfabeler için de geçerlidir. Sonsuz alfabeler için bir üst sınır yoktur.

@fig:entr-simplex üç harfli dağılımları gösterir. Bir $(p_1, p_2, p_3)$ dağılımı bir üçgenin bir noktasıdır ve köşelerde üç kesin dağılım bulunur. Entropi köşelerde 0'dır ve merkezde $\log 3 = 1.585$ değerine kadar büyür. Bir kenar üzerinde bir harfin olasılığı 0'dır ve entropi, diğer iki harfin ikili entropisidir.

::: figure fig:entr-simplex {fig=p5-entr-simplex width=0.75}
Üç harfli dağılımlar üzerinde entropinin düzey eğrileri. Düzeyler 0.5, 0.8, 1, 1.2, 1.4 ve 1.5 bittir. 1 düzeyi her kenara o kenarın ortasında değer. Merkezdeki nokta, $\log 3 = 1.585$ bitlik düzgün dağılımdır.
:::

::: example ex:entr-infinite (Entropisi sonsuz olan bir dağılım)
$k = 2, 3, \ldots$ için $p(k) = \dfrac{c}{k (\log k)^2}$ olsun. $\frac1{k (\log k)^2}$ terimleri azalır, bu yüzden @prop:ser-condensation gereğince toplamları şu toplamla birlikte yakınsar:
$$ \sum_{j \ge 1} 2^j \cdot \frac1{2^j j^2} = \sum_{j \ge 1} \frac1{j^2} . $$
Demek ki $p$'yi bir dağılım yapan bir $c > 0$ sayısı vardır. Şimdi $\log \frac1{p(k)} = \log k + 2 \log \log k + \log \frac1c$ olur ve $k \ge 2$ için $\log \log k \ge 0$'dır. Buradan
$$ H(p) \ge \sum_{k \ge 2} \frac{c}{k \log k} + \log \frac1c , $$
elde edilir ve seri ıraksar, çünkü yoğunlaştırılmış biçimi $\sum c/j$'dir. Dolayısıyla $H(p) = \infty$.
:::

::: check chk:entr-entropy
1. $(\frac12, \frac14, \frac18, \frac18)$ dağılımının entropisini makine kullanmadan hesaplayın.
2. @lem:entr-gibbs içinde $p$, dört harften ikisi üzerinde düzgün, $q$ ise dördünün hepsi üzerinde düzgün olsun. İki taraf nedir?
3. Bir değişkenin 100 değeri vardır ve entropisi 0'dır. Onun hakkında ne biliyorsunuz?
4. İki değerli bir değişkenin entropisi, bin değerli bir değişkenin entropisinden büyük olabilir mi?
:::
