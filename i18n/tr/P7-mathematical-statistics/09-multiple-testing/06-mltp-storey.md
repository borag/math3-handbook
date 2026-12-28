---
title: Doğru hipotezlerin payı
source: content/P7-mathematical-statistics/09-multiple-testing/06-mltp-storey.md
source_hash: "1636830a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:mltp-bh gereğince Benjamini ve Hochberg kuralının oranı $q$ değil, $\frac{q m_0}{m}$'dir. Hipotezlerin yarısı yanlışsa düzeyin yarısı kullanılmadan kalır. John Storey, $\frac{m_0}{m}$'yi büyük p-değerlerinden kestirmeyi önerdi [@storey2002].

## Büyük p-değerlerinden bir kestirim

Bir $0 < \lambda < 1$ sayısını sabitleyin. $\lambda$'nın üstündeki p-değerlerinin çoğu doğru hipotezlere aittir ve düzgün dağılımlı bir p-değeri $1 - \lambda$ olasılıkla oradadır. Bu yüzden $\frac{m_0}{m}$'yi şöyle kestiririz:
$$ \hat\pi = \frac{1 + \#\{i : p_i > \lambda\}}{m (1 - \lambda)} . $$ {#eq:mltp-share}
Eklenen $1$, kestirimi $0$'dan uzak tutar.

$q$ yerine $\frac{q}{\hat\pi}$ düzeyiyle uygulanan @alg:mltp-bh yöntemine **Storey yöntemi** (Storey's procedure) denir. $\hat\pi \le q$ ise her şeyi reddeder.

On beş p-değeri ve $\lambda = \frac12$ için dört değer $\frac12$'nin üstündedir. Demek ki $\hat\pi = \frac{5}{7.5} = 0.667$'dir ve düzey $0.05$'ten $0.075$'e yükselir. Kural $p_{(k)}$'yi $\frac{0.075 k}{15} = 0.005 k$ ile karşılaştırır. $p_{(9)} = 0.0459 > 0.045$ ve $p_{(8)} = 0.0344 \le 0.04$ olduğundan sekiz sonuç bırakır.

## Oran yine denetlenir

Düzey artık $p_i$'nin kendisine bağlıdır. $p_i > \lambda$ değeri $0$'a inerse $\hat\pi$ de iner ve $R$, $H_i$ daha önce reddedilmiş olsa bile değişebilir. Demek ki @eq:mltp-leave-one iddiası burada yanlıştır ve yeni bir akıl yürütme gerekir.

::: theorem thm:mltp-storey (Kestirilmiş bir payla denetim) {lean="none: not in Mathlib"}
$0 < q \le 1$ ve $0 < \lambda < 1$ olsun. $m_0$ doğru p-değeri geçerli ve birbirinden bağımsız, bir vektör olarak da ötekilerden bağımsız olsun. O zaman Storey yönteminin yanlış keşif oranı en çok $q \, (1 - \lambda^{m_0})$'dir.
:::

::: proof
$m_0 = 0$ için oran $0$'dır. $i \in I_0$ olsun ve bütün öteki p-değerlerini sabitleyin. $R(x)$ ve $\hat\pi(x)$, $p_i = x$ için ret sayısı ve kestirim olsun. $x$ büyürse $\hat\pi(x)$ azalmaz ve $R(x)$ artmaz. Demek ki
$$ c(x) = \frac{q \, R(x)}{m \, \hat\pi(x)} $$
kesim noktası artmayandır. $H_i$ hipotezi ancak ve ancak $R(x) \ge 1$ ve $x \le c(x)$ ise reddedilir. Bu durumda şu sağlanır:
$$ \frac{1}{R(x)} = \frac{q}{m \, \hat\pi(x) \, c(x)} \le \frac{q}{m \, \hat\pi(0)} \cdot \frac{1}{c(x)} . $$ {#eq:mltp-storey-step}

*Tek bir p-değeri.* $S$, $c(x) > 0$ ve $x \le c(x)$ olan bütün $x \in [0, 1]$'lerin kümesi, $x^*$ da onun en küçük üst sınırı olsun. $S$ boşsa ya da $x^* = 0$ ise $H_i$ hipotezi $0$ olasılıkla reddedilir, çünkü $P(p_i = 0) = 0$'dır. $x^* > 0$ ve $x \in S$ olsun. Her $z \in S$ için $z \le c(x)$'tir: $z \le x$ ise $z \le x \le c(x)$, $z > x$ ise $z \le c(z) \le c(x)$ olur. Demek ki $c(x) \ge x^*$'dır. Buradan şu çıkar:
$$ E \Big[ \frac{1}{c(p_i)} \, \mathbf{1} \{p_i \in S\} \Big] \le \frac{P(p_i \le x^*)}{x^*} \le 1 . $$
Demek ki @eq:mltp-storey-step gereğince, ötekiler verildiğinde, $H_i$'nin orandaki payı en çok $\frac{q}{m \, \hat\pi(0)}$'dır.

*Ötekiler üzerinden ortalama.* $B'$, $p_i$ dışında, $\lambda$'nın üstündeki doğru p-değerlerinin sayısı olsun. O zaman $m \hat\pi(0) \ge \frac{1 + B'}{1 - \lambda}$'dır. $B'$ değişkeni, her birinin olasılığı en az $1 - \lambda$ olan $m_0 - 1$ bağımsız olayı sayar. Demek ki uygun bir uzayda $B' \ge B$'dir; burada $B$, $m_0 - 1$ denemeli ve $1 - \lambda$ olasılıklı bir binom değişkenidir. $n = m_0 - 1$ ve $\frac{1}{b + 1} \binom{n}{b} = \frac{1}{n + 1} \binom{n + 1}{b + 1}$ ile şunu elde ederiz:
$$ \begin{aligned} E \, \frac{1}{1 + B} &= \sum_{b = 0}^{n} \frac{1}{b + 1} \binom{n}{b} (1 - \lambda)^b \lambda^{n - b} \\ &= \frac{1}{m_0 (1 - \lambda)} \sum_{b = 0}^{n} \binom{m_0}{b + 1} (1 - \lambda)^{b + 1} \lambda^{m_0 - (b + 1)} = \frac{1 - \lambda^{m_0}}{m_0 (1 - \lambda)} . \end{aligned} $$
Demek ki $H_i$'nin payı en çok $q \, (1 - \lambda) \cdot \frac{1 - \lambda^{m_0}}{m_0 (1 - \lambda)}$'dır ve bunlardan $m_0$ tane vardır.
:::

Storey, Taylor ve Siegmund denetimi, yalnızca $\lambda$'ya kadar olan p-değerlerini reddeden bir biçim için ispatladı [@storey2004]. Benjamini, Krieger ve Yekutieli bunu 2006'da bu kesim noktası olmadan ispatladı; tarihçesi [@blanchardroquain2009] içindedir.

::: pitfall pit:mltp-storey (Bağımsızlık burada daha önemlidir)
Ortak bir faktörle birçok doğru p-değeri birlikte küçük olabilir. O zaman $\hat\pi$ fazla küçüktür ve düzey tam da yükselmemesi gerektiği zaman yükselir. Kısım 9.10'daki simülasyonda, $0.5$ korelasyonu ve $q = 0.05$ ile Storey yönteminin oranı $0.121$'dir. Demek ki onun için @thm:mltp-prds gibi bir teorem yoktur.
:::

::: check chk:mltp-storey
1. $m$ p-değerinin hepsi $\lambda$'nın üstündedir. Storey yöntemi hangi düzeyi kullanır?
2. @thm:mltp-storey teoreminin sınırını $m_0 = 1$, $\lambda = \frac12$ ve $q = 0.05$ için hesaplayın.
3. $0$'a yakın bir $\lambda$'nın ve $1$'e yakın bir $\lambda$'nın sakıncası nedir?
:::
