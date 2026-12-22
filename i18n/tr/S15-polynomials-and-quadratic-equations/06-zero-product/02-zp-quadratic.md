---
title: İkinci dereceden denklemler
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/02-zp-quadratic.md
source_hash: "f661c04b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün girişinde $x(x + 2) = 24$ denklemi üç adımda çözüldü: bütün terimler sol tarafa taşındı, sol taraf çarpanlarına ayrıldı ve sıfır çarpım özelliği kullanıldı. Bu kısım, bu yöntemin nesnelerine ad verir ve yöntemin her çözümü bulduğunu ispatlar.

## İkinci dereceden denklemler ve kökleri

$x^2 + 2x - 24 = 0$ denklemi, bu cildin geri kalanında inceleyeceğimiz denklem türünün bir örneğidir.

::: definition def:zp-quadratic-equation (İkinci dereceden denklem)
$x$ bilinmeyenli bir **ikinci dereceden denklem**, şu biçimde yazabildiğimiz denklemdir:
$$ ax^2 + bx + c = 0, $$ {#eq:zp-standard}
burada $a$, $b$ ve $c$ sayılardır ve $a \ne 0$. $a$, $b$ ve $c$ sayıları denklemin katsayılarıdır, @eq:zp-standard ise denklemin standart biçimidir.
:::

@eq:zp-standard denkleminin sol tarafı, Bölüm 3'teki gibi, ikinci dereceden bir polinomdur. $a \ne 0$ koşulu önemlidir. $a = 0$ ise denklem $bx + c = 0$ olur, bu birinci dereceden bir denklemdir ve S11 onu çözmüştür.

::: definition def:zp-root (Kök)
$p(r) = 0$ ise $r$ sayısı $p$ polinomunun bir **kök**üdür. $p$ polinomunun kökleri $p(x) = 0$ denkleminin çözümleridir ve onlara bu denklemin **kök**leri de deriz.
:::

Yani $p(x) = 0$ biçimindeki bir denklem için “kök” ile “çözüm” aynı anlama gelir. Örneğin 4 ve $-6$, $x^2 + 2x - 24$ polinomunun kökleridir, çünkü $16 + 8 - 24 = 0$ ve $36 - 12 - 24 = 0$. 1 bir kök değildir, çünkü $1 + 2 - 24 = -21$. Sözcük, bilinmeyenin karesinin “kökü” sayıldığı eski cebir kitaplarından gelir (Notlara bakın).

::: example ex:zp-which
Bu denklemlerden hangileri ikinci derecedendir? İkinci dereceden olanların her biri için standart biçimi ve katsayıları yazın.

(a) $3x^2 - 5x + 2 = 0$. Bu zaten standart biçimdedir ve $a = 3$, $b = -5$, $c = 2$.

(b) $x^2 = 7x$. İki taraftan $7x$ çıkarın: $x^2 - 7x = 0$. Denklem ikinci derecedendir ve $a = 1$, $b = -7$, $c = 0$.

(c) $(x - 1)(x + 3) = 5$. Açın ve 5 çıkarın: $x^2 + 2x - 8 = 0$. Denklem ikinci derecedendir ve $a = 1$, $b = 2$, $c = -8$.

(d) $(x + 1)^2 = x^2 + 4$. Açın: $x^2 + 2x + 1 = x^2 + 4$. İki taraftan $x^2$ çıkarınca kare yok olur ve $2x - 3 = 0$ elde ederiz. Başta içinde $x^2$ olsa da bu denklem birinci derecedendir, ikinci dereceden değildir. Tek çözümü $x = \frac{3}{2}$'dir.

(e) $x^3 - x = 0$ ikinci dereceden değildir: bilinmeyenin küpünü içerir. Kısım 5 onu çözer.
:::

## Çarpanlara ayırarak çözmek

Girişteki örnek bir yöntem gösteriyor. Onu bir adım listesi olarak yazalım.

1. Bütün terimleri bir tarafa taşıyın, öbür taraf 0 olsun. Denklemi standart biçimde yazın.
2. Sol tarafı birinci dereceden çarpanlara ayırın.
3. Sıfır çarpım özelliğini kullanın: çarpanlardan biri 0'dır.
4. Birinci dereceden denklemlerin her birini çözün.
5. Her kökü ilk denklemde kontrol edin.

5\. adım mantık açısından gerekli değildir, çünkü her adım denk bir denklem verir. Ama hesap hatalarını bulur ve çok az zaman alır.

::: example ex:zp-factor-1
$x^2 - x - 6 = 0$ denklemini çözün.

Çarpımı $-6$, toplamı $-1$ olan iki sayı gerekir: bunlar $-3$ ve 2'dir. Öyleyse
$$ x^2 - x - 6 = (x - 3)(x + 2) = 0, $$
ve $x = 3$ ya da $x = -2$. Kontrol: $9 - 3 - 6 = 0$ ve $4 + 2 - 6 = 0$.
:::

Köklerin bir resmi vardır. $y = x^2 - x - 6$ fonksiyonunun grafiği, $y = x^2 - x - 6$ olan $(x, y)$ noktalarının kümesidir. Kök, $y = 0$ olan bir $x$ sayısıdır, yani grafiğin $x$ ekseniyle kesiştiği bir noktadır (@fig:zp-roots-graph). Bölüm 9 bu tür grafikleri, yani parabolleri inceler.

::: figure fig:zp-roots-graph {fig=s15-zp-roots-graph width=0.5}
$y = x^2 - x - 6$ grafiği $x$ ekseniyle iki kökte kesişir: $-2$ ve 3. $y$ ekseniyle sabit terimde, yani $-6$'da kesişir.
:::

::: example ex:zp-factor-2
$2x^2 + 5x = 3$ denklemini çözün.

1\. adım: $2x^2 + 5x - 3 = 0$. 2. adım: Bölüm 5'teki yönteme göre çarpımı $2 \cdot (-3) = -6$, toplamı 5 olan iki sayı ararız. Bunlar 6 ve $-1$'dir, öyleyse
$$ 2x^2 + 5x - 3 = 2x^2 + 6x - x - 3 = 2x(x + 3) - (x + 3) = (2x - 1)(x + 3). $$
3\. ve 4. adımlar: $2x - 1 = 0$ ya da $x + 3 = 0$, yani $x = \frac{1}{2}$ ya da $x = -3$.

5\. adım: $2 \cdot \frac{1}{4} + \frac{5}{2} = \frac{1}{2} + \frac{5}{2} = 3$ ve $2 \cdot 9 - 15 = 3$.
:::

::: example ex:zp-factor-3
$x^2 = 16$ ve $9x^2 - 4 = 0$ denklemlerini çözün.

İki sol taraf da iki kare farkıdır (Bölüm 4). Birincisi, $x^2 - 16 = (x - 4)(x + 4) = 0$, yani $x = 4$ ya da $x = -4$. İkincisi, $9x^2 - 4 = (3x - 2)(3x + 2) = 0$, yani $x = \frac{2}{3}$ ya da $x = -\frac{2}{3}$.
:::

::: example ex:zp-factor-4
$x^2 - 10x + 25 = 0$ denklemini çözün.

Sol taraf tam karedir: $(x - 5)^2 = 0$. İki çarpan da $x = 5$ verir, bu yüzden tek kök 5'tir. $x - 5$ çarpanı iki kez göründüğü için 5'in çift katlı kök olduğunu söyleriz. Bölüm 8 çift katlı köklere geri döner.
:::

::: example ex:zp-factor-5
$6x^2 = 15x$ denklemini çözün.

Terimleri bir tarafa taşıyın: $6x^2 - 15x = 0$. Ortak çarpan $3x$'tir, yani $3x(2x - 5) = 0$. 3 çarpanı hiçbir zaman 0 olmaz. Öyleyse $x = 0$ ya da $x = \frac{5}{2}$.
:::

## İkiden fazla kök yoktur

Bazı ikinci dereceden denklemlerin @ex:zp-factor-1 örneğindeki gibi iki kökü vardır. Bazılarının @ex:zp-factor-4 örneğindeki gibi bir kökü vardır. Bazılarının hiç kökü yoktur: her gerçek sayı $x$ için $x^2 \ge 0$ olduğundan $x^2 + 1 \ge 1$ olur ve $x^2 + 1 = 0$ denkleminin gerçek kökü yoktur. İkinci dereceden bir denklemin üç kökü olabilir mi? Sıradaki önerme olamayacağını söyler.

::: proposition prop:zp-at-most-two (En fazla iki kök)
$a \ne 0$ olmak üzere $ax^2 + bx + c = 0$ ikinci dereceden denkleminin en fazla iki farklı kökü vardır.
:::

::: proof
Denklemin $r$ ve $s$ gibi iki farklı kökü olduğunu varsayalım. Her $t$ kökünün $r$'ye ya da $s$'ye eşit olduğunu gösteririz.

$r$ ve $s$ kök olduğundan,
$$ ar^2 + br + c = 0 \qquad \text{ve} \qquad as^2 + bs + c = 0. $$
Birinci denklemden ikinciyi çıkarın. $c$ terimleri birbirini götürür:
$$ a(r^2 - s^2) + b(r - s) = 0. $$
İki kare farkına göre $r^2 - s^2 = (r - s)(r + s)$ olduğundan ortak çarpan $r - s$'yi dışarı alabiliriz:
$$ (r - s)\bigl(a(r + s) + b\bigr) = 0. $$
$r \ne s$ olduğundan birinci çarpan 0 değildir. @thm:zp-zero-product gereği ikinci çarpan 0'dır: $a(r + s) + b = 0$. $a \ne 0$ olduğundan $a$'ya bölebiliriz:
$$ r + s = -\frac{b}{a}. $$ {#eq:zp-sum-of-roots}
Şimdi $t$ bir kök olsun ve $t \ne r$ kabul edelim. $r$ ve $t$ gibi iki farklı kökle aynı hesap $r + t = -\frac{b}{a}$ verir. Öyleyse $r + t = r + s$ ve $t = s$. Demek ki her kök $r$ ya da $s$'dir ve denklemin üçüncü bir kökü yoktur.
:::

İspat, vaat ettiğinden fazlasını verir. @eq:zp-sum-of-roots denklemi, iki farklı kökün toplamının her zaman $-\frac{b}{a}$ olduğunu söyler. $x^2 - x - 6 = 0$ için 3 ve $-2$ köklerinin toplamı $1 = -\frac{-1}{1}$'dir. Bölüm 11 bu toplam ve köklerin çarpımı hakkındadır.

Yani ikinci dereceden bir denklemin iki farklı kökünü bulduğumuzda hepsini bulmuşuzdur. Bölümün girişinde yalnızca bir dikdörtgenin olmasının nedeni budur.

::: pitfall pit:zp-half-answer (Cevabın yarısı)
$x^2 = 16$ denkleminden birçok öğrenci yalnızca $x = 4$ yazar. Ama $(-4)^2 = 16$ da doğrudur. @ex:zp-factor-3 örneğindeki gibi çarpanlarına ayırın, iki kökü de bulursunuz. Bölüm 2, $c > 0$ için $x^2 = c$ denkleminin iki kökünü $\pm\sqrt{c}$ diye yazmıştı.
:::

::: pitfall pit:zp-standard-first (Standart biçimi çarpanlarına ayırın)
$x^2 + 2x = 24$ denkleminde sol taraf $x(x + 2)$ diye çarpanlarına ayrılır ama bu işe yaramaz: sağ taraf 0 değil, 24'tür. Çarpanlarına ayırmadan önce her zaman “polinom $= 0$” biçimine ulaşın. Kısım 3, aksi hâlde neyin yanlış gittiğini gösterir.
:::

::: check chk:zp-quadratic
1. $x(2x - 1) = 3$ denklemini standart biçimde yazın ve $a$, $b$, $c$ değerlerini verin.
2. $(x - 2)^2 = x^2 + 1$ ikinci dereceden bir denklem midir? Çözün.
3. $x^2 + 3x - 10 = 0$ ve $3x^2 = 12$ denklemlerini çözün.
4. $-1$, $x^2 + 4x + 3$ polinomunun bir kökü müdür? 1 bir kök müdür?
:::
