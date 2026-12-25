---
title: Sadak temsilleri
source: content/A6-modules/01-modules-over-rings/06-lmod-quivers.md
source_hash: "c154087d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $k[x]$-modülü, tek bir matrisi olan bir vektör uzayıdır. Peki birkaç uzay arasında giden ve hiçbir koşula bağlı olmayan birkaç matris olursa ne olur? Bir sadak bu tür verinin biçimini kaydeder. Onun yol cebiri de modülleri bu veri olan halkadır.

## Sadaklar ve temsilleri

Bir **sadak** (quiver) $Q$ yönlü bir çizgedir: sonlu bir köşe kümesi, sonlu bir ok kümesi ve her $a$ oku için bir $s(a)$ kaynak köşesi ile bir $t(a)$ hedef köşesi. Döngülere ve aynı iki köşe arasındaki birden çok oka izin verilir. Üç sadak sık sık karşımıza çıkacak:

- $A_2$: $1$ ve $2$ köşeleri ile $1 \to 2$ oku.
- Döngü sadağı: bir köşe ve o köşeden kendisine giden bir ok.
- Kronecker sadağı: iki köşe ve $1 \to 2$ yönünde iki ok.

::: definition def:lmod-quiver-representation (Sadak temsili)
$Q$ bir sadak ve $k$ bir cisim olsun. $Q$ sadağının $k$ üzerinde bir **sadak temsili** (representation of a quiver), her $i$ köşesi için bir $V_i$ vektör uzayı ve her $a$ oku için bir $V_a : V_{s(a)} \to V_{t(a)}$ doğrusal dönüşümü seçmektir. Temsiller arasında bir $f : V \to W$ morfizması, her $a$ oku için $f_{t(a)} V_a = W_a f_{s(a)}$ olacak şekilde $f_i : V_i \to W_i$ doğrusal dönüşümlerinin seçilmesidir. $V$'nin boyut vektörü $\dim V_i$ sayılarını listeler.
:::

::: lean def:lmod-quiver-representation
:::

Bütün $V_i$ uzayları sonlu boyutluysa temsil, her ok için uygun boyutlarda bir matris içeren bir listedir. Döngü sadağının bir temsili, tek bir $A : V \to V$ matrisi olan bir $V$ uzayıdır, yani bir $k[x]$-modülüdür. Bir morfizma, $fA = Bf$ koşulunu sağlayan bir $f$ matrisidir, yani $k[x]$-modüllerinin bir homomorfizmasıdır. Kronecker sadağının bir temsili, hiçbir koşula bağlı olmayan bir $A, B : V_1 \to V_2$ matris çiftidir.

Direkt toplamlar köşe köşe oluşturulur: $(V \oplus W)_i = V_i \oplus W_i$ ve oklar üzerinde blok köşegen matrisler alınır. Bir temsil sıfır değilse ve sıfırdan farklı iki temsilin direkt toplamı değilse ayrışmazdır.

## Tek oklu sadak

$A_2$ sadağının temsilleri $A : V_1 \to V_2$ matrisleridir. Burada hepsini listeleyebiliriz (@fig:lmod-quiver).

::: proposition prop:lmod-two-vertex (Tek okun temsilleri) {lean="none: this library has not stated the direct sum yet"}
$A_2$ sadağının sonlu boyutlu her $A : V_1 \to V_2$ temsili, üç ayrışmaz temsilin kopyalarının direkt toplamıdır:
$$
S_1 = (k \to 0), \qquad S_2 = (0 \to k), \qquad P_1 = (k \xrightarrow{1} k).
$$
$A$'nın rankı $r$ ise $P_1$'in $r$ kopyası, $S_1$'in $\dim V_1 - r$ kopyası ve $S_2$'nin $\dim V_2 - r$ kopyası vardır.
:::

::: proof
Temsillerin bir $(f_1, f_2)$ izomorfizması $A$'yı $f_2 A f_1^{-1}$ ile değiştirir, yani her uzayda taban değişimi yapar. A1'deki rank normal biçimine göre, $A = \begin{pmatrix} I_r & 0 \\ 0 & 0 \end{pmatrix}$ olacak tabanlar vardır. $V_1$'in ilk $r$ taban vektörü, her biri kendi görüntüsüyle birlikte, $P_1$'in $r$ kopyasını verir. $V_1$'in diğer taban vektörleri $0$'a gider ve $S_1$'in kopyalarını verir. $V_2$'nin diğer taban vektörlerine hiçbir şey gelmez ve $S_2$'nin kopyalarını verir. $S_1$ ve $S_2$ temsillerinin toplam boyutu $1$'dir, bu yüzden ayrışmazdır. $P_1$'in sıfırdan farklı iki toplam terimine ayrılması $(k \to 0) \oplus (0 \to k)$ olmak zorunda olurdu ve dönüşüm $0$ olurdu, oysa $P_1$'in dönüşümü $0$ değildir.
:::

::: figure fig:lmod-quiver {fig=a6-lmod-quiver width=0.9}
$A_2$ sadağı ve onun üç ayrışmaz temsili $S_1 = (k \to 0)$, $P_1 = (k \to k)$ ve $S_2 = (0 \to k)$. Aşağıda, rankı $2$ olan $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} : k^3 \to k^2$ matrisi, $P_1 \oplus P_1 \oplus S_1$ olarak ayrılmıştır.
:::

Kopya sayıları yalnızca $r$'ye ve boyutlara bağlıdır, bu yüzden ayrışım sıra farkıyla tektir. Bölüm 9, sonlu uzunluklu her modül için böyle bir teklik ispatlar.

