---
title: "İdempotentler"
source: content/D5-coding-theory/06-cyclic-codes/05-cycc-idempotent.md
source_hash: "04981bd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\gcd(n, q) = 1$ olduğunda her devirli kod, kod üzerinde 1 sayısı gibi etki eden bir kelime de içerir.

## Cisimlerin çarpımı olarak halka

::: proposition prop:cycc-crt (Cisimlerin çarpımı olarak halka)
$\gcd(n, q) = 1$ olsun ve $x^n - 1 = f_1 f_2 \cdots f_s$, $\mathbb{F}_q$ üzerinde birbirinden farklı monik indirgenemez polinomlara ayrılış olsun. O zaman
$$ R_n \cong \mathbb{F}_q[x]/(f_1) \times \dots \times \mathbb{F}_q[x]/(f_s) , \qquad c \mapsto (c \bmod f_1, \dots, c \bmod f_s) , $$
ve $i$. çarpan, $q^{\deg f_i}$ elemanlı bir cisimdir. Üreteç polinomu $g$ olan devirli bir kod, $f_i$'nin $g$'yi böldüğü her $i$'de 0 olan bütün çokluların kümesine dönüşür.
:::

::: proof
$i \ne j$ için $f_i$ ve $f_j$ polinomlarının en büyük ortak böleni 1'dir, dolayısıyla $(f_i)$ idealleri ikişer ikişer aralarında asaldır (@prop:ufd-pid-bezout). Kesişimleri ortak katlardan oluşur, dolayısıyla $(x^n - 1)$'dir. İzomorfizmayı [[ring-chinese-remainder|Çin kalan teoremi]] verir (@thm:rcrt-crt). $f_i$ indirgenemez olduğu için her çarpan bir cisimdir (@prop:rquo-irreducible-maximal). Bir $c$ kelimesi ancak ve ancak $g$, $c(x)$'i bölüyorsa $C$'dedir. $g$ birbirinden farklı $f_i$'lerin çarpımı olduğundan bu, ancak ve ancak bunların her biri $c(x)$'i bölüyorsa geçerlidir.
:::

::: lean prop:cycc-crt
:::

$\gcd(n, q) > 1$ için önerme geçersizdir. Örneğin $\mathbb{F}_2$ üzerindeki $R_2$'de $1 + x$ sıfır değildir, ama karesi $1 + x^2$ sıfırdır. Cisimlerin bir çarpımında bu olamaz. $n = 7$ ve $q = 2$ için @fig:cycc-crt içindeki resme bakın.

::: figure fig:cycc-crt {fig=d5-cycc-crt width=0.95}
2, 8 ve 8 elemanlı cisimlerin çarpımı olarak $\mathbb{F}_2$ üzerindeki $R_7$ halkası. Her satır idempotent bir kelime ve onun üç bileşenidir. $\theta$'nın indisi, çarpanının yan kümesindeki en küçük üstür. Birinci ile üçüncünün toplamı olan son satır, $g = 1 + x + x^3$ olan $[7, 4]$ kodunu üretir.
:::

## Üreten idempotent

Bir halkanın bir [[idempotent-element|idempotenti]], $e^2 = e$ olan bir $e$ elemanıdır.

::: theorem thm:cycc-idempotent (Her devirli kodun tek bir birim elemanı vardır)
$\gcd(n, q) = 1$ olsun ve $C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan devirli bir kod olsun. Öyle tek bir $e \in C$ vardır ki her $c \in C$ için $ec = c$ olur. Bu $e$ idempotenttir ve $C$'yi bir ideal olarak üretir; başka hiçbir idempotent $C$'yi üretmez. Bir $c \in R_n$ kelimesi ancak ve ancak $ec = c$ ise $C$'dedir.
:::

::: proof
$g$ ve $h$ üreteç ve denetim polinomu olsun. $gh = x^n - 1$'in yinelenen çarpanı olmadığı için $g$ ile $h$'nin en büyük ortak böleni 1'dir. Demek ki $ag + bh = 1$ olan $a, b \in \mathbb{F}_q[x]$ vardır (@prop:ufd-pid-bezout). $e$, $ag$'nin sınıfı olsun; bu sınıf $C$'dedir. Bir $c = mg$ kod kelimesi için
$$ e c = (1 - bh) m g = mg - bm \cdot gh = c \quad \text{şu halkada: } R_n . $$

$e'$ aynı özelliği taşıyorsa, $e \in C$ olduğu için $e = e' e$ ve $e' \in C$ olduğu için $e e' = e'$ olur. Demek ki $e = e'$.

