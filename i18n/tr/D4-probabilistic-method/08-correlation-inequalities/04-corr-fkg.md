---
title: "FKG ve Holley eşitsizlikleri"
source: content/D4-probabilistic-method/08-correlation-inequalities/04-corr-fkg.md
source_hash: "eb55768a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fizikte $[n]$'nin noktaları konumlardır ve komşu konumlar aynı durumda olma eğilimindedir. O zaman noktalar bağımsız değildir ve Harris eşitsizliği uygulanmaz. Bu kısım, böyle ölçüler için pozitif korelasyonu ispatlar.

Köşeleri $1, 2, 3$, ayrıtları $12$ ve $23$ olan yolu alın. Her $S \subseteq [3]$ kümesine $w(S) = 2^{e(S)}$ ağırlığını verin; burada $e(S)$, iki ucu da $S$'de olan ayrıtların sayısıdır. $\mu(S) = w(S)/13$ olsun.

@fig:corr-fkg içindeki ölçü bir çarpım ölçüsü değildir, çünkü $w(\{1\}) \, w(\{2\}) = 1 < 2 = w(\{1, 2\}) \, w(\emptyset)$'dir, oysa bir çarpım ölçüsü @eq:corr-lsm eşitsizliğinde eşitlik verir. Ama log-süpermodülerdir. İki ucu da $S$'de ya da iki ucu da $T$'de olan bir ayrıtın iki ucu da $S \cup T$'dedir; iki ucu hem $S$'de hem $T$'de olan bir ayrıtın iki ucu da $S \cap T$'dedir. Demek ki $e(S \cup T) + e(S \cap T) \ge e(S) + e(T)$ ve $w$ için @eq:corr-lsm sağlanır. $1 \in S$ ve $3 \in S$ olayları artandır, her biri için $\mu = 8/13$'tür ve pozitif korelasyonludurlar: $5/13 = 65/169 \ge 64/169$.

::: figure fig:corr-fkg {fig=d4-corr-fkg width=1}
(a) $1, 2, 3$ yolu. (b) $\mathcal{P}([3])$ küpü üzerinde $w(S) = 2^{e(S)}$ ağırlıkları: $123$ için $4$, $12$ ve $23$ için $2$, öteki beş küme için $1$; toplam $13$'tür. Hem $1$'i hem $3$'ü içeren $13$ ve $123$ kümeleri vurgu rengindedir ve $\mu(\text{ikisi de}) = 5/13 \ge (8/13)^2$'dir.
:::

## FKG eşitsizliği

Aşağıdaki teoreme, Fortuin, Kasteleyn ve Ginibre'nin adlarından, **FKG eşitsizliği** (FKG inequality) denir.

::: theorem thm:corr-fkg (FKG eşitsizliği)
$n \ge 0$, $\mu$, $\mathcal{P}([n])$ üzerinde log-süpermodüler bir olasılık ölçüsü ve $\mathbb{E}$, $\mu$ altındaki beklenen değer olsun. $f, g \colon \mathcal{P}([n]) \to \mathbb{R}$'nin ikisi de artan ya da ikisi de azalan olsun. O zaman $\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$.
:::

::: proof
Azalan $f$ ve $g$ için artan durumu $-f$ ve $-g$'ye uygulayın. Bu yüzden $f$ ve $g$ artan olsun.

