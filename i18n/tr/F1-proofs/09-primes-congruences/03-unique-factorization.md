---
title: Aritmetiğin temel teoremi
source: content/F1-proofs/09-primes-congruences/03-unique-factorization.md
source_hash: "97025795"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

360'ı çarpanlarına ayırın, sonra her çarpanı yeniden ayırın, ta ki geriye yalnızca asal sayılar kalana kadar. Biri $360 = 2 \cdot 180$ yazar ve oradan devam eder. Bir başkası $360 = 12 \cdot 30$ ile başlar. @fig:factor-tree-360 iki yolu da gösteriyor. Ağaçlar farklı görünür ama en altta ikisinde de aynı asal sayılar vardır: üç tane 2, iki tane 3 ve bir tane 5.

::: figure fig:factor-tree-360 {fig=f1-factor-tree-360 width=0.9}
360'ın iki çarpan ağacı. Her sayı iki çarpana ayrılır, ta ki yapraklar renkli gösterilen asal sayılar olana kadar. (a) Her seferinde en küçük asalı ayırmak. (b) $360 = 12 \cdot 30$ ile başlamak. İki ağaç da $2, 2, 2, 3, 3, 5$ yapraklarıyla biter, yani $360 = 2^3 \cdot 3^2 \cdot 5$.
:::

## Varlık ve teklik

$n$ sayısının bir **asal çarpanlara ayırma** (prime factorization) işlemi, $n = p_1 p_2 \cdots p_k$ yazılışıdır. Burada $p_1 \leq p_2 \leq \dots \leq p_k$ asal sayılardır. Asal sayıları sıralarız, böylece çarpanların sırası bir fark sayılmaz.

::: theorem thm:fundamental-theorem-arithmetic (Aritmetiğin temel teoremi)
$n \geq 2$ olan her doğal sayının tek bir asal çarpanlara ayrılışı vardır. Yani $p_1 \leq \dots \leq p_k$ asal sayıları için $n = p_1 \cdots p_k$ yazılır ve $q_1 \leq \dots \leq q_l$ asal sayıları için ayrıca $n = q_1 \cdots q_l$ ise $k = l$ olur ve her $i$ için $p_i = q_i$ olur.
:::

::: proof
Varlık @prop:ind-prime-product ile gösterilmiştir: $n$ asal sayıların çarpımıdır ve asalları sıralarız.

Tekliği $n$ üzerinden güçlü tümevarımla ispatlarız. $n \geq 2$ olsun ve $2 \leq m < n$ olan her $m$ sayısının tek bir asal çarpanlara ayrılışı olduğunu varsayalım. $n = p_1 \cdots p_k = q_1 \cdots q_l$ iki asal çarpanlara ayrılış olsun.

$p_1$ asalı $n = q_1 \cdots q_l$ sayısını böler, bu yüzden bir $j$ için $p_1 = q_j$ olur (@cor:pc-euclid-many). Aynı biçimde bir $i$ için $q_1 = p_i$ olur. O zaman $p_1 = q_j \geq q_1$ ve $q_1 = p_i \geq p_1$ olur, yani $p_1 = q_1$ bulunur.

$k = 1$ ise $n = p_1$ asaldır ve $q_2 \cdots q_l = n / q_1 = 1$ olur. Bir veya daha fazla asalın çarpımı en az 2'dir, bu yüzden $l = 1$ olur. Aynı biçimde $l = 1$ ise $k = 1$ çıkar. Şimdi $k, l \geq 2$ olsun ve $p_1 = q_1$ değerlerini sadeleştirelim:
$$ m = p_2 \cdots p_k = q_2 \cdots q_l . $$
Burada $2 \leq m < n$ olduğundan tümevarım hipotezine göre $m$ için iki ayrılış aynıdır: $k - 1 = l - 1$ ve $i \geq 2$ için $p_i = q_i$.
:::

::: lean thm:fundamental-theorem-arithmetic
:::

Bu, **aritmetiğin temel teoremi**dir (fundamental theorem of arithmetic). Bölüm 7 varlık yarısını güçlü tümevarımla ispatlamıştı ve aynı yöntem teklik yarısını da ispatlar. Yeni öğe Öklid lemması ve onun aracılığıyla Bézout özdeşliğidir. Çarpanlara ayırmayı kuvvetlerle yazarız: farklı $p_1 < \dots < p_r$ asal sayıları ve $a_i \geq 1$ üsleri için $n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$. Örneğin $360 = 2^3 \cdot 3^2 \cdot 5$ ve $1001 = 7 \cdot 11 \cdot 13$.

## Çarpanlara ayırma bize ne söyler

