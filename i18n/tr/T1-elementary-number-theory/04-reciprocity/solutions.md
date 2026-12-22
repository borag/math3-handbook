---
title: Çözümler
source: content/T1-elementary-number-theory/04-reciprocity/solutions.md
source_hash: "3e521f12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcp-statement
1. $\left(\frac{13}{17}\right) = \left(\frac{17}{13}\right) = \left(\frac{4}{13}\right) = 1$. 7 ve 19'un ikisi de $\equiv 3 \pmod 4$ olduğu için $\left(\frac{7}{19}\right) = -\left(\frac{19}{7}\right) = -\left(\frac{5}{7}\right) = -\left(\frac{2}{5}\right) = 1$. Ayrıca $-46 \equiv 5 \pmod{17}$ ve $\left(\frac{5}{17}\right) = \left(\frac{2}{5}\right) = -1$.
2. Evet. $71 \equiv 7 \pmod 8$ olduğundan $\left(\frac{2}{71}\right) = 1$, ayrıca $\left(\frac{3}{71}\right) = -\left(\frac{2}{3}\right) = 1$ ve $\left(\frac{5}{71}\right) = \left(\frac{1}{5}\right) = 1$.
3. $p = 2$ için, $p = 3$ için (burada $-3 \equiv 0$ olur) ve $p \equiv 1 \pmod 3$ olan asallar için. $p > 3$ için $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$ olur; @exr:rcp-minus-three alıştırmasında gösterildiği gibi.
:::

::: answer chk:rcp-eisenstein
1. $k = 1, \dots, 5$ için $\lfloor 3k/11 \rfloor$ değerleri $0, 0, 0, 1, 1$'dir, bu yüzden $T = 2$ ve $\left(\frac{3}{11}\right) = 1$. Gerçekten de $5^2 = 25 \equiv 3$.
2. $k = 1, 2, 3$ için $\lfloor 11k/7 \rfloor$ değerleri $1, 3, 4$'tür, bu yüzden $T = 8$ ve $\left(\frac{11}{7}\right) = 1$. Bunlar @fig:rcp-opening içinde köşegenin altında kalan 8 noktadır.
:::

::: answer chk:rcp-lattice
1. Dikdörtgenin noktaları $(1, 1)$, $(1, 2)$, $(1, 3)$'tür. $3y = 7x$ köşegeninin $x = 1$ için yüksekliği $7/3$'tür, bu yüzden 2 nokta altında, 1 nokta üstünde kalır. Toplam 3 tek sayıdır ve gerçekten $\left(\frac{3}{7}\right) = -1$, $\left(\frac{7}{3}\right) = 1$.
2. $\sum_{k=1}^{5} \lfloor 13k/11 \rfloor = 1 + 2 + 3 + 4 + 5 = 15$ ve $\sum_{l=1}^{6} \lfloor 11l/13 \rfloor = 0 + 1 + 2 + 3 + 4 + 5 = 15$. $30 = 5 \cdot 6$ toplamı önerme ile uyuşur ve sembollerin çarpımı $(-1)^{30} = 1$'dir.
:::

::: answer chk:rcp-gauss-sums
1. 7 modülünde kareler 1, 2, 4'tür, bu yüzden $g = \zeta + \zeta^2 - \zeta^3 + \zeta^4 - \zeta^5 - \zeta^6$. $7 \equiv 3 \pmod 4$ olduğundan $g^2 = -7$.
2. Toplam $\zeta^2 - \zeta^4 - \zeta^6 + \zeta^8 = \zeta^2 - \zeta^4 - \zeta + \zeta^3 = -g$ olur ve $\left(\frac{2}{5}\right) = -1$'dir.
3. $a = 0, \dots, 4$ için $\left(\frac{a(1 - a)}{5}\right)$ terimleri $0, 0, -1, 1, -1$'dir, çünkü $a(1 - a) \equiv 0, 0, 3, 4, 3$. Böylece $c_1 = -1 = -\varepsilon$.
:::

::: answer chk:rcp-gauss-proof
1. $(1 + x)^3 = 1 + 3x + 3x^2 + x^3 \equiv 1 + x^3 \pmod 3$.
2. $p^* = -3 \equiv 2 \pmod 5$ ve $(p^*)^2 = 4 \equiv -1$. İspat $\left(\frac{5}{3}\right) = \left(\frac{-3}{5}\right) = -1$ verir ve gerçekten $5 \equiv 2$, 3 modülünde bir kare değildir.
:::

