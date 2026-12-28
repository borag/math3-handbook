---
title: Bölme algoritması
source: content/F1-proofs/08-integers/03-division-algorithm.md
source_hash: "81b15da9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tam sayı bir başkasını bölmek zorunda değildir, bu yüzden her zaman bölemeyiz. Ama kalanlı bölme her zaman yapılabilir. 5'in katlarını sayı doğrusu üzerinde işaretleyin: $\dots, -10, -5, 0, 5, 10, 15, 20, 25, \dots$. Bu katlar doğruyu 5 uzunluğunda parçalara böler. Her $a$ tam sayısı bu parçalardan birinin içindedir: $5q$ katına 0, 1, 2, 3 ya da 4 olan bir $r$ adımı eklenmiş hâlidir. $a = 23$ için parça 20'de başlar ve $23 = 4 \cdot 5 + 3$ olur. $a = -7$ için parça $-10$'da başlar ve $-7 = (-2) \cdot 5 + 3$ olur. Bölümün başında, @fig:division-line içindeki resim ikisini de gösteriyor.

## Teorem

::: theorem thm:division-algorithm (Bölme algoritması)
$a$ ve $b$ tam sayılar olsun ve $b > 0$ olsun. Şu koşulları sağlayan $q$ ve $r$ tam sayıları vardır ve bunlar tektir:
$$ a = qb + r \quad \text{ve} \quad 0 \leq r < b . $$
:::

::: lean thm:division-algorithm
:::

$a$'nın $b$'ye bölünmesinde $q$ tam sayısına **bölüm** (quotient), $r$ tam sayısına **kalan** (remainder) denir. $a$'nın $b$'ye bölümünden kalanı $a \bmod b$ diye yazarız. Yani $23 \bmod 5 = 3$, $-7 \bmod 5 = 3$ ve $20 \bmod 5 = 0$ olur. “Algoritma” adı bir gelenektir: teorem $q$ ve $r$'nin var olduğunu söyler, ispat ise onları nasıl bulacağımızı gösterir.

Teoremin iki parçası vardır, varlık ve teklik, ispatın da iki parçası vardır. Varlık için resmi kullanırız: $r$, $a$'dan $b$'nin en yakın alt katına olan uzaklıktır, yani negatif olmayan $a - qb$ sayılarının en küçüğüdür. İyi sıralama ilkesi böyle bir en küçük sayının var olduğunu söyler.

::: proof
Varlık. $S$ kümesi şu olsun:
$$ S = \{ a - qb \mid q \in \mathbb{Z} \text{ ve } a - qb \geq 0 \} , $$
bu, doğal sayılardan oluşan bir kümedir. Boş değildir: $q = -\lvert a \rvert$ alın. O zaman $b \geq 1$ olduğundan $a - qb = a + \lvert a \rvert b \geq a + \lvert a \rvert \geq 0$ olur. İyi sıralama ilkesine (@thm:well-ordering) göre $S$'nin bir en küçük elemanı $r$ vardır ve bir $q$ tam sayısı için $r = a - qb$ olur. O zaman $a = qb + r$ ve $r \geq 0$ olur. $r \geq b$ olduğunu varsayalım. O zaman $r - b = a - (q + 1) b$ negatif değildir, yani $S$'nin bir elemanıdır ve $r$'den küçüktür. Bu, $r$'nin en küçük eleman olarak seçilmesiyle çelişir. Demek ki $r < b$.

Teklik. $0 \leq r < b$ ve $0 \leq r' < b$ olmak üzere $a = qb + r = q'b + r'$ olsun. O zaman $(q - q') b = r' - r$ olur. Sağ taraf $-b$ ile $b$ arasındadır ve ikisinden de farklıdır, yani $\lvert q - q' \rvert b < b$ ve $\lvert q - q' \rvert < 1$ olur. Mutlak değeri 1'den küçük olan tek tam sayı 0'dır. Demek ki $q = q'$ ve sonra $r = a - qb = r'$ olur.
:::

İki parça da önemlidir. Varlık, her tam sayının bir kalanı olduğunu söyler. Teklik, kalanın iyi tanımlı olduğunu söyler: $a$'yı $b$'ye doğru bölen iki kişi aynı $q$ ve $r$ değerlerini bulur. $0 \leq r < b$ koşulu olmasaydı teklik bozulurdu: $23 = 4 \cdot 5 + 3 = 3 \cdot 5 + 8 = 5 \cdot 5 + (-2)$.

::: example ex:div-quotients (Bazı bölmeler)
1. $a = 47$, $b = 6$: $47 = 7 \cdot 6 + 5$, yani $q = 7$ ve $r = 5$.
2. $a = -47$, $b = 6$: 6'nın $-47$'den büyük olmayan katları $-48, -54, \dots$ sayılarıdır ve bunların en büyüğü $-48 = (-8) \cdot 6$'dır. Yani $-47 = (-8) \cdot 6 + 1$, $q = -8$ ve $r = 1$.
3. $a = 6$, $b = 47$: $6 = 0 \cdot 47 + 6$. $0 \leq a < b$ olduğunda bölüm 0, kalan $a$'dır.
4. $a = 0$: her $b > 0$ için $0 = 0 \cdot b + 0$.
:::

