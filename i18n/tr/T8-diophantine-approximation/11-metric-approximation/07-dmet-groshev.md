---
title: Doğrusal form sistemleri
source: content/T8-diophantine-approximation/11-metric-approximation/07-dmet-groshev.md
source_hash: "8a7d5a02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m, n \geq 1$ olsun. Şimdi $nm$ sayıyı rastgele seçiyoruz: $n$ satırlı ve $m$ sütunlu bir $A$ matrisinin elemanları, yani $\mathbb{T}^{nm} = [0, 1)^{nm}$ simidinin bir noktası. $q \in \mathbb{Z}^m$ için $\lVert Aq\rVert$, $Aq$'nun koordinatlarının tam sayılara olan uzaklıklarının en büyüğü olsun; $\lvert q\rvert$ de $q$'nun koordinatlarının mutlak değerlerinin en büyüğü olsun. Dirichlet teoremi, $\lVert Aq\rVert < \lvert q\rvert^{-m/n}$ ya da $Aq \in \mathbb{Z}^n$ olan sonsuz çoklukta $q$ verir (@cor:dgeo-infinitely-many).

::: theorem thm:dmet-groshev (Khinchin ve Groshev) {lean="none: Mathlib has only the convergent half, for one number"}
$\psi \geq 0$ artmayan olsun ve $m \geq 2$ olsun. $\sum_rr^{m-1}\psi(r)^n = \infty$ ise, hemen hemen her $A$ için $\lVert Aq\rVert < \psi(\lvert q\rvert)$ olan sonsuz çoklukta $q \in \mathbb{Z}^m$ vardır. Toplam yakınsaksa, hemen hemen hiçbir $A$ için böyle sonsuz çoklukta $q$ yoktur.
:::

Bu teoreme **Khinchin-Groshev teoremi** (Khinchin-Groshev theorem) denir [@groshev1938]. Teorem $m = 1$ için de doğrudur. $m = n = 1$ durumu @cor:dmet-khinchin ile verilir. Khinchin, $m = 1$, $n \geq 2$ durumunu, $q\psi(q)^n$ ifadesinin azalan olması biçimindeki daha güçlü koşul altında ispatladı [@khinchin1926]. Artmayan her $\psi$ için geçerli olan biçim [@beresnevichvelani2009] kaynağındadır ve onu ispatsız ifade ediyoruz. $m \geq 2$ için ispat, tek bir sayı için olandan daha kolaydır, çünkü paralel olmayan iki vektör bağımsız kümeler verir (@fig:dmet-strips).

::: figure fig:dmet-strips {fig=t8-dmet-strips width=0.95}
$m = 2$, $n = 1$ için simit. Solda: $\lVert x + 2y\rVert < \frac18$ şeritleri. Ortada: $\lVert2x - y\rVert < \frac18$ şeritleri. Her kümenin ölçüsü $\frac14$'tür. Sağda: kesişimin ölçüsü $\frac1{16} = \frac14 \cdot \frac14$ olur.
:::

