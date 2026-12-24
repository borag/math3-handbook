---
title: Büyüme fonksiyonları
source: content/G17-geometric-group-theory/03-growth/02-grow-functions.md
source_hash: "4e57f888"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:grow-function (Büyüme fonksiyonu)
$S$, $G$'nin sonlu simetrik bir üreteç kümesi olsun. $G$ için $S$'ye göre **grubun büyüme fonksiyonu** (growth function of a group), şu $b \colon \mathbb{N} \to \mathbb{N}$ fonksiyonudur: $b(n)$, $B(n) = \{ g \in G : |g| \leq n \}$ yuvarındaki elemanların sayısıdır. Grubun ya da kümenin belirtilmesi gerekiyorsa $b_G$ ya da $b_S$ yazarız.
:::

$b$ fonksiyonu $S$'ye bağlıdır. $\mathbb{Z}$ için $\{ \pm 1 \}$ kümesi $2n + 1$ verir, $\{ \pm 1, \pm 2 \}$ kümesi ise $4n + 1$ verir. Fonksiyonları, böyle farklar ortadan kalkacak biçimde karşılaştırmak istiyoruz.

::: definition def:grow-type (Büyüme tipi)
$f, g \colon \mathbb{N} \to [0, \infty)$ azalmayan fonksiyonlar olsun. $f \lesssim g$ yazımı, şunu sağlayan bir $C \geq 1$ tam sayısının var olduğu anlamına gelir:
$$ f(n) \leq C \, g(Cn) \qquad \text{bütün şu değerler için: } n \geq 1 . $$ {#eq:grow-type}
$f \lesssim g$ ve $g \lesssim f$ ise $f$ ile $g$ aynı *büyüme tipine* sahiptir.
:::

Bu bağıntı geçişkendir: $f(n) \leq C g(Cn)$ ve $g(n) \leq D h(Dn)$ eşitsizliklerinden $f(n) \leq CD \, h(CDn)$ elde ederiz. $g \geq 1$ olan fonksiyonlar için $f(n) \leq C g(Cn + C) + C$ koşulunu istemek de aynı şeydir, çünkü $C g(Cn + C) + C \leq 2C g(2Cn)$ eşitsizliği $n \geq 1$ için geçerlidir. $n^d$ ve $n^e$ kuvvetlerinin tipleri $d \neq e$ için farklıdır. $2^n$ ve $3^n$ fonksiyonlarının tipi aynıdır, çünkü $3^n \leq 2^{2n}$ olur.

::: pitfall
Dehn fonksiyonları için @def:wmet-dehn-function içinde verilen $\preceq$ bağıntısı fazladan bir doğrusal terime izin verir. Onu büyüme için kullanmayın. Bu terimle $1$ ve $n$ fonksiyonları aynı olur, bu yüzden sonlu bir grup ile $\mathbb{Z}$ aynı büyümeye sahip olurdu.
:::

::: proposition prop:grow-invariant (Büyüme ve kuazi izometriler)
$G$ ve $H$ sonlu üreteçli gruplar olsun.

1. Bir $G \to H$ kuazi izometrik gömmesi varsa $b_G \lesssim b_H$ olur. Dolayısıyla büyüme tipi bir kuazi izometri değişmezidir. Üreteç kümesine bağlı değildir ve sonlu indeksli bir alt grup, grubun büyüme tipine sahiptir.
2. $H$, $G$'nin bir alt grubu ise $b_H \lesssim b_G$ olur.
3. $Q$, $G$'nin bir bölümü ise ve üreteçleri olarak $G$'nin üreteçlerinin görüntüleri alınırsa $b_Q(n) \leq b_G(n)$ olur.
:::

::: proof
*1.* $f \colon G \to H$ gömmesinin sabitleri, $C \geq 1$ olmak üzere $(L, C)$ tam sayıları olsun ve $n \geq 1$ olsun. $g \in B_G(n)$ için $f(1)^{-1} f(g)$ elemanının uzunluğu en çok $Ln + C \leq (L + C)n$ olur. $f(g) = f(g')$ ise @eq:qiso-embedding gereğince $d(g, g') \leq LC$ olur. Dolayısıyla en çok $b_G(LC)$ tane $g$ elemanı aynı görüntüye sahiptir ve şu geçerlidir:
$$ b_G(n) \leq b_G(LC) \cdot b_H((L + C)n) . $$
Öbür iddialar @prop:qiso-inverse ve @prop:qiso-first kullanılarak elde edilir.

*2.* $G$'nin, $H$'nin bir sonlu üreteç kümesini içeren sonlu bir üreteç kümesini alın. O zaman $B_H(n) \subseteq B_G(n)$ olur. Madde 1 gereğince kümelerin seçimi önemli değildir.

*3.* İzdüşüm, $B_G(n)$ yuvarını $B_Q(n)$ üzerine örten olarak gönderir, çünkü görüntülerle yazılan her kelime bir kelimenin görüntüsüdür.
:::

## Büyüme hızı

::: proposition prop:grow-rate (Büyüme hızı)
Bütün $m, n \geq 0$ için $b(m + n) \leq b(m) \, b(n)$ olur. Şu limit
$$ \lim_{n \to \infty} b(n)^{1/n} = \inf_{n \geq 1} b(n)^{1/n} $$ {#eq:grow-rate}
vardır ve en az $1$'dir. Limit, $G$'nin bir sonlu üreteç kümesi için $1$'den büyükse her sonlu üreteç kümesi için $1$'den büyüktür.
:::

::: proof
Uzunluğu en çok $m + n$ olan bir kelimeyi, uzunluğu en çok $m$ olan bir kelimeye ve uzunluğu en çok $n$ olan bir kelimeye ayırın. Böylece $B(m + n) \subseteq B(m) B(n)$ olur ve eşitsizlik buradan çıkar.

$\omega$, @eq:grow-rate içindeki en büyük alt sınır olsun. $b(n) \geq 1$ olduğundan bu sayı en az $1$'dir. $\epsilon > 0$ olsun ve $b(m)^{1/m} < \omega + \epsilon$ olacak biçimde bir $m \geq 1$ seçin. $0 \leq r < m$ olmak üzere $n = qm + r$ yazın. O zaman şu geçerlidir:
$$ b(n) \leq b(m)^q \, b(r) \leq (\omega + \epsilon)^{qm} \, b(m) \leq (\omega + \epsilon)^n \, b(m) , $$
çünkü $\omega + \epsilon > 1$ olur. $b(m)$'nin $n$. dereceden kökü $1$'e gider, bu yüzden bütün büyük $n$ değerleri için $b(n)^{1/n} < \omega + 2\epsilon$ olur. Bu kök aynı zamanda en az $\omega$'dır, dolayısıyla limit $\omega$'dır. $a_{m+n} \leq a_m + a_n$ koşulunu sağlayan diziler için bu akıl yürütme *Fekete lemması*dır; burada $a_n = \log b(n)$ alınır.

$S$ ve $T$, hızları $\omega_S$ ve $\omega_T$ olan iki üreteç kümesi olsun. @prop:wmet-change-generators gereğince öyle bir $C \geq 1$ tam sayısı vardır ki $b_S(n) \leq b_T(Cn)$ eşitsizliği bütün $n$ için geçerlidir. $n$. dereceden kök $\omega_S \leq \omega_T^C$ verir. Dolayısıyla $\omega_S > 1$ ise $\omega_T > 1$ olur.
:::

::: definition def:grow-polynomial (Polinom büyüme)
Sonlu üreteçli bir $G$ grubu için, bütün $n \geq 1$ değerlerinde $b(n) \leq C n^d$ olacak biçimde $C, d \geq 0$ sayıları varsa $G$'ye **polinom büyümeli grup** (group of polynomial growth) denir.
:::

::: definition def:grow-exponential (Üstel büyüme)
Sonlu üreteçli bir $G$ grubu için @prop:grow-rate içindeki $\omega$ limiti $1$'den büyükse $G$'ye **üstel büyümeli grup** (group of exponential growth) denir. $\omega = 1$ ise grup *üstel altı büyümeye* sahiptir.
:::

@prop:grow-invariant ve @prop:grow-rate gereğince her iki özellik de $S$'ye bağlı değildir. $\omega$ sayısı ise bağlıdır. $\omega > 1$ ise bütün $n$ için $b(n) \geq \omega^n$ olur, çünkü $\omega$ bir en büyük alt sınırdır. Hiçbir grup üstel bir fonksiyondan daha hızlı büyümez, çünkü $b(n) \leq b(1)^n$ olur. Polinom büyümeli bir grup üstel altı büyümeye sahiptir. İkisinin arasında bir şey olup olmadığı, @sec:grow-intermediate kısmının sorusudur.

::: example ex:grow-first-groups (Kuvvetler ve üstel fonksiyonlar)
$\mathbb{Z}^2$ içinde $|p| + |q| = k \geq 1$ koşulunu sağlayan $4k$ nokta vardır, bu yüzden $b(n) = 1 + 4(1 + \dots + n) = 2n^2 + 2n + 1$ olur. $\mathbb{Z}^k$ için $|p_i| \leq n/k$ koşulunu sağlayan bütün noktalar $B(n)$ içindedir ve $B(n)$'nin bütün noktaları $|p_i| \leq n$ koşulunu sağlar. Dolayısıyla büyüme tipi $n^k$'dir.

$F_2$ serbest grubunda uzunluğu $k \geq 1$ olan $4 \cdot 3^{k-1}$ indirgenmiş kelime vardır, bu yüzden $b(n) = 2 \cdot 3^n - 1$ ve $\omega = 3$ olur. $F_k$ için aynı sayım $\omega = 2k - 1$ verir. Bu, $k$ üreteci ve bunların tersleri olan bir grubun alabileceği en büyük değerdir.
:::

::: example ex:grow-lamplighter (Lambacı grubu)
$L_2$'nin kürelerinde $1, 3, 6, 12, 22, 40, 71, 123, 212$ eleman vardır. Hızın, $\varphi^2 = \varphi + 1$ denkleminin bir kökü olan $\varphi = \frac{1 + \sqrt5}{2} = 1.618$ olduğunu gösteriyoruz. Uzunluk @prop:wmet-lamplighter-length ile bilinmektedir.

*Alt sınır.* $w \geq 0$ ve $A \subseteq \{ 0, 1, \dots, w \}$ olan $(A, w)$ elemanlarını sayın. Bunların uzunluğu $|A| + w$'dir. Dolayısıyla bunlardan uzunluğu $m$ olanların sayısı şudur:
$$ a_m = \sum_{w=0}^{m} \binom{w + 1}{m - w} , \qquad a_0 = 1 , \quad a_1 = 2 , \quad a_2 = 3 , \quad a_3 = 5 . $$
Pascal kuralı, $a_m = a_{m-1} + a_{m-2}$ eşitliğini $m \geq 2$ için verir. Tümevarımla $\varphi^m \leq a_m \leq \varphi^{m+1}$ olur. Dolayısıyla $b(m) \geq a_m \geq \varphi^m$ ve $\omega \geq \varphi$ olur.

*Üst sınır.* $(A, p)$ elemanının uzunluğu $k \leq n$ olsun; $l$ ve $r$, @prop:wmet-lamplighter-length içindeki gibi olsun. $w = r - l$ genişliği $|A| + w \leq k$ koşulunu sağlar. Verilen $l$ ve $p$ için $A - l$ kümesi, saydığımız kümelerden biridir. $l$ için en çok $n + 1$ değer ve $p$ için en çok $2n + 1$ değer vardır, bu yüzden şu geçerlidir:
$$ b(n) \leq (n + 1)(2n + 1) \sum_{m=0}^{n} a_m \leq (2n + 1)^3 \, \varphi^{n+1} . $$
Sağ tarafın $n$. dereceden kökü $\varphi$'ye gider. Dolayısıyla $\omega = \varphi$ olur.
:::

## Küreleri hesaplamak

Bir program, iki kelimenin ne zaman eşit olduğuna karar verebiliyorsa $b(n)$'yi bulabilir. @alg:wmet-ball bütün yuvarı saklar. Büyüme fonksiyonu için daha az belleğe ihtiyacımız vardır.

::: algorithm alg:grow-spheres (Kürelerin büyüklükleri)
*Girdi:* $G$'nin elemanları için bir normal biçim, $s \in S$ için $(g, s) \mapsto gs$ çarpımı ve $n$. *Çıktı:* uzunluğu $0, 1, \dots, n$ olan elemanların sayıları.

1. $S_{-1}$ boş olsun ve $S_0 = \{ 1 \}$ olsun.
2. $k = 1, \dots, n$ için: $S_k$, $g \in S_{k-1}$ ve $s \in S$ olmak üzere $S_{k-1}$ ya da $S_{k-2}$ içinde olmayan bütün $gs$ elemanlarının kümesi olsun.
3. $S_0, \dots, S_n$ kümelerinin büyüklüklerini döndürün.
:::

Algoritma doğrudur, çünkü $S_{k-1}$'e komşu bir elemanın uzunluğu $k - 2$, $k - 1$ ya da $k$'dir. Burada $S$'nin simetrik olmasını kullanırız. Çarpımların sayısı $|S| \, b(n - 1)$'dir.

```go file=examples/G17/growth/growth.go region=spheres
// Spheres returns the numbers of elements of length 0, 1, ..., n. The
// elements are normal forms, and gens contains the inverse of each of its
// elements. The program keeps only the last two spheres.
func Spheres[E comparable](one E, gens []E, mul func(g, s E) E, n int) []int {
    last, sphere := map[E]bool{}, map[E]bool{one: true}
    sizes := []int{1}
    for k := 1; k <= n; k++ {
        next := map[E]bool{}
        for g := range sphere {
            for _, s := range gens {
                if h := mul(g, s); !last[h] && !sphere[h] {
                    next[h] = true
                }
            }
        }
        last, sphere = sphere, next
        sizes = append(sizes, len(next))
    }
    return sizes
}
```

@sec:grow-opening kısmındaki tablonun ilk üç satırını bu programla bulduk. Program $L_2$ için $b(16) = 31762$ verir; burada $b(16)^{1/16} = 1.911$ ve $b(16)/b(15) = 1.651$ olur. Kökler $\varphi$'ye yavaşça iner.

::: check chk:grow-functions
1. $n^2$, $5n^2 + 1$, $n^2 \log(n + 1)$, $2^n$ ve $n^2 2^n$ fonksiyonlarından hangileri aynı büyüme tipine sahiptir?
2. Bir grubun hızı $b(5)^{1/5}$'ten küçük olabilir mi? Büyük olabilir mi?
3. $G$ üstel büyümeye sahip olsun ve $H$ sonlu indeksli bir alt grup olsun. $H$ üstel büyümeye sahip midir?
:::
