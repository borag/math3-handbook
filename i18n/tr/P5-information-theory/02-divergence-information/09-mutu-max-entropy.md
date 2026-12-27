---
title: En büyük entropili dağılımlar
source: content/P5-information-theory/02-divergence-information/09-mutu-max-entropy.md
source_hash: "5be7ad81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir zar birçok kez atıldı ve biri bize yalnızca ortalamayı söylüyor: $3.5$ değil, $4.5$. Altı yüze hangi olasılıkları vermeliyiz? Birçok dağılımın ortalaması budur. $4$ ve $5$ yüzlerine $\frac12$ veren dağılımın ortalaması da budur, ama bu dağılım altının hiç gelmediğini söyler. Bunu bize kimse söylemedi.

Dikkatli bir seçim, ortalaması $4.5$ olan bütün dağılımlar arasında entropisi en büyük olan dağılımdır. Bu dağılım, bilginin izin verdiği kadar çok şeyi açık bırakır. Iraksama, bu dağılımın neye benzediğini gösterir.

## Verilen ortalamalar

$f_1, \ldots, f_k$, $\mathcal{X}$ üzerinde gerçek değerli fonksiyonlar ve $\alpha_1, \ldots, \alpha_k$ gerçek sayılar olsun. Şu koşulu sağlayan $p$ dağılımlarına bakıyoruz:
$$ \sum_{x \in \mathcal{X}} p(x) f_j(x) = \alpha_j \quad \text{şu değerler için: } j = 1, \ldots, k . $$ {#eq:mutu-moments}

::: theorem thm:mutu-max-entropy (Maksimum entropi dağılımı) {lean="none: not in Mathlib"}
$\lambda_1, \ldots, \lambda_k$ gerçek sayıları öyle olsun ki
$$ p^*(x) = \frac1Z \, 2^{\lambda_1 f_1(x) + \cdots + \lambda_k f_k(x)} , \qquad Z = \sum_{x \in \mathcal{X}} 2^{\lambda_1 f_1(x) + \cdots + \lambda_k f_k(x)} , $$ {#eq:mutu-gibbs-law}
dağılımı @eq:mutu-moments koşulunu sağlasın. O zaman @eq:mutu-moments koşulunu sağlayan her $p$ dağılımı için şu geçerlidir:
$$ H(p^*) - H(p) = D(p \,\Vert\, p^*) . $$ {#eq:mutu-entropy-gap}
Dolayısıyla $p^*$, bu ortalamalar için biricik **maksimum entropi dağılımı**dır (law of maximum entropy).
:::

::: proof
Bütün $p^*(x)$ değerleri pozitiftir ve $\log \frac1{p^*(x)} = \log Z - \sum_j \lambda_j f_j(x)$ eşitliği geçerlidir. Bu yüzden @eq:mutu-moments koşulunu sağlayan her $p$ dağılımı için şu geçerlidir:
$$ \sum_{x \in \mathcal{X}} p(x) \log \frac1{p^*(x)} = \log Z - \sum_{j=1}^k \lambda_j \alpha_j . $$
Sağ taraf $p$'ye bağlı değildir. $p = p^*$ için sol taraf $H(p^*)$ olur. Herhangi bir $p$ için ise @eq:mutu-cross gereğince $H(p) + D(p \,\Vert\, p^*)$ olur. Bu, @eq:mutu-entropy-gap eşitliğini verir. @thm:mutu-nonnegative gereğince fark, $p \ne p^*$ için pozitiftir.
:::

Koşul yokken ($k = 0$) $p^*$ dağılımı düzgündür ve teorem yine $H(p) \le \log \lvert \mathcal{X} \rvert$ eşitsizliğidir. Bir ortalama üzerindeki her koşul bir $2^{\lambda_j f_j(x)}$ çarpanı verir.

Teorem, $\lambda_j$ sayılarının var olduğunu söylemez. Bir koşul için bunu ispatlayabiliriz.

::: proposition prop:mutu-max-entropy-one (Bir koşul) {lean="none: not in Mathlib"}
$f$, $\mathcal{X}$ üzerinde sabit olmayan bir fonksiyon olsun ve $\min f < \alpha < \max f$ olsun. O zaman $p_\lambda(x) = 2^{\lambda f(x)}/Z(\lambda)$ dağılımının ortalamasını $\sum_x p_\lambda(x) f(x) = \alpha$ yapan yalnız bir gerçek $\lambda$ vardır.
:::

::: proof
$m(\lambda)$, $f$'nin $p_\lambda$ altındaki ortalaması olsun. Bu, türevlenebilir fonksiyonların bölümüdür ve paydası pozitiftir. $2^{\lambda f(x)}$ ifadesinin $\lambda$'ya göre türevi $\ln 2 \cdot f(x) \, 2^{\lambda f(x)}$ olduğundan bölüm kuralı şunu verir:
$$ m'(\lambda) = \ln 2 \cdot \Big( \sum_{x \in \mathcal{X}} p_\lambda(x) f(x)^2 - m(\lambda)^2 \Big) . $$ {#eq:mutu-mean-derivative}
Parantez, $f$'nin $p_\lambda$ altındaki varyansıdır. Bu varyans pozitiftir, çünkü $f$ sabit değildir ve bütün $p_\lambda(x)$ değerleri pozitiftir. Dolayısıyla $m$ kesin artandır ve en çok bir $\lambda$ vardır.

$M = \max f$ olsun. $m(\lambda)$'nın payını ve paydasını $2^{\lambda M}$ ile bölün. $\lambda \to \infty$ için, $f(x) < M$ olan bütün $2^{\lambda (f(x) - M)}$ çarpanları $0$'a yakınsar, ötekiler ise $1$'dir. Dolayısıyla $m(\lambda) \to M$. Aynı şekilde $m(\lambda) \to \min f$, $\lambda \to -\infty$ için geçerlidir. @thm:intermediate-value gereğince sürekli $m$ fonksiyonu $\alpha$ değerini alır.
:::

Öteki durumlar farklıdır. $\alpha$, $[\min f, \max f]$ aralığının dışındaysa hiçbir dağılımın ortalaması bu değildir. $f$ sabitse, değeri olanaklı tek ortalamadır ve bütün dağılımların ortalaması budur. O zaman en iyisi, $\lambda = 0$ ile düzgün dağılımdır. $\alpha = \max f$ ise $p$, $f$'nin en büyük olduğu yerlerde yaşamak zorundadır ve en iyi dağılım bu yerler üzerinde düzgündür. $\alpha = \min f$ durumu da aynıdır; yalnızca en büyük değerin yerini en küçük değer alır. $f$ sabit değilse bu dağılımın sıfırları vardır, bu yüzden @eq:mutu-gibbs-law biçiminde değildir.

::: example ex:mutu-die (Ortalaması 4.5 olan zar)
Burada $x = 1, \ldots, 6$ için $f(x) = x$ olur ve her yüzün olasılığı, bir önceki yüzünkinin $2^\lambda$ katıdır. $m(\lambda) = 4.5$ denkleminin çözümü $\lambda = 0.5353$'tür, dolayısıyla çarpan $2^\lambda = 1.449$ olur. Dağılım şudur:
$$ p^* = (0.054, 0.079, 0.114, 0.165, 0.240, 0.348) , \qquad H(p^*) = 2.328 . $$
$4$ ve $5$ üzerinde $\frac12$ olan dağılımın entropisi $1$, ıraksaması ise @eq:mutu-entropy-gap eşitliğinin söylediği gibi $D(p \,\Vert\, p^*) = 1.328$'dir. $2.5$ ortalaması için olasılıklar, $-\lambda$ ile, ters sırada ortaya çıkar. $3.5$ ortalaması için en iyi dağılım hilesiz zardır. @fig:mutu-maxent bu üç dağılımı gösteriyor.
:::

::: figure fig:mutu-maxent {fig=p5-mutu-maxent width=1.0 panels=3}
Bir zarın altı yüzü üzerinde, $2.5$, $3.5$ ve $4.5$ ortalamaları için en büyük entropili dağılımlar. Her panelde iki komşunun oranı sabittir: $0.690$, $1$ ve $1.449$. Entropiler $2.328$, $2.585$ ve $2.328$'dir.
:::

Aynı biçim fizikte de ortaya çıkar. $f(x)$, $x$ durumunun enerjisiyse ve ortalama enerji biliniyorsa, en büyük entropili dağılım $2^{\lambda f(x)}/Z$ Gibbs dağılımıdır ve pozitif sıcaklıkta $\lambda$ negatiftir. Yöntem, bir dağılım seçmek için bir kuraldır. Zarın bu olasılıklara sahip olduğunu ispatlamaz.

## Dışbükey bir kümedeki en yakın dağılım

$m$ harf üzerindeki $u$ düzgün dağılımı için $D(p \,\Vert\, u) = \log m - H(p)$ olur. Dolayısıyla en büyük entropili dağılım, ıraksamayla ölçüldüğünde $u$'ya en yakın olan dağılımdır. Şimdi $u$'nun yerine herhangi bir $q$ dağılımını, ortalamaların yerine de dağılımlardan oluşan herhangi bir kapalı dışbükey $C$ kümesini koyuyoruz. Dışbükey, $C$'nin iki dağılımla birlikte onların bütün karışımlarını da içermesi demektir. Kapalı, $C$'deki dizilerin limitlerinin $C$'de olması demektir.

::: theorem thm:mutu-projection (En yakın dağılım) {lean="none: not in Mathlib"}
$q$, $\mathcal{X}$ üzerinde bir dağılım olsun. $C$ de $\mathcal{X}$ üzerindeki dağılımlardan oluşan ve $q$'dan ıraksaması sonlu olan bir dağılım içeren kapalı dışbükey bir küme olsun. O zaman $p \in C$ üzerinde $D(p \,\Vert\, q)$'nun en küçük değerini veren yalnız bir $p^* \in C$ dağılımı vardır. Bu dağılıma $q$'nun $C$ üzerine **bilgi izdüşümü** (information projection) denir. Bütün $p \in C$ için şu geçerlidir:
$$ D(p \,\Vert\, q) \ge D(p \,\Vert\, p^*) + D(p^* \,\Vert\, q) . $$ {#eq:mutu-pythagoras}
:::

::: proof
*Varlık.* $S$, $q$'nun desteği olsun ve $C_S$, $C$'deki dağılımlardan $S$ dışında $0$ olanların kümesi olsun. Bunlar $C$'nin, $q$'dan ıraksaması sonlu olan dağılımlarıdır, dolayısıyla $C_S$ boş değildir. $C_S$, $\mathbb{R}^{\mathcal{X}}$ içinde kapalı ve sınırlıdır, bu yüzden @thm:cpt-heine-borel gereğince kompakttır. $C_S$ üzerinde
$$ D(p \,\Vert\, q) = \sum_{x \in S} \Big( p(x) \log p(x) + p(x) \log \frac1{q(x)} \Big) $$
fonksiyonu süreklidir, çünkü $t \log t$, $[0, 1]$ üzerinde süreklidir. $t = 0$ noktasında bu, $t \log t \to 0$ limitidir. @thm:mcont-extreme-value gereğince fonksiyonun $C_S$ üzerinde bir en küçük değeri vardır ve bu değer bir $p^*$ dağılımında alınır. $C$'nin bütün öteki dağılımlarının ıraksaması $\infty$'dur.

*Biriciklik.* $t \log t$ fonksiyonu $[0, 1]$ üzerinde kesin dışbükeydir: orada süreklidir ve $\log t + \frac1{\ln 2}$ türevi $(0, 1]$ üzerinde kesin artandır. Dolayısıyla $C_S$'deki iki farklı dağılım için, orta noktalarının $q$'dan ıraksaması iki ıraksamanın ortalamasından küçüktür. En küçük değeri veren iki farklı dağılımın daha iyi bir orta noktası olurdu ve bu dağılım $C$'dedir.

*Destek.* $p \in C$ olsun. $D(p \,\Vert\, q) = \infty$ ise @eq:mutu-pythagoras doğrudur. Bu ıraksama sonlu olsun, yani $p \in C_S$ olsun. $0 \le t \le 1$ için $p_t = (1 - t) p^* + t p$ dağılımı $C_S$'dedir. $g(t) = D(p_t \,\Vert\, q)$ diyelim. O zaman bütün $t$ değerleri için $g(t) \ge g(0)$ olur. $\frac{g(t) - g(0)}t$ oranına $t \to 0$ için, her seferinde bir $x \in S$ yerini ele alarak bakıyoruz.

$p^*(x) > 0$ olan bir yer, $t$'nin $0$'da türevlenebilir olan bir fonksiyonunu verir ve türev $(p(x) - p^*(x)) \big( \log \frac{p^*(x)}{q(x)} + \frac1{\ln 2} \big)$ olur. $p^*(x) = 0 < p(x)$ olan bir yer $t p(x) \log \frac{t p(x)}{q(x)}$ terimini verir. Bu terim $t$'ye bölündüğünde $-\infty$'a gider. $p^*(x) = p(x) = 0$ olan bir yer $0$ verir. $p^*(x) = 0 < p(x)$ olan bir yer olsaydı, oran $-\infty$'a giderdi ve küçük $t$ için $g(t) < g(0)$ olurdu. Bu olanaksızdır. Dolayısıyla $p(x) > 0$ yalnızca $p^*(x) > 0$ olan yerlerde geçerlidir ve $D(p \,\Vert\, p^*) < \infty$ olur.

*Eşitsizlik.* Oran hiçbir zaman negatif değildir, bu yüzden limiti de negatif değildir. $\frac1{\ln 2}$ içeren kısımların toplamı $0$'dır, çünkü $p$ ile $p^*$'ın toplamları aynıdır. Buradan şu çıkar:
$$ 0 \le \sum_{x : p^*(x) > 0} (p(x) - p^*(x)) \log \frac{p^*(x)}{q(x)} . $$ {#eq:mutu-projection-derivative}
$p^*(x)$ içeren kısım $D(p^* \,\Vert\, q)$'dur. $p(x)$ içeren kısımda $\frac{p^*(x)}{q(x)} = \frac{p(x)}{q(x)} \big/ \frac{p(x)}{p^*(x)}$ yazın; bunu $p(x) > 0$ olan yerlerde yapın. Bütün toplamlar sonludur ve bu kısım $D(p \,\Vert\, q) - D(p \,\Vert\, p^*)$ olur. Dolayısıyla @eq:mutu-projection-derivative eşitsizliğinin sağ tarafı $D(p \,\Vert\, q) - D(p \,\Vert\, p^*) - D(p^* \,\Vert\, q)$ olur.
:::

Eşitsizlik, bir açısı en az $90$ derece olan üçgenler için bir kural biçimindedir; burada $D$ bir uzaklığın karesinin yerine geçer.

::: example ex:mutu-projection (Ortalaması en az 4.5 olan bir zar)
$q = u$ hilesiz zar olsun ve $C$, ortalaması en az $4.5$ olan dağılımların kümesi olsun. $p^*$, @ex:mutu-die içindeki dağılım olsun. Ortalaması $\alpha \ge 4.5$ olan $p \in C$ için, @thm:mutu-max-entropy ispatının ilk satırı $D(p \,\Vert\, u) - D(p \,\Vert\, p^*) = \log 6 - \log Z + \lambda \alpha$ eşitliğini verir. $\lambda > 0$ olduğundan bu, en az $\log 6 - \log Z + 4.5 \lambda = D(p^* \,\Vert\, u)$ kadardır. Dolayısıyla en yakın dağılım $p^*$'dır ve $D(p^* \,\Vert\, u) = 2.585 - 2.328 = 0.257$ olur.

Her zaman altı gösteren zarı alın. Bu dağılım $C$'dedir ve $D(p \,\Vert\, u) = 2.585$ ile $D(p \,\Vert\, p^*) = 1.525$ geçerlidir. Eşitsizlik $2.585 \ge 1.525 + 0.257$ der. $4$ ve $5$ üzerinde $\frac12$ olan ve ortalaması kesin olarak $4.5$ olan dağılım için iki taraf eşittir: $1.585 = 1.328 + 0.257$.
:::

Bu izdüşüm, örneklemlerle ilgili bir soruyu da cevaplar. Hilesiz bir zar $n$ kez atılırsa ve ortalama en az $4.5$ olursa, bu seyrek olayın olasılığı, daha küçük mertebeden çarpanlar farkıyla, $2^{-0.257 n}$'dir. P3 bunu Sanov teoremiyle ispatlar. Olay gerçekleşirse, yüzlerin göreli sayıları $1$'e yakınsayan bir olasılıkla $p^*$'a yakındır. Bu ikinci olguyu ispatlamıyoruz. Bölüm 4, harf sayıları verilmiş olan kelimeleri sayar.

::: check chk:mutu-max-entropy
1. Bir harf $\{0, 1, 2\}$ içinde değerler alıyor ve ortalaması $1$. Hangi dağılımın entropisi en büyüktür? Ortalama $2$ ise hangisininki en büyüktür?
2. Bit ikilileri üzerinde $\mathbb{P}(X = 1) = a$ ve $\mathbb{P}(Y = 1) = b$ olan bütün dağılımlar arasında hangisinin entropisi en büyüktür?
3. @thm:mutu-projection ispatı, $C$'nin dışbükey olduğunu nerede kullanır?
:::
