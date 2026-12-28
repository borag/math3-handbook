---
title: Her manifold bir Öklid uzayında kapalı bir kümedir
source: content/G9-differential-topology/01-sard-theorem/07-msrd-whitney.md
source_hash: "08307511"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4, her kompakt $n$-manifoldu $\mathbb{R}^{2n+1}$ içine gömdü (@thm:pou-whitney). Kompakt olmayan bir manifold ise kendi yakınına geri dönebilir.

::: example ex:msrd-closed-curves (Üç eğri)
1. $t \mapsto (t, \sin t)$ dönüşümü $\mathbb{R}$'nin düzleme bir gömmesidir ve görüntüsü kapalıdır.
2. $t \mapsto (e^t\cos t, e^t\sin t)$ spirali birebir bir daldırmadır. $t \to -\infty$ iken orijine gider, bu yüzden görüntüsü kapalı değildir. Dönüşüm has değildir: kapalı birim diskin ters görüntüsü $(-\infty, 0]$ aralığıdır.
3. Bir koordinat daha eklenince spiral $t \mapsto (e^t\cos t, e^t\sin t, t)$ olur. Bu dönüşüm hastır ve görüntüsü $\mathbb{R}^3$ içinde kapalıdır.
:::

Has ve birebir bir daldırma, görüntüsü kapalı olan bir gömmedir (@thm:sie-proper-embedding). Hedef bir Öklid uzayı ise buna **kapalı Whitney gömmesi** (closed Whitney embedding) deriz. Üçüncü eğri, bir dönüşümün nasıl has yapılacağını gösterir: koordinat olarak bir [[exhaustion-function|tüketme fonksiyonu]] ekleriz. Sonra boyutu izdüşümlerle düşürürüz.

## İzdüşümler

Bir $a \in S^{N-1}$ birim vektörü için $\pi_a(x) = x - (x \cdot a)a$, $\mathbb{R}^N$'nin $a^\perp \cong \mathbb{R}^{N-1}$ hiperdüzlemine izdüşümü olsun. “Hemen her yön”, $S^{N-1}$ içinde sıfır ölçülü bir kümenin dışındaki bütün $a$'lar demektir.

::: lemma lem:msrd-projection (Hemen her yön boyunca izdüşümler) {lean="none: Mathlib has the embedding of a compact manifold in some Euclidean space, and no projection to a lower dimension"}
$M$ pürüzsüz bir $n$-manifold ve $F \colon M \to \mathbb{R}^N$ bir daldırma olsun.

1. $N \geq 2n + 1$ ise hemen her $a$ yönü için $\pi_a \circ F$ dönüşümü bir daldırmadır.
2. $N \geq 2n + 2$ ve $F$ birebir ise hemen her $a$ yönü için $\pi_a \circ F$ dönüşümü birebir bir daldırmadır.
3. $F$ has olsun ve $F(M)$'nin bütün noktalarının, $|e| = 1$ olmak üzere bir $\mathbb{R}e$ doğrusuna uzaklığının en çok $R$ olduğunu varsayalım. $a \neq \pm e$ ise $\pi_a \circ F$ hastır ve görüntüsünün noktalarının $\pi_a(e)$'nin gerdiği doğruya uzaklığı en çok $R$'dir.
:::

