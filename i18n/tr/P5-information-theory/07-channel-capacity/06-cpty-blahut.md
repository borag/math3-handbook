---
title: Bir algoritma
source: content/P5-information-theory/07-channel-capacity/06-cpty-blahut.md
source_hash: "bff70143"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

50 girdili bir kanalın mümkün destekleri, tahmin yürütülemeyecek kadar çoktur. Test daha iyi bir yol önerir. Her harfi kullanan bir dağılımla başlayın. Her satırın çıktı dağılımından ıraksamasını hesaplayın. Iraksaması büyük olan bir harf gereğinden az kullanılıyordur, bu yüzden ona daha çok ağırlık verin ve tekrarlayın. Bu kısımdaki kural, her ağırlığı, 2'nin üssü o harfin ıraksaması olan kuvvetiyle çarpar.

Kullanacağımız **Blahut-Arimoto algoritması** (Blahut-Arimoto algorithm), $\mathcal{X}$ üzerindeki $p_0$ düzgün dağılımıyla başlar. $t \ge 0$ için $q_t = p_t W$ ve
$$ p_{t+1}(x) = \frac{p_t(x) \, 2^{D(W_x \,\Vert\, q_t)}}{Z_t} , \qquad Z_t = \sum_{x} p_t(x) \, 2^{D(W_x \,\Vert\, q_t)} . $$ {#eq:cpty-step}

Bütün ağırlıklar pozitif kalır. Her $x$ için $p_t(x) > 0$ ise $W(y \mid x) > 0$ olduğunda $q_t(y) \ge p_t(x) W(y \mid x) > 0$'dır. Demek ki bütün ıraksamalar sonludur, $Z_t$ sonlu pozitif bir sayıdır ve $p_{t+1}(x) > 0$'dır. Kullanılmaması gereken bir harf 0'a yakınsayan bir ağırlık alır, ama hiçbir zaman 0 ağırlığını almaz.

::: theorem thm:cpty-blahut-arimoto (Algoritma yakınsar) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanal olsun ve $p_t$ ile $Z_t$, @eq:cpty-step içindeki gibi olsun.

1. Her $t \ge 0$ için $I(p_t, W) \le \log Z_t \le I(p_{t+1}, W) \le C$.
2. Her $t \ge 1$ için $C - I(p_t, W) \le \dfrac{\log |\mathcal{X}|}{t}$.
3. $p_t$ dağılımları en iyi bir girdi dağılımına yakınsar.
4. Her $t$ için $C \le \max_x D(W_x \,\Vert\, q_t)$'dir ve bu üst sınır $C$'ye yakınsar.
:::

İspatın dört parçası vardır. Jensen eşitsizliği ve veri işleme, madde 1'deki zinciri verir. Sonra en iyi bir dağılımdan $D(p^* \,\Vert\, p_t)$ uzaklığını ölçer ve her adımın onu en az $C - \log Z_t$ kadar küçülttüğünü gösteririz. Bütün bu kazançların toplamı en çok başlangıçtaki uzaklıktır ve bu, madde 2'yi verir. Uzaklık hiçbir zaman büyümediği için, en iyi bir dağılıma yakınsayan bir alt dizi bütün diziyi kendisiyle birlikte çeker.

::: proof
*Madde 1.* $u \mapsto 2^u$ fonksiyonu dışbükeydir. @thm:jensen gereğince $2^{D(W_x \Vert q_t)}$'nin $p_t$ altındaki ortalaması, en az 2'nin üssü ıraksamaların ortalaması olan kuvveti kadardır ve @eq:cpty-mean gereğince ıraksamaların ortalaması $I(p_t, W)$'dir. Demek ki $Z_t \ge 2^{I(p_t, W)}$'dir.

İkinci eşitsizlik için @eq:cpty-step içinde logaritma alın:
$$ \log \frac{p_{t+1}(x)}{p_t(x)} = D(W_x \,\Vert\, q_t) - \log Z_t \qquad \text{şunların her biri için: } x . $$ {#eq:cpty-log-step}
$p_{t+1}$ altındaki ortalamayı alın. Sol taraf $D(p_{t+1} \,\Vert\, p_t)$ olur. $p = p_{t+1}$ ve $r = q_t$ ile @lem:cpty-compensation gereğince sağ taraf $I(p_{t+1}, W) + D(q_{t+1} \,\Vert\, q_t) - \log Z_t$ olur. Demek ki
$$ I(p_{t+1}, W) - \log Z_t = D(p_{t+1} \,\Vert\, p_t) - D(q_{t+1} \,\Vert\, q_t) . $$
İki çıktı dağılımı, $p_{t+1}$ ve $p_t$'den aynı kanalla elde edilir. @thm:mutu-divergence-processing gereğince sağ taraf en az 0'dır. Madde 1'in son eşitsizliği $C$'nin tanımıdır.

*Bir adımın kazancı.* $p^*$ herhangi bir en iyi dağılım olsun. Çıktı dağılımı $q^*$'dır (@cor:cpty-minimax). @eq:cpty-log-step eşitliğinin $p^*$ altındaki ortalamasını alın. $p_t$ ve $p_{t+1}$'in bütün ağırlıkları pozitiftir, bu yüzden $D(p^* \,\Vert\, p_t)$ ve $D(p^* \,\Vert\, p_{t+1})$ sonludur ve sol taraf bunların farkıdır. Sağ taraf, $p = p^*$ ve $r = q_t$ ile @lem:cpty-compensation sonucundan çıkar:
$$ D(p^* \,\Vert\, p_t) - D(p^* \,\Vert\, p_{t+1}) = C + D(q^* \,\Vert\, q_t) - \log Z_t \ge C - \log Z_t \ge 0 . $$ {#eq:cpty-gain}

*Madde 2.* $t \ge 1$ olsun ve @eq:cpty-gain eşitsizliğini $s = 0, 1, \ldots, t - 1$ adımları üzerinden toplayın:
$$ \sum_{s=0}^{t-1} (C - \log Z_s) \le D(p^* \,\Vert\, p_0) - D(p^* \,\Vert\, p_t) \le D(p^* \,\Vert\, p_0) = \log |\mathcal{X}| - H(p^*) \le \log |\mathcal{X}| . $$
Madde 1 gereğince $\log Z_s$ sayıları azalmaz. Demek ki toplamın son terimi en küçüğüdür ve $t (C - \log Z_{t-1}) \le \log |\mathcal{X}|$ olur. Yine madde 1 gereğince $I(p_t, W) \ge \log Z_{t-1}$'dir. Bu, madde 2'yi ispatlar.

*Madde 3.* $\mathcal{X}$ üzerindeki dağılımlar kapalı ve sınırlı bir küme oluşturur. @prop:cpt-rm-sequential gereğince bir $p_{t_k}$ alt dizisi bir $p'$ dağılımına yakınsar. Madde 2 ve @prop:mutu-continuous gereğince $I(p', W) = \lim I(p_{t_k}, W) = C$'dir. Demek ki $p'$ en iyi bir dağılımdır ve @eq:cpty-gain eşitsizliğini $p^* = p'$ ile kullanabiliriz. Bu, $D(p' \,\Vert\, p_t)$ sayılarının $t$ ile artmadığını söyler. Alt dizi boyunca
$$ D(p' \,\Vert\, p_{t_k}) = \sum_{x : p'(x) > 0} p'(x) \log \frac{p'(x)}{p_{t_k}(x)} \to 0 . $$
Artmayan ve bir alt dizisinin limiti 0 olan bir dizinin limiti 0'dır. Demek ki bütün dizi boyunca $D(p' \,\Vert\, p_t) \to 0$ olur.

