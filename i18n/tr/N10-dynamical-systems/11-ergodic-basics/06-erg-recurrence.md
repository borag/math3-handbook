---
title: Tekrarlama
source: content/N10-dynamical-systems/11-ergodic-basics/06-erg-recurrence.md
source_hash: "c178c37c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortalamalar, bir yörüngenin bir bölgeyi ne sıklıkla ziyaret ettiğini sorar. Daha kaba bir soru, yörüngenin hiç geri dönüp dönmediğini sorar. @fig:erg-recurrence, $\mathbb{R}^2/\mathbb{Z}^2$ simidinin $(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$ dönmesini $(0, 0)$ noktasından başlayarak izliyor. Başlangıca olan uzaklık, $n \le 5000$ için $n = 1, 3, 7, 19, 22, 34, 41, 1183, 1463, 2646, 4109$ değerlerinde yeni bir rekor kırar. Rekor, $n = 41$ için $0.0223$ değerinden $n = 4109$ için $0.0048$ değerine düşer.

::: figure fig:erg-recurrence {fig=n10-erg-recurrence panels=2 width=1.0}
$(0, 0)$ noktasının simit üzerindeki $(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$ dönüşümü altındaki yörüngesi, merkezi başlangıç noktası olan $(-\frac12, \frac12]^2$ karesi olarak çizilmiştir. (a)~İlk $50$ nokta; şimdiye kadarki en yakın dönüşler işaretlenmiştir. (b)~Başlangıç noktası çevresindeki kenarı $0.06$ olan kare ve yörüngenin $n \le 5000$ için bu karenin içinde kalan $16$ noktası; $41, 1183, 1463, 2646, 4109$ rekorları etiketlenmiştir.
:::

::: definition def:erg-recurrent (Tekrarlayan nokta)
$x \in \omega(x)$ olduğunda, yani bir $n_i \to \infty$ dizisi için $f^{n_i}(x) \to x$ olduğunda, $x$ noktasına $f$'nin **tekrarlayan nokta**sı (recurrent point) denir.
:::

Periyodik noktalar tekrarlayandır; bir irrasyonel dönmenin her noktası da öyledir. @fig:erg-two-integrals içindeki $S$ dönüşümü için yalnızca üç sabit nokta tekrarlayandır: diğer her yörünge başlangıcından ayrılır ve $0$'a ya da $1$'e yakınsar. İkiye katlama dönüşümünde yoğun yörüngeli noktalar tekrarlayandır (@prop:symb-dense-orbit ile karşılaştırın). Tekrarlayan noktalar, daha küçültülemeyen kümelerden gelir.

::: definition def:erg-minimal-set (Minimal küme)
Bir $M \subseteq X$ kümesi boş olmayan, kapalı ve değişmez, yani $f(M) \subseteq M$ ise ve $M$'nin hiçbir öz alt kümesi bu üç özelliğin hepsini taşımıyorsa, $M$'ye $f$'nin bir **minimal küme**si (minimal set) denir.
:::

::: proposition prop:erg-minimal-exists (Minimal kümeler vardır)
$X$'in boş olmayan her kapalı değişmez $Y$ alt kümesi bir minimal küme içerir. $M$ bir minimal küme ise her $x \in M$ için $\omega(x) = M$ olur; yani $M$'nin her noktasının yörüngesi $M$ içinde yoğundur.
:::

::: proof
$\mathcal{F}$, $Y$'nin boş olmayan kapalı değişmez alt kümelerinin ters kapsama ile sıralanmış ailesi olsun. $\mathcal{F}$ içindeki bir $\mathcal{C}$ zinciri sonlu kesişim özelliğini sağlar, çünkü zincirin herhangi sonlu sayıda kümesi iç içedir. $X$ kompakt olduğundan $\mathcal{C}$'nin kesişimi boş değildir. Bu kesişim kapalı ve değişmezdir, dolayısıyla $\mathcal{F}$ içinde $\mathcal{C}$ için bir sınırdır. Zorn lemması (@thm:fld-zorn) gereğince $\mathcal{F}$'nin bu sıralamaya göre bir maksimal elemanı vardır ve bu eleman bir minimal kümedir.

$x \in M$ olsun. $x$'in yörüngesi kapalı $M$ kümesinde kalır, bu yüzden $\omega(x) \subseteq M$ olur. @eq:orb-omega-intersection yanındaki gözleme göre $\omega(x)$ boş değildir, kapalıdır ve değişmezdir. O hâlde $\omega(x) = M$ olur.
:::

::: theorem thm:erg-birkhoff-recurrence (Birkhoff tekrarlama teoremi)
Kompakt bir metrik uzayın sürekli bir dönüşümünün bir tekrarlayan noktası vardır. Bir minimal kümenin her noktası tekrarlayandır.
:::

::: proof
$Y = X$ için @prop:erg-minimal-exists gereğince bir $M$ minimal kümesi vardır ve her $x \in M$ için $x \in M = \omega(x)$ olur.
:::

Teorem, bir dönüşün ne kadar süreceği hakkında bir şey söylemez: @fig:erg-recurrence içinde $41$'den sonraki rekor ancak $1183$'te gelir.

::: proposition prop:erg-minimal-rotation (Dönmelerin ve kaydırmanın minimal kümeleri)
1. İrrasyonel $\alpha$ için $R_\alpha$'nın tek minimal kümesi çemberin tamamıdır.
2. $\alpha = p/q$ için $R_\alpha$'nın minimal kümeleri periyodik yörüngeleridir.
3. $\{0, 1\}^{\mathbb{N}}$ üzerindeki $\sigma$ kaydırmasının her periyodik yörüngesi bir minimal kümedir, uzayın tamamı ise değildir.
:::

::: proof
1. Boş olmayan kapalı değişmez bir küme, noktalarından birinin yörüngesini içerir. Bu yörünge @thm:orb-irrational-rotation gereğince yoğundur, dolayısıyla küme çemberdir.
2. ve 3. Periyodik bir yörünge sonludur, yani kapalıdır, ve değişmezdir. Noktalarından birini içeren her değişmez alt küme hepsini içerir. Bu yüzden minimaldir. $R_{p/q}$ için her nokta periyodiktir ve bir minimal küme bir yörünge içerir, yani o yörüngenin kendisidir. Tam kaydırma, $000\ldots$ sabit noktasını içerir; bu, daha küçük bir kapalı değişmez kümedir.
:::

Kaydırmanın sonsuz minimal kümeleri de vardır; örneğin irrasyonel $\alpha \in (0, 1)$ için $c_n = \lfloor (n + 1)\alpha \rfloor - \lfloor n\alpha \rfloor$ dizisinin yörünge kapanışı bunlardan biridir. Yoğun yörüngeli bir nokta tekrarlayandır, ama yörünge kapanışı olan uzayın tamamı minimal değildir.

@fig:erg-minimal, dönme sayısı $\frac13$ olan bir çember homeomorfizmasını gösteriyor. Yükseltmesi $F(x) = x + \frac13 + 0.03 \sin 6\pi x$ için $F' \ge 1 - 0.18\pi = 0.4345$ olur. $\{0, \frac13, \frac23\}$ yörüngesinin çarpanı $(1 + 0.18\pi)^3 = 3.837$ olup iter, $\{\frac16, \frac12, \frac56\}$ yörüngesinin çarpanı ise $(1 - 0.18\pi)^3 = 0.0820$ olup çeker. $F^3 - 1$ grafiği köşegenle yalnızca bu altı noktada kesişir. Diğer her yörünge çeken çevrime yakınsar (@prop:rotn-rational-limit) ve $0.02$ noktasının yörüngesinin ona uzaklığı $30$ adım sonra $10^{-6}$'dan azdır. Demek ki minimal kümeler iki çevrimdir ve tekrarlayan noktalar bunların altı noktasıdır.

::: figure fig:erg-minimal {fig=n10-erg-minimal panels=2 width=1.0}
$f(x) = x + \frac13 + 0.03 \sin 6\pi x \bmod 1$ çember homeomorfizması. (a)~$x$'e karşı $F^3(x) - 1$ ve köşegen; iki çevrimin altı noktasında kesişirler. (b)~İten $\{0, \frac13, \frac23\}$ çevrimi, çeken $\{\frac16, \frac12, \frac56\}$ çevrimi ve $0.02$ noktasının yörüngesi ile çember.
:::

Rastgele yürüyüşler de geri döner ve burada ortalama dönüş süresi için bir formül vardır. $P$, $\mathbf{q}$ durağan durumlu (@def:steady-state) düzenli bir zincir (@def:regular-chain) olsun. Kac lemması, $i$ durumundan başlayan bir zincirin $i$ durumuna, ortalaması $1/q_i$ olan rastgele bir süre sonra döndüğünü söyler. @ex:mk-two-state içindeki iki durumlu zincir için, $\mathbf{q} = (b, a)/(a + b)$ iken, ilk duruma ortalama dönüş süresi $1 + a/b$'dir (@exr:erg-kac-two-state). Seyrek durumlara dönmek uzun sürer, hem de tam orantılı olarak.

::: check chk:erg-recurrence
1. $[0, 1]$ aralığının $x \mapsto x^2$ dönüşümünün minimal kümelerini ve tekrarlayan noktalarını bulun.
2. $\{0\} \cup \{1/n : n \ge 1\}$ kümesi, kendisinden kendisine herhangi bir sürekli dönüşümün minimal kümesi olabilir mi?
3. Bağlantılı bir uzayın bir homeomorfizmasının minimal kümesinin bağlantılı olması gerekmez. Bu kısımdan bir örnek verin.
:::
