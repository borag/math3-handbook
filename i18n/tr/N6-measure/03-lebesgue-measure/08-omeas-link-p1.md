---
title: "Bağlantı: düzgün olasılık ve her dağılım"
source: content/N6-measure/03-lebesgue-measure/08-omeas-link-p1.md
source_hash: "75de6190"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, P1'in ispatsız kullandığı iki olguyu ispatlar: $[0, 1]$ üzerindeki düzgün olasılık vardır ve tektir, ve her dağılım fonksiyonu doğru üzerindeki bir olasılığa aittir. Sonraki bölümler bu kısma dayanmaz.

## Düzgün olasılık

P1, @thm:uniform-interval-exists teoremini ifade etti: $[0, 1]$ aralığının Borel kümeleri üzerinde, $0 \le c \le d \le 1$ için $\mathbb{P}([c, d]) = d - c$ olacak şekilde tek bir $\mathbb{P}$ olasılığı vardır. İspat şöyledir.

*Varlık.* $[0, 1]$ aralığının Borel kümeleri, $\mathbb{R}$'nin $[0, 1]$ içinde kalan Borel kümeleridir. $\mathbb{P}$, bu kümeler üzerindeki Lebesgue ölçüsü olsun. @prop:omeas-borel-measurable gereğince bu bir ölçüdür, @thm:omeas-interval gereğince $\mathbb{P}([c, d]) = d - c$ olur ve $\mathbb{P}([0, 1]) = 1$ olur.

*Teklik.* $\mathbb{Q}$ böyle ikinci bir olasılık olsun. O zaman $\mathbb{Q}(\{c\}) = \mathbb{Q}([c, c]) = 0$ olur, dolayısıyla $\mathbb{Q}((c, d]) = d - c$ olur. $\mathbb{Q}$'yu $\mathbb{R}$'nin Borel kümelerine $\nu(B) = \mathbb{Q}(B \cap [0, 1])$ ile genişletin. O zaman her $a < b$ için $\nu((a, b]) = m((a, b] \cap [0, 1])$ olur. Bu yüzden $\nu$ ile $B \mapsto m(B \cap [0, 1])$ ölçüsü, @sec:omeas-extension içindeki $\mathcal{A}$ cebiri üzerinde aynıdır. İkisi de sonludur, dolayısıyla @thm:omeas-extension gereğince eşittirler ve $\mathbb{Q} = \mathbb{P}$ olur.

Aynı argüman, herhangi bir $[a, b]$ aralığı üzerinde $\mathbb{P}(B) = m(B)/(b - a)$ ile verilen düzgün olasılığı ve birim kare üzerinde $\mathbb{P}(B) = m_2(B)$ ile verilen düzgün olasılığı da verir.

## Her dağılım fonksiyonu

P1, bir $F$ dağılım fonksiyonunun artan ve sağdan sürekli olduğunu, $-\infty$'da $0$'a ve $\infty$'da $1$'e yakınsadığını ispatladı (@thm:cdf-properties). Karşıtı için bir ölçü gerekir.

::: corollary cor:omeas-cdf-exists
$F : \mathbb{R} \to [0, 1]$ artan ve sağdan sürekli olsun; $x \to -\infty$ iken $F(x) \to 0$ ve $x \to \infty$ iken $F(x) \to 1$ olsun. O zaman her $x$ için $\mu((-\infty, x]) = F(x)$ olacak şekilde $\mathbb{R}$'nin Borel kümeleri üzerinde tek bir $\mu$ olasılığı vardır. Bu olasılık $\mu = \mu_F$'dir.
:::

::: proof
@thm:omeas-stieltjes gereğince, $\mu_F((a, b]) = F(b) - F(a)$ olan tek bir Borel ölçüsü $\mu_F$ vardır. $a \to -\infty$ olsun: aşağıdan süreklilik gereğince $\mu_F((-\infty, b]) = F(b) - 0 = F(b)$ olur. $b \to \infty$ olsun: $\mu_F(\mathbb{R}) = 1$ olur. $\mu((-\infty, x]) = F(x)$ olan bir olasılık için $\mu((a, b]) = F(b) - F(a)$ olur, dolayısıyla @thm:omeas-stieltjes içindeki teklik gereğince o olasılık $\mu_F$'dir.
:::

P1'deki @thm:cdf-determines-distribution ile birlikte, doğru üzerindeki bir yasa ile onun dağılım fonksiyonu aynı bilgiyi taşır.

## Kantil dönüşümü

