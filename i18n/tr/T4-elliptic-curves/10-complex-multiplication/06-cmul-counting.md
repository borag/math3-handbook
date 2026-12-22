---
title: CM eğrisi üzerinde nokta sayımı
source: content/T4-elliptic-curves/10-complex-multiplication/06-cmul-counting.md
source_hash: "d8529028"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, $p \equiv 3 \pmod 4$ için $y^2 = x^3 - x$ eğrisinin $\mathbb{F}_p$ üzerindeki noktalarını saydı (@prop:ecff-x3-minus-x). $p \equiv 1 \pmod 4$ için Gauss'un $a_p = 2A$ formülünü belirtti ve ispatı için kaynak gösterdi (@sec:ecff-supersingular). Bu kısım formülü $[i]$ ile ispatlar.

## Frobenius ve [i]

$p$ tek sayı olan bir asal olsun ve $E : y^2 = x^3 - x$ eğrisini $\mathbb{F}_p$ üzerinde alalım. Diskriminantı $64 \neq 0$'dır. $i^2 = -1$ olacak şekilde bir $i \in \mathbb{F}_{p^2}$ seçin. $[i](x, y) = (-x, iy)$ formülü, $E$'nin $\overline{\mathbb{F}}_p$ üzerinde bir endomorfizmasını tanımlar. Bölüm 9'daki argüman $[i]^2 = [-1]$ ve $\deg(a + b[i]) = a^2 + b^2$ sonuçlarını verir (@sec:isog-endomorphisms). $[i]^2 = [-1]$ bağıntısı formülden hemen çıkar. Derece formülü ise $t = 0$ ile @thm:isog-endomorphism-classification teoreminin 1. maddesinden gelir. İkisi de 2'den farklı her karakteristikte geçerlidir. $\varphi(x, y) = (x^p, y^p)$ Frobenius endomorfizması olsun (@def:ecff-frobenius). O zaman
$$ \varphi[i](x, y) = \bigl((-x)^p, \ (iy)^p\bigr) = (-x^p, \ i^p y^p) . $$
$i^p = i \cdot (i^2)^{(p - 1)/2} = (-1)^{(p - 1)/2} i$ olduğundan iki durum vardır.

- $p \equiv 1 \pmod 4$ ise $i^p = i$ olur, yani $i \in \mathbb{F}_p$ ve $\varphi[i] = [i]\varphi$ olur.
- $p \equiv 3 \pmod 4$ ise $i^p = -i$ olur, yani $\varphi[i] = [-i]\varphi = -[i]\varphi$ olur.

İkinci durumda $2[i]\varphi \neq 0$ olduğundan $\varphi$ ile $[i]$ değişmeli değildir, yani $\varphi[i] \neq [i]\varphi$ olur. Dolayısıyla @thm:isog-endomorphism-classification teoreminin 3. maddesi gereğince $E$ süpertekildir. @prop:ecff-x3-minus-x de bunu bulmuştu. Birinci durumda ise sıradaki teorem $\varphi$'nin $\mathbb{Z}[[i]]$ içinde olduğunu gösterir.

::: theorem thm:cmul-gaussian-count (Gauss formülü)
$p \equiv 1 \pmod 4$ bir asal sayı ve $E : y^2 = x^3 - x$ eğrisi $\mathbb{F}_p$ üzerinde olsun. Şu koşulları sağlayan $A$ ve $B$ tam sayıları vardır:
$$ p = A^2 + B^2 , \qquad B \text{ çift sayı} , \qquad A + B \equiv 1 \pmod 4 . $$
Bu koşullar $A$'yı, $B$'yi ise işaret farkıyla belirler. Ayrıca $a_p = 2A$ ve $\#E(\mathbb{F}_p) = (A - 1)^2 + B^2$ olur.
:::

