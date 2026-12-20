---
title: Tekrarlama bağıntıları ve diferansiyel denklemler
source: content/A6-modules/04-pid-modules-at-work/06-pidm-recurrences.md
source_hash: "c8a7aca5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Modül olarak diziler

$k$ bir cisim olsun ve $S = k^{\mathbb{N}}$, $a = (a_0, a_1, a_2, \dots)$ dizilerinin uzayı olsun. $\sigma(a) = (a_1, a_2, \dots)$ kaydırması doğrusaldır, bu yüzden $S$, @def:canf-module-of-operator içindeki gibi $x \cdot a = \sigma(a)$ ile bir $k[x]$-modülüdür. Monik bir $f = x^d + c_{d-1}x^{d-1} + \dots + c_0$ polinomu için şu eşitlik geçerlidir:
$$ (f \cdot a)_n = a_{n+d} + c_{d-1}a_{n+d-1} + \dots + c_0 a_n . $$
Böylece $a_{n+d} = -c_{d-1}a_{n+d-1} - \dots - c_0a_n$ doğrusal indirgeme bağıntısını sağlayan diziler şu alt modülün elemanlarıdır:
$$ S_f = \{ a \in S : f \cdot a = 0 \} . $$
$S_f$ içindeki bir dizi ilk $d$ teriminden belirlenir ve ilk $d$ terim için her değer olabilir, bu yüzden $S_f$, $k$ üzerinde $d$ boyutlu bir vektör uzayıdır. A1 bu tür bağıntıları özvektörlerle çözdü (@prop:eig-recurrence) ve @ex:eig-repeated-root katlı bir kökün daha fazlasını gerektirdiğini gösterdi. Modül bakışı bütün çözümleri bir seferde bulur. Önce, bir çarpımın sıfırladığı modülü parçalayan bir lemma verelim.

::: lemma lem:pidm-primary (Bir çarpımın sıfırladığı modülün parçalanması)
$F$ bir cisim, $M$ bir $F[x]$-modülü ve $f = f_1 f_2 \cdots f_s$ olsun; burada $f_1, \dots, f_s \in F[x]$ ikişer ikişer aralarında asaldır. $fM = 0$ ise şu eşitlik geçerlidir:
$$ M = M_1 \oplus \dots \oplus M_s, \qquad M_i = \{ m \in M : f_i m = 0 \} . $$
:::

::: proof
Bu, @thm:minp-primary-decomposition içindeki madde 1'in ispatıdır ve yalnızca $f$'nin modülü sıfırladığını kullanır. $q_i = f / f_i$ olsun. Hiçbir indirgenemez polinom bütün $q_i$'leri bölmez, bu yüzden $s_1q_1 + \dots + s_sq_s = 1$ olacak şekilde $s_i$ vardır. $e_i = s_iq_i$ olsun. Her $m \in M$ için $m = \sum e_i m$ olur ve $f_i e_i m = s_i f m = 0$ olduğundan $e_i m \in M_i$ bulunur. $m_i \in M_i$ olmak üzere $m_1 + \dots + m_s = 0$ ise $e_j$ ile çarpalım: $i \neq j$ için $f_i$, $q_j$'yi böler, bu yüzden $e_j m_i = 0$ olur ve $e_j m_j = m_j - \sum_{i \neq j} e_i m_j = m_j$ elde edilir. Demek ki $m_j = 0$ ve toplam direkttir.
:::

## Bir doğrusal indirgeme bağıntısının çözümleri

::: theorem thm:pidm-recurrence (Doğrusal indirgeme bağıntıları)
$k$, karakteristiği $0$ olan bir cisim olsun ve $f = (x - \lambda_1)^{m_1} \cdots (x - \lambda_s)^{m_s}$ olsun; burada $\lambda_i \in k$ farklı ve sıfırdan farklıdır.

1. $S_f = S_{(x - \lambda_1)^{m_1}} \oplus \dots \oplus S_{(x - \lambda_s)^{m_s}}$.
2. $\lambda \neq 0$ ve $m \geq 1$ için $S_{(x - \lambda)^m} = \{ (p(n)\lambda^n)_{n \geq 0} : p \in k[t], \ \deg p < m \}$ olur; burada $\deg 0 = -\infty$.
3. $1 \leq i \leq s$ ve $0 \leq j < m_i$ için $(n^j \lambda_i^n)_n$ dizileri $S_f$ için bir taban oluşturur.
:::

::: proof
1. $\lambda_i$ farklı olduğundan $(x - \lambda_i)^{m_i}$ çarpanları ikişer ikişer aralarında asaldır. @lem:pidm-primary lemmasını $M = S_f$ için uygulayın.

