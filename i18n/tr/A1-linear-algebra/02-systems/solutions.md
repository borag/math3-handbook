---
title: Çözümler
source: content/A1-linear-algebra/02-systems/solutions.md
source_hash: "053c1f20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:two-pictures
1. $x \begin{bmatrix} 2 \\ 1 \end{bmatrix} + y \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 5 \\ 1 \end{bmatrix}$. İki denklemi toplamak $3x = 6$ verir, bu yüzden $x = 2$ ve $y = 1$: $2(2, 1) + 1(1, -1) = (5, 1)$.
2. İkinci denklem 2'ye bölününce $x + 2y = 2.5$ olur, bu yüzden iki doğru paralel ve farklıdır. Çözüm yoktur.
3. Sütunlara göre: $1 \cdot (1, 0) + 1 \cdot (0, 1) + 1 \cdot (2, -1) = (3, 0)$. Satırlara göre: $(1, 0, 2) \cdot (1, 1, 1) = 3$ ve $(0, 1, -1) \cdot (1, 1, 1) = 0$. İkisi de $(3, 0)$ verir.
4. $3x - y = 0$ ve $x + 2 = y$ doğrusaldır. $xy = 1$ ve $x + 1/y = 2$ doğrusal değildir.
:::

::: answer chk:elimination
1. $R_2 \to R_2 - 2R_1$ işlemi $-3y = -3$ verir, bu yüzden $y = 1$ olur, sonra $2x = 5 - 1$ olduğundan $x = 2$ bulunur.
2. $R_3 \to R_3 + 4R_1$.
3. Üç türden biri değildir ama $R_1 \to 2R_1$ ve ardından $R_1 \to R_1 + R_2$ işlemlerinin birleşimidir, yani iki satır işlemidir. Bu yüzden çözüm kümesini değiştirmez.
4. $z = 2$, sonra $y = 1 + z = 3$, sonra $x = 2 - y - z = -3$.
:::

