---
title: "Çözümler"
source: content/C5-data-analysis/12-matrix-completion/solutions.md
source_hash: "b59a2add"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcp-opening
1. $115008 - 57646 = 57362$ eleman gizlidir. Böyle bir pikselin gözlenen elemanlarının hepsi 0'dır, dolayısıyla sütun ortalaması 0'dır ve gizli elemanlar doğru değeri, 0'ı alır.
2. $5 (1797 + 64 - 5) = 9280$.
3. Kullanıcılar puanladıkları filmleri seçer ve beğenmeyi bekledikleri filmleri seçer. Dolayısıyla bir elemanın gözlenme olasılığı değerine bağlıdır.
:::

::: answer chk:mcp-nuclear
1. $\operatorname{diag}(3, -4)$'ün tekil değerleri 4 ve 3'tür, dolayısıyla nükleer normu 7'dir. Bütün elemanları 1 olan matris, $u = (1, 1) / \sqrt2$ ile $2 u u^{\mathsf T}$'dir, dolayısıyla tekil değerleri 2 ve 0, nükleer normu 2'dir.
2. Burada $U_r = V_r = e_1$'dir ve $W$, $(2, 2)$ elemanı dışında sıfır olmalıdır. Dolayısıyla $0 < |t| \le 1$ ile $e_1 e_1^{\mathsf T} + t \, e_2 e_2^{\mathsf T}$, örneğin birim matris, işe yarar.
3. $x = (1, 2)$ ile $Z = x x^{\mathsf T}$'dir, dolayısıyla $\lVert Z \rVert_* = \lVert x \rVert^2 = 5$ olur. $U = V = x$ çarpanları $\frac12 (5 + 5) = 5$ verir.
:::

::: answer chk:mcp-svt
1. $\mathcal{D}_1(A) = \operatorname{diag}(2, 0)$ ve $H_1(A) = \operatorname{diag}(3, 0)$.
2. $\lambda \ge \sigma_1 = \lVert A \rVert_2$ için.
3. İspat $(A - Z) / \lambda$'yı, $W$, $Z$'nin iki uzayına da ortogonal olmak üzere $U_0 V_0^{\mathsf T} + W$ olarak yazar. İkinci küme, böyle bir matrisin bir alt gradyan olduğunu hemen söyler. Birinci kümeyle ayrıca $\lVert U_0 V_0^{\mathsf T} + W \rVert_2 \le 1$ olduğunu göstermemiz gerekirdi.
:::

::: answer chk:mcp-problem
1. İzdüşüm $\frac12 (e_1 + e_2)(e_1 + e_2)^{\mathsf T}$'dir, dolayısıyla $\lVert P_{\mathcal U} e_1 \rVert^2 = \lVert P_{\mathcal U} e_2 \rVert^2 = \frac12$'dir ve öteki ikisi 0'dır. Eşevrelilik $\frac41 \cdot \frac12 = 2$'dir.
2. Birleşim sınırı gereğince en çok $100 \cdot 0.95^{100} \approx 0.59$'dur.
3. $x = (1, \dots, 1)$ ile $x e_1^{\mathsf T}$ matrisinin sütun uzayının eşevreliliği 1'dir, ama satır uzayı, eşevreliliği en büyük olan, $e_1$'in gerdiği uzaydır. Sıfırdan farklı bütün elemanları 1. sütundadır. 1. sütuna hiç örnek düşmezse, @prop:mcp-unrecoverable önermesinin 1. maddesindeki gibi, 0 gibi görünür. Transpoz almak iki uzayı değiş tokuş eder, dolayısıyla koşul ikisi için de gerekir.
:::

::: answer chk:mcp-soft-impute
1. $Z = 0$'dan başlayan adım $\mathcal{D}_\lambda(P_\Omega(Y))$'dir. $P_\Omega(Y)$'nin bütün tekil değerleri en çok $\lambda$'dır, dolayısıyla adım 0 verir.
2. Negatif olmayan $\lVert Z_{k+1} - Z_k \rVert_F^2$ terimlerinin serisi yakınsar, dolayısıyla terimleri 0'a yakınsar.
3. $\lambda \to 0$ iken ceza kaybolur ve çözümler örneklere tam olarak uyar. Gizli elemanları yalnızca düşük rank belirler. Rakamlar düşük ranklı değildir, dolayısıyla nükleer normu en küçük olan uyum onları yeniden üretmez.
:::

