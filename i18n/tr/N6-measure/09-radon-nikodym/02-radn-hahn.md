---
title: Hahn ayrışımı
source: content/N6-measure/09-radon-nikodym/02-radn-hahn.md
source_hash: "1e230456"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\nu = f \cdot \mu$ için uzay, pozitif küme $\{f \ge 0\}$ ve negatif küme $\{f < 0\}$ olarak ikiye ayrılır. @fig:radn-hahn düzlemde böyle bir ayrılışı gösterir. Hahn teoremi, her işaretli ölçünün, elde bir yoğunluk olmadan da bu biçimde ayrıştığını söyler.

::: figure fig:radn-hahn {fig=n6-radn-hahn width=0.95}
$[-1, 1]^2$ üzerinde $\nu = f \cdot m_2$ işaretli ölçüsü. Kutupsal koordinatlarda $f = R(\theta) - r$ ve $R(\theta) = 0.55 + 0.15 \cos 3\theta$ alınmıştır. Solda: $\nu(P) \approx 0.194$ olan pozitif küme $P = \{r \le R(\theta)\}$ ve $\nu(N) \approx -1.054$ olan negatif küme $N$. Sağda: $\nu(A) \approx -0.020$ olan bir $A$ dairesi. Dairenin $P$ içindeki kısmının değeri daha büyüktür: $\nu(A \cap P) \approx 0.023$.
:::

::: theorem thm:radn-hahn (Hahn ayrışımı)
$\nu$, $(X, \mathcal{A})$ üzerinde bir işaretli ölçü olsun. $N = X \setminus P$ negatif küme olacak biçimde bir pozitif küme $P$ vardır. $P'$ ve $N' = X \setminus P'$ böyle başka bir ikili ise $P \setminus P'$ ve $P' \setminus P$ kümeleri $\nu$ için sıfır kümesidir.
:::

$(P, N)$ ikilisine $\nu$'nün **Hahn ayrışımı** (Hahn decomposition) denir. İspat, $P$'yi $\nu$'nün en büyük değerini veren bir küme olarak bulur.

::: proof
$s = \sup \{\nu(A) : A \in \mathcal{A}\}$ olsun. O zaman $s \ge \nu(\emptyset) = 0$ olur. $s < \infty$ olduğunu göstermek ayrı bir argüman ister; bu argüman @exr:radn-hahn-proof alıştırmasındadır. Burada bunu kullanıyoruz. Her $A, B \in \mathcal{A}$ için $\nu(A \cup B) \le s$ olduğundan
$$ \nu(A \cap B) = \nu(A) + \nu(B) - \nu(A \cup B) \ge \nu(A) + \nu(B) - s . $$ {#eq:radn-meet}
$\nu(A_k) > s - 2^{-k}$ olacak biçimde $A_k \in \mathcal{A}$ alın. $n$'yi sabitleyin. @eq:radn-meet ve $j \ge n$ üzerinden tümevarımla $\nu(A_n \cap \dots \cap A_j) \ge s - 2^{-n} - \dots - 2^{-j} > s - 2^{1 - n}$ bulunur. Bu kümeler $B_n = \bigcap_{k \ge n} A_k$ kümesine azalarak yakınsar, bu yüzden yukarıdan süreklilik $\nu(B_n) \ge s - 2^{1 - n}$ verir. $B_n$ kümeleri bir $P$ kümesine artarak yakınsar ve aşağıdan süreklilik $\nu(P) \ge s$ verir. Demek ki $\nu(P) = s$.

$E \subseteq P$ için $\nu(E) < 0$ olsaydı $\nu(P \setminus E) = s - \nu(E) > s$ olurdu. $E \subseteq N$ için $\nu(E) > 0$ olsaydı $\nu(P \cup E) = s + \nu(E) > s$ olurdu. İkisi de olanaksızdır, bu yüzden $P$ pozitif ve $N$ negatiftir.

Teklik için: $P \setminus P' = P \cap N'$ kümesi hem pozitif $P$ kümesinin hem de negatif $N'$ kümesinin alt kümesidir. Bu yüzden $E \subseteq P \setminus P'$ olan her ölçülebilir $E$ için $\nu(E) \ge 0$ ve $\nu(E) \le 0$ olur. Aynısı $P' \setminus P$ için de geçerlidir.
:::

Demek ki pozitif $P$ kümesi $\nu$'nün en büyük değerini, $N$ ise en küçük değerini verir. Sonlu bir kümede bunun için limitlere gerek yoktur.

::: algorithm alg:radn-hahn (Sonlu bir kümede Hahn ayrışımı)
1. girdi: $\{1, \dots, n\}$ üzerinde bir işaretli ölçünün $w_1, \dots, w_n$ kütleleri
2. $P = \{i : w_i > 0\}$ ve $s = \sum_{i \in P} w_i$ olsun
3. $P$'yi, tümleyeni $N$'yi ve en büyük değer $s$'yi döndürün
:::

```go file=examples/N6/radon/radon.go region=hahn
pos = make([]bool, len(w))
for i, x := range w {
    if x > 0 { // the point i is in P
        pos[i] = true
        top += x
    }
}
return pos, top
```

Her $A$ alt kümesi için $\nu(A) = \sum_{i \in A} w_i \le \sum_{i \in P} w_i$ olur. Testler, $n \le 16$ olan rastgele kütleler için $s$'yi $2^n$ toplamın hepsinin en büyüğüyle karşılaştırır. $w_i = 0$ olan bir nokta $P$'ye de $N$'ye de gidebilir, bu yüzden ayrışım tek değildir; teorem de buna izin verir.

$\nu = f \cdot \mu$ için $\{f \ge 0\}$, $\{f < 0\}$ ikilisi bir Hahn ayrışımıdır. Bir başkası $\{f > 0\}$, $\{f \le 0\}$ ikilisidir. İkisi arasındaki fark, $\nu$ için sıfır kümesi olan $\{f = 0\}$ kümesidir.

::: check chk:radn-hahn
1. $\mathcal{B}(\mathbb{R})$ üzerinde $\nu = \delta_0 - 2 \delta_1 + \frac12 \delta_2$ için bir Hahn ayrışımı ve $\nu$'nün en büyük değerini bulun.
2. $[0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$ olan $\nu = f \cdot m$ için hangi küme $\nu$'nün en büyük değerini verir ve bu değer nedir?
3. İspat, $\nu$'nün yalnızca sonlu toplamsal değil, sayılabilir toplamsal olduğunu nerede kullanıyor?
:::
