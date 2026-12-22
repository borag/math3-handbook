---
title: Cebir
source: content/F4-formal-mathematics/07-automation/03-auto-algebra.md
source_hash: "9b339ff2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(a + b)^2$ ifadesini elle açmak için dağılma özelliğini, değişme özelliğini ve benzer terimlerin toplanmasını kullanırsınız. `ring` taktiği bunu değişmeli bir halkadaki her ifade için yapar. Bu kısım `ring` taktiğinin nasıl çalıştığını açıklar ve ayrıca cisimler, hipotezlerin doğrusal bileşimleri ve gruplar için olan taktikleri verir.

## ring

```lean
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
example (a b : ℝ) : (a + b) * (a - b) = a ^ 2 - b ^ 2 := by ring
example (a b : ℕ) : (a + b) ^ 3 = a ^ 3 + 3 * a ^ 2 * b + 3 * a * b ^ 2 + b ^ 3 := by ring
example {R : Type*} [CommRing R] (a b : R) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
```

`ring`, her değişmeli halkada ve çıkarmanın olmadığı `ℕ` gibi her değişmeli yarı halkada çalışır. Denklem yanlış olduğunda `ring` başarısız olur ve iki tarafın normal biçimlerini gösterir:

```text
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + b ^ 2 := by ring
Try this:
  [apply] ring_nf

  The `ring` tactic failed to close the goal. Use `ring_nf` to obtain a normal form.

  Note that `ring` works primarily in *commutative* rings. If you have a noncommutative ring, abelian group or module, consider using `noncomm_ring`, `abel` or `module` instead.
error: unsolved goals
a b : ℝ
⊢ a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2
```

Sol taraftan, sağ tarafta bulunmayan $2ab$ terimini okursunuz. `ring_nf` taktiği hedefi ya da `ring_nf at h` ile bir hipotezi bu normal biçime getirir ve orada bırakır.

## Bir polinomun normal biçimi

Değişkenlerden, tam sayılardan, `+`, `-`, `*` işlemlerinden ve sabit üslü kuvvetlerden oluşan her ifade, tek terimlilerin toplamına eşittir. Tek terimli, bir katsayının değişkenlerin bir çarpımıyla çarpımıdır. Her çarpımı dağılma özelliğiyle açın, her tek terimlinin değişkenlerini sabit bir sıraya dizin ve eşit tek terimlilerin katsayılarını toplayın. Katsayısı $0$ olan tek terimlileri silin ve tek terimlileri de sabit bir sıraya dizin. Sonuç normal biçimdir ve @fig:auto-ring-normal bunu iki ifade için gösterir.

::: figure fig:auto-ring-normal {fig=f4-auto-ring-normal width=1.0}
Normal biçimi aynı olan iki ifade. Her taraf tek terimlilere açılır, tek terimliler sıralanır ve eşit tek terimliler toplanır. İki taraf da $a^2 + 2ab + b^2$ verir, bu yüzden her değişmeli halkada eşittirler.
:::

::: proposition prop:auto-ring-normal-form (Normal biçimle eşitlik) {lean="none: a statement about all commutative rings at once, proved with the polynomial ring"}
$e_1$ ve $e_2$, $x_1, \dots, x_n$ değişkenlerinden, tam sayılardan, toplamadan, çıkarmadan, çarpmadan ve sabit üslü kuvvetlerden oluşan ifadeler olsun. O zaman $e_1 = e_2$ eşitliği, ancak ve ancak $e_1$ ile $e_2$'nin normal biçimleri aynı ise her değişmeli halkada değişkenlerin bütün değerleri için geçerlidir.
:::

::: proof
Normal biçimi hesaplayan her adım, değişmeli bir halkanın bir aksiyomunu kullanır: dağılma özelliği, birleşme özelliği, değişme özelliği ya da $0$ ile $1$ için kurallar. Bu yüzden her değişmeli halkada, her ifade değişkenlerin bütün değerleri için kendi normal biçimine eşittir. $e_1$ ile $e_2$'nin normal biçimleri aynıysa, her değişmeli halkada $e_1 = e_2$ olur.

Karşıtı için, tam sayı katsayılı polinomların $\mathbb{Z}[x_1, \dots, x_n]$ halkasını alın ve her değişkene $x_i$'nin kendisini değer olarak verin. Bir polinom, tam sayı katsayılı tek terimlilerin sonlu bir toplamıdır ve iki polinom ancak ve ancak her tek terimlide katsayıları aynı ise eşittir. Bir normal biçim, sabit bir sırayla yazılmış böyle bir toplamdır. Bu yüzden $e_1$ ile $e_2$'nin normal biçimleri farklıysa, $e_1$ ile $e_2$ farklı polinomlardır ve $e_1 = e_2$ bu halkada geçerli olmaz.
:::

