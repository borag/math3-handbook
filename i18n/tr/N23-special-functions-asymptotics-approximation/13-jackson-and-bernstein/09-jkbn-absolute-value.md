---
title: $|x|$ fonksiyonu ve Bernstein sabiti
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/09-jkbn-absolute-value.md
source_hash: "aaf78a84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki sınır

@sec:chba-rational kısmında rasyonel fonksiyonlar $|x|$'e $3 e^{-\sqrt n}$'den küçük bir hatayla yaklaşır. Artık polinomların ne kadar daha kötü olduğunu kesin olarak söyleyebiliriz.

::: proposition prop:jkbn-absolute ($E_n(|x|)$'in büyüklüğü) {lean="none: Mathlib has no rate of approximation; the proof comes with the Lean file of the volume"}
Her $n \ge 0$ için
$$ \frac{1}{4\pi (n+1)} \le E_n(|x|) \le \frac{\pi}{2(n+1)} . $$
:::

::: proof
$|x|$'in eğimi $\pm 1$ olduğundan üst sınır @cor:jkbn-jackson-interval sonucunun 3. maddesidir.

*Alt sınır.* Aynı sonucun 1. maddesi ve $\frac\pi2$ kadar bir öteleme gereğince $E_n(|x|) = E_n^*(|\cos \theta|) = E_n^*(|\sin \theta|)$'dır. $\mathcal{T}_n$'ye ortogonal olan ve $|\sin \theta|$'yı iyi gören bir $K$ fonksiyonu arıyoruz. Şöyle olsun:
$$ K(\theta) = \cos \big( (2n+1) \theta \big) \, F_n(\theta) , \qquad F_n(\theta) = \sum_{|l| \le n} \Big( 1 - \frac{|l|}{n+1} \Big) \cos l\theta \ge 0 . $$
Burada $F_n$, Fejér çekirdeğidir (@prop:fejr-fejer-formula). O zaman $K(\theta) = \sum_{|l| \le n} (1 - \frac{|l|}{n+1}) \cos (2n + 1 + l) \theta$'dır ve frekansları $n + 1$'den $3n + 1$'e kadardır. Demek ki $K$, $\mathcal{T}_n$'ye ortogonaldir. Her $T \in \mathcal{T}_n$ için
$$ \Big| \frac{1}{2\pi} \int_0^{2\pi} |\sin \theta| \, K(\theta) \, d\theta \Big| = \Big| \frac{1}{2\pi} \int_0^{2\pi} \big( |\sin \theta| - T(\theta) \big) K(\theta) \, d\theta \Big| \le \big\lVert |\sin| - T \big\rVert , $$
çünkü $\frac{1}{2\pi} \int |K| \le \frac{1}{2\pi} \int F_n = 1$'dir. Demek ki sol taraf $E_n^*(|\sin \theta|)$ için bir alt sınırdır.

*Sol taraf.* Fourier serisi düzgün yakınsar (@exr:fser-abs-sine). Seri şudur:
$$ |\sin \theta| = \frac2\pi - \frac4\pi \sum_{j=1}^\infty \frac{\cos 2j\theta}{4j^2 - 1} . $$ {#eq:jkbn-abs-sine}
$m \ge 1$ için $\cos m\theta \cdot \cos m\theta$'nın ortalaması $\frac12$'dir. $m = 2n + 1 + l$ ile, yalnızca tek sayı olan $l$'ler çift bir $m$ sayısı verir. Demek ki sol taraf şudur:
$$ \frac2\pi \sum_{|l| \le n, \ l \text{ tek sayı}} \Big( 1 - \frac{|l|}{n+1} \Big) \frac{1}{(2n + 1 + l)^2 - 1} . $$
Bütün terimlerin işareti aynıdır. $\frac{1}{x^2 - 1}$ fonksiyonu $x > 1$ için dışbükeydir. Demek ki paydada $l$ yerine 0 koyarsak $l$ ve $-l$'li terimlerin toplamı büyümez; payda $(2n+1)^2 - 1 = 4n(n+1)$ olur. Tek sayı olan $l$'ler üzerinden $1 - \frac{|l|}{n+1}$ sayılarının toplamı, $n$ tek sayı ise $\frac{n+1}{2}$, $n$ çift sayı ise $\frac{n(n+2)}{2(n+1)}$'dir. Bu en az $\frac n2$'dir. $n \ge 1$ için şunu elde ederiz:
$$ E_n(|x|) \ge \frac2\pi \cdot \frac n2 \cdot \frac{1}{4n(n+1)} = \frac{1}{4\pi(n+1)} . $$
$n = 0$ için hata $\frac12$'dir.
:::

@cor:jkbn-inverse-smooth hesap yapmadan daha zayıf bir ifade verir. Bir $\alpha > 0$ için $E_n(|x|)$, $O(n^{-1-\alpha})$ olsaydı $|\cos \theta|$'nın $\frac\pi2$'de bir türevi olurdu; oysa yoktur.

## Bernstein sabiti

Önerme, sınırların arasında $2\pi^2$'lik bir çarpan bırakır. Değişim yöntemi sayıların kendilerini verir.

| $n$ | $2$ | $4$ | $8$ | $16$ | $32$ |
| --- | --- | --- | --- | --- | --- |
| $E_n(\lvert x \rvert)$ | $0.125$ | $0.0676209$ | $0.0346897$ | $0.0174681$ | $0.0087499$ |
| $n E_n(\lvert x \rvert)$ | $0.25$ | $0.270484$ | $0.277518$ | $0.279489$ | $0.279998$ |

İkinci satırın bir limiti varmış gibi görünüyor. Bernstein bunu 1914'te ispatladı [@bernstein1914b]:
$$ \beta = \lim_{m \to \infty} 2m \, E_{2m}(|x|) \quad \text{vardır ve} \quad 0.278 < \beta < 0.286 . $$
$\beta$ sayısına **Bernstein sabiti** (Bernstein constant) denir. Bunu ve kısmın geri kalanını ispatsız ifade ediyoruz. Tek sayı olan $n$'ler için $E_n(|x|) = E_{n-1}(|x|)$'tir, dolayısıyla $n E_n(|x|)$'in limiti aynıdır.

Bernstein, $\frac{1}{2\sqrt\pi} = 0.28209\dots$ sayısının kendi bulduğu sınırların arasında olduğunu belirtti ve buna tuhaf bir rastlantı dedi. $\beta$'nın bu sayı olup olmadığı 70 yıl boyunca açık bir soruydu. Cevabı 1985'te Varga ve Carpenter verdi [@vargacarpenter1985]. Şunu ispatladılar:
$$ 0.2801685 < \beta < 0.2801734 , $$
dolayısıyla $\beta$, $\frac{1}{2\sqrt\pi}$ değildir. Ayrıca $m \le 52$ için $E_{2m}(|x|)$'i yaklaşık 95 basamakla hesapladılar. Bu sayılardan ekstrapolasyonla $\beta = 0.28016949902\dots$ buldular. Bu değerin onların makalesinde 50 basamağı vardır, ama sınırların verdiğinden sonraki basamaklar orada ispatlanmamıştır. @fig:jkbn-absolute iki adayın birbirine ne kadar yakın olduğunu gösteriyor.

::: figure fig:jkbn-absolute {fig=n23-jkbn-absolute width=0.85}
4'ten 50'ye kadar olan çift $n$ sayıları için $n E_n(|x|)$ sayıları (noktalar). Düz çizgi $\beta = 0.28017$'de, kesikli çizgi $\frac{1}{2\sqrt\pi} = 0.28209$'dadır. $n = 50$'de sayı $0.28010$'dur.
:::

Varga ve Carpenter, $\beta$'nın bilinen fonksiyonlar ve sabitlerle ifade edilip edilemeyeceğinin açık olduğunu yazar. 27 Aralık 2026'da literatürde böyle bir formül bulamadık.

::: check chk:jkbn-absolute
1. $|x|$ için $10^{-3}$'lük bir hatayla bir polinomun hangi dereceye ihtiyacı vardır? $\beta$'yı kullanın.
2. Bunu, rasyonel fonksiyonlar için @thm:chba-newman teoreminin $3 e^{-\sqrt n}$ sınırıyla karşılaştırın.
3. Tabloda neden yalnızca çift $n$ sayıları vardır?
:::
