---
title: Rasyonel sayılar, ikililerin bölümü olarak
source: content/F1-proofs/11-n-to-q/04-rationals.md
source_hash: "c6885e95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ içinde $2x = 1$ denkleminin çözümü yoktur. Onarım, @sec:integer-pairs içindeki planı izler. Bir $(a, b)$ tam sayı ikilisi, $b \neq 0$ olmak üzere, $a/b$ kesrinin yerine geçer. Birçok ikili aynı kesrin yerine geçer: $(1, 2)$, $(2, 4)$ ve $(-3, -6)$ ikililerinin hepsi $\frac12$ kesrinin yerine geçer. $a/b = c/d$ koşulu bölmeyi kullanır ve bölme henüz elimizde yoktur, bu yüzden koşulu $ad = bc$ diye yazarız.

## Bölüm kümesi

::: definition def:rat-pair (İkililerin sınıfları olarak rasyonel sayılar)
$\mathbb{Z}^{*}$, 0 dışındaki tam sayıların kümesi olsun. $\mathbb{Z} \times \mathbb{Z}^{*}$ üzerinde $(a, b) \sim (c, d)$, $ad = bc$ anlamına gelsin. Rasyonel sayılar, $\mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim}$ bölüm kümesinin elemanlarıdır. $(a, b)$ ikilisinin sınıfını $\frac{a}{b}$ veya $a/b$ diye yazarız.
:::

::: lean def:rat-pair
:::

Bağıntı yansıyandır, çünkü $ab = ba$. Simetriktir, çünkü $ad = bc$ eşitliğinden $cb = da$ çıkar. Geçişkenlik için $ad = bc$ ve $cf = de$ olsun. Birinci denklemi $f$ ile çarpın ve ikincisini kullanın:
$$ adf = bcf = bde . $$
Böylece $d(af - be) = 0$ olur. $d \neq 0$ olduğundan @prop:nq-int-rules önermesinin 3. maddesi $af - be = 0$ verir, yani $(a, b) \sim (e, f)$.

Bu ispat $d \neq 0$ koşuluna ihtiyaç duyar ve “0'a bölmeyin” kuralının nedeni budur. $(0, 0)$ ikilisine izin verseydik, her ikiliyle ilişkili olurdu, çünkü $0 \cdot d = 0 \cdot c$. O zaman geçişkenlik bütün ikilileri tek bir sınıfa koyardı ve bütün kesirler eşit olurdu.

@fig:rational-lines sınıfların bir resmini verir. $(a, b)$ ikilisini $(b, a)$ koordinatlı nokta olarak çizin. İki ikili, ancak ve ancak noktaları orijinden geçen aynı doğru üzerindeyse denktir, çünkü $ad = bc$ eşitliği $a/b$ ve $c/d$ eğimlerinin aynı olduğunu söyler. Yani bir rasyonel sayı, orijinden ve bir kafes noktasından geçen, düşey olmayan bir doğrudur. Sınıf, orijin hariç, doğru üzerindeki kafes noktalarının kümesidir.

::: figure fig:rational-lines {fig=f1-rational-lines width=0.55}
$b \neq 0$ olan $(a, b)$ ikilileri, $(b, a)$ noktaları olarak çizilmiş. Her sınıf, orijinden geçen bir doğru üzerindeki kafes noktalarının kümesidir. Renkli $(2, 1)$, $(4, 2)$, $(-2, -1)$ ve $(-4, -2)$ noktaları $\frac12$ sınıfıdır. Kesik çizgili doğrular $1$ ve $-\frac23$ sınıflarıdır.
:::

## Cisim işlemleri

Kesirlerin okuldaki kurallarını kopyalarız:
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:nq-rat-ops}
Yeni payda $bd$, @prop:nq-int-rules önermesinin 3. maddesi gereğince 0 değildir, bu yüzden sağ taraflar $\mathbb{Z} \times \mathbb{Z}^{*}$ içindeki ikililerin sınıflarıdır.

::: proposition prop:rat-pair-field-ops (ℚ üzerindeki cisim işlemleri)
1. @eq:nq-rat-ops içindeki toplama ve çarpma iyi tanımlıdır.
2. $0 = \frac01$ ve $1 = \frac11$ ile, @prop:nq-int-rules önermesinin 1, 2 ve 3. kuralları $\mathbb{Q}$ içinde geçerlidir.
3. $x \neq 0$ olan her $x \in \mathbb{Q}$ elemanının, $x \cdot x^{-1} = 1$ olacak şekilde bir tersi $x^{-1}$ vardır: $x = \frac{a}{b}$ ise $a \neq 0$ ve $x^{-1} = \frac{b}{a}$ olur.
4. $\mathbb{Z} \to \mathbb{Q}$, $a \mapsto \frac{a}{1}$ dönüşümü birebirdir ve toplamları ile çarpımları korur.
:::

