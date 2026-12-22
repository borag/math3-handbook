---
title: $L^p$ uzayının kompakt kümeleri
source: content/N6-measure/08-lp-spaces/08-lsp-compact.md
source_hash: "bc5108e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içinde bir küme, kapalı ve sınırlı olduğunda kompakttır. $L^p$ içinde bu geçerli değildir ve iki örnek bunun iki ayrı biçimde bozulduğunu gösterir. $\mathbb{R}$ üzerindeki $\mathbf{1}_{[k, k + 1]}$ tümseklerinin normu $1$'dir, ama herhangi ikisi arasındaki uzaklık $2^{1/p}$'dir, bu yüzden hiçbir alt dizi Cauchy dizisi değildir. Kütleleri sonsuza kaçar. $[0, 1]$ üzerinde $w_k(x) = \sin(2 \pi k x)$ ve başka yerde $0$ olan fonksiyonlar $[0, 1]$ içinde kalır. Ama $j \ne k$ için $\langle w_j, w_k \rangle = 0$ olur, dolayısıyla $\lVert w_j - w_k \rVert_2^2 = \lVert w_j \rVert_2^2 + \lVert w_k \rVert_2^2 = 1$ bulunur ve yine hiçbir alt dizi yakınsamaz. Bu fonksiyonlar gitgide daha hızlı salınır.

## Düzgün koşullar

Küçük bir öteleme, $L^p$ içinde fonksiyonların her birini tek başına az değiştirir (@prop:lsp-translation). $w_k$ fonksiyonları için bu düzgün biçimde olmaz. @fig:lsp-translates içindeki resim, $\lVert \tau_h w_k - w_k \rVert_1$ değerini $h$'nin fonksiyonu olarak gösterir.

::: figure fig:lsp-translates {fig=n6-lsp-translates width=0.85}
$[0, 1]$ üzerinde $w_k(x) = \sin(2 \pi k x)$ ve $k = 1, 2, 4$ için $h \in [0, \frac12]$ boyunca $\lVert \tau_h w_k - w_k \rVert_1$ uzaklığı. Her eğri $0$'dan başlar ve $h = \frac{1}{2k}$ noktasında $\frac{4}{\pi} \approx 1.27$ değerine ulaşır. $k$ büyüdükçe bu tepe $h = 0$'a doğru kayar. Bu yüzden $|h| < \delta$ olduğunda uzaklığı tüm $k$ için küçük yapan tek bir $\delta$ yoktur.
:::

::: theorem thm:lsp-kolmogorov-riesz (Kolmogorov-Riesz teoremi)
$1 \le p < \infty$ ve $\mathcal{F} \subseteq L^p(\mathbb{R}^n)$ olsun. O zaman $\mathcal{F}$ ancak ve ancak şu koşullar sağlanırsa tümüyle sınırlıdır, yani kapanışı kompakttır:

1. $\mathcal{F}$ sınırlıdır: $\sup_{f \in \mathcal{F}} \lVert f \rVert_p < \infty$;
2. ötelemeler düzgün biçimde yakındır: $h \to 0$ iken $\sup_{f \in \mathcal{F}} \lVert \tau_h f - f \rVert_p \to 0$;
3. kuyruklar düzgün biçimde küçüktür: $R \to \infty$ iken $\sup_{f \in \mathcal{F}} \int_{|x| > R} |f|^p \to 0$.
:::

Bu, **Kolmogorov-Riesz teoremi**dir (Kolmogorov-Riesz theorem). $L^p$ tam olduğu için, sonucun iki biçimi @cor:cpt-closed-totally-bounded gereğince örtüşür. Tümsekler koşul 3'ü, $w_k$ fonksiyonları ise koşul 2'yi bozar. Üç koşulun yeterli olduğunu ispatlayacağız. Koşulların gerekli olduğunu @exr:lsp-kr-converse ispatlar.

