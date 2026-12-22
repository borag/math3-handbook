---
title: "Monoton özellikler ve eşikler"
source: content/D4-probabilistic-method/04-random-graphs/02-gnp-monotone.md
source_hash: "3955eae4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üçgen içeren bir çizge, ona bir ayrıt eklediğinizde de üçgen içerir; bağlantılı bir çizge de bağlantılı kalır. Böyle özellikler için $\mathbb{P}_p(Q)$, $p$ ile büyür ve $p$'nin bir değeri civarında 0'a yakından 1'e yakına geçer.

::: definition def:gnp-monotone (Monoton çizge özelliği)
$Q$, $[n]$ üzerindeki çizgelerin izomorfizma altında kapalı bir özelliği olsun: $G \in Q$ ise ve $G'$, $G$'nin köşeleri yeniden adlandırılmış hâliyse $G' \in Q$ olur.

1. $[n]$ üzerindeki bütün $G, G'$ çizgeleri için $G \in Q$ ve $G \subseteq G'$ olması $G' \in Q$ olmasını veriyorsa $Q$ *artandır*.
2. $G \in Q$ ve $G' \subseteq G$ olması $G' \in Q$ olmasını veriyorsa $Q$ *azalandır*.
3. Artan ya da azalan bir $Q$ özelliğine **monoton çizge özelliği** (monotone graph property) denir.
4. $Q$, $[n]$ üzerindeki en az bir çizgeyi içeriyor ama hepsini içermiyorsa *aşikâr olmayan* bir özelliktir.

Yeterince büyük her $n$ için $Q_n$ artan, azalan ya da aşikâr olmayan bir özellikse $Q = (Q_n)$ dizisine de sırasıyla artan, azalan ya da aşikâr olmayan denir.
:::

::: lean def:gnp-monotone
:::

Üçgen içermek ve bağlantılı olmak artandır; böyle bir özelliğe [artan çizge özelliği]{.idx} de denir. Üçgen içermemek ise azalandır. Aşikâr olmayan artan bir özellik $K_n$'yi içerir ama boş çizgeyi içermez.

## Bütün G(n, p)'lerin aynı anda bağlaşımı

Düzgün dağılımlı sayıların bir örneği, @fig:gnp-coupling içindeki gibi, çizgeleri bütün $p$'ler için aynı anda iç içe yerleştirir.

::: figure fig:gnp-coupling {fig=d4-gnp-coupling width=1}
$n = 6$, $p = 0.3$ ve $p' = 0.6$ için bağlaşım (tohum 17). (a) Her ikili için düzgün dağılımlı bir $U_e$. (b) $G_p$ (düz), $U_e \le p$ olan ikililerden oluşur; $G_{p'}$, $p < U_e \le p'$ olan kesikli ikilileri ekler.
:::

::: proposition prop:gnp-monotone-coupling (Artan bir özelliğin olasılığı p ile büyür) {lean="none: a coupling with uniform variables, not in Mathlib's `binomialRandom` API"}
$(U_e)$, $[n]$'nin her $e$ ikilisi için bir tane olmak üzere, $[0, 1]$ üzerinde düzgün dağılımlı bağımsız rastgele değişkenler olsun ve $0 \le p \le 1$ için $G_p$, ayrıtları $\{e : U_e \le p\}$ olan çizge olsun.

1. Her $G_p$'nin dağılımı $G(n, p)$'nin dağılımıdır ve $p \le q$ için $G_p \subseteq G_q$ olur.
2. $Q$ artan ve $0 \le p \le q \le 1$ ise $\mathbb{P}_p(Q) \le \mathbb{P}_q(Q)$ olur.
3. $Q$ artan ve aşikâr olmayan bir özellik ve $0 \le p < q \le 1$ ise $\mathbb{P}_p(Q) < \mathbb{P}_q(Q)$ olur.
:::

::: proof
Madde 1. $\{U_e \le p\}$ olayları bağımsızdır ve olasılıkları $p$'dir; $U_e \le p \le q$ ise $U_e \le q$'dur.

