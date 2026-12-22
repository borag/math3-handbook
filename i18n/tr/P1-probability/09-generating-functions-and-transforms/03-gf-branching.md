---
title: Dallanma süreçleri
source: content/P1-probability/09-generating-functions-and-transforms/03-gf-branching.md
source_hash: "978bdeb6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki soyadı örneğine dönelim. Bir adamın $\xi$ oğlu vardır ve $\mathbb{P}(\xi = 0) = \frac14$, $\mathbb{P}(\xi = 1) = \frac14$, $\mathbb{P}(\xi = 2) = \frac12$. Her oğlun oğulları aynı dağılıma uyar ve başka herkesten bağımsızdır. Ortalama olarak bir adamın $\frac14 + 2 \cdot \frac12 = 1.25$ oğlu vardır, bu yüzden bir kuşağın ortalama büyüklüğü $1.25^n$ gibi artar. Yine de @fig:gf-branching-tree içindeki aile hemen sönebilirdi: $\frac14$ olasılıkla ilk adamın hiç oğlu olmaz. Soyadının bir an gelip sönme olasılığı nedir? Aynı model, bölünen ya da ölen hücreleri, zincirleme tepkimedeki nötronları ve her okuyucunun rastgele sayıda arkadaşına ilettiği bir iletiyi anlatır.

## Model

::: definition def:branching-process (Dallanma süreci)
$(p_k)_{k \ge 0}$, $\{0, 1, 2, \ldots\}$ üzerinde bir olasılık kütle fonksiyonu olsun. Buna yavru dağılımı diyelim ve olasılık üreten fonksiyonu $G$ olsun. $n \ge 0$ ve $i \ge 1$ için $\xi_{n,i}$, bu dağılıma uyan bağımsız rastgele değişkenler olsun. $Z_0 = 1$ alın ve $Z_n = 0$ ise $Z_{n+1} = 0$ olmak üzere şunu tanımlayın:
$$ Z_{n+1} = \xi_{n,1} + \xi_{n,2} + \cdots + \xi_{n, Z_n} , \qquad n \ge 0 , $$
$Z_0, Z_1, Z_2, \ldots$ dizisine **dallanma süreci** (branching process) denir. Galton-Watson süreci de denir. Şu sayıya **tükenme olasılığı** (extinction probability) denir:
$$ q = \mathbb{P}(Z_n = 0 \text{ şu değerlerden biri için: } n) . $$
:::

::: lean def:branching-process
:::

Burada $Z_n$, $n$'inci kuşağın büyüklüğüdür ve $\xi_{n,i}$, $n$'inci kuşağın $i$'inci üyesinin çocuk sayısıdır. Ortalama çocuk sayısını $\mu = \sum_k k p_k$ ile yazarız. Bu değer $+\infty$ da olabilir.

$Z_{n+1}$ rastgele bir toplamdır. Terim sayısı $Z_n$ yalnızca $m < n$ olan $\xi_{m,i}$ değişkenlerine bağlıdır, bu yüzden $\xi_{n,1}, \xi_{n,2}, \ldots$ terimlerinden bağımsızdır. Böylece @prop:gf-random-sum, $N = Z_n$ ile uygulanır ve $G_{Z_{n+1}}(s) = G_{Z_n}(G(s))$ verir. $G_{Z_0}(s) = s$ olduğundan tümevarım bir sonraki önermeyi verir.

::: proposition prop:gf-generation-pgf (Bir kuşağın olasılık üreten fonksiyonu)
$G_n$, $G$'nin $n$'inci yinelemesi olsun: $G_0(s) = s$ ve $G_{n+1}(s) = G_n(G(s))$. O zaman her $n$ için $G_{Z_n} = G_n$ olur ve ayrıca $G_{n+1} = G(G_n)$ olur. $\mu < \infty$ ise $\mathbb{E}[Z_n] = \mu^n$ olur.
:::

::: proof
İlk iddia yukarıdaki tümevarımdır. Fonksiyonların bileşkesi birleşmelidir, bu yüzden $n + 1$ çarpanlı $G \circ G \circ \cdots \circ G$ yinelemesi hem $G_n \circ G$ hem de $G \circ G_n$ olur. Ortalama için @prop:gf-random-sum ve Wald özdeşliği (@thm:wald-identity) $\mathbb{E}[Z_{n+1}] = \mathbb{E}[Z_n] \, \mu$ verir ve $\mathbb{E}[Z_0] = 1$'dir.
:::

::: lean prop:gf-generation-pgf
:::

## Tükenme olasılığı

