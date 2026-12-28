---
title: Çarpanlara ayırma ne kadar zordur?
source: content/C9-cryptography/05-rsa-encryption/08-rsac-factoring.md
source_hash: "80ebf6b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümdeki her saldırı şimdiye kadar bir hatayı kullandı: küçük bir üs, eksik bir dolgu, sızmış bir $d$. Hata yoksa RSA'ya bilinen en iyi saldırı $N$'yi çarpanlara ayırmaktır. Bu kısım, çağdaş yöntemlerin ana fikrini küçük bir sayıda gösterir ve maliyetlerini belirtir. Çarpanlara ayrılmış sayıların büyüklüklerini verir ve bir kuantum bilgisayarın kullanacağı indirgemeyle biter.

## Pürüzsüz sayılardan kareler

@sec:rsac-assumption ve @sec:rsac-rabin tek bir olguyu birçok kez kullandı: $X^2 \equiv Y^2 \pmod N$ ve $X \not\equiv \pm Y$ ise $\gcd(X - Y, N)$, $N$'nin bir öz bölenidir. Elekler böyle bir ikiliyi birçok küçük parçadan yapar. Bütün asal çarpanları en çok $B$ olan bir sayı $B$-pürüzsüzdür. $\sqrt N$'nin biraz üzerindeki $x$ için $Q(x) = x^2 - N$ sayısı küçüktür, yaklaşık $2(x - \sqrt N)\sqrt N$'dir ve küçük sayılar sık sık pürüzsüzdür. Her pürüzsüz değer, sağ tarafının çarpanlara ayrılışı bilinen bir $x^2 \equiv Q(x) \pmod N$ bağıntısıdır.