::: answer chk:mcp-als
1. $V_i$'nin satırı yoktur, dolayısıyla $u_i = (\lambda I)^{-1} 0 = 0$ olur.
2. $Z = U V^{\mathsf T}$ ile @eq:mcp-variational, $\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$ verir. $\lambda$ ile çarpın ve $\frac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2$'yi ekleyin.
3. $(1797 + 64) \cdot 16 = 29776$, yani elemanların yaklaşık dörtte biri.
:::

::: answer chk:mcp-beyond
1. İki çift için de $L_0 + S_0 = e_1 e_1^{\mathsf T}$'dir ve ikisinin de düşük ranklı bir parçası ile seyrek bir parçası vardır. $M$ matrisi aynıdır, dolayısıyla hiçbir yöntem onları ayırt edemez.
2. $S$'nin o elemanını 0 yapar.
3. $0.1 \cdot 900 = 90$ tane beklenir, 86 tane vardır.
:::

## Alıştırmalar

::: solution exr:mcp-two-by-two
$\sigma_1^2 + \sigma_2^2 = \operatorname{tr}(A^{\mathsf T} A) = \lVert A \rVert_F^2$ ve $\sigma_1^2 \sigma_2^2 = \det(A^{\mathsf T} A) = (\det A)^2$'dir, dolayısıyla $\sigma_1 \sigma_2 = |\det A|$ olur. O zaman $(\sigma_1 + \sigma_2)^2 = \lVert A \rVert_F^2 + 2 |\det A|$'dır. Verilen matris için $\lVert A \rVert_F^2 = 30$ ve $\det A = -2$'dir, dolayısıyla $\lVert A \rVert_* = \sqrt{34} \approx 5.831$ olur.
:::

::: solution exr:mcp-threshold
$\mathcal{D}_1(A) = \operatorname{diag}(4, 1, 0)$'dır; rankı 2, nükleer normu 5'tir. $H_1(A) = \operatorname{diag}(5, 2, 0)$'dır; rankı 2, nükleer normu 7'dir. @eq:mcp-prox ifadesinin değeri $\mathcal{D}_1(A)$'da $\frac12 (1 + 1 + 0.25) + 5 = 6.125$, $H_1(A)$'da $\frac12 \cdot 0.25 + 7 = 7.125$'tir.
:::

::: solution exr:mcp-degrees
$A$'nın sütunları $X$'in sütun uzayının bir tabanı olsun. $X$'in her sütunu, $A$ ile bir katsayılar vektörünün çarpımıdır, dolayısıyla $X = A B^{\mathsf T}$ ve $r = \operatorname{rank} X \le \operatorname{rank} B \le r$ olur. $A B^{\mathsf T} = A' B'^{\mathsf T}$ ise hem $A$ hem $A'$ $X$'in sütun uzayını gerer, dolayısıyla tersinir bir $R$ ile $A' = A R$'dir. O zaman $A (B^{\mathsf T} - R B'^{\mathsf T}) = 0$'dır ve $A$'nın sütunları bağımsızdır, dolayısıyla $B' = B R^{-\mathsf T}$ olur. Karşıtı açıktır. Çiftlerin $(n + p) r$ sayısı, $R$'nin $r^2$ sayısı vardır; geriye $r (n + p - r)$ kalır. $n = p = 200$ ve $r = 5$ için bu, $5 \cdot 395 = 1975$'tir.
:::

