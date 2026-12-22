---
title: Geriye doğru martingaller ve güçlü yasa
source: content/P3-probability-theory/11-martingale-convergence/07-mconv-backward.md
source_hash: "a86a6a3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı üç kez atın. Tura için $X_k = 1$ olsun ve yalnızca $S_3 = 2$ olduğunu öğrendiğinizi varsayın. $110$, $101$ ve $011$ dizilerinin her birinin olasılığı $\frac18$'dir ve bunlardan ikisinde $X_1 = 1$ olur. Böylece $\mathbb{E}[X_1 \mid S_3 = 2] = \frac23 = S_3 / 3$ bulunur. Aynı simetri her $n$ için $\mathbb{E}[X_1 \mid S_n] = S_n / n$ eşitliğini verir. $n$ büyüdükçe $S_n$ koşulu $X_1$ hakkında daha çok şey unutur ve $S_n / n$ kestiriminin ortalamaya yakınsaması beklenir. Burada σ-cebirler küçülür ve martingal zamanda geriye doğru koşar. @fig:mconv-backward bunu dört madenî para için ve uzun çalıştırmalar için çiziyor.

::: figure fig:mconv-backward {fig=p3-mconv-backward width=1.0 panels=2}
Hilesiz madenî paraların geriye doğru filtrasyonu $\mathcal{G}_n = \sigma(S_n, X_{n+1}, X_{n+2}, \ldots)$. (a) Dört madenî paranın $16$ sonucu. $n$ sütununda, iki sonucun $S_n$ değeri ve sonraki atışları aynıysa bu iki sonuç aynı hücreyi paylaşır ve her hücre $\mathbb{E}[X_1 \mid \mathcal{G}_n] = S_n / n$ değerini gösterir. Hücreler $n$ ile birlikte büyür. (b) numpy tohumu $12$'den alınan beş çalıştırma için $n \le 10^4$ aralığında $S_n / n$; ortalama $\frac12$ kesikli çizgiyle gösterilmiştir.
:::

::: definition def:mconv-backward (Geriye doğru martingal)
$\mathcal{G}_0 \supseteq \mathcal{G}_1 \supseteq \mathcal{G}_2 \supseteq \cdots$ σ-cebirler olsun ve $\mathcal{G}_\infty = \bigcap_n \mathcal{G}_n$ olsun. İntegrallenebilir değişkenlerin bir $(X_n)_{n \ge 0}$ dizisinde her $X_n$, $\mathcal{G}_n$-ölçülebilir ise ve dizi şu koşulu sağlıyorsa bu diziye **geriye doğru martingal** (backward martingale) denir:
$$ \mathbb{E}[X_n \mid \mathcal{G}_{n+1}] = X_{n+1} \qquad \text{şu değerlerin her biri için: } n \ge 0 . $$
:::

Kule özelliği gereğince her $n$ için $X_n = \mathbb{E}[X_0 \mid \mathcal{G}_n]$ olur. Yani geriye doğru bir martingal $X_0$ ile kapatılmıştır ve @prop:mconv-cexp-ui gereğince düzgün integrallenebilirdir. Her $N$ için $X_N, X_{N-1}, \ldots, X_0$ sonlu dizisi, $\mathcal{G}_N \subseteq \cdots \subseteq \mathcal{G}_0$ için bir martingaldir.

::: theorem thm:mconv-backward (Geriye doğru martingal yakınsaklığı)
$(X_n)$ geriye doğru bir martingal olsun. O zaman hemen hemen kesin olarak ve $L^1$ içinde $X_n \to \mathbb{E}[X_0 \mid \mathcal{G}_\infty]$ olur.
:::