$(0, 1)$ üzerindeki Lebesgue ölçüsü, doğru üzerindeki her yasayı kurmak için yeter. P1 bunu @thm:inverse-transform içinde rastgele değişkenlerle göstermişti. $0 < u < 1$ için $G(u) = \inf \{ x : F(x) \ge u \}$, $F$'nin kantil fonksiyonu olsun (@def:quantile-function). @fig:omeas-quantile, iki pürüzsüz parçası ve bir sıçraması olan bir yasa için $G$'nin işleyişini gösteriyor.

::: figure fig:omeas-quantile {fig=n6-omeas-quantile width=0.75}
$[0, 1)$ üzerinde yoğunluğu $\frac12$, $1$ noktasında $\frac14$ sıçraması ve $[2, 3)$ üzerinde yoğunluğu $\frac14$ olan $F$ dağılım fonksiyonu. $u = 0.1, 0.3, 0.6, 0.7, 0.85, 0.95$ yüksekliklerinden oklar grafiğe doğru yatay gider ve $G(u) = 0.2, 0.6, 1, 1, 2.4, 2.8$ değerlerine doğru aşağı iner. $(\frac12, \frac34]$ içindeki bütün $u$ değerleri $1$ noktasındaki sıçramaya gider ve hiçbir $u$ düz $(1, 2)$ parçasına gitmez.
:::

Böylece $G$, $(0, 1)$ üzerindeki uzunluğu $\mu_F$'nin kütlesine taşır.

::: proposition prop:omeas-quantile
$F$, @cor:omeas-cdf-exists içindeki gibi olsun ve $G$ onun kantil fonksiyonu olsun. $u \in (0, 1)$ ve $x \in \mathbb{R}$ için şu denklik geçerlidir:
$$ G(u) \le x \iff u \le F(x). $$ {#eq:omeas-switch}
Her Borel kümesi $B \subseteq \mathbb{R}$ için $G^{-1}(B) = \{ u \in (0, 1) : G(u) \in B \}$ bir Borel kümesidir ve şu eşitlik geçerlidir:
$$ m(G^{-1}(B)) = \mu_F(B). $$ {#eq:omeas-quantile}
:::

::: proof
$u \le F(x)$ ise $x$, $\{ y : F(y) \ge u \}$ kümesindedir, dolayısıyla bu kümenin infimumu olan $G(u)$, $x$'ten büyük değildir. Tersine, $F$ artan olduğundan $\{ y : F(y) \ge u \}$ kümesi bir yarı doğrudur; $F$ sağdan sürekli olduğundan sol ucunu içerir; $0 < u < 1$ olduğundan boş değildir ve $\mathbb{R}$'nin tamamı da değildir. Böylece $F(G(u)) \ge u$ olur ve $G(u) \le x$ ise $F(x) \ge F(G(u)) \ge u$ olur.

@eq:omeas-switch gereğince $G^{-1}((-\infty, x]) = (0, F(x)] \cap (0, 1)$ olur. Bu, $F(x) < 1$ iken uzunluğu $F(x)$ olan, $F(x) = 1$ iken uzunluğu $1$ olan bir aralıktır. $G^{-1}(B)$ kümesinin Borel olduğu $B$ kümelerinin ailesi bir $\sigma$-cebirdir, çünkü ters görüntü almak, tümleyen ve sayılabilir birleşim almakla yer değiştirir; ayrıca bu aile $(-\infty, x]$ yarı doğrularını içerir. Dolayısıyla her Borel kümesini içerir. O zaman $\nu(B) = m(G^{-1}(B))$, Borel kümeleri üzerinde $\nu((-\infty, x]) = F(x)$ olan bir olasılıktır ve @cor:omeas-cdf-exists gereğince $\nu = \mu_F$ olur.
:::

@fig:omeas-quantile içindeki $F$ ve $B = \{1\}$ için bu, $m((\frac12, \frac34]) = \frac14 = \mu_F(\{1\})$ verir, yani sıçramayı. P1'in sözleriyle, $U$ değişkeni $(0, 1)$ üzerinde düzgün olduğunda $G(U)$'nun dağılım fonksiyonu $F$'dir.

::: check chk:omeas-link-p1
1. $[0, 1]$ üzerindeki düzgün olasılık için $\mathbb{P}(\mathbb{Q} \cap [0, 1])$ değerini ve Cantor kümesinin olasılığını bulun.
2. $x \ge 0$ için $F(x) = 1 - e^{-x}$ ve $x < 0$ için $F = 0$ olan dağılım fonksiyonunun kantil fonksiyonunu bulun ve @eq:omeas-switch bağıntısını $u = \frac12$ için kontrol edin.
3. @fig:omeas-quantile içindeki $F$ için $m(G^{-1}((1, 2)))$ değerini bulun ve cevabı grafikten açıklayın.
:::
