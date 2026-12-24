---
title: "Burgular"
source: content/T4-elliptic-curves/11-congruent-numbers/04-cnum-twists.md
source_hash: "447e1eec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E_n$ eğrilerinin hepsinde $j = 1728$ olur, bu yüzden $\mathbb{C}$ üzerinde hepsi aynı eğridir (@thm:glaw-j-classifies). $\mathbb{Q}$ üzerinde ise farklıdırlar ve aralarındaki fark, $n$'nin bir kareköküdür. Bu kısım bunu kesinleştirir, $E_n$ eğrisinin $\mathbb{F}_p$ üzerindeki noktalarını sayar ve sayıların rankın paritesi hakkında ne düşündürdüğünü ifade eder.

## Kuadratik burgular

::: definition def:cnum-twist (Kuadratik burgu)
$K$, $2 \neq 0$ olan bir cisim, $E : y^2 = x^3 + ax + b$, $K$ üzerinde bir eliptik eğri ve $d \in K^\times$ olsun. $E$ eğrisinin $d$ ile **kuadratik burgu**su (quadratic twist) şudur:
$$ E^{(d)} : y^2 = x^3 + d^2a\,x + d^3b . $$
:::

Diskriminantı, $E$ eğrisininkinin $d^6$ katıdır, bu yüzden $E^{(d)}$ bir eliptik eğridir. @eq:glaw-short-scaling ölçeklemelerinden üç olgu çıkar.

- $K(\sqrt d)$ üzerinde $x = dX$, $y = d\sqrt{d}\,Y$ dönüşümü $E^{(d)}$ eğrisini $E$ eğrisine çevirir. Bu yüzden $E^{(d)}$ ve $E$, $K(\sqrt d)$ üzerinde izomorftur ve $E^{(d)}$, Bölüm 2'deki anlamda bir burgudur.
- $k \in K^\times$ için $dk^2$ ile burgu, $(x, y) \mapsto (k^2x, k^3y)$ dönüşümüyle, $K$ üzerinde $d$ ile burguya izomorftur. $d$ bir kare ise $K$ üzerinde $E^{(d)} \cong E$ olur.
- $(x, y) \mapsto (dx, d^2y)$ dönüşümü, $dy^2 = x^3 + ax + b$ eğrisini $E^{(d)}$ üzerine gönderir, çünkü $(d^2y)^2 = d^3 \cdot dy^2$ olur.

$E_1 : y^2 = x^3 - x$ ve $d = n$ için burgu $y^2 = x^3 - n^2x$ eğrisidir. Demek ki $E_n = E_1^{(n)}$ olur: bütün $n$ değerleri aynı eğrinin burgularını verir. Üçüncü olgu gereğince $n$ ancak ve ancak $ny^2 = x^3 - x$ eğrisinin $y \neq 0$ olan bir rasyonel noktası varsa kongrüenttir. Araştırma literatürünün çoğu problemi bu biçimde ifade eder. Örneğin $E_5$ eğrisinin $(-4, 6)$ noktası, $5y^2 = x^3 - x$ eğrisinin $(-4/5, 6/25)$ noktasına karşılık gelir ve gerçekten $5 \cdot 36/625 = 36/125 = -64/125 + 4/5$ olur.

## Burguların noktalarını saymak

$p$, $p \nmid n$ koşulunu sağlayan ve tek sayı olan bir asal olsun. Frobenius izi (@def:ecff-trace) için $a_p(E) = p + 1 - \#E(\mathbb{F}_p)$ yazın.

::: proposition prop:cnum-twist-count ($E_n$ eğrisinin $\mathbb{F}_p$ üzerindeki noktaları)
$p$, $p \nmid n$ koşulunu sağlayan ve tek sayı olan bir asal olsun. O zaman
$$ \#E_n(\mathbb{F}_p) = p + 1 - \left( \frac{n}{p} \right) a_p(E_1) . $$ {#eq:cnum-twist-count}
Dolayısıyla $p \equiv 3 \pmod 4$ ise $\#E_n(\mathbb{F}_p) = p + 1$ olur. $p \equiv 1 \pmod 4$ ise, $A$ @thm:cmul-gaussian-count içindeki gibi olmak üzere, $\#E_n(\mathbb{F}_p) = p + 1 - 2A\left(\frac{n}{p}\right)$ olur.
:::

