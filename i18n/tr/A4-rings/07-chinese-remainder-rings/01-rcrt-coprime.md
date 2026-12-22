---
title: Aralarında asal idealler
source: content/A4-rings/07-chinese-remainder-rings/01-rcrt-coprime.md
source_hash: "496ddb78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de $m$ ve $n$ tam sayıları, $\gcd(m, n) = 1$ olduğunda aralarında asaldır. Bézout özdeşliği bu durumda $um + vn = 1$ olacak şekilde $u$ ve $v$ tam sayılarını verir. İdeallerin diliyle, $um$ elemanı $m\mathbb{Z}$ içindedir, $vn$ elemanı $n\mathbb{Z}$ içindedir ve toplamları $1$'dir. Yani $m\mathbb{Z} + n\mathbb{Z}$ kümesi $1$'i içerir ve $\mathbb{Z}$'nin tamamıdır. Koşulun bu biçimi her halkada anlamlıdır.

## Tanım

::: definition def:rcrt-coprime (Aralarında asal idealler)
$R$ değişmeli bir halka olsun. $R$'nin $I$ ve $J$ ideallerine, $I + J = R$ olduğunda **aralarında asal idealler** (coprime ideals) denir. $I_1, \dots, I_k$ idealleri, her $i \neq j$ için $I_i + I_j = R$ olduğunda ikişer ikişer aralarında asaldır.
:::

::: lean def:rcrt-coprime
:::

