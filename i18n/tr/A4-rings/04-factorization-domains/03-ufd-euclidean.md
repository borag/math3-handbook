---
title: Öklid bölgeleri
source: content/A4-rings/04-factorization-domains/03-ufd-euclidean.md
source_hash: "4c9abe0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, $\mathbb{Z}$ içinde tek türlü çarpanlamayı kalanlı bölmeden ispatladı: bölme Öklid algoritmasını verir, algoritma Bézout özdeşliğini verir, Bézout da Öklid lemmasını verir. A2 aynı zinciri $F[x]$ içinde, mutlak değerin yerine dereceyi koyarak izledi. Bu kısım, iki ispatın da kullandığı özelliğe ad verir.

## Tanım

::: definition def:ufd-euclidean (Öklid bölgesi)
Bir $R$ tamlık bölgesi, aşağıdaki özelliği sağlayan bir $\delta : R \setminus \{0\} \to \{0, 1, 2, \dots\}$ fonksiyonuyla birlikte verilmişse $R$'ye **Öklid bölgesi** (Euclidean domain), $\delta$'ya da bir **Öklid fonksiyonu** (Euclidean function) denir. Özellik şudur: $R$ içindeki, $b \neq 0$ olan her $a$ ve $b$ için $R$ içinde öyle $q$ ve $r$ vardır ki
$$ a = qb + r , \qquad r = 0 \text{ ya da } \delta(r) < \delta(b) . $$
:::

::: lean def:ufd-euclidean
:::

$q$ elemanı bölmenin bir bölümü, $r$ de bir kalanıdır. Bunların tek olması gerekmez ve aşağıdaki ispatlar hiçbir yerde teklik istemez.

::: example ex:ufd-euclidean (Üç Öklid bölgesi)
1. $\delta(n) = \lvert n \rvert$ ile $\mathbb{Z}$, @thm:division-algorithm gereğince.
2. $\delta(f) = \deg f$ ile bir $F$ cismi üzerinde $F[x]$, kalanlı bölme gereğince (@prop:minp-division).
3. $\delta(a) = 0$ ile her $F$ cismi: tam bölün, $q = ab^{-1}$ ve $r = 0$ alın.
:::

Yeni örnek, $\delta$ olarak $N(a + bi) = a^2 + b^2$ normunu kullanan Gauss tam sayıları halkasıdır. Norm, $\lvert z \rvert^2$ yani düzlemde $0$ ile $z$ arasındaki uzaklığın karesidir.

::: proposition prop:ufd-gaussian-euclidean (Gauss tam sayıları Öklid bölgesidir)
$b \neq 0$ olan her $a$ ve $b \in \mathbb{Z}[i]$ için $\mathbb{Z}[i]$ içinde öyle $q$ ve $r$ vardır ki $a = qb + r$ ve $N(r) \leq \tfrac12 N(b)$ olur. Demek ki $\mathbb{Z}[i]$, Öklid fonksiyonu norm olan bir Öklid bölgesidir.
:::

::: proof
$\mathbb{C}$ içinde $a/b = x + yi$ oranını hesaplayın. $x$ ve $y$ kısımları rasyonel sayılardır. $\lvert x - m \rvert \leq \tfrac12$ ve $\lvert y - n \rvert \leq \tfrac12$ olacak biçimde $m$ ve $n$ tam sayılarını seçin ve $q = m + ni$ alın. O zaman $r = a - qb$ elemanı $\mathbb{Z}[i]$ içindedir ve
$$ N(r) = \lvert b \rvert^2 \, \Bigl\lvert \frac ab - q \Bigr\rvert^2 \leq N(b) \Bigl( \frac14 + \frac14 \Bigr) = \frac12 N(b) . $$
:::

::: lean prop:ufd-gaussian-euclidean
:::

Sözle söylersek: $q$, $a/b$'ye en yakın kafes noktasıdır ve kalan, hatanın $b$ ile çarpımıdır. Hata, $q$ çevresindeki kenarı 1 olan bir karenin içinde kalır, bu yüzden uzunluğu en çok $\sqrt 2 / 2$'dir (@fig:ufd-division-gaussian).