::: solution exr:mcp-unrecoverable
1. $(1, 1) \in \Omega$ olduğunda $P_\Omega(M) = M$, değilse $P_\Omega(M) = 0$'dır. İkinci durumun olasılığı $1 - q$'dur. O zaman bir $R$ kuralı $M$ ve $0$ için aynı örnekleri görür, dolayısıyla ikisi için de aynı $R(0)$ matrisini döndürür; bu matris hem $M$'ye hem $0$'a eşit olamaz.
2. $M' = (I + e_i e_i^{\mathsf T}) M$'dir ve $I + e_i e_i^{\mathsf T}$ köşegen ve tersinirdir, dolayısıyla $\operatorname{rank} M' = \operatorname{rank} M$ olur. $M' - M = e_i e_i^{\mathsf T} M$, $M$'nin sıfır olmayan $i$ satırıdır, dolayısıyla $M' \ne M$'dir. Bu fark, $\Omega$'nın hiçbir konumunun bulunmadığı $i$ satırındadır, dolayısıyla $P_\Omega(M' - M) = 0$'dır. $i$ satırı, $n$ konumunun hiçbiri $\Omega$ içinde olmadığında boştur; bağımsızlık gereğince bunun olasılığı $(1 - q)^n$'dir.
:::

::: solution exr:mcp-als-ridge
Sabit $V$ için
$$ F(U, V) = \sum_{i=1}^m \Big( \tfrac12 \lVert y_i - V_i u_i \rVert^2 + \tfrac{\lambda}{2} \lVert u_i \rVert^2 \Big) + \tfrac{\lambda}{2} \lVert V \rVert_F^2 , $$
olur ve $u_i$ satırları ayrı terimlerde bulunur. Terim $i$, $u_i$'ye göre kuadratik bir fonksiyondur ve Hesse matrisi olan $V_i^{\mathsf T} V_i + \lambda I$ pozitif tanımlıdır. Dolayısıyla tek bir minimum noktası vardır; orada $-V_i^{\mathsf T} (y_i - V_i u_i) + \lambda u_i$ gradyanı 0'dır. İstenen formül budur. Bu, @prop:ols-ridge-svd önermesindeki ridge regresyonudur. Sabit $U$ ile $V$ için, $\Omega'$, $(i, j) \in \Omega$ için $(j, i)$ konumlarını içermek üzere, $\lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F = \lVert P_{\Omega'}(Y^{\mathsf T} - V U^{\mathsf T}) \rVert_F$ eşitliğini kullanın.
:::

::: solution exr:mcp-trace-subgradient
$U V^{\mathsf T}$'nin sıfırdan farklı bütün tekil değerleri 1'dir, dolayısıyla her $B$ için iz eşitsizliği $\langle U V^{\mathsf T}, B \rangle \le \sum_i \sigma_i(B) = \lVert B \rVert_*$ verir. Ayrıca $\langle U V^{\mathsf T}, X \rangle = \operatorname{tr}(V U^{\mathsf T} U \Sigma V^{\mathsf T}) = \operatorname{tr} \Sigma = \lVert X \rVert_*$'dır. Dolayısıyla her $B$ için $\lVert X \rVert_* + \langle U V^{\mathsf T}, B - X \rangle = \langle U V^{\mathsf T}, B \rangle \le \lVert B \rVert_*$ olur.
:::

::: solution exr:mcp-psd-trace
$Q$ ortogonal olmak üzere $A = Q \Lambda Q^{\mathsf T}$ olsun; $D$ köşegen olsun, $\lambda_i \ge 0$ olduğunda $D_{ii} = 1$, değilse $-1$ olsun. O zaman $A = Q |\Lambda| (Q D)^{\mathsf T}$ bir tekil değer ayrışımıdır, dolayısıyla tekil değerler $|\lambda_i|$'lerdir ve $\lVert A \rVert_* = \sum_i |\lambda_i|$ olur. Pozitif yarı tanımlı $A$ için bu, $\sum_i \lambda_i = \operatorname{tr} A$'dır. Her kare $A$ için $\pm I$'nın spektral normu 1'dir, dolayısıyla @eq:mcp-dual, $\pm \operatorname{tr} A = \langle \pm I, A \rangle \le \lVert A \rVert_*$ verir. Simetrik $A$ için $|\sum_i \lambda_i| = \sum_i |\lambda_i|$, ancak ve ancak bütün $\lambda_i$'lerin işareti aynıysa, yani $A$ ya da $-A$ pozitif yarı tanımlıysa geçerlidir.
:::

::: solution exr:mcp-norm-chain
$s = (\sigma_1, \dots, \sigma_r)$ olsun; hepsi pozitiftir. O zaman $\lVert A \rVert_2 = \max_i \sigma_i$, $\lVert A \rVert_F = \lVert s \rVert$ ve $\lVert A \rVert_* = \sum_i \sigma_i$'dir. Şimdi $\max_i \sigma_i \le \lVert s \rVert$'dir ve çapraz terimler pozitif olduğundan $\lVert s \rVert^2 \le (\sum_i \sigma_i)^2$'dir. bütün bileşenleri 1 olan $r$ boyutlu vektörle Cauchy-Schwarz eşitsizliği $\sum_i \sigma_i \le \sqrt r \lVert s \rVert$ verir; ayrıca $\lVert s \rVert^2 \le r \max_i \sigma_i^2$'dir. Üçüncüde eşitlik, ancak ve ancak bütün $\sigma_i$'ler eşitse, yani $c > 0$ ile $A = c \, U_r V_r^{\mathsf T}$ ise geçerlidir.
:::