::: proof
Önce sekiz nokta bulalım. $x^3 - x = x(x - 1)(x + 1)$ kübiği $\mathbb{F}_p$ üzerinde parçalanır, dolayısıyla $E[2] = \{O, (0, 0), (1, 0), (-1, 0)\}$ kümesi $E(\mathbb{F}_p)$ içindedir. $y \neq 0$ olan bir $P = (x, y)$ noktası için teğetin eğimi $\lambda = (3x^2 - 1)/(2y)$'dir ve
$$ x(2P) = \lambda^2 - 2x = \frac{(3x^2 - 1)^2 - 8x(x^3 - x)}{4y^2} = \frac{(x^2 + 1)^2}{4y^2} . $$
Demek ki $2P = (0, 0)$ olur ancak ve ancak $x^2 = -1$, yani $x = \pm i$ ise. $x = i$ için $y^2 = i^3 - i = -2i = (1 - i)^2$, $x = -i$ için $y^2 = 2i = (1 + i)^2$ buluruz. Bu yüzden $(i, \pm(1 - i))$ ve $(-i, \pm(1 + i))$ noktalarının dördünde de $2P = (0, 0)$ olur ve $i \in \mathbb{F}_p$ olduğundan bu noktalar $E(\mathbb{F}_p)$ içindedir. $E[2]$ ile birlikte bu noktalar, mertebesi 8 olan $\{P : 2P \in \{O, (0, 0)\}\}$ alt grubunu oluşturur. Lagrange teoremi gereğince $8$, $\#E(\mathbb{F}_p)$ sayısını böler.

Şimdi $E$'nin sıradan olduğunu gösterelim. Hasse sınırı gereğince (@thm:ecff-hasse) $|a_p| \le 2\sqrt{p} < p$ olur. Bu yüzden $p \mid a_p$ ise $a_p = 0$ ve $\#E(\mathbb{F}_p) = p + 1 \equiv 2 \pmod 4$ olur. Bu sayı 8'in katı değildir. Dolayısıyla $p \nmid a_p$ ve @def:ecff-supersingular gereğince $E$ sıradandır.

Şimdi $\varphi \in \mathbb{Z}[[i]]$ olduğunu gösterelim. @thm:isog-endomorphism-classification teoreminin, $\mathbb{F}_q$ üzerindeki eğriler için andığımız 3. maddesi, $\operatorname{End}(E)$'nin bir kuaterniyon cebirinde düzen olmadığını söyler. $\operatorname{End}(E)$, $[i]$'yi içerir, bu yüzden 2. madde gereğince bir sanal kuadratik $K$ cisminde düzendir. $K$ cismi $[i]^2 = -1$ olan $[i]$'yi içerir, dolayısıyla $K = \mathbb{Q}([i])$ olur, yani $\mathbb{Q}(i)$'nin bir kopyasıdır. @thm:cmul-orders gereğince $K$'nin her düzeni $\mathcal{O}_K$ içindedir ve 1. maddede $d = 1$ alınırsa $\mathcal{O}_K = \mathbb{Z}[[i]]$ olur. Böylece $\mathbb{Z}[[i]] \subseteq \operatorname{End}(E) \subseteq \mathbb{Z}[[i]]$ ve $A$, $B$ tam sayıları için $\varphi = A + B[i]$ olur.

Gerisini dereceler verir. @prop:ecff-degree (a) gereğince $p = \deg\varphi = A^2 + B^2$ olur. @prop:ecff-degree (b) gereğince $1 - \varphi$ endomorfizması ayrılabilirdir. Bu yüzden çekirdeği olan $E(\mathbb{F}_p)$, @thm:ecff-hasse ispatındaki gibi $\deg(1 - \varphi)$ tane noktadan oluşur. Dolayısıyla
$$ \#E(\mathbb{F}_p) = \deg\bigl((1 - A) - B[i]\bigr) = (1 - A)^2 + B^2 = p + 1 - 2A , $$ {#eq:cmul-gauss-count}
ve $a_p = 2A$ olur.

