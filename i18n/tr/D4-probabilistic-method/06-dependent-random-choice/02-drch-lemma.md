---
title: "Lemma"
source: content/D4-probabilistic-method/06-dependent-random-choice/02-drch-lemma.md
source_hash: "c770af3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birkaç rastgele köşenin ortak komşuluğu $A$, az sayıda ortak komşusu olan bazı $r$ köşeli kümeleri hâlâ içerebilir. Bunları sayıyor ve her birinden bir köşe çıkarıyoruz. Aşağıdaki lemma, iki parçalı olsun olmasın her çizge için geçerlidir. Fox ve Sudakov'un derlemesindeki gibi, yöntemin temel biçimidir [@foxsudakov2011, Lemma 2.1].

::: theorem thm:drch-lemma (Bağımlı rastgele seçim)
$a, m, n, r, t$ pozitif tam sayılar ve $G$, $n$ köşeli ve ortalama derecesi $d$ olan bir çizge olsun. Şunu varsayalım:
$$ \frac{d^t}{n^{t-1}} - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$ {#eq:drch-condition}
O zaman $G$'nin, en az $a$ köşeli ve herhangi $r$ köşesinin en az $m$ ortak komşusu olan bir $U$ kümesi vardır.
:::

::: proof
$G$'nin $t$ köşesini, $v_1, \dots, v_t$'yi, her birini düzgün dağılımla rastgele, bağımsız olarak ve tekrarla seçin. $T = (v_1, \dots, v_t)$ ve $A = N(T)$ olsun. @eq:drch-mean-a içindeki gibi, bir $v$ köşesi $(d(v)/n)^t$ olasılıkla $A$'dadır. $\varphi(z) = \max(z, 0)^t$ fonksiyonu $\mathbb{R}$ üzerinde dışbükeydir. $W$ düzgün dağılımlı rastgele bir köşe olsun; o zaman $\mathbb{E}[d(W)] = d$ olur. Beklenen değerin doğrusallığı ve Jensen eşitsizliği (@thm:jensen) gereğince
$$ \mathbb{E} \lvert A \rvert = \sum_{v} \left( \frac{d(v)}{n} \right)^t = n \, \mathbb{E} \left[ \varphi \left( \frac{d(W)}{n} \right) \right] \ge n \left( \frac{d}{n} \right)^t = \frac{d^t}{n^{t-1}} . $$
$r$ köşeli bir $S$ kümesine, $\lvert N(S) \rvert < m$ ise *kötü* deyin ve $Z$, $S \subseteq A$ olan kötü kümelerin sayısı olsun. @eq:drch-subset gereğince, kötü bir küme $(\lvert N(S) \rvert / n)^t \le (m/n)^t$ olasılıkla $A$'nın içindedir. En çok $\binom{n}{r}$ kötü küme vardır, bu yüzden $\mathbb{E}[Z] \le \binom{n}{r} (m/n)^t$ olur. @eq:drch-condition ile
$$ \mathbb{E} \bigl[ \lvert A \rvert - Z \bigr] \ge \frac{d^t}{n^{t-1}} - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$
Bir rastgele değişken, pozitif olasılıkla beklenen değerinden küçük olmayan bir değer alır. Demek ki $\lvert A \rvert - Z \ge a$ olan bir $T$ seçimini sabitleyebiliriz.

$A$'nın içindeki her kötü kümeden bir köşe çıkarın ve $U$, kalan küme olsun. En çok $Z$ köşe gider, bu yüzden $\lvert U \rvert \ge \lvert A \rvert - Z \ge a$ olur. $A$'nın içindeki her kötü küme bir köşe kaybetmiştir, bu yüzden $U$'nun hiçbir $r$ köşesi kötü bir küme oluşturmaz. Demek ki $U$'nun herhangi $r$ köşesinin en az $m$ ortak komşusu vardır.
:::

::: lean thm:drch-lemma
:::

$\lvert A \rvert - Z$ sayısı bir tam sayıdır. Demek ki ispat, büyüklüğü en az @eq:drch-condition koşulunun sol tarafının yukarı yuvarlanmışı olan bir $U$ kümesi verir ve bu, $a + 1$ olabilir.

::: pitfall pit:drch-small-u ($r$'den az köşeli bir küme)
$\lvert U \rvert < r$ ise $U$'nun $r$ köşeli hiçbir alt kümesi yoktur ve @thm:drch-lemma teoreminin sonucu boş yere doğrudur. @sec:drch-embedding kısmındaki gömme $\lvert U \rvert \ge r$ olmasını gerektirir. Bu yüzden aşağıdaki her uygulama $a \ge r$ alır.
:::

@fig:drch-bad-sets, ispatın @eq:drch-subset eşitliğini kullanan adımını gösterir: az sayıda ortak komşusu olan bir ikili hemen hemen hiçbir zaman $A$'nın içinde değildir.

::: figure fig:drch-bad-sets {fig=d4-drch-bad-sets width=1}
12 köşeli bir kümenin üstünde iki $S = \{u, v\}$ ikilisi; ortak komşular vurgu rengindedir. 12 köşelik sıradan çekilen $t = 2$ rastgele köşe için $S$, $(\lvert N(S) \rvert / 12)^2$ olasılıkla onların ortak komşuluğundadır. (a) $\lvert N(S) \rvert = 6$'dır, bu yüzden olasılık $1/4$'tür. (b) $\lvert N(S) \rvert = 2$'dir, bu yüzden olasılık $1/36$'dır.
:::

## $t$'nin seçimi

@eq:drch-condition koşulunun ilk terimi $n (d/n)^t$'dir ve $d$, $n$'nin sabit bir kesri olduğunda $t$ ile yavaş düşer. İkinci terim $(m/n)^t$ gibi düşer; bu, $m$ küçük olduğunda çok daha hızlıdır. Demek ki küçük bir $t$ fazla sayıda kötü küme, büyük bir $t$ ise çok az köşe bırakır. @fig:drch-lemma iki terimi bir çizge için gösterir.

::: figure fig:drch-lemma {fig=d4-drch-lemma width=1}
$n = 1000$, $d = 300$, $r = 2$ ve $m = 20$ için @eq:drch-condition koşulunun iki terimi, $t$'ye göre, logaritmik ölçekte. Fark $t = 1$ ve $t = 2$ için negatiftir. En büyük değerini $t = 3$'te alır; orada $27 - 3.996 = 23.004$'tür.
:::

::: example ex:drch-million (Bir milyon köşeli bir çizge)
$n = 10^6$, $d = 10^5$, $r = 3$ ve $m = 100$ olsun. $t = 3$ için birinci terim $1000$, ikinci terim $\binom{10^6}{3} 10^{-12} \approx 166\,666$'dır. $t = 4$ için terimler şunlardır:
$$ \frac{10^{20}}{10^{18}} = 100 \qquad \text{ve} \qquad \binom{10^6}{3} 10^{-16} \approx 16.67 , $$
ve fark $83.33$'tür. $t = 5$ için fark $10 - 0.0017 = 9.998$'dir. Demek ki en iyisi $t = 4$'tür ve $a = 83$ ile @thm:drch-lemma, en az 83 köşeli ve herhangi 3 köşesinin en az 100 ortak komşusu olan bir küme verir. İspat 84 verir.
:::

İki parçalı bir çizge için, lemmanın ifade edildiği biçimden daha iyisini yapabiliriz. $G$'nin her birinde $n$ köşe olan $X$ ve $Y$ parçaları ve $e$ ayrıtı olsun. $T$'yi $Y$'de seçin ve yalnızca $X$'teki kötü $r$-kümeleri sayın. İspat, Jensen adımının yerine @eq:drch-mean-bound konarak aynıdır ve yalnızca şunu gerektirir:
$$ n \left( \frac{e}{n^2} \right)^t - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$ {#eq:drch-bipartite}
O zaman $X$, en az $a$ köşeli ve herhangi $r$ köşesinin $Y$'de en az $m$ ortak komşusu olan bir $U$ kümesi içerir.

## Program olarak yöntem

İspat, iki rastgele adımı ve bir onarım adımı olan bir algoritmadır.

::: algorithm alg:drch-choose (Bağımlı rastgele seçim)
1. havuzun $t$ köşesini düzgün dağılımla rastgele ve tekrarla seçin; $A$, bunların ortak komşuluğu olsun
2. $A$'nın $r$ elemanlı her $S$ alt kümesi için, sözlük sırasıyla: $S$'nin hiçbir köşesi çıkarılmamışsa ve $\lvert N(S) \rvert < m$ ise $S$'nin en büyük köşesini çıkarın
3. $T$'yi, $A$'yı ve $A$'nın çıkarılmamış köşelerinin $U$ kümesini döndürün
:::

Havuz, $T$'nin çekildiği kümedir: @thm:drch-lemma için bütün köşeler, @eq:drch-bipartite için $Y$ parçası. `examples/D4/dependent` içindeki `Choose` fonksiyonu bu adımları izler. $A$'nın $r$ elemanlı her alt kümesini test eder, bu yüzden küçük $r$ ve birkaç yüz köşeli $A$ kümeleri için uygundur.

```go file=examples/D4/dependent/dependent.go region=choose
tset = make([]int, t)
for i := range tset {
    tset[i] = pool[rng.IntN(len(pool))]
}
a = g.CommonNeighbors(tset)
gone := make([]bool, len(a))
s := make([]int, r)
Subsets(len(a), r, func(pos []int) bool {
    for i, p := range pos {
        if gone[p] {
            return true
        }
        s[i] = a[p]
    }
    if len(g.CommonNeighbors(s)) < m {
        gone[pos[r-1]] = true
    }
    return true
})
for i, v := range a {
    if !gone[i] {
        u = append(u, v)
    }
}
```

Testler, her parçasında 100 köşe olan rastgele iki parçalı çizgeler ve on tohum kullanır. $A = N(T)$ olduğunu, $U \subseteq A$ olduğunu ve $U$'nun her ikilisinin en az $m$ ortak komşusu olduğunu kontrol ederler. İkinci bir test, $\lvert U \rvert$'nun 40 tohum üzerindeki ortalamasının en az @eq:drch-bipartite kadar olduğunu kontrol eder.

@fig:drch-sizes, `Choose` fonksiyonunun bir Python biçimini, bir yoğunluk aralığında @eq:drch-bipartite ile karşılaştırır. $\lvert U \rvert$'nun ortalaması sınırın üstünde kalır. Sınır, her ikili kötüymüş gibi $\binom{n}{2} (m/n)^t$ çıkarır. Bu çizgelerde az sayıda ikili kötüdür, bu yüzden silme adımı hemen hemen hiçbir şey çıkarmaz.

::: figure fig:drch-sizes {fig=d4-drch-sizes width=1}
Her parçasında $n = 200$ köşe olan ve ayrıt olasılığı $p$ olan rastgele iki parçalı çizgeler; $r = 2$, $m = 10$ ve buradaki her $p$ için en iyi $t$ olan $t = 3$ ile. Eğri, $e = p n^2$ ile @eq:drch-bipartite sınırıdır. Noktalar, $\lvert U \rvert$'nun 20 çalıştırma (tohumlar 1-20) üzerindeki ortalamasıdır; $p = 0.3$'te $6.85$'ten $p = 0.8$'de $104$'e çıkar.
:::

::: check chk:drch-lemma
1. İspatta, $U$'nun $r$ köşeli hiçbir kümesinin ortak komşularının sayısı neden $m$'den az değildir?
2. $n = 1000$, $d = 300$, $r = 2$ ve $m = 20$ için @thm:drch-lemma ve ispatı $t = 3$'te ne verir?
3. Daha büyük bir $t$ neden her zaman daha büyük bir küme vermez?
:::
