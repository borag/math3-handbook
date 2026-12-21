---
title: Uzaktan görülen rastgele yürüyüşler
source: content/P3-probability-theory/13-brownian-motion/01-brown-scaling-walks.md
source_hash: "b0214273"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\xi_1, \xi_2, \ldots$ bağımsız olsun ve $\mathbb{P}(\xi_k = 1) = \mathbb{P}(\xi_k = -1) = \frac12$ olsun. $S_0 = 0$ ve $S_k = \xi_1 + \cdots + \xi_k$ alalım. $n \ge 1$ için ölçeklenmiş yürüyüş şudur:
$$ W_n(t) = \frac{S_{\lfloor nt \rfloor}}{\sqrt{n}} \qquad (t \ge 0) . $$ {#eq:brown-rescaled}
Zaman $n$ kat daha hızlı akar ve uzay $\sqrt{n}$ kadar küçülür. $\operatorname{Var} W_n(1) = 1$ varyansını yalnızca $\sqrt{n}$ çarpanı sabit tutar. $a > \frac12$ için $n^{-a}$ çarpanı $W_n(1)$'i $0$'a götürür, $a < \frac12$ için ise varyansı sınırsız büyütür.

Go dilindeki `RescaledWalk` fonksiyonu, $n = 100$ ile $1$ tohumuyla $100\,000$ yürüyüş çalıştırır. $W_n(0.3)$ ve $W_n(0.7)$'nin örneklem varyansları $0.3004$ ve $0.6998$'dir, örneklem kovaryansları ise $0.3016$'dır. Kesin olarak, $j \le k$ için
$$ \operatorname{Cov}(S_j, S_k) = \operatorname{Var}(S_j) + \operatorname{Cov}(S_j, S_k - S_j) = j , $$
çünkü $S_k - S_j$, $S_j$'den bağımsızdır. Yani $\operatorname{Cov}(S_j, S_k) = \min(j, k)$ olur ve $ns$ ile $nt$ tam sayı olduğunda $\operatorname{Cov}\big(W_n(s), W_n(t)\big) = \min(s, t)$ olur. Genel durumda bu değer $\min(\lfloor ns \rfloor, \lfloor nt \rfloor)/n$'dir ve $\min(s, t)$'den $1/n$'den az farklıdır.

## Sonlu boyutlu dağılımların limitleri

Tek bir $t$ zamanı için merkezî limit teoremi $W_n(t) \Rightarrow N(0, t)$ sonucunu verir: $S_{\lfloor nt \rfloor} / \sqrt{\lfloor nt \rfloor}$ ifadesi $N(0, 1)$'e yakınsar ve $\sqrt{\lfloor nt \rfloor / n} \to \sqrt{t}$ olur. Birden çok zaman için Bölüm 6'daki Cramér-Wold yöntemini kullanırız.

::: proposition prop:brown-walk-fdd (Yürüyüşün sonlu boyutlu limitleri)
$0 \le t_1 < t_2 < \cdots < t_m$ olsun. O zaman
$$ \big(W_n(t_1), \ldots, W_n(t_m)\big) \Rightarrow N(0, \Sigma) , \qquad \Sigma_{ij} = \min(t_i, t_j) . $$
:::

::: proof
$t_0 = 0$ olsun ve $D_n = (D_{n,1}, \ldots, D_{n,m})$ için $D_{n,i} = W_n(t_i) - W_n(t_{i-1})$ alalım. $D_{n,i}$ artımı, $m_i = \lfloor nt_i \rfloor - \lfloor nt_{i-1} \rfloor$ adımın toplamının $\sqrt{n}$'ye bölünmesidir ve $m$ adım bloğu ayrıktır. Bu yüzden $D_{n,i}$'ler bağımsızdır ve $u \in \mathbb{R}^m$ için
$$ \mathbb{E}\big[e^{i \langle u, D_n \rangle}\big] = \prod_{i=1}^{m} \cos\Big(\frac{u_i}{\sqrt{n}}\Big)^{m_i} . $$
$n \to \infty$ iken $m_i / n \to t_i - t_{i-1}$ olur ve $\log \cos x = -\frac{x^2}{2} + O(x^4)$ geçerlidir. Böylece $m_i \log \cos(u_i / \sqrt{n}) \to -\frac12 u_i^2 (t_i - t_{i-1})$ olur ve çarpım $\exp\big(-\frac12 \sum_i u_i^2 (t_i - t_{i-1})\big)$ değerine yakınsar. Bu, koordinatları bağımsız ve $D_i \sim N(0, t_i - t_{i-1})$ olan bir $D$ vektörünün karakteristik fonksiyonudur. Cramér-Wold yönteminin 3. maddesi (@thm:chf-cramer-wold) gereğince $D_n \Rightarrow D$ olur.

$\big(W_n(t_i)\big)_i$ vektörü $A D_n$'dir; burada $A$, birlerden oluşan alt üçgen matristir. $x \mapsto Ax$ dönüşümü süreklidir, bu yüzden sürekli dönüşüm teoremi (@thm:wconv-mapping) gereğince $A D_n \Rightarrow AD$ olur. @prop:lind-gaussian-linear önermesinin 2. maddesi gereğince $AD \sim N(0, A \Lambda A^{\mathsf T})$ olur; burada $\Lambda = \operatorname{diag}(t_i - t_{i-1})$ ve
$$ (A \Lambda A^{\mathsf T})_{ij} = \sum_{k \le \min(i, j)} (t_k - t_{k-1}) = \min(t_i, t_j) . $$
:::

İspat, adımların yalnızca $0$ olan beklenen değerini ve $1$ olan varyansını $\log \cos x \approx -x^2/2$ yoluyla kullanır. Bu hesabın yerine Bölüm 6'daki merkezî limit teoremi kullanılırsa, beklenen değeri $0$ ve varyansı $1$ olan her adım dağılımı için aynı limit geçerli olur. Limit, adımların dağılımını unutur. Bu evrensellik, limit nesnesinin önemli olmasının nedenlerinden biridir.

## Bachelier ve Einstein

Limitin iki bağımsız keşfi vardır. 1900'de Bachelier, Paris borsasındaki bir tahvilin fiyatını adil bir oyunun limiti olarak modelledi. Artımları için varyansı $t$ ile orantılı normal dağılımı ve fiyatın $t$ zamanına kadar $a$ değerine ulaşma olasılığı için $2\,\mathbb{P}(X_t \ge a)$ formülünü buldu [@bachelier1900]. 1905'te Einstein, Brown'ın 1827'de gördüğü polen tanelerinin sudaki hareketini moleküllerin çarpmalarıyla açıkladı. Bir tanenin yoğunluğu için ısı denklemini türetti; buna göre tanenin $t$ zamanındaki yer değiştirmesi, varyansı $2Dt$ olan normal dağılıma sahiptir [@einstein1905]. Perrin 1908'de $D$'yi ve ondan Avogadro sayısını ölçtü. İki bilim insanı da sonlu sayıda zamandaki dağılımlarla çalıştı. Rastgele sürekli bir yolun modeli ancak 1923'te Wiener ile geldi.

@prop:brown-walk-fdd önermesi, sonlu sayıda zamandaki dağılımları belirler. Yolun bütünü hakkında hiçbir şey söylemez. Açılıştaki tablo, bütün zamanlara aynı anda bağlı olan $\max_{t \le 1} W_n(t)$ değerini sormuştu. @sec:brown-paths ve @sec:brown-martingales kısımları maksimuma geri döner.

::: check chk:brown-scaling-walks
1. $n = 100$ ve $n = 10$ için $\operatorname{Cov}\big(W_n(0.25), W_n(0.75)\big)$ değerini bulun.
2. $\big(W_n(\frac12), W_n(1) - W_n(\frac12)\big)$ neden bağımsız iki $N(0, \frac12)$ değişkeninden oluşan bir çifte yakınsar?
3. $\xi_k$ adımları $N(0, 1)$ dağılımına sahip olsun. O zaman her $n$ için $\big(W_n(t_1), \ldots, W_n(t_m)\big)$ dağılımı kesin olarak Gauss dağılımı mıdır? Kovaryansı kesin olarak $\min(t_i, t_j)$ midir?
:::
