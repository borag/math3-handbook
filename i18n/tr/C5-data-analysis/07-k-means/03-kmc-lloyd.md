---
title: "Lloyd algoritması"
source: content/C5-data-analysis/07-k-means/03-kmc-lloyd.md
source_hash: "c442ee81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:kmc-problem, k-ortalamalar problemini iki kolay yarıya ayırdı. Problemin tamamı için en eski yöntem iki yarıyı sırayla ele alır.

::: definition def:kmc-lloyd (Lloyd algoritması)
**Lloyd algoritması** (Lloyd's algorithm) $M = (m_1, \dots, m_k)$ merkezlerinden başlar ve iki adımı yineler. Atama adımı her noktayı en yakın bir merkezin kümesine koyar. Bir nokta, eski merkezi en yakın merkezler arasındaysa eski etiketini korur; değilse en yakın merkezlerin indislerinden en küçüğünü alır. Güncelleme adımı her merkezi kümesinin ortalamasına taşır ve boş bir kümenin merkezi olduğu yerde kalır. Algoritma, bir atama adımı hiçbir etiketi değiştirmediğinde durur.
:::

::: lean def:kmc-lloyd
:::

Eşitlik kuralı aşağıdaki ispat için önemlidir: bir nokta kümesini yalnızca başka bir merkez kesin olarak daha yakın olduğunda değiştirir.

::: algorithm alg:kmc-lloyd (Lloyd algoritması)
1. $\ell \leftarrow$ noktaların $M$ için Voronoi bölüntüsünün etiketleri (@def:kmc-voronoi)
2. yineleyin:
3. | $j = 1, \dots, k$ için: $C_j = \{ i : \ell_i = j \}$ boş değilse $m_j \leftarrow \bar x_{C_j}$
4. | $\ell'_i \leftarrow$ $x_i$'ye en yakın bir merkezin etiketi; $m_{\ell_i}$ en yakınlar arasındaysa $\ell'_i = \ell_i$
5. | $\ell' = \ell$ ise: $\ell$ ve $M$'yi döndürün
6. | $\ell \leftarrow \ell'$
:::

Her adımın maliyeti, atama adımındaki $nk$ uzaklık için, $O(nkp)$ işlemdir. `cluster` paketinin `Lloyd` fonksiyonu 1-6. satırları yapar.

```go file=examples/C5/cluster/kmeans.go region=kmc-lloyd
M = M0
lab = Assign(X, M, nil)
for t := 1; t <= iters; t++ {
    M = Means(X, lab, M) // the update step
    trace = append(trace, WCSS(X, lab, M))
    next := Assign(X, M, lab) // the assignment step, which keeps a label on a tie
    same := true
    for i := range lab {
        if next[i] != lab[i] {
            same = false
        }
    }
    if same {
        return lab, M, trace, t
    }
    lab = next
}
```

@fig:kmc-lloyd, algoritmayı üç yuvarlak gruptaki 90 simüle nokta üzerinde, üç merkezin hepsinin solda olduğu kötü bir başlangıçtan çalıştırır.

::: figure fig:kmc-lloyd {fig=c5-kmc-lloyd width=0.95}
$(0, 0)$, $(4, 0)$ ve $(2, 3.4)$'ün her birinin çevresinde 30 olmak üzere 90 nokta üzerinde, $(-1, -1)$, $(-1, 0)$ ve $(-1, 1)$ merkezlerinden başlayan Lloyd algoritmasının dört adımı. $t$ paneli, $t$ numaralı atama adımından sonraki kümeleri ve her merkez için, güncelleme adımından önceki yerinden (içi boş) kümesinin adımdan sonraki ortalamasına (dolu) giden bir ok gösterir. Güncellemeden sonra amaç fonksiyonu 294.04'ten 89.22'ye, 65.93'e ve 64.14'e düşer. Dördüncü atama hiçbir etiketi değiştirmez ve son kümeler üç gruptur.
:::

## Algoritma durur

::: theorem thm:kmc-lloyd-terminates (Lloyd algoritması bir yerel minimumda durur)
@alg:kmc-lloyd algoritmasını herhangi merkezlerden çalıştırın ve $W^t = W(\mathcal{C}^t, M^t)$, $t$ numaralı güncelleme adımından sonraki amaç fonksiyonu olsun.

1. Her $t$ için $W^{t+1} \le W^t$'dir ve aralarındaki atama adımı bir etiketi değiştirdiğinde $W^{t+1} < W^t$'dir.
2. Algoritma en çok $k^n$ adımdan sonra, hiçbir adımın değiştirmediği bir bölüntüde durur.
3. $M$ son merkezler olsun. Hiçbir noktanın $M$'de iki en yakın merkezi yoksa $M$, @eq:kmc-phi içindeki $\varphi$'nin bir yerel minimumudur; bu, $\lvert x - c \rvert$ yerine $\max_j \lVert m'_j - m_j \rVert$ uzaklığıyla @def:local-minimum anlamındadır. Ayrıca hiçbir küme boş değilse, $M$'ye yakın bütün $M' \ne M$ için $\varphi(M') > \varphi(M)$'dir.
:::

