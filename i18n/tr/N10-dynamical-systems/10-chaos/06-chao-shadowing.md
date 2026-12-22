---
title: Gölgeleme
source: content/N10-dynamical-systems/10-chaos/06-chao-shadowing.md
source_hash: "deaf522d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar her adımda yaklaşık $10^{-16}$ kadar hata yapar ve @fig:chao-sensitive içindeki resmin gösterdiği gibi $L$'nin hesaplanan yörüngesinin yaklaşık $53$ adım sonra başlangıç noktasının gerçek yörüngesiyle hiçbir ilgisi kalmaz. @fig:chao-henon-zoom gibi resimler milyonlarca adımdan gelir. Bu resimler neden doğru bir şey göstersin? Cevap şudur: hesaplanan yörünge, başka bir başlangıç noktasından çıkan bir gerçek yörüngeye yakın kalır.

::: definition def:chao-pseudo-orbit (Sözde yörünge ve gölgeleme)
$f$ bir metrik uzayın dönüşümü olsun ve $\delta > 0$ olsun. Sonlu ya da sonsuz bir $(y_k)$ dizisi, her $k$ için $d(f(y_k), y_{k+1}) \le \delta$ ise bu diziye bir $\delta$-**sözde yörünge** (pseudo-orbit) denir. Her $k$ için $d(f^k(x), y_k) \le \varepsilon$ ise $x$ noktası bu diziyi $\varepsilon$-gölgeler. Her $\varepsilon > 0$ için, her $\delta$-sözde yörüngenin bir nokta tarafından $\varepsilon$-gölgelendiği bir $\delta > 0$ varsa, $f$ dönüşümünün **gölgeleme** (shadowing) özelliği vardır.
:::

Kedi dönüşümü için gölgeleyen yörünge açıkça yazılabilir. $\lambda = \frac{3 + \sqrt5}{2}$ olsun ve $e_u$ ile $e_s$, @eq:sst-cat-matrix içindeki simetrik $A$ matrisinin $\lambda$ ve $\lambda^{-1}$ için birim özvektörleri olsun. Bu vektörler ortogonaldir.

::: theorem thm:chao-shadowing (Kedi dönüşümü için gölgeleme)
$f_A$, $T^2$ üzerinde @prop:sst-expansive içindeki uzaklıkla verilen kedi dönüşümü olsun ve $\delta > 0$ olsun. Her $\delta$-sözde yörünge $(y_k)_{0 \le k \le N}$, bir nokta tarafından $\sqrt3\,\delta$-gölgelenir. Bütün $k \in \mathbb{Z}$ ile indislenen sözde yörüngeler için de aynısı geçerlidir ve $\sqrt3\,\delta \le \frac18$ ise gölgeleyen nokta bu durumda tektir.
:::

::: proof
$y_0$ için bir $\tilde y_0 \in \mathbb{R}^2$ yükseltmesi seçin, sonra $\tilde y_{k+1} = A \tilde y_k + e_k$ olacak biçimde $\tilde y_{k+1}$ yükseltmelerini birer birer seçin. Burada $|e_k| = d(f_A(y_k), y_{k+1}) \le \delta$ olur. $\mathbb{Z}$ ile indislenen bir sözde yörünge için yükseltmeleri $\tilde y_0$'dan geriye doğru aynı biçimde seçin. Sonlu bir sözde yörünge için $k < 0$ ve $k \ge N$ iken $e_k = 0$ alın ve diziyi $\tilde y_{k+1} = A \tilde y_k$ ile genişletin. $\tilde x_{k+1} = A \tilde x_k$ koşulunu sağlayan bir $\tilde x_k = \tilde y_k + u_k$ gerçek yörüngesi arıyoruz. Bu koşul şu demektir:
$$ u_{k+1} = A u_k - e_k . $$ {#eq:chao-shadow-u}
$u_k = u_k^u e_u + u_k^s e_s$ yazın, $e_k$ için de benzer biçimde yazın. O zaman @eq:chao-shadow-u, $u^u_{k+1} = \lambda u^u_k - e^u_k$ ve $u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$ denklemlerine ayrılır. Kararsız kısım zamanda geriye doğru, sonraki hatalardan; kararlı kısım ileriye doğru, önceki hatalardan çözülür:
$$ u^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+j} , \qquad u^s_k = -\sum_{j \ge 1} \lambda^{-(j-1)} e^s_{k-j} . $$ {#eq:chao-shadow-series}
Her iki seri de yakınsar ve yerine koyunca @eq:chao-shadow-u denkleminin sağlandığı görülür. $|e^u_k|, |e^s_k| \le \delta$ olduğundan şu eşitsizlikler geçerlidir:
$$ |u^u_k| \le \frac{\delta}{\lambda - 1} , \qquad |u^s_k| \le \frac{\lambda \delta}{\lambda - 1} , \qquad |u_k| \le \frac{\sqrt{1 + \lambda^2}}{\lambda - 1} \, \delta = \sqrt3 \, \delta , $$
Burada $\lambda - 1 = \frac{1 + \sqrt5}{2}$ ve $1 + \lambda^2 = 3\lambda = 3 (\lambda - 1)^2$ eşitliklerini kullandık. $x = \tilde x_0 + \mathbb{Z}^2$ noktası için $f_A^k(x) = \tilde x_k + \mathbb{Z}^2$ olur, dolayısıyla $d(f_A^k(x), y_k) \le |u_k| \le \sqrt3\,\delta$ olur.

$x$ ve $x'$ ikisi de $\mathbb{Z}$ ile indislenen bir sözde yörüngeyi gölgeliyorsa, her $k \in \mathbb{Z}$ için $d(f_A^k(x), f_A^k(x')) \le 2\sqrt3\,\delta \le \frac14$ olur. Bu yüzden @prop:sst-expansive gereğince $x = x'$ olur.
:::