$I + J$ toplamı bir idealdir (@prop:rng-ideal-operations) ve $1$'i içeren bir ideal halkanın tamamıdır. Bu yüzden $I$ ve $J$ ancak ve ancak şu eşitliği sağlayan $a \in I$ ve $b \in J$ elemanları varsa aralarında asaldır:
$$ a + b = 1 . $$ {#eq:rcrt-one}
$a$ ve $b$ elemanları bütün bölümün araçlarıdır. $I$ modülünde $b = 1 - a$ elemanı $1$'dir, $J$ modülünde ise $0$'dır. Aynı biçimde $a$ elemanı $I$ modülünde $0$, $J$ modülünde $1$'dir.

::: example ex:rcrt-coprime-z (Tam sayıların aralarında asal idealleri)
$\mathbb{Z}$ içinde $m\mathbb{Z} + n\mathbb{Z}$ toplamı, $d = \gcd(m, n)$ olmak üzere $d\mathbb{Z}$'dir (@prop:rng-ideal-operations). Yani $m\mathbb{Z}$ ve $n\mathbb{Z}$ ancak ve ancak $\gcd(m, n) = 1$ ise aralarında asaldır ve tanım F1 ile uyuşur. $m = 6$ ve $n = 35$ için $a = 36$ ve $b = -35$ alabiliriz, çünkü $36 - 35 = 1$.
:::

@fig:rcrt-coprime içindeki resim, örnekteki iki ideali ve toplamlarını sayı doğrusu üzerinde çiziyor.

::: figure fig:rcrt-coprime {fig=a4-rcrt-coprime width=0.95}
Üstteki iki doğruda $6\mathbb{Z}$ ve $35\mathbb{Z}$ idealleri, alttaki doğruda toplamları, $-6$ ile $42$ arasında. Kesikli çizgiler $6\mathbb{Z}$ içindeki $36$'dan ve $35\mathbb{Z}$ içindeki $35$'ten başlar ve $36 - 35 = 1$ noktasında buluşur. Toplam $1$'i içerdiği için her tam sayıyı içerir.
:::

::: example ex:rcrt-coprime-poly (Polinom halkalarının aralarında asal idealleri)
1. $F$ bir cisim olsun ve $F$ içinde $a \neq b$ olsun. $F[x]$'in $(x - a)$ ve $(x - b)$ idealleri aralarında asaldır, çünkü $(x - a) - (x - b) = b - a$ elemanı $F$'nin bir tersinir elemanıdır. @eq:rcrt-one biçimini elde etmek için $b - a$'ya bölün.
2. Daha genel olarak $F[x]$ bir PID'dir ve @prop:ufd-pid-bezout gereğince $(f) + (g) = (\gcd(f, g))$ olur. Yani $(f)$ ve $(g)$ ancak ve ancak $f$ ile $g$'nin pozitif dereceli ortak çarpanı yoksa aralarında asaldır.
3. $\mathbb{Z}[x]$ içinde $(x)$ ve $(x - 1)$ idealleri aralarında asaldır, çünkü $x - (x - 1) = 1$. $(x)$ ve $(x - 2)$ idealleri aralarında asal değildir. Toplamları $(x, 2)$'dir ve $(x, 2)$'nin her elemanının sabit terimi çifttir.
:::

3\. madde, halkalar arasındaki bir farkı gösterir. $x$ ve $x - 2$ polinomlarının $\mathbb{Z}[x]$ içinde $\pm 1$ dışında ortak çarpanı yoktur, ama ürettikleri idealler aralarında asal değildir.

::: pitfall pit:rcrt-gcd (En büyük ortak bölenin 1 olması yetmez)
Bir PID'de $(a) + (b) = (\gcd(a, b))$ olur, bu yüzden aralarında asal idealler, en büyük ortak böleni $1$ olan elemanlarla aynıdır. Başka halkalarda bu geçerli olmaz. $\mathbb{Z}[x]$ içinde $2$ ve $x$ elemanlarının en büyük ortak böleni $1$'dir, çünkü $\mathbb{Z}[x]$ bir UFD'dir ve ortak indirgenemez çarpanları yoktur. Ama $(2) + (x) = (2, x)$ kümesi $\mathbb{Z}[x]$'in tamamı değildir. Hiçbir $u$ ve $v$ polinomu $2u + xv = 1$ eşitliğini vermez, çünkü sol tarafın sabit terimi çifttir.
:::

## Bir çarpımla aralarında asal olmak

Maksimal idealler birçok aralarında asal çift verir. Her biri $I$ ile aralarında asal olan ideallerin çarpımı da yine $I$ ile aralarında asaldır.

::: lemma lem:rcrt-coprime-product (Aralarında asal ideallerin toplamları ve çarpımları)
$I$, $J$, $J_1, \dots, J_k$, $R$ değişmeli halkasının idealleri olsun.

1. Farklı iki maksimal ideal aralarında asaldır.
2. $I$, $J_1, \dots, J_k$ idealleri ile ayrı ayrı aralarında asalsa, $I$ hem $J_1 J_2 \cdots J_k$ çarpımı hem de $J_1 \cap \dots \cap J_k$ kesişimi ile aralarında asaldır.
3. $I$ ve $J$ aralarında asalsa, her $m, n \geq 1$ için $I^m$ ve $J^n$ aralarında asaldır.
:::

::: proof
1. $M \neq N$ maksimal olsun. O zaman $M \subseteq M + N$ olur. $M + N = M$ ise $N \subseteq M$ olur ve $N$ maksimal olduğundan $N = M$ çıkar. Yani $M + N$, $M$'yi içeren ve $M$'den büyük bir idealdir ve maksimal ideal tanımı (@def:rquo-maximal-ideal) gereğince $M + N = R$ olur.
2. Her $i$ için $a_i \in I$ ve $b_i \in J_i$ olmak üzere $1 = a_i + b_i$ yazın. $k$ eşitliği çarpın:
   $$ 1 = (a_1 + b_1)(a_2 + b_2) \cdots (a_k + b_k) . $$
   Çarpımı açın. $b_1 b_2 \cdots b_k$ dışındaki her terimde bir $a_i$ çarpanı vardır, bu yüzden terim $I$ içindedir. $b_1 \cdots b_k$ terimi $J_1 \cdots J_k$ içindedir. Böylece $1 \in I + J_1 \cdots J_k$ olur. Çarpım kesişimin içindedir (@prop:rng-ideal-operations), bu yüzden $1 \in I + (J_1 \cap \dots \cap J_k)$ de olur.
3. 2\. maddeyi $I$ ve $J$'nin $n$ kopyasına uygulayın: $I$ ve $J^n$ aralarında asal olur. 2. maddeyi bir daha $J^n$ ve $I$'nın $m$ kopyasına uygulayın.
:::

::: lean lem:rcrt-coprime-product
:::

## Çarpımlar ve kesişimler

Herhangi iki ideal için $IJ \subseteq I \cap J$ olur (@prop:rng-ideal-operations). Bu kapsama has olabilir. $\mathbb{Z}$ içinde $4\mathbb{Z} \cdot 6\mathbb{Z} = 24\mathbb{Z}$ iken $4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$'dir, yani en küçük ortak katın katlarıdır. Aralarında asal idealler için ikisi eşittir.

::: proposition prop:rcrt-product-inter (Aralarında asal ideallerin çarpımı ve kesişimi)
$I$ ve $J$, $R$ değişmeli halkasının aralarında asal idealleri olsun. O zaman $IJ = I \cap J$ olur. Daha genel olarak $I_1, \dots, I_k$ ikişer ikişer aralarında asalsa
$$ I_1 I_2 \cdots I_k = I_1 \cap I_2 \cap \dots \cap I_k . $$
:::

::: proof
$IJ \subseteq I \cap J$ olduğunu biliyoruz. $c \in I \cap J$ olsun ve $a \in I$, $b \in J$ olmak üzere $1 = a + b$ yazın. O zaman
$$ c = c \cdot 1 = ca + cb . $$
$ca = ac$ terimi $IJ$ içindedir, çünkü $a \in I$ ve $c \in J$. $cb$ terimi de $IJ$ içindedir, çünkü $c \in I$ ve $b \in J$. Böylece $c \in IJ$ olur.

$k$ ideal için $k$ üzerinden tümevarım kullanırız. $k = 2$ durumunu gösterdik. $k \geq 3$ olsun ve $I_1 \cdots I_{k-1} = I_1 \cap \dots \cap I_{k-1}$ olduğunu varsayın. @lem:rcrt-coprime-product gereğince $I_k$, $I_1 \cdots I_{k-1}$ çarpımı ile aralarında asaldır. $k = 2$ durumu şunu verir:
$$ I_1 \cdots I_{k-1} I_k = (I_1 \cdots I_{k-1}) \cap I_k = I_1 \cap \dots \cap I_k . $$
:::

::: lean prop:rcrt-product-inter
:::

$\mathbb{Z}$ içinde önerme, $\gcd(m, n) = 1$ olduğunda $\operatorname{lcm}(m, n) = mn$ olduğunu söyler. $F[x]$ içinde ise $f$ ve $g$'nin ortak çarpanı yoksa, $f$ ile $g$'nin her ortak katının $fg$'nin katı olduğunu söyler.

::: check chk:rcrt-coprime
1. $a + b = 1$ olacak şekilde $a \in 15\mathbb{Z}$ ve $b \in 22\mathbb{Z}$ bulun.
2. $\mathbb{Q}[x]$'in $(x^2 + 1)$ ve $(x + 1)$ idealleri aralarında asal mı? $(x^2 - 1)$ ve $(x + 1)$ idealleri aralarında asal mı?
3. $\mathbb{Z}$ içinde, $I = 10\mathbb{Z}$ ve $J = 15\mathbb{Z}$ için, sonra $I = 10\mathbb{Z}$ ve $J = 21\mathbb{Z}$ için $IJ$ ve $I \cap J$ kümelerini hesaplayın.
:::
