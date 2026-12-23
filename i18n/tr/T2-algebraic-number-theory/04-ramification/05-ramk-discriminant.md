---
title: "Hangi asallar dallanır"
source: content/T2-algebraic-number-theory/04-ramification/05-ramk-discriminant.md
source_hash: "daa3286c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Örneklerimizde az sayıda asal dallanır: $\mathbb{Q}(\sqrt{-5})$'te $2$ ve $5$, $\mathbb{Q}(\sqrt[3]{2})$'de $2$ ve $3$, $\mathbb{Q}(\zeta_5)$'te ise $5$. Bu cisimlerin diskriminantları $-20$, $-108$ ve $125$'tir. Bu kısımda dallanan asalların, diskriminantın bölenleri olduğunu ispatlıyoruz. Nedeni şudur: $d_K$, $p$ modülünde, $\mathcal{O}_K/p\mathcal{O}_K$ sonlu halkasının diskriminantıdır ve bu halka bir asal çarpanın tekrarlanıp tekrarlanmadığını bilir.

## Bir asal modülünde iz formu

$\omega_1, \dots, \omega_n$, $K$'nin bir tam tabanı ve $V = \mathcal{O}_K/p\mathcal{O}_K$ olsun. $\bar\omega_i$ sınıfları $V$'nin $\mathbb{F}_p$ üzerinde bir tabanıdır. $x \in V$ için $\operatorname{Tr}_V(x)$, $V$'nin $y \mapsto xy$ doğrusal dönüşümünün izi olsun. $\alpha \in \mathcal{O}_K$'nin sınıfı $x$ ise $x$ ile çarpmanın matrisi, $\alpha$ ile çarpmanın matrisinin indirgemesidir. Demek ki $\operatorname{Tr}_V(x)$, $\operatorname{Tr}(\alpha)$'nın $p$ modülündeki sınıfıdır ve şu geçerlidir:
$$ d_K \equiv \det\bigl(\operatorname{Tr}_V(\bar\omega_i\bar\omega_j)\bigr) \pmod p . $$ {#eq:ramk-disc-mod-p}
Sağ taraf, ancak ve ancak $V$ üzerindeki $(x, y) \mapsto \operatorname{Tr}_V(xy)$ bilineer formu dejenere değilse, yani hiçbir $x \neq 0$ bütün $y$'ler için $\operatorname{Tr}_V(xy) = 0$'ı sağlamıyorsa $0$ değildir.

::: theorem thm:ramk-discriminant (Dedekind'in diskriminant teoremi)
Bir $p$ asalı ancak ve ancak $p$, $d_K$'yi bölerse $K$'de dallanır. Demek ki $K$'de yalnızca sonlu sayıda asal dallanır.
:::

::: proof
$p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_g^{e_g}$ olsun.

Önce $e_i$'lerden en az birinin en az $2$ olduğunu varsayalım. O zaman $\mathfrak{p}_1 \cdots \mathfrak{p}_g$ ideali $p\mathcal{O}_K$'den kesin olarak büyüktür. Demek ki $V$'de, $\mathfrak{p}_1 \cdots \mathfrak{p}_g$'nin bir elemanının sınıfı olan bir $x \neq 0$ vardır. $m = \max e_i$ ile $x^m = 0$ olur. Her $y \in V$ için $(xy)^m = 0$ da geçerlidir, dolayısıyla $xy$ ile çarpma nilpotent bir dönüşümdür ve izi $0$'dır. O hâlde form dejeneredir ve $p \mid d_K$ olur.

Şimdi bütün $e_i$'ler $1$ olsun. Çin kalan teoremi gereğince $V$, $V_i = \mathcal{O}_K/\mathfrak{p}_i$ cisimlerinin çarpımıdır. $x = (x_1, \dots, x_g)$ ile çarpma her çarpan üzerinde ayrı ayrı etki eder, dolayısıyla şu geçerlidir:
$$ \operatorname{Tr}_V(x) = \sum_{i=1}^{g} \operatorname{Tr}_{V_i/\mathbb{F}_p}(x_i) . $$ {#eq:ramk-trace-sum}
$V$'nin, çarpanların tabanlarından oluşan bir tabanında formun matrisinin köşegeni boyunca bloklar vardır, her $V_i$ için bir tane. $\mathbb{F}_p$ sonlu cisminin sonlu bir genişlemesi ayrılabilirdir, dolayısıyla her bloğun determinantı $0$'dan farklıdır (A7, @lem:intx-trace-form). Demek ki form dejenere değildir ve $p$, $d_K$'yi bölmez. Son cümle, $d_K \neq 0$ olduğu için çıkar.
:::

::: lean thm:ramk-discriminant
:::

::: example ex:ramk-ramified (Diskriminantı okumak)
- Dedekind'in kübik cismi için $d_K = -503$'tür ve $503$ asaldır. Demek ki $503$ onun biricik dallanan asalıdır. $x^3 - x^2 - 2x - 8$ polinomunun diskriminantı $-2012$'dir ve bunun $2$ böleni dallanmaz. $a$'nın indeksi $503$ ile aralarında asaldır ve $503$ modülünde polinom $(x - 354)^2(x - 299)$'dur. Demek ki $503$'ün üstünde iki asal vardır; biri için $e = 2$, öteki için $e = 1$, ikisi için de $f = 1$'dir.
- Tek sayı olan bir $p$ asalı ile $\mathbb{Q}(\zeta_p)$'de, @eq:nrmd-cyclotomic gereğince diskriminant $\pm p^{p-2}$'dir. Demek ki $p$ biricik dallanan asaldır. $p = 5$ için olduğu gibi, $p$ modülünde $\Phi_p(x) \equiv (x - 1)^{p-1}$'dir, dolayısıyla $p$ tam dallanır. $(1 - \zeta_p^i)/(1 - \zeta_p)$ sayıları $1 \leq i < p$ için birimdir (@exr:nrmd-one-minus-zeta ile karşılaştırın) ve $p = \Phi_p(1)$, $1 - \zeta_p^i$'lerin çarpımıdır. Demek ki $(p) = (1 - \zeta_p)^{p-1}$ olur.
- Karesiz $d$ için $\mathbb{Q}(\sqrt d)$'nin dallanan asalları $d$'nin bölenleridir; $d \equiv 3 \pmod 4$ olduğunda $2$ de dallanır. Bu, @prop:ramk-quadratic ile uyuşur.
:::

Çoğu zaman $d_K$ bilinmez, yalnızca bir $a$ üretecinin $f(x)$ polinomu bilinir. @thm:nrmd-index gereğince $\operatorname{disc} f = [\mathcal{O}_K : \mathbb{Z}[a]]^2\, d_K$'dir. Demek ki $\operatorname{disc} f$'yi bölmeyen bir asal dallanmamıştır ve indeksi de bölmez. $\operatorname{disc} f$'yi tam bir kez bölen bir asal dallanır. Yalnızca karesi $\operatorname{disc} f$'yi bölen asallar daha fazla iş gerektirir.

$\mathbb{Q}$ dışında, hiçbir asalın dallanmadığı bir cisim var mıdır? Teorem gereğince bu, $d_K = \pm 1$ olan bir cismi sorar. Bölüm 5, sayılar geometrisiyle, böyle bir cisim olmadığını ispatlar. Daha büyük bir taban cismi üzerinde böyle genişlemeler vardır: $\mathbb{Q}(\sqrt{-5}, i)$, $\mathbb{Q}(\sqrt{-5})$'in derecesi $2$ olan ve içinde her asalın dallanmamış olduğu bir genişlemesidir (@exr:ramk-unramified). Sıradaki kısımdaki, bir genişlemenin diferenti bunu hemen gösterir.

::: check chk:ramk-discriminant
1. $x^3 - x - 1$'in bir kökünün cisminin diskriminantı $-23$'tür. Hangi asallar dallanır? Polinomu $23$ modülünde çarpanlarına ayırın ve $23$'ün üstündeki her asal için $e$ ve $f$'yi verin.
2. $x^4 - x - 1$ polinomunun diskriminantı $-283$'tür. Bir kökünün cisminde hangi asallar dallanır?
3. $\mathbb{Q}(\sqrt{21})$'de hangi asallar dallanır, $\mathbb{Q}(\sqrt{15})$'te hangileri?
:::
