---
title: Bir yöntem seçmek
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/04-qf-choosing.md
source_hash: "e4375b8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kök formülü her ikinci dereceden denklemi çözer. Ama her zaman en hızlı yol değildir. $x^2 - 9 = 0$ için formül biraz işlemden sonra $x = \frac{0 \pm \sqrt{36}}{2} = \pm 3$ verir. $x^2 = 9$ denklemi aynı cevabı tek satırda verir. İşini bilen biri önce denkleme bakar, sonra yöntemini seçer.

## Hesaplamadan önce bakın

Sorulacak sorular sırayla şunlardır (@fig:qf-methods).

1. $b = 0$ mı? O zaman denklem $ax^2 + c = 0$, yani $x^2 = -\frac{c}{a}$ olur. Bölüm 2'deki gibi karekök alın.
2. $c = 0$ mı? O zaman denklem $ax^2 + bx = 0$, yani $x(ax + b) = 0$ olur. Kökler $0$ ve $-\frac{b}{a}$'dır.
3. Sol taraf hemen çarpanlarına ayrılıyor mu? O zaman Bölüm 6'daki sıfır çarpım özelliğini kullanın.
4. $b$ çift mi? O zaman Kısım 3'teki indirgenmiş formülü kullanın.
5. Diğer bütün durumlarda kök formülünü kullanın.

Başlamadan önce $a$, $b$ ve $c$'nin ortak bir çarpanına bölün, $a$ negatifse $-1$ ile çarpın. Küçük sayılarla daha az hata yapılır.

::: figure fig:qf-methods {fig=s15-qf-methods width=0.9}
$ax^2 + bx + c = 0$ denklemini çözmek için bir plan. Her soru ya hızlı bir yönteme ya da sonraki soruya götürür. Sondaki formül her durumda işe yarar.
:::

::: example ex:qf-choose
Her denklemi hızlı bir yöntemle çözün.

(a) $3x^2 - 27 = 0$. Burada $b = 0$. O hâlde $x^2 = 9$ ve $x = 3$ ya da $x = -3$.

(b) $5x^2 + 7x = 0$. Burada $c = 0$. O hâlde $x(5x + 7) = 0$ ve $x = 0$ ya da $x = -\frac{7}{5}$.

(c) $x^2 - x - 12 = 0$. $-4$ ve $3$ sayılarının çarpımı $-12$, toplamı $-1$'dir. O hâlde $(x - 4)(x + 3) = 0$ ve $x = 4$ ya da $x = -3$.

(d) $x^2 + 10x + 7 = 0$. Burada $b = 10$ çifttir ve $b' = 5$'tir. O hâlde $D' = 25 - 7 = 18$ ve $x = -5 \pm \sqrt{18} = -5 \pm 3\sqrt{2}$.

(e) $-4x^2 + 10x - 2 = 0$. $-2$'ye bölün: $2x^2 - 5x + 1 = 0$. Şimdi $D = 25 - 8 = 17$ ve $x = \frac{5 \pm \sqrt{17}}{4}$.
:::

\(c) için formül de işe yarardı: $D = 1 + 48 = 49$ ve $x = \frac{1 \pm 7}{2}$. İki yöntem de aynı sonucu verir, vermesi de gerekir. Çarpanlara ayırma daha hızlıydı, çünkü $-4$, $3$ ikilisini hemen gördük.

::: pitfall pit:qf-search-long
Bir çarpanlara ayırma aramak uzun sürebilir. Kısa bir denemeden sonra hiçbir çarpan çifti çıkmazsa durun ve formülü kullanın. Bu kısmın devamı, diskriminantın aramanın başarılı olup olmayacağını önceden söylediğini gösterir.
:::

## Kökler ne zaman kesirdir?

\(c) içindeki kökler tam sayıdır, (d) ve (e) içindeki kökler ise karekök içerir. Bunu ne belirler? Katsayıları tam sayı olan denklemlerde cevap yine diskriminanttır.

