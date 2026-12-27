---
title: "Hesaplamalar"
source: content/G5-algebraic-topology/10-cup-products/03-cup-computations.md
source_hash: "fe20bb86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, @thm:cup-properties teoreminin 3. maddesiyle, Kısım 6.3'ün Delta kompleksleri üzerinde kup çarpımları hesaplar.

## Simit

$T$ simidinin @prop:shom-torus önermesindeki Delta kompleksini alın: bir $v$ köşesi, $a$, $b$, $c$ ayrıtları ve @fig:cup-torus-delta içindeki $\sigma$, $\tau$ üçgenleri vardır ve
$$ \begin{gathered} \sigma = [(0,0), (1,0), (1,1)] , \quad (d_0 \sigma, d_1 \sigma, d_2 \sigma) = (b, c, a) , \\ \tau = [(0,0), (0,1), (1,1)] , \quad (d_0 \tau, d_1 \tau, d_2 \tau) = (a, c, b) . \end{gathered} $$
Demek ki $\partial \sigma = \partial \tau = a + b - c$'dir. Bir $2$-simpleks için ön ayrıt $d_2$, arka ayrıt $d_0$'dır. $\sigma$'nın ön ve arka ayrıtları $a$ ve $b$, $\tau$'nunkiler $b$ ve $a$'dır.

::: figure fig:cup-torus-delta {fig=g5-cup-torus-delta width=0.8}
Simidin Delta kompleksi; karşılıklı kenarları yapıştırılmış, $c$ köşegeni çizilmiş bir kare. $\alpha = a^* + c^*$ koçevrimi, $a$ ve $c$'yi birer kez kesen ve $b$'yi kesmeyen düşey $A'$ eğrisi olarak çizilmiştir. $\beta = b^* + c^*$ koçevrimi yatay $B'$ eğrisidir. Her üçgende düz çizgili bir ok, bir kup çarpımının birinci çarpanının okuduğu ön ayrıtı, kesikli çizgili bir ok ise ikinci çarpanının okuduğu arka ayrıtı gösterir.
:::

