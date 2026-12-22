---
title: Aşağıdan ve yukarıdan süreklilik
source: content/P1-probability/01-probability-spaces/05-ps-continuity.md
source_hash: "5dcc5744"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı tekrar tekrar atın. $A_n$, “ilk $n$ atışta en az bir tura gelir” olayı olsun. Bunun tümleyeni olan “ilk $n$ atışın hepsi yazıdır” olayının olasılığı $2^{-n}$'dir, yani $\mathbb{P}(A_n) = 1 - 2^{-n}$. Olaylar büyür: $A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$ ve birleşimleri, “en az bir atışta tura gelir” olayı olan $A$'dır. $\mathbb{P}(A)$, $\lim_{n \to \infty} (1 - 2^{-n}) = 1$ limitine eşit midir? Cevap evet ve nedeni sayılabilir toplamsallıktır.

## Teorem

$A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$ ise $A_1, A_2, \ldots$ olaylarının arttığını, $A_1 \supseteq A_2 \supseteq A_3 \supseteq \cdots$ ise azaldığını söyleriz. @fig:ps-cont-below ve @fig:ps-cont-above, $[0, 1]$ içinde düzgün seçilen bir nokta için iki durumu gösterir. Bu modelde bir aralığın olasılığı, aralığın uzunluğudur. @sec:ps-uniform-interval bu olasılığı kurar.

::: figure fig:ps-cont-below {fig=p1-continuity-below width=0.9}
Aşağıdan süreklilik. Artan $A_n = [0, \frac{n}{n+1}]$ aralıklarının olasılıkları $\frac12, \frac23, \frac34, \ldots$ olur. Birleşimleri $A = [0, 1)$'dir ve $\mathbb{P}(A_n)$, $\mathbb{P}(A) = 1$ değerine artarak yaklaşır. Boş uç, $1$'in $A$ içinde olmadığını gösterir.
:::

::: theorem thm:continuity-of-probability (Olasılığın sürekliliği)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı olsun.

1. (Aşağıdan) $A_1 \subseteq A_2 \subseteq \cdots$ olaylar ve $A = \bigcup_{n=1}^{\infty} A_n$ ise $n \to \infty$ iken $\mathbb{P}(A_n) \to \mathbb{P}(A)$ olur.
2. (Yukarıdan) $A_1 \supseteq A_2 \supseteq \cdots$ olaylar ve $A = \bigcap_{n=1}^{\infty} A_n$ ise $n \to \infty$ iken $\mathbb{P}(A_n) \to \mathbb{P}(A)$ olur.
:::

::: proof
1. Birleşimi halkalara böleriz, tıpkı @thm:union-bound ispatındaki gibi. $B_1 = A_1$ ve $k \ge 2$ için $B_k = A_k \setminus A_{k-1}$ alın. Olaylar arttığı için $B_k$, $k$'inci adımda giren sonuçların kümesidir. Halkalar ikişerli ayrıktır: $j < k$ ise $B_j \subseteq A_j \subseteq A_{k-1}$ olur ve $B_k$, $A_{k-1}$'in hiçbir noktasını içermez. İlk $n$ halka $A_n$'yi oluşturur, yani $n$ üzerine tümevarımla $A_n = B_1 \cup \cdots \cup B_n$ olur. Dolayısıyla bütün halkaların birleşimi $A$'dır. Sayılabilir toplamsallık ve sonlu toplamsallık şunu verir:
$$ \mathbb{P}(A) = \sum_{k=1}^{\infty} \mathbb{P}(B_k) = \lim_{n \to \infty} \sum_{k=1}^{n} \mathbb{P}(B_k) = \lim_{n \to \infty} \mathbb{P}(A_n) . $$
Ortadaki adım, bir serinin toplamının kısmi toplamlarının limiti olarak tanımıdır.
2. Tümleyenlere geçin. $A_n^c$ olayları artar ve De Morgan kurallarına (@prop:sets-de-morgan-families) göre birleşimleri $\left(\bigcap_n A_n\right)^c = A^c$'dir. 1. madde gereğince $\mathbb{P}(A_n^c) \to \mathbb{P}(A^c)$ olur. Tümleyen kuralına (@thm:probability-properties) göre bu, $1 - \mathbb{P}(A_n) \to 1 - \mathbb{P}(A)$ demektir. Buradan $\mathbb{P}(A_n) \to \mathbb{P}(A)$ bulunur.
:::

::: lean thm:continuity-of-probability
:::

Adı, teoremin ne anlama geldiğini söyler. Olaylar $A$'ya içeriden ya da dışarıdan yaklaşırsa olasılıkları $\mathbb{P}(A)$'ya yaklaşır. Olasılık, monoton olay aileleri boyunca sürekli bir fonksiyondur. Monotonluk gereği $\mathbb{P}(A_n)$ sayıları 1. maddede artar, 2. maddede azalır; bu yüzden limitler bir [[supremum|supremum]] ve bir infimumdur.

