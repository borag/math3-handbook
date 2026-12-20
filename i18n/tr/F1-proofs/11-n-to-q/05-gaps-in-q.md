---
title: ℚ içindeki boşluklar
source: content/F1-proofs/11-n-to-q/05-gaps-in-q.md
source_hash: "a5e025d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel sayılar sıralı bir cisim oluşturur ve yoğun yerleşirler: herhangi ikisinin arasında bir üçüncüsü vardır. Yine de boşlukları vardır. @thm:no-rational-square-two, karesi 2 olan hiçbir rasyonel sayının olmadığını söyler. Bölüm 6 bunu, tam bir ispat vermeden, üstten sınırlı bir rasyonel sayı kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı olmayabileceğini söylemek için kullandı. Bu kısım ispatı veriyor. Şu kümeyi alalım:
$$ A = \{ q \in \mathbb{Q} : q^2 < 2 \} . $$

::: proposition prop:rationals-gap (Karesi 2'den küçük rasyonel sayılar)
1. $A$ kümesi boş değildir ve $\mathbb{Q}$ içinde üstten sınırlıdır.
2. $A$ kümesinin en büyük elemanı yoktur.
3. $A$ kümesinin $\mathbb{Q}$ içindeki üst sınırlarından oluşan kümenin en küçük elemanı yoktur.

Yani $A$ kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı yoktur.
:::

::: lean prop:rationals-gap
:::

İspat tek bir dönüşüm kullanır. $b > 0$ olan bir rasyonel sayı için şunu alalım:
$$ N(b) = \frac{b^2 + 2}{2b} = \frac12 \left( b + \frac{2}{b} \right) , $$
yani $b$ ile $\frac{2}{b}$ sayılarının ortalaması. $b$ fazla büyükse, yani $b^2 > 2$ ise, $\frac{2}{b}$ fazla küçüktür ve ortalama bu ikisinin arasında kalır. İki satırlık cebir şunu verir:
$$ N(b)^2 - 2 = \left( \frac{b^2 - 2}{2b} \right)^2, \qquad b - N(b) = \frac{b^2 - 2}{2b} . $$ {#eq:nq-newton}
Birinci özdeşlik, $b^2 \neq 2$ olduğundan, $b > 0$ olan her rasyonel $b$ için $N(b)^2 > 2$ olduğunu söyler. İkincisi, $b^2 > 2$ iken $N(b) < b$ olduğunu söyler.

::: proof
1. $0 \in A$. 2 sayısı $A$ kümesinin bir üst sınırıdır: $q \geq 2$ ise $q^2 \geq 4$ olur, dolayısıyla $q \notin A$.

2. $q \in A$ olsun. $q \leq 0$ ise $1 \in A$ ve $q < 1$ olur. $q > 0$ olsun ve $p = \frac{2}{N(q)} = \frac{4q}{q^2 + 2}$ alalım. @eq:nq-newton gereğince $N(q)^2 > 2$ olur, bu yüzden $p^2 = \frac{4}{N(q)^2} < 2$ ve $p \in A$ bulunur. Ayrıca şu eşitsizlik geçerlidir:
$$ p - q = \frac{4q - q^3 - 2q}{q^2 + 2} = \frac{q(2 - q^2)}{q^2 + 2} > 0 , $$
çünkü $q > 0$ ve $q^2 < 2$. Demek ki $p$, $A$ kümesinin $q$'dan büyük bir elemanıdır.

3. $b$, $A$ kümesinin rasyonel bir üst sınırı olsun. $1 \in A$ olduğundan $b \geq 1 > 0$ olur. @thm:no-rational-square-two gereğince $b^2 \neq 2$. $b^2 < 2$ olsaydı $b \in A$ olurdu ve 2. madde $A$ kümesinde $b$'den büyük bir eleman verirdi. Bu, $b$'nin seçimiyle çelişir. Demek ki $b^2 > 2$. $c = N(b)$ olsun. O zaman $c > 0$, $c^2 > 2$ olur ve @eq:nq-newton gereğince $c < b$ bulunur. $c$ sayısı $A$ kümesinin bir üst sınırıdır: $q \in A$ ve $q > c$ olsaydı, $c > 0$ olduğundan $q^2 > c^2 > 2$ olurdu ve bu $q \in A$ ile çelişirdi. Demek ki $c$, $A$ kümesinin $b$'den küçük bir üst sınırıdır.

$A$ kümesinin bir en küçük üst sınırı, üst sınırlar kümesinin en küçük elemanı olurdu (@def:least-upper-bound). 3. madde gereğince bu kümenin en küçük elemanı yoktur.
:::

İspat, iddiadan fazlasını verir: boşluğa yaklaşmanın iki yolunu gösterir. $1 \in A$ noktasından başlayıp 2. maddedeki $q \mapsto \frac{4q}{q^2 + 2}$ dönüşümünü uygulayın. Sonra 2 üst sınırından başlayıp $N$ dönüşümünü uygulayın:
$$ 1 < \frac43 < \frac{24}{17} < \frac{816}{577} \qquad \text{ve} \qquad 2 > \frac32 > \frac{17}{12} > \frac{577}{408} . $$
İki zincir iki yandan birbirine yaklaşır. Soldaki zincirin kareleri 2'nin altındadır, sağdaki zincirin kareleri 2'nin üstündedir. Üç adımdan sonra zincirler arasındaki fark $\frac{577}{408} - \frac{816}{577} = \frac{1}{235416}$ olur ve zincirlerin buluşacağı yere hiçbir rasyonel sayı sığmaz. @fig:rationals-gap ilk noktaları gösteriyor.

::: figure fig:rationals-gap {fig=f1-rationals-gap width=1.0}
$\sqrt2$ yerindeki boşluk. Renkli $1$, $\frac43$, $\frac{24}{17}$ noktaları $A$ kümesinin elemanlarıdır ve her biri bir öncekinden 2. maddedeki dönüşümle gelir. Siyah $2$, $\frac32$, $\frac{17}{12}$ noktaları üst sınırlardır ve her biri bir öncekinden $N$ ile gelir. Alt doğru, 1.39 ile 1.43 arasındaki kısmı büyütür. Boş daire, iki zincirin buluşacağı yeri işaretler: orada hiçbir rasyonel sayı yoktur.
:::

$N$ dönüşümü eskidir. Karekökler için Babil yöntemidir ve analizde $x^2 - 2 = 0$ denklemi için Newton yöntemidir. Her adım doğru basamak sayısını yaklaşık iki katına çıkarır: $\frac{577}{408} = 1.4142156\ldots$ sayısı, $\sqrt2 = 1.4142135\ldots$ sayısıyla beş ondalık basamağa kadar uyuşur.

Boşluk yalnızca 2'ye özgü değildir. Aynı ispat $\{q \in \mathbb{Q} : q^2 < 3\}$ için de işler (@exr:nq-gap-three). Hatta kare olmayan her $n$ doğal sayısı için $\{q \in \mathbb{Q} : q^2 < n\}$ kümesi için de işler. Böyle bir küme, üst sınırlarının kümesiyle birlikte, $\mathbb{Q}$ kümesini bir alt kısma ve bir üst kısma keser. Kesimde hiçbir rasyonel sayı yoksa bir boşluk vardır. Dedekind bu kesimleri gerçek sayıların başlangıç noktası olarak aldı. Bir sonraki kısım bunu açıklıyor.

::: check chk:nq-gap
1. $N(\frac32)$ değerini hesaplayın ve karesinin 2'den büyük olduğunu kontrol edin.
2. $\{q \in \mathbb{Q} : q^2 < 4\}$ kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı 2'dir. @prop:rationals-gap ispatının hangi adımı bu küme için işlemez?
3. $\{q \in \mathbb{Q} : q < 1\}$ kümesinin en büyük elemanı olmadığı hâlde $\mathbb{Q}$ içinde en küçük üst sınırı olduğunu gösterin.
:::
