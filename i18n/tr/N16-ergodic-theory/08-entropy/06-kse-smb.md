---
title: "Shannon, McMillan ve Breiman teoremi"
source: content/N16-ergodic-theory/08-entropy/06-kse-smb.md
source_hash: "4ad1343e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$h_\mu(T, \xi)$ entropisi, bütün noktalar üzerinden ortalamaların bir limitidir. Kısım 8.1 tek tek kelimeleri sormuştu: $n$ uzunluğundaki tipik bir kelimenin olasılığı, üsteki küçük bir hata farkıyla, $e^{-hn}$ olmalıdır. Bir Bernoulli kaydırması için bu, büyük sayıların güçlü yasasıdır, çünkü $-\log \mu(\xi_0^{n-1}(x))$, bağımsız $-\log p_{x_j}$ terimlerinin toplamıdır. Genel olarak da bir toplamdır, ama terimleri $n$'ye bağlıdır. Hepsini sınırlayan ortak bir fonksiyona ihtiyacımız var.

::: lemma lem:kse-maximal (Bilginin supremumu)
$H(\xi) < \infty$ olsun, $\mathcal{A}_1 \subseteq \mathcal{A}_2 \subseteq \dots$, $\mathcal{B}$ içinde σ-cebirler ve $\mathcal{A}_\infty$ bunların ürettiği σ-cebir olsun. O zaman
$$ \int \sup_n I(\xi \mid \mathcal{A}_n) \, d\mu \le H(\xi) + 1 , $$ {#eq:kse-chung}
ve hemen her yerde ve $L^1(\mu)$ içinde $I(\xi \mid \mathcal{A}_n) \to I(\xi \mid \mathcal{A}_\infty)$ olur.
:::

::: proof
$A \in \xi$ ve $f_n = -\log \mu(A \mid \mathcal{A}_n)$ olsun. $A$ üzerinde bu, $I(\xi \mid \mathcal{A}_n)$'dir. $t \ge 0$ için $B_n$, $f_n > t$ ve $f_1, \dots, f_{n-1} \le t$ olan küme olsun. O zaman $B_n \in \mathcal{A}_n$ ve
$$ \mu(A \cap B_n) = \int_{B_n} \mu(A \mid \mathcal{A}_n) \, d\mu \le e^{-t} \mu(B_n) . $$
$B_1, B_2, \dots$ kümeleri ayrıktır ve birleşimleri $\{ \sup_n f_n > t \}$'dir. Demek ki $\mu(A \cap \{ \sup_n f_n > t \})$ en çok $e^{-t}$'dir ve en çok $\mu(A)$'dır. $a = \mu(A)$ ile
$$ \int_A \sup_n f_n \, d\mu = \int_0^\infty \mu\big( A \cap \{ \sup_n f_n > t \} \big) \, dt \le \int_0^\infty \min(a, e^{-t}) \, dt = -a \log a + a . $$
$A$ üzerinden toplam @eq:kse-chung eşitsizliğidir.

Lévy teoremi (@thm:mconv-levy-upward) gereğince hemen her yerde $\mu(A \mid \mathcal{A}_n) \to \mu(A \mid \mathcal{A}_\infty)$'dur ve limit, $A$ üzerinde hemen her yerde pozitiftir. Demek ki logaritmalar $A$ üzerinde hemen her yerde yakınsar. Supremum integrallenebilirdir ve baskın yakınsaklık $L^1(\mu)$ içindeki limiti verir.
:::

::: theorem thm:kse-smb (Shannon, McMillan ve Breiman)
$(X, \mathcal{B}, \mu, T)$ ergodik bir sistem ve $\xi$, $H(\xi) < \infty$ olan bir bölüntü olsun. O zaman hemen hemen her $x$ için ve $L^1(\mu)$ içinde şu geçerlidir:
$$ -\frac1n \log \mu\big( \xi_0^{n-1}(x) \big) \to h_\mu(T, \xi) $$ {#eq:kse-smb}
Buna **Shannon-McMillan-Breiman teoremi** (Shannon-McMillan-Breiman theorem) denir.
:::

::: proof
$g_0 = I(\xi)$, $k \ge 1$ için $g_k = I(\xi \mid \xi_1^k)$ ve $g = I(\xi \mid \xi_1^\infty)$ olsun. @lem:kse-maximal gereğince hemen her yerde $g_k \to g$'dir ve $\sup_k g_k$ integrallenebilirdir. $g$'nin integrali, @prop:kse-rate önermesinin 2. maddesi gereğince $h_\mu(T, \xi)$'dir. Bilgi için zincir kuralı şunu verir:
$$ I(\xi_0^{n-1}) = I(\xi \mid \xi_1^{n-1}) + I(\xi_1^{n-1}) = g_{n-1} + I(\xi_0^{n-2}) \circ T , $$
burada son terimi @thm:kse-entropy-rules teoreminin 6. maddesi verir. Bunu yineleyin:
$$ -\log \mu\big( \xi_0^{n-1}(x) \big) = \sum_{j=0}^{n-1} g_{n-1-j}(T^j x) = \sum_{j=0}^{n-1} g(T^j x) + \sum_{j=0}^{n-1} (g_{n-1-j} - g)(T^j x) . $$ {#eq:kse-breiman}
$n$'ye bölünmüş birinci toplam, @thm:bkh-birkhoff gereğince hemen her yerde ve $L^1(\mu)$ içinde $h_\mu(T, \xi)$'ye yakınsar. $n$'ye bölünmüş ikinci toplamın $0$'a yakınsadığını gösteriyoruz.

$G_N = \sup_{k \ge N} \lvert g_k - g \rvert$ olsun. Bu fonksiyonlar integrallenebilirdir ve hemen her yerde azalarak $0$'a yakınsar, dolayısıyla $\int G_N \, d\mu \to 0$'dır. $n > N$ için toplamı $j = n - N$'de böleriz. İlk kısımda $n - 1 - j$ indisi en az $N$'dir, dolayısıyla
$$ \frac1n \sum_{j=0}^{n-1} \lvert g_{n-1-j} - g \rvert \circ T^j \le \frac1n \sum_{j=0}^{n-N-1} G_N \circ T^j + \frac1n \sum_{j=n-N}^{n-1} G_0 \circ T^j . $$ {#eq:kse-breiman-split}
Sağdaki ilk toplam hemen her yerde $\int G_N \, d\mu$'ye yakınsar. İkincisinin $N$ terimi vardır ve her $\frac1n G_0(T^{n-i}x)$ terimi hemen her yerde $0$'a yakınsar (@exr:bkh-next-term). Demek ki sol tarafın üst limiti her $N$ için en çok $\int G_N \, d\mu$'dür ve bu, $0$'a yakınsar. Sağ tarafın integrali en çok $\int G_N \, d\mu + \frac Nn \int G_0 \, d\mu$'dür ve bu, $L^1(\mu)$ içinde yakınsamayı verir.
:::

@fig:kse-smb içindeki resim limiti bir Markov kaydırması için gösteriyor. $T$ ergodik değilse aynı ispat, $\mathcal{I}$ [[invariant-sigma-algebra|değişmez σ-cebir]] olmak üzere $\mathbb{E}[g \mid \mathcal{I}]$ limitini verir. Bu, $x$'e bağlı olabilir.

::: figure fig:kse-smb {fig=n16-kse-smb width=0.85}
@ex:kse-rate örneğindeki Markov kaydırmasının rastgele on dizisi boyunca, $n \ge 32$ için sembol başına bilgi, $-\frac1n \log_2 \mu(\xi_0^{n-1}(x))$. On eğriden biri kalındır. Yatay çizgi entropidir: $0.5575$ bit.
:::

::: corollary cor:kse-typical (Tipik kelimeler)
Sistem ergodik, $H(\xi) < \infty$, $h = h_\mu(T, \xi)$ ve $0 < \varepsilon < 1$ olsun. $\xi_0^{n-1}$'in bir $C$ hücresine, şu koşulu sağlıyorsa tipik deyin:
$$ e^{-n(h + \varepsilon)} \le \mu(C) \le e^{-n(h - \varepsilon)} . $$ {#eq:kse-typical}

1. $n$ büyükse tipik hücrelerin toplam ölçüsü $1 - \varepsilon$'dan büyüktür. Sayıları en az $(1 - \varepsilon) \, e^{n(h - \varepsilon)}$ ve en çok $e^{n(h + \varepsilon)}$'dir.
2. $n$ büyükse, herhangi $e^{n(h - 2\varepsilon)}$ ya da daha az sayıda hücrenin toplam ölçüsü $2\varepsilon$'dan küçüktür.
:::

@exr:kse-typical alıştırması ispatı ister. $N_n$, toplam kütlesi en az $0.99$ olan $n$ uzunluğundaki kelimelerin en küçük sayısı olsun. O zaman $\frac1n \log N_n \to h$ olur ve aynısı $0$ ile $1$ arasındaki her kütle için geçerlidir. Demek ki tipik kelimeleri numaralamak için yaklaşık $nh / \log 2$ bit yeter, daha azı yetmez.

::: check chk:kse-smb
1. $(0.9, 0.1)$ parası için $-\frac1n \log \mu(\xi_0^{n-1}(x))$'i, $x_0 \dots x_{n-1}$ kelimesindeki 1'lerin oranıyla yazın. Limiti hangi yasa verir?
2. $\mu$, $(\frac12, \frac12)$ ve $(0.9, 0.1)$ için Bernoulli ölçülerinin ortalaması olsun. Rastgele bir $x$ için @eq:kse-smb içindeki limit nedir?
:::
