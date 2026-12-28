---
title: "KAM teoremi"
source: content/C8-classical-mechanics/11-perturbation-kam/05-kam-theorem.md
source_hash: "94734d00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kolmogorov, 1954'te, değişmez torların çoğunun küçük bir pertürbasyonda varlığını koruduğunu duyurdu [@kolmogorov1954]. Arnold analitik Hamilton fonksiyonları için bir ispat verdi [@arnold1963] ve Moser, bir dairesel halkanın pürüzsüz dönüşümleri için bir teorem ispatladı [@moser1962]. Teoremi ifade eder, varsayımlarını açıklar ve ispatın düşüncesini gösteririz.

## İfade

Teorem etkilere değil, frekanslara tutunur. İyi bir frekans vektörünü sabit tutar ve bu vektöre sahip olan toru ararız. Bunun için frekansın etkiyle değişmesi gerekir.

::: definition def:kam-nondegenerate (Kolmogorov'un dejenere olmama koşulu)
İntegrallenebilir $H_0(I)$ Hamilton fonksiyonu aşağıdaki koşulu sağlıyorsa $D$ üzerinde **Kolmogorov'un dejenere olmama koşulu**nu (Kolmogorov nondegeneracy condition) sağlar:
$$ \det\frac{\partial^2H_0}{\partial I^2}(I) \ne 0 \qquad \text{şunların hepsi için: } I \in D . $$ {#eq:kam-nondegenerate}
:::

::: lean def:kam-nondegenerate
:::

Matris, $\nu = \partial H_0/\partial I$ frekans dönüşümünün türevidir. Demek ki @thm:inverse-function gereğince dönüşüm bir yerel difeomorfizmadır ve her frekans vektörünün yakınında bir tora ait olan Diofant vektörler vardır.

::: theorem thm:kam-kam (KAM teoremi) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
$D \subseteq \mathbb{R}^n$ açık olsun, $H_0$, $D$ üzerinde, $H_1$ ise $T^n \times D$ üzerinde gerçek analitik olsun ve $H_0$, @eq:kam-nondegenerate koşulunu sağlasın. $D_0 \subset D$ kompakt, $\tau > n - 1$ ve $\gamma > 0$ olsun. O zaman bir $\varepsilon_0 > 0$ vardır, öyle ki $0 < \varepsilon < \varepsilon_0$ için $H = H_0 + \varepsilon H_1$ hakkında şunlar geçerlidir.

1. $I_* \in D_0$'ın, @eq:kam-diophantine koşulunu $\gamma$ ve $\tau$ ile sağlayan bir $\nu_* = \nu(I_*)$ frekans vektörü olsun. O zaman $H$'nin, $T^n$'nin analitik bir görüntüsü olan bir değişmez toru vardır. Üzerindeki uygun $\theta$ açılarında hareket $\theta' = \nu_*$'dır. $\varepsilon \to 0$ iken bu tor $T^n \times \{I_*\}$'a yakınsar.
2. Şimdi 1. iddiada her $\gamma > 0$'a izin verin. $T^n \times D_0$'ın, bu değişmez torların hiçbirinin üzerinde olmayan bütün noktalarının kümesinin ölçüsü, $\varepsilon \to 0$ iken $0$'a yakınsar.
:::

Bu, Kolmogorov, Arnold ve Moser'in adını taşıyan **KAM teoremi**dir (KAM theorem). Onu burada ispatlamıyoruz. İspatlar [@arnold1963] içinde ve, bir dairesel halkanın dönüşümleri için, [@moser1962] içindedir. Birçok genişletmesiyle birlikte bir derleme [@arnold1989, Ek 8] içindedir.

İfadeyi yavaş okuyun. $-\infty$'dan $\infty$'a, bütün zamanlardan söz eder. Varlığını koruyan bir tor üzerinde etkiler sonsuza dek $I_*$'ın yakınında kalır ve hareket yarı periyodiktir. Demek ki başlangıç noktalarının çoğu için ikinci sorumuzun cevabı, çarpıcı bir şey olmadığıdır. Teorem öteki noktalar hakkında hiçbir şey söylemez. Bunlar ölçüsü küçük bir küme oluşturur. Ama sabit bir $\gamma$ için 1. iddianın torları, iç noktası olmayan bir kapalı küme doldurur, dolayısıyla geri kalanı açık ve yoğundur.

@prop:kam-diophantine-measure, 2. iddianın özünde neden 1. iddiadan çıktığını açıklar. Küçük $\gamma$ için frekans vektörlerinin çoğu $\gamma$ ve $\tau$ ile Diofant'tır ve dejenere olmama koşulu gereğince etkilerin çoğunun frekans vektörleri de öyledir.

## Hangi sistemler dejenere değildir?

::: example ex:kam-degenerate (Dört integrallenebilir sistem)
- Serbest rotorlar için, $H_0 = \frac12\sum I_j^2$, matris birim matristir. Koşul sağlanır.
- Harmonik osilatörler için, $H_0 = \sum\nu_jI_j$, matris $0$'dır. Bütün torların frekansları aynıdır ve teorem hiçbir şey söylemez.
- Uzaydaki Kepler problemi için, @prop:hjac-delaunay gereğince, $H_0$ yalnızca bir etkiye bağlıdır. Matrisin rankı $1$'dir. Demek ki teorem gezegenlere doğrudan uygulanmaz. Arnold teoremi bu amaçla genişletti [@arnold1963b].
- Periyodik bir kuvvet için, @eq:kam-extended içinde $\hat H_0 = H_0(I) + P$'dir ve matrisin bir sıfır satırı vardır. Burada teoremin bir çeşidi yalnızca $\det(\partial^2H_0/\partial I^2) \ne 0$'ı gerektirir, çünkü ikinci frekans $1$'dir ve hiç değişmez. $n = 1$ için bu, @thm:kam-twist teoremidir.
:::

## İspat neden işler?

Bu parça bir taslaktır, bir ispat değildir. Kolmogorov bütün $H$ fonksiyonunu dönüştürmez. Bir tek tora bakar ve şu biçimi ister:
$$ H(\varphi, I) = E + \langle\nu_*, I\rangle + O(\lvert I\rvert^2) $$ {#eq:kam-normal-form}
burada son terim $\varphi$'ye bağlı olabilir. $H$ bu biçimdeyse $I = 0$ toru değişmezdir ve frekans vektörü $\nu_*$'dır. Başlangıçta $H$ bu biçimden $\varepsilon$ büyüklüğünde terimler kadar, yani $\varphi$'nin bir fonksiyonu ve $I$'ya göre doğrusal bir parça kadar farklıdır.

Bir adım, bu terimleri $\varepsilon$ mertebesinde gideren bir simplektik değişken değiştirmedir. Üç şey kullanır.

1. Sabit $\nu_*$ vektörü için iki kez çözülen homolojik denklem. Küçük bölenlerden bir çarpan ve biraz pürüzsüzlük kaybeder, ama @eq:kam-diophantine kaybı denetler.
2. Etkilerin küçük bir kaydırması. Frekansı $\nu_*$'da tutar ve dejenere olmama koşulu burada işe karışır.
3. Formal bir yerine koyma yerine bir simplektik dönüşüm. Demek ki yeni sistem yine bir Hamilton sistemidir ve adım yinelenebilir.

Bir adımı @exr:kam-kolmogorov alıştırmasında yaparsınız. Yeni hatanın büyüklüğü $\varepsilon$ değil, $\varepsilon^2$'dir. Demek ki yöntem Newton yöntemi gibi davranır.

::: example ex:kam-newton (Newton küçük bölenleri yener)
$j$ adımında küçük bölenler, bölge her adımda küçüldüğü için, $b^j$ gibi büyüyen bir çarpana mal olur. Demek ki hatalar, $C \ge 1$ ve $b > 1$ ile $\varepsilon_{j + 1} \le Cb^j\varepsilon_j^2$'yi sağlar. $e_j = Cb^{j + 1}\varepsilon_j$ koyun. O zaman
$$ e_{j + 1} = Cb^{j + 2}\varepsilon_{j + 1} \le C^2b^{2j + 2}\varepsilon_j^2 = e_j^2 . $$ {#eq:kam-newton}
$e_0 = Cb\,\varepsilon_0 < 1$ ise $e_j \le e_0^{2^j}$'dir ve hatalar $0$'a her $b^{-kj}$ kuvvetinden daha hızlı gider. Doğrusal bir yöntemle, $\varepsilon_{j + 1} \le Cb^j\varepsilon_{j}\,\varepsilon_0$, sonunda $b^j$ çarpanı kazanırdı.
:::

::: pitfall pit:kam-theorem (Teoremin söylemediği şey)
Genel bir ispatın $\varepsilon_0$ sayısı doğadaki değerlerin çok altındadır. Teorem, güneş sisteminin kararlı olduğunu ispatlamaz. Ayrıca, varlığını koruyan torlar bir açık küme doldurmaz. Bir deneyden gelen kesin sayılarla verilen bir başlangıç, size onun bir tor üzerinde mi yoksa bir boşlukta mı olduğunu söyleyemez.
:::

::: check chk:kam-theorem
1. $H_0 = \frac12I_1^2 + I_2$, @eq:kam-nondegenerate koşulunu sağlar mı? Ya $H_0 = \frac12I_1^2 - \frac12I_2^2$?
2. $H_1 = 0$ için bütün torlar varlığını korur. @thm:kam-kam teoreminin 1. iddiası hangilerini verir?
3. $n = 1$ olsun. $\nu \ne 0$ olan bütün yörüngelerin varlığını koruduğunu teorem olmadan gösterin.
:::
