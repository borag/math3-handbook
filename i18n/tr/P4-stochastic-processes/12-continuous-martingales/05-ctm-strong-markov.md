---
title: "Güçlü Markov özelliği"
source: content/P4-stochastic-processes/12-continuous-martingales/05-ctm-strong-markov.md
source_hash: "226e9f59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabit tutulan bir $s$ anından sonra bir Brown hareketi yeniden başlar. Aynısı, bir düzeye ilk ziyaret gibi bir durma zamanından sonra da geçerlidir (@fig:ctm-strong-markov).

Bu kısımda ve sonraki iki kısımda $B$, $\mathbb{R}^d$'de $B_0 = 0$ olan bir Brown hareketidir, dolayısıyla koordinatları bağımsız gerçek Brown hareketleridir. Bütün yolları sürekli olacak biçimde onu sıfır olasılıklı bir olay üzerinde yeniden tanımlarız. $\mathcal{F}_t = \sigma(B_u : u \le t)$ olsun. $x \in \mathbb{R}^d$ için $x + B$ süreci, başlangıcı $x$ olan bir Brown hareketidir ve $B$'nin başlangıcı $x$ ise $\mathbb{P}_x$ ve $\mathbb{E}_x$ yazarız.

::: theorem thm:ctm-strong-markov (Güçlü Markov özelliği) {lean="none: the strong Markov property of Brownian motion has a long proof that is not in Lean yet"}
$\tau$, $(\mathcal{F}_{t+})$ için, hemen hemen kesin olarak $\tau < \infty$ olan bir durma zamanı olsun. O zaman $W_t = B_{\tau + t} - B_\tau$, $t \ge 0$, başlangıcı $0$ olan bir Brown hareketidir ve $\mathcal{F}_{\tau+}$'dan bağımsızdır.
:::

