---
title: Güçlü Markov özelliği
source: content/P3-probability-theory/12-markov-processes/03-mkv-strong-markov.md
source_hash: "f4acde68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yürüyüş $0.6$ olasılıkla yukarı, $0.4$ olasılıkla aşağı adım atıyor. $\tau$, yürüyüşün $3$'e ilk uğrama zamanı olsun. $\tau$ zamanı rastgeledir ama yürüyüş onu belirlemek için ileriye bakmaz. $\tau$'dan sonra yürüyüşün $3$'ten yeniden başlaması beklenir. Yani $X_{\tau + 20} - X_\tau$, $0$'dan başlayan yürüyüşün $20$ adım sonraki dağılımına sahip olmalıdır. @fig:mkv-strong-markov bunu sınıyor. Simülasyonda $\tau$'nun ortalaması $14.82$'dir, Wald özdeşliğine (@thm:mart-wald) göre değeri $3 / 0.2 = 15$'tir. $\tau$'dan sonraki ortalama kazanç $4.05$'tir, beklenen ise $20 \cdot 0.2 = 4$'tür.

::: figure fig:mkv-strong-markov {fig=p3-mkv-strong-markov width=1.0 panels=2}
Yukarı adım olasılığı $0.6$ olan ve $3$'e ilk uğrama zamanı $\tau$'da kesilen yürüyüş, numpy tohumu $13$ ile. (a) Tek bir yol: $\tau$'dan önceki kısım gri, $\tau$'dan sonraki $20$ adım renkli. (b) $10\,000$ çalıştırmada $X_{\tau + 20} - X_\tau$'nun sıklıkları; noktalar $0$'dan başlayan yürüyüşün $20$ adım sonraki dağılımıdır. Aralarındaki fark en çok $0.006$'dır.
:::

::: theorem thm:mkv-strong-markov (Güçlü Markov özelliği)
$(X_n)$, $P$ çekirdeği ve $\mu$ başlangıç dağılımıyla kanonik zincir olsun ve $\tau$, $(\mathcal{F}_n)$ için bir durma zamanı olsun. $\Omega$ üzerinde sınırlı her ölçülebilir $F$ ve her $A \in \mathcal{F}_\tau$ için
$$ \mathbb{E}_\mu\big[F \circ \theta_\tau ; A \cap \{\tau < \infty\}\big] = \mathbb{E}_\mu\big[\mathbb{E}_{X_\tau}[F] ; A \cap \{\tau < \infty\}\big] . $$
Yani $\mathcal{F}_\tau$ ve $\tau < \infty$ verildiğinde, $X \circ \theta_\tau = (X_\tau, X_{\tau + 1}, \ldots)$ yolunun dağılımı $\mathbb{P}_{X_\tau}$'dur.
:::

::: proof
$\mathcal{F}_\tau$ tanımına (@def:mart-past-at-stopping) göre $A_n = A \cap \{\tau = n\}$ kümesi $\mathcal{F}_n$ içindedir. $\{\tau = n\}$ üzerinde $\theta_\tau = \theta_n$ ve $X_\tau = X_n$ olur. Bu yüzden @eq:mkv-simple-markov gereğince
$$ \mathbb{E}_\mu[F \circ \theta_\tau ; A_n] = \mathbb{E}_\mu[F \circ \theta_n ; A_n] = \mathbb{E}_\mu\big[\mathbb{E}_{X_n}[F] ; A_n\big] = \mathbb{E}_\mu\big[\mathbb{E}_{X_\tau}[F] ; A_n\big] . $$
$A_n$ kümeleri ayrıktır ve birleşimleri $A \cap \{\tau < \infty\}$'dur. $F$ sınırlıdır. Baskın yakınsaklıkla (N6, @thm:mct-dominated) $n$ üzerinden toplayın.
:::

Buna **güçlü Markov özelliği** (strong Markov property) denir. Sabit bir $\tau = n$ için bu özellik @eq:mkv-simple-markov olur. İleriye bakan zamanlar için özellik geçerli değildir. $0$'dan başlayan yürüyüş için $\sigma$, $X_n = 0$ olan $n \le 10$ değerlerinin en büyüğü olsun. $\{\sigma \le 8\}$ üzerinde yürüyüş $\sigma + 2$ zamanında $0$'da değildir. $0$'dan başlayan yeni bir yürüyüş ise $2$ zamanında $2 \cdot 0.6 \cdot 0.4 = 0.48$ olasılıkla $0$'a geri döner.

