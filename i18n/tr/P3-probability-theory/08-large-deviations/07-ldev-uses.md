---
title: Pratikte seyrek olaylar
source: content/P3-probability-theory/08-large-deviations/07-ldev-uses.md
source_hash: "4093e0a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük sapmalar pratik sorulara cevap verir. Seyrek bir olayın simülasyonu kaç çalıştırma ister? Bir sigorta şirketini güvende tutmak için ne kadar sermaye gerekir? İki hipotezi birbirinden ayırmak için kaç gözlem gerekir? Bu kısım her birine bir cevap verir ve ortak araç oran fonksiyonudur.

## Önem örneklemesi

@sec:ldev-tilting kısmının sonundaki tabloya yeniden bakın. Eğilmiş kestirimin göreli hatası, $10^4$ çalıştırmayla, $n = 100$ için de $n = 1000$ için de yüzde birkaç civarındaydı. Oysa $p$ değeri $10^8$'de birine düştü. Sıradaki önerme bunu açıklar. Bir kaydın varyansını oran fonksiyonuyla sınırlar. @prop:ldev-tilted-mean önermesinin 3. maddesindeki gibi $W = e^{-\theta S_n + n\Lambda(\theta)}$ yazalım. Böylece $X_1, \ldots, X_n$ ile verilen her $A$ olayı için $\mathbb{E}_\theta[W \mathbf{1}_A] = \mathbb{P}(A)$ olur.

