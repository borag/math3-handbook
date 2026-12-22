---
title: Bir eğri üzerinde ayrık logaritmalar
source: content/T4-elliptic-curves/07-cryptography/01-eccr-dlp.md
source_hash: "305a16a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

T1, [[diffie-hellman|Diffie-Hellman anahtar değişimini]] bir $p$ asalı modülündeki ilkel kökün kuvvetleri üzerine kurdu. Güvenliği [[discrete-logarithm|ayrık logaritmaya]] dayanır: $g$ ve $g^k$ verilince $k$'yi bulmak. Her sonlu devirli grup aynı problemi verir. Bu kısım, sonlu bir cisim üzerindeki eliptik eğrinin noktalarından oluşan grubu kullanır ve grubu toplamsal yazar.

## Problem

$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun ve $G \in E(\mathbb{F}_q)$ mertebesi $n$ olan bir nokta olsun. $k \mapsto kG$ dönüşümü, $\{0, 1, \dots, n - 1\}$ kümesinden $\langle G \rangle$ devirli alt grubuna giden bir birebir örten fonksiyondur. $g^k$ kuvvetleri $kG$ katlarına, çarpımlar da toplamlara dönüşür.

::: definition def:eccr-dlp (Eliptik eğri ayrık logaritması)
$E$, $\mathbb{F}_q$ sonlu cismi üzerinde bir eliptik eğri olsun, $G \in E(\mathbb{F}_q)$ mertebesi $n$ olan bir nokta olsun ve $Q \in \langle G \rangle$ olsun. $0 \leq k < n$ ve $Q = kG$ olacak şekilde $k$ tam sayısını bulma problemine **eliptik eğri ayrık logaritma problemi** (elliptic curve discrete logarithm problem) denir. Bu $k$'ye $Q$'nun $G$ tabanına göre ayrık logaritması denir.
:::

İleri yönlü dönüşüm hızlıdır: @sec:eccr-scalar, $kG$'yi yaklaşık $2 \log_2 k$ grup işlemiyle hesaplar. Genel bir eğri için bunu $\log n$ cinsinden polinom sürede tersine çeviren bir yöntem bilinmiyor. Var olan yöntemleri @sec:eccr-attacks anlatır.

::: example ex:eccr-f101 ($\mathbb{F}_{101}$ üzerinde bir eğri)
$\mathbb{F}_{101}$ üzerinde $E : y^2 = x^3 + x + 1$ eğrisini ve $G = (8, 4)$ noktasını alın. $8^3 + 8 + 1 = 521 \equiv 16 = 4^2$ olduğu için $G$ bir noktadır. $2G$ için teğetin eğimi $\lambda = (3 \cdot 8^2 + 1)/(2 \cdot 4) = 193/8 \equiv 92/8$'dir. 8'in tersi 38'dir, çünkü $8 \cdot 38 = 304 = 3 \cdot 101 + 1$. Böylece $\lambda = 92 \cdot 38 \equiv 62$ olur ve
$$ x(2G) = 62^2 - 2 \cdot 8 \equiv 91 , \qquad y(2G) = 62(8 - 91) - 4 \equiv 1 . $$
$G$ ve $2G$'den geçen kirişin eğimi $(1 - 4)/(91 - 8) = -3/83 \equiv 17$'dir ve $3G = (89, 33)$ verir. $3G$ noktasındaki teğetin eğimi $29/66 \equiv 54$'tür ve $6G = (11, 38)$ verir.

$G$ noktasının mertebesi 105'tir. Gerçekten $105G = O$ iken $35G$, $21G$ ve $15G$, $O$ değildir. Yani 105, $\#E(\mathbb{F}_{101})$'i böler. Hasse sınırı (@thm:ecff-hasse) $\#E(\mathbb{F}_{101}) \leq 102 + 2\sqrt{101} < 123$ verir, dolayısıyla $\#E(\mathbb{F}_{101}) = 105$ olur ve $G$, grubu üretir.
:::

$G$'nin katları, rastgele görünen bir sırayla 105 noktanın hepsini dolaşır (@fig:eccr-opening). $Q = (64, 66)$ noktası $47G$'dir, ama koordinatlarda bunu söyleyen hiçbir şey yoktur.

## Anahtar değişimi

T1'deki değişim kelimesi kelimesine aktarılır.

::: definition def:eccr-ecdh (Eliptik eğri Diffie-Hellman)
Alice ve Bob, açıkta $\mathbb{F}_q$ üzerinde bir $E$ eğrisi ve mertebesi $n$ olan bir $G$ noktası üzerinde anlaşır. Alice, $1 \leq a < n$ olan gizli bir $a$ tam sayısı seçer ve $A = aG$ gönderir. Bob gizli bir $b$ seçer ve $B = bG$ gönderir. Alice $aB$'yi, Bob $bA$'yı hesaplar. Bu değişime **eliptik eğri Diffie-Hellman** (elliptic curve Diffie-Hellman) denir ve ortak nokta $K = abG$ paylaşılan anahtardır.
:::

İki sonuç aynıdır, çünkü değişmeli bir gruptaki katların kuralları gereğince $aB = a(bG) = (ab)G = b(aG) = bA$. Uygulamada anahtar, $K$'nin $x$ koordinatıdır ve bir özet fonksiyonuna verilir. @fig:eccr-exchange kimin neyi bildiğini gösterir.

