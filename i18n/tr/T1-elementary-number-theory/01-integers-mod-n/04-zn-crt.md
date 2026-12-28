---
title: Çin kalan teoremi bir dönüşüm olarak
source: content/T1-elementary-number-theory/01-integers-mod-n/04-zn-crt.md
source_hash: "827095f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, $\gcd(m, n) = 1$ olmak üzere $x \equiv a \pmod m$, $x \equiv b \pmod n$ sisteminin $mn$ modülünde tek bir çözümü olduğunu ispatladı (@thm:chinese-remainder). Burada teoremi iki sınıf kümesi arasında bir dönüşüm olarak okuyacak ve bu dönüşümün toplamları, çarpımları ve tersinir elemanları koruduğunu göreceğiz. Bu sayede $n$ modülündeki her soru, $n$'nin asal kuvvetleri modülündeki sorulara dönüşür.

## Dönüşüm

$m, n \geq 2$ olsun. $mn$ modülündeki bir $x$ sınıfını, onun $m$ modülündeki ve $n$ modülündeki sınıflarından oluşan ikiliye gönderin:
$$ \rho(x) = (x \bmod m, \; x \bmod n) . $$
Bu dönüşüm iyi tanımlıdır: $x \equiv x' \pmod{mn}$ ise $x \equiv x'$ denkliği hem $m$ modülünde hem de $n$ modülünde geçerlidir. İkilileri bileşen bileşen toplar ve çarparız; böylece $\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$ de bir halka olur.

::: theorem thm:zn-crt-map (Çin kalan dönüşümü)
$m, n \geq 2$ ve $\gcd(m, n) = 1$ olsun. $\mathbb{Z}/mn\mathbb{Z}$'den $\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$'ye giden $\rho$ dönüşümü birebir örtendir; ayrıca $\rho(x + y) = \rho(x) + \rho(y)$, $\rho(xy) = \rho(x) \rho(y)$ ve $\rho(1) = (1, 1)$ olur. Bir $x$ sınıfı, ancak ve ancak $\rho(x)$'in iki bileşeni de tersinir eleman ise $mn$ modülünde bir tersinir elemandır.
:::

::: proof
Dönüşüm örtendir, çünkü her $(a, b)$ ikilisi, @thm:chinese-remainder teoremindeki sistemin bir $x$ çözümü için $\rho(x)$'e eşittir. İki kümenin de $mn$ elemanı vardır, bu yüzden örten bir dönüşüm birebir örtendir. Toplam ve çarpım kuralları geçerlidir, çünkü $m$ modülünde ve $n$ modülünde indirgeme toplamları ve çarpımları korur (@prop:pc-congruence-arithmetic).

Tersinir elemanlar için $x y \equiv 1 \pmod{mn}$ olsun. O zaman $\rho(x) \rho(y) = \rho(1) = (1, 1)$ olur, dolayısıyla $\rho(x)$'in iki bileşeni de tersinir elemandır. Tersine, $a$ ve $b$ tersinir elemanlar olmak üzere $\rho(x) = (a, b)$ olsun. $\rho(y) = (a^{-1}, b^{-1})$ olacak biçimde bir $y$ alın; $\rho$ örten olduğundan böyle bir $y$ vardır. O zaman $\rho(xy) = (1, 1) = \rho(1)$ olur ve $\rho$ birebir olduğundan $xy = 1$ bulunur.
:::

::: lean thm:zn-crt-map
:::

@fig:zn-crt-units içindeki resim dönüşümü $15 = 3 \cdot 5$ için çizer. 15 modülündeki sınıflar 3'e 5'lik bir ızgarada yer alır: satırı sınıfın 3 modülündeki sınıfı, sütunu da 5 modülündeki sınıfı belirler. Tersinir elemanlar, 3 modülündeki tersinir elemanların satırlarını ve 5 modülündeki tersinir elemanların sütunlarını doldurur; bu yüzden bunlardan $2 \cdot 4 = 8$ tane vardır.

::: figure fig:zn-crt-units {fig=t1-zn-crt-units width=0.55}
15 modülündeki sınıflar, 3 modülündeki (satırlar) ve 5 modülündeki (sütunlar) kalanlarına göre yerleştirilmiştir. Her hücrede tek bir sınıf vardır, bu yüzden $\rho$ dönüşümü birebir örtendir. Sekiz tersinir eleman (mavi), satırı 1 ya da 2 ve sütunu 1, 2, 3 ya da 4 olan hücrelerdir.
:::

İki taraftaki tersinir elemanları saymak, Euler fonksiyonunun çarpımsal olduğunu yeniden verir (@prop:pc-phi-multiplicative): $\gcd(m, n) = 1$ ise $\varphi(mn) = \varphi(m) \varphi(n)$. İkiden fazla modül olduğunda aynı ispat, $\mathbb{Z}/n\mathbb{Z}$'den, $n$'deki $p^k$ asal kuvvetleri üzerinden alınan $\mathbb{Z}/p^k\mathbb{Z}$ halkalarının çarpımına birebir örten bir dönüşüm verir (@cor:pc-crt-many).

