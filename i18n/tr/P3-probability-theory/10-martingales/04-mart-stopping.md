---
title: Durma zamanları
source: content/P3-probability-theory/10-martingales/04-mart-stopping.md
source_hash: "1298f967"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir oyuncu, $n$ anında bildiklerine bakarak $n$ anında durmaya karar vermelidir. “Servet ilk kez $5$ olduğunda durun” böyle bir kuraldır. “En yüksek servette durun” böyle bir kural değildir.

::: definition def:mart-stopping-time (Durma zamanı)
$(\mathcal{F}_n)$ için bir **durma zamanı** (stopping time), her $n \ge 0$ için $\{\tau = n\} \in \mathcal{F}_n$ koşulunu sağlayan $\tau \colon \Omega \to \{0, 1, 2, \ldots\} \cup \{\infty\}$ fonksiyonudur.
:::

Denk bir koşul, her $n$ için $\{\tau \le n\} \in \mathcal{F}_n$ olmasıdır, çünkü $\{\tau \le n\} = \bigcup_{k \le n} \{\tau = k\}$. O zaman $\{\tau \ge n\} = \{\tau \le n - 1\}^c \in \mathcal{F}_{n-1}$ olur: oyuncunun $n$. turda hâlâ oyunda olup olmadığı, $n$. turdan önce bilinir.

Başlıca örnekler vuruş zamanlarıdır. $(X_n)$ uyarlanmış olsun, $B$ bir Borel kümesi olsun ve $\tau_B = \min\{n \ge 0 : X_n \in B\}$ olsun, burada $\min \emptyset = \infty$. O zaman
$$ \{\tau_B = n\} = \{X_0 \notin B\} \cap \cdots \cap \{X_{n-1} \notin B\} \cap \{X_n \in B\} \in \mathcal{F}_n , $$
yani $\tau_B$ bir durma zamanıdır. Sabit bir sayı da öyledir. Bir yürüyüşün en yüksek değerini aldığı $\nu \le 60$ anı ise durma zamanı değildir, çünkü $\{\nu = n\}$ olayı $n$ anından sonraki adımlara bağlıdır.

## Bir durma zamanındaki geçmiş

Bir $A$ olayı, $\{\tau = n\}$ üzerinde $n$ anında biliniyorsa, $\tau$ anında bilinir.

::: definition def:mart-past-at-stopping (Bir durma zamanının σ-cebiri)
Bir $\tau$ durma zamanı için, $\tau$ anındaki **geçmişin σ-cebiri** (σ-algebra of the past) şudur:
$$ \mathcal{F}_\tau = \big\{ A \in \mathcal{F} : A \cap \{\tau = n\} \in \mathcal{F}_n \text{ şu değerlerin her biri için: } n \ge 0 \big\} . $$
Uyarlanmış bir $(X_n)$ için $X_\tau$ değişkeni, $\{\tau < \infty\}$ üzerinde $X_{\tau(\omega)}(\omega)$ değeridir. $\tau \wedge n = \min(\tau, n)$ olmak üzere $X^\tau_n = X_{\tau \wedge n}$ sürecine **durdurulmuş süreç** (stopped process) denir.
:::

::: proposition prop:mart-stopping-rules (Durma zamanları için kurallar)
$\tau$ ve $\sigma$ durma zamanları olsun ve $(X_n)$ uyarlanmış olsun.

1. $\tau \wedge \sigma$ ve $\tau \vee \sigma = \max(\tau, \sigma)$ durma zamanlarıdır.
2. $\mathcal{F}_\tau$ bir σ-cebirdir ve $\tau$, $\mathcal{F}_\tau$-ölçülebilirdir. $\tau = m$ sabit ise $\mathcal{F}_\tau = \mathcal{F}_m$ olur.
3. $\tau \le \sigma$ ise $\mathcal{F}_\tau \subseteq \mathcal{F}_\sigma$ olur.
4. $\tau < \infty$ ise $X_\tau$, $\mathcal{F}_\tau$-ölçülebilirdir.
:::

::: proof
1. $\{\tau \wedge \sigma \le n\} = \{\tau \le n\} \cup \{\sigma \le n\}$ ve $\{\tau \vee \sigma \le n\} = \{\tau \le n\} \cap \{\sigma \le n\}$ kümeleri $\mathcal{F}_n$ içindedir.

