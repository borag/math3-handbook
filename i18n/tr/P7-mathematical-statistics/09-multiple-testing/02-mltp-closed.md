---
title: Kapalı test
source: content/P7-mathematical-statistics/09-multiple-testing/02-mltp-closed.md
source_hash: "cbf1431b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok test için bir kural, hipotezlerin hangi kümesi doğru olursa olsun işe yaramalıdır. Kapanış ilkesi bu isteği, hipotezlerin her kesişimi için bir teste indirger.

## Birlikte doğru olabilen hipotezler

$\mathcal{P}$, verinin sahip olabileceği bütün dağılımların kümesi olsun. $H_1, \ldots, H_m$ hipotezleri $\mathcal{P}$'nin alt kümeleridir ve verinin $P$ dağılımı $H_i$'deyse $H_i$ doğrudur. Birkaçı birlikte doğru olabilir. $I_0$ doğru hipotezlerin indislerinin kümesi, $m_0$ bu kümenin eleman sayısı olsun. İkisi de $P$'ye bağlıdır ve onları bilmeyiz.

Her $i$ için $p_i$, değerleri $[0, 1]$'de olan bir [[p-value|p-değeri]] olsun. Bütün $t \in [0, 1]$ ve bütün $P \in H_i$ için $P(p_i \le t) \le t$ ise $p_i$ *geçerlidir*. P2'nin p-değerleri geçerlidir (@thm:hyt-p-uniform). Doğru bir hipotezin p-değerine “doğru p-değeri” deriz. Öteki p-değerlerinin dağılımı herhangi bir dağılım olabilir.

Bir *kural*, veriden hipotezlerin bir kümesini seçer ve onları reddeder. $R$ reddedilen hipotezlerin sayısı, $V$ de bunların arasındaki doğru hipotezlerin sayısı olsun. @def:hyt-fwer tanımındaki [[family-wise-error-rate|aile bazında hata oranı]] $P(V \ge 1)$'dir. Her $P \in \mathcal{P}$ için $P(V \ge 1) \le \alpha$ ise kural bu oranı $\alpha$ düzeyinde *denetler*.

## Kapanış ilkesi

Boş olmayan bir $I$ indis kümesi için $H_I = \bigcap_{i \in I} H_i$ olsun. Bu hipotez, $i \in I$ olan bütün $H_i$'lerin doğru olduğunu söyler; ötekiler doğru ya da yanlış olabilir. Her $I$ için, değerleri $0$ ve $1$, düzeyi $\alpha$ olan bir $\phi_I$ testi alın; yani her $P \in H_I$ için $P(\phi_I = 1) \le \alpha$ olsun. Bu $2^m - 1$ test, **kapalı test ilkesi** (closed testing principle) gereğince tek tek hipotezler için bir kural verir [@marcus1976].

::: theorem thm:mltp-closed (Kapalı test) {lean="none: a finite case is an exercise"}
$i$'yi içeren bütün $I$ kümeleri için $\phi_I = 1$ ise $H_i$'yi reddedin. Bu kural aile bazında hata oranını $\alpha$ düzeyinde denetler.
:::

::: proof
$I_0$ boşsa yanlış ret olamaz. Değilse $P \in H_{I_0}$'dır. Kuralın doğru bir $H_i$ hipotezini reddettiğini varsayın. O zaman $i \in I_0$'dır, dolayısıyla $I_0$, $i$'yi içeren kümelerden biridir ve $\phi_{I_0} = 1$'dir. Buradan $P(V \ge 1) \le P(\phi_{I_0} = 1) \le \alpha$ çıkar.
:::

İspat yalnızca $\phi_{I_0}$'ı kullanır. Bütün öteki testlere, $I_0$'ı bilmediğimiz için ihtiyaç duyarız. Hiçbir dağılım $H_I$'yı sağlamıyorsa $\phi_I$ üzerindeki koşul boştur ve $\phi_I = 1$ alabiliriz.

Aile bazında hata oranını denetleyen her kural bir kapanışın içindedir. Kural, $i \in I$ olan bir $H_i$'yi reddediyorsa $\phi_I = 1$ olsun. O zaman $\phi_I$'nın düzeyi $\alpha$'dır ve bu testlerin kapanışı, kuralın reddettiği her şeyi reddeder.

