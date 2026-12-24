---
title: Özet
source: content/P1-probability/05-discrete-distributions/summary.md
source_hash: "8c66fe46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bernoulli değişkeni, $p$ olasılığıyla 1 değerini, aksi hâlde 0 değerini alır. $n$ bağımsız denemedeki başarı sayısı $\operatorname{Bin}(n, p)$ dağılımına sahiptir; beklenen değeri $np$, varyansı $np(1-p)$'dir (@def:binomial, @thm:binomial-mean-variance). Binom olasılıkları $\lfloor (n+1)p \rfloor$ değerine kadar artar, sonra azalır (@prop:dl-binomial-mode).
- İlk başarının geldiği $T$ denemesi $\operatorname{Geom}(p)$ dağılımına sahiptir; $\mathbb{P}(T > n) = (1-p)^n$, beklenen değeri $1/p$, varyansı $(1-p)/p^2$'dir (@def:geometric, @prop:dl-geometric-mean-variance). Bu dağılım belleksizdir ve $\{1, 2, \ldots\}$ üzerindeki tek belleksiz dağılımdır (@thm:geometric-memoryless, @exr:dl-memoryless-characterization).
- $r$'inci başarının geldiği deneme $\operatorname{NegBin}(r, p)$ dağılımına sahiptir. Bu deneme, $r$ bağımsız geometrik aralığın toplamıdır ve beklenen değeri $r/p$'dir (@def:negative-binomial, @prop:dl-negative-binomial-sum).
- Geri koymadan yapılan çekilişler $\operatorname{Hyp}(N, K, n)$ dağılımını verir. Beklenen değeri, geri koyarak çekilişteki gibi $p = K/N$ ile $np$'dir. Varyansı ise geri koyarak çekilişteki varyansın $\frac{N-n}{N-1}$ katıdır (@def:hypergeometric, @prop:dl-hypergeometric-mean-variance). Büyük bir torba için bu dağılım binom dağılımına yakındır (@prop:hypergeometric-binomial-limit).
- $\operatorname{Poisson}(\lambda)$ için $\mathbb{P}(X = k) = e^{-\lambda} \lambda^k / k!$ olur ve beklenen değeri ile varyansı ikisi de $\lambda$'dır (@def:poisson, @thm:poisson-mean-variance).
- Seyrek olaylar yasası: $np_n \to \lambda$ ise $\operatorname{Bin}(n, p_n)$ dağılımı $\operatorname{Poisson}(\lambda)$ dağılımına yakınsar (@thm:poisson-limit). Zamanda rastgele anlar, aralıklardaki Poisson sayımlarını ve kuyruğu $e^{-\lambda t}$ olan bekleme sürelerini verir (@prop:dl-slots-limit).
- Bortkiewicz'in at tekmesi verilerine bir Poisson dağılımı uyar: ortalama 0.61 ile varyans 0.608 neredeyse eşittir ve öngörülen sayılar gözlenen sayılara yakındır (@sec:dl-rare-events).
- @sec:dl-table kısmındaki tablo altı dağılımı bir araya getirir ve @fig:dl-law-table bu dağılımların toplamlar, özel durumlar ve limitlerle birbirine nasıl bağlandığını gösterir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Ber}(p)$ | başarı olasılığı $p$ olan Bernoulli dağılımı | @sec:dl-binomial |
| $\operatorname{Bin}(n, p)$ | $n$ bağımsız denemedeki başarı sayısının binom dağılımı | @sec:dl-binomial |
| $\operatorname{Geom}(p)$ | ilk başarının geldiği denemenin geometrik dağılımı | @sec:dl-geometric |
| $\operatorname{NegBin}(r, p)$ | $r$'inci başarının geldiği denemenin negatif binom dağılımı | @sec:dl-geometric |
| $\operatorname{Hyp}(N, K, n)$ | geri koymadan yapılan $n$ çekilişteki kırmızı top sayısının hipergeometrik dağılımı | @sec:dl-hypergeometric |
| $\operatorname{Poisson}(\lambda)$ | ortalaması $\lambda$ olan Poisson dağılımı | @sec:dl-poisson |