::: proposition prop:ldev-importance (Eğilmiş kestirimin hatası)
$\Lambda$, $\theta \ge 0$ yakınında sonlu olsun, $x = \Lambda'(\theta)$ olsun, $A = \{S_n \ge nx\}$ olsun ve $p = \mathbb{P}(A) > 0$ olsun. $\mathbb{P}_\theta$ altında $R = W \mathbf{1}_A$ kaydının ortalaması $p$'dir ve
$$ \frac{\operatorname{Var}_\theta(R)}{p^2} \le \frac{e^{-n I(x)}}{p} - 1 . $$ {#eq:ldev-importance}
Bağımsız $N$ kaydın ortalamasının göreli standart sapması $\sqrt{\operatorname{Var}_\theta(R)/N}/p$'dir.
:::

::: proof
@prop:ldev-tilted-mean önermesinin 2. maddesine göre $\mathbb{P}_\theta$, $\mathbb{P}$'ye göre $1/W$ yoğunluğuna sahiptir. Böylece $\mathbb{E}_\theta[R^2] = \mathbb{E}_\theta[W \cdot W \mathbf{1}_A] = \mathbb{E}[W \mathbf{1}_A]$ olur. $A$ üzerinde $-\theta S_n \le -\theta n x$ olduğundan $W \le e^{-n(\theta x - \Lambda(\theta))} = e^{-nI(x)}$ elde edilir. Çünkü $\Lambda'(\theta) = x$ iken $\theta$, @eq:ldev-rate içindeki supremuma ulaşır. Dolayısıyla $\mathbb{E}_\theta[R^2] \le e^{-nI(x)} \mathbb{P}(A) = e^{-nI(x)} p$ ve $\operatorname{Var}_\theta(R) = \mathbb{E}_\theta[R^2] - p^2$ olur. Son iddia, bağımsız ve aynı dağılımlı değişkenlerin ortalamasının varyansıdır.
:::

Sade kestirimde bir kayıt, $\mathbb{P}$ altında $\mathbf{1}_A$'dır ve oran $(1 - p)/p$'dir. Bu oran $e^{nI(x)}$ gibi büyür. Eğilmiş kayıtta, $nx$ bir tam sayı olduğunda para için @eq:ldev-coin-bounds eşitsizliğinin alt sınırı $e^{-nI(x)}/p \le n + 1$ verir. Yani oran en çok $n$ gibi büyür, üstel olarak değil. $N = 10^4$ ve $x = 0.6$ için @eq:ldev-importance şunu verir:

| $n$ | $e^{-nI(x)}/p$ | eğilmiş hata için sınır | gözlenen | sade hata |
| --- | --- | --- | --- | --- |
| $100$ | $4.694$ | $0.0192$ | $0.015$ | $0.058$ |
| $500$ | $9.49$ | $0.0291$ | $0.022$ | $4.7$ |
| $1000$ | $13.19$ | $0.0349$ | $0.026$ | $856$ |

Sade hata $\sqrt{(1 - p)/(Np)}$'dir. Gözlenen hatalar Go programının kestirimleridir ve sınırın altında kalır. @fig:ldev-importance, $n$ için $10$'dan $1000$'e kadar iki hatayı çizer.

::: figure fig:ldev-importance {fig=p3-ldev-importance width=1.0 panels=2}
Hilesiz madenî para için $\mathbb{P}(S_n \ge 0.6n)$ olasılığının, $N = 10^4$ çalıştırmayla önem örneklemesi. (a) Logaritmik ölçekte göreli hata: sade Monte Carlo (kesikli, $\sqrt{(1-p)/(Np)}$ formülünden), @eq:ldev-importance sınırı (düz çizgi) ve eğilmiş çalıştırmaların kestirilen hataları (noktalar, numpy tohumu $3$). (b) Eğilmiş kestirimlerin kesin $p$'ye bölünmüş hâli (noktalar) ve $1 \pm 2b$ bandı (gölgeli). Burada $b$, göreli hata için sınırdır.
:::

$\Lambda'(\theta) = x$ olan eğme, üstel ölçekte en iyi eğmedir. Başka bir $\eta$ eğmesiyle ikinci moment $\mathbb{E}[W_\eta \mathbf{1}_A]$ olur ve $W_\eta = e^{-\eta S_n + n\Lambda(\eta)}$'dir. @sec:ldev-cramer kısmındaki $nx \le S_n < n(x + \delta)$ penceresinde $W_\eta$ yaklaşık $e^{-n(\eta x - \Lambda(\eta))}$ olur. Bu yüzden ikinci moment en çok $e^{-n(I(x) + \eta x - \Lambda(\eta))}$ gibi azalır. $\theta$, $\eta x - \Lambda(\eta)$ ifadesinin tek maksimum noktası olduğundan bu üs $2I(x)$'ten küçüktür ve göreli varyans üstel olarak büyür. @exr:ldev-tilted-sim bunu simülasyonla kontrol eder. Aynı fikir @exr:sim-importance alıştırmasında da görülür. Orada bir normal dağılımın eğmesi bir kaydırmadır.

## Bir sigorta şirketinin iflası

Bir sigorta şirketi $u$ sermayesiyle başlar. Primler birim zamanda $c$ hızıyla gelir. Hasarlar, $\lambda$ hızlı bir Poisson sürecinin zamanlarında gelir. $Y_1, Y_2, \ldots$ hasar büyüklükleri bağımsız, aynı dağılımlı ve pozitiftir; varış zamanlarından da bağımsızdır. $t$ anındaki sermaye
$$ U(t) = u + ct - \sum_{j \le N(t)} Y_j , $$
olur. Burada $N(t)$, $t$ anına kadar gelen hasar sayısıdır. İflas, bir $t$ için $U(t) < 0$ olması olayıdır ve $\psi(u)$ bu olayın olasılığıdır. Bu, Cramér-Lundberg modelidir [@lundberg1903].

@fig:ldev-ruin içindeki (a) paneli, hasarları $\operatorname{Exp}(1)$ dağılımlı, $\lambda = 1$ ve $c = 1.2$ için yolları gösterir. Primler, birim zamandaki ortalama hasarı $\%20$ aşar. Yolların çoğu yukarı doğru kayar. Birkaçı, eğilim yardım etmeden önce, erken bir anda $0$'ın altına düşer.

::: figure fig:ldev-ruin {fig=p3-ldev-ruin width=1.0 panels=2}
Hasarları $\operatorname{Exp}(1)$, $\lambda = 1$ ve $c = 1.2$ olan Cramér-Lundberg modeli. (a) $u = 5$ ile başlayan $U(t)$ sermayesinin on yolu (numpy tohumu $11$). Negatif sermayeye ulaşan yollar ikinci renkle çizilir ve orada, bir noktada durur. (b) Logaritmik ölçekte iflas olasılığı $\psi(u)$: simülasyon (noktalar, $2000$ adımlık $20\,000$ yürüyüşün maksimumlarından, numpy tohumu $12$), kesin değer $\frac{\lambda}{c} e^{-Ru}$ (düz çizgi) ve Lundberg sınırı $e^{-Ru}$ (kesikli). Burada $R = \frac16$.
:::

Sermaye yalnızca hasar anlarında azalır, bu yüzden iflas yalnızca bir hasar anında olabilir. $T_j$, $j - 1$. ve $j$. hasarlar arasındaki süre olsun. Böylece $T_j$ değişkenleri bağımsız ve aynı dağılımlı $\operatorname{Exp}(\lambda)$'dır. $k$. hasardan hemen sonra sermaye $u - (Z_1 + \cdots + Z_k)$ olur ve $Z_j = Y_j - cT_j$'dir. Yani iflas, adımları $Z_j$ olan rastgele yürüyüşün bir an $u$'nun üstüne çıkması olayıdır. $c/\lambda > \mathbb{E}[Y_1]$ olduğunda adımların ortalaması negatiftir ve bu, yürüyüşün büyük bir sapmasıdır.

::: proposition prop:ldev-lundberg (Lundberg eşitsizliği)
Cramér-Lundberg modelinde $R > 0$ şunu sağlasın:
$$ \lambda \big( \mathbb{E}[e^{R Y_1}] - 1 \big) = cR . $$ {#eq:ldev-lundberg}
O zaman her $u \ge 0$ için $\psi(u) \le e^{-Ru}$ olur.
:::

::: proof
$Z_j$ adımları bağımsız ve aynı dağılımlıdır. Ayrıca şu eşitlik vardır:
$$ \mathbb{E}[e^{RZ_1}] = \mathbb{E}[e^{RY_1}] \, \mathbb{E}[e^{-RcT_1}] = \mathbb{E}[e^{RY_1}] \frac{\lambda}{\lambda + cR} = 1 $$
Son eşitlik @eq:ldev-lundberg denkleminden gelir. $\psi_k(u)$, yürüyüşün ilk $k$ adımı içinde $u$'nun üstüne çıkma olasılığı olsun. Tümevarımla, her $u$ için $\psi_k(u) \le e^{-Ru}$ olduğunu $k$ üzerinden gösterelim. $k = 0$ için $\psi_0 = 0$'dır. İlk adımdan sonra $Z_2, Z_2 + Z_3, \ldots$ yürüyüşü $Z_1$'den bağımsızdır ve bütün yürüyüşle aynı dağılıma sahiptir. Bu yüzden şu eşitlik geçerlidir:
$$ \psi_{k+1}(u) = \mathbb{P}(Z_1 > u) + \mathbb{E}\big[ \psi_k(u - Z_1) \mathbf{1}\{Z_1 \le u\} \big] . $$
$\{Z_1 > u\}$ üzerinde $1 \le e^{-R(u - Z_1)}$'dir. $\{Z_1 \le u\}$ üzerinde tümevarım hipotezi gereğince $\psi_k(u - Z_1) \le e^{-R(u - Z_1)}$'dir. Dolayısıyla $\psi_{k+1}(u) \le \mathbb{E}[e^{-R(u - Z_1)}] = e^{-Ru}$ elde edilir. Olaylar $k$ ile artar, bu yüzden $\mathbb{P}$'nin sürekliliği gereğince $\psi(u) = \lim_k \psi_k(u) \le e^{-Ru}$ olur.
:::

@eq:ldev-lundberg denklemi $\Lambda_Z(R) = 0$ demektir. Burada $\Lambda_Z$, bir adımın kümülant üreten fonksiyonudur. Bu fonksiyon dışbükeydir, $\Lambda_Z(0) = 0$ ve $\Lambda_Z'(0) = \mathbb{E}[Z_1] < 0$ olduğundan en çok bir pozitif kökü vardır. $\operatorname{Exp}(1)$ hasarları için $\mathbb{E}[e^{RY_1}] = 1/(1 - R)$ olur ve denklem $\lambda/(1 - R) = c$ hâline gelir, yani $R = 1 - \lambda/c$. $c = 1.2$ için bu $R = \frac16$ eder. Üstel hasarlarda kesin değer $\psi(u) = \frac{\lambda}{c} e^{-Ru}$'dur [@feller1971]. Bu yüzden sınır ile gerçek değer arasındaki fark yalnızca $\frac{\lambda}{c}$ sabit çarpanıdır. Go fonksiyonu `Ruined`, yürüyüşü $7$ tohumuyla simüle eder:

| $u$ | simülasyon | kesin | Lundberg sınırı |
| --- | --- | --- | --- |
| $0$ | $0.8304$ | $0.8333$ | $1$ |
| $5$ | $0.3615$ | $0.3622$ | $0.4346$ |
| $10$ | $0.1575$ | $0.1574$ | $0.1889$ |
| $20$ | $0.0289$ | $0.0297$ | $0.0357$ |

Simülasyon, sermayesi $u + 150$'yi aşan bir yolu durdurur, çünkü oradan sonra iflas olasılığı $e^{-25}$'in altındadır. $\psi(u) \le 10^{-3}$ elde etmek için sınır, $u \ge 6 \log 1000 = 41.4$ ortalama hasar kadar sermaye ister. Bölüm 10, Lundberg eşitsizliğini bir martingal ve isteğe bağlı durdurma teoremiyle yeniden ispatlar.

## İki parayı ayırt etmek

Bir paranın tura gelme olasılığı $0.5$ ya da $0.6$'dır ve $n$ atış gözlenir. Olabilirlik oranı testi, $0.6$ altındaki olabilirlik $0.5$ altındaki olabilirlikten az değilse $0.6$'yı seçer. $\{\text{yazı}, \text{tura}\}$ üzerindeki iki dağılım $\mu_0 = (0.5, 0.5)$ ve $\mu_1 = (0.4, 0.6)$ olsun. $\mu_0$ altında olabilirlik oranının logaritması $S_n = \sum_i X_i$ ve $X_i = \log(\mu_1(\xi_i)/\mu_0(\xi_i))$'dir. Burada $\xi_i$, $i$. atışın sonucudur. $X_1$'in $\mu_0$ altındaki kümülant üreten fonksiyonu şudur:
$$ \Lambda(t) = \log \sum_a \mu_0(a)^{1 - t} \mu_1(a)^t . $$
$\mu_0$ altındaki hata $\{S_n \ge 0\}$ olayıdır. Her terimin ortalaması $\mathbb{E}_0[X_1] = -H(\mu_0 \mid \mu_1) < 0$ olduğundan bu bir büyük sapmadır. Chernoff sınırı ve @thm:ldev-cramer gereğince olasılığı $e^{-nC + o(n)}$ olur ve
$$ C = I(0) = -\min_{0 \le t \le 1} \log \sum_a \mu_0(a)^{1 - t} \mu_1(a)^t . $$ {#eq:ldev-chernoff-information}
$C$ sayısı, iki dağılımın Chernoff bilgisidir [@chernoff1952]. $\mu_1$ altındaki hata da aynı üsse sahiptir, çünkü @eq:ldev-chernoff-information içindeki toplam, $\mu_0$ ile $\mu_1$'in ve $t$ ile $1 - t$'nin yer değiştirmesi altında simetriktir. $\Lambda(0) = \Lambda(1) = 0$ ve $\Lambda$ dışbükey olduğundan minimum $[0, 1]$ içindedir. Go fonksiyonu `ChernoffInformation`, $t = 0.4983$ için $C = 0.005077$ verir. Yani iki hata da en çok $e^{-0.005077 n}$ olur ve $n = 908$ atış ikisini de en çok $\%1$ yapar. Bilgi teorisi üzerine P5 cildi bunu daha ileri götürür.

::: check chk:ldev-uses
1. @prop:ldev-importance önermesinde, $N = 10^6$ çalıştırmayla $n = 100$ için eğilmiş ortalamanın göreli hatası için sınır nedir?
2. Sabit büyüklüğü $1$ olan hasarlar için, $\lambda = 1$ ve $c = 2$ iken @eq:ldev-lundberg denklemindeki $R$ değerini üç basamakla bulun.
3. $C$ neden en çok $H(\mu_0 \mid \mu_1)$ ve en çok $H(\mu_1 \mid \mu_0)$'dır?
:::

## İstatistikte göreli entropi {#sec:ldev-link-p2 link=P2}

P2'de göreli entropi, [[kullback-leibler-divergence|Kullback-Leibler ıraksaması]]dır. [[maximum-likelihood-estimator|En çok olabilirlik kestiricisi]] $\frac1n \sum_i \log p_\vartheta(X_i)$ ifadesini maksimum yapar. Veri $\mu$ dağılımına sahipse, güçlü yasa gereğince bu ifade $-H(\mu \mid p_\vartheta) - h(\mu)$ değerine yakınsar. Yani kestirici, göreli entropi bakımından $\mu$'ye en yakın model dağılımını arar. Parametre kümesi sonluysa ve $\mu = p_{\vartheta_0}$ ise yanlış bir parametre yalnızca bir büyük sapmada kazanır ve @eq:ldev-chernoff-information bunun olasılığını sınırlar. Böyle bir kestirici, [[consistent-estimator|tutarlı kestirici]]dir ve hata olasılığı üstel olarak azalır. [[neyman-pearson-lemma|Neyman-Pearson lemması]], bu kısımdaki olabilirlik oranı testinin kendi büyüklüğündeki en iyi test olduğunu söyler. P2'nin [[likelihood-ratio-test|olabilirlik oranı testi]] bunu bileşik hipotezlere genişletir.
