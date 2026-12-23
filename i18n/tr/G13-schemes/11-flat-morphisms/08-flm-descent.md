---
title: "İniş"
source: content/G13-schemes/11-flat-morphisms/08-flm-descent.md
source_hash: "e5abf175"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir halkayla yapıştırma

$f_1, \dots, f_r$ bir $A$ halkasının birim idealini üretsin. Demetler yapıştırılabildiği için, $A$ üzerindeki bir modül, $A_{f_i}$ halkaları üzerindeki $N_i$ modüllerinden yapıştırılabilir. Veriler $A_{f_if_j}$ halkaları üzerindeki izomorfizmalardır ve koşul $A_{f_if_jf_l}$ halkaları üzerindedir. Bütün bunları tek bir halkaya koyuyoruz: $B = \prod_i A_{f_i}$ ve $N = \prod_i N_i$ olsun. $A \to B$ dönüşümü sadık düzdür, çünkü $\coprod_i D(f_i) \to \operatorname{Spec} A$ düz ve örtendir (@thm:flt-faithful). Ayrıca şunlar geçerlidir:
$$ B \otimes_A B = \prod_{i, j} A_{f_if_j}, \qquad B \otimes_A B \otimes_A B = \prod_{i, j, l} A_{f_if_jf_l} . $$
Aynısını *her* $A \to B$ sadık düz dönüşümü için, örneğin $\mathbb{R} \to \mathbb{C}$ için yapabilir miyiz? Burada $\operatorname{Spec} \mathbb{R}$ tek bir noktadır ve Zariski topolojisinde yapıştırılacak bir şey yoktur.

Bu kısımda $A \to B$ halkaların bir homomorfizmasıdır ve bütün tensör çarpımları $A$ üzerindedir. $n$ çarpanlı $B \otimes \dots \otimes B$ için $B^{\otimes n}$ yazarız.

## Amitsur kompleksi