## Çözümleri saymak

$f$ tam sayı katsayılı bir polinom olsun. $\rho$ toplamları ve çarpımları koruduğundan $f(x) \equiv 0 \pmod{mn}$ denkliği ancak ve ancak $f(x) \equiv 0$ hem $m$ modülünde hem de $n$ modülünde sağlanıyorsa sağlanır. Böylece birebir örten $\rho$ dönüşümü, $f$'nin $mn$ modülündeki köklerini, $m$ modülündeki ve $n$ modülündeki köklerden oluşan ikililerle eşler.

::: proposition prop:zn-root-count (Kökleri Çin kalan teoremiyle saymak)
$f$ tam sayı katsayılı bir polinom ve $N(n)$, $\mathbb{Z}/n\mathbb{Z}$'nin $f(x) = 0$ koşulunu sağlayan $x$ elemanlarının sayısı olsun. $\gcd(m, n) = 1$ ise $N(mn) = N(m) N(n)$ olur. Dolayısıyla $n = p_1^{k_1} \cdots p_r^{k_r}$ için şu eşitlik vardır:
$$ N(n) = N(p_1^{k_1}) \cdots N(p_r^{k_r}) . $$
:::

Örneğin $x^2 \equiv 1$ denkliğinin hem 3 modülünde hem de 5 modülünde iki kökü vardır: $\pm 1$. Bu yüzden 15 modülünde dört kökü vardır: 1, 4, 11 ve 14. @fig:zn-root-counts içindeki resim bu denklik için $n \leq 100$ olmak üzere $N(n)$ değerlerini gösterir. Sonraki iki kısım $N(p^k)$ değerini bulur.

## Aralarında asal olmayan modüller

$\gcd(m, n) > 1$ ise $\rho$ dönüşümü birebir değildir. $\mathbb{Z}/12\mathbb{Z}$'den $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$'ye giden dönüşüm hem 0'ı hem 6'yı $(0, 0)$'a gönderir. Bu durumda, @pit:pc-crt-coprime uyarısında söylendiği gibi, bir sistemin çözümü olmayabilir; ama bunu fark etmek kolaydır.

::: proposition prop:zn-crt-general (Herhangi modüllü sistemler)
$m, n \geq 1$, $g = \gcd(m, n)$ ve $L = \operatorname{lcm}(m, n)$ olsun. $x \equiv a \pmod m$, $x \equiv b \pmod n$ sisteminin ancak ve ancak $a \equiv b \pmod g$ ise bir çözümü vardır. Bu durumda çözümleri $L$ modülünde tek bir sınıf oluşturur.
:::

::: proof
$x$ bir çözümse $g$ hem $x - a$'yı hem $x - b$'yi böler, dolayısıyla $g \mid a - b$ olur. Tersine, $g \mid a - b$ olsun. $a + mt \equiv b \pmod n$, yani $mt \equiv b - a \pmod n$ koşulunu sağlayan bir $x = a + mt$ arıyoruz. $g \mid b - a$ olduğundan @thm:zn-linear-congruence gereğince bunun bir $t$ çözümü vardır. $x$ ve $x'$ iki çözümse $m$ ve $n$, $x - x'$ sayısını böler. $m$ ile $n$'nin bir ortak katında her asalın üssü, o asalın $m$ ve $n$'deki üslerinin büyüğünden küçük değildir (@prop:pc-divisors); bu yüzden $L$, $x - x'$ sayısını böler. Ayrıca $L \mid x - x'$ koşulunu sağlayan her $x'$ yine bir çözümdür.
:::

::: example ex:zn-crt-nonprime (4 ve 6 modülleri)
$x \equiv 3 \pmod 4$ ve $x \equiv 5 \pmod 6$ için $g = 2$ sayısı $5 - 3$'ü böler. $x = 3 + 4t$ yazın; o zaman $4t \equiv 2 \pmod 6$, yani $2t \equiv 1 \pmod 3$ ve $t \equiv 2$ olur. Böylece $x = 11$ bulunur ve çözümler 11'in $L = 12$ modülündeki sınıfıdır. $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 6$ sisteminin çözümü yoktur: $x$ hem tek hem çift olmak zorunda kalırdı.
:::

::: check chk:zn-crt
1. $\mathbb{Z}/15\mathbb{Z}$'den $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/5\mathbb{Z}$'ye giden $\rho$ için $\rho(7)$ ve $\rho^{-1}(2, 3)$ değerlerini bulun.
2. $x^2 \equiv 1 \pmod{105}$ denkliğinin kaç kökü vardır?
3. $x \equiv 2 \pmod 9$, $x \equiv 5 \pmod{12}$ sistemini çözün.
:::
