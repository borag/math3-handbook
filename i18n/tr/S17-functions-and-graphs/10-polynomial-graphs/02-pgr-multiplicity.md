---
title: "Kökler ve katlılıkları"
source: content/S17-functions-and-graphs/10-polynomial-graphs/02-pgr-multiplicity.md
source_hash: "4eb68e6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir polinomun gerçek kökleri, grafiğinin $x$ ekseniyle ortak noktalarının apsisleridir. Bazı köklerde grafik ekseni keser, bazılarında ise yalnızca ona değer. Bu fark, $x - a$ çarpanının polinomu kaç kez böldüğünden gelir. Bu kısımda bu sayıyı tanımlayacak ve grafiğe etkisini ispatlayacağız.

## Bir kökün katlılığı

Çarpan teoremine (@thm:rft-factor) göre $a$, ancak ve ancak $x - a$, $p$'yi bölüyorsa $p$'nin köküdür. Bazen $x - a$'nın daha yüksek bir kuvveti de $p$'yi böler. Örneğin,
$$ x^4 - 2x^3 + 2x - 1 = (x - 1)^3 (x + 1). $$
Burada $(x - 1)^3$ polinomu böler ve $x + 1$ bölümü $x = 1$ için 0 değildir.

::: definition def:pgr-multiplicity (Bir kökün katlılığı)
$p$ sıfır polinomu olmayan bir polinom olsun ve $k \ge 1$ bir doğal sayı olsun. $q(a) \ne 0$ olan bir $q$ polinomu için $p(x) = (x - a)^k q(x)$ ise $p$'nin $a$ kökünün katlılığı $k$'dir.
:::

Bir $a$ kökü için $x - a$ çarpanının kaç kez geçtiğini sayan sayıya **katlılık** denir. Katlılığı 1 olan köke basit kök, 2 olana iki katlı kök (@def:qf-double-root: çift katlı ya da çakışık kök), 3 olana üç katlı kök denir. (Okulda katlılığı tek sayı olan köke “tek katlı”, çift sayı olan köke “çift katlı” kök de denir.) Yukarıdaki örnekte 1 üç katlı kök, $-1$ basit köktür.

Her kökün bir katlılığı vardır. $p$'yi $x - a$ ile bölün, bölümü yine $x - a$ ile bölün ve bölümün kökü $a$ olduğu sürece devam edin. Her adım dereceyi 1 düşürür, bu yüzden süreç durur. Bölme sayısı katlılıktır. Sonraki önerme, $p$'yi yazmanın başka hiçbir yolunun farklı bir sayı vermediğini gösterir.

::: proposition prop:pgr-mult-unique (Bir kökün yalnızca bir katlılığı vardır)
$q(a) \ne 0$ ve $s(a) \ne 0$ olmak üzere $p(x) = (x - a)^k q(x) = (x - a)^m s(x)$ ise $k = m$ olur.
:::

::: proof
$k < m$ olsun. O zaman $(x - a)^k \big(q(x) - (x - a)^{m - k} s(x)\big)$ sıfır polinomudur. Sıfırdan farklı iki polinomun çarpımı sıfır polinomu değildir, çünkü @prop:pgr-leading-product gereği baş katsayısı sıfırdan farklı iki sayının çarpımıdır. $(x - a)^k$ sıfır olmadığı için $q(x) = (x - a)^{m - k} s(x)$ olur. $x = a$ koyun: $m - k \ge 1$ olduğundan $q(a) = 0$ çıkar. Bu, $q(a) \ne 0$ ile çelişir. Aynı şekilde $m < k$ da olamaz. Demek ki $k = m$.
:::

::: example ex:pgr-mult-find (Yinelenen bölmeyle katlılık)
$p(x) = x^4 - 5x^3 + 6x^2 + 4x - 8$ polinomunun 2 kökünün katlılığını bulun.

Horner yöntemiyle (@thm:pdiv-synthetic) $x - 2$'ye bölün. $1, -5, 6, 4, -8$ katsayıları, $x^3 - 3x^2 + 4$ bölümünü ve 0 kalanını verir. Bölümün de kökü 2'dir: $8 - 12 + 4 = 0$. Yine bölün: bölüm $x^2 - x - 2$ olur. Bunun 2'deki değeri $4 - 2 - 2 = 0$'dır, bu yüzden bir kez daha bölün: bölüm $x + 1$ olur ve 2'deki değeri $3 \ne 0$'dır. Böylece şunu buluruz:
$$ p(x) = (x - 2)^3 (x + 1), $$
ve 2 üç katlı köktür.
:::