Kongrüanslar $8 \mid (1 - A)^2 + B^2$ koşulundan gelir. $p$ tek sayı olduğundan $A$ ile $B$'den biri tek sayı, öteki çift sayıdır. $B$ tek sayı, $A$ çift sayı olsaydı $(1 - A)^2$ ve $B^2$ sayılarının ikisi de $1 \pmod 8$ olurdu ve toplam $2 \pmod 8$ olurdu. Demek ki $A$ tek sayı, $B$ çift sayıdır. Şimdi $(1 - A)^2$ sayısı, $(1 - A)/2$'nin çift ya da tek sayı olmasına göre sırasıyla $0$ ya da $4 \pmod 8$ olur. Aynısı $B^2$ ve $B/2$ için de geçerlidir. Toplam ancak ve ancak $(1 - A)/2$ ile $B/2$ ikisi birden çift sayı ya da ikisi birden tek sayı ise $0 \pmod 8$ olur. Bu da $4 \mid 1 - A - B$ demektir, yani $A + B \equiv 1 \pmod 4$.

Son olarak tekliği gösterelim. @prop:sqs-r2 gereğince $r_2(p) = 4(1 + \chi(p)) = 8$ olur. $A$ tek sayı ve $B \neq 0$ çift sayı olduğundan $(\pm A, \pm B)$ ve $(\pm B, \pm A)$ olmak üzere sekiz çift birbirinden farklıdır. Böylece bunlar, $p$'nin iki kare toplamı olarak bütün yazılışlarıdır. “$B$ çift sayı” koşulu $(\pm A, \pm B)$ biçimindeki dört çifti seçer. $A$ yerine $-A$ yazmak $A + B$ sayısını $2A \equiv 2 \pmod 4$ kadar değiştirir, bu yüzden son koşul $A$'nın işaretini belirler. $B$ yerine $-B$ yazmak $A + B$ sayısını $2B \equiv 0 \pmod 4$ kadar değiştirir, dolayısıyla $B$'nin iki işareti de kalır.
:::

$B$'nin iki işareti, $i$'nin iki seçimine karşılık gelir, çünkü $i$ yerine $-i$ yazmak $[i]$ yerine $-[i]$ yazmak demektir.

Teorem, 50'ye kadar olan asal sayılar için aşağıdaki değerleri verir. @fig:cmul-gaussian bunları 200'e kadar çizer. Her satır bir nokta sayımıyla uyuşur.

| $p$ | $(A, B)$ | $a_p = 2A$ | $\#E(\mathbb{F}_p)$ |
|---|---|---|---|
| 5 | $(-1, 2)$ | $-2$ | 8 |
| 13 | $(3, 2)$ | 6 | 8 |
| 17 | $(1, 4)$ | 2 | 16 |
| 29 | $(-5, 2)$ | $-10$ | 40 |
| 37 | $(-1, 6)$ | $-2$ | 40 |
| 41 | $(5, 4)$ | 10 | 32 |

$p = 13$ için elle hesap yapalım. $13 = 3^2 + 2^2$ olduğundan $B$'nin çift sayı olduğu adaylar $(\pm 3, \pm 2)$ çiftleridir. $A + B$ toplamı $A = 3$ için $5$ ya da $1$, $A = -3$ için $-1$ ya da $-5$ olur. Böylece $A = 3$, $a_{13} = 6$ ve $\#E(\mathbb{F}_{13}) = 2^2 + 2^2 = 8$ bulunur. Burada $E(\mathbb{F}_{13})$, ispatta bulunan mertebesi 8 olan alt grubun tam kendisidir.