Yani `ring`, değişmeli halkaların denklemleri için bir karar yöntemidir (@def:auto-decision-procedure). İki normal biçimi hesaplar ve bunlar aynıysa, her tarafın ortak biçime eşit olduğunu gösteren bir ispat kurar. Sonra çekirdek bu ispatı denetler. Normal biçim, `ring` taktiğinin neyi ispatlamadığını da açıklar:

- `ZMod 3` içinde $a^3 = a$ denklemi her $a$ için geçerlidir ama her değişmeli halkada geçerli değildir, bu yüzden `ring` bunda başarısız olur.
- Değişmeli olmayan bir halkada $(a + b)^2 = a^2 + ab + ba + b^2$ olur ve `ring` değişmeli biçimde başarısız olur. `noncomm_ring` taktiği bu tür halkaları ele alır.
- Bir cisimde `ring`, $x^{-1}$ ifadesini hemen hemen yeni bir değişken gibi ele alır. $x \cdot x^{-1} = 1$ denkleminde başarısız olur, çünkü bunun için $x \ne 0$ gerekir.

## Bir program

`examples/F4/ringnf` programı normal biçimleri tam sayılar üzerinde hesaplar. Bir tek terimli, değişkenlerinin tekrarlarıyla birlikte sıralı listesidir, örneğin $a^2 b$ için `a*a*b`. Bir polinom, tek terimlileri sıfır olmayan katsayılara gönderen bir fonksiyondur.

::: algorithm alg:auto-ring-normal-form (Bir polinom ifadesinin normal biçimi)
1. girdi: bir $e$ ifadesi
2. $e$ bir $c$ tam sayısı ise $\{1 \mapsto c\}$ polinomunu, $c = 0$ ise boş fonksiyonu döndürün
3. $e$ bir $x$ değişkeni ise $\{x \mapsto 1\}$ döndürün
4. $e = e_1 + e_2$ ise $e_1$ ile $e_2$'nin biçimlerinin katsayılarını her tek terimlide toplayın ve sıfırları silin
5. $e = e_1 \cdot e_2$ ise $e_1$'in biçiminin her $c_1 m_1$ terimi ve $e_2$'nin biçiminin her $c_2 m_2$ terimi için:
6. | $m$, $m_1$ ile $m_2$'nin değişkenlerinin sıralı listesi olsun
7. | $c_1 c_2$'yi $m$'deki katsayıya ekleyin ve sıfır olursa silin
8. $e = e_1^k$ ise $e_1$'in biçiminin $k$ kopyasını çarpın
9. $e = -e_1$ ya da $e = e_1 - e_2$ ise gereken yerlerde katsayıların işaretini değiştirin ve toplayın
:::

6\. satır, değişme özelliğinin kullanıldığı tek yerdir: bir çarpımın değişkenleri sıralanır. Go ile:

```go file=examples/F4/ringnf/ringnf.go region=mul
// Mul returns p * q. The product of two monomials joins their lists of
// variables and sorts the result; this is where commutativity is used.
func Mul(p, q Poly) Poly {
    r := Poly{}
    for k1, c1 := range p {
        for k2, c2 := range q {
            var vs []string
            if k1 != "" {
                vs = append(vs, strings.Split(k1, "*")...)
            }
            if k2 != "" {
                vs = append(vs, strings.Split(k2, "*")...)
            }
            sort.Strings(vs)
            r.addTerm(Mono(vs).key(), new(big.Int).Mul(c1, c2))
        }
    }
    return r
}
```

`String` metodu tek terimlileri derece sırasıyla yazar, bu yüzden biçimleri karşılaştırmak kolaydır. Testler şunları denetler: $(a + b)(a - b) + b^2$ ifadesi `a^2` verir, $(a + b + c)^4$ ile $(c + b + a)^4$ aynı biçimi verir, $(a - b)^2$ ile $(b - a)^2 + 1$ farklı biçimler verir. $(a + b + c)^6$ ifadesinin biçiminde 28 tek terimli vardır ve $a^2 b^2 c^2$ katsayısı 90'dır. Bu sayı, altı çarpandan hangi ikisinin $a$, kalanlardan hangi ikisinin $b$ vereceğini seçme yollarının sayısıdır.