::: solution exr:mcp-diagonal-subdifferential
(a) $\lVert g \rVert_D \le 1$ ve $\langle g, x \rangle = \lVert x \rVert$ ise $\lVert x \rVert + \langle g, b - x \rangle = \langle g, b \rangle \le \lVert g \rVert_D \lVert b \rVert \le \lVert b \rVert$ olur. Tersine, $b = 0$ ve $b = 2x$, $\langle g, x \rangle = \lVert x \rVert$ verir. O zaman her $b$ için $\langle g, b \rangle \le \lVert b \rVert$'dir ve $-b$ ile $|\langle g, b \rangle| \le \lVert b \rVert$ de geçerlidir, dolayısıyla $\lVert g \rVert_D \le 1$ olur. 1-normun duali $\infty$-normudur, dolayısıyla $g$ için $|g_i| \le 1$ ve $\sum_i g_i x_i = \sum_i |x_i|$'dir. Bu, ancak ve ancak $x_i \ne 0$ için $g_i$, $x_i$'nin işareti ve $x_i = 0$ için $g_i \in [-1, 1]$ ise geçerlidir.

(b) Nükleer normun dual normu spektral normdur. Gerçekten de @eq:mcp-dual gereğince $\langle G, B \rangle \le \lVert G \rVert_2 \lVert B \rVert_*$'dır ve $x, y$, $G$'nin en büyük tekil değerine ait birim tekil vektörler olmak üzere $B = x y^{\mathsf T}$ eşitlik verir. Demek ki (a) gereğince $G$, $\lVert G \rVert_2 \le 1$ ve $\sum_{i \le r} \sigma_i G_{ii} = \sum_{i \le r} \sigma_i$ olduğunda bir alt gradyandır. Her $|G_{ii}| \le \lVert G \rVert_2 \le 1$ ve her $\sigma_i > 0$'dır, dolayısıyla $i \le r$ için $G_{ii} = 1$ olur. $G$'nin $i$ satırının normu en çok $\lVert G \rVert_2 \le 1$'dir ve satırda 1 elemanı vardır, dolayısıyla öteki elemanları 0'dır. Aynısı $i$ sütunu için de geçerlidir. Demek ki $G$'nin blokları $I_r$ ve $W$'dir ve $\lVert G \rVert_2 = \max(1, \lVert W \rVert_2)$, $\lVert W \rVert_2 \le 1$ verir. Tersine, böyle bir $G$ iki koşulu da sağlar.

(c) $\lVert \tilde U^{\mathsf T} B \tilde V \rVert_* = \lVert B \rVert_*$ ve $\langle G, \tilde U B' \tilde V^{\mathsf T} \rangle = \langle \tilde U^{\mathsf T} G \tilde V, B' \rangle$'dir. Alt gradyanın tanımında $B = \tilde U B' \tilde V^{\mathsf T}$ koyun. O zaman $G \in \partial \lVert A \rVert_*$, ancak ve ancak $\tilde U^{\mathsf T} G \tilde V \in \partial \lVert \Sigma \rVert_*$ ise geçerlidir. (b) gereğince, $\tilde U_2$ ve $\tilde V_2$, $\tilde U$ ve $\tilde V$'nin öteki sütunlarını içermek üzere, $G = U_r V_r^{\mathsf T} + \tilde U_2 W \tilde V_2^{\mathsf T}$'dir. $\lVert W \rVert_2 \le 1$ olan $\tilde U_2 W \tilde V_2^{\mathsf T}$ matrisleri, tam olarak $U_r^{\mathsf T} W' = 0$, $W' V_r = 0$ ve $\lVert W' \rVert_2 \le 1$ olan $W'$'lerdir.
:::

::: solution exr:mcp-balanced
@thm:mcp-variational teoreminin ispatındaki zincir, her çarpanlara ayırma için $\lVert Z \rVert_* \le \lVert U \rVert_F \lVert V \rVert_F$ verir; sıfır sütunlarla tamamlanan $U_z \Sigma^{1/2}$ ve $V_z \Sigma^{1/2}$ çarpanları ise $\lVert U \rVert_F \lVert V \rVert_F = \lVert Z \rVert_*$ verir.