::: figure fig:cmul-gaussian {fig=t4-cmul-gaussian width=0.8}
$y^2 = x^3 - x$ eğrisinin $\mathbb{F}_p$ üzerindeki $\varphi = A \pm B[i]$ Frobenius endomorfizmaları, 200'ün altındaki $p \equiv 1 \pmod 4$ olan 21 asal sayı için $A \pm Bi$ Gauss tam sayıları olarak çizilmiştir. 42 dolu nokta $\sqrt{p}$ yarıçaplı çemberler üzerindedir; bu çemberlerden yalnızca $p = 5$, $13$ ve $197$ için olanlar çizilmiştir. Küçük gri noktalar pencere içindeki $1 + (2 + 2i)\mathbb{Z}[i]$ noktalarını gösterir ve her dolu nokta bunlardan biridir.
:::

$A$ tek sayı, $B$ çift sayı ve $A + B \equiv 1 \pmod 4$ olan noktalar $1 + (2 + 2i)\mathbb{Z}[i]$ kümesidir, çünkü $1 + (2 + 2i)(u + vi) = (1 + 2u - 2v) + (2u + 2v)i$ olur ve tersine, böyle her $A + Bi$ sayısı $u = (A + B - 1)/4$ ve $v = (B - A + 1)/4$ tam sayılarından elde edilir. Yani teorem, normu 8 olan $2 + 2i$ modülünde $\varphi \equiv 1$ olduğunu söyler. @exr:cmul-gaussian-factor bunu $2 + 2[i]$ izojenisi üzerinden ikinci bir yolla türetir.

## y^2 = x^3 + 1 eğrisi

Aynı yöntem $E : y^2 = x^3 + 1$ eğrisi ve @eq:cmul-omega içindeki $[\omega]$ için de işe yarar. Burada $\omega$, $p \ge 5$ bir asal sayı olmak üzere $\overline{\mathbb{F}}_p$ içinde $x^2 + x + 1$ polinomunun bir köküdür. @eq:cmul-omega-relation bağıntısı ve @eq:cmul-omega-degree derece formülü, $\mathbb{F}_p$ üzerinde aynı ispatlarla geçerlidir. $\omega^p$ de $x^2 + x + 1$ polinomunun bir kökü olduğundan $\varphi[\omega] = [\omega^p]\varphi$ olur. $p \equiv 2 \pmod 3$ için $\mathbb{F}_p^\times$ grubunda mertebesi 3 olan eleman yoktur, bu yüzden $\omega^p = \omega^2$ olur. O zaman $\varphi$ ile $[\omega]$ değişmeli değildir ve @prop:ecff-x3-plus-1 önermesinin bulduğu gibi $E$ süpertekildir. $p \equiv 1 \pmod 3$ için $\omega \in \mathbb{F}_p$ ve $\varphi[\omega] = [\omega]\varphi$ olur.

::: proposition prop:cmul-eisenstein-count (y^2 = x^3 + 1 üzerinde nokta sayımı)
$p \equiv 1 \pmod 3$ bir asal sayı ve $E : y^2 = x^3 + 1$ eğrisi $\mathbb{F}_p$ üzerinde olsun. Şu koşulları sağlayan $a$ ve $b$ tam sayıları vardır:
$$ p = a^2 - ab + b^2 , \qquad a \text{ tek sayı} , \qquad b \text{ çift sayı} , \qquad a + b \equiv 1 \pmod 3 . $$
Böyle her çift için $a_p = 2a - b$ ve $\#E(\mathbb{F}_p) = (1 - a)^2 + (1 - a)b + b^2$ olur.
:::

