---
title: "Bir Brown yolunun içinde bir yürüyüş"
source: content/P4-stochastic-processes/13-donsker/06-dnsk-skorokhod.md
source_hash: "df906581"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dağılımda yakınsaklık tek bir yürüyüş hakkında hiçbir şey söylemez. Hemen hemen kesin olarak geçerli olan önermeler için yürüyüşün ve Brown hareketinin aynı olasılık uzayında, birbirine yakın olmasını isteriz. Bu yüzden şunu soruyoruz: $B_\tau$'nun dağılımının, verilen bir $\xi$ adımının dağılımı olduğu rastgele bir $\tau$ zamanı var mıdır?

## Tek bir adım

Başka bir koşul yoksa cevap basittir. Önce $\xi$'yi $B$'den bağımsız olarak çekin ve $B$, $\xi$ düzeyine ulaşana kadar bekleyin. Ama @prop:ctm-first-passage gereğince $\xi \ne 0$ ise bu zamanın ortalaması sonsuzdur ve bir yürüyüş için hiçbir işe yaramaz. Ortalaması $\mathbb{E}[\xi^2]$ olan bir zaman istiyoruz.

$\xi$'nin yalnızca iki $u < 0 < v$ değeri varsa ve ortalaması $0$ ise $(u, v)$'den çıkış zamanı problemi çözer. @prop:brown-exit gereğince
$$ \mathbb{P}(B_\tau = u) = \frac{v}{v - u} , \qquad \mathbb{P}(B_\tau = v) = \frac{-u}{v - u} , \qquad \mathbb{E}[\tau] = -uv . $$ {#eq:dnsk-two-levels}
Genel bir dağılım için iki düzeyi rastgele çekeriz.

::: theorem thm:dnsk-skorokhod-embedding (Skorokhod gömmesi) {lean="none: the proof rests on optional stopping and the strong Markov property for Brownian motion, which are not in Lean yet"}
$\mu$, $\mathbb{R}$ üzerinde ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bir dağılım olsun.

1. $U < 0 < V$ ya da $U = V = 0$ olan ve aşağıdakini sağlayan bir $(U, V)$ rastgele değişken çifti vardır. $B$, $(U, V)$'den bağımsız bir Brown hareketi ve $\tau = \inf\{t \ge 0 : B_t \notin (U, V)\}$ olsun. O zaman $B_\tau$'nun dağılımı $\mu$'dür ve $\mathbb{E}[\tau] = \sigma^2$'dir.
2. Bir olasılık uzayında, bir $B$ Brown hareketi ve hemen hemen kesin olarak sonlu, $0 = \tau_0 \le \tau_1 \le \tau_2 \le \cdots$ rastgele zamanları şu özellikle vardır. $(\tau_k - \tau_{k-1}, \, B_{\tau_k} - B_{\tau_{k-1}})$, $k \ge 1$, çiftleri bağımsız ve aynı dağılımlıdır, birinci bileşenin ortalaması $\sigma^2$'dir ve ikincinin dağılımı $\mu$'dür.

$\tau$'nun bu kuruluşuna, $\mu$'nün Brown hareketine bir **Skorokhod gömmesi** (Skorokhod embedding) denir.
:::

::: proof
1. $c = \int v^+ \, \mu(dv)$ olsun. $\mu$'nün ortalaması $0$ olduğundan $c = \int u^- \, \mu(du)$ da olur ve $\sigma^2 > 0$ olduğundan $c > 0$'dır. $(U, V)$, $\mu(\{0\})$ olasılıkla $(0, 0)$ olsun ve $\{u < 0 < v\}$ üzerinde dağılımı şu olsun:
$$ \pi(du, dv) = \frac{v - u}{c} \, \mu(du) \, \mu(dv) . $$ {#eq:dnsk-pair-law}
Bu küme üzerindeki toplam kütle $\frac1c \big(c \, \mu(-\infty, 0) + c \, \mu(0, \infty)\big) = 1 - \mu(\{0\})$'dır, dolayısıyla bu bir dağılımdır. $U = V = 0$ ise $\tau = 0$'dır. Değilse verilen düzeyler için @eq:dnsk-two-levels eşitliklerini kullanın. Bir $f \ge 0$ Borel fonksiyonu için $v - u$ çarpanı sadeleşir ve
$$ \mathbb{E}[f(B_\tau)] = f(0) \mu(\{0\}) + \frac1c \int_{u < 0} \int_{v > 0} \big(v f(u) - u f(v)\big) \, \mu(dv) \, \mu(du) = \int f \, d\mu . $$
Aynı biçimde
$$ \mathbb{E}[\tau] = \frac1c \int_{u < 0} \int_{v > 0} (v - u)(-uv) \, \mu(dv) \, \mu(du) = \int_{v > 0} v^2 \, \mu(dv) + \int_{u < 0} u^2 \, \mu(du) = \sigma^2 . $$
2. Dağılımı 1. maddedeki dağılım olan bağımsız ve aynı dağılımlı $(U_k, V_k)$ çiftlerini ve bunların hepsinden bağımsız bir $B$ Brown hareketini alın. Şunu tanımlayın:
$$ \tau_k = \inf\{t \ge \tau_{k-1} : B_t - B_{\tau_{k-1}} \notin (U_k, V_k)\} . $$
Önce düzeyler sabit tutulan $u_k, v_k$ sayıları olsun. Tümevarımla, $\tau_k$'nin $(\mathcal{F}_{t+})$ için hemen hemen kesin olarak sonlu bir durma zamanı olduğunu gösteririz. Bu, $\tau_{k-1}$ için geçerli olsun. $u_k = v_k = 0$ ise $\tau_k = \tau_{k-1}$'dir. Değilse $Y_t = B_t - B_{\tau_{k-1} \wedge t}$ süreci süreklidir ve $(\mathcal{F}_{t+})$'ya uyarlanmıştır, ayrıca $\tau_{k-1}$'e kadar $0$'dır. Demek ki $\tau_k$, $Y$'nin kapalı $\mathbb{R} \setminus (u_k, v_k)$ kümesinde olduğu ilk zamandır ve @prop:ctm-hitting-times önermesinin 1. maddesi uygulanır. Güçlü Markov özelliği (@thm:ctm-strong-markov) gereğince $B_{\tau_{k-1} + t} - B_{\tau_{k-1}}$, $\mathcal{F}_{\tau_{k-1}+}$'dan bağımsız bir Brown hareketidir. $k$ numaralı çift, onun $(u_k, v_k)$'den çıkış zamanı ile çıkış noktasıdır. Demek ki $\tau_k$ hemen hemen kesin olarak sonludur ve bu çift, $\mathcal{F}_{\tau_{k-1}+}$-ölçülebilir olan önceki çiftlerden bağımsızdır.

   Demek ki sabit tutulan düzeyler için çiftler bağımsızdır ve $k$ numaralı çiftin dağılımı, $B$'nin $(u_k, v_k)$ için çıkış zamanı ile çıkış noktasının $Q_{u_k, v_k}$ dağılımıdır. Düzeyler $B$'den bağımsızdır, birbirinden de bağımsız ve aynı dağılımlıdır, dolayısıyla Fubini teoremi gereğince
$$ \mathbb{P}(\text{çift } j \text{ şurada: } A_j \text{ şu değerler için: } j \le k) = \prod_{j=1}^k \mathbb{E}\big[Q_{U_j, V_j}(A_j)\big] . $$
Demek ki çiftler bağımsız ve aynı dağılımlıdır ve her birinin dağılımı, 1. maddedeki $(\tau, B_\tau)$'nun dağılımıdır.
:::

$S_k = B_{\tau_k}$ değerleri, adımlarının dağılımı $\mu$ olan bir yürüyüş oluşturur (@fig:dnsk-embedding). $\tau$ zamanı $B$ yolunun bir fonksiyonu değildir, çünkü düzeyler ayrıca çekilir. Yalnızca yolu kullanan başka kuruluşlar da vardır [@morters2010].

::: example ex:dnsk-three-values (Üç değerli bir dağılım)
$\mu$'nün değerleri, $0.4, 0.4, 0.2$ olasılıklarıyla, $-1, 0, 2$ olsun. Ortalama $0$, varyans $0.4 + 0.8 = 1.2$'dir. Burada $c = 0.4$'tür. Çift, $0.4$ olasılıkla $(0, 0)$, $\frac{3}{0.4} \cdot 0.4 \cdot 0.2 = 0.6$ olasılıkla $(-1, 2)$'dir. $(-1, 2)$'den çıkış $\frac23$ olasılıkla $-1$'dedir ve ortalama $2$ zaman alır. Demek ki $\mathbb{P}(B_\tau = -1) = 0.6 \cdot \frac23 = 0.4$ ve $\mathbb{E}[\tau] = 0.6 \cdot 2 = 1.2$ olur (@fig:dnsk-skorokhod).
:::

::: figure fig:dnsk-skorokhod {fig=p4-dnsk-skorokhod width=1.0 panels=2}
Rastgele düzeylerle, $4$ numpy tohumuyla simüle edilmiş Skorokhod gömmeleri. (a) @ex:dnsk-three-values örneğindeki dağılım, $-1$ ve $2$ düzeyleriyle: çıkış zamanlarına kadar üç yol. (b) $[-1, 1]$ üzerinde düzgün dağılım: her biri, yolun renginde çizilen kendi düzey çiftiyle birlikte üç yol.
:::

::: algorithm alg:dnsk-embed (Sonlu sayıda değeri olan bir dağılımı gömmek) {lean="none: this library has only one identity of the weights, not the embedding"}
`Pair`, düzeyleri @eq:dnsk-pair-law ile çeker. `Embed`, @alg:ctm-exit algoritmasındaki, iki ızgara anı arasında geçiş testiyle, yolu çıkışına kadar izler.

```go file=examples/P4/donsker/donsker.go region=embed
// Pair draws the two levels for the law with the values x and the
// probabilities p, which must have the mean 0. It returns 0, 0 with the
// probability of the value 0.
func Pair(rng *rand.Rand, x, p []float64) (u, v float64) {
    c := 0.0
    for i := range x {
        c += p[i] * max(x[i], 0)
    }
    r := rng.Float64()
    for i := range x {
        for j := range x {
            if x[i] < 0 && x[j] > 0 {
                if r -= p[i] * p[j] * (x[j] - x[i]) / c; r < 0 {
                    return x[i], x[j]
                }
            }
        }
    }
    return 0, 0
}

// Embed runs a Brownian path from 0 in steps of length h until it reaches u
// or v. It returns the end of the last step and the level.
func Embed(rng *rand.Rand, u, v, h float64) (t, level float64) {
    if u == 0 {
        return 0, 0
    }
    for a := 0.0; ; {
        b := a + math.Sqrt(h)*rng.NormFloat64()
        t += h
        if b >= v || b > u && crosses(rng, v-a, v-b, h) {
            return t, v
        }
        if b <= u || crosses(rng, a-u, b-u, h) {
            return t, u
        }
        a = b
    }
}
```
:::

$0.01$ zaman adımı ve $3$ tohumuyla $20000$ çalıştırmada $-1, 0, 2$ değerleri 0.4013, 0.4009 ve 0.1977 oranlarıyla gelir ve $\tau$'nun ortalaması 1.199'dur. Program $\tau$ olarak zaman adımının sonunu verir; bu, biraz geçtir.

## Gömülmüş yürüyüş yola yakındır

::: proposition prop:dnsk-donsker-embedding (Gömmeyle Donsker) {lean="none: the proof rests on the Skorokhod embedding, which is not in Lean yet"}
$\sigma^2 = 1$ olsun ve $B$ ile $\tau_k$, @thm:dnsk-skorokhod-embedding teoreminin 2. maddesindeki gibi olsun. $\widetilde{W}_n$, $S_k = B_{\tau_k}$'nin ölçeklenmiş yürüyüşü ve $B^{(n)}_t = B_{nt} / \sqrt n$ olsun. O zaman her $B^{(n)}$ bir Brown hareketidir ve şu geçerlidir:
$$ \max_{0 \le t \le 1} \lvert \widetilde{W}_n(t) - B^{(n)}_t \rvert \to 0 \qquad \text{olasılıkta.} $$
:::

::: proof
Birinci iddia ölçekleme kuralıdır (@thm:brown-invariance). $\tau_k$ zamanı, ortalaması $1$ olan bağımsız ve aynı dağılımlı $k$ değişkenin toplamıdır. Güçlü yasa (@prop:slaw-iid-truncation) gereğince hemen hemen kesin olarak $\frac{\tau_k}{k} \to 1$ olur, dolayısıyla
$$ \frac1n \max_{k \le n} \lvert \tau_k - k \rvert \to 0 \qquad \text{hemen hemen kesin olarak.} $$ {#eq:dnsk-times}
$0 < \delta \le \frac12$ ve $n \ge \frac1\delta$ olsun ve @eq:dnsk-times içindeki maksimumun en çok $\delta n$ olduğunu varsayın. $\frac{k-1}{n} \le t \le \frac kn$ olsun. $\widetilde{W}_n(t)$ değeri, aralığın uçlarındaki değerler arasındadır; bunlar $B^{(n)}$'nin $\frac{\tau_{k-1}}{n}$ ve $\frac{\tau_k}{n}$ anlarındaki değerleridir. İki an da $[0, 2]$'dedir ve $t$'ye uzaklıkları en çok $\delta + \frac1n \le 2 \delta$'dır. Demek ki $\lvert \widetilde{W}_n(t) - B^{(n)}_t \rvert$ en çok, $B^{(n)}$'nin $[0, 2]$ üzerindeki süreklilik modülünün $2 \delta$'daki değeridir. Bu modülün dağılımı bütün $n$'ler için aynıdır. Buradan
$$ \limsup_{n \to \infty} \mathbb{P}\big(\lVert \widetilde{W}_n - B^{(n)} \rVert_\infty > \varepsilon\big) \le \mathbb{P}\big(\max\{\lvert B_s - B_t \rvert : s, t \le 2, \ \lvert s - t \rvert \le 2 \delta\} > \varepsilon\big) , $$
çıkar ve yollar sürekli olduğundan sağ taraf $\delta \to 0$ iken $0$'a yakınsar.
:::

Bu, @thm:dnsk-donsker teoreminin ikinci bir ispatıdır. Bütün $B^{(n)}$'lerin dağılımı $B$'nin dağılımıdır, dolayısıyla @lem:dnsk-close gereğince $\widetilde{W}_n \Rightarrow B$ olur. $\widetilde{W}_n$'nin dağılımı, gömülmüş yürüyüş için de adımlarının dağılımı $\mu$ olan başka herhangi bir yürüyüş için de aynıdır. İspat merkezî limit teoremini kullanmaz, dolayısıyla o teoremi yeniden ispatlar. Onun yerine $\tau_k$ zamanları için güçlü yasayı kullanır.

::: figure fig:dnsk-embedding {fig=p4-dnsk-embedding width=1.0}
$12$ numpy tohumuyla simüle edilmiş bir Brown yolunun içinde, adımları $\pm 1$ olan bir yürüyüş. Her nokta, $k \le 24$ için $(\tau_k, B_{\tau_k})$'dir: yol, önceki noktadan bu yana $1$ kadar hareket etmiştir. Kesikli çizgi, $k$ numaralı noktası $k$ anına konmuş yürüyüştür.
:::

::: pitfall pit:dnsk-embedding (Hangi yürüyüş yola yakındır?)
Önerme, verilen bir yürüyüşün verilen bir Brown hareketine yakın olduğunu söylemez. Ortak bir uzay üzerinde, yürüyüşün doğru dağılıma sahip olduğu yeni bir çift kurar. Verilen bir yürüyüş için yalnızca onun dağılımı hakkındaki önermeler çıkar. Bu, yürüyüşle betimlenen her olayın olasılığını kapsar, “limit vardır” olayınınkini de.
:::

::: check chk:dnsk-skorokhod
1. $-1$ ve $3$ olmak üzere iki değeri ve $0$ ortalaması olan bir dağılım için $(U, V)$'nin dağılımını bulun.
2. $\mu$'nün değerleri, $\frac14, \frac12, \frac14$ olasılıklarıyla, $-1, 0, 1$ olsun. $\mathbb{E}[\tau]$ ne kadardır ve bunu teorem olmadan nasıl görebilirsiniz?
3. Yürüyüş neden $\mathbb{E}[\tau] < \infty$ koşuluna ihtiyaç duyar?
:::
