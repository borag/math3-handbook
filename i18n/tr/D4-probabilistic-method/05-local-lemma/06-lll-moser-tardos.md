---
title: "Moser ve Tardos algoritması"
source: content/D4-probabilistic-method/05-local-lemma/06-lll-moser-tardos.md
source_hash: "a2814df9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:lll-product sınırı çoğu zaman olayların $n$ sayısına göre üstel olarak küçüktür. İyi bir noktanın olasılığı bu kadar küçükse, başarıya kadar yapılan rastgele denemeler ortalama olarak üstel uzunlukta sürer. J. Beck 1991'de, lemmanınkinden daha güçlü bir koşul altında ilk hızlı algoritmayı verdi [@beck1991]. 2010'da R. A. Moser ve G. Tardos, doğrudan @thm:lll-general teoreminin koşulu altında çalışan bir algoritma buldu [@mosertardos2010].

## Yeniden örnekleme algoritması

Algoritma @lem:lll-variables lemmasının ortamında çalışır: olaylar bağımsız değişkenlere bağlıdır.

::: definition def:lll-resampling (Yeniden örnekleme algoritmasının ortamı) {lean="none: the resampling algorithm is a random process, which is not modeled"}
$X_1, \dots, X_m$, her biri sonlu sayıda değer alan bağımsız rastgele değişkenler olsun. Her $i \in [n]$ için $S_i \subseteq [m]$ boş olmasın ve $A_i$, $v \in S_i$ olan $X_v$'lerin belirlediği bir olay olsun. $\Gamma(i)$, $S_j \cap S_i \ne \emptyset$ olan $j \ne i$'lerin kümesi olsun. **Moser-Tardos algoritması** (Moser-Tardos algorithm), ya da yeniden örnekleme algoritması, aşağıdaki @alg:lll-resample algoritmasıdır. Onun 2. adımından her geçiş, seçilen olayın bir yeniden örneklemesidir.
:::

::: algorithm alg:lll-resample (Yeniden örnekleme algoritması)
1. her $X_v$'yi kendi dağılımından, bağımsız olarak çekin
2. gerçekleşen bir $A_i$ olduğu sürece, böyle bir $i$'yi sabit bir kuralla seçin ve $v \in S_i$ olan $X_v$'lerin yeni değerlerini kendi dağılımlarından, önceki bütün çekilişlerden bağımsız olarak çekin
3. $X_1, \dots, X_m$'nin değerlerini döndürün
:::

Kural, çalıştırmanın geçmişine bakabilir; program, listesinde ilk gelen olayı alır. @alg:lll-hypergraph-coloring ve @alg:lll-ksat, ayrıtların ve tümcelerin durumlarıdır. Programda değişkenler $\{0, \dots, q - 1\}$ üzerinde düzgün dağılımlıdır ve `maxSteps`, çok uzun süren bir çalıştırmayı durdurur.

```go file=examples/D4/locallemma/locallemma.go region=resample
x := make([]int, n)
for v := range x {
    x[v] = rng.IntN(q)
}
steps := 0
for {
    bad := -1
    for i, e := range events {
        if e.Holds(x) {
            bad = i // the first event that holds
            break
        }
    }
    if bad < 0 {
        return x, steps, true
    }
    if steps >= maxSteps {
        return x, steps, false
    }
    for _, v := range events[bad].Vars {
        x[v] = rng.IntN(q) // a new value, independent of the past
    }
    steps++
}
```

@fig:lll-resampling, @alg:lll-ksat algoritmasının dört tümceli bir 3-SAT formülü üzerindeki bir çalıştırmasını gösterir.

::: figure fig:lll-resampling {fig=d4-lll-resampling width=0.8}
$C_1 = x_1 \lor x_2 \lor \neg x_3$, $C_2 = \neg x_2 \lor x_3 \lor x_4$, $C_3 = x_3 \lor \neg x_4 \lor x_5$, $C_4 = \neg x_1 \lor \neg x_3 \lor \neg x_5$ formülü üzerinde yeniden örnekleme algoritması (@alg:lll-ksat, tohum 1). $t$ satırı, $t$ yeniden örneklemeden sonraki atamadır; ihlal edilen ilk tümce sağdadır. Kutular, yeniden çekilen değerleri işaretler. $C_1$, $C_4$, $C_2$ ve $C_1$'in 4 yeniden örneklemesinden sonra $0, 1, 1, 1, 1$ ataması bütün tümceleri sağlar.
:::

