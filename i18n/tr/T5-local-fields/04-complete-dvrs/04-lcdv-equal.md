---
title: "Eşit karakteristik"
source: content/T5-local-fields/04-complete-dvrs/04-lcdv-equal.md
source_hash: "c6294723"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$'nin karakteristiği $p > 0$ ise $\mathcal{O}_K$'de ve $k$'de $p = 0$'dır. Demek ki $k$'nin karakteristiği de $p$'dir. $K$'nin karakteristiği $0$ ise $k$'nin karakteristiği $0$ ya da bir $p$ asalı olabilir. $K$ ile $k$'nin karakteristikleri aynıysa $K$'nin durumuna **eşit karakteristik** (equal characteristic), $K$'nin karakteristiği $0$ ve $k$'nin karakteristiği $p > 0$ ise **karma karakteristik** (mixed characteristic) denir.

| $K$'nin karakteristiği | $k$'nin karakteristiği | ad | örnek |
| --- | --- | --- | --- |
| $0$ | $0$ | eşit karakteristik $0$ | $\mathbb{Q}((t))$ |
| $p$ | $p$ | eşit karakteristik $p$ | $\mathbb{F}_p((t))$ |
| $0$ | $p$ | karma karakteristik | $\mathbb{Q}_p$ |

Karma karakteristikte hiçbir $k_0 \subset \mathcal{O}_K$ cismi $k$'yi temsil edemez. $k_0$ cismi $\mathbb{Q}$'yu içerirdi, ama $\frac1p \notin \mathcal{O}_K$'dir. Eşit karakteristikte böyle bir cisim vardır.

::: theorem thm:lcdv-equal-characteristic (Eşit karakteristik) {lean="none: Mathlib has no coefficient fields of complete discrete valuation rings"}
$K$ ile $k$'nin karakteristikleri aynı olsun ve $k$ mükemmel olsun.