@eq:chao-shadow-series içindeki seriler, @eq:chao-shadow-u denkleminin sınırlı olan tek çözümünü verir. Genel durumda bu çözüm, sınırlı diziler uzayında bir büzülme dönüşümünün sabit noktası olarak bulunur ve ispat başka dönüşümlere bu yolla genelleşir. @fig:chao-shadowing, büyük hatalı bir sözde yörüngeyi ve onun gölgesini gösteriyor.

::: figure fig:chao-shadowing {fig=n10-chao-shadowing panels=2 width=1.0}
(a) Kedi dönüşümünün $(0.12, 0.31)$ noktasından çıkan, rastgele hatalı (içi boş) bir $0.03$-sözde yörüngesi $y_0, \ldots, y_8$ ve onu gölgeleyen, @eq:chao-shadow-series ile verilen gerçek yörünge $x_k$ (vurgulu); her çift birleştirilmiştir. (b) @thm:chao-shadowing içindeki $\sqrt3\,\delta$ sınırının (kesikli) altında kalan $|x_k - y_k|$ uzaklıkları ve $\delta$ (noktalı).
:::

Kedi dönüşümünün, $\delta = 10^{-16}$ yuvarlama hatasıyla hesaplanan bir yörüngesinin bir gerçek yörüngeye uzaklığı bu nedenle, adım sayısı ne olursa olsun, en çok $2 \cdot 10^{-16}$'dır. Bowen gölgeleme lemmasını her hiperbolik küme için ispatladı. Bunlar, Bölüm 9'daki, bir dönüşümün birbirini tamamlayan iki yönde düzgün biçimde uzattığı ve büzdüğü kümelerdir [@bowen1975]. $\sqrt3$ sabiti, hızlara bağlı bir sabite dönüşür.

::: pitfall pit:chao-shadow-typical
Gölgeleme, hesaplanan bir yörüngenin bir gerçek yörüngeye yakın olduğunu söyler. Gerçek yörüngenin tipik olduğunu söylemez. Bir bilgisayarın sonlu sayıda sayısı vardır, bu yüzden hesaplanan her yörünge sonunda periyodiktir ve $2^{-k}$ aralıklı bir ızgarada kedi dönüşümü noktalara bir permütasyon uygular. Lorenz ve Hénon çekicileri hiperbolik küme değildir ve onlar için gölgeleme, ispatlandığı durumlarda, yörüngenin sonlu parçaları için ve bilgisayar yardımıyla ispatlanmıştır.
:::

::: check chk:chao-shadowing
1. @eq:chao-shadow-series içindeki serilerin $u^u_{k+1} = \lambda u^u_k - e^u_k$ ve $u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$ denklemlerini sağladığını kontrol edin.
2. Kedi dönüşümünün bir $\delta$-sözde yörüngesinde her $k$ için $e_k = \delta e_u$ olsun. Gölgeleyen yörüngeyi ve $|u_k|$ değerini bulun.
3. İspat neden kararsız kısmı ileriye doğru değil de zamanda geriye doğru çözüyor?
:::
