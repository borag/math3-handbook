---
title: "Bileşik Poisson süreçleri ve Lévy süreçleri"
source: content/P4-stochastic-processes/05-poisson-processes/07-ppp-levy.md
source_hash: "18d14cf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hasarlar bir sigortacıya, bir Poisson sürecinin $T_1 < T_2 < \cdots$ varış zamanlarında ulaşır ve $T_i$'deki hasarın miktarı $\xi_i$'dir. $t$'ye kadarki hasarların toplamı, rastgele miktarlarda sıçrayan bir süreçtir.

::: definition def:ppp-compound (Bileşik Poisson süreci)
$(N_t)$, hızı $\lambda > 0$ olan bir Poisson süreci ve $\xi_1, \xi_2, \ldots$, ortak bir $\rho$ dağılımlı, $(N_t)$'den bağımsız, bağımsız gerçek değişkenler olsun. $X_t = \sum_{i=1}^{N_t} \xi_i$, $t \ge 0$, süreci, hızı $\lambda$ ve sıçrama dağılımı $\rho$ olan bir **bileşik Poisson süreci**dir (compound Poisson process).
:::

::: lean def:ppp-compound
:::

::: proposition prop:ppp-compound (Artımlar ve karakteristik fonksiyon) {lean="none: the law of the compound sum needs conditioning on the count, which is not in Lean yet"}
$\varphi(u) = \mathbb{E}[e^{iu\xi_1}]$ olsun. Bir $(X_t)$ bileşik Poisson süreci için:

1. ayrık aralıklar üzerindeki artımlar bağımsızdır ve $s < t$ için $X_t - X_s$'nin dağılımı $X_{t-s}$'ninkidir;
2. her gerçek $u$ için $\mathbb{E}[e^{iuX_t}] = \exp(t \lambda (\varphi(u) - 1))$'dir;
3. $\mathbb{E}[\xi_1^2] < \infty$ ise $\mathbb{E}[X_t] = \lambda t \, \mathbb{E}[\xi_1]$ ve $\operatorname{Var}(X_t) = \lambda t \, \mathbb{E}[\xi_1^2]$'dir.
:::

::: proof
@ex:ppp-line ve @thm:ppp-marking gereğince $(T_i, \xi_i)$ ikilileri $[0, \infty) \times \mathbb{R}$ üzerinde, yoğunluğu $\lambda \, dx \otimes \rho$ olan bir $\hat N$ Poisson nokta süreci oluşturur. $s < t$ için, $f(x, y) = y \, \mathbf{1}_{(s, t]}(x)$ olmak üzere, $X_t - X_s = \sum_i f(T_i, \xi_i)$'dir. Burada $\int \min(\lvert f \rvert, 1) \, d\hat\Lambda \le \lambda (t - s) < \infty$'dur. Demek ki @thm:ppp-campbell teoreminin 3. maddesi şunu verir:
$$ \mathbb{E}\big[e^{iu(X_t - X_s)}\big] = \exp\Big(\int_s^t \int (e^{iuy} - 1) \, \rho(dy) \, \lambda \, dx\Big) = \exp\big((t - s) \lambda (\varphi(u) - 1)\big) . $$
Hemen hemen kesin olarak $T_1 > 0$ olduğundan, bu $s = 0$ için 2. maddedir. Yalnızca $t - s$'ye bağlıdır, dolayısıyla $X_t - X_s$ ile $X_{t-s}$ aynı dağılımlıdır. Ayrık aralıklar üzerindeki artımlar, $\hat N$'nin ayrık şeritlere kısıtlamalarının fonksiyonlarıdır ve bunlar @prop:ppp-restriction gereğince bağımsızdır. 3. madde için $\int \lvert f \rvert \, d\hat\Lambda = \lambda(t - s) \mathbb{E}\lvert \xi_1 \rvert$ ve $\int f^2 \, d\hat\Lambda = \lambda (t - s) \mathbb{E}[\xi_1^2]$ sonludur, dolayısıyla @thm:ppp-campbell teoreminin 1. ve 2. maddeleri uygulanır.
:::

