---
title: Yön ve doğru kümeleri
source: content/N20-geometric-measure-theory/05-densities-marstrand/08-mdns-furstenberg.md
source_hash: "d4c9cfc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım yakın tarihli üç teoremi ispatsız olarak ifade eder. Yayın durumu, 24 Aralık 2026 tarihindeki kayıtlara göredir. Bu ciltteki hiçbir ispat bu teoremleri kullanmaz.

## İstisnai yönler için keskin sınır

::: theorem thm:mdns-sharp-exceptional (Keskin istisna sınırı)
$A \subset \mathbb{R}^2$ bir Borel kümesi ve $0 \le u \le \min(\dim_H A, 1)$ olsun. Bu durumda şu eşitsizlik sağlanır:
$$ \dim_H \{ \theta \in [0, \pi) : \dim_H p_\theta(A) < u \} \le \max(2u - \dim_H A, \, 0) . $$ {#eq:mdns-sharp-exceptional}
:::

Bu, Ren ve Wang'ın ön baskısındaki bir teoremdir [@renwang2023]. Onların Furstenberg kümeleri üzerine aşağıdaki teoremine ve Orponen ile Shmerkin'in yöntemlerine dayanır [@orponenshmerkin2023; @orponenshmerkin2026]. $\dim_H A > 1$ için daha eski bir sınır $\max(u + 1 - \dim_H A, 0)$ sınırıdır; [@renwang2023] bu sınırı Peres ve Schlag'a atfeder. @fig:mdns-exceptional üçünü karşılaştırır.

::: figure fig:mdns-exceptional {fig=n20-mdns-exceptional width=0.8}
$\dim_H p_\theta(A) < u$ olan yönlerin kümesinin boyutu için, $\dim_H A = \log 4/\log 3 = 1.2619$ durumunda üç üst sınır. Keskin sınır, $u = \frac12 \dim_H A = 0.6309$ değerine kadar $0$'dır.
:::

@ex:mdns-product içindeki $C \times C$ kümesini alalım. $u \le 0.6309$ için $\dim_H p_\theta < u$ olan yönlerin kümesinin boyutu $0$'dır. $u = 1$ için sınır $2 - 1.2619 = 0.7381$ olur, Kaufman'ın sınırı ise $1$'dir.

## Furstenberg kümeleri

Düzlemdeki bir doğrunun iki parametresi vardır; örneğin doğru düşey değilse bunlar eğim ve $0$'daki yüksekliktir. Bu yüzden bir doğru ailesinin $0$ ile $2$ arasında bir Hausdorff boyutu vardır.

::: definition def:mdns-furstenberg (Furstenberg kümesi)
$0 < s \le 1$ ve $0 < t \le 2$ olsun. Bir $E \subset \mathbb{R}^2$ kümesi verilsin. $\dim_H \mathcal{L} \ge t$ olan ve her $\ell \in \mathcal{L}$ için $\dim_H(E \cap \ell) \ge s$ koşulunu sağlayan bir $\mathcal{L}$ doğru ailesi varsa $E$ kümesine $(s, t)$-**Furstenberg kümesi** (Furstenberg set) denir.
:::

::: theorem thm:mdns-furstenberg (Düzlemde Furstenberg kümeleri)
Her $(s, t)$-Furstenberg kümesi $E$ şu eşitsizliği sağlar:
$$ \dim_H E \ge \min \Big( s + t, \ \frac{3s + t}{2}, \ s + 1 \Big) . $$ {#eq:mdns-furstenberg}
:::

Orponen ve Shmerkin, $\dim_H E \ge 2s + \varepsilon$ eşitsizliğini, bir $\varepsilon = \varepsilon(s, t) > 0$ ile, bütün $s \in (0, 1)$ ve $t \in (s, 2]$ için ispatladı [@orponenshmerkin2023]. Sonra @eq:mdns-furstenberg eşitsizliğini, Hausdorff ve paketleme boyutları aynı olan $\mathcal{L}$ aileleri için, 2026'da yayımlanan bir makalede ispatladılar [@orponenshmerkin2026]. Ren ve Wang bütün aileleri ele aldı [@renwang2023]. Onların makalesi 2023 tarihli bir ön baskıdır ve üçüncü sürümü Ocak 2025 tarihlidir.

Her yönde bir doğru bulunması durumunda $t = 1$ olur ve sınır $\frac{3s + 1}{2}$'dir. $s = 1$ için sınır, her $t \ge 1$ için $2$'dir. Demek ki her yönde bir doğru içeren bir düzlem kümesinin boyutu $2$'dir.

Bir $A$ kümesinin bir $(a, b)$ noktası $y = ax + b$ doğrusunu verir. $x$ yerinde bu doğruların $ax + b$ yükseklikleri, bir çarpan farkıyla, $A$'nın bir izdüşümüdür. Böylece istisnai yönler, ailenin küçük bir kümede kestiği düşey doğrulara dönüşür.

## Uzayda Kakeya kümeleri

Kompakt bir $K \subset \mathbb{R}^n$ kümesi her yönde $1$ uzunluğunda bir doğru parçası içeriyorsa bir Kakeya kümesidir. Böyle kümeler sıfır ölçülü olabilir. Düzlemde boyutları $2$'dir; bu, Davies'in bir teoremidir [@davies1971].

::: theorem thm:mdns-kakeya (Uzayda Kakeya kümeleri)
$\mathbb{R}^3$ içindeki her Kakeya kümesinin Hausdorff boyutu $3$'tür.
:::

Bu, Wang ve Zahl'ın teoremidir [@wangzahl2025]. Şubat 2025 tarihli bir ön baskıdır. Guth, Wang ve Zahl'ın daha kısa bir ispatı 2026'da yayımlandı [@guthwangzahl2026]. Teorem, $\mathbb{R}^n$ uzayını $n \ge 4$ için kapsamaz.

::: check chk:mdns-furstenberg
1. Hangi $u$ değerleri için @thm:mdns-sharp-exceptional ile verilen sınır Kaufman'ın sınırına eşittir?
2. @eq:mdns-furstenberg içindeki üç terimden hangisi $s = \frac12$ ve $t = 1$ için en küçüktür?
3. $E = \mathbb{R}^2$ kümesinin ve bir tek doğrunun @def:mdns-furstenberg için uç durumlar olduğunu gösterin ve bunların hangi $s$ ve $t$ için koşulları sağladığını söyleyin.
:::
