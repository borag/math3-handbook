---
title: "Dağılımın biçimi"
source: content/S21-counting-and-probability/12-binomial-distribution/03-bdi-shape.md
source_hash: "bb2e418d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:bdi-opening içindeki sütunlar $k = 0$'dan $k = 7$'ye kadar yükselir, sonra alçalır. Hilesiz bir madenî para için sütunlar simetriktir. Bu kısımda sütunların nerede yükselip nerede alçaldığını buluruz ve en olası başarı sayısını belirleriz. @fig:bdi-shapes üç örnek gösterir.

::: figure fig:bdi-shapes {fig=s21-bdi-shapes width=0.95}
$p = 0.2$, $p = 0.5$ ve $p = 0.8$ için $\operatorname{Bin}(10, p)$ dağılımları. $p = 0.5$ için grafik 5'e göre simetriktir. $p = 0.2$ ve $p = 0.8$ için grafikler birbirinin simetriğidir.
:::

## Bir sütundan sonrakine

::: proposition prop:bdi-ratio (Komşu iki sütunun oranı)
$X$ rastgele değişkeni $0 < p < 1$ için $\operatorname{Bin}(n, p)$ dağılımına sahip olsun. $0 \le k \le n - 1$ için şu eşitlik geçerlidir:
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

::: proof
@prop:bnt-rise gereğince $\binom{n}{k+1} = \binom{n}{k} \frac{n - k}{k + 1}$ olur. Buradan şu eşitlik çıkar:
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{\binom{n}{k+1} p^{k+1} q^{n-k-1}}{\binom{n}{k} p^k q^{n-k}} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

Oran 1'den büyükse, yani $(n - k)p > (k + 1)q$ ise $k + 1$ noktasındaki sütun $k$ noktasındakinden daha uzundur. Çarpımı açın ve $p + q = 1$ eşitliğini kullanın: bu, $np - kp > kq + q$ ya da $k + 1 < (n + 1)p$ demektir. Yani $k + 1 < (n + 1)p$ olduğu sürece sütunlar yükselir, $k + 1 > (n + 1)p$ olunca alçalır.

::: proposition prop:bdi-mode (En olası başarı sayısı)
$X$ rastgele değişkeni $0 < p < 1$ için $\operatorname{Bin}(n, p)$ dağılımına sahip olsun ve $m = (n + 1)p$ olsun.

(a) $m$ bir doğal sayı değilse $X$'in en olası değeri $\lfloor m \rfloor$ doğal sayısıdır, yani $m$'nin altındaki en büyük doğal sayıdır.

(b) $m$ bir doğal sayıysa $m - 1$ ve $m$ değerleri eş olasılıklıdır ve ikisi de $X$'in en olası değerleridir.
:::

::: proof
Yukarıdaki akıl yürütmeye göre $k + 1 < m$ olduğunda $P(X = k + 1) > P(X = k)$, $k + 1 > m$ olduğunda $P(X = k + 1) < P(X = k)$ olur. (a) durumunda sütunlar $\lfloor m \rfloor$ noktasındaki sütuna kadar yükselir ve ondan sonra alçalır. (b) durumunda $k + 1 = m$ için oran tam olarak 1'dir, bu yüzden $m - 1$ ve $m$ noktalarındaki sütunlar eşittir ve diğer sütunlar daha kısadır.
:::

::: example ex:bdi-mode (Serbest atışlar)
$n = 10$ ve $p = 0.7$ için $m = 11 \cdot 0.7 = 7.7$ olur. Yani en olası basket sayısı 7'dir, @fig:bdi-opening de bunu gösterir. $p = 0.75$ için $m = 8.25$ olur ve en olası sayı 8'dir.
:::

::: example ex:bdi-two-modes (İki en olası değer)
Bir zarı 11 kez atın. Burada $m = 12 \cdot \frac{1}{6} = 2$ bir doğal sayıdır. Yani 1 altı ve 2 altı eş olasılıklıdır:
$$ P(X = 1) = 11 \cdot \frac{5^{10}}{6^{11}}, \qquad P(X = 2) = 55 \cdot \frac{5^9}{6^{11}} = 11 \cdot \frac{5^{10}}{6^{11}}. $$
Her biri yaklaşık 0.296'dır. Altı gelme sayısının ortalaması $\frac{11}{6} \approx 1.83$ olup ikisinin arasındadır.
:::

## Simetri

$X$ başarıları sayıyorsa $n - X$ başarısızlıkları sayar. Bir başarısızlığın olasılığı $q$ olduğundan $n - X$, $\operatorname{Bin}(n, q)$ dağılımına sahiptir. Böylece $\operatorname{Bin}(n, q)$ grafiği, @fig:bdi-shapes içindeki resimde $p = 0.2$ ve $p = 0.8$ için görüldüğü gibi, $\operatorname{Bin}(n, p)$ grafiğinin simetriğidir. $p = q = \frac{1}{2}$ için grafik ortadaki değere göre simetriktir, çünkü @thm:cmb-symmetry gereğince $\binom{n}{k} = \binom{n}{n-k}$ olur. $p < \frac{1}{2}$ için uzun sütunlar solda, kısa sütunlardan oluşan uzun kuyruk sağdadır.

::: pitfall pit:bdi-likely (En olası değer olası değildir)
En olası başarı sayısının olasılığı küçük olabilir. Hilesiz bir madenî paranın 100 kez atılmasında en olası tura sayısı 50'dir ama $P(X = 50) = \binom{100}{50} \frac{1}{2^{100}} \approx 0.080$ olur. Yani bu tür 13 serinin 12'sinde tura sayısı 50 değildir. En olası değerin yakınındaki değerler birlikte olasıdır. Örneğin $P(45 \le X \le 55) \approx 0.73$.
:::

::: check chk:bdi-shape
1. $\operatorname{Bin}(15, 0.3)$ ve $\operatorname{Bin}(19, 0.25)$ için en olası başarı sayısını bulun.
2. $\operatorname{Bin}(10, 0.7)$ için @prop:bdi-ratio ile $\frac{P(X = 8)}{P(X = 7)}$ oranını hesaplayın. İki sütundan hangisi daha uzundur?
3. Simetriyi kullanarak $\operatorname{Bin}(10, 0.3)$ için $P(X = 7)$ değerini @ex:bdi-free-throws örneğinden bulun.
4. $\operatorname{Bin}(4, p)$ için $X = 0$ hangi $p$ değerlerinde en olası değerdir?
:::
