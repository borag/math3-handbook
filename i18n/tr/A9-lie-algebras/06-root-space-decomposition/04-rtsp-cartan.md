---
title: "Cartan alt cebirleri"
source: content/A9-lie-algebras/06-root-space-decomposition/04-rtsp-cartan.md
source_hash: "fcd9046f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_3$ için $L_0$ uzayı $H$'nin kendisiydi. $\operatorname{diag}(1, 1, -2)$'nin gerdiği doğru için ise daha büyüktü. Bu kısım, $H$ maksimal bir toral alt cebir olur olmaz $L_0 = H$ olduğunu gösterir.

## Maksimal bir toral alt cebirin merkezleyeni

Bir $L$ Lie cebirinin bir $K$ alt kümesi için $C_L(K)$, her $y \in K$ için $[x, y] = 0$ olan $x \in L$'lerin kümesi olsun. Bu, $K$'nin merkezleyenidir[merkezleyen]{.idx}. Jacobi özdeşliği gereğince bir alt cebirdir: $[[x, x'], y] = [x, [x', y]] - [x', [x, y]] = 0$. Bir $H$ toral alt cebiri için $C_L(H) = L_0$'dır.

::: theorem thm:rtsp-centralizer (Maksimal bir toral alt cebirin merkezleyeni)
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $H$, $L$'nin maksimal bir toral alt cebiri olsun. O zaman $C_L(H) = H$'dir.
:::

::: proof
$C = C_L(H)$ olsun. @prop:rtsp-toral-abelian gereğince $H \subseteq C$'dir. $C \subseteq H$ olduğunu altı adımda ispatlarız.

*Adım 1. $x \in C$ ise $x_s \in C$ ve $x_n \in C$'dir.* $h \in H$ olsun. $[x, h] = 0$'dan soyut Jordan ayrışımı $[x_s, h] = [x_n, h] = 0$ verir (@thm:ssla-abstract-jordan).

*Adım 2. $x \in C$ ise $x_s \in H$'dir.* 1. adıma göre $x_s$, $H$ ile değişmelidir. @prop:rtsp-commuting-toral gereğince $H + \mathbb{C}x_s$ bir toral alt cebirdir. $H$'yi içerir ve $H$ maksimaldir. Demek ki $x_s \in H$'dir.

*Adım 3. $\kappa$ formu $C$ üzerinde dejenere değildir.* $C = L_0$ olduğundan bu, @prop:rtsp-orthogonality önermesinin 3. maddesidir.

*Adım 4. $C$ nilpotent bir Lie cebiridir.* $x \in C$ olsun. 2. adıma göre $x_s \in H$'dir, dolayısıyla $x_s$, $C$ ile değişmelidir ve $\operatorname{ad}_C x = \operatorname{ad}_C x_n$'dir. $\operatorname{ad} x_n$ operatörü $L$ üzerinde nilpotenttir, dolayısıyla $C$ üzerinde de nilpotenttir. Böylece her $x \in C$ için $\operatorname{ad}_C x$ nilpotenttir ve @thm:nsol-engel gereğince $C$ nilpotenttir.

*Adım 5. $C$ değişmelidir.* 4. adıma ve @prop:nsol-nilpotent-solvable önermesine göre $C$ çözülebilirdir. Demek ki $\operatorname{ad}_L C$, $\mathfrak{gl}(L)$'nin çözülebilir bir alt cebiridir. @cor:nsol-triangular gereğince $L$'nin öyle bir tabanı vardır ki her $x \in C$ için $\operatorname{ad} x$ üst üçgendir. $y \in [C, C]$ için $\operatorname{ad} y$'nin matrisi üst üçgen matrislerin komütatörlerinin bir toplamıdır, dolayısıyla köşegeni $0$'dır. O zaman $\operatorname{ad} x \operatorname{ad} y$, köşegeni $0$ olan bir üst üçgen matristir ve
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = 0 \qquad \text{şunların her biri için: } x \in C,\ y \in [C, C] . $$
$[C, C] \subseteq C$ olduğundan 3. adım $[C, C] = 0$ verir.

*Adım 6. $x \in C$ ise $x_n = 0$'dır.* 1. adıma göre $x_n \in C$'dir. $c \in C$ olsun. 5. adıma göre $[x_n, c] = 0$'dır, dolayısıyla $\operatorname{ad} x_n$ ile $\operatorname{ad} c$ birbiriyle değişmelidir. $\operatorname{ad} x_n$ nilpotent olduğundan $\operatorname{ad} x_n \operatorname{ad} c$ çarpımı nilpotenttir ve izi olan $\kappa(x_n, c)$, $0$'dır. 3. adıma göre $x_n = 0$'dır.

Demek ki her $x \in C$ için $x = x_s$'dir ve 2. adıma göre $x_s \in H$'dir.
:::

::: lean thm:rtsp-centralizer
:::

::: corollary cor:rtsp-form-on-h ($H$ üzerindeki form)
$H$, $L$'nin maksimal bir toral alt cebiri olsun. $\kappa$'nın $H$'ye kısıtlaması dejenere değildir. Demek ki her $\lambda \in H^*$ için tam olarak bir $t_\lambda \in H$ vardır, öyle ki
$$ \lambda(h) = \kappa(t_\lambda, h) \qquad \text{şunların her biri için: } h \in H, $$ {#eq:rtsp-t-lambda}
ve $\lambda \mapsto t_\lambda$, vektör uzaylarının bir $H^* \to H$ izomorfizmasıdır.
:::

::: proof
@thm:rtsp-centralizer gereğince $H = L_0$'dır ve $\kappa$, $L_0$ üzerinde dejenere değildir (@prop:rtsp-orthogonality). Demek ki $H \to H^*$, $t \mapsto \kappa(t, \,\cdot\,)$ doğrusal dönüşümü birebirdir. İki uzayın boyutu aynıdır, dolayısıyla bu dönüşüm bir izomorfizmadır. Tersi $\lambda \mapsto t_\lambda$'dır.
:::

::: lean cor:rtsp-form-on-h
:::

::: example ex:rtsp-t-sl3 ($\mathfrak{sl}_3$'teki $t_\lambda$ elemanları)
@prop:kill-sl-n gereğince $\mathfrak{sl}_3$ üzerinde $\kappa(x, y) = 6\operatorname{tr}(xy)$'dir. $\alpha = \varepsilon_1 - \varepsilon_2$ ve $t = \tfrac16\operatorname{diag}(1, -1, 0)$ olsun. $h = \operatorname{diag}(h_1, h_2, h_3)$ için $\kappa(t, h) = h_1 - h_2 = \alpha(h)$ buluruz. Demek ki $t_\alpha = \tfrac16(E_{11} - E_{22})$'dir. $\lambda = \varepsilon_1$ için $\tfrac16E_{11}$ matrisi de $\kappa$-değeri olarak $h_1$'i verir, ama izi $\tfrac16$'dır ve $H$'nin içinde değildir. $H$ ile iz formu $0$ olan $I$'nın bir katını çıkarırız: $t_{\varepsilon_1} = \tfrac16\operatorname{diag}(\tfrac23, -\tfrac13, -\tfrac13) = \tfrac1{18}\operatorname{diag}(2, -1, -1)$'dir.
:::

## Yarı basit elemanlar olmadan bir tanım

Toral alt cebirin tanımı Jordan ayrışımını kullanır. Her Lie cebirinde anlamlı olan ikinci bir betimleme vardır. Bir $K \subseteq L$ alt cebiri için normalleyen[normalleyen]{.idx} şudur:
$$ N_L(K) = \{x \in L : [x, K] \subseteq K\} . $$
$K$'yi içeren bir alt cebirdir ve $K$ onun bir idealidir.

::: definition def:rtsp-cartan (Cartan alt cebirleri)
$L$, $\mathbb{C}$ üzerinde sonlu boyutlu bir Lie cebiri olsun. $L$'nin, $N_L(K) = K$ olan [[nilpotent-lie-algebra|nilpotent]] bir $K$ alt cebirine $L$'nin bir **Cartan alt cebiri** (Cartan subalgebra) denir.
:::

::: lean def:rtsp-cartan
:::

::: proposition prop:rtsp-toral-cartan (Maksimal toral alt cebirler Cartan alt cebirleridir) {lean="none: needs toral subalgebras, which Mathlib does not have"}
$H$, yarı basit $L$ Lie cebirinin maksimal bir toral alt cebiri olsun. O zaman $H$, $L$'nin bir Cartan alt cebiridir. Demek ki $\mathbb{C}$ üzerindeki her yarı basit Lie cebirinin sıfırdan farklı bir Cartan alt cebiri vardır.
:::

::: proof
$H$ değişmelidir, dolayısıyla nilpotenttir. $x \in N_L(H)$ ve $h \in H$ olsun. O zaman $[h, x] \in H$'dir ve $H$ değişmelidir, dolayısıyla $(\operatorname{ad} h)^2x = [h, [h, x]] = 0$'dır. $\operatorname{ad} h$ operatörü köşegenleştirilebilirdir, dolayısıyla $\ker(\operatorname{ad} h)^2 = \ker \operatorname{ad} h$ ve $[h, x] = 0$'dır. Bu her $h \in H$ için geçerlidir, dolayısıyla @thm:rtsp-centralizer gereğince $x \in C_L(H) = H$'dir. Son iddia @lem:rtsp-toral-exists ile çıkar.
:::

::: example ex:rtsp-cartan-tests (Üç test)
1. İzi $0$ olan köşegen matrisler, $n \geq 2$ için $\mathfrak{sl}_n$'nin bir Cartan alt cebirini oluşturur. Her köşegen $h$ için $[h, x]$'in köşegen olduğu bir $x$ matrisi için, $i \neq j$ ve böyle bütün $h$'ler için $(h_i - h_j)x_{ij} = 0$'dır, dolayısıyla $x_{ij} = 0$'dır.
2. $\mathfrak{sl}_2$'de $\mathbb{C}e$ doğrusu nilpotenttir, ama $[h, e] = 2e$'dir. Demek ki normalleyeni $h$'yi içerir. $[f, e] = -h$, $\mathbb{C}e$'nin içinde olmadığından normalleyen $\mathbb{C}e \oplus \mathbb{C}h$'dir. Demek ki $\mathbb{C}e$ bir Cartan alt cebiri değildir.
3. $L$, $[p, q] = z$ olan ve $z$'nin merkezî olduğu [[heisenberg-lie-algebra|Heisenberg cebiri]] olsun. $L$ nilpotenttir ve kendi normalleyenine eşittir, dolayısıyla $L$ kendisinin bir Cartan alt cebiridir. Başka Cartan alt cebiri yoktur. $K \neq L$ bir alt cebir olsun. $z \notin K$ ise $[z, K] = 0$, $z \in N_L(K)$ olduğunu gösterir. $z \in K$ ise $[L, K] \subseteq \mathbb{C}z \subseteq K$ ve $N_L(K) = L$'dir. Her iki durumda da $N_L(K) \neq K$'dir.
:::

Üçüncü örnek, bir Cartan alt cebirinin genel olarak değişmeli olmayabileceğini gösterir. Yarı basit bir cebirde her Cartan alt cebiri maksimal bir toral alt cebirdir. Bu, bir sonraki teoremin sonuçlarından biridir.

## $H$'nin seçimi

$L$'nin iki maksimal toral alt cebiri birbirinden farklı olabilir. $\mathfrak{sl}_2$'de $\mathbb{C}h$ ve $\mathbb{C}(e + f)$ doğrularının ikisi de maksimaldir. Seçim, bundan sonrası için önemli midir? Yanıt, Chevalley'in bir teoremidir. Onu ispatsız ifade ederiz. Teoremdeki çarpımlar $L$'nin otomorfizmalarıdır: $\operatorname{ad} x$ nilpotent ise $\exp(\operatorname{ad} x)$, $L$'nin bir otomorfizmasıdır. Gerçekten, $D = \operatorname{ad} x$ bir türetmedir, dolayısıyla $\frac{D^n}{n!}[y, z] = \sum_{i + j = n} [\frac{D^i}{i!}y, \frac{D^j}{j!}z]$'dir. $D$ nilpotent olduğundan $n$ üzerinden toplamlar sonludur ve $\exp(-D)$, $\exp D$'nin tersidir.

::: theorem thm:rtsp-conjugacy (Chevalley eşleniklik teoremi, ispatsız) {lean="none: Mathlib has no conjugacy theorem for Cartan subalgebras"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $K$ ve $K'$ de $L$'nin Cartan alt cebirleri olsun. O zaman, $g = \exp(\operatorname{ad} x_1) \cdots \exp(\operatorname{ad} x_r)$ otomorfizması $g(K) = K'$ eşitliğini sağlayacak biçimde ad-nilpotent $x_1, \dots, x_r \in L$ elemanları vardır.
:::

Bir ispat [@humphreys1972, Kısım 16] içindedir; orada karakteristiği $0$ olan cebirsel kapalı bir cisim üzerindeki bütün Lie cebirleri ele alınır. İki sonucu yol göstersin diye kullanırız; bu bölümün hiçbir ispatı bunlara dayanmaz.

- $L$'nin her Cartan alt cebiri maksimal bir toral alt cebirdir, çünkü bir $g$ onu böyle bir alt cebire götürür. Demek ki boyutu yalnızca $L$'ye bağlıdır. Bu sayıya $L$'nin rankı[yarı basit Lie cebirinin rankı]{.idx} denir.
- $K$'den ve $K'$'den bulduğumuz fonksiyonlar, $K^*$'dan $(K')^*$'a giden $\lambda \mapsto \lambda \circ g^{-1}$ doğrusal dönüşümü altında birbirine karşılık gelir.

$\mathfrak{sl}_n$ için iki olgunun da doğrusal cebirle bir ispatı vardır (@exr:rtsp-sln-conjugate).

::: check chk:rtsp-cartan
1. @thm:rtsp-centralizer ispatının hangi adımları $\mathfrak{sl}_3$'te $\operatorname{diag}(1, 1, -2)$'nin gerdiği $H$ doğrusu için geçersizdir?
2. $L$'nin tabanı $x, y$ ve $[x, y] = y$ olsun. $\mathbb{C}x$ bir Cartan alt cebiri midir? $\mathbb{C}y$ öyle midir?
3. $\mathfrak{sl}_3$'te $\alpha = \varepsilon_2 - \varepsilon_3$ için $t_\alpha$'yı bulun ve $\alpha(t_\alpha)$'yı hesaplayın.
:::
