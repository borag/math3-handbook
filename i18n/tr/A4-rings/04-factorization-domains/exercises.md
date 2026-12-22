---
title: Alıştırmalar
source: content/A4-rings/04-factorization-domains/exercises.md
source_hash: "1dfa8397"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ufd-associates-zi {level=1}
$\mathbb{Z}[i]$ içinde:

1. $3 + 2i$ ve $4 - i$ sayılarının dört ilişkili elemanını yazın;
2. $1 + 3i$, $-3 + i$, $3 - i$ ve $-1 - 3i$ sayılarından hangilerinin $3 + i$ ile ilişkili olduğuna karar verin;
3. $-5 - 2i$ sayısının, gerçek kısmı pozitif ve sanal kısmı negatif olmayan ilişkili elemanını bulun.
:::

::: exercise exr:ufd-3-prime-zi {level=1}
$3$, $\mathbb{Z}[i]$ içinde bir asal eleman mıdır? $5$ asal eleman mıdır? @ex:rquo-gaussian-mod-3 içindeki $\mathbb{Z}[i]/(3)$ halkasının dokuz sınıfını ve $5$'in $2 + i$ çarpanını kullanın.
:::

::: exercise exr:ufd-gcd-algorithm {level=1}
@alg:ufd-gaussian-gcd algoritmasını $a = 4 + 7i$ ve $b = 2 - i$ üzerinde çalıştırın. Her bölme adımını yazın, $\gcd(a, b)$ değerini bulun ve $sa + tb = \gcd(a, b)$ olacak şekilde $\mathbb{Z}[i]$ içinde $s$, $t$ bulun.
:::

::: exercise exr:ufd-sqrt-minus-two {level=2}
$R = \mathbb{Z}[\sqrt{-2}]$ olsun; norm $N(a + b\sqrt{-2}) = a^2 + 2b^2$ olsun.

1. $b \neq 0$ olan her $a$, $b \in R$ için $a = qb + r$ ve $N(r) \leq \tfrac34 N(b)$ olacak şekilde $q$, $r$ bulunduğunu gösterin. Yani $R$ bir Öklid bölgesidir.
2. $3$, $6$ ve $11$ sayılarını $R$ içinde indirgenemez elemanların çarpımı olarak yazın.
3. Tersinir elemanların yalnızca $\pm 1$ olduğunu ve $1 + \sqrt{-2}$ ile $1 - \sqrt{-2}$ elemanlarının ilişkili olmadığını gösterin.
:::

::: exercise exr:ufd-3-sqrt-minus-five {level=2}
$\mathbb{Z}[\sqrt{-5}]$ içinde $P$, $Q$ ve $Q'$, @sec:ufd-failure içindeki idealler olsun.

1. $3$'ün indirgenemez olduğunu ama asal olmadığını gösterin.
2. $P = \{a + b\sqrt{-5} : a \equiv b \pmod 2\}$ ve $Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$ olduğunu gösterin ve $Q'$ idealini aynı yolla bulun. Bölüm halkalarının 2, 3 ve 3 elemanlı olduğunu çıkarın.
3. $QQ' = (3)$, $PQ = (1 + \sqrt{-5})$ ve $PQ' = (1 - \sqrt{-5})$ olduğunu gösterin.
:::

::: exercise exr:ufd-associate-of-prime {level=2}
$R$ bir tamlık bölgesi, $p \in R$ ve $u$ bir tersinir eleman olsun.

1. $p$ indirgenemezse $up$'nin indirgenemez olduğunu, $p$ asalsa $up$'nin asal olduğunu gösterin.
2. @prop:ufd-prime-irreducible önermesini idealler yoluyla yeniden ispatlayın: $(p)$ sıfırdan farklı bir asal ideal ve $(p) \subseteq (a)$ ise $(a) = (p)$ ya da $(a) = R$ olduğunu gösterin.
:::

