---
title: Bir kestiriciyi tanımlamanın iki yolu
source: content/P7-mathematical-statistics/05-m-estimators/02-mzes-definition.md
source_hash: "bfeaf7ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki dağılım altında ortalamalar

$X_1, X_2, \ldots$ bağımsız olsun ve bir $\mathcal{X}$ uzayı üzerinde $P$ dağılımına sahip olsun. $\mathcal{X}$ üzerinde, değerleri $\mathbb{R}$'de, $\mathbb{R}^k$'de ya da bir matris uzayında olan bir $f$ fonksiyonu için şöyle yazarız:
$$ P f = \int f \, dP , \quad P_n f = \frac1n \sum_{i = 1}^n f(X_i) , \quad G_n f = \sqrt n \, (P_n f - P f) . $$ {#eq:mzes-means}
Burada $P_n$, her veri noktasına $\frac1n$ kütlesini veren ampirik dağılımdır. $f$ integrallenebilirse hemen hemen kesin olarak $P_n f \to P f$ olur (@prop:slaw-iid-truncation). $f$'nin değerleri $\mathbb{R}^k$'de ve $P \lvert f \rvert^2 < \infty$ ise merkezî limit teoremi gereğince $G_n f \Rightarrow N(0, \operatorname{Cov}_P f)$ olur (@thm:lind-multivariate).

Rastgele vektörlerin ya da matrislerin bir dizisi olasılıkta $0$'a yakınsıyorsa $o_P(1)$'dir. Olasılıkta sınırlıysa $O_P(1)$'dir: her $\varepsilon > 0$ için öyle bir $M$ sayısı vardır ki yeterince büyük bütün $n$ için $P(\lvert Y_n \rvert > M) < \varepsilon$ olur. Limit dağılımı olan bir dizi $O_P(1)$'dir ve $o_P(1) \cdot O_P(1) = o_P(1)$ olur. $o_P(1)/\sqrt n$ yerine $o_P(1/\sqrt n)$ yazarız. Bu hesabın tamamı Kısım 6.2'dedir.

## Tanım

::: definition def:mzes-estimators (M-kestiriciler ve Z-kestiriciler)
$\Theta$ bir metrik uzay, sık sık $\mathbb{R}^k$'nin bir alt kümesi, olsun ve $\hat\theta_n$, $X_1, \ldots, X_n$'nin değerleri $\Theta$'da olan ölçülebilir fonksiyonları olsun.

1. Her $\theta \in \Theta$ için $m_\theta \colon \mathcal{X} \to [-\infty, \infty)$ ölçülebilir olsun. Şu koşul sağlanıyorsa $\hat\theta_n$'ler $m_\theta$ ölçütü için *M-kestiricilerdir*:
$$ P_n m_{\hat\theta_n} \ge \sup_{\theta \in \Theta} P_n m_\theta - o_P(1) . $$ {#eq:mzes-near-max}
2. Her $\theta \in \Theta$ için $\psi_\theta \colon \mathcal{X} \to \mathbb{R}^k$ ölçülebilir olsun. $\hat\theta_n$'ler $P_n \psi_{\hat\theta_n} = 0$ **kestirim denklemi**ni (estimating equation) tam olarak ya da her teoremin belirttiği küçük bir hata farkıyla çözüyorsa, bunlara $\psi_\theta$ için **Z-kestirici**ler (Z-estimators) denir.
:::

@eq:mzes-near-max içindeki supremumun ölçülebilir olması gerekmez. O zaman sol tarafı en çok, $o_P(1)$ olan ölçülebilir bir değişken kadar aşmalıdır. İç bölgedeki bir en büyük değerde pürüzsüz bir ölçütün gradyanı $0$'dır. Demek ki $\psi_\theta = \nabla_\theta m_\theta$ alınırsa iç bölgedeki kesin bir en yüksek nokta bir Z-kestiricidir. Karşıtı yanlıştır: bir sıfır, en alçak nokta olabilir.

## Örneklerin bir listesi

Küçük olması gereken, bir $\rho_\theta$ kaybı ise $m_\theta = -\rho_\theta$ alınır.

| Kestirici | Kayıp ya da ölçüt | $\psi_\theta(x)$ |
| --- | --- | --- |
| ortalama | $\rho = \frac12 (x - \theta)^2$ | $x - \theta$ |
| ortanca | $\rho = \lvert x - \theta \rvert$ | $\operatorname{sgn}(x - \theta)$ |
| $\tau$-kantil | $\rho = (\tau - \mathbf{1}\{x < \theta\})(x - \theta)$ | $\tau - \mathbf{1}\{x < \theta\}$ |
| Huber | @eq:mzes-huber-loss içindeki $\rho$ | $\max(-k, \min(k, x - \theta))$ |
| en çok olabilirlik | $m = \ln p_\theta(x)$ | skor $s_\theta(x)$ |
| momentler | | $g(x) - E_\theta \, g(X)$ |
| en küçük kareler, $x = (z, y)$ | $\rho = \frac12 (y - z^{\mathsf T} \theta)^2$ | $z \, (y - z^{\mathsf T} \theta)$ |

$0 < \tau < 1$ için kantilin kaybına kontrol fonksiyonu (check function) denir; İngilizce adı, grafiğinin onay işaretine benzeyen biçiminden gelir. Bu kaybın ortalaması, ortanca için @prop:desc-median-minimizes önermesinde olduğu gibi, en küçük değerini $\tau$-kantillerde alır. Huber'in kaybı ortada karesel, dışarıda doğrusaldır:
$$ \rho(r) = \begin{cases} \frac12 r^2, & \lvert r \rvert \le k , \\ k \lvert r \rvert - \frac12 k^2, & \lvert r \rvert > k , \end{cases} \qquad r = x - \theta . $$ {#eq:mzes-huber-loss}
Türevi, $-k$ ve $k$'de kesilmiş $r$'dir. Bu yüzden uzaktaki bir değer, daha fazlasıyla değil, $k$ kuvvetiyle çeker (@fig:mzes-criteria).

::: example ex:mzes-newcomb-huber (Newcomb'un verileri için Huber'in kestirimi)
Kesme değeri verinin yayılımına uymalıdır. $\lvert x_i - 27 \rvert$ uzaklıklarının ortancası olan MAD (@def:desc-mad) $3$'tür. Bir normal dağılım için standart sapma, MAD'nin $1.4826$ katıdır; bu yüzden ölçeği $4.448$ alırız. $k = 1.345$ ölçek birimiyle kesme değeri $5.982$ olur. Kesilmiş uzaklıkların toplamı $27.38$'de, yani ortanca ile iki değer olmadan alınan ortalama arasında, $0$'dır.
:::

::: figure fig:mzes-criteria {fig=p7-mzes-criteria width=0.8}
Newcomb'un verileri için, $\theta$ merkezinin fonksiyonları olarak üç ölçüt: kareler toplamı (düz çizgi), mutlak değerler toplamı (kesikli) ve Huber'in kaybı (noktalı). Her eğriden en küçük değeri çıkarılmış ve kalan, $\theta = 34$'teki değerine bölünmüştür. En alçak noktalar $26.21$, $27$ ve $27.38$'dir.
:::

## Hedef

Büyük sayılar yasası gereğince $P_n m_\theta$, $P m_\theta$'ya ve $P_n \psi_\theta$, $P \psi_\theta$'ya yakındır. Demek ki kestirici, $P m_\theta$'nın en büyük olduğu ya da $P \psi_\theta = 0$ olan $\theta_0$ noktasına yakın olmalıdır. Bu nokta *hedeftir*. Ölçüte ve $P$ dağılımına bağlıdır. Ortalaması sonlu ve ortancası tek olan simetrik bir dağılım için ortalamanın ve ortancanın hedefi aynıdır: merkez. Çarpık bir dağılım için hedefler genel olarak farklıdır ve o zaman denklemin seçimi, sorunun seçimidir.

Hedef $P m_\theta$'nın tek maksimum noktasıysa ya da $P \psi_\theta$'nın tek sıfırıysa, hedefe *belirlenmiş* deriz. Sonraki kısmın gösterdiği gibi, parametresi tanımlanabilir olan doğru bir modelde en çok olabilirlik için durum budur. O kısım bunun tutarlılık için yeterli olmadığını da gösterir.

::: check chk:mzes-definition
1. $\theta = (\mu, v)$ olmak üzere (ortalama, varyans) çiftine hangi $\psi_\theta$ karşılık gelir?
2. Newcomb'un verilerinde $27$'nin altında $28$, üstünde $32$ değer vardır. $P_n \psi_\theta = 0$ denklemi neden ortanca tarafından tam olarak çözülmez?
3. $P$'nin dağılım fonksiyonu sürekli ve kesin artansa $\tau$-kantilin hedefi nedir?
:::
