---
title: Çözümler
source: content/T1-elementary-number-theory/08-pell/solutions.md
source_hash: "63b95dad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pell-history
1. $y = 1$ için $7$, $y = 2$ için $25 = 5^2$ bulunur, bu yüzden $(5, 2)$ en küçük pozitif çözümdür.
2. $x^2 - 4y^2 = (x - 2y)(x + 2y) = 1$ eşitliği $x - 2y = x + 2y = \pm 1$ olmasını gerektirir, yani $y = 0$ olur.
3. $|17/12 - \sqrt 2| = 1/(12(17 + 12\sqrt 2)) < 1/(12 \cdot 33) = 1/396$. Gerçek değer yaklaşık $0.00245$'tir.
:::

::: answer chk:pell-composition
1. $(2 \cdot 2 + 3 \cdot 1 \cdot 1, 2 \cdot 1 + 1 \cdot 2) = (7, 4)$ ve $49 - 3 \cdot 16 = 1$.
2. $(3 + 2\sqrt 2)^{-1} = 3 - 2\sqrt 2$ ve $(3 + 2\sqrt 2)^3 = (17 + 12\sqrt 2)(3 + 2\sqrt 2) = 99 + 70\sqrt 2$.
3. $(1 + 2, 1 + 1) = (3, 2)$. Norm $(-1)(-1) = 1$ olur, yani bu ikili $x^2 - 2y^2 = 1$ denklemini sağlar.
:::

::: answer chk:pell-from-cf
1. Periyodun uzunluğu 4'tür ve yakınsayanlar $2/1$, $3/1$, $5/2$, $8/3$'tür. Böylece $(x_1, y_1) = (p_3, q_3) = (8, 3)$ olur.
2. $n + 1$ sayısı 5'in katı olan $p_n/q_n$ yakınsayanları $\pm 1$ denklemini sağlar: $n = 4, 14, 24, \dots$ için $-1$, $n = 9, 19, \dots$ için $+1$ elde edilir. Bunların ilkleri $18/5$ ve $649/180$ yakınsayanlarıdır.
3. $x^2 - d y^2 = 2$ için hata $2/(y(x + y\sqrt d))$ olur ve Legendre ölçütü $x + y\sqrt d > 4y$ olmasını ister. $x > y\sqrt d$ olduğundan bu, $d \geq 5$ için doğrudur ama $d = 2$ için bozulabilir ($d = 3$ için denklemin hiç çözümü yoktur): $x^2 - 2y^2 = 2$ denkleminin $(2, 1)$ çözümü $\sqrt 2$ sayısının bir yakınsayanı değildir.
:::

::: answer chk:pell-all
1. $u_{n+1} = 4u_n - u_{n-1}$ ile: $(2, 1)$, $(7, 4)$, $(26, 15)$, $(97, 56)$.
2. Evet, $9 - 8 = 1$ ve $-3 + 2\sqrt 2 = -(3 - 2\sqrt 2) = -\varepsilon^{-1}$.
3. $y_0 = 0$ ve $y_{n+1} = 2x_n + 3y_n$ olduğundan, tümevarımla her $y_n$ çifttir.
:::

::: answer chk:pell-chakravala
1. Üçlüler $(4, 1, 3)$, $(7, 2, -3)$, $(18, 5, -1)$, $(137, 38, -3)$, $(256, 71, 3)$, $(649, 180, 1)$ olur; $m$ değerleri sırasıyla $m = 2, 4, 4, 2, 4$'tür. Bu 5 adımdır.
2. $(41, 5, 6)$ üçlüsünden $6 \mid 41 + 5m$ olmalıdır, yani $5m \equiv 1$ ve $m \equiv 5 \pmod 6$. Adaylar $5$ ve $11$ için $|m^2 - 67|$ sırasıyla $42$ ve $54$ olur, bu yüzden $m = 5$ ve $k' = -42/6 = -7$.
3. $m$ sınıfı, $|k|$ modülünde $-a b^{-1}$'dir. Bunun için $b$ sayısının $k$ modülünde tersinir olması gerekir. $k \mid m^2 - d$ olduğunun ispatı da $b^2$ çarpanını sadeleştirir.
:::

::: answer chk:pell-general
1. 7 modülünde denklem $x^2 \equiv -1$ olur. $7 \equiv 3 \pmod 4$ olduğundan bu imkânsızdır. Ayrıca $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$ sayısının periyodu çift uzunluktadır.
2. $\sqrt{17} = [4; \overline{8}]$ sayısının periyodu 1'dir ve $(4, 1)$ için $16 - 17 = -1$ bulunur.
3. $\varepsilon = 2 + \sqrt 3$ ve $|N| = 2$ için $|v| \leq (3 + \sqrt 3)\sqrt 2/(2\sqrt 3) \approx 1.93$ elde edilir, yani $|v| \leq 1$.
:::