::: proof
@prop:ecff-legendre-count gereğince
$$ \#E_n(\mathbb{F}_p) = p + 1 + \sum_{x \in \mathbb{F}_p} \left( \frac{x^3 - n^2x}{p} \right) . $$
$p \nmid n$ olduğundan $u \mapsto nu$, $\mathbb{F}_p$ kümesinin kendisine birebir örten bir dönüşümüdür. $x = nu$ alın. O zaman $x^3 - n^2x = n^3(u^3 - u)$ olur ve @prop:qres-multiplicative gereğince $\left(\frac{n^3}{p}\right) = \left(\frac{n}{p}\right)$ olur. Demek ki toplam, $E_1$ için olan toplamın, yani $-a_p(E_1)$ sayısının $\left(\frac{n}{p}\right)$ katıdır. $p \equiv 3 \pmod 4$ için @prop:ecff-x3-minus-x gereğince $a_p(E_1) = 0$ olur. $p \equiv 1 \pmod 4$ için @thm:cmul-gaussian-count gereğince $a_p(E_1) = 2A$ olur.
:::

::: example ex:cnum-minus-one ($-1$ ile burgu)
@prop:cnum-twist-count önermesinin ispatı, negatif olanlar da içinde olmak üzere, $p \nmid n$ olan her $n$ tam sayısı için işler. $E_1$ için $b = 0$ olduğundan $d$ ile burgu $y^2 = x^3 - d^2x$ eğrisidir ve yalnızca $d^2$ sayısına bağlıdır. Bu yüzden $E_{-1}$, $E_1$ eğrisinin kendisidir. $p \equiv 3 \pmod 4$ için $-1$, $p$ modülünde bir kare değildir (@thm:qres-supplements) ve $n = -1$ alınarak yazılan @eq:cnum-twist-count eşitliği $\#E_1(\mathbb{F}_p) = p + 1 + a_p(E_1)$ olur. Buradan $a_p(E_1) = -a_p(E_1)$, yani $a_p(E_1) = 0$ çıkar. Bu, böyle $p$'ler için $\#E_1(\mathbb{F}_p) = p + 1$ olduğunun ikinci bir ispatıdır ve sayının nereden geldiğini gösterir: eğri, kare olmayan bir sayıyla kendi burgusudur.
:::

$p = 13 = 3^2 + 2^2$ alın. $3 + 2 \equiv 1 \pmod 4$ olduğundan burada $A = 3$ ve $B = 2$ olur, bu yüzden $a_{13}(E_1) = 6$ ve $\#E_1(\mathbb{F}_{13}) = 8$ olur. 13 modülünde kareler 1, 3, 4, 9, 10 ve 12'dir. Demek ki $n \equiv 1, 3, 4, 9, 10, 12$ için $\#E_n(\mathbb{F}_{13}) = 8$ ve $n \equiv 2, 5, 6, 7, 8, 11$ için $\#E_n(\mathbb{F}_{13}) = 20$ olur (@fig:cnum-twist). Bütün noktaların makineyle sayımı, $n = 1$ ile $12$ arasında, bununla uyuşur.

::: figure fig:cnum-twist {fig=t4-cnum-twist width=0.95}
$n = 1, \dots, 12$ için $E_n$ eğrisinin $\mathbb{F}_{13}$ üzerindeki nokta sayısı, sütunlarla. 13 modülünde kare olan altı $n$ için 8 nokta, öteki altısı için 20 nokta vardır. Kesikli doğru $p + 1 = 14$ düzeyidir ve sütunların tepeleri bunun $a_{13} = 6$ birim altında ya da üstündedir.
:::

Demek ki $E_n$ eğrisinin izi, $E_1$ eğrisinin izinin $\left(\frac{n}{p}\right)$ işaretiyle çarpımıdır. Bölüm 12, $a_p$ sayılarından bir eğrinin L-fonksiyonunu kurar. O zaman $E_n$ eğrisinin L-fonksiyonu, katsayıları $\left(\frac{n}{p}\right)$ işaretleriyle çarpılmış $E_1$ L-fonksiyonudur. Bu fonksiyonun $s = 1$ noktasındaki davranışı, bu bölümün geri kalanının konusudur.

