---
title: "Donsker teoremi"
source: content/P4-stochastic-processes/13-donsker/04-dnsk-donsker.md
source_hash: "6e5d2989"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\xi_1, \xi_2, \ldots$, @def:dnsk-rescaled-walk tanımındaki gibi, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun. @prop:dnsk-fdd-tight gereğince $\widetilde{W}_n$ için ispatlanacak iki şey kalır: sonlu sayıda andaki yakınsaklık (@fig:dnsk-fdd bunu iki an için gösterir) ve sıkılık.

## Sonlu sayıda an

::: lemma lem:dnsk-fdd (Sonlu sayıda andaki yakınsaklık) {lean="none: the proof needs the multivariate central limit theorem with independent increments, which is not in Lean yet"}
1. Olasılıkta $\max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n) \to 0$ olur.
2. $t_1, \ldots, t_m \in [0, 1]$ için $(\widetilde{W}_n(t_1), \ldots, \widetilde{W}_n(t_m)) \Rightarrow (B_{t_1}, \ldots, B_{t_m})$ olur.
:::

::: proof
Adımları $\sigma$'ya bölün. Demek ki $\sigma = 1$ alabiliriz.

1. $\varepsilon > 0$ için birleşim sınırı şunu verir:
$$ \mathbb{P}\big(\max_{k \le n} \lvert \xi_k \rvert > \varepsilon \sqrt n\big) \le n \, \mathbb{P}(\lvert \xi_1 \rvert > \varepsilon \sqrt n) \le \frac{1}{\varepsilon^2} \, \mathbb{E}\big[\xi_1^2 ; \lvert \xi_1 \rvert > \varepsilon \sqrt n\big] , $$
ve $\mathbb{E}[\xi_1^2] < \infty$ olduğundan sağ taraf baskın yakınsaklık gereğince $0$'a yakınsar.
2. $0 = t_0 < t_1 < \cdots < t_m \le 1$ olsun. $\widetilde{W}_n(0) = 0$ olduğundan bu yeter. Şu artımlar
$$ D_i = \frac{S_{\lfloor n t_i \rfloor} - S_{\lfloor n t_{i-1} \rfloor}}{\sqrt n} , \qquad i = 1, \ldots, m , $$
adımların ayrık bloklarının fonksiyonlarıdır, dolayısıyla bağımsızdırlar. $i$ numaralı blokta $k_i = \lfloor n t_i \rfloor - \lfloor n t_{i-1} \rfloor$ adım vardır ve $k_i / n \to t_i - t_{i-1} > 0$ olur. Merkezî limit teoremi (@thm:chf-clt) gereğince bloğun toplamının $\sqrt{k_i}$'ye oranı dağılımda $N(0, 1)$'e yakınsar. $\sqrt{k_i / n}$ ile çarpın. Slutsky lemması (@thm:wconv-slutsky) gereğince $D_i \Rightarrow N(0, t_i - t_{i-1})$ olur. $(D_1, \ldots, D_m)$'nin karakteristik fonksiyonu, $D_i$'lerinkilerin çarpımıdır. Varyansları $t_i - t_{i-1}$ olan bağımsız normal değişkenlerden oluşan bir vektörünkine yakınsar. Demek ki vektörler dağılımda yakınsar (@thm:chf-cramer-wold). $D_1 + \cdots + D_i$ toplamları vektörün sürekli bir fonksiyonudur, dolayısıyla
$$ \frac{1}{\sqrt n} \big(S_{\lfloor n t_1 \rfloor}, \ldots, S_{\lfloor n t_m \rfloor}\big) \Rightarrow (B_{t_1}, \ldots, B_{t_m}) . $$
$t_i$ anı, $k = \lfloor n t_i \rfloor$ ile $[\frac{k}{n}, \frac{k+1}{n}]$ aralığındadır ve $\widetilde{W}_n$ orada doğrusaldır. Demek ki $\lvert \widetilde{W}_n(t_i) - S_{\lfloor n t_i \rfloor} / \sqrt n \rvert \le \max_{k \le n} \lvert \xi_k \rvert / \sqrt n$ olur ve $t_i = 1$ için fark $0$'dır. 1. madde ve @lem:dnsk-close gereğince $(\widetilde{W}_n(t_i))_i$ vektörlerinin limiti aynıdır.
:::

::: figure fig:dnsk-fdd {fig=p4-dnsk-fdd width=1.0 panels=2}
Adımları $E - 1$ olan, $8$ numpy tohumuyla simüle edilmiş $500$ yürüyüşte, $n = 4$ ve $n = 400$ için $(\widetilde{W}_n(\frac12), \widetilde{W}_n(1))$ çifti. Elipsler $(B_{1/2}, B_1)$'e aittir; bu çift $\frac12$ ve $\frac{9}{10}$ olasılıklarla onların içindedir. $n = 4$ için bütün noktalar $\widetilde{W}_n(\frac12) \ge -1$ koşulunu sağlar ve bulutun bir köşesi vardır.
:::

## Bir bloğun maksimumu

