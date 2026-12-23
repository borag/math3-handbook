---
title: "Değerler geçmişi özyinelemesi"
source: content/F5-computability/03-primitive-recursion/05-prec-course-of-values.md
source_hash: "78263ce2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:prec-schema şeması $h(x, y + 1)$ değerini yalnızca $h(x, y)$ değerinden verir. Birçok özyineleme daha geriye bakar. Fibonacci sayıları önceki iki değeri, D1'deki Catalan sayıları ise hepsini kullanır. Bu kısım, bu tür özyinelemelerin sınıfın içinde kaldığını gösterir: Bölüm 1'deki kodlar birçok değeri tek bir sayıya paketler ve bir ilkel özyineleme bu paketi taşır.

## Birkaç fonksiyon bir arada

Birkaç fonksiyon birlikte tanımlanabilir. Her adım, hepsinin son değerlerini kullanır. $f_1, \dots, f_n \colon \mathbb{N}^k \to \mathbb{N}$ ve $g_1, \dots, g_n \colon \mathbb{N}^{k + 1 + n} \to \mathbb{N}$ ilkel özyinelemeli olsun ve $h_j$ fonksiyonları şöyle tanımlansın:
$$ h_j(x, 0) = f_j(x), \qquad h_j(x, y + 1) = g_j\bigl(x, y, h_1(x, y), \dots, h_n(x, y)\bigr) \quad (1 \le j \le n). $$
O zaman her $h_j$ ilkel özyinelemelidir. Gerçekten de $H(x, y) = \operatorname{code}(h_1(x, y), \dots, h_n(x, y))$ şunu sağlar:
$$ H(x, 0) = \operatorname{code}(f_1(x), \dots, f_n(x)), \qquad H(x, y + 1) = \operatorname{code}\bigl(g_1(x, y, e_1, \dots, e_n), \dots, g_n(x, y, e_1, \dots, e_n)\bigr), $$
burada $e_i = \operatorname{entry}(H(x, y), i)$. Bu, @prop:prec-coding gereğince bir ilkel özyinelemedir ve $h_j(x, y) = \operatorname{entry}(H(x, y), j)$ olur. @thm:prec-loop ispatı, bir döngünün yazmaçları için aynı yöntemi kullandı.

$F_0 = 0$, $F_1 = 1$, $F_{y + 2} = F_{y + 1} + F_y$ olan Fibonacci sayıları bu yolla elde edilir. Bunun için $a(y) = F_y$ ve $b(y) = F_{y + 1}$ çiftini alırız:
$$ a(0) = 0, \quad b(0) = 1, \qquad a(y + 1) = b(y), \quad b(y + 1) = a(y) + b(y). $$
Döngü, bir program gibi son iki değeri tutar ve $y$ tur sürer. F1'deki $F_y$ için özyinelemeli çağrı ise $F_y$ gibi büyüyen sayıda çağrı gerektiriyordu.

## Önceki bütün değerler

$h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ için $h$'nin $(x, y)$ noktasındaki *geçmişi*, önceki bütün değerlerinin kodudur. En yeni değer başta yer alır:
$$ \overline{h}(x, y) = \operatorname{code}\bigl(h(x, y - 1), h(x, y - 2), \dots, h(x, 0)\bigr), $$
ve $\overline{h}(x, 0) = \operatorname{code}() = 0$ olur. O zaman $1 \le i \le y$ için $\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$ olur. $h(x, y)$ değerinin $x$, $y$ ve $\overline{h}(x, y)$ ile verildiği bir tanım, **değerler geçmişi özyinelemesi** (course-of-values recursion) ile bir tanımdır. $y$ üzerinden güçlü tümevarımla en çok bir fonksiyon tanımlar. Aşağıdaki ispat bir fonksiyonun gerçekten tanımlandığını gösterir.