$(U, V)$, @eq:mcp-variational içindeki minimuma ulaşsın ve $E$, $k \times k$ boyutlu bir matris olsun. Küçük $t$ için $I + t E$ tersinirdir ve $U (I + t E)$ ile $V (I + t E)^{-\mathsf T}$, $Z$'nin çarpanlarıdır. $(I + t E)^{-\mathsf T} = I - t E^{\mathsf T} + O(t^2)$ olduğundan bu çarpanların $g(t)$ maliyeti için şu geçerlidir:
$$ g'(0) = \langle U, U E \rangle - \langle V, V E^{\mathsf T} \rangle = \operatorname{tr} \big( (U^{\mathsf T} U - V^{\mathsf T} V) E \big) . $$
$t = 0$'daki minimum her $E$ için $g'(0) = 0$ verir. $D = U^{\mathsf T} U - V^{\mathsf T} V$ matrisi simetriktir ve $E = D$, $\lVert D \rVert_F^2 = 0$ verir.
:::

::: solution exr:mcp-svt-trace
$a_i = \sigma_i(A)$ ve $s_i = \sigma_i(Z)$ yazın. İz eşitsizliği gereğince $\langle A, Z \rangle \le \sum_i a_i s_i$'dir, dolayısıyla şu geçerlidir:
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* = \tfrac12 \big( \lVert A \rVert_F^2 - 2 \langle A, Z \rangle + \lVert Z \rVert_F^2 \big) + \lambda \sum_i s_i \ge \sum_i \Big( \tfrac12 (a_i - s_i)^2 + \lambda s_i \Big) . $$
Terim $i$, $s_i \ge 0$ üzerinde $s_i = \max(a_i - \lambda, 0) = S_\lambda(a_i)$'de en küçüktür. Bu değerler $i$ ile azalır, dolayısıyla bir matrisin tekil değerleridir ve sınır her $Z$ için geçerlidir. $\mathcal{D}_\lambda(A)$'nın tekil değerleri bunlardır, tekil vektörleri $A$'nınkilerdir, dolayısıyla $\langle A, \mathcal{D}_\lambda(A) \rangle = \sum_i a_i S_\lambda(a_i)$ olur ve sınıra ulaşır. Amaç fonksiyonu, kesin dışbükey bir fonksiyon ile dışbükey bir fonksiyonun toplamıdır, dolayısıyla minimum noktası tektir.
:::

::: solution exr:mcp-soft-impute-rate
@thm:mcp-soft-impute teoreminin ispatı $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ ve $Q_k(Z_{k+1}) \ge f(Z_{k+1})$ verir. Ayrıca $Q_k(Z) = f(Z) + \frac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \le f(Z) + \frac12 \lVert Z_k - Z \rVert_F^2$'dir. $Z = Z^*$'da şu çıkar:
$$ f(Z_{k+1}) - f^* \le \tfrac12 \lVert Z_k - Z^* \rVert_F^2 - \tfrac12 \lVert Z_{k+1} - Z^* \rVert_F^2 . $$
$k = 0, \dots, K - 1$ üzerinden toplam teleskopiktir ve $\sum_{k=1}^K (f(Z_k) - f^*) \le \frac12 \lVert Z_0 - Z^* \rVert_F^2$ verir. Madde 1 gereğince $f(Z_k)$ değerleri azalır, dolayısıyla toplam en az $K (f(Z_K) - f^*)$'dır.
:::

::: solution exr:mcp-certificate
$\langle (I - U U^{\mathsf T}) H (I - V V^{\mathsf T}), K \rangle = \langle H, (I - U U^{\mathsf T}) K (I - V V^{\mathsf T}) \rangle$ olduğundan $P_{T^\perp}$ bir ortogonal izdüşümdür ve sıfır uzayı $T$'dir. @eq:mcp-nuclear-min probleminin olurlu bir noktası, $P_\Omega(H) = 0$ olan bir $M + H$'dir. $P_{T^\perp}(H) = \tilde U S \tilde V^{\mathsf T}$ bir indirgenmiş tekil değer ayrışımı ve $W = \tilde U \tilde V^{\mathsf T}$ olsun. $\tilde U$'nun sütunları $U$'nunkilere, $\tilde V$'ninkiler $V$'ninkilere ortogonaldir. Dolayısıyla $U^{\mathsf T} W = 0$, $W V = 0$, $\lVert W \rVert_2 \le 1$ ve $\langle W, P_{T^\perp}(H) \rangle = \lVert P_{T^\perp}(H) \rVert_*$ olur. @thm:mcp-subdifferential gereğince $G = U V^{\mathsf T} + W$, $M$'deki bir alt gradyandır.