2. $\lambda \neq 0$ olduğundan her dizi, tek bir $b$ dizisi için $a_n = \lambda^n b_n$ biçimindedir. $\Delta b = (b_{n+1} - b_n)_n$ farkı olsun. O zaman şu eşitlik geçerlidir:
$$ ((x - \lambda) \cdot a)_n = \lambda^{n+1}b_{n+1} - \lambda^{n+1}b_n = \lambda^{n+1}(\Delta b)_n , $$
ve tümevarımla $((x - \lambda)^m \cdot a)_n = \lambda^{n+m}(\Delta^m b)_n$ bulunur. Bu yüzden ancak ve ancak $\Delta^m b = 0$ ise $a \in S_{(x - \lambda)^m}$ olur. $\binom{t}{j} = t(t - 1) \cdots (t - j + 1)/j!$ olsun; bu, $k[t]$ içinde $j$ dereceli bir polinomdur ve $k$ içinde $j! \neq 0$ olmasını gerektirir. Pascal kuralı, $j \geq 1$ için $\Delta \binom{n}{j} = \binom{n}{j - 1}$ ve $\Delta \binom{n}{0} = 0$ verir. $j < m$ için $\binom{t}{j}$ polinomları, derecesi $m$'den küçük polinomların bir tabanını oluşturur, bu yüzden $\deg p < m$ iken $\Delta^m$, $(p(n))_n$ dizisini sıfırlar. Tersine, $\Delta^m b = 0$ olsun. $m = 1$ için $b$ sabittir. $m > 1$ için tümevarımla $\Delta b = \sum_{j < m - 1} c_j \binom{n}{j}$ olur ve şu eşitlik elde edilir:
$$ b_n = b_0 + \sum_{l < n} (\Delta b)_l = b_0 + \sum_{j < m - 1} c_j \binom{n}{j + 1} , $$
burada $\sum_{l < n} \binom{l}{j} = \binom{n}{j + 1}$ toplamı kullanıldı. Demek ki $b_n = p(n)$ ve $\deg p < m$.

3. $j < m$ için $t^j$ polinomları, derecesi $m$'den küçük polinomların bir tabanını oluşturur. $p \mapsto (p(n)\lambda^n)_n$ dönüşümü bire birdir: her $n \in \mathbb{N}$ için $p(n) = 0$ ise $p$'nin sonsuz çoklukta kökü vardır, çünkü $0, 1, 2, \dots$ karakteristiği $0$ olan bir cisimde farklıdır, ve $p = 0$ olur. Böylece $j < m$ için $(n^j\lambda^n)_n$ dizileri $S_{(x - \lambda)^m}$ için bir taban oluşturur ve madde 1 bu tabanları birleştirir.
:::

$f$, $k$ üzerinde parçalanmıyorsa teorem, $\lambda_i$ bir cisim genişlemesinde alınarak geçerlidir; $\mathbb{Q}$ üzerinde $\lambda_i \in \mathbb{C}$ alabiliriz. $f(0) = 0$ ise $x^m$ çarpanı, $m - 1$ numaralı yerden sonra $0$ olan dizileri ekler.

::: example ex:pidm-recurrence (Çift katlı kök)
@ex:eig-repeated-root içindeki $a_{n+2} = 4a_{n+1} - 4a_n$ bağıntısında $f = x^2 - 4x + 4 = (x - 2)^2$ olur. Teorem gereğince çözümleri $a_n = (c_0 + c_1n)2^n$ biçimindedir. $a_0 = 1$, $a_1 = 4$ başlangıcı $c_0 = 1$ ve $2(1 + c_1) = 4$ verir, yani $a_n = (1 + n)2^n$: $1, 4, 12, 32, 80, \dots$ $a_0 = 0$, $a_1 = 2$ başlangıcı $a_n = n2^n$ verir; bu, orada bulunan $n2^{n-1}$ çözümünün iki katıdır. `examples/A6/pidwork` içindeki testler bağıntıyı çalıştırır ve terimleri bu formüllerle karşılaştırır.
:::

::: figure fig:pidm-recurrence {fig=a6-pidm-recurrence width=0.9}
$(1, 4)$ ve $(0, 2)$ başlangıçları için $a_{n+2} = 4a_{n+1} - 4a_n$ bağıntısının $n = 0, \dots, 8$ terimlerinin $2^n$'ye oranları. $1 + n$ ve $n$ oranları doğrular üzerinde durur: $a_n = p(n)2^n$ içinde $p$ polinomunun derecesi, $2$ kökünün üssü olan $2$'den küçüktür.
:::

