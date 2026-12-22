---
title: "Baskın kümeler"
source: content/D4-probabilistic-method/02-alterations/04-altr-dominating.md
source_hash: "b099c57e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:altr-dominating-set (Baskın küme)
$D$, bir $G$ çizgesinin köşelerinden oluşan bir küme olsun. $G$'nin her köşesi $D$'deyse ya da $D$'de bir komşusu varsa $D$'ye **baskın küme** (dominating set) denir. $G$'nin [baskınlık sayısı]{.idx} $\gamma(G)$, $G$'nin bir baskın kümesinin alabileceği en küçük büyüklüktür.
:::

::: lean def:altr-dominating-set
:::

Bütün köşelerin kümesi baskındır, dolayısıyla $\gamma(G) \le n$. $\Delta$ en büyük derece olsun. Her köşe en çok $\Delta + 1$ köşeyi baskılar, dolayısıyla $\gamma(G) \ge n / (\Delta + 1)$. Köşelerin çok komşusu olduğunda rastgele bir küme köşelerin çoğunu baskılar ve bir onarım adımı onun kaçırdığı köşeleri ekler.

::: theorem thm:altr-dominating (Rastgele bir kümeyle baskın kümeler) {lean="none: a random set with a real probability and the estimate `(1 - p)^(δ + 1) ≤ exp(-p(δ + 1))`; the proof is long"}
$G$, $n$ köşeli ve en küçük derecesi $\delta$ olan bir çizge olsun. O zaman
$$ \gamma(G) \le \frac{n \bigl( 1 + \ln(\delta + 1) \bigr)}{\delta + 1} . $$ {#eq:altr-dominating}
:::

::: proof
$0 \le p \le 1$ olsun ve her köşeyi, öteki köşelerden bağımsız olarak $p$ olasılıkla bir $X$ kümesine koyun. $Y$, $X$'te olmayan ve $X$'te komşusu bulunmayan köşelerin kümesi olsun. O zaman $X \cup Y$, $G$'yi baskılar: $X \cup Y$'nin dışındaki bir köşe $Y$'de değildir, dolayısıyla $X$'te bir komşusu vardır.

$\lvert X \rvert$'in beklenen değeri $np$'dir. Bir $v$ köşesi, $v$ ve $\deg(v)$ komşusunun hepsi $X$'in dışında olduğunda $Y$'dedir. Bunlar birbirinden farklı $\deg(v) + 1 \ge \delta + 1$ köşedir, bu yüzden $1 - p \le e^{-p}$ ile
$$ \mathbb{P}(v \in Y) = (1 - p)^{\deg(v) + 1} \le (1 - p)^{\delta + 1} \le e^{-p (\delta + 1)} . $$
Beklenen değerin doğrusallığı gereğince
$$ \mathbb{E} \lvert X \cup Y \rvert \le \mathbb{E} \lvert X \rvert + \mathbb{E} \lvert Y \rvert \le np + n e^{-p (\delta + 1)} . $$
$p = \ln(\delta + 1) / (\delta + 1)$ alın; $\ln x \le x$ olduğundan bu, $[0, 1]$'dedir. O zaman $e^{-p(\delta + 1)} = 1/(\delta + 1)$ olur ve sağ taraf @eq:altr-dominating sınırıdır. $\lvert X \cup Y \rvert$'nin beklenen değeri aşmadığı bir sonuç vardır ve bu, büyüklüğü en çok bu kadar olan bir baskın kümedir.
:::

$p$'nin değeri, $np + n e^{-p (\delta + 1)}$ ifadesinin bu $p$'de sıfır olan türevinden gelir. Burada düzeltme köşe ekler, çıkarmaz. @fig:altr-dominating iki adımı gösteriyor.

::: figure fig:altr-dominating {fig=d4-altr-dominating width=1}
$\delta = 2$ ve $p = \ln 3 / 3 \approx 0.37$ olan $7 \times 7$ ızgara üzerinde rastgele yöntem. (a) Vurgu renginde rastgele $X$ kümesi ve onun kaçırdığı, içi boş çizilmiş köşeler. (b) Onarım adımı kaçırılan köşeleri ekler ve $X \cup Y$ ızgarayı baskılar.
:::

::: example ex:altr-cube (Küp çizgesi)
$Q_7$ küp çizgesinin köşeleri $\{0, 1\}^7$'nin $n = 128$ kelimesidir; iki kelime, tek bir yerde farklı olduklarında komşudur. Çizge 7-düzenlidir, bu yüzden @thm:altr-dominating
$$ \gamma(Q_7) \le \frac{128 (1 + \ln 8)}{8} \approx 49.3 , $$
verir ve $\gamma(Q_7) \le 49$ olur. Alt sınır $n / (\Delta + 1) = 16$'dır ve gerçek değer 16'dır. Uzunluğu 7 olan Hamming kodunun 16 kelimesi vardır ve $\{0, 1\}^7$'nin her kelimesi bunların tam olarak birine en çok 1 Hamming uzaklığındadır. Demek ki rastgele yöntem, genel bir çizgeden çok daha fazla yapısı olan bu çizgede yaklaşık 3'lük bir çarpan kaybeder.
:::

İspat aynı zamanda bir algoritmadır.

::: algorithm alg:altr-dominating (Rastgele baskın küme)
1. her köşeyi birbirinden bağımsız olarak $p = \ln(\delta + 1)/(\delta + 1)$ olasılıkla $X$'e koyun
2. $Y$, $X$'in dışında olup $X$'te komşusu bulunmayan köşelerin kümesi olsun
3. $X \cup Y$'yi döndürün
:::

```go file=examples/D4/deletion/deletion.go region=dominating
in := make([]bool, g.N)
for v := 0; v < g.N; v++ {
    if rng.Float64() < p {
        in[v] = true
        x = append(x, v)
    }
}
for v := 0; v < g.N; v++ {
    if in[v] {
        continue
    }
    covered := false
    for _, w := range g.Neighbors(v) {
        if in[w] {
            covered = true
            break
        }
    }
    if !covered {
        y = append(y, v)
    }
}
return x, y
```

Çıktının beklenen büyüklüğü en çok sınır kadardır ve daha büyük bir küme veren bir çalıştırma tekrarlanabilir.

## Açgözlü yöntem

Açgözlü yöntem rastgele seçim gerektirmez. Her adımda, henüz baskılanmamış köşelerden en çoğunu baskılayan bir köşe ekler.

::: algorithm alg:altr-greedy-dominating (Açgözlü baskın küme)
1. $D$ boş olsun ve bütün köşelere baskılanmamış deyin
2. baskılanmamış bir köşe olduğu sürece: $v$ ve komşuları en çok sayıda baskılanmamış köşe içerecek biçimde bir $v$ köşesi seçin, $v$'yi $D$'ye ekleyin ve $v$ ile komşularına baskılanmış deyin
3. $D$'yi döndürün
:::

```go file=examples/D4/deletion/deletion.go region=greedy-dominating
dominated := make([]bool, g.N)
left := g.N
var d []int
for left > 0 {
    best, gain := -1, -1
    for v := 0; v < g.N; v++ {
        c := 0
        if !dominated[v] {
            c++
        }
        for _, w := range g.Neighbors(v) {
            if !dominated[w] {
                c++
            }
        }
        if c > gain {
            best, gain = v, c
        }
    }
    d = append(d, best)
    for _, w := range append([]int{best}, g.Neighbors(best)...) {
        if !dominated[w] {
            dominated[w] = true
            left--
        }
    }
}
return d
```

::: proposition prop:altr-greedy-dominating (Açgözlü sınır) {lean="none: an algorithm and its analysis; algorithms are not modeled"}
$G$'nin $n$ köşesi olsun ve en küçük derecesi $\delta$ olsun. @alg:altr-greedy-dominating, köşe sayısı
$$ 1 + \frac{n \bigl( 1 + \ln(\delta + 1) \bigr)}{\delta + 1} $$
sayısından küçük olan bir baskın küme döndürür.
:::

::: proof
$u_i$, $i$ adımdan sonra baskılanmamış köşelerin sayısı olsun; dolayısıyla $u_0 = n$. Bir $v$ köşesi için $c(v)$, $v$ ve komşuları arasındaki baskılanmamış köşelerin sayısı olsun. Baskılanmamış bir $w$ köşesi, $v = w$ için ve $w$'nin her $v$ komşusu için $c(v)$'de sayılır, dolayısıyla en az $\delta + 1$ kez sayılır. Bu yüzden $c(v)$'nin $n$ köşenin hepsi üzerinden toplamı en az $u_i (\delta + 1)$'dir ve açgözlü seçim için $c(v) \ge u_i (\delta + 1)/n$ olur. Demek ki
$$ u_{i + 1} \le u_i \left( 1 - \frac{\delta + 1}{n} \right) , \qquad u_i \le n \left( 1 - \frac{\delta + 1}{n} \right)^i \le n e^{-i (\delta + 1)/n} . $$
$i$ numaralı adımdan sonra, sonraki her adım en az bir yeni köşe baskılar, bu yüzden yöntem en çok $i + u_i$ adım sonra durur. $i = \lceil n \ln(\delta + 1)/(\delta + 1) \rceil$ alın. O zaman $u_i \le n/(\delta + 1)$ olur ve $D$'nin büyüklüğü en çok $i + u_i < 1 + n \ln(\delta + 1)/(\delta + 1) + n/(\delta + 1)$'dir.
:::

Demek ki açgözlü yöntem @thm:altr-dominating teoreminin sınırını bir köşe farkıyla sağlar ve ispat rastgele olana yakındır. @fig:altr-dominating-greedy iki yöntemi rastgele çizgeler üzerinde karşılaştırıyor. Uygulamada açgözlü kümeler daha küçüktür.

::: figure fig:altr-dominating-greedy {fig=d4-altr-dominating-greedy width=1}
$G(400, q)$ çizgelerinin baskın kümeleri, $n$'nin bir kesri olarak, en küçük derece $\delta$'ya göre. Eğri, @thm:altr-dominating teoreminin sınırıdır. İçi boş noktalar rastgele yöntemin 20 çalıştırma üzerinden ortalama büyüklüğünü, dolu noktalar açgözlü yöntemin büyüklüğünü verir. Tohumlar resmin programında sabitlenmiştir.
:::

## Sınır keskindir

Sabit bir $\delta$ için @thm:altr-dominating teoreminin sınırı bazı çizgeler için gerçek değere yakındır. N. Alon bunu rastgele bir inşayla ispatladı [@alon1990].

::: proposition prop:altr-dominating-sharp (Alon) {lean="none: a random construction with an asymptotic bound; the proof is long"}
Her $\delta \ge 1$ için, en küçük derecesi $\delta$ olan ve köşe sayısı $n$ istediğimiz kadar büyük olan öyle $G$ çizgeleri vardır ki
$$ \gamma(G) \ge (1 + o(1)) \frac{n \ln(\delta + 1)}{\delta + 1} , $$
olur; burada $o(1)$, $\delta \to \infty$ iken 0'a yakınsar.
:::

Bunu ispatlamıyoruz. Demek ki $\ln(\delta + 1)$ çarpanı gereklidir ve rastgele yöntem ile açgözlü yöntemin ikisi de $1 + o(1)$ çarpanı farkıyla olabilecek en iyisidir.

::: check chk:altr-dominating
1. @thm:altr-dominating teoreminin sınırını $C_{30}$ döngüsü için hesaplayın ve $\gamma(C_{30}) = 10$ ile karşılaştırın.
2. İspat neden @sec:altr-independent kısmındaki gibi köşe çıkarmıyor da $Y$ kümesini ekliyor?
3. @prop:altr-greedy-dominating önermesinin ispatında sonraki her adım neden en az bir yeni köşe baskılar?
:::