::: proof
$\delta > 0$ olsun ve $C = \sup_{f \in \mathcal{F}} \lVert f \rVert_p$ olsun. Koşul 3 gereğince, tüm $f \in \mathcal{F}$ için $\int_{|x| > R} |f|^p < \delta^p$ olacak biçimde $R$ seçin ve $K$, $|x| \le R$ kapalı yuvarı olsun. Koşul 2 gereğince, tüm $|h| \le \varepsilon$ ve $f \in \mathcal{F}$ için $\lVert \tau_h f - f \rVert_p < \delta$ olacak biçimde $\varepsilon > 0$ seçin. $\varphi$ bir yumuşatıcı ve $q$, $p$'nin eşleniği olsun. @eq:lsp-mollify-bound gereğince tüm $f \in \mathcal{F}$ için $\lVert f * \varphi_\varepsilon - f \rVert_p \le \delta$ olur.

@prop:lsp-mollify ispatı, tüm $f \in \mathcal{F}$ ve $x$ için şunu verir:
$$ |f * \varphi_\varepsilon(x)| \le C \lVert \varphi_\varepsilon \rVert_q , \qquad |f * \varphi_\varepsilon(x + h) - f * \varphi_\varepsilon(x)| \le \lVert \tau_h f - f \rVert_p \lVert \varphi_\varepsilon \rVert_q . $$
Koşul 1 ve 2 gereğince, $K$ üzerinde $f * \varphi_\varepsilon$ fonksiyonları sınırlı ve eş süreklidir. Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince bunlar, düzgün normlu $C(K)$ içinde tümüyle sınırlı bir küme oluşturur. Öyleyse şu özelliği olan $f_1, \dots, f_N \in \mathcal{F}$ vardır: her $f \in \mathcal{F}$ için, $K$ üzerinde $|f * \varphi_\varepsilon - f_i * \varphi_\varepsilon| < \delta \, m(K)^{-1/p}$ koşulunu sağlayan bir $i$ bulunur. Bu $i$ için $f - f_i$ fonksiyonunu $K$ dışındaki ve $K$ üzerindeki parçalarına ayırın, $K$ üzerindeki parçayı da üçe bölün:
$$ \lVert f - f_i \rVert_p \le \lVert (f - f_i) \mathbf{1}_{\mathbb{R}^n \setminus K} \rVert_p + \lVert f - f * \varphi_\varepsilon \rVert_p + \lVert (f * \varphi_\varepsilon - f_i * \varphi_\varepsilon) \mathbf{1}_K \rVert_p + \lVert f_i * \varphi_\varepsilon - f_i \rVert_p . $$
Dört terim sırasıyla en çok $2\delta$, $\delta$, $\delta$ ve $\delta$'dır. Böylece $f_1, \dots, f_N$ merkezli $5 \delta$ yarıçaplı yuvarlar $\mathcal{F}$'yi örter ve $\mathcal{F}$ tümüyle sınırlıdır.
:::

İspat bütün aileye, Arzelà ile Ascoli'nin denetlediği pürüzsüz fonksiyonlarla yaklaşır. $\varphi_\varepsilon$ yerine küçük küplerdeki ortalamalar alınırsa aynı fikir, yalnızca basamak fonksiyonlarını kullanan bir ispat verir.

::: check chk:lsp-compact
1. $L^1(\mathbb{R})$ içinde $\{\mathbf{1}_{[k, k + 1]} : k \ge 1\}$ tümsekleri için üç koşuldan hangileri sağlanır?
2. $h = \frac{1}{2k}$ için $\lVert \tau_h w_k - w_k \rVert_2$ değerini, uzunluğu $\frac{1}{2k}$ olan iki uç parçayı saymadan bulun.
3. $\{\mathbf{1}_{[0, t]} : 0 \le t \le 1\}$ kümesi $L^1(\mathbb{R})$ içinde tümüyle sınırlı mıdır?
:::
