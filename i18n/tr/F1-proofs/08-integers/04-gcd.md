---
title: En büyük ortak bölen
source: content/F1-proofs/08-integers/04-gcd.md
source_hash: "78fd8d65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Boyutları 30 ve 12 birim olan bir zemini, hepsi aynı boyda kare karolarla, hiçbir karoyu kesmeden kaplamak istiyorsunuz. Karonun kenarı 30'u bölmelidir, böylece bir karo sırası uzun duvara sığar. Karonun kenarı 12'yi de bölmelidir, böylece bir karo sütunu kısa duvara sığar. İkisini de bölen boyutlar 1, 2, 3 ve 6'dır ve en büyük karonun kenarı 6'dır. 30 ile 12'nin en büyük ortak böleni olan bu sayı, bu kısmın konusudur. Küçük sayılar için bölenleri sıralayabilirsiniz. Elli basamaklı sayılar için bölenleri hiç kimse sıralayamaz ve daha iyi bir yönteme ihtiyacımız vardır. Öklid MÖ 300 dolaylarında bir yöntem tarif etti ve bilgisayarlar hâlâ bu yöntemi kullanır.

## Ortak bölenler

::: definition def:gcd (En büyük ortak bölen)
$a$ ve $b$ tam sayılar olsun. $d \mid a$ ve $d \mid b$ olan bir $d$ tam sayısına $a$ ile $b$'nin **ortak bölen**i (common divisor) denir. $a$ ile $b$'nin ikisi birden 0 değilse, **en büyük ortak bölen** (greatest common divisor) $\gcd(a, b)$, ortak bölenlerin en büyüğüdür. Ayrıca $\gcd(0, 0) = 0$ alırız.
:::

::: lean def:gcd
:::

En büyük ortak bölen vardır. 1 bir ortak bölendir, bu yüzden ortak bölenler kümesi boş değildir. Örneğin $a \neq 0$ ise her ortak bölen $d$ için @prop:divides-rules (madde 4) gereğince $d \leq \lvert a \rvert$ olur, yani küme sonludur. Sonlu ve boş olmayan bir tam sayı kümesinin de en büyük elemanı vardır. 1 bir ortak bölen olduğundan, $a$ ile $b$'nin ikisi birden 0 değilse $\gcd(a, b) \geq 1$ olur. Her tam sayı 0'ı böler, bu yüzden $0$ ile $0$'ın en büyük ortak böleni yoktur. $\gcd(0, 0) = 0$ değeri, sonraki teoremlerin istisnasız geçerli olmasını sağlayan bir kabuldür.

::: example ex:div-gcd-small (Bazı en büyük ortak bölenler)
1. 12'nin pozitif bölenleri 1, 2, 3, 4, 6, 12'dir. 18'in pozitif bölenleri 1, 2, 3, 6, 9, 18'dir. Ortak olanlar 1, 2, 3, 6'dır, yani $\gcd(12, 18) = 6$.
2. Ancak ve ancak $d \mid 12$ ise $d \mid -12$ olduğundan $\gcd(-12, 18) = 6$ olur. Genel olarak $\gcd(a, b) = \gcd(\lvert a \rvert, \lvert b \rvert)$ olduğundan $a, b \geq 0$ varsayabiliriz.
3. 7'nin her böleni 0'ı böldüğünden $\gcd(7, 0) = 7$ olur. Genel olarak $\gcd(a, 0) = \lvert a \rvert$.
4. $\gcd(1, b) = 1$ ve $\gcd(a, a) = \lvert a \rvert$.
5. $\gcd(15, 28) = 1$: 15'in pozitif bölenleri 1, 3, 5, 15'tir ve bunlardan yalnızca 1, 28'i böler.
:::

## Öklid adımı

Öklid'in yöntemi tek bir gözleme dayanır. $a$'dan $b$'nin bir katını çıkarırsanız, $b$ ile ortak bölenler değişmez.

::: lemma lem:gcd-step (Öklid adımı)
$a$, $b$, $q$ ve $r$ tam sayıları için $a = qb + r$ olsun. O zaman $a$ ile $b$'nin ortak bölenleri, $b$ ile $r$'nin ortak bölenleriyle aynıdır. Özel olarak $\gcd(a, b) = \gcd(b, r)$.
:::

::: proof
$d$, $a$ ile $b$'nin bir ortak böleni olsun. O zaman @prop:divides-rules (madde 3) gereğince $d$, $r = a - qb$'yi böler, yani $d$, $b$ ile $r$'nin bir ortak bölenidir. Tersine, $d$, $b$ ile $r$'nin bir ortak böleni olsun. O zaman aynı kural gereğince $d$, $a = qb + r$'yi böler. Demek ki iki ikilinin ortak bölenler kümesi aynıdır ve en büyük elemanı da aynıdır. $b = r = 0$ ise $a = 0$ da olur ve denklemin iki yanı da $\gcd(0, 0) = 0$'dır.
:::

::: lean lem:gcd-step
:::

