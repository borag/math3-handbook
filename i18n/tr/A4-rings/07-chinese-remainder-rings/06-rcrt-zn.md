---
title: n modülünde tam sayıların tersinir elemanları ve idempotentleri
source: content/A4-rings/07-chinese-remainder-rings/06-rcrt-zn.md
source_hash: "34e8980a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n \geq 2$ olsun ve asal çarpanlara ayrılışı $n = p_1^{k_1} p_2^{k_2} \cdots p_r^{k_r}$ olsun; burada $r$ tane farklı asal vardır. $p_i^{k_i}$ asal kuvvetleri ikişer ikişer aralarında asaldır, bu yüzden @cor:rcrt-f1 şunu verir:
$$ \mathbb{Z}/n \;\cong\; \mathbb{Z}/p_1^{k_1} \times \mathbb{Z}/p_2^{k_2} \times \dots \times \mathbb{Z}/p_r^{k_r} . $$ {#eq:rcrt-zn}
@sec:rcrt-products kısmındaki çarpımlarla ilgili sonuçlar sayesinde $\mathbb{Z}/n$ hakkındaki her soru, bir asal kuvvet için $\mathbb{Z}/p^k$ hakkında bir soruya dönüşür. Bu kısım, tersinir elemanları, idempotentleri ve $1$'in kareköklerini bu yolla bulur.

## Tersinir elemanlar

@prop:rcrt-units-product önermesinin 1. maddesi gereğince @eq:rcrt-zn bir grup izomorfizması verir:
$$ (\mathbb{Z}/n)^\times \;\cong\; (\mathbb{Z}/p_1^{k_1})^\times \times \dots \times (\mathbb{Z}/p_r^{k_r})^\times . $$ {#eq:rcrt-units-zn}
A3 bunu aralarında asal iki çarpan için yalnızca gruplarla ispatladı (@cor:sdp-units-crt). Burada ise halka yapısından çıkar. Bir tam sayı ancak ve ancak $p$ onu bölmüyorsa $p^k$ ile aralarında asaldır, bu yüzden $\mathbb{Z}/p^k$ içinde $p^k - p^{k-1}$ tane tersinir eleman vardır. @eq:rcrt-units-zn eşitliğinin iki tarafındaki elemanları sayın:
$$ \varphi(n) = \prod_{i=1}^{r} p_i^{k_i - 1}(p_i - 1) . $$
Bu, F1'deki Euler fonksiyonu formülüdür; şimdi halkalarla yapılmış bir ispatı vardır.

@fig:rcrt-units-grid içindeki resim $n = 21$ durumunu gösteriyor. Bir sınıf ancak ve ancak $3$ modülündeki kalanı ve $7$ modülündeki kalanı tersinir ise tersinirdir.

::: figure fig:rcrt-units-grid {fig=a4-rcrt-units-grid width=0.9}
$\mathbb{Z}/21$ sınıflarının bir ızgarada gösterimi; satırlar $3$ modülündeki kalanları, sütunlar $7$ modülündeki kalanları gösterir. Gölgeli hücreler $12$ tersinir elemandır. Bunlar, $1$, $2$ satırlarının ve $1$'den $6$'ya kadar olan sütunların oluşturduğu bloğu doldurur; bu blok $(\mathbb{Z}/3)^\times \times (\mathbb{Z}/7)^\times$ kümesidir.
:::

A3, Bölüm 8, her asal kuvvet için $(\mathbb{Z}/p^k)^\times$ grubunu buldu (@prop:fab-units-structure). Tek sayı olan bir asal için bu grup devirlidir ve mertebesi $p^{k-1}(p - 1)$'dir. $p = 2$ için $k = 1$ iken grup aşikâr gruptur, $k = 2$ iken mertebesi $2$ olan devirli gruptur ve $k \geq 3$ iken $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$'dir. @eq:rcrt-units-zn ile birlikte bu, her $(\mathbb{Z}/n)^\times$ grubunun yapısını verir. Örneğin,
$$ (\mathbb{Z}/21)^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad (\mathbb{Z}/40)^\times \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/4 . $$
Bu gruplardan hangilerinin devirli olduğunu @cor:fab-units-cyclic söyler.

## İdempotentler

::: proposition prop:rcrt-idempotents-zn (n modülünde tam sayıların idempotentleri)
$n \geq 2$ olsun ve $r$ tane farklı asal çarpanı olsun. O zaman $\mathbb{Z}/n$ içinde tam olarak $2^r$ tane idempotent vardır. $p^k$, $n$ içindeki $p$ asalının tam kuvveti olsun. $n$'nin asal çarpanlarından oluşan her $S$ kümesi için tek bir $e$ idempotenti vardır: $S$ içindeki $p$ için $p^k$ modülünde $e \equiv 1$, öbür $p$ için $p^k$ modülünde $e \equiv 0$ olur.
:::

::: proof
Önce $n = p^k$ olsun. $e^2 \equiv e \pmod{p^k}$ ise $p^k$, $e(e - 1)$'i böler. $e$ ve $e - 1$ aralarında asaldır, bu yüzden $p$ bunlardan en çok birini böler ve $p^k$ o birini böler. Böylece $e \equiv 0$ ya da $e \equiv 1$ olur ve $\mathbb{Z}/p^k$ içinde yalnızca $0$ ve $1$ idempotentleri vardır.

Genel $n$ için, @eq:rcrt-zn çarpımının bir idempotenti, idempotentlerden oluşan bir demettir (@prop:rcrt-units-product). Her bileşen $0$ ya da $1$'dir ve $1$ olan bileşenler $S$ kümesini oluşturur. Böyle $2^r$ demet vardır.
:::

Demek ki idempotentlerin sayısı yalnızca asal çarpanların sayısına bağlıdır, kuvvetlerine bağlı değildir. $n = 30$ için $2^3 = 8$ tane vardır; bunlar @fig:rcrt-idempotents içindeki köşelerdir. $n = 12 = 4 \cdot 3$ için $4$ tane vardır: $0$, $1$, $4$ ve $9$ sayıları. Burada $9 \equiv 1 \pmod 4$ ve $9 \equiv 0 \pmod 3$. @prop:rcrt-idempotent-split gereğince her idempotent $\mathbb{Z}/n$'yi iki çarpana ayırır ve yalnızca bir tane $1$ içeren $e_i$ idempotentleri onu @eq:rcrt-zn içindeki $r$ çarpana ayırır.

## Birin karekökleri

Bir cisimde $1$'in yalnızca $1$ ve $-1$ olmak üzere iki karekökü vardır, çünkü $x^2 - 1 = (x - 1)(x + 1)$ ve bir cismin sıfır böleni yoktur. $\mathbb{Z}/n$ içinde daha fazlası olabilir. @fig:rcrt-square-roots içindeki resim, $\mathbb{Z}/15$ içindeki $1$'in dört karekökünü gösteriyor.

::: figure fig:rcrt-square-roots {fig=a4-rcrt-square-roots width=0.8}
@fig:rcrt-opening içindeki gibi $\mathbb{Z}/15$ ızgarası. Gölgeli hücreler, karesi $1$ olan $1$, $4$, $11$ ve $14$ sayılarını içerir. Bunlar $1$ ve $2$ satırlarının $1$ ve $4$ sütunlarıyla kesiştiği yerlerdedir, çünkü $3$ modülünde ve $5$ modülünde $1$'in karekökleri $\pm 1$'dir.
:::

::: proposition prop:rcrt-square-roots (Birin kareköklerinin sayısı)
$n = 2^{k_0} p_1^{k_1} \cdots p_r^{k_r}$ olsun; burada $p_1, \dots, p_r$ tek sayı olan asallardır, $r \geq 0$ ve $k_0 \geq 0$. $\mathbb{Z}/n$ içinde $x^2 = 1$ olan $x$'lerin sayısı $2^r c$'dir; burada $k_0 \leq 1$ için $c = 1$, $k_0 = 2$ için $c = 2$ ve $k_0 \geq 3$ için $c = 4$'tür.
:::

::: proof
@eq:rcrt-zn eşitliği gereğince $\mathbb{Z}/n$ içinde ancak ve ancak her çarpanda $x^2 = 1$ ise $x^2 = 1$ olur. Bu yüzden $1$'in karekök sayısı, çarpanlar için bulunan sayıların çarpımıdır.

$p$, tek sayı olan bir asal olsun. $x^2 \equiv 1 \pmod{p^k}$ ise $p^k$, $(x - 1)(x + 1)$'i böler. İki çarpan arasındaki fark $2$'dir, bu yüzden tek sayı olan $p$ asalı bunlardan en çok birini böler ve $p^k$ o birini böler. Böylece $x \equiv \pm 1$ olur ve bunlar iki farklı sınıftır. $p = 2$ için $1$'in karekökleri, $(\mathbb{Z}/2^k)^\times$ içindeki mertebesi en çok $2$ olan elemanlardır. @prop:fab-units-structure gereğince $k = 1$ için $1$ tane, $k = 2$ için $2$ tane ve $k \geq 3$ için $4$ tane vardır; bunlar $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$ içindeki mertebesi en çok $2$ olan elemanlardır.
:::

$n = 15$ için sayı $2^2 = 4$'tür, $n = 8$ için de $4$'tür: $1$, $3$, $5$ ve $7$ sayıları. $n$ tek sayı ise $1$'in karekökleri ile idempotentler birbirine karşılık gelir. $e$ idempotent ise $u = 2e - 1$ için $u^2 = 4e^2 - 4e + 1 = 1$ olur. Tersine, $n$ tek sayı olduğundan $2$ sayısı $n$ modülünde tersinirdir ve $e = (1 + u)/2$ olur.

$1$'in $\pm 1$ dışındaki bir karekökü $n$'yi çarpanlarına ayırır. $u^2 \equiv 1$ ve $u \not\equiv \pm 1 \pmod n$ ise $n$, $(u - 1)(u + 1)$'i böler ama çarpanların hiçbirini bölmez. Bu yüzden $\gcd(u - 1, n)$, $n$'nin $1$ ve $n$ dışında bir çarpanıdır. $n = 15$ ve $u = 4$ için bu $\gcd(3, 15) = 3$ verir. Büyük tam sayıları çarpanlarına ayırmanın birkaç yöntemi böyle bir $u$ arar.

::: check chk:rcrt-zn
1. $(\mathbb{Z}/45)^\times$ grubunu devirli grupların çarpımı olarak yazın ve $\varphi(45)$'i bulun.
2. $\mathbb{Z}/36$ içindeki idempotentleri listeleyin.
3. $\mathbb{Z}/24$ içinde $1$'in kaç karekökü vardır? Hepsini listeleyin.
:::