Negatif bir $b$ bölen için $0 \leq r < \lvert b \rvert$ olan bir sürüm vardır: teoremi $-b$'ye uygulayın ve bölümün işaretini değiştirin. @exr:div-division-practice bunu kullanır.

## Sonuçlar

İlk sonuç kalanı bölünebilmeyle ilişkilendirir.

::: corollary cor:div-remainder-zero (Bölünebilirlik ve kalan)
$b > 0$ olsun. O zaman ancak ve ancak $a \bmod b = 0$ ise $b \mid a$ olur.
:::

::: proof
$a \bmod b = 0$ ise $a = qb$ olur, yani $b \mid a$. Tersine, $a = kb$ ise $0 \leq 0 < b$ olmak üzere $a = kb + 0$ olur. @thm:division-algorithm teoremindeki teklik gereğince kalan 0'dır.
:::

::: lean cor:div-remainder-zero
:::

İkinci sonuç tam sayıları kalanlarına göre sınıflandırır. $b = 2$ için kalanlar 0 ve 1'dir, yani her tam sayı $2k$ ya da $2k + 1$ biçimindedir; başka bir deyişle çift ya da tektir, ikisi birden olmaz. Bölüm 3 bu olguyu ispatsız olarak @prop:even-or-odd diye kullanmıştı. Şimdi ispatlandı. $b = 3$ için her tam sayı $3k$, $3k + 1$ ve $3k + 2$ biçimlerinden tek birindedir. Bu biçimler üzerinden durumlara ayırarak ispat sık kullanılan bir yöntemdir.

::: example ex:div-square-mod-three (Kareler ve 3)
Her $n$ tam sayısı için $n^2 \bmod 3$ değerinin 0 ya da 1 olduğunu, hiçbir zaman 2 olmadığını ispatlayalım. $n$'yi 3'e bölün: $r \in \{0, 1, 2\}$ olmak üzere $n = 3k + r$.

- $r = 0$ ise $n^2 = 9k^2 = 3(3k^2)$ olur, kalan 0'dır.
- $r = 1$ ise $n^2 = 9k^2 + 6k + 1 = 3(3k^2 + 2k) + 1$ olur, kalan 1'dir.
- $r = 2$ ise $n^2 = 9k^2 + 12k + 4 = 3(3k^2 + 4k + 1) + 1$ olur, kalan 1'dir.

Demek ki hiçbir kare 3'e bölündüğünde 2 kalanını vermez. Örneğin $n^2 = 3m + 2$ denkleminin tam sayı çözümü yoktur ve bu yüzden $3 \cdot 10^{100} + 2$ sayısı bir kare değildir.
:::

Kareler 4'e bölündüğünde de aynı biçimde davranır: kalanları 0 ve 1'dir (@ex:pf-squares-mod-four).

## Bir programda bölme

Programlama dillerinde bölüm ve kalan için işleçler vardır. Go'da `a / b` ve `a % b`, `a == (a/b)*b + a%b` olacak biçimde bir bölüm ve bir kalan verir. Ama Go bölümü 0'a doğru yuvarlar, bu yüzden $a = -7$ ve $b = 5$ için `-7 / 5 == -1` ve `-7 % 5 == -2` verir. Bu kalan negatiftir, yani @thm:division-algorithm teoremindeki kalan değildir. `DivMod` fonksiyonu bunu düzeltir: Go'nun kalanı negatif olduğunda bölümü bir adım aşağı çeker ve kalana $\lvert b \rvert$ ekler.

```go file=examples/F1/euclid/euclid.go region=divmod
q, r = a/b, a%b // Go: a = q*b + r, but r < 0 when a < 0
if r < 0 {
    if b > 0 {
        q, r = q-1, r+b
    } else {
        q, r = q+1, r-b
    }
}
return q, r
```

Test dosyası `DivMod` fonksiyonunu $-50 \leq a \leq 50$ ve $-9 \leq b \leq 9$, $b \neq 0$ olan bütün ikililer üzerinde kontrol eder: her durumda $a = qb + r$ ve $0 \leq r < \lvert b \rvert$ olur.

::: pitfall pit:div-negative-remainder
Negatif bir sayının kalanı için farklı diller ve hesap makineleri farklı cevaplar verir. Go, C ve Java `-7 % 5 == -2` verir, Python ise `-7 % 5 == 3` verir. Bu kitapta, @thm:division-algorithm teoremindeki gibi, $a$'nın $b > 0$'a bölümünden kalan her zaman $\{0, 1, \dots, b - 1\}$ kümesindedir. Bir program bir sayının tek sayı olup olmadığını `n % 2 == 1` ile denerse Go'da negatif tek sayılar için başarısız olur, çünkü `-3 % 2 == -1`. Onun yerine `n % 2 != 0` yazın.
:::

::: check chk:div-division
1. $a = 100$, $b = 7$ için ve $a = -100$, $b = 7$ için $q$ ve $r$ değerlerini bulun.
2. İspatın varlık parçasında $a$ negatif olduğunda $S$ kümesi neden boş değildir? Bunu $a = -7$ ve $b = 5$ için kontrol edin.
3. Ardışık iki tam sayının çarpımının 2'ye bölümünden kalanın 0 olduğunu, $n \bmod 2$ üzerinden durumlara ayırarak ispatlayın.
:::
