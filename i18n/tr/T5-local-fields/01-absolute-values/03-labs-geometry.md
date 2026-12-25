---
title: "Diskler ve üçgenler"
source: content/T5-local-fields/01-absolute-values/03-labs-geometry.md
source_hash: "957f5c98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üçgenler

Bu kısımda $K$, Arşimetçi olmayan bir değerlemeli cisimdir. $\lvert x - y \rvert$ uzaklığı bir [[ultrametric|ultrametriktir]]. $K$'nin üç $x, y, z$ noktası, kenarları $\lvert x - y \rvert$, $\lvert y - z \rvert$ ve $\lvert x - z \rvert$ olan bir üçgen oluşturur. @eq:padl-isosceles gereğince, büyüklükleri farklı olan iki terimin toplamında sonucu büyük olan belirler. Bunu $x - z = (x - y) + (y - z)$ için kullanıyoruz. İki kenar farklıysa üçüncü kenar bu ikisinin büyük olanına eşittir. Demek ki her üçgende en uzun iki kenar eşittir ve yalnızca en kısa olan serbesttir (@fig:labs-triangles).

::: figure fig:labs-triangles {fig=t5-labs-triangles width=0.95}
Kenar uzunluklarıyla üç üçgen. Solda: $2$-adik uzaklıkla $0$, $4$ ve $6$ sayıları. Ortada: $3$-adik uzaklıkla $0$, $1$ ve $2$ sayıları. Sağda: $\mathbb{F}_3((t))$'de, $3^{-\operatorname{ord}_0(f - g)}$ uzaklığıyla $0$, $1$ ve $1 + t$ fonksiyonları.
:::

::: example ex:labs-triangles (Üç üçgen)
@fig:labs-triangles içindeki noktaların uzaklıkları şunlardır.

- $\lvert x \rvert_2$ ile $\mathbb{Q}$'da $0$, $4$, $6$ noktalarının farkları $4$, $2$, $6$, bunların büyüklükleri $\frac14$, $\frac12$, $\frac12$'dir.
- $\lvert x \rvert_3$ ile $\mathbb{Q}$'da $0$, $1$, $2$ noktalarının farkları $1$, $1$, $2$'dir ve üç büyüklük de $1$'dir.
- $c = 3$ ile $\mathbb{F}_3((t))$'de $0$, $1$, $1 + t$ noktalarının farkları $1$, $t$, $1 + t$, bunların büyüklükleri $1$, $\frac13$, $1$'dir.

$2$-adik uzaklık için üç kenarı eşit olan bir üçgen yoktur. Nedenini @sec:labs-valuation açıklar.
:::

Birçok terimin toplamları da aynı kurala uyar. $x_1 + \dots + x_n$ toplamının bir terimi ötekilerin hepsinden büyükse toplamın büyüklüğü bu terimin büyüklüğüdür. Toplam $0$ ise ve terimlerin hepsi birden $0$ değilse en az iki terimin büyüklüğü en büyüktür. Bu son biçimi sık sık kullanıyoruz.

## Diskler

$a \in K$ ve bir $r > 0$ gerçek sayısı için şunu yazıyoruz:
$$ D(a, r) = \{x \in K : \lvert x - a \rvert \leq r\} , \qquad D^{-}(a, r) = \{x \in K : \lvert x - a \rvert < r\} . $$ {#eq:labs-discs}
Birincisi, yarıçapı $r$ olan *kapalı disk*, ikincisi ise yarıçapı $r$ olan *açık disktir*.

::: proposition prop:labs-discs (Arşimetçi olmayan bir cisimde diskler)
$K$, Arşimetçi olmayan bir değerlemeli cisim olsun.

1. Bir diskin her noktası bir merkezdir: $b \in D(a, r)$ ise $D(b, r) = D(a, r)$'dir. Aynısı açık diskler için de geçerlidir.
2. Açık ya da kapalı iki disk ya ayrıktır ya da biri ötekini içerir.
3. Açık ya da kapalı her disk, $K$'nin hem açık hem kapalı bir kümesidir.
4. $A$ ve $B$ ayrık diskler olsun. O zaman $\lvert a - b \rvert$ bütün $a \in A$ ve $b \in B$ için aynı sayıdır.
:::

::: proof
1. $\lvert b - a \rvert \leq r$ olsun. $\lvert x - a \rvert \leq r$ ise $\lvert x - b \rvert \leq \max(\lvert x - a \rvert, \lvert a - b \rvert) \leq r$ olur. Demek ki $D(a, r) \subseteq D(b, r)$'dir ve simetri gereğince diskler eşittir. Açık diskler için $\leq$ yerine $<$ yazarız.

2. $c$ her iki diskin de bir noktası olsun. 1. madde gereğince ikisinin de merkezidir. Demek ki her disk, $\lvert x - c \rvert$'nin bir $[0, r]$ ya da $[0, r)$ aralığında olduğu bütün $x$'lerin kümesidir. Böyle iki aralıktan biri ötekini içerir.

3. $A$, yarıçapı $r$ olan bir disk olsun. $c \in A$ ise 1. madde gereğince $D^{-}(c, r) \subseteq A$'dır, dolayısıyla $A$ açıktır. $c \notin A$ ise $D^{-}(c, r)$, $A$'dan ayrıktır. Aksi hâlde ikisinin ortak bir $d$ noktası vardır ve 1. madde $c \in D^{-}(c, r) = D^{-}(d, r) \subseteq A$ verir. Demek ki $A$'nın tümleyeni açık, $A$ ise kapalıdır.

4. $a, a' \in A$ ve $b \in B$ olsun, $r$ de $A$'nın yarıçapı olsun. $a$, $A$'nın bir merkezi ve $b \notin A$ olduğundan, her iki durumda da, yani kapalı disk için de açık disk için de, $\lvert a - a' \rvert < \lvert a - b \rvert$ olur. Demek ki $\lvert a' - b \rvert = \lvert (a' - a) + (a - b) \rvert = \lvert a - b \rvert$'dir. Aynı biçimde $b$'yi $B$'nin içinde hareket ettirebiliriz.
:::

