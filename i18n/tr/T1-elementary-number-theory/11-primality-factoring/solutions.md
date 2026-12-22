---
title: Çözümler
source: content/T1-elementary-number-theory/11-primality-factoring/solutions.md
source_hash: "f1acc99f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prt-cost
1. $560 = (1000110000)_2$ sayısının 10 ikili basamağı vardır ve bunlardan üçü 1'dir. Yani 9 kare alma ve 2 çarpma gerekir.
2. $\sqrt{10^{20}} = 10^{10}$ sayısına kadar olan tek sayılar, yani yaklaşık $5 \cdot 10^9$ bölme.
3. Yaklaşık 8 milisaniye, çünkü maliyet basamak sayısının küpüyle orantılı büyür.
:::

::: answer chk:prt-fermat
1. $4^{14} = 16^7 \equiv 1 \pmod{15}$, bu yüzden 15, 4 tabanına göre bir sahte asaldır. Ama $2^{14} \equiv 4 \pmod{15}$, bu yüzden 2 tabanına göre değildir.
2. $2821$ karesizdir ve $6$, $12$ ile $30$ sayıları $2820$'yi böler. Yani bir Carmichael sayısıdır.
3. $\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$ ve $560 = 7 \cdot 80$.
:::

::: answer chk:prt-solovay
1. $5 \equiv 1 \pmod 4$ olduğundan karşılıklılık yasası $\left(\frac{5}{561}\right) = \left(\frac{561}{5}\right) = \left(\frac{1}{5}\right) = 1$ verir, ama $5^{280} \equiv 67 \not\equiv 1$.
2. $1^{(n-1)/2} = 1 = \left(\frac{1}{n}\right)$. $n \equiv 1 \pmod 4$ için $(n - 1)/2$ çifttir, bu yüzden $(-1)^{(n-1)/2} = 1 = \left(\frac{-1}{n}\right)$.
3. $\left(\frac{a}{n}\right) = 0$ olan bir tabanda $\gcd(a, n) > 1$ olur, yani $n$ bileşiktir ve taban bu cevabı vermelidir. Denklik tek başına bunu geçirebilir: $n = 9$ ve $a = 3$ için $3^4 = 81 \equiv 0 = \left(\frac{3}{9}\right)$.
:::

::: answer chk:prt-miller-rabin
1. $1104 = 2^4 \cdot 69$ ve zincir $967, 259, 781, 1, 1$ biçimindedir. $781^2 \equiv 1$ ve $781 \not\equiv \pm 1$ olduğundan $\gcd(780, 1105) = 65$ ile $\gcd(782, 1105) = 17$ has çarpanlardır.
2. $8 = 2^3 \cdot 1$. Bir yalancıda $a \equiv 1$, ya da $a \equiv -1$, ya da $a^2 \equiv -1$, ya da $a^4 \equiv -1 \pmod 9$ olur. 9 modülünde tersinir elemanların kareleri 1, 4 ve 7'dir, dördüncü kuvvetleri de 1, 4 ve 7'dir, yani hiçbiri $8$ değildir. Yalancılar 1 ve 8'dir.
3. $t \geq 64$ için $4^{-t} \leq 2^{-128}$.
:::

::: answer chk:prt-proofs
1. $96 = 2^5 \cdot 3$. O zaman $5^{96} = (5^{48})^2 \equiv 1$, oysa $5^{48} \not\equiv 1$ ve $5^{32} \not\equiv 1$, bu yüzden 97 asaldır. $a = 3$ ile $q = 2$ koşulu sağlanmaz, yani test hiçbir şey ispatlamaz; 3, 97 modülünde bir ilkel kök değildir.
2. $4, 14, 194 \equiv 8, 62 \equiv 0$. Yani $s_3 \equiv 0$ ve 31 asaldır.
3. $2^{20} - 1 = 1\,048\,575$ kare alma.
:::