$a = 30$ ve $b = 12$ alalım: $30 = 2 \cdot 12 + 6$, yani $\gcd(30, 12) = \gcd(12, 6)$. Sonra $12 = 2 \cdot 6 + 0$, yani $\gcd(12, 6) = \gcd(6, 0) = 6$. İki bölme cevabı verdi ve hiç bölen sıralamadık.

## Öklid algoritması

Adımı yineleyin: $(a, b)$ ikilisini $(b, a \bmod b)$ ikilisiyle değiştirin ve ikinci sayı 0 olana kadar sürdürün. O zaman birinci sayı cevaptır. Buna **Öklid algoritması** (Euclid's algorithm) denir.

::: algorithm alg:euclid (Öklid algoritması)
1. girdi: $a, b \in \mathbb{N}$
2. $b \neq 0$ olduğu sürece:
3. | $(a, b) = (b, a \bmod b)$ olsun
4. $a$ değerini döndürün
:::

::: lean alg:euclid
:::

@fig:euclid-table içindeki resim, algoritmayı $a = 252$ ve $b = 198$ için gösteriyor. Dört bölme yapılır ve sıfırdan farklı son kalan olan 18, $\gcd(252, 198)$'dir.

::: figure fig:euclid-table {fig=f1-euclid-table width=0.5}
252 ve 198 için Öklid algoritması. Her satır bir $a = q \cdot b + r$ bölmesidir. Bir satırın böleni ve kalanı, oklarla gösterildiği gibi, sonraki satırın iki sayısı olur. Sıfırdan farklı son kalan $\gcd(252, 198) = 18$'dir.
:::

Cevabı kontrol edin: $252 = 18 \cdot 14$ ve $198 = 18 \cdot 11$, yani 18 bir ortak bölendir. 18'in en büyük olduğunu bir sonraki teorem ispatlar.

::: theorem thm:euclid-algorithm (Öklid algoritması doğrudur)
$a, b \in \mathbb{N}$ olsun. @alg:euclid algoritması en çok $b$ bölmeden sonra durur ve $\gcd(a, b)$ değerini verir.
:::

::: lean thm:euclid-algorithm
:::

Bir algoritmanın doğru olduğunun ispatı iki parçadan oluşur. İlk parça algoritmanın durduğunu gösterir. İkincisi, algoritma durduğunda cevabın doğru olduğunu gösterir. İkinci parça için Bölüm 7'deki gibi bir döngü değişmezi kullanırız: döngüden önce doğru olan ve her turda doğru kalan bir önerme.

::: proof
Algoritma durur. $b_0 = b$ olsun ve $b_k$, $k$ turdan sonra ikilinin ikinci sayısı olsun. Her tur $b_k$'yi, $b_k$'ye bölümden kalanla değiştirir. Bu yüzden $b_k \neq 0$ olduğu sürece $0 \leq b_{k+1} < b_k$ olur. $b$'den başlayan kesin azalan bir doğal sayı listesi en çok $b$ turdan sonra 0'a ulaşır: yapılan her $k$ turu için $k$ üzerinden tümevarımla $b_k \leq b - k$ olur. Böylece döngü en çok $b$ turdan sonra biter.

Cevap doğrudur. $(a_k, b_k)$, $k$ turdan sonraki ikili olsun ve $(a_0, b_0) = (a, b)$ olsun. Değişmez $\gcd(a_k, b_k) = \gcd(a, b)$'dir. Bu, $k = 0$ için geçerlidir. $k$. turdan sonra geçerliyse ve $b_k \neq 0$ ise, $q$ bölümü için $a_k = q b_k + b_{k+1}$ olur, dolayısıyla @lem:gcd-step gereğince
$$ \gcd(a_{k+1}, b_{k+1}) = \gcd(b_k, b_{k+1}) = \gcd(a_k, b_k) = \gcd(a, b) . $$
Tümevarımla, değişmez her turdan sonra geçerlidir. Döngü $m$. turdan sonra durduğunda $b_m = 0$ olur ve algoritma $a_m = \gcd(a_m, 0) = \gcd(a, b)$ değerini verir. ($a_m = 0$ ise $a = b = 0$ olur ve cevap $0 = \gcd(0, 0)$'dır.)
:::

Algoritmanın bir resmi vardır. $a \geq b$ olmak üzere $a$ çarpı $b$ boyutlu bir dikdörtgenin uzun kenarı boyunca kenarı $b$ olan $q$ kare yer alır ve $b$ çarpı $r$ boyutlu bir şerit artar. Kesmeyi şeritle yineleyin. Son karenin kenarı, @fig:euclid-rectangle içindeki gibi, en büyük ortak bölendir: kendinden önceki her kare, dolayısıyla bütün dikdörtgen bu kareyle döşenebilir ve daha büyük hiçbir kareyle döşenemez.

::: figure fig:euclid-rectangle {fig=f1-euclid-rectangle width=0.95}
Kesmeler olarak Öklid algoritması. (a) 30 çarpı 12'lik bir dikdörtgen kenarı 12 olan iki kare içerir ve artan 12 çarpı 6'lık şerit kenarı 6 olan iki kare içerir, yani $\gcd(30, 12) = 6$. (b) 21 çarpı 13 için karelerin kenarları 13, 8, 5, 3, 2, 1 ve 1'dir, yani $\gcd(21, 13) = 1$. En koyu karelerin kenarı en büyük ortak bölendir.
:::

Go dilinde algoritma üç satırlık bir döngüdür. `steps` değişkeni bölmeleri sayar.

```go file=examples/F1/euclid/euclid.go region=gcd
for b != 0 {
    a, b = b, a%b // gcd(a, b) = gcd(b, a mod b)
    steps++
}
return a, steps
```

## Ne kadar hızlıdır?

Her bölme ikinci sayıyı küçültür, bu yüzden @thm:euclid-algorithm teoremi en çok $b$ bölme yapıldığını söyler. Bu sınır kötüdür: 50 basamaklı sayılar için $10^{49}$ bölmeye izin verir ve bu, hiçbir bilgisayarın yapamayacağı kadar çoktur. Gerçek durum çok daha iyidir, çünkü sayılar hızla küçülür.

::: proposition prop:div-euclid-halving (İki adım sayıyı yarıya indirir)
$a \geq b \geq 1$ olsun. O zaman $a \bmod b < a / 2$. Dolayısıyla @alg:euclid algoritmasında ikilinin birinci sayısı iki tur sonra şimdikinin yarısından küçük olur.
:::

::: proof
$r = a \bmod b$ olsun. $b \leq a/2$ ise $r < b \leq a/2$ olur. $b > a/2$ ise $a < 2b$ olur, yani bölüm 1'dir ve $r = a - b < a - a/2 = a/2$ olur. İkinci iddia için: bir turdan sonra ikili $(b, r)$, iki turdan sonra $(r, s)$ olur ve $r < a/2$'dir.
:::

::: lean prop:div-euclid-halving
:::

$2k$ turdan sonra birinci sayı $a / 2^k$'dan küçüktür ve 1'den küçük bir doğal sayı 0'dır. Böylece bölme sayısı en çok yaklaşık $2 \log_2 a$ olur. 50 basamaklı bir $a$ için $a < 10^{50} < 2^{167}$ olur ve algoritma en çok yaklaşık 334 bölme yapar. @fig:gcd-steps-cost içindeki resim, küçük sayılar için gerçek bölme sayılarını gösteriyor.

::: figure fig:gcd-steps-cost {fig=f1-gcd-steps-cost width=1.0}
Öklid algoritmasının bölme sayısı. (a) $1 \leq b < a \leq 40$ olan her $(a, b)$ hücresi bölme sayısına göre renklendirilmiştir. Noktalar, $(34, 21)$ gibi ardışık Fibonacci sayılarından oluşan ikilileri işaretler. (b) $a \leq n$ olan $a > b \geq 1$ ikilileri üzerinde en büyük bölme sayısı. Her Fibonacci sayısında bir artar.
:::

En kötü ikililer, Bölüm 7'deki ardışık Fibonacci sayılarıdır (@def:fibonacci). $(F_{n+1}, F_n)$ ikilisinde her bölüm 1'dir, çünkü $F_{n+1} = 1 \cdot F_n + F_{n-1}$ ve kalanlar Fibonacci sayılarında birer birer aşağı iner: $(21, 13) \to (13, 8) \to (8, 5) \to \dots$, tıpkı @fig:euclid-rectangle içinde olduğu gibi. Gabriel Lamé 1844'te bu ikililerin en yavaş ikililer olduğunu ve bölme sayısının küçük sayının ondalık basamak sayısının en çok beş katı olduğunu ispatladı. @exr:div-lame alıştırması sizi adım adım onun ispatına götürür.

::: pitfall pit:div-euclid-wrong-pair
$a = qb + r$ bölmesinden sonra sıradaki ikili $(b, r)$'dir, $(a, r)$ değil. $(a, r)$ ikilisi yanlış bir cevap verebilir. $a = 8$ ve $b = 3$ alın: $8 = 2 \cdot 3 + 2$ ve $\gcd(3, 2) = 1 = \gcd(8, 3)$, ama $\gcd(8, 2) = 2$. @lem:gcd-step, $b$ bölenine ihtiyaç duyar, çünkü $a$ ile $r$'nin bir ortak böleni $qb$'yi böler ama $b$'yi bölmek zorunda değildir.
:::

::: check chk:div-gcd
1. $\gcd(84, 36)$ değerini hem bölenleri sıralayarak hem de @alg:euclid ile hesaplayın.
2. @alg:euclid algoritmasını $(13, 21)$ üzerinde, küçük sayı önce olacak şekilde çalıştırın. İlk turda ne olur?
3. Algoritma $(55, 34)$ üzerinde kaç bölme yapar? $(55, 33)$ üzerinde?
4. @lem:gcd-step ile $\gcd(n, n + 1) = 1$ olduğunu ispatlayın.
:::
