---
title: Üç tanım
source: content/N16-ergodic-theory/12-amenable-groups/03-flr-means.md
source_hash: "b3132404"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:flr-average bize hangi sonlu kümelere ihtiyacımız olduğunu söyler.

::: definition def:flr-folner (Følner dizisi, amenabl grup)
$\Gamma$'nın bir **Følner dizisi** (Følner sequence), aşağıdaki koşulu sağlayan sonlu, boş olmayan $F_n \subseteq \Gamma$ kümelerinin bir dizisidir:
$$ \frac{\lvert gF_n \triangle F_n \rvert}{\lvert F_n \rvert} \to 0 \qquad \text{şu elemanların her biri için: } g \in \Gamma . $$ {#eq:flr-folner}
Bir Følner dizisi olan sayılabilir bir gruba **amenabl grup** (amenable group) denir.
:::

Kümelerin artması gerekmez, $\Gamma$'yı örtmeleri de gerekmez. Üreteçleri test etmek yeterlidir.

::: lemma lem:flr-generators (Üreteçler üzerinde test)
$S$, $\Gamma$'yı üretsin. @eq:flr-folner her $g \in S$ için sağlanıyorsa $(F_n)$ bir Følner dizisidir.
:::

::: proof
$s$ ile çarpma, $\Gamma$'nın birebir örten bir dönüşümüdür. Demek ki $\lvert s^{-1}F \triangle F \rvert = \lvert F \triangle sF \rvert$ ve $\lvert stF \triangle F \rvert \le \lvert stF \triangle sF \rvert + \lvert sF \triangle F \rvert = \lvert tF \triangle F \rvert + \lvert sF \triangle F \rvert$'dir. Böylece @eq:flr-folner koşulunu sağlayan $g$'ler bir alt grup oluşturur.
:::

::: example ex:flr-cubes (Küpler)
$Q_n = [0, n)^d$, $\mathbb{Z}^d$'nin $n^d$ noktalı küpü olsun. Bir birim vektör kadar adım, $Q_n$'den $n^{d-1}$ noktalık bir katmanı çıkarır ve içeri bir katman getirir. Değişen oran $\frac{2n^{d-1}}{n^d} = \frac2n$'dir. Demek ki küpler bir Følner dizisidir ve $\mathbb{Z}^d$ amenabldır. $d = 2$ için bunlar @sec:flr-opening kısmındaki karelerdir.
:::

İkinci tanım bütün sınırlı $\varphi : \Gamma \to \mathbb{R}$ fonksiyonlarından söz eder. $s \in \Gamma$ için $(L_s\varphi)(g) = \varphi(sg)$ olsun.

::: definition def:flr-mean (Değişmez ortalama)
Bir $\Gamma$ grubu için, sınırlı $\varphi : \Gamma \to \mathbb{R}$ fonksiyonlarının uzayı üzerinde, $m(1) = 1$ olan, $\varphi \ge 0$ için $m(\varphi) \ge 0$ olan ve bütün $s \in \Gamma$ için $m(L_s\varphi) = m(\varphi)$ olan bir $m$ doğrusal fonksiyoneline **grup üzerinde değişmez ortalama** (invariant mean on a group) denir.
:::

$A \subseteq \Gamma$ için $m(A) = m(1_A)$ yazarız. Demek ki $\Gamma$'nın her alt kümesi bir büyüklük alır. Bu, sonlu toplamsaldır, $m(sA) = m(A)$ ve $m(\Gamma) = 1$'dir, ama $m$ genel olarak bir ölçü değildir. $\mathbb{Z}$ üzerinde her noktanın büyüklüğü $0$'dır. Bir [[banach-limit|Banach limiti]], $\{0, 1, 2, \dots\}$ için böyle bir nesnedir (@def:hahn-banach-limit).

Üçüncü tanım, $\sum_g p(g) = 1$ olan $p : \Gamma \to [0, \infty)$ olasılıklarını kullanır. $p$'yi $s$ kadar taşır ve $(s \cdot p)(g) = p(s^{-1}g)$'yi elde ederiz. Uzaklık $\lVert p - q \rVert_1 = \sum_g \lvert p(g) - q(g) \rvert$'dir.

::: definition def:flr-reiter (Reiter koşulu)
Her sonlu $K \subseteq \Gamma$ ve her $\varepsilon > 0$ için $\Gamma$ üzerinde bir $p$ olasılığı bulunabiliyor ve bu $p$, bütün $s \in K$ için $\lVert s \cdot p - p \rVert_1 \le \varepsilon$ eşitsizliğini sağlıyorsa, $\Gamma$'nın sağladığı bu koşula **Reiter koşulu** (Reiter's condition) denir.
:::