::: proof
$a < b$ rasyonel sayılarını sabitleyin. $V_N$, $X_N, X_{N-1}, \ldots, X_0$ martingalinin $[a, b]$ aralığındaki yukarı geçişlerinin sayısı olsun. @thm:mconv-upcrossing gereğince $(b - a) \, \mathbb{E}[V_N] \le \mathbb{E}[(X_0 - a)^+]$ olur. $N$ büyüdükçe $V_N$, $(X_n)$ dizisinin büyük $n$'den $0$'a doğru okunduğunda $a$'nın altından $b$'nin üstüne çıkma sayısı olan $V_\infty$'a artarak yaklaşır. Monoton yakınsaklık gereğince $\mathbb{E}[V_\infty] < \infty$ olur, dolayısıyla hemen hemen kesin olarak $V_\infty < \infty$ olur. $\{\liminf_n X_n < a < b < \limsup_n X_n\}$ olayında $V_\infty = \infty$ olur. @thm:mconv-doob ispatındaki gibi, $X_n$ hemen hemen kesin olarak $[-\infty, \infty]$ içinde bir $X_\infty$'a yakınsar.

Fatou lemması gereğince $\mathbb{E}\lvert X_\infty \rvert \le \liminf_n \mathbb{E}\lvert X_n \rvert \le \mathbb{E}\lvert X_0 \rvert$ olur, dolayısıyla $X_\infty$ hemen hemen kesin olarak sonludur. $(X_n)$ ailesi düzgün integrallenebilirdir, bu yüzden @thm:pexp-vitali gereğince $L^1$ içinde $X_n \to X_\infty$ olur. Her $m$ için $X_\infty$, $n \ge m$ olan $X_n$'lerin limitidir ve bunlar $\mathcal{G}_m$-ölçülebilirdir, dolayısıyla $X_\infty$ $\mathcal{G}_\infty$-ölçülebilirdir. $A \in \mathcal{G}_\infty \subseteq \mathcal{G}_n$ için $\mathbb{E}[X_n ; A] = \mathbb{E}[X_0 ; A]$ olur ve $L^1$ içindeki yakınsama $\mathbb{E}[X_\infty ; A] = \mathbb{E}[X_0 ; A]$ eşitliğini verir. Böylece $X_\infty = \mathbb{E}[X_0 \mid \mathcal{G}_\infty]$ bulunur.
:::

@thm:mconv-doob teoreminin aksine bu teorem hiçbir koşul istemez: kapatan değişken $X_0$ baştan verilmiştir.

## Güçlü yasanın üçüncü bir ispatı

Bölüm 4, güçlü yasayı kesme yöntemiyle ispatladı (@thm:slaw-kolmogorov) ve N6 Fubini teoremiyle ispatladı (N6, @thm:fub-strong-law). Geriye doğru martingal üçüncü bir ispat verir ve bu ispat $L^1$ içinde yakınsamayı da verir.

::: proposition prop:mconv-slln (Geriye doğru martingallerle güçlü yasa)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı, integrallenebilir değişkenler olsun, ortalamaları $\mu$ olsun ve $S_n = X_1 + \cdots + X_n$ olsun. O zaman hemen hemen kesin olarak ve $L^1$ içinde $S_n / n \to \mu$ olur.
:::

::: proof
$\mathcal{G}_n = \sigma(S_n, X_{n+1}, X_{n+2}, \ldots)$ olsun. $S_{n+1} = S_n + X_{n+1}$ olduğundan bu σ-cebirler küçülür. $\sigma(X_{n+1}, X_{n+2}, \ldots)$ σ-cebiri, gruplama lemması (@thm:indep-grouping) gereğince $\sigma(X_1, S_n)$ ile bağımsızdır. Bu yüzden @prop:cexp-independent önermesinin 2. maddesi $\mathbb{E}[X_1 \mid \mathcal{G}_n] = \mathbb{E}[X_1 \mid S_n]$ eşitliğini verir.