::: proof
1. İlk ikiliyi değiştiriyoruz, ikincisi de aynı biçimde gider. $(a, b) \sim (a', b')$ olsun, yani $ab' = a'b$. Toplam için $(ad + bc, bd) \sim (a'd + b'c, b'd)$ olduğunu göstermeliyiz:
$$ (ad + bc) \, b'd = (ab') \, d^2 + bb'cd = (a'b) \, d^2 + bb'cd = (a'd + b'c) \, bd . $$
Çarpım için $(ac, bd) \sim (a'c, b'd)$ olduğunu göstermeliyiz: $ac \cdot b'd = (ab') cd = (a'b) cd = a'c \cdot bd$.

2. Her kural, temsilciler üzerinde $\mathbb{Z}$ içindeki bir kurala dönüşür. Örneğin $\frac{a}{b} + \frac{0}{1} = \frac{a \cdot 1 + b \cdot 0}{b \cdot 1} = \frac{a}{b}$ ve $\frac{a}{b} + \frac{-a}{b} = \frac{ab - ba}{b^2} = \frac{0}{b^2} = \frac01$, çünkü $0 \cdot 1 = b^2 \cdot 0$. Ayrıca $0 \neq 1$, çünkü $(0, 1) \sim (1, 1)$ olsaydı $0 \cdot 1 = 1 \cdot 1$ gerekirdi.

3. $a = 0$ ise $(a, b) \sim (0, 1)$ olur, çünkü $0 \cdot 1 = b \cdot 0$. Yani $x \neq 0$ ise $a \neq 0$ olur ve $(b, a)$, $\mathbb{Z} \times \mathbb{Z}^{*}$ içinde bir ikilidir. O zaman $\frac{a}{b} \cdot \frac{b}{a} = \frac{ab}{ba} = \frac11$, çünkü $ab \cdot 1 = ba \cdot 1$.

4. $\frac{a}{1} = \frac{a'}{1}$ ise $a \cdot 1 = 1 \cdot a'$ olur. Ayrıca $\frac{a}{1} + \frac{a'}{1} = \frac{a + a'}{1}$ ve $\frac{a}{1} \cdot \frac{a'}{1} = \frac{aa'}{1}$.
:::

::: lean prop:rat-pair-field-ops
:::

Toplaması ve çarpması 2. ve 3. maddelerin kurallarına uyan bir kümeye cisim denir. Rasyonel sayılar bu kitabın ilk cismidir. Daha önceki gibi $a$ tam sayısını $\frac{a}{1}$ ile özdeşleştiririz. O zaman $\frac{a}{b} = a \cdot b^{-1}$ olur, yani $\frac{a}{b}$ kesri $a \div b$ bölümüdür ve gösterim okuldakiyle uyumludur. $b \neq 0$ olan her $bx = a$ denkleminin artık $x = \frac{a}{b}$ çözümü vardır.

## Sıralama ve en sade biçim

Her rasyonel sayının ikinci bileşeni pozitif olan bir ikilisi vardır, çünkü $(a, b) \sim (-a, -b)$. $b > 0$ ve $d > 0$ olan ikililer için şu tanımı yapalım:
$$ \frac{a}{b} \leq \frac{c}{d} \quad \text{demek} \quad ad \leq bc . $$
Bunun iyi tanımlı olduğunun kontrolü $\mathbb{Z}$ için yapılana benzer ve pozitif bir çarpanın bir eşitsizliği koruduğunu kullanır. Bu sıralamayla $\mathbb{Q}$ bir sıralı cisimdir: @prop:nq-int-rules önermesinin 4. maddesindeki kurallar geçerlidir. $x < y$ olan iki rasyonel sayının arasında üçüncü bir sayı vardır: ortalamaları $\frac{x + y}{2}$. Yani en küçük pozitif rasyonel sayı yoktur ve $x$'ten sonra gelen bir sonraki rasyonel sayı da yoktur. $\mathbb{Q}$'nun sıralaması bu bakımdan $\mathbb{N}$'nin sıralamasından farklıdır (@prop:nq-nat-order önermesinin 1. maddesi).

::: proposition prop:nq-lowest-terms (En sade biçim)
Her rasyonel sayının, $b > 0$ ve $\gcd(a, b) = 1$ olan tek bir $(a, b)$ ikilisi vardır.
:::

::: proof
$x = \frac{a}{b}$ ve $b > 0$ olsun, $g = \gcd(a, b)$ olsun. O zaman $b' > 0$ ve $\gcd(a', b') = 1$ olmak üzere $a = ga'$ ve $b = gb'$ olur ve $(a, b) \sim (a', b')$ olur, çünkü $ab' = ga'b' = a'b$. Teklik için $\frac{a}{b} = \frac{c}{d}$ olsun ve ikisinin de ikinci bileşeni pozitif, en büyük ortak böleni 1 olsun. O zaman $ad = bc$ olur. $\gcd(a, b) = 1$ olduğundan, Bölüm 8'deki Bézout özdeşliği $ua + vb = 1$ olan $u, v$ tam sayılarını verir. O zaman $d = uad + vbd = ubc + vbd = b(uc + vd)$ olur, yani $b$, $d$'yi böler. Aynı biçimde $d$, $b$'yi böler. İkisi de pozitif olduğundan $b = d$ olur ve sonra $a = c$ olur.
:::

::: lean prop:nq-lowest-terms
:::

## Ondalık açılımlar

Uzun bölme bir kesri ondalık gösterim olarak yazar. $\frac17$ için 10'u 7'ye bölün: basamak 1, kalan 3. 30'u 7'ye bölün: basamak 4, kalan 2. Devam edin, kalanlar $1, 3, 2, 6, 4, 5$ olur ve sonra yeniden 1 gelir. Buradan sonra bölme kendini tekrarlar, bu yüzden
$$ \frac17 = 0.142857142857\ldots = 0.\overline{142857} , $$
olur. Burada üstteki çizgi tekrar eden basamak bloğunu gösterir. @fig:decimal-expansion kalanları bir döngü olarak çizer.

::: figure fig:decimal-expansion {fig=f1-decimal-expansion width=0.42}
1'in 7'ye uzun bölmesi. Her daire bir $r$ kalanıdır. $r$'den çıkan ok $10r \operatorname{div} 7$ basamağını taşır ve bir sonraki $10r \bmod 7$ kalanına götürür. Altı adım sonra 1 kalanı geri gelir, bu yüzden 142857 basamakları sonsuza kadar tekrar eder.
:::

Her adımda $r$ kalanı $10r \operatorname{div} q$ basamağını ve bir sonraki $10r \bmod q$ kalanını verir. Yani kalan, kendinden sonraki bütün basamakları belirler. Örneklerdeki Go fonksiyonu uzun bölme yapar ve bir kalan geri geldiğinde durur:

```go file=examples/F1/decimals/decimals.go region=expand
// Expand gives the digits of p/q after the point, for 0 <= p < q, split into
// the part before the repeating block and the repeating block itself. A
// terminating decimal has the repeating block "0".
func Expand(p, q int) (head, block string) {
    digits := []byte{}
    seen := map[int]int{} // the remainder -> the place where it first came
    r := p
    for {
        if at, ok := seen[r]; ok { // r came before, at place at
            return string(digits[:at]), string(digits[at:])
        }
        seen[r] = len(digits)
        digits = append(digits, byte('0'+10*r/q)) // the next digit
        r = 10 * r % q                            // the next remainder
    }
}
```

Bu fonksiyonun testi, örneğin $\frac{1}{12} = 0.08\overline{3}$, $\frac{5}{22} = 0.2\overline{27}$ olduğunu ve $\frac{1}{17}$ için 16 basamaklık bir blok bulunduğunu kontrol eder.

::: proposition prop:nq-decimal-repeats (Kesirlerin ondalık gösterimleri tekrar eder)
$0 \leq p < q$ olan $p, q$ tam sayıları olsun. $\frac{p}{q}$ kesrinin uzun bölmeyle bulunan ondalık açılımı tekrar eder: en çok $q$ basamaktan sonra, en çok $q - 1$ basamaklık bir blok sonsuza kadar tekrar eder. Açılım duruyorsa blok $0$'dır.
:::

::: proof
Bölmenin $r_0 = p, r_1, r_2, \dots$ kalanları, $q$ elemanlı bir küme olan $\{0, 1, \dots, q - 1\}$ içinde yer alır. Güvercin yuvası ilkesi (@cor:card-pigeonhole) gereğince $q + 1$ tane $r_0, \dots, r_q$ kalanından ikisi eşittir, diyelim $i < j \leq q$ için $r_i = r_j$. Her kalan, kendinden sonraki bütün basamakları ve kalanları belirler, bu yüzden $i$. basamaktan itibaren basamaklar, $i$. basamaktan $j - 1$. basamağa kadar olan basamakların oluşturduğu blokla tekrar eder. Bir kalan 0 ise sonraki bütün basamaklar 0'dır ve açılım durur. Hiçbir kalan 0 değilse kalanlar $\{1, \dots, q - 1\}$ içinde yer alır ve $q - 1$ yuvayla aynı akıl yürütme en çok $q - 1$ basamaklık bir blok verir.
:::

::: lean prop:nq-decimal-repeats
:::

Karşıtı da doğrudur: tekrar eden bir ondalık gösterim bir kesrin açılımıdır. Örneğin $x = 0.\overline{27}$ ise $100x - x = 27$ olur, yani $x = \frac{27}{99} = \frac{3}{11}$. @exr:nq-decimals-rational genel durumun ispatını ister. Sonsuz bir ondalık gösterimin bir sayı olarak ne anlama geldiği limitlerle ilgili bir sorudur ve N1 bunu yanıtlar. Burada açılımı, uzun bölmenin yazdığı basamaklar listesi olarak ele alıyoruz.

::: check chk:nq-rat
1. $(2, -4) \sim (-1, 2)$ olduğunu gösterin ve bu rasyonel sayının en sade biçimini verin.
2. @eq:nq-rat-ops ile $\frac12 + \frac13$ ve $\frac23 \cdot \frac94$ değerlerini hesaplayın ve sonuçları en sade biçime getirin.
3. @fig:decimal-expansion kullanarak, yeni bir bölme yapmadan $\frac27$ kesrinin ondalık açılımını yazın.
:::