::: answer chk:rcp-jacobi
1. Kurallarla: $\left(\frac{21}{55}\right) = \left(\frac{55}{21}\right) = \left(\frac{13}{21}\right) = \left(\frac{21}{13}\right) = \left(\frac{8}{13}\right) = \left(\frac{2}{13}\right)^3 = -1$. Tanımla: $\left(\frac{21}{5}\right) \left(\frac{21}{11}\right) = \left(\frac{1}{5}\right) \left(\frac{10}{11}\right) = 1 \cdot (-1) = -1$.
2. $21 \equiv 5 \pmod 8$ olduğundan $\left(\frac{2}{21}\right) = -1$. Demek ki 2, 21 modülünde bir kare değildir; hatta 3 modülünde de bir kare değildir.
3. Tanım, Legendre sembollerini $n$'nin asal çarpanları üzerinden çarpar ve bunlar yalnızca tek sayı olan asallar için tanımlıdır. Çarpanlara ayırma için $n \geq 1$ gerekir ve $n = 1$ boş çarpım olan 1'i verir.
:::

::: answer chk:rcp-applications
1. 3, 7, 13, 19, 31 ve 37: 3 asalı ve $\equiv 1 \pmod 3$ olan asallar.
2. $37 = 5^2 + 3 \cdot 2^2$ ve $43 = 4^2 + 3 \cdot 3^2$.
3. $F_1 = 5$ için: $3^2 = 9 \equiv -1 \pmod 5$. $F_2 = 17$ için: $3^4 = 81 \equiv -4$, bu yüzden $3^8 \equiv 16 \equiv -1 \pmod{17}$.
:::

## Alıştırmalar

::: solution exr:rcp-compute
$\left(\frac{17}{101}\right) = \left(\frac{101}{17}\right) = \left(\frac{16}{17}\right) = 1$. $\left(\frac{71}{73}\right) = \left(\frac{73}{71}\right) = \left(\frac{2}{71}\right) = 1$, çünkü $71 \equiv 7 \pmod 8$. Üçüncüsü için $\left(\frac{-1}{31}\right) = -1$, $\left(\frac{3}{31}\right) = -\left(\frac{31}{3}\right) = -1$ ve $\left(\frac{7}{31}\right) = -\left(\frac{3}{7}\right) = \left(\frac{7}{3}\right) = 1$. Böylece $\left(\frac{-21}{31}\right) = 1$ ve gerçekten $14^2 = 196 \equiv -21 \pmod{31}$.
:::

::: solution exr:rcp-minus-three
$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{3}{p}\right) = (-1)^{(p-1)/2} \cdot (-1)^{(p-1)/2} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right)$. Demek ki $-3$ ancak ve ancak $p \equiv 1 \pmod 3$ ise bir karedir. 50'nin altında bu asallar 7, 13, 19, 31, 37 ve 43'tür.
:::

::: solution exr:rcp-gauss-five
$\zeta^4 = \bar\zeta$ ve $\zeta^3 = \overline{\zeta^2}$ olduğundan $\zeta + \zeta^4 = 2\cos 72^\circ$ ve $\zeta^2 + \zeta^3 = 2\cos 144^\circ$ elde ederiz. Şimdi $\cos 144^\circ = -\cos 36^\circ = -(\sqrt 5 + 1)/4$. Böylece $g = (\sqrt 5 - 1)/2 + (\sqrt 5 + 1)/2 = \sqrt 5$.
:::

::: solution exr:rcp-eisenstein-compute
$(5/11)$ için $k = 1, \dots, 5$ olmak üzere $\lfloor 5k/11 \rfloor$ değerleri $0, 0, 1, 1, 2$'dir. Böylece $T = 4$ ve sembol 1'dir; gerçekten $4^2 = 16 \equiv 5$. $(3/13)$ için $k = 1, \dots, 6$ olmak üzere $\lfloor 3k/13 \rfloor$ değerleri $0, 0, 0, 0, 1, 1$'dir. Böylece $T = 2$ ve sembol 1'dir; gerçekten $4^2 = 16 \equiv 3$.
:::

