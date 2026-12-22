---
title: Lévy'nin 0-1 yasası
source: content/P3-probability-theory/11-martingale-convergence/06-mconv-zero-one.md
source_hash: "8f185dc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kırmızı ve bir mavi topla başlayan Pólya torbasında $A = \{M_\infty > \frac12\}$ olsun. Bu, uzun vadede kırmızının kazandığı olaydır. İlk $n$ çekilişten sonra torbada $R_n$ kırmızı ve $B_n$ mavi top vardır. Torba $(R_n, B_n)$ durumundan yeniden başlar. Bu yüzden @prop:mconv-polya gereğince limit $\beta_{R_n, B_n}$ beta dağılımına sahiptir. Böylece
$$ \mathbb{P}(A \mid \mathcal{F}_n) = \int_{1/2}^1 \beta_{R_n, B_n}(\theta) \, d\theta . $$
Go fonksiyonu `UrnAbove` bu integrali bir binom kuyruğu olarak hesaplar. Olası bir yol boyunca:

| çekiliş $n$ | $0$ | $1$ | $6$ | $50$ | $548$ |
|---|---|---|---|---|---|
| torba $(R_n, B_n)$ | $(1, 1)$ | $(2, 1)$ | $(5, 3)$ | $(30, 22)$ | $(300, 250)$ |
| $\mathbb{P}(A \mid \mathcal{F}_n)$ | $0.5$ | $0.75$ | $0.77344$ | $0.86878$ | $0.98362$ |

Sonda kırmızı topların oranı $0.545$'tir ve $\frac12$'ye yakındır. Ama $A$'nın koşullu olasılığı $1$'e yakındır. @fig:mconv-zero-one yirmi yolu gösteriyor. Her biri $0$'a ya da $1$'e yakınsar, oysa $\mathbb{P}(A) = \frac12$'dir.

::: figure fig:mconv-zero-one {fig=p3-mconv-zero-one width=1.0 panels=2}
Pólya torbasında kırmızının kazanma koşullu olasılığı, $\mathbb{P}(M_\infty > \frac12 \mid \mathcal{F}_n)$, numpy tohumu $8$ ile. (a) Logaritmik zaman ekseninde $n = 2000$'e kadar yirmi yol. (b) $10\,000$ torba için bu olasılığın $0.01$ ile $0.99$ arasında olduğu torbaların oranı, $n$'ye karşı.
:::

::: proposition prop:mconv-levy-01 (Lévy'nin 0-1 yasası)
$(\mathcal{F}_n)$ bir filtrasyon ve $A \in \mathcal{F}_\infty$ olsun. O zaman hemen hemen kesin olarak ve $L^1$ içinde $\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$ olur.
:::

::: proof
@thm:mconv-levy-upward teoremini $X = 1_A$ için uygulayın. Burada $\mathbb{E}[1_A \mid \mathcal{F}_\infty] = 1_A$'dır.
:::

Buna **Lévy 0-1 yasası** (Lévy's 0-1 law) denir. Bütün geçmişin belirlediği her olay için geçerlidir ve bağımsızlık gerektirmez. Bağımsızlık varsa Kolmogorov 0-1 yasasının (@thm:indep-kolmogorov-01) ikinci bir ispatını verir.

::: proposition prop:mconv-kolmogorov-01 (Martingallerle Kolmogorov 0-1 yasası)
$X_1, X_2, \ldots$ bağımsız olsun ve $A$ bir kuyruk olayı olsun. O zaman $\mathbb{P}(A)$, $0$ ya da $1$'dir.
:::

::: proof
$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$ olsun. O zaman $A \in \sigma(X_{n+1}, X_{n+2}, \ldots)$ olur ve bu σ-cebir, gruplama lemması (@thm:indep-grouping) gereğince $\mathcal{F}_n$'den bağımsızdır. Böylece @prop:cexp-independent gereğince $\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A)$ olur. Ayrıca $A \in \mathcal{F}_\infty$ olduğundan @prop:mconv-levy-01 gereğince $\mathbb{P}(A)$ sabiti hemen hemen kesin olarak $1_A$'ya yakınsar. Demek ki $1_A$ hemen hemen kesin olarak bir sabittir ve $\mathbb{P}(A)$, $0$ ya da $1$'dir.
:::

İki yasa, kestirimlerin izlediği yol hakkında farklı şeyler söyler. Torbada $\mathbb{P}(A \mid \mathcal{F}_n)$ kestirimi çekilişlerle birlikte oynar ve sonunda $0$'a ya da $1$'e oturur. Bağımsız bir dizinin kuyruk olayında ise kestirim hiç oynamaz, bu yüzden en baştan $0$ ya da $1$ olmak zorundadır.

Lévy ayrıca ikinci Borel-Cantelli lemmasını bağımlı olaylara genişletti. $A_n \in \mathcal{F}_n$ ve $p_n = \mathbb{P}(A_n \mid \mathcal{F}_{n-1})$ olsun. O zaman, sıfır ölçülü bir küme farkıyla, sonsuz sayıda $A_n$'nin gerçekleştiği olay $\{\sum_n p_n = \infty\}$ olayına eşittir. Bunu ispatsız veriyoruz. @exr:mconv-levy-borel-cantelli alıştırması bunun bir yarısını ispatlar. Bağımsız olaylar için $p_n = \mathbb{P}(A_n)$ bir sayıdır ve Borel ile Cantelli'nin iki lemması buradan çıkar.

::: check chk:mconv-zero-one
1. Torbada ilk çekiliş mavi geldikten sonra $\mathbb{P}(A \mid \mathcal{F}_1)$ değerini bulun.
2. Bağımsız $X_n$ için $A = \{\sum_n X_n \text{ yakınsar}\}$ olsun. $\mathbb{P}(A \mid \mathcal{F}_n)$ rastgele midir?
3. $X_1$ hilesiz bir madenî para atışı olsun ve her $n$ için $\mathcal{F}_n = \sigma(X_1)$ olsun. Hangi olaylar için $\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$ olur?
:::