Mathlib'in `ring` taktiği aynı biçimde çalışır. Normal biçimi, atomların kuvvetlerinin çarpımlarının toplamıdır ve katsayıları sayı terimleridir. Burada atom, halka işlemleriyle kurulmamış bir alt terimdir. Aynı anda her adımın ispatını da üretir. Büyüklüğü $s$ olan bir biçim, $s$ ile büyüyen bir zamana mal olur ve Kısım 7.6 bunu ölçer.

## Cisimler

Bir cisimde $x \ne 0$ hipotezi, bir paydadan kurtulmanızı sağlar. `field_simp` taktiği, sıfır olmadığını ispatlayabildiği paydalarla çarparak paydalardan kurtulur ve bölme içermeyen bir denklem bırakır:

```lean
example (x : ℝ) (hx : x ≠ 0) : (x ^ 2 + x) / x = x + 1 := by field_simp
example (a b c d : ℝ) (hb : b ≠ 0) (hd : d ≠ 0) :
    a / b + c / d = (a * d + b * c) / (b * d) := by field_simp
```

Burada `field_simp` hedefleri kendisi kapatır. Bölme içermeyen bir denklem bıraktığında, ardından `ring` yazın. `hx` olmadan `field_simp`, $x$ paydasından kurtulamaz ve hedefi `x * (x + 1) / x = x + 1` olarak bırakır.

## Hipotezlerin doğrusal bileşimleri

$x + y = 3$ ve $x - y = 1$ denklemlerinden $x = 2$ bulursunuz: denklemleri toplayın ve 2'ye bölün. `linear_combination` taktiği bu bileşimi alır ve gerisini `ring` ile denetler:

```lean
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination (h1 + h2) / 2
```

Daha kesin söylersek, $e$ bir $a = b$ ispatıysa ve $l - r - (a - b) = 0$ eşitliği `ring` ile geçerliyse, `linear_combination e` taktiği $l = r$ hedefini ispatlar. Katsayılar yalnızca sayılar değil, herhangi bir ifade olabilir. $xy = 1$ ve $x = 2$ denklemlerinden, ikinci denklem üzerindeki $y$ katsayısıyla $y = 1/2$ bulursunuz:

```lean
example (x y : ℝ) (h : x * y = 1) (hx : x = 2) : y = 1 / 2 := by
  linear_combination (h - y * hx) / 2
```

Burada $(xy - 1) - y(x - 2) = 2y - 1$ olur ve yarısı $y - 1/2$'dir. Yanlış bir bileşimle `linear_combination`, `ring` taktiğinin neyi kapatamadığını gösterir:

```text
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination h1 + h2
error: ring failed, ring expressions not equal
x y : ℝ
h1 : x + y = 3
h2 : x - y = 1
⊢ 2 - x = 0
```

Kalan $x - 2 - (2x - 4) = 2 - x$ olur ve bu $0$ değildir: katsayı $1/2$ olmalıdır. Katsayıları, A1 Bölüm 2'deki yok etme işleminde olduğu gibi elle bulursunuz ve `ring` onları denetler.

## Gruplar

`abel` taktiği değişmeli toplamsal gruplardaki denklemleri, `group` taktiği ise bir grubun aksiyomlarından çıkan denklemleri ispatlar:

```lean
example {G : Type*} [AddCommGroup G] (a b c : G) : a + b - (c + a) = b - c := by abel
example {G : Type*} [Group G] (a b : G) : a * b * b⁻¹ * a⁻¹ = 1 := by group
```

Değişmeli olmayan bir grupta $a b a^{-1} b^{-1} = 1$ genel olarak yanlıştır ve `group` hedefi `a * b * a ^ (-1) * b ^ (-1) = 1` olarak bırakır. Bu doğrudur: hedef, A3'teki komütatördür ve yalnızca $a$ ile $b$ değişmeli olduğunda $1$ olur.

::: check chk:auto-algebra
1. `ring`, `ZMod 2` içinde $(a + b)^2 = a^2 + 2ab + b^2$ eşitliğini ispatlar mı? Orada doğru olan $(a + b)^2 = a^2 + b^2$ eşitliğini ispatlar mı?
2. $2x + y = 3$ ve $x + y = 2$ denklemlerinden $x = 1$ sonucunu ispatlayan `linear_combination` katsayılarını bulun.
3. `field_simp` neden $x \ne 0$ hipotezine ihtiyaç duyar ve neden bunu hedefin içinde kendisi bulamaz?
:::