## Holm kuralı bir kapanıştır

$\phi_I$ için Bonferroni testini alın: $i \in I$ olan en küçük $p_i$ en çok $\frac{\alpha}{\lvert I \rvert}$ ise $H_I$'yı reddedin. Geçerli p-değerleri için bu testin düzeyi $\alpha$'dır (@thm:union-bound). Kapanış $2^m - 1$ kümeye bakar, ama [[holm-procedure|Holm yöntemi]] (@alg:hyt-holm) aynı sonuca $m$ adımda ulaşır.

::: proposition prop:mltp-holm (Holm kuralı Bonferroni testinin kapanışıdır) {lean="none: not in Mathlib"}
Eşit değerler de içinde olmak üzere bütün $p_1, \ldots, p_m$ değerleri için, Bonferroni'nin $\phi_I$ testlerinin kapanışı, $\alpha$ düzeyindeki Holm yöntemiyle aynı hipotezleri reddeder.
:::

::: proof
Hipotezleri $p_1 \le \cdots \le p_m$ olacak biçimde numaralayın; eşit değerlerin sırası herhangi bir sıra olabilir.

*Holm reddederse kapanış da reddeder.* Holm yöntemi $H_j$'yi reddetsin. O zaman bütün $l \le j$ için $p_l \le \frac{\alpha}{m - l + 1}$'dir. $I$, $j$'yi içersin ve $l$, $I$'nın en küçük indisi olsun. O zaman $l \le j$'dir ve $I$, $\{l, \ldots, m\}$'nin bir alt kümesidir. Demek ki $\lvert I \rvert \le m - l + 1$'dir ve
$$ \min_{i \in I} p_i = p_l \le \frac{\alpha}{m - l + 1} \le \frac{\alpha}{\lvert I \rvert} . $$
olur. Buradan, $j$'yi içeren her $I$ için $\phi_I = 1$'dir.

*Holm reddetmezse kapanış da reddetmez.* Holm yöntemi $H_j$'yi reddetmiyorsa, $p_l > \frac{\alpha}{m - l + 1}$ olan bir $l \le j$ adımında durur. $I = \{l, \ldots, m\}$ kümesi $j$'yi içerir, $m - l + 1$ elemanı vardır ve en küçük p-değeri $p_l$'dir. Demek ki $\phi_I = 0$'dır ve kapanış $H_j$'yi reddetmez.
:::

Bu, @thm:mltp-closed ile birlikte, Holm yönteminin aile bazında hata oranını denetlediğini yeniden ispatlar (@prop:hyt-holm).

::: example ex:mltp-closure (Üç hipotez)
@fig:mltp-closure içinde kapanış $H_1$'i reddeder, çünkü $1$'i içeren dört kümenin hepsinin testi reddeder. $H_2$'yi ve $H_3$'ü reddetmez, çünkü $\{2, 3\}$'ün testi reddetmez. Holm yöntemi $0.01$'i $0.0167$ ile, sonra $0.03$'ü $0.025$ ile karşılaştırır ve durur.
:::

::: figure fig:mltp-closure {fig=p7-mltp-closure width=1.0}
$p_1 = 0.01$, $p_2 = 0.03$, $p_3 = 0.04$ ve $\alpha = 0.05$ için Bonferroni testlerinin kapanışı. Her kutu, bir $I$ kümesinin en küçük p-değerini $\frac{0.05}{\lvert I \rvert}$ ile karşılaştırır. Kesikli $\{2, 3\}$ kutusunun testi dışında bütün testler reddeder (boyalı).
:::

Daha iyi bir $\phi_I$ testi daha iyi bir kural verir. $\{2, 3\}$ içinde en küçük p-değeri biraz fazla büyüktür, ama *ikisi de* $0.05$'in altındadır. Sıradaki kısmın testi bunu kullanır.

::: check chk:mltp-closed
1. $m = 4$ için, kapanışın $H_1$'i reddetmesi için kaç test reddetmelidir?
2. Hipotezler, gerçek bir $\theta$ için $\theta \le 0$ ve $\theta \ge 1$ olsun. Kesişim için hangi testi alabiliriz? Kapanış ne yapar?
3. @prop:mltp-holm önermesinin ispatının ilk parçasında, p-değerlerinin sıralı olduğunu nerede kullanırız?
:::