::: proposition prop:cup-torus (Simidin halkası) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$\alpha, \beta \in H^1(T)$, $a$ ve $b$ ilmeklerinin dual tabanı olsun ve $\gamma \in H^2(T)$, $[T] = [\sigma - \tau]$ sınıfı $H_2(T)$'yi üretmek üzere, $\gamma [T] = 1$ olan üreteç olsun. O zaman
$$ \alpha \smile \alpha = \beta \smile \beta = 0 , \qquad \alpha \smile \beta = \gamma = - \beta \smile \alpha . $$ {#eq:cup-torus}
:::

::: proof
$a^* + c^*$ kozincirinin $a + b - c$ üzerindeki değeri $1 - 1 = 0$'dır, dolayısıyla bir koçevrimdir. $a$ üzerinde $1$ ve $b$ üzerinde $0$'dır, dolayısıyla @prop:coh-free-case gereğince $\alpha$'yı temsil eder. Aynı biçimde $\beta = [b^* + c^*]$'dır. @eq:cup-cup gereğince $(\varphi \smile \psi)(\sigma) = \varphi(a) \psi(b)$ ve $(\varphi \smile \psi)(\tau) = \varphi(b) \psi(a)$'dır. $\varphi$, $\psi$, $\{ a^* + c^*, b^* + c^* \}$ kümesinde olmak üzere bu,
$$ (a^* + c^*) \smile (b^* + c^*) = \sigma^* , \qquad (b^* + c^*) \smile (a^* + c^*) = \tau^* , $$
ve iki kare için $0$ verir. $\sigma^*(\sigma - \tau) = 1$ olduğundan $[\sigma^*] = \gamma$'dır. $\delta c^* = - \sigma^* - \tau^*$ olduğundan $\tau^*$'ın sınıfı $- \gamma$'dır.
:::

$(\alpha \smile \beta)[T] = 1$ değerinin bir resmi vardır. $A'$ ve $B'$ eğrileri tek bir noktada, $\sigma$ üçgeninde kesişir; orada $\alpha$, $a$ ön ayrıtını, $\beta$ ise $b$ arka ayrıtını okur (@fig:cup-intersection). Bölüm 11 bunu kesinleştirir: kup çarpımı eğrilerin kesişiminin dualidir.

::: figure fig:cup-intersection {fig=g5-cup-intersection width=0.85}
Bir kesişim olarak simit üzerinde kup çarpımı. (a) Kare üzerinde, tek bir noktada kesişen $A'$ ve $B'$ eğrileri. (b) Aynı eğriler uzaydaki simit üzerinde, yani aynı noktadan geçen meridyen ve boylam. $(\alpha \smile \beta)[T] = 1$ sayısı o noktayı sayar.
:::

## Projektif düzlem ve Klein şişesi

$\mathbb{Z}$ üzerinde, $\mathbb{R}P^2$ ve Klein şişesi üzerindeki $1$ dereceli sınıflar az şey verir: $H^1(\mathbb{R}P^2) = 0$'dır ve $H^1(K) \cong \mathbb{Z}$'yi $\varphi = a^* + c^*$ üretir; kozincirler üzerinde $\varphi \smile \varphi = 0$'dır. $\mathbb{Z}/2$ katsayılarıyla daha çok sınıf vardır ve bazılarının karesi $0$ değildir.

::: example ex:cup-rp2 (Projektif düzlem)
$\mathbb{R}P^2$'nin @prop:shom-rp2 önermesindeki, $\partial \sigma = b - a + c$ ve $\partial \tau = a - b + c$ olan Delta kompleksini alın. İki üçgenin de ön ayrıtı $c$'dir; arka ayrıtlar $\sigma$ için $b$, $\tau$ için $a$'dır. @eq:coh-rp2-delta eşitliğinden sonraki hesap gereğince $H^1(\mathbb{R}P^2; \mathbb{Z}/2)$'yi $\alpha = [a^* + c^*]$ üretir. Ayrıca $H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve orada kosınırlar $0$ ve $\sigma^* + \tau^*$'dır. O zaman
$$ (a^* + c^*) \smile (a^* + c^*) = 0 \cdot \sigma^* + 1 \cdot \tau^* = \tau^* , $$
çünkü çarpanlar $\sigma$ üzerinde $c$ ve $b$'yi, $\tau$ üzerinde $c$ ve $a$'yı okur. $\tau^*$ kozinciri bir kosınır değildir. Demek ki $\alpha \smile \alpha \ne 0$'dır (@fig:cup-rp2) ve $H^*(\mathbb{R}P^2; \mathbb{Z}/2)$'nin tabanı $1$, $\alpha$, $\alpha^2$'dir.
:::

::: figure fig:cup-rp2 {fig=g5-cup-rp2 width=0.85}
$\mathbb{R}P^2$ üzerinde $\alpha^2$ karesi. (a) Bir eğri olarak çizilmiş $a^* + c^*$ koçevrimiyle Delta kompleksi. (b) Kenarının antipodal noktaları yapıştırılmış bir disk olarak projektif düzlem. $\alpha$ sınıfı bir projektif doğrunun dualidir ve iki projektif doğru tek bir noktada kesişir. Demek ki $2$ modülünde $\alpha^2 \ne 0$'dır.
:::

::: example ex:cup-klein (Klein şişesi)
$K$'nin @prop:shom-klein önermesindeki, $\partial \sigma = b - a + c$ ve $\partial \tau = a - c + b$ olan Delta kompleksini alın. Ön ve arka ayrıtlar $\sigma$ için $c$ ve $b$, $\tau$ için $b$ ve $a$'dır. $2$ modülünde her ayrıtın kosınırı $\sigma^* + \tau^*$'dır, dolayısıyla $\alpha = [a^* + c^*]$ ve $\beta = [b^* + c^*]$, $H^1(K; \mathbb{Z}/2)$'nin bir tabanını oluşturur. $H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$'de $[\sigma^*]$ ve $[\tau^*]$ sınıfları eşittir ve grubu üretir. Ayrıtları simitteki gibi okumak şunu verir:
$$ \alpha^2 = 0 , \qquad \alpha \beta = \sigma^* , \qquad \beta \alpha = \tau^* , \qquad \beta^2 = \sigma^* . $$
Demek ki $H^1 \times H^1 \to H^2$ kup çarpımının $\alpha$, $\beta$ tabanındaki matrisi $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 1 \end{smallmatrix} \right)$'dir. $2$ modülünde simit için matris $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$'dır ve $(s \alpha + t \beta)^2 = 2 s t \gamma = 0$ olduğundan her $x \in H^1(T; \mathbb{Z}/2)$ için $x^2 = 0$'dır. $K$ üzerinde $\beta$ sınıfı için $\beta^2 \ne 0$'dır.
:::