::: figure fig:ufd-division-gaussian {fig=a4-ufd-division-gaussian width=0.9}
$a = 11 + 3i$ sayısının $b = 1 + 8i$ sayısına bölünmesi. Solda: düzlemde $a/b \approx 0.54 - 1.31i$ oranı ve en yakın kafes noktası $q = 1 - i$. Boyalı karenin her noktasının $q$'ya uzaklığı en çok $\sqrt 2/2$'dir. Sağda: $\lvert b \rvert / \sqrt 2$ yarıçaplı diskin içindeki $r = a - qb = 2 - 4i$ kalanı, $N(r) = 20 \leq 65/2$.
:::

## Kodla bölme

`examples/A4/gaussint` Go paketi bir Gauss tam sayısını iki `int64` koordinatıyla saklar. $a/b$ oranını kesin olarak hesaplamak için eşlenikle çarpar: $a/b = a\bar b / N(b)$ ve $a\bar b$ bir $x + yi$ Gauss tam sayısıdır. $x/N(b)$ ve $y/N(b)$ sayılarının yuvarlanması yalnızca tam sayı aritmetiği kullanır.

::: algorithm alg:ufd-gaussian-divmod (Z[i] içinde kalanlı bölme)
1. $n = N(b)$ ve $x + yi = a \bar b$ olsun
2. $m$, $x/n$'ye en yakın tam sayı; $k$, $y/n$'ye en yakın tam sayı olsun
3. $q = m + ki$ ve $r = a - qb$ alın
4. $q$ ve $r$'yi döndürün
:::

```go file=examples/A4/gaussint/gaussint.go region=divmod
n := b.Norm()
x := a.Mul(b.Conj())                        // a/b = x/n
q = Int{nearest(x.Re, n), nearest(x.Im, n)} // round each coordinate
r = a.Sub(q.Mul(b))                         // N(r) <= N(b)/2
```

`nearest(x, n)` yardımcı fonksiyonu, $x/n$'ye en yakın tam sayı olan $\lfloor (2x + n)/(2n) \rfloor$ değerini döndürür. Paketin testleri, yirmi bin rastgele çift için $a = qb + r$ ve $2N(r) \leq N(b)$ koşullarını kontrol eder.

## Öklid algoritması

F1'in Öklid algoritması her Öklid bölgesinde çalışır. $a$'yı $b$'ye bölün, sonra $b$'yi kalana bölün ve böyle sürdürün. Kalanlardaki $\delta$ değerleri doğal sayıların kesin azalan bir dizisini oluşturur, bu yüzden kalanlardan biri $0$ olur.

::: proposition prop:ufd-euclid-gcd (Öklid bölgesinde Öklid algoritması)
$R$ bir Öklid bölgesi, $a$ ve $b$ de $R$'nin en az biri sıfırdan farklı olan iki elemanı olsun. O zaman Öklid algoritmasının sıfırdan farklı son kalanı $d$, $a$ ve $b$'nin bir en büyük ortak böleni olur ve $R$ içinde $sa + tb = d$ olacak biçimde $s$ ve $t$ vardır.
:::

::: proof
@thm:euclid-algorithm ispatı kelimesi kelimesine uygulanır. $a = qb + r$ ise $a$ ve $b$'nin ortak bölenleri, $b$ ve $r$'nin ortak bölenleridir. Böylece algoritmanın bütün çiftlerinin ortak bölenleri aynıdır ve son çift $(d, 0)$'dır; bunun ortak bölenleri $d$'nin bölenleridir. Demek ki $d$ bir ortak bölendir ve her ortak bölen $d$'yi böler. $s$ ve $t$ için, @thm:bezout içindeki gibi algoritma boyunca tümevarımla her kalan, $a$'nın bir elemanla çarpımı ile $b$'nin bir elemanla çarpımının toplamıdır.
:::

::: lean prop:ufd-euclid-gcd
:::