::: lemma lem:dmet-independent (Paralel olmayan vektörler) {lean="none: Mathlib has no such statement on the torus"}
$0 \leq \psi \leq \frac12$ olsun ve $q \in \mathbb{Z}^m$, $q \neq 0$ için $B_q = \{ A \in \mathbb{T}^{nm} : \lVert Aq\rVert < \psi(\lvert q\rvert) \}$ olsun. O hâlde $\operatorname{leb}(B_q) = (2\psi(\lvert q\rvert))^n$ olur. $q$ ve $q'$ paralel değilse $\operatorname{leb}(B_q \cap B_{q'}) = \operatorname{leb}(B_q)\operatorname{leb}(B_{q'})$ olur.
:::

::: proof
$n$ satır için koşullar aynıdır ve her biri kendi satırıyla ilgilidir. Bu yüzden çarpım ölçüsü gereğince (N6, @thm:fub-product-measure) her iki iddia $n = 1$ durumundan çıkar. $x \in \mathbb{T}^m$ bu satır olsun.

$q$ ve $q'$ paralel değilse, $\mathbb{R}^m$'den $\mathbb{R}^2$'ye giden $T(x) = (x \cdot q, x \cdot q')$ doğrusal dönüşümü örtendir. Bu dönüşüm $1$ modunda $\mathbb{T}^m$'den $\mathbb{T}^2$'ye bir dönüşüm verir. Bir $F \subseteq \mathbb{T}^2$ Borel kümesi için $\nu(F)$, $T(x) \in F$ olan $x \in \mathbb{T}^m$ noktalarının kümesinin ölçüsü olsun. O hâlde her $y$ için $\nu(F + T(y)) = \nu(F)$ olur, çünkü $\mathbb{T}^m$'nin ölçüsü ötelemeler altında değişmez. Demek ki $\nu$, $\mathbb{T}^2$'nin bütün ötelemeleri altında değişmezdir. Onu $1$ periyoduyla $\mathbb{R}^2$'ye genişletin. Lebesgue ölçüsünün biricikliği gereğince (N6, @thm:omeas-translation-unique) $\nu = \operatorname{leb}$ olur. $\lVert x \cdot q\rVert < \psi(\lvert q\rvert)$ ve $\lVert x \cdot q'\rVert < \psi(\lvert q'\rvert)$ koşulları birlikte, $\mathbb{T}^2$ içinde iki kümenin çarpımını betimler; bu çarpımın ölçüsü $2\psi(\lvert q\rvert) \cdot 2\psi(\lvert q'\rvert)$ olur. Aynı akıl yürütme $x \mapsto x \cdot q$ ile ilk iddiayı verir.
:::

Artık @thm:dmet-groshev için ispatı verebiliriz.

::: proof
$\psi_1 = \min(\psi, \frac12)$ olsun. Bu fonksiyon artmayandır. Her $r$ için $\psi(r) \geq \frac12$ ise $\sum r^{m-1}\psi_1(r)^n = \infty$ olur. Aksi hâlde bir yerden sonra $\psi_1 = \psi$ olur. Demek ki $\psi$ ve $\psi_1$ için toplamların ya ikisi de yakınsar ya da ikisi de ıraksar. Yakınsak durumda $\psi$, $0$'a yakınsar; bu yüzden büyük $\lvert q\rvert$ için $\psi$ ve $\psi_1$ koşulları aynıdır. Iraksak durumda $\psi_1$ için bir çözüm, $\psi$ için de bir çözümdür. Bu yüzden $\psi \leq \frac12$ olsun.

*Yakınsaklık.* $\lvert q\rvert = r$ ise $m$ koordinattan biri $\pm r$'dir ve ötekiler en çok $2r + 1 \leq 3r$ değer alır. Demek ki en çok $2m3^{m-1}r^{m-1}$ vektör için $\lvert q\rvert = r$ olur ve $\sum_q\operatorname{leb}(B_q)$, en çok bir sabit çarpı $\sum_rr^{m-1}\psi(r)^n < \infty$ kadardır. Borel ve Cantelli lemması iddiayı verir.

*Iraksaklık.* $P$, $0$ olmayan ilk koordinatı pozitif olan ilkel $q \in \mathbb{Z}^m$ vektörlerinin kümesi olsun. $P$'nin farklı iki elemanı paralel değildir. $r \geq 1$ için $P$ kümesi, $q_1 = r$ olan, $1 \leq q_2 \leq r$ ve $q_2$ ile $r$ aralarında asal olan, $i \geq 3$ için de $0 \leq q_i \leq r$ olan bütün $q$ vektörlerini içerir. Demek ki $P$'nin en az $\varphi(r)r^{m-2}$ elemanı için $\lvert q\rvert = r$ olur. @eq:dmet-phi-block gereğince, büyük $k$ için $2^k < \lvert q\rvert \leq 2^{k+1}$ olan elemanlar şunu sağlar:
$$ \sum_q\operatorname{leb}(B_q) \geq \psi(2^{k+1})^n2^{k(m-2)}\frac{4^k}2 = \tfrac12 \, 2^{km}\psi(2^{k+1})^n \geq 2^{-2m-1}\sum_{2^{k+1}<r\leq2^{k+2}}r^{m-1}\psi(r)^n . $$ {#eq:dmet-groshev-blocks}
Son adımda toplamın $2^{k+1}$ terimi vardır ve her biri en çok $2^{(k+2)(m-1)}\psi(2^{k+1})^n$ olur. Demek ki $\sum_{q\in P}\operatorname{leb}(B_q) = \infty$ olur. $q \in P$ olan $B_q$ kümeleri ikişer ikişer bağımsızdır. @lem:dmet-quasi-independence gereğince hemen hemen her $A$ bu kümelerin sonsuz tanesinde bulunur.
:::

Bir sıfır-bir yasasına ihtiyacımız olmadı: kesin bağımsızlık tam ölçüyü hemen verir.

::: example ex:dmet-one-form (İki değişkenli bir doğrusal form)
$m = 2$, $n = 1$ ve $\psi(r) = r^{-2}$ olsun. Her $(x, y)$ için Dirichlet teoremi, $\lVert q_1x + q_2y\rVert < \lvert q\rvert^{-2}$ olan sonsuz çoklukta $q$ ya da bir $q \neq 0$ için $q_1x + q_2y$ ifadesinin bir tam sayı değerini verir. Teorem bununla uyuşur, çünkü $\sum r \cdot r^{-2} = \infty$ olur. $\lvert q\rvert = r \geq 2$ olan $8\varphi(r)$ ilkel vektör vardır; yani işaret farkıyla $4\varphi(r)$, $r = 1$ için de işaret farkıyla $4$ vektör vardır. $\psi$, $\frac12$ değerinde kesilirse, $\lvert q\rvert \leq Q$ için ölçülerin toplamı şudur:
$$ 4 + 8\sum_{2\leq r\leq Q}\frac{\varphi(r)}{r^2} = 12.89\ldots, \quad 23.97\ldots, \quad 35.17\ldots \quad \text{şu değerler için: } Q = 10, \, 100, \, 1000 . $$ {#eq:dmet-one-form}
Bu toplam $\frac{48}{\pi^2}\log Q$ gibi büyür. $\psi(r) = \frac1{r^2\log r}$ için $\sum r\psi(r)$ toplamı yine ıraksar ve hemen hemen bütün ikililerin sonsuz çoklukta çözümü vardır. $(x, y)$'nin kötü yaklaşılabilir bir satır olduğu ikililerin ise yalnızca sonlu çoklukta çözümü vardır (@def:dgeo-bad).
:::

::: check chk:dmet-groshev
1. Hangi $\tau$ değerleri için hemen hemen her $A$ için $\lVert Aq\rVert < \lvert q\rvert^{-\tau}$ olan sonsuz çoklukta $q$ vardır?
2. $m = 2$, $n = 1$ olsun. $\operatorname{leb}(B_q \cap B_{2q})$ değerini, $q = (1, 0)$ ve $\psi(1) = \psi(2) = \frac18$ için ölçülerin çarpımıyla karşılaştırın.
3. İspat $m \geq 2$ koşulunu nerede kullanır?
:::