Madde 2. $Q$ artan ve $G_p \subseteq G_q$ olduğundan $\{G_p \in Q\} \subseteq \{G_q \in Q\}$'dur. Dolayısıyla
$$ \mathbb{P}_q(Q) - \mathbb{P}_p(Q) = \mathbb{P}(G_q \in Q) - \mathbb{P}(G_p \in Q) = \mathbb{P}(G_p \notin Q, \ G_q \in Q) \ge 0 . $$ {#eq:gnp-coupling-gap}

Madde 3. Her $U_e$, $(p, q]$ içindeyse $G_p$ boş, $G_q$ tam çizgedir, dolayısıyla $G_p \notin Q$ ve $G_q \in Q$ olur. Demek ki @eq:gnp-coupling-gap eşitliğinin sağ tarafı en az $\mathbb{P}(U_e \in (p, q] \text{, her } e \text{ için}) = (q - p)^N > 0$'dır.
:::

Bu, bütün $G(n, p)$'lerin bir [[coupling|bağlaşımıdır]] (@def:coupling). $p$ büyürken ikililer düzgün dağılımlı rastgele bir sırada gelir ve $m$ gelişten sonraki çizge $G(n, m)$'dir: rastgele çizge süreci budur.

$p \mapsto \mathbb{P}_p(Q)$ fonksiyonu bir polinomdur:
$$ \mathbb{P}_p(Q) = \sum_{G \in Q} p^{e(G)} (1 - p)^{N - e(G)} . $$ {#eq:gnp-polynomial}
Aşikâr olmayan artan bir $Q$ için bu fonksiyon 0'dan 1'e gider ve kesin artandır, dolayısıyla $(0, 1)$ içinde $\mathbb{P}_{p^*}(Q) = 1/2$ olan tek bir $p^*$ vardır.

## Eşik fonksiyonları

::: definition def:gnp-threshold (Eşik fonksiyonu)
$Q = (Q_n)$ aşikâr olmayan artan bir özellik olsun. Değerleri $(0, 1)$ içinde olan bir $p^* = p^*(n)$ fonksiyonu, $[0, 1]$ içindeki her $p = p(n)$ dizisi için şunları sağlıyorsa ona $Q$ için bir **eşik fonksiyonu** (threshold function) denir:

1. $p / p^* \to 0$ ise $\mathbb{P}_p(Q_n) \to 0$ olur;
2. $p / p^* \to \infty$ ise $\mathbb{P}_p(Q_n) \to 1$ olur.
:::

::: lean def:gnp-threshold
:::

Bir eşik bir büyüklük mertebesidir: $p^*$ bir eşikse her $a > 0$ sabiti için $a p^*$ da bir eşiktir.

::: example ex:gnp-has-edge (Bir ayrıtı olma özelliği)
$Q$, “çizgenin en az bir ayrıtı vardır” özelliği olsun. O zaman $\mathbb{P}_p(Q) = 1 - (1 - p)^N$ ve
$$ 1 - e^{-pN} \le \mathbb{P}_p(Q) \le pN . $$
$pN \sim pn^2/2$ olduğundan $1/n^2$ bir eşiktir. $p = a / n^2$'de ayrıtların sayısı, @thm:poisson-limit gereğince dağılımda, beklenen değeri $a/2$ olan Poisson dağılımına yakınsar, dolayısıyla $\mathbb{P}_{a / n^2}(Q) \to 1 - e^{-a/2}$ olur. Olasılık bütün $p = \Theta(1/n^2)$ aralığı boyunca değişir.
:::

::: theorem thm:gnp-bollobas-thomason (Bollobás ve Thomason) {lean="none: rests on the coupling of prop:gnp-monotone-coupling"}
$Q$, $[n]$ üzerindeki çizgelerin aşikâr olmayan artan bir özelliği olsun ve $p^*$, $\mathbb{P}_{p^*}(Q) = 1/2$ olan değer olsun. $\omega \ge 1$ gerçek sayı ve $k = \lfloor \omega \rfloor$ olsun.

1. $p \le p^* / \omega$ ise $\mathbb{P}_p(Q) \le (\ln 2) / k$ olur.
2. $\omega p^* \le p \le 1$ ise $\mathbb{P}_p(Q) \ge 1 - 2^{-k}$ olur.

Dolayısıyla aşikâr olmayan artan bir $Q = (Q_n)$ dizisi için $p^*(n)$ fonksiyonu bir eşik fonksiyonudur.
:::

İspat, $G(n, p)$'nin $k$ bağımsız kopyasının birleşimini kullanır.

::: lemma lem:gnp-union (Bağımsız kopyaların birleşimi) {lean="none: rests on the coupling of prop:gnp-monotone-coupling"}
$Q$ artan, $k \ge 1$ bir tam sayı ve $0 \le p \le 1/k$ olsun. O zaman
$$ 1 - \mathbb{P}_{kp}(Q) \le \big( 1 - \mathbb{P}_p(Q) \big)^k . $$ {#eq:gnp-union}
:::

::: proof
$G$, $G(n, p)$'nin $G_1, \dots, G_k$ bağımsız kopyalarının birleşimi olsun. Bir ikili, öteki ikililerden bağımsız olarak, $(1 - p)^k$ olasılıkla $G$'nin ayrıtı değildir; dolayısıyla $G$, $p' = 1 - (1 - p)^k \le kp$ ile $G(n, p')$'dir.

$G \notin Q$ ise hiçbir $G_i \subseteq G$, $Q$ içinde değildir. Bağımsızlık gereğince
$$ 1 - \mathbb{P}_{p'}(Q) = \mathbb{P}(G \notin Q) \le \prod_{i = 1}^{k} \mathbb{P}(G_i \notin Q) = \big( 1 - \mathbb{P}_p(Q) \big)^k . $$
Sonra @prop:gnp-monotone-coupling gereğince $\mathbb{P}_{kp}(Q) \ge \mathbb{P}_{p'}(Q)$ olur.
:::

::: proof
@thm:gnp-bollobas-thomason teoreminin ispatı. Madde 1. @lem:gnp-union lemmasını $p$ yerine $p^* / k$'ye uygulayın. $\varepsilon = \mathbb{P}_{p^*/k}(Q)$ ile lemma $1/2 \le (1 - \varepsilon)^k$ verir, dolayısıyla $1 - e^{-x} \le x$ gereğince
$$ \varepsilon \le 1 - 2^{-1/k} = 1 - e^{-(\ln 2)/k} \le \frac{\ln 2}{k} , $$
ve $p \le p^* / \omega \le p^* / k$ eşitsizliği $\mathbb{P}_p(Q) \le \varepsilon$ verir.

Madde 2. $k p^* \le 1$ olduğundan @lem:gnp-union, $p^*$'da $1 - \mathbb{P}_{kp^*}(Q) \le 2^{-k}$ verir; $p \ge k p^*$ da iddiayı verir.

Son iddia için 1. maddede $\omega = p^* / p$, 2. maddede $\omega = p / p^*$ alın; $p = 0$ durumunu $\mathbb{P}_0(Q_n) = 0$ karşılar.
:::

Teorem, $\mathbb{P}_p(Q)$'nun $p^*$ yakınında ne kadar hızlı değiştiğini söylemez: “bir ayrıtı vardır” için değişim $p = \Theta(p^*)$ boyunca, bağlantılılık için $o(p^*)$ boyunca olur (@sec:gnp-connectivity). İspat, sonlu bir kümenin alt kümelerinden oluşan her artan aile için işler.

## Bir simülasyonda görülen eşikler

Bağlaşımla, $U_e$'leri bir kez çekin ve $G_p$'nin özelliğe sahip olduğu en küçük $p$'yi, yani özelliğin ulaşma zamanını kaydedin. @fig:gnp-thresholds, 200 denemeden ulaşma zamanı en çok $p$ olanların oranlarını gösteriyor.

::: figure fig:gnp-thresholds {fig=d4-gnp-thresholds width=1}
$G(200, p)$'nin bir üçgen içermesi, bir $K_4$ içermesi ve bağlantılı olması olasılıkları, logaritmik bir eksen üzerinde (200 deneme, tohum 2026). En dik olan bağlantılılıktır. İşaretler $1/n$'yi ve $\ln n / n$'yi gösterir.
:::

Daha basit bir yöntem, $p$ değerlerinden oluşan bir ızgara üzerinde yeni çizgeler örnekler.

::: algorithm alg:gnp-threshold-scan (Bir özelliğin olasılığını kestirme)
1. $p_1, \dots, p_r$ değerlerinden oluşan bir liste, bir $T$ deneme sayısı ve $Q$ özelliği için bir test alın
2. her $i$ için @alg:gnp-sample ile $G(n, p_i)$'den $T$ bağımsız çizge çekin ve testi geçen çizgeleri sayın
3. bu sayımların oranlarını $\mathbb{P}_{p_i}(Q)$'nun kestirimleri olarak döndürün
:::

```go file=examples/D4/gnp/gnp.go region=scan
out := make([]float64, len(ps))
for i, p := range ps {
    hits := 0
    for t := 0; t < trials; t++ {
        if has(n, Sample(n, p, rng)) {
            hits++
        }
    }
    out[i] = float64(hits) / float64(trials)
}
```

Her kestirimin standart sapması en çok $1/(2\sqrt{T})$'dir; bu, $T = 1000$ için yaklaşık $0.016$'dır.

::: check chk:gnp-monotone
1. “Çizgenin derecesi 0 olan bir köşesi vardır” özelliği artan mıdır, azalan mıdır, yoksa ikisi de değil midir? Ya “çizgenin derecesi tam olarak 1 olan bir köşesi vardır” özelliği?
2. $n = 3$ ile @prop:gnp-monotone-coupling önermesindeki bağlaşımda, $G_{1/2}$'nin boş ve $G_{3/4}$'ün bir üçgen olması olasılığını bulun.
3. Aşikâr olmayan artan bir $Q$ için $p^* = 0.01$'de $\mathbb{P}_{p^*}(Q) = 1/2$'dir. @thm:gnp-bollobas-thomason, $\mathbb{P}_{0.05}(Q)$ için hangi alt sınırı verir?
:::
