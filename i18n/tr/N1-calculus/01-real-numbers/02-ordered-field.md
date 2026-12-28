---
title: Sıralı cismin aksiyomları
source: content/N1-calculus/01-real-numbers/02-ordered-field.md
source_hash: "d6982340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul cebiri kısa bir kurallar listesiyle çalışır. Örneğin $a + b = b + a$ ve “$a < b$ ise $a + c < b + c$” bu kurallardandır. Listeyi eksiksiz yazıyoruz, çünkü bu cildin her ispatı ona dayanır. Listenin üç grubu vardır: iki işlemin kuralları, sıralamanın kuralları ve @sec:completeness-axiom kısmında boşluklar için bir kural daha.

::: definition def:reals-ordered-field (Sıralı cisim)
$0 \neq 1$ olan iki elemanı, $+$ ve $\cdot$ adlı iki işlemi ve bir $<$ bağıntısı olan ve $F$ içindeki bütün $x, y, z$ için aşağıdaki kuralları sağlayan bir $F$ kümesine **sıralı cisim** (ordered field) denir.

- (A1) $x + y = y + x$ ve $(x + y) + z = x + (y + z)$.
- (A2) $x + 0 = x$.
- (A3) Her $x$ için $x + (-x) = 0$ olan bir $-x$ negatifi vardır.
- (M1) $xy = yx$ ve $(xy)z = x(yz)$.
- (M2) $x \cdot 1 = x$.
- (M3) Her $x \neq 0$ için $x x^{-1} = 1$ olan bir $x^{-1}$ tersi vardır.
- (D) $x(y + z) = xy + xz$.
- (O1) $x < y$, $x = y$, $y < x$ ifadelerinden tek bir tanesi doğrudur.
- (O2) $x < y$ ve $y < z$ ise $x < z$.
- (O3) $x < y$ ise $x + z < y + z$.
- (O4) $x < y$ ve $0 < z$ ise $xz < yz$.
:::

::: lean def:reals-ordered-field
:::

A1 ile D arasındaki kurallar $F$'yi bir cisim yapar: toplama, çıkarma, çarpma ve bölme yapmanızı sağlar. O1 ile O4 arasındaki kurallar $F$'yi sıralı bir cisim yapar. $x + (-y)$ yerine $x - y$, $x y^{-1}$ yerine $x / y$, $y < x$ yerine $x > y$ ve “$x < y$ ya da $x = y$” yerine $x \le y$ yazarız. $x > 0$ ise $x$ sayısı pozitiftir, $x < 0$ ise negatiftir.

Rasyonel sayılar $\mathbb{Q}$, olağan işlemler ve sıralamayla sıralı bir cisim oluşturur. Sonraki kısmın getirdiği gerçek sayılar cismi de öyledir. $1 + 1 = 0$ olan $\{0, 1\}$ kümesi bir cisimdir, ama @ex:reals-no-order ile gösterildiği gibi O1-O4 aksiyomlarını sağlayan bir sıralaması yoktur.

## Bunlardan çıkan kurallar

Denklemler ve eşitsizlikler için okul cebirinin bütün kuralları bu on bir aksiyomdan çıkar. Yöntemi görmeniz için bazılarını burada ispatlıyoruz, diğerlerini alıştırmalara bırakıyoruz.

::: proposition prop:reals-order-rules (Sıralama kuralları)
Sıralı bir cisimde, bütün $x, y, z$ için:

1. $0 \cdot x = 0$ ve $(-1)x = -x$.
2. $x < y$ ise $-y < -x$. Özel olarak, ancak ve ancak $-x < 0$ ise $x > 0$ olur.
3. $x^2 \ge 0$ olur ve eşitlik yalnızca $x = 0$ için geçerlidir. Özel olarak $1 > 0$.
4. $x < y$ ve $z < 0$ ise $xz > yz$.
5. $0 < x < y$ ise $0 < 1/y < 1/x$.
6. $x \le y$ ve $u \le v$ ise $x + u \le y + v$.
:::