::: answer chk:prt-factoring
1. $x = 78, 79, 80$ için $125$, $282$ ve $441 = 21^2$ bulunur. Yani üç değerden sonra $5959 = 59 \cdot 101$.
2. $L = \operatorname{lcm}(1, \dots, 10) = 2520$ ve $60 = 2^2 \cdot 3 \cdot 5$ sayısı $L$'yi böler, bu yüzden $61 \mid 3^{2520} - 1$. 3'ün 67 modülündeki mertebesi 22'dir ve 22, 2520'yi bölmez, bu yüzden $67 \nmid 3^{2520} - 1$.
3. 83 modülünde terimler $2, 5, 26, 13, 4, 17, 41, 22, 70, 4, 17, \dots$ olur, $t = 4$ ve $c = 5$. En küçük $i$ 5'tir ve $x_5 \equiv x_{10} \equiv 17$.
:::

::: answer chk:prt-rsa
1. $2753 = 45 \cdot 60 + 53 = 52 \cdot 52 + 49$ ve $53 \cdot 38 = 2014 = 33 \cdot 61 + 1$.
2. $\gcd(3233, 4087) = 61$, bu yüzden $3233 = 61 \cdot 53$ ve $4087 = 61 \cdot 67$.
3. $p$ ve $q$ gerekir. Bunları açık $n$'den bulmak, $n$'yi çarpanlarına ayırmak demektir.
:::

## Alıştırmalar

::: solution exr:prt-fermat-91
7 modülünde $2^{90} = (2^3)^{30} \equiv 1$; 13 modülünde $2^{90} = 2^{84} \cdot 2^6 \equiv 64 \equiv -1$. Yani $2^{90} \not\equiv 1 \pmod{91}$ ve 2 tabanı, 91'in bileşik olduğunu ispatlar. 3 tabanı için 7 modülünde $3^6 \equiv 1$ ve 13 modülünde $3^3 \equiv 1$, bu yüzden $3^{90} \equiv 1 \pmod{91}$ ve 91, 3 tabanına göre bir sahte asaldır.
:::

::: solution exr:prt-fermat-6077
$\lceil \sqrt{6077} \rceil = 78$. $x = 78, 79, 80, 81$ değerleri $7$, $164$, $323$ ve $484 = 22^2$ verir. Yani $6077 = (81 - 22)(81 + 22) = 59 \cdot 103$.
:::

::: solution exr:prt-561-direct
$\gcd(a, 561) = 1$ olsun. Fermat'nın küçük teoremi gereğince $a^2 \equiv 1 \pmod 3$, $a^{10} \equiv 1 \pmod{11}$ ve $a^{16} \equiv 1 \pmod{17}$. 2, 10 ve 16, 560'ı böldüğünden $a^{560} \equiv 1$ olur: 3, 11 ve 17 modülünde, dolayısıyla @thm:chinese-remainder gereğince 561 modülünde de.
:::

::: solution exr:prt-carmichael-small
$1105 = 5 \cdot 13 \cdot 17$ ve 4, 12 ile 16, $1104$'ü böler. $1729 = 7 \cdot 13 \cdot 19$ ve 6, 12 ile 18, $1728$'i böler. 1729 için $1728 = 2^6 \cdot 27$ ve 2 tabanı $645, 1065, 1, \dots$ zincirini verir. $1065 \not\equiv \pm 1$ olduğundan 2 tabanı onu açığa çıkarır ve $\gcd(1064, 1729) = 133$ bulunur.
:::

::: solution exr:prt-carmichael-shape
@thm:prt-korselt teoreminin ispatında görüldüğü gibi çift bir bileşik $n$ Carmichael sayısı değildir. Bir Carmichael sayısı karesizdir ve asal değildir, bu yüzden en az iki asal çarpanı vardır. $p < q$ olmak üzere $n = pq$ ise $n - 1 = p(q - 1) + (p - 1) \equiv p - 1 \pmod{q - 1}$ ve $0 < p - 1 < q - 1$ olur. Yani $q - 1 \nmid n - 1$, bu da Korselt ölçütüyle çelişir.
:::

::: solution exr:prt-chain-2047
$2046 = 2 \cdot 1023$ ve $3^{1023} \equiv 1565$, $3^{2046} \equiv 1013 \pmod{2047}$. Yani 2047, 3 tabanına göre bir sahte asal bile değildir, güçlü sahte asal hiç değildir.
:::

