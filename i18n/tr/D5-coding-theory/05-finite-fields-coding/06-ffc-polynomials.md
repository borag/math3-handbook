---
title: "Uygulamada polinomlar"
source: content/D5-coding-theory/05-finite-fields-coding/06-ffc-polynomials.md
source_hash: "03fb742d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 7 ve 8'in çözücüleri, $\mathbb{F}_q$ üzerinde Öklid algoritmasına, interpolasyona ve köklere ihtiyaç duyar.

## Derecelerle Öklid algoritması

$b \ne 0$ olan $a, b \in \mathbb{F}_q[x]$ alın. $r_0 = a$, $s_0 = 1$, $t_0 = 0$ ve $r_1 = b$, $s_1 = 0$, $t_1 = 1$ ile başlayın. $r_i \ne 0$ olduğu sürece kalanlı bölme yapın (@thm:pring-division) ve üç sütunda da aynı bölümü kullanın:
$$ r_{i-1} = Q_i r_i + r_{i+1} , \qquad s_{i+1} = s_{i-1} - Q_i s_i , \qquad t_{i+1} = t_{i-1} - Q_i t_i . $$ {#eq:ffc-euclid}
Burada $r_{i+1} = 0$ ya da $\deg r_{i+1} < \deg r_i$'dir. Algoritma, bir $h \ge 1$ için $r_{h+1} = 0$ ile biter ve $r_h$ bir en büyük ortak bölendir (@prop:ufd-euclid-gcd).

::: algorithm alg:ffc-poly (Bölme ve Öklid algoritması)
1. $a$'nın $b \ne 0$'a bölünmesi: $r \leftarrow a$, $Q \leftarrow 0$
2. | $r \ne 0$ ve $\deg r \ge \deg b$ olduğu sürece: $r$'nin baş terimini yok eden $c x^e b$ katını çıkarın ve $Q$'ya $c x^e$ ekleyin
3. | $Q$'yu ve $r$'yi döndürün
4. Öklid: $(a, 1, 0)$ ve $(b, 0, 1)$ satırlarını yazın
5. | son $(r, s, t)$ satırında $r \ne 0$ olduğu sürece: ondan önceki $r$'yi $r$'ye bölün ve ondan önceki satırdan son satırın $Q$ katının çıkarılmasıyla elde edilen satırı sona ekleyin
6. | satırları döndürün
:::

::: lean alg:ffc-poly
:::

::: proposition prop:ffc-euclid-degrees (Öklid algoritmasında dereceler) {lean="none: an invariant of the steps of the extended Euclidean algorithm for the degrees of the cofactors; Mathlib has no such statement"}
$b \ne 0$ olsun. O zaman $0 \le i \le h + 1$ için $r_i = s_i a + t_i b$'dir. Ayrıca $a \ne 0$ ve $\deg a \ge \deg b$ ise
$$ \deg t_i + \deg r_{i-1} = \deg a \qquad \text{şu değerler için: } 1 \le i \le h + 1 . $$
:::

::: proof
İlk iddia $i = 0, 1$ için doğrudur ve @eq:ffc-euclid onu $i - 1$ ve $i$'den $i + 1$'e taşır.

İkincisi için $i = 1$ durumu açıktır, çünkü $t_1 = 1$ ve $r_0 = a$'dır. Bölmede baş terimleri karşılaştırmak $\deg Q_i = \deg r_{i-1} - \deg r_i$ verir. $1 \le i \le h$ için $\deg t_{i+1} = \deg t_i + \deg Q_i$ olduğunu öne sürüyoruz. $i = 1$ için bu doğrudur, çünkü $t_2 = -Q_1$'dir. $i \ge 2$ olsun. O zaman $\deg Q_i \ge 1$'dir ve tümevarımla $\deg t_{i-1} \le \deg t_i$'dir. Demek ki $Q_i t_i$'nin derecesi $t_{i-1}$'inkinden büyüktür ve $t_{i+1}$'in derecesini o verir. Demek ki $\deg t_{i+1} + \deg r_i = \deg t_i + \deg r_{i-1}$'dir ve bütün bu toplamlar $\deg a$'dır.
:::

$a \ne 0$ iken $\deg b > \deg a$ ise ilk adım yalnızca $a$ ile $b$'nin yerlerini değiştirir. O zaman $t_2 = 0$'dır ve eşitlik $i = 2$ için bozulur.

Ortasında durdurulduğunda algoritma, $r_i$'nin ve $t_i$'nin derecesi küçük olmak üzere $r_i \equiv t_i b \pmod a$ verir. Bölüm 8 bu yolla çözer.

::: example ex:ffc-euclid (Bir baytın tersi)
$\mathbb{F}_2$ üzerinde $a = x^8 + x^4 + x^3 + x + 1$ ve $\texttt{53}$ baytı olan $b = x^6 + x^4 + x + 1$ alın. Satırlar şunlardır:

| $i$ | $r_i$ | $t_i$ |
| --- | --- | --- |
| 0 | $x^8 + x^4 + x^3 + x + 1$ | $0$ |
| 1 | $x^6 + x^4 + x + 1$ | $1$ |
| 2 | $x^2$ | $x^2 + 1$ |
| 3 | $x + 1$ | $x^6 + x^2 + 1$ |
| 4 | $1$ | $x^7 + x^6 + x^3 + x$ |
| 5 | $0$ | $x^8 + x^4 + x^3 + x + 1$ |

4\. satır $t_4 b \equiv 1 \pmod a$ olduğunu söyler. Demek ki AES'in cisminde $\texttt{53}$'ün tersi $\texttt{CA}$'dır. @fig:ffc-euclid dereceleri gösterir.
:::

::: figure fig:ffc-euclid {fig=d5-ffc-euclid width=0.9}
@ex:ffc-euclid örneğindeki çalışmada dereceler. $i$. satırda $t_i$'nin çubuğu ile $r_{i-1}$'in çubuğunun toplam uzunluğu 8, yani $a$'nın derecesidir.
:::

## İnterpolasyon

$x_1, \dots, x_n$, $\mathbb{F}_q$'nun birbirinden farklı elemanları ve $y_1, \dots, y_n \in \mathbb{F}_q$ olsun. @prop:dual-lagrange gereğince, derecesi $n$'den küçük olan ve $x_i$'lerde $y_i$ değerlerini alan tek bir polinom vardır. [[lagrange-basis|Lagrange tabanında]] bu polinom şudur:
$$ \sum_{i=1}^{n} \frac{y_i}{P_i(x_i)}\, P_i , \qquad P_i = \prod_{j \ne i} (x - x_j) . $$ {#eq:ffc-interpolation}

`Interpolate` fonksiyonu önce $P = \prod_j (x - x_j)$'yi yaklaşık $n^2/2$ çarpımla hesaplar. Sonra her $P_i = P/(x - x_i)$, bunun $x_i$'deki değeri ve toplamdaki payı, her biri yaklaşık $n$ çarpım gerektirir. Hepsi birlikte $O(n^2)$ işlemdir.

## Kökler

Bir çözücü, kökleri hatalı konumları belirten bir polinom bulur. Küçük bir cisimde bütün elemanları dener.

::: algorithm alg:ffc-roots (Chien araması)
1. girdi: $\mathbb{F}_q$ üzerinde $f = f_0 + f_1 x + \dots + f_d x^d \ne 0$ ve $\mathbb{F}_q^\times$'in bir $g$ üreteci
2. $i = 0, \dots, d$ için $w_i \leftarrow f_i$
3. $k = 0, \dots, q - 2$ için:
4. | $w_0 + w_1 + \dots + w_d = 0$ ise: $g^k$ kökünü çıktı olarak verin
5. | $i = 1, \dots, d$ için $w_i \leftarrow w_i g^i$
:::

::: lean alg:ffc-roots
:::

Bu, **Chien araması**dır (Chien search). $k$. adımda $w_i = f_i g^{ik}$'dır, dolayısıyla toplam $f(g^k)$'dır. Her elemanın maliyeti, Horner yöntemindeki gibi, $d$ çarpım ve $d$ toplamdır. Kazanç donanımdadır, çünkü $i$. hücre her zaman aynı $g^i$ sabitiyle çarpar. Arama 0 elemanını test etmez; 0, ancak ve ancak $f_0 = 0$ ise bir köktür.

::: example ex:ffc-chien (On altı elemanlı cisimde üç kök)
$\mathbb{F}_{16}$ üzerinde $f = x^3 + x^2 + \alpha^{12} x + \alpha^5$ olsun. Arama $\alpha^2$, $\alpha^7$ ve $\alpha^{11}$ köklerini bulur (@fig:ffc-chien).
:::

::: figure fig:ffc-chien {fig=d5-ffc-chien width=1}
@ex:ffc-chien örneğindeki polinomun $k = 0, \dots, 14$ için $f(\alpha^k)$ değerleri. Yükseklik, değerin logaritmasıdır ve 0 değerleri en alttaki doğrunun üzerindedir. Üç kök işaretlenmiştir.
:::

Büyük bir cisim için ikinci bir yöntem vardır. @prop:ffld-roots-xq gereğince $x^q - x$, bütün $a \in \mathbb{F}_q$ elemanları için $x - a$'ların çarpımıdır. Demek ki $\gcd(f, x^q - x)$, $x - a$'ların, $f$'nin $\mathbb{F}_q$'daki farklı kökleri üzerinden çarpımıdır. Yinelenen kare alma, @prop:ffld-rabin önermesindeki gibi, $x^q \bmod f$'yi bulur. En büyük ortak bölenin derecesi köklerin sayısıdır. Berlekamp [@berlekamp1967], $f$'yi tam olarak çarpanlarına ayırır.

## Daha hızlı çarpımlar {#sec:ffc-link-d12 link=D12}

Derecesi $n$'den küçük olan iki polinomun terim terim çarpımı, cisimde en çok $n^2$ çarpım gerektirir. D12, çok daha azıyla yetinen hızlı Fourier dönüşümünü ele alır.

::: check chk:ffc-polynomials
1. Öklid algoritması, derecesi 10 olan $a$ ve derecesi 8 olan $b$ ile çalışıyor ve $r_3$'ün derecesi 4 oluyor. $t_4$'ün derecesi nedir?
2. $f \ne 0$ için $\gcd(f, x^q - x) = 1$ ne zaman sağlanır?
:::
