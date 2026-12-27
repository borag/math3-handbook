---
title: En küçük çevreli bir küme
source: content/N20-geometric-measure-theory/06-finite-perimeter/09-fper-existence.md
source_hash: "f53fa424"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tel kapalı bir eğridir ve onu geren bir sabun zarı küçük alanlı olmaya çalışır. Bu türden bir soruyu kümeler için soruyoruz. Bir kümeyi açık bir $A$ kümesinin dışında sabit tutalım. $A$'nın içini, çevre olabildiğince küçük olacak şekilde nasıl doldurabiliriz? Kompaktlık ve alttan yarı süreklilik ile varlık ispatı kısadır.

## Varlık

$A \subset \mathbb{R}^n$ açık ve sınırlı olsun, $E_0$ da $\mathbb{R}^n$ içinde yerel sonlu çevreli olsun. $E_0$ kümesi *veri*dir. $\mathcal{A}$, $A$ dışında $E_0$ ile uyuşan, yani $|(E \Delta E_0) \setminus A| = 0$ olan bütün ölçülebilir $E$ kümelerinin sınıfı olsun. Sınırın hangi parçasını sayarız? $P(E; A)$ çevresi kötü bir seçimdir. $E_0 \setminus A$ kümesi için $P(E_0 \setminus A; A) = 0$ olur ve bu kümenin $\partial A$ üzerindeki sınırı sayılmaz. $\partial A$ üzerindeki bir sıçramanın bir maliyeti olmalıdır. Bu yüzden çevreyi daha büyük bir açık $U$ kümesinde sayarız.

::: theorem thm:fper-plateau (En küçük çevreli kümeler)
$U$, $\overline{A} \subset U$ olan sınırlı bir açık küme olsun.

1. Öyle bir $E \in \mathcal{A}$ kümesi vardır ki bütün $F \in \mathcal{A}$ için $P(E; U) \le P(F; U)$ olur.
2. Bu özelliği taşıyan kümeler, $\overline{A}$'yı içeren her sınırlı açık $U$ kümesi için aynıdır.
:::