::: lean prop:labs-discs
:::

Adlardaki “açık” ve “kapalı” sözcükleri hangi eşitsizliği aldığımızı söyler. Topolojide her iki tür de açık ve kapalıdır. @fig:labs-discs içindeki boşluklar, 4. madde gereğince, gerçektir.

::: figure fig:labs-discs {fig=t5-labs-discs width=0.6}
$\mathbb{Z}_3$'te yarıçapı $1$, $\frac13$, $\frac19$ ve $\frac{1}{27}$ olan diskler. Her disk, bir sonraki yarıçapta üç disk içerir. En küçük $27$ tanesi nokta olarak çizilmiştir ve sayılar $9$ modülündeki sınıfların adıdır. İki disk iç içedir ya da ayrıktır.
:::

İşte üç sonuç.

*Bağlantılı parçalar yoktur.* $a \neq b$, bir $M \subseteq K$ kümesinin iki noktası olsun. $D^{-}(a, \lvert a - b \rvert)$ diski $a$'yı içerir, $b$'yi içermez ve hem açık hem kapalıdır. Demek ki $M$ bağlantılı değildir. $K$'nin boş olmayan bağlantılı alt kümeleri yalnızca tek noktalardır.

*Cauchy dizileri.* $K$'deki bir $(x_n)$ dizisi, $\lvert x_{n + 1} - x_n \rvert \to 0$ olur olmaz bir Cauchy dizisidir, çünkü
$$ \lvert x_{n + m} - x_n \rvert \leq \max_{0 \leq i < m} \lvert x_{n + i + 1} - x_{n + i} \rvert . $$ {#eq:labs-cauchy}
$\mathbb{R}$'de $1 + \frac12 + \frac13 + \cdots$'nin kısmi toplamları bunun yeterli olmadığını gösterir. Demek ki Arşimetçi olmayan bir tam cisimde bir $\sum x_n$ serisi ancak ve ancak $x_n \to 0$ ise yakınsar.

*Hatalar birikmez.* Yaklaşık sayıların uzun bir toplamı, en kötü terimi kadar iyidir.

::: pitfall pit:labs-radius (Bir disk merkezini ve yarıçapını bilmez)
$\mathbb{Q}_3$'te $D(0, 1)$, $D(7, 1)$ ve $D(0, 2)$ diskleri aynı kümedir, $\mathbb{Z}_3$'tür; $D^{-}(0, 3)$ de öyledir. Sıfırdan farklı bütün büyüklükler $3$'ün kuvvetleridir, dolayısıyla yarıçap $1$'den $3$'ün altındaki her sayıya kadar hareket edebilir. Böyle bir cisimde bir diskin yarıçapından söz ettiğimizde, iki noktasının en büyük uzaklığını kastederiz. $\mathbb{Z}_3$ için bu $1$'dir.
:::

## Disklerin ağacı

$\mathbb{Z}_3$'ün, yarıçapları $1, \frac13, \frac19, \dots$ olan disklerini alıyoruz. Yarıçapı $3^{-n}$ ve merkezi $a$ olan disk, $a + 3^n\mathbb{Z}_3$ sınıfıdır. $a$, $a + 3^n$ ve $a + 2 \cdot 3^n$'nin $3^{n + 1}$ modülündeki üç sınıfına ayrılır. Demek ki her düğümün altında üç düğüm vardır (@fig:labs-tree).

Bir $x \in \mathbb{Z}_3$ sayısı her yarıçaptan tek bir diske aittir. Bu diskler tepeden aşağıya inen bir yol oluşturur ve $x$ hepsinin biricik ortak noktasıdır. $x$'in basamakları yolun üç daldan hangisini tuttuğunu söyler. Demek ki $\mathbb{Z}_3$'ün noktaları sonsuz yollardır (@thm:padl-expansion).

::: figure fig:labs-tree {fig=t5-labs-tree width=0.95}
$\mathbb{Z}_3$'ün, yarıçapı $\frac{1}{27}$ olana kadar inen diskleri. Dallardaki etiketler basamaklardır ve son adımda yalnızca kalın yolun basamağı yazılmıştır. Yol $x = \frac14$'e aittir ve $1$'in $3$ modülündeki, $7$'nin $9$ modülündeki ve $7$'nin $27$ modülündeki sınıflarından geçer.
:::

::: example ex:labs-path ($\frac14$'ün yolu)
$x = \frac14$'ün $3$, $9$ ve $27$ modüllerindeki sınıfları gerekir. $4 \cdot 1 \equiv 1 \pmod 3$ ve $4 \cdot 7 = 28 \equiv 1 \pmod{27}$ denkliklerinden $x \equiv 1 \pmod 3$ ve $x \equiv 7 \pmod{27}$ olduğunu görürüz. $7 = 1 + 2 \cdot 3 + 0 \cdot 9$ olduğundan ilk basamaklar $1, 2, 0$'dır. Sonraki basamak $2$'dir, çünkü $4 \cdot 61 = 244 = 3 \cdot 81 + 1$ ve $61 = 7 + 2 \cdot 27$'dir. Daha sonraki bütün basamaklar şundan çıkar:
$$ \tfrac14 = 1 + 3 \cdot \frac{2}{1 - 9} = 1 + 2 \cdot 3 + 2 \cdot 3^3 + 2 \cdot 3^5 + \cdots . $$
:::

Ağaç uzaklıkları gösterir. $x \neq y$, $\mathbb{Z}_3$'te olsun. İki yolun son bir ortak düğümü vardır ve bu, her iki sayıyı da içeren en küçük disktir. Yarıçapı $\lvert x - y \rvert$'dir. Üçgenler için kural, üç yol hakkında bir ifadedir.

::: example ex:labs-cluster (Ağaçta dört sayı)
$1$, $4$, $10$ ve $28$'i alın. Farklar $28 - 1 = 27$, sonra $10 - 1 = 9$ ve $28 - 10 = 18$, son olarak $4 - 1 = 3$, $10 - 4 = 6$ ve $28 - 4 = 24$'tür. $3$-adik büyüklükler $\frac{1}{27}$, sonra iki kez $\frac19$, sonra da üç kez $\frac13$'tür. Demek ki birbirine en yakın olanlar $1$ ve $28$'dir. $10$ sayısı onlara $\frac19$ yarıçapında, $4$ ise bu üçüne $\frac13$ yarıçapında katılır.
:::

Bütün $\mathbb{Q}_3$ cismi için ağaç yukarıya da gider. $\mathbb{Z}_3$ diski, $\frac13\mathbb{Z}_3$'teki üç diskten biridir, o da $\frac19\mathbb{Z}_3$'teki üç diskten biridir ve bu böyle devam eder. O zaman her düğümün üstünde tek bir komşusu, altında üç komşusu vardır.

$\mathbb{F}_3((t))$ cismi aynı ağacı verir. Diskleri $f + t^n\mathbb{F}_3[[t]]$ kümeleridir; burada $\mathbb{F}_3[[t]]$ kuvvet serileri halkasıdır ve bir $a_0 + a_1t + a_2t^2 + \cdots$ serisi, basamakları $a_0, a_1, a_2, \dots$ olan yoldur. Demek ki ağaç $\mathbb{Q}_3$'ü $\mathbb{F}_3((t))$'den ayırt edemez. Fark toplamadadır. $\mathbb{F}_3((t))$'de basamaklar birer birer $3$ modülünde toplanır, $\mathbb{Q}_3$'te ise bir elde vardır. $c = 3$ ile ikisi, metrik uzaylar olarak izometriktir.

::: check chk:labs-geometry
1. $\mathbb{Q}_3$'ün $D(1, \frac19)$, $D(10, \frac19)$, $D(4, \frac13)$ ve $D(5, \frac13)$ disklerinden hangileri eşit, iç içe ya da ayrıktır?
2. $\mathbb{Q}_5$'in, aralarındaki bütün uzaklıklar $1$ olan en çok kaç noktası olabilir?
3. Arşimetçi olmayan bir cisimde $\lvert x_1 \rvert = 5$ ve $\lvert x_2 \rvert = 1$ ile $x_1 + x_2 + x_3 = 0$ olsun. $\lvert x_3 \rvert$ değerini bulun.
:::