::: example ex:pc-divisors-of-12 (12'nin bölenleri)
$12 = 2^2 \cdot 3$ sayısının bölenleri 1, 2, 3, 4, 6 ve 12'dir. Her birini 12'nin asal sayılarıyla yazın: $1 = 2^0 3^0$, $2 = 2^1 3^0$, $4 = 2^2 3^0$, $3 = 2^0 3^1$, $6 = 2^1 3^1$ ve $12 = 2^2 3^1$. 2'nin üssü 0, 1, 2 değerlerini, 3'ün üssü 0, 1 değerlerini alır. Yani $3 \cdot 2 = 6$ bölen vardır.
:::

::: proposition prop:pc-divisors (Çarpanlara ayrılıştan bölenleri bulmak)
$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun. Bir $d$ pozitif tam sayısı ancak ve ancak her $i$ için $0 \leq b_i \leq a_i$ olmak üzere $d = p_1^{b_1} \cdots p_r^{b_r}$ ise $n$'yi böler.
:::

::: proof
$d$ bu biçimdeyse $n = d \cdot p_1^{a_1 - b_1} \cdots p_r^{a_r - b_r}$ olur, yani $d \mid n$. Tersine, $n = de$ olsun. $d$ ve $e$ sayılarının asal çarpanlara ayrılışlarını yan yana koyun. Birlikte $n$'nin bir asal çarpanlara ayrılışını oluştururlar ve teklikten dolayı bu, $n$'nin ayrılışıdır. Bu yüzden $d$'nin her asalı $p_1, \dots, p_r$ asallarından biridir ve $d$ içinde en çok $n$ içindeki kadar sık görünür.
:::

::: lean prop:pc-divisors
:::

Önerme, bölenlerle ilgili soruları üslerle ilgili sorulara çevirir. Örneğin $360 = 2^3 \cdot 3^2 \cdot 5$ sayısının $4 \cdot 3 \cdot 2 = 24$ pozitif böleni vardır. $60 = 2^2 \cdot 3 \cdot 5$ sayısının ise 12 böleni vardır ve bunlar @fig:divisor-lattice-60 içindeki noktalardır. $a$ ve $b$ sayılarının bir ortak böleninde her asalın üssü, iki üssün küçüğünden çok olamaz. Bu yüzden en büyük ortak bölen her asalın küçük üssünü, en küçük ortak kat büyük üssünü alır:
$$ 360 = 2^3 \cdot 3^2 \cdot 5, \quad 84 = 2^2 \cdot 3 \cdot 7, \quad \gcd = 2^2 \cdot 3 = 12, \quad \operatorname{lcm} = 2^3 \cdot 3^2 \cdot 5 \cdot 7 = 2520 . $$
$\min(x, y) + \max(x, y) = x + y$ olduğundan bu, $\gcd(a, b) \operatorname{lcm}(a, b) = ab$ eşitliğinin ikinci bir ispatını verir (@prop:gcd-times-lcm). Büyük sayılar için Öklid algoritması hâlâ daha iyi yoldur: çarpanlara ayırmayı gerektirmez ve büyük sayıları çarpanlarına ayırmanın hızlı bir yolunu kimse bilmez. @sec:rsa bu olgudan yararlanır.

Teorem ayrıca $\sqrt{2}$ sayısının irrasyonel olduğuna kısa bir ispat verir (@thm:no-rational-square-two). $a$ ve $b$ pozitif tam sayıları için $a^2 = 2b^2$ ise iki tarafta da 2 çarpanlarını sayın. $a^2$ içinde 2'nin üssü, $a$ içindeki üssün iki katıdır, yani çift sayıdır. $2b^2$ içinde ise tek sayıdır. Teklikten dolayı iki üs eşittir ve bu bir çelişkidir.

::: pitfall pit:pc-uniqueness-not-free
Tekliğin apaçık olduğunu ve yalnızca varlığın ispat gerektirdiğini düşünmeyin. İşte tekliğin bozulduğu bir sayı sistemi. Yalnızca $2, 4, 6, \dots$ çift sayılarıyla çalışın ve iki çift sayının çarpımı olmayan bir çift sayıya “E-asal” deyin. O zaman 2, 6, 10 ve 30 E-asaldır ve
$$ 60 = 2 \cdot 30 = 6 \cdot 10 $$
eşitlikleri E-asallara iki farklı ayrılış verir. Bozulan şey Öklid lemmasıdır: E-asal 6, $2 \cdot 30$ çarpımını böler ama 2 de 30 da bir çift sayının 6 katı değildir. $\mathbb{N}$ içindeki teklik Bézout özdeşliğine dayanır.
:::

::: check chk:pc-fta
1. 1001, 720 ve 2024 sayılarının asal çarpanlara ayrılışını bulun.
2. 720 sayısının kaç pozitif böleni vardır?
3. $2^3 \cdot 3^2 \cdot 5$ ve $2 \cdot 3^4 \cdot 7$ sayılarının en büyük ortak bölenini ve en küçük ortak katını bulun.
4. Teklik ispatında $k = 1$ ile $l = 1$ neden birlikte gelmek zorundadır?
:::
