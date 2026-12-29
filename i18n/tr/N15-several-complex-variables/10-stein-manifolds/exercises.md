---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/10-stein-manifolds/exercises.md
source_hash: "e2b23c48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:stei-six {level=1}
Bu manifoldlardan hangileri Stein manifoldudur?

1. $\mathbb{C}^2 \setminus \{zw = 0\}$
2. $\{x \in \mathbb{C}^2 : 1 < |x| < 2\}$ kabuğu
3. $\{(z, w) \in \mathbb{C}^2 : z^2 + w^2 = 1\}$
4. $\Lambda$, $1$ ve $i$ ile üretilmek üzere, $\mathbb{C} \times (\mathbb{C}/\Lambda)$
5. $\mathbb{P}^2 \setminus \{z_0 = 0\}$
6. bir noktası çıkarılmış $\mathbb{P}^2$
:::

::: exercise exr:stei-graph {level=1}
$X$ bir Stein manifoldu ve $g \in \mathcal{O}(X)$ olsun. $Y = \{(x, t) \in X \times \mathbb{C} : t \, g(x) = 1\}$'in $X \times \mathbb{C}$'nin kapalı bir altmanifoldu olduğunu gösterin. Buradan $X \setminus \{g = 0\}$'ın bir Stein manifoldu olduğu sonucuna varın.
:::

::: exercise exr:stei-punctured-hull {level=1}
$X = \mathbb{C}^2 \setminus \{0\}$ olsun. Her $f \in \mathcal{O}(X)$'in bir tam fonksiyonun kısıtlaması olduğunu gösterin. $K$ birim küresinin $\hat K_X$ örtüsünü bulun. @def:stei-stein tanımındaki üç özellikten hangileri $X$'te vardır?
:::

::: exercise exr:stei-annulus-class {level=1}
$R = \{z \in \mathbb{C} : 1 < |z| < 2\}$ olsun.

1. $H^1(R, \mathcal{O})$ ve $H^1(R, \mathbb{C})$'yi bulun.
2. $U$, negatif gerçek sayıları çıkarılmış $R$, $V$ de pozitif olanları çıkarılmış $R$ olsun. $U \cap V$'nin üst yarısında $g = 0$, alt yarısında $g = 1$ olsun. $g = a - b$ olan $a \in \mathcal{O}(U)$ ve $b \in \mathcal{O}(V)$'yi bulun. Bu özelliği taşıyan sabit fonksiyonlar var mıdır?
:::

::: exercise exr:stei-line-times {level=2}
$X = \mathbb{C} \times \mathbb{P}^1$ olsun. Bütün $q \ge 1$'ler için $H^q(X, \mathcal{O}) = 0$ olduğu hâlde $X$'in bir Stein manifoldu olmadığını gösterin. $\mathcal{O}(X)$'i ve $X$ üzerinde $H^1(X, \mathcal{I}) \ne 0$ olan koherent bir $\mathcal{I}$ ideal demetini bulun.
:::

::: exercise exr:stei-hypersurface {level=2}
$q$, $z_0, \dots, z_n$'ye göre derecesi $d \ge 1$ olan homojen bir polinom ve $q \ne 0$ olsun. $\mathbb{P}^n \setminus \{q = 0\}$'ın bir Stein manifoldu olduğunu gösterin.
:::

::: exercise exr:stei-taylor {level=2}
$D$, bir $X$ Stein manifoldunda kapalı ayrık bir küme olsun. Her $x \in D$ için $x$ çevresinde bir harita, bir $m_x \ge 0$ sayısı ve koordinatlara göre derecesi en çok $m_x$ olan bir $p_x$ polinomu verilsin. Her $x \in D$ için $x$'teki $m_x$ dereceli Taylor polinomu $p_x$ olan bir $f \in \mathcal{O}(X)$ bulunduğunu gösterin.
:::