$2$ hızı, $t = 10$ ve ortalaması $1$ olan üstel hasarlar için ortalama $20$ ve varyans $2 \cdot 10 \cdot 2 = 40$'tır. Go fonksiyonu `Compound`, $4$ tohumuyla $10^5$ çalıştırmada $19.991$ ve $39.762$ verir.

## Lévy süreçlerine ilk bakış

::: definition def:ppp-levy (Lévy süreci)
Gerçek bir $(X_t)_{t \ge 0}$ süreci şunları sağlıyorsa bir **Lévy süreci**dir (Lévy process):

1. hemen hemen kesin olarak $X_0 = 0$'dır;
2. $0 \le t_0 < t_1 < \cdots < t_k$ için $X_{t_1} - X_{t_0}, \ldots, X_{t_k} - X_{t_{k-1}}$ artımları bağımsızdır;
3. $s < t$ için $X_t - X_s$'nin dağılımı $X_{t-s}$'ninkidir;
4. hemen hemen her $\omega$ için $t \mapsto X_t(\omega)$ yolu sağdan süreklidir ve soldan limitleri vardır.
:::

::: lean def:ppp-levy
:::

$X_t = bt$ doğrusu, Brown hareketi (@def:brown-brownian) ve her bileşik Poisson süreci birer Lévy sürecidir; bağımsız Lévy süreçlerinin bir toplamı da öyledir.

::: example ex:ppp-gamma (Sonsuz çok küçük sıçrama)
$\hat N$, $[0, \infty) \times (0, \infty)$ üzerinde, yoğunluğu $dx \otimes y^{-1} e^{-y} \, dy$ olan bir Poisson nokta süreci ve noktaları $(T_i, Y_i)$ olsun. $X_t = \sum_{i : T_i \le t} Y_i$ koyun. $\int_0^\infty \min(y, 1) \, y^{-1} e^{-y} \, dy$ integrali en çok $1$'dir, dolayısıyla @thm:ppp-campbell gereğince hemen hemen kesin olarak, bütün $t$'ler için $X_t < \infty$'dur. Yol artandır ve toplam için baskın yakınsaklık gereğince sağdan süreklidir. Artımlar @prop:ppp-compound önermesindeki akıl yürütmeyle bağımsız ve durağandır. Demek ki $(X_t)$ bir Lévy sürecidir.

$(s, t]$'de büyüklüğü en çok $1$ olan sıçramaların sayısının dağılımı $\operatorname{Poisson}\big((t - s) \int_0^1 y^{-1} e^{-y} \, dy\big) = \operatorname{Poisson}(\infty)$'dur. Demek ki her aralıkta sonsuz çok sıçrama vardır. Bu süreç gama sürecidir: $X_t$'nin dağılımı $\operatorname{Gamma}(t, 1)$'dir ve $X_1 \sim \operatorname{Exp}(1)$'dir (@exr:ppp-gamma). Demek ki üstel bir değişken, sonsuz çok Poisson sıçramasının bir toplamıdır.
:::

Bir Lévy sürecinde bulunabileceklerin hepsi bir sürüklenme, bir Brown parçası ve sıçramalardır. Sıçramalar bir Poisson sürecinin noktalarıdır ve küçük sıçramaların sonlu bir toplamı olmadığında bir düzeltme gerekir.

