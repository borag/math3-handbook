---
title: Sırayı koruyan hamleler
source: content/S11-expressions-and-equations/10-inequalities/02-moves-that-keep-the-order.md
source_hash: "c7f496a0"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir denklemi çözmek için iki tarafa da aynı işlemi yaparsınız. Bir eşitsizlikte de aynısını yapabilirsiniz, ama eşitsizliğin yönüne dikkat etmeniz gerekir. Doğru olan $2 < 5$ cümlesiyle başlayın. İki tarafa da $3$ ekleyince $5 < 8$ elde edersiniz ve bu da doğrudur. @fig:ine-add bunun nedenini gösterir: $3$ eklemek iki sayıyı da $3$ adım sağa taşır, bu yüzden sıraları değişmez.

::: figure fig:ine-add {fig=s11-ine-add width=0.7}
$3$ eklemek $2$'yi $5$'e, $5$'i de $8$'e taşır. İki sayı da aynı yönde aynı uzaklık kadar ilerler, bu yüzden küçük sayı solda kalır.
:::

## Negatif bir sayıyla çarpma

Şimdi $2 < 5$ eşitsizliğinin iki tarafını da $-1$ ile çarpın. $-2$ ve $-5$ elde edersiniz. Sayı doğrusunda $-5$, $-2$'nin solundadır, bu yüzden $-2 > -5$. Sıra tersine döndü. @fig:ine-mirror bunun nedenini gösterir. $-1$ ile çarpmak her sayıyı $0$ noktasına göre yansıtır, aynadaki gibi. Ayna solu sağa, sağı sola geçirir.

::: figure fig:ine-mirror {fig=s11-ine-mirror width=0.8}
$-1$ ile çarpmak $2$'yi $-2$'ye, $5$'i de $-5$'e gönderir. Sayı doğrusu $0$'a göre yansıtılır. $5$ sayısı $2$'nin sağındaydı, görüntüsü $-5$ ise $-2$'nin solundadır.
:::

@fig:ine-moves-table, $2 < 5$ ile başlar ve yedi hamle yapar. Eşitsizliğin yön değiştirdiği satırlar boyalıdır. Bunlar tam olarak negatif bir sayıyla çarptığınız ya da böldüğünüz satırlardır.

::: figure fig:ine-moves-table {fig=s11-ine-moves-table width=0.7}
$2 < 5$ eşitsizliğinin iki tarafına uygulanan yedi hamle. Toplama, çıkarma ve pozitif bir sayıyla çarpma ya da bölme eşitsizliğin yönünü korur. Negatif bir sayıyla çarpma ya da bölme ise eşitsizliğin yönünü değiştirir.
:::

::: proposition prop:ine-moves (Bir eşitsizlikteki hamleler)
$a < b$ olsun ve $c$ bir sayı olsun.

1. O hâlde $a + c < b + c$ ve $a - c < b - c$.
2. $c > 0$ ise $ac < bc$ ve $\frac{a}{c} < \frac{b}{c}$.
3. $c < 0$ ise $ac > bc$ ve $\frac{a}{c} > \frac{b}{c}$.

Aynı kurallar $a \le b$ için de geçerlidir: $<$ yerine $\le$, $>$ yerine $\ge$ yazılır.
:::

::: proof
$a < b$ cümlesi, $b$ sayısı $a$'nın sağında olduğu için $b - a$ farkının pozitif bir sayı olduğunu söyler. Her maddede bu ölçütü kullanırız.

1\. madde. $(b + c) - (a + c)$ farkı $b - a$ ifadesine eşittir. Bu fark pozitiftir, dolayısıyla $a + c < b + c$. $c$ çıkarmak $-c$ eklemektir, bu yüzden aynı gerekçe geçerlidir.

2\. madde. $bc - ac$ farkı $(b - a)c$ ifadesine eşittir. Bu, iki pozitif sayının çarpımıdır, dolayısıyla pozitiftir. O hâlde $ac < bc$.

3\. madde. Yine $bc - ac = (b - a)c$. Şimdi $b - a$ pozitif, $c$ negatiftir, bu yüzden çarpım negatiftir. O hâlde $bc < ac$; bu da $ac > bc$ ile aynıdır.

$c$ ile bölmek, $\frac{1}{c}$ ile çarpmaktır. $\frac{1}{c}$ sayısı $c$ ile aynı işaretlidir, bu yüzden bölme de çarpmayla aynı kuralları izler.
:::

::: lean prop:ine-moves
:::

İspat, $bc - ac = (b - a)c$ dağılma özelliğini ve bir çarpımın işaretine ilişkin kuralı kullanır. $c = -1$ için 3. madde, @fig:ine-mirror içindeki aynalamaya karşılık gelir.

Bu hamleler, [[equivalent-equations|denk denklemler]] veren hamlelerin denklemler için yaptığı gibi, bir eşitsizliği ona denk bir eşitsizliğe dönüştürür. Her hamlenin bir ters işlemi vardır. $3$ eklemenin ters işlemi $3$ çıkarmaktır. $-2$ ile çarpmanın ters işlemi $-2$'ye bölmektir ve bu da eşitsizliği eski yönüne döndürür.

::: example ex:ine-moves (Doğru bir cümle üzerindeki hamleler)
$-1 < 4$ ile başlayın. Her hamleyi yapın ve yeni cümleyi yazın.

Adım 1. $6$ ekleyin: $5 < 10$. Eşitsizliğin yönü aynı kalır.

Adım 2. $-1 < 4$ eşitsizliğini $2$ ile çarpın: $-2 < 8$. $2$ sayısı pozitif olduğu için eşitsizliğin yönü aynı kalır.

Adım 3. $-1 < 4$ eşitsizliğini $-3$ ile çarpın: $3$ ve $-12$. $-3$ sayısı negatif olduğu için eşitsizliğin yönünü değiştirin: $3 > -12$. Bu doğrudur.
:::

Bir hamle listede yoktur. İki tarafı da $0$ ile çarpamazsınız. $2 < 5$ eşitsizliğinden $0$ ve $0$ elde edersiniz; $0 < 0$ ise yanlıştır. $0$ ile çarpmak bilgiyi kaybettirir ve bu işlemin ters işlemi yoktur.

::: pitfall pit:ine-negative (Negatif bir bölen ve yönü değiştirilmeyen eşitsizlik)
Bu, eşitsizliklerde en sık yapılan hatadır. $-3x < 12$ eşitsizliğini ele alın. Bir öğrenci $-3$'e böler ve $x < -4$ yazar. $x = 0$ için deneyin: bu durumda $-3 \cdot 0 = 0 < 12$ doğrudur, yani $0$ bir çözümdür. Ama $0 < -4$ yanlıştır, bu yüzden $x < -4$ cevabı yanlıştır. $-3$'e bölmek eşitsizliğin yönünü değiştirir. Doğru cevap $x > -4$'tür. Negatif bir sayıyla çarptığınızda ya da böldüğünüzde, aynı adımda eşitsizliğin yönünü değiştirin.
:::

::: check chk:ine-moves
1. $3 < 7$ eşitsizliğinden yola çıkarak, iki tarafı da $-2$ ile çarptığınızda elde ettiğiniz cümleyi yazın.
2. $x \ge 4$ eşitsizliğinin iki tarafını da $-4$'e böldüğünüzde elde ettiğiniz cümleyi yazın.
3. $-5x > 20$ eşitsizliğini çözün.
4. $-1 < 2$ eşitsizliğinin iki tarafından da $10$ çıkarmak eşitsizliğin yönünü değiştirir mi?
:::