$c = e$ ile $e^2 = e$ elde ederiz. Her $c \in C$, $ec$'dir, dolayısıyla $C$, $e$'nin idealinin içindedir ve bu ideal de $C$'nin içindedir. $ec = c$ ise $c$, $e$'nin bir katı olarak $C$'dedir. Son olarak $f$, $C$'yi üreten bir idempotent olsun. Her $c \in C$, bir $u$ için $uf$'dir, dolayısıyla $fc = uf^2 = uf = c$'dir. Teklik gereğince $f = e$ olur.
:::

::: lean thm:cycc-idempotent
:::

Sıfır kodu için $e = 0$, bütün uzay için $e = 1$'dir.

::: definition def:cycc-idempotent (Üreten idempotent)
$\gcd(n, q) = 1$ olsun. $C$ devirli bir kod olsun. @thm:cycc-idempotent teoreminin verdiği $e$ idempotentine $C$ için **üreten idempotent** (generating idempotent) denir.
:::

::: lean def:cycc-idempotent
:::

::: algorithm alg:cycc-idempotent (Üreten idempotent)
1. girdi: $\gcd(n, q) = 1$ ve $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan devirli bir kodun $g$ üreteç polinomu
2. $h \leftarrow (x^n - 1)/g$
3. Öklid algoritmasıyla (@alg:ffc-poly) $ag + bh = 1$ olan $a$ ve $b$'yi bulun
4. $ag \bmod (x^n - 1)$'i döndürün
:::

::: lean alg:cycc-idempotent
:::

::: example ex:cycc-idempotent-seven (Uzunluğu 7 olan kodun idempotenti)
$g = 1 + x + x^3$ olsun, dolayısıyla $h = 1 + x + x^2 + x^4$'tür. Burada $x \cdot g + 1 \cdot h = 1$'dir, dolayısıyla $a = x$ ve $e = x g = x + x^2 + x^4$'tür. Gerçekten $x^8 = x$ olduğu için $e^2 = x^2 + x^4 + x^8 = e$'dir. $g = 1 + x^2 + x^3$ olan öteki $[7, 4]$ kodunun idempotenti $x^3 + x^5 + x^6$'dır.
:::

## İdempotentin dönüşümü

$T$, $C$'nin tanımlayıcı kümesi, $E$ de $e$'nin dönüşümü olsun. @prop:ffc-convolution gereğince $e^2 = e$, $E_j^2 = E_j$ verir, dolayısıyla her $E_j$, 0 ya da 1'dir. $e \in C$ olduğu için $j \in T$ olduğunda $E_j = 0$'dır. $j \notin T$ için $g(\alpha^j) \ne 0$'dır ve $eg = g$ eşitliği $E_j = 1$ verir. Ters dönüşüm (@thm:ffc-fourier-inverse) $e$'nin harfleri için bir formül verir:
$$ e_i = \frac{1}{n} \sum_{j \notin T} \alpha^{-ij} . $$ {#eq:cycc-idempotent-zeros}

Örnekte $\mathbb{F}_2$'de $E_0 = e(1) = 3 = 1$'dir. Ayrıca $\alpha^4 = \alpha + \alpha^2$ olduğu için $E_1 = \alpha + \alpha^2 + \alpha^4 = 0$'dır. $j = 3$ için değer 1'dir. Bu, $T = \{1, 2, 4\}$ ile uyuşur.

Geri dönüş yolu bir en büyük ortak bölendir. $x^n - 1$'in $\alpha^j$ köklerinden $e(x)$'in kökleri olanlar, $j \in T$ olanlardır. Demek ki
$$ g = \gcd(e(x), x^n - 1) . $$ {#eq:cycc-gcd}

## İdempotentlerin toplamları

$\theta_i \in R_n$, @prop:cycc-crt önermesindeki $i$. cisimde 1, ötekilerde 0 olan eleman olsun. Bu eleman $(x^n - 1)/f_i$'nin kodunu üretir. Bu bir minimal idealdir: onunla $\{0\}$ arasında, ikisinden de farklı bir ideal yoktur. $e$ idempotenti $C$'ye ait olan cisimlerde 1, ötekilerde 0'dır, dolayısıyla $e$ bu $\theta_i$'lerin toplamıdır. Uzunluk 7 için üç $\theta_i$ şunlardır: $1 + x + \dots + x^6$, $1 + x + x^2 + x^4$ ve $1 + x^3 + x^5 + x^6$ (@fig:cycc-crt).

::: check chk:cycc-idempotent
1. Uzunluğu $n$ tek sayı olan ikili tekrar kodunun ve çift ağırlık kodunun üreten idempotentlerini bulun.
2. $\gcd(n, q) = 1$ olsun ve $e$, $C$'nin üreten idempotenti olsun. İdempotenti $1 - e$ olan kod hangisidir?
3. $1 + x$, $\mathbb{F}_2$ üzerindeki $R_3$'ün bir idempotenti midir? Hangi devirli kodu üretir?
:::