## Kama toplamları

$x_0 \in X$ ve $y_0 \in Y$, $(X, \{ x_0 \})$ ve $(Y, \{ y_0 \})$ iyi çift olacak biçimde noktalar olsun. $i_X \colon X \to X \vee Y$ ve $i_Y$ içerme dönüşümleri olsun; $r_X \colon X \vee Y \to X$, $Y$'yi $x_0$'a gönderen dönüşüm, $r_Y$ ise $Y$ için aynı dönüşüm olsun.

::: proposition prop:cup-wedge (Bir kama toplamının halkası) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$n \ge 1$ için $(a, b) \mapsto r_X^* a + r_Y^* b$ dönüşümü, tersi $(i_X^*, i_Y^*)$ olan bir $H^n(X; R) \oplus H^n(Y; R) \to H^n(X \vee Y; R)$ izomorfizmasıdır. $p, q \ge 1$ olmak üzere $a \in H^p(X; R)$ ve $b \in H^q(Y; R)$ için
$$ r_X^* a \smile r_Y^* b = 0 . $$
Demek ki $n \ge 1$ derecelerinde $X \vee Y$'nin halkası, $X$ ve $Y$'nin halkalarının çarpımıdır.
:::

::: proof
İçerme dönüşümleri, serbest zincir komplekslerinin bir $C_\bullet(X, x_0) \oplus C_\bullet(Y, y_0) \to C_\bullet(X \vee Y, x_0)$ zincir dönüşümünü verir. Bu, @eq:exc-wedge gereğince homoloji üzerinde bir izomorfizmadır, dolayısıyla @cor:coh-quasi-iso gereğince kohomoloji üzerinde de bir izomorfizmadır. $n \ge 1$ için, çiftin dizisi gereğince, bir $(Z, \text{nokta})$ çiftinin bağıl grupları mutlak gruplara eşittir. Demek ki $(i_X^*, i_Y^*)$, $n \ge 1$ için bir izomorfizmadır. Şimdi $r_X i_X$ birim dönüşümdür ve $r_X i_Y$ sabittir, dolayısıyla $n \ge 1$ derecelerinde $0$ indükler. O hâlde $(i_X^*, i_Y^*)$, $r_X^* a + r_Y^* b$'yi $(a, b)$'ye gönderir ve ters dönüşümdür. Çarpım için $i_X^*(r_X^* a \smile r_Y^* b) = a \smile (r_Y i_X)^* b = 0$'dır ve aynı biçimde çarpımın $i_Y^*$ altındaki görüntüsü $0$'dır. $(i_X^*, i_Y^*)$, $p + q$ derecesinde birebir olduğundan çarpım $0$'dır.
:::

::: proposition prop:cup-torus-not-wedge (Simit bir kama toplamı değildir) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$T^2$ simidinin ve $W = S^1 \vee S^1 \vee S^2$'nin kohomoloji grupları izomorftur, ama bu uzaylar homotopi denk değildir. Her $R \ne 0$ katsayı halkasıyla, $1$ dereceli iki sınıfın her çarpımı $H^*(W; R)$'de $0$'dır, ama $H^*(T^2; R)$'de değildir.
:::

