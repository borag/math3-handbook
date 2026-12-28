---
title: "Darbeli rotor"
source: content/C8-classical-mechanics/11-perturbation-kam/06-kam-standard-map.md
source_hash: "35a83d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

KAM teoreminin görülebildiği en yalın sistem, her zaman biriminde bir kez darbe alan bir tekerlektir. Bir darbeden ötekine hareketi, düzlemin açıkça verilen bir dönüşümüdür. Birkaç satır kod torları, adaları ve kaosu gösterir.

## Darbelerden bir dönüşüme

::: definition def:kam-kicked-rotor (Darbeli rotor)
Darbe şiddeti $K \ge 0$ olan **darbeli rotor** (kicked rotor), açısı $q$, momentumu $p$ ve Hamilton fonksiyonu şu olan sistemdir:
$$ H = \frac{p^2}2 + K\cos q\sum_{m \in \mathbb{Z}}\delta(t - m) . $$ {#eq:kam-rotor-hamiltonian}
Darbeler arasında $p$ sabittir ve $q$, $p$ hızıyla büyür. Her darbede $p$, $K\sin q$ kadar sıçrar.
:::

::: lean def:kam-kicked-rotor
:::

$(q, p)$ bir darbeden hemen önceki durum olsun. O zaman sonraki darbeden hemen önceki durum, $q$, $2\pi$ modülünde olmak üzere,
$$ p' = p + K\sin q , \qquad q' = q + p' , $$ {#eq:kam-rotor}
ile verilir. Bu kısımda $q$ ya da $p$ üzerindeki bir üs işareti bir türevi değil, görüntüyü gösterir. $K = 0$ için her $p = \text{sabit}$ çemberi değişmezdir ve üzerindeki noktalar $p$ açısı kadar döner. Demek ki $p$ hem etki hem frekanstır ve pertürbasyonun büyüklüğü $K$'dir.

@eq:kam-rotor dönüşümü bu ciltte yeni değildir. $p = \sqrt K\,P$ ile, $\frac12P^2 + \cos q$ sarkacı için $\sqrt K$ adımıyla, @def:cano-symplectic-euler tanımındaki simplektik Euler yöntemidir. Küçük $K$ için yöntem sarkacı iyi izler. Dönüşüm ayrıca $p \mapsto p + 2\pi$ ile değişmelidir. Demek ki resim $p$'ye göre $2\pi$ periyoduyla kendini yineler.

::: algorithm alg:kam-rotor (Darbeli rotorun yörüngesi)
*Girdi:* $K$, bir $(q, p)$ başlangıcı ve bir $N$ darbe sayısı.

1. $M = \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}$ ve $r = \lvert p\rvert$ koyun.
2. $N$ kez yineleyin: $M$'yi soldan $\begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix}$ ile çarpın. Sonra $K\sin q$'yu $p$'ye ekleyin, yeni $p$'yi $q$'ya ekleyin ve $r$ yerine $\max(r, \lvert p\rvert)$ koyun.

*Çıktı:* son nokta, $N$'inci yinelemenin $(q, p)$ değişkenlerindeki $M$ türevi ve $r$.
:::

```go file=examples/C8/kam/kam.go region=rotor
j := [2][2]float64{{1, 0}, {0, 1}}
top := math.Abs(p)
for i := 0; i < n; i++ {
    c := k * math.Cos(q)
    p += k * math.Sin(q)
    q = math.Mod(q+p, 2*math.Pi)
    for s := 0; s < 2; s++ {
        j[1][s] += c * j[0][s]
        j[0][s] += j[1][s]
    }
    top = math.Max(top, math.Abs(p))
}
return q, p, j, top
```

## Kesitler neden alanı korur?

::: proposition prop:kam-section-area (Alan korunur)
1. @eq:kam-rotor dönüşümünün determinantı her noktada $1$'dir.
2. $n = 1$ olsun ve $H(q, p, t)$'nin $t$'ye göre periyodu $T$ olsun. $0$ anındaki durumu $T$ anındaki duruma gönderen dönüşüm $dq \wedge dp$'yi korur.
3. $H(q, p)$'nin iki serbestlik derecesi olsun. $q^2 = c$, $H = E$ yüzeyi üzerinde, $\partial H/\partial p_2 > 0$ olan noktalarda, $(q^1, p_1)$ koordinatlarını kullanın. Akışın bu yüzeye dönüş dönüşümü, tanımlı olduğu yerde, $dq^1 \wedge dp_1$'i korur.
:::