$M$ bir $A$-modülü olsun. $0 \le i \le n$ için $e_i : M \otimes B^{\otimes n} \to M \otimes B^{\otimes (n + 1)}$, $B$'nin ilk $i$ çarpanından sonra bir $1$ koyan dönüşüm olsun:
$$ e_i(m \otimes b_1 \otimes \dots \otimes b_n) = m \otimes b_1 \otimes \dots \otimes b_i \otimes 1 \otimes b_{i + 1} \otimes \dots \otimes b_n . $$
$d = \sum_{i = 0}^{n} (-1)^ie_i$ olsun. $i < j$ için $e_je_i = e_ie_{j - 1}$'dir, dolayısıyla $d \circ d$'nin terimleri ikişer ikişer birbirini götürür ve $d \circ d = 0$'dır. Şu diziye
$$ 0 \to M \xrightarrow{d} M \otimes B \xrightarrow{d} M \otimes B \otimes B \xrightarrow{d} \cdots $$ {#eq:flm-amitsur}
$M$'nin $A \to B$ için **Amitsur kompleksi** (Amitsur complex) denir. İlk iki dönüşümü $m \mapsto m \otimes 1$ ve $m \otimes b \mapsto m \otimes 1 \otimes b - m \otimes b \otimes 1$'dir.

::: theorem thm:flm-amitsur (Amitsur kompleksi tamdır) {lean="none: Mathlib has no Amitsur complex"}
$A \to B$ sadık düz ve $M$ bir $A$-modülü olsun. O zaman @eq:flm-amitsur dizisi tamdır.
:::

::: proof
*Birinci durum: $A$-cebirlerinin bir $\sigma : B \to A$ homomorfizması vardır.* $n \ge 0$ için şunu tanımlayın:
$$ h : M \otimes B^{\otimes (n + 1)} \to M \otimes B^{\otimes n}, \qquad h(m \otimes b_1 \otimes \dots \otimes b_{n + 1}) = \sigma(b_1)m \otimes b_2 \otimes \dots \otimes b_{n + 1} . $$
O zaman $he_0 = \operatorname{id}$ ve $i \ge 1$ için $he_i = e_{i - 1}h$'dir. $M$ üzerinde bu, $hd = \operatorname{id}$ verir. $n \ge 1$ olmak üzere $M \otimes B^{\otimes n}$ üzerinde şunu verir:
$$ hd = \operatorname{id} + \sum_{i = 1}^{n} (-1)^ie_{i - 1}h = \operatorname{id} - dh . $$
$dx = 0$ ise $x = d(hx)$'tir. Demek ki dizi tamdır.

*Genel durum.* $B$ sadık düz olduğundan, $A$-modüllerinin bir dizisi, $\otimes_A B$'den sonra tam ise tamdır (@prop:flt-faithful-module). $A' = B$, $B' = B \otimes_A A'$ ve $M' = M \otimes_A A'$ yazın. $M$'nin Amitsur kompleksinin $A'$ ile tensör çarpımı, $M'$'nün $A' \to B'$, $a' \mapsto 1 \otimes a'$ için Amitsur kompleksidir. Bu dönüşümün $B' \to A'$, $b \otimes a' \mapsto ba'$ kesiti vardır. Demek ki birinci durum uygulanır.
:::

Özel olarak $m \mapsto m \otimes 1$ birebirdir. Bir $x \in M \otimes B$ elemanı, ancak ve ancak $M \otimes B \otimes B$'deki iki görüntüsü eşitse $M$'den gelir. $B = \prod_i A_{f_i}$ için bu, $\widetilde{M}$'nin demet koşuludur.

## İniş verileri

Bir $B$-modülü ne zaman $A$'dan gelir? Bir $N$ $B$-modülü için $B \otimes B$ üzerindeki $N \otimes B$ ve $B \otimes N$ modülleri, $N$'nin, $\operatorname{Spec} B \times_{\operatorname{Spec} A} \operatorname{Spec} B$'nin iki izdüşümü altındaki geri çekmeleridir. $N = M \otimes B$ ise ikisi de $M$'nin geri çekmesidir, dolayısıyla doğal bir biçimde izomorftur.

::: definition def:flm-descent-datum (İniş verisi) {lean="none: the definition is left to a later pass, with the results that use it"}
$N$ bir $B$-modülü ve $\varphi : N \otimes B \to B \otimes N$, $B \otimes B$-modüllerinin bir izomorfizması olsun. $\varphi$, $B \otimes B \otimes B$-modüllerinin üç izomorfizmasını verir:
$$ \varphi_{12} = \varphi \otimes \operatorname{id} : N \otimes B \otimes B \to B \otimes N \otimes B, \qquad \varphi_{23} = \operatorname{id} \otimes \varphi : B \otimes N \otimes B \to B \otimes B \otimes N $$
ve $\varphi$'nin dıştaki çarpanlar üzerinde etki ettiği $\varphi_{13} : N \otimes B \otimes B \to B \otimes B \otimes N$: $\varphi(n \otimes c) = \sum_i b_i \otimes n_i$ ise $\varphi_{13}(n \otimes b \otimes c) = \sum_i b_i \otimes b \otimes n_i$'dir. Eğer şu geçerliyse
$$ \varphi_{13} = \varphi_{23} \circ \varphi_{12} , $$ {#eq:flm-cocycle}
$\varphi$'ye $N$ üzerinde bir **iniş verisi** (descent datum) denir. $B$-doğrusal bir $g : N \to N'$ dönüşümü, $\varphi' \circ (g \otimes \operatorname{id}) = (\operatorname{id} \otimes g) \circ \varphi$ ise $\varphi$ ve $\varphi'$ iniş verileriyle *uyumludur*.
:::

@eq:flm-cocycle koşulu, yapıştırmanın koçevrim koşuludur (@fig:flm-descent). Bir $M$ $A$-modülü için $M \otimes B$ modülünün şu *kanonik iniş verisi* vardır:
$$ \varphi_M\bigl((m \otimes b) \otimes b'\bigr) = b \otimes (m \otimes b') . $$ {#eq:flm-canonical}
@eq:flm-cocycle eşitliğinin iki tarafı da $(m \otimes b) \otimes b' \otimes b''$'yü $b \otimes b' \otimes (m \otimes b'')$'ye gönderir.

::: figure fig:flm-descent {fig=g13-flm-descent width=0.95}
$A \to B$ için iniş. Aşağıda: halkalar ve bir $1$ ekleyen dönüşümler. Yukarıda: $B$ üzerinde bir $N$ modülü, $B \otimes B$'ye iki geri çekmesi ile $\varphi$ izomorfizması ve $B \otimes B \otimes B$'ye üç geri çekmesi. Üçgen değişmeli olmalıdır. O zaman $N$, $A$ üzerindeki bir $M$ modülünden gelir.
:::

::: theorem thm:flm-descent (Modüller için sadık düz iniş) {lean="none: the proof needs the exactness of the Amitsur complex, which this library has not stated yet"}
$A \to B$ sadık düz olsun.

1. $M$ ve $M'$ $A$-modülleri için $f \mapsto f \otimes \operatorname{id}$ dönüşümü, $\operatorname{Hom}_A(M, M')$ kümesinden, kanonik iniş verileriyle uyumlu olan $B$-doğrusal $M \otimes B \to M' \otimes B$ dönüşümlerine bir birebir eşlemedir.
2. $\varphi$, $N$ $B$-modülü üzerinde bir iniş verisi olsun ve $M$ şu olsun:
$$ M = \{ n \in N : \varphi(n \otimes 1) = 1 \otimes n \} . $$ {#eq:flm-descended}
O zaman $M$, $N$'nin bir $A$-alt modülüdür ve $\lambda : M \otimes B \to N$, $m \otimes b \mapsto bm$, $\varphi_M$ ve $\varphi$ ile uyumlu olan bir izomorfizmadır.
:::

::: proof
*Madde 1.* $M' \to M' \otimes B$ birebir olduğundan $f$, $f \otimes \operatorname{id}$ ile belirlenir. $g$ uyumlu, $m \in M$ ve $g(m \otimes 1) = \sum_i m_i \otimes b_i$ olsun. $(m \otimes 1) \otimes 1$ elemanı için koşul, $B \otimes (M' \otimes B)$'de $\sum_i b_i \otimes (m_i \otimes 1) = \sum_i 1 \otimes (m_i \otimes b_i)$'dir. Demek ki $\sum_i m_i \otimes b_i \otimes 1 = \sum_i m_i \otimes 1 \otimes b_i$'dir. @thm:flm-amitsur gereğince $g(m \otimes 1) = f(m) \otimes 1$ olan biricik bir $f(m) \in M'$ vardır. $g$, $A$-doğrusal olduğundan $f$ dönüşümü de öyledir. $B$-doğrusal $g$ ve $f \otimes \operatorname{id}$ dönüşümleri bütün $m \otimes 1$'ler üzerinde aynıdır, dolayısıyla eşittir.

*Madde 2.* $\delta : N \to B \otimes N$, $\delta(n) = 1 \otimes n - \varphi(n \otimes 1)$ dönüşümü $A$-doğrusaldır ve çekirdeği $M$'dir. Satırları şunlar olan diyagramı ele alın:
$$ 0 \to M \otimes B \to N \otimes B \xrightarrow{\delta \otimes \operatorname{id}} B \otimes N \otimes B , $$
$$ 0 \to N \xrightarrow{\iota} B \otimes N \xrightarrow{\partial} B \otimes B \otimes N , $$
burada $\iota(n) = 1 \otimes n$ ve $\partial(b \otimes n) = 1 \otimes b \otimes n - b \otimes 1 \otimes n$'dir. $B$, $A$ üzerinde düz olduğundan birinci satır tamdır. İkinci satır, çarpanları başka bir sırada ve işareti başka olmak üzere, $N$ $A$-modülünün Amitsur kompleksinin başlangıcıdır. Demek ki o da tamdır. Birinci satırdan ikincisine giden düşey dönüşümler $\lambda$, $\varphi$ ve $\varphi_{23}$'tür.

Soldaki kare değişmelidir: $\varphi(m \otimes b) = (1 \otimes b)\varphi(m \otimes 1) = 1 \otimes bm = \iota(\lambda(m \otimes b))$. Sağdaki kare için $\varphi(n \otimes c) = \sum_i b_i \otimes n_i$ olsun. O zaman
$$ \varphi_{23}(1 \otimes n \otimes c) = \sum_i 1 \otimes b_i \otimes n_i, \qquad \varphi_{23}\bigl(\varphi(n \otimes 1) \otimes c\bigr) = \varphi_{23}\varphi_{12}(n \otimes 1 \otimes c) = \sum_i b_i \otimes 1 \otimes n_i , $$
burada son eşitlik koçevrim koşuludur. Fark $\partial(\varphi(n \otimes c))$'dir. Demek ki sağdaki kare değişmelidir.

$\varphi$ ve $\varphi_{23}$ dönüşümleri birebir örtendir. Bu yüzden $\varphi$, $\delta \otimes \operatorname{id}$'nin çekirdeğini $\partial$'nın çekirdeğine birebir örten olarak gönderir. Soldaki kare gereğince $\lambda$ birebir örtendir. Son olarak
$$ \varphi\bigl(\lambda(m \otimes b) \otimes b'\bigr) = (b \otimes b')\varphi(m \otimes 1) = b \otimes b'm = (\operatorname{id} \otimes \lambda)\bigl(\varphi_M((m \otimes b) \otimes b')\bigr) , $$
dolayısıyla $\lambda$ iniş verileriyle uyumludur.
:::

Buna **sadık düz iniş** (faithfully flat descent) denir: $A$ üzerindeki modüller, $B$ üzerindeki, bir iniş verisi olan modüllerle aynı şeydir. $B = A$ durumunun gösterdiği gibi, koçevrim koşulu gereklidir. Orada $\varphi$, $N$'nin bir otomorfizmasıdır ve @eq:flm-cocycle, $\varphi = \varphi^2$ olduğunu söyler, dolayısıyla $\varphi = \operatorname{id}$'dir. $N = \mathbb{Z}$ üzerinde $\varphi = -\operatorname{id}$ için $M = 0$ elde ederiz ve $\lambda$ bir izomorfizma değildir.

## Şemalar için iniş

$N$ bir $B$-cebiri ve $\varphi$ halkaların bir izomorfizması ise $M$, $N$'nin bir alt halkasıdır ve $\lambda$, $B$-cebirlerinin bir izomorfizmasıdır. Demek ki $\operatorname{Spec} B$ üzerindeki, bir iniş verisi olan bir afin şema, $\operatorname{Spec} A$ üzerindeki yalnız bir afin şemadan gelir. Aynı biçimde kuazi koherent demetler her sadık düz kuazi kompakt morfizma boyunca iner. Bunu ispatsız ifade ediyoruz [@grothendieck1971, Exposé VIII, Théorème 1.1]. Genel şemalar için bir iniş verisinin taban üzerindeki bir şemadan gelmesi gerekmez; bkz. [@gortzwedhorn2010, Bölüm 14].

Özellikler de iner. Bir morfizmanın sadık düz bir taban değişiminden sonra iyi bir özelliği varsa çoğu zaman bu özellik önceden de vardır. “İzomorfizma” ve “sonlu” için @exr:flm-isomorphism ve @exr:flm-finite alıştırmalarına bakın.

::: check chk:flm-descent
1. $L/K$ bir cisim genişlemesi ve $x \in L$ olsun ve $L \otimes_K L$'de $x \otimes 1 = 1 \otimes x$ olduğunu varsayın. $x \in K$ olduğunu gösterin.
2. $\mathbb{Z} \to \mathbb{Q}$ dönüşümü düzdür. $M \to M \otimes \mathbb{Q}$ hangi $M$ modülleri için birebir değildir? @thm:flm-amitsur teoreminin ispatı nerede bozulur?
3. $B = A \times A$ olsun. Bir $B$-modülü nedir ve onun üzerinde bir iniş verisi nedir?
4. $\varphi$, $N$ üzerinde bir iniş verisi ve $\psi : N \to N$ onun $B \otimes B \to B$ çarpması altındaki geri çekmesi olsun. $\psi = \operatorname{id}$ olduğunu gösterin.
:::