::: proof
İki kez uygulanan @prop:cup-wedge gereğince, $W$ üzerindeki $1$ dereceli her sınıf, $x, y$ iki çemberden gelmek üzere $r_1^* x + r_2^* y$'dir. Farklı toplam terimlerinden gelen sınıfların çarpımları $0$'dır ve $x \smile x' \in H^2(S^1; R) = 0$'dır. Demek ki $W$ üzerinde $1$ dereceli sınıfların bütün çarpımları $0$'dır. Simit üzerinde @eq:cup-torus gereğince $\alpha \smile \beta = \gamma$'dır ve @thm:cup-properties teoreminin 4. maddesi gereğince aynısı $\alpha$, $\beta$, $\gamma$'nın $R$ üzerindeki görüntüleri için de geçerlidir. $H_1(T^2)$ serbest olduğundan @thm:coh-uct $H^2(T^2; R) \cong \operatorname{Hom}(H_2(T^2), R) \cong R$ verir ve $\gamma$'nın görüntüsünün $[T]$ üzerindeki değeri $1$'dir, dolayısıyla $0$ değildir. Bir $W \to T^2$ homotopi denkliği bir halka izomorfizması indüklerdi (@thm:cup-properties) ve $\alpha \smile \beta \ne 0$'ı, $W$ üzerinde $1$ dereceli iki sınıfın, $0$ olan bir çarpımına gönderirdi.
:::

## Cinsi g olan yüzeyler

$M_g$, bir köşesi, $a_i$, $b_i$ olmak üzere $2 g$ ilmeği ve bir $2$-hücresi olan, $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ kelimesinin yüzeyi olsun (@prop:svk-surfaces). $4 g$ kenarlı $P$ çokgeninde, birinci köşeden $a_i b_i a_i^{-1} b_i^{-1}$ bloklarının birleştiği köşelere giden $g - 1$ köşegeni çizin. Bunlar $P$'yi $P_1, \ldots, P_g$ olmak üzere $g$ çokgene keser; $P_i$, $a_i$ ve $b_i$'nin bloğunu taşır. $M_g$'de her köşegen köşedeki bir ilmektir. Bütün köşegenleri köşeye çökertmek $P_i$'yi bir $T_i$ simidinin karesine dönüştürür ve
$$ q \colon M_g \to T_1 \vee \cdots \vee T_g $$
bölüm dönüşümünü verir; bu, $a_i$ ve $b_i$ ilmekleri üzerinde birim dönüşümdür (@fig:cup-genus-two).

::: figure fig:cup-genus-two {fig=g5-cup-genus-two width=0.95}
Cinsi $2$ olan $M_2$ yüzeyi. (a) $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ kelimesiyle sekizgen ve onu $P_1$ ve $P_2$'ye kesen köşegen. (b) Yüzey üzerinde, @fig:cup-torus-delta içinde $A'$ ve $B'$'nün $\alpha$ ve $\beta$'yı temsil ettiği gibi, $\alpha_1, \beta_1, \alpha_2, \beta_2$ sınıflarını temsil eden eğriler. $\alpha_i$ ve $\beta_i$'nin eğrileri tek bir noktada kesişir ve farklı kulpların eğrileri kesişmez. Demek ki $\alpha_i \beta_i$ üreteçtir ve iki farklı eğrinin öteki çarpımları $0$'dır.
:::

::: proposition prop:cup-surfaces (Bir yüzeyin halkası) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$\alpha_1, \beta_1, \ldots, \alpha_g, \beta_g \in H^1(M_g)$, $a_1, b_1, \ldots, a_g, b_g$ ilmeklerinin dual tabanı olsun ve $\gamma \in H^2(M_g)$, $\gamma [M_g] = 1$ olan üreteç olsun. O zaman
$$ \alpha_i \beta_i = \gamma = - \beta_i \alpha_i , $$
ve iki taban elemanının öteki bütün çarpımları $0$'dır. Demek ki $H^1(M_g)$ üzerindeki kup çarpımının matrisi, köşegeninde $g$ tane $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$ bloğu olan blok matristir.
:::

::: proof
$M_g$'ye, $g$ tane $P_i$ hücresi ve fazladan ayrıtlar olarak köşegenlerle verilen yapıyı verin. $P_1 + \cdots + P_g$ zinciri hücresel bir çevrimdir, çünkü her köşegen ters işaretlerle $P_i$'lerden ikisinin üzerindedir ve her harf @prop:cell-surfaces önermesindeki gibi kendi kendini götürür. Katsayıları $1$'dir, dolayısıyla $H_2(M_g) \cong \mathbb{Z}$'yi üretir ve $[M_g]$'dir. $q$ dönüşümü $P_i$'yi $T_i$'nin $2$-hücresi üzerine gönderir, dolayısıyla $q_* [M_g] = [T_1] + \cdots + [T_g]$'dir.