## Kökleri katlılıkla saymak

Bölüm 8, $n$ dereceli bir polinomun en çok $n$ kökü olduğunu ispatladı (@thm:rft-at-most-n). Her kökü katlılığının söylediği kadar sayarsak bu sınır yine geçerlidir. Önce bir lemmaya ihtiyacımız var.

::: lemma lem:pgr-other-root (Başka bir kökteki çarpan)
$a \ne b$ olsun ve $j \ge 0$, $k \ge 0$ olmak üzere $(x - b)^j$, $(x - a)^k q(x)$'i bölsün. O zaman $(x - b)^j$, $q(x)$'i böler.
:::

::: proof
$j$ üzerinde tümevarım kullanırız. $j = 0$ için ispatlanacak bir şey yoktur. $j \ge 1$ olsun ve lemmanın $j - 1$ için geçerli olduğunu varsayalım. $x - b$, $(x - a)^k q(x)$'i böldüğü için $b$ bunun köküdür: $(b - a)^k q(b) = 0$. $b - a \ne 0$ olduğundan $q(b) = 0$ bulunur. Çarpan teoremine göre $q(x) = (x - b) q_1(x)$ olur. Şimdi bir $u$ polinomu için $(x - b)^j u(x) = (x - a)^k (x - b) q_1(x)$ yazılır. @prop:pgr-mult-unique ispatındaki gibi bir $x - b$ çarpanını sadeleştirin: $(x - b)^{j - 1} u(x) = (x - a)^k q_1(x)$. Tümevarım varsayımına göre $(x - b)^{j - 1}$, $q_1(x)$'i böler. Dolayısıyla $(x - b)^j$, $(x - b) q_1(x) = q(x)$'i böler.
:::

::: theorem thm:pgr-count (Katlılıkla sayılan kökler)
$p$'nin derecesi $n \ge 1$ olsun ve $a_1, \dots, a_m$, katlılıkları $k_1, \dots, k_m$ olan, birbirinden farklı kökleri olsun. O zaman bir $s$ polinomu için şu eşitlik sağlanır:
$$ p(x) = (x - a_1)^{k_1} (x - a_2)^{k_2} \cdots (x - a_m)^{k_m} \, s(x) $$
ve $k_1 + k_2 + \dots + k_m \le n$ olur.
:::

::: proof
$(x - a_1)^{k_1} \cdots (x - a_i)^{k_i}$ çarpımının $p$'yi böldüğünü $i$ üzerinde tümevarımla gösteririz. $i = 1$ için bu, $k_1$'in tanımıdır. $p = (x - a_1)^{k_1} \cdots (x - a_i)^{k_i} t(x)$ olsun. $(x - a_{i + 1})^{k_{i + 1}}$ çarpanı $p$'yi böler. @lem:pgr-other-root lemmasını $a_1, \dots, a_i$'nin her biri için bir kez olmak üzere $i$ kez uygulayın: bu çarpan $t$'yi böler. Tümevarım böylece tamamlanır. Son çarpımda dereceleri karşılaştırın: $k_1 + \dots + k_m + \deg s = n$, yani $k_1 + \dots + k_m \le n$.
:::

Örneğin $x^4 - 5x^3 + 6x^2 + 4x - 8$ polinomunun üç katlı kökü 2 ve basit kökü $-1$'dir; $3 + 1 = 4$ de derecesidir.

## Kesmek ve değmek

Bir polinomun 0 olmadığı bir sayının yakınında polinom işaretini korur. Bu, kısmın ana teoremi için gereken araçtır.

::: lemma lem:pgr-near (Bir polinom bir noktanın yakınında işaretini korur)
$q$, $q(a) \ne 0$ olan bir polinom olsun. O zaman $|x - a| < \delta$ olan her $x$ için $q(x)$'in işareti $q(a)$'nın işaretiyle aynı olacak şekilde bir $\delta > 0$ sayısı vardır.
:::

