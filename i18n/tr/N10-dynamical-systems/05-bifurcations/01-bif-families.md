---
title: Dönüşüm ve akış aileleri
source: content/N10-dynamical-systems/05-bifurcations/01-bif-families.md
source_hash: "c61a184e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir modelin parametreleri vardır: bir büyüme hızı, bir zorlama genliği, bir bağlaşım sabiti. Bu yüzden incelenen nesne, $x \mapsto f(x, \mu)$ dönüşümlerinin ya da $x' = f(x, \mu)$ vektör alanlarının bir ailesidir. Burada $f$, $\mathbb{R}^n \times \mathbb{R}$ içindeki bir açık kümede tanımlıdır ve iki değişkende birlikte $C^k$ sınıfındadır. Ayrıca $f_\mu = f(\cdot, \mu)$ yazarız. Bu kısım, çatallanmaların yalnızca bir sabit noktanın hiperbolik olmadığı yerlerde olabileceğini gösterir. Sonra N4'teki çatallanmaları hatırlatır ve transkritik çatallanmayı ekler.

## Hiperbolik sabit noktalar çatallanmaz

N4'te doğru üzerindeki bir denklemin çatallanma değeri, denge noktalarının sayısının ya da türlerinin değiştiği bir parametre değeriydi (@def:foe-bifurcation). Bu sözcüğü, $\mathbb{R}^n$ içindeki dönüşümler ve akışlar için, bir $p_0$ noktasının yakınında aynı anlamda kullanırız. Eğer $\mu$, $\mu_0$'a istenildiği kadar yakınken $f_\mu$'nün $p_0$ yakınındaki portresi $f_{\mu_0}$'ınkinden farklıysa, $\mu_0$ sayısı $p_0$'da bir çatallanma değeridir. “Aynı portre” ifadesini @sec:bif-normal-forms kesinleştirir.

::: proposition prop:bif-hyperbolic (Hiperbolik sabit noktalar bir ailede korunur)
$f(x, \mu)$, $(p_0, \mu_0)$ yakınında $C^1$ olsun ve $p_0$, $f_{\mu_0}$'ın hiperbolik bir sabit noktası olsun. $p_0$'ın bir $V$ komşuluğu, $\mu_0$'ın bir $I$ komşuluğu ve $p(\mu_0) = p_0$ olan bir $C^1$ eğrisi $p \colon I \to V$ vardır öyle ki her $\mu \in I$ için:

1. $p(\mu)$, $f_\mu$'nün $V$ içindeki tek sabit noktasıdır;
2. $p(\mu)$ hiperboliktir ve $D_x f_\mu(p(\mu))$'nün birim çemberin içinde kalan özdeğerlerinin sayısı $D_x f_{\mu_0}(p_0)$'ınkiyle aynıdır;
3. $f_\mu$'nün $p(\mu)$ yakınındaki hâli, $f_{\mu_0}$'ın $p_0$ yakınındaki hâliyle topolojik eşleniktir.
:::

::: proof
$B$, @thm:sst-persistence içindeki gibi $p_0$ merkezli kapalı bir yuvar olsun. $D_x f$, $B \times [\mu_0 - 1, \mu_0 + 1]$ kompakt kümesinde düzgün süreklidir. Bu yüzden $\mu \to \mu_0$ iken $B$ üzerinde $d_1(f_{\mu_0}, f_\mu) \to 0$ olur. Böylece $\mu$, $\mu_0$'a yakınken @thm:sst-persistence 1 ve 2'yi verir. Eğri, @eq:sst-branch içindeki gibi kapalı fonksiyon teoremiyle $C^1$ sınıfındadır.

3 için $A = D_x f_{\mu_0}(p_0)$ ve $A_\mu = D_x f_\mu(p(\mu))$ olsun. @thm:hgr-hartman-grobman gereğince $f_\mu$'nün $p(\mu)$ yakınındaki hâli $A_\mu$'nün $0$ yakınındaki hâliyle, $f_{\mu_0}$'ın $p_0$ yakınındaki hâli de $A$'nın $0$ yakınındaki hâliyle eşleniktir. Geriye $A_\mu$'yü $0$ yakınında $A$'ya eşlenik kılmak kalır. $F(x) = (A_\mu - A)x$ olsun ve onu @prop:hgr-cutoff içindeki gibi kesin. Kesilmiş $\tilde F$ sınırlıdır, $0$ yakınında $F$ ile aynıdır ve Lipschitz sabiti en çok $\lVert A_\mu - A \rVert$'nin sabit bir katıdır; bu norm $0$'a yakınsar. İki bozunum olarak $0$ ve $\tilde F$ alınırsa @lem:hgr-unique, $h \circ A = (A + \tilde F) \circ h$ olan bir $h$ homeomorfizmasının var olduğunu verir. İki dönüşümün de tek sabit noktası $0$'dır, bu yüzden $h(0) = 0$ olur. $0$ yakınında $A + \tilde F$ dönüşümü $A_\mu$'dür. Üç eşleniklik bileşkelenirse 3 elde edilir.
:::