Sıkılık için, adımların bir bloğunda $\lvert S_k \rvert$'nin maksimumuna ihtiyacımız var. Kolmogorov eşitsizliği (@thm:slaw-maximal) $\mathbb{P}(\max_{k \le n} \lvert S_k \rvert \ge L \sigma \sqrt n) \le L^{-2}$ verir. Bu yetmez. Uzunluğu $\delta$ olan bir blok, $\varepsilon / \sqrt\delta$ mertebesinde bir $L$ gerektirir, dolayısıyla onun sınırı $\delta / \varepsilon^2$ mertebesindedir ve $\frac1\delta$ blok üzerinden toplam $0$'a yakınsamaz. Aşağıdaki lemma daha iyidir, çünkü bloğun sonunda merkezî limit teoremini kullanır.

::: lemma lem:dnsk-maximal (Bir bloğun maksimumu) {lean="none: the maximal inequality for walks has a long proof that is not in Lean yet"}
Adımların varyansı $1$ olsun.

1. $\lambda^2 \ge 2n$ ise $\mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 2 \lambda\big) \le 2 \, \mathbb{P}(\lvert S_n \rvert \ge \lambda)$ olur.
2. Şu geçerlidir:
$$ \lim_{L \to \infty} \limsup_{n \to \infty} L^2 \, \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge L \sqrt n\big) = 0 . $$ {#eq:dnsk-maximal}
:::

::: proof
1. $1 \le k \le n$ için $A_k$, $k$'nin $\lvert S_k \rvert \ge 2 \lambda$ olan ilk indis olması olayı olsun. $A_k$ gerçekleşirse ve $\lvert S_n - S_k \rvert \le \lambda$ ise $\lvert S_n \rvert \ge \lambda$ olur. $A_k$ olayı ilk $k$ adıma, $S_n - S_k$ ise ötekilere bağlıdır. Chebyshev eşitsizliği gereğince $\mathbb{P}(\lvert S_n - S_k \rvert > \lambda) \le \frac{n - k}{\lambda^2} \le \frac12$ olur. Demek ki
$$ \mathbb{P}(\lvert S_n \rvert \ge \lambda) \ge \sum_{k=1}^n \mathbb{P}(A_k) \, \mathbb{P}(\lvert S_n - S_k \rvert \le \lambda) \ge \frac12 \sum_{k=1}^n \mathbb{P}(A_k) , $$
ve son toplam, iddianın sol tarafındaki olasılıktır.
2. $L \ge \sqrt 8$ olsun ve 1. maddeyi $\lambda = \frac12 L \sqrt n$ ile kullanın. $Z \sim N(0, 1)$ olsun. Merkezî limit teoremi ve $Z^4$ için Markov eşitsizliği gereğince
$$ \limsup_{n \to \infty} \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge L \sqrt n\big) \le 2 \, \mathbb{P}\big(\lvert Z \rvert \ge \tfrac L2\big) \le \frac{2 \cdot 16 \cdot \mathbb{E}[Z^4]}{L^4} = \frac{96}{L^4} . $$
Demek ki iddiadaki üst limit en çok $96 / L^2$'dir.
:::

Adımın yalnızca ikinci momenti vardır, yine de maksimum limitte normal bir değişkenin kuyruğuna sahiptir. Adımların kendilerinin dördüncü momentinin olması gerekmez.

## Teorem