::: solution exr:prt-pepin-small
257 modülünde $k = 0, \dots, 7$ için $3^{2^k}$ kuvvetleri $3, 9, 81, 136, 249, 64, 241, 256$'dır. Sonuncusu $3^{128} \equiv -1$ olduğundan 257 asaldır. 65 537 modülünde $3^{32\,768} \equiv 65\,536 = -1$, bu yüzden 65 537 asaldır.
:::

::: solution exr:prt-chain-prime
@thm:fermat-little gereğince $a^{2^s d} = a^{n-1} \equiv 1$. $a^d \not\equiv 1$ olsun ve $r$, $a^{2^{r+1} d} \equiv 1$ olan en küçük indeks olsun, yani $r < s$. O zaman $x = a^{2^r d}$ için $x^2 \equiv 1$ ve $x \not\equiv 1$ olur. Bir asal modülünde bu, $x \equiv -1$ olmasını zorlar. Yani her taban @def:prt-strong-pseudoprime koşulunu sağlar ve bir tabanda bu koşulu sağlamayan $n$ asal olamaz.
:::

::: solution exr:prt-chernick
Çarpım $n = 1296k^3 + 396k^2 + 36k + 1$ olur, yani $n - 1 = 36k(36k^2 + 11k + 1)$. Bu, $36k$'nın, dolayısıyla $6k$, $12k$ ve $18k$'nın katıdır. Çarpanlar farklı asallardır, bu yüzden @thm:prt-korselt gereğince $n$ bir Carmichael sayısıdır. İlk $k$ değerleri 1 ($7 \cdot 13 \cdot 19 = 1729$) ve 6'dır ($37 \cdot 73 \cdot 109 = 294\,409$).
:::

::: solution exr:prt-ll-converse
$p$ tek sayı olduğundan $M \equiv 3 \pmod 4$ ve $M \equiv 2 - 1 = 1 \pmod 3$. Karşılıklılık yasasına göre $\left(\frac{3}{M}\right) = -\left(\frac{M}{3}\right) = -1$. Ayrıca $M \equiv 7 \pmod 8$, bu yüzden $\left(\frac{2}{M}\right) = 1$. $X$ içinde Euler ölçütü $(\sqrt 3)^M = 3^{(M-1)/2} \sqrt 3 = -\sqrt 3$ ve $2^{(M-1)/2} = 1$ verir. $M$, $0 < k < M$ için $\binom{M}{k}$ binom katsayılarını böldüğünden $(a + b\sqrt 3)^M = a^M + b^M (\sqrt 3)^M = a - b\sqrt 3$. Şimdi $(1 + \sqrt 3)^2/2 = 2 + \sqrt 3 = \omega$ ve
$$
\omega^{(M+1)/2} = \frac{(1 + \sqrt 3)(1 + \sqrt 3)^M}{2 \cdot 2^{(M-1)/2}} = \frac{(1 + \sqrt 3)(1 - \sqrt 3)}{2} = -1 .
$$
Burada $(M + 1)/2 = 2^{p-1}$. Yani $X$ içinde $s_{p-2} = \omega^{2^{p-2}} + \bar\omega^{2^{p-2}} = \bar\omega^{2^{p-2}}(\omega^{2^{p-1}} + 1) = 0$, yani $M \mid s_{p-2}$.
:::

::: solution exr:prt-order-factor
$\lambda_C(n) \mid k$ olduğundan $a^{2^s t} = a^k \equiv 1$. @lem:prt-half ispatının ikinci kısmı, $n - 1$ yerine $k$ konarak işler: $\lambda_C(n)$ çifttir, bu yüzden $s \geq 1$ ve $b = -1$ için $b^t \equiv -1$ olur. Yani tersinir elemanların en çok yarısında $a^t \equiv 1$ olur ya da zincirde $-1$'e rastlanır. Öbürlerinde, ilk 1'den önceki $x$ teriminde $x^2 \equiv 1$, $x \not\equiv \pm 1$ olur ve $\gcd(x - 1, n)$ bir asal çarpandır. @ex:pc-rsa-small örneğindeki anahtar için $k = 17 \cdot 2753 - 1 = 46\,800 = 2^4 \cdot 2925$. 2 tabanı $1514, 3232, 1$ verir ve başarısız olur. 3 tabanı $2256, 794, 1$ verir ve $\gcd(793, 3233) = 61$ bulunur.
:::

