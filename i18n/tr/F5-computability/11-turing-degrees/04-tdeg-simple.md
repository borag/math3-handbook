---
title: Basit kümeler
source: content/F5-computability/11-turing-degrees/04-tdeg-simple.md
source_hash: "d1c16e02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her yaratıcı küme, $K$'nın bir kopyasıdır. Post, yaratıcı olmayan, karar verilemez bir h.s. küme aradı. Böyle bir kümenin tümleyeni sonsuz olmalıdır ama sonsuz bir h.s. kümeyi içermeyecek kadar ince olmalıdır.

::: definition def:tdeg-simple (Basit küme)
$\overline{S}$ sonsuz ise ve $\overline{S}$ sonsuz hiçbir h.s. küme içermiyorsa, bir h.s. $S$ kümesine **basit küme** (simple set) denir. Denk olarak, $\overline{S}$ sonsuzdur ve $S$ her sonsuz $W_e$ ile kesişir.
:::

::: lean def:tdeg-simple
:::

Basit bir küme karar verilebilir değildir: karar verilebilir olsaydı $\overline{S}$, $\overline{S}$ içinde sonsuz bir h.s. küme olurdu. $W_{e, s}$, $P_e$ programının $x$ girdisinde $s$ adım içinde durduğu $x < s$ sayılarının kümesi olsun. Her $x$ için “$x \in W_{e, s}$” önermesi $e$, $x$ ve $s$ bakımından karar verilebilirdir. Ayrıca $W_{e, s} \subseteq W_{e, s + 1}$ olur ve $W_e$, $W_{e, s}$ kümelerinin birleşimidir.

::: algorithm alg:tdeg-simple (Post'un basit kümesi)
Girdi: çalıştırılacak aşama sayısı. Başlangıçta $S = \emptyset$ olsun ve hiçbir $e$ henüz harekete geçmemiş olsun.

1. $s = 1, 2, \dots$ aşamasında, henüz harekete geçmemiş her $e < s$ için: $2e < x$ olan bir $x$ sayısı $W_{e, s}$ içinde yer alıyorsa, böyle sayıların en küçüğünü $S$'ye koyun. Bundan sonra $e$ harekete geçmiş olur.
:::

```go file=examples/F5/priority/simple.go region=pick
for x := 2*e + 1; x < s; x++ {
    if InW(progs[e], x, s) {
        picks = append(picks, Pick{E: e, X: x, Stage: s})
        done[e] = true
        break
    }
}
```

::: theorem thm:tdeg-post-simple (Post) {lean="none: the proof is long and is left to a later pass"}
@alg:tdeg-simple ile kurulan ve bütün aşamalar boyunca çalıştırılan $S$ kümesi basittir.
:::

::: proof
$S$ h.s.'dir: aşamalar bir hesaplamadır ve $S$, bu hesaplamanın içine koyduğu sayıların kümesidir (@thm:cenum-equivalent-forms). Her $e$, $S$'ye en çok bir sayı koyar ve bu sayı $2e$'den büyüktür. Bu yüzden $S \cap \{ 0, \dots, 2e \}$ içindeki sayılar $e' < e$ değerlerinden gelir ve bunların sayısı en çok $e$'dir. Dolayısıyla her $e$ için, $0, \dots, 2e$ sayılarından, yani $2e + 1$ sayıdan, en az $e + 1$ tanesi $\overline{S}$ içindedir ve $\overline{S}$ sonsuzdur. $W_e$ sonsuz olsun. $W_e$'nin $x > 2e$ olan bir elemanı vardır ve bir $s$ için $x \in W_{e, s}$ olur. Bu yüzden $e$, $s$ aşamasında ya da daha önce harekete geçer ve $W_e$'nin bir elemanını $S$'ye koyar. Böylece $S$, $W_e$ ile kesişir.
:::

@fig:tdeg-simple içindeki resim, $P_0, \dots, P_4$ yerine `PostList` içindeki beş programla `Simple` fonksiyonunun $40$ aşamalık bir çalışmasını gösterir. $W_0 = \mathbb{N}$, $1$'i $2$. aşamada verir. Çift sayılardan oluşan $W_2$, $6$'yı $10$. aşamada verir, çünkü `HaltsIfEven` $6$ girdisinde $10$ adım sonra durur. Tek sayılardan oluşan $W_4$, $9$'u $14$. aşamada verir. $W_1 = \emptyset$ ve $W_3 = \{ 0, 1, 2, 3 \}$ kümelerinin $2e$'nin üstünde elemanı yoktur ve hiçbir şey vermezler.

::: figure fig:tdeg-simple {fig=f5-tdeg-simple width=1.0}
`Simple` fonksiyonunun $40$ aşamalık bir çalışması. $e$ satırı, $W_e$'nin $16$'nın altındaki elemanlarını işaretler ve çubuk $2e$'yi işaretler. Daire içindeki sayı, $e$'nin $S$'ye koyduğu elemandır ve aşaması yanında yazılıdır. Burada $S = \{ 1, 6, 9 \}$ olur.
:::

::: proposition prop:tdeg-simple-not-creative (Basit kümeler yaratıcı değildir) {lean="none: the proof is long and is left to a later pass"}
Üretken bir kümenin sonsuz bir h.s. alt kümesi vardır. Bu yüzden basit bir küme yaratıcı değildir ve @thm:tdeg-myhill-creative gereğince m-tam değildir: $K \not\le_m S$.
:::

::: proof
$p$, $Y$ için üretken olsun, @lem:tdeg-injective öncesinde olduğu gibi $W_{g(e)} = W_e \cup \{ p(e) \}$ olan $g$'yi alalım ve $e_0$, boş kümenin bir indisi olsun. O zaman $W_{e_0} \subseteq Y$ olur, bu yüzden $k \in \mathbb{N}$ için $p(g^k(e_0))$ değerleri birbirinden farklıdır ve $Y$ içindedir. Bunlar sonsuz bir h.s. küme oluşturur (@thm:cenum-equivalent-forms). $S$ basitse $\overline{S}$ böyle bir alt küme içermez, dolayısıyla $\overline{S}$ üretken değildir.
:::

Demek ki basit bir $S$ kümesi karar verilemez ve $\deg_m(S) < \deg_m(K)$ olur. Bu, Post'un Turing indirgemeleri hakkındaki sorusunu açık bırakır.

::: remark rem:tdeg-post-problem (Post problemi)
$\emptyset <_T A <_T K$ olan bir h.s. $A$ kümesi var mıdır? Basitlik bunu çözmez: karar verilemez her h.s. küme, bir basit kümeyle aynı Turing derecesindedir [@soare1987], dolayısıyla bir basit $S$ için $K \equiv_T S$ olur. Post aynı amaçla tümleyenlerin daha ince türlerini tanımladı [@post1944]. Cevap 1956 ve 1957'de yeni bir yöntemle geldi (@sec:tdeg-friedberg-muchnik).
:::

::: check chk:tdeg-simple
1. Sonlu tümleyenli bir küme basit midir?
2. @fig:tdeg-simple içinde $W_2$ neden $2$'yi ya da $4$'ü vermez?
3. Bir basit küme ile bir sonlu kümenin birleşimi basit midir?
:::