Sonlu bir $F$ kümesi üzerindeki düzgün $p$ olasılığı için $\lVert s \cdot p - p \rVert_1 = \lvert sF \triangle F \rvert / \lvert F \rvert$'dir. Demek ki bir Følner dizisi olan bir grup bu koşulu sağlar. Teorem hiçbir şeyin yitirilmediğini söyler.

::: theorem thm:flr-folner (Tek bir özelliğin üç tanımı)
Sayılabilir bir $\Gamma$ grubu için şu ifadeler denktir.

1. $\Gamma$ amenabldır, yani bir Følner dizisi vardır.
2. Her sonlu $K \subseteq \Gamma$ ve her $\varepsilon > 0$ için öyle bir sonlu, boş olmayan $F \subseteq \Gamma$ vardır ki bütün $s \in K$ için $\lvert sF \triangle F \rvert \le \varepsilon \lvert F \rvert$'dir.
3. $\Gamma$ üzerinde bir değişmez ortalama vardır.
4. $\Gamma$, Reiter koşulunu sağlar.
:::

@fig:flr-definitions ispatı gösterir. Sonraki lemmaya @sec:flr-invariant kısmında yeniden ihtiyacımız olacak.

::: figure fig:flr-definitions {fig=n16-flr-definitions width=0.95}
@thm:flr-folner içindeki dört ifade ve her adım için kullanılan araç.
:::

