---
title: "Üçgen eşitsizliği"
source: content/S24-precalculus/03-inequalities-and-means/03-ieq-triangle.md
source_hash: "71909704"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayı doğrusunda sağa 3 adım yürüyün, sonra 2 adım daha. Başladığınız yerden 5 adım uzakta olursunuz. Şimdi sağa 3 adım, sonra sola 5 adım yürüyün. 8 adım yürüdünüz ama başlangıçtan yalnızca 2 adım uzaktasınız. Başlangıçtan uzaklık, yürüdüğünüz adım sayısından fazla değildir. Adımlar zıt yönlerdeyse uzaklık daha da azdır.

## Eşitsizlik

@fig:ieq-triangle-steps iki yürüyüşü çiziyor. Önce $a$ adımı, sonra $b$ adımı atarsanız $a + b$ noktasında kalırsınız. Başlangıçtan uzaklık $|a + b|$ olur, yürüyüşün uzunluğu ise $|a| + |b|$'dir.

::: figure fig:ieq-triangle-steps {fig=s24-ieq-triangle-steps width=0.9}
Önce $a$ adımı, sonra $b$ adımı atılan iki yürüyüş. Üstte: $a = 3$ ve $b = 2$ aynı yöne gider ve yürüyüş $|a + b| = 5 = |a| + |b|$ noktasında biter. Altta: $a = 3$ ve $b = -5$ zıt yönlere gider, ikinci adım geri yürür ve yürüyüş $-2$ noktasında biter, yani $|a + b| = 2 < |a| + |b| = 8$.
:::

::: theorem thm:ieq-triangle (Mutlak değer için üçgen eşitsizliği)
Her $a$ ve $b$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$ |a + b| \le |a| + |b|. $$
Eşitlik ancak ve ancak $ab \ge 0$ ise, yani $a$ ile $b$ zıt işaretli değilse geçerlidir.
:::

