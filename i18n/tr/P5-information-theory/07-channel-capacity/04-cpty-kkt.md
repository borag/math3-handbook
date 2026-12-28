---
title: Bir girdi dağılımı ne zaman en iyisidir?
source: content/P5-information-theory/07-channel-capacity/04-cpty-kkt.md
source_hash: "aafcc7d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinin size bir girdi dağılımı verdiğini ve bunun en iyisi olduğunu söylediğini varsayalım. Onu öteki bütün dağılımlarla tek tek karşılaştıramazsınız. Bu kısım, her girdi harfi için bir sayı kullanan bir test verir.

Bu sayılar, satırların $q$ çıktı dağılımından $D(W_x \,\Vert\, q)$ ıraksamalarıdır. @eq:cpty-mean gereğince bilgi bunların ortalamasıdır. Önce $q$ yerine başka bir $r$ dağılımı koyarsak ne olduğuna bakalım.

::: lemma lem:cpty-compensation (Yanlış bir çıktı dağılımı) {lean="none: not in Mathlib"}
$W$ bir kanal, $p$, $\mathcal{X}$ üzerinde çıktı dağılımı $q = pW$ olan bir dağılım ve $r$, $\mathcal{Y}$ üzerinde bir dağılım olsun. O zaman
$$ \sum_{x} p(x) \, D(W_x \,\Vert\, r) = I(p, W) + D(q \,\Vert\, r) , $$ {#eq:cpty-compensation}
burada iki taraf da $\infty$ olabilir.
:::

::: proof
Önce $r(y) = 0 < q(y)$ olan bir $y$ harfinin bulunduğunu varsayalım. O zaman $D(q \,\Vert\, r) = \infty$'dur. $q(y) = \sum_x p(x) W(y \mid x)$ olduğundan bir $x$ için $p(x) > 0$ ve $W(y \mid x) > 0$'dır. Demek ki $D(W_x \,\Vert\, r) = \infty$'dur ve iki taraf da $\infty$'dur.

Şimdi $q(y) > 0$ olan her $y$ için $r(y) > 0$ olsun. $p(x) > 0$ ve $W(y \mid x) > 0$ ise $q(y) \ge p(x) W(y \mid x) > 0$ ve dolayısıyla $r(y) > 0$'dır. Böyle bir ikili için
$$ \log \frac{W(y \mid x)}{r(y)} = \log \frac{W(y \mid x)}{q(y)} + \log \frac{q(y)}{r(y)} , $$
ve bütün sayılar sonludur. $p(x) W(y \mid x)$ ile çarpın ve böyle bütün ikililer üzerinden toplayın. Sol taraflar @eq:cpty-compensation eşitliğinin sol tarafını verir. Sağdaki birinci terimler @eq:cpty-mean gereğince $I(p, W)$'yi verir. Son terimler $\sum_{y : q(y) > 0} q(y) \log \frac{q(y)}{r(y)} = D(q \,\Vert\, r)$ verir.
:::

Sol taraf, $r$ çıktı dağılımına inanan bir okuyucunun, her satırın entropisinin üstüne ödediği ortalama maliyettir. En iyi inanç $q$'dur ve başka her inanç $D(q \,\Vert\, r)$ kadar daha pahalıdır. Bir ortalama, sayılarının en çok en büyüğü kadardır; bu yüzden lemma bütün $p$ ve $r$ dağılımları için şunu verir:
$$ I(p, W) \le \max_{x} D(W_x \,\Vert\, r) , \qquad \text{ve böylece} \qquad C \le \max_{x} D(W_x \,\Vert\, r) . $$ {#eq:cpty-upper}
Her $p$ dağılımı kapasite için bir $I(p, W)$ alt sınırı, her $r$ dağılımı da bir üst sınır verir. İki sayı aynıysa kapasite bulunmuştur. Teorem, en iyi bir dağılım ve onun çıktısı için bunların aynı olduğunu söyler.

::: theorem thm:cpty-kkt (En iyi girdi dağılımı için test) {lean="none: not in Mathlib"}
$W$ bir kanal ve $p$, $\mathcal{X}$ üzerinde çıktı dağılımı $q = pW$ olan bir dağılım olsun. O zaman $p$, ancak ve ancak aşağıdakini sağlayan bir $K$ sayısı varsa en iyi bir girdi dağılımıdır:
$$ D(W_x \,\Vert\, q) \le K \quad \text{şunların her biri için: } x \in \mathcal{X} , \qquad D(W_x \,\Vert\, q) = K \quad \text{eğer } p(x) > 0 . $$ {#eq:cpty-kkt}
Bu durumda $K = C$'dir.
:::

::: proof
*Koşul yeterlidir.* @eq:cpty-kkt geçerli olsun. @eq:cpty-mean gereğince $I(p, W)$, $K$'ye eşit sayıların bir ortalamasıdır, dolayısıyla $C \ge I(p, W) = K$'dir. $r = q$ ile @eq:cpty-upper ise $C \le K$ verir. Demek ki $p$ en iyi bir dağılımdır ve $K = C$'dir.

*Koşul gereklidir.* $p$ en iyi bir dağılım olsun ve bir $x$ harfi sabitleyin. $0 < \lambda < 1$ için $x$'e biraz ağırlık kaydırırız:
$$ p_\lambda = (1 - \lambda) p + \lambda \delta_x , \qquad q_\lambda = p_\lambda W = (1 - \lambda) q + \lambda W_x . $$
$p_\lambda$'nın bilgisi, $q_\lambda$'dan ıraksamaların bir ortalamasıdır. $\delta_x$'in payını ayırır ve @lem:cpty-compensation sonucunu $p$ ve $r = q_\lambda$ için kullanırız:
$$ I(p_\lambda, W) = (1 - \lambda) \sum_{x'} p(x') D(W_{x'} \,\Vert\, q_\lambda) + \lambda D(W_x \,\Vert\, q_\lambda) \ge (1 - \lambda) C + \lambda D(W_x \,\Vert\, q_\lambda) . $$
Sol taraf en çok $C$'dir. $(1 - \lambda) C$'yi çıkarır, $\lambda$'ya böler ve şunu elde ederiz:
$$ D(W_x \,\Vert\, q_\lambda) \le C \qquad \text{şunların her biri için: } \lambda \in (0, 1) . $$ {#eq:cpty-lambda}

Şimdi $\lambda \to 0$ olsun. Iraksama, $W(y \mid x) > 0$ olan $y$ harfleri üzerinden sonlu bir toplamdır. Her terim şunu sağlar:
$$ W(y \mid x) \log \frac{W(y \mid x)}{q_\lambda(y)} \ge W(y \mid x) \log W(y \mid x) , $$ {#eq:cpty-term}
çünkü $q_\lambda(y) \le 1$'dir. Demek ki hiçbir terim $-\infty$'a gidemez. Bu harflerden biri için $q(y) = 0$ olsaydı $q_\lambda(y) = \lambda W(y \mid x) \to 0$ olur ve o harfin terimi $\infty$'a giderdi. Bu, @eq:cpty-lambda ile çelişir. Demek ki $W(y \mid x) > 0$ olan her $y$ için $q(y) > 0$'dır. O zaman $q_\lambda(y) \to q(y) > 0$ olduğundan her terim yakınsar ve $D(W_x \,\Vert\, q) \le C$ elde ederiz.

Bu, her $x$ için geçerlidir. Bu sayıların $p$ altındaki ortalaması $I(p, W) = C$'dir. En çok $C$ olan sayıların bir ortalaması, yalnızca ağırlığı pozitif olan her sayı $C$'ye eşitse $C$'dir. Demek ki @eq:cpty-kkt, $K = C$ ile geçerlidir.
:::

Testin bir anlamı vardır. $D(W_x \,\Vert\, q)$, yalnızca çıktının dağılımını bilen bir okuyucuyu $x$ harfinin ne kadar şaşırttığını söyler. Bir harfin değeri ötekilerden büyük olsaydı gönderici onu daha sık kullanarak kazanırdı. En iyi dağılımda kullanılan bütün harfler eşit derecede iyidir ve kullanılmayan hiçbir harf daha iyi değildir.

İspatın gösterdiği gibi, en iyi bir dağılım, ulaşılabilir olan her çıktıya ulaşır. Bir $x$ için $W(y \mid x) > 0$ ise, $x$ harfinin kendisi için $p(x) = 0$ olabildiği hâlde, $q(y) > 0$'dır.

::: corollary cor:cpty-minimax (Yarıçap olarak kapasite) {lean="none: not in Mathlib"}
Her $W$ kanalı için
$$ C = \min_{q} \max_{x} D(W_x \,\Vert\, q) , $$ {#eq:cpty-minimax}
burada $q$, $\mathcal{Y}$ üzerindeki bütün dağılımları tarar. Minimuma tam olarak bir $q^*$ dağılımı ulaşır. Her en iyi girdi dağılımının çıktı dağılımı $q^*$'dır.
:::

::: proof
$p$ en iyi bir dağılım ve $q^* = pW$ olsun. @thm:cpty-kkt gereğince $\max_x D(W_x \,\Vert\, q^*) = C$'dir. $r$, $\mathcal{Y}$ üzerinde herhangi bir dağılım olsun. @lem:cpty-compensation gereğince
$$ \max_x D(W_x \,\Vert\, r) \ge \sum_x p(x) D(W_x \,\Vert\, r) = C + D(q^* \,\Vert\, r) \ge C . $$ {#eq:cpty-radius-gap}
Demek ki minimum $C$'dir. $r$ ona ulaşıyorsa $D(q^* \,\Vert\, r) = 0$ ve @thm:mutu-nonnegative gereğince $r = q^*$ olur. $p'$ başka bir en iyi dağılımsa, birinci adım gereğince onun çıktı dağılımı da minimuma ulaşır. Demek ki o da $q^*$'dır.
:::

Iraksamayı bir tür uzaklık gibi düşünün. O zaman $q^*$ satırların merkezi, $C$ de yarıçaptır: hiçbir satır $C$'den daha uzakta değildir. Ağırlığı pozitif olan satırlar $C$ uzaklığındadır. Iraksama simetrik değildir, bu yüzden bu bir resimdir, geometri değildir. Ama girdi dağılımının tek olması gerekmezken çıktı dağılımının neden tek olduğunu söyler.

::: example ex:cpty-three-rows (Üç satır ve merkezleri)
Kanalın satırları $(0.7, 0.2, 0.1)$, $(0.1, 0.8, 0.1)$ ve $(0.3, 0.3, 0.4)$ olsun. @sec:cpty-blahut kısmındaki algoritma, girdi dağılımını ve onun çıktı dağılımını bulur:
$$ p = (0.4240, 0.4701, 0.1059) , \qquad q = (0.3756, 0.4926, 0.1318) . $$
Daha çok basamakla, üç $D(W_x \,\Vert\, q)$ ıraksamasının hepsi 0.328844 ile başlar. @eq:cpty-upper gereğince en büyükleri kapasiteyi üstten, ortalamaları da alttan sınırlar. Demek ki son basamak farkıyla $C = 0.32884$'tür.

Şimdi üçüncü satırın yerine $(0.4, 0.5, 0.1)$ koyun. En iyi dağılım, çıktı dağılımı $q = (0.3893, 0.5107, 0.1)$ olan $(0.4822, 0.5178, 0)$'dır. Iraksamalar 0.32198, 0.32198 ve 0.00037'dir. Üçüncü harf ötekilerin çok altındadır, dolayısıyla test onun 0 ağırlığına izin verir. Bu harfin hiçbir kullanımı yardımcı olamaz.
:::

@fig:cpty-radius iki kanalı da çiziyor. Eğri, üçgenin alt kenarında başlar ve biter. Eğri ile bu kenar arasındaki noktaların $q^*$'dan ıraksaması $C$'den küçüktür.

::: figure fig:cpty-radius {fig=p5-cpty-radius width=1.0 panels=2}
@ex:cpty-three-rows içindeki iki kanalın satırları, üç çıktı üzerindeki bütün dağılımların üçgeninde noktalar olarak. Halka, $q^*$ merkezidir. Eğri, $D(r \,\Vert\, q^*) = C$ olan $r$ dağılımlarını içerir. Sol: üç satırın hepsi eğri üzerindedir. Sağ: üçüncü satır içeridedir ve girdi harfinin ağırlığı 0'dır.
:::

::: check chk:cpty-kkt
1. Bir kanalın satırları $(1, 0)$, $(0, 1)$ ve $(\frac12, \frac12)$'dir. $(\frac12, \frac12, 0)$ dağılımının en iyi olduğunu testle gösterin.
2. Hatası $\frac12$ olan Z kanalı için $r = (\frac34, \frac14)$ alın. $C$ için hangi üst sınırı elde edersiniz? Bu sınır, $p$ düzgün dağılımı için $I(p, W)$'den ne kadar uzaktır?
3. Bir kanalın en iyi dağılımı $(\frac12, \frac12, 0)$ ve $C = 0.4$'tür; üçüncü satırın $q^*$'dan ıraksaması da 0.4'tür. Bu, ikinci bir en iyi dağılım olduğu anlamına gelir mi?
:::