$p_t$'nin $p'$'ye yakınsamadığını varsayalım. O zaman yine @prop:cpt-rm-sequential gereğince bir alt dizi bir $p'' \ne p'$ dağılımına yakınsar. $p'(x) > 0$ olan bir $x$ için $p''(x) = 0$ ise bu alt dizi boyunca $D(p' \,\Vert\, p_t)$, $\infty$'a gider, çünkü öteki terimler alttan sınırlıdır. Bu yanlıştır. Demek ki ıraksama, alt dizi boyunca $D(p' \,\Vert\, p'')$'ye yakınsar ve bu sayı 0'dır. @thm:mutu-nonnegative gereğince $p'' = p'$'dür; bu bir çelişkidir.

*Madde 4.* Sınır, $r = q_t$ ile @eq:cpty-upper eşitsizliğidir. Madde 3 ve @cor:cpty-minimax gereğince $q_t \to p' W = q^*$ olur. @thm:cpty-kkt teoreminin ispatının gösterdiği gibi, bir $x$ için $W(y \mid x) > 0$ olan her $y$ için $q^*(y) > 0$'dır. Demek ki her $D(W_x \,\Vert\, q_t)$, yakınsayan terimlerin sonlu bir toplamıdır ve $D(W_x \,\Vert\, q^*)$'a yakınsar. Bu limitlerin en büyüğü $C$'dir.
:::

