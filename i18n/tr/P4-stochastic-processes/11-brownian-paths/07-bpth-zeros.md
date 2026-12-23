---
title: "Sıfır kümesi"
source: content/P4-stochastic-processes/11-brownian-paths/07-bpth-zeros.md
source_hash: "c16b50fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:bpth-zero-set (Sıfır kümesi)
$\mathcal{Z} = \{t \ge 0 : B_t = 0\}$ rastgele kümesine **Brown hareketinin sıfır kümesi** (zero set of Brownian motion) denir.
:::

::: lean def:bpth-zero-set
:::

@cor:bpth-zeros-near-zero gereğince hemen hemen kesin olarak $0 \in \mathcal{Z}$ noktası başka sıfırların limitidir. Dolayısıyla sıfırlar artan sırada listelenemez.

::: proposition prop:bpth-zero-set (Sıfır kümesi kapalı, sınırsız ve sıfır ölçülüdür)
Hemen hemen kesin olarak $\mathcal{Z}$ kapalı ve sınırsızdır ve Lebesgue ölçüsü $0$'dır.
:::

::: proof
Yol süreklidir, dolayısıyla $\mathcal{Z}$ kapalıdır. @thm:bpth-lil gereğince hemen hemen kesin olarak $B$, istenildiği kadar büyük anlarda pozitif ve negatif değerler alır. Böyle iki an arasında bir sıfır bulunur, dolayısıyla $\mathcal{Z}$ sınırsızdır.

Ölçü için $B^n_t = B_{\lfloor nt \rfloor / n}$ olsun. $(t, \omega) \mapsto B^n_t(\omega)$ dönüşümü her $[\frac kn, \frac{k+1}{n})$ aralığında $t$'ye göre sabittir, dolayısıyla $[0, \infty) \times \Omega$ üzerinde ölçülebilirdir. Her yol süreklidir, dolayısıyla bütün $t$ ve $\omega$ için $B^n_t(\omega) \to B_t(\omega)$'dır ve $(t, \omega) \mapsto B_t(\omega)$ ölçülebilirdir. Demek ki $\{(t, \omega) : B_t(\omega) = 0\}$ kümesi ölçülebilirdir. Tonelli teoremi (@thm:fub-tonelli) gereğince $\lambda(\mathcal{Z})$ Lebesgue ölçüsü bir rastgele değişkendir ve
$$ \mathbb{E}[\lambda(\mathcal{Z})] = \int_0^\infty \mathbb{P}(B_t = 0) \, dt = 0 , $$
çünkü $t > 0$ için $B_t \sim N(0, t)$'nin atomu yoktur. En az $0$ olan ve ortalaması $0$ olan bir değişken hemen hemen kesin olarak $0$'dır.
:::

::: lean prop:bpth-zero-set
:::

Dolayısıyla $\mathcal{Z}$ bir anlamda büyük, başka bir anlamda küçüktür. Hemen hemen kesin olarak uzunluğu pozitif olan hiçbir aralık içermez ve sabit tutulan her bir $t > 0$ anı hemen hemen kesin olarak onun dışındadır. Bölüm 12, güçlü Markov özelliğiyle, hemen hemen kesin olarak hiçbir sıfırın yalıtılmış olmadığını ispatlar. Bu, @cor:bpth-zeros-near-zero sonucundan çıkmaz, çünkü o sonuç sabit $0$ anı hakkındadır, oysa öteki sıfırlar rastgele anlardır.

Bir program sıfırları yalnızca iki ızgara anı arasındaki işaret değişimleriyle görür.

::: algorithm alg:bpth-zeros (Dyadik ızgaralarda işaret değişimleri)
```go file=examples/P4/bmpaths/bmpaths.go region=zeros
// SignChanges takes a path at the times k/2^n and returns, for each
// j = 0, ..., n, the number of intervals [k h, (k+1) h] with h = 2^-j and
// k >= 1 whose two end values have different signs.
func SignChanges(b []float64) []int {
    var out []int
    for w := len(b) - 1; w >= 1; w /= 2 {
        count := 0
        for k := w; k+w < len(b); k += w {
            if (b[k] > 0) != (b[k+w] > 0) {
                count++
            }
        }
        out = append(out, count)
    }
    return out
}
```
:::