::: figure fig:eccr-exchange {fig=t4-eccr-exchange width=0.9}
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde ve $G = (8, 4)$ ile değişim. Alice $a = 6$'yı saklar ve $A = (11, 38)$ gönderir. Bob $b = 11$'i saklar ve $B = (93, 84)$ gönderir. Her biri gelen noktayı sakladığı gizli sayıyla çarpar ve ikisi de $K = 66G = (32, 28)$ bulur. Ortadaki satır, dinleyen birinin gördüklerini sıralar: eğri, $G$, $A$ ve $B$.
:::

::: example ex:eccr-toy-exchange (Elle değişim)
@ex:eccr-f101 içindeki eğride Alice $a = 6$'yı alır ve $A = 6G = (11, 38)$ gönderir. Bob $b = 11$'i alır ve $B = 11G = (93, 84)$ gönderir. Alice, $6B$'yi $6 = 110_2$ basamaklarını izleyerek hesaplar:

1. $2B$: eğim $(3 \cdot 93^2 + 1)/(2 \cdot 84) \equiv 92/67 \equiv 92 \cdot 98 \equiv 27$'dir ve $2B = (38, 88)$.
2. $3B = 2B + B$: eğim $(84 - 88)/(93 - 38) \equiv 97/55 \equiv 97 \cdot 90 \equiv 44$'tür ve $3B = (88, 35)$.
3. $6B = 2(3B)$: eğim $(3 \cdot 88^2 + 1)/70 \equiv 3/70 \equiv 3 \cdot 13 = 39$'dur ve $6B = (32, 28)$.

Bob $11A$'yı hesaplar ve o da $(32, 28)$ bulur. İkisi de $66G$'yi bulmuştur ve hiçbiri ötekinin gizli sayısını öğrenmemiştir.
:::

Dinleyen biri olan Eve, $E$, $G$, $A$ ve $B$'yi görür ve $abG$'yi ister. Ayrık logaritma problemini çözebilirse $A$'dan $a$'yı bulur ve $aB$'yi hesaplar. $A$ ve $B$'den $abG$'yi bulmanın daha hızlı bir yolunun olup olmadığı genel olarak bilinmiyor.

Neden $(\mathbb{Z}/p\mathbb{Z})^\times$ grubundan eğrilere geçilir? $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde elek yöntemleri ayrık logaritmaları alt üstel sürede bulur, bu yüzden $p$ binlerce bitlik olmalıdır. Böyle bir süre, $\log p$'nin her kuvvetinden yavaş ama $p$'nin her kuvvetinden hızlıdır (@eq:eccr-subexp). Miller, elek yönteminin genel bir eğri üzerinde bilinen bir benzerinin olmadığını gözlemledi [@miller1986]. Koblitz de aynı öneriyi bağımsız olarak yaptı [@koblitz1987]. Böylece yaklaşık $2^{256}$ elemanlı bir eğri grubu, çok daha büyük bir çarpımsal grubun güvenliğini sağlar (@sec:eccr-attacks).

`examples/T4/ecc` paketinde değişimin bir oyuncak sürümü vardır. Grubu `Toy`, $p = 2^{61} - 1$ için $\mathbb{F}_p$ üzerinde bir eğridir ve grup mertebesi $2^{61}$ civarında bir asal $N$'dir. Her taraf gizli bir $d$ saklar, $dG$'yi yayımlar ve ötekinin açık anahtarının $d$ katının $x$ koordinatını paylaşılan anahtar olarak alır.

```go file=examples/T4/ecc/toy.go region=ecdh
// Public is the public key dG of the secret d.
func (g Group) Public(d *big.Int) Point { return g.Mul(d, g.G) }

// Shared is the x-coordinate of dQ, the key that the owner of d shares
// with the owner of the public key Q. It is not secure in the toy group.
func (g Group) Shared(d *big.Int, Q Point) *big.Int { return g.Mul(d, Q).X }
```

Bu oyuncak değişim güvenli değildir. @sec:eccr-attacks içindeki rho yöntemi bir gizli sayıyı yaklaşık $2^{31}$ adımda bulur ve kod bazı gizli sayılar için ötekilerden daha çok zaman harcar.

::: pitfall
Taban noktanın mertebesi büyük bir asal olmalıdır ya da mertebesinde büyük bir asal çarpan bulunmalıdır. @ex:eccr-f101 içindeki eğride $(0, 1)$ noktası $55G$'dir ve mertebesi $105/\gcd(55, 105) = 21$'dir. $(0, 1)$'e dayanan bir değişimde yalnızca 21 olası anahtar vardır.
:::

::: check chk:eccr-dlp
1. $\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde $2(0, 1)$'i teğet kuralıyla hesaplayın.
2. Değişimde $E$, $G$, $a$, $b$, $A$, $B$, $K$ değerlerinden hangilerini Eve görür?
3. Bob $B = (93, 84)$ gönderiyor ve Alice'in gizli sayısı $a = 6$. Eve $b = 11$'i öğrenirse $K$'yi nasıl bulur?
:::
