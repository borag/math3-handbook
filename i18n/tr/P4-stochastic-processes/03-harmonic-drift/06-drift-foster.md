---
title: "Foster ölçütü"
source: content/P4-stochastic-processes/03-harmonic-drift/06-drift-foster.md
source_hash: "0ecd4eed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\rho = 1$ olan kuyruk da $\rho < 1$ olan kuyruk da kalıcıdır. Birincisinde $x$'in sürüklenmesi $0$'dır, ikincisinde ise negatif bir sabittir. Sonlu bir kümeye doğru sabit bir çekim, ona ulaşmak için sonlu bir ortalama zaman ve dolayısıyla bir durağan dağılım verir.

::: theorem thm:drift-foster (Foster ölçütü) {lean="none: this library has the bound for the minimal solution, but not the positive recurrence"}
$F \subseteq S$ sonlu ve boş olmayan bir küme, $V : S \to [0, \infty)$ ve $\varepsilon > 0$ olsun ve şunu varsayın:
$$ PV(x) \le V(x) - \varepsilon \quad (x \notin F) , \qquad PV(x) < \infty \quad (x \in F) . $$ {#eq:drift-foster}
O zaman her $x \in S$ için $\mathbb{E}_x[\tau_F] \le V(x) / \varepsilon$'dur. $P$ indirgenemez ise pozitif kalıcıdır.
:::

::: proof
Plan: @thm:drift-minimal-solution, $F$'ye ulaşma zamanını sınırlar; sonra zinciri, sonlu bir küme olan $F$'ye yaptığı ziyaretlerde izleriz.

Adım 1: sınır. $w = V/\varepsilon$ fonksiyonu $F$ üzerinde $w \ge 0$ ve $F$ dışında $w \ge 1 + Pw$ koşullarını sağlar. $c = 1$ ve $\varphi = 0$ ile @thm:drift-minimal-solution gereğince $w(x) \ge \mathbb{E}_x[\tau_F]$'dir. Bu adım indirgenemezliği kullanmaz.

Adım 2: $F$'ye dönüş. $\sigma_0 = 0$ olsun ve $\sigma_{j+1}$, $\sigma_j$'den sonra zincirin $F$'de olduğu ilk an olsun. $x \in F$ için $1$ anındaki Markov özelliği şunu verir:
$$ \mathbb{E}_x[\sigma_1] = 1 + \sum_y P(x, y) \, \mathbb{E}_y[\tau_F] \le 1 + \frac{PV(x)}{\varepsilon} \le B , \qquad B = 1 + \frac1\varepsilon \max_F PV < \infty . $$
Demek ki $F$'deki bir başlangıçtan bütün $\sigma_j$'ler hemen hemen kesin olarak sonludur.

Adım 3: tek bir duruma dönüş. Şimdi $P$ indirgenemez olsun ve $F$'de başlayın. Güçlü Markov özelliği gereğince $Y_j = X_{\sigma_j}$, sonlu $F$ kümesi üzerinde bir Markov zinciridir. Bu zincir indirgenemezdir: $x, y \in F$ için $X$ zincirinin $x$'ten $y$'ye pozitif olasılıklı bir yolu vardır ve bu yolun $F$'deki durumları $Y$'nin bir yoludur. $a \in F$'yi sabitleyin ve $\kappa = \inf\{j \ge 1 : Y_j = a\}$ olsun. Sonlu ve indirgenemez bir zincirin ortalama dönüş zamanları sonludur (@thm:stationary-exists-unique), dolayısıyla $\mathbb{E}_a[\kappa] < \infty$'dur.

$a$'ya dönüş zamanı $\tau_a^+ = \sigma_\kappa = \sum_{j \ge 0} (\sigma_{j+1} - \sigma_j) \mathbf{1}_{\{\kappa > j\}}$'dir. $\{\kappa > j\}$ olayı $\sigma_j$ anında bilinir. $\sigma_j$'deki güçlü Markov özelliği ve Adım 2 gereğince
$$ \mathbb{E}_a[\tau_a^+] = \sum_{j=0}^{\infty} \mathbb{E}_a\big[ \mathbf{1}_{\{\kappa > j\}} \, \mathbb{E}_{Y_j}[\sigma_1] \big] \le B \sum_{j=0}^{\infty} \mathbb{P}_a(\kappa > j) = B \, \mathbb{E}_a[\kappa] < \infty . $$ {#eq:drift-foster-return}
Demek ki $a$ pozitif kalıcıdır ve @thm:cmc-positive-recurrence gereğince her durum pozitif kalıcıdır.
:::

Bu teoreme **Foster-Lyapunov ölçütü** (Foster-Lyapunov criterion) denir ve @eq:drift-foster onun sürüklenme koşuludur. İndirgenemezliğe yalnızca Adım 3'ün ihtiyacı vardır. $\{0, \ldots, 20\}$ üzerinde, iki uçta da duran bir yürüyüş, $F = \{0, 20\}$ ve $V(x) = \mathbb{E}_x[\tau_F]$ ile @eq:drift-foster koşulunu sağlar ve iki kalıcı sınıfı vardır. @exr:drift-reducible bu hâli ele alır.

## Kuyruk

::: corollary cor:drift-queue (Kuyruk ancak ve ancak yük birin altındaysa kararlıdır) {lean="none: the proof needs the positive recurrence part of the Foster criterion, which is not in Lean yet"}
@eq:drift-queue kuyruğu $\rho < 1$ için pozitif kalıcı, $\rho = 1$ için sıfır kalıcı, $\rho > 1$ için geçicidir. $\rho < 1$ için
$$ \mathbb{E}_x[\tau_0] = \frac{x}{1 - \rho} \ (x \ge 0) , \qquad m_0 = \frac{1}{1 - \rho} , \qquad \pi(0) = 1 - \rho . $$ {#eq:drift-queue-empty}
:::

::: proof
$\rho < 1$ olsun. @eq:drift-queue-x gereğince $V(x) = x$ fonksiyonu, $F = \{0\}$ ve $\varepsilon = 1 - \rho$ ile @eq:drift-foster koşulunu sağlar ve $PV(0) = \rho$'dur. Demek ki kuyruk pozitif kalıcıdır ve $\mathbb{E}_x[\tau_0] \le x/(1 - \rho) < \infty$'dur. $\mathbb{P}_x$ altında $X_{\tau_0} = 0 = x + \sum_{i \le \tau_0} (A_i - 1)$'dir, çünkü sıra bir adımda en çok $1$ azalır ve $\tau_0$'dan önce boş değildir. Wald özdeşliği (@thm:mart-wald) $-x = (\rho - 1) \, \mathbb{E}_x[\tau_0]$ verir; bu, birinci formüldür. O zaman $1$ anındaki Markov özelliği gereğince $m_0 = 1 + \mathbb{E}[A_1]/(1 - \rho) = 1/(1 - \rho)$ ve @eq:cmc-kac gereğince $\pi(0) = 1/m_0$ olur.

$\rho = 1$ olsun. @ex:drift-recurrent-walks gereğince kuyruk kalıcıdır. Pozitif kalıcı olsaydı $m_0 = 1 + \sum_y P(0, y) \, \mathbb{E}_y[\tau_0]$ sonlu olurdu. Kuyruk $0$'dan ayrıldığı için $P(0, y) > 0$ olan bir $y \ge 1$ vardır ve $\mathbb{E}_y[\tau_0]$ sonlu olurdu. Wald özdeşliği $-y = 0 \cdot \mathbb{E}_y[\tau_0]$ verirdi; bu yanlıştır. $\rho > 1$ için kuyruk @eq:drift-queue-below gereğince geçicidir.
:::

İspat, Poisson dağılımını değil, yalnızca $A_1$'in ortalamasını ve indirgenemezliği kullanır. $V(x) = x$ için @thm:drift-foster teoreminin sınırı bir eşitliktir, çünkü sıra $0$'ın üzerinden atlayamaz. @fig:drift-foster içindeki resimde ikinci bir seçim olan $V(x) = x^2$'yi de görürüz. Daha büyük bir $F$ kümesine ihtiyaç duyar ve Kısım 3.7'nin gösterdiği gibi daha fazla bilgi verir.

::: figure fig:drift-foster {fig=p4-drift-foster width=1.0 panels=2}
$\rho = 0.8$ olan kuyruk için iki fonksiyonun sürüklenmesi. (a) $V(x) = x$ için her $x \ge 1$'de $\rho - 1 = -0.2$'dir ve $F = \{0\}$ boyalıdır. (b) $V(x) = x^2$ için $x \ge 1$'de $0.84 - 0.4 x$'tir; bu, boyalı $F = \{0, \ldots, 4\}$ kümesinin dışında en çok $-1$'dir.
:::

::: example ex:drift-simulated-empty (Boşalma zamanı, simülasyonla)
Go fonksiyonu `MeanTimeToEmpty`, kuyruğu $x$'ten boşalana kadar çalıştırır. $\rho = 0.5$ için $x = 10$'dan başlayınca kesin ortalama $20$'dir ve $1$ tohumuyla $10^5$ çalıştırma, $0.020$ standart hatasıyla $19.994$ verir. $\rho = 0.8$ için $10$'dan başlayınca kesin ortalama $50$'dir ve $2$ tohumuyla $10^5$ çalıştırma, $0.10$ standart hatasıyla $50.13$ verir. @fig:drift-bound ikisini daha çok değer için karşılaştırır.
:::

::: figure fig:drift-bound {fig=p4-drift-bound width=1.0}
$x$ müşteriden başlayınca kuyruğun ortalama boşalma zamanı. Doğrular $x/(1 - \rho)$ kesin değerleridir ve her nokta, numpy tohumu $13$ ile $2000$ çalıştırmanın ortalamasıdır. Yük bire yakınken zaman hızla büyür: $\rho = 0.8$'den $\rho = 0.9$'a iki katına çıkar.
:::

@thm:drift-foster teoreminde $V$ fonksiyonunun sonsuza ıraksaması gerekmez. @exr:cmc-dry-counter alıştırmasındaki, son yağışlı günden beri geçen kuru günleri sayan zincirde, her kuru günün ardından $a = 269/2148$ olasılıkla yağışlı bir gün gelir. $V(0) = 0$ ve $k \ge 1$ için $V(k) = 1/a$ olsun. O zaman $k \ge 1$ için $PV(k) = (1 - a)/a = V(k) - 1$'dir. Demek ki her $k \ge 1$'den başlayınca bir sonraki yağışlı güne kadar geçen ortalama zaman en çok $1/a \approx 7.985$ gündür ve bu zaman gerçekte $1/a$'ya eşittir.

::: pitfall pit:drift-finite-on-f (F üzerindeki koşul)
$\mathbb{N}$ üzerinde bir zincir $x \ge 1$'den $x - 1$'e, $0$'dan ise $b_k > 0$ olasılıkla $k \ge 1$'e gitsin. $V(x) = x$ fonksiyonunun sürüklenmesi $F = \{0\}$ dışında $-1$'dir. Ama $\sum_k k b_k = \infty$ ise $PV(0) = \infty$'dur ve @eq:drift-foster $0$'da bozulur. Bu hâlde $m_0 = 1 + \sum_k k b_k = \infty$'dur. Zincir, her durumdan sonlu bir ortalama zamanda aşağı indiği hâlde, sıfır kalıcıdır.
:::

## Karşıtı

::: proposition prop:drift-foster-converse (Bir sürüklenme fonksiyonu her zaman vardır) {lean="none: the proof rests on recurrence theory for chains, which is not in Lean yet"}
$P$ indirgenemez ve pozitif kalıcı olsun ve $F \subseteq S$ sonlu ve boş olmayan bir küme olsun. O zaman $V(x) = \mathbb{E}_x[\tau_F]$ sonludur ve $\varepsilon = 1$ ile @eq:drift-foster koşulunu, $F$ dışında eşitlikle, sağlar.
:::

::: proof
$a \in F$'yi ve $x \ne a$'yı sabitleyin. $a$'dan $x$'e pozitif olasılıklı en kısa bir yol $a$'ya geri gelmez, dolayısıyla $\delta = \mathbb{P}_a(\tau_x < \tau_a^+) > 0$'dır. $\tau_x$'ten sonra zincirin daha $a$'ya ulaşma zamanına ihtiyacı vardır. Güçlü Markov özelliği gereğince $m_a \ge \delta \, \mathbb{E}_x[\tau_a]$'dır, dolayısıyla $\mathbb{E}_x[\tau_F] \le \mathbb{E}_x[\tau_a] < \infty$'dur. $c = 1$ ve $\varphi = 0$ ile @eq:drift-system gereğince $F$ dışında $V = 1 + PV$'dir. $x \in F$ için $F$'ye ilk dönüş zamanının ortalaması $1 + PV(x)$'tir ve bu dönüş, $x$'e dönüşten sonra değildir. Demek ki $PV(x) \le m_x - 1 < \infty$'dur.
:::

Demek ki indirgenemez bir zincir ancak ve ancak bir $V$ @eq:drift-foster koşulunu sağlıyorsa pozitif kalıcıdır. Önerme, $V$'yi bulmaya az yardım eder, çünkü $\mathbb{E}_x[\tau_F]$ bilmediğimiz şeyin kendisidir. Uygulamada $x$, $x^2$, $\log x$ ya da $z^x$ gibi basit fonksiyonları deneriz.

::: check chk:drift-foster
1. $p < \frac12$ olan yansıtılmış yürüyüş için, $\mathbb{E}_x[\tau_0]$'ı sınırlamak üzere $V(x) = x$ kullanın.
2. Hangi $c$ için $V(x) = x^2$, @prop:drift-birth-death önermesindeki yürüyüşün pozitif kalıcı olduğunu ispatlar?
3. Bir kuyruğun yükü $\rho = 0.95$'tir. $50$ müşterilik bir sıranın boşalması ortalama ne kadar sürer?
:::
