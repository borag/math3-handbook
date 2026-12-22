---
title: Bir operatörün modülü
source: content/A2-advanced-linear-algebra/07-rational-form/01-rcf-module.md
source_hash: "9cb8f4e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$T$, $F$ cismi üzerinde $n$ boyutlu bir $V$ vektör uzayında bir operatör olsun. $F[x]$ içindeki bir $p$ polinomu ve bir $v$ vektörü için $p(T)v$ vektörü tanımlıdır ve Bölüm 5, $p \mapsto p(T)$ eşlemesinin toplamları ve çarpımları koruduğunu gösterdi (@prop:minp-evaluation). Böylece polinomlar, skalerler gibi, $V$ üzerinde etki eder.

::: definition def:rcf-module-of-operator (Operatörün modülü)
Bir $T$ operatörü için **operatörün modülü** (module of the operator), $V$ uzayına bir vektörün bir polinomla şu çarpımı eklenerek elde edilen yapıdır:
$$ p \cdot v = p(T) v \qquad (p \in F[x], \; v \in V). $$
Bunu $V_T$ diye yazarız. $n \times n$ türünde bir $A$ matrisi için, $A$'nın $F^n$ üzerindeki modülünü $V_A$ diye yazarız.
:::

::: lean def:rcf-module-of-operator
:::

Bir vektör uzayının kuralları, skalerlerin yerine polinomlar konarak bu çarpma için de geçerlidir:
$$ p \cdot (u + v) = p \cdot u + p \cdot v, \quad (p + q) \cdot v = p \cdot v + q \cdot v, \quad (pq) \cdot v = p \cdot (q \cdot v), \quad 1 \cdot v = v. $$
Üçüncü kural $(pq)(T) = p(T) q(T)$ eşitliğidir. Bir toplama işlemi ve bir halkanın elemanlarıyla bir çarpma işlemi olan ve bu kuralları sağlayan bir küme, o halka üzerinde bir [modül]{.idx} olur. A6 modülleri genel olarak inceler. Burada yalnızca $V_T$ modülüne ihtiyacımız var ve bu sözcüğü bu yapının adı olarak kullanıyoruz. Sabit bir $c$ polinomu $c$ skaleri gibi, $x$ ise $T$ gibi etki eder. Böylece $V_T$, $V$ vektör uzayını ve $T$ operatörünü tek bir nesnede tutar.

Bir vektör uzayından büyük bir fark vardır. Bir vektör uzayında $c \neq 0$ iken $c \cdot v = 0$ olması $v = 0$ olmasını gerektirir. $V_T$ içinde ise $m_T$ polinomu $0$ değildir ve her $v$ için $m_T \cdot v = 0$ olur.

::: example ex:rcf-module-diagonal (Köşegen bir matrisin modülü)
$A = \operatorname{diag}(2, 3)$ matrisi $\mathbb{Q}^2$ üzerinde olsun. O zaman $p \cdot (a, b) = (p(2) a, p(3) b)$ olur. $x - 2$ polinomu birinci ekseni, $x - 3$ polinomu ikinci ekseni sıfırlar. Çarpımları $(x - 2)(x - 3) = m_A$, bütün $\mathbb{Q}^2$ uzayını sıfırlar. $v = (1, 1)$ vektörünü yalnızca $m_A$'nın katları sıfırlar ve $p$, $\mathbb{Q}[x]$ içinde dolaşırken $p \cdot v = (p(2), p(3))$ bütün $\mathbb{Q}^2$ uzayını tarar.
:::

## Sözlük

Tek bir operatör için her kavramın, modüller dilinde bir adı vardır. $V_T$ modülünün bir [alt modül]{.idx}ü, her $p$ için ve $W$ içindeki her $w$ için $p \cdot w$ vektörü $W$ içinde olan bir $W$ alt uzayıdır. Bir [modül dönüşümü]{.idx} $S: V_T \to V'_{T'}$, $S(p \cdot v) = p \cdot S(v)$ koşulunu sağlayan bir doğrusal dönüşümdür. Modüllerin izomorfizması, birebir ve örten bir modül dönüşümüdür.

::: proposition prop:rcf-dictionary (Sözlük)
$T$, $V$ üzerinde ve $T'$, $V'$ üzerinde etki etsin; ikisi de $F$ üzerinde olsun.

