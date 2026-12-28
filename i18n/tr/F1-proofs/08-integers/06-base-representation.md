---
title: b tabanında gösterim
source: content/F1-proofs/08-integers/06-base-representation.md
source_hash: "7887eb28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2026 yazdığınızda iki binlik, sıfır yüzlük, iki onluk ve altı birlik demek istersiniz:
$$ 2026 = 2 \cdot 10^3 + 0 \cdot 10^2 + 2 \cdot 10 + 6 . $$
Her basamak $0, 1, \dots, 9$ sayılarından biridir ve yeri, 10'un hangi kuvvetini saydığını söyler. Bu fikirde 10 sayısına hiç gerek yoktur. Bir bilgisayar 2'nin kuvvetlerini ve yalnızca 0 ile 1 basamaklarını kullanır. Bir saat dakika ve saniye için 60 kullanır. Bu kısım, her $b \geq 2$ tabanının işe yaradığını ve basamakların tek olduğunu ispatlar. Araç, bölme algoritmasıdır.

## b tabanında basamaklar

::: definition def:base-representation (b tabanında gösterim)
$b \geq 2$ bir tam sayı ve $n \geq 1$ olsun. $n$ sayısının $b$ tabanında bir **taban gösterimi** (base representation)
$$ n = d_k b^k + d_{k-1} b^{k-1} + \dots + d_1 b + d_0 $$
biçiminde bir denklemdir. Burada $d_i$ tam sayılarına basamak denir ve her $i$ için $0 \leq d_i < b$ ile $d_k \neq 0$ sağlanır. $n = (d_k d_{k-1} \dots d_0)_b$ yazarız.
:::

::: lean def:base-representation
:::

$d_k \neq 0$ koşulu baştaki sıfırları dışarıda bırakır. Baştaki sıfırlar basamakları tek olmaktan çıkarırdı. 10 tabanında alt indisi atar ve 2026 yazarız. 2 tabanında basamaklar 0 ve 1'dir, yani bitlerdir. @fig:base-two-blocks içindeki resim, 13'ün 2 tabanındaki yazılışını gösteriyor: 8, 4, 2 ve 1'lik bloklardan 8, 4 ve 1 kullanılır, yani $13 = (1101)_2$.

::: figure fig:base-two-blocks {fig=f1-base-two-blocks width=0.6}
On üç sayısı 2 tabanında. Blokların kareleri $2^3 = 8$, $2^2 = 4$, 2 ve 1 tanedir. Kesikli blok kullanılmaz. Soldan basamaklar 1, 1, 0 ve 1'dir, yani $13 = 1 \cdot 8 + 1 \cdot 4 + 0 \cdot 2 + 1 \cdot 1 = (1101)_2$.
:::

Basamakları nasıl buluruz? Sonuncusuna bakın. Toplamdaki $d_0$ dışındaki bütün terimler $b$'nin katıdır:
$$ n = (d_k b^{k-1} + \dots + d_1) \, b + d_0 , \qquad 0 \leq d_0 < b . $$
Bu, $n$ sayısının $b$'ye bölünmesidir. Bu yüzden @thm:division-algorithm gereğince son basamak $d_0$, $n \bmod b$ kalanıdır ve bölüm, son basamağı atılmış $(d_k \dots d_1)_b$ sayısıdır. $d_1$'i bulmak için bölümü yine $b$'ye bölün ve bölüm 0 olana kadar böyle sürdürün.