::: proof
1. D ve A2 ile $0 \cdot x = (0 + 0) x = 0 \cdot x + 0 \cdot x$ olur. İki tarafa $-(0 \cdot x)$ ekleyince $0 = 0 \cdot x$ bulunur. Sonra $x + (-1)x = (1 + (-1))x = 0 \cdot x = 0$ olur, yani $(-1)x$, $x$'in negatifidir. (Negatif tektir: $x + a = 0$ ve $x + b = 0$ ise $a = a + (x + b) = (a + x) + b = b$.)
2. O3 ile $x < y$ eşitsizliğinin iki tarafına $-x - y$ ekleyin. Bu, $-y < -x$ verir.
3. $x > 0$ ise $z = x$ ile O4, $x \cdot x > 0 \cdot x = 0$ verir. $x < 0$ ise madde 2'den $-x > 0$ olur ve $x^2 = (-x)^2 > 0$ bulunur, çünkü $(-x)(-x) = (-1)(-1)x^2$ ve $(-1)(-1) = -(-1) = 1$. $x = 0$ ise $x^2 = 0$. Şimdi $1 = 1^2$ ve $1 \neq 0$ olduğundan $1 > 0$.
4. Madde 2'den $-z > 0$. O4, $x(-z) < y(-z)$, yani $-xz < -yz$ verir ve madde 2 bunu $yz < xz$ yapar.
5. Önce $1/x > 0$: $1/x < 0$ olsaydı madde 4 $1 = x \cdot (1/x) < 0$ verirdi ve bu madde 3'le çelişir. Aynı biçimde $1/y > 0$. O4 ile $x < y$ eşitsizliğini pozitif $1/(xy)$ sayısıyla çarpın. Bu, $1/y < 1/x$ verir.
6. O3, $x + u \le y + u$ ve $y + u \le y + v$ verir; O2 ikisini birleştirir.
:::

::: lean prop:reals-order-rules
:::

::: example ex:reals-no-order (Sıralaması olmayan bir cisim)
$F = \{0, 1\}$ olsun ve $1 + 1 = 0$ olsun. $F$'nin O1-O4 aksiyomlarını sağlayan bir sıralaması olduğunu varsayın. @prop:reals-order-rules içindeki madde 3 $1 > 0$ verir. Sonra O3, $1 + 1 > 0 + 1 = 1 > 0$ verir, yani O2 ile $1 + 1 > 0$. Ama $1 + 1 = 0$ ve O1, $0 > 0$ olmasına izin vermez. Demek ki böyle bir sıralama yoktur. Aynı akıl yürütme, sıralı bir cisimde $1$, $1 + 1$, $1 + 1 + 1$ ve benzeri sayıların hepsinin farklı ve pozitif olduğunu gösterir. Yani sıralı bir cisim $\mathbb{N}$'nin, $\mathbb{Z}$'nin ve $\mathbb{Q}$'nun bir kopyasını içerir.
:::

## Mutlak değer

Sayı doğrusunda bir sayının bir büyüklüğü ve bir tarafı vardır. Mutlak değer tarafı unutur.

::: definition def:reals-absolute-value (Mutlak değer)
Sıralı bir cisimde $x$ sayısının **mutlak değer**i (absolute value) şudur:
$$ \lvert x \rvert = \begin{cases} x & \text{eğer } x \ge 0, \\ -x & \text{eğer } x < 0 . \end{cases} $$
$x$ ile $y$ arasındaki uzaklık $\lvert x - y \rvert$ sayısıdır.
:::

::: lean def:reals-absolute-value
:::

Böylece $\lvert 3 \rvert = 3$, $\lvert -3 \rvert = 3$ ve $\lvert 0 \rvert = 0$ olur. $-2$ ile $3$ arasındaki uzaklık $\lvert -2 - 3 \rvert = 5$ sayısıdır ve bu, birinden ötekine giden birim adımların sayısıdır. @fig:reals-abs-distance iki uzaklığı ve bir noktaya verilen bir uzaklıktan daha yakın noktaların kümesini çiziyor.

::: figure fig:reals-abs-distance {fig=n1-abs-distance width=1}
Uzaklık olarak mutlak değer. (a) $\lvert x - y \rvert$, hangi sırayla alınırsa alınsın, $x$'ten $y$'ye giden doğru parçasının uzunluğudur: $\lvert -2 - 3 \rvert = \lvert 3 - (-2) \rvert = 5$. (b) $\lvert x - 1 \rvert < 2$ olan $x$ noktaları, 1 çevresinde yarıçapı 2 olan, $-1$ ile $3$ arasındaki açık aralığı doldurur.
:::

Aşağıdaki kurallar, $x \ge 0$ ve $x < 0$ durumlarının kontrol edilmesiyle tanımdan çıkar.

::: proposition prop:reals-abs-rules (Mutlak değer kuralları)
Bütün $x, y$ için ve her $a \ge 0$ için:

1. $\lvert x \rvert \ge 0$ olur ve eşitlik yalnızca $x = 0$ için geçerlidir; ayrıca $\lvert -x \rvert = \lvert x \rvert$.
2. $-\lvert x \rvert \le x \le \lvert x \rvert$.
3. $\lvert xy \rvert = \lvert x \rvert \, \lvert y \rvert$.
4. Ancak ve ancak $-a \le x \le a$ ise $\lvert x \rvert \le a$ olur. İki yerde de $<$ yazıldığında aynısı geçerlidir.
:::

