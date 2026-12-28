---
title: Daha hızlı katlar
source: content/C9-cryptography/07-elliptic-curves/03-eccp-endomorphisms.md
source_hash: "f2d3209c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğri üzerindeki her değişim ve her imza, yaklaşık 256 bitlik bir $k$ skaleriyle bir $kP$ katını hesaplar. T4, Bölüm 7 temel yöntemleri verir: ikiye katla ve topla (@alg:eccr-double-add), işaretli basamaklar (@eq:eccr-naf), bölmesiz koordinatlar ve merdiven (@alg:eccr-ladder). İkiye katla ve topla yaklaşık 255 ikiye katlama ve sıfırdan farklı her basamak için bir toplama yapar. Bu kısım, toplamaların çoğunu pencerelerle, sonra da ikiye katlamaların yarısını eğrinin bir endomorfizmasıyla ortadan kaldırır.

## Pencereler

$k$'nin ikili basamakları birer birer gelir ve her 1 basamağı bir toplamaya mal olur. Bir pencere $w$ basamağı birlikte alır. $k$'yi $2^w$ tabanında, $c_j \in \{0, 1, \dots, 2^w - 1\}$ basamaklarıyla yazın. Önce $P, 2P, \dots, (2^w - 1)P$ noktalarının bir tablosunu $2^w - 2$ toplamayla hesaplayın. Sonra basamakları soldan başlayarak geçin: $w$ ikiye katlama yapın ve $c_j \ne 0$ ise tablodaki $c_jP$ noktasını ekleyin. $L$ bitlik bir skaler için bu, tabloya ek olarak yaklaşık $L$ ikiye katlama ve $L/w$ toplamaya mal olur.