::: example ex:div-to-base (Taban değiştirme)
1. 13 sayısı 2 tabanında: $13 = 6 \cdot 2 + 1$, $6 = 3 \cdot 2 + 0$, $3 = 1 \cdot 2 + 1$, $1 = 0 \cdot 2 + 1$. Kalanlar sondan ele alınınca $13 = (1101)_2$ olur.
2. 100 sayısı 3 tabanında: $100 = 33 \cdot 3 + 1$, $33 = 11 \cdot 3 + 0$, $11 = 3 \cdot 3 + 2$, $3 = 1 \cdot 3 + 0$, $1 = 0 \cdot 3 + 1$. Demek ki $100 = (10201)_3$. Kontrol edin: $81 + 0 + 18 + 0 + 1 = 100$.
3. 255 sayısı 16 tabanında; 0'dan 15'e kadar basamaklar $0, \dots, 9, A, \dots, F$ olsun: $255 = 15 \cdot 16 + 15$, yani $255 = (FF)_{16}$.
4. 1000 sayısı 7 tabanında: $1000 = 142 \cdot 7 + 6$, $142 = 20 \cdot 7 + 2$, $20 = 2 \cdot 7 + 6$, $2 = 0 \cdot 7 + 2$. Demek ki $1000 = (2626)_7$.
:::

::: algorithm alg:to-base (b tabanında basamaklar)
1. girdi: $n \in \mathbb{N}$ ve bir $b \geq 2$ tabanı
2. $d_0 = n \bmod b$ olsun, $n$ yerine $n$'nin $b$'ye bölümünden çıkan bölümü koyun ve $i = 0$ olsun
3. $n \neq 0$ olduğu sürece:
4. | $i = i + 1$ ve $d_i = n \bmod b$ olsun, $n$ yerine $n$'nin $b$'ye bölümünden çıkan bölümü koyun
5. $d_i, d_{i-1}, \dots, d_0$ basamaklarını döndürün
:::

::: lean alg:to-base
:::

Go dilindeki `ToBase` fonksiyonu algoritmayı izler. Basamakları sağdan toplar ve sonda ters çevirir.

```go file=examples/F1/base/base.go region=to-base
digits := []uint64{n % b}
for n >= b {
    n /= b
    digits = append(digits, n%b) // the next digit, from the right
}
// reverse, so that the most significant digit comes first
for i, j := 0, len(digits)-1; i < j; i, j = i+1, j-1 {
    digits[i], digits[j] = digits[j], digits[i]
}
return digits
```

Basamaklardan sayıya giden öbür yön Horner kuralıdır. Basamakları soldan okuyun. 0 ile başlayın ve her basamak için $b$ ile çarpıp basamağı ekleyin. $(1101)_2$ için bu, $0 \to 1 \to 3 \to 6 \to 13$ verir. Kural, $k + 1$ basamak için $k$ çarpma kullanır ve $b$'nin kuvvetlerine ihtiyaç duymaz.

```go file=examples/F1/base/base.go region=from-base
var n uint64
for _, d := range digits {
    n = n*b + d // shift one place left, then add the digit
}
return n
```

## Varlık ve teklik

Bölüm 7, her $n \geq 1$ sayısının 2'nin farklı kuvvetlerinin toplamı olduğunu ispatladı (@ex:ind-powers-of-two). Bu, 2 tabanındaki gösterimin varlığıdır. İşte her taban için teoremin tamamı.

::: proposition prop:base-representation-unique (Taban gösterimi)
$b \geq 2$ olsun. Her $n \geq 1$ tam sayısının $b$ tabanında tek bir taban gösterimi vardır.
:::

::: proof
$n$ üzerinde, $n = 1$'den başlayarak güçlü tümevarım kullanırız (@thm:strong-induction). $P(n)$, “$n$ sayısının $b$ tabanında tek bir gösterimi vardır” önermesi olsun.

$n \geq 1$ olsun ve $1 \leq m < n$ olan her $m$ için $P(m)$'yi varsayalım. Bölelim: $n = qb + r$ ve $0 \leq r < b$. $b \geq 2$ olduğundan $0 \leq q \leq n/2 < n$ olur.

Varlık. $q = 0$ ise $n = r$ ve $1 \leq r < b$ olur. $n = (r)_b$ tek basamaklı bir gösterimdir. $q \geq 1$ ise tümevarım hipotezinden $q = (e_j \dots e_0)_b$ olur ve şu eşitlik elde edilir:
$$ n = qb + r = e_j b^{j+1} + \dots + e_0 b + r , $$
$0 \leq r < b$ ve $e_j \neq 0$ olduğundan bu, bir $n = (e_j \dots e_0 r)_b$ gösterimidir.

