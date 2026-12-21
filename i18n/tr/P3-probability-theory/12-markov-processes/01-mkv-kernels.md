---
title: Çekirdekler
source: content/P3-probability-theory/12-markov-processes/01-mkv-kernels.md
source_hash: "c3a7e9e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

AR(1) zincirinde bir sonraki durum $aX_n + \varepsilon_{n+1}$ olur ve gürültü geçmişten bağımsızdır. Bu yüzden $X_0, \ldots, X_n$ verildiğinde $X_{n+1}$'in dağılımı $\mathcal{N}(aX_n, 1)$'dir ve yalnızca $X_n$'ye bağlıdır. “$x$'ten $\mathcal{N}(ax, 1)$ dağılımından çekilen bir noktaya git” kuralı, $\mathbb{R}$'den $\mathbb{R}$'ye bir olasılık çekirdeğidir (@def:cexp-kernel). Geçiş matrisinin görevini bu çekirdek üstlenir.

::: definition def:mkv-kernel (Markov çekirdeği)
$(E, \mathcal{E})$ bir ölçülebilir uzay olsun. $E$ üzerinde bir **Markov çekirdeği** (Markov kernel), $E$'den $E$'ye bir $P$ olasılık çekirdeğidir. $E$ değerli ve bir $(\mathcal{F}_n)$ filtrasyonuna uyarlanmış bir $(X_n)_{n \ge 0}$ dizisi şu koşulu sağlıyorsa $P$ çekirdekli bir Markov zinciridir:
$$ \mathbb{P}(X_{n+1} \in B \mid \mathcal{F}_n) = P(X_n, B) \quad \text{hemen hemen kesin olarak, şu değerlerin her biri için: } n \ge 0 \text{ ve } B \in \mathcal{E} . $$ {#eq:mkv-chain}
$X_0$'ın dağılımına başlangıç dağılımı denir.
:::

Tüm alt kümelerinin ölçülebilir olduğu sayılabilir bir $S$ kümesinde çekirdek bir geçiş matrisidir: $P(x, y) = P(x, \{y\})$ ve $P(x, B) = \sum_{y \in B} P(x, y)$. $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$ alındığında @eq:mkv-chain, P1'deki Markov özelliğidir (@def:markov-chain).

Bir çekirdek, sağdan sınırlı ölçülebilir $f$ fonksiyonlarına, soldan ise $\mu$ dağılımlarına etki eder:
$$ Pf(x) = \int_E f(y) \, P(x, dy) , \qquad \mu P(B) = \int_E P(x, B) \, \mu(dx) . $$
Burada $Pf(x)$, $x$'ten bir adım sonra $f$'nin beklenen değeridir. $\mu P$ ise $\mu$ dağılımından bir adım sonraki dağılımdır. Sayılabilir bir kümede bunlar sırasıyla $Pf$ sütun vektörü ve $\mu P$ satır vektörüdür. İki çekirdeğin bileşkesi şudur:
$$ PQ(x, B) = \int_E Q(y, B) \, P(x, dy) , $$
yani önce $P$ ile bir adım, sonra $Q$ ile bir adım. Sayılabilir bir kümede $PQ$ matris çarpımıdır.

::: example ex:mkv-ar1 (AR(1) zincirinin çekirdeği)
$P(x, \cdot) = \mathcal{N}(ax, 1)$ ve $f(y) = y$ için $Pf(x) = ax$ olur. $f(y) = y^2$ için $Pf(x) = a^2 x^2 + 1$ olur ve bu, $\mathcal{N}(ax, 1)$'in ikinci momentidir. Zincir $x$'ten başlarsa $n$ adım sonra $a^n x + \sum_{k=1}^{n} a^{n-k} \varepsilon_k$ noktasındadır, dolayısıyla
$$ P^n(x, \cdot) = \mathcal{N}\Big( a^n x, \, \frac{1 - a^{2n}}{1 - a^2} \Big) \quad \text{şu değerler için: } a^2 \ne 1 . $$
$\lvert a \rvert < 1$ için bu dağılım her $x$ için $\pi = \mathcal{N}\big(0, \frac{1}{1 - a^2}\big)$ dağılımına yakınsar. $a = 0.5$ için $\pi$'nin varyansı $\frac43$'tür ve bu, açılıştaki tablonun değeridir. $\pi$ dağılımı durağandır: $X_0 \sim \pi$ ise $aX_0 + \varepsilon_1$ normaldir, ortalaması $0$ ve varyansı $\frac{a^2}{1 - a^2} + 1 = \frac{1}{1 - a^2}$'dir. Yani $\pi P = \pi$.
:::

@fig:mkv-kernel bu çekirdeği ve kuvvetlerini çiziyor.

::: figure fig:mkv-kernel {fig=p3-mkv-kernel width=1.0 panels=2}
$a = 0.5$ için AR(1) zincirinin çekirdeği. (a) $x = -4, -2, 0, 2, 4$ için $P(x, \cdot) = \mathcal{N}(x / 2, 1)$ yoğunlukları. (b) $X_0 = 3$ başlangıcından $X_n$'in $\delta_3 P^n$ dağılımları, $n = 1, 2, 4, 8$ için; kesikli çizgi $\mathcal{N}(0, \frac43)$ durağan dağılımıdır. $n = 8$'de iki eğri arasındaki fark $0.01$'den azdır.
:::

::: proposition prop:mkv-kernel-compose (Çekirdeklerin bileşkesi)
$P$ ve $Q$, $E$ üzerinde Markov çekirdekleri, $f$ sınırlı ve ölçülebilir, $\mu$ da $E$ üzerinde bir dağılım olsun.

1. $Pf$ sınırlı ve ölçülebilirdir, $PQ$ de bir Markov çekirdeğidir.
2. $(PQ) f = P(Qf)$, $\mu(PQ) = (\mu P) Q$ ve $\int Pf \, d\mu = \int f \, d(\mu P)$.
3. $(X_n)$, $P$ çekirdekli bir Markov zinciri ise $m \ge 0$ için $\mathbb{E}[f(X_{n+m}) \mid \mathcal{F}_n] = P^m f(X_n)$ olur.
:::

::: proof
Birinci madde için, $P\mathbf{1}_B(x) = P(x, B)$, çekirdeğin tanımı gereğince ölçülebilirdir. Doğrusallıkla her basit $f$ için $Pf$ ölçülebilirdir. Sınırlı ölçülebilir $f \ge 0$, basit fonksiyonların artan bir limitidir (N6, @thm:mfn-simple-approx), dolayısıyla $Pf$ monoton yakınsaklıkla ölçülebilirdir (N6, @thm:mct-monotone). Genel durumda $f = f^+ - f^-$ yazın. Şimdi $PQ(x, B) = P(Q\mathbf{1}_B)(x)$, $x$'e göre ölçülebilirdir ve monoton yakınsaklıkla $B$'ye göre sayılabilir toplamsaldır; ayrıca $PQ(x, E) = 1$'dir.

İkinci madde için, her özdeşliğin iki yanı da $f$'ye göre doğrusaldır ve artan limitlere geçer. Bu yüzden $f = \mathbf{1}_B$ için kontrol etmek yeter. Orada $(PQ)\mathbf{1}_B = P(Q\mathbf{1}_B)$, $PQ$'nun tanımıdır. $\int Pf \, d\mu = \int f \, d(\mu P)$ özdeşliği aynı biçimde çıkar ve $f = Q(\cdot, B)$ ile $\mu(PQ) = (\mu P)Q$ verir.

Üçüncü madde için, @eq:mkv-chain, $\mathbb{E}[\mathbf{1}_B(X_{n+1}) \mid \mathcal{F}_n] = P\mathbf{1}_B(X_n)$ der. Basit fonksiyonlar ve koşullu beklenen değerler için monoton yakınsaklık bunu $\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = Pf(X_n)$ eşitliğine genişletir. Sonra kule kuralı ve $m$ üzerinden tümevarımla
$$ \mathbb{E}[f(X_{n+m+1}) \mid \mathcal{F}_n] = \mathbb{E}\big[ \mathbb{E}[f(X_{n+m+1}) \mid \mathcal{F}_{n+m}] \bigm| \mathcal{F}_n \big] = \mathbb{E}[Pf(X_{n+m}) \mid \mathcal{F}_n] = P^m (Pf)(X_n) . $$
İkinci maddeden $P^m(Pf) = P^{m+1} f$ olur.
:::

Sayılabilir bir kümede $f = \mathbf{1}_{\{y\}}$ ile 3. madde $\mathbb{P}(X_{n+m} = y \mid X_n = x) = P^m(x, y)$ verir. $P^{m+k} = P^m P^k$ ise Chapman-Kolmogorov denklemidir (P1, @thm:chapman-kolmogorov). Go dilindeki `KernelApply`, `MeasureApply` ve `Compose` fonksiyonları sonlu bir küme üzerinde etki eder. Aşağıdaki matrisli yürüyüş ve $f = (1, 2, 4)$ için $Pf = (1.5, 2.25, 3)$ ve $P^2 f = P(Pf) = (1.875, 2.25, 2.625)$ sonuçlarını verirler:
$$ P = \begin{pmatrix} 0.5 & 0.5 & 0 \\ 0.25 & 0.5 & 0.25 \\ 0 & 0.5 & 0.5 \end{pmatrix} , \qquad P^2 = \begin{pmatrix} 0.375 & 0.5 & 0.125 \\ 0.25 & 0.5 & 0.25 \\ 0.125 & 0.5 & 0.375 \end{pmatrix} . $$

::: check chk:mkv-kernels
1. $a = 0.5$ olan AR(1) çekirdeği için $f(y) = y^2$ iken $P^2 f(x)$ değerini iki yolla bulun: $P$'yi iki kez uygulayarak ve $P^2(x, \cdot)$ dağılımından.
2. Yukarıdaki $P$ matrisi için $\pi = (\frac14, \frac12, \frac14)$ dağılımının $\pi P = \pi$ koşulunu sağladığını kontrol edin.
3. $\mathbb{R}$ üzerindeki $P(x, \cdot) = \delta_{2x}$ çekirdeği neden bir Markov çekirdeğidir? Hangi zinciri verir?
:::