İşaretli basamaklar tabloyu küçültür. Genişliği $w \ge 2$ olan pencere biçimi, @eq:eccr-naf içindeki gibi basamaklarını sağdan alır:
$$ d = \begin{cases} 0 , & n \text{ çift sayı} , \\ n \operatorname{mods} 2^w , & n \text{ tek sayı} , \end{cases} \qquad n \leftarrow \frac{n - d}{2} , $$ {#eq:eccp-wnaf}
burada $n \operatorname{mods} 2^w$, $n$'nin $2^w$ modülündeki $(-2^{w-1}, 2^{w-1})$ aralığında bulunan kalanıdır. $w = 2$ için bu, T4'ün bitişik olmayan biçimidir. Sıfırdan farklı her basamak tek sayıdır ve $|d| < 2^{w-1}$'dir. Bu yüzden tabloda yalnızca $P, 3P, 5P, \dots, (2^{w-1} - 1)P$, yani $2^{w-2}$ nokta bulunur ve negatif bir basamak tablodaki bir noktayı çıkarır, çünkü $-(x, y) = (x, -y)$ hiçbir şeye mal olmaz. Sıfırdan farklı bir basamaktan sonra $n - d$, $2^w$ ile bölünür, bu yüzden sonraki $w - 1$ basamak 0'dır. Örneğin $w = 3$, $1000 = 2^{10} - 3 \cdot 2^3$ verir: altı tane 1 basamağı yerine sıfırdan farklı iki basamak.

Sıfırdan farklı basamakların yoğunluğu T4'teki gibi bulunur. Sıfırdan farklı bir basamaktan sonra $w - 1$ zorunlu sıfır gelir. Sonraki her yerde rastgele bir skaler için basamak $1/2$ olasılıkla sıfırdan farklıdır, bu yüzden sıfırdan farklı sonraki basamaktan önce ortalama bir sıfır daha gelir. Sıfırdan farklı bir basamak ve sıfırları ortalama $w + 1$ yer kaplar, bu yüzden $L$ bitlik bir skalerin yaklaşık $L/(w + 1)$ sıfırdan farklı basamağı vardır. Aşağıdaki tablo, bir programın ölçtüğü maliyetleri, secp256k1'in $n$ grup mertebesi modülünde 20 000 rastgele skaler üzerinden ortalama olarak verir. “Toplama” sütunu tabloyu da içerir.

| yöntem | ikiye katlama | toplama |
| --- | --- | --- |
| ikili basamaklar | 254.0 | 127.1 |
| işaretli basamaklar, $w = 2$ | 254.7 | 84.8 |
| 4 basamaklı pencereler | 251.7 | 73.0 |
| işaretli pencereler, $w = 4$ | 253.8 | 54.6 |
| işaretli pencereler, $w = 5$ | 253.3 | 50.1 |
| işaretli pencereler, $w = 6$ | 252.9 | 52.0 |
| iki yarı, işaretli pencereler, $w = 5$ | 125.5 | 50.2 |

$w = 6$ için tablo, tasarruf edilen toplamalardan daha pahalıdır, bu yüzden bu boyutta en iyisi $w = 5$'tir. Son satır aşağıdaki endomorfizmadan gelir. İşaretli pencereler toplamaları $k$'ye bağlı yerlere koyar, bu yüzden bir imzanın doğrulanmasındaki gibi açık bir skaler için uygundur. Gizli bir skaler için alışılmış onarım, $k$'yi her pencerenin sıfırdan farklı bir basamağı olacak biçimde yeniden kodlar. O zaman her pencere bir toplama yapar ve program tabloyu bütün kayıtlarının üzerinden geçerek okur; böylece erişimin adresi basamağı ele vermez.

## Bir skaler gibi etki eden bir endomorfizma

Geriye ikiye katlamalar kalır: yukarıdaki her yöntem için bunların sayısı yaklaşık $L$'dir. Ancak skaler kısalırsa azalırlar. SEC 2'nin secp256k1 eğrisinin bunu sağlayan fazladan bir simetrisi vardır [@secg2010, Kısım 2.1 ve 2.4.1]. Bu eğri şudur:
$$ y^2 = x^3 + 7 \quad \text{cisim: } \mathbb{F}_p , \qquad p = 2^{256} - 2^{32} - 977 , $$
taban noktası, asal $n$ = `0xffffffff ffffffff ffffffff fffffffe baaedce6 af48a03b bfd25e8c d0364141` mertebeli $G$'dir ve eş çarpanı 1'dir. $p \equiv 1 \pmod 3$ olduğundan $p - 1$ mertebeli $\mathbb{F}_p^\times$ grubunda mertebesi 3 olan bir $\beta$ elemanı vardır. O zaman $(\beta x)^3 = x^3$ olur ve $(x, y) \mapsto (\beta x, y)$ dönüşümü eğriyi kendisine götürür.

::: proposition prop:eccp-glv ($y^2 = x^3 + b$'nin bir endomorfizması)
$p > 3$, $p \equiv 1 \pmod 3$ olan bir asal, $b \in \mathbb{F}_p^\times$ ve $E : y^2 = x^3 + b$ olsun. $\beta \in \mathbb{F}_p$'nin mertebesi 3 olsun ve $\phi(O) = O$ ile $\phi(x, y) = (\beta x, y)$ koyun.

1. $\phi$ dönüşümü $E(\mathbb{F}_p)$ grubunun bir otomorfizmasıdır ve her $Q$ için $\phi(\phi(Q)) + \phi(Q) + Q = O$ olur.
2. $n > 3$, $n$'nin $\# E(\mathbb{F}_p)$'yi böldüğü ama $n^2$'nin bölmediği bir asal olsun ve $G$'nin mertebesi $n$ olsun. O zaman $\lambda^2 + \lambda + 1 \equiv 0 \pmod n$ olan ve $G$'nin ürettiği gruptaki her $Q$ için $\phi(Q) = \lambda Q$ olan bir $\lambda$ tam sayısı vardır.
3. Her $k$ tam sayısı için $k \equiv k_1 + k_2 \lambda \pmod n$ ve $|k_1|, |k_2| \le \sqrt{2n}$ olan $k_1, k_2$ tam sayıları vardır. O zaman $G$'nin ürettiği gruptaki her $Q$ için $kQ = k_1 Q + k_2\, \phi(Q)$ olur.
:::

::: proof
Madde 1 ve 2'yi ispatlıyoruz; madde 3, @exr:eccp-glv-proof alıştırmasıdır.

Madde 1. $\phi$ dönüşümü $E(\mathbb{F}_p)$'nin birebir örten bir dönüşümüdür ve tersi $(x, y) \mapsto (\beta^2 x, y)$'dir. $O$'yu korur ve $-Q = (x, -y)$'yi $-\phi(Q)$'ya götürür. $\phi$'yi, @prop:glaw-formulas önermesinin @eq:glaw-short-add formülleriyle karşılaştıralım. $Q_1 \ne -Q_2$ olan $Q_1 = (x_1, y_1)$ ve $Q_2 = (x_2, y_2)$ noktaları alalım ve $\lambda_0$ kirişin ya da teğetin eğimi olsun; o zaman $x_3 = \lambda_0^2 - x_1 - x_2$ ve $y_3 = \lambda_0(x_1 - x_3) - y_1$ ile $Q_1 + Q_2 = (x_3, y_3)$ olur. $\phi(Q_1)$ ve $\phi(Q_2)$ için kiriş eğimi $(y_2 - y_1)/(\beta x_2 - \beta x_1) = \lambda_0/\beta$'dır ve teğet eğimi de $3\beta^2 x_1^2/(2y_1) = \beta^2 \lambda_0 = \lambda_0/\beta$'dır. Demek ki $\phi(Q_1) + \phi(Q_2)$ toplamının birinci koordinatı şudur:
$$ \frac{\lambda_0^2}{\beta^2} - \beta x_1 - \beta x_2 = \beta(\lambda_0^2 - x_1 - x_2) = \beta x_3 , $$
çünkü $1/\beta^2 = \beta$'dır. İkinci koordinatı $(\lambda_0/\beta)(\beta x_1 - \beta x_3) - y_1 = y_3$'tür. Demek ki $\phi(Q_1) + \phi(Q_2) = \phi(Q_1 + Q_2)$ olur ve $O$ ile $Q_1 = -Q_2$ durumlarıyla birlikte bu, $\phi$'nin bir homomorfizma olduğunu gösterir.

İkinci iddia için $Q = (x, y)$ olsun. $Y = y$ yatay doğrusu $E$'yi $X^3 = y^2 - b$ olan yerlerde keser. $x \ne 0$ ise üç kök $x$, $\beta x$ ve $\beta^2 x$'tir; bu yüzden doğru $E$'yi $Q$, $\phi(Q)$ ve $\phi(\phi(Q))$'da keser ve grup işleminin kiriş çizimi gereğince bu üç noktanın toplamı $O$'dur. $x = 0$ ise 0 kökü üç katlıdır, bu yüzden doğru $E$'yi $Q$'da üç kez keser ve o zaman $3Q = O$ olur; $\phi(Q) = Q$ olduğundan iddia budur.

Madde 2. $H$, $G$'nin ürettiği grup olsun. $n$, $\# E(\mathbb{F}_p)$'yi tam bir kez böldüğünden $H$, $n$ mertebeli tek alt gruptur: böyle iki alt grup, mertebesi $n^2$ ile bölünen bir alt grup üretirdi. $\phi$ bir otomorfizma olduğundan $\phi(G)$ noktasının mertebesi $n$'dir; bu yüzden $\phi(G) \in H$ ve bir $\lambda$ tam sayısı için $\phi(G) = \lambda G$ olur. $Q = jG$ için $\phi(Q) = j\phi(G) = \lambda Q$ elde ederiz. $Q = G$ için madde 1, $(\lambda^2 + \lambda + 1)G = O$ verir, bu yüzden $n$, $\lambda^2 + \lambda + 1$'i böler.

Madde 3 için birinci iddiayı kabul edin. $\phi(Q) = \lambda Q$ olduğundan $k_1 Q + k_2 \phi(Q) = (k_1 + k_2 \lambda)Q = kQ$ elde ederiz, çünkü $nQ = O$'dur.
:::

Kazanç şudur. $k_1$ ve $k_2$ yarılarının bit sayısı $k$'ninkinin yaklaşık yarısıdır ve iki kat aynı döngüde hesaplanır. Program her adımda bir kez ikiye katlar ve $Q$'yu, $\phi(Q)$'yu ya da bunların toplamını, ya da işaretli pencerelerin iki tablosunun her birinden bir noktayı ekler. $\phi(Q)$ tablosu hiçbir toplamaya mal olmaz, çünkü $Q$ tablosundaki bir noktanın $\phi$ görüntüsü $\beta$ ile bir çarpmaya mal olur. Böylece ikiye katlamalar yaklaşık yarıya iner; yukarıdaki tablonun son satırı budur. Bu yöntemi Gallant, Lambert ve Vanstone 2001'de verdi [@gallant2001].

Yarılar, şu kafesin bir tabanından gelir:
$$ \Lambda = \{ (a, b) \in \mathbb{Z}^2 : a + b\lambda \equiv 0 \pmod n \} . $$
$(a, b) \mapsto a + b\lambda \bmod n$ dönüşümü $\mathbb{Z}/n$ üzerine örtendir, bu yüzden $\Lambda$'nın $\mathbb{Z}^2$ içindeki indeksi $n$'dir. $v_1, v_2$ kısa vektörlerden oluşan bir taban olsun. Rasyonel $c_1, c_2$ ile $(k, 0) = c_1 v_1 + c_2 v_2$ yazın, bunları en yakın tam sayılara yuvarlayın ve $(k_1, k_2) = (k, 0) - c_1 v_1 - c_2 v_2$ koyun. O zaman $v_1, v_2 \in \Lambda$ olduğundan $k_1 + k_2 \lambda \equiv k$ olur ve üçgen eşitsizliği gereğince $(k_1, k_2)$'nin uzunluğu en çok $(|v_1| + |v_2|)/2$'dir, çünkü her yuvarlama hatası en çok $1/2$'dir.

::: example ex:eccp-glv-toy (Küçük bir eğride iki yarı)
$\mathbb{F}_{1033}$ üzerindeki $y^2 = x^3 + 10$ eğrisinin 1039 noktası vardır ve 1039 asaldır. Burada $1033 \equiv 1 \pmod 3$'tür ve $\beta = 195$'in mertebesi 3'tür. $G = (2, 179)$ için bir program $140G = (390, 179) = \phi(G)$ bulur, bu yüzden $\lambda = 140$'tır. Gerçekten $140^2 + 140 + 1 = 19\,741 = 19 \cdot 1039$'dur. $v_1 = (22, -15)$ ve $v_2 = (15, 37)$ vektörleri $\Lambda$ içindedir, çünkü $22 - 15 \cdot 140 = -2 \cdot 1039$ ve $15 + 37 \cdot 140 = 5 \cdot 1039$'dur; determinantları $22 \cdot 37 + 15 \cdot 15 = 1039$'dur, bu yüzden bir tabandırlar. Uzunlukları olan $\sqrt{709}$ ve $\sqrt{1594}$, $\sqrt{2 \cdot 1039} \approx 45.6$'dan küçüktür. $k = 1000$ için $(1000, 0) = c_1 v_1 + c_2 v_2$'yi çözmek $c_1 = 37\,000/1039 \approx 35.6$ ve $c_2 = 15\,000/1039 \approx 14.4$ verir. 36 ve 14'e yuvarlamak
$$ (k_1, k_2) = (1000, 0) - 36(22, -15) - 14(15, 37) = (-2, 22) , $$
ve $1000G = -2G + 22\,\phi(G)$ verir; program bunu doğrular. 1000 skaleri 10 bitliktir, yarılar ise en çok 5 bitliktir.
:::

Program secp256k1 üzerinde şunları bulur:
$$ \beta = \texttt{0x7ae96a2b 657c0710 6e64479e ac3434e9 9cf04975 12f58995 c1396c28 719501ee} , $$
$$ \lambda = \texttt{0x5363ad4c c05c30e0 a5261c02 8812645a 122e22ea 20816678 df02967c 1b23bd72} , $$
burada $\lambda G = (\beta x_G, y_G)$'dir; program ayrıca $\Lambda$'nın, elemanları 126 ile 129 bit arasında olan bir tabanını bulur. 1000 rastgele skaler üzerinde yarılar en çok 128 bitliktir; bu, $\sqrt{2n} \approx 2^{128.5}$ ile uyumludur. Ayrıştırma kısadır:

```go file=examples/C9/curves/glv.go region=decompose
// roundDiv is the integer nearest to a/b, for b > 0.
func roundDiv(a, b *big.Int) *big.Int {
    t := new(big.Int).Lsh(a, 1)
    t.Add(t, b)
    return t.Div(t, new(big.Int).Lsh(b, 1)) // floor((2a + b) / 2b)
}

// Decompose writes k = k1 + k2 Lambda mod N with short k1, k2: it solves
// (k, 0) = c1 V1 + c2 V2 over the rationals, rounds c1 and c2, and returns
// (k, 0) - c1 V1 - c2 V2, a lattice translate of (k, 0).
func (E BigCurve) Decompose(k *big.Int) (k1, k2 *big.Int) {
    v1, v2 := E.V1, E.V2
    det := new(big.Int).Mul(v1[0], v2[1])
    det.Sub(det, new(big.Int).Mul(v1[1], v2[0])) // det = N
    c1 := roundDiv(new(big.Int).Mul(k, v2[1]), det)
    c2 := roundDiv(new(big.Int).Neg(new(big.Int).Mul(k, v1[1])), det)
    k1 = new(big.Int).Sub(k, new(big.Int).Mul(c1, v1[0]))
    k1.Sub(k1, new(big.Int).Mul(c2, v2[0]))
    k2 = new(big.Int).Neg(new(big.Int).Mul(c1, v1[1]))
    k2.Sub(k2, new(big.Int).Mul(c2, v2[1]))
    return k1, k2
}
```

Yöntem, ucuz olan ve küçük bir tam sayıyla çarpma olmayan bir endomorfizma gerektirir. $p \equiv 1 \pmod 3$ ile $y^2 = x^3 + b$ biçimindeki ve $p \equiv 1 \pmod 4$ ve $\phi(x, y) = (-x, iy)$ ile $y^2 = x^3 + ax$ biçimindeki eğrilerin böyle bir endomorfizması vardır. İki türün de, T4, Bölüm 10'un konusu olan karmaşık çarpımı vardır. $p \equiv 2 \pmod 3$ ve $p \equiv 3 \pmod 4$ için aynı iki denklem süpertekil eğriler verir (@exr:ecff-families) ve @sec:eccp-mov bunların zayıf olduğunu gösterir. secp256k1 eğrisi sıradandır ve bir program gömme derecesinin $2^{10}$'dan büyük olduğunu bulur. NIST, secp256k1'e blok zinciri kullanımları için izin verir ve onu 128 bitlik güçle listeler [@sp800186, Ek H.2].

::: check chk:eccp-endomorphisms
1. $w = 4$ ile @eq:eccp-wnaf kullanarak $1000$'in basamaklarını bulun ve ana döngünün yaptığı toplamaları sayın.
2. $(x, y) \mapsto (\beta x, y)$ dönüşümü neden $p \equiv 1 \pmod 3$ gerektirir?
3. @ex:eccp-glv-toy içinde $k = 500$'ü aynı tabanla ayrıştırın.
:::