::: proof
Burada $p \ge 7$ olduğundan 2 ve 3, $\mathbb{F}_p$ içinde tersinirdir. Önce 12 nokta bulalım. $x^3 + 1$ polinomunun $-1$, $-\omega$, $-\omega^2$ kökleri $\mathbb{F}_p$ içindedir, dolayısıyla $E[2] \subseteq E(\mathbb{F}_p)$ olur. $y \neq 0$ olan $P = (x, y)$ için teğet eğimi $\lambda = 3x^2/(2y)$'dir ve
$$ x(2P) = \lambda^2 - 2x = \frac{9x^4 - 8x(x^3 + 1)}{4y^2} = \frac{x(x^3 - 8)}{4y^2} . $$
Demek ki $2P \in \{(0, 1), (0, -1)\}$ olur ancak ve ancak $x = 0$ ya da $x^3 = 8$ ise. $8 + 1 = 9$ olduğundan bu, $(0, \pm 1)$ noktalarını ve $k = 0, 1, 2$ için $(2\omega^k, \pm 3)$ olan altı noktayı verir. Örneğin $(2, 3)$ noktasında $\lambda = 2$ olduğundan $2(2, 3) = (0, 2 \cdot 2 - 3) = (0, 1)$ olur. Kısım 10.1 gereğince $\{O, (0, 1), (0, -1)\}$, $1 - [\omega]$ dönüşümünün çekirdeğidir ve mertebesi 3 olan bir alt gruptur. $2P$'nin bu kümede olduğu 12 nokta $E(\mathbb{F}_p)$'nin bir alt grubunu oluşturur, dolayısıyla $12$, $\#E(\mathbb{F}_p)$ sayısını böler.

$p \mid a_p$ ise Hasse sınırı gereğince $a_p = 0$ olur ve $\#E(\mathbb{F}_p) = p + 1 \equiv 2 \pmod 3$ olur. Bu sayı 12'nin katı değildir. Demek ki $E$ sıradandır. @thm:cmul-gaussian-count ispatındaki gibi $\operatorname{End}(E)$, $K = \mathbb{Q}([\omega])$ cisminde bir düzendir ve $K$, $\mathbb{Q}(\sqrt{-3})$'ün bir kopyasıdır. @thm:cmul-orders teoreminin 1. maddesinde $d = 3$ alınırsa $\mathcal{O}_K = \mathbb{Z}[(1 + \sqrt{-3})/2] = \mathbb{Z}[\omega]$ olur, çünkü $(1 + \sqrt{-3})/2 = 1 + \omega$'dır. Dolayısıyla $a$ ve $b$ tam sayıları için $\varphi = a + b[\omega]$ olur. @eq:cmul-omega-degree gereğince $p = \deg\varphi = a^2 - ab + b^2$ ve
$$ \#E(\mathbb{F}_p) = \deg\bigl((1 - a) - b[\omega]\bigr) = (1 - a)^2 + (1 - a)b + b^2 = p + 1 - (2a - b) . $$
Böylece bu çift için $a_p = 2a - b$ olur.

$N(x, y) = x^2 - xy + y^2$ yazalım. $x$ ya da $y$ tek sayı ise $N(x, y)$ tek sayıdır; bunu tek-çift, çift-tek ve tek-tek olmak üzere üç durum gösterir. $4$, $N(1 - a, -b) = \#E(\mathbb{F}_p)$ sayısını böldüğünden $1 - a$ ve $b$ çift sayıdır. Ayrıca $N(x, y) = (x + y)^2 - 3xy \equiv (x + y)^2 \pmod 3$ olur. $3$, $N(1 - a, -b)$ sayısını böldüğünden $3 \mid 1 - a - b$ elde ederiz. Böylece $(a, b)$ çifti bu üç özelliğe sahiptir.