1. $\mathcal{O}_K$ halkası, indirgemenin $k$'ye izomorf olarak gönderdiği bir $k_0$ cismi içerir.
2. Böyle her $k_0$ için, ters izomorfizma $s: k \to k_0$ olmak üzere, ve her $\pi$ yerel üreteci için şu dönüşüm
$$ k[[t]] \to \mathcal{O}_K , \qquad \sum_{i \geq 0} a_it^i \mapsto \sum_{i \geq 0} s(a_i)\pi^i , $$ {#eq:lcdv-equal}
bir halka izomorfizmasıdır. Bir $k((t)) \cong K$ izomorfizmasına genişler.
3. Karakteristik $p > 0$ ise yalnız bir $k_0$ vardır ve $s(a) = [a]$'dır.
:::

::: proof
**$p$ karakteristiğinde cisim.** @thm:lcdv-teichmuller teoreminin 4. maddesi gereğince $a \mapsto [a]$ dönüşümü toplamları ve çarpımları korur. Demek ki görüntüsü 1. maddedeki gibi bir $k_0$ cismidir. 1. maddedeki gibi her cisim için $s$ dönüşümü çarpımsaldır, dolayısıyla o teoremdeki biriciklik gereğince $s(a) = [a]$'dır.

**$0$ karakteristiğinde cisim.** Her $n \neq 0$ tam sayısı $k$'de $0$ değildir, dolayısıyla $\mathcal{O}_K$'de bir birimdir ve $\mathbb{Q} \subset \mathcal{O}_K$ olur. $\mathcal{O}_K$'deki bir cisimler zincirinin birleşimi $\mathcal{O}_K$'de bir cisimdir. Zorn lemması (@thm:cho-zorn) gereğince $\mathcal{O}_K$'de $\mathbb{Q}$'yu içeren maksimal bir $k_0$ cismi vardır. İndirgeme $k_0$ üzerinde birebirdir. $k_1 \subseteq k$ onun görüntüsü olsun ve bir $a \in k$'nin $k_1$'de olmadığını varsayalım. $k_0$'ı genişletiyoruz, bu ise bir çelişkidir.

$a$, $k_1$ üzerinde aşkınsa $x \in \mathcal{O}_K$, $a$ sınıfında olsun. $k_0$ üzerindeki sıfırdan farklı her $g$ polinomu için $g(x)$'in sınıfı $\bar g(a) \neq 0$'dır. Demek ki $g(x)$ bir birimdir ve $k_0(x)$ cismi $\mathcal{O}_K$'dedir.

$a$, $k_1$ üzerinde cebirselse $\bar g$ onun $k_1$ üzerindeki minimal polinomu ve $g$, $k_0$ üzerinde indirgemesi $\bar g$ olan monik polinom olsun. $0$ karakteristiğinde $\bar g$'nin $a$ kökü basittir. @prop:lhen-newton gereğince $g$'nin $a$ sınıfında bir $\xi \in \mathcal{O}_K$ kökü vardır. $g$, $k_0$ üzerinde indirgenemez olduğundan $k_0[\xi]$ halkası bir cisimdir ve $\mathcal{O}_K$'dedir. $a \notin k_1$ olduğundan $k_0$'dan büyüktür.

**İzomorfizma.** $k_0$ cismi, $k$'nin $0$'ı içeren bir temsilciler kümesidir. Demek ki @eq:lcdv-equal dönüşümü @thm:lcmp-expansion gereğince birebir örtendir. Toplamları korur, çünkü $s$ ve limitler korur. Seriler için çarpım formülü (@cor:lcmp-product) gereğince
$$ \Bigl( \sum_i s(a_i)\pi^i \Bigr) \Bigl( \sum_j s(b_j)\pi^j \Bigr) = \sum_n \Bigl( \sum_{i + j = n} s(a_i)s(b_j) \Bigr) \pi^n = \sum_n s \Bigl( \sum_{i + j = n} a_ib_j \Bigr) \pi^n , $$
olur, dolayısıyla çarpımları korur. Cisimler iki halkanın kesirler cisimleridir.
:::

1\. maddedeki gibi bir $k_0$ cismine *katsayı cismi* denir. @fig:lcdv-equal iki durumu karşılaştırır. $\mathbb{F}_5((t))$'deki basamaklar her konumda ayrı ayrı toplanır, $\mathbb{Q}_5$'tekilerde ise elde oluşur.

::: figure fig:lcdv-equal {fig=t5-lcdv-equal width=0.95}
Basamakları $3, 4$ ve $4, 3$ olan iki elemanın toplamı. Solda: $\mathbb{F}_5((t))$'de basamaklar bir cisimdedir ve $(3 + 4t) + (4 + 3t) = 2 + 2t$'dir. Sağda: $\mathbb{Q}_5$'te aynı basamaklar, her konumda bir eldeyle, $23 + 19 = 42 = 2 + 3 \cdot 5 + 1 \cdot 5^2$ verir.
:::

::: example ex:lcdv-completion-quadratic ($\mathbb{Q}(t)$'nin bir tamlaması)
$K$, $\mathbb{Q}(t)$'nin indirgenemez $P = t^2 - 2$ polinomundaki tamlaması olsun. Kalan sınıfı cismi $\mathbb{Q}[t]/(t^2 - 2) = \mathbb{Q}(\sqrt2)$'dir ve $t$'nin sınıfı $2$'nin bir kareköküdür. $t$ elemanı $K$'de $2$'nin bir karekökü değildir, çünkü $t^2 = 2 + P$'dir. Onu düzeltiyoruz. Şu seri
$$ \Bigl( 1 + \frac P2 \Bigr)^{-1/2} = 1 - \frac P4 + \frac{3P^2}{32} - \cdots $$
yakınsar, çünkü terimlerinin değerlemeleri en az $0, 1, 2, \ldots$'dir. $t$ ile bu serinin $\theta$ çarpımı $\theta^2 = (2 + P)(1 + \frac P2)^{-1} = 2$ eşitliğini sağlar. Demek ki $k_0 = \mathbb{Q}(\theta)$ bir katsayı cismidir ve $K = \mathbb{Q}(\theta)((P)) \cong \mathbb{Q}(\sqrt2)((X))$'tir.
:::

::: example ex:lcdv-completion-function-field ($\mathbb{F}_q(t)$'nin tamlamaları)
$K$, $\mathbb{F}_q(t)$'nin, derecesi $d$ olan monik, indirgenemez bir $P$ polinomundaki tamlaması olsun. Kalan sınıfı cisminin $q^d$ elemanı vardır. Teorem gereğince $K \cong \mathbb{F}_{q^d}((X))$'tir; burada $P$, $X$'e karşılık gelir. Sonsuzdaki yerin kalan sınıfı cismi $\mathbb{F}_q$ ve yerel üreteci $1/t$'dir, dolayısıyla orada $K = \mathbb{F}_q((1/t))$'dir. Bu, @ex:lcmp-better-digits örneğinin vaat ettiğini ispatlar. Basamakların cismi $[a]$'ların kümesidir ve $a$ sınıfındaki herhangi bir $x$ için $[a] = \lim x^{q^{dn}}$'dir.
:::

$0$ karakteristiğinde katsayı cismi genel olarak biricik değildir (@exr:lcdv-other-coefficient-field). $k$'nin mükemmel olduğu varsayımı 1. madde için gerekli değildir. Cohen 1946'da, bir cisim içeren her tam Noether yerel halkasının bir katsayı cismi içerdiğini ispatladı [@cohen1946]. Mükemmel olmayan, $p$ karakteristikli $k$ için Teichmüller dönüşümü $k$ üzerinde tanımlı değildir ve ispat, $k$'nin, uygun bir anlamda bir taban olan bir kümesinin yükseltmelerini seçer. O zaman katsayı cismi biricik değildir. Bu sonucu kullanmıyoruz.

::: check chk:lcdv-equal
1. $\mathbb{Q}_p$ neden $\mathbb{F}_p$'ye izomorf hiçbir cisim içermez?
2. $K$, $\mathbb{F}_2(t)$'nin $P = t^2 + t + 1$'deki tamlaması olsun. $K$ nedir ve $K$'de mertebesi $3$ olan bir elemanı nasıl hesaplarsınız?
3. $\mathbb{Q}(t)$'nin $t^2 - 2$'deki tamlaması $\mathbb{Q}((X))$'e izomorf mudur?
:::