Bir bağıntının, $B$'ye kadar olan $p_1, \ldots, p_k$ asalları üzerindeki üslerini 2 modülüne göre bir vektör olarak yazın. Bazı bağıntıların vektörlerinin toplamı 2 modülüne göre sıfırsa, $Q(x)$ değerlerinin çarpımının üsleri çifttir, bu yüzden çarpım bir $Y^2$ karesidir. $X$, bunların $x$'lerinin çarpımı olmak üzere şu geçerlidir:
$$ X^2 = \prod x^2 \equiv \prod Q(x) = Y^2 \pmod N . $$ {#eq:rsac-sieve-square}
$k + 1$ bağıntı olur olmaz böyle bir küme vardır, çünkü $\mathbb{F}_2^k$ içindeki $k + 1$ vektör doğrusal bağımlıdır; bu kümeyi Gauss yok etmesi bulur.

$N$'yi bölen bir $p \le B$ asalı hemen bir çarpan verirdi, bu yüzden böyle bir asal olmasın. O zaman bir $Q(x)$ değerini yalnızca $p = 2$ ya da $(N/p) = 1$ olan $p$ asalları bölebilir, çünkü $p \mid x^2 - N$, $N$'yi $p$ modülünde bir kare yapar. Bunlar çarpan tabanını oluşturur. Böyle, tek sayı olan bir $p$ için $x^2 \equiv N \pmod p$ denkliğinin iki kökü vardır ve $p \mid Q(x)$, ancak ve ancak $x$ bunlardan birine denk ise geçerlidir. Demek ki değerler arasında $p$'nin katları, farkı $p$ olan iki aritmetik dizide yer alır ve algoritma yalnızca bunlara uğrar. Elek budur.

::: algorithm alg:rsac-quadratic-sieve (Karesel elek)
1. girdi: bir $B$ sınırı, bir $z$ uzunluğu ve asal kuvveti olmayan, $B$'ye kadar asal çarpanı bulunmayan, tek sayı olan bileşik bir $N$
2. $s := \lfloor \sqrt N \rfloor$; $x = s + 1, \ldots, s + z$ için $v[x] := x^2 - N$ alın
3. çarpan tabanı: $p = 2$ ya da $(N/p) = 1$ olan $p \le B$ asalları
4. çarpan tabanındaki her $p$ ve $x^2 \equiv N \pmod p$'nin her $t$ kökü için:
5. $\quad$ aralıktaki her $x \equiv t \pmod p$ için: $v[x]$'i $p$'ye olabildiğince çok kez bölün ve üssü kaydedin
6. bağıntılar: $v[x] = 1$ olan $x$'ler, 2 modülüne göre üs vektörleriyle birlikte
7. $\mathbb{F}_2$ üzerinde Gauss yok etmesiyle, vektörlerinin toplamı sıfır olan bağıntılardan oluşan boş olmayan bir $S$ kümesi bulun
8. $X := \prod_{x \in S} x \bmod N$ ve $Y := \sqrt{\prod_{x \in S} Q(x)} \bmod N$
9. $X \not\equiv \pm Y \pmod N$ ise: $\gcd(X - Y, N)$ döndürün; değilse başka bir $S$ kümesi ya da daha büyük bir $z$ deneyin
:::

Yukarıdaki olgu gereğince döndürülen her sonuç doğrudur. Gerisi ispatlanmış değildir. Hiçbir teorem aralıkta yeterince bağıntı bulunduğunu ya da bir $S$ kümesinin $X \not\equiv \pm Y$ verdiğini söylemez. Shoup, rastgele bağıntılar için bir kümenin en az $\frac12$ olasılıkla bir çarpan verdiğini ispatlar [@shoup2008, Lemma 15.5]. Elek uygulamada da iyi işler [@shoup2008, Kısım 15.4.2]. **Karesel elek** (quadratic sieve), @alg:rsac-quadratic-sieve algoritmasıdır: $\sqrt N$ yakınında $x^2 - N$'nin, bir elekle bulunan ve 2 modülüne göre doğrusal cebirle birleştirilen pürüzsüz değerleriyle çarpanlara ayırma. Onu Pomerance ortaya koydu [@shoup2008, Kısım 15.5] ve elekleri kendisi [@pomerance1996] içinde anlattı.

::: example ex:rsac-sieve (1005799 üzerinde elek)
$N = 1\,005\,799$, $B = 11$ ve $s = 1002$ alın. $p = 3, 5, 7, 11$'in her biri için $(N/p)$ sembolü 1'dir, bu yüzden çarpan tabanı $\{2, 3, 5, 7, 11\}$'dir. $x = 1003, \ldots, 1022$ için değerlerin arasında üç pürüzsüz sayı vardır:
$$ Q(1003) = 210 = 2 \cdot 3 \cdot 5 \cdot 7, \quad Q(1006) = 6237 = 3^4 \cdot 7 \cdot 11, \quad Q(1007) = 8250 = 2 \cdot 3 \cdot 5^3 \cdot 11 . $$ {#eq:rsac-sieve-relations}
Bunların $(2, 3, 5, 7, 11)$ üzerinde 2 modülüne göre vektörleri $(1,1,1,1,0)$, $(0,0,0,1,1)$ ve $(1,1,1,0,1)$'dir ve toplamları sıfırdır. Çarpım $2^2 \cdot 3^6 \cdot 5^4 \cdot 7^2 \cdot 11^2 = 103\,950^2$'dir. Bu yüzden $Y = 103\,950$ ve $X = 1003 \cdot 1006 \cdot 1007 \bmod N = 224\,136$ olur. O zaman $\gcd(X - Y, N) = \gcd(120\,186, N) = 607$ ve $N = 607 \cdot 1657$'dir. $Q(1013) = 20\,370 = 2 \cdot 3 \cdot 5 \cdot 7 \cdot 97$ gibi bir değer, 97 asalı yüzünden bağıntı değildir. @fig:rsac-sieve değerleri ve üsleri gösterir.
:::

::: figure fig:rsac-sieve {fig=c9-rsac-sieve width=0.9}
Solda: $x = 1003, \ldots, 1022$ için $Q(x) = x^2 - 1\,005\,799$ değerleri, logaritmik bir ölçekte. 11-pürüzsüz olan, 1003, 1006 ve 1007'deki üç değer işaretlenmiştir. Sağda: bunların $2, 3, 5, 7, 11$ çarpan tabanı üzerindeki üsleri; tek sayı olan elemanlar boyalıdır. Her sütunda çift sayıda boyalı eleman vardır, bu yüzden üç değerin çarpımı bir karedir.
:::

## Maliyet

$L(N) = \exp\left(\sqrt{\ln N \, \ln \ln N}\right)$ olsun. $B = L(N)^{1/2}$ sınırı ve seyrek doğrusal cebir için bir yöntemle karesel eleğin sezgisel çalışma süresi $L(N)^{1 + o(1)}$'dir [@shoup2008, Kısım 15.4.2]. Bu, $\ln N$'nin her kuvvetinden hızlı ve $N$'nin her pozitif kuvvetinden yavaş büyür. Sayı cismi eleği aynı işi cebirsel tam sayılar halkalarında yapar ve sezgisel süresi, bir $c$ sabiti için şudur:
$$ \exp\left( (c + o(1)) (\ln N)^{1/3} (\ln \ln N)^{2/3} \right) $$ {#eq:rsac-nfs-cost}
Shoup'un 2008 tarihli kitabı, Coppersmith'e ait bir varyant için $c = 1.902$ verir ve sayı cismi eleğini asimptotik olarak bilinen en hızlı yöntem diye adlandırır [@shoup2008, Kısım 15.5]. Aşağıda, 700 bitten uzun sayıların çarpanlara ayrıldığını bildiren bütün çalışmalar onu kullandı.

Liste, veri noktaları olarak kullandığımız RSA yarışma sayılarını verir. Her birinin hakemli bir makalesi vardır.

- 426 bitlik RSA-129, Nisan 1994'te çarpanlara ayrıldı [@atkins1995].
- 768 bitlik RSA-768, 12 Aralık 2009'da çarpanlara ayrıldı [@kleinjung2010].
- 795 bitlik RSA-240 Kasım 2019'da, 829 bitlik RSA-250 ise Şubat 2020'de çarpanlara ayrıldı [@boudot2020]. İkincisi 2020'de rekordu.

@fig:rsac-records listeyi yıllara göre gösterir. Anahtar boyutları için verilen öğütler böyle bir listeye değil, standartlara dayanır: FIPS 186-5 imza standardı en az 2048 bitlik RSA modülleri ister [@fips1865].

::: figure fig:rsac-records {fig=c9-rsac-records width=0.9}
Yukarıdaki listedeki RSA yarışma sayılarının bit uzunlukları, çarpanlara ayrıldıkları yıla göre. Kesikli çizgi, FIPS 186-5'in izin verdiği en küçük modül olan 2048 bittir. Program, her nokta için bir kaynak belirten bir tablo okur.
:::

## Mertebeler çarpan verir

Shor'un kuantum algoritması elemez. Tersinir bir elemanın mertebesini bulur ve klasik bir argüman mertebeyi bir çarpana dönüştürür. Argüman, $ed - 1$ yerine mertebeyle, @thm:rsac-factor-from-d argümanıdır.

::: proposition prop:rsac-order-factoring (Bir mertebeden bir çarpan)
$N$, en az iki farklı asal çarpanı olan bir tek sayı olsun. $a$, $N$ modülünde düzgün dağılımlı bir tersinir eleman, $r$ de onun mertebesi olsun (@def:ord-order). En az $1/2$ olasılıkla $r$ mertebesi çifttir ve $a^{r/2} \not\equiv -1 \pmod N$ olur. Bu durumda $\gcd(a^{r/2} - 1, N)$, $N$'nin bir öz bölenidir.
:::

::: proof
$y = a^{r/2}$ olsun. O zaman $y^2 = a^r \equiv 1$'dir ve $r$ mertebe olduğu için $y \not\equiv 1$'dir. Bu yüzden $N$, $(y - 1)(y + 1)$'i böler. $\gcd(y - 1, N) = N$ ise $y \equiv 1$'dir; 1 ise $N \mid y + 1$ ve $y \equiv -1$'dir. İkisi de dışlanmıştır, bu yüzden gcd bir öz bölendir.

Olasılık için $k \ge 2$ ile $N = \prod_{i=1}^k p_i^{e_i}$ yazın ve $a_i = a \bmod p_i^{e_i}$ olsun. @thm:zn-crt-map gereğince $a_i$'ler bağımsız ve düzgün dağılımlı tersinir elemanlardır. $r_i$, $a_i$'nin mertebesi, $v_i$ de 2'nin $r_i$ içindeki üssü olsun. O zaman $r = \operatorname{lcm}(r_1, \ldots, r_k)$'dir, bu yüzden 2'nin $r$ içindeki üssü $v = \max_i v_i$'dir. @prop:ord-lift-prime-power gereğince $p_i^{e_i}$ modülündeki tersinir elemanlar grubu devirlidir, bu yüzden mertebesi 2 olan yegâne elemanı $-1$'dir.

$a$'nın ancak ve ancak bütün $v_i$'ler eşit ise başarısız olduğunu gösteriyoruz. Hepsi 0 ise $r$ tek sayıdır. Hepsi $v \ge 1$'e eşitse $r/r_i$ tek sayıdır ve $a_i^{r/2} = (a_i^{r_i/2})^{r/r_i}$ olur. Burada $a_i^{r_i/2}$'nin mertebesi 2'dir, bu yüzden $-1$'dir ve $-1$'in tek sayı olan bir kuvveti $-1$'dir. Demek ki her $p_i^{e_i}$ modülünde ve $N$ modülünde $a^{r/2} \equiv -1$'dir. $v_i$'lerin hepsi eşit değilse $v \ge 1$'dir ve $r$ çifttir. Bir $j$ için $v_j < v$'dir, bu yüzden $r_j$, $r/2$'yi böler ve $a^{r/2} \equiv 1 \pmod{p_j^{e_j}}$ olur. O zaman $a^{r/2} \not\equiv -1 \pmod N$ olur.

$a_2, \ldots, a_k$'yi sabit tutun. $p_1^{e_1}$ modülündeki tersinir elemanlar grubu, $t$ tek sayı ve $s \ge 1$ olmak üzere mertebesi $2^s t$ olan, bir $g$ üreteçli devirli bir gruptur. $g^i$ kuvvetinin mertebesi $2^s t/\gcd(i, 2^s t)$'dir, bu yüzden mertebesinde 2'nin üssü ancak ve ancak $i$ tek sayı ise $s$'dir. Demek ki tersinir elemanların yarısında $v_1 = s$, yarısında $v_1 < s$'dir ve $v_1$ her değeri en çok $1/2$ olasılıkla alır. Bu yüzden $\Pr[v_1 = v_2] \le 1/2$'dir ve $a$ en çok $1/2$ olasılıkla başarısız olur.
:::

$k$ farklı asal çarpanla sınır $1 - 2^{1-k}$ olur (@exr:rsac-order-bound).

::: algorithm alg:rsac-order-factoring (Bir mertebeyle çarpanlara ayırma)
1. girdi: en az iki farklı asal çarpanı olan, tek sayı olan bir $N$
2. tekrarlayın:
3. $\quad$ $a \leftarrow \{2, \ldots, N - 2\}$ çekin; $g := \gcd(a, N) > 1$ ise: $g$ döndürün
4. $\quad$ $r :=$ $a$'nın $N$ modülündeki mertebesi
5. $\quad$ $r$ çiftse ve $y := a^{r/2} \bmod N$, $N - 1$ değilse: $\gcd(y - 1, N)$ döndürün
:::

Adım 3, her zaman başarısız olan $a = \pm 1$'i dışarıda bırakır, bu yüzden @prop:rsac-order-factoring gereğince her tur en az $1/2$ olasılıkla başarılı olur. Zor olan kısım adım 4'tür. Klasik yolla, $a, a^2, a^3, \ldots$ hesaplanarak yapıldığında yaklaşık $N$ çarpma sürebilir. Shor, bir kuantum bilgisayarın $N$ modülündeki tersinir bir elemanın mertebesini $\log N$ cinsinden polinom zamanda bulduğunu gösterdi [@shor1997]. @alg:rsac-order-factoring ile böyle bir bilgisayar $N$'yi polinom zamanda çarpanlara ayırır. Bu nedenle NIST, Ağustos 2024'te FIPS 203 standardını yayımladı; bu, güvenliği çarpanlara ayırmaya değil, kafesler hakkındaki problemlere dayanan bir anahtar kapsülleme mekanizmasıdır [@fips203].

::: example ex:rsac-order-factoring (2'nin örnek modüldeki mertebesi)
$N = 1\,032\,247 = 1019 \cdot 1013$ ve $a = 2$ için, 2'nin mertebesi 1019 modülünde $1018 = 2 \cdot 509$, 1013 modülünde $92 = 2^2 \cdot 23$'tür. 2'nin üsleri olan 1 ve 2 farklıdır, bu yüzden $a = 2$ iyidir. $N$ modülündeki mertebesi $\operatorname{lcm}(1018, 92) = 46\,828 = 2^2 \cdot 23 \cdot 509$'dur ve $y = 2^{23\,414} \bmod N = 687\,826$'dır; bu, $1019$ ve $1013$ modüllerindeki koordinatlarda $(1, -1)$'dir. Bu yüzden $\gcd(y - 1, N) = 1019$ ve $\gcd(y + 1, N) = 1013$ olur. Mertebe aramayla bulundu, bu da yalnızca oyuncak bir modül için hızlıdır (@exr:rsac-order-compute).
:::

::: pitfall pit:rsac-order-classical (İndirgeme zorluğun yerini değiştirir)
@prop:rsac-order-factoring, klasik bir bilgisayarda çarpanlara ayırmayı kolaylaştırmaz. Bütün işi adım 4'e taşır ve adım 4'teki arama yaklaşık $N$ çarpma sürebilir, bu da eleklerin gerektirdiğinden çok daha fazladır. Bunu yalnızca adım 4 için, kuantum algoritması gibi hızlı bir yöntem değiştirir.
:::

::: check chk:rsac-factoring
1. @ex:rsac-sieve içinde 13 asalı neden çarpan tabanının dışında bırakılır?
2. @ex:rsac-sieve içindeki üç bağıntıdan hangisinin vektörü $(0, 0, 0, 1, 1)$'dir ve 3'ün üssü orada neden çifttir?
3. $N = 1\,032\,247$ için, mertebesi 1019 modülünde $1018$ ve 1013 modülünde $253 = 11 \cdot 23$ olan bir $a$ tersinir elemanı iyi olur muydu?
:::