::: lean alg:bpth-zeros
:::

::: example ex:bpth-sign-changes (Kaç aralıkta işaret değişir?)
$0 < s < t$ olsun. $(B_s / \sqrt s, B_t / \sqrt t)$ ikilisi, varyansları $1$ ve kovaryansı $\sqrt{s/t}$ olan bir Gauss vektörüdür. Dolayısıyla dağılımı, bağımsız $X, Y \sim N(0, 1)$ ile $(X, X \cos \alpha + Y \sin \alpha)$'nınkidir; burada $\alpha \in (0, \frac\pi2)$ ve $\cos \alpha = \sqrt{s/t}$'dir. $(X, Y)$'nin yönü düzgün dağılır ve iki değişkenin işareti, açısı $\alpha$ olan iki dilimdeki yönler için farklıdır. Dolayısıyla
$$ \mathbb{P}(B_s B_t < 0) = \frac{\alpha}{\pi} = \frac1\pi \arctan \sqrt{\frac{t - s}{s}} . $$
$s = kh$ ve $t = (k + 1)h$ için bu, her $h$ için $\frac1\pi \arctan \frac{1}{\sqrt k}$'dir. $[0, 1]$'de $n$ adımlı ızgarada, işaret değişimi olan aralıkların beklenen sayısı, ilk aralık sayılmadan, şudur:
$$ \frac1\pi \sum_{k=1}^{n-1} \arctan \frac{1}{\sqrt k} \sim \frac{2}{\pi} \sqrt n . $$
$n = 2^{12}$ için toplam $40.06$'dır ve $\frac2\pi \sqrt n = 40.74$'tür. Go testi $4000$ yol üzerinden $40.30$ ortalamasını bulur. Go tohumu $4$ olan yolun $n = 2^4, 2^8, 2^{12}, 2^{16}$ ve $2^{20}$ için $3$, $12$, $50$, $138$ ve $596$ işaret değişimi vardır. İşaret değişimi olan aralıkların oranı $0.19$'dan $0.0006$'ya düşer.
:::

Sayı $\sqrt n$ gibi büyür, aralıkların uzunlukları ise $\frac1n$'dir. Dolayısıyla ortalamada işaret değişimi olan aralıkların toplam uzunluğu yaklaşık $\frac2\pi n^{-1/2}$'dir ve bu $0$'a yakınsar. @fig:bpth-zeros içindeki resim onları tek bir yol için gösterir. Aralarında uzun boşluklar olan gruplar hâlinde gelirler, çünkü bir sıfırın yakınında başka sıfırlar vardır.

::: figure fig:bpth-zeros {fig=p4-bpth-zeros width=1.0}
$[0, 1]$ üzerinde $2^{20}$ adımlı, simüle edilmiş bir yol, numpy tohumu $4$ ile, ve onun altında, inceliği $2^{-4}$, $2^{-8}$, $2^{-12}$ ve $2^{-16}$ olan ızgaralarda işaret değişimi olan aralıklar. Bunlardan $4$, $18$, $84$ ve $334$ tane vardır. En alttaki iki satırda işaretler aralıklardan daha geniştir ve yakın işaretler birleştirilmiştir. Daha ince bir ızgara daha çok grup ve bunların her birinde daha çok ayrıntı gösterir.
:::

::: check chk:bpth-zeros
1. $\{t \ge 0 : B_t = 1\}$ hemen hemen kesin olarak kapalı, sınırsız ve Lebesgue ölçüsü $0$ olan bir küme midir?
2. $\mathbb{P}(B_1 B_2 < 0)$ ve $\mathbb{P}(B_1 B_4 < 0)$'ı hesaplayın.
3. Izgaranın bir aralığı, işaret değişimi olmadan bir sıfır içerebilir mi? Bu, sayılar için ne anlama gelir?
:::