$r_i$, kama toplamından $T_i$'ye giden ve öteki simitleri çökerten dönüşüm olsun ve $\alpha$, $\beta$, $\gamma_T$, @prop:cup-torus önermesindeki sınıflar olsun. $q^* r_i^* \alpha$ sınıfı $a_i$ üzerinde $1$, öteki ilmekler üzerinde $0$'dır, dolayısıyla $\alpha_i$'dir. Aynı biçimde $q^* r_i^* \beta = \beta_i$'dir. Ayrıca $(q^* r_i^* \gamma_T)[M_g] = \gamma_T [T_i] = 1$'dir, dolayısıyla $q^* r_i^* \gamma_T = \gamma$'dır. Doğallık ve @eq:cup-torus gereğince $\alpha_i \beta_i = q^* r_i^* (\alpha \beta) = \gamma$ ve $\alpha_i^2 = \beta_i^2 = 0$'dır. $i \ne j$ için, $T_i$'den gelen bir sınıf ile $T_j$'den gelen bir sınıfın çarpımı @prop:cup-wedge gereğince kama toplamı üzerinde $0$'dır, $q^*$ altındaki görüntüsü de öyledir.
:::

## Bilgisayarla çarpımlar

Sonlu bir Delta kompleksi, yüzleriyle birlikte bir simpleksler listesidir. Her $n$ boyutunda simpleksler $0, \ldots, c_n - 1$ diye numaralanır ve bir kozincir, uzunluğu $c_n$ olan bir vektördür.

::: algorithm alg:cup-aw (İki kozincirin kup çarpımı)
1. girdi: bir Delta kompleksi, bir $\varphi$ $p$-kozinciri, bir $\psi$ $q$-kozinciri ve bir $m$ modülü; $\mathbb{Z}$ için $m = 0$
2. her $x$ $(p + q)$-simpleksi için, önce $d_{p+q}$'yu uygulayarak $f = d_{p+1} \cdots d_{p+q} x$ ön yüzünü ve $b = d_0^{\, p} x$ arka yüzünü bulun
3. $m$ modülünde indirgenmiş olarak $\xi(x) = \varphi(f) \, \psi(b)$ alın
4. $\xi$ $(p+q)$-kozincirini döndürün
:::

::: algorithm alg:cup-table (Birinci kohomoloji üzerinde kup çarpımının matrisi)
1. girdi: boyutu $2$ olan bir Delta kompleksi ve bir $\ell$ asalı
2. $\ell$ modülünde $\delta_0$, $\delta_1$ kosınır matrislerini ve sınıfları $H^1$'in bir tabanını oluşturan $1$ dereceli $\alpha_1, \ldots, \alpha_r$ koçevrimlerini hesaplayın
3. $\delta_1$'in koçekirdeğinin boyutu $\ne 1$ ise durun; değilse sınıfı $H^2$'yi üreten bir $\omega$ $2$-kozinciri seçip sabitleyin
4. her $(i, j)$ ikilisi için $\alpha_i \smile \alpha_j$'yi @alg:cup-aw ile hesaplayın ve $\ell$ modülünde bir doğrusal sistem çözerek sınıfını $t_{i j} [\omega]$ olarak yazın
5. $(t_{i j})$ matrisini döndürün
:::

`examples/G5/cup/cup.go` dosyasındaki `Cup` ve `Table` fonksiyonları iki algoritmayı izler ve `FromFacets` sıralı bir simpleksel kompleks kurar.

::: check chk:cup-computations
1. @eq:cup-torus ile $H^2(T)$'de $(\alpha + \beta) \smile (\alpha - \beta)$ ve $(\alpha + \beta)^2$'yi hesaplayın.
2. $\mathbb{Z}$ katsayılarıyla Klein şişesi üzerinde, $\varphi = a^* + c^*$ için, kozincirler üzerinde $\varphi \smile \varphi = 0$ olduğunu gösterin.
3. $X = S^1 \vee S^2$ olsun. $H^*(X)$ halkasını betimleyin.
:::