Teklik. $n = (d_k \dots d_0)_b$ herhangi bir gösterim olsun. Teoremin üstünde gördüğümüz gibi $n = (d_k b^{k-1} + \dots + d_1) b + d_0$ ve $0 \leq d_0 < b$ olur. @thm:division-algorithm teoremindeki teklik gereğince $d_0 = r$ ve $d_k b^{k-1} + \dots + d_1 = q$ bulunur. $k = 0$ ise $q = 0$ olur. $k \geq 1$ ise $q = (d_k \dots d_1)_b$, $q$ için bir gösterimdir, bu yüzden $q \geq 1$ olur. Tümevarım hipotezine göre $q$'nun tek bir gösterimi vardır, dolayısıyla $d_k, \dots, d_1$ basamakları $q$ tarafından belirlenir. İki durumda da bütün basamaklar $n$ tarafından belirlenir, yani $n$'nin tek bir gösterimi vardır.
:::

::: lean prop:base-representation-unique
:::

İspatta ayrı bir başlangıç adımı yoktur. $n = 1$ ya da $b$'den küçük herhangi bir $n$ için tümevarım hipotezi kullanılmaz: bölüm 0'dır ve akıl yürütme doğrudan işler.

Bir sonuç, basamak sayısının hesabıdır. $n$ sayısı $b$ tabanında ancak ve ancak $b^k \leq n < b^{k+1}$ ise $k + 1$ basamaklıdır. $k + 1$ basamaklı en büyük sayı, geometrik toplama göre (@prop:finite-geometric-sum) $(b - 1)(b^k + \dots + b + 1) = b^{k+1} - 1$ ve en küçüğü $(10 \dots 0)_b = b^k$ olur. Demek ki 30 ondalık basamaklı bir sayı yaklaşık $30 / \log_{10} 2 \approx 100$ ikili basamağa sahiptir. $k$ basamaklı sayılar üzerinde Öklid algoritması, @prop:div-euclid-halving gereğince en çok yaklaşık $2 \log_2 10 \cdot k < 7k$ bölme yapar: maliyeti sayıların büyüklüğüyle değil, basamak sayısıyla artar.

::: example ex:div-parity-last-digit (Bölünebilirliği basamaklardan okumak)
10 tabanında $n = 10 m + d_0$ olur; burada $m$, son basamağı atılmış sayıdır. $2 \mid 10$ ve $5 \mid 10$ olduğundan, @prop:divides-rules (madde 3) gereğince $n$ sayısı ancak ve ancak $d_0$ 2'ye bölünüyorsa 2'ye bölünür. Aynısı 5 ve 10 için de geçerlidir. 2 tabanında son basamak $n \bmod 2$'dir, bu yüzden $n$ ancak ve ancak son biti 0 ise çifttir. 3, 9 ve 11 için bölünebilme testlerini Bölüm 9 denkliklerle bulur.
:::

::: pitfall pit:div-digit-order
@alg:to-base algoritmasındaki ardışık bölmeler basamakları sağdan üretir: ilk kalan son basamaktır. Kalanları çıktıkları sırayla yazarsanız basamaklar ters çıkar ve $13$ sayısı $(1011)_2 = 11$ olurdu. Ayrıca her basamağın $b$'den küçük olduğunu kontrol edin: “$(132)_3$” 3 tabanında bir gösterim değildir, çünkü 3, 3 tabanında bir basamak değildir.
:::

::: check chk:div-bases
1. 45 sayısını 2 tabanında ve 5 tabanında yazın.
2. $(2101)_3$ ve $(777)_8$ sayılarını Horner kuralıyla 10 tabanına çevirin.
3. $2^{20}$ sayısı 2 tabanında kaç basamaklıdır? 4 tabanında?
:::
