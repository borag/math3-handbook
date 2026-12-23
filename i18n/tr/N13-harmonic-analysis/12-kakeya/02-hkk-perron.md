---
title: "Perron'un ağacı"
source: content/N13-harmonic-analysis/12-kakeya/02-hkk-perron.md
source_hash: "adf58d28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir adım

Uzunluğu $2b$ olan yatay bir tabanı bulunan bir üçgen alın ve onu karşı köşeden çizilen kenarortayla bölün. İki yarının tabanlarının uzunluğu $b$'dir. $\frac12 \le \alpha < 1$ olmak üzere, sağ yarıyı sola doğru $2(1 - \alpha) b$ uzunluğunda kaydırırız. @fig:hkk-step içindeki sol resim sonucu gösterir.

::: figure fig:hkk-step {fig=n13-hkk-step width=0.95}
Solda: $\alpha = \frac34$ ile tek bir adım. İki yarının birleşimi, ilk üçgenin $\frac34$ çarpanıyla küçültülmüşü olan kalpten (koyu) ve iki kulaktan oluşur. Sağda: $k = 3$ için ağaç ve her ince üçgenin kendi köşesine göre yansıması. Köşelerin altında üçgenler örtüşür, üstünde ise yansımalar ayrıktır.
:::

::: lemma lem:hkk-step (Ağacın tek bir adımı) {lean="none: new; Mathlib has no such construction"}
$T$ ilk üçgen olsun. Sol yarı ile taşınmış sağ yarının birleşimi, $T$'ye $\alpha$ oranıyla benzer bir üçgenden, yani *kalp*ten, ve alanları toplamı $2(1 - \alpha)^2 \, |T|$ olan iki *kulak*tan oluşur. Kalbin tabanı, iki tabanın birleşimidir. Demek ki birleşimin alanı şudur:
$$ \big( \alpha^2 + 2(1 - \alpha)^2 \big) \, |T| . $$ {#eq:hkk-step}
:::

::: proof
Yatay doğruları yatay tutan bir doğrusal dönüşüm bütün alanları aynı çarpanla çarpar ve bu doğrular üzerindeki uzunlukların oranlarını korur. Demek ki yüksekliği $1$ alabiliriz. $T$'nin köşeleri $(0, 0)$, $(2b, 0)$ ve $(a, 1)$ olsun. Birleşimin, $y$ yüksekliğindeki doğru üzerindeki uzunluğunu hesaplarız. Her yarı, uzunluğu $\ell = b(1 - y)$ olan bir aralık verir. Başta sağ aralık, sol aralığın bittiği yerde başlar. Kaydırmadan sonra, $s = 2(1 - \alpha) b$ olmak üzere, sol aralığın başlangıcının $\ell - s$ sağında başlar.

- $0 \le y \le 2\alpha - 1$ için $\ell \ge s$'dir. Birleşim, uzunluğu $2\ell - s$ olan tek bir aralıktır.
- $2\alpha - 1 \le y \le \alpha$ için $\frac s2 \le \ell \le s$'dir. İki aralık hâlâ kesişir, ama önce sağdaki başlar. Birleşim, uzunluğu $s$ olan tek bir aralıktır.
- $\alpha \le y \le 1$ için iki aralığın ortak bir iç noktası yoktur. Toplam uzunluk $2\ell$'dir.

Kalbi taban, sol yarının sol kenarı ve sağ yarının taşınmış sağ kenarı çevreler. $y \le \alpha$ yüksekliğindeki doğru üzerinde uzunluğu $2\ell - s = 2b(\alpha - y)$'dir, dolayısıyla tabanı $2\alpha b$ ve yüksekliği $\alpha$ olan, $T$'ye benzer bir üçgendir. Birleşimin bir parçasıdır. Birleşimin geri kalanının uzunluğu $2\alpha - 1 \le y \le \alpha$ için $s - (2\ell - s) = 2b(y - 2\alpha + 1)$, $\alpha \le y \le 1$ için $2b(1 - y)$'dir. İki fonksiyonun da maksimumu $y = \alpha$'dadır ve $2b(1 - \alpha)$'dır. Demek ki geri kalanın alanı $2b(1 - \alpha)^2 = 2(1 - \alpha)^2 |T|$'dir, çünkü $|T| = b$'dir.
:::

Alan $\alpha = \frac23$ için en küçüktür ve $\frac23 |T|$'dir. Tek bir adım bundan fazlasını yapamaz. Ama kalp yine bir üçgendir, dolayısıyla kalplerle devam edebiliriz.

## Birçok adım

::: theorem thm:hkk-perron (Perron'un ağacı) {lean="none: new; Mathlib has no such construction"}
$T$ bir üçgen, $k \ge 1$ ve $\frac12 < \alpha < 1$ olsun. $T$'nin tabanını $2^k$ eşit parçaya bölün ve bölme noktalarını karşı köşeyle birleştirin. Bu $2^k$ ince üçgenin, tabanları $T$'nin tabanının içinde olan ve şunu sağlayan $T_1, \dots, T_{2^k}$ ötelenmiş kopyaları vardır:
$$ \Big| \bigcup_{j=1}^{2^k} T_j \Big| \le \big( \alpha^{2k} + 2(1 - \alpha) \big) \, |T| . $$ {#eq:hkk-perron}
:::

Bu birleşime **Perron ağacı** (Perron tree) denir. $i$'inci adımda komşu grupları ikişer ikişer birleştirir ve $2^i$ ince üçgenli gruplar elde ederiz. Komşu iki grubun kalpleri aynı üçgenin iki yarısıdır, dolayısıyla lemma onlara uygulanır.

::: proof
$T_m^{(i)}$, $m = 1, \dots, 2^{k-i}$, $T$'nin tabanının $2^{k-i}$ eşit parçaya bölünmesiyle elde ettiğimiz parçaların üzerindeki üçgenler olsun. Bunların her biri $2^i$ ince üçgenin birleşimidir. $i$ üzerinden tümevarımla şunu gösteririz: $T_m^{(i)}$'nin ince üçgenleri, birleşimleri $\alpha^i \, T_m^{(i)}$'nin ötelenmiş bir $H_m^{(i)}$ kopyasını içerecek biçimde ötelenebilir. Hepsinin tabanları bu kalbin tabanının içindedir ve bu tabanın sol ucu, $T_m^{(i)}$'nin tabanının sol ucudur. $H_1^{(i)}, H_2^{(i)}, \dots$ kalplerinin dışındaki toplam alan en çok şudur:
$$ \sum_{l=0}^{i-1} 2(1 - \alpha)^2 \, \alpha^{2l} \, |T| . $$ {#eq:hkk-ears}
$i = 0$ için kalpler ince üçgenlerdir ve dışarıda hiçbir şey yoktur.

*$i$'den $i + 1$'e adım.* $m$ tek sayı olsun. $T_m^{(i)}$ ve $T_{m+1}^{(i)}$ üçgenleri bir $T' = T_{(m+1)/2}^{(i+1)}$ üçgeninin yarılarıdır. Demek ki $\alpha^i T_m^{(i)}$ ve $\alpha^i T_{m+1}^{(i)}$, ötelemeler farkıyla, $\alpha^i T'$'nün iki yarısıdır. $T_m^{(i)}$'nin grubunu yerinde tutar ve $T_{m+1}^{(i)}$'nin grubunu, kalbi @lem:hkk-step lemmasının taşınmış sağ yarıya verdiği yere gelinceye dek sola taşırız. O zaman iki kalbin birleşimi yeni bir kalbi, $\alpha \cdot \alpha^i T'$'nün ötelenmiş bir kopyasını içerir. Tabanı iki eski tabanın birleşimidir ve sol ucu yer değiştirmemiştir. Kulakların alanı $2(1 - \alpha)^2 \alpha^{2i} |T'|$'dir. Bu alanların bütün çiftler üzerinden toplamı $2(1 - \alpha)^2 \alpha^{2i} |T|$'dir. Eski kalplerin dışındaki parçalar yalnızca taşınır, dolayısıyla alanları büyümez. Bu, @eq:hkk-ears sınırını $i + 1$ için ispatlar.

*Son.* $i = k$ için tek bir kalp vardır ve alanı $\alpha^{2k} |T|$'dir. $\sum_l \alpha^{2l} \le \frac{1}{1 - \alpha^2}$ olduğundan geri kalanın alanı en çok şudur:
$$ \frac{2(1 - \alpha)^2}{1 - \alpha^2} \, |T| = \frac{2(1 - \alpha)}{1 + \alpha} \, |T| \le 2(1 - \alpha) \, |T| . $$
:::

İspat daha küçük olan $\alpha^{2k} + \frac{2(1 - \alpha)}{1 + \alpha}$ sınırını verir, ama $\alpha$'nın nasıl seçileceğini basit biçim gösterir. $\alpha$'nın $1$'e yakın, $\alpha^{2k}$'nin küçük olmasını isteriz. $\alpha = 1 - \frac{\log k}{k}$ ile $\alpha^{2k} \le e^{-2\log k} = k^{-2}$'dir. Demek ki sınır en çok $k^{-2} + \frac{2\log k}{k}$'dir ve bu $0$'a yakınsar. Ağaçta ince üçgenlerin $2^k$ yönü vardır ve alanı istediğimiz kadar küçüktür (@fig:hkk-tree).

::: figure fig:hkk-tree {fig=n13-hkk-tree width=0.95}
Bir eşkenar üçgenden, $k = 2$, $4$ ve $6$ için, @ex:hkk-bound örneğinin $\alpha_k = k^{-1/(2k-1)}$ oranıyla ağaçlar. Alanları üçgenin alanının $0.534$, $0.360$ ve $0.280$ katıdır.
:::

::: example ex:hkk-bound (Sınır ve alan)
@eq:hkk-perron sınırı $\alpha_k = k^{-1/(2k-1)}$ için en küçüktür (@exr:hkk-best-ratio). Tabloda bu oran, sınır ve ispatın daha küçük sınırı vardır. $k \le 10$ için, Kısım 12.9'daki gibi hesaplanan, ağacın kesin alanı da vardır. Bütün alanlar $|T|$'nin katlarıdır.

| $k$ | $\alpha_k$ | @eq:hkk-perron sınırı | ispatın sınırı | alan |
| --- | --- | --- | --- | --- |
| $5$ | $0.8363$ | $0.495$ | $0.346$ | $0.314$ |
| $10$ | $0.8859$ | $0.317$ | $0.210$ | $0.198$ |
| $20$ | $0.9261$ | $0.194$ | $0.123$ | |
| $50$ | $0.9613$ | $0.0967$ | $0.0587$ | |
| $100$ | $0.9771$ | $0.0555$ | $0.0329$ | |
| $1000$ | $0.9966$ | $0.0079$ | $0.0045$ | |

Sayılar yavaş düşer. $k = 1000$ olan bir ağaç $2^{1000}$ üçgen gerektirirdi. Her adımda farklı bir oranla sınır $\frac{2}{k+2}$ olur (@exr:hkk-best-ratio) ve Kısım 12.5, üçgenleri kaydırmanın hiçbir yolunun $\frac ck$'den azını vermediğini gösterir.
:::

## Köşelerin üstünde

Köşelerin altında ince üçgenler çok örtüşür. Köşelerin ötesine uzantıları ne yapar? Kaydırmalar açık bir sıra verir.

::: lemma lem:hkk-reach (Ayrık yansımalar) {lean="none: new; Mathlib has no such construction"}
$T_1, \dots, T_{2^k}$, @thm:hkk-perron teoreminin ispatının kurduğu, $T$'deki gibi soldan sağa numaralanmış üçgenler olsun. Hepsi $[\frac12, 1)$'de olmak koşuluyla, adımların oranları farklı olabilir. $R_j$, $T_j$'nin, tabanın karşısındaki $V_j$ köşesine göre yansıması olsun. O zaman $R_1, \dots, R_{2^k}$ ikişer ikişer ayrıktır.
:::

::: proof
Taban yatay, yükseklik $1$ ve $V = (a, 1)$, $T$'nin köşesi olsun. $V_j = V + (t_j, 0)$ olsun. $i < j$ için $t_{i} > t_{j}$ olduğunu gösteririz.

*Ötelemelerin sırası.* Her grupta ötelemelerin soldan sağa kesin azaldığını, adımlar üzerinden tümevarımla gösteririz. Başta her grupta tek bir üçgen vardır. Bir adımdan önce gruplar tabanın $L$ uzunluğundaki parçaları üzerinde dursun ve kalplerinin tabanlarının uzunluğu $\beta$ olsun. Bir grubun kalbi, grubun parçasının sol ucunda başlar ve son üçgenin tabanının bittiği yerde biter. Demek ki her grupta ilk üçgen yer değiştirmemiş, sonuncu ise sola doğru $L - \beta$ uzunluğunda taşınmıştır. Tümevarım varsayımı gereğince bir grubun içindeki bütün ötelemeler $[-(L - \beta), 0]$'dadır. Adımın oranı $\alpha$ ise adım, sağ grubu sola doğru $(L - \beta) + 2(1 - \alpha)\beta$ uzunluğunda taşır; bu, $L - \beta$'dan büyüktür. Demek ki sağ grubun bütün ötelemeleri artık $-(L - \beta)$'dan küçüktür, sol grubunkilerin hiçbiri ise küçük değildir. Dolayısıyla ötelemeler yeni grupta kesin azalır. Sonunda tek bir grup vardır.

*Aralıklar.* $x_0 < x_1 < \dots$ tabanın bölme noktaları olsun, öyle ki $T_j$'nin tabanı $[x_{j-1}, x_j] + t_j$ olsun. $0 \le y \le 1$ olmak üzere, $1 + y$ yüksekliğinde $R_j$ kümesi şu aralıktır:
$$ \big[ \, a + t_j + y (a - x_j) , \ a + t_j + y (a - x_{j-1}) \, \big] . $$
$i < j$ olsun. O zaman $x_i \le x_{j-1}$ ve $t_j < t_i$'dir. Demek ki $R_j$'nin aralığının sağ ucu, $R_i$'nin aralığının sol ucu olan $a + t_i + y(a - x_i)$'den küçüktür.
:::

Demek ki $2^k$ tane $R_j$ kümesinin birlikte alanı tam $|T|$'dir, $T_j$'ler ise küçük bir kümenin içindedir. Bu karşıtlığı iki kez kullanacağız: dikdörtgenler üzerindeki ortalamalar için ve bir çarpan olarak disk için.

::: check chk:hkk-perron
1. @eq:hkk-step ile verilen alanı $\alpha = \frac12$, $\frac23$ ve $\frac34$ için hesaplayın.
2. Komşu iki grubun kalplerinin yüksekliği neden aynı olmalıdır?
3. $V_1, \dots, V_{2^k}$ köşeleri, üzerinde bulundukları doğruda hangi sıradadır?
4. $T_j$'ler kaydırılmamış ince üçgenler olsun. $R_j$ kümeleri ayrık mıdır?
:::