## Rankın paritesi

$\mathbb{Q}$ üzerindeki bir eliptik eğrinin L-fonksiyonu, $s$ ile $2 - s$ arasında bağıntı kuran ve önünde bir $w(E) = \pm 1$ işareti bulunan bir fonksiyonel denklem sağlar; bu işaret Bölüm 12'deki kök numarasıdır. $w(E) = -1$ ise L-fonksiyonunun $s = 1$ noktasındaki sıfırının mertebesi bir tek sayıdır. Yine Bölüm 12'de ifade edilen Birch ve Swinnerton-Dyer sanısı, bu sıfır olma mertebesinin rank olduğunu öngörür. $E_n$ eğrileri için işaretin basit bir formülü vardır.

::: theorem thm:cnum-parity (Rankın paritesi, ispatsız)
$n \geq 1$ karesiz olsun ve $s$, $E_n$ eğrisinin Bölüm 5'teki Selmer rankı olsun, yani $|S^{(2)}(E_n/\mathbb{Q})| = 2^{s + 2}$ olsun.

1. $E_n$ eğrisinin kök numarası, $n \equiv 1, 2, 3 \pmod 8$ ise $w(E_n) = +1$, $n \equiv 5, 6, 7 \pmod 8$ ise $w(E_n) = -1$ olur.
2. $s$ Selmer rankı ancak ve ancak $n \equiv 5, 6, 7 \pmod 8$ ise tek sayıdır.
3. $E_n$ eğrisinin Ш grubu sonluysa $E_n$ eğrisinin $r$ rankı $r \equiv s \pmod 2$ denkliğini sağlar. Dolayısıyla $r$ ancak ve ancak $n \equiv 5, 6, 7 \pmod 8$ ise tek sayıdır; özellikle bu durumda pozitiftir.
:::

Bunu ispatlamıyoruz. 1. madde, fonksiyonel denklemle yapılan bir hesaptır [@koblitz1993, Bölüm II; @tian2014, Kısım 1]. 2. madde, Monsky'nin [@heathbrown1994] makalesine yazdığı ektedir. 3. madde, $s = r + \dim$ Ш$[2]$ olduğundan 2. maddeden ve Selmer dizisinden (@thm:tdsc-selmer-sequence) çıkar. Sonlu bir Ш, Cassels eşleşmesi gereğince bir $A \times A$ çarpımıdır, bu yüzden Ш$[2]$ grubunun boyutu çifttir [@silverman2009, Bölüm X].

Bölüm 5'teki tablo, $n \leq 50$ için 2. maddeyi kontrol eder. $n \equiv 5, 6, 7 \pmod 8$ olan 17 karesiz $n \leq 50$ sayısının hepsinde $s = 1$ olur. Öteki 14 sayıda $s = 0$ olur; yalnız $n = 17$, 34 ve 41 için $s = 2$ olur. `TestTunnellDescent` testi, `examples/T4/descent` paketiyle, $s$ sayısının paritesini ve $s = 0$ olduğunda Tunnell ölçütünün sağlanmadığını kontrol eder.

Demek ki Ш grubunun sonlu olduğu kabul edilirse $n \equiv 5, 6, 7 \pmod 8$ olan her karesiz $n$ kongrüenttir. Bu varsayım olmadan, bu $n$'lerin çoğu için $n$'nin kongrüent olduğunun hakem değerlendirmesinden geçmiş bir ispatı Aralık 2026 itibarıyla bilinmemektedir ve @sec:cnum-known kısmı ispatlanmış olanları listeler. $n \equiv 1, 2, 3 \pmod 8$ için parite, 0 ya da 2 ya da daha büyük olabilen çift bir rank öngörür: $n = 41$ kongrüenttir, $n = 1$ ise değildir.

::: check chk:cnum-twists
1. $E_{10}$ eğrisini $E_1$ eğrisinin bir burgusu olarak yazın ve iki eğrinin hangi cisim üzerinde izomorf hâle geldiğini söyleyin.
2. @eq:cnum-twist-count eşitliğinden $\#E_2(\mathbb{F}_{13})$ ve $\#E_3(\mathbb{F}_{13})$ sayılarını bulun.
3. @thm:cnum-parity, $n = 13$, 14 ve 17 için ne öngörür?
:::
