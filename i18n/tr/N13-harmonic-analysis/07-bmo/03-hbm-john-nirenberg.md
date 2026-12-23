---
title: "John ve Nirenberg eşitsizliği"
source: content/N13-harmonic-analysis/07-bmo/03-hbm-john-nirenberg.md
source_hash: "cf743d7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$|f - f_Q|$'nun $Q$ üzerindeki ortalaması en çok $1$ ise Markov eşitsizliği $Q$'nun $|f - f_Q| > \alpha$ olan parçasını $\frac1\alpha |Q|$ ile sınırlar. Ama bir BMO fonksiyonu böyle bir sınırı $Q$'nun içindeki bütün küplerde de sağlar. Bu yüzden bu parça, @eq:hbm-log-levels içindeki logaritmada olduğu gibi, üstel olarak azalır.

Bir $Q$ küpü için $\mathcal{D}(Q)$; $Q$'nun, onun $2^n$ alt küpünün (onu böldüğümüz, kenarı $\frac12 \ell(Q)$ olan küplerin), onların alt küplerinin ve böyle devam eden küplerin ailesi olsun. $Q$ bir dyadik küpse bunlar $Q$'nun içindeki dyadik küplerdir.

::: theorem thm:hbm-john-nirenberg (John-Nirenberg eşitsizliği) {lean="none: the dyadic case is new and can go to the Lean file of the volume; Mathlib has no BMO"}
$Q$ bir küp, $f \in L^1(Q)$ olsun ve $A > 0$, bütün $R \in \mathcal{D}(Q)$'lar için $\frac{1}{|R|} \int_R |f - f_R| \, dx \le A$ olan bir sayı olsun. O zaman bütün $\alpha > 0$ için
$$ |\{ x \in Q : |f(x) - f_Q| > \alpha \}| \le e \, \exp\Big( - \frac{\alpha}{2^n e A} \Big) \, |Q| . $$ {#eq:hbm-john-nirenberg}
Özel olarak, bu sayılar sonluysa ve $0$ değilse, bütün $Q$ küpleri için $A = \lVert f \rVert_{\mathrm{BMO}}$, bütün dyadik $Q$ küpleri için $A = \lVert f \rVert_{\mathrm{BMO}_d}$ alabiliriz.
:::

Buna **John-Nirenberg eşitsizliği** (John-Nirenberg inequality) denir. Fikir, durma küplerinin yinelenen bir seçimidir. $A = 1$ olsun. $|f - f_Q|$'nun ortalaması $e$'nin üstüne çıkana dek $Q$'dan aşağı inin. $Q_j$ durma küpleri $Q$'nun en çok $\frac1e$ payını doldurur ve $Q$'dan $Q_j$'ye $f$'nin ortalaması en çok $2^n e$ kadar kayar. Her $Q_j$'de problem yeniden başlar (@fig:hbm-john-nirenberg). Demek ki $\alpha$'da uzunluğu $2^n e$ olan her adımda pay $\frac1e$ katına iner.

::: figure fig:hbm-john-nirenberg {fig=n13-hbm-john-nirenberg width=0.95}
$Q$ birim karesindeki durma küplerinin ilk iki kuşağı. Fonksiyon, $A = 1$ olmak üzere, $\log |x - p| + \log |x - q|$'nun bir katıdır. Daha iyi görülsün diye yükseklik $e$ yerine $1.4$'tür, dolayısıyla her kuşak bir öncekinin en çok $\frac{1}{1.4}$ payını doldurur. Solda: $Q$'daki $Q_j$ küpleri. Sağda: $Q_j$ küplerindeki ikinci kuşak küpler.
:::

::: proof
$f$'yi $A$'ya bölün. Demek ki $A = 1$ olduğunu varsayabiliriz. $\alpha \ge 0$ için $F(\alpha)$, $|R|^{-1} \, |\{ x \in R : |f(x) - f_R| > \alpha \}|$'nin $R \in \mathcal{D}(Q)$ üzerinden supremumu olsun. O zaman $F(\alpha) \le 1$'dir. Şunu gösteririz:
$$ F(\alpha) \le \frac1e \, F(\alpha - 2^n e) \qquad (\alpha \ge 2^n e) . $$ {#eq:hbm-jn-step}

*Durma küpleri.* $R \in \mathcal{D}(Q)$'yu sabit tutalım. $R_1, R_2, \dots$, $\mathcal{D}(R)$'de, üzerlerindeki $|f - f_R|$ ortalaması $e$'nin üstünde olan maksimal küpler olsun. Bunlar sıfır ölçülü kümeler farkıyla ayrıktır. $R$ bunlardan biri değildir, çünkü ortalaması en çok $1$'dir. Demek ki $R_j$'nin öncülü de $\mathcal{D}(R)$'dedir ve ortalaması en çok $e$'dir. Buradan $|f - f_R|$'nin $R_j$ üzerindeki ortalaması $e$'nin üstünde ve en çok $2^n e$'dir. Birinci sınır şunu verir:
$$ \sum_j |R_j| \le \frac1e \int_R |f - f_R| \, dx \le \frac1e |R| . $$ {#eq:hbm-jn-measure}
İkincisi $|f_{R_j} - f_R| \le 2^n e$ verir. @eq:hmx-stopping-outside içindeki gibi, $R$'nin $R_j$ küplerinin dışında kalan kısmında hemen her yerde $|f - f_R| \le e$'dir.

*Adım.* $\alpha \ge 2^n e$ olsun. $\alpha \ge e$ olduğundan $|f(x) - f_R| > \alpha$ olan hemen her $x \in R$ bir $R_j$'nin içindedir. Orada $|f(x) - f_{R_j}| > \alpha - 2^n e$'dir. $R_j \in \mathcal{D}(Q)$ olduğundan bu, $R_j$'nin, ölçüsü en çok $F(\alpha - 2^n e) |R_j|$ olan bir parçası üzerinde geçerlidir. $j$ üzerinden toplam ve @eq:hbm-jn-measure şunu verir:
$$ |\{ x \in R : |f(x) - f_R| > \alpha \}| \le F(\alpha - 2^n e) \sum_j |R_j| \le \frac1e \, F(\alpha - 2^n e) \, |R| . $$
$|R|$'ye bölün ve $R$ üzerinden supremum alın.

*Son.* $\alpha > 0$ olsun ve $k \ge 0$, $\frac{\alpha}{2^n e}$'nin tam kısmı olsun. @eq:hbm-jn-step eşitsizliğini $k$ kez, sonra $F \le 1$'i kullanırız. $k > \frac{\alpha}{2^n e} - 1$ olduğundan $F(\alpha) \le e^{-k} \le e \, \exp(-\frac{\alpha}{2^n e})$ elde ederiz. $R = Q$ için iddia budur.
:::

Yükseklik neden $e$? Bir $s > 1$ yüksekliğiyle ispat $\frac{\log s}{2^n s}$ azalma hızını verir ve bu $s = e$ için en büyüktür.

## Bütün üsler denktir

::: corollary cor:hbm-lp-norms (Üsler ve üstel fonksiyonlar) {lean="none: new; Mathlib has no BMO"}
$f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun.

1. $1 \le p < \infty$ ve $C_p = 2^n e \, (e \, \Gamma(p + 1))^{1/p}$ için
$$ \lVert f \rVert_{\mathrm{BMO}} \le \sup_Q \Big( \frac{1}{|Q|} \int_Q |f - f_Q|^p \, dx \Big)^{1/p} \le C_p \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-lp-norms}
2. $\lVert f \rVert_{\mathrm{BMO}} > 0$ olsun. $0 < c < \frac{1}{2^n e \lVert f \rVert_{\mathrm{BMO}}}$ ve her $Q$ küpü için, $a = 2^n e \, c \, \lVert f \rVert_{\mathrm{BMO}} < 1$ ile,
$$ \frac{1}{|Q|} \int_Q e^{c |f - f_Q|} \, dx \le 1 + \frac{e a}{1 - a} . $$ {#eq:hbm-exponential}
Demek ki $e^{c|f|}$ her küp üzerinde integrallenebilirdir.
:::

::: proof
$\lVert f \rVert_{\mathrm{BMO}} > 0$ ve $b = 2^n e \lVert f \rVert_{\mathrm{BMO}}$ olsun ve $d(\alpha)$, $Q$'nun $|f - f_Q| > \alpha$ olan payı olsun. @eq:hmx-layer-cake ve @thm:hbm-john-nirenberg gereğince
$$ \frac{1}{|Q|} \int_Q |f - f_Q|^p \, dx = \int_0^\infty p \alpha^{p-1} d(\alpha) \, d\alpha \le e \int_0^\infty p \alpha^{p-1} e^{-\alpha/b} \, d\alpha = e \, \Gamma(p + 1) \, b^p . $$
Bu, 1. maddenin sağ yarısıdır. Sol yarısı Hölder eşitsizliğidir. Aynı biçimde, $t = e^{c \alpha} - 1$ ile, $e^{c|f - f_Q|} - 1$'in ortalaması şudur:
$$ \int_0^\infty c \, e^{c \alpha} d(\alpha) \, d\alpha \le e c \int_0^\infty e^{(c - 1/b) \alpha} \, d\alpha = \frac{e c}{1/b - c} = \frac{e a}{1 - a} . $$
Son olarak $e^{c|f|} \le e^{c|f_Q|} e^{c|f - f_Q|}$'dur.
:::

2\. maddenin karşıtı da geçerlidir. Bir $c > 0$ için $e^{c|f - f_Q|}$'nun ortalamalarının ortak bir $K$ sınırı varsa $c \, |f - f_Q| \le e^{c|f - f_Q|}$, $\lVert f \rVert_{\mathrm{BMO}} \le \frac Kc$ verir. Logaritma, üstel bir sınırdan daha iyi hiçbir sınırın olanaklı olmadığını gösterir. N11, Kısım 7.7'de aynı küp seçimi, Harnack eşitsizliğinin ispatındaki bir adım için @eq:hbm-exponential gibi bir sınır verir.

Sınır gerçek paylara ne kadar yakındır? @fig:hbm-decay onu üç fonksiyonla karşılaştırıyor.

::: figure fig:hbm-decay {fig=n13-hbm-decay width=0.95}
$Q = [0, 1)$ ve $\mathcal{D}(Q)$ üzerinde $\lVert f \rVert_{\mathrm{BMO}_d} = 1$ olan üç fonksiyon için $[0, 1)$'in $|f - f_Q| > \alpha$ olan payı, logaritmik ölçekte. Birincisi $\log x$'in bir katıdır. İkincisi, $64$ eşit aralık üzerinde rastgele $1$ ve $-1$ değerleri alan bir fonksiyonun periyodik Hilbert dönüşümünün bir katıdır. Üçüncüsü, Haar fonksiyonlarının rastgele bir toplamının bir katıdır. Doğru, @eq:hbm-john-nirenberg sınırıdır.
:::

$(0, 1)$ üzerinde $f = \log x$ için $A = \frac2e$ alabiliriz. Bu, $(0, 2^{-j})$ aralıkları üzerindeki ortalama salınımdır. $\mathcal{D}(Q)$'nun başka her aralığı üzerinde fonksiyon en çok $\log 2$ kadar değişir, dolayısıyla ortalama salınımı en çok $\frac12 \log 2 < \frac2e$'dir. Sınır $\frac{1}{2eA} = \frac14$ hızıyla azalır, gerçek hız ise $1$'dir.

::: check chk:hbm-john-nirenberg
1. $n = 1$ ve $\lVert f \rVert_{\mathrm{BMO}} = 1$ olsun. @eq:hbm-john-nirenberg hangi $\alpha$'lar için bir şey söyler?
2. İspat, küçük küpler için ortalama salınım sınırını nerede kullanır?
3. $|\log x + 1|^2$'nin $(0, 1)$ üzerindeki ortalamasını hesaplayın ve $(\frac2e)^2$ ile karşılaştırın.
:::