::: theorem thm:dnsk-donsker (Donsker değişmezlik ilkesi) {lean="none: the proof rests on tightness in the continuous functions and on convergence at finitely many times, which are not in Lean yet"}
$\xi_1, \xi_2, \ldots$, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun, $\widetilde{W}_n$ ölçeklenmiş yürüyüş ve $B$ bir Brown hareketi olsun. O zaman şu geçerlidir:
$$ \widetilde{W}_n \Rightarrow B \qquad \text{şu uzayda: } C[0, 1] . $$
Buna **Donsker değişmezlik ilkesi** (Donsker's invariance principle), ayrıca fonksiyonel merkezî limit teoremi denir.
:::

::: proof
$\sigma = 1$ olsun. @lem:dnsk-fdd ve @prop:dnsk-fdd-tight gereğince $\widetilde{W}_n$'nin dağılımlarının sıkı olduğunu göstermek yeter. $\widetilde{W}_n(0) = 0$ olduğundan, @thm:dnsk-tightness gereğince, düzgün küçük bir modülleri olduğunu göstermek yeter.

$\varepsilon > 0$, $0 < \delta \le 1$ ve $n \ge \frac1\delta$ olsun ve $m = \lceil n \delta \rceil$ olsun. O zaman $n \delta \le m \le 2 n \delta$ olur. $[0, 1]$'i, $1$'in altındaki $\frac mn, \frac{2m}{n}, \ldots$ anlarında bölün. Belki sonuncusu dışında, blokların uzunluğu $\frac mn \ge \delta$'dır ve en çok $\frac1\delta + 1 \le \frac2\delta$ blok vardır. Bir blok üzerinde yol, $\frac kn$ anları arasında doğrusaldır. Demek ki bloğun başlangıcındaki değerine en büyük uzaklığına böyle bir anda ulaşır. $D_m = \max_{k \le m} \lvert S_k \rvert$ olsun. Uzaklık, en çok $\mathbb{P}(D_m \ge c \sqrt n)$ olasılıkla en az $c$'dir ve tam bir blok için eşitlik vardır. @eq:dnsk-block-bound gereğince
$$ \mathbb{P}\big(\omega_{\widetilde{W}_n}(\delta) \ge \varepsilon\big) \le \frac2\delta \, \mathbb{P}\Big(D_m \ge \frac{\varepsilon \sqrt n}{3}\Big) \le \frac2\delta \, \mathbb{P}\big(D_m \ge L \sqrt m\big) , \qquad L = \frac{\varepsilon}{3 \sqrt{2 \delta}} , $$
çünkü $\sqrt n \ge \sqrt{m / (2 \delta)}$'dır. Burada $\frac2\delta = \frac{36 L^2}{\varepsilon^2}$'dir. $n \to \infty$ iken $m \to \infty$ da olur, dolayısıyla
$$ \limsup_{n \to \infty} \mathbb{P}\big(\omega_{\widetilde{W}_n}(\delta) \ge \varepsilon\big) \le \frac{36}{\varepsilon^2} \, \limsup_{m \to \infty} L^2 \, \mathbb{P}\big(D_m \ge L \sqrt m\big) . $$
$\delta \to 0$ iken $L \to \infty$ olur ve sağ taraf, @lem:dnsk-maximal lemmasının 2. maddesi gereğince $0$'a yakınsar.
:::

Bu, @prop:brown-donsker önermesini ispatlar. @exr:bmc-chentsov1956 onu, daha güçlü olan $\mathbb{E}[\xi_1^4] < \infty$ koşulu altında, artımların momentleriyle ispatladı. “Değişmezlik” sözcüğü, adımların dağılımını değiştirirsek limitin aynı kaldığını söyler.

::: corollary cor:dnsk-functionals (Fonksiyonellerin limitleri) {lean="none: the proof rests on the Donsker invariance principle, which is not in Lean yet"}
$h : C[0, 1] \to \mathbb{R}$ Borel olsun ve $B$'de hemen hemen kesin olarak sürekli olsun, yani $\mathbb{P}(B \in D_h) = 0$ olsun. O zaman ortalaması $0$ ve varyansı $(0, \infty)$'da olan her adım dağılımı için $h(\widetilde{W}_n) \Rightarrow h(B)$ olur.
:::

::: proof
Bu, @thm:dnsk-donsker ile birlikte dönüşüm teoremidir (@thm:wconv-mapping).
:::

::: example ex:dnsk-integral (Bir yürüyüşün altındaki alan)
$x \mapsto \int_0^1 x(t) \, dt$ fonksiyoneli süreklidir. Demek ki $\int_0^1 \widetilde{W}_n(t) \, dt \Rightarrow \int_0^1 B_t \, dt$ olur. Limit, ortak normal dağılımlı değişkenlerin toplamlarının bir limitidir, dolayısıyla normaldir. Ortalaması $0$, varyansı $\int_0^1 \int_0^1 \min(s, t) \, ds \, dt = \frac13$'tür. Yamuk kuralı gereğince soldaki integral şudur:
$$ \frac{1}{\sigma n^{3/2}} \Big( S_1 + S_2 + \cdots + S_{n-1} + \tfrac12 S_n \Big) , $$
dolayısıyla $n^{-3/2} (S_1 + \cdots + S_n) \Rightarrow N(0, \frac{\sigma^2}{3})$ olur, çünkü olasılıkta $S_n / n^{3/2} \to 0$'dır.
:::

::: pitfall pit:dnsk-one-time (Her bir andaki yakınsaklık yetmez)
Merkezî limit teoremi her bir $t$ için $\widetilde{W}_n(t) \Rightarrow B_t$ verir. Maksimumun limit dağılımı bundan çıkmaz. İspat, bütün $n$'ler için birden modüle ihtiyaç duyar ve bu, @lem:dnsk-maximal lemmasından gelir. Varyans sonlu olmalıdır: $\mathbb{E}[\xi_1^2] = \infty$ olan adımlar için en büyük adım $\sqrt n$'ye göre küçük olmayabilir.
:::

::: check chk:dnsk-donsker
1. @lem:dnsk-maximal yerine Kolmogorov eşitsizliğini kullanırsak ispatın hangi kısmı geçersiz olur?
2. $\widetilde{W}_n(1) - 2 \widetilde{W}_n(\frac12)$'nin limit dağılımı nedir?
3. $\xi_k$'ler, ortalaması $m$ ve varyansı $1$ olan bağımsız ve aynı dağılımlı değişkenler olsun. $\frac kn$ anlarında $(S_k - km) / \sqrt n$ noktalarından geçen çokgen dağılımda hangi sürece yakınsar?
:::
