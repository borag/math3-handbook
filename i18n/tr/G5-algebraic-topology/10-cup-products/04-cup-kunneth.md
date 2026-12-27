---
title: "Künneth formülü"
source: content/G5-algebraic-topology/10-cup-products/04-cup-kunneth.md
source_hash: "dc9a93c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir $X \times Y$ çarpımının halkasını $X$ ve $Y$'nin halkalarından bulur. Araç çapraz çarpımdır, yani iki çarpandan geri çekilen sınıfların bir kup çarpımıdır. $Y$'nin kohomolojisi serbest olduğunda çapraz çarpım bir halka izomorfizması verir. Başlıca uygulama $T^n$ simidinin halkasıdır.

## Çapraz çarpım

$p_1 \colon X \times Y \to X$ ve $p_2 \colon X \times Y \to Y$ izdüşümler olsun.

::: definition def:cup-cross (Çapraz çarpım) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$a \in H^p(X; R)$ ve $b \in H^q(Y; R)$ için **kohomolojide çapraz çarpım** (cross product in cohomology) şudur:
$$ a \times b = p_1^* a \smile p_2^* b \in H^{p+q}(X \times Y; R) . $$
:::

Çapraz çarpım $R$ üzerinde çift doğrusaldır, dolayısıyla $R$-modüllerin bir homomorfizmasını verir:
$$ \mu \colon H^*(X; R) \otimes_R H^*(Y; R) \to H^*(X \times Y; R) , \qquad a \otimes b \mapsto a \times b . $$ {#eq:cup-cross}
Dereceli değişmeli iki $A$ ve $B$ halkasının tensör çarpımı, $(A \otimes B)^n = \bigoplus_{p+q=n} A^p \otimes B^q$ ve şu çarpımla dereceli bir halkadır:
$$ (a \otimes b)(c \otimes d) = (-1)^{|b| |c|} \, a c \otimes b d . $$
İşaret, @thm:cup-commutative teoreminin $b$'yi $c$'nin öbür yanına geçirmeye bağladığı işarettir.

::: proposition prop:cup-cross-ring (Çapraz çarpım bir halka dönüşümüdür) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
@eq:cup-cross ile verilen $\mu$ dönüşümü dereceli halkaların bir homomorfizmasıdır. $X$'in $a$, $c$ sınıfları ve $Y$'nin $b$, $d$ sınıfları için $(a \times b) \smile (c \times d) = (-1)^{|b| |c|} (a \smile c) \times (b \smile d)$'dir.
:::

::: proof
Birleşmelilik ve @thm:cup-commutative gereğince
$$ p_1^* a \, p_2^* b \, p_1^* c \, p_2^* d = (-1)^{|b| |c|} \, p_1^* a \, p_1^* c \, p_2^* b \, p_2^* d , $$
ve doğallık sağ tarafı $(-1)^{|b| |c|} p_1^*(a c) \, p_2^*(b d)$'ye dönüştürür. Birim eleman $1 \times 1 = 1$'e gider.
:::

## Formül

::: theorem thm:cup-kunneth (Künneth formülü) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$X$ ve $Y$ sonlu CW kompleksleri olsun ve $R$, her $H^k(Y; R)$ sonlu ranklı serbest bir $R$-modül olacak biçimde değişmeli bir halka olsun. O zaman @eq:cup-cross çapraz çarpımı dereceli halkaların bir izomorfizmasıdır:
$$ H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R) . $$ {#eq:cup-kunneth}
:::

**Künneth formülü** (Künneth formula) adı bu teoremi ve onun $\mathbb{Z}$ üzerindeki, burulma terimli biçimlerini kapsar. $Y$ hakkındaki varsayım, $R$ bir cisim iken, $\mathbb{Z}$ üzerinde ise @prop:coh-free-case gereğince $Y$'nin homolojisi serbest iken sağlanır. İspat, $Y$'nin kozincirlerini kohomolojiye ve kohomolojisi olmayan parçalara ayırır. Bunun için $R$-modüllerin kozincir kompleksleri hakkında bir lemma gerekir; bunların tensör çarpımı $(A \otimes_R B)^n = \bigoplus_{p+q=n} A^p \otimes_R B^q$'dur ve bunun için şu geçerlidir:
$$ \delta (a \otimes b) = \delta a \otimes b + (-1)^{|a|} \, a \otimes \delta b . $$ {#eq:cup-tensor-delta}

::: lemma lem:cup-split (Kohomolojiyi ayırma) {lean="none: this library has not stated it yet"}
$A$ ve $B$, sonlu üreteçli serbest $R$-modüllerin kozincir kompleksleri olsun ve $k < 0$ ve $k > N$ için $B^k = 0$ olsun. Her $H^k(B)$ serbest ise $[a] \otimes [b] \mapsto [a \otimes b]$ bir $H(A) \otimes_R H(B) \to H(A \otimes_R B)$ izomorfizmasıdır.
:::

::: proof
$Z^k \subseteq B^k$ koçevrimler ve $I^k = \delta B^{k-1}$ kosınırlar olsun. Bir modüle, sonlu üreteçli serbest bir modülün direkt toplam terimi ise iyi deyin. İyi bir modül üzerine örten bir dönüşümün bir kesiti vardır, dolayısıyla dizi parçalanır. $I^k$'nin iyi olduğunu $k$ üzerinde azalan tümevarımla gösteriyoruz. İlk olarak $I^{N+1} = 0$'dır. $I^{k+1}$ iyi ise $0 \to Z^k \to B^k \xrightarrow{\delta} I^{k+1} \to 0$ parçalanır, dolayısıyla $Z^k$ iyidir. $H^k(B)$ serbest olduğundan $0 \to I^k \to Z^k \to H^k(B) \to 0$ parçalanır, dolayısıyla $I^k$ iyidir.

Parçalanışlar $B^k = H'^k \oplus I^k \oplus J^k$ verir; burada $H'^k \cong H^k(B)$, $Z^k$'nin içindedir ve $\delta$, $J^k$'yi, çekirdeği sıfır olacak biçimde, $I^{k+1}$ üzerine gönderir. Demek ki $B$, $\delta = 0$ olan $H'$ kompleksi ile $E_k = (J^k \xrightarrow{\delta} I^{k+1})$ komplekslerinin direkt toplamıdır. O zaman $A \otimes B$, $A \otimes H'$ ile $A \otimes E_k$'lerin direkt toplamıdır.

Her $A \otimes E_k$'nin kohomolojisi yoktur. $x \in J^k$ olmak üzere $\delta x \in I^{k+1}$ için $x'$ yazın ve $h(a \otimes x') = (-1)^{|a|} a \otimes x$ ve $h(a \otimes x) = 0$ olsun. @eq:cup-tensor-delta ile yapılan bir kontrol $\delta h + h \delta = 1$ verir, dolayısıyla her $z$ koçevrimi $\delta (h z)$'dir. $H'^k$ modülü serbesttir ve üzerinde $\delta = 0$'dır, dolayısıyla $A \otimes H'$, $A$'nın dereceleri kaydırılmış kopyalarının bir direkt toplamıdır. Demek ki $H(A \otimes H') = H(A) \otimes H'$'dür. $H' \to B$ içerme dönüşümü $H' \cong H(B)$ indükler ve lemma çıkar.
:::

::: proof (@thm:cup-kunneth ispatı)
İspatın üç adımı vardır.

1. *Hücreler.* $X \times Y$ çarpımı, $X$'in $e$ hücreleri ve $Y$'nin $f$ hücreleri için, hücreleri $e \times f$ olan bir CW kompleksidir [@hatcher2002, Teorem A.6]. Uygun yönlendirmelerle hücresel sınırı $d(e \times f) = d e \times f + (-1)^{|e|} e \times d f$'dir [@hatcher2002, Kısım 3.B]. Demek ki $e \times f \mapsto e \otimes f$, zincir komplekslerinin bir $C^{\mathrm{CW}}_\bullet(X \times Y) \cong C^{\mathrm{CW}}_\bullet(X) \otimes C^{\mathrm{CW}}_\bullet(Y)$ izomorfizmasıdır.
2. *Dualler.* Gruplar sonlu ranklı ve serbesttir, dolayısıyla bir tensör çarpımının duali duallerin tensör çarpımıdır. $(e \times f)^*$ dual taban elemanı $e^* \otimes f^*$'a gider ve kosınırlar @eq:cup-tensor-delta ile uyuşur. Bu, $A = C^\bullet_{\mathrm{CW}}(X; R)$ ve $B = C^\bullet_{\mathrm{CW}}(Y; R)$ olmak üzere $C^\bullet_{\mathrm{CW}}(X \times Y; R) \cong A \otimes_R B$ verir.
3. *Kohomoloji.* @prop:coh-cellular önermesinin 2. maddesi gereğince $H(A) \cong H^*(X; R)$'dir ve serbest olan $H(B) \cong H^*(Y; R)$'dir. @lem:cup-split gereğince $[a] \otimes [b] \mapsto [a \otimes b]$ bir $H(A) \otimes_R H(B) \to H^*(X \times Y; R)$ izomorfizmasıdır.

@prop:coh-cellular önermesinin 2. maddesindeki izomorfizma doğal değildir, dolayısıyla adımlar grupların bir izomorfizmasını verir ama bunun $\mu$ olduğunu göstermez. $\mu$'nün kendisinin birebir ve örten olduğunu [@hatcher2002, Teorem 3.15] söyler. Oradaki ispat, $\mu$ aralarında doğal bir dönüşüm olmak üzere, iki tarafı da $X$'e göre kohomoloji teorileri olarak ele alır ve hücreler üzerinde tümevarımla ilerler. @prop:cup-cross-ring gereğince $\mu$ çarpımları korur.
:::

$\mathbb{Z}$ üzerinde, $Y$ hakkında hiçbir varsayım olmadan, sonlu $X$ ve $Y$ CW kompleksleri için, $X$ ve $Y$'de doğal olan bir
$$ 0 \to \bigoplus_{i+j=n} H^i(X) \otimes H^j(Y) \xrightarrow{\mu} H^n(X \times Y) \to \bigoplus_{i+j=n+1} \operatorname{Tor}(H^i(X), H^j(Y)) \to 0 $$ {#eq:cup-kunneth-tor}
tam dizisi vardır [@hatcher2002, Kısım 3.B]. Dizi parçalanır, ama parçalanış doğal değildir. @def:coh-tor tanımındaki $\operatorname{Tor}$'u içeren terim, evrensel katsayı teoreminde oynadığı rolü oynar. $X = Y = \mathbb{R}P^2$ için dizi $H^3(X \times Y) \cong \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$, yani çapraz çarpım olmayan bir sınıf verir.

## Boyutu n olan simit

$p_i \colon T^n \to S^1$ izdüşümleriyle $T^n = S^1 \times \cdots \times S^1$ olsun. $u \in H^1(S^1)$, çemberin ilmeğinin duali olan üreteç olsun ve $\alpha_i = p_i^* u$ olsun. $\{ 1, \ldots, n \}$'nin bir $S = \{ i_1 < \cdots < i_k \}$ alt kümesi için, $\alpha_\emptyset = 1$ olmak üzere, $\alpha_S = \alpha_{i_1} \cdots \alpha_{i_k}$ yazın.

::: proposition prop:cup-tn (Simidin halkası) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$|S| = k$ olan $\alpha_S$ sınıfları $H^k(T^n)$'nin bir tabanını oluşturur ve
$$ \alpha_i \alpha_j = - \alpha_j \alpha_i , \qquad \alpha_i^2 = 0 . $$
Demek ki $H^*(T^n)$, $\Lambda_{\mathbb{Z}}[\alpha_1, \ldots, \alpha_n]$ dış cebiridir ve $H^k(T^n) \cong \mathbb{Z}^{\binom{n}{k}}$'dir.
:::

::: proof
Bağıntılar her dereceli değişmeli halkada $1$ dereceli elemanlar için geçerlidir; yalnızca $\alpha_i^2 = 0$ ayrıdır ve bu, $H^2(S^1) = 0$ olduğundan $p_i^*(u^2) = 0$'dır. Taban için $n$ üzerinde tümevarım kullanıyoruz; $n = 1$ durumu çemberdir. $T^n = T^{n-1} \times S^1$ yazın ve $q \colon T^n \to T^{n-1}$ izdüşüm olsun. $H^*(S^1)$ halkası, $1$, $u$ tabanıyla serbesttir. @thm:cup-kunneth gereğince $T^n$'nin her sınıfı, $x, y \in H^*(T^{n-1})$ olmak üzere tek bir biçimde $x \times 1 + y \times u$'dur. Şimdi $x \times 1 = q^* x$ ve $1 \times u = \alpha_n$'dir. $p_i \circ q$ $i$-inci izdüşüm olduğundan, $q^* \alpha_S$ sınıfları $S \subseteq \{ 1, \ldots, n - 1 \}$ için $\alpha_S$'lerdir. Demek ki taban, $\alpha_S$'ler ve $\alpha_S \alpha_n = \alpha_{S \cup \{ n \}}$'lerdir; bunlar da bütün $\alpha_S$'lerdir.
:::

$n = 2$ için bu, $\alpha_1 \alpha_2$ $H^2(T^2)$'nin üreteci olmak üzere, yine @prop:cup-torus önermesidir. Halka, @def:wedge-exterior-algebra tanımındaki dış cebirin, bir cisim yerine $\mathbb{Z}$ üzerinde kurulmuş hâlidir: $\Lambda V$'nin $e_S$ tabanı ve @prop:wedge-product-rules önermesinin 4. maddesindeki işaretler $\alpha_S$'lerle uyuşur. Katsayıları bir $R$ halkasında olan aynı ispat $H^*(T^n; R) = \Lambda_R[\alpha_1, \ldots, \alpha_n]$ verir.

::: check chk:cup-kunneth
1. @thm:cup-kunneth ile $H^*(S^2 \times S^4)$'ü çarpımlarıyla birlikte bulun ve onu $H^*(S^6)$ ile karşılaştırın.
2. $H^*(T^3)$'te $(\alpha_1 + \alpha_2)(\alpha_2 + \alpha_3)(\alpha_1 + \alpha_3)$'ü hesaplayın.
3. $H^*(\mathbb{R}P^2 \times \mathbb{R}P^2; \mathbb{Z}/2)$'yi her derecede bir vektör uzayı olarak bulun.
:::