::: proof
1. $n = 0$ için her dönüşüm bir daldırmadır. $n \geq 1$ olsun. $TM$ teğet demeti üzerindeki pürüzsüz $|dF(v)|^2$ fonksiyonu için $1$ bir regüler değerdir, çünkü $v$'den geçen ışın boyunca türevi orada $2$'dir. Böylece $|dF(v)| = 1$ koşulunu sağlayan vektörler, boyutu $2n - 1$ olan bir $T^1$ manifoldu oluşturur (@thm:tgt-tangent-bundle, @thm:sie-regular-level-set). $\pi_a$'nın çekirdeği $\mathbb{R}a$'dır. Bu yüzden $a$, $T^1 \to S^{N-1}$, $v \mapsto dF(v)$ dönüşümünün görüntüsünde değilse $\pi_a \circ F$ bir daldırmadır. $2n - 1 < N - 1$ olduğu için bu görüntü sıfır ölçülüdür (@prop:pou-mini-sard).
2. $a$ şu dönüşümün görüntüsünde değilse $\pi_a \circ F$ dönüşümü birebirdir:
$$ \{ (p, q) \in M \times M : p \neq q \} \to S^{N-1} , \qquad (p, q) \mapsto \frac{F(p) - F(q)}{|F(p) - F(q)|} . $$ {#eq:msrd-secants}
Tanım kümesinin boyutu $2n < N - 1$'dir. Bu yüzden görüntü sıfır ölçülüdür.
3. $w(p) \perp e$ ve $|w(p)| \leq R$ olmak üzere $F(p) = s(p)e + w(p)$ yazalım. O zaman $\pi_a(F(p)) = s(p)\pi_a(e) + \pi_a(w(p))$ olur ve bir izdüşüm uzunlukları artırmaz. Bu, uzaklık hakkındaki iddiayı verir. Ayrıca $|\pi_a(F(p))| \geq |s(p)| \, |\pi_a(e)| - R$ eşitsizliğini de verir; burada $a \neq \pm e$ olduğu için $|\pi_a(e)| > 0$'dır. Böylece kompakt bir kümenin $\pi_a \circ F$ altındaki ters görüntüsü kapalıdır ve $s$ onun üzerinde sınırlıdır. O zaman $F$ de onun üzerinde sınırlıdır. $F$ has olduğu için ters görüntü kompakttır.
:::

@fig:msrd-projection, $\mathbb{R}^3$ içindeki bir düğüm için yönleri gösteriyor. Burada $n = 1$ ve $N = 3$'tür, bu yüzden madde 1 uygulanır, madde 2 uygulanmaz. Kesenler kürenin bir bölgesini doldurur.

::: figure fig:msrd-projection {fig=g9-msrd-projection width=0.95}
(a) Uzayda bir düğüm. (b) Yönler küresinin ön yarısı. Eğriler teğet doğruların yönleridir, noktalar ise kesenlerin yönleridir. Birinciler boyunca izdüşümler daldırma değildir, ikinciler boyunca izdüşümlerin ise çift noktaları vardır.
:::

## Teorem

::: theorem thm:msrd-whitney (Whitney gömme teoremi) {lean="none: Mathlib has the embedding of a compact manifold in some Euclidean space only (exists_embedding_euclidean_of_compact)"}
$M$, kompakt olan ya da olmayan pürüzsüz bir $n$-manifold olsun. O zaman $M$'nin $\mathbb{R}^{2n+1}$ içine görüntüsü kapalı olan pürüzsüz bir gömmesi ve $M$'nin $\mathbb{R}^{2n}$ içine bir daldırması vardır.
:::

::: proof
$M$'yi kompakt katmanlara keseriz ve her katmanı gömeriz. Çift katmanlar ile tek katmanlar ayrı koordinatlar alır ve bir tüketme fonksiyonu bir koordinat daha olur. En sonda izdüşüm alırız.

$M \neq \varnothing$ olsun ve $\rho \colon M \to [1, \infty)$ pürüzsüz bir tüketme fonksiyonu olsun (@prop:pou-exhaustion). $j = 1, 2, \dots$ için $L_j = \rho^{-1}([j, j+1])$ katmanı kompakttır ve katmanlar $M$'yi örter. $W_j$, $j - \frac13 < \rho < j + \frac43$ koşulunu sağlayan noktaların açık kümesi olsun.

*Bir katman.* Sonlu sayıda $(U_i, \varphi_i)$ haritası ve $\bar{O}_i \subseteq U_i$ olan $O_i$ açık kümeleri alalım; öyle ki $O_i$ kümeleri $L_j$'yi örtsün. $\beta_i$, $\bar{O}_i$ üzerinde $1$ olan ve desteği $U_i$ içinde bulunan bir tümsek fonksiyonu olsun. @eq:pou-compact-embedding eşitliğindeki gibi, $F_j \colon M \to \mathbb{R}^{N_j}$, bütün $i$'ler için $\beta_i\varphi_i$ ve $\beta_i$ bileşenlerine sahip dönüşüm olsun. $V_j \supseteq L_j$, $O_i$ kümelerinin birleşimi olsun. O zaman $F_j$, $V_j$ üzerinde birebir bir daldırmadır. İspat için $p, q \in V_j$, $F_j(p) = F_j(q)$ ve $p \in O_i$ olsun. O zaman $\beta_i(q) = \beta_i(p) = 1$ olur, dolayısıyla $q \in U_i$ ve $\varphi_i(q) = \varphi_i(p)$'dir. Buradan $q = p$ çıkar. $p$ yakınında $\beta_i\varphi_i$ bileşeni $\varphi_i$'dir, bu yüzden $dF_j$, $p$ noktasında birebirdir.

$N_j \geq 2n + 2$ ise $V_j$ manifolduna @lem:msrd-projection içindeki madde 2'yi uygularız. Hedef $\mathbb{R}^{2n+1}$ olana kadar bunu tekrarlarız. $N_j < 2n + 1$ ise $0$ koordinatları ekleriz. Her iki durumda da $V_j$ üzerinde birebir bir daldırma olan pürüzsüz bir $G_j \colon M \to \mathbb{R}^{2n+1}$ dönüşümü elde ederiz.

*Bütün katmanlar.* $\chi_j$, $\rho^{-1}([j - \frac16, j + \frac76])$ üzerinde $1$ olan ve desteği $W_j$ içinde bulunan bir tümsek fonksiyonu olsun (@prop:pou-cutoff). Destek kompakttır. Bu yüzden $G_j$'yi, $|\chi_j G_j| \leq 1$ olacak şekilde pozitif bir sabitle çarpabiliriz. $|i - j| \geq 2$ ise $W_i$ ve $W_j$ kümeleri ayrıktır. Bu yüzden
$$ F = \Bigl( \sum_{j \text{ çift}} \chi_j G_j , \ \sum_{j \text{ tek}} \chi_j G_j , \ \rho \Bigr) \colon M \to \mathbb{R}^{2n+1} \times \mathbb{R}^{2n+1} \times \mathbb{R} $$ {#eq:msrd-layers}
içindeki toplamların her noktada $0$ olmayan en çok bir terimi vardır. Her noktanın yakınında $\rho$ sınırlıdır, bu yüzden orada yalnızca sonlu sayıda terim hesaba katılır ve $F$ pürüzsüzdür.

*$F$ birebir bir daldırmadır.* $F(p) = F(q)$ olsun. O zaman $\rho(p) = \rho(q)$ bir $[j, j+1]$ aralığındadır, dolayısıyla $p, q \in L_j$'dir. $L_j$ üzerinde $\chi_j = 1$'dir. Aynı pariteye sahip diğer terimler $W_j \supseteq L_j$ üzerinde $0$'dır. Bu yüzden iki toplamdan biri $L_j$ üzerinde $G_j$'dir. Buradan $G_j(p) = G_j(q)$ ve $p = q$ çıkar. $\chi_j$ fonksiyonu $L_j$ yakınında da $1$'dir. Bu yüzden aynı toplam $p$ yakınında $G_j$'dir ve $dF_p$ birebirdir.

*$F$ hastır.* Hedefin kompakt bir kümesi, bir $R$ sayısı için, son koordinatın en çok $R$ olduğu kümenin içinde kalır. Ters görüntüsü, kompakt $\rho \leq R$ kümesinin kapalı bir alt kümesidir.

*$2n + 1$'e iniş.* $F$'nin ilk iki kısmının normu en çok $1$'dir. Bu yüzden $F(M)$, son koordinat ekseninden en çok $2$ uzaklıkta kalır. Hedefin boyutu $N \geq 2n + 2$ olduğu sürece hemen her $a$ yönü @lem:msrd-projection içindeki üç maddenin hepsini sağlar, çünkü iki $\pm e$ noktası $S^{N-1}$ içinde sıfır ölçülüdür. Yeni dönüşüm yine has ve birebir bir daldırmadır ve görüntüsü bir doğrunun yakınında kalır. $\mathbb{R}^{2n+1}$ içinde dururuz. @thm:sie-proper-embedding gereğince son dönüşüm, görüntüsü kapalı olan bir gömmedir. Madde 1 gereğince bir izdüşüm daha, $\mathbb{R}^{2n}$ içine bir daldırma verir.
:::

İspat, $n = 0$ durumunu ve sonsuz sayıda bileşeni olan manifoldları da kapsar. $a \neq \pm e$ koşulu olmadan üçüncü özellik kaybolabilir: $\mathbb{R}^3$ içindeki son eksen, $t \mapsto (0, 0, t)$ has dönüşümünün görüntüsüdür ve kendisi boyunca izdüşümü tek bir noktadır. @ex:msrd-closed-curves içindeki üçüncü eğri bu eksenin yakınında kalmaz ama aynı özelliği kaybeder: son eksen boyunca izdüşümü, has olmayan spiraldir.

Bölüm 2, sürekli dönüşümlerin yerine pürüzsüz dönüşümler koymak için bu teoremi kullanır. $2n + 1$ sayısı olabilecek en iyi sayı değildir. Whitney, $n \geq 1$ olan her pürüzsüz $n$-manifoldun $\mathbb{R}^{2n}$ içine gömüldüğünü ispatladı [@whitney1944]. Bunun için bir daldırmanın çift noktalarını yok eder ve Kısım 9.4 bu adımın arkasındaki hileyi ispatlar.

::: check chk:msrd-whitney
1. Pürüzsüz bir $F \colon M \to \mathbb{R}^N$ gömmesinin görüntüsünün ancak ve ancak $F$ has ise kapalı olduğunu gösterin.
2. $\mathbb{R}^2$ içine kapsama dönüşümünden ve bir tüketme fonksiyonundan, açık birim diskin $\mathbb{R}^3$ içine hangi kapalı gömmesini elde edersiniz?
3. İki katman ailesi neden yeterlidir? Bir aileyle ne ters giderdi?
4. @thm:msrd-whitney teoreminin ispatı, $M$'nin ikinci sayılabilir olduğunu nerede kullanır?
:::
