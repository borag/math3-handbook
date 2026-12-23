---
title: "Kesin bir yasa"
source: content/N13-harmonic-analysis/03-hilbert-transform/04-hht-stein-weiss.md
source_hash: "0334fd30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $1$ olan bir $E$ bloğu için $|H 1_E(x)| > \alpha$'yı kesin olarak çözebiliriz. $k = e^{\pi \alpha}$ ile koşul $|x| > k |x - 1|$ ya da $|x| < \frac1k |x - 1|$'dir. Birinci küme $\frac{k}{k + 1}$'den $\frac{k}{k - 1}$'e giden, uzunluğu $\frac{2k}{k^2 - 1} = \frac{1}{\sinh \pi \alpha}$ olan aralıktır. İkincisi onun $\frac12$'ye göre ayna görüntüsüdür. Demek ki ölçü $\frac{2}{\sinh \pi \alpha}$'dır. Stein ve Weiss, ölçüsü $1$ olan her kümenin aynı sayıyı verdiğini buldu.

::: theorem thm:hht-stein-weiss (Stein-Weiss) {lean="none: Mathlib has no Hilbert transform"}
$E \subseteq \mathbb{R}$ ölçüsü sonlu, ölçülebilir bir küme ve $\alpha > 0$ olsun. O zaman
$$ |\{ x : |H 1_E(x)| > \alpha \}| = \frac{2 |E|}{\sinh \pi \alpha} . $$ {#eq:hht-stein-weiss}
:::

@fig:hht-stein-weiss üç kümeyi karşılaştırıyor. Aralıkların sonlu bir birleşimi için küme, iki polinomun kökleriyle verilir. Yalnızca köklerin toplamı önemlidir ve onu katsayılardan okuruz.

::: proof
*Adım 1: sonlu birleşimler.* $E$, $a_1 < b_1 < a_2 < \dots < b_n$ olmak üzere $(a_i, b_i)$, $1 \le i \le n$, aralıklarının birleşimi olsun. O zaman $H 1_E = \frac1\pi \log |R|$'dir, burada
$$ R(x) = \prod_{i=1}^n \frac{x - a_i}{x - b_i} = 1 + \sum_{i=1}^n \frac{c_i}{x - b_i} , \qquad c_i = (b_i - a_i) \prod_{j \ne i} \frac{b_i - a_j}{b_i - b_j} . $$ {#eq:hht-rational}
$j \ne i$ olan her çarpanda iki fark da aynı işaretlidir, dolayısıyla $c_i > 0$'dır. Buna göre $R$, kutuplar arasındaki her aralıkta azalır ve $x \to \pm \infty$ iken $R \to 1$'dir. $k = e^{\pi \alpha} > 1$ olsun.

*$R > k$ kümesi.* $b_{n+1} = \infty$ olsun. $(b_i, b_{i+1})$ üzerinde $R$ fonksiyonu $\infty$'dan $-\infty$'a, $i = n$ için ise $1$'e azalır. $(-\infty, b_1)$ üzerinde $1$'den küçüktür. Demek ki $\{R > k\}$, $r_i$ sayısı $R = k$'nin $(b_i, b_{i+1})$'deki biricik kökü olmak üzere, $(b_i, r_i)$ aralıklarının birleşimidir. $n$ tane $r_i$ sayısı şu polinomun bütün kökleridir:
$$ k \prod_i (x - b_i) - \prod_i (x - a_i) = (k - 1) x^n - \Big( k \sum_i b_i - \sum_i a_i \Big) x^{n-1} + \cdots . $$
Demek ki $\sum r_i = \frac{1}{k-1} \big( k \sum b_i - \sum a_i \big)$'dir ve
$$ |\{ R > k \}| = \sum_i (r_i - b_i) = \frac{1}{k - 1} \sum_i (b_i - a_i) = \frac{|E|}{k - 1} . $$ {#eq:hht-outside}

*$R < -k$ kümesi.* $b_0 = -\infty$ olsun. Aynı biçimde küme, $s_i$ sayısı $R = -k$'nin $(b_{i-1}, b_i)$'deki biricik kökü olmak üzere, $(s_i, b_i)$ aralıklarının birleşimidir. $s_i$'ler $k \prod (x - b_i) + \prod (x - a_i)$'nin kökleridir. Demek ki $\sum s_i = \frac{1}{k + 1} \big( k \sum b_i + \sum a_i \big)$ ve $|\{ R < -k \}| = \frac{|E|}{k + 1}$'dir.

Birlikte $|\{ H 1_E > \alpha \}| = |E| \big( \frac{1}{k-1} + \frac{1}{k+1} \big) = \frac{|E|}{\sinh \pi \alpha}$ olur. @eq:hht-symmetry gereğince $\{ H 1_E < -\alpha \}$ kümesi $\{ H 1_{-E} > \alpha \}$'nın ayna görüntüsüdür ve $|-E| = |E|$'dir. Demek ki ölçüsü aynıdır.

*Adım 2: bütün kümeler.* $|E| < \infty$ ve $n \ge 1$ olsun. @exr:omeas-finite-union gereğince $|E \mathbin{\triangle} E_n| \le \frac1n$ olan sonlu bir $E_n$ aralık birleşimi vardır. Sonlu sayıda noktayı değiştirebiliriz, böylece $E_n$, Adım 1'deki biçimde olur. $u_n = 1_E - 1_{E_n}$ fonksiyonu $\lVert H u_n \rVert_2^2 = \lVert u_n \rVert_2^2 \le \frac1n$'i sağlar. $0 < \delta < \alpha$ için üçgen eşitsizliği şunu verir:
$$ |\{ |H 1_{E_n}| > \alpha + \delta \}| - \frac{1}{n \delta^2} \le |\{ |H 1_E| > \alpha \}| \le |\{ |H 1_{E_n}| > \alpha - \delta \}| + \frac{1}{n \delta^2} , $$
çünkü $|\{ |H u_n| > \delta \}| \le \frac{1}{n \delta^2}$'dir. $E_n$ için olan yasayı yerine koyar ve $|E_n| \to |E|$ ile $n \to \infty$ alırız. Demek ki ölçü $\frac{2 |E|}{\sinh \pi (\alpha + \delta)}$ ile $\frac{2 |E|}{\sinh \pi (\alpha - \delta)}$ arasındadır. Şimdi $\delta \to 0$ alın.
:::

::: example ex:hht-law (Uzunluğu 1 olan tek bir aralık)
Ölçü $\alpha = \frac12$ için $\frac{2}{\sinh (\pi / 2)} = 0.86907$, $\alpha = 1$ için $\frac{2}{\sinh \pi} = 0.17318$'dir. $E = [0, 1] \cup [2, 3]$ ve $\alpha = \frac12$ için, uzunluğu $2$ olan tek bir aralıktaki gibi, $2 \cdot 0.86907 = 1.73815$'tir. İspat gereğince ve $R$, $E$'nin içinde negatif, dışında pozitif olduğundan, $E$'nin içindeki parçanın ölçüsü $\frac{2|E|}{e^{\pi \alpha} + 1}$, dışındaki parçanınki $\frac{2|E|}{e^{\pi \alpha} - 1}$'dir. Ayna görüntüsü $H 1_E < -\alpha$ için aynı bölünmeyi verir.
:::

::: figure fig:hht-stein-weiss {fig=n13-hht-stein-weiss width=0.95}
Ölçüsü $1$ olan, bir, üç ve sekiz aralıklı üç $E$ kümesi (ince çubuklar) ve her birinin altında $|H 1_E| > \frac12$ olan küme (kalın çubuklar). $E$'nin her uç noktasının çevresinde tek bir kalın çubuk vardır. Kalın çubukların toplam uzunluğu her satırda $0.86907$'dir.
:::

## Sonuçlar

@eq:hmx-power gereğince yasa $H 1_E$'nin her normunu verir (@exr:hht-growth). Yasa aynı zamanda her $q \ge 1$ için kısıtlı zayıf $(q, q)$ tipli bir sınırdır, çünkü $\alpha^q / \sinh \pi \alpha$, $\alpha > 0$ için sınırlıdır:
$$ \lVert H 1_E \rVert_{q, \infty} \le C_q |E|^{1/q} , \qquad C_q = \sup_{\alpha > 0} \alpha \Big( \frac{2}{\sinh \pi \alpha} \Big)^{1/q} . $$ {#eq:hht-restricted}
$1 < p < \infty$ olsun ve $1 < q_0 < p < q_1 < \infty$ olan $q_0$ ve $q_1$'i seçin. O zaman @thm:hip-restricted, $f \in S(\mathbb{R})$ için $\lVert Hf \rVert_p \le C \lVert f \rVert_p$ verir. Bu, @thm:hht-riesz teoreminin üçüncü bir ispatıdır. Yalnızca gösterge fonksiyonlarını kullanır.

Yasa, üstel fonksiyonlar hakkındaki soruyu gösterge fonksiyonları için sonuca bağlar. $0 < |E| < \infty$ ve $c > 0$ olsun ve $B$ sınırlı bir küme olsun. @eq:hmx-power eşitliğindeki gibi
$$ \int_B e^{c |H 1_E|} \, dx = |B| + c \int_0^\infty e^{c \alpha} \, |\{ x \in B : |H 1_E(x)| > \alpha \}| \, d\alpha \le |B| + c \int_0^\infty e^{c \alpha} \min \Big( |B| , \frac{2 |E|}{\sinh \pi \alpha} \Big) \, d\alpha . $$
Son integral $c < \pi$ için sonludur. Bir blok ve $c = \pi$ için, $B$ bloğun bir uç noktasını iç noktası olarak içeriyorsa sol taraf sonsuzdur.

::: check chk:hht-stein-weiss
1. Hangi $\alpha$ için @eq:hht-stein-weiss eşitliğindeki ölçü $|E|$'ye eşittir?
2. $E$ ve $F$, ölçüsü $1$ olan ayrık kümeler olsun. $\{ |H 1_E + H 1_F| > \alpha \}$'nın ölçüsü nedir?
3. Yasa neden $|H(2 \cdot 1_E)|$ için aynı biçimde geçerli değildir? O zaman yasa nedir?
:::