Demek ki $p_0$'da bir çatallanma için hiperbolik olmayan bir sabit nokta gerekir: bir çarpan birim çember üzerinde yer alır. Bir akışın denge noktası için, sanal eksen üzerinde bir özdeğer gerekir. Akışın birim zaman dönüşümü, $\lambda$ özdeğerleri için $e^\lambda$ çarpanlarına sahiptir (@prop:hgr-time-one), bu yüzden iki koşul örtüşür: $\lambda = 0$ çarpan $1$'i, $\lambda = \pm i\omega$ ise $e^{\pm i\omega}$'yı verir. Tek parametreli bir ailede genellikle her seferinde bir gerçek çarpan ya da bir karmaşık çift çembere ulaşır. Bu bölümün durumları buradan çıkar.

- $1$ çarpanı ya da bir akışın $0$ özdeğeri: katlanma (@sec:bif-saddle-node) ve ailenin her $\mu$ için bir sabit noktası varsa aşağıdaki transkritik çatallanma.
- $-1$ çarpanı: flip (@sec:bif-flip). Akışların bir denge noktasında karşılığı yoktur, çünkü gerçek $\lambda$ için $e^\lambda \ne -1$'dir.
- Birim çember üzerinde bir karmaşık çift: Neimark-Sacker çatallanması (@sec:bif-neimark-sacker). Akışlarda sanal eksen üzerindeki bir çift Hopf çatallanmasını verir (@sec:bif-hopf).

## N4'teki çatallanmalar

N4, doğru üzerinde iki çatallanma buldu. $y' = r + y^2$ denkleminin eyer-düğüm çatallanmasında (@eq:foe-saddle-node) iki denge noktası birleşip yok olur ve @prop:foe-saddle-node, $f = f_y = 0$, $f_{yy} \ne 0$, $f_r \ne 0$ testini verir. $y' = ry - y^3$ denkleminin dirgen çatallanmasında (@eq:foe-pitchfork) bir simetri, $0$'ı her $r$ için denge noktası olarak tutar ve ondan iki yeni denge noktası ayrılır. @fig:bif-opening içindeki (a) ve (c) panelleri bunları bu bölümün gösterimiyle çizer. @sec:bif-saddle-node, eyer-düğüm testini dönüşümler için ispatlar; dirgen için test @exr:bif-pitchfork-theorem alıştırmasındadır.

## Transkritik çatallanma

Birçok ailenin parametreyle yer değiştirmeyen bir sabit noktası vardır. Bir nüfus modelinde $0$ durumu, yani yok oluş, her büyüme hızı için bir denge noktasıdır. O zaman $x = 0$ boyunca $f_\mu = 0$ olduğundan katlanma testi sağlanmaz. En basit örnek şudur:
$$ x' = \mu x - x^2 . $$ {#eq:bif-transcritical}
Denge noktaları $0$ ve $\mu$'dür; özdeğerleri $f_x(0, \mu) = \mu$ ve $f_x(\mu, \mu) = \mu - 2\mu = -\mu$'dür. $\mu < 0$ için $0$ denge noktası çekendir, $\mu$ ise itendir. $\mu > 0$ için durum tersidir. İki dal $\mu = 0$'da kesişir ve kararlılıklarını değiş tokuş eder (@fig:bif-transcritical).

::: figure fig:bif-transcritical {fig=n10-bif-transcritical width=0.62}
$x' = \mu x - x^2$ denkleminin $(\mu, x)$-düzlemindeki transkritik çatallanması. Denge noktaları $x = 0$ ve $x = \mu$ doğruları üzerindedir. Çeken kısımlar düz (vurgulu), iten kısımlar kesik çizgilidir. Düşey oklar, her $\mu$ için faz doğrusu üzerindeki akışın yönünü gösterir. $\mu = 0$'da iki dal kesişir ve kararlılıklarını değiş tokuş eder.
:::