::: solution exr:rcp-seven
Karşılıklılık yasasına göre $\left(\frac{7}{p}\right) = (-1)^{(p-1)/2} \left(\frac{p}{7}\right)$ ve 7 modülünde kareler 1, 2, 4'tür. $p \equiv 1 \pmod 4$ ise $p \equiv 1, 2, 4 \pmod 7$ gerekir, bu da $p \equiv 1, 9, 25 \pmod{28}$ verir. $p \equiv 3 \pmod 4$ ise $p \equiv 3, 5, 6 \pmod 7$ gerekir, bu da $p \equiv 3, 19, 27 \pmod{28}$ verir. Altı sınıf, 28 modülünde $\pm 1$, $\pm 3$, $\pm 9$'dur.
:::

::: solution exr:rcp-ten
$\left(\frac{10}{p}\right) = \left(\frac{2}{p}\right) \left(\frac{5}{p}\right)$; burada $p \equiv \pm 1 \pmod 8$ için $\left(\frac{2}{p}\right) = 1$ ve $p \equiv \pm 1 \pmod 5$ için $\left(\frac{5}{p}\right) = 1$'dir. İki çarpan da 1 ise çarpım 1'dir, bu da $p \equiv 1, 9, 31, 39 \pmod{40}$ verir; ya da ikisi de $-1$ ise çarpım yine 1'dir, bu da $p \equiv 3, 13, 27, 37 \pmod{40}$ verir. Demek ki 10, $p \equiv \pm 1, \pm 3, \pm 9, \pm 13 \pmod{40}$ için bir karedir.
:::

::: solution exr:rcp-jacobi-compute
$2024 = 8 \cdot 253$ ve $10\,007 \equiv 7 \pmod 8$ olduğundan üç yarıya bölme adımı $t = 1$'i korur. Çiftler şöyledir: $(253, 10\,007)$; sonra $253 \equiv 1 \pmod 4$ olduğu için çevirme adımından sonra $(140, 253)$; sonra iki yarıya bölme adımından sonra $(35, 253)$; sonra çevirme adımından sonra $(8, 35)$. $35 \equiv 3 \pmod 8$ olduğundan üç yarıya bölme adımı $t = -1$ ve $(1, 35)$ ikilisini verir. Cevap $-1$'dir. 10 007 asal olduğundan bu bir Legendre sembolüdür ve 2024, 10 007 modülünde bir kare değildir.
:::

::: solution exr:rcp-jacobi-21
$\left(\frac{a}{21}\right) = \left(\frac{a}{3}\right) \left(\frac{a}{7}\right)$ değeri $a = 1, 4, 5, 16, 17, 20$ için 1'dir. On iki tersinir elemanın kareleri 1, 4 ve 16'dır. 5, 17 ve 20 tersinir elemanları yalnızca ilk listededir: bunlar için iki çarpan da $-1$'dir.
:::

::: solution exr:rcp-8k3
$P = p_1 \cdots p_r$ tek sayı olduğundan $P^2 \equiv 1$ ve $N \equiv 3 \pmod 8$. $q \mid N$ olan bir $q$ asalı tek sayıdır ve $P^2 \equiv -2 \pmod q$ sağlar, bu yüzden $\left(\frac{-2}{q}\right) = \left(\frac{-1}{q}\right) \left(\frac{2}{q}\right) = 1$. İki çarpan ancak ve ancak $q \equiv 1, 3 \pmod 8$ ise eşittir. Her asal çarpan $\equiv 1 \pmod 8$ olsaydı $N \equiv 1$ olurdu. Demek ki $N$'yi $q \equiv 3 \pmod 8$ olan bir $q$ böler ve $q$ hiçbir $p_i$ değildir, çünkü öyle olsaydı $q \mid 2$ olurdu. $p_1 = 3$ ile başlayın ve tekrarlayın.
:::

::: solution exr:rcp-5k4
$N$ tek sayıdır ve $N \equiv -1 \pmod 5$. $q \mid N$ olan bir $q$ asalı tek sayıdır, $q \neq 5$ ve $q > n$'dir; çünkü $q \leq n$ olsaydı $q \mid n!$ ve $q \mid 1$ olurdu. $5 (n!)^2 \equiv 1 \pmod q$ olduğundan $\left(\frac{5}{q}\right) = \left(\frac{5 (n!)^2}{q}\right) = 1$. Karşılıklılık yasasına göre $\left(\frac{q}{5}\right) = 1$, yani $q \equiv \pm 1 \pmod 5$. Her asal çarpan $\equiv 1$ olsaydı $N \equiv 1 \pmod 5$ olurdu. Demek ki bir asal çarpan $\equiv 4 \pmod 5$ olur ve bu çarpan $n$'den büyüktür. $n$ keyfî olduğundan böyle sonsuz çoklukta asal vardır.
:::