2. $\{\tau = n\} \in \mathcal{F}_n$ olduğundan $\Omega \in \mathcal{F}_\tau$ olur. $A \in \mathcal{F}_\tau$ ise $A^c \cap \{\tau = n\} = \{\tau = n\} \setminus (A \cap \{\tau = n\}) \in \mathcal{F}_n$ olur. $\{\tau = n\}$ ile kesişim, sayılabilir birleşimlere dağılır. Her $m$ için $\{\tau = m\} \cap \{\tau = n\}$ kümesi $\emptyset$ ya da $\{\tau = n\}$ olur, yani $\{\tau = m\} \in \mathcal{F}_\tau$ olur. $\tau = m$ ise $A \cap \{\tau = n\}$ kümesi $n = m$ için $A$, diğer durumlarda $\emptyset$ olur.

3. $A \in \mathcal{F}_\tau$ olsun. $\tau \le \sigma$ olduğundan şu eşitlik geçerlidir:
$$ A \cap \{\sigma = n\} = \bigcup_{k \le n} \big(A \cap \{\tau = k\}\big) \cap \{\sigma = n\} , $$
$k \le n$ için her $A \cap \{\tau = k\}$ kümesi $\mathcal{F}_k \subseteq \mathcal{F}_n$ içindedir, bu yüzden birleşim $\mathcal{F}_n$ içindedir.

4. Bir $B$ Borel kümesi için $\{X_\tau \in B\} \cap \{\tau = n\} = \{X_n \in B\} \cap \{\tau = n\} \in \mathcal{F}_n$ olur.
:::

## Durdurulmuş süreçler

Bir süreci durdurmak bir bahis stratejisidir: oyun sürerken her turda $1$ yatırın, sonrasında $0$ yatırın.

::: proposition prop:mart-stopped (Durdurulmuş martingaller)
$\tau$ bir durma zamanı, $(X_n)$ uyarlanmış olsun ve $H_k = \mathbf{1}\{\tau \ge k\}$ olsun. O zaman $H$ öngörülebilirdir ve $X_{\tau \wedge n} = X_0 + (H \cdot X)_n$ olur. Dolayısıyla $(X_n)$ bir martingal ise $(X_{\tau \wedge n})$ de $(\mathcal{F}_n)$ için bir martingaldir ve her $n$ için $\mathbb{E}[X_{\tau \wedge n}] = \mathbb{E}[X_0]$ olur. Aynısı alt martingaller ve üst martingaller için de geçerlidir; eşitsizlikler $\mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$ ve $\le$ biçimindedir.
:::

::: proof
$\{\tau \ge k\} \in \mathcal{F}_{k-1}$ olduğundan $H$ öngörülebilirdir ve $0 \le H_k \le 1$ olur. $\sum_{k=1}^n \mathbf{1}\{\tau \ge k\} (X_k - X_{k-1})$ toplamı teleskopik olarak $X_{\tau \wedge n} - X_0$ değerine eşit olur. Şimdi @thm:mart-transform teoremini uygulayın. $X_0$ sabiti bir martingal ekler.
:::

Adil yürüyüş ve $\tau = \min\{n : S_n = 1\}$ için durdurulmuş $S_{\tau \wedge n}$ yürüyüşü, ortalaması $0$ olan bir martingaldir. Hemen hemen kesin olarak $S_\tau = 1$ değerine yakınsar. Küçük olasılıklı büyük negatif değerler ortalamayı $0$'da tutar. Bir sonraki kısım bunu engelleyen koşulları verir.

::: check chk:mart-stopping
1. $\tau$ bir durma zamanı olsun. $\tau + 1$ bir durma zamanı mıdır? $\tau \ge 1$ ise $\tau - 1$ bir durma zamanı mıdır?
2. Son zaman $\max\{n \le 10 : X_n \in B\}$ bir durma zamanı mıdır?
3. $\tau$ ve $\sigma$ durma zamanları için $\{\tau \le \sigma\} \in \mathcal{F}_\tau$ olduğunu gösterin.
:::
