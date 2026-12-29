---
title: Huber teoremi
source: content/P7-mathematical-statistics/05-m-estimators/09-mzes-huber.md
source_hash: "5c5c4895"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verinin $\varepsilon$ kadarlık bir payı yanlışsa hangi denklem en iyisidir? Peter Huber bunu 1964'te cevapladı [@huber1964].

## Oyun

$Y_i$'ler bağımsız ve dağılımları $F$ olmak üzere $X_i = \theta_0 + Y_i$ olsun. Ölçek bilinmektedir. Normal dağılımın $\varepsilon \in (0, 1)$ paylı **kirlenme komşuluğu** (contamination neighbourhood) şudur:
$$ \mathcal{P}_\varepsilon = \{ (1 - \varepsilon) \Phi + \varepsilon G : G \text{ dağılımdır, uzayı } \mathbb{R}, \text{ simetri merkezi } 0 \} . $$ {#eq:mzes-neighbourhood}
$N(0, 1)$ dağılımı için de $\Phi$ yazarız. İstatistikçi ölçülebilir bir $\psi$ tek fonksiyonu seçer ve $\sum_i \psi(X_i - \theta) = 0$ denklemini çözer. Sonra doğa $G$'yi seçer. $\lambda_F(s) = E_F \, \psi(Y - s)$ olmak üzere bedel şudur:
$$ v(\psi, F) = \frac{E_F \, \psi(Y)^2}{\lambda_F'(0)^2} , $$ {#eq:mzes-price}
$E_F \psi^2 = \infty$ ise ya da $\lambda_F'(0)$ yoksa ya da $0$ ise $v(\psi, F) = \infty$'dur. @thm:mzes-asymptotic-normal ya da @thm:mzes-convex-normal teoreminin 2. maddesi uygulanabildiğinde bu, limit dağılımının varyansıdır.

::: theorem thm:mzes-huber-minimax (Huber) {lean="none: Mathlib has no asymptotic theory of estimators"}
$\psi_k(y) = \max(-k, \min(k, y))$ olsun; burada $k > 0$ şu denklemin tek çözümüdür:
$$ \frac{2 \varphi_0(k)}{k} - 2 \Phi(-k) = \frac{\varepsilon}{1 - \varepsilon} . $$ {#eq:mzes-huber-k}
$I_0 = (1 - \varepsilon)(2 \Phi(k) - 1)$ olsun. O zaman öyle bir $F_0 \in \mathcal{P}_\varepsilon$ dağılımı vardır ki bütün ölçülebilir $\psi$ tek fonksiyonları ve bütün $F \in \mathcal{P}_\varepsilon$ için şu sağlanır:
$$ v(\psi_k, F) \le v(\psi_k, F_0) = \frac{1}{I_0} \le v(\psi, F_0) . $$ {#eq:mzes-saddle}
Demek ki $\psi_k$, bütün $\psi$ tek fonksiyonları arasında en büyük bedeli $\sup_F v(\psi, F)$ en küçük olandır. $F_0$ dağılımının yoğunluğu şudur:
$$ f_0(y) = \begin{cases} (1 - \varepsilon) \varphi_0(y) , & \lvert y \rvert \le k , \\ (1 - \varepsilon) \varphi_0(k) \, e^{-k (\lvert y \rvert - k)} , & \lvert y \rvert > k . \end{cases} $$ {#eq:mzes-least-favorable}
:::

Bu, **Huber'in minimaks teoremi**dir (Huber's minimax theorem) ve @fig:mzes-least-favorable $f_0$'ı gösterir. İspatın dört adımı vardır:

1. $k$ için olan denklem $f_0$'ı bir yoğunluk yapar ve $F_0$ komşuluktadır.
2. $F_0$'ın skoru $\psi_k$'dir ve ikinci momenti $I_0$'dır.
3. Cauchy-Schwarz eşitsizliği gereğince $F_0$'da hiçbir $\psi$ bu skordan daha iyi değildir.
4. $\psi_k$ için komşuluğun hiçbir dağılımı $F_0$'dan daha kötü değildir.

::: proof
*Adım 1.* @eq:mzes-huber-k denkleminin sol tarafının türevi $-2 \varphi_0(k)/k^2 < 0$'dır ve sol taraf $\infty$'dan $0$'a iner. Demek ki tam olarak bir çözüm vardır. $f_0$'ın integrali $(1 - \varepsilon) \big( 2 \Phi(k) - 1 + 2 \varphi_0(k)/k \big)$'dir ve @eq:mzes-huber-k gereğince bu $1$'dir. $\lvert y \rvert > k$ için $f_0$'ın $(1 - \varepsilon) \varphi_0$'a oranı $\exp(\frac12 (\lvert y \rvert - k)^2) \ge 1$'dir. Demek ki $f_0 = (1 - \varepsilon) \varphi_0 + \varepsilon g_0$'dır; burada $g_0 \ge 0$ simetriktir, integrali $1$'dir ve $[-k, k]$ üzerinde $0$'dır.

*Adım 2.* $\lvert y \rvert \ne k$ için $-(\ln f_0)' = \psi_k$'dir. Standart normal bir $Z$ için kısmi integrasyon $E \min(Z^2, k^2) = 2 \Phi(k) - 1 - 2 k \varphi_0(k) + 2 k^2 \Phi(-k)$ verir. Demek ki $E_{F_0} \psi_k^2 = (1 - \varepsilon) E \min(Z^2, k^2) + \varepsilon k^2 = I_0$'dır, çünkü $k^2$'li terimler birbirini götürür: $(1 - \varepsilon) (2 k \varphi_0(k) - 2 k^2 \Phi(-k)) = \varepsilon k^2$ yine @eq:mzes-huber-k denklemidir.

*Adım 3.* $E_{F_0} \psi^2 < \infty$ olsun, çünkü öteki durumda bedel $\infty$'dur. $\lambda_{F_0}(s) = \int \psi(y) f_0(y + s) \, dy$'dir. $\ln f_0$ fonksiyonunun eğimleri $-k$ ile $k$ arasındadır, dolayısıyla $\lvert f_0(y + s) - f_0(y) \rvert \le (e^{k \lvert s \rvert} - 1) f_0(y)$ olur. Baskın yakınsaklıkla $\lambda_{F_0}'(0) = \int \psi f_0' \, dy = - E_{F_0} (\psi \psi_k)$ elde edilir. Cauchy-Schwarz eşitsizliği gereğince $\lambda_{F_0}'(0)^2 \le E_{F_0} \psi^2 \cdot I_0$'dır. Demek ki $v(\psi, F_0) \ge 1/I_0$'dır ve $\psi = \psi_k$ için eşitlik vardır.

*Adım 4.* $F = (1 - \varepsilon) \Phi + \varepsilon G$ olsun. $\psi_k$ fonksiyonunun $\pm k$'de köşeleri vardır. $F$'nin orada kütlesi varsa, $\lambda_F$'nin $0$'daki sağ ve sol türevleri $-F((-k, k])$ ve $-F([-k, k))$'dir. Simetriden bunlar eşittir, dolayısıyla $-\lambda_F'(0) \ge F((-k, k)) \ge (1 - \varepsilon)(2 \Phi(k) - 1) = I_0$ olur. Ayrıca $E_F \psi_k^2 \le (1 - \varepsilon) E \min(Z^2, k^2) + \varepsilon k^2 = I_0$'dır. Dolayısıyla $v(\psi_k, F) \le I_0 / I_0^2 = 1/I_0$'dır.

*Sonuç.* Her $\psi$ için $\sup_F v(\psi, F) \ge v(\psi, F_0) \ge 1/I_0 = \sup_F v(\psi_k, F)$ elde ederiz.
:::

Adım 4'te, $G([-k, k]) = 0$ ise iki sınıra da ulaşılır. Demek ki $[-k, k]$ dışındaki bütün kirlenmelar, yakın ya da uzak, Huber kestiricisi için eşit derecede kötüdür.

::: figure fig:mzes-least-favorable {fig=p7-mzes-least-favorable width=0.8}
$\varepsilon = 0.1$ için en elverişsiz $f_0$ yoğunluğu (düz çizgi) ve $N(0, 1)$'in yoğunluğu (kesikli), logaritmik ölçekte. $\pm k = \pm 1.140$'taki işaretlerin arasında düz çizgili eğri, kesikli eğrinin $0.9$ katıdır. Dışarıda, bu ölçekte bir doğrudur.
:::

::: example ex:mzes-huber-table (Korumanın bedeli)
Tablo $k$'yi ve en büyük varyans olan $1/I_0$'ı verir. $F$'nin $0$'da sürekli bir $f$ yoğunluğu varsa ortancanın bedeli $1/(4 f(0)^2)$'dir ve bu en çok $\frac{\pi}{2 (1 - \varepsilon)^2}$'dir. Son sütun, yalnızca bu $F$'ler üzerinden supremumdur.

| $\varepsilon$ | $k$ | Huber | Ortanca |
| --- | --- | --- | --- |
| $0.01$ | $1.945$ | $1.065$ | $1.603$ |
| $0.05$ | $1.398$ | $1.256$ | $1.740$ |
| $0.1$ | $1.140$ | $1.490$ | $1.939$ |
| $0.2$ | $0.862$ | $2.046$ | $2.454$ |

Ortalama için en büyük varyans $\infty$'dur. Olağan $k = 1.345$ kesme değerinin normal dağılımdaki varyansı $1/0.950 = 1.053$'tür ve $\varepsilon = 0.1$ için en büyük varyansı $1.501$'dir; bu, en küçük değer olan $1.490$'a yakındır.
:::

::: pitfall pit:mzes-symmetric (Teorem simetri gerektirir)
Yanlış değerler bir yandaysa hedefin kendisi kayar ve büyük $n$ için bu yanlılık her varyanstan daha kötüdür. $G$'nin herhangi bir dağılım olabildiği komşulukta, veriyle birlikte kayan bütün kestiriciler arasında en büyük yanlılığı en küçük olan ortancadır. $\varepsilon = 0.1$ için bu $0.140$'tır (@exr:mzes-median-bias).
:::

::: check chk:mzes-huber
1. $\varepsilon \to 0$ ve $\varepsilon \to 1$ için $k$'ye ve $\psi_k / k$'ye ne olur?
2. $f_0$ neden her yerde $(1 - \varepsilon) \varphi_0$'ın üzerinde ya da ona eşit olmalıdır?
3. $\varepsilon = 0.1$ olsun ve $G$'nin $\pm 100$ noktalarının her birinde $\frac12$ kütlesi olsun. $\psi_k$'nin ve ortalamanın bedelleri nedir?
:::