$Z_n = 0$ olduğunda sonraki bütün kuşaklar boştur. Bu yüzden $\{Z_n = 0\}$ olayları $n$ ile artar ve birleşimleri tükenme olayıdır. Olasılığın sürekliliği gereğince (@thm:continuity-of-probability) şu bulunur:
$$ q = \lim_{n \to \infty} \mathbb{P}(Z_n = 0) = \lim_{n \to \infty} G_n(0) . $$
$q_n = G_n(0)$ yazın; bu, ailenin $n$'inci kuşağa kadar tükenmiş olma olasılığıdır. O zaman $q_0 = 0$ ve $q_{n+1} = G(G_n(0)) = G(q_n)$ olur. Yani $q_n$ sayıları, $G$'nin 0'dan başlayan yinelemesinden gelir.

::: example ex:gf-extinction-example (Örnek: en çok iki oğlu olan bir aile)
Açılıştaki dağılım için $G(s) = \frac14 + \frac14 s + \frac12 s^2$ olur. Yineleme şunu verir:
$$ q_1 = 0.25, \quad q_2 = 0.3438, \quad q_3 = 0.3950, \quad q_4 = 0.4268, \quad q_5 = 0.4478, \quad \ldots $$
Sayılar artıyor ve $\frac12$'ye yaklaşıyor gibi görünüyor. $G$'nin sabit noktaları $\frac14 + \frac14 s + \frac12 s^2 = s$ denkleminin, yani $2s^2 - 3s + 1 = 0$ denkleminin çözümleridir. Buradan $s = \frac12$ ya da $s = 1$ bulunur. Bir sonraki teorem $q$'nun küçük olan olduğunu gösterir: soyadı $\frac12$ olasılıkla söner.
:::

@fig:gf-extinction-fixed-point yinelemeyi çizer. Her adım $G$'nin grafiğine çıkar ve köşegene geçer. Adımlar, grafiğin köşegenle ilk buluştuğu noktada durur.

::: figure fig:gf-extinction-fixed-point {fig=p1-extinction-fixed-point width=1}
Sabit nokta olarak tükenme olasılığı. (a) $G(s) = \frac14 + \frac14 s + \frac12 s^2$ olasılık üreten fonksiyonu ve köşegen. $s = 0$'dan başlayan merdiven $q_1 = G(0)$, $q_2 = G(q_1)$ ve benzerlerini verir ve en küçük sabit nokta $q = \frac12$'ye tırmanır. (b) Üç Poisson yavru dağılımı için $q_n = \mathbb{P}(Z_n = 0)$ sayıları. 0.8 ve 1 ortalamaları için sayılar 1'e yakınsar; ortalama 1 iken yavaş yakınsar. 1.5 ortalaması için $q \approx 0.417$ değerine yakınsar.
:::

::: theorem thm:extinction-probability (Tükenme olasılığı)
$Z_0, Z_1, \ldots$, yavru olasılık üreten fonksiyonu $G$ ve ortalaması $\mu \in [0, \infty]$ olan bir dallanma süreci olsun ve $p_1 < 1$ olsun.

1. Tükenme olasılığı $q$, $[0, 1]$ içinde $G(s) = s$ denkleminin en küçük çözümüdür.
2. $\mu \le 1$ ise $q = 1$, $\mu > 1$ ise $q < 1$ olur.
:::

::: proof
Madde 1. $q_n$ sayıları artarak $q$'ya yakınsar ve $G$, $[0, 1]$ üzerinde süreklidir (@prop:gf-pgf-properties). Böylece $q = \lim q_{n+1} = \lim G(q_n) = G(q)$ olur ve $q$ bir sabit noktadır. $r \in [0, 1]$ herhangi bir sabit nokta olsun. O zaman $q_0 = 0 \le r$ olur. $q_n \le r$ ise $G$ artan olduğundan $q_{n+1} = G(q_n) \le G(r) = r$ olur. Tümevarımla her $n$ için $q_n \le r$ olur, yani $q \le r$.

Madde 2. $[0, 1]$ üzerinde $h(s) = G(s) - s$ olsun; böylece $h(1) = 0$ ve $h(0) = p_0 \ge 0$ olur. $G$'nin sabit noktaları $h$'nin sıfırlarıdır.

Önce $p_0 + p_1 = 1$ olsun. O zaman $G(s) = p_0 + p_1 s$ ve $\mu = p_1 < 1$ olur. $p_0 = 1 - p_1 > 0$ olduğundan $p_0 + p_1 s = s$ denkleminin tek çözümü $s = 1$'dir. Yani $q = 1$.

Şimdi bir $k \ge 2$ için $p_k > 0$ olsun. O zaman $0 < s < 1$ için $G''(s) > 0$ olur; dolayısıyla $G'$, $[0, 1)$ üzerinde kesin artandır ve $s \to 1$ iken $G'(s)$ artarak $\mu$'ye yakınsar (@prop:gf-pgf-moments). $h$ fonksiyonu $[0, 1]$ üzerinde sürekli, $(0, 1)$ üzerinde türevlenebilirdir ve $h' = G' - 1$ olur.