::: proof
*Madde 1.* $m$, $P(F; U)$ değerlerinin $F \in \mathcal{A}$ üzerinden infimumu olsun. Bu sayı sonludur, çünkü $E_0 \in \mathcal{A}$ olur ve $U$ sınırlıdır. $P(E_h; U) \to m$ olacak şekilde $E_h \in \mathcal{A}$ alalım. @thm:fper-compactness içindeki madde 2 gereğince bir alt dizi $L^1_{\mathrm{loc}}(U)$ içinde bir $E \subset U$ kümesine yakınsar. Kompakt bir $K \subset U$ kümesi için şu geçerlidir:
$$ |(E \Delta E_0) \cap K \setminus A| = \lim_{h \to \infty} |(E_h \Delta E_0) \cap K \setminus A| = 0 . $$ {#eq:fper-keeps-data}
Demek ki $E$, $U \setminus A$ üzerinde $E_0$ ile uyuşur. $U$ dışında $E$'yi $E_0$ olarak tanımlarız. O hâlde $E \in \mathcal{A}$ olur ve @prop:fper-semicontinuous bize $P(E; U) \le m$ verir.

*Madde 2.* $U \subset U'$ böyle iki küme olsun ve $F \in \mathcal{A}$ için $P(F; U) < \infty$ olsun. $W = \mathbb{R}^n \setminus \overline{A}$ açık kümesinde $F$ kümesi, bir sıfır kümesi farkıyla $E_0$'a eşittir. $U$ ve $W$ kümeleri $\mathbb{R}^n$'yi örter, bu yüzden birimin ayrışımı ile $F$'nin $\mathbb{R}^n$ içinde yerel sonlu çevreli olduğu görülür. $D1_F$ ve $D1_{E_0}$ ölçüleri $W$ üzerinde uyuşur ve $U' \setminus U \subset W$ olur. Dolayısıyla
$$ P(F; U') = P(F; U) + P(E_0; U' \setminus U) . $$ {#eq:fper-other-window}
Son sayı $F$'ye bağlı değildir ve sonludur. $P(F; U) = \infty$ ise $P(F; U') = \infty$ da olur. Demek ki $U$ ve $U'$ için en küçük çevreli kümeler aynıdır. Keyfî iki $U_1$ ve $U_2$ kümesi için her ikisini $U_1 \cap U_2$ ile karşılaştırın.
:::

@eq:fper-other-window eşitliğindeki gibi $P(F; U) = P(F; \overline{A}) + P(E_0; U \setminus \overline{A})$ olur. Demek ki $P(F; \overline{A})$'yı, yani kapalı kümedeki çevreyi en küçük yaparız.

Teorem biriciklik hakkında hiçbir şey söylemez ve $E$'nin sınırı $\partial A$'ya değebilir. $A = \{ 1 < |x| < 2 \}$ ve $E_0 = B(0, 1)$ olsun. Her $F \in \mathcal{A}$, bir sıfır kümesi farkıyla $B(0, 1)$ yuvarını içerir ve $\overline{B}(0, 2)$ içinde kalır. Bu yüzden @exr:fper-convex gereğince $P(F) \ge P(B(0, 1))$ olur. Demek ki $E_0$ en küçük çevreli bir kümedir ve sınırının tamamı $\partial A$ üzerindedir.

::: example ex:fper-two-arcs (Bir çember üzerinde iki yay)
$A$ açık birim disk ve $0 < \alpha < 90°$ olsun. Veri, $E_0 = \{ |y| < |x| \tan \alpha \}$ çift konisidir. $E_0$'ın çember üzerinde iki yayı vardır; bunların uç noktaları, $c = \cos \alpha$ ve $s = \sin \alpha$ olmak üzere $(\pm c, \pm s)$ noktalarıdır. $\mathcal{A}$ içindeki iki küme düz kirişler kullanır:

- $E_1$, $A$ içinde $\{ |x| > c \}$ kümesidir. $\overline{A}$ içindeki sınırı, toplam uzunluğu $4s$ olan iki düşey kiriştir.
- $E_2$, $A$ içinde $\{ |y| < s \}$ kümesidir. $\overline{A}$ içindeki sınırı, toplam uzunluğu $4c$ olan iki yatay kiriştir.

Verinin kendisinin uzunluğu $\overline{A}$ içinde $4$'tür. Her $E \in \mathcal{A}$ için $P(E; \overline{A}) \ge 4 \min(s, c)$ olduğunu gösterelim. Buna göre $\alpha \le 45°$ için $E_1$, $\alpha \ge 45°$ için $E_2$ en küçük çevreli bir kümedir. $\alpha = 45°$ için her ikisi de en küçük çevreli kümedir.

*Bunu ispatlayan bir vektör alanı.* $\alpha \le 45°$ olsun, yani $s \le c$. $(c, s)$ ve $(-c, -s)$ noktalarına $s$ değerini, $(c, -s)$ ve $(-c, s)$ noktalarına $-s$ değerini verelim. Bu noktalardan değerleri farklı olan ikisi arasındaki uzaklık en az $2s$'dir. Bu yüzden dört nokta üzerindeki bu fonksiyonun Lipschitz sabiti $1$'dir ve fonksiyon, McShane'in $\psi(z) = \min_p \big( \psi(p) + |z - p| \big)$ formülüyle, Lipschitz sabiti $1$ olan bir $\psi \colon \mathbb{R}^2 \to \mathbb{R}$ fonksiyonuna genişler. $\psi_\varepsilon = \psi * \rho_\varepsilon$ olsun ve şunu alalım:
$$ X = (-\partial_y \psi_\varepsilon, \ \partial_x \psi_\varepsilon) , \qquad \operatorname{div} X = 0 , \qquad |X| \le 1 . $$
$\zeta \in C_c^\infty(\mathbb{R}^2)$, $\overline{A}$ yakınında $1$ olsun. $E \in \mathcal{A}$ için $P(E; \overline{A})$ sonlu olsun. $\operatorname{div}(\zeta X)$'in $E$ üzerindeki ve $E_1$ üzerindeki integralleri eşittir. Kümeler, bir sıfır kümesi farkıyla, yalnızca $A$ içinde farklıdır ve orada diverjans $0$'dır. $\overline{A}$ dışında $E$'nin ve $E_1$'in ölçüleri uyuşur. Bu yüzden @eq:fper-normal şunu verir:
$$ P(E; \overline{A}) \ge \int_{\overline{A}} X \cdot \nu_E \, d|D1_E| = \int_{\overline{A}} X \cdot \nu_{E_1} \, d|D1_{E_1}| . $$ {#eq:fper-calibration}
Sağ kiriş üzerinde $E_1$'in dış normali $(-1, 0)$'dır ve $X \cdot \nu_{E_1} = \partial_y \psi_\varepsilon$ olur. Sol kiriş üzerinde bu değer $-\partial_y \psi_\varepsilon$'dur. İki integral, uç noktalardaki değerlerin farklarıdır. $|\psi_\varepsilon - \psi| \le \varepsilon$ olduğundan her biri en az $2s - 2\varepsilon$'dur. $\varepsilon \to 0$ alalım.

$\alpha > 45°$ için düzlemi $90°$ döndürün ve tümleyenleri alın. Bu, $\alpha$'yı $90° - \alpha$ yapar ve $E_2$'yi $E_1$'e dönüştürür.
:::

Örneğin yöntemi geneldir. $X$, $\overline{A}$ yakınında $C^1$ sınıfından, $|X| \le 1$ ve $\operatorname{div} X = 0$ olan bir vektör alanı olsun. $X$, $\mathcal{A}$ içindeki bir kümenin $\overline{A}$ içindeki sınırı üzerinde bu kümenin dış normali ise bu küme en küçük çevrelidir. @fig:fper-cut (a), $\alpha = 35°$ için $E_1$'i gösterir.

::: figure fig:fper-cut {fig=n20-fper-cut width=0.95}
(a) @ex:fper-two-arcs içindeki $E_1$ kümesi, $\alpha = 35°$ için. Kesikli çizgiler $A$ içindeki veridir. (b) Aynı problem, kenarı $\frac18$ olan pikseller için. Merkezi $A$ içinde olan pikseller serbesttir ve sekiz komşu için minimum kesim onları seçer.
:::

## Bir minimum kesim

Bir bilgisayar bu problemi piksel kümeleri için çözebilir. Çevre, komşu ikilileri üzerinden bir toplama dönüşür: piksellerden biri kümede olup diğeri olmadığında ikilinin bir maliyeti vardır. O zaman problem, bir ağ hakkındaki bir problemdir.

$N$ sonlu bir *düğüm* kümesi olsun; burada düğümler piksellerdir. Düğümlerin $p, q$ ikilileri için bir $c(p, q) = c(q, p) \ge 0$ *maliyeti* vardır. Bazı düğümler siyah, bazıları beyaz olarak sabitlenmiştir. *Kabul edilebilir* bir $S \subset N$ kümesi bütün siyah düğümleri içerir ve hiçbir beyaz düğümü içermez. Maliyeti şudur:
$$ c(S) = \sum_{p \in S, \ q \notin S} c(p, q) . $$ {#eq:fper-cut-cost}
En küçük maliyetli kabul edilebilir bir kümeye *minimum kesim* denir. Algoritma, siyah düğümlerden beyaz düğümlere, daha fazlası sığmayana kadar bir akış gönderir.

::: algorithm alg:fper-min-cut (Minimum kesim)
Girdi: düğümler, $c(p, q) = c(q, p) \ge 0$ tam sayı maliyetleri, siyah ve beyaz düğümler. Çıktı: en küçük maliyet ve en küçük minimum kesim.

1. Bütün sıralı ikililer için $a(p, q) = c(p, q)$ alın. Bu, $p$'den $q$'ya hâlâ sığan miktardır. Akışı $0$ yapın.
2. Siyah bir düğümden, $p$'den $q$'ya $a(p, q) > 0$ olan adımlarla ulaşılabilen bütün düğümlerin $S$ kümesini bulun. Aramayı adım sayısı sırasına göre yapın.
3. $S$ hiçbir beyaz düğüm içermiyorsa durun. Akış en küçük maliyettir ve $S$ en küçük minimum kesimdir.
4. Aksi hâlde beyaz bir düğüme bulunan yolu alın. $\delta$, bu yol üzerindeki en küçük $a(p, q)$ olsun. $p$'den $q$'ya her adımda $a(p, q)$'dan $\delta$ çıkarın ve $a(q, p)$'ye $\delta$ ekleyin. Akışa $\delta$ ekleyin ve adım 2'ye gidin.
:::

```go file=examples/N20/perimeter/perimeter.go region=mincut
// Pair joins the nodes A and B. A cut between them costs Cap.
type Pair struct{ A, B, Cap int }

// MinCut returns the least cost of a set of nodes that contains all nodes in
// black and none in white, and the smallest set with this cost.
func MinCut(nodes int, pairs []Pair, black, white []bool) (int, []bool) {
    at := make([][]int, nodes) // the pairs at a node: 2k from A to B, 2k+1 back
    free := make([]int, 2*len(pairs))
    for k, p := range pairs {
        at[p.A], at[p.B] = append(at[p.A], 2*k), append(at[p.B], 2*k+1)
        free[2*k], free[2*k+1] = p.Cap, p.Cap
    }
    end := func(e int) int { // the node to which e goes
        if e%2 == 0 {
            return pairs[e/2].B
        }
        return pairs[e/2].A
    }
    for flow := 0; ; {
        seen, from, queue := make([]bool, nodes), make([]int, nodes), []int{}
        for v := range nodes {
            if black[v] {
                seen[v], from[v], queue = true, -1, append(queue, v)
            }
        }
        last := -1
        for i := 0; i < len(queue) && last < 0; i++ {
            for _, e := range at[queue[i]] {
                if w := end(e); free[e] > 0 && !seen[w] {
                    seen[w], from[w], queue = true, e, append(queue, w)
                    if white[w] {
                        last = w
                        break
                    }
                }
            }
        }
        if last < 0 {
            return flow, seen
        }
        push := math.MaxInt
        for v := last; from[v] >= 0; v = end(from[v] ^ 1) {
            push = min(push, free[from[v]])
        }
        for v := last; from[v] >= 0; v = end(from[v] ^ 1) {
            free[from[v]] -= push
            free[from[v]^1] += push
        }
        flow += push
    }
}
```

::: proposition prop:fper-min-cut (Algoritma doğrudur)
Algoritma durur. Sondaki akış, kabul edilebilir bir kümenin en küçük maliyetidir ve $S$ her minimum kesimin içindedir.
:::

::: proof
$f(p, q) = c(p, q) - a(p, q)$ olsun. Her anda $f(q, p) = -f(p, q)$ ve $f(p, q) \le c(p, q)$ olur. Ne siyah ne beyaz olan her $p$ düğümü için $f(p, q)$'nun $q$ üzerinden toplamı $0$'dır, çünkü $p$'ye giren bir yol ondan çıkar da. $T$ kabul edilebilir bir küme olsun. Bu toplamları bütün $p \in T$ üzerinden toplayalım. $T$ içindeki ikililer birbirini götürür ve yalnızca $T$ içindeki siyah düğümlerin toplamı $0$'dan farklıdır. Dolayısıyla
$$ \text{akış} = \sum_{p \in T, \ q \notin T} f(p, q) \le c(T) . $$ {#eq:fper-flow-bound}
Akış her turda en az $1$ artar ve bu sınıra sahiptir, bu yüzden algoritma durur. Sonda, $a(p, q) > 0$ olan hiçbir adım $S$'den çıkmaz. Bu yüzden bütün $p \in S$ ve $q \notin S$ için $f(p, q) = c(p, q)$ olur ve akış $c(S)$'ye eşittir. @eq:fper-flow-bound gereğince $S$ en küçük maliyetlidir. $T$ başka bir minimum kesim ise @eq:fper-flow-bound, $T$ için bir eşitliktir. Bu yüzden $a(p, q) > 0$ olan hiçbir adım $T$'den çıkmaz. Bütün siyah düğümler $T$'dedir ve dolayısıyla $S \subset T$ olur.
:::

Siyah ile beyazın yerini değiştirirsek algoritma en küçük tümleyeni bulur. Böylece en büyük minimum kesimi de bulur. Kesim, ancak ve ancak her iki küme aynı ise biriciktir.

## Izgara hangi uzunluğu ölçer?

Piksellerin kenarı $h$ olsun. *Dört komşu* ile, ortak bir kenarı olan her piksel ikilisinin maliyeti $h$'dir. O zaman $c(S)$ sınırın uzunluğudur, yani @sec:fper-opening kısmındaki uzunluktur. *Sekiz komşu* ile, ortak bir kenarı olan bir ikiliye $ah$, yalnızca bir köşesi ortak olan bir ikiliye $bh$ maliyetini veririz; burada
$$ a = \sqrt2 - 1 = 0.4142 , \qquad b = 1 - \tfrac{1}{\sqrt2} = 0.2929 . $$ {#eq:fper-eight-weights}
Uzunluğu $\ell$, birim normali $\nu$ olan uzun ve düz bir kenar, bir satırdaki komşu ikililerinden yaklaşık $\frac{\ell |\nu_1|}{h}$ tanesini, bir sütundaki ikililerden yaklaşık $\frac{\ell |\nu_2|}{h}$ tanesini keser. İki çapraz yönde yaklaşık $\frac{\ell |\nu_1 + \nu_2|}{h}$ ve $\frac{\ell |\nu_1 - \nu_2|}{h}$ ikili keser. Demek ki maliyeti yaklaşık $\ell \varphi(\nu)$'dür; burada
$$ \varphi_4(\nu) = |\nu_1| + |\nu_2| , \qquad \varphi_8(\nu) = a \big( |\nu_1| + |\nu_2| \big) + b \big( |\nu_1 + \nu_2| + |\nu_1 - \nu_2| \big) . $$ {#eq:fper-grid-norms}
Bunların hiçbiri Öklid uzunluğu değildir ve daha ince bir ızgara bunu değiştirmez. $0 \le \theta \le 45°$ olmak üzere $\nu = (\cos \theta, \sin \theta)$ için $\varphi_4 = \cos \theta + \sin \theta$ olur. Bu değer $0°$'de $1$, $45°$'de $\sqrt2$'dir, bu yüzden en büyük hata $\%41.4$'tür. Sekiz komşu için $a + 2b = 1$ eşitliği $\varphi_8 = \cos \theta + (\sqrt2 - 1) \sin \theta$ verir. Bu, $0°$'de ve $45°$'de $1$'dir. Maksimumu $22.5°$'dedir ve değeri $\frac{1}{\cos 22.5°} = 1.0824$'tür. En büyük hata $\%8.2$'dir. Doğru maliyetlerle daha fazla komşu, hatayı küçültür [@boykovkolmogorov2003].

::: example ex:fper-grid (Bir çift koni ve bir yarı düzlem için minimum kesimler)
$A$ birim disk olsun. Program, merkezi $A$ içinde olan pikselleri serbest alır; diğerlerini veri sabitler. Maliyetler tam sayıdır: $ah$ ve $bh$, $h$'nin beş ondalık basamağına yuvarlanır. $\alpha = 35°$ olan çift koni için, $\alpha = 55°$ için ve sekiz komşu için en küçük maliyetler tablodadır. Son satırda @ex:fper-two-arcs içindeki uzunluklar vardır. Kirişler eksenlere paraleldir ve orada $\varphi_8 = 1$ olur.

| $h$ | $\alpha = 35°$ | $\alpha = 55°$ |
| --- | --- | --- |
| $1/8$ | $2.3535$ | $2.3535$ |
| $1/16$ | $2.2500$ | $2.2500$ |
| $1/32$ | $2.3384$ | $2.3384$ |
| gerçek uzunluk | $2.2943$ | $2.2943$ |

İki sütun uyuşur. $55°$'lik koninin tümleyeni, $90°$ döndürülmüş $35°$'lik kapalı konidir. Kesimin kenarları ızgara çizgileri üzerindedir, gerçek kirişler ise değildir; bu yüzden sayılar artıp azalır.

Veri, kenarı merkezden geçen ve $x$ ekseniyle $\theta$ açısı yapan bir yarı düzlem olduğunda, en küçük çevreli kümenin kirişinin uzunluğu $2$'dir. Izgara, $h = \frac{1}{32}$ için aşağıdaki maliyetleri verir. $2 \varphi$ sayıları düz bir kenar için değerlerdir.

| $\theta$ | dört komşu | $2 \varphi_4$ | sekiz komşu | $2 \varphi_8$ |
| --- | --- | --- | --- | --- |
| $0°$ | $2.0000$ | $2.0000$ | $2.0183$ | $2.0000$ |
| $22.5°$ | $2.6250$ | $2.6131$ | $2.1673$ | $2.1648$ |
| $45°$ | $2.8750$ | $2.8284$ | $2.0238$ | $2.0000$ |

$\theta = 0$ için program, minimum kesimin biricik olduğunu ve verideki yarı düzlem olduğunu bulur. Sekiz komşu ile $\theta = 45°$ için de kesim biriciktir. Diğer üç durumda en küçük ve en büyük minimum kesim farklıdır. Demek ki ızgara üzerinde verinin en küçük maliyetli tek bir küme belirlemesi gerekmez.
:::

::: check chk:fper-existence
1. @thm:fper-plateau içinde en küçük yapılacak nicelik olarak $P(E; A)$ neden yanlış seçimdir?
2. $E_0$, kenarı açık birim disk $A$ ile kesişen bir yarı düzlem olsun. En küçük çevreli bir küme ve bunu ispatlayan bir vektör alanı bulun.
3. Dört komşulu ızgarada resmi $45°$ döndürün. Uzun bir yatay kenarın maliyeti hangi çarpanla değişir?
:::