Madde 1 ve 4, ne zaman durulacağı için bir kural verir. Bütün $D(W_x \,\Vert\, q_t)$ değerlerini hesapladıktan sonra şunu biliriz:
$$ \log Z_t \le C \le \max_x D(W_x \,\Vert\, q_t) . $$ {#eq:cpty-stop}
İki sayının farkı, izin verdiğiniz hatadan küçük olduğunda durun. Teorem gereğince bu, sonlu sayıda adımdan sonra gerçekleşir. İki sınır için en iyi dağılımı bilmek gerekmez ve bunlar ağırlıkları pozitif olan her başlangıç için doğrudur.

::: example ex:cpty-blahut (Hatası $\frac12$ olan Z kanalı)
Burada cevabı biliyoruz: $C = \log \frac54 = 0.321928$'dir ve 1 girdisinin olasılığı 0.4'tür. Algoritma 0.5 olasılığıyla başlar.

| $t$ | $p_t(1)$ | $\log Z_t$ | $\max_x D(W_x \Vert q_t)$ |
| --- | --- | --- | --- |
| 0 | 0.50000 | 0.315006 | 0.415037 |
| 1 | 0.46410 | 0.319074 | 0.380917 |
| 5 | 0.41007 | 0.321857 | 0.331040 |
| 10 | 0.40096 | 0.321927 | 0.322798 |
| 20 | 0.40001 | 0.321928 | 0.321936 |

20 adımdan sonra iki sınırın farkı $10^{-5}$'ten küçüktür. Madde 2, bilgi için yalnızca $\log 2/20 = 0.05$ vaat eder. Burada algoritma teoremden çok daha hızlıdır.
:::

@fig:cpty-blahut sınırları iki kanal için gösteriyor. Alt sınır birkaç adımdan sonra iyidir, üst sınır ise daha çok zaman ister. Bir harfin ağırlığı bilgiden daha yavaş yakınsar, çünkü bilgi tepesinde yassıdır. Satırlar doğrusal bağımsızsa ve en iyi dağılım bütün harflere ağırlık veriyorsa hata, $c$ ve $\varrho < 1$ sabitleriyle, en çok $c \varrho^t$'dir (@exr:cpty-fixed-factor).

::: figure fig:cpty-blahut {fig=p5-cpty-blahut width=1.0 panels=2}
@eq:cpty-stop içindeki iki sınır, ilk 12 adımda. Sol: hatası $\frac12$ olan Z kanalı. Sağ: @ex:cpty-three-rows içindeki, üç girdili birinci kanal. Yatay doğru kapasiteyi gösterir.
:::

Adım, birkaç satır Go koduna sığar.

```go file=examples/P5/capacity/capacity.go region=step
// Step returns the law after p in the algorithm for the channel with the rows
// w, and two bounds for the capacity. All weights of p must be positive.
func Step(w [][]float64, p []float64) (next []float64, low, high float64) {
    q := Output(w, p)
    next = make([]float64, len(p))
    z := 0.0
    for x, row := range w {
        d := Divergence(row, q)
        high = max(high, d)
        next[x] = p[x] * math.Exp2(d)
        z += next[x]
    }
    for x := range next {
        next[x] /= z
    }
    return next, math.Log2(z), high
}
```

::: check chk:cpty-blahut
1. Hatası $\frac12$ olan Z kanalı için algoritmanın bir adımını elle yapın ve tabloyla karşılaştırın.
2. Algoritma simetrik bir kanal için ne yapar?
3. Başlangıç neden her harfe pozitif bir ağırlık vermelidir?
:::