@fig:lll-resampling içindeki dört tümcenin hepsi $x_3$'ü içerir, bu yüzden $d = 3$ ve $e \cdot 2^{-3} \cdot 4 \approx 1.36 > 1$ olur. Aşağıdaki teorem uygulanmaz, ama çalıştırma yine de sona erer. Teorem, koşulun sağlandığı her çalıştırmanın beklenen uzunluğunu sınırlar.

::: theorem thm:lll-moser-tardos (Moser ve Tardos) {lean="none: rests on def:lll-resampling"}
@def:lll-resampling ortamında, $[0, 1)$'deki $x_1, \dots, x_n$ sayıları @eq:lll-general koşulunu sağlasın. O zaman her $i$ için $A_i$'nin yeniden örneklemelerinin beklenen sayısı en çok $x_i/(1 - x_i)$'dir. Demek ki bütün yeniden örneklemelerin beklenen sayısı en çok
$$ \sum_{i=1}^{n} \frac{x_i}{1 - x_i} , $$ {#eq:lll-moser-tardos}
değerindedir, algoritma 1 olasılıkla durur ve çıktısı bütün $A_i$ olaylarından kaçınır.
:::

@cor:lll-symmetric sonucunun $d \ge 1$ olan simetrik durumunda $x_i = 1/(d + 1)$ ağırlıkları $n/d$ sınırını verir. @ex:lll-ring-weights örneğindeki halka için sınır $8 \cdot (1/3)/(2/3) = 4$'tür. İspat, her yeniden örneklemenin neden yapıldığını kaydeder.

## Tanık ağaçları

Algoritmayı çalıştırın ve $C(t)$, $t = 1, 2, \dots$ adımında yeniden örneklenen olay olsun. $C(1), C(2), \dots$ dizisi, çalıştırmanın günlüğüdür. $j \in \Gamma(i) \cup \{i\}$ olduğunda $A_i$ ve $A_j$'ye yakın deyin.

::: definition def:lll-witness-tree (Tanık ağacı) {lean="none: rests on runs of the resampling algorithm"}
$t$, bir çalıştırmanın bir adımı olsun. $\tau(t)$ tanık ağacı, köşeleri etiket olarak olaylar taşıyan bir [[rooted-tree|köklü ağaçtır]]. Etiketi $C(t)$ olan bir kökle başlar. Sonra sırayla $s = t - 1, t - 2, \dots, 1$ alın. Ağacın, etiketi $C(s)$'ye yakın olan bir köşesi varsa, böyle köşelerden derinliği en büyük olana (birden çoksa sabit bir sırada ilkine) $C(s)$ etiketli bir çocuk ekleyin. Yoksa $s$ adımını atlayın.
:::

::: example ex:lll-witness (Bir tanık ağacı)
@fig:lll-witness-tree içinde $A_1, \dots, A_4$ olayları $\{x_i, x_{i+1}\}$ değişkenlerine bağlıdır, bu yüzden $|i - j| \le 1$ olduğunda $A_i$ ve $A_j$ yakındır. Günlük $A_1, A_3, A_2, A_4, A_1, A_2, A_1, A_3$'tür. $\tau(8)$ ağacının kökü $A_3$'tür. Adım 7, $A_3$'e yakın olmayan $A_1$'i yeniden örnekler, bu yüzden atlanır. Adım 6, kökün altına $A_2$'yi; adım 5, bu $A_2$'nin altına $A_1$'i ekler. Adım 4, $A_4$'e yakın tek köşe olan kökün altına $A_4$'ü ekler. Adım 3, $A_2$'yi derinlik 3'te, ona yakın en derin köşe olan $A_1$'in altına ekler. Adım 2 ve adım 1, bu $A_2$'nin altına, derinlik 4'te $A_3$'ü ve $A_1$'i ekler.
:::

::: figure fig:lll-witness-tree {fig=d4-lll-witness-tree width=1}
(a) $A_i$'nin $x_i$'ye ve $x_{i+1}$'e bağlı olduğu $A_1, \dots, A_4$ olaylarının 8 yeniden örneklemesinin günlüğü. Adım 7 (gri), $\tau(8)$'de atlanır. (b) $\tau(8)$ tanık ağacı; her köşenin adımı solundadır. Derinliği 4'tür ve aynı derinlikteki iki köşenin etiketlerinin ortak değişkeni yoktur.
:::

@def:lll-witness-tree tanımından iki olgu çıkar.

1. Farklı $s < t$ adımlarının tanık ağaçları farklıdır. $C(s) \ne C(t)$ ise kökler farklıdır. $C(s) = C(t) = A_i$ ise, $A_i$'nin $t$ adımına kadarki her yeniden örneklemesi $\tau(t)$'nin köküne yakındır, bu yüzden bir köşe alır. Demek ki $\tau(t)$'nin $A_i$ etiketli köşelerinin sayısı $\tau(s)$'ninkinden büyüktür.
2. Aynı derinlikteki iki köşenin etiketleri yakın değildir. İkisinden sonra gelen eklendiğinde öteki zaten ağaçtaydı ve yakın bir etiket yeni köşeyi daha derine koyardı.

2\. olgu gereğince bir köşenin çocuklarının etiketleri farklıdır, bu yüzden bir tanık ağacı, çocukların sırası farkıyla, etiketleriyle belirlenir. Etiketli bir köklü ağaca, her köşenin çocuklarının etiketleri birbirinden farklı ve hepsi o köşenin etiketine yakın olduğunda *uygun ağaç* deyin. Her tanık ağacı bir uygun ağaçtır. Bir $t$ için $\tau = \tau(t)$ olduğunda $\tau$ uygun ağacının günlükte ortaya çıktığını söyleriz.

::: lemma lem:lll-witness-tree (Bir tanık ağacının olasılığı) {lean="none: rests on def:lll-witness-tree"}
Her $\tau$ uygun ağacı için
$$ \mathbb{P}(\tau \text{ günlükte ortaya çıkar}) \le \prod_{u \in \tau} \mathbb{P}(A_{[u]}) , $$
olur; burada $A_{[u]}$, $u$ köşesinin etiketidir.
:::

::: proof
Rastgeleliği önceden çekin. Her $X_v$ değişkeni için, $X_v$'nin dağılımına sahip ve hepsi bağımsız olan $X_v^{(0)}, X_v^{(1)}, \dots$ bağımsız kopyalarını alın. Algoritma başlangıçta $X_v^{(0)}$'ı, $v$'nin yer aldığı $r$ numaralı yeniden örneklemede de $X_v^{(r)}$'yi kullansın. Her yeni değer geçmişten bağımsız olduğundan çalıştırmanın dağılımı öncekiyle aynıdır.

$\tau = \tau(t)$ olduğunu varsayalım ve $u$, $\tau$'nun $s$ adımı için eklenen, etiketi $A_i = C(s)$ olan bir köşesi olsun. $v \in S_i$ olsun. $v$ değişkenine bağlı bir olayı yeniden örnekleyen bir $s' < s$ adımının etiketi $A_i$'ye yakındır. $s'$ işlendiğinde $u$ ağaçtaydı, bu yüzden $s'$, $u$'dan daha derin bir köşe aldı. Tersine, $u$'dan daha derin olan ve etiketi $v$'yi içeren bir $w$ köşesi $u$'dan sonra eklenmiştir, çünkü aksi hâlde en büyük derinlik kuralı $u$'yu $w$'nin altına koyardı. Demek ki $w$, $s$'den önceki bir adımdan gelir. Dolayısıyla $s$ adımında $v$ değişkeninin değeri $X_v^{(r)}$'dir; burada $r = r(u, v)$, $\tau$'nun, $u$'dan daha derin olan ve etiketi $v$'yi içeren köşelerinin sayısıdır. Bu sayı yalnızca $\tau$'ya bağlıdır.

$E_u$, $v \in S_i$ olan her $X_v$, $X_v^{(r(u, v))}$ değerini aldığında $A_i$'nin gerçekleşmesi olayı olsun. O zaman $\tau = \tau(t)$ olması, her $E_u$'nun gerçekleşmesini gerektirir, çünkü $A_i$, $s$ adımında gerçekleşmişti. $E_u$ olayının olasılığı $\mathbb{P}(A_i)$'dir. Etiketlerinin ortak bir $v$ değişkeni olan iki köşe, 2. olgu gereğince farklı derinliklerdedir ve $r(\cdot, v)$'nin değeri daha derin olanda daha küçüktür. Demek ki farklı köşeler farklı kopyalar kullanır, $E_u$ olayları karşılıklı bağımsızdır ve
$$ \mathbb{P}(\tau \text{ ortaya çıkar}) \le \mathbb{P}\Big( \bigcap_{u \in \tau} E_u \Big) = \prod_{u \in \tau} \mathbb{P}(A_{[u]}) . \qquad \square $$
:::

## Teoremin ispatı

::: proof
$N_i$, $A_i$'nin yeniden örneklemelerinin sayısı olsun. 1. olgu gereğince $N_i$, günlükte ortaya çıkan ve kök etiketi $A_i$ olan farklı uygun ağaçların sayısıdır. $T_i$, kök etiketi $A_i$ olan uygun ağaçların kümesi olsun. $x'_j = x_j \prod_{l \in \Gamma(j)} (1 - x_l)$ yazın; o zaman $\mathbb{P}(A_j) \le x'_j$ olur. @lem:lll-witness-tree gereğince
$$ \mathbb{E} N_i = \sum_{\tau \in T_i} \mathbb{P}(\tau \text{ ortaya çıkar}) \le \sum_{\tau \in T_i} \prod_{u \in \tau} x'_{[u]} . $$
$x_i = 0$ ise $x'_i = 0$ ve $\mathbb{E} N_i = 0$ olur. $x_i > 0$ olsun.

Toplamı sınırlamak için, bir [[branching-process|dallanma süreci]] olarak rastgele bir ağaç büyütün. $A_i$ etiketli bir kökle başlayın. $A_j$ etiketli her köşe, her $l \in \Gamma(j) \cup \{j\}$ için, bağımsız olarak, $x_l$ olasılıkla $A_l$ etiketli bir çocuk alır. $\tau \in T_i$'yi sabitleyin. Etiketi $A_j$ ve çocuk etiketlerinin kümesi $W_u$ olan bir $u$ köşesinin tam olarak bu çocukları alması olasılığı şudur:
$$ \prod_{l \in W_u} x_l \prod_{l \in (\Gamma(j) \cup \{j\}) \setminus W_u} (1 - x_l) = \prod_{l \in W_u} \frac{x_l}{1 - x_l} \cdot (1 - x_j) \prod_{l \in \Gamma(j)} (1 - x_l) . $$
$\tau$'nun bütün $u$ köşeleri üzerinden çarpın. Kökten başka her köşe bir kez çocuktur, bu yüzden sürecin $\tau$'yu vermesi olasılığı şudur:
$$ p_\tau = \frac{1 - x_i}{x_i} \prod_{u \in \tau} x'_{[u]} . $$
“Süreç $\tau$'yu verir” olayları farklı $\tau$'lar için ayrıktır, bu yüzden $\sum_{\tau \in T_i} p_\tau \le 1$ olur. Dolayısıyla
$$ \mathbb{E} N_i \le \frac{x_i}{1 - x_i} \sum_{\tau \in T_i} p_\tau \le \frac{x_i}{1 - x_i} . $$
$i$ üzerinden toplamak @eq:lll-moser-tardos sınırını verir. Yeniden örneklemelerin toplam sayısının beklenen değeri sonludur, bu yüzden bu sayı 1 olasılıkla sonludur. Çalıştırma yalnızca hiçbir $A_i$ gerçekleşmediğinde durur.
:::

Teorem, değişkenler ortamında, bütün olaylardan kaçınan bir noktanın var olduğunun ikinci bir ispatını verir. @thm:lll-general değişken gerektirmez ve olasılık için @eq:lll-product alt sınırını verir. @fig:lll-resample-count, sınırı rastgele hiperçizgeler üzerindeki yeniden örneklemelerin ortalama sayısıyla karşılaştırır.

::: figure fig:lll-resample-count {fig=d4-lll-resample-count width=1}
@alg:lll-hypergraph-coloring algoritmasının 100 çalıştırmadaki (tohumlar 1-100) yeniden örneklemelerinin ortalama sayısı. Her $m = 100, 200, 400, 800, 1600$ için, $2m$ köşe üzerinde $m$ ayrıtlı ve her köşesi en çok 6 ayrıtta olan bir rastgele 8-düzgün hiperçizge (tohum $m$) vardır. Her ayrıt $d \le 40$ başka ayrıtla kesişir, bu yüzden $e \cdot 2^{-7} (d + 1) \le 1$ olur. Düz çizgi, $d = 34, 36, 38, 39, 40$ ile @thm:lll-moser-tardos teoreminin $m/d$ sınırıdır. Kesikli çizgi, başlangıçtaki tek renkli ayrıtların beklenen sayısı olan $m \cdot 2^{-7}$'dir. Ortalamalar 0.90, 1.55, 3.21, 6.48 ve 13.35'tir.
:::

@fig:lll-resample-count içinde ortalamalar, başlangıçtaki kötü ayrıtların sayısına yakındır: kötü ayrıtların çoğunu bir yeniden örnekleme onarır. $m/d$ sınırı bunun yaklaşık üç katıdır.

::: check chk:lll-moser-tardos
1. Bir hiperçizge $d = 20$ ile @eq:lll-property-b koşulunu sağlar ve 5000 ayrıtı vardır. @thm:lll-moser-tardos, yeniden örneklemelerin beklenen sayısı hakkında ne söyler?
2. @ex:lll-witness örneğinde $C(7)$'yi $A_4$ olarak değiştirin. Adım 7, $\tau(8)$'de nereye gider?
3. Bir tanık ağacının aynı derinlikteki iki köşesinin etiketleri neden farklıdır?
:::
