---
title: "Kestirimlerden çözümlere"
source: content/N11-elliptic-equations/06-schauder-estimates/07-esc-continuity.md
source_hash: "c1eb5fe9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir operatörden ötekine yürümek

@thm:esc-global birinin bize verdiği bir çözümden söz eder. Böyle bir sınıra ***a priori* kestirim** (a priori estimate) denir: bir çözümün var olduğunu bilmeden önce ispatlanır. Şimdi çözümü kestirimin kendisinin ürettiğini gösteriyoruz. Fikir, $L$ operatörünü çözebildiğimiz bir operatöre bağlamak ve aralarındaki doğru parçası boyunca, uzunluğu sabit tutulan adımlarla yürümektir. Kestirim, hiçbir adımın bir öncekinden daha kısa olması gerekmediğini söyler.

::: theorem thm:esc-continuity (Süreklilik yöntemi)
$X$ bir Banach uzayı, $Y$ bir normlu uzay ve $L_0, L_1 \colon X \to Y$ sınırlı doğrusal dönüşümler olsun. $t \in [0, 1]$ için $L_t = (1 - t) L_0 + t L_1$ olsun. Şunu sağlayan bir $K$ sabitinin var olduğunu varsayın:
$$ \lVert x \rVert_X \le K \lVert L_t x \rVert_Y \qquad \text{şunların hepsi için: } x \in X \text{ ve bütün } t \in [0, 1] . $$ {#eq:esc-uniform}
$L_0$, $X$'i $Y$'nin üzerine gönderiyorsa her $L_t$, $X$'ten $Y$'ye birebir ve örtendir ve $\lVert L_t^{-1} \rVert \le K$'dir.
:::

::: proof
@eq:esc-uniform gereğince her $L_t$ birebirdir. Bir $s$ için $L_s$'nin örten olduğunu varsayın. O zaman $T = L_s^{-1}$ vardır ve $\lVert T \rVert \le K$'dir. $L_t = L_s + (t - s)(L_1 - L_0)$ olduğundan $L_t x = y$ denklemi şuna denktir:
$$ x - (t - s) \, T (L_0 - L_1) \, x = T y . $$ {#eq:esc-step}
$\delta = \frac{1}{2K (\lVert L_0 \rVert + \lVert L_1 \rVert)}$ olsun. $|t - s| \le \delta$ için $X$ üzerindeki $(t - s) \, T (L_0 - L_1)$ operatörünün normu en çok $\frac12$'dir. @prop:cmap-neumann gereğince her $y$ için bir $x \in X$ çözümü vardır. Demek ki $L_t$ de örtendir. $\delta$ sayısı $s$'ye bağlı değildir. $s = 0$'dan başlayarak en çok $\frac1\delta + 1$ adımdan sonra $t = 1$'e ulaşırız.
:::

Buna **süreklilik yöntemi** (method of continuity) denir. İspat aynı zamanda bir algoritmadır ve @sec:esc-computing onu çalıştırır. @fig:esc-continuity yürüyüşün vardığı bir aileyi ve varmadığı bir aileyi gösteriyor.

::: figure fig:esc-continuity {fig=n11-esc-continuity width=0.9}
Sınır değerleri sıfır olmak üzere $(0, 1)$ üzerindeki iki aile için, maksimum normunda, $L_t^{-1}$'in normu. (a) $L_t u = -(1 - t) u'' - t (1 + x) u''$: norm sınırlı kalır ve uzunluğu $\frac16$ olan adımlar $0$'dan $1$'e götürür (eksen üzerindeki noktalar). (b) $L_t u = -u'' - 20 t u$: norm $t = \pi^2 / 20$'de sonsuza gider ve ispatın izin verdiği adımlar giderek kısalır.
:::

::: example ex:esc-walk-stops (Varmayan bir yürüyüş)
$(0, 1)$ üzerinde, sınır değerleri sıfır olmak üzere, $L_0 u = -u''$ ve $L_1 u = -u'' - 20 u$ olsun. İkisi de birebir ve örtendir, çünkü $20$, $k^2 \pi^2$ sayılarından biri değildir. Ama $L_t u = -u'' - 20 t u$'dur ve $t = \frac{\pi^2}{20} \approx 0.4935$ için $\sin \pi x$ fonksiyonu $L_t u = 0$'ın bir çözümüdür. Demek ki hiçbir $K$ sabiti yoktur ve yöntem bu noktayı geçemez. Bitiş noktasında sorun yoktur, ama yolda vardır. Kestirime bütün aile için ihtiyacımız vardır.
:::

## Hölder uzaylarında Dirichlet problemi

::: theorem thm:esc-solvability (Hölder uzaylarında çözülebilirlik)
$U$ sınırlı ve sınırı $C^\infty$ sınıfından olsun ve $c \ge 0$ olmak üzere $L$'nin $U$ üzerindeki sınırları $a_0$, $\Lambda$ olsun. Bütün $f \in C^{0,\gamma}(\bar U)$ ve $G \in C^{2,\gamma}(\bar U)$ için, $U$'da $Lu = f$ ve $\partial U$ üzerinde $u = G$ olan yalnız bir $u \in C^{2,\gamma}(\bar U)$ vardır. Bu çözüm şunu sağlar:
$$ \lVert u \rVert_{C^{2,\gamma}(\bar U)} \le C \big( \lVert f \rVert_{C^{0,\gamma}(\bar U)} + \lVert G \rVert_{C^{2,\gamma}(\bar U)} \big) , $$ {#eq:esc-solvability}
burada $C$ yalnızca $U$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır.
:::

::: proof
Kestirim @thm:esc-global teoremidir ve tekliği verir. Varlık için $u - G$'yi ararız, dolayısıyla $G = 0$ olsun. $X$, $\partial U$ üzerinde $u = 0$ olan $u \in C^{2,\gamma}(\bar U)$'ların kümesi olsun. Bu, kapalı bir alt uzaydır, dolayısıyla @prop:esc-rules gereğince bir Banach uzayıdır. $Y = C^{0,\gamma}(\bar U)$, $L_0 = -\Delta$ ve $L_1 = L$ olsun.

*Kestirim.* $L_t$ operatörünün $U$ üzerindeki sınırları $\min(a_0, 1)$ ve $\max(\Lambda, 1)$'dir ve son katsayısı $tc \ge 0$'dır. $G = 0$ ile @thm:esc-global gereğince @eq:esc-uniform koşulu, bütün $t$'ler için aynı $K$ sabitiyle sağlanır. $X$'ten $Y$'ye $L_0$ ve $L_1$ dönüşümleri @prop:esc-rules gereğince sınırlıdır.

*Laplace operatörü örtendir.* $f \in Y$ olsun. $\pm \sup |f|$ yüksekliklerinde kesilen $\inf_{y \in U} \big( f(y) + [f]_\gamma |x - y|^\gamma \big)$ fonksiyonu $f$'yi, supremumu ve yarı normu aynı kalacak biçimde, $\mathbb{R}^n$'ye genişletir. $f_j$'ler genişletmenin yumuşatılmışları olsun. Ötelenmişlerin bir ortalaması supremumu da yarı normu da büyütmez, dolayısıyla $\lVert f_j \rVert_Y \le \lVert f \rVert_Y$'dir ve $f_j \to f$ yakınsaması düzgündür. @cor:edq-classical gereğince $U$'da $-\Delta u_j = f_j$ ve $\partial U$ üzerinde $u_j = 0$ olan $u_j \in C^\infty(\bar U)$'lar vardır. Kestirim $\lVert u_j \rVert_X \le K \lVert f \rVert_Y$ verir. @prop:esc-compact gereğince bir alt dizi $C^2(\bar U)$'da bir $u$ fonksiyonuna yakınsar. O zaman $-\Delta u = f$'dir ve $\partial U$ üzerinde $u = 0$'dır ve @prop:esc-rules önermesinin 4. maddesi gereğince $u \in C^{2,\gamma}(\bar U)$'dır.

Şimdi @thm:esc-continuity, $L$'nin $X$'i $Y$'nin üzerine gönderdiğini söyler.
:::

Kitabın iki parçası burada buluşur. Enerji yöntemi Laplace denklemini pürüzsüz verilerle çözdü, kestirim çözümü Hölder sürekli verilere taşıdı ve yürüyüş onu değişken katsayılara taşıdı. $L$ operatörü diverjans biçiminde değildir ve katsayılarının türevleri olması gerekmez, dolayısıyla enerji yöntemi bu problemi doğrudan çözemezdi.

$C^{2,\gamma}$ sınıfından bir sınır yeter. $U$'ya, haritalarındaki sabitler aynı olan pürüzsüz bölgelerle yaklaşılır ve @prop:esc-compact ile limite geçilir; ayrıntıları Gilbarg ve Trudinger [@gilbargtrudinger2001, Bölüm 6] verir. $c$'nin işareti olmadan teklik bozulabilir. O zaman Bölüm 3'teki alternatifin aynısı geçerlidir.

::: corollary cor:esc-fredholm (Hölder uzaylarında Fredholm alternatifi)
$U$ ve $L$, @thm:esc-solvability teoremindeki gibi, ama $c \ge 0$ koşulu olmadan olsun. Ya $U$'da $Lu = f$, $\partial U$ üzerinde $u = G$ probleminin, bütün $f \in C^{0,\gamma}(\bar U)$ ve $G \in C^{2,\gamma}(\bar U)$ için yalnız bir $u \in C^{2,\gamma}(\bar U)$ çözümü vardır ya da $f = 0$ ve $G = 0$ olan problemin $0$ olmayan bir çözümü vardır. Verileri sıfır olan problemin çözümleri sonlu boyutlu bir uzay oluşturur.
:::

İspat @exr:esc-fredholm alıştırmasıdır. $c$'ye bir sabit ekler ve tersin kompakt olduğunu kullanır.

::: check chk:esc-continuity
1. @thm:esc-continuity teoreminin ispatı $X$'in tam olduğunu nerede kullanır?
2. $Y$'nin tam olduğunu varsaymamız gerekir mi? Bunun varsayımlardan çıktığını gösterin.
3. @ex:esc-walk-stops örneğinde $L_0$'dan $L_1$'e başka bir aile seçin, örneğin karmaşık sayılar üzerinden. Yürüyüş başarılı olabilir mi?
4. $c \ge 0$ koşulu $L$ için sağlanır. Neden her $L_t$ için sağlanır?
:::
