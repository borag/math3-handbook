---
title: $\mathbb{R}^n$ üzerinde Lebesgue ölçüsü
source: content/N6-measure/03-lebesgue-measure/07-omeas-rn.md
source_hash: "8cd027f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki her şey $\mathbb{R}^n$ içinde, aralıkların yerine kutularla da işler. Kutu, sınırlı aralıkların $B = I_1 \times \dots \times I_n$ çarpımıdır ve hacmi $|B| = \ell(I_1) \cdots \ell(I_n)$ olur.

## Dış ölçü ve kutular

$E \subseteq \mathbb{R}^n$ kümesinin Lebesgue dış ölçüsü şudur:
$$ m^*(E) = \inf \Big\{ \sum_k |B_k| : B_k \text{ açık kutular}, \ E \subseteq \bigcup_k B_k \Big\}, $$ {#eq:omeas-outer-rn}
ve bir küme, bu $m^*$ için Carathéodory testini geçiyorsa Lebesgue ölçülebilirdir. @prop:omeas-outer-properties ispatı kelimesi kelimesine işler, bu yüzden $m^*$ bir dış ölçüdür ve @thm:omeas-caratheodory bize $\mathcal{L}(\mathbb{R}^n)$ $\sigma$-cebirini ve bunun üzerindeki $m$ ölçüsünü verir. Boyut önem taşıdığında $m_n$ yazarız.

Yeni iş, @thm:omeas-interval teoreminin benzerini göstermektir. Düzlemde $Q = [0, 2] \times [0, 1]$ kümesini $(-0.1, 1.2) \times (-0.1, 1.1)$ ve $(0.9, 2.1) \times (-0.2, 1.2)$ açık dikdörtgenleriyle örtün. Bütün kenarlardan geçen doğrular düzlemi hücrelere böler. Bir hücre, örten bir dikdörtgenin yarı içinde yarı dışında olamaz, bu yüzden $Q$'nun her hücresi bunlardan birinin içinde kalır. $Q$'nun alanı hücrelerinin alanları toplamıdır ve her hücre, örten dikdörtgenlerin alanlarında en az bir kez sayılır. Bu yüzden örten dikdörtgenlerin alanları toplamı en az $2$ eder.

::: proposition prop:omeas-box
Açık, kapalı ya da ikisi de olmayan her $B \subseteq \mathbb{R}^n$ kutusu için $m^*(B) = |B|$.
:::

::: proof
$Q$ kapalı bir kutu olsun. $Q$'yu biraz büyütmek, hacmi $|Q|$'ya yakın açık bir kutu verir, bu yüzden $m^*(Q) \le |Q|$. Şimdi açık $B_k$ kutuları $Q$'yu örtsün. Heine ve Borel teoremi gereğince bunların sonlu tanesi, $B_1, \dots, B_N$, $Q$'yu örter. Her $i$ koordinatında $Q, B_1, \dots, B_N$ kutularının $i$. kenarlarının bütün uç noktalarını sıralayın. Bu noktalar $\mathbb{R}$'yi aralıklara, aralıkların çarpımları da $\mathbb{R}^n$'yi hücrelere böler. Her hücre, ardışık sıralanmış noktalar arasındaki aralıkların çarpımıdır, bu yüzden her $B_j$ kutusu için açık hücre ya $B_j$'nin içindedir ya da onunla ayrıktır. $Q$'nun her hücresinin bir $B_j$ içinde bir noktası vardır, dolayısıyla hücre $B_j$'nin kapanışında kalır. Hacim, bir kutunun hücreleri üzerinde toplamsaldır: $\prod_i \ell(I_i) = \prod_i \sum_r \ell(I_{i,r})$ çarpımını açın. Böylece şunu buluruz:
$$ |Q| = \sum_{\text{hücre } P \subseteq Q} |P| \le \sum_{j=1}^{N} \ \sum_{\text{hücre } P \subseteq \overline{B_j}} |P| = \sum_{j=1}^{N} |B_j|. $$
Yani $m^*(Q) = |Q|$. Herhangi bir $B$ kutusu, hacimleri $|B|$'ye yakın iki kapalı kutunun arasında kalır, bu da $m^*(B) = |B|$ verir.
:::

@lem:omeas-half-line ispatı $\{x : x_i > a\}$ yarı uzayları için işler, çünkü $x_i = a$ hiperdüzlemi her kutuyu, hacimlerinin toplamı onun hacmine eşit olan iki kutuya böler. Her açık küme, köşeleri rasyonel olan açık kutuların sayılabilir birleşimidir, bu yüzden her Borel kümesi ölçülebilirdir ve her kutu için $m(B) = |B|$ olur. @thm:omeas-regularity ispatı da aynı biçimde yürür.

## Kareleri saymak

Düzlemi kenarı $2^{-k}$ olan karelere bölün. $E$'nin içinde kalan kareler $m(E)$ için bir alt sınır, $E$ ile kesişen kareler bir üst sınır verir. @fig:omeas-dyadic-disc bunu birim disk için yapar.

::: figure fig:omeas-dyadic-disc {fig=n6-omeas-dyadic-disc width=0.95}
Kenarı $\frac12$, $\frac14$ ve $\frac18$ olan kare ızgaraların üzerinde birim disk. Koyu kareler diskin içindedir; açık renkli kareler diskle kesişir ama onun içinde değildir. Koyu alan ve toplam alan, $\pi$ için alttan ve üstten sınır verir.
:::

::: algorithm alg:omeas-dyadic (İç ve dış dyadik sayımlar)
1. girdi: köşeleri kenarı $h = 2^{-k}$ olan ızgarada bulunan bir $R$ kutusunun içinde kapalı bir $E$ kümesi
2. $a = 0$ ve $A = 0$ olsun
3. $R$'nin ızgarasındaki kenarı $h$ olan her kapalı $Q$ karesi için:
4. | $Q \subseteq E$ ise $a = a + 1$ olsun
5. | $Q \cap E \ne \varnothing$ ise $A = A + 1$ olsun
6. $a h^2$ ve $A h^2$ değerlerini döndürün
:::

3'ten 5'e kadar olan adımlar şu satırlardır. Küme, 4. ve 5. adımlara `Contains` ve `Meets` yöntemleriyle cevap verir.

```go file=examples/N6/outer/outer.go region=dyadic
for i := 0; i < nx; i++ {
    for j := 0; j < ny; j++ {
        q := Box{r.X0 + float64(i)*h, r.Y0 + float64(j)*h,
            r.X0 + float64(i+1)*h, r.Y0 + float64(j+1)*h}
        if s.Contains(q) {
            inner++
        }
        if s.Meets(q) {
            outer++
        }
    }
}
```

Kareler yalnızca ölçüsü $0$ olan kenarlar boyunca çakışır, bu yüzden $a h^2 \le m(E) \le A h^2$ olur. Birim disk için program şu sınırları verir.

| $k$ | iç alan | dış alan | fark |
|---|---|---|---|
| 1 | 1 | 4 | 3 |
| 5 | 3.007812 | 3.253906 | 0.246094 |
| 10 | 3.137589 | 3.145397 | 0.007809 |

$k$ bir arttığında fark yarıya iner: alanı $4^{-k}$ olan yaklaşık $8 \cdot 2^k$ kare çemberle kesişir.

## Jordan içeriği

N2, Jordan ölçülebilir, yani sınırının içeriği sıfır olan bir $D$ kümesine (@def:jordan-measurable) $v(D) = \int 1_D$ hacmini vermişti. $1_D$'nin bir ızgara üzerindeki alt ve üst Riemann toplamları, @alg:omeas-dyadic algoritmasının iç ve dış alanlarıdır.

::: proposition prop:omeas-jordan
Her Jordan ölçülebilir $D \subseteq \mathbb{R}^n$ kümesi Lebesgue ölçülebilirdir ve $m(D) = v(D)$.
:::

::: proof
$\partial D$ sınırının içeriği sıfırdır, bu yüzden her $\varepsilon > 0$ için toplam hacmi $\varepsilon$'dan küçük sonlu sayıda kutuyla örtülebilir. Yani $m^*(\partial D) = 0$. $D$'nin içi açıktır, dolayısıyla Borel kümesidir. $D$, içinin ve dış ölçüsü $0$ olan $D \cap \partial D$ kümesinin birleşimi olduğundan ölçülebilirdir.

Kenarı $2^{-k}$ olan ızgara için iç alan $a_k$ ve dış alan $A_k$, yukarıdaki gibi $a_k \le m(D) \le A_k$ eşitsizliğini sağlar. Bunlar, o ızgara için $1_D$'nin alt ve üst toplamıdır. $1_D$ Riemann integrallenebilir olduğundan (N2, @thm:mult-integrable-content-zero), $k \to \infty$ iken iki toplam da $\int 1_D = v(D)$ değerine yakınsar. Yani $m(D) = v(D)$.
:::

Karşıtı geçerli değildir. $S$ şişman Cantor kümesi ve $E = S \times [0, 1]$ olsun. $S_k \times [0, 1]$ kümelerinin alanı $\frac12 + 2^{-k-1}$'dir ve azalarak $E$'ye yakınsar, bu yüzden $m(E) = \frac12$. Ama hiçbir kare $E$'nin içinde kalmaz, bu yüzden her iç sayım $0$'dır, dış sayımlar ise $\frac12$'ye yakınsar (@exr:omeas-dyadic-counts). Yani $E$ Jordan ölçülebilir değildir, ama bir Lebesgue ölçüsü vardır.

## Ötelemeler ve genişletmeler

::: proposition prop:omeas-dilation
$E \subseteq \mathbb{R}^n$ Lebesgue ölçülebilir, $x \in \mathbb{R}^n$ ve $r \ne 0$ olsun. O zaman $E + x$ ve $rE$ Lebesgue ölçülebilirdir ve
$$ m(E + x) = m(E), \qquad m(rE) = |r|^n \, m(E). $$ {#eq:omeas-dilation}
:::

@fig:omeas-dilation, üç birim kareden oluşan bir L ve $r = 2$ için $|r|^n$ çarpanını gösterir.

::: figure fig:omeas-dilation {fig=n6-omeas-dilation width=0.75}
Solda: üç birim kareden oluşan bir $E$ kümesi. Sağda: $2E$ kümesi. $E$'nin her birim karesi, dört birim kareden oluşan kenarı $2$ olan bir kareye dönüşür (biri çerçevelenmiştir), bu yüzden $m(2E) = 4 \cdot 3 = 12$.
:::

::: proof
$\phi(y) = ry + x$ dönüşümü bir $B$ kutusunu, bütün kenarları $|r|$ ile çarpılmış bir kutuya taşır, bu yüzden $|\phi(B)| = |r|^n |B|$. $E$'nin açık kutularla örtüleri $\phi(E)$'nin örtülerine gider, tersi de geçerlidir, bu yüzden her $S$ kümesi için $m^*(\phi(S)) = |r|^n m^*(S)$. Sonra @prop:omeas-translate-line ispatı, $\phi(E)$'nin testi geçtiğini gösterir.
:::

Bölüm 11, bir $T$ doğrusal dönüşümü için $m(T(E)) = |\det T| \, m(E)$ genel kuralını ispatlar. @eq:omeas-dilation bunun $T = r I$ halidir.

## Tek bir değişmez ölçü

İspat yine küpleri sayar. $k$ düzeyindeki dyadik küpler, $j_i$ tam sayılar olmak üzere $\prod_i (j_i 2^{-k}, (j_i + 1) 2^{-k}]$ kutularıdır. Bunlar birbirinin ötelemeleridir ve $2^{nk}$ tanesi $(0, 1]^n$ kümesini oluşturur.

::: theorem thm:omeas-translation-unique (Lebesgue ölçüsünün tekliği)
$\mu$, $\mathbb{R}^n$'nin Borel kümeleri üzerinde bir ölçü olsun. Her Borel kümesi $E$ ve her $x \in \mathbb{R}^n$ için $\mu(E + x) = \mu(E)$ olsun ve $c = \mu((0, 1]^n) < \infty$ olsun. O zaman Borel kümeleri üzerinde $\mu = c \, m$ olur. Özel olarak Lebesgue ölçüsü, $(0, 1]^n$ kümesine $1$ ölçüsünü veren, öteleme altında değişmez tek Borel ölçüsüdür.
:::

::: proof
$k$ düzeyindeki bir $P$ dyadik küpünün, $(0, 1]^n$ kümesini oluşturan $2^{nk}$ ötelemesi vardır, bu yüzden $2^{nk} \mu(P) = c$ ve $\mu(P) = c \, 2^{-nk} = c \, m(P)$. Her sınırlı küme $(0, 1]^n$'nin sonlu sayıda ötelemesinde kalır, bu yüzden $\mu$ sınırlı kümelerde sonludur.

$B = \prod_i (a_i, b_i]$ sınırlı yarı açık bir kutu olsun. $D_k$, $B$'nin içinde kalan $k$ düzeyindeki dyadik küplerin birleşimi, $D_k'$ de $B$ ile kesişenlerin birleşimi olsun. O zaman $D_k \subseteq B \subseteq D_k'$ olur ve ikisi de, üzerinde $\mu = c \, m$ olan küplerin sonlu ayrık birleşimleridir. Böylece şunu buluruz:
$$ c \, m(D_k) \le \mu(B) \le c \, m(D_k'). $$
$2^{-k}$ yeterince küçük olunca $D_k \supseteq \prod_i (a_i + 2^{-k}, b_i - 2^{-k}]$ ve $D_k' \subseteq \prod_i (a_i - 2^{-k}, b_i + 2^{-k}]$ olduğundan iki sınır da $c \, m(B)$ değerine yakınsar. Yani $\mu(B) = c \, m(B)$.

$\mathcal{A}_n$, $-\infty \le a_i < b_i \le \infty$ olmak üzere $\prod_i (a_i, b_i]$ kutularının sonlu ayrık birleşimlerinin ailesi olsun. Doğrudaki gibi bu, Borel kümelerini üreten bir cebirdir ve $\mathcal{A}_n$ üzerinde $m$, $\sigma$-sonlu bir ön ölçüdür. Sınırsız bir kutu, sınırlı kutuların artan birleşimidir, bu yüzden aşağıdan süreklilikle $\mathcal{A}_n$ üzerinde $\mu = c \, m$ olur. $\mu$ ve $c \, m$ ikisi de $\mathcal{A}_n$ üzerindeki $\sigma$-sonlu $c \, m$ ön ölçüsünü genişleten Borel ölçüleridir, bu yüzden @thm:omeas-extension gereğince eşittirler.
:::

$c < \infty$ koşulu önemlidir. Her boş olmayan Borel kümesine $\infty$ ölçüsünü veren ölçü öteleme altında değişmezdir, sayma ölçüsü de öyledir. İkisi de $m$'nin bir katı değildir.

::: check chk:omeas-rn
1. Köşeleri $(0, 0)$, $(1, 0)$, $(0, 1)$ olan üçgenin $m_2$ ölçüsünü @prop:omeas-jordan ile bulun ve köşegen kenarın neden $0$ ölçülü olduğunu söyleyin.
2. @fig:omeas-dyadic-disc içinde $k = 1$ için $16$ karenin hepsi diskle neden kesişir?
3. $E \subseteq \mathbb{R}^3$ ölçülebilir ve $m(E) = 5$ olsun. $m(-2E + (1, 1, 1))$ değerini bulun.
:::