::: answer chk:pell-cattle
1. $\frac56 \cdot 1602 + 891 = 1335 + 891 = 2226$, $\frac{9}{20} \cdot 1580 + 891 = 711 + 891 = 1602$ ve $\frac{13}{42} \cdot 2226 + 891 = 689 + 891 = 1580$.
2. $T = n(n+1)/2$ için $8T + 1 = (2n + 1)^2$ olur. Tersine, $8T + 1 = h^2$ ise $h$ tek sayıdır, $h = 2n + 1$ yazılır ve $T = n(n+1)/2$ bulunur.
3. $600 \cdot 7766 + 9 \cdot 7766 = 4\,659\,600 + 69\,894 = 4\,729\,494$.
:::

## Alıştırmalar

::: solution exr:pell-small
$(3, 2)$, $(2, 1)$, $(9, 4)$, $(5, 2)$, $(8, 3)$. Periyotlar $\sqrt 2 = [1; \overline 2]$, $\sqrt 3 = [1; \overline{1, 2}]$, $\sqrt 5 = [2; \overline 4]$, $\sqrt 6 = [2; \overline{2, 4}]$ ve $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$'dir. Tek sayı olan $k = 1$ için cevap $p_1/q_1$'dir, yani $3/2$ ve $9/4$. $k = 2$ için cevap yine $p_1/q_1$'dir, yani $2/1$ ve $5/2$. $k = 4$ için cevap $p_3/q_3 = 8/3$'tür.
:::

::: solution exr:pell-next
$d = 2$ için $3 + 2\sqrt 2$ ile çarpın: $(17, 12)$, $(99, 70)$, $(577, 408)$. $d = 5$ için $9 + 4\sqrt 5$ ile çarpın, yani $(x, y) \mapsto (9x + 20y, 4x + 9y)$: $(161, 72)$, $(2889, 1292)$, $(51\,841, 23\,184)$.
:::

::: solution exr:pell-identity
Her iki taraf da $x^2u^2 + d^2y^2v^2 - d x^2 v^2 - d y^2 u^2$ biçiminde açılır, çünkü sağ tarafta $2dxyuv$ çapraz terimleri birbirini götürür. $(9, 4)$ ikilisini kendisiyle bileştirmek $(81 + 80, 72) = (161, 72)$ verir. $(2, 1)$ ikilisini kendisiyle bileştirmek $(4 + 5, 4) = (9, 4)$ verir. Bunun normu $(-1)^2 = 1$'dir: esas çözüm.
:::

::: solution exr:pell-13-29
$d = 13$ için yakınsayanlar $3/1, 4/1, 7/2, 11/3, 18/5$'tir ve $18^2 - 13 \cdot 5^2 = -1$. Kare alınca $(18 + 5\sqrt{13})^2 = 649 + 180\sqrt{13}$ bulunur. $d = 29$ için yakınsayanlar $5/1, 11/2, 16/3, 27/5, 70/13$'tür ve $70^2 - 29 \cdot 13^2 = -1$. Kare alınca $(70 + 13\sqrt{29})^2 = 9801 + 1820\sqrt{29}$ bulunur. Her iki durumda da $k = 5$ tek sayıdır, bu yüzden @thm:pell-negative uygulanır.
:::

::: solution exr:pell-near-isosceles
$a^2 + (a + 1)^2 = c^2$ eşitliği $2a^2 + 2a + 1 = c^2$ demektir. 2 ile çarpın: $(2a + 1)^2 + 1 = 2c^2$. Tersine, $X^2 - 2c^2 = -1$ denkleminin her pozitif $(X, c)$ çözümünde $X$ tek sayıdır, bu yüzden $a = (X - 1)/2$ olur. @exr:pell-group gereğince bu çözümler $1 + \sqrt 2$ sayısının üssü tek sayı olan kuvvetleridir: $(1, 1)$, $(7, 5)$, $(41, 29)$, $(239, 169)$, $(1393, 985)$. $a = 0$ dışarıda bırakılırsa üçgenler $(3, 4, 5)$, $(20, 21, 29)$, $(119, 120, 169)$, $(696, 697, 985)$'tir.
:::

::: solution exr:pell-recurrence-3
Esas çözüm $(2, 1)$'dir, bu yüzden @prop:pell-recurrence önermesinde $2x_1 = 4$ olur. $y_{n+1} = 4y_n - y_{n-1} \equiv y_{n-1} \pmod 2$ ve $y_0 = 0$, $y_1 = 1$ olduğundan $y_n \equiv n \pmod 2$ bulunur.
:::

