---
title: Martingaller
source: content/P3-probability-theory/10-martingales/02-mart-martingales.md
source_hash: "05a01b6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Adil bir oyun için iki şey gerekir: oyuncunun her zamanda bildiklerinin bir kaydı ve bir sonraki servetin koşullu ortalamasının şimdiki servet olduğunu söyleyen bir kural. Bu bölümde $(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayıdır ve zamanlar $n = 0, 1, 2, \ldots$ değerleridir.

::: definition def:mart-filtration (Filtrasyon)
$\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \cdots \subseteq \mathcal{F}$ olacak biçimde $(\mathcal{F}_n)_{n \ge 0}$ σ-cebir dizisine ve $\mathcal{F}_\infty = \sigma\big(\bigcup_n \mathcal{F}_n\big)$ olmak üzere, bu diziye **filtrasyon** (filtration) denir. Her $n$ için $X_n$ $\mathcal{F}_n$-ölçülebilir ise $(X_n)_{n \ge 0}$ sürecine **uyarlanmış** (adapted) denir. $(X_n)$ sürecinin doğal filtrasyonu $\mathcal{F}_n^X = \sigma(X_0, \ldots, X_n)$ ile verilir.
:::

$\mathcal{F}_n$, $n$ zamanında bilinen olayları içerir ve hiçbir şey unutulmaz. @fig:mart-filtration içindeki resim, bir madenî paranın üç kez atılmasının doğal filtrasyonunu gösteriyor.

::: figure fig:mart-filtration {fig=p3-mart-filtration width=1.0 panels=2}
Bir madenî paranın üç kez atılmasının doğal filtrasyonu. (a) Atışların ağacı: kökten bir yaprağa giden yol bir sonuçtur. (b) $\mathcal{F}_0, \ldots, \mathcal{F}_3$ σ-cebirlerini üreten, sekiz sonucun bölüntüleri. Bir değişken, $\mathcal{F}_k$ satırının her hücresinde sabitse, yani yalnızca ilk $k$ atışa bağlıysa $\mathcal{F}_k$-ölçülebilirdir.
:::