::: example ex:ufd-euclid-gaussian (Z[i] içinde bir en büyük ortak bölen)
$\gcd(11 + 3i, 1 + 8i)$ değerini buluruz. Normlar 130 ve 65'tir.
$$ \begin{aligned} 11 + 3i &= (1 - i)(1 + 8i) + (2 - 4i), & N(2 - 4i) &= 20, \\ 1 + 8i &= (-1 + i)(2 - 4i) + (-1 + 2i), & N(-1 + 2i) &= 5, \\ 2 - 4i &= (-2)(-1 + 2i) + 0 . \end{aligned} $$
Sıfırdan farklı son kalan $-1 + 2i$'dir ve birinci çeyrek düzlemdeki ilişkili elemanı $-i(-1 + 2i) = 2 + i$'dir. Geriye doğru yerine koyma şunu verir:
$$ (1 - i)(11 + 3i) + (1 + 2i)(1 + 8i) = -1 + 2i . $$
Demek ki $\gcd(11 + 3i, 1 + 8i) = 2 + i$ ve $-i$ ile çarpmak $2 + i$ için Bézout özdeşliğini verir. @fig:ufd-euclid-gaussian adımları gösteriyor.
:::

::: figure fig:ufd-euclid-gaussian {fig=a4-ufd-euclid-gaussian width=0.9}
$11 + 3i$ ve $1 + 8i$ için Öklid algoritması düzlemde. Noktalar $11 + 3i$, $1 + 8i$, $2 - 4i$ ve $-1 + 2i$ kalanlarıdır ve her biri bir sonrakine bağlanmıştır. Bu noktalardan geçen çemberlerin yarıçapları $\sqrt{130}$, $\sqrt{65}$, $\sqrt{20}$ ve $\sqrt 5$'tir, yani normlar her adımda düşer.
:::

::: algorithm alg:ufd-gaussian-gcd (Z[i] içinde genişletilmiş Öklid algoritması)
1. $(r_0, s_0, t_0) = (a, 1, 0)$ ve $(r_1, s_1, t_1) = (b, 0, 1)$ alın
2. $r_1 \neq 0$ iken
3. | @alg:ufd-gaussian-divmod ile $r_0$'ı $r_1$'e bölün ve $q$ ile $r$'yi bulun
4. | $(r_0, r_1)$ yerine $(r_1, r)$, $(s_0, s_1)$ yerine $(s_1, s_0 - qs_1)$ ve $(t_0, t_1)$ yerine $(t_1, t_0 - qt_1)$ koyun
5. $r_0$, $s_0$ ve $t_0$'ı, $r_0$'ı birinci çeyrek düzleme taşıyan tersinir elemanla çarpın
6. $d = r_0$, $s = s_0$ ve $t = t_0$ değerlerini döndürün
:::

```go file=examples/A4/gaussint/gaussint.go region=extgcd
r0, s0, t0 := a, One, Int{}
r1, s1, t1 := b, Int{}, One
for !r1.IsZero() {
    q, r := DivMod(r0, r1) // N(r) < N(r1), so the loop ends
    r0, r1 = r1, r
    s0, s1 = s1, s0.Sub(q.Mul(s1))
    t0, t1 = t1, t0.Sub(q.Mul(t1))
}
```

Her turda $r_0 = s_0 a + t_0 b$ ve $r_1 = s_1 a + t_1 b$ olur, bu yüzden sonunda $sa + tb = d$ elde edilir. @prop:ufd-gaussian-euclidean gereğince kalanın normu, bölenin normunun en çok yarısıdır. Bu yüzden döngü en çok yaklaşık $\log_2 N(b) + 1$ kez çalışır; F1'in Öklid algoritması da en çok yaklaşık $2\log_2 b$ kez çalışır (@prop:div-euclid-halving).

::: check chk:ufd-euclidean
1. $7 + 5i$ sayısını $2 + 3i$ sayısına kalanlı bölün ve kalanın normunun en çok $13/2$ olduğunu kontrol edin.
2. $\mathbb{Z}[i]$ içinde $\gcd(5, 3 + i)$ değerini bulun.
3. $\mathbb{Z}[i]$ içinde bir bölmenin kalanı tek midir? $a = 1$ ve $b = 2$ ile deneyin.
4. Bir Öklid bölgesinde, $\delta$ değeri en küçük olan $b \neq 0$ elemanlarının tersinir eleman olduğunu gösterin.
:::