::: lean prop:kam-section-area
:::

Bunu @exr:kam-section-area alıştırmasında ispatlarsınız. 3\. iddia, Poincaré'nin kesit yüzeyinin, @def:pbt-poincare-map, mekanikte bu kadar yararlı olmasının nedenidir. Boyutu üç olan bir enerji yüzeyi, bir düzlem bölgesinin bir dönüşümü olur, bir değişmez tor ise bir değişmez eğri olur.

## Resimlerin gösterdiği

@eq:kam-rotor dönüşümünün silindir üzerindeki sabit noktalarında $p \in 2\pi\mathbb{Z}$ ve $q = 0$ ya da $q = \pi$'dir. $q = 0$'da türevin izi $2 + K$'dir, dolayısıyla bu nokta $K > 0$ için bir eyer noktasıdır. $q = \pi$'de iz $2 - K$'dir, dolayısıyla bu nokta $0 < K < 4$ için eliptiktir. Bunu @exr:kam-fixed-points alıştırmasında kontrol edersiniz.

Küçük $K$ için eliptik noktanın etrafında kapalı eğriler vardır ve @fig:kam-rotor-small onları gösteriyor.

::: figure fig:kam-rotor-small {fig=c8-kam-rotor-small width=0.7}
$K = 0.5$ için, $40$ başlangıçla, darbeli rotor. $(\pi, 0)$ etrafında kapalı eğriler, yani ana ada vardır. Yukarıda ve aşağıda çemberler silindiri dolanır. Daha küçük adalar $p = \pm\pi$'dedir. Vurgulu iki eğri altın frekanslı çemberlerdir.
:::

::: example ex:kam-portraits (Üç darbe şiddeti)
*Zayıf darbeler,* $K = 0.5$. @fig:kam-rotor-small içindeki gibi, yörüngelerin çoğu eğriler üzerindedir. $(0.1, 0)$'dan çıkan yörünge eyer noktasının yakınında başlar. $100\,000$ darbe boyunca en büyük $\lvert p\rvert$ değeri $1.44$ ile $1.47$ arasındadır. Silindiri dolanan çemberleri geçemez.

*Orta darbeler,* $K = 0.97$. Bu, @fig:kam-opening şeklidir. Eyer noktalarının etrafında kaotik bantlar büyümüştür ve birkaç çember onları hâlâ ayırır.

*Güçlü darbeler,* $K = 2$. Bu, @fig:kam-rotor-large şeklidir. Hiçbir çember silindiri dolanmaz. $(0.1, 0)$'dan çıkan yörünge tırmanır ve $100\,000$ darbeden sonra, bizim hesabımızda, en büyük $\lvert p\rvert$ değeri $50$'den fazladır. Kesin değerin bir anlamı yoktur, çünkü aralarında $10^{-9}$ uzaklıkla başlayan iki yörünge $40$ darbeden sonra birbirinden $1$'den fazla uzaktır. $K = 0.5$ için aynı iki yörünge $40$ darbeden sonra hâlâ $10^{-6}$ yakınlıktadır.
:::

::: figure fig:kam-rotor-large {fig=c8-kam-rotor-large width=0.7}
$K = 2$ için darbeli rotor. Bir yörünge gri bölgeyi doldurur. Beyaz adalar onun hiç girmediği bölgelerdir ve içlerindeki bazı yörüngeler vurgulu çizilmiştir. Momentum büyür ve resim onu $2\pi$ modülünde gösterir.
:::

Silindiri dolanan bir değişmez çember bir duvardır. $p \mapsto p + 2\pi$ altındaki kopyaları da duvardır. Dönüşüm süreklidir ve silindirin üst ucunu yukarıda tutar, dolayısıyla iki duvar arasındaki bir yörünge orada kalır. Daha çok serbestlik derecesinde bu kanıtlama yanlıştır ve ona @sec:kam-resonances kısmında döneriz.

## Moser teoremi