Son olarak $(a', b')$ bu özelliklere sahip herhangi bir çift olsun ve $\mathbb{Z}[\omega]$ içinde $\pi = a + b\omega$ ile $\alpha = a' + b'\omega$ alalım. İkisinin de normu $p$'dir. $\mathbb{Z}[\omega]$ halkası tek türlü çarpanlama bölgesidir ve 2 ile $1 - \omega$ bu halkanın asallarıdır (@exr:ufd-eisenstein-integers). @exr:ufd-norm-prime alıştırmasındaki argüman gereğince, normu asal olan bir eleman indirgenemezdir. Bu yüzden $\alpha$, $p = \pi\bar{\pi}$ sayısını böler ve bir $u$ tersinir elemanı için $\alpha = u\pi$ ya da $\alpha = u\bar{\pi}$ olur. $(a', b')$ üzerindeki koşullar, $\alpha - 1$ sayısının 2 ile ve $1 - \omega$ ile bölündüğünü söyler, çünkü $\omega \equiv 1 \pmod{1 - \omega}$ ve $(1 - \omega) \cap \mathbb{Z} = 3\mathbb{Z}$'dir. Aynısı $\pi$ için ve $\bar{\pi} = (a - b) - b\omega$ için de geçerlidir.

$\alpha = u\pi$ olsun. O zaman $\alpha - \pi = (u - 1)\pi$ sayısı 2 ile ve $1 - \omega$ ile bölünür. $\pi$'nin normu olan $p$, 6 ile aralarında asal olduğundan bu asallardan hiçbiri $\pi$'yi bölmez. Böylece ikisi de $u - 1$'i böler ve $12 \mid N(u - 1)$ olur. $u \neq 1$ olan beş tersinir eleman için $u - 1$ sayısının normu 4, 3, 1, 3 ya da 1'dir. Dolayısıyla $u = 1$ ve $\alpha = \pi$ olur. Aynı biçimde $\alpha = u\bar{\pi}$ olması $\alpha = \bar{\pi}$ olmasını gerektirir ve bu durumda $2(a - b) - (-b) = 2a - b$ olur. Yani her çift aynı $a_p$ değerini verir.
:::

$p = 7$ için $(a, b) = (-1, 2)$ çiftinde $1 + 2 + 4 = 7$ olur, $a$ tek sayı, $b$ çift sayı ve $a + b = 1$'dir. Önerme $a_7 = -4$ ve $\#E(\mathbb{F}_7) = 4 + 4 + 4 = 12$ verir. Diğer çift $\bar{\pi}$'den gelen $(-3, -2)$ çiftidir. $p = 13$ için $(3, 4)$ çifti $a_{13} = 2$ ve 12 nokta verir.

## Genel örüntü

İki eğri için de $K$, karmaşık çarpım cismi olsun. $K$ içinde parçalanan bir $p = \pi\bar{\pi}$ asalında indirgenmiş eğri sıradandır ve Frobenius'un normu $p$'dir. Diğer asallarda ise süpertekildir. Deuring bunu, $\mathcal{O}_K$ ile karmaşık çarpımı olan her eğri için ve iyi indirgemenin olduğu her asalda ispatladı [@deuring1941]. Biz bunu [@cox2013, Kısım 14] kaynağından aktarıyoruz.

Parçalanma durumunda $D = d_K$ olmak üzere $\pi = (t + s\sqrt{D})/2$ yazın. O zaman $\operatorname{Tr}\pi = t$ ve $4p = t^2 + |D|s^2$ olur. Bu, Kısım 10.5'teki Atkin ve Morain denklemidir. $y^2 = x^3 - x$ için $D = -4$, $t = 2A$ ve $s = B$ olur. Teori, genel olarak $t$'nin işaretini açık bırakır. Bizim iki eğrimizde işareti mertebesi 2 ve 3 olan noktalar belirledi.

::: check chk:cmul-counting
1. $53 = 7^2 + 2^2$ eşitliğini kullanarak $y^2 = x^3 - x$ eğrisi için $\mathbb{F}_{53}$ üzerinde $A$ ve $a_{53}$ değerlerini bulun.
2. @thm:cmul-gaussian-count teoremi neden her $p \equiv 1 \pmod 4$ için $\#E(\mathbb{F}_p) \ge 8$ verir?
3. $\mathbb{F}_{19}$ üzerinde $y^2 = x^3 + 1$ eğrisi için $b > 0$ olan $(a, b)$ çiftini ve nokta sayısını bulun.
:::