::: exercise exr:ufd-pid-prime-maximal {level=2}
$R$ bir PID olsun. $R$'nin sıfırdan farklı her asal idealinin maksimal olduğunu ve bir indirgenemez $p$ için $(p)$ biçiminde olduğunu gösterin. PID olmayan bir tamlık bölgesi bulun; bu bölgenin sıfırdan farklı olan ama maksimal olmayan bir asal ideali bulunsun.
:::

::: exercise exr:ufd-lcm {level=2}
$R$ bir UFD olsun ve @sec:ufd-ufd içindeki gibi $a = u \prod p_j^{e_j}$ ve $b = v \prod p_j^{f_j}$ olsun; üsler $0$ olabilir.

1. $d = \prod p_j^{\min(e_j, f_j)}$ elemanının $a$ ile $b$'nin bir en büyük ortak böleni olduğunu gösterin.
2. $a$ ile $b$'nin bir en küçük ortak katı, her ortak katı bölen bir ortak kattır. $m = \prod p_j^{\max(e_j, f_j)}$ elemanının bir en küçük ortak kat olduğunu gösterin.
3. $dm \sim ab$ olduğunu gösterin.
:::

::: exercise exr:ufd-norm-prime {level=2}
$d < 0$ karesiz bir tam sayı olmak üzere $R = \mathbb{Z}[\sqrt{d}]$ ve norm $N(a + b\sqrt d) = a^2 - db^2$ olsun.

1. Normu $\mathbb{Z}$ içinde bir asal olan bir elemanın indirgenemez olduğunu gösterin.
2. $\mathbb{Z}[i]$ içinde bir örnekle, indirgenemez bir elemanın normunun asal olması gerekmediğini gösterin.
3. $\mathbb{Z}[\sqrt{-5}]$ içinde normu $4$, $6$ ya da $9$ olan bir elemanın indirgenemez olduğunu gösterin.
:::

::: exercise exr:ufd-factor-length {level=3}
$R = \mathbb{Z}[\sqrt{-5}]$ olsun.

1. $R$'nin indirgenemez bir elemanının normunun en az 4 olduğunu gösterin.
2. Norm üzerinde tümevarımla, sıfırdan farklı ve tersinir olmayan her $a$ elemanının indirgenemezlerin çarpımı olduğunu ve böyle her çarpımın en çok $\log_4 N(a)$ çarpan içerdiğini gösterin.
3. $6$ ve $9$ sayılarının indirgenemez çarpanlara bütün ayrılışlarını, sıra ve tersinir eleman farkıyla bulun.
:::

::: exercise exr:ufd-gaussian-primes-quotient {level=3}
$\pi$ bir Gauss asalı olsun.

1. $N(\pi) = p$ asal ise $\mathbb{Z} \to \mathbb{Z}[i]/(\pi)$ dönüşümünün örten ve çekirdeğinin $p\mathbb{Z}$ olduğunu gösterin. Böylece $\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$ olur.
2. $q \equiv 3 \pmod 4$ olmak üzere $\pi = q$ ise $\mathbb{Z}[i]/(q)$ halkasının $q^2$ elemanlı bir cisim olduğunu gösterin.
3. Her Gauss asalı $\pi$ için $\mathbb{Z}[i]/(\pi)$ halkasının $N(\pi)$ elemanlı bir cisim olduğu sonucuna varın.
:::

::: exercise exr:ufd-zx-not-pid {level=3}
$\mathbb{Z}[x]$ halkası bir UFD'dir (Bölüm 5).

1. $1$'in $\mathbb{Z}[x]$ içinde $2$ ile $x$'in bir en büyük ortak böleni olduğunu ve $2s + xt = 1$ olacak şekilde hiçbir $s$, $t$ bulunmadığını gösterin. Yani @prop:ufd-pid-bezout önermesi bir UFD'de geçerli değildir.
2. İndirgenemez $x$ elemanının, maksimal olmayan bir asal ideal ürettiğini gösterin.
3. Bir $F$ cismi için $F[x, y]$ içinde $\gcd(x, y) = 1$ olduğunu ve $(x, y)$ idealinin esas olmadığını gösterin.
:::