::: definition def:bif-transcritical (Transkritik çatallanma)
$f(x, \mu)$, $\mathbb{R}$ üzerinde bir $C^2$ ailesi olsun ve $0$'a yakın her $\mu$ için $f(0, \mu) = 0$ olsun. $x' = f(x, \mu)$ akışlar ailesi, şu koşullar sağlanıyorsa $(0, 0)$'da bir **transkritik çatallanma** (transcritical bifurcation) gösterir:
$$ f_x(0, 0) = 0 , \qquad f_{x\mu}(0, 0) \ne 0 , \qquad f_{xx}(0, 0) \ne 0 . $$ {#eq:bif-transcritical-test}
$x \mapsto f(x, \mu)$ dönüşümler ailesi, $f_x(0, 0) = 0$ yerine $f_x(0, 0) = 1$ olmak üzere aynı koşullar sağlanıyorsa $(0, 0)$'da bir transkritik çatallanma gösterir.
:::

::: proposition prop:bif-transcritical (Kararlılığın değiş tokuşu)
$x' = f(x, \mu)$ akışlar ailesi $(0, 0)$'da bir transkritik çatallanma göstersin. $(0, 0)$ yakınında denge noktaları, $x = 0$ noktaları ve bir $x = q(\mu)$ $C^1$ eğrisinin noktalarıdır; bu eğri için şu eşitlikler geçerlidir:
$$ q(0) = 0 , \qquad q'(0) = -\frac{2 f_{x\mu}(0, 0)}{f_{xx}(0, 0)} . $$
Bunların özdeğerleri şunlardır:
$$ f_x(0, \mu) = f_{x\mu}(0, 0) \, \mu + o(\mu) , \qquad f_x(q(\mu), \mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) , $$
bu yüzden küçük $\mu \ne 0$ için ikisinden biri çeker, öbürü iter ve $\mu$, $0$'ı geçerken rollerini değiş tokuş ederler. Dönüşümler ailesi için de aynısı geçerlidir; çarpanlar $1 + f_{x\mu}(0, 0)\mu + o(\mu)$ ve $1 - f_{x\mu}(0, 0)\mu + o(\mu)$'dür.
:::

::: proof
$f(x, \mu) = x \, g(x, \mu)$ yazın; burada $g$ şudur:
$$ g(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds , $$
bu yazım $f(0, \mu) = 0$ olduğundan geçerlidir. $g$ fonksiyonu $C^1$ sınıfındadır ve $g(0, \mu) = f_x(0, \mu)$, $g_x(0, 0) = \frac12 f_{xx}(0, 0)$, $g_\mu(0, 0) = f_{x\mu}(0, 0)$ olur. $f$'nin sıfırları, $x = 0$ ve $g$'nin sıfırlarıdır. $g(0, 0) = 0$ ve $g_x(0, 0) \ne 0$ olduğundan @thm:bder-implicit-function, $g$'nin $(0, 0)$ yakınındaki sıfırlarını $x = q(\mu)$ biçiminde bir $C^1$ eğrisi olarak verir ve $q'(0) = -g_\mu(0, 0)/g_x(0, 0)$ olur; bu, belirtilen değerdir. $x = 0$ noktasında özdeğer $g(0, \mu) = f_{x\mu}(0, 0)\mu + o(\mu)$'dür. $x = q(\mu)$ noktasında $g = 0$ olduğundan şu bulunur:
$$ f_x = g + x g_x = q(\mu) \, g_x(q(\mu), \mu) = -\frac{2 f_{x\mu}(0, 0) \, \mu}{f_{xx}(0, 0)} \cdot \frac{f_{xx}(0, 0)}{2} + o(\mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) . $$
Bir dönüşüm için bunu $f(x, \mu) - x$ ifadesine uygulayın: bu ifadenin denge noktaları $f_\mu$'nün sabit noktalarıdır ve türevi $f_x - 1$'dir. Bir sabit nokta, çarpanı $(-1, 1)$ aralığındaysa çeker, $1$'i aşıyorsa iter (@thm:orb-attracting, @prop:orb-repelling).
:::

::: example ex:bif-logistic-transcritical (Lojistik dönüşüm, $\mu = 1$'de)
$f(x, \mu) = \mu x(1 - x)$ için $f(0, \mu) = 0$, $f_x(0, 1) = 1$, $f_{x\mu}(0, 1) = 1$ ve $f_{xx} = -2\mu = -2$ olur. Yani lojistik aile, $\mu$ yerine $\mu - 1$ parametresiyle $\mu = 1$'de bir transkritik çatallanma gösterir. İkinci dal $q(\mu) = 1 - 1/\mu$'dür ve $q'(1) = 1 = -2 \cdot 1/(-2)$ olur. Burada çarpanlar, $0$'da tam olarak $\mu = 1 + (\mu - 1)$ ve $q(\mu)$'da $2 - \mu = 1 - (\mu - 1)$'dir. $\mu < 1$ için $0$ sabit noktası çeker, ikinci sabit nokta negatiftir ve iter. $\mu$, $1$'in biraz üstündeyken roller yer değiştirir.
:::

::: check chk:bif-families
1. $x \mapsto \frac12 x + \mu x^2$ dönüşümünün $0$ sabit noktası, $\mu = 0$'da neden çatallanamaz?
2. @eq:bif-transcritical denkleminin birim zaman dönüşümünün sabit noktalarının çarpanlarını $\mu = 0.1$ için bulun.
3. $x \mapsto \mu \sin x$ dönüşümü $(0, 1)$'de bir transkritik çatallanma gösterir mi? @def:bif-transcritical içindeki hangi koşul sağlanmaz?
:::
