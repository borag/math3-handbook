---
title: Rank ve temel aksiyomu
source: content/F3-set-theory/10-cumulative-hierarchy/02-cum-rank.md
source_hash: "7fd251e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her küme bir aşamada ortaya çıkar mı? Aşamalar boş kümeden kurulur, bu yüzden sonsuz bir azalan zincire sahip bir küme, yani $x_0 \ni x_1 \ni x_2 \ni \dots$ zincirine sahip bir küme hiçbir zaman ortaya çıkamaz. Temel aksiyomu (@def:zfc-foundation) bu tür zincirleri dışlar ve bu kısım, tam olarak ihtiyacımız olanın bu olduğunu gösterir. İspat, $x$'in elemanlarına, onların elemanlarına ve böyle aşağı doğru devam eden elemanlara bakar.

::: definition def:cum-transitive-closure (Geçişken kapanış)
$x$ bir küme olsun. $n$ üzerinde özyinelemeyle $x_0 = x$ ve $x_{n+1} = \bigcup x_n$ tanımlayın. $x$'in **geçişken kapanış**ı (transitive closure), $\operatorname{TC}(x) = \bigcup_{n \in \omega} x_n$ kümesidir.
:::

::: lean def:cum-transitive-closure
:::

$x_n$ kümeleri Bölüm 2'deki özyineleme teoremi (@thm:zrel-recursion) gereğince vardır; birleşimleri de değiştirme ve birleşim aksiyomları gereğince vardır. Böylece $\operatorname{TC}(x)$, $x$'in elemanlarını, elemanlarının elemanlarını ve böyle devam eden elemanları tutar. Bu küme geçişkendir: $z \in y \in x_n$ ise $z \in x_{n+1}$ olur. $x = x_0$ olduğundan $x$'i içerir. Bu özelliklere sahip en küçük kümedir. $T$ geçişken ve $x \subseteq T$ ise tümevarımla her $x_n \subseteq T$ olur, dolayısıyla $\operatorname{TC}(x) \subseteq T$ olur. Geçişken bir küme kendi geçişken kapanışıdır. @fig:cum-transitive-closure bir örnek gösterir.

::: figure fig:cum-transitive-closure {fig=f3-cum-transitive-closure width=0.85}
$x = \{\{\{\emptyset\}\}, 2\}$ kümesi bir ağaç olarak gösteriliyor, burada $2 = \{\emptyset, \{\emptyset\}\}$. Geçişken kapanış $\operatorname{TC}(x)$, kökün altındaki düğümlerin kümesidir: $\{\emptyset\}$, $\{\{\emptyset\}\}$, $2$ ve $\emptyset$. Kökün altındaki düğümler renklidir. Farklı yerlerde asılı duran eşit kümeler, $\operatorname{TC}(x)$'in tek bir elemanıdır.
:::

::: theorem thm:cum-foundation-hierarchy (Temel aksiyomu her kümeyi bir aşamaya koyar)
ZF aksiyomları altında her küme, bir $V_\alpha$ aşamasının elemanıdır. Yani $V$, bütün kümelerin sınıfıdır.
:::

::: proof
Bir $x$ kümesinin hiçbir aşamada olmadığını varsayın. $T = \operatorname{TC}(\{x\})$ olsun; bu, $x \in T$ olan geçişken bir kümedir. Ayırma gereğince $Y = \{z \in T : z \text{ hiçbir aşamada değil}\}$ bir kümedir ve $x \in Y$ olur. Temel aksiyomu gereğince $Y$'nin, $z \cap Y = \emptyset$ olan bir $z$ elemanı vardır. $T$ geçişken olduğundan her $w \in z$ elemanı $T$'dedir ve $w \notin Y$ olur. Yani her $w \in z$ bir aşamadadır. $\alpha_w$, $w \in V_\alpha$ olan en küçük $\alpha$ olsun. Değiştirme gereğince $\alpha = \sup\{\alpha_w : w \in z\}$ vardır. O zaman @prop:cum-stage-transitive gereğince her $w \in z$ için $w \in V_{\alpha_w} \subseteq V_\alpha$ olur. Böylece $z \subseteq V_\alpha$ ve $z \in V_{\alpha + 1}$ olur. Bu, $z \in Y$ ile çelişir.
:::