Teorem Jordan biçimiyle örtüşür. $S_{(x - \lambda)^m}$ uzayının $j = 0, \dots, m - 1$ için $e_j = \bigl(\binom{n}{j}\lambda^{n - j}\bigr)_n$ tabanında Pascal kuralı $\sigma(e_j) = \lambda e_j + e_{j-1}$ verir, bu yüzden kaydırmanın matrisi $J_m(\lambda)$ olur. Bunlar, @prop:jor-power içindeki $J_m(\lambda)^n$ matrisinin elemanlarıdır.

## Doğrusal diferansiyel denklemler

Aynı argüman fonksiyonlar için de işler. $C^\infty$, $\mathbb{R} \to \mathbb{C}$ pürüzsüz fonksiyonların uzayı olsun; bu, $x \cdot g = g'$ ile bir $\mathbb{C}[x]$-modülüdür ve türevi $D$ ile yazarız.

::: proposition prop:pidm-exp-jordan ($(D - \lambda)^m g = 0$ denkleminin çözümleri)
$\lambda \in \mathbb{C}$ ve $m \geq 1$ için
$$ \{ g \in C^\infty : (D - \lambda)^m g = 0 \} = \{ p(t)e^{\lambda t} : p \in \mathbb{C}[t], \ \deg p < m \} . $$
Dolayısıyla $\lambda_i$ farklı olmak üzere monik $f = \prod (x - \lambda_i)^{m_i}$ için $f(D)g = 0$ denkleminin çözümlerinin tabanı $0 \leq j < m_i$ için $t^je^{\lambda_it}$ fonksiyonlarıdır ve çözümler $\deg f$ boyutlu bir uzay oluşturur.
:::

::: proof
$g = e^{\lambda t}h$ yazın. O zaman $(D - \lambda)g = \lambda e^{\lambda t}h + e^{\lambda t}h' - \lambda e^{\lambda t}h = e^{\lambda t}h'$ olur ve tümevarımla $(D - \lambda)^m g = e^{\lambda t}h^{(m)}$ bulunur. Bu yüzden ancak ve ancak $h^{(m)} = 0$ ise, yani $h$ derecesi $m$'den küçük bir polinomsa $(D - \lambda)^m g = 0$ olur: $\mathbb{R}$ üzerinde türevi $0$ olan bir fonksiyon sabittir (gerçek ve sanal kısma uygulanır) ve $m$ kez integral alırız. İkinci iddia için, @lem:pidm-primary lemması $\{g : f(D)g = 0\}$ modülüne uygulandığında modülü $(D - \lambda_i)^{m_i}$ çekirdeklerinin direkt toplamı yapar ve birinci iddiaya göre $\lambda_i$ için çekirdek, $\deg p < m_i$ olan $p(t)e^{\lambda_it}$ fonksiyonlarının kümesidir. Bu çekirdekte $j < m_i$ için $t^je^{\lambda_it}$ fonksiyonları doğrusal bağımsızdır: her $t$ için $p(t)e^{\lambda_it} = 0$ ise $e^{\lambda_it} \neq 0$ olduğundan her gerçek $t$ için $p(t) = 0$ olur, yani $p = 0$. Toplam terimlerinin tabanları birlikte toplamın bir tabanını verir.
:::

$A$, $n \times n$ karmaşık bir matris olmak üzere $u' = Au$ sistemi için modül bakışı, herhangi bir hesaptan önce çözümlerin biçimini verir. $u$ bir çözüm olsun. O zaman her $j$ için $D^ju = A^ju$ olur, bu yüzden her $p$ polinomu için $p(D)u = p(A)u$ olur. $p = m_A$, yani minimal polinom alınırsa $m_A(D)u = 0$ olur, dolayısıyla $u$'nun her koordinatını $m_A(D)$ sıfırlar. $m_A = \prod (x - \lambda_i)^{e_i}$ ise her çözümün her koordinatı, @prop:pidm-exp-jordan gereğince $j < e_i$ için $t^je^{\lambda_it}$ fonksiyonlarının bir birleşimidir. $e_i$ üssü, $\lambda_i$ için en büyük Jordan bloğunun boyutudur; bu, @thm:jor-exp-block ile uyumludur ve ispatı $\mathbb{C}$ üzerinde aynı biçimde işleyen A1'in @thm:linear-ode teoremi, verilen bir başlangıçla çözümü $e^{tA}u(0)$ olarak verir.

::: check chk:pidm-recurrences
1. $a_0 = 1$ ve $a_1 = 6$ ile $a_{n+2} = 6a_{n+1} - 9a_n$ bağıntısını çözün.
2. $g''' - 3g'' + 3g' - g = 0$ denkleminin çözümleri için bir taban verin.
3. $3 \times 3$ türünden bir $A$ matrisi için $m_A = (x - 1)^2$ olsun. $x' = Ax$ çözümlerinin koordinatları olarak hangi fonksiyonlar çıkabilir?
:::
