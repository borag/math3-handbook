---
title: Doğru sabitle Gauss matrisleri
source: content/P8-high-dimensional-probability/08-gaussian-comparison/06-gcp-matrices.md
source_hash: "61b4a853"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, elemanları bağımsız $N(0, 1)$ değişkenleri olan bir $m \times n$ matris olsun. Bölüm 6 bu matrisin tekil değerlerini ağlarla, $6$ ve $12$ gibi sabitlerle sınırlar. Karşılaştırma $1$ sabitini verir. En uç tekil değerler şunlardır (@eq:rmn-extreme):
$$ s_1(G) = \max_{\lvert x \rvert = 1} \max_{\lvert y \rvert = 1} \langle G x, y \rangle , \qquad s_n(G) = \min_{\lvert x \rvert = 1} \max_{\lvert y \rvert = 1} \langle G x, y \rangle \quad (m \ge n) , $$ {#eq:gcp-minmax}
burada $x \in \mathbb{R}^n$ ve $y \in \mathbb{R}^m$. $mn$ tane Gauss sayısı kullanan $\langle Gx, y \rangle$ değişkenlerini, bunlardan yalnızca $n + m$ tane kullanan değişkenlerle karşılaştırırız.

::: lemma lem:gcp-product (İkililer üzerinde iki süreç) {lean="none: a computation for the two theorems below"}
$G$, $\gamma \sim N(0, 1)$ ile $\mathbb{R}^n$ içindeki $g$ ve $\mathbb{R}^m$ içindeki $h$ standart Gauss vektörleri bağımsız olsun. $x \in \mathbb{R}^n$ ve $y \in \mathbb{R}^m$ için şöyle tanımlayalım:
$$ A_{xy} = \langle G x, y \rangle + \lvert x \rvert \lvert y \rvert \gamma , \qquad B_{xy} = \lvert y \rvert \langle g, x \rangle + \lvert x \rvert \langle h, y \rangle . $$ {#eq:gcp-product}
O zaman $\mathbb{E} A_{xy}^2 = \mathbb{E} B_{xy}^2$ eşitliği bütün $(x, y)$ için geçerlidir. Bütün ikililer için $\mathbb{E} A_{xy} A_{x'y'} \ge \mathbb{E} B_{xy} B_{x'y'}$ olur ve $x = x'$ ya da $y = y'$ ise eşitlik vardır.
:::

::: proof
$G$'nin elemanları $\mathbb{E} \langle Gx, y \rangle \langle G x', y' \rangle = \sum_{i,j} y_i x_j y'_i x'_j = \langle x, x' \rangle \langle y, y' \rangle$ eşitliğini verir. Böylece şunu elde ederiz:
$$ \mathbb{E} A_{xy} A_{x'y'} - \mathbb{E} B_{xy} B_{x'y'} = \big( \lvert x \rvert \lvert x' \rvert - \langle x, x' \rangle \big) \big( \lvert y \rvert \lvert y' \rvert - \langle y, y' \rangle \big) . $$
Cauchy ve Schwarz eşitsizliği gereğince her iki çarpan da en az $0$'dır. Birincisi $x = x'$ için, ikincisi $y = y'$ için $0$'dır.
:::

$\mathbb{R}^k$ içindeki bir standart Gauss vektörü $g^{(k)}$ olmak üzere, bu vektörün ortalama uzunluğunu $a_k = \mathbb{E} \lvert g^{(k)} \rvert$ ile gösteririz. @eq:rvd-mean-length gereğince $a_k = \sqrt2 \, \Gamma(\frac{k+1}2) / \Gamma(\frac k2)$ olur. $a_k \le \sqrt k$ eşitsizliği geçerlidir ve $\sqrt k - a_k$ farkı $k$ büyüdükçe azalır (@exr:gcp-mean-length).

::: theorem thm:gcp-gaussian-matrix (Bir Gauss matrisinin tekil değerleri) {lean="none: not in Mathlib"}
$G$, elemanları bağımsız $N(0, 1)$ değişkenleri olan bir $m \times n$ matris olsun. O zaman $\mathbb{E} s_1(G) \le a_m + a_n \le \sqrt m + \sqrt n$ olur. $m \ge n$ ise şu geçerlidir:
$$ \sqrt m - \sqrt n \le a_m - a_n \le \mathbb{E} s_n(G) \le \mathbb{E} s_1(G) \le \sqrt m + \sqrt n . $$ {#eq:gcp-gaussian-matrix}
$s_1(G) \ge \sqrt m + \sqrt n + \tau$ olayının ve $m \ge n$ için $s_n(G) \le \sqrt m - \sqrt n - \tau$ olayının her birinin olasılığı en çok $e^{-\tau^2/2}$ olur; burada $\tau \ge 0$.
:::

::: proof
$E \subseteq S^{n-1}$ ve $F \subseteq S^{m-1}$ sonlu ve boş olmayan kümeler olsun. @lem:gcp-product ve @thm:gcp-slepian gereğince şu geçerlidir:
$$ \mathbb{E} \max_{x \in E, y \in F} \langle Gx, y \rangle = \mathbb{E} \max_{x \in E, y \in F} A_{xy} \le \mathbb{E} \max_{x \in E, y \in F} B_{xy} \le \mathbb{E} \lvert g \rvert + \mathbb{E} \lvert h \rvert = a_n + a_m . $$
İlk adımda, ortalaması $0$ olan ortak $\gamma$ terimini çıkardık. $E$ ve $F$, kürelerin sayılabilir yoğun alt kümelerine doğru büyüsün. @prop:gcp-suprema gereğince sol taraf $\mathbb{E} s_1(G)$ değerine yakınsar.

Alt sınır için @thm:gcp-gordon teoremini $x \in E$ satırları ve $y \in F$ sütunlarıyla kullanırız. O teoremdeki $X$'in rolünü $B$ tablosu, $Y$'nin rolünü $A$ üstlenir. Varyanslar aynıdır. Bir satırın içinde $x = x'$ olur ve uzaklıklar aynıdır. İki farklı satır için $A$'nın kovaryansı en az $B$'ninki kadardır, bu yüzden $B$'nin uzaklıkları en az $A$'nınkiler kadardır. Bu, varsayım 3'tür. Dolayısıyla şu geçerlidir:
$$ \mathbb{E} \min_{x \in E} \langle g, x \rangle + \mathbb{E} \max_{y \in F} \langle h, y \rangle = \mathbb{E} \min_{x \in E} \max_{y \in F} B_{xy} \le \mathbb{E} \min_{x \in E} \max_{y \in F} \langle Gx, y \rangle . $$ {#eq:gcp-gordon-finite}
$E$ ve $F$ önceki gibi büyüsün. Her $G$ matrisi için $(x, y) \mapsto \langle Gx, y \rangle$ fonksiyonu kompakt $S^{n-1} \times S^{m-1}$ kümesi üzerinde düzgün süreklidir, bu yüzden rastgele değişkenler kürelerin tamamına ait olanlara yakınsar. Bunlar $\lVert G \rVert_F$, $\lvert g \rvert$ ve $\lvert h \rvert$ ile sınırlıdır ve baskın yakınsaklık $-a_n + a_m \le \mathbb{E} s_n(G)$ eşitsizliğini verir. $\sqrt k - a_k$ azaldığı için $\sqrt m - a_m \le \sqrt n - a_n$ olur; bu da @eq:gcp-gaussian-matrix içindeki ilk eşitsizliktir.

Kuyruklar için $\lvert s_i(G) - s_i(G') \rvert \le \lVert G - G' \rVert \le \lVert G - G' \rVert_F$ eşitsizliğini kullanırız (@lem:weyl-singular). Demek ki $s_1$ ve $s_n$, $mn$ elemanın $1$-Lipschitz fonksiyonlarıdır ve @thm:lsi-herbst, $\mathbb{P}(s_1 \ge \mathbb{E} s_1 + \tau)$ ve $\mathbb{P}(s_n \le \mathbb{E} s_n - \tau)$ olasılıklarını $e^{-\tau^2/2}$ ile üstten sınırlar.
:::

@fig:gcp-matrices tekil değerleri iki sınırın yakınında gösteriyor. $m = 1000$ ve $n = 100$ için $21.6$ ile $41.6$ arasındaki aralık, her iki yandan $3$ genişletildiğinde, bütün tekil değerleri en az $1 - 2 e^{-9/2} \ge 0.97$ olasılıkla içerir.

::: figure fig:gcp-matrices {fig=p8-gcp-matrices width=0.85}
Noktalar, $m$'nin $13$ değerinin her biri için bir $m \times 100$ Gauss matrisinin en uç tekil değerleridir; bu $m$ değerleri $100$ ile $1300$ arasındadır. Düz eğriler $\sqrt m + \sqrt{100}$ ve $\sqrt m - \sqrt{100}$, kesikli eğri $\sqrt m$ eğrisidir.
:::

## Chevet eşitsizliği {#sec:gcp-chevet}

Üst sınırın ispatı noktaların yalnızca uzunluklarını kullanır. Bu yüzden başka kümeler için de işe yarar. Sınırlı ve boş olmayan bir $S$ kümesi için $r(S) = \sup_{y \in S} \lvert y \rvert$ yazarız.

::: theorem thm:gcp-chevet (Chevet eşitsizliği) {lean="none: not in Mathlib"}
$T \subseteq \mathbb{R}^n$ ve $S \subseteq \mathbb{R}^m$ sınırlı ve boş olmayan kümeler olsun. Her iki kümenin de $0$ noktasını içerdiğini ya da her bir kümenin $0$ etrafındaki bir küre üzerinde bulunduğunu varsayalım. O zaman şu geçerlidir:
$$ \mathbb{E} \sup_{x \in T, \, y \in S} \langle Gx, y \rangle \le r(S) \, \mathbb{E} \sup_{x \in T} \langle g, x \rangle + r(T) \, \mathbb{E} \sup_{y \in S} \langle h, y \rangle . $$ {#eq:gcp-chevet}
:::

Buna **Chevet eşitsizliği** (Chevet's inequality) denir. İki normun birim yuvarları için, rastgele bir doğrusal dönüşümün ortalama normunu sınırlar. Başka kümeler için sağdaki bir supremum negatif olabilir ve o zaman ispattaki son kestirim doğru değildir.

::: proof
Sonlu $E \subseteq T$ ve $F \subseteq S$ kümeleri için $M = \max_{E \times F} \langle Gx, y \rangle$ olsun ve $(x^*, y^*)$, $E \times F$ kümesinin sabit bir listesinde bu maksimuma ulaşan ilk ikili olsun. Bu ikili $G$'nin bir fonksiyonudur, dolayısıyla $\gamma$'dan bağımsızdır. Buna göre $\mathbb{E} \lvert x^* \rvert \lvert y^* \rvert \gamma = 0$ olur ve şu geçerlidir:
$$ \mathbb{E} M = \mathbb{E} \big( \langle G x^*, y^* \rangle + \lvert x^* \rvert \lvert y^* \rvert \gamma \big) \le \mathbb{E} \max_{E \times F} A_{xy} \le \mathbb{E} \max_{E \times F} B_{xy} $$
Bu, @lem:gcp-product ve @thm:gcp-slepian sonucudur. Ayrıca $B_{xy} \le \lvert y \rvert \sup_T \langle g, x \rangle + \lvert x \rvert \sup_S \langle h, y \rangle$ olur. $0 \in T$ ve $0 \in S$ ise her iki supremum da en az $0$'dır ve bu ifade en çok $r(S) \sup_T \langle g, x \rangle + r(T) \sup_S \langle h, y \rangle$ olur. Kümeler küreler üzerinde bulunuyorsa $\lvert x \rvert = r(T)$ ve $\lvert y \rvert = r(S)$ olur ve aynı sınır geçerlidir. Beklenen değerleri, sonra da $E$ ve $F$ üzerinden supremumu alın (@eq:gcp-sup-finite).
:::

::: check chk:gcp-matrices
1. @thm:gcp-chevet teoremindeki hangi $T$ ve $S$ kümeleri $G$'nin en büyük elemanının ortalamasını verir ve bundan hangi sınır çıkar?
2. @thm:gcp-gaussian-matrix teoremindeki üst sınır neden $m \ge n$ koşulunu gerektirmez?
:::
