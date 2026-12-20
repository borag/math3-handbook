---
title: "Bağlantı: integral olarak beklenen değer"
source: content/N6-measure/05-lebesgue-integral/07-lint-link-p1.md
source_hash: "0b23c176"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1 cildi, rastgele bir değişkenin beklenen değerini merdivenler yoluyla tanımladı ve bir adımı bu cilde bıraktı. Bu bölümün integraliyle bu adım artık kısa bir ispattır.

## Ölçü diliyle beklenen değer {#sec:lint-probability link=P1}

### Beklenen değer bir integraldir

Bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayında [[random-variable|rastgele değişken]] $X$ ölçülebilir bir fonksiyondur ve $\mathbb{P}$, $\mathbb{P}(\Omega) = 1$ olan bir ölçüdür. P1, $X \ge 0$ için [[expectation|beklenen değeri]] @def:expectation-general içinde $\lim_n \mathbb{E}[\psi_n(X)]$ olarak tanımlar. Burada $\psi_n(x) = \min(n, 2^{-n} \lfloor 2^n x \rfloor)$ alınır. $\psi_n(X)$ fonksiyonu, @thm:mfn-simple-approx içindeki $\varphi_n$ merdivenidir. Onun beklenen değeri olan $\sum_v v \, \mathbb{P}(\psi_n(X) = v)$ ise @def:lint-simple-integral içindeki basit fonksiyonun integralidir. Merdivenler artarak $X$'e yakınsar, bu yüzden @thm:lint-simple-increasing şunu verir:
$$ \mathbb{E}[X] = \lim_{n \to \infty} \int \varphi_n \, d\mathbb{P} = \int_\Omega X \, d\mathbb{P} . $$
P1, $\mathbb{E}[|X|] < \infty$ olduğunda $X$'e [[integrable-random-variable|integrallenebilir]] der ve $\mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-]$ olarak tanımlar. Bu, $\mathbb{P}$ ölçüsü için @def:lint-integrable ve @def:lint-integral ile aynı şeydir.

### P1'de açık bırakılan adım

@thm:exp-general-agrees teoreminin 1. maddesi şunu söyler: sonlu sayıda değer alan $Y_n \ge 0$ rastgele değişkenleri $X$'e doğru artıyorsa $\mathbb{E}[Y_n] \to \mathbb{E}[X]$ olur. Her $Y_n$ basit bir fonksiyondur ve $\mathbb{E}[Y_n] = \int Y_n \, d\mathbb{P}$ eşitliği geçerlidir. Demek ki madde 1, $\mu = \mathbb{P}$ için @thm:lint-simple-increasing teoremidir ve beklenen değer merdivenlerin seçimine bağlı değildir. P1'deki @thm:linearity-expectation ispatı bu maddeyi kullanmıştı. Böylece beklenen değerin doğrusallığı, bütün integrallenebilir rastgele değişkenler için artık ispatlanmıştır. Bu aynı zamanda @thm:lint-linear teoremidir.

### Dağılımlar ve eşitsizlikler

$X$'in [[distribution|dağılımı]] $\mu_X$, @def:mfn-image içindeki görüntü ölçüsü $X_*\mathbb{P}$'dir. @prop:lint-translation önermesinin 1. maddesi, ölçülebilir $g \ge 0$ için ve $\mathbb{E}[|g(X)|] < \infty$ olan her $g$ için şunu verir:
$$ \mathbb{E}[g(X)] = \int_\Omega g(X) \, d\mathbb{P} = \int_{\mathbb{R}} g \, d\mu_X $$
Demek ki $g(X)$'in beklenen değeri yalnızca $X$'in dağılımına bağlıdır. P1 de bunu belirtmişti. P1'deki Markov eşitsizliği (@thm:markov-inequality), $\mu = \mathbb{P}$ için @prop:lint-markov önermesidir. $[-\infty, \infty]$ içinde değer alan ve $\mathbb{E}[|X|] < \infty$ olan bir rastgele değişken, @prop:lint-finite-ae gereğince hemen hemen kesin olarak sonludur.

::: check chk:lint-link-p1
1. $X$, $1, 2, 3$ değerlerini sırasıyla $\frac12, \frac13, \frac16$ olasılıklarıyla alsın. $\mathbb{E}[X]$ değerini bir basit fonksiyonun integrali olarak yazın.
2. $X$, $[0, 1]$ üzerinde düzgün dağılımlı olsun; yani $\mu_X$, $[0, 1]$ üzerindeki Lebesgue ölçüsüdür. @prop:lint-translation önermesini kullanarak $\mathbb{E}[X^2]$ değerini hesaplayın.
3. $\mathbb{E}[X^2] = 0$ ise $X$ hakkında ne söyleyebilirsiniz?
:::
