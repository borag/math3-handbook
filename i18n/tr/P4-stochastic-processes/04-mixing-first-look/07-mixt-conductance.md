---
title: "İletkenlik ve darboğazlar"
source: content/P4-stochastic-processes/04-mixing-first-look/07-mixt-conductance.md
source_hash: "0a6ca78a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dar bir kapıyla birleştirilmiş iki büyük oda düşünün. Rastgele yürüyen bir ziyaretçi birinci odada uzun süre kalır; nedeni odanın büyük olması değil, kapının dar olmasıdır. Bu kısım kapının genişliğini ölçer.

::: definition def:mixt-conductance (Bir zincirin iletkenliği)
$P$ indirgenemez ve durağan dağılımı $\pi$ olsun. $A, B \subseteq S$ için
$$ Q(A, B) = \sum_{x \in A} \sum_{y \in B} \pi(x) P(x, y) $$
$A$'dan $B$'ye akış olsun ve $A \ne \emptyset$ için $\Phi(A) = \frac{Q(A, A^c)}{\pi(A)}$ olsun. **Zincirin iletkenliği** (conductance of a chain) şudur:
$$ \Phi_* = \min \Big\{ \Phi(A) : A \subseteq S , \ 0 < \pi(A) \le \tfrac12 \Big\} . $$
:::

::: lean def:mixt-conductance
:::

Demek ki $Q(A, B)$, durağan bir zincirin $0$ anında $A$'da ve $1$ anında $B$'de olması olasılığıdır. $\Phi(A)$ sayısı, $A$ içindeki durağan bir başlangıçtan bir adımda $A$'yı terk etme olasılığıdır. İndirgenemezlik $\Phi_* > 0$ verir. Ayrıca, tersinirlik olmadan da, $Q(A, A^c) = Q(A^c, A)$'dır: ikisi de $\pi(A) - Q(A, A)$'dır, çünkü $Q(S, A) = \pi(A) = Q(A, S)$'dir. $\Phi(A)$'sı küçük olan bir küme bir darboğazdır ve $\Phi_*$'a zincirin darboğaz oranı da denir.

Tanım yalnızca farklı durumlar arasındaki akışı kullanır, dolayısıyla $P$'nin tembel biçiminin iletkenliği $P$'ninkinin yarısıdır.

::: proposition prop:mixt-bottleneck (Darboğaz sınırı)
$P$ indirgenemez olsun; tersinir olabilir ya da olmayabilir. $0 < \pi(A) \le \frac12$ olan her $A$ ve her $t \ge 0$ için $d(t) \ge \frac12 - t \, \Phi(A)$'dır. Demek ki
$$ t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi(A)} , \qquad \text{ve özel olarak} \qquad t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi_*} . $$
:::

::: proof
Zinciri $\mu(x) = \pi(x) \mathbf{1}_A(x)/\pi(A)$ dağılımıyla başlatın. $\mu \le \pi/\pi(A)$ olduğundan her $r$ için $\mu P^r \le \pi P^r/\pi(A) = \pi/\pi(A)$'dır da. Zincir $t$ anında $A$'nın dışındaysa, $A$'yı bir $r + 1 \le t$ adımında terk etmiştir. Demek ki
$$ \mu P^t(A^c) \le \sum_{r = 0}^{t - 1} \sum_{x \in A} \mu P^r(x) P(x, A^c) \le t \, \frac{Q(A, A^c)}{\pi(A)} = t \, \Phi(A) . $$
$\pi(A^c) \ge \frac12$ olduğundan $d_{TV}(\mu P^t, \pi) \ge \pi(A^c) - \mu P^t(A^c) \ge \frac12 - t \Phi(A)$ elde ederiz. $\mu P^t$ dağılımı $P^t(x, \cdot)$ dağılımlarının bir ortalamasıdır, dolayısıyla $\pi$'ye uzaklığı en çok $d(t)$'dir. $d(t) \le \frac14$ ise $t \Phi(A) \ge \frac14$'tür.
:::

::: lean prop:mixt-bottleneck
:::

Önerme en iyi kümeye değil, tek bir iyi kümeye ihtiyaç duyar. Bir zincirin yavaş olduğunu ispatlamanın alışılmış yoludur.