::: lean thm:cum-foundation-hierarchy
:::

Her küme ilk olarak bir aşamada ortaya çıkar ve kümeyi bununla ölçeriz.

::: definition def:cum-rank (Rank)
Bir $x$ kümesinin **rank**ı, $\operatorname{rank}(x)$ ile yazılır ve $x \subseteq V_\alpha$ olan en küçük $\alpha$ ordinalidir.
:::

::: lean def:cum-rank
:::

En küçük $\alpha$, @thm:cum-foundation-hierarchy gereğince vardır: $x \in V_\beta$ ise $V_\beta$ geçişken olduğundan $x \subseteq V_\beta$ olur. $x \subseteq V_\alpha$ olması $x \in V_{\alpha + 1}$ anlamına geldiğinden, $x$'in rankı aynı zamanda $x \in V_{\alpha + 1}$ olan en küçük $\alpha$'dır. Kısım 10.7'de görüleceği gibi Mathlib bu tanımı kullanır. Örneğin $\operatorname{rank}(\emptyset) = 0$ ve $\operatorname{rank}(\{\emptyset\}) = 1$ olur. @fig:cum-rank küçük bir kümedeki rankları işaretler.

::: figure fig:cum-rank {fig=f3-cum-rank width=0.85}
Bir küme ve elemanları, rank yüksekliklerinde gösteriliyor. Bir çizgi her kümeyi elemanlarına bağlar. Her kümenin rankı, elemanlarının en büyük rankından bir fazladır ve en üstteki $\{3, \{\{\emptyset\}\}\}$ kümesinin rankı $4$'tür.
:::

::: proposition prop:cum-rank-properties (Rankın özellikleri)
Her $x$, $y$ kümesi ve her $\alpha$ ordinali için:

1. ancak ve ancak $\operatorname{rank}(x) < \alpha$ ise $x \in V_\alpha$ olur; yani $V_\alpha = \{x : \operatorname{rank}(x) < \alpha\}$;
2. $y \in x$ ise $\operatorname{rank}(y) < \operatorname{rank}(x)$;
3. $\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$;
4. $\operatorname{rank}(\alpha) = \alpha$.
:::

::: proof
Madde 1. $\operatorname{rank}(x) = \beta < \alpha$ ise $x \in V_{\beta + 1} \subseteq V_\alpha$ olur. Tersine, $x \in V_\alpha$ olsun ve $\beta$, $x \in V_\beta$ olan en küçük ordinal olsun. O zaman $\beta$, $0$ değildir ve limit de değildir, çünkü bir $\bigcup_{\gamma < \beta} V_\gamma$ birleşiminin elemanı daha önceki bir aşamadadır. Yani $\beta = \gamma + 1$ ve $x \subseteq V_\gamma$ olur, dolayısıyla $\operatorname{rank}(x) \le \gamma < \beta \le \alpha$ olur.

Madde 2. $\alpha = \operatorname{rank}(x)$ olsun. O zaman $y \in x \subseteq V_\alpha$ olur, dolayısıyla madde 1 gereğince $\operatorname{rank}(y) < \alpha$ olur.

Madde 3. $\alpha$ bu supremum olsun. Madde 2 gereğince her $y \in x$ için $\operatorname{rank}(y) + 1 \le \operatorname{rank}(x)$ olur, dolayısıyla $\alpha \le \operatorname{rank}(x)$ olur. Tersine, her $y \in x$ için $\operatorname{rank}(y) < \alpha$ olduğundan madde 1 gereğince $y \in V_\alpha$ olur ve $x \subseteq V_\alpha$ olur. Yani $\operatorname{rank}(x) \le \alpha$ olur.