$q \ne 0$ olmak üzere iki tam sayının $\frac{p}{q}$ kesri olan sayıya *rasyonel* denir. *Tam kare*, bir tam sayının karesidir: $0, 1, 4, 9, 16, \dots$. Önce karekökler hakkında bir bilgiye ihtiyacımız var. Bu bilgi Bölüm 2'deki @exr:surd-whole-or-surd alıştırmasıdır ve burada kısa bir ispatını veriyoruz.

::: lemma lem:qf-sqrt-rational
$n \ge 0$ bir tam sayı olsun. $\sqrt{n}$ rasyonelse $\sqrt{n}$ bir tam sayıdır ve $n$ bir tam karedir.
:::

::: proof
$\sqrt{n}$ rasyonel ama tam sayı değil olsun. $p$ ve $q > 0$ tam sayılar olmak üzere $\sqrt{n} = \frac{p}{q}$ yazmanın bütün yolları arasından paydası en küçük olan $q$'yu seçin. O zaman $p^2 = nq^2$ olur, yani $p\sqrt{n} = \frac{p^2}{q} = nq$.

$k < \sqrt{n} < k + 1$ olan tam sayı $k$ olsun. $\sqrt{n}$ tam sayı olmadığı için böyle bir $k$ vardır. $q' = p - kq$ alın. Bu bir tam sayıdır ve $q' = q\left(\sqrt{n} - k\right)$ olduğundan $0 < q' < q$ olur.

Şimdi $q'\sqrt{n} = p\sqrt{n} - kq\sqrt{n} = nq - kp$ olur. Bu bir tam sayıdır; ona $p'$ deyin. O hâlde $\sqrt{n} = \frac{p'}{q'}$ ve pozitif payda $q' < q$ olur. Bu, $q$'nun seçimiyle çelişir. Demek ki $\sqrt{n}$ bir $m$ tam sayısıdır ve $n = m^2$ bir tam karedir.
:::

Örneğin 2, 17 ve 18 tam kare olmadığı için $\sqrt{2}$, $\sqrt{17}$ ve $\sqrt{18}$ rasyonel değildir. Bölüm 2, bunu $\sqrt{2}$ için başka bir yolla ispatlamıştı (@thm:surd-root2).

::: proposition prop:qf-rational-roots (Rasyonel kökler)
$a$, $b$ ve $c$ tam sayılar, $a \ne 0$ ve $D = b^2 - 4ac \ge 0$ olsun. O zaman $ax^2 + bx + c = 0$ denkleminin kökleri ancak ve ancak $D$ tam kare olduğunda rasyoneldir.
:::

::: proof
$m \ge 0$ bir tam sayı olmak üzere $D = m^2$ ise $\sqrt{D} = m$ olur ve $\frac{-b \pm m}{2a}$ kökleri tam sayıların kesirleridir. Yani rasyoneldir.

Tersine, $r = \frac{-b + \sqrt{D}}{2a}$ rasyonel olsun. O zaman $\sqrt{D} = 2ar + b$, rasyonel sayıların çarpımı ve toplamı olarak rasyoneldir. @lem:qf-sqrt-rational uyarınca $D$ bir tam karedir. Aynı akıl yürütme diğer kök için de geçerlidir, burada $\sqrt{D} = -(2ar + b)$ olur.
:::

::: example ex:qf-rational
(a) $6x^2 - x - 2 = 0$. $D = 1 + 48 = 49 = 7^2$. Kökler rasyoneldir: $x = \frac{1 \pm 7}{12}$, yani $x = \frac{2}{3}$ ya da $x = -\frac{1}{2}$.

(b) $2x^2 + 3x - 1 = 0$. $D = 9 + 8 = 17$, tam kare değildir. $\frac{-3 \pm \sqrt{17}}{4}$ kökleri rasyonel değildir.

(c) $x^2 - 6x + 9 = 0$. $D = 0 = 0^2$. Çift katlı kök olan 3 rasyoneldir.
:::

## Çarpanlara ayırma testi

Bölüm 5, $m + n = b$ ve $mn = ac$ olan iki tam sayı $m$ ve $n$ arıyordu. Bu sayılar varsa üç terimli ayrılır ve çarpanlara ayrılır. Diskriminant, aramanın başarılı olup olmayacağını önceden söyler.