$\mu \le 1$ olsun ve $0 \le s < 1$ alalım. Ortalama değer teoremine (@thm:mean-value) göre $h(1) - h(s) = h'(c)(1 - s)$ olacak şekilde bir $c \in (s, 1)$ vardır. Burada $G'(c) < \mu \le 1$ olduğundan $h'(c) < 0$ ve $h(s) > h(1) = 0$ olur. Yani $h$'nin $[0, 1)$ içinde sıfırı yoktur ve $q = 1$.

$\mu > 1$ olsun. $G'(s_0) > 1$ olan bir $s_0 < 1$ seçin ve $s_0 < s < 1$ alın. Ortalama değer teoremi, $h(1) - h(s) = h'(c)(1 - s)$ olacak şekilde bir $c \in (s, 1)$ verir ve $h'(c) > G'(s_0) - 1 > 0$ olur. Yani $h(s) < 0$. $h(0) \ge 0$ olduğundan ara değer teoremi (@thm:intermediate-value), $h$'nin $[0, s]$ içinde bir sıfırını verir. Böylece $G$'nin 1'in altında bir sabit noktası vardır ve madde 1 gereğince $q < 1$ olur.
:::

::: lean thm:extinction-probability
:::

$p_1 = 1$ durumu basit olduğu için dışarıda bırakıldı: her adamın tek bir oğlu vardır, her $n$ için $Z_n = 1$ olur ve $\mu = 1$ olduğu hâlde $q = 0$ olur. Açılıştaki dağılım için $\mu = 1.25 > 1$ ve teorem $q = \frac12$ olduğunu doğrular.

## Simülasyon

Teorem simülasyonla test edilebilir. Süreci çok kez çalıştırır ve sönen çalıştırmaları sayarız. Bir çalıştırma sonsuza kadar süremez, bu yüzden onu $n$ kuşak sonra ya da kuşak $M$ büyüklüğüne ulaşınca daha erken durdururuz. Büyük bir kuşağın sönmesi olası değildir: $M$ kolun her biri bağımsız olarak söner, yani olasılık $q^M$'dir.

::: algorithm alg:branching (Bir dallanma sürecinin tükenme sıklığı)
1. girdi: $p_0, \ldots, p_m$ yavru dağılımı, $n$ kuşak sayısı, $M$ üst sınırı ve $N$ çalıştırma sayısı
2. $e = 0$ olsun
3. $N$ kez tekrarlayın
4. | $z = 1$ olsun
5. | $g = 1, \ldots, n$ için, $0 < z < M$ olduğu sürece
6. | | yavru dağılımından $z$ değer çekin ve $z$'yi bunların toplamına eşitleyin
7. | $z = 0$ ise $e$'ye 1 ekleyin
8. $e / N$ değerini, yani sönen çalıştırmaların oranını döndürün
:::

::: lean alg:branching
:::

Go sürümü her değeri ters çevirmeyle çeker: bir düzgün sayıyı dağılımın $p_0, p_0 + p_1, \ldots$ kısmi toplamlarıyla karşılaştırır.

```go file=examples/P1/branching/branching.go region=simulate
z := 1
for g := 1; g <= gens && z > 0 && z < maxSize; g++ {
    next := 0
    for i := 0; i < z; i++ {
        next += p.Draw(rng) // the children of member i
    }
    z = next
}
if z == 0 {
    extinct++
}
```

Paket ayrıca $q$'yu, $q_0 = 0$'dan başlayan $q_{k+1} = G(q_k)$ dizisinin limiti olarak hesaplar. Açılıştaki dağılım için $n = 100$, $M = 1000$ ve $N = 10000$ çalıştırmayla sönen çalıştırmaların oranı 0.5026'dır; $q = \frac12$ ile karşılaştırın. @exr:gf-branching-compute, bunu başka dağılımlar için çalıştırmanızı ister.

::: pitfall pit:gf-critical (1 ortalaması bir nüfusu kararlı tutmaz)
Her üyenin ortalama bir çocuğu varsa her $n$ için $\mathbb{E}[Z_n] = 1$ olur. Nüfusun ilk büyüklüğüne yakın kalacağı sonucuna varmak çekicidir. Ama @thm:extinction-probability gereğince $p_1 < 1$ ise nüfus 1 olasılıkla söner. Ortalama 1 kalır, çünkü hayatta kalan seyrek aileler büyür.
:::

::: check chk:gf-branching
1. Her hücre $\frac12$ olasılıkla iki hücreye bölünür ve $\frac12$ olasılıkla ölür. $\mu$'yu ve tükenme olasılığını bulun.
2. Yavru dağılımı $\operatorname{Bin}(2, \frac34)$. Tükenme olasılığını bulun.
3. Bir süreç bir üyeyle değil üç üyeyle başlıyor ve her üye aynı yavru dağılımıyla kendi bağımsız ailesini başlatıyor. Tükenme olasılığı neden $q^3$'tür?
:::