::: proof
$\ell^t$, $t$ numaralı güncelleme adımının kullandığı etiketler, $\mathcal{C}^t$ de onların bölüntüsü olsun. Güncelleme adımı $\mathcal{C}^t$'nin boş olmayan her kümesinin ortalamasını $M^t$'ye koyar, dolayısıyla $W^t = W(\mathcal{C}^t)$'dir. Boş kümelerin merkezleri $W(\mathcal{C}^t, M^t)$'ye hiçbir şey eklemez.

Sonraki atama adımı her noktanın terimlerini karşılaştırır. Etiketini koruyan bir nokta terimini korur. Etiketini değiştiren bir nokta, eşitlik kuralı gereğince, kesin olarak daha yakın olan bir merkeze gider. Demek ki $W(\mathcal{C}^{t+1}, M^t) \le W^t$'dir ve bir etiket değişirse eşitsizlik kesindir. Sonraki güncelleme adımı merkezlerin yerine ortalamaları koyar ve her kümeye uygulanan @prop:kmc-mean, $W^{t+1} = W(\mathcal{C}^{t+1}) \le W(\mathcal{C}^{t+1}, M^t)$ verir. Bunlar birlikte 1. maddeyi ispatlar.

2\. madde için, etiketlerin $1, \dots, t$ adımlarının her birinde değiştiğini varsayın. 1. madde gereğince $W(\mathcal{C}^1) > W(\mathcal{C}^2) > \dots$ değerleri kesin azalandır, dolayısıyla hiçbir etiketleme iki kez ortaya çıkmaz. $k^n$ etiketleme vardır, dolayısıyla $t \le k^n$'dir ve algoritma durur. Durduğunda atama adımı aynı etiketleri geri verir ve bu etiketlerle bir güncelleme adımı aynı ortalamaları verir. Demek ki hiçbir adım bölüntüyü değiştirmez.