::: lean prop:reals-abs-rules
:::

Madde 4, uzaklık hakkındaki bir önermeyi mutlak değersiz iki eşitsizliğe çevirir. $x$ yerine $x - c$ ile şöyle okunur:
$$ \lvert x - c \rvert < r \quad \Longleftrightarrow \quad c - r < x < c + r . $$ {#eq:reals-abs-interval}
Bu biçim cildin her bölümünde geri gelir: “$x$, $c$'ye $r$'den daha yakındır”.

::: example ex:reals-abs-solve (Mutlak değerli eşitsizlikler)
1. $\lvert 2x - 5 \rvert < 3$ demek $-3 < 2x - 5 < 3$ demektir. Buradan $2 < 2x < 8$ ve $1 < x < 4$ bulunur.
2. $\lvert x - 1 \rvert < \lvert x + 1 \rvert$, $x$'in 1'e $-1$'den daha yakın olduğunu söyler. İki taraf da en az 0'dır, bu yüzden karelerini alabiliriz: $x^2 - 2x + 1 < x^2 + 2x + 1$, yani $x > 0$. Resim de bunu doğrular: 1'e $-1$'den daha yakın noktalar orta nokta 0'ın sağında yer alır.
3. $\lvert x^2 - 4 \rvert \le 5$ demek $-5 \le x^2 - 4 \le 5$ demektir. Buradan $x^2 \le 9$, yani $-3 \le x \le 3$ bulunur. Soldaki $x^2 \ge -1$ eşitsizliği her $x$ için geçerlidir.
:::

## Üçgen eşitsizliği

::: theorem thm:reals-triangle (Üçgen eşitsizliği)
Sıralı bir cisimde bütün $x$ ve $y$ için $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$.
:::

::: proof
@prop:reals-abs-rules içindeki madde 2'den $-\lvert x \rvert \le x \le \lvert x \rvert$ ve $-\lvert y \rvert \le y \le \lvert y \rvert$. İki satırı @prop:reals-order-rules içindeki madde 6'yla toplayın:
$$ -\bigl(\lvert x \rvert + \lvert y \rvert\bigr) \le x + y \le \lvert x \rvert + \lvert y \rvert . $$
@prop:reals-abs-rules içindeki madde 4, $a = \lvert x \rvert + \lvert y \rvert$ ile bunu $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$ biçimine çevirir.
:::

::: lean thm:reals-triangle
:::

@fig:reals-triangle-inequality içindeki resim, iki tarafın ne zaman eşit olduğunu gösteriyor. $x$ ve $y$ aynı yöne bakıyorsa adımlar toplanır ve eşitlik vardır. Ters yöne bakıyorlarsa bir adımın bir kısmı ötekini götürür ve sol taraf daha küçüktür. $x = 5$ ve $y = -2$ için sol taraf $3$, sağ taraf $7$ olur.

::: figure fig:reals-triangle-inequality {fig=n1-triangle-inequality width=1}
Doğru üzerinde üçgen eşitsizliği. Her sayı 0'dan başlayan bir adım olarak çizilmiştir. (a) $x = 3$ ve $y = 2$ aynı yöne bakar: $\lvert x + y \rvert = 5 = \lvert x \rvert + \lvert y \rvert$. (b) $x = 5$ ve $y = -2$ ters yöne bakar: $\lvert x + y \rvert = 3 < 7 = \lvert x \rvert + \lvert y \rvert$.
:::

Bu ad düzlemden gelir: orada bir üçgenin üç kenarı aynı kurala uyar (A1 bunu vektörler için ispatlar). Doğru üzerinde onu en çok uzaklıklar için kullanırız. $x$ ve $y$ yerine $x - z$ ve $z - y$ ile şunu verir:
$$ \lvert x - y \rvert \le \lvert x - z \rvert + \lvert z - y \rvert , $$ {#eq:reals-triangle-distance}
yani $x$'ten $y$'ye $z$ noktasında durarak yapılan bir yolculuk, doğrudan yolculuktan hiçbir zaman daha kısa değildir. Bölüm 2'de “$a_n$, $L$'ye yakındır ve $L$, $M$'ye yakındır” önermesini “$a_n$, $M$'ye yakındır” önermesine çeviren adım budur.

::: check chk:ordered-field
1. $1 > 0$ olduğunu bildiğinizde $x + 1 > x$ sonucunu hangi aksiyom verir?
2. $\lvert x + 2 \rvert \le 1$ eşitsizliğini çözün ve cevabı iki eşitsizlik olarak yazın.
3. $\lvert x + y \rvert = 1$ ve $\lvert x \rvert + \lvert y \rvert = 9$ olan $x$ ve $y$ bulun.
:::