1. $V$'nin bir $W$ alt uzayı, ancak ve ancak $T$ altında değişmez ise $V_T$'nin bir alt modülüdür.
2. Bir $S: V \to V'$ doğrusal dönüşümü, ancak ve ancak $S T = T' S$ ise bir $V_T \to V'_{T'}$ modül dönüşümüdür.
3. $V_T$ ve $V'_{T'}$ modülleri, ancak ve ancak $T' = S T S^{-1}$ koşulunu sağlayan tersinir bir $S: V \to V'$ doğrusal dönüşümü varsa izomorftur. İki $n \times n$ matris için, ancak ve ancak $A$ ile $B$ benzer ise $V_A \cong V_B$ olur.
4. $V$ içindeki her $v$ için $p \cdot v = 0$ olan $p$ polinomları, $m_T$'nin katlarıdır.
5. $v$'yi içeren en küçük alt modül $\{ p(T)v : p \in F[x] \}$ kümesidir, yani $v, Tv, T^2 v, \dots$ vektörlerinin germesidir.
:::

::: proof
1. $W$ bir alt modülse $x \cdot w = Tw$ vektörü $W$ içindedir. $W$ değişmezse her $k$ için $T^k w$ vektörü $W$ içindedir ve her $p(T)w$ bileşimi de öyledir.
2. $S$ bir modül dönüşümüyse $p = x$ alın: $S(Tv) = T'S(v)$. $ST = T'S$ ise tümevarımla $S T^k = T'^k S$ olur ve böylece her $p$ için $S p(T) = p(T') S$ olur.
3. Bu, tersinir bir $S$ için madde 2'dir. Matrisler için tersinir bir $S: F^n \to F^n$ dönüşümü tersinir bir matristir ve $B = SAS^{-1}$ benzerliğin tanımıdır.
4. Bu, $m_T$'nin tanımıdır (@thm:minp-minimal-polynomial).
5. $v$'yi içeren her alt modül her $p(T)v$ vektörünü içerir. Bu vektörlerin kümesi bir alt modüldür, çünkü $q \cdot p(T)v = (qp)(T)v$.
:::

::: lean prop:rcf-dictionary
:::

@fig:rcf-dictionary içindeki resim iki dili yan yana koyar. Bölümün geri kalanı her ikisinde de çalışır. Önermeler matrisler ve benzerlik hakkındadır. İspatlar çoğu zaman modüller diliyle daha iyi okunur.

::: figure fig:rcf-dictionary {fig=a2-rcf-dictionary width=0.85}
Tek bir operatör ile onun modülü arasındaki sözlük. Her satır, $V$ üzerindeki $T$ için bir kavramı (solda), $F[x]$ üzerindeki $V_T$ için karşılığıyla (sağda) eşleştirir.
:::

Madde 5'teki modül, bir sonraki kısmın devirli alt uzayıdır. Bölüm 4'teki direkt toplamlar da çevrilir. $V = W_1 \oplus W_2$ ise ve her iki $W_i$ de değişmezse, $V_T$ modülü $W_1$ ve $W_2$ alt modüllerinin direkt toplamıdır. $W_1$ ve $W_2$'nin tabanlarından oluşan bir tabanda $T$'nin matrisi blok köşegendir (@thm:inv-block-triangular). Yani $V_T$'nin alt modüllere ayrılması, matrisin bloklara ayrılmasıdır. Bölümün amacı, $V_T$'yi olabildiğince basit parçalara ayırmaktır.

::: pitfall pit:rcf-not-vector-space (F[x] üzerinde bir modül, F[x] üzerinde bir vektör uzayı değildir)
$F[x]$ halkası bir cisim değildir: $x$'in tersi yoktur. Bu yüzden tabanlarla ilgili olgular buraya taşınmaz. Örneğin $V = 0$ değilse $V_T$'nin $F[x]$ üzerinde tabanı yoktur, çünkü her $v$ için $m_T \cdot v = 0$ olur ve bu yüzden tek başına alınan hiçbir vektör $F[x]$ üzerinde bağımsız değildir. Sonlu boyutlu bir $V_T$'nin $F$ üzerinde tabanı vardır, ama bu bölümün gösterdiği gibi, $F[x]$ üzerindeki yapısı devirli parçaların direkt toplamıdır.
:::

::: check chk:rcf-module
$A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisi $\mathbb{Q}^2$ üzerinde olsun. $V_A$ içinde $(x^2 + 3x + 5) \cdot (a, b)$ vektörünü hesaplayın. Her vektörü hangi polinomlar sıfırlar? $V_A$'nın alt modüllerini bulun.
:::