Önce $f \ge 0$ ve $g \ge 0$ olsun. $\alpha = \mu f$, $\beta = \mu g$, $\gamma = \mu f g$ ve $\delta = \mu$ koyun. Bütün $S, T$ için, @eq:corr-lsm gereğince $\mu(S) \, \mu(T) \le \mu(S \cup T) \, \mu(S \cap T)$, $f$ ve $g$ artan olduğundan da $0 \le f(S) \le f(S \cup T)$ ve $0 \le g(T) \le g(S \cup T)$ olur. $0$'dan küçük olmayan sayılar arasındaki bu eşitsizliklerin çarpımı şudur:
$$ \alpha(S) \, \beta(T) = \mu(S) \mu(T) f(S) g(T) \le \mu(S \cup T) \mu(S \cap T) f(S \cup T) g(S \cup T) = \gamma(S \cup T) \, \delta(S \cap T) . $$
Demek ki @eq:corr-four-hyp sağlanır. @thm:corr-four-functions teoreminde $\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$ alın. O zaman $\mathcal{A} \vee \mathcal{B} = \mathcal{A} \wedge \mathcal{B} = \mathcal{P}([n])$ olur ve @eq:corr-four, $\mathbb{E}[f] \, \mathbb{E}[g] \le \mathbb{E}[fg] \cdot 1$ biçimini alır.

Genel durumda $f + a \ge 0$ ve $g + b \ge 0$ olan $a, b$ sabitleri alın; $\mathcal{P}([n])$ sonlu olduğundan bunlar vardır. $f + a$ ve $g + b$ fonksiyonları artandır ve $\mu$'nün toplam kütlesi $1$ olduğundan
$$ \mathbb{E}[(f + a)(g + b)] - \mathbb{E}[f + a] \, \mathbb{E}[g + b] = \mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] , $$
olur. Yukarıdaki durum sonucu verir.
:::

::: lean thm:corr-fkg
:::

Bir çarpım ölçüsü log-süpermodülerdir (@sec:corr-four-functions), dolayısıyla @thm:corr-fkg, @thm:corr-harris teoremini içerir. @prop:corr-decreasing önermesindeki gibi, log-süpermodüler bir ölçü altında artan bir fonksiyon ile azalan bir fonksiyon negatif korelasyonludur.

@fig:corr-fkg içindeki ölçü, etkileşimi pozitif olan küçük bir *Ising modelidir*. Genel olarak $h_1, \dots, h_n$ gerçek sayılar ve $i < j$ için $J_{ij} \ge 0$ olsun ve $\mu(S)$, $\exp\big(\sum_{i \in S} h_i + \sum_{i < j, \ i, j \in S} J_{ij}\big)$ ile orantılı olsun. $e(S)$ için yukarıdaki argüman, her $J_{ij}$ en az $0$ olduğundan $\mu$'nün log-süpermodüler olduğunu gösterir. Paketin testi $n \le 6$ ile böyle $1000$ ölçü çeker, @eq:corr-lsm eşitsizliğini ve rastgele yukarı kümeler için farkı kontrol eder.

## Holley eşitsizliği

FKG eşitsizliği iki fonksiyonu bir ölçü altında karşılaştırır. Holley eşitsizliği bir fonksiyonu iki ölçü altında karşılaştırır.