::: lemma lem:flr-separation (Hiçbir olasılık neredeyse değişmez değilse)
Reiter koşulunun sonlu $K$ kümesi ve bir $\varepsilon > 0$ için sağlanmadığını varsayalım. O zaman her $s \in K$ için bir tane olmak üzere sınırlı $\varphi_s : \Gamma \to \mathbb{R}$ fonksiyonları ve bir $\delta > 0$ vardır ve bunlar için
$$ \sum_{s \in K} \big( \varphi_s(sg) - \varphi_s(g) \big) \ge \delta \qquad \text{şu elemanların her biri için: } g \in \Gamma . $$ {#eq:flr-separation}
:::

::: proof
$E$, $\ell^1(\Gamma)$'daki $u = (u_s)_{s \in K}$ ailelerinin $\sum_s \lVert u_s \rVert_1$ normuyla normlu uzayı olsun. $C \subseteq E$, $\Gamma$ üzerindeki bütün $p$ olasılıkları için $(s \cdot p - p)_{s \in K}$ ailelerinin kümesi olsun. Bu küme dışbükeydir. Varsayım gereğince $C$'nin her elemanının normu $\varepsilon$'dan büyüktür, dolayısıyla $0$, $\overline{C}$'de değildir.

$\overline{C}$ ile $\{0\}$'ın kesin ayrılması (@thm:hahn-separation-strict) gereğince, $E$ üzerinde sürekli bir doğrusal fonksiyonel ve bir $\delta > 0$ vardır ve fonksiyonel $C$ üzerinde en az $\delta$'dır. Bu, $u_s$ parçalarının fonksiyonellerinin toplamıdır. @thm:bop-dual-ell1 gereğince bunlar sınırlı $\varphi_s$ fonksiyonlarıyla verilir, dolayısıyla $u$'daki değeri $\sum_s \sum_h \varphi_s(h) u_s(h)$'dir. Şimdi $p$, $g$'deki nokta kütlesi olsun. O zaman $s \cdot p$, $sg$'deki nokta kütlesidir ve değer, @eq:flr-separation eşitsizliğinin sol tarafıdır.
:::

::: proof
*@thm:flr-folner ispatı. 1'den 3'e.* $L$ bir Banach limiti olsun (@thm:hahn-banach-limit-exists). $m(\varphi)$, $L$'nin, $\varphi$'nin $F_1, F_2, \dots$ üzerindeki ortalamalarının dizisindeki değeri olsun. O zaman $m$ doğrusaldır, $m(1) = 1$'dir ve $\varphi \ge 0$ için $m(\varphi) \ge 0$'dır. $\varphi(sg)$'nin $g \in F_n$ üzerinden toplamı, $\varphi$'nin $sF_n$ üzerindeki toplamıdır. Demek ki $L_s\varphi$ ve $\varphi$'nin $F_n$ üzerindeki ortalamaları arasındaki fark en çok $\sup \lvert \varphi \rvert \cdot \lvert sF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$'dır. Bir Banach limiti, limiti $0$ olan bir dizide $0$'dır, dolayısıyla $m(L_s\varphi) = m(\varphi)$'dir.

*3'ten 4'e.* $m$ bir değişmez ortalama olsun ve Reiter koşulunun sağlanmadığını varsayalım. $m$'yi @eq:flr-separation eşitsizliğine uygulayalım. Sol taraf $\sum_s \big( m(L_s\varphi_s) - m(\varphi_s) \big) = 0$, sağ taraf $\delta > 0$ verir. Bu bir çelişkidir.

*4'ten 2'ye.* $K$ boş olmasın ve $p$, $\sum_{s \in K} \lVert s \cdot p - p \rVert_1 < \varepsilon$ olan bir olasılık olsun. $t > 0$ için $F_t = \{ g : p(g) > t \}$ olsun. Bu küme sonludur. $p(g)$ sayısı, $g \in F_t$ olan $t > 0$ değerlerinin kümesinin uzunluğudur. Bütün terimler negatif değildir, dolayısıyla toplam ile integralin yerlerini değiştirebiliriz ve $\int_0^\infty \lvert F_t \rvert \, dt = \sum_g p(g) = 1$ olur. Aynı biçimde $\lvert p(s^{-1}g) - p(g) \rvert$, $g$'nin $sF_t$ ve $F_t$'nin tam olarak birinde olduğu $t$ değerlerinin kümesinin uzunluğudur. Demek ki
$$ \int_0^\infty \sum_{s \in K} \lvert sF_t \triangle F_t \rvert \, dt = \sum_{s \in K} \lVert s \cdot p - p \rVert_1 < \varepsilon = \int_0^\infty \varepsilon \lvert F_t \rvert \, dt . $$ {#eq:flr-layers}
Böylece bir $t$ için $\sum_s \lvert sF_t \triangle F_t \rvert < \varepsilon \lvert F_t \rvert$'dir ve o zaman $F_t$ boş değildir.

*2'den 1'e.* $\Gamma$'yı $K_1 \subseteq K_2 \subseteq \cdots$ sonlu kümelerinin birleşimi olarak yazalım. $F_n$, $K_n$ ve $\varepsilon = \frac1n$ için 2'deki küme olsun. Her $g$ bütün büyük $n$'ler için $K_n$'dedir, dolayısıyla @eq:flr-folner sağlanır.
:::

$(F_n)$ bir Følner dizisiyse $F_n^{-1}$ kümelerinin sağdan adımlar için sınırları küçüktür.

::: check chk:flr-means
1. $m$, $\mathbb{Z}$ üzerinde bir değişmez ortalama olsun. $m(\{0, 5\})$ nedir ve $3$'ün katlarının $A$ kümesi için $m(A)$ nedir?
2. $\mathbb{Z}$ üzerinde, $\{0, 1, 2, \dots\}$ kümesindeki değerleri farklı olan iki değişmez ortalama bulun. (İpucu: iki Følner dizisi kullanın.)
:::
