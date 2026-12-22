---
title: Weierstrass denklemleri
source: content/T4-elliptic-curves/02-group-law/04-glaw-weierstrass.md
source_hash: "6143f955"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, @sec:glaw-formulas içindeki ve her karakteristikte işe yarayan uzun biçimi inceler. Eğrinin ne zaman tekil olmadığına karar veren nicelikleri bu biçime bağlar.

## Genel denklem

::: definition def:glaw-weierstrass (Weierstrass denklemi)
$K$ bir cisim olsun. $K$ üzerinde bir **Weierstrass denklemi** (Weierstrass equation) şu biçimde bir denklemdir:
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 $$ {#eq:glaw-weierstrass}
burada $a_1, a_2, a_3, a_4, a_6 \in K$'dir. Denklemin projektif biçimi şudur:
$$ y^2z + a_1xyz + a_3yz^2 = x^3 + a_2x^2z + a_4xz^2 + a_6z^3 . $$
Denklemi $[a_1, a_2, a_3, a_4, a_6]$ diye yazarız.
:::

$z = 0$ doğrusu eğriyi yalnızca $O = [0 : 1 : 0]$ noktasında, üç kez keser ve $z$'ye göre türev $O$'da 1'dir. Demek ki $O$, her Weierstrass denkleminin tekil olmayan bir bükümüdür.

## Tam kareye ve tam küpe tamamlama

$K$'nin karakteristiği 2'den farklı olsun. $\eta = 2y + a_1x + a_3$ koyun. O zaman $\eta^2 = 4y^2 + 4y(a_1x + a_3) + (a_1x + a_3)^2$ olur ve @eq:glaw-weierstrass ilk iki terimi $4(x^3 + a_2x^2 + a_4x + a_6)$ biçimine getirir. Böylece şu elde edilir:
$$ \eta^2 = 4x^3 + b_2x^2 + 2b_4x + b_6 , $$ {#eq:glaw-square}
burada şunlar alınmıştır:
$$ b_2 = a_1^2 + 4a_2 , \qquad b_4 = 2a_4 + a_1a_3 , \qquad b_6 = a_3^2 + 4a_6 . $$
Karakteristik ayrıca 3'ten de farklı olsun. $x = x' - b_2/12$ dönüşümü $b_2x^2$ terimini yok eder. Tam sayıları korumak için $x = (X - 3b_2)/36$ ve $\eta = Y/108$ yazın. O zaman @eq:glaw-square şuna dönüşür:
$$ Y^2 = X^3 - 27c_4X - 54c_6 , $$ {#eq:glaw-short-from-long}
burada şunlar alınmıştır:
$$ c_4 = b_2^2 - 24b_4 , \qquad c_6 = -b_2^3 + 36b_2b_4 - 216b_6 . $$
@exr:glaw-xy-weierstrass alıştırması bunu $y^2 + xy = x^3 - 1$ için yapar.

## Diskriminant

Bir nicelik daha gerekir. Şunu koyun:
$$ b_8 = a_1^2a_6 + 4a_2a_6 - a_1a_3a_4 + a_2a_3^2 - a_4^2 . $$

::: definition def:glaw-discriminant (Diskriminant ile b ve c nicelikleri)
$[a_1, a_2, a_3, a_4, a_6]$ Weierstrass denklemi için $b_2, b_4, b_6, b_8$ ve $c_4, c_6$ nicelikleri, yukarıda verilen ve $a_i$ katsayılarına bağlı olan polinomlardır. **Weierstrass denkleminin diskriminantı** (discriminant of the Weierstrass equation) şudur:
$$ \Delta = -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6 . $$ {#eq:glaw-delta}
:::

Bunlar $a_i$'lerin tam sayı katsayılı polinomlarıdır, bu yüzden her cisimde anlamlıdır. Bir sayfalık cebir iki özdeşliği doğrular:
$$ 4b_8 = b_2b_6 - b_4^2 , \qquad 1728\Delta = c_4^3 - c_6^2 . $$ {#eq:glaw-identities}
$b_i$ ve $c_i$ niceliklerinin ağırlığı $i$, $\Delta$'nın ağırlığı 12'dir. $[0, 0, 0, a, b]$ kısa biçimi için $c_4 = -48a$, $c_6 = -864b$ ve $\Delta = -16(4a^3 + 27b^2)$ bulunur.

Karakteristik 2 değilse @eq:glaw-square eşitliğini, $f$ monik olmak üzere $\eta^2 = 4f(x)$ diye yazın. Doğrudan açılım $\Delta = 16 \operatorname{disc}(f)$ verir. Burada $\operatorname{disc}(f)$, [[polynomial-discriminant|polinomun diskriminantıdır]] (@def:cgal-discriminant).

Bu cildin sürekli kullanılan eğrilerinin değerleri şöyledir.

| eğri | $[a_1, a_2, a_3, a_4, a_6]$ | $c_4$ | $c_6$ | $\Delta$ |
|:---|:---|---:|---:|---:|
| $y^2 = x^3 - 2$ | $[0, 0, 0, 0, -2]$ | 0 | 1728 | $-1728$ |
| $y^2 = x^3 + 1$ | $[0, 0, 0, 0, 1]$ | 0 | $-864$ | $-432$ |
| $y^2 = x^3 - x$ | $[0, 0, 0, -1, 0]$ | 48 | 0 | 64 |
| $y^2 + y = x^3 - x$ | $[0, 0, 1, -1, 0]$ | 48 | $-216$ | 37 |
| $y^2 + xy = x^3 - 1$ | $[1, 0, 0, 0, -1]$ | 1 | 863 | $-431$ |

Kondüktörü 37 olan eğri için $b_4 = -2$, $b_6 = 1$ ve $\Delta = 64 - 27 = 37$'dir.

## Tekil olmayan denklemler

::: definition def:glaw-elliptic-curve (Cisim üzerinde eliptik eğri)
$K$ cismi üzerinde bir eliptik eğri, projektif eğrisi tekil olmayan ve $O = [0 : 1 : 0]$ noktasıyla birlikte düşünülen bir Weierstrass denklemidir; bu, **cisim üzerinde eliptik eğri** (elliptic curve over a field) kavramıdır. Grubu $E(K)$, eğrinin koordinatları $K$ içinde olan noktalarının kümesidir ve işlemi @def:glaw-group içindeki işlemdir.
:::

Yasanın tanımı yalnızca doğruları, $O$ bükümünü ve indirgenemezliği kullanır, bu yüzden uzun biçim için de anlamlıdır. Karakteristik 2 ve 3'te birleşme özelliği @sec:glaw-associativity kapsamında değildir; bkz. [@silverman2009, Önerme III.3.4(e)].

::: theorem thm:glaw-nonsingular-delta (Diskriminant tekil noktaları saptar)
$K$ üzerinde bir Weierstrass denklemi ancak ve ancak $\Delta \neq 0$ ise tekil değildir.
:::

::: proof
$O$ tekil olmadığından yalnızca afin noktalar önemlidir ve $K$'yi cebirsel kapalı alabiliriz. $F$, @eq:glaw-weierstrass eşitliğinin iki yanının farkı olsun.

Karakteristik 2'den farklı olsun. $(x, \eta)$ koordinatlarında eğri $\eta^2 = 4f(x)$ olur ve bir nokta ancak ve ancak $\eta = 0$ ve $x$, $f$'nin çift katlı kökü ise tekildir. Böyle bir kök ancak ve ancak $\Delta = 16\operatorname{disc}(f) = 0$ ise vardır.

Karakteristik 2 olsun. $K$ içinde $2 = 0$ ve $3 = 1$ olduğundan $F_y = a_1x + a_3$ ve $F_x = a_1y + x^2 + a_4$ olur. @eq:glaw-delta eşitliğini 2 modülünde indirgemek $\Delta = a_1^4b_8 + a_3^4 + a_1^3a_3^3$ verir; burada $b_8 = a_1^2a_6 + a_1a_3a_4 + a_2a_3^2 + a_4^2$'dir.

$a_1 = 0$ ise $\Delta = a_3^4$ olur. $a_3 \neq 0$ iken $F_y = a_3$ hiçbir yerde sıfır olmaz ve eğri tekil değildir. $a_3 = 0$ iken $x_0^2 = a_4$ olacak biçimde bir $x_0$ ve $y_0^2 = x_0^3 + a_2x_0^2 + a_4x_0 + a_6$ olacak biçimde bir $y_0$ alın. O zaman $(x_0, y_0)$ tekil bir noktadır.

$a_1 \neq 0$ ise $F_y = 0$ ve $F_x = 0$ denklemlerinin tek çözümü $x_0 = a_3/a_1$, $y_0 = (x_0^2 + a_4)/a_1$'dir. Eğri ancak ve ancak $F(x_0, y_0) = 0$ ise tekildir. Açınca karakteristik 2'de $a_1^6 F(x_0, y_0) = \Delta$ bulunur ve iddia çıkar.
:::

Karakteristik 2'de kısa biçimde $a_1 = a_3 = 0$ olur, dolayısıyla $\Delta = 0$ çıkar. Buna karşılık $y^2 + y = x^3$ için $\Delta = 1$'dir.

::: example ex:glaw-delta-f5 (Aynı denklem iki cisimde)
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisi için $\Delta = -496 \equiv 4$ olur, yani bu bir eliptik eğridir ve @sec:glaw-fields kısmı onun dokuz noktasını bulur. Şimdi $y^2 = x^3 + 2x + 2$ eğrisini alın. $\mathbb{Q}$ üzerinde $\Delta = -16(32 + 108) = -2240 = -2^6 \cdot 5 \cdot 7$ olur ve bu 0 değildir. $\mathbb{F}_5$ üzerinde aynı denklem için $\Delta = 0$ olur. Gerçekten $x^3 + 2x + 2 \equiv (x - 1)^2(x + 2) \pmod 5$ olur. Bölüm 3, 5 asalına kötü indirgeme asalı der.
:::

## Algoritma

::: algorithm alg:glaw-invariants (Bir Weierstrass denkleminin değişmezleri)
Girdi: $K$ cisminde $a_1, a_2, a_3, a_4, a_6$ katsayıları.
1. $b_2 \gets a_1^2 + 4a_2$; $b_4 \gets 2a_4 + a_1a_3$; $b_6 \gets a_3^2 + 4a_6$
2. $b_8 \gets a_1^2a_6 + 4a_2a_6 - a_1a_3a_4 + a_2a_3^2 - a_4^2$
3. $c_4 \gets b_2^2 - 24b_4$; $c_6 \gets -b_2^3 + 36b_2b_4 - 216b_6$
4. $\Delta \gets -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6$
5. $\Delta \neq 0$ ise: $j \gets c_4^3/\Delta$ (@sec:glaw-j-invariant)
6. $b_2, b_4, b_6, b_8, c_4, c_6, \Delta$ ve $j$ değerlerini döndürün
:::

`examples/T4/ellcurve/invariants.go` içindeki `Invariants` ve `J` yöntemleri bu adımları $\mathbb{Q}$ ve $\mathbb{F}_p$ üzerinde uygular. Testler yukarıdaki tabloyu ve @eq:glaw-identities özdeşliklerini kontrol eder.

::: check chk:glaw-weierstrass
1. $y^2 + xy + y = x^3$ denklemini $[a_1, a_2, a_3, a_4, a_6]$ olarak yazın ve $b_2$, $b_4$, $b_6$ değerlerini bulun.
2. $y^2 = x^3 + 1$ eğrisi $\mathbb{F}_3$ üzerinde tekil olmayan bir eğri midir?
3. $a_5$ katsayısı neden görünmez?
:::