::: theorem thm:corr-holley (Holley eşitsizliği)
$n \ge 0$ olsun ve $\mu_1, \mu_2$, $\mathcal{P}([n])$ üzerinde şunu sağlayan olasılık ölçüleri olsun:
$$ \mu_1(S) \, \mu_2(T) \le \mu_1(S \cap T) \, \mu_2(S \cup T) \qquad \text{şu kümelerin hepsi için: } S, T \subseteq [n] . $$ {#eq:corr-holley}
O zaman her $\mathcal{U}$ yukarı kümesi için $\mu_1(\mathcal{U}) \le \mu_2(\mathcal{U})$ ve her artan $f$ için $\sum_S \mu_1(S) f(S) \le \sum_S \mu_2(S) f(S)$ olur.
:::

::: proof
$\mathcal{U}$ bir yukarı küme olsun. $\mathcal{U}$ boşsa iki taraf da $0$'dır, bu yüzden $\mathcal{U}$ boş olmasın; o zaman $[n] \in \mathcal{U}$'dur. @thm:corr-four-functions teoremini $\alpha = \delta = \mu_1$, $\beta = \gamma = \mu_2$, $\mathcal{A} = \mathcal{U}$ ve $\mathcal{B} = \mathcal{P}([n])$ ile uygulayın. @eq:corr-four-hyp varsayımı @eq:corr-holley koşuludur. $S \in \mathcal{U}$ olan $S \cup T$ birleşimleri $\mathcal{U}$'dadır ve $S = S \cup \emptyset$'dir, dolayısıyla $\mathcal{A} \vee \mathcal{B} = \mathcal{U}$. Her $T$ kümesi $[n] \cap T$'dir, dolayısıyla $\mathcal{A} \wedge \mathcal{B} = \mathcal{P}([n])$. O zaman @eq:corr-four, $\mu_1(\mathcal{U}) \cdot 1 \le \mu_2(\mathcal{U}) \cdot 1$ biçimini alır.

$f$ artan olsun ve değerleri $t_0 < t_1 < \dots < t_r$ olsun. O zaman
$$ f = t_0 + \sum_{k=1}^{r} (t_k - t_{k-1}) \, \mathbf{1}_{\mathcal{U}_k} , \qquad \mathcal{U}_k = \{ S : f(S) \ge t_k \} , $$
ve $f$ artan olduğundan her $\mathcal{U}_k$ bir yukarı kümedir. $t_k - t_{k-1}$ katsayıları pozitiftir, dolayısıyla birinci iddia ikincisini verir.
:::

::: lean thm:corr-holley
:::

Holley eşitsizliği @prop:gnp-monotone-coupling önermesinin ikinci bir ispatını verir: $p \le q$ için $\mu_p$ ve $\mu_q$ ölçüleri @eq:corr-holley koşulunu sağlar (@exr:corr-holley-monotone). FKG eşitsizliğini de yeniden verir (@exr:corr-holley-to-fkg).

::: pitfall pit:corr-holley-order (İki ölçünün sırası)
@eq:corr-holley koşulu simetrik değildir: yukarı kümelerde kazanan $\mu_2$ birleşimde durur. $\mathcal{P}([1])$ üzerinde, $(\emptyset, \{1\})$'deki değerler olarak $\mu = (1, 0)$ ve $\nu = (1/2, 1/2)$ olsun. $\mu_1 = \mu$, $\mu_2 = \nu$ çifti koşulu sağlar; $\mu_1 = \nu$, $\mu_2 = \mu$ çifti ise onu $S = \{1\}$, $T = \emptyset$'de bozar.
:::

## Dağılmalı kafesler {#sec:corr-link-d2 link=D2}

D2 [[lattice-order|kafesi]] tanımlar: her eleman çiftinin bir en küçük üst sınırının, yani birleşiminin (join), ve bir en büyük alt sınırının, yani kesişiminin (meet), bulunduğu bir kısmi sıralama. Kesişim, $\mathcal{P}([n])$'de $\cap$'in $\cup$ üzerine dağılması gibi, birleşim üzerine dağıldığında kafes *dağılmalıdır*. Birkhoff'un bir teoremi gereğince her sonlu dağılmalı kafes, birleşimler ve kesişimler altında kapalı bir küme ailesine izomorftur. Demek ki @exr:corr-four-sublattice gereğince dört fonksiyon teoremi ve FKG eşitsizliği, $\cup$ yerine kafesin birleşimi ve $\cap$ yerine kafesin kesişimi alınarak, her sonlu dağılmalı kafes üzerinde geçerlidir [@alon2016].

::: check chk:corr-fkg
1. $\emptyset$, $\{1\}$, $\{2\}$, $[2]$ dört kümesi üzerindeki düzgün ölçü log-süpermodüler midir? $\{1\}$ ve $\{2\}$ üzerindeki düzgün ölçü log-süpermodüler midir?
2. @thm:corr-fkg teoreminin ispatında, eşitsizliklerin çarpımı alınmadan önce $f$ ve $g$ neden en az $0$ olmalıdır?
3. $\mu$, @fig:corr-fkg içindeki ölçü olsun. $2 \in S$ ve $1 \notin S$ olayları pozitif mi, negatif mi korelasyonludur?
:::