3\. madde için, $\mathcal{C}$ son bölüntü olsun. Her nokta en yakın bir merkezin kümesindedir ve varsayım gereğince bu merkez tek en yakın merkezdir. $\delta > 0$, en yakın ikinci merkeze uzaklık ile en yakın merkeze uzaklık arasındaki farkın bütün noktalar üzerinden en küçüğü olsun. $M'$, her $j$ için $\lVert m'_j - m_j \rVert < \delta / 2$ koşulunu sağlasın. Üçgen eşitsizliği gereğince her uzaklık $\delta / 2$'den az değişir, dolayısıyla $M'$'de de her noktanın tek en yakın merkezi $m'_{\ell_i}$'dir. Demek ki $\varphi(M') = W(\mathcal{C}, M')$'dir. Boş olmayan her kümenin ortalaması $M$'dedir ve @prop:kmc-mean şunu verir:
$$ \varphi(M') = W(\mathcal{C}) + \sum_{j : C_j \ne \emptyset} |C_j| \, \lVert m'_j - m_j \rVert^2 \ge W(\mathcal{C}) = \varphi(M) . $$
Hiçbir küme boş değilse, $M' \ne M$ için toplam pozitiftir.
:::

::: lean thm:kmc-lloyd-terminates
:::

$k^n$ sınırı çok fazla büyüktür. @fig:kmc-lloyd içinde algoritma dört adımdan sonra durur.

Teorem, durulan yerin niteliği hakkında hiçbir şey söylemez. Son bölüntü iki adımın bir sabit noktasıdır: her küme kendi ortalamasının Voronoi hücresinde bulunur. Birçok bölüntünün bu özelliği vardır. 3. madde varsayımına muhtaçtır. İki merkeze aynı uzaklıktaki bir nokta, hiçbir maliyet olmadan ötekine taşınabilir ve o zaman bu merkezin küçük bir hareketi $\varphi$'yi düşürür (@exr:kmc-lloyd-ties).

## Kötü yerel minimumlar ve yeniden başlatmalar

@fig:kmc-local-min, en iyi bölüntüden uzak bir sabit nokta gösterir. Bir adımdan sonra sağdaki iki grup, ortalaması aralarındaki boşlukta olan bir küme oluşturur. Sağdaki grupların her noktası bu ortalamaya, başka herhangi bir merkezden daha yakındır; bu yüzden hiçbir atama adımı onu taşımaz. Sol alttaki gruptaki iki merkez grubu paylaşır ve hiçbir adım ikisinden birini oradan uzaklaştırmaz.

::: figure fig:kmc-local-min {fig=c5-kmc-local-min width=0.95}
Köşelerinden ikisi $(0, 0)$ ve $(6, 5)$ olan dikdörtgenin her köşesinin çevresinde 25 olmak üzere 100 nokta üzerinde Lloyd algoritması. Solda: $(0, -0.5)$, $(0, 0.5)$, $(0, 5)$, $(6, 2.5)$ başlangıcından algoritma bir adımdan sonra $W = 377.35$'te durur. İki merkez sol alttaki grubu böler ve bir küme sağdaki iki grubu da içerir (gri kareler). Sağda: her grup için bir küme; $W = 76.67$, herhangi bir çalıştırmanın bulduğu en küçük değerdir. Büyük noktalar son merkezlerdir.
:::

Çare yeniden başlamaktır. Veriden düzgün dağılımla seçilen $k$ farklı noktadaki 200 başlangıçtan 133 çalıştırma, $W = 76.67$ ile dört gruba ulaşır. Öteki 67'si 364.21 ile 529.88 arasında durur. `KMeans` fonksiyonu algoritmayı birkaç başlangıçtan çalıştırır ve $W$'si en küçük olan çalıştırmayı tutar. Her çalıştırma bağımsız olarak $67/200$ olasılığıyla başarısız oluyorsa, on çalıştırmanın hepsi $(67/200)^{10} \approx 1.8 \cdot 10^{-5}$ olasılığıyla başarısız olur.

Yeniden başlatmalar, iyi bir çalıştırma sık görüldüğünde işe yarar. Farklı büyüklükte çok sayıda küme varken, düzgün dağılımlı bir başlangıç çoğu zaman büyük bir gruba iki merkez koyar, küçük bir gruba ise hiç koymaz ve o zaman çalıştırmaların çoğu başarısız olur. @sec:kmc-plusplus başlangıcı daha özenli seçer.

::: check chk:kmc-lloyd
1. Doğru üzerindeki 0, 1, 4 ve 6 noktaları için, 0 ve 1 merkezlerinden başlayarak elle bir atama adımı ve bir güncelleme adımı yapın.
2. @thm:kmc-lloyd-terminates teoreminin ispatı, bir noktanın eşitlikte etiketini koruması kuralına neden gerek duyar?
3. Lloyd algoritmasının bir çalıştırması boş bir kümeyle durur. Son merkezleri $\varphi$'nin kesin bir yerel minimumu olabilir mi?
:::