::: exercise exr:stei-hypersurfaces {level=2}
1. $\mathbb{C}^n$ üzerindeki her holomorf doğru demetinin aşikâr olduğunu gösterin.
2. $A \subseteq \mathbb{C}^n$, $\mathcal{I}_A$ ideal demeti her noktanın yakınında bir fonksiyonla üretilen kapalı analitik bir küme olsun. Tek başına $\mathcal{I}_A$'yı bütün noktalarda üreten bir $f \in \mathcal{O}(\mathbb{C}^n)$ olduğunu gösterin.
3. $(\mathbb{C} \setminus \{0\})^2$ üzerindeki doğru demetlerinin $\mathbb{Z}$'ye izomorf bir grup oluşturduğunu gösterin.
:::

::: exercise exr:stei-line-bundle {level=2}
$\Omega = \mathbb{C}^2 \setminus \{0\}$, açık örtüsü de $U = \{z \ne 0\}$, $V = \{w \ne 0\}$ olsun. $U \times \mathbb{C}$ ile $V \times \mathbb{C}$'yi, $U \cap V$ üzerindeki $g = e^{1/(zw)}$ fonksiyonuyla bir $L$ doğru demetine yapıştırın.

1. $L$'nin sürekli demet olarak aşikâr olduğunu gösterin.
2. $L$'nin holomorf demet olarak aşikâr olmadığını gösterin.
:::

::: exercise exr:stei-intersection {level=2}
$U$ ve $V$ bir karmaşık manifoldun açık alt kümeleri olsun. $U$ ve $V$ Stein manifolduysa $U \cap V$'nin de bir Stein manifoldu olduğunu gösterin.
:::

::: exercise exr:stei-compact-set {level=2}
Bir Stein manifoldundaki kompakt bir analitik kümenin sonlu olduğunu gösterin.
:::

::: exercise exr:stei-iteration {level=2 compute=true}
Birim çember üzerinde $M(z) = \begin{pmatrix} 1 & z/4 \\ z/4 & 1 + 1/(4z) \end{pmatrix}$ olsun ve @ex:stei-annulus içindeki gibi ayırın.

1. $|M - I|$'nın en büyük değerinin $\frac{1 + \sqrt 5}{8}$ olduğunu ve $|M_1 - I| \le \frac19$ olduğunu gösterin.
2. $k = 0, 1, 2, 3$ için hataları bir programla hesaplayın.
3. $50$ ondalık basamakla $k = 4$ için $6.64 \cdot 10^{-21}$ hatasını elde ederiz. $53$ bitlik olağan kayan noktalı sayılarla çalışan bir program bunu gösterebilir mi?
:::

::: exercise exr:stei-lean {level=2 lean=true}
Kompakt ve bağlantılı bir karmaşık manifold üzerindeki holomorf bir fonksiyonun sabit olduğunu Lean'de ispatlayın. `MDifferentiable.apply_eq_of_compactSpace` ifadesini kullanın. Sonra holomorf fonksiyonları noktaları ayırıyorsa böyle bir manifoldun yalnızca bir noktası olduğunu ispatlayın.
:::

::: exercise exr:stei-quotient {level=3}
$h$, bağlantılı bir $X$ Stein manifoldu üzerinde meromorf bir fonksiyon olsun. Yani her noktanın yakınında, holomorf $f$ ve $g$ ile, $h = f/g$'dir; burada $g$ hiçbir boş olmayan açık küme üzerinde $0$ değildir. $F, G \in \mathcal{O}(X)$, $G \ne 0$ ile $h = F/G$ olduğunu gösterin. *İpucu:* $dh$'nin holomorf olduğu $d$ filizlerine bakın.
:::

::: exercise exr:stei-covering {level=3}
$\pi : Y \to X$, karmaşık manifoldların holomorf bir dönüşümü ve $r \ge 1$ olsun. $X$'in her noktasının, $\pi^{-1}(V)$, $r$ ayrık açık kümenin birleşimi olacak ve $\pi$ bunların her birini biholomorf olarak $V$ üzerine götürecek biçimde açık bir $V$ komşuluğu olsun. $X$ bir Stein manifoldu olsun.