::: proof
$x = a + t$ koyun ve açın. Bu, $q(x) - q(a)$ ifadesini sabit terimi 0 olan, $t$ cinsinden bir polinom olarak yazar, çünkü $t = 0$ için sonuç 0'dır:
$$ q(x) - q(a) = c_1 t + c_2 t^2 + \dots + c_d t^d. $$
$B = |c_1| + |c_2| + \dots + |c_d|$ olsun. $B = 0$ ise $q$, $q(a)$ sabitidir ve her $\delta$ işe yarar. Değilse $\delta$, 1 ile $\frac{|q(a)|}{B}$ sayılarından küçük olanı olsun. $|t| < \delta$ için her $i \ge 1$ değerinde $|t|^i \le |t|$ olduğundan şu sonuç çıkar:
$$ |q(x) - q(a)| \le B |t| < B \delta \le |q(a)|. $$
$q(a)$ ile farkı $|q(a)|$'dan küçük olan bir sayı, $q(a)$ ile aynı işaretlidir.
:::

::: theorem thm:pgr-cross-touch (Kesmek ve değmek)
$a$, $p$'nin katlılığı $k$ olan bir kökü olsun.

1. $k$ tekse $p$, $a$'da işaret değiştirir: $a$'nın bir yanında, $a$'nın yakınında değerler pozitif, öbür yanında negatiftir. Grafik $x$ eksenini $a$'da keser.
2. $k$ çiftse $p$, $a$'nın yakınında her iki yanda aynı işarete sahiptir. Grafik $x$ eksenine $a$'da değer ve geri döner.
:::

::: proof
$q(a) \ne 0$ olmak üzere $p(x) = (x - a)^k q(x)$ yazın. @lem:pgr-near gereği $|x - a| < \delta$ için $q(x)$'in işareti $q(a)$'nın işaretiyle aynı olacak şekilde bir $\delta > 0$ vardır. $x \ne a$ olan böyle $x$ değerleri için $p(x)$'in işareti, $q(a)$'nın işareti ile $(x - a)^k$'nin işaretinin çarpımıdır. $x > a$ için $(x - a)^k$ kuvveti pozitiftir. $x < a$ için $k$ tekse negatif, $k$ çiftse pozitiftir. Bu, her iki maddeyi de verir.
:::

Katlılık, kökün yakınındaki biçimi de değiştirir. @fig:pgr-mult, $k = 1, 2, 3$ için $y = (x + 1)(x - 1)^k$ grafiğini gösteriyor. Basit kökte grafik, bir doğru gibi eğik biçimde keser. İki katlı kökte bir parabol gibi eksene değer. Üç katlı kökte keser ama orada, $y = x^3$ grafiğinin 0'daki hâli gibi yassıdır. Her durumda grafik, $a$'nın yakınında $y = q(a)(x - a)^k$ grafiğine benzer. Bu grafik, $y = x^k$ grafiğinin düşey yönde $q(a)$ ile çarpılmış ve $a$ kadar ötelenmiş hâlidir.

::: figure fig:pgr-mult {fig=s17-pgr-mult width=1}
1 köküne yakın $y = (x + 1)(x - 1)^k$ grafikleri. (a) $k = 1$ için grafik eğik biçimde keser. (b) $k = 2$ için eksene değer ve geri döner. (c) $k = 3$ için keser ve kestiği noktada yassıdır.
:::

::: example ex:pgr-cross-touch (Kökleri okumak)
$p(x) = (x + 3)^2 (x - 1)(x - 4)^3$ için: $-3$'te grafik eksene değer, 1'de eğik biçimde keser, 4'te keser ve orada yassıdır. Derece $2 + 1 + 3 = 6$'dır ve baş terim $x^6$'dır, bu yüzden grafik her iki uçta yukarı gider.
:::

::: pitfall pit:pgr-flat-cross (Yassı bir kesim yine de bir kesimdir)
Üç katlı bir kökün yakınında grafik eksene o kadar yakındır ki özensiz bir çizimde eksenle çakışıyormuş ya da eksene yalnızca değiyormuş gibi görünebilir. Ama katlılığı tek sayı olan bir kökte işaret değişir. $y = x^3$ için $-0.1$'deki değer $-0.001$'dir, yani negatiftir. Grafik 0'ın solunda eksenin altında, sağında yukarısındadır.
:::

::: check chk:pgr-multiplicity
1. Köklerini ve katlılıklarını bulun: $x^3 (x - 2)^2$, $x^3 - 3x - 2$ ve $x^4 - 8x^2 + 16$.
2. $(x - 1)^4 (x + 2)^5 (x - 3)$ grafiği $x$ eksenini hangi köklerde keser?
3. İki katlı kökü 0, üç katlı kökü 1 ve baş katsayısı $-2$ olan 5. dereceden bir polinom bulun.
:::