Sayılabilir bir $S$ kümesi üzerinde iki kullanım var. $T_y = \min\{n \ge 1 : X_n = y\}$ olsun ve $T_y^{(k)}$, $0$ zamanından sonra $y$'ye $k$-ıncı uğrama zamanı olsun. O zaman $\{T_y^{(k)} < \infty\}$ üzerinde $T_y^{(k+1)} = T_y^{(k)} + T_y \circ \theta_{T_y^{(k)}}$ ve $X_{T_y^{(k)}} = y$ olur. Teoremi $F = \mathbf{1}_{\{T_y < \infty\}}$ ve $A = \Omega$ ile uygulamak şunu verir:
$$ \mathbb{P}_y\big(T_y^{(k+1)} < \infty\big) = \mathbb{P}_y\big(T_y^{(k)} < \infty\big) \, \mathbb{P}_y(T_y < \infty) . $$
Yani $y$'ye dönüş sayısı geometriktir, tıpkı P1'deki gibi (@prop:markov-returns-geometric). Aynı biçimde $\tau = T_y$, $A = \{T_y = j\}$ ve $F = \mathbf{1}_{\{X_{n-j} = y\}}$ ile ilk geçiş ayrışımını elde ederiz:
$$ P^n(x, y) = \sum_{j=1}^{n} \mathbb{P}_x(T_y = j) \, P^{n-j}(y, y) \quad (n \ge 1) . $$ {#eq:mkv-first-passage}

## Bir zincirin martingalleri

::: proposition prop:mkv-chain-martingale (Bir zincirin martingalleri)
$(X_n)$, $P$ çekirdekli bir Markov zinciri olsun ve $f$ sınırlı ve ölçülebilir olsun. O zaman
$$ M_n = f(X_n) - f(X_0) - \sum_{k=0}^{n-1} (Pf - f)(X_k) $$
$(\mathcal{F}_n)$ için bir martingaldir.
:::

::: proof
$M_n$, $(2n + 2) \sup \lvert f \rvert$ ile sınırlıdır ve uyarlanmıştır. Artışı $M_{n+1} - M_n = f(X_{n+1}) - Pf(X_n)$'dir ve @prop:mkv-kernel-compose önermesinin 3. maddesi $\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = Pf(X_n)$ verir.
:::

$P - I$ operatörü türevin yerini tutar: $f(X_n)$, $(Pf - f)(X_n)$ oranıyla sürüklenir. Bir $D$ kümesi üzerinde $Pf = f$ olan fonksiyona $D$ üzerinde harmonik denir. Zincir $D$ içindeyken $f(X_n)$'nin sürüklenmesi yoktur.

::: proposition prop:mkv-harmonic-hitting (Harmonik fonksiyonlar ve ulaşma)
$A \in \mathcal{E}$ olsun, $H_A = \min\{n \ge 0 : X_n \in A\}$ olsun ve $f$ sınırlı, ölçülebilir olsun ve $E \setminus A$ üzerinde $Pf = f$ sağlasın. O zaman $f(X_{n \wedge H_A})$ her $\mathbb{P}_x$ altında bir martingaldir. $\mathbb{P}_x(H_A < \infty) = 1$ ise
$$ f(x) = \mathbb{E}_x\big[f(X_{H_A})\big] . $$
:::

::: proof
$f(X_{(n+1) \wedge H_A}) - f(X_{n \wedge H_A})$ artışı, @prop:mkv-chain-martingale önermesindeki $M$ ile $\mathbf{1}_{\{H_A > n\}} (M_{n+1} - M_n)$'dir, çünkü $\{H_A > n\}$ üzerinde $Pf(X_n) = f(X_n)$'dir. $\{H_A > n\}$ olayı $\mathcal{F}_n$ içindedir, dolayısıyla bu bir martingal dönüşümüdür (@thm:mart-transform). Böylece $\mathbb{E}_x[f(X_{n \wedge H_A})] = f(x)$ olur. $n \to \infty$ iken $\{H_A < \infty\}$ üzerinde $f(X_{n \wedge H_A}) \to f(X_{H_A})$ olur ve sınırlı yakınsaklık formülü verir.
:::

$\{0, \ldots, 6\}$ üzerinde yukarı adım olasılığı $p$ olan bir yürüyüş ve $A = \{0, 6\}$ için $f(0) = 0$ ve $f(6) = 1$ olsun. $r = (1 - p)/p \ne 1$ ile $f(i) = (r^i - 1)/(r^6 - 1)$ fonksiyonu $\{1, \ldots, 5\}$ üzerinde harmoniktir ve yürüyüş hemen hemen kesin olarak $A$'ya ulaşır. Böylece $f(i) = \mathbb{P}_i(6\text{'ya } 0\text{'dan önce ulaşma})$ olur; bu, P1'deki kumarbazın iflasıdır (@prop:gamblers-ruin). Go fonksiyonu `HitBefore`, $p = 0.4$ ve tohum $2$ ile $10^5$ yürüyüş çalıştırır. $1$, $3$ ve $5$'ten başlayarak $0.0490$, $0.2285$ ve $0.6355$ bulur. `HitExact` ile bulunan kesin değerler ise $0.04812$, $0.22857$ ve $0.63459$'dur.

Yakınsaklık teoremiyle birlikte martingal şunu da gösterir: indirgenemez kalıcı bir zincir için, $S$'nin tamamı üzerinde $Pf = f$ olan sınırlı bir $f$ fonksiyonu sabittir. @thm:mconv-doob gereğince sınırlı martingal $f(X_n)$ hemen hemen kesin yakınsar. Bir $y$ durumu seçin. $\mathbb{P}_y$ altında zincir sonsuz kez $y$'ye döner (P1, @prop:markov-returns-geometric). Güçlü Markov özelliğiyle bu dönüşler arasındaki gezintiler bağımsızdır ve her biri $x$'e aynı $\mathbb{P}_y(T_x < T_y) > 0$ olasılığıyla uğrar. Böylece zincir her $x$ durumuna sonsuz kez uğrar ve $f(X_n)$, $f(x)$ ile $f(y)$ değerlerini sonsuz kez alır. Yakınsak bir dizinin tek limiti vardır, dolayısıyla her $x, y$ için $f(x) = f(y)$ olur.

::: check chk:mkv-strong-markov
1. $\tau$ bir durma zamanıysa $\tau + 1$ de durma zamanı mıdır? $\tau - 1$ durma zamanı mıdır?
2. @fig:mkv-strong-markov içinde, her çalıştırmada neden $X_\tau - X_{\tau - 1} = 1$ iken $X_{\tau + 1} - X_\tau = 1$ yalnızca $0.6$ olasılıkla gerçekleşir?
3. $\{0, \ldots, 6\}$ üzerindeki adil yürüyüş için $f(i) = i / 6$ fonksiyonunun $\{1, \ldots, 5\}$ üzerinde harmonik olduğunu gösterin ve $\mathbb{P}_2(6\text{'ya } 0\text{'dan önce ulaşma})$ değerini bulun.
:::