::: exercise exr:ufd-semigroup-ring {level=3}
$R = \mathbb{Z}[x^2, x^3]$ olsun; yani $\mathbb{Z}$ üzerinde $x$ terimi içermeyen polinomlar.

1. $R$'nin tersinir elemanlarının $\pm 1$ olduğunu ve $x^2$ ile $x^3$'ün $R$ içinde indirgenemez olduğunu gösterin.
2. $x^6 = x^2 \cdot x^2 \cdot x^2 = x^3 \cdot x^3$ eşitliklerinin, indirgenemez çarpanlara, çarpan sayıları farklı iki ayrılış verdiğini gösterin.
3. $x^5$ ile $x^6$'nın $R$ içinde en büyük ortak böleni olmadığını gösterin.
:::

::: exercise exr:ufd-eisenstein-integers {level=3}
$\omega = (-1 + \sqrt{-3})/2$ ve $R = \mathbb{Z}[\omega] = \{a + b\omega : a, b \in \mathbb{Z}\}$ olsun; $N(a + b\omega) = a^2 - ab + b^2$.

1. $R$'nin bir halka olduğunu, $N(\alpha) = \alpha\bar\alpha$ olduğunu ve tersinir elemanların $\pm 1$, $\pm\omega$, $\pm\omega^2$ olduğunu gösterin.
2. Her karmaşık sayı için, $R$'nin ona uzaklığı 1'den küçük olan bir noktası bulunduğunu gösterin. $R$'nin $N$ ile bir Öklid bölgesi olduğunu çıkarın.
3. $3 = -\omega^2 (1 - \omega)^2$ olduğunu, $2$'nin $R$ içinde asal olduğunu ve $7 = (3 + \omega)(3 + \omega^2)$ olduğunu gösterin.
:::

::: exercise exr:ufd-sum-two-squares-n {level=3}
$n \geq 1$ bir tam sayı olsun.

1. $n$'nin, ancak ve ancak bir $\alpha \in \mathbb{Z}[i]$ için $n = N(\alpha)$ ise iki kare toplamı olduğunu gösterin.
2. @thm:ufd-gaussian-primes teoremini kullanarak, $n$'nin, ancak ve ancak $q \equiv 3 \pmod 4$ olan her $q$ asalı $n$'yi çift kuvvetle bölüyorsa iki kare toplamı olduğunu gösterin.
3. $65$'i, sıra ve işaretle birbirine dönüşmeyen iki biçimde iki kare toplamı olarak yazın ve bu iki biçimi $65$'in $\mathbb{Z}[i]$ içindeki çarpanlarıyla açıklayın.
:::

::: exercise exr:ufd-kummer {level=4 source=kummer1847}
Kummer bir ideal asal çarpanı bir testle tanımladı: ideal asalın verilen bir sayıyı bölüp bölmediğini söyleyen bir denklik. Onun fikrini $R = \mathbb{Z}[\sqrt{-5}]$ içinde, $\alpha = a + b\sqrt{-5}$ ile izleyin.

1. $a \equiv b \pmod 2$ iken $\mathfrak p$ ideal asalının $\alpha$'yı böldüğünü, $a \equiv b \pmod 3$ iken $\mathfrak q$'nun $\alpha$'yı böldüğünü ve $a \equiv -b \pmod 3$ iken $\mathfrak q'$ ideal asalının $\alpha$'yı böldüğünü söyleyin. Her testin asal olduğunu gösterin: test $\alpha\beta$ için geçerliyse $\alpha$ için ya da $\beta$ için geçerlidir.
2. $R$'nin hiçbir $\gamma$ elemanının “ancak ve ancak $\mathfrak p$, $\alpha$'yı bölüyorsa $\gamma \mid \alpha$” özelliğini taşımadığını gösterin. Yani $\mathfrak p$ idealdir: $R$'nin bir elemanı değildir.
3. $\mathfrak p$'nin $\alpha$ içindeki üssünü, $\alpha \in P^k$ olan en büyük $k$ olarak tanımlayın; $\mathfrak q$ ve $\mathfrak q'$ için de aynısını yapın. $2$, $3$, $1 + \sqrt{-5}$ ve $1 - \sqrt{-5}$ içindeki üsleri bulun ve $6$'nın iki çarpanlara ayrılışının da $\mathfrak p^2 \mathfrak q \mathfrak q'$ verdiğini gösterin.
4. $P^2$, $Q^2$ ve $Q'^2$ ideallerinin esas ideal olduğunu gösterin. Yani her ideal asalın karesi $R$'nin bir elemanıdır.
:::