::: solution exr:rcp-test-pairs
1000'in altında tek sayı olan 167 asal ve $\binom{167}{2} = 13\,861$ çift vardır. Asallardan 87'si $\equiv 3 \pmod 4$'tür, bu da zıt sembollü $\binom{87}{2} = 3741$ çift verir. Bir program asalları kalburla listeler, her sembolü art arda kare alarak $a^{(p-1)/2} \bmod p$ olarak hesaplar ve $\left(\frac{p}{q}\right) \left(\frac{q}{p}\right)$ değerini $(-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$ ile karşılaştırır. `jacobi_test.go` içindeki `TestReciprocity` aynı işi Bölüm 3'teki `Legendre` fonksiyonuyla yapar.
:::

::: solution exr:rcp-gauss-square-direct
1. $g_b g_{-b} = \left(\frac{b}{p}\right) \left(\frac{-b}{p}\right) g^2 = \left(\frac{-1}{p}\right) g^2$, çünkü $\left(\frac{b}{p}\right)^2 = 1$.
2. $\sum_b g_b g_{-b} = \sum_{a, c} \left(\frac{ac}{p}\right) \sum_{b=1}^{p-1} \zeta^{b(a-c)}$. İç toplam $a = c$ ise $p - 1$, aksi hâlde $-1$'dir, çünkü $p$. dereceden birim köklerin toplamı 0'dır.
3. $a = c$ olan terimler $(p - 1)(p - 1)$ verir. $a \neq c$ olan terimler $-\sum_{a \neq c} \left(\frac{ac}{p}\right) = -\bigl(\sum_a \left(\frac{a}{p}\right)\bigr)^2 + (p - 1) = p - 1$ verir. Toplam $p(p - 1)$'dir. Madde 1 ile birlikte $(p - 1) \left(\frac{-1}{p}\right) g^2 = p(p - 1)$, yani $g^2 = \left(\frac{-1}{p}\right) p$.
:::

::: solution exr:rcp-squares-count
1. Kaydırmalar $q$ mertebeli bir devirli grup oluşturur, bu yüzden çözümlerin her yörüngesinin 1 ya da $q$ elemanı vardır. Tek elemanlı yörüngeler, $q x^2 \equiv 1 \pmod p$ olan sabit $(x, \dots, x)$ çözümleridir. Bunlardan $1 + \left(\frac{q^{-1}}{p}\right) = 1 + \left(\frac{q}{p}\right)$ tane vardır. Böylece $N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$.
2. Fermat'nın küçük teoremine göre $p^{q-1} \equiv 1$ ve Euler ölçütüne göre $p^{(q-1)/2} \equiv \left(\frac{p}{q}\right) \pmod q$. Ayrıca $\left(\frac{(-1)^{(q-1)/2}}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$. Böylece $1 + \left(\frac{q}{p}\right) \equiv 1 + \left(\frac{p}{q}\right) (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \pmod q$. İki taraf da 0 ya da 2'dir ve $q \geq 3$ olduğundan eşittirler. Yasa budur.
:::

::: solution exr:rcp-fermat-divisors
$2^{2^m} \equiv -1 \pmod q$ olduğundan 2'nin $q$ modülünde mertebesi $2^{m+1}$'dir, yani $2^{m+1} \mid q - 1$. $m \geq 2$ olduğu için $q \equiv 1 \pmod 8$, bu yüzden 2 bir karedir ve $2^{(q-1)/2} \equiv 1$. O zaman $2^{m+1}$ mertebesi $(q - 1)/2$'yi böler, bu da iddiayı verir. $F_5$ için çarpanlar $\equiv 1 \pmod{128}$'dir ve $641 = 5 \cdot 128 + 1$'dir. 700'ün altında adaylar 129, 257, 385, 513 ve 641'dir ve bunlardan yalnızca 257 ile 641 asaldır. Yani Euler'in iki deneme bölmesine ihtiyacı vardı.
:::

::: solution exr:rcp-composite-test
$n = p^k m$ yazın; burada $k$ tek sayıdır ve $p \nmid m$. $p$ modülünde karesel kalan olmayan bir $b$ seçin ve Çin kalan teoremiyle $a \equiv b \pmod p$ ve $a \equiv 1 \pmod m$ olan bir $a$ bulun. O zaman $a$, $n$ modülünde tersinir bir elemandır ve $\left(\frac{a}{n}\right) = \left(\frac{b}{p}\right)^k \left(\frac{1}{m}\right) = (-1)^k = -1$.
:::