::: proposition prop:qf-split-test (Diskriminant ve ayırma)
$a$, $b$ ve $c$ tam sayılar, $a \ne 0$ olsun. $m + n = b$ ve $mn = ac$ olan $m$ ve $n$ tam sayıları ancak ve ancak $D = b^2 - 4ac$ tam kare olduğunda vardır.
:::

::: proof
$m + n = b$ ve $mn = ac$ olsun. O zaman
$$ D = b^2 - 4ac = (m + n)^2 - 4mn = m^2 - 2mn + n^2 = (m - n)^2. $$
Demek ki $D$ bir tam karedir.

Tersine, $d \ge 0$ bir tam sayı olmak üzere $D = d^2$ olsun. $b^2$ ve $d^2 = b^2 - 4ac$ sayıları 4'ün bir katı kadar farklıdır, bu yüzden ikisi de çifttir ya da ikisi de tektir. Çift sayının karesi çifttir, tek sayının karesi tektir. Dolayısıyla $b$ ile $d$ sayılarının ya ikisi de çifttir ya da ikisi de tektir ve $b + d$ ile $b - d$ çifttir. Bu yüzden
$$ m = \frac{b + d}{2} \quad\text{ve}\quad n = \frac{b - d}{2} $$
tam sayılardır. Toplamları $b$, çarpımları $\frac{b^2 - d^2}{4} = \frac{4ac}{4} = ac$'dir.
:::

@prop:fac-split-converse uyarınca tam sayılarla yazılmış her $(px + q)(rx + s)$ çarpanlara ayırması böyle bir ikili verir. O hâlde $D$ tam kare değilse üç terimli tam sayılarla çarpanlarına ayrılmaz. $2x^2 + 3x - 1$ için $D = 17$'dir ve Bölüm 5'teki aramanın başarısız olması gerekirdi. $D$ tam kare olduğunda ispat ikiliyi de verir: $m$ ve $n$, $\frac{b \pm \sqrt{D}}{2}$'dir.

::: example ex:qf-split-test
$12x^2 + 7x - 12$ ifadesini çarpanlarına ayırın.

$D = 49 + 576 = 625 = 25^2$. Demek ki ikili vardır: $m = \frac{7 + 25}{2} = 16$ ve $n = \frac{7 - 25}{2} = -9$. Kontrol edin: $16 + (-9) = 7$ ve $16 \cdot (-9) = -144 = 12 \cdot (-12)$. Ayırın ve gruplandırın:
$$ 12x^2 + 16x - 9x - 12 = 4x(3x + 4) - 3(3x + 4) = (3x + 4)(4x - 3). $$
:::

Çarpımı $-144$ olan ikililerin listesinde, ilk sayısı pozitif olan 15 ikili vardır. Diskriminant doğru olanı hemen buldu.

::: pitfall pit:qf-perfect-square-integer
Test, tam sayı katsayılar içindir. $x^2 - \frac{1}{4} = 0$ denkleminde $D = 1$'dir ve rasyonel kökleri $\pm\frac{1}{2}$'dir. Ama $x^2 - 2\sqrt{2}\,x + 1 = 0$ denkleminde $D = 8 - 4 = 4 = 2^2$'dir ve $\sqrt{2} \pm 1$ kökleri rasyonel değildir. Testi kullanmadan önce katsayıları tam sayı yapın.
:::

::: check chk:qf-choosing
1. Bir yöntem seçin ve çözün: (a) $7x^2 - 28 = 0$ (b) $x^2 - 7x + 10 = 0$ (c) $x^2 - 4x - 1 = 0$ (d) $3x^2 + x - 1 = 0$.
2. Çözmeden, hangi denklemlerin rasyonel kökleri olduğunu söyleyin: (a) $x^2 + x - 6 = 0$ (b) $2x^2 + 5x + 1 = 0$ (c) $4x^2 - 4x - 3 = 0$.
3. Diskriminantı kullanarak $10x^2 - 11x - 6$ için ayırma ikilisini bulun ve ifadeyi çarpanlarına ayırın.
:::