::: proof
Her $u$ sayısı için $-|u| \le u \le |u|$ olur, çünkü $|u|$ ya $u$ ya da $-u$'dur ve negatif değildir. O hâlde şu eşitsizlikler geçerlidir:
$$ -|a| \le a \le |a|, \qquad -|b| \le b \le |b|. $$
İki zinciri toplamak (@prop:ieq-rules önermesindeki üçüncü kural) şunu verir:
$$ -\left(|a| + |b|\right) \le a + b \le |a| + |b|. $$
@prop:ieq-abs-interval önermesi, $\le$ ve $r = |a| + |b|$ ile uygulandığında bu, $|a + b| \le |a| + |b|$ demektir. ($|a| + |b| = 0$ ise $a = b = 0$ olur ve iki taraf da 0'dır.)

Eşitlik için iki taraf da negatif olmadığından @prop:ieq-squares gereğince karelerini karşılaştırabiliriz:
$$ |a + b|^2 = a^2 + 2ab + b^2, \qquad \left(|a| + |b|\right)^2 = a^2 + 2|ab| + b^2. $$
Bunlar ancak ve ancak $ab = |ab|$, yani $ab \ge 0$ ise eşittir.
:::

Bu, **mutlak değer için üçgen eşitsizliği**dir. Adı düzlemden gelir. S12'de bir üçgenin her kenarının diğer ikisinin toplamından kısa olduğunu görmüştük. Bu, kenarlar için [[triangle-inequality|üçgen eşitsizliğidir]]. S23'te @sec:modulus kısmı aynısını karmaşık sayılar için gösterdi: $|z + w| \le |z| + |w|$. Sayı doğrusunda üçgen düzdür: üç köşesi 0, $a$ ve $a + b$'dir.

Eşitsizlik daha çok terime de genişler. Üç sayı için, teoremi iki kez kullanarak $|a + b + c| \le |a + b| + |c| \le |a| + |b| + |c|$ elde ederiz. Terim sayısı ne olursa olsun aynı yoldan gidilir.

## Ondan çıkan iki biçim

::: corollary cor:ieq-distances (Üçüncü bir noktadan geçen uzaklıklar)
Her $x$, $y$ ve $z$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$ |x - z| \le |x - y| + |y - z|. $$
:::

::: proof
@thm:ieq-triangle teoremini, toplamı $x - z$ olan $a = x - y$ ve $b = y - z$ için uygulayın.
:::

Sözle: $x$'ten $z$'ye uzaklık, $x$'ten $y$'ye uzaklık ile $y$'den $z$'ye uzaklığın toplamından fazla değildir. $y$ üzerinden dolaşmak hiçbir zaman daha kısa değildir.

::: corollary cor:ieq-reverse (Ters üçgen eşitsizliği)
Her $a$ ve $b$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$ \big| |a| - |b| \big| \le |a - b|. $$
:::

::: proof
$a = (a - b) + b$ yazın. @thm:ieq-triangle gereğince $|a| \le |a - b| + |b|$ olur, yani $|a| - |b| \le |a - b|$. $a$ ile $b$'yi değiştirmek $|b| - |a| \le |b - a| = |a - b|$ verir. Böylece $|a| - |b|$ sayısı da, onun negatifi de $|a - b|$'den fazla değildir. İddia budur.
:::

Ters biçim bir alt sınır verir. $|x| \le 1$ ise $|x^2 - 4| \ge 4 - |x|^2 \ge 4 - 1 = 3$ olur. Bir kesrin paydası için alt sınır, kesir için üst sınırdır: $|x| \le 1$ iken şu eşitsizlik geçerlidir:
$$ \left|\frac{1}{x^2 - 4}\right| \le \frac{1}{3}. $$

::: pitfall pit:ieq-minus (Yanlış işaret)
$|a - b| \le |a| - |b|$ yazmak cazip gelir. Bu yanlıştır: $a = 1$ ve $b = -1$ için sol taraf 2, sağ taraf 0'dır. Doğru üst sınır, @thm:ieq-triangle teoreminde $b$ yerine $-b$ koyarak bulunan $|a - b| \le |a| + |b|$'dir. Mutlak değer çubuklarının içindeki eksi işareti, dışarıda artı işareti olur.
:::

## Ne kadar yakın yeterince yakındır?

$x$ sayısının 2'ye yakın olduğunu varsayın. $x^2$ sayısı 4'e ne kadar yakındır? Bu soru, Bölüm 8'in ve N1'in limitlerine doğru ilk adımdır.

::: example ex:ieq-bound-square (Bir noktanın yakınında sınır)
$|x - 2| < 0.1$ olsun. Farkı çarpanlarına ayırın: $|x^2 - 4| = |x - 2|\,|x + 2|$. Birinci çarpan 0.1'den küçüktür. İkincisi için $x + 2 = (x - 2) + 4$ yazın ve üçgen eşitsizliğini kullanın:
$$ |x + 2| \le |x - 2| + 4 < 0.1 + 4 = 4.1. $$
Böylece $|x^2 - 4| < 0.1 \cdot 4.1 = 0.41$ olur. $x$ sayısı 2'ye 0.1'den az uzaktaysa $x^2$ sayısı 4'e 0.41'den az uzaktadır.
:::

@fig:ieq-window bunu grafik üzerinde bir pencere olarak gösteriyor. Sınır gerçeğe yakındır: $x = 2.1$ için kare $4.41$'dir. Aynı adımlar her uzaklık için işler. $d \le 1$ olmak üzere $|x - 2| < d$ ise $|x + 2| < 5$ olur ve $|x^2 - 4| < 5d$ çıkar. $x^2$ sayısını 4'e 0.001'den yakın tutmak için $x$ sayısının 2'ye 0.0002'den yakın olması yeterlidir.

::: figure fig:ieq-window {fig=s24-ieq-window width=0.9}
Solda: $y = x^2$ grafiği ve $(2, 4)$ noktasının çevresinde küçük bir kutu. Sağda: büyütülmüş kutu. $1.9 < x < 2.1$ için $x^2$ değerleri 3.61 ile 4.41 arasındadır. Bu değerler, $|x^2 - 4| < 0.41$ tahmininin verdiği 3.59 ile 4.41 arasındaki bandın içinde kalır.
:::

::: example ex:ieq-bound-poly (Bir aralıkta sınır)
$-2 \le x \le 2$ için $|x^3 - 2x + 1|$ en çok ne kadar büyük olabilir? Üç terimli üçgen eşitsizliğiyle şu sınır bulunur:
$$ |x^3 - 2x + 1| \le |x|^3 + 2|x| + 1 \le 8 + 4 + 1 = 13. $$
Sınır çabuk bulunur ama gerçek en büyük değerden büyük olabilir. Burada $x = 2$ için değer 5, $x = -2$ için değer $-3$'tür. Bir sınırın işe yaraması için en iyi sınır olması gerekmez.
:::

::: check chk:ieq-triangle
1. $|a + b| < |a| + |b|$ olan $a$ ve $b$ sayıları ile $|a + b| = |a| + |b|$ olan sayılar bulun.
2. $|x - 3| < 0.01$ olsun. $|x^2 - 9| < 0.0601$ olduğunu ispatlayın.
3. $|x| \le 2$ ise $|x^2 + x - 1| \le 7$ olduğunu ispatlayın.
4. @cor:ieq-reverse sonucunu kullanarak $|x - 5| < 1$ ise $|x| > 4$ olduğunu gösterin.
:::