::: proposition prop:prec-course-of-values (Değerler geçmişi özyinelemesi) {lean="none: the proof needs the coding of sequences, which this library has not stated yet"}
$g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$ ilkel özyinelemeli olsun ve $h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ fonksiyonu
$$ h(x, y) = g\bigl(x, y, \overline{h}(x, y)\bigr) $$ {#eq:prec-course-of-values}
eşitliğini bütün $x$ ve $y$ için sağlasın. O zaman $h$ ilkel özyinelemelidir. Aynı sonuç, $g \colon \mathbb{N}^2 \to \mathbb{N}$ ve $h \colon \mathbb{N} \to \mathbb{N}$ için $x$ olmadan da geçerlidir.
:::

::: proof
Geçmiş her seferinde bir değer büyür ve yeni değer öne konur:
$$ \overline{h}(x, 0) = 0, \qquad \overline{h}(x, y + 1) = \operatorname{cons}\bigl(h(x, y), \overline{h}(x, y)\bigr) = \operatorname{cons}\bigl(g(x, y, \overline{h}(x, y)), \overline{h}(x, y)\bigr). $$
İkinci eşitlik, $\operatorname{code}(a_1, a_2, \dots, a_m) = \operatorname{cons}(a_1, \operatorname{code}(a_2, \dots, a_m))$ olduğu için doğrudur. Sağ taraf $x$, $y$ ve $\overline{h}(x, y)$ değerlerinin ilkel özyinelemeli bir fonksiyonudur. Bu yüzden $\overline{h}$ ilkel özyinelemeyle tanımlanır ve ilkel özyinelemelidir. O zaman $h(x, y) = g(x, y, \overline{h}(x, y))$ bir bileşkedir. $x$ olmadan özyineleme $\operatorname{Rec}(0, \cdot)$ olur.
:::

En yeni değerin başta olduğu sıra, adımı tek bir $\operatorname{cons}$ yapar. En eski değer başta olsaydı, adım yeni değeri sona koymak zorunda kalırdı. Bu da ilkel özyinelemelidir ama daha uzun bir ispat ister.

Örnek olarak, $C_0 = 1$ ve $y \ge 1$ için $C_{y} = \sum_{i < y} C_i \, C_{y - 1 - i}$ olan Catalan sayıları, $y$ düğümlü ikili ağaçları sayar (D1, @def:catalan-number). Burada $i < y$ için $C_i = \operatorname{entry}(\overline{C}(y), y - i)$ olur. Adım şudur:
$$ g(y, z) = \begin{cases} 1 & \text{eğer } y = 0, \\ \sum_{i < y} \operatorname{entry}(z, y - i) \cdot \operatorname{entry}(z, i + 1) & \text{eğer } y \ge 1, \end{cases} $$
çünkü $C_{y - 1 - i} = \operatorname{entry}(\overline{C}(y), i + 1)$ olur. Bu bir sınırlı toplam ve durumlarla bir tanımdır. Bu yüzden $y \mapsto C_y$, @prop:prec-course-of-values gereğince ilkel özyinelemelidir. Değerler $1, 1, 2, 5, 14, 42, \dots$ olur.

## Hâlâ eksik olan

Bu bölümde şimdiye kadarki her özyineleme tek bir argüman üzerinden ilerler ve önceden bilinen sayıda adımda $0$'a iner. İki argüman üzerinde aynı anda yapılan bir özyineleme farklı türdendir: $(m + 1, n + 1)$ noktasındaki değer, ikinci argümanı kendisi fonksiyonun bir değeri olan bir noktada fonksiyonu çağırır. Bir sonraki kısım, böyle iç içe bir özyinelemenin sınıfın dışına çıkabileceğini gösterir.

::: check chk:prec-course-of-values
1. $h(y) = F_y$ Fibonacci sayıları için $\overline{h}(3)$ değerini önce bir liste olarak, sonra $0$'a üç kez uygulanan $\operatorname{cons}$ olarak yazın.
2. $h(0) = 1$ ve $y \ge 1$ için $h(y) = h(0) + h(1) + \dots + h(y - 1)$ olsun. @eq:prec-course-of-values içindeki $g$ adımını yazın ve $h(4)$ değerini hesaplayın.
3. $\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$ eşitliği neden yalnızca $1 \le i \le y$ için geçerlidir? $i > y$ için değeri nedir?
:::