1. $Y$'nin holomorf dışbükey olduğunu gösterin.
2. $\mathcal{G}(V) = \mathcal{O}(\pi^{-1}(V))$ olan $\mathcal{G}$ $\mathcal{O}_X$-modülleri demetinin koherent olduğunu gösterin.
3. $Y$'nin bir Stein manifoldu olduğunu gösterin.
:::

::: exercise exr:stei-top-degree {level=3}
$n \ge 2$ ve $\Omega = \mathbb{C}^n \setminus \{0\}$ olsun. $H^{n - 1}(\Omega, \mathcal{O})$'nun, $\nu_1, \dots, \nu_n \le -1$ olan bütün $\nu \in \mathbb{Z}^n$'ler üzerinden alınan ve $z_1 \cdots z_n \ne 0$ olan bütün $z$'ler için yakınsayan $\sum c_\nu z^\nu$ serilerinin uzayı olduğunu gösterin. $q \ge n$ için $H^q(\Omega, \mathcal{O})$ nedir?
:::

::: exercise exr:stei-surface-bundles {level=3}
$X$, $1$ boyutlu, bağlantılı ve kompakt olmayan bir karmaşık manifold olsun. @sec:stei-further kısmındaki teoremleri kullanın.

1. $X$ üzerindeki her holomorf vektör demetinin aşikâr olduğunu gösterin. Homotop dönüşümlerin sürekli bir vektör demetini izomorf demetlere geri çektiğini kullanabilirsiniz.
2. $D \subseteq X$ kapalı ve ayrık olsun ve $x \in D$ için $m_x \in \mathbb{Z}$ olsun. $X$ üzerinde, her $x \in D$'deki mertebesi $m_x$ olan ve başka sıfırı ve kutbu olmayan meromorf bir fonksiyon bulunduğunu gösterin.
:::

::: exercise exr:stei-vanishing-converse {level=4 source=abe2007}
$n \ge 2$ olsun ve $\Omega \subseteq \mathbb{C}^n$, $1 \le q \le n - 1$ için $H^q(\Omega, \mathcal{O}) = 0$ olan bir açık küme olsun. $\Omega$'nın bir holomorfluk bölgesi olduğunu gösterin.

1. $a \notin \Omega$ olsun. $\Omega$ üzerinde $\mathcal{K}_0 = \mathcal{O}, \mathcal{K}_1, \dots, \mathcal{K}_{n - 1} \cong \mathcal{O}$ demetlerini ve $0 \to \mathcal{K}_i \to \mathcal{O}^{N_i} \to \mathcal{K}_{i - 1} \to 0$ tam dizilerini bulun; burada $\mathcal{O}^{N_1} = \mathcal{O}^n \to \mathcal{O}$ dönüşümü $(f_j) \mapsto \sum_j (z_j - a_j)f_j$'dir.
2. Buradan $\sum_j (z_j - a_j)f_j = 1$'in bir $f_1, \dots, f_n \in \mathcal{O}(\Omega)$ çözümü olduğu sonucuna varın.
3. $\Omega$'nın bir holomorfluk bölgesi olmadığını varsayın ve $a$'yı @def:dhol-domain tanımındaki $V$ kümesinden seçin.
:::

## Konuşalım

- **Öğretin.** @fig:stei-problems içindeki üç problemin her birinin bir noktanın yakınında neden kolay olduğunu ve $H^1$'in neyi ölçtüğünü bir arkadaşınıza açıklayın.
- **Tartışın.** B teoremi engel olmadığını söyler. Kendi işinizde yerel çözümler nerede vardır ve global bir çözümü ne engeller?
- **Proje.** Bu bölümün programını, bir çember üzerinde, determinantının dolanım sayısı $0$'dan farklı olan matrislere genişletin. İki çarpanın arasına hangi matrisi koymalısınız?