::: solution exr:pell-no-negative
$d$ sayısının $p \equiv 3 \pmod 4$ olan her asal çarpanı, @thm:qres-supplements gereğince $x^2 \equiv -1 \pmod p$ denkliğini olanaksız kılar. Bu, $3$, $6 = 2 \cdot 3$, $7$, $11$, $12$ ve $21 = 3 \cdot 7$ durumlarını çözer. $34 = 2 \cdot 17$ için bir asal çarpan modülündeki hiçbir denklik işe yaramaz, çünkü $x^2 \equiv -1$ denkliği 2 ve 17 modülünde çözülebilir. $\sqrt{34} = [5; \overline{1, 4, 1, 10}]$ sayısının periyodu çift uzunlukta, yani 4'tür. Bu yüzden @thm:pell-negative teoremi çözüm olmadığını gösterir.
:::

::: solution exr:pell-brahmagupta-two
$(a, b)$ ikilisini kendisiyle bileştirin: $(a^2 + d b^2)^2 - d(2ab)^2 = (-2)^2 = 4$. Burada $d b^2 = a^2 + 2$ olduğundan $a^2 + d b^2 = 2(a^2 + 1)$ olur. $2^2$'ye bölmek $(a^2 + 1)^2 - d(ab)^2 = 1$ verir. $a^2 - d b^2 = 2$ için aynı adımlar $(a^2 - 1)^2 - d(ab)^2 = 1$ verir. $d = 83$ için: $(82, 9)$ ve $6724 - 83 \cdot 81 = 1$. $d = 67$ için: $(221^2 + 1, 221 \cdot 27) = (48\,842, 5967)$, esas çözüm.
:::

::: solution exr:pell-classes-3
Burada $\varepsilon = 2 + \sqrt 3$ ve @chk:pell-general gereğince $|v| \leq 1$ olur. $v = \pm 1$ için $x^2 = 1$ gerekir, $v = 0$ ise hiçbir şey vermez. $\pm 1 \pm \sqrt 3$ sayılarından yalnızca $1 + \sqrt 3 \approx 2.73$, $[\sqrt 2, \varepsilon\sqrt 2) \approx [1.41, 5.28)$ penceresinin içinde kalır. Demek ki tek bir sınıf vardır ve çözümler $\pm(1 + \sqrt 3)\varepsilon^n$ biçimindedir. $N = 6$ için sınır $|v| \leq 3$'tür. Yalnızca $v = \pm 1$ bir kare olan $x^2 = 9$ değerini verir ve yalnızca $3 + \sqrt 3$ pencerenin içinde kalır. Yine tek bir sınıf vardır: $3 + \sqrt 3$ sınıfı.
:::

::: solution exr:pell-prime-negative
$x_1$ çift olsaydı $y_1$ tek sayı olurdu ve $x_1^2 - p y_1^2 \equiv -1 \pmod 4$ çıkardı. İkisi de tek sayı olsaydı sonuç $\equiv 0$ olurdu. Demek ki $x_1$ tek sayıdır ve $y_1 = 2y$ çifttir. $(x_1 - 1)/2$ ve $(x_1 + 1)/2$ çarpanları aralarında asaldır ve çarpımları $p y^2$'dir. Bu yüzden biri $s^2$, öbürü $p t^2$ olur ve $st = y$ sağlanır. $x_1 + 1 = 2s^2$ ve $x_1 - 1 = 2pt^2$ olsaydı, $0 < t < y_1$ olmak üzere $s^2 - pt^2 = 1$ çıkardı ve bu minimallikle çelişirdi. Öyleyse $x_1 - 1 = 2s^2$ ve $x_1 + 1 = 2pt^2$ olur, çıkarma da $s^2 - pt^2 = -1$ verir.
:::

::: solution exr:pell-chakravala-start
$r = \lfloor \sqrt d \rfloor$ olsun. $a = r$ ise $d - r^2 \leq (r + 1)^2 - d$ eşitsizliği $2(d - r^2) \leq 2r + 1$ verir, yani $|k| = d - r^2 \leq r < \sqrt d$. $a = r + 1$ ise $2((r + 1)^2 - d) < 2r + 1$ eşitsizliği $|k| \leq r < \sqrt d$ verir. İkinci iddia için, $b'$ sayısını ve $k' = a'^2 - d b'^2$ sayısını bölen bir asal $a'$ sayısını da böler. Bu, $\gcd(a', b') = 1$ ile çelişir.
:::