::: proposition prop:ppp-levy-khintchine (Lévy-Khintchine formülü) {lean="none: the Lévy-Khintchine formula is not in Mathlib"}
$(X_t)$ bir Lévy süreci olsun. $\mathbb{E}[e^{iuX_t}] = e^{t \psi(u)}$ eşitliğini bütün $t \ge 0$ ve gerçek $u$ için sağlayan biricik bir $b \in \mathbb{R}$, biricik bir $\sigma^2 \ge 0$ ve $\mathbb{R}$ üzerinde $\nu(\{0\}) = 0$ ile $\int \min(y^2, 1) \, \nu(dy) < \infty$ sağlayan biricik bir $\nu$ ölçüsü vardır; burada
$$ \psi(u) = ibu - \frac{\sigma^2 u^2}{2} + \int \big(e^{iuy} - 1 - iuy \, \mathbf{1}\{\lvert y \rvert \le 1\}\big) \, \nu(dy) . $$ {#eq:ppp-levy-khintchine}
Tersine, böyle her $(b, \sigma^2, \nu)$ üçlüsü bir Lévy sürecine aittir.
:::

Bunu ispatlamıyoruz. Applebaum bir ispat verir [@applebaum2009, Bölüm 1 ve 2]. $\nu$ ölçüsü Lévy ölçüsüdür: $\nu(A)$, birim zamanda büyüklüğü $A$'da olan sıçramaların ortalama sayısıdır. Brown hareketinin üçlüsü $(0, 1, 0)$'dır. Bir bileşik Poisson süreci için $\sigma^2 = 0$, $0$'daki kütle çıkarılmış olarak $\nu = \lambda \rho$ ve $b = \int_{\lvert y \rvert \le 1} y \, \nu(dy)$'dir, dolayısıyla $b$'li terim ile göstergeli terim birbirini götürür.

## Bir sigortacının iflası

Lundberg, 1903 tarihli tezinde bir sigortacının rezervini inceledi [@lundberg1903]. Sigortacı $u \ge 0$ sermayesiyle başlar ve sabit $c > 0$ hızıyla prim kazanır. $\xi_i > 0$ hasarları, hızı $\lambda$ olan bir Poisson sürecinin varış zamanlarında gelir. $t$ anındaki rezerv şudur:
$$ U_t = u + ct - \sum_{i=1}^{N_t} \xi_i , $$ {#eq:ppp-surplus}
yani başlangıcı $u$ olan bir Lévy sürecidir. İflas, bir $t$ için $U_t < 0$ olması olayıdır. Hasarların ortalaması $\mu$ ise sigortacı birim zamanda ortalama $\lambda \mu$ öder, dolayısıyla $c > \lambda \mu$ olması gerekir.

::: proposition prop:ppp-ruin (Üstel hasarlarla iflas) {lean="none: the ruin bound needs the martingale of the compound process in continuous time, which is not in Lean yet"}
Hasarlar ortalaması $\mu$ olan üstel değişkenler ve $c > \lambda \mu$ olsun. İflas olasılığı şudur:
$$ \mathbb{P}(U_t < 0 \text{ en az bir an için: } t) = \frac{\lambda \mu}{c} \, e^{-Ru} , \qquad R = \frac{1}{\mu} - \frac{\lambda}{c} . $$ {#eq:ppp-ruin}
:::

::: proof
*Yürüyüş.* Hasarlar arasında rezerv büyür, dolayısıyla iflas ancak bir hasarda olabilir. $G_i$'ler Poisson sürecinin üstel boşlukları olsun. $n$ hasardan sonra rezerv, $S_n = \sum_{i=1}^{n} (\xi_i - c G_i)$ ve $S_0 = 0$ olmak üzere $u - S_n$'dir. Demek ki iflas, $\tau = \min\{n : S_n > u\}$ için $\{\tau < \infty\}$ olayıdır. Güçlü yasa (@prop:slaw-iid-truncation) gereğince $S_n / n \to \mu - c/\lambda < 0$'dır, dolayısıyla hemen hemen kesin olarak $S_n \to -\infty$'dur.

*Bir martingal.* $0 < R < 1/\mu$, $1 - R\mu = \lambda\mu/c$ ve $\lambda + cR = c/\mu$'dür. Ortalaması $\mu$ olan ve hızı $\lambda$ olan üstel dağılımlar için
$$ \mathbb{E}[e^{R\xi_1}] = \frac{1}{1 - R\mu} = \frac{c}{\lambda \mu} , \qquad \mathbb{E}[e^{-RcG_1}] = \frac{\lambda}{\lambda + cR} = \frac{\lambda \mu}{c} . $$
Çarpım $1$'dir. Demek ki $M_n = e^{R S_n}$, ortalaması $1$ olan bağımsız çarpanların bir çarpımıdır. $\xi_1, G_1, \ldots, \xi_n, G_n$ tarafından üretilen $\mathcal{F}_n$ σ-cebirleri için bir martingaldir.

*Durdurma.* @prop:mart-stopped gereğince her $n$ için
$$ 1 = \mathbb{E}[M_{\tau \wedge n}] = \mathbb{E}[M_\tau \mathbf{1}\{\tau \le n\}] + \mathbb{E}[e^{R S_n} \mathbf{1}\{\tau > n\}] . $$
$\{\tau > n\}$ üzerinde $S_n \le u$'dur, dolayısıyla son integrand en çok $e^{Ru}$'dur ve $S_n \to -\infty$ olduğundan hemen hemen kesin olarak $0$'a yakınsar. Baskın yakınsaklık gereğince son terim $0$'a yakınsar ve monoton yakınsaklık gereğince $1 = \mathbb{E}[M_\tau \mathbf{1}\{\tau < \infty\}]$'dur.

*Aşım.* $\{\tau = k\}$ üzerinde $\xi_k$ hasarı $a = u - S_{k-1} + cG_k \ge 0$'dan büyüktür. $a$ değişkeni ve $\{\tau > k - 1\}$ olayı $\xi_k$'ye bağlı değildir. Üstel dağılım belleksizdir, dolayısıyla $\tau = k$ verildiğinde $S_k - u = \xi_k - a$ aşımı, ortalaması $\mu$ olan üstel bir değişkendir. Demek ki
$$ \mathbb{E}[M_\tau \mathbf{1}\{\tau = k\}] = e^{Ru} \, \mathbb{E}[e^{R\xi_1}] \, \mathbb{P}(\tau = k) = e^{Ru} \frac{c}{\lambda \mu} \, \mathbb{P}(\tau = k) . $$
$k \ge 1$ üzerinden toplayın: $1 = e^{Ru} \frac{c}{\lambda\mu} \mathbb{P}(\tau < \infty)$.
:::

::: example ex:ppp-ruin (Ne kadar sermaye?)
Hasarlar ortalama ayda bir gelsin, milyon cinsinden ortalamaları $1$ olsun ve prim $c = 1.25$ olsun. O zaman $R = 0.2$'dir. Hiçbir şeyi olmadan başlayan sigortacı $0.8$ olasılıkla iflas eder; $u = 5$ ile olasılık $0.8 \, e^{-1} = 0.2943$, $u = 10$ ile $0.1083$'tür. Go fonksiyonu `Ruined`, $5$ tohumuyla $10^5$ sigortacıyı en çok $500$ hasar için simüle eder. $0.7997$, $0.2933$ ve $0.1089$ oranlarını bulur. En çok yüzde $1$ olan bir iflas olasılığı için sigortacının $u \ge 5 \ln 80 \approx 21.9$'a ihtiyacı vardır. @fig:ppp-compound tek bir sigortacıyı gösterir.
:::

::: figure fig:ppp-compound {fig=p4-ppp-compound width=1.0 panels=2}
$\lambda = 1$, ortalaması $1$ olan üstel hasarlar, $c = 1.25$ ve $u = 5$ ile, numpy tohumu $8$ ile simüle edilen bir sigortacı. (a) Hasarların toplamı, yani bir bileşik Poisson süreci; $t$ ortalaması kesiklidir. (b) Hasarlar arasında $1.25$ eğimiyle büyüyen $U_t$ rezervi.
:::

::: check chk:ppp-levy
1. Hızları $\lambda_1, \lambda_2$ ve sıçrama dağılımları $\rho_1, \rho_2$ olan iki bağımsız bileşik Poisson sürecinin toplamının karakteristik fonksiyonunun bir bileşik Poisson sürecininki olduğunu gösterin; hızını ve sıçrama dağılımını bulun.
2. $(B_t)$ bir Brown hareketi olmak üzere $X_t = 3t + 2B_t$ için @prop:ppp-levy-khintchine önermesindeki üçlüyü bulun.
3. $c \le \lambda \mu$ olduğunda iflas olasılığı nedir? $c < \lambda \mu$ durumunu güçlü yasayla ele alın.
:::