::: solution exr:rcp-eisenstein-even
1. $r_u$ çift sayıysa $(-1)^{r_u} r_u = r_u$ çift sayıdır ve 2 ile $p - 1$ arasındadır. $r_u$ tek sayıysa $-r_u \equiv p - r_u$ olur; $p - r_u$ çift sayıdır ve 2 ile $p - 1$ arasındadır. İki sayı eşitse $au \equiv \pm av$ ve $p \mid u \mp v$ olur. Ama $u - v$ büyüklükçe $p$'den küçüktür ve $u + v$ çifttir, yani $u + v \neq p$. Dolayısıyla $u = v$ ve $(p - 1)/2$ sayı, çift sayıları doldurur.
2. $r_u$'ların çarpımı $\equiv \prod au = a^{(p-1)/2} \prod u$ olur ve madde 1 gereğince $(-1)^{r_u} r_u$'ların çarpımı $\equiv \prod u$'dur. Böylece $a^{(p-1)/2} (-1)^{\sum r_u} \equiv 1$ olur ve Euler ölçütü ilk formülü verir. $au$ çift sayı, $p$ tek sayı olduğundan $r_u \equiv \lfloor au/p \rfloor \pmod 2$, bu da ikinci formülü verir.
3. $u = 2, 4, 6$ için $\lfloor 2u/7 \rfloor$ değerleri $0, 1, 1$'dir ve toplamları 2'dir. Böylece $\left(\frac{2}{7}\right) = 1$ ve gerçekten $3^2 \equiv 2 \pmod 7$.
:::

::: solution exr:rcp-rousseau
1. İlk koordinatlar, Wilson teoremiyle $((p - 1)!)^{(q-1)/2} \equiv (-1)^{(q-1)/2}$ verir. $q$ modülünde Wilson teoremi ayrıca $\bigl(\frac{q-1}{2}\bigr)!^2 \equiv (-1)^{(q+1)/2}$ verir, bu yüzden ikinci koordinatlar $\bigl(\frac{q-1}{2}\bigr)!^{p-1} \equiv (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}$ verir.
2. $p$ modülünde, $p$ ile aralarında asal olan $1 \leq x \leq (pq - 1)/2$ sayıları, $1, \dots, p - 1$ dizisinin $(q - 1)/2$ tam turu ve ardından $1, \dots, (p - 1)/2$ dizisidir. Çarpımları $\equiv (-1)^{(q-1)/2} \bigl(\frac{p-1}{2}\bigr)!$ olur. $q$'nun $q, 2q, \dots, \frac{p-1}{2} q$ katları çıkarılmalıdır; bunların çarpımı $q^{(p-1)/2} \bigl(\frac{p-1}{2}\bigr)! \equiv \left(\frac{q}{p}\right) \bigl(\frac{p-1}{2}\bigr)!$'dir. Bölmek, $p$ modülünde iddiayı verir; $q$ modülünde iddia, $p$ ile $q$'nun yerleri değiştirilerek aynı biçimde elde edilir.
3. $S$'nin her elemanı, $T$'nin bir elemanının $\pm$ katıdır, bu yüzden çarpımlar iki koordinatta da aynı olan bir $\varepsilon = \pm 1$ işaretiyle farklılaşır. $p$ modülünde bu $\left(\frac{q}{p}\right) = \varepsilon$ verir. $q$ modülünde $\left(\frac{p}{q}\right) = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2} - \frac{p-1}{2}} = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$ verir. İkisini çarpın.
:::

::: solution exr:rcp-lemmermeyer
İlk ispat (1801) asallar üzerinde bir tümevarımdır. İkincisi (1801) ikili kuadratik formların cinslerini kullanır. Üçüncü (1808) ve beşinci (1818) ispatlar Gauss lemmasıyla sayar. Dördüncü (1811) ve altıncı (1818) ispatlar Gauss toplamlarını kullanır. Yedincisi ve sekizincisi onun kâğıtları arasında bulunmuş ve ölümünden sonra basılmıştır; $p$ modülünde polinomlarla, yani sonlu cisimlere yakın bir yolla çalışırlar. @sec:rcp-lattice üçüncü ispatı Eisenstein'ın biçimiyle izler, @sec:rcp-gauss-proof ise altıncıyı izler.
:::