::: example ex:mixt-dumbbell (İki klik ve bir ayrıt)
Her biri 8 köşeli iki tam çizgeyi tek bir ayrıtla birleştirin ve tembel yürüyüşü alın (@fig:mixt-dumbbell). Çizgenin 57 ayrıtı vardır, dolayısıyla derecelerin toplamı 114 ve $\pi(x) = \deg(x)/114$'tür. $x$ ile $y$ arasındaki her ayrıt için $x$'ten $y$'ye akış $\frac{1}{2 \cdot 114}$'tür. $A$ kliklerden biri olsun. O zaman $\pi(A) = \frac12$'dir, $A$'dan tek bir ayrıt çıkar ve
$$ \Phi(A) = \frac{1/228}{1/2} = \frac{1}{114} . $$
@exr:mixt-cliques hiçbir kümenin daha iyi olmadığını gösterir, dolayısıyla $\Phi_* = \frac{1}{114}$'tür. Önerme $t_{\mathrm{mix}}(\frac14) \ge 28.5$ verir ve gerçek değer 50'dir. 16 köşeli tam çizgenin durum sayısı aynıdır ve onun tembel yürüyüşü için $t_{\mathrm{mix}}(\frac14) = 2$'dir.
:::

::: figure fig:mixt-dumbbell {fig=p4-mixt-dumbbell width=1.0}
Tek bir ayrıtla birleştirilmiş, 8 köşeli iki tam çizge. Boyalı $A$ kümesi durağan kütlenin yarısını taşır ve ondan dışarı yalnızca turuncu ayrıt çıkar. Bu ayrıtın akışı her adımda toplam kütlenin $\frac{1}{228}$'idir.
:::

::: algorithm alg:mixt-conductance (Aramayla iletkenlik)
Fonksiyon, her biri bir sayının bitleriyle verilen bütün durum kümelerini dener. İş, eklenen her durumla ikiye katlanır, dolayısıyla bu yaklaşık 20 durum için işe yarar.

```go file=examples/P4/mixing/mixing.go region=conductance
// Conductance returns the smallest Q(A, not A) / pi(A) over the sets A with 0 < pi(A) <= 1/2, and a set where it is
// attained. Bit x of the set says whether x is in A. The work grows like 2^n, so n should be at most about 20.
func Conductance(P Matrix, pi []float64) (phi float64, set uint) {
    n := len(P)
    phi = math.Inf(1)
    for A := uint(1); A < 1<<n; A++ {
        mass, flow := 0.0, 0.0
        for x := range n {
            if A>>x&1 == 0 {
                continue
            }
            mass += pi[x]
            for y := range n {
                if A>>y&1 == 0 {
                    flow += pi[x] * P[x][y]
                }
            }
        }
        if mass <= 0.5+1e-12 && flow/mass < phi {
            phi, set = flow/mass, A
        }
    }
    return phi, set
}
```
:::

::: lean alg:mixt-conductance
:::

Daha büyük zincirler için aramak umutsuzdur ve sonraki teoreme ya da iyi bir küme tahminine dayanılır. $\{0, 1\}^3$ üzerindeki tembel yürüyüş için program $\Phi_* = \frac16$ bulur; en iyi küme küpün bir yüzüdür.

## Cheeger eşitsizliği

