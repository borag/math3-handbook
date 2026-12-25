---
title: "Teğet uzaylar"
source: content/G13-schemes/12-functor-of-points/05-fop-tangent.md
source_hash: "8167b8a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dual sayılar üzerindeki noktalar

$k$ bir cisim ve $F$, $k$-cebirlerinden kümelere giden bir kovaryant funktör, örneğin bir $X$ $k$-şeması olsun. $k[\varepsilon]$ değerli bir nokta, @ex:lrs-tangent içindeki gibi, bir yönü olan bir noktadır. Bunun her funktör için bir anlamı vardır.

::: definition def:fop-tangent (Bir funktörün teğet uzayı)
$x \in F(k)$ olsun. $F$'nin $x$'teki teğet uzayı, yani **funktörün teğet uzayı** (tangent space of a functor), şu kümedir:
$$ T_xF = \{ v \in F(k[\varepsilon]) : v \mapsto x \text{, şu dönüşüm altında: } \varepsilon \mapsto 0 \} . $$ {#eq:fop-tangent}
:::

::: lean def:fop-tangent
:::

Vektör uzayı yapısı nereden gelir? $c \in k$ için $\varepsilon \mapsto c\varepsilon$ homomorfizması bir $T_xF \to T_xF$ dönüşümü, yani $c$ ile çarpmayı verir. Toplamlar için, $\varepsilon_1^2 = \varepsilon_1\varepsilon_2 = \varepsilon_2^2 = 0$ olan $D = k[\varepsilon_1, \varepsilon_2]$ halkasına ihtiyacımız vardır. Her $v, w \in T_xF$ vektör ikilisinin, $\varepsilon_2 \mapsto 0$ için $v$ ve $\varepsilon_1 \mapsto 0$ için $w$ olmak üzere, $F(D)$'nin yalnız bir elemanından geldiğini varsayalım. O zaman $v + w$, bu elemanın $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$ altındaki görüntüsüdür. Şemalar için bu koşul geçerlidir.

::: proposition prop:fop-tangent (Bir şemanın teğet uzayı) {lean="none: the proof is long and is left to a later pass"}
$X$ bir $k$-şeması, $x \in X(k)$ ve $\mathfrak{m}$, $\mathcal{O}_{X,x}$'in maksimal ideali olsun. O zaman $T_xX$, yukarıdaki işlemlerle bir vektör uzayıdır ve doğal olarak $\operatorname{Hom}_k(\mathfrak{m}/\mathfrak{m}^2, k)$'ye izomorftur.
:::

::: proof
$U = \operatorname{Spec} B$, $x$'in görüntüsünü içeren bir afin açık küme olsun. $k[\varepsilon]$'un ve $D$'nin spektrumlarının yalnız bir noktası vardır, dolayısıyla söz konusu bütün noktalar $U$'da değer alır. $x$ noktası, $k$-cebirlerinin bir $\chi : B \to k$ homomorfizmasıdır. $\chi$ üzerindeki bir $v : B \to k[\varepsilon]$ dönüşümü $v(b) = \chi(b) + \lambda(b)\varepsilon$ biçimindedir. Bu, ancak ve ancak $\lambda$, $k$-doğrusal ise ve şu eşitliği sağlıyorsa $k$-cebirlerinin bir homomorfizmasıdır:
$$ \lambda(bc) = \chi(b)\lambda(c) + \chi(c)\lambda(b) . $$ {#eq:fop-derivation}
$\mathfrak{n} = \ker\chi$ olsun. Böyle bir $\lambda$, $k$ üzerinde ve $\mathfrak{n}^2$ üzerinde $0$'dır ve $B = k \oplus \mathfrak{n}$'dir. Demek ki $\mathfrak{n}/\mathfrak{n}^2$ üzerindeki bir doğrusal formla verilir. Tersine, $\mathfrak{n}/\mathfrak{n}^2$ üzerindeki her doğrusal form $\lambda(b) = \lambda(b - \chi(b))$ dönüşümünü verir ve bu, @eq:fop-derivation eşitliğini sağlar, çünkü $(b - \chi(b))(c - \chi(c)) \in \mathfrak{n}^2$'dir. $\mathfrak{n}$ ideali maksimaldir, dolayısıyla $\mathfrak{n}/\mathfrak{n}^2 = \mathfrak{m}/\mathfrak{m}^2$'dir.

$\varepsilon \mapsto c\varepsilon$ dönüşümü $\lambda$'nın yerine $c\lambda$'yı koyar. $\chi$ üzerindeki bir $B \to D$ homomorfizması $\chi + \lambda_1\varepsilon_1 + \lambda_2\varepsilon_2$ biçimindedir ve koşul, $\lambda_1$ için ve $\lambda_2$ için @eq:fop-derivation eşitliğidir. Demek ki bu, bir teğet vektör ikilisiyle aynı şeydir ve $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$, $\lambda_1 + \lambda_2$'yi verir.
:::

Bu, G7'nin [[zariski-tangent-space|teğet uzayıdır]] (@thm:tspc-cotangent). Denklemler için bu bir hesaptır. $X \subseteq \mathbb{A}^n$, $f_1, \dots, f_m$ ile veriliyorsa, @eq:smo-tangent içindeki gibi, $a + \varepsilon v$, ancak ve ancak bütün $i$'ler için $\sum_j (\partial f_i/\partial x_j)(a)\,v_j = 0$ ise $X$'in bir noktasıdır.

::: example ex:fop-tangent-groups (Matris grupları ve çember)
1. Her $M$ kare matrisi için $1 + \varepsilon M$ matrisi tersinirdir ve tersi $1 - \varepsilon M$'dir. Demek ki $\operatorname{GL}_n$'nin $1$'deki teğet uzayı, bütün $n \times n$ matrislerin uzayıdır. Grupta $(1 + \varepsilon M)(1 + \varepsilon N) = 1 + \varepsilon(M + N)$'dir.
2. $\varepsilon$ içeren iki elemanın bütün çarpımları $0$'dır, dolayısıyla $\det(1 + \varepsilon M) = 1 + \varepsilon\operatorname{tr} M$'dir. $\operatorname{SL}_n$'nin $1$'deki teğet uzayı, izi $0$ olan matrislerin uzayıdır.
3. $(1 + \varepsilon a, \varepsilon b)$ noktası, ancak ve ancak $2a = 0$ ise çember üzerindedir. $\operatorname{char} k \ne 2$ için $(1, 0)$'daki teğet uzay $a = 0$ doğrusudur. $\operatorname{char} k = 2$ için bütün düzlemdir, çünkü o zaman çember $(x + y + 1)^2 = 0$ çift katlı doğrusudur.
:::

::: pitfall pit:fop-residue (Kalan sınıfı cismi daha büyük olan noktalar)
$x \in X$, $\kappa(x) \ne k$ olan bir nokta olsun. O zaman $\mathfrak{m}_x/\mathfrak{m}_x^2$'nin duali, $x$'teki yönlerin kümesi olmayabilir. $\mathbb{A}^1_k$'nin, $\mathfrak{m}_x = 0$ ve $K = \kappa(x) = k(t)$ olan jenerik noktası bir örnektir. $c \in K$ olmak üzere $k[t] \to K[\varepsilon]$, $t \mapsto t + c\varepsilon$ homomorfizmaları, boyutu $1$ olan bir uzay oluşturur. Genel olarak böyle homomorfizmalar $\mathcal{O}_{X,x} \to \kappa(x)$ $k$-türetmeleridir. Bunlar, $X_{\kappa(x)}$ $\kappa(x)$-şemasının, $x$'in tanımladığı noktadaki teğet uzayıdır.
:::

## Bir alt uzayın küçük hareketleri

Grassmann şemasının bir teğet vektörü nedir? Biraz hareket eden bir $W$ alt uzayıdır. Her $w \in W$ vektörü $w + \varepsilon v$'ye hareket eder ve $W$'nin içindeki bir hareket $W$'yi değiştirmez. Demek ki yalnızca $v$'nin $W$ modülündeki sınıfı önemlidir (@fig:fop-tangent).

::: figure fig:fop-tangent {fig=g13-fop-tangent width=0.9}
Uzayda bir $W$ düzlemi ve ona yakın bir düzlem. Hareket her $w \in W$'yi $w + \varepsilon v$'ye gönderir ve $w \mapsto v$, $v$ yerine $W$ modülündeki sınıfı alınınca, bir $\varphi : W \to V/W$ doğrusal dönüşümüdür.
:::

::: proposition prop:fop-tangent-grassmannian (Grassmann şemasının teğet vektörleri) {lean="none: the proof is long and is left to a later pass"}
$V = k^n$ ve $W \in \operatorname{Gr}(r, n)(k)$ olsun. Vektör uzaylarının şu doğal izomorfizması vardır:
$$ T_W\operatorname{Gr}(r, n) \cong \operatorname{Hom}_k(W, V/W) . $$ {#eq:fop-tangent-grassmannian}
$\varphi : W \to V/W$ dönüşümü, $V \otimes_k k[\varepsilon]$'un $\widetilde{W}_\varphi = \{ w + \varepsilon v : w \in W,\ v + W = \varphi(w) \}$ alt modülüne aittir.
:::

::: proof
$V[\varepsilon] = V \oplus \varepsilon V$ yazın. $\widetilde{W}$, $V[\varepsilon]$'un, rankı $r$ ve $V$'deki görüntüsü $W$ olan bir direkt toplam terimi olsun. $\varepsilon y \in \widetilde{W}$ ise, $y_1 \in \widetilde{W}$ ve $y_2$ bir tümleyende olmak üzere $y = y_1 + y_2$ yazın. O zaman $\varepsilon y_2 = 0$'dır, dolayısıyla $\varepsilon y = \varepsilon y_1 \in \varepsilon\widetilde{W} = \varepsilon W$'dir. Demek ki $\widetilde{W} \cap \varepsilon V = \varepsilon W$'dir. $w \in W$ için bir $w + \varepsilon v \in \widetilde{W}$ seçin. İki seçimin farkı $\varepsilon W$'nin bir elemanıdır, dolayısıyla $\varphi(w) = v + W$ iyi tanımlıdır ve doğrusaldır. Kuruluş gereğince $\widetilde{W} = \widetilde{W}_\varphi$'dir.

Tersine, $\varphi$ doğrusal olsun. $\widetilde{W}_\varphi$ kümesi toplama altında kapalıdır ve $w + W = 0 = \varphi(0)$ olduğundan $\varepsilon(w + \varepsilon v) = \varepsilon w$ onun içindedir. $V$'nin, $W$'nin bir tabanıyla başlayan bir $w_1, \dots, w_n$ tabanını ve $i \le r$ için $v_i + W = \varphi(w_i)$ olan $v_i$'leri seçin. O zaman $w_1 + \varepsilon v_1, \dots, w_r + \varepsilon v_r, w_{r + 1}, \dots, w_n$, $V[\varepsilon]$'un bir tabanıdır, çünkü $\varepsilon$ modülünde determinantı $0$ değildir. İlk $r$ vektör $\widetilde{W}_\varphi$'nin bir tabanıdır. Demek ki $\widetilde{W}_\varphi$, rankı $r$ olan bir direkt toplam terimidir.

$\varepsilon \mapsto c\varepsilon$ dönüşümü $\widetilde{W}_\varphi$'yi $\widetilde{W}_{c\varphi}$'ye gönderir. $\varphi$ ve $\psi$ için $u_i + W = \psi(w_i)$ olan $u_i$'leri alın. $w_i + \varepsilon_1v_i + \varepsilon_2u_i$ vektörlerinin $D$ üzerindeki germesi $\widetilde{W}_\varphi$'yi ve $\widetilde{W}_\psi$'yi, $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$ için ise $\widetilde{W}_{\varphi + \psi}$'yi verir. Demek ki birebir eşleme doğrusaldır.
:::

Boyut $r(n - r)$'dir, yani @thm:fop-grassmannian teoremindeki göreli boyuttur. $U_I$ haritasında $W$ noktası bir $X$ matrisinin grafiğidir ve bir teğet vektör, herhangi bir $X'$ matrisi ile $X + \varepsilon X'$'dür. $r = 1$ için projektif uzayın bir $\ell$ doğrusundaki teğet uzayını, yani $\operatorname{Hom}_k(\ell, V/\ell)$'yi elde ederiz.

::: check chk:fop-tangent
1. $y^2 = x^3$ eğrisinin $(0, 0)$'daki ve $(1, 1)$'deki teğet uzaylarını herhangi bir cisim üzerinde bulun.
2. $W \subseteq k^3$'ü $e_1$ gersin. $\varphi(e_1) = 2e_2 - e_3 + W$'ye $k[\varepsilon]$ üzerinde hangi doğru aittir?
3. $F(A) = \{ a \in A : a^2 = 0 \}$ olsun. $T_0F$'yi bulun ve onu $F(k)$'nin nokta sayısıyla karşılaştırın.
:::