::: exercise exr:ufd-motzkin {level=4 source=motzkin1949}
$\theta = (1 + \sqrt{-19})/2$ ve $R = \mathbb{Z}[\theta]$ olsun; $N(a + b\theta) = a^2 + ab + 5b^2$. $R$'nin hiçbir Öklid fonksiyonu olmadığını göstermek için Motzkin'in akıl yürütmesini izleyin.

1. $N$'nin çarpımsal olduğunu, $R$'nin tersinir elemanlarının $\pm 1$ olduğunu ve hiçbir elemanın normunun $2$ ya da $3$ olmadığını gösterin.
2. $\delta$'nın $R$ üzerinde bir Öklid fonksiyonu olduğunu varsayın. $u$, sıfırdan farklı ve tersinir olmayan elemanlar arasında $\delta$ değeri en küçük olan bir eleman olsun. $R$'nin her elemanının $u$ modülünde $0$, $1$ ya da $-1$ ile denk olduğunu gösterin.
3. $u$'nun $2$'yi ya da $3$'ü böldüğünü, sonra da $u$'nun $2$ ya da $3$ ile ilişkili olduğunu çıkarın.
4. $R/(2)$ halkasının 4, $R/(3)$ halkasının 9 elemanı olduğunu gösterin ve sonuca varın.
:::

::: exercise exr:ufd-factor-compute {level=2 compute=true}
@alg:ufd-gaussian-factor algoritmasındaki `gaussint` paketini kullanın.

1. $2025 + 1000i$, $10^6 + i$ ve $12\,345 + 6789i$ sayılarını çarpanlarına ayırın ve her cevabı `Product` ile kontrol edin.
2. $x = 10^3$, $10^4$, $10^5$ ve $10^6$ için normu en çok $x$ olan, normal biçimdeki Gauss asallarını sayın. Sayıları $x / \ln x$ ile karşılaştırın.
3. $10^6$'nın altındaki $p \equiv 1 \pmod 4$ olan her asal $p$ için `TwoSquares` ile $a$ ve $b$ değerlerini hesaplayın ve $a^2 + b^2 = p$ olduğunu kontrol edin. Kontrol ne kadar sürer?
:::

## Konuşalım

- $\mathbb{Z}$ içinde “asal” ve “indirgenemez” sözcükleri aynı anlama gelir ve çoğumuz indirgenemez bir sayının tanımını asalın tanımı olarak öğreniriz. Bir arkadaşınızla, asalın cebirsel tanımının neden Öklid lemması olduğunu tartışın.
- Bir PID'nin UFD olduğunun ispatı hiçbir yerde kalanlı bölme yapmaz. Bir arkadaşınıza, bir PID'de çarpanlara ayrılışların varlığı için neden bir zincir argümanı gerektiğini, $\mathbb{Z}$ içinde ise yalnızca sayının büyüklüğü üzerinde tümevarımın yettiğini açıklayın.
- Lamé'nin hatası, $\mathbb{Z}$'nin bir özelliğini onun geçerli olmadığı bir halkada kullanmaktı. Tam sayıların bilinen bir kuralının daha büyük bir halkada geçerli olmadığı başka yerler üzerine konuşun.
- Küçük proje: normu en çok 1000 olan Gauss asallarını çizin ve örüntüler arayın. Eksenler üzerindeki asalları $b = \pm a$ doğruları üzerindeki asallarla karşılaştırın.