::: solution exr:pell-square-triangular
@ex:pell-triangular gereğince $u_n = m_n^2$ olur, burada $X_n + m_n\sqrt 8 = \varepsilon^n$ ve $\varepsilon = 3 + \sqrt 8$'dir. Böylece $m_n = (\varepsilon^n - \varepsilon^{-n})/(2\sqrt 8)$ ve $u_n = (s_n - 2)/32$ olur, burada $s_n = \varepsilon^{2n} + \varepsilon^{-2n}$'dir. $\varepsilon^2 + \varepsilon^{-2} = 34$ olduğundan, @prop:pell-recurrence ispatındaki argüman $s_{n+1} = 34 s_n - s_{n-1}$ verir. Buradan şu çıkar:
$$
u_{n+1} = \frac{34 s_n - s_{n-1} - 2}{32} = 34 u_n - u_{n-1} + \frac{68 - 2 - 2}{32} = 34 u_n - u_{n-1} + 2 .
$$
Kontrol: $34 \cdot 36 - 1 + 2 = 1225$ ve $34 \cdot 1225 - 36 + 2 = 41\,616$.
:::

::: solution exr:pell-group
$N(\alpha) = -1$ için $\alpha' = -1/\alpha$ olur ve @lem:pell-sizes ispatındaki gibi, ancak ve ancak $x, y > 0$ ise $\alpha > 1$ olur. @thm:pell-from-cf gereğince periyodun $k$ uzunluğu tek sayıdır ve $\pm 1$ denkleminin en küçük pozitif çözümü, normu $-1$ olan $(p_{k-1}, q_{k-1})$ ikilisidir. Bu çözüm $\eta$'dır. $\alpha > 0$ normu $\pm 1$ olan bir sayı olsun ve $\eta^n \leq \alpha < \eta^{n+1}$ olacak şekilde $n$ seçin. O zaman $\beta = \alpha\eta^{-n}$ sayısının normu $\pm 1$'dir ve $1 \leq \beta < \eta$ olur, yani $\beta = 1$. $\pm\eta^n$ sayısının normu $(-1)^n$'dir.
:::

::: solution exr:pell-cattle
Boğalar için yazılan üç denklemin rasyonel çözümlerinin uzayı bir boyutludur. Bu uzayı, bileşenlerinin ortak çarpanı olmayan $(2226, 1602, 1580, 891)$ vektörü gerer. İnekler için yazılan dört denklem de bu durumda $(w, x, y, z) = (m/4657)(7\,206\,360, 4\,893\,246, 3\,515\,820, 5\,439\,213)$ verir. 4657 asaldır ve bu dört sayının hiçbirini bölmez, bu yüzden $4657 \mid m$ olur. $h^2 - D t^2 = 1$ denkleminin çıkarımı @sec:pell-cattle kısmında verilmiştir. Sığır sayısı $t$ ile büyür, bu yüzden en küçük çözüm en küçük pozitif $t$ değerine, yani esas çözüme karşılık gelir. $u^n = X_n + Y_n \sqrt{D_0}$ çözümlerinden $9314 \mid Y_n$ olanlar $\{u^n\}$ grubunun bir alt grubunu oluşturur; bunlar $D$ için denklemin çözümleridir. Bu yüzden bu çözümler, böyle en küçük $n_0$ için $u^{n_0}$ sayısının kuvvetleridir ve $D$ için esas çözüm $u^{n_0}$'dır. Lenstra, $n_0$ sayısının $(4657 + 1)/2 = 2329 = 17 \cdot 137$ sayısını böldüğünü açıklar ve bölenleri denemek $n_0 = 2329$ olduğunu gösterir.
:::

::: solution exr:pell-williams
Amthor'un yolu çok daha küçük olan $D_0$ sayısıyla çalışır: 92 terimlik bir periyot $u$ sayısını verir ve $u^{2329}$ için 11 kare alma ile 4 çarpma yeter. $\sqrt D$ sayısının tam periyodu 203 254 terimlidir ve sonuna yakın yakınsayanların her biri yaklaşık 100 000 basamaklıdır. Bu yüzden periyodu çalıştırmak, çok büyük sayılar üzerinde yüz binlerce adım demektir. 206 545 ondalık basamaklı bir tam sayı yaklaşık $206\,545 \log_2 10 \approx 686\,100$ bittir, bu yüzden 36 bitlik yaklaşık 19 060 kelime ister.
:::

::: solution exr:pell-table
$d \leq 1000$ için en büyük esas çözüm $d = 661$ için elde edilir; $x_1 = 16\,421\,658\,242\,965\,910\,275\,055\,840\,472\,270\,471\,049$ sayısı 38 basamaklıdır. Tam kare olmayan 969 tane $d \leq 1000$ sayısından 152'sinin periyodunun uzunluğu tek sayıdır. Chakravala yöntemi daha az adım ister (@fig:pell-chakravala), ama her adımda bir modüler ters hesaplanır. Süreleri kendi makinenizde karşılaştırın.
:::