::: figure fig:ps-cont-above {fig=p1-continuity-above width=0.9}
Yukarıdan süreklilik. $A_n$ aralıklarının merkezi $\frac12$, uzunluğu $\frac1n$'dir, bu yüzden küçülürler. Kesişimleri tek nokta olan $\frac12$'dir ve $\mathbb{P}(A_n) = \frac1n$, $\mathbb{P}(\{\frac12\}) = 0$ değerine azalarak yaklaşır.
:::

## Örnekler

::: example ex:ps-head-eventually (Tura gelir, hemen hemen kesinlikle)
Girişteki madenî para için $A_n$, “en az bir atışta tura gelir” olayı olan $A$'ya artarak yaklaşır. Aşağıdan süreklilikle $\mathbb{P}(A) = \lim (1 - 2^{-n}) = 1$ olur. Böylece “hiç tura gelmez” olayı $N = A^c$'nin olasılığı 0'dır; @ex:ps-never-head bunu bir sınırla bulmuştu. Aynı ispat, her atışta $\mathbb{P}(\text{tura}) = p > 0$ olan bir madenî para için de işe yarar: o zaman $\mathbb{P}(A_n) = 1 - (1 - p)^n \to 1$.
:::

::: example ex:ps-point-zero (Bir noktanın olasılığı 0'dır)
@fig:ps-cont-above içinde $A_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$'dir. Bu aralıklar azalır ve kesişimleri $\{\frac12\}$'dir: $\frac12$ noktası her $A_n$ içindedir ve $x \ne \frac12$ noktası, $\frac{1}{2n} < |x - \frac12|$ olur olmaz $A_n$'nin dışında kalır. Yukarıdan süreklilikle $\mathbb{P}(\{\frac12\}) = \lim \frac1n = 0$ olur.
:::

::: example ex:ps-worked-limit (Olasılıkların bir limiti)
Yöntemin çözülmüş bir örneği. Hilesiz bir zar tekrar tekrar atılıyor. Hiç altı gelmeme olasılığını bulun.

Adım 1: monoton olayları adlandırın. $C_n$, “ilk $n$ atışta altı yok” olayı olsun. $n + 1$ atışta altı olmaması, $n$ atışta altı olmamasını gerektirdiği için $C_1 \supseteq C_2 \supseteq \cdots$ olur.

Adım 2: limit olayını belirleyin. $\bigcap_n C_n$ kesişimi, “hiçbir atışta altı yok” olayıdır; istediğimiz olay budur.

Adım 3: hesaplayın ve limite geçin. $\mathbb{P}(C_n) = (5/6)^n$ olduğundan olasılık $\lim (5/6)^n = 0$'dır.
:::

::: pitfall pit:ps-continuity-needs-finite (Yukarıdan süreklilik sonlu toplam kütle ister)
Teoremin 2. maddesinin ispatı, tümleyen kuralı aracılığıyla $\mathbb{P}(\Omega) = 1$ eşitliğini kullanır. $\Omega$ üzerinde $\infty$ değerini alan sayılabilir toplamsal bir küme fonksiyonu için ispat çöker. $\mu(A)$, $A \subseteq \mathbb{N}$ kümesinin eleman sayısı olsun. Bu fonksiyon sayılabilir toplamsaldır ama $\mu(\mathbb{N}) = \infty$'dur. $A_n = \{n, n + 1, n + 2, \ldots\}$ kümeleri $\varnothing$'e azalarak yaklaşır, ama her $n$ için $\mu(A_n) = \infty$ ve $\mu(\varnothing) = 0$'dır. Ayrıca teorem monoton olaylar ister: bir artıp bir azalan olaylar için $\mathbb{P}(A_n)$ yakınsamayabilir.
:::

Süreklilik, sonlu toplamsallık sağlandığında aslında sayılabilir toplamsallığa denktir. @exr:ps-continuity-full bunu ispatlamanızı ister. Yani sayılabilir toplamsallık aksiyomu, “olasılık süreklidir” önermesiyle aynıdır ve bu, çoğu zaman inanması daha kolay olan biçimdir.

::: check chk:ps-continuity
1. $[0, 1]$ içinde düzgün seçilen bir nokta için $[\frac1n, 1]$ aralıkları artar. Birleşimleri nedir ve aşağıdan süreklilik ne verir?
2. Hilesiz bir paranın sonsuz sayıda atışında $D_n$, “ilk $n$ atış $H, T, H, T, \ldots$ biçiminde dönüşümlü gelir” olayı olsun. $\mathbb{P}(D_n)$ değerini ve bütün atışların $H$ ile başlayarak dönüşümlü gelme olasılığını bulun.
3. $n$ tek iken $A_n = [0, \frac12]$ ve $n$ çift iken $A_n = [\frac12, 1]$ olaylarına sürekliliği neden uygulayamayız?
:::