Küçük bir aralık ve bir darboğaz, yavaş bir zincirin iki işaretidir. Tersinir zincirler için her zaman birlikte gelirler. Bu ilişkiye **zincirler için Cheeger eşitsizliği** (Cheeger inequality for chains) denir. Bağlantı, aralığı bir minimum olarak veren bir formüldür. $f : S \to \mathbb{R}$ için şöyle olsun:
$$ \mathcal{E}(f) = \langle (I - P) f, f \rangle_\pi = \frac12 \sum_{x, y} \pi(x) P(x, y) (f(x) - f(y))^2 . $$ {#eq:mixt-dirichlet}
İkinci biçimi görmek için kareyi açın. $f(x)^2$'li terimlerin toplamı da $f(y)^2$'li terimlerin toplamı da $\langle f, f \rangle_\pi$'dir; ikincisi durağanlık gereğincedir. @eq:mixt-eigenbasis tabanında $\mathcal{E}(f) = \sum_j (1 - \lambda_j) \langle f, f_j \rangle_\pi^2$'dir. Demek ki
$$ \mathcal{E}(f) \ge \gamma \, \langle f, f \rangle_\pi \quad \text{şu koşulla: } \pi(f) = 0 , \qquad \text{şunun için eşitlikle: } f = f_2 . $$ {#eq:mixt-gap-minimum}

::: theorem thm:mixt-cheeger (Zincirler için Cheeger eşitsizliği) {lean="none: Cheeger's inequality needs an eigenvector and a long argument over level sets, which are not in Lean yet"}
$P$ indirgenemez ve tersinir olsun. O zaman
$$ \frac{\Phi_*^2}{2} \le \gamma \le 2 \Phi_* . $$
:::

::: proof
Plan: @eq:mixt-gap-minimum içine konan, bir kümenin gösterge fonksiyonu üst sınırı verir. Alt sınır için $f_2$ özfonksiyonunu her düzeyde keseriz ve düzey kümelerinden birinin akışı küçük olmak zorundadır.

*Üst sınır.* $0 < \pi(A) \le \frac12$ ve $f = \mathbf{1}_A - \pi(A)$ olsun. O zaman $\pi(f) = 0$ ve $\langle f, f \rangle_\pi = \pi(A) \pi(A^c)$'dir. @eq:mixt-dirichlet içinde yalnızca, durumlarından yalnız biri $A$'da olan çiftler sayılır, dolayısıyla $\mathcal{E}(f) = Q(A, A^c)$'dir. @eq:mixt-gap-minimum gereğince $\gamma \le \frac{Q(A, A^c)}{\pi(A) \pi(A^c)} \le 2 \Phi(A)$'dır.

*Alt sınır, adım 1: küçük bir küme üzerinde bir fonksiyon.* $f = f_2$ olsun; işareti $\pi(f > 0) \le \frac12$ olacak biçimde seçilsin. $g = f^+$ olsun. $\pi(f) = 0$ ve $f \ne 0$ olduğundan $g$ sıfır değildir. $g \ge f$ ve $P$'nin elemanları negatif olmadığından $Pg \ge Pf$'dir. Demek ki $f(x) > 0$ olan yerde $(I - P) g(x) \le (I - P) f(x) = \gamma g(x)$'tir. $\pi(x) g(x)$ ile çarpın ve toplayın. $g(x) = 0$ olan durumlar hiçbir şey eklemez, dolayısıyla
$$ \mathcal{E}(g) \le \gamma \, \langle g, g \rangle_\pi . $$ {#eq:mixt-cheeger-step}

*Adım 2: düzey kümeleri.* $u > 0$ için $A_u = \{ x : g(x)^2 > u \}$ olsun. $A_u$ boş değilse $\pi(A_u) \le \frac12$'dir, dolayısıyla $\Phi_* \pi(A_u) \le Q(A_u, A_u^c)$'dir. $u$ üzerinden integral alın. $\mathbf{1}_{\{g(x)^2 > u\}}$'nun integrali $g(x)^2$, $\mathbf{1}_{\{g(x)^2 > u \ge g(y)^2\}}$'nin integrali $(g(x)^2 - g(y)^2)^+$'dır. Demek ki ayrıntılı denge gereğince
$$ \Phi_* \langle g, g \rangle_\pi \le \sum_{x, y} \pi(x) P(x, y) \big( g(x)^2 - g(y)^2 \big)^+ = \frac12 \sum_{x, y} \pi(x) P(x, y) \, |g(x)^2 - g(y)^2| , $$ {#eq:mixt-levels-sum}
elde edilir.

*Adım 3: Cauchy-Schwarz eşitsizliği.* $|g(x)^2 - g(y)^2| = |g(x) - g(y)| \, (g(x) + g(y))$ yazın. @eq:mixt-levels-sum eşitsizliğinin sağ tarafı, en çok, $\mathcal{E}(g)$ ile aşağıdaki ifadenin çarpımının kareköküdür:
$$ \frac12 \sum_{x, y} \pi(x) P(x, y) (g(x) + g(y))^2 = \langle g, g \rangle_\pi + \langle Pg, g \rangle_\pi = 2 \langle g, g \rangle_\pi - \mathcal{E}(g) \le 2 \langle g, g \rangle_\pi . $$
Demek ki @eq:mixt-cheeger-step gereğince $\Phi_*^2 \langle g, g \rangle_\pi^2 \le 2 \, \mathcal{E}(g) \langle g, g \rangle_\pi \le 2 \gamma \, \langle g, g \rangle_\pi^2$'dir.
:::

Teorem $\gamma_*$ hakkında değil, $\gamma$ hakkındadır ve tembelliğe ihtiyaç duymaz. Karışma zamanı için $\gamma_*$'a ihtiyacımız var. Demek ki teorem, genel olarak değil, tembel ve tersinir bir zincir için, @thm:mixt-spectral-bounds ile birleşip şunu verir:
$$ t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil \frac{2}{\Phi_*^2} \log \frac{1}{\varepsilon \, \pi_{\min}} \Big\rceil . $$ {#eq:mixt-cheeger-mixing}

Eşitsizliğin her yanı bazı zincirler için doğru mertebededir.

- $\{0, 1\}^n$ üzerindeki tembel yürüyüş için $\gamma = \frac1n$'dir. Küpün yarısı, yani $x_1 = 0$ kümesi için $\Phi(A) = \frac{1}{2n}$'dir ve teorem $\Phi_* \ge \frac \gamma2 = \frac{1}{2n}$ der. Demek ki $\gamma = 2 \Phi_*$'dır.
- Durum sayısı $n$ çift olan döngü üzerindeki tembel yürüyüş için $\Phi_* = \frac1n$'dir. Boş olmayan her öz alt kümeden, her birinin akışı $\frac{1}{4n}$ olan en az iki ayrıt çıkar ve döngünün yarısından tam iki ayrıt çıkar. Aralık en çok $\frac{\pi^2}{n^2}$'dir; $\Phi_*$ mertebesinde değil, $\Phi_*^2$ mertebesindedir.
- @ex:mixt-dumbbell örneğindeki iki klik için $\gamma \approx 0.0144$'tür; bu, $\frac12 \Phi_*^2 \approx 3.85 \cdot 10^{-5}$ ile $2 \Phi_* \approx 0.0175$ arasındadır.

## Takılıp kalan bir örnekleyici

P1'deki Metropolis algoritması (@alg:metropolis, @thm:metropolis-stationary), sonlu bir küme üzerindeki her $\pi$ dağılımı için, durağan dağılımı $\pi$ olan bir zincir verir. $\pi$'yi bir çarpan farkıyla hesaplamanın kolay, ondan örnek almanın zor olduğu yerde kullanılır. Teorem limitte doğru dağılımı vadeder. İletkenlik, limitin ne kadar uzun sürebileceğini söyler.

::: example ex:mixt-two-modes (İki tepeli bir hedef)
$S = \{0, \ldots, 30\}$ olsun ve $\pi$ şöyle verilsin:
$$ \pi(x) \propto \exp\Big( - 6 \Big( \frac{(x - 15)^2 - 64}{64} \Big)^2 \Big) . $$
Bu dağılımın $7$'de ve $23$'te iki eşit tepesi vardır ve $\pi(15) = e^{-6} \pi(7)$'dir. Öneri, her biri $\frac12$ olasılıkla, yukarı ya da aşağı adım atar (@fig:mixt-metropolis). Bir tepeden ötekine gitmek için zincirin $15$ yakınındaki durumlardan geçmesi gerekir. $A = \{0, \ldots, 14\}$ için $\pi(A) \approx 0.4998$'dir ve tek bir çıkış yolu vardır, dolayısıyla
$$ \Phi(A) = \frac{\pi(14) P(14, 15)}{\pi(A)} \approx 4.115 \cdot 10^{-4} , \qquad t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi(A)} \approx 607.5 . $$
Program $\gamma \approx 1.574 \cdot 10^{-4}$ bulur. En küçük özdeğer yaklaşık $-0.697$'dir, dolayısıyla $\gamma_* = \gamma$ ve $t_{\mathrm{rel}} \approx 6352$'dir. @thm:mixt-spectral-bounds gereğince karışma zamanı en az 4403'tür. $31 \times 31$ matrisin kuvvetleri $t_{\mathrm{mix}}(\frac14) = 4432$ verir.
:::

::: figure fig:mixt-metropolis {fig=p4-mixt-metropolis width=1.0 panels=2}
@ex:mixt-two-modes örneğindeki Metropolis zinciri. (a)'da kesikli çizgi, $14$ ile $15$ arasındaki darboğazdır. (b)'de $7$'den başlayan, sabit bir tohumla simüle edilen bir yol, öteki tepe olan $23$'e ilk kez 4992 adımdan sonra ulaşır. 14641 adımdan sonra $7$'ye geri dönmüştür.
:::

Yolun ilk 4000 adımına bakın. Zincir durmadan hareket eder ve çıktıda hiçbir şey hedefin yarısının eksik olduğunu göstermez. $\pi$'yi bilmeyen bir kullanıcı tek bir tepe bildirirdi. Hedefteki $6$ sabiti büyürse $\Phi(A)$ üstel olarak düşer ve karışma zamanı en az üstel olarak büyür (@exr:mixt-depth). Bu nedenle örnekleme üzerine yapılan çalışmaların birçoğu, bir darboğazın üzerinden atlayan öneriler aramaktır.

::: pitfall pit:mixt-conductance-local (İçeride hızlı olmak hızlı olmak değildir)
Örnekteki zinciri, $15$'e adımı reddederek $A = \{0, \ldots, 14\}$ içinde tutun. O zaman karışma zamanı 20'dir, tam zincir için ise 4432'dir. Tek bir tepedeki uzun bir çalıştırmadan alınan istatistikler karışma zamanını değil, bu hızı ölçer. Farklı başlangıçlardan yapılan çalıştırmalar sorunu gösterebilir, ama ancak bazıları farklı tepelerde başlarsa.
:::

::: check chk:mixt-conductance
1. $P(0, 1) = P(1, 0) = a$ olan, iki durum üzerindeki zincir için $\Phi_*$'ı bulun.
2. Bir zincirin, $\pi(A) = 0.3$ ve $Q(A, A^c) = 10^{-6}$ olan bir $A$ kümesi vardır. $t_{\mathrm{mix}}(\frac14)$'ü alttan sınırlayın.
3. Bu kısmın sonuçlarından hangileri tersinirliğe ihtiyaç duyar?
:::