::: proof
@lem:ctm-dyadic lemmasından $\tau_n$'yi alın ve $W^n_t = B_{\tau_n + t} - B_{\tau_n}$ olsun. $A \in \mathcal{F}_{\tau+}$, $A \subseteq \{\tau < \infty\}$ olsun, $t_1, \ldots, t_m \ge 0$ olsun ve $f$, $(\mathbb{R}^d)^m$ üzerinde sınırlı ve sürekli olsun. $r = k 2^{-n}$ için $A \cap \{\tau_n = r\}$ olayı $\mathcal{F}_r$'dedir, çünkü $A \in \mathcal{F}_{\tau_n}$'dir. Bu olay üzerinde $W^n_t = B_{r + t} - B_r$ olur. Bu süreç $\mathcal{F}_r$'den bağımsız bir Brown hareketidir: her koordinat için @thm:brown-invariance teoremini ve koordinatların bağımsızlığını kullanın. $k$ üzerinden toplayın:
$$ \mathbb{E}\big[f(W^n_{t_1}, \ldots, W^n_{t_m}) ; A\big] = \sum_{k \ge 1} \mathbb{P}(A \cap \{\tau_n = k 2^{-n}\}) \, \mathbb{E}\big[f(B_{t_1}, \ldots, B_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(B_{t_1}, \ldots, B_{t_m})\big] . $$ {#eq:ctm-strong-grid}
$n \to \infty$ iken $\tau_n$ azalarak $\tau$'ya yakınsar ve süreklilik gereğince $W^n_{t_i} \to W_{t_i}$ olur. Baskın yakınsaklık gereğince @eq:ctm-strong-grid, $W^n$ yerine $W$ ile geçerlidir.

Kapalı bir $F$ kümesinin göstergesi, $\max(0, 1 - k \operatorname{dist}(\cdot, F))$ fonksiyonlarının azalan limitidir, dolayısıyla $f$'nin yerini alabilir. $A = \{\tau < \infty\}$ için bu, $W$'nin sonlu boyutlu dağılımlarının $B$'ninkiler olduğunu söyler. Yolları süreklidir, dolayısıyla $W$ bir Brown hareketidir. Genel $A$ için bağımsızlığı verir, çünkü $\{(W_{t_1}, \ldots, W_{t_m}) \in F\}$ olayları bir π-sistemi oluşturur (@thm:indep-pi-system).
:::

Yalnızca $\mathbb{P}(\tau < \infty) > 0$ ise aynı ispat $\{\tau < \infty\}$ üzerinde işler. $A \subseteq \{\tau < \infty\}$ olan $A \in \mathcal{F}_{\tau+}$ ve yolların her ölçülebilir $C$ kümesi için $\mathbb{P}(A, W \in C) = \mathbb{P}(A) \, \mathbb{P}(B \in C)$ olur. Teoremi bu biçimiyle de kullanırız. Başlangıcı $x$ olan hareket için $\tau$'dan sonraki yol, başlangıcı $B_\tau$ olan bir Brown hareketidir.

$\tau = 0$ sabiti bir durma zamanıdır. Teorem onun için $B$'nin $\mathcal{F}_{0+}$'dan bağımsız olduğunu söyler. Ama her $A \in \mathcal{F}_{0+}$ olayının kendisi de $B$ hakkında bir olaydır, dolayısıyla $A$ kendisinden bağımsızdır ve $\mathbb{P}(A) = \mathbb{P}(A)^2$ olur. Bu yine Blumenthal yasasıdır: böyle bir olayın olasılığı $0$ ya da $1$'dir. Demek ki $\mathcal{F}_{\tau+}$ ile olan biçim, $\mathcal{F}_\tau$ ile olan ve $\tau = 0$'da içeriği boş kalan biçimden daha fazlasını söyler.

::: figure fig:ctm-strong-markov {fig=p4-ctm-strong-markov width=1.0 panels=2}
(a) $162$ numpy tohumuyla simüle edilmiş bir yolun, $1$ düzeyindeki ilk zamanı $T_1$'e kadarki kısmı ve onu sürdürmenin üç bağımsız biçimi. (b) Kendi zamanlarındaki üç devam, başlangıçları $0$'a taşınmış olarak. Bunlar Brown hareketleridir ve $T_1$'den önceki yola bağlı değildir.
:::

Teorem bir durma zamanına ihtiyaç duyar.

::: example ex:ctm-last-zero-not (Son sıfırdan sonra)
$d = 1$ için $g = \sup\{t \le 1 : B_t = 0\}$ olsun. O zaman hemen hemen kesin olarak $g < 1$'dir ve $B$'nin $(g, 1]$'de hiç sıfırı yoktur. $g$, $(\mathcal{F}_{t+})$ için bir durma zamanı olsaydı $W_t = B_{g + t}$ bir Brown hareketi olurdu. Blumenthal yasası gereğince hemen hemen kesin olarak her $(0, \varepsilon)$ aralığında sıfırları olurdu (Bölüm 11). Bu bir çelişkidir, dolayısıyla $g$ bir durma zamanı değildir. $g \le t$ olup olmadığı, $t$'den sonraki yola bağlıdır.
:::

Bölüm 11, $d = 1$ için hemen hemen kesin olarak $\mathcal{Z} = \{t \ge 0 : B_t = 0\}$ sıfır kümesinin kapalı ve sınırsız olduğunu, Lebesgue ölçüsünün $0$ olduğunu ve $0$'ın bu kümede yalıtılmış olmadığını gösterir. Rastgele bir zamandaki başka bir sıfırın yalıtılmış olup olamayacağını açık bırakır.

::: corollary cor:ctm-zero-set-perfect (Yalıtılmış sıfır yoktur) {lean="none: the proof rests on the strong Markov property of Brownian motion, which is not in Lean yet"}
$d = 1$ olsun. Hemen hemen kesin olarak $\mathcal{Z}$'nin hiçbir noktası $\mathcal{Z}$'de yalıtılmış değildir. Demek ki hemen hemen kesin olarak $\mathcal{Z}$ sayılamazdır.
:::

::: proof
Rasyonel $q \ge 0$ için $d_q = \inf\{t \ge q : B_t = 0\}$ olsun. Bu, @prop:ctm-hitting-times ispatı gereğince, $[q, t]$'deki rasyonel anlarla, bir durma zamanıdır. $d_q < \infty$ ise $B_{d_q} = 0$ ve $W_t = B_{d_q + t}$'dir. Güçlü Markov özelliği ve Blumenthal yasası gereğince $\{d_q < \infty\}$ üzerinde hemen hemen kesin olarak her $\varepsilon > 0$ için $(d_q, d_q + \varepsilon)$'da sıfırlar vardır. Demek ki sıfır olasılıklı tek bir olayın dışında hiçbir $d_q$ sağdan yalıtılmış değildir.

$t \in \mathcal{Z}$ bütün $d_q$'lardan farklı olsun. O zaman $t > 0$'dır. Her rasyonel $q < t$ için $q \le d_q \le t$'dir, dolayısıyla $q \le d_q < t$ olur. $q \uparrow t$ iken $d_q$ sıfırları $t$'ye yakınsar ve $t$ yalıtılmış değildir.

$\mathcal{Z}$ kümesi kapalıdır ve boş değildir, dolayısıyla tam bir metrik uzaydır. Yalıtılmış noktası olmadığından @prop:baire-perfect-uncountable gereğince sayılamazdır.
:::

Sıfırların çoğu $d_q$ biçiminde değildir, çünkü bunlardan yalnızca sayılabilir çoklukta vardır. Hemen hemen kesin olarak $d_q$ biçimindeki hiçbir sıfırın sağında bir boşluk yoktur, ama solunda bir boşluk olabilir.

::: check chk:ctm-strong-markov
1. $\tau$, $T_1$'den sonra $B$'nin $0$ olduğu ilk zaman olsun. Bu bir durma zamanı mıdır? $B_{\tau + 1}$'in dağılımı nedir?
2. @thm:ctm-strong-markov ispatı yolların sürekliliğini nerede kullanır?
3. $\tau$, $B$'nin $[0, 1]$ üzerindeki maksimumunu aldığı zaman olsun. Bu bir durma zamanı mıdır?
:::