$\langle \Lambda, H \rangle = \langle P_\Omega(\Lambda), H \rangle = \langle \Lambda, P_\Omega(H) \rangle = 0$'dır ve $G - \Lambda = W - P_{T^\perp}(\Lambda)$, $P_{T^\perp}$'in görüntüsündedir. Dolayısıyla şu geçerlidir:
$$ \lVert M + H \rVert_* - \lVert M \rVert_* \ge \langle G - \Lambda, H \rangle = \langle W - P_{T^\perp}(\Lambda), P_{T^\perp}(H) \rangle \ge \big( 1 - \lVert P_{T^\perp}(\Lambda) \rVert_2 \big) \lVert P_{T^\perp}(H) \rVert_* , $$
burada @eq:mcp-dual kullanılmıştır. $H \ne 0$ ise (a) gereğince $P_{T^\perp}(H) \ne 0$'dır ve sağ taraf pozitiftir. Demek ki $M$ tek çözümdür.
:::

::: solution exr:mcp-tangent-bound
$P_{T^\perp}(e_a e_b^{\mathsf T}) = (I - P_{\mathcal U}) e_a \, e_b^{\mathsf T} (I - P_{\mathcal V})$'nin normunun karesi $(1 - \alpha)(1 - \beta)$'dır. $P_T$ tümleyen ortogonal izdüşümdür, dolayısıyla $\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = 1 - (1 - \alpha)(1 - \beta) = \alpha + \beta - \alpha \beta$ olur. Bu en çok $\alpha + \beta$'dır ve eşevrelilik $\alpha \le \mu_0 r / n_1$ ve $\beta \le \mu_0 r / n_2$ verir.

Beklenen değeri $q$ olan bağımsız $\delta_{ab}$'lerle $P_\Omega(A) = \sum_{a, b} \delta_{ab} A_{ab} e_a e_b^{\mathsf T}$'dir, dolayısıyla $\mathbb{E} P_\Omega = q I$ ve $\mathbb{E} P_T P_\Omega P_T = q P_T^2 = q P_T$ olur. Ayrıca $P_T P_\Omega P_T$, bağımsız $\delta_{ab} \langle P_T(e_a e_b^{\mathsf T}), \cdot \rangle P_T(e_a e_b^{\mathsf T})$ terimlerinin toplamıdır. Her birinin operatör normu $\delta_{ab} \lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2$'dir. Rastgele operatörlerin toplamları için bir Bernstein eşitsizliği, her terim üzerinde bir sınır gerektirir. Birinci sınırla bu eşitsizlik, $q n_1 n_2$, $\mu_0 r (n_1 + n_2) \log n_2$'nin sabit bir katını aşınca, yüksek olasılıkla $\lVert q^{-1} P_T P_\Omega P_T - P_T \rVert \le \frac12$ olduğunu gösterir. Bundan @exr:mcp-certificate alıştırmasının (a) koşulu çıkar.
:::

::: hint exr:mcp-fractions
Her sütunu, @sec:mcp-soft-impute kısmındaki gibi, gözlenen elemanlarıyla merkezleyin ve hatayı ölçmeden önce ortalamaları geri ekleyin. `complete` paketinin `Mask`, `Centre`, `Grid`, `Path`, `ALS` ve `RelErr` fonksiyonları her adımı yapar. Soft-impute 0.458, 0.406 ve 0.366 vermelidir.
:::

::: hint exr:mcp-phase
Şekil, soft-impute'u $j = 1, \dots, 20$ için $\lambda_{\max} 0.5^j$ boyunca, her cezada en çok 200 adımla ve $\varepsilon = 10^{-12}$ ile çalıştırır. $r (2n - r) / n^2$ oranının altında örnekler, @exr:mcp-degrees alıştırmasındaki serbestlik derecesinden azdır ve hiçbir denemenin başarılı olması beklenmez.
:::

::: hint exr:mcp-rpca-border
`LowRank` fonksiyonunu 21 tohumuyla, `SparseNoise` fonksiyonunu 22 tohumuyla ve $\lambda = 1 / \sqrt{30}$ ile kullanın. Yöntem sınırın yakınında yavaşladığı için 3000 tura kadar izin verin.
:::

::: solution exr:mcp-lean-rank
Mathlib'deki teorem her sıralı cisim üzerinde geçerlidir, dolayısıyla $\mathbb{R}$'ye uygulanır.

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank :=
  Matrix.rank_transpose_mul_self X
```
:::
