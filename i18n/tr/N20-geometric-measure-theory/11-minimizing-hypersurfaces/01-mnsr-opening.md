---
title: Köşeyi kesin
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/01-mnsr-opening.md
source_hash: "7d7db303"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$ düzlemde bir daire dilimi, yani $0$'dan çıkan ve aralarındaki açı $\theta$ olan iki ışın arasındaki noktalar olsun; burada $0 < \theta < 180°$. Sınırı daha kısa olan ve $E$'den yalnızca $0$ yakınında farklı olan bir küme var mıdır? İki ışının üzerinde $0$'dan $t$ uzaklığındaki $a$ ve $b$ noktalarını işaretleyin ve köşeleri $0$, $a$ ve $b$ olan üçgeni çıkarın. Sınır, uzunluğu $t$ olan iki doğru parçasını kaybeder ve @fig:mnsr-opening içindeki gibi $a$'dan $b$'ye giden doğru parçasını kazanır. Bu doğru parçasının uzunluğu $2t \sin \frac\theta2$'dir. Demek ki kesme şu uzunluğu kazandırır:
$$ s(\theta) \, t = 2t \Big( 1 - \sin \frac\theta2 \Big) > 0 . $$ {#eq:mnsr-saved}

| $\theta$ | $30°$ | $60°$ | $90°$ | $120°$ | $150°$ | $179°$ |
| --- | --- | --- | --- | --- | --- | --- |
| $s(\theta)$ | $1.48236$ | $1.00000$ | $0.58579$ | $0.26795$ | $0.06815$ | $0.00008$ |

Kazanç geniş bir açı için küçüktür ama hiçbir zaman $0$ değildir. $E$'nin açısı $180°$'den büyükse bunun yerine köşeyi doldururuz: tümleyen, açısı $360° - \theta$ olan bir daire dilimidir. Demek ki sınırında köşe olan bir küme, yalnızca küçük bir disk içindeki değişikliklere izin versek bile en küçük çevreye sahip değildir.

*Uzayda bir ayrıt.* $E \times \mathbb{R}$ kümesi bir kamadır. Bütün ayrıt boyunca yapılan bir kesme, kümeyi uzakta da değiştirir. Bu yüzden ayrıt boyunca yalnızca $\ell$ uzunluğunda bir prizma keseriz. Bu, $\ell \, s(\theta) \, t$ kazandırır ve prizmanın iki uç üçgenine mal olur; bunların her birinin alanı $\frac12 t^2 \sin \theta$'dır. Kesme, şu koşul sağlanır sağlanmaz bir kazançtır:
$$ \ell > t \, \frac{\sin \theta}{s(\theta)} . $$ {#eq:mnsr-prism}
$\theta = 90°$ için sınır $1.70711 \, t$'dir. Demek ki bir doğruyla çarpım, iki kapak pahasına, köşenin kusurunu devralır.

::: example ex:mnsr-cross (Bir haçın iki onarımı)
$E = \{ x_1 x_2 > 0 \}$ olsun. Sınırı iki doğrudan oluşan bir haçtır ve birim diskteki uzunluğu $4$'tür. $0$ noktası, açısı $90°$ olan dört daire diliminin köşesidir. $E$'nin iki köşesini kesip atabiliriz. O zaman sınırın disk içindeki kısmı $(1, 0)$'dan $(0, 1)$'e ve $(-1, 0)$'dan $(0, -1)$'e giden doğru parçalarından oluşur. Ya da tümleyenin iki köşesini, $(-1, 0)$'dan $(0, 1)$'e ve $(1, 0)$'dan $(0, -1)$'e giden doğru parçalarıyla doldururuz. Her iki kümenin de disk içindeki sınırının uzunluğu $2\sqrt2 = 2.82843$'tür. Birinci onarım $E$'nin iki parçasını ayırır, ikincisi ise onları birleştirir (@fig:mnsr-cross).
:::

::: example ex:mnsr-double-cone (Uzayda bir çift koni)
$a, h > 0$ olsun ve $E = \{ x \in \mathbb{R}^3 : h \sqrt{x_1^2 + x_2^2} < a |x_3| \}$, $\pm h$ yüksekliklerindeki $a$ yarıçaplı iki çember üzerindeki çift koni olsun. $E$'den $|x_3| \le h$ olan kısmı çıkarın. Sınır, iki koninin yanal yüzeyini kaybeder ve iki disk kazanır. Yanal yüzeyin alanı $2\pi a \sqrt{a^2 + h^2}$, disklerin alanı ise $2\pi a^2$'dir ve bu daha küçüktür. Demek ki çift koni, $a$ ve $h$ nasıl seçilirse seçilsin, en küçük çevreye sahip değildir. $a = h = 1$ için alanlar $8.88577$ ve $6.28319$'dur.
:::

*Her tekil koni bu şekilde başarısız olur mu?* Bu soru, en küçük çevreli bir sınırın ne kadar pürüzsüz olduğunu belirler, çünkü sınırı bir noktada büyütürsek limitte bir koni görürüz. $\mathbb{R}^2$ ve $\mathbb{R}^3$ içinde en küçük çevreli hiçbir tekil koni olmadığını gösteririz. Ayrıca $\mathbb{R}^N$ içindeki ilk tekil koninin, daha yüksek bütün boyutlarda tekil kümenin boyutunu sınırladığını gösteririz. Bölüm 12, $N$ sayısını bulur.

::: figure fig:mnsr-cross {fig=n20-mnsr-cross width=0.95}
(a) Birim diskte $\{ x_1 x_2 > 0 \}$ haçı. (b) Kümenin köşeleri kesilmiştir. (c) Tümleyenin köşeleri doldurulmuştur. Sınırın disk içindeki uzunluğu (a)'da $4$, (b) ve (c)'de $2.83$'tür.
:::

::: check chk:mnsr-opening
1. Kesme, hangi açı için $2t$ uzunluğunun yarısını kazandırır?
2. @eq:mnsr-saved içindeki kesme, iki ışın üzerinde eşit uzaklıklar kullanır. Bunun yerine $t$ ve $t'$ uzaklıklarını alın. Kesmenin yine de bir şey kazandırdığını hangi eşitsizlik gösterir?
3. Kamanın ayrıtı boyunca neden sonsuz bir kesme kullanmıyoruz?
:::