Döngü sadağının sonsuz çoklukta ayrışmaz temsili vardır: cebirsel olarak kapalı bir cisim üzerinde bunlar, Bölüm 4'e göre $J_n(\lambda)$ Jordan bloklarıdır. Kronecker sadağında liste daha da uzundur ve Kronecker bunu 1890'da matris çiftleri için buldu. @exr:lmod-kronecker, $(1, 1)$ boyut vektörünü ele alır. Gabriel 1972'de, bağlantılı bir sadağın ancak ve ancak altındaki çizge A, D ya da E türünde bir Dynkin diyagramı ise yalnızca sonlu çoklukta ayrışmaz temsili olduğunu gösterdi [@gabriel1972].

## Yol cebiri

$Q$ içinde bir yol, $t(a_j) = s(a_{j+1})$ koşulunu sağlayan $a_1, \dots, a_m$ ok dizisidir ve dönüşümlerin bileşkesi gibi $a_m \cdots a_2 a_1$ yazılır. Her $i$ köşesi için ayrıca uzunluğu $0$ olan bir $e_i$ yolu vardır.

::: definition def:lmod-path-algebra (Yol cebiri) {lean="none: Mathlib has paths in a quiver but no path algebra, the ring with the paths as a basis and concatenation as the product"}
**Yol cebiri** (path algebra) $kQ$, tabanı $Q$'nun yolları olan vektör uzayıdır. $q$ ve $p$ yollarının çarpımı, $p$ yolu $q$'nun başladığı yerde bitiyorsa $qp$ yoludur (önce $p$, sonra $q$), aksi hâlde $0$'dır. Uzunluğu $0$ olan yolların toplamı $e_1 + \dots + e_n$ birim elemandır.
:::

::: example ex:lmod-path-algebras (Üç yol cebiri)
1. $A_2$ için yollar $e_1$, $e_2$ ve $a$'dır. Çarpımlar $e_i^2 = e_i$, $e_1e_2 = e_2e_1 = 0$, $ae_1 = e_2a = a$ olur ve diğer bütün çarpımlar $0$'dır. $e_1 \mapsto E_{11}$, $e_2 \mapsto E_{22}$ ve $a \mapsto E_{21}$ dönüşümü, $kA_2$ ile, $T_2(k)$ halkasının bir kopyası olan $2 \times 2$ alt üçgen matrisler halkası arasında bir izomorfizma verir.
2. Döngü sadağı için yollar $e, x, x^2, \dots$ olur ve $kQ = k[x]$'tir.
3. Tek bir köşesi ve $x$, $y$ adlı iki döngüsü olan sadak için yollar $x$ ve $y$ harfleriyle yazılan kelimelerdir ve $kQ$, $k\langle x, y\rangle$ serbest cebiridir. Modülleri, birbiriyle değişmeli olmak zorunda olmayan iki matrisi olan vektör uzaylarıdır. @sec:lmod-concrete içindeki $k[x, y]$-modülleri, bu cebirin $xy - yx$ ile üretilen iki yanlı ideale göre bölüm halkası üzerindeki modüllerdir.
:::

::: proposition prop:lmod-quiver-modules (Temsiller modüllerdir) {lean="none: the proof rests on the path algebra, which is not in Lean yet"}
$Q$'nun temsilleri ile sol $kQ$-modülleri aynı veridir. Bir $V$ temsiline, $e_i$'nin $V_i$ üzerine izdüşüm olarak, bir $a$ okunun ise $V_{s(a)}$ üzerinde $V_a$ olarak ve diğer $V_j$ uzayları üzerinde $0$ olarak etki ettiği $M = \bigoplus_i V_i$ modülü karşılık gelir. Bir $M$ modülüne $V_i = e_iM$ uzayları karşılık gelir ve $V_a$, $a$'nın $e_{s(a)}M$ üzerindeki etkisi olarak alınır. Temsillerin morfizmaları, $kQ$-modüllerinin homomorfizmalarıdır.
:::

::: proof
$e_i$ elemanları, $i \neq j$ için $e_ie_j = 0$ koşulunu sağlayan ve toplamı $1$ olan idempotentlerdir. Bu yüzden her $M$ modülü için, @thm:lmod-summands-idempotents içindeki akıl yürütme $n$ kez uygulanarak $M = \bigoplus e_iM$ olur. $a = e_{t(a)}ae_{s(a)}$ olduğundan $a$ oku $e_{s(a)}M$ uzayını $e_{t(a)}M$ içine gönderir ve diğer $e_jM$ uzaylarını sıfırlar. Böylece bir modül bir temsil verir ve her yolun etkisi okların etkileriyle belirlendiğinden iki kurulum birbirinin tersidir. Bir $f : M \to N$ doğrusal dönüşümü bütün $e_i$ ile ancak ve ancak $f_i : e_iM \to e_iN$ dönüşümlerinin bir listesi ise değişmelidir ve bir $a$ oku ile ancak ve ancak $f_{t(a)}V_a = W_af_{s(a)}$ ise değişmelidir.
:::

Demek ki üçgen $T_2(k)$ halkası üzerindeki modüllerin incelenmesi, iki uzay arasındaki tek bir matrisin incelenmesidir. @prop:lmod-two-vertex, onun sonlu boyutlu bütün modüllerini listeler. Sadak temsilleri, modülleri çizilebilen birçok halka verir ve kitap boyunca örnek olarak kullanılacaktır: Bölüm 3'te projektif modüller, Bölüm 9'da uzunluk ve Bölüm 12'de radikal.

::: check chk:lmod-quivers
1. $A_2$ sadağının $\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix} : k^2 \to k^2$ temsilini ayrışmazlara ayırın.
2. $1 \to 2 \to 3$ sadağı için $kQ$'nun boyutu nedir?
3. $kA_2 e_1$ sol ideali hangi $kA_2$-modülüdür?
:::