$k \le n$ için $(X_k, S_n)$ ve $(X_1, S_n)$ ikilileri aynı dağılıma sahiptir, çünkü $X_1$ ile $X_k$'nin yer değiştirmesi dizinin ve toplamın dağılımını değiştirmez. Dolayısıyla bütün $k \le n$ değerleri için aynı $g$ fonksiyonuyla $\mathbb{E}[X_k \mid S_n] = g(S_n)$ olur. Bunların $k \le n$ üzerinden toplamı $\mathbb{E}[S_n \mid S_n] = S_n$ eder, bu yüzden $\mathbb{E}[X_1 \mid \mathcal{G}_n] = S_n / n$ bulunur.

@thm:mconv-backward gereğince hemen hemen kesin olarak ve $L^1$ içinde $S_n / n \to L$ olur. Her $k$ için $L = \lim_n (X_{k+1} + \cdots + X_n)/n$ olur, dolayısıyla $L$ dizinin bir kuyruk değişkenidir. @prop:indep-tail-constant gereğince $L$ bir $c$ sabitidir ve $L^1$ içindeki yakınsama nedeniyle $c = \mathbb{E}[L] = \lim_n \mathbb{E}[S_n / n] = \mu$ olur.
:::

$\mathcal{G}_\infty$'un her olayı değiştirilebilirdir (@def:indep-exchangeable), çünkü $X_1, \ldots, X_n$'nin bir permütasyonu $S_n$'yi ve sonraki değişkenleri değiştirmez. Böylece Hewitt-Savage yasası (@thm:indep-hewitt-savage) da $\mathcal{G}_\infty$'un aşikâr olduğunu gösterir ve $L = \mu$ sonucunu ikinci bir yoldan verir.

Aynı yöntem de Finetti'nin bir teoremini ispatlar [@definetti1937]. Pólya torbası bağımsız ve aynı dağılımlı bir dizi değildir ama çekilişleri değiştirilebilirdir: @eq:mconv-mixture gereğince $M_\infty = \theta$ verildiğinde bunlar, kırmızı gelme olasılığı $\theta$ olan bağımsız madenî para atışlarıdır. De Finetti teoremi, $0$ ve $1$'lerden oluşan her sonsuz değiştirilebilir dizinin bu biçimde olduğunu söyler.

::: proposition prop:mconv-de-finetti (De Finetti teoremi)
$X_1, X_2, \ldots$, ortak dağılımı terimlerin sonlu permütasyonları altında değişmeyen ve değerleri $\{0, 1\}$ kümesinde olan rastgele değişkenler olsun. O zaman değerleri $[0, 1]$ aralığında olan öyle bir $\Theta$ rastgele değişkeni vardır ki $\Theta = \theta$ verildiğinde $X_k$'ler bağımsızdır ve $\mathbb{P}(X_k = 1) = \theta$ olur.
:::

İspatın yalnızca taslağını veriyoruz. $\mathcal{E}_n$, $X_1, \ldots, X_n$'nin permütasyonları altında değişmeyen olayların σ-cebiri olsun. $\mathcal{E}_n$'ler küçülür ve simetri $\mathbb{E}[X_1 \mid \mathcal{E}_n] = S_n / n$ eşitliğini verir. İspat @thm:mconv-backward teoremini bunlara uygular ve $\Theta = \lim_n S_n / n$ olur. Bölüm 9'daki yanlılığı rastgele olan madenî para (@prop:cexp-random-bias), $\Theta$'nın düzgün olduğu durumdur ve bir kırmızı ile bir mavi toptan başlayan torbayla aynı dağılıma sahiptir.

::: check chk:mconv-backward
1. Üç hilesiz madenî para için sonuçları listeleyerek $\mathbb{E}[X_1 \mid S_3 = 1] = \frac13$ eşitliğini kontrol edin.
2. Geriye doğru bir martingal neden her zaman düzgün integrallenebilirdir, ileriye doğru bir martingalin ise olması gerekmez?
3. @prop:mconv-slln ispatında $X_k$'lerin aynı dağılımlı olması nerede kullanılıyor?
:::
