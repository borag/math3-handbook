---
title: "Düzenlilik ve eşitsizlikler"
source: content/P4-stochastic-processes/12-continuous-martingales/03-ctm-regularity.md
source_hash: "638bd0d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, T]$ üzerinde sağdan sürekli bir süreç, sayılabilir yoğun bir küme üzerindeki değerleriyle belirlenir. Demek ki P3'teki eşitsizlikler bir limitle sürekli zamana geçer.

::: proposition prop:ctm-doob (Doob eşitsizlikleri) {lean="none: Mathlib has maximal_ineq for discrete time only, and the passage to right-continuous paths is long"}
$T > 0$ olsun.

1. $X$ bir alt martingal olsun ve bütün yolları sağdan sürekli olsun. O zaman $\lambda > 0$ için $\lambda \, \mathbb{P}\big(\sup_{t \le T} X_t \ge \lambda\big) \le \mathbb{E}[X_T^+]$ olur.
2. $M$ bir martingal olsun ve bütün yolları sağdan sürekli olsun. O zaman $p > 1$ için şu geçerlidir:
$$ \big\lVert \sup_{t \le T} \lvert M_t \rvert \big\rVert_p \le \frac{p}{p - 1} \, \lVert M_T \rVert_p . $$ {#eq:ctm-doob-lp}
:::

::: proof
$D_n = \{k 2^{-n} T : 0 \le k \le 2^n\}$ olsun. Sağdan süreklilik gereğince $[0, T]$ üzerindeki supremum $\bigcup_n D_n$ üzerindeki supremumdur ve bu, $D_n$ üzerindeki maksimumların artan limitidir. Özel olarak supremum ölçülebilirdir. $D_n$ üzerindeki değerler ayrık zamanda bir alt martingal oluşturur.

1. $0 < \nu < \lambda$ için $\{\max_{D_n} X > \nu\}$ olayları artarak $\{\sup X > \nu\}$ olayına yakınsar. Demek ki @thm:mart-doob-maximal gereğince $\nu \, \mathbb{P}(\sup X > \nu) \le \mathbb{E}[X_T^+]$ olur. $\nu \uparrow \lambda$ alın.
2. $\lVert M_T \rVert_p = \infty$ ise ispatlanacak bir şey yoktur. Değilse $D_n$ üzerinde @thm:mart-doob-lp teoremini ve monoton yakınsaklığı kullanın.
:::

::: example ex:ctm-exponential-bound (Bir üstel sınır)
$a, t, \theta > 0$ olsun. $e^{\theta B_s - \theta^2 s/2}$ süreci bir martingaldir, dolayısıyla $e^{\theta B_s}$, ortalaması $e^{\theta^2 s/2}$ olan bir alt martingaldir. $\lambda = e^{\theta a}$ ile 1. maddeye göre $\mathbb{P}(\max_{s \le t} B_s \ge a) \le e^{-\theta a + \theta^2 t/2}$ olur. En iyi seçim $\theta = \frac at$'dir:
$$ \mathbb{P}\Big(\max_{s \le t} B_s \ge a\Big) \le e^{-a^2/(2t)} . $$
$a = 2$ ve $t = 1$ için bu $0.1353$'tür. @cor:ctm-maximum kesin değer olan $0.0455$'i verir. Sınırın üssü doğrudur ve ispatı hiçbir simetriye ihtiyaç duymaz. Bu yüzden üstel martingali olan başka süreçler için de işe yarar.
:::

::: proposition prop:ctm-convergence (Yakınsaklık) {lean="none: the proof needs the upcrossing bound on dyadic times, which is not in Lean yet"}
$X$ bir alt martingal olsun, bütün yolları sağdan sürekli olsun ve $\sup_t \mathbb{E}[X_t^+] < \infty$ olsun. O zaman $X_t$, $t \to \infty$ iken hemen hemen kesin olarak integrallenebilir bir $X_\infty$ değişkenine yakınsar. $M$ düzgün integrallenebilir bir martingalse ve bütün yolları sağdan sürekliyse ayrıca $L^1$'de $M_t \to M_\infty$ olur ve her bir $t$ için hemen hemen kesin olarak $M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$ olur.
:::

::: proof
$a < b$ rasyonel olsun. $U_n$, $X$'in $k 2^{-n} \le n$ anlarında $[a, b]$'yi yukarı geçişlerinin sayısı olsun. @thm:mconv-upcrossing gereğince $(b - a) \mathbb{E}[U_n] \le \sup_t \mathbb{E}[X_t^+] + \lvert a \rvert$ olur. $U_n$'ler artandır, dolayısıyla $U = \lim_n U_n$'nin ortalaması sonludur ve $U$ hemen hemen kesin olarak sonludur. $\liminf_t X_t < a < b < \limsup_t X_t$ ise sağdan süreklilik gereğince yol, dyadik anlarda sırayla ve sonsuz kez $a$'nın altında ve $b$'nin üstündedir, dolayısıyla $U = \infty$ olur. $a < b$ çiftleri üzerinden birleşim sıfır olasılıklı bir olaydır ve onun dışında $X_t$'nin $[-\infty, \infty]$'da bir limiti vardır. Fatou lemması gereğince $\mathbb{E} \lvert X_\infty \rvert \le \sup_t \mathbb{E} \lvert X_t \rvert \le 2 \sup_t \mathbb{E}[X_t^+] - \mathbb{E}[X_0] < \infty$ olur.

$M$ için @thm:mconv-ui, tam sayılar boyunca $L^1$'de $M_n \to M_\infty$ verir. $n \ge t$ için $M_t = \mathbb{E}[M_n \mid \mathcal{F}_t]$'dir ve $n \to \infty$ limiti $M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$ verir. Demek ki $t \ge n$ için $\mathbb{E} \lvert M_t - M_n \rvert = \mathbb{E} \big\lvert \mathbb{E}[M_\infty - M_n \mid \mathcal{F}_t] \big\rvert \le \mathbb{E} \lvert M_\infty - M_n \rvert$ olur ve $L^1$'de $M_t \to M_\infty$ olur.
:::

İki sonuç da sağdan sürekli yollara ihtiyaç duyar. Eşitsizlikler için bunu @ex:ctm-bad-version gösterir. Yakınsaklık için o örnekteki $U$'yu alın ve $t - U$ sayısı $0, 1, 2, \ldots$ sayılarından biriyse $M_t = 1$, değilse $M_t = 0$ olsun. Yine her bir $t$ için hemen hemen kesin olarak $M_t = 0$'dır, ama hiçbir yol yakınsamaz. Sonraki teorem iyi yolların elde edilebileceğini söyler. Her bir $t$ için $\mathbb{P}(M_t = N_t) = 1$ ise $M$ ve $N$ süreçleri birbirinin modifikasyonudur (@def:bmc-modification).

::: theorem thm:ctm-cadlag (Càdlàg modifikasyon) {lean="none: the càdlàg modification needs the upcrossing bound and the usual conditions, which are not in Lean yet"}
Filtrasyon olağan koşulları sağlasın ve $M$ bir martingal olsun. O zaman $M$'nin, bir martingal olan ve bütün yolları càdlàg olan bir $N$ modifikasyonu vardır.
:::

::: proof
$D$, $k 2^{-n} \ge 0$ dyadik rasyonel sayılarının kümesi olsun.

*Limitler vardır.* $T \in \{1, 2, \ldots\}$ olsun ve $a < b$ rasyonel olsun. $k 2^{-n} \le T$ anlarında $[a, b]$'nin yukarı geçişlerinin ortalama sayısı en çok $(\mathbb{E} \lvert M_T \rvert + \lvert a \rvert)/(b - a)$'dır ve $\lvert M \rvert$ için @thm:mart-doob-maximal gereğince $\lambda \, \mathbb{P}(\max \lvert M \rvert \ge \lambda) \le \mathbb{E} \lvert M_T \rvert$ olur. $n \to \infty$ alın. Sıfır olasılıklı bir $\Lambda$ olayının dışında, bütün $T$, $a$ ve $b$ için, $D \cap [0, T]$ üzerindeki değerlerin $[a, b]$'yi yukarı geçişleri sonlu sayıdadır ve bu değerler sınırlıdır. $\Lambda$'nın dışında bir yol alın. $D$'de $q \downarrow t$ iken $M_q$'nun limiti olmasaydı alt ve üst limit arasında rasyonel $a < b$ sayıları ve sonsuz sayıda yukarı geçiş olurdu. Aynısı $q \uparrow t$ için de geçerlidir. Demek ki her $t$ için $M_{t+} = \lim_{q \downarrow t, \, q \in D, \, q > t} M_q$ ve ($t > 0$ için) $M_{t-}$ limitleri vardır ve sonludur.

*Süreç.* $\Lambda$'nın dışında $N_t = M_{t+}$, $\Lambda$ üzerinde $N_t = 0$ olsun. Her $q \in D \cap (t, t + \delta)$ için $\lvert M_q - N_t \rvert \le \varepsilon$ ise $s \in [t, t + \delta)$ için $\lvert N_s - N_t \rvert \le \varepsilon$ olur. Demek ki $N$ sağdan süreklidir ve aynı biçimde soldan limitleri $M_{t-}$'dir. Sıfır olasılıklı $\Lambda$ olayı $\mathcal{F}_0$'dadır. Demek ki $N_t$, her bir $s > t$ için $\mathcal{F}_s$-ölçülebilirdir ve filtrasyonun sağdan sürekliliği gereğince $\mathcal{F}_t$-ölçülebilirdir.

*Modifikasyon.* $q_n \in D$ sayıları, $t < q_n \le T$ olmak üzere, azalarak $t$'ye yakınsasın. $M_{q_n} = \mathbb{E}[M_T \mid \mathcal{F}_{q_n}]$ değişkenleri @prop:mconv-cexp-ui gereğince düzgün integrallenebilirdir ve hemen hemen kesin olarak $N_t$'ye yakınsar. @thm:mct-vitali gereğince $L^1$'de yakınsarlar. $A \in \mathcal{F}_t$ için $\mathbb{E}[M_{q_n} ; A] = \mathbb{E}[M_t ; A]$'dır, dolayısıyla $\mathbb{E}[N_t ; A] = \mathbb{E}[M_t ; A]$ olur. İki değişken de $\mathcal{F}_t$-ölçülebilirdir, dolayısıyla hemen hemen kesin olarak $N_t = M_t$ olur. O zaman $N$ de bir martingaldir.
:::

İspat, her filtrasyon için $M_t = \mathbb{E}[M_{t+} \mid \mathcal{F}_t]$ olduğunu gösterir. Filtrasyonun sağdan sürekliliği koşullu beklenen değeri kaldırır.

::: example ex:ctm-no-version (Hiçbir modifikasyonun gideremediği bir sıçrama)
$\xi = \pm 1$ olsun, her biri $\frac12$ olasılıkla. $\mathcal{F}_t$, $t \le 1$ için olasılığı $0$ ya da $1$ olan olayları, $t > 1$ için bütün olayları içersin. $M_t = \xi \mathbf{1}_{\{t > 1\}}$ süreci bir martingaldir. Sağdan sürekli bir $N$ modifikasyonu için hemen hemen kesin olarak $N_1 = \lim_n N_{1 + 1/n} = \xi$ olurdu, ama hemen hemen kesin olarak $N_1 = M_1 = 0$'dır. Demek ki böyle bir modifikasyon yoktur. Filtrasyon $1$'de sağdan sürekli değildir.
:::

::: check chk:ctm-regularity
1. @prop:ctm-doob, @ex:ctm-bad-version örneğindeki süreç için neden geçersizdir? İspatın hangi adımı olduğunu söyleyin.
2. @thm:ctm-cadlag ispatı, $\mathcal{F}_0$'ın sıfır ölçülü kümeleri içerdiğini nerede kullanır?
3. Yollar sağdan sürekli olmak üzere, her $t$ için $\lvert M_t \rvert \le 1$ olsun. $M_t$ hemen hemen kesin olarak yakınsar mı? $L^1$'de yakınsar mı?
:::
