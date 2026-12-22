---
title: "Janson eşitsizliği"
source: content/D4-probabilistic-method/09-janson/02-jsn-janson.md
source_hash: "d9fdfebd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üst sınır, bağımlı ikililerin bedelini üs içindeki $\Delta/2$ terimiyle öder. $\Delta$, $\mu$'nün yanında küçük olduğunda kestirimin iki tarafı birleşir.

## Eşitsizlik

Aşağıdaki teoreme **Janson eşitsizliği** (Janson's inequality) denir. İspat, R. Boppana ve J. Spencer'ınkidir [@boppanaspencer1989]. Önceki olaylara göre koşullandırır ve sırayla her olay için Harris eşitsizliğini kullanır.

::: theorem thm:jsn-janson (Janson eşitsizliği) {lean="none: Janson's inequality is not in Mathlib; the proof uses Harris and conditional probabilities"}
@def:jsn-setting ortamında
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu + \Delta/2} . $$ {#eq:jsn-janson}
:::

::: proof
$m = 0$ için iki taraf da $1$'dir. $m \ge 1$ olsun ve $1 \le i \le m + 1$ için $C_i = \bigcap_{j < i} A_j^c$ olsun; böylece $C_1$ bütün uzaydır ve $C_{m+1}$ teoremdeki olaydır. Bir $i$ için $\mathbb{P}(C_i) = 0$ ise $C_{m+1} \subseteq C_i$ olduğundan $\mathbb{P}(C_{m+1}) = 0$ olur. Bu yüzden bütün $\mathbb{P}(C_i) > 0$ olsun. Her $i \le m$ için şunu gösteririz:
$$ \mathbb{P}(A_i \mid C_i) \ge \mathbb{P}(A_i) - \sum_{j < i, \, j \sim i} \mathbb{P}(A_i \cap A_j) . $$ {#eq:jsn-step}
$\mathbb{P}(A_i) = 0$ ise sağ taraf en çok $0$'dır ve @eq:jsn-step geçerlidir. $\mathbb{P}(A_i) > 0$ olsun. $D = \bigcap_{j < i, \, j \sim i} A_j^c$ ve $I = \bigcap_{j < i, \, j \not\sim i} A_j^c$ ile $C_i = D \cap I$ olarak ayırın. O zaman $\mathbb{P}(I) \ge \mathbb{P}(C_i) > 0$ ve
$$ \mathbb{P}(A_i \mid C_i) = \frac{\mathbb{P}(A_i \cap D \cap I)}{\mathbb{P}(D \cap I)} \ge \frac{\mathbb{P}(A_i \cap D \cap I)}{\mathbb{P}(I)} . $$
$I$ olayı yalnızca $B_i$'nin dışındaki noktalara, $A_i$ ise yalnızca $B_i$'nin noktalarına bağlıdır, dolayısıyla $\mathbb{P}(A_i \cap I) = \mathbb{P}(A_i) \, \mathbb{P}(I)$'dır. Buradan sağ taraf $\mathbb{P}(A_i) \, \mathbb{P}(D \cap I \mid A_i) / \mathbb{P}(I \mid A_i)$'ye eşittir.

$A_i$ verildiğinde $R$ kümesi, $B_i$'nin noktalarını $1$ olasılıkla, öteki her $x$ noktasını ise $p_x$ olasılıkla, bağımsız olarak içerir. Demek ki $R$'nin koşullu dağılımı, $x \in B_i$ için $p'_x = 1$, öteki durumda $p'_x = p_x$ olan çarpım ölçüsüdür. Bu ölçü altında $D$ ve $I$ azalan olayların kesişimleridir, dolayısıyla aşağı kümelerdir. @thm:corr-harris gereğince $\mathbb{P}(D \cap I \mid A_i) \ge \mathbb{P}(D \mid A_i) \, \mathbb{P}(I \mid A_i)$ olur. Dolayısıyla
$$ \mathbb{P}(A_i \mid C_i) \ge \mathbb{P}(A_i) \, \mathbb{P}(D \mid A_i) \ge \mathbb{P}(A_i) \Big( 1 - \sum_{j < i, \, j \sim i} \mathbb{P}(A_j \mid A_i) \Big) , $$
burada son adım $D^c$ için birleşim sınırıdır. Bu, @eq:jsn-step eşitsizliğidir.

Şimdi $\mathbb{P}(C_{i+1}) = \mathbb{P}(C_i) \big( 1 - \mathbb{P}(A_i \mid C_i) \big)$'dir. @eq:jsn-step ve $1 + x \le e^x$ gereğince
$$ \mathbb{P}(C_{m+1}) = \prod_{i=1}^{m} \big( 1 - \mathbb{P}(A_i \mid C_i) \big) \le \exp\Big( -\sum_{i=1}^{m} \mathbb{P}(A_i) + \sum_{i=1}^{m} \sum_{j < i, \, j \sim i} \mathbb{P}(A_i \cap A_j) \Big) . $$
$i \sim j$ olan her sırasız $\{i, j\}$ ikilisi çift toplamda bir kez, $\Delta$'da iki kez geçer. Demek ki üs $-\mu + \Delta/2$'dir.
:::

Önceki bağımsız olaylara göre koşullandırmanın bir bedeli yoktur; önceki bağımlı olaylar ise $A_i$'nin koşullu olasılığını en çok kendi birleşim sınırları kadar düşürür. $\Delta/2$ terimi gereklidir. $B_1 = B_2 = \{1\}$ ve $p_1 = 1/2$ için iki olay eşittir, $\mu = 1$ ve $\Delta = 1$'dir. İkisinin de gerçekleşmemesi olasılığı $1/2$'dir; bu, $e^{-\mu} \approx 0.37$'den büyük, $e^{-1/2} \approx 0.61$'den küçüktür.

Teorem, @eq:jsn-harris ile birlikte iki tarafı da verir. Her $\mathbb{P}(A_i) \le \varepsilon < 1$ ise
$$ e^{-\mu / (1 - \varepsilon)} \le \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu + \Delta/2} . $$ {#eq:jsn-two-sides}
Demek ki $\varepsilon \to 0$ ve $\Delta = o(\mu)$ olan bir aileler dizisi için olasılığın logaritması $-(1 + o(1)) \mu$'dür.

::: proposition prop:jsn-triangle-free (G(n, p) içinde üçgen bulunmaması) {lean="none: rests on thm:jsn-janson"}
$n \ge 3$ olsun, $X$, $G(n, p)$'nin üçgenlerinin sayısı olsun ve $\mu = \binom{n}{3} p^3$, $\Delta = 3 (n - 3) p^2 \mu$ olsun.

1. $0 \le p < 1$ ise $e^{-\mu / (1 - p^3)} \le \mathbb{P}(X = 0) \le e^{-\mu + \Delta/2}$ olur. Dolayısıyla $p > 0$ ve $p \, n^{1/2} \to 0$ ise $\ln \mathbb{P}(X = 0) = -(1 + o(1)) \mu$'dür.
2. $3 (n - 3) p^2 \ge 1$ ise $(1 - p)^{\binom{n}{2}} \le \mathbb{P}(X = 0) \le e^{-n^2 p / 36}$ olur.
:::

::: proof
1. Bu, $\varepsilon = p^3$ ile, @ex:jsn-triangles için @eq:jsn-two-sides eşitsizlikleridir. $p \, n^{1/2} \to 0$ ise $\Delta / \mu = 3 (n - 3) p^2 \to 0$ ve $p^3 \to 0$ olur.
2. Hiç ayrıtı olmayan çizgenin üçgeni yoktur ve bu, alt sınırı verir. Koşul $\Delta \ge \mu$ olduğunu söyler ve $\mu > 0$'dır. Dolayısıyla aşağıdaki @thm:jsn-extended, $\mathbb{P}(X = 0) \le e^{-\mu^2/(2\Delta)}$ verir; burada
$$ \frac{\mu^2}{2 \Delta} = \frac{\mu}{6 (n - 3) p^2} = \frac{n (n - 1)(n - 2) \, p}{36 (n - 3)} \ge \frac{n^2 p}{36} , $$
çünkü $(n - 1)(n - 2) \ge n (n - 3)$'tür.
:::

$p = c/n$'de 1. maddenin sınırları, @prop:gnp-cycles-poisson önermesindeki limit olan $e^{-c^3/6}$'ya yakınsar. $3(n - 3)p^2 \ge 1$ ve $p \le 1/2$ için 2. maddenin iki sınırı da $e^{-\Theta(n^2 p)}$'dir, çünkü orada $\ln(1 - p) \ge -2p$'dir. Demek ki $-\ln \mathbb{P}(X = 0)$'ın mertebesi, $p = n^{-1/2}$ yakınında $n^3 p^3$'ten $n^2 p$'ye geçer.

## Sınırlar ve kestirimler

Bir program, üçgenler için iki sınırı da @ex:jsn-triangles örneğindeki formüllerden hesaplar.

::: algorithm alg:jsn-bounds (Üçgenler için Harris ve Janson sınırları)
1. $\mu = \binom{n}{3} p^3$ ve $\Delta = 3(n - 3) p^2 \mu$'yü hesaplayın; $n < 3$ için ikisi de $0$'dır
2. $(1 - p^3)^{\binom{n}{3}}$ alt sınırını, küçük $x$ için doğruluğunu koruyan bir $\ln(1 + x)$ fonksiyonuyla, $\exp\big(\binom{n}{3} \ln(1 - p^3)\big)$ olarak hesaplayın
3. üst sınırı $1$ ile $e^{-\mu + \Delta/2}$'nin ve $\Delta \ge \mu > 0$ ise ayrıca $e^{-\mu^2/(2\Delta)}$'nın en küçüğü olarak hesaplayın
4. iki sınırı döndürün
:::

```go file=examples/D4/janson/janson.go region=bounds
mu, delta := TriangleMuDelta(n, p)
harris = 1.0
if n >= 3 {
    // math.Log1p keeps the bound accurate when p^3 is tiny; at p = 1 it gives -Inf and harris = 0.
    harris = math.Exp(binom(n, 3) * math.Log1p(-p*p*p))
}
janson = math.Min(1, math.Exp(-mu+delta/2))
if delta >= mu && mu > 0 {
    janson = math.Min(janson, math.Exp(-mu*mu/(2*delta)))
}
```

Program $G(6, 1/2)$ için, $0.177$ kesin değerinin iki yanında $0.0692$ ve $0.574$ verir. Burada $e^{-\mu + \Delta/2} \approx 1.37$ hiçbir şey söylemez ve $0.574$ sınırı aşağıdaki genişletilmiş biçimden gelir. $G(100, 0.03)$ için sınırlar $0.0127$ ve $0.0225$'tir. @fig:jsn-bounds, sınırları ve kestirimleri $e^{-\mu}$'ye böler. Paketin testi, $p$'nin on değerinin her biri için kendi tohumuyla $20\,000$ örnek çeker ve her kestirimin, üç standart hata payıyla, sınırların arasında olduğunu kontrol eder.

::: figure fig:jsn-bounds {fig=d4-jsn-bounds width=1}
$G(100, p)$'nin hiç üçgen içermemesi olasılığı için Harris sınırı (gri) ve Janson sınırı (mavi) ile, @fig:jsn-opening içindeki kestirimler (tohum 2026), iki standart hatalık çubuklarla; hepsi $e^{-\mu}$'ye bölünmüştür. Harris sınırının $1$'e uzaklığı $0.001$'i aşmaz. $pn = 3$'te kestirim $e^{-\mu}$'nün $1.50$ katı, Janson sınırı ise $1.77$ katıdır. $pn = 0.3$, $0.9$ ve $1.8$'deki kestirimler Janson sınırının en çok $1.1$ standart hata üstündedir.
:::

## Genişletilmiş biçim

$\Delta \ge \mu$ için $e^{-\mu + \Delta/2}$ sınırı en az $e^{-\mu/2}$'dir, $\Delta \ge 2\mu$ için ise en az $1$'dir. Daha küçük bir olay ailesinin $\Delta$'sı daha küçüktür ve bir alt ailenin doğru seçimi işe yarar bir sınır verir.

::: theorem thm:jsn-extended (Genişletilmiş Janson eşitsizliği) {lean="none: rests on thm:jsn-janson"}
@def:jsn-setting ortamında $\Delta \ge \mu > 0$ olsun. O zaman
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu^2 / (2 \Delta)} . $$ {#eq:jsn-extended}
:::

::: proof
Bir $S \subseteq [m]$ kümesi için $\mu_S = \sum_{i \in S} \mathbb{P}(A_i)$ olsun ve $\Delta_S$, $i, j \in S$ ve $i \sim j$ olan sıralı ikililer üzerinden $\mathbb{P}(A_i \cap A_j)$'nin toplamı olsun. $i \in S$ olan $A_i$ olayları yine @def:jsn-setting ortamındadır. @thm:jsn-janson gereğince
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le \mathbb{P}\Big( \bigcap_{i \in S} A_i^c \Big) \le e^{-\mu_S + \Delta_S / 2} . $$
Şimdi $S$ rastgele olsun ve her $i$, birbirinden bağımsız olarak $q \in [0, 1]$ olasılıkla $S$'de bulunsun. Bir indis $q$ olasılıkla, bir $i \ne j$ ikilisi ise $q^2$ olasılıkla $S$'dedir, dolayısıyla $\mathbb{E}[\mu_S - \Delta_S/2] = q \mu - q^2 \Delta / 2$ olur. $\mu_S - \Delta_S/2$ değeri bu beklenen değerden küçük olmayan bir $S$ kümesi vardır. $(0, 1]$'de olan $q = \mu / \Delta$'yı alın. O zaman $q \mu - q^2 \Delta/2 = \mu^2/\Delta - \mu^2/(2\Delta) = \mu^2/(2\Delta)$ olur.
:::

İki biçim birlikte, $\mu > 0$ için şunu verir:
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le \exp\Big( -\frac12 \min\Big( \mu, \frac{\mu^2}{\Delta} \Big) \Big) , $$ {#eq:jsn-combined}
burada $\mu^2/\Delta$, $\Delta = 0$ için $+\infty$ olarak okunur. Gerçekten, $\Delta < \mu$ için @eq:jsn-janson içindeki üs en çok $-\mu/2$'dir.

::: example ex:jsn-k4 ($G(100, p)$ içinde $K_4$ kopyası bulunmaması)
$B_S$, köşelerden oluşan bir $S$ $4$-kümesinin altı ikilisi olsun. İki $4$-küme, $2$ ya da $3$ ortak köşeleri olduğunda bağımlıdır; o zaman birleşimleri sırasıyla $11$ ya da $9$ ayrıt içerir. Dolayısıyla
$$ \mu = \binom{n}{4} p^6 , \qquad \Delta = \binom{n}{4} \Big( 6 \binom{n - 4}{2} p^{11} + 4 (n - 4) p^9 \Big) . $$
$n = 100$ ve $p = 0.1$ için $\mu = 3.92$ ve $\Delta = 2.58$ buluruz; Janson sınırı $e^{-2.63}$'tür. $p = 0.1114$'te iki toplam eşittir. Daha büyük $p$ için $e^{-\mu + \Delta/2}$ sınırı yukarı döner ve $p = 0.132$'de $1$'i geçer. $p = 0.3$'te $\mu = 2859$'dur ve genişletilmiş biçim $e^{-18.6}$ verir. @fig:jsn-extended üç sınırı $p$'ye göre gösteriyor.
:::

::: figure fig:jsn-extended {fig=d4-jsn-extended width=1}
$G(100, p)$'nin hiç $K_4$ kopyası içermemesi olasılığı için üç sınırın doğal logaritması. Janson sınırı (mavi) en küçük değerini, yaklaşık $-3.95$'i, $p = 0.117$ yakınında alır ve $p = 0.132$'de $0$'ı geçer. Genişletilmiş biçim (turuncu) $\Delta = \mu$ olduğu yerde, $p = 0.1114$ kesikli çizgisinde başlar ve $p = 0.3$'te $-18.6$'ya iner. Harris'in alt sınırı (gri) $p = 0.14$'ten önce $-20$'nin altına iner.
:::

Büyük $p$ için $\Delta$'da $6 \binom{n-4}{2} p^{11}$ terimi baskındır ve $\mu^2 / \Delta$ yaklaşık $n^2 p / 72$'dir. Harris'in alt sınırı yaklaşık $e^{-\mu}$'dür ve $\mu$, $n^4 p^6$ mertebesindedir. Demek ki $K_4$ için iki taraf, büyük $p$'de birbirinden uzaktır. Üçgenler için ise @prop:jsn-triangle-free önermesinin 2. maddesi, genişletilmiş biçimin doğru mertebeyi verdiğini gösterir.

::: check chk:jsn-janson
1. @thm:jsn-janson teoreminin ispatı, $A_i$ ile $I$'nın bağımsız olduğunu nerede kullanır?
2. @eq:jsn-janson eşitsizliğini $\Omega = \{1, 2, 3\}$, her $p_x = 1/2$, $B_1 = \{1, 2\}$ ve $B_2 = \{2, 3\}$ için kontrol edin.
3. @thm:jsn-extended teoreminin ispatı hangi $q$ için $e^{-\mu + \Delta/2}$ verir?
:::