::: definition def:mart-martingale (Martingal)
$(X_n)$, $(\mathcal{F}_n)$ filtrasyonuna uyarlanmış olsun ve her $n$ için $\mathbb{E}\lvert X_n \rvert < \infty$ olsun. Bu durumda
$$ \mathbb{E}[X_{n+1} \mid \mathcal{F}_n] = X_n \qquad \text{şu değerlerin her biri için: } n \ge 0 , $$ {#eq:mart-property}
koşulu sağlanıyorsa $(X_n)$ bir **martingal** (martingale), her $n$ için $\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \ge X_n$ ise bir **alt martingal** (submartingale), her $n$ için $\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \le X_n$ ise bir **üst martingal** (supermartingale) olur; bu koşulların hepsi hemen hemen kesin olarak istenir.
:::

$(X_n)$ ancak ve ancak $(-X_n)$ alt martingal ise üst martingaldir. Bir filtrasyon belirtmediğimizde doğal filtrasyonu kastederiz. @fig:mart-filtration içindeki ağaçta martingal, düğümlerin öyle bir etiketlenmesidir ki her etiket, iki çocuğunun etiketlerinin ortalamasıdır.

Kule kuralı (@thm:cexp-properties) gereğince, bir martingal ve $m > n$ için
$$ \mathbb{E}[X_m \mid \mathcal{F}_n] = \mathbb{E}\big[\mathbb{E}[X_m \mid \mathcal{F}_{m-1}] \bigm| \mathcal{F}_n\big] = \mathbb{E}[X_{m-1} \mid \mathcal{F}_n] = \cdots = X_n , $$
olur, dolayısıyla $\mathbb{E}[X_m] = \mathbb{E}[X_0]$. Bir alt martingal için aynı adımlar $\mathbb{E}[X_m \mid \mathcal{F}_n] \ge X_n$ ve $\mathbb{E}[X_m] \ge \mathbb{E}[X_n]$ sonucunu verir.

::: proposition prop:mart-examples (Temel martingaller)
$\xi_1, \xi_2, \ldots$ bağımsız ve integrallenebilir olsun, $\mathcal{F}_0 = \{\emptyset, \Omega\}$, $\mathcal{F}_n = \sigma(\xi_1, \ldots, \xi_n)$ ve $S_0 = 0$ olmak üzere $S_n = \xi_1 + \cdots + \xi_n$ olsun.

1. Toplamlar: her $k$ için $\mathbb{E}[\xi_k] = 0$ ise $(S_n)$ bir martingaldir. Her $k$ için $\mathbb{E}[\xi_k] \ge 0$ ise alt martingaldir.
2. Kareler: $\mathbb{E}[\xi_k] = 0$ ve $\operatorname{Var}(\xi_k) = \sigma_k^2 < \infty$ ise $S_n^2 - \sum_{k \le n} \sigma_k^2$ bir martingaldir.
3. Çarpımlar: $\xi_k \ge 0$ ve $\mathbb{E}[\xi_k] = 1$ ise $M_0 = 1$ olmak üzere $M_n = \xi_1 \cdots \xi_n$ bir martingaldir.
4. Bilgi: her $(\mathcal{G}_n)$ filtrasyonu ve integrallenebilir $Y$ için $M_n = \mathbb{E}[Y \mid \mathcal{G}_n]$, $(\mathcal{G}_n)$ için bir martingaldir.
:::

::: proof
Süreçler uyarlanmıştır. $\xi_{n+1}$, $\mathcal{F}_n$'den bağımsız olduğu için, $g(\xi_{n+1})$ integrallenebilir olduğunda $\mathbb{E}[g(\xi_{n+1}) \mid \mathcal{F}_n] = \mathbb{E}[g(\xi_{n+1})]$ olur (@prop:cexp-independent).

1. Doğrusallıktan $\mathbb{E}[S_{n+1} \mid \mathcal{F}_n] = S_n + \mathbb{E}[\xi_{n+1}]$ olur.

2. @prop:indep-mean-product gereğince $S_n \xi_{n+1}$ integrallenebilirdir. $S_{n+1}^2 = S_n^2 + 2 S_n \xi_{n+1} + \xi_{n+1}^2$ açılımını yazın. Bilinenleri dışarı almak $\mathbb{E}[S_n \xi_{n+1} \mid \mathcal{F}_n] = S_n \mathbb{E}[\xi_{n+1}] = 0$ verir, dolayısıyla $\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + \sigma_{n+1}^2$ olur.

3. Bağımsızlıktan $\mathbb{E}[M_n] = 1$ olur. Negatif olmayan $M_n \xi_{n+1}$ çarpımı için bilinenleri dışarı almak $\mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = M_n \mathbb{E}[\xi_{n+1}] = M_n$ verir.

4. @thm:cexp-properties gereğince $\mathbb{E}\lvert M_n \rvert \le \mathbb{E}\lvert Y \rvert$ olur ve kule kuralı $\mathbb{E}[M_{n+1} \mid \mathcal{G}_n] = \mathbb{E}[Y \mid \mathcal{G}_n] = M_n$ sonucunu verir.
:::

Adil yürüyüş için $S_n$ ve $S_n^2 - n$ martingaldir. $\xi_k$ bağımsız ve aynı dağılımlıysa ve $\varphi(\theta) = \mathbb{E}[e^{\theta \xi_1}] < \infty$ ise, 3. maddeyi $e^{\theta \xi_k} / \varphi(\theta)$ çarpanlarıyla uygulamak, $e^{\theta S_n} / \varphi(\theta)^n$ ifadesinin bir martingal olduğunu gösterir. Bölüm 9'un açılış örneğindeki ikili ortalamalar, 4. maddedeki bir martingaldir.

::: example ex:mart-polya (Pólya torbası)
Bir torbada bir kırmızı ve bir mavi top var. Her adımda torbadan düzgün olarak bir top çekiyoruz ve onu, kendi renginden bir top daha ekleyerek geri koyuyoruz. $n$ adımdan sonra torbada $n + 2$ top vardır, bunların $R_n$ tanesi kırmızıdır ve $M_n = R_n / (n + 2)$ olur. İlk $n$ çekilişe göre bir sonraki top $M_n$ olasılığıyla kırmızıdır, dolayısıyla
$$ \mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = \frac{R_n + M_n}{n + 3} = \frac{R_n}{n + 2} = M_n . $$
Artımlar bağımlıdır. Go fonksiyonu `Polya`, $7$ tohumuyla $10^5$ torbayı $1000$ adım boyunca çalıştırır. $M_{1000}$ oranlarının ortalaması $0.50021$, varyansı $0.08296$ olur; bu, $[0, 1]$ üzerindeki düzgün dağılımın $\frac{1}{12}$ varyansına yakındır (@exr:mart-polya).
:::

::: proposition prop:mart-convex (Martingallerin dışbükey fonksiyonları)
$\varphi \colon \mathbb{R} \to \mathbb{R}$ dışbükey olsun ve $(X_n)$ uyarlanmış olsun; her $n$ için $\varphi(X_n)$ integrallenebilir olsun. $(X_n)$ bir martingal ise ya da bir alt martingal ve $\varphi$ azalmayan ise $(\varphi(X_n))$ bir alt martingaldir. Dolayısıyla $(X_n)$ bir martingal iken $\lvert X_n \rvert$, $X_n^+$ ve her $X_n \in L^2$ olduğunda $X_n^2$ alt martingaldir.
:::

::: proof
$\varphi$ sürekli olduğu için $\varphi(X_n)$ uyarlanmıştır. @thm:cexp-conditional-jensen gereğince $\mathbb{E}[\varphi(X_{n+1}) \mid \mathcal{F}_n] \ge \varphi\big(\mathbb{E}[X_{n+1} \mid \mathcal{F}_n]\big)$ olur. Sağ taraf martingal için $\varphi(X_n)$'e eşittir, ikinci durumda ise en az $\varphi(X_n)$'dir.
:::

::: check chk:mart-martingales
1. Adil yürüyüş için $S_n^3 - 3n S_n$ bir martingal midir? $S_n^2$ bir martingal mi, bir alt martingal mi, yoksa ikisi de değil midir?
2. @fig:mart-filtration içindeki resimde $X_3$ hilesiz bir madenî paranın tura sayısı olsun ve $X_k = \mathbb{E}[X_3 \mid \mathcal{F}_k]$ olsun. $X_2$, $X_1$ ve $X_0$ değerlerini bulun.
3. $X_n \ge 0$ ve $X_0 = 0$ olan bir martingalin hemen hemen kesin olarak $0$ olduğunu gösterin.
:::