::: answer chk:row-reduction
1. Evet. Pivot sütunları 1 ve 3'tür.
2. $R_2 \to R_2 - 2R_1$ işlemi $(0, 0, 1)$ satırını verir, $R_1 \to R_1 - 3R_2$ işlemi de $(1, 2, 0)$ verir. İndirgenmiş biçim $\left[\begin{smallmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{smallmatrix}\right]$ ve rank 2'dir.
3. $x_1$ pivot değişken, $x_2$ ve $x_3$ serbest değişkendir: $\mathbf{s}_2 = (-2, 1, 0)$ ve $\mathbf{s}_3 = (1, 0, 1)$.
4. $5 - 3 = 2$.
:::

::: answer chk:solution-sets
1. $x_3$ serbesttir, $x_1 = 2 - 4x_3$ ve $x_2 = 3 + x_3$, bu yüzden $\mathbf{x} = (2, 3, 0) + x_3(-4, 1, 1)$.
2. $R_2 \to R_2 - 2R_1$ işlemi $0 = h - 6$ verir. Sistem ancak ve ancak $h = 6$ ise tutarlıdır.
3. Evet: $4 + 0 - 1 = 3$ ve $4 - 0 - 3 = 1$. Bu, $z = -1$ olan noktadır.
4. Sonsuz çoklukta. Homojen sistemin $6 - 4 = 2$ temel çözümü vardır.
:::

::: answer chk:homogeneous
1. $x_1 = x_2 - 2x_3 + x_4$ ve $x_2$, $x_3$, $x_4$ serbesttir: $\mathbf{s}_2 = (1, 1, 0, 0)$, $\mathbf{s}_3 = (-2, 0, 1, 0)$, $\mathbf{s}_4 = (1, 0, 0, 1)$.
2. Evet, @cor:more-unknowns gereğince: 3 bilinmeyen ve 2 denklem var. İndirgenmiş biçim $\left[\begin{smallmatrix} 1 & 0 & -1 \\ 0 & 1 & 2 \end{smallmatrix}\right]$ ve temel çözüm $(1, -2, 1)$'dir.
3. $A(\mathbf{x} + \mathbf{y}) = \mathbf{0} + \mathbf{b} = \mathbf{b}$, bu yüzden $A\mathbf{x} = \mathbf{b}$ denklemini sağlar.
4. $R_2 \to R_2 - kR_1$ işlemi $(4 - k^2)y = 0$ verir. Sıfırdan farklı bir çözüm ancak ve ancak $k^2 = 4$ ise vardır, yani $k = 2$ ya da $k = -2$.
:::

::: answer chk:networks
1. $2I_1 - 2I_3 = 8$. Bu, sol çevrim denklemi eksi sağ çevrim denklemidir, bu yüzden o ikisinin her çözümü bunu sağlar. Sisteme eklenince sıfır satırına indirgenir ve rank 3 kalır.
2. Hayır. $x_4 = 0$ iken genel çözüm $x_2 = -200$ verir, bu da tek yönlü bir sokakta negatif akış demektir.
3. Hidrojen $2x_1 = 2x_3$, oksijen $2x_2 = x_3$ verir, böylece $2\,\mathrm{H_2} + \mathrm{O_2} \to 2\,\mathrm{H_2O}$ bulunur.
4. Her element bir denklem verir, bu yüzden sistem 5 bilinmeyenli 3 denklemden oluşan homojen bir sistemdir ve @cor:more-unknowns uygulanır.
:::

::: answer chk:cost
1. Beş: $c/a$ çarpanı, sonra $d - (c/a)b$ (iki işlem) ve $f - (c/a)e$ (iki işlem).
2. Dört kat çok denklem yaklaşık $4^3 = 64$ kat fazla tutar: yaklaşık 6.4 saniye.
3. $-3$ elemanı, yani 1. sütunda mutlak değeri en büyük olan eleman.
4. Çıkarma $0.01y = 0.02$ verir, bu yüzden $y = 2$ ve $x = 0$ olur. Verideki $0.01$'lik bir değişiklik çözümü $(1, 1)$'den $(0, 2)$'ye taşıdı.
:::

## Alıştırmalar

::: solution exr:two-by-two
(a) $R_2 \to R_2 - 2R_1$ işlemi $-7y = -7$ verir, bu yüzden $y = 1$ ve $x = 5 - 3y = 2$. Kontrol: $2 + 3 = 5$ ve $4 - 1 = 3$.

(b) $R_2 \to R_2 - \frac{3}{2}R_1$ işlemi $(5 - 6)y = 7 - 9$ verir, bu yüzden $y = 2$ ve $2x = 6 - 4y = -2$, yani $x = -1$. Kontrol: $-2 + 8 = 6$ ve $-3 + 10 = 7$.

(c) Satır resmi: $(5, 0)$ ve $(2, 1)$ noktalarından geçen $x + 3y = 5$ doğrusu ile $(0, -3)$ ve $(2, 1)$ noktalarından geçen $2x - y = 3$ doğrusu $(2, 1)$ noktasında kesişir. Sütun resmi: $(1, 2)$ ve $(3, -1)$ sütunları vardır ve $2(1, 2) + 1(3, -1) = (5, 3)$, yani sağ taraftır.
:::

::: solution exr:three-by-three
$R_2 \to R_2 - 2R_1$ işlemi $(0, 1, 1 \mid 2)$ verir ve $R_3 \to R_3 + R_1$ işlemi $(0, 3, 5 \mid 12)$ verir. Sonra $R_3 \to R_3 - 3R_2$ işlemi $(0, 0, 2 \mid 6)$ verir. Geriye doğru yerine koyma: $z = 3$, $y = 2 - z = -1$, $x = 3 - 2y - z = 2$. Çözüm $(2, -1, 3)$'tür. Üçüncü denklemi kontrol edin: $-2 - 1 + 12 = 9$.
:::

::: solution exr:which-echelon
(a) İndirgenmiş basamak biçimi, pivot sütunları 1 ve 2. (b) Basamak biçimi ama indirgenmiş değil: 2. sütundaki pivot 1 değil 2'dir ve üstündeki 4, 0 değildir. Pivot sütunları 1 ve 2. (c) İkisi de değil: 2. satırın baş elemanı 1. satırınkinin solundadır. (d) İkisi de değil: sıfır satırı sıfırdan farklı bir satırın üstündedir. (e) İndirgenmiş basamak biçimi, pivot sütunları 1 ve 3. (f) Pivotu olmayan indirgenmiş basamak biçimi. Rankı 0'dır.
:::

::: solution exr:reduce-and-solve
$R_2 \to R_2 - 2R_1$ işlemi $(0, 0, 3 \mid 3)$ verir, $R_2 \to \frac{1}{3}R_2$ işlemi $(0, 0, 1 \mid 1)$ verir ve $R_1 \to R_1 + R_2$ işlemi $(1, 2, 0 \mid 2)$ verir. Pivot değişkenler $x_1$ ve $x_3$'tür, $x_2$ serbesttir. Çözümler her $t$ sayısı için $(2 - 2t, t, 1)$'dir, yani $(2, 0, 1) + t(-2, 1, 0)$.
:::

::: solution exr:read-solution-sets
(a) Tek bir çözüm: $(3, -1, 2)$. (b) Hiç yok: son satır $0 = 1$ der. (c) Sonsuz çoklukta: $x_2$ serbesttir ve $\mathbf{x} = (2, 0, 5, -1) + t(3, 1, 0, 0)$. (d) Sistem homojendir ve $x_3$ serbesttir: $\mathbf{x} = t(1, -2, 1)$, sonsuz çoklukta.
:::

::: solution exr:special-solutions
$R_2 \to R_2 - 2R_1$ işlemi $(0, 0, 1, 3)$ verir ve $\left[\begin{smallmatrix} 1 & 2 & 0 & -1 \\ 0 & 0 & 1 & 3 \end{smallmatrix}\right]$ matrisi zaten indirgenmiştir. Rank 2'dir, serbest değişkenler $x_2$ ve $x_4$'tür ve $\mathbf{s}_2 = (-2, 1, 0, 0)$, $\mathbf{s}_4 = (1, 0, -3, 1)$. Kontrol: $A\mathbf{s}_2 = -2(1, 2) + (2, 4) = \mathbf{0}$ ve $A\mathbf{s}_4 = (1, 2) - 3(0, 1) + (-1, 1) = \mathbf{0}$.
:::

::: solution exr:parameter-two
$R_2 \to R_2 - 4R_1$ işlemi $(8 - 4h)y = k - 8$ verir. $h \ne 2$ ise $y = (k - 8)/(8 - 4h)$ ve tek bir çözüm vardır: doğruların eğimleri farklıdır. $h = 2$ ve $k = 8$ ise ikinci denklem birincinin 4 katıdır, iki doğru aynıdır ve sonsuz çoklukta çözüm vardır. $h = 2$ ve $k \ne 8$ ise son satır $0 = k - 8 \ne 0$ der: doğrular paralel ve farklıdır, çözüm yoktur.
:::

::: solution exr:parameter-three
$R_2 \to R_2 - R_1$ işlemi $(a - 1)y + (1 - a)z = 0$ verir ve $R_3 \to R_3 - aR_1$ işlemi $(1 - a)y + (1 - a^2)z = 1 - a$ verir.

$a = 1$ ise üç denklem de $x + y + z = 1$'dir: tek bir düzlem ve sonsuz çoklukta çözüm.

$a \ne 1$ ise yeni ikinci satırı $a - 1$'e, üçüncüyü $1 - a$'ya bölün: $y - z = 0$ ve $y + (1 + a)z = 1$. Çıkarma $(2 + a)z = 1$ verir. $a = -2$ ise bu $0 = 1$ der ve çözüm yoktur. Aksi hâlde $z = 1/(a + 2)$, $y = z$ ve $x = 1 - y - az = 1 - (1 + a)/(a + 2) = 1/(a + 2)$. Yani $a \ne 1$ ve $a \ne -2$ için tek çözüm $x = y = z = 1/(a + 2)$'dir. İlk denklemi kontrol edin: $(2 + a)/(a + 2) = 1$.
:::

::: solution exr:balance
(a) Demir: $x_1 = 2x_3$. Oksijen: $2x_2 = 3x_3$. Serbest değişken $x_3$'tür. $x_3 = 2$ için $x_1 = 4$ ve $x_2 = 3$ bulunur: $4\,\mathrm{Fe} + 3\,\mathrm{O_2} \to 2\,\mathrm{Fe_2O_3}$.

(b) Karbon: $2x_1 = x_3$. Hidrojen: $6x_1 = 2x_4$. Oksijen: $2x_2 = 2x_3 + x_4$. $x_1 = t$ ile: $x_3 = 2t$, $x_4 = 3t$ ve $x_2 = \frac{7}{2}t$. En küçük doğal sayılar $t = 2$ ile gelir: $2\,\mathrm{C_2H_6} + 7\,\mathrm{O_2} \to 4\,\mathrm{CO_2} + 6\,\mathrm{H_2O}$. Oksijeni kontrol edin: $14 = 8 + 6$.
:::

::: solution exr:interpolation
(a) Koşullar $a + b + c = 2$, $a + 2b + 4c = 3$, $a + 3b + 9c = 6$'dır. $R_2 \to R_2 - R_1$ işlemi $(0, 1, 3 \mid 1)$ verir, $R_3 \to R_3 - R_1$ işlemi $(0, 2, 8 \mid 4)$ verir ve $R_3 \to R_3 - 2R_2$ işlemi $(0, 0, 2 \mid 2)$ verir. Böylece $c = 1$, $b = 1 - 3c = -2$, $a = 2 - b - c = 3$ ve parabol $y = 3 - 2x + x^2$'dir.

(b) Homojen sistemin bir $(a, b, c)$ çözümü, $p(x) = a + bx + cx^2$ polinomunu birbirinden farklı üç $x_1$, $x_2$, $x_3$ sayısında sıfır yapar. $c \ne 0$ ise $p$ ikinci derecedendir ve en çok iki sıfırı vardır. $c = 0$ ve $b \ne 0$ ise $p$'nin bir sıfırı vardır. $b = c = 0$ ise $p = a$ ve $a = 0$ olur. Yani $c = 0$, sonra $b = 0$, sonra $a = 0$: yalnızca aşikâr çözüm vardır. @thm:rank-nullity gereğince sistemin $3 \times 3$ matrisinin serbest değişkeni yoktur, bu yüzden rankı 3'tür. @sec:homogeneous kısmının sonuna göre sistemin her sağ taraf için, yani üç yüksekliğin her seçimi için, tek bir çözümü vardır.

(c) Go paketinin testi bu sistemi içerir ve indirgenmiş biçimi son sütunda $(3, -2, 1)$ ile kontrol eder.
:::

::: solution exr:consistency-condition
$R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 - 3R_1$ işlemleri $(0, 1 \mid b_2 - 2b_1)$ ve $(0, 1 \mid b_3 - 3b_1)$ satırlarını verir, $R_3 \to R_3 - R_2$ işlemi de $(0, 0 \mid b_3 - b_2 - b_1)$ verir. Sistemin ancak ve ancak $b_3 = b_1 + b_2$ ise çözümü vardır. $(1, 1, 2)$ için vardır: $y = b_2 - 2b_1 = -1$ ve $x = b_1 - 2y = 3$. $(1, 1, 1)$ için yoktur. Sütun resminde $(1, 2, 3)$ ve $(2, 5, 7)$ sütunlarının ikisi de “üçüncü eleman = birinci + ikinci” koşulunu sağlar, bu yüzden bütün bileşimleri $b_3 = b_1 + b_2$ düzlemindedir ve sağ taraf bu düzlemde olmalıdır.
:::

::: solution exr:roundabout
$A$ kavşağı: $300 + x_3 = x_1$. $B$ kavşağı: $x_1 = x_2 + 100$. $C$ kavşağı: $x_2 = x_3 + 200$. $x_1 - x_3 = 300$, $x_1 - x_2 = 100$, $x_2 - x_3 = 200$ sisteminin genişletilmiş matrisi, $R_2 \to R_2 - R_1$, $R_2 \to -R_2$ ve $R_3 \to R_3 - R_2$ işlemleriyle şuna indirgenir:

$$ \left[\begin{array}{rrr|r} 1 & 0 & -1 & 300 \\ 0 & 1 & -1 & 200 \\ 0 & 0 & 0 & 0 \end{array}\right]. $$

$x_3 = t$ ile akışlar $(300 + t, 200 + t, t)$'dir. Akışlar negatif olamaz, bu yüzden $t \ge 0$'dır ve en küçük akışlar, hepsi $t = 0$ iken, saatte 300, 200 ve 0 arabadır. $(1, 1, 1)$ temel çözümü üçgenin etrafında dönen trafiktir.
:::

::: hint exr:reversible
(a) Üç türü tek tek ele alın. $R_i \to R_i + cR_j$ işleminde $j$. satır değişmez, bu yüzden $R_i \to R_i - cR_j$ işlemi eklenen şeyi çıkarır. (b) Yansıyan: boş dizi. Simetrik: (a) şıkkı gereği adımları ters sırayla geri alın. Geçişken: bir diziyi ötekinin ardından uygulayın. (c) $x = 1$, $y = 2$ sisteminde $c = -1$ deneyin.
:::

::: hint exr:more-unknowns-induction
$m = 0$ ile başlayın: denklem yoksa sıfırdan farklı her vektör bir çözümdür. Adımda, hiçbir denklem $x_1$'i içermiyorsa $(1, 0, \dots, 0)$ vektörü bir çözümdür. Aksi hâlde $a_{11} \ne 0$ olan bir denklemi yer değiştirerek en üste alın ve $i$. denklemden onun $a_{i1}/a_{11}$ katını çıkarın. Son $m - 1$ denklem artık $x_1$'i içermez: $n - 1 > m - 1$ olmak üzere $x_2, \dots, x_n$ gibi $n - 1$ bilinmeyende homojen bir sistem oluştururlar. Tümevarım hipotezinden bu sistemin sıfırdan farklı bir çözümünü alın ve ilk denklemi $x_1$ için çözün. Sonucun özgün sistemi sağladığını kontrol edin.
:::

::: hint exr:all-rref-2x3
Pivot sütunları, 1, 2, 3 sütunlarından en çok ikisinden oluşan bir kümedir. Hiç sütunsuz bir küme, tek sütunlu üç küme ve iki sütunlu üç küme vardır, yani toplam yedi biçim. Her biçimde 0 ya da 1 olmaya zorlanmayan elemanlar, bir pivotun sağında, pivotu olmayan bir sütundadır.
:::

::: hint exr:one-for-all
@thm:solution-structure gereğince, $\mathbf{b}$ için tek bir çözüm olması $A\mathbf{x} = \mathbf{0}$ denkleminin yalnızca $\mathbf{0}$ çözümünün olması demektir. Rankı bulmak için @thm:rank-nullity, sonra $\mathbf{c}$ için @cor:consistency kullanın. $3 \times 2$ boyutlu bir matris için $\mathbf{b} = \mathbf{0}$ ve son satırı sıfır olan bir matris deneyin.
:::

::: hint exr:lights-out
(a) Her basış, dokunduğu ışıklara mod 2'de 1 ekler ve toplama sıraya bağlı değildir. (b) $A$'nın $j$. sütununda, $j$. ışığın ve onun her komşusunun yerinde 1 vardır. $A$ simetriktir. (c) `RREFRat` fonksiyonunu mod 2'deki sayılara uyarlayın: orada pivot, 1 olan herhangi bir elemandır ve bir satırı çıkarmak onu eklemekle aynıdır. Rank 23 ve iki temel çözüm bulmalısınız. Bir $\mathbf{b}$ tahtası ancak ve ancak $[A \mid \mathbf{b}]$ matrisinin rankı da 23 ise kapatılabilir. $A$ simetrik olduğu için bu, ancak ve ancak $\mathbf{b}$'nin iki temel çözümün her birinde çift sayıda yanan ışığı varsa olur. (d) İki testi de geçen tahtaları sayın.
:::

::: hint exr:gauss-jordan-count
$k$. sütunun pivotu için, $j = n - k + 1$ sayısı pivotun sağ komşusundan sağ tarafa kadar olan sütunların sayısı (uçlar dâhil) olsun. Pivot satırını ölçeklemek $j$ bölmeye, diğer $n - 1$ satırın her birini temizlemek $2j$ işleme mal olur. $j(2n - 1)$ ifadesini $j = 1, \dots, n$ üzerinden toplayın ve baş terimi @prop:elimination-count içindekiyle karşılaştırın. Örneklerin `count.go` dosyasındaki sayma fonksiyonları karşılaştırılacak kesin sayıları verir.
:::