::: theorem thm:kam-twist (Burulma teoremi) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
$\alpha \colon [a, b] \to \mathbb{R}$, $\alpha' \ne 0$ olan pürüzsüz bir fonksiyon olsun ve
$$ f_\varepsilon(\theta, r) = \bigl( \theta + \alpha(r) + \varepsilon F(\theta, r) , \; r + \varepsilon G(\theta, r) \bigr) $$ {#eq:kam-twist}
olsun; burada $F$ ve $G$ pürüzsüzdür ve $\theta$'ya göre periyotları $2\pi$'dir. $\varepsilon$'a da pürüzsüz biçimde bağlı olabilirler. Dairesel halkayı dolanan ve bir $r = \text{sabit}$ çemberine yakın olan her kapalı eğrinin, $f_\varepsilon$ altındaki görüntüsüyle kesiştiğini varsayın. $\beta$, $\alpha(a)$ ile $\alpha(b)$'nin kesin olarak arasında ve $(\beta, 2\pi)$ Diofant olsun. O zaman küçük $\varepsilon > 0$ için, dairesel halkayı dolanan, $\alpha(r) = \beta$'ya yakın, üzerinde $f_\varepsilon$'un uygun bir açıda $\beta$ kadar bir dönme olduğu bir kapalı değişmez eğri vardır.
:::

Moser bunu 1962'de ispatladı [@moser1962] ve $F$ ile $G$'nin yeterince çok türevi olması yeter. Onu burada ispatlamıyoruz. Kapalı eğriler üzerindeki koşul Hamilton yapısının yerini tutar. Darbeli rotor için sağlanır. $K\sin q$'nun ortalaması $0$'dır, dolayısıyla silindiri dolanan bir eğrinin ve görüntüsünün altındaki alanlar aynıdır ve kesişmeleri gerekir. $\alpha(p) = p$ ve $\varepsilon = K$ ile teorem, küçük $K$ için sonsuz sayıda değişmez çember verir.

::: example ex:kam-forced (Zorlanan bir rotor sınırlı kalır)
$H = \frac12p^2 + \varepsilon U(q, t)$ olsun; burada $U$ pürüzsüzdür ve hem $q$'ya hem $t$'ye göre periyodu $2\pi$'dir. Durumun $0$ anından $2\pi$ anına dönüşümü şudur:
$$ q' = q + 2\pi p + O(\varepsilon) , \qquad p' = p + O(\varepsilon) . $$ {#eq:kam-forced}
$\alpha(p) = 2\pi p$ ile @eq:kam-twist biçimindedir. @prop:kam-section-area gereğince alanı korur. Momentum $-\varepsilon\,\partial U/\partial q$ hızıyla değişir ve bunun $q$ üzerinden ortalaması $0$'dır. Darbeli rotordaki gibi, silindiri dolanan bir eğrinin altındaki alan görüntüsününkiyle aynıdır. Demek ki küçük $\varepsilon$ için, $\lvert m\rvert \le M$ olan her $m \le p \le m + 1$ şeridinde değişmez çemberler vardır. $\lvert p\rvert \le M - 1$ ile başlayan bir yörünge bunların ikisi arasında kalır ve $p$ bütün zamanlar için sınırlıdır. @eq:kam-trivial sınırı, sınırsız bir büyümeye izin verirdi.
:::

$K$ ne kadar büyük olabilir? Greene, altın frekanslı çemberi inceledi. Onun $K \approx 0.971635$'te kırıldığını ve başka hiçbir çemberin daha uzun süre varlığını korumadığını sayısal olarak buldu [@greene1979]. Bu bir teorem değildir. $K > 4/3$ için [@mather1984] ve, bir bilgisayarın yardımıyla, $K > 63/64$ için [@mackay1985] silindiri dolanan hiçbir çember olmadığı ispatlanmıştır.

::: check chk:kam-standard-map
1. $K = \pi/2$ için $(q, p) = (\pi/2, 0)$'dan başlayarak ilk üç darbeyi hesaplayın.
2. $q = \pi$, $p = 2\pi$ neden silindir üzerinde bir sabit noktadır da tekerleğin durgun olduğu bir nokta değildir?
3. Hangi $K$ için $(\pi, 0)$ sabit noktasının, açısı $\pi/2$ olan karmaşık özdeğerleri vardır?
:::