::: solution exr:prt-miller-source
Miller, @sec:prt-miller-rabin kısmındaki testi bir sınıra kadar bütün tabanlarla verir. Genelleştirilmiş Riemann hipotezi doğruysa, bir bileşik $n$ için onu açığa çıkaran ve $(\log n)^2$ çarpı bir sabitin altında kalan bir taban vardır, bu yüzden test polinom zamanda çalışır. Makale bunu, yalancıların has bir alt grupta bulunduğunu ve hipotezin bu alt grubun dışında küçük boyutlu bir eleman verdiğini göstererek ispatlar [@miller1976].
:::

::: solution exr:prt-rabin-source
Rabin, tabanların en çok dörtte birinin güçlü yalancı olduğunu gösterir, bu yüzden $t$ rastgele taban en çok $4^{-t}$ olasılıkla yanlış cevap verir. Olasılık girdiden değil, tabanların rastgele seçilmesinden gelir; bu yüzden her $n$ için geçerlidir ve daha çok tur onu istenildiği kadar küçültür [@rabin1980].
:::

::: solution exr:prt-aks-source
$\gcd(a, n) = 1$ için ancak ve ancak polinomlar olarak $n$ modülünde $(x + a)^n \equiv x^n + a$ ise $n$ asaldır. Asal bir sayı için ortadaki binom katsayıları sıfırlanır. $n$ bileşik, $p$ onun bir asal çarpanı ve $p^k$, $n$'yi bölen en büyük $p$ kuvveti ise $p^k \nmid \binom{n}{p}$, bu yüzden $x^p$'nin katsayısı 0 değildir. Test, özdeşliği küçük bir $r$ ve birkaç $a$ için $x^r - 1$ ve $n$ modülünde kontrol eder ve bunun yine de asallığı belirlediğini gösterir [@agrawal2004].
:::

::: solution exr:prt-carmichael-source
Çok bölenli bir $L$ seçerler ve $p - 1 \mid L$ olan çok sayıda $p$ asalı bulurlar. Bu asalların $L$ modülündeki kalanları, $L$ modülündeki tersinir elemanların grubunda yer alır ve bir sayma argümanı, bu tür farklı asalların çok sayıda çarpımının $\equiv 1 \pmod L$ olduğunu gösterir. Böyle her $n$ çarpımında, her asalı için $p - 1 \mid L \mid n - 1$ olur, bu yüzden Korselt ölçütüne göre bir Carmichael sayısıdır [@alford1994].
:::

::: solution exr:prt-rsa250-source
İkisi de sayı cismi kalburunu, CADO-NFS programıyla kullandı. İlişkileri toplayan kalburlama zamanın çoğunu aldı, doğrusal cebir de geri kalanını. RSA-240 yaklaşık 900 çekirdek-yıl, RSA-250 yaklaşık 2700 çekirdek-yıl sürdü; bunlar 2.1 GHz işlemcilerde ölçüldü [@boudot2020].
:::

::: solution exr:prt-compute-test
İki test de aynı sonucu verir. Sayılardan yalnızca ikisi asaldır: $10^{100} + 267$ ve $10^{100} + 949$. $\log 10^{100} \approx 230$ olduğundan asal sayı teoremi yaklaşık $1000/230 \approx 4.3$ asal öngörür.
:::

::: solution exr:prt-compute-rho
$2^{59} - 1 = 179\,951 \cdot 3\,203\,431\,780\,337$; $c = 1$ ile Floyd yönteminin 444 adımında bulundu, oysa $\sqrt{179\,951} \approx 424$. `math/big` ile $2^{67} - 1 = 193\,707\,721 \cdot 761\,838\,257\,287$, 5528 adımda bulundu, oysa $\sqrt{193\,707\,721} \approx 13\,918$.
:::