Madde 4. $\alpha$ üzerinde tümevarım ve madde 3 gereğince $\operatorname{rank}(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$ olur.
:::

::: lean prop:cum-rank-properties
:::

Madde 4, $V$'nin her ordinali içerdiğini gösterir. Dolayısıyla Bölüm 3'teki Burali-Forti paradoksu gereğince $V$ bir küme değildir. Madde 3, aşamalara hiç başvurmadan rankı elemanların ranklarından hesaplar. Ackermann koduyla verilen kalıtsal sonlu bir küme için bu, kısa bir özyinelemedir.

::: algorithm alg:cum-rank (Kodlanmış bir kümenin rankı)
1. girdi: kalıtsal sonlu bir kümenin $x$ Ackermann kodu
2. $r \gets 0$
3. $x$ içinde 1 olan her $y$ biti için:
4. | $r \gets \max(r, \operatorname{rank}(y) + 1)$
5. $r$'yi çıktı olarak verin
:::

```go file=examples/F3/hfset/cum.go region=rank
r := 0 // the supremum of the empty set
for _, y := range Members(x) {
    if s := Rank(y) + 1; s > r {
        r = s // rank(x) = sup{rank(y) + 1 : y ∈ x}
    }
}
return r
```

$x$'in her elemanının kodu $x$'inkinden küçüktür, bu yüzden özyineleme durur. $x$'in bir $y$ elemanının kodu, $x$'in bit uzunluğunun altındadır ve tümevarımla $\operatorname{rank}(x)$, $x$'in bit uzunluğunu aşmaz. Testler bu sınırı $65536$'nın altındaki bütün kodlar için kontrol eder. Ayrıca @prop:cum-rank-properties önermesinin madde 1'ini de kontrol ederler: $x$ kodu $V_{\operatorname{rank}(x)}$'in alt kümesidir ve daha küçük hiçbir aşamanın alt kümesi değildir. Kodlanmış bir kümenin geçişken kapanışı, elemanların elemanlarını toplayan bir aramadan gelir.

::: algorithm alg:cum-transitive-closure (Kodlanmış bir kümenin geçişken kapanışı)
1. girdi: kalıtsal sonlu bir kümenin $x$ kodu
2. $t \gets x$; $s \gets$ $x$'in elemanlarının listesi
3. $s$ boş olmadığı sürece:
4. | $s$'den bir $y$ kodu çıkarın
5. | $y$'nin $z \notin t$ olan her $z$ elemanı için:
6. | | $z$'yi $t$'ye ve $s$'ye ekleyin
7. $t$'yi çıktı olarak verin
:::

```go file=examples/F3/hfset/cum.go region=closure
tc := x
todo := Members(x)
for len(todo) > 0 {
    y := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    for _, z := range Members(y) {
        if !In(z, tc) { // z is a member of a member: put it in
            tc |= 1 << z
            todo = append(todo, z)
        }
    }
}
return tc
```

Bölüm 4, sonlu iyi temelli bir bağıntının ranklarını @alg:tfr-rank ile hesapladı. Geçişken bir küme üzerindeki elemanlık bağıntısı böyle bir bağıntıdır ve ranklar bu kısmın ranklarıdır. Testler iki programın uyuştuğunu kontrol eder: $4096$'nın altındaki her $x$ kodu için @alg:tfr-rank, $\operatorname{TC}(x)$ üzerindeki $\in$ bağıntısına uygulanır.

*Temel aksiyomu olmadan.* @thm:cum-foundation-hierarchy ispatı, temel aksiyomunu kullandığımız tek yerdir. Bu aksiyom olmadan, iyi temelli kümelerin $\mathrm{WF} = \bigcup_\alpha V_\alpha$ sınıfı evrenden küçük olabilir. ZF'nin her aksiyomu, niceleyicilerini yalnızca $\mathrm{WF}$ üzerinden okuduğumuzda yine doğrudur, temel aksiyomu da dâhil. Yani temel aksiyomsuz ZF tutarlıysa ZF de tutarlıdır [@kunen2011]. Böylece temel aksiyomu, bir çelişki riski eklemez.

::: check chk:cum-rank
1. $\{\{\emptyset\}\}$, $\{\emptyset, \{\{\emptyset\}\}\}$ ve $\omega$ kümelerinin ranklarını bulun.
2. $\operatorname{TC}(\{\{\{\emptyset\}\}\})$ kümesini bulun.
3. $\operatorname{rank}(x) = 5$ ise $x$ hangi aşamalarda bulunur?
:::
