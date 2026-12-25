---
title: Değişmez ölçüler
source: content/N16-ergodic-theory/12-amenable-groups/05-flr-invariant.md
source_hash: "0f2c039a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boş olmayan kompakt bir metrik uzayın her sürekli dönüşümünün bir değişmez olasılık ölçüsü vardır (@prop:uqe-set). Şimdi $\Gamma$ homeomorfizmalarla etki etsin: her $g \in \Gamma$'nın, $T_1 = \mathrm{id}$ ve $T_gT_h = T_{gh}$ olmak üzere, $X$'in bir $T_g$ homeomorfizması vardır. Bütün $T_g$'lerin koruduğu bir olasılık ölçüsü var mıdır? İki dönüşümün ortak bir ölçüsü olmayabilir.

::: example ex:flr-no-common (Ortak ölçüsü olmayan iki dönüşüm)
$\mathbb{T}$ çemberini elde etmek için $[0, 1]$'in $0$ ve $1$ uçlarını yapıştırın. $R$, irrasyonel bir $\alpha$ ile $x \mapsto x + \alpha$ dönmesi, $h(x) = x^2$ olsun. Bu, $0$ noktası sabit kalan bir çember homeomorfizmasıdır ve öbür her noktayı $0$'a çeker. @ex:uqe-square gereğince, $x^2$'nin $[0, 1]$ üzerindeki değişmez olasılık ölçüleri $\delta_0$ ve $\delta_1$'in karışımlarıdır. Çember üzerinde bu ikisi aynıdır. Demek ki $h$'nin biricik değişmez olasılık ölçüsü $\delta_0$'dır. Ama $R$, $\delta_0$'ı $\delta_\alpha \ne \delta_0$'a taşır.
:::

Birbiriyle değişmeli dönüşümler için bu olamaz.

::: theorem thm:flr-invariant-measure (Amenabl gruplar ve değişmez ölçüler)
Sayılabilir bir $\Gamma$ grubu, ancak ve ancak $\Gamma$'nın boş olmayan kompakt bir metrik uzay üzerinde homeomorfizmalarla yaptığı her etkinin bir değişmez Borel olasılık ölçüsü varsa amenabldır.
:::

::: proof
*$\Gamma$ amenabl olsun.* $(F_n)$ bir Følner dizisi olsun ve bir $x \in X$ noktasını sabit tutalım. $C(X)$ üzerindeki $f \mapsto A_{F_n}f(x)$ fonksiyonelleri pozitiftir ve $f = 1$'deki değerleri $1$'dir. $C(X)$ uzayı ayrılabilirdir. Demek ki @prop:wtop-sequential gereğince öyle bir alt dizi vardır ki bu alt dizi boyunca her $f \in C(X)$ için $A_{F_n}f(x)$'in bir $J(f)$ limiti vardır. Riesz teoremi (@thm:rmk-riesz) gereğince $J(f) = \int f \, d\mu$ olan bir $\mu$ Borel olasılık ölçüsü vardır. @eq:flr-average gereğince
$$ \lvert A_{F_n}(f \circ T_h)(x) - A_{F_n}f(x) \rvert \le \max \lvert f \rvert \cdot \frac{\lvert hF_n \triangle F_n \rvert}{\lvert F_n \rvert} \to 0 . $$ {#eq:flr-almost-invariant}
Demek ki bütün $f \in C(X)$ ve $h \in \Gamma$ için $\int f \circ T_h \, d\mu = \int f \, d\mu$'dür. @prop:mps-integral gereğince her $T_h$, $\mu$'yü korur.

*$\Gamma$'nın amenabl olmadığını varsayalım.* O zaman Reiter koşulu sağlanmaz. $K$, $\varphi_s$ ve $\delta$, @lem:flr-separation içindeki gibi olsun ve $M$ bütün $\lvert \varphi_s \rvert$'ler için bir sınır olsun. $Z = \big( [-M, M]^{\Gamma} \big)^K$'nin bir $x$ noktası, $x_s : \Gamma \to [-M, M]$ fonksiyonlarının bir ailesidir. $Z$ çarpımının sayılabilir sayıda çarpanı vardır, dolayısıyla $Z$, her koordinatta yakınsaklık için kompakt bir metrik uzaydır. $(T_hx)_s(k) = x_s(kh)$ dönüşümleri süreklidir ve @eq:flr-shift içindeki kaydırmada olduğu gibi $T_gT_h = T_{gh}$'dir. $y = (\varphi_s)_{s \in K}$ olsun ve $Y$, onun $\{T_hy : h \in \Gamma\}$ yörüngesinin kapanışı olsun. O zaman $\Gamma$ kompakt $Y$ kümesi üzerinde etki eder.

$\Phi(x) = \sum_{s \in K} \big( x_s(s) - x_s(1) \big)$ fonksiyonu $Z$ üzerinde süreklidir. Yörünge üzerinde $\Phi(T_hy) = \sum_s (\varphi_s(sh) - \varphi_s(h)) \ge \delta$'dır. Demek ki $Y$ üzerinde $\Phi \ge \delta$'dır. $\mu$'nün $Y$ üzerinde bir değişmez olasılık ölçüsü olduğunu varsayalım ve $e_s(x) = x_s(1)$ olsun. O zaman $x_s(s) = e_s(T_sx)$'tir, dolayısıyla $\int \Phi \, d\mu = \sum_s \big( \int e_s \circ T_s \, d\mu - \int e_s \, d\mu \big) = 0$'dır. Bu, $\Phi \ge \delta$ ile çelişir.
:::

@cor:flr-abelian gereğince, boş olmayan kompakt bir metrik uzayın birbiriyle değişmeli $T_1, \dots, T_d$ homeomorfizmalarının ortak bir değişmez olasılık ölçüsü vardır. @ex:flr-no-common ise serbest grubun amenabl olmadığının ikinci bir ispatını verir: her indirgenmiş kelimede $a$ yerine $R$, $b$ yerine $h$ koyun.

İspatın birinci kısmı daha fazlasını gösterir: herhangi bir başlangıç noktasından, bir Følner dizisi üzerindeki ortalamaların her limiti bir değişmez ölçüdür. Yalnızca bir tane varsa bütün ortalamalar aynı sayıya yakınsar (@exr:flr-uniform).

::: check chk:flr-invariant
1. $x \mapsto -x$ ve $x \mapsto x + 1$'in ürettiği grup $\mathbb{R}$ üzerinde etki eder. Bu grup amenabl mıdır? $\mathbb{R}$ üzerinde bir değişmez olasılık ölçüsü var mıdır?
2. İspatın birinci kısmını, @ex:flr-no-common içindeki $h$'nin kuvvetleri için, $F_n = [0, n)$ ve herhangi bir $x$ noktasıyla kullanın. Hangi ölçüyü elde ederiz?
:::
