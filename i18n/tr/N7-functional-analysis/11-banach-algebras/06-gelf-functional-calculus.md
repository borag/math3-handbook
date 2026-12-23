---
title: "Sürekli fonksiyonel hesap"
source: content/N7-functional-analysis/11-banach-algebras/06-gelf-functional-calculus.md
source_hash: "3018aeae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normal bir $T$ matrisi, farklı $\lambda_j$ özdeğerleri ve özuzayları üzerine $P_j$ ortogonal izdüşümleriyle $\sum_j \lambda_j P_j$'dir (@thm:spec-complex). A2 bundan sonra özdeğerler üzerindeki her $f$ fonksiyonu için $f(T) = \sum_j f(\lambda_j) P_j$ diye tanımlar. Bu kısım $f(T)$'yi, bir $H \ne \{0\}$ Hilbert uzayı üzerindeki normal bir $T$ operatörü ve $\sigma(T)$ üzerindeki her sürekli $f$ fonksiyonu için tanımlar. Bu kısımda $\sigma(T)$, $B(H)$ içindeki spektrumdur ve $u(z) = z$ birim fonksiyondur.

## Bir alt cebirde spektrum

$\ell^1(\mathbb{N})$ ve $\ell^1(\mathbb{Z})$ içindeki $e_1$'de olduğu gibi, $T$'nin $C^*(T)$ içindeki spektrumu $B(H)$ içindeki spektrumundan büyük olabilirdi. C*-cebirleri için bu olmaz.

::: lemma lem:gelf-permanence (Bir C*-alt cebirinde spektrum)
$B$, $B(H)$'nin, $I$'yı ve her $T \in B$ ile birlikte $T^*$'ı içeren kapalı bir alt cebiri olsun. $b \in B$'nin $B(H)$ içinde bir tersi varsa $b^{-1} \in B$ olur. Demek ki $b$'nin $B$ içindeki spektrumu $\sigma(b)$'dir.
:::

::: proof
Önce $b$ öz-eşlenik olsun. $B$ bir C*-cebiridir, dolayısıyla @prop:gelf-self-adjoint-real gereğince $b$'nin $B$ içindeki spektrumu gerçektir. Demek ki $z_n = i / n$ noktalarının $B$ içinde $(z_n - b)^{-1}$ tersleri vardır. $n \to \infty$ iken bunlar, @prop:gelf-units-open önermesinin 3. maddesi gereğince, $B(H)$ içinde $(-b)^{-1}$'e yakınsar. $B$ kapalıdır, dolayısıyla $(-b)^{-1} \in B$ ve $b^{-1} \in B$ olur. Genel bir $b$ için $b^* b$ operatörü öz-eşleniktir ve $B(H)$ içinde bir tersi vardır, dolayısıyla $(b^* b)^{-1} \in B$ olur. O zaman $b^{-1} = (b^* b)^{-1} b^* \in B$ olur.
:::

::: lean lem:gelf-permanence
:::

## Teorem

::: theorem thm:gelf-functional-calculus (Sürekli fonksiyonel hesap)
$T \in B(H)$ normal olsun. $C(\sigma(T))$'den $B(H)$'ye, doğrusal ve çarpımsal olan ve aşağıdaki eşitlikleri sağlayan tek bir $f \mapsto f(T)$ dönüşümü vardır:
$$ \overline{f}(T) = f(T)^* , \qquad \lVert f(T) \rVert = \max_{z \in \sigma(T)} |f(z)| , \qquad 1(T) = I , \qquad u(T) = T . $$
Görüntü kümesi $C^*(T)$'dir. Bir $p(z) = \sum_{j, k} c_{j k} z^j \overline{z}^k$ polinomu için $p(T) = \sum_{j, k} c_{j k} T^j (T^*)^k$ olur.
:::

::: proof
$B = C^*(T)$ olsun. Bu, değişmeli bir C*-cebiridir ve @thm:gelf-naimark gereğince $\Gamma$ Gelfand dönüşümü, $B$'den $C(\Delta(B))$ üzerine normları, çarpımları ve involüsyonu koruyan birebir örten bir dönüşümdür. $\varphi \in \Delta(B)$ için $\Phi(\varphi) = \varphi(T)$ olsun. Bu, $T$'nin dönüşümüdür, dolayısıyla $\Phi$ süreklidir ve görüntü kümesi $T$'nin $B$ içindeki spektrumudur (@thm:gelf-transform). @lem:gelf-permanence gereğince bu görüntü kümesi $\sigma(T)$'dir. $\varphi(T) = \psi(T)$ ise @thm:gelf-naimark gereğince $\varphi(T^*) = \psi(T^*)$ olur. Demek ki $\varphi$ ile $\psi$, $T$ ve $T^*$'ın $B$ içinde yoğun olan polinomları üzerinde uyuşur ve $\varphi = \psi$ olur. @thm:tcpt-homeomorphism gereğince $\Phi$, $\Delta(B)$'den $\sigma(T)$ üzerine bir homeomorfizmadır.

$f(T) = \Gamma^{-1}(f \circ \Phi)$ diyelim. $f \mapsto f \circ \Phi$ dönüşümü, $C(\sigma(T))$'den $C(\Delta(B))$ üzerine normları, çarpımları ve karmaşık eşleniği koruyan birebir örten bir dönüşümdür. Demek ki $f \mapsto f(T)$, belirtilen bütün özellikleri taşır ve görüntü kümesi $B$'dir. $u \circ \Phi = \Gamma(T)$ olduğundan $u(T) = T$ olur ve $\overline{u}(T) = T^*$, $p(T)$'nin formülünü verir.

Bu özellikleri taşıyan iki dönüşüm, $z$ ve $\overline{z}$'nin her $p$ polinomu üzerinde uyuşur. Bu polinomlar $C(\sigma(T))$'nin, sabitleri içeren ve $u$'yu içerdiğinden noktaları ayıran öz-eşlenik bir alt cebirini oluşturur. @lem:gelf-complex-sw gereğince yoğundurlar. İki dönüşüm de normları korur, dolayısıyla $C(\sigma(T))$ üzerinde uyuşurlar.
:::

::: lean thm:gelf-functional-calculus
:::

$f \mapsto f(T)$ dönüşümüne, $T$ için **sürekli fonksiyonel hesap** (continuous functional calculus) denir. Yalnızca $z$'nin polinomu olan bir $p$ için $p(T)$, @prop:sptr-polynomial-mapping önermesindeki operatördür. Kompakt öz-eşlenik bir $T$ için Bölüm 10, $f(T)$'yi @eq:cst-function ile tanımladı. Bu dönüşüm doğrusal ve çarpımsaldır, çünkü $f(T) g(T)$ ile $(f g)(T)$ her $e_n$ üzerinde ve $\ker T$ üzerinde uyuşur. $1$'i $I$'ya ve $u$'yu $T$'ye gönderir ve $\lVert f(T) \rVert \le \max |f|$ eşitsizliğini sağlar. Demek ki polinomlar üzerinde bizimkiyle uyuşur ve o zaman @lem:gelf-complex-sw gereğince $C(\sigma(T))$ üzerinde de uyuşur.

::: proposition prop:gelf-spectral-mapping (Spektral dönüşüm)
$T \in B(H)$ normal ve $f \in C(\sigma(T))$ olsun.

1. $f(T)$ normaldir ve $\sigma(f(T)) = f(\sigma(T))$ olur.
2. Her $g \in C(f(\sigma(T)))$ için $(g \circ f)(T) = g(f(T))$ olur.
:::

::: proof
Madde 1 için, $f \overline{f} = \overline{f} f$ olduğundan $f(T)$, $f(T)^* = \overline{f}(T)$ ile değişmelidir. @lem:gelf-permanence gereğince $f(T)$'nin spektrumu, $C^*(T)$ içindeki spektrumudur. @thm:gelf-functional-calculus teoremindeki dönüşüm, $C(\sigma(T))$'den $C^*(T)$ üzerine bir cebir izomorfizmasıdır, dolayısıyla $z - f(T)$, ancak ve ancak $z - f$, $C(\sigma(T))$ içinde tersinir ise $C^*(T)$ içinde tersinirdir. Bu, ancak ve ancak $z - f$'nin sıfırı yoksa, yani $z \notin f(\sigma(T))$ ise geçerlidir.

Madde 2 için, sağ taraf, 1. madde gereğince spektrumu $f(\sigma(T))$ olan normal $f(T)$ operatörünün fonksiyonel hesabıdır. Sol taraf, $g$'nin bir dönüşümü olarak, doğrusal ve çarpımsaldır, $\overline{g}$'yi eşlenik operatöre, $1$'i $I$'ya ve $u$'yu $f(T)$'ye gönderir ve normu $\max_{\sigma(T)} |g \circ f| = \max_{f(\sigma(T))} |g|$'dir. @thm:gelf-functional-calculus teoremindeki teklik gereğince iki dönüşüm uyuşur.
:::

::: lean prop:gelf-spectral-mapping
:::

## Karekökler

Öz-eşlenik bir $T \in B(H)$, her $x \in H$ için $\langle x, T x \rangle \ge 0$ ise [[positive-operator|pozitiftir]]. O zaman @thm:sptr-self-adjoint gereğince spektrumu $[0, \infty)$ içindedir, çünkü $\langle x, T x \rangle$'in birim vektörler üzerindeki infimumu spektrumun en küçük noktasıdır. Tersine, aynı teorem gereğince, spektrumu $[0, \infty)$ içinde olan öz-eşlenik bir operatör pozitiftir. Matrisler için @thm:spec-square-root tek bir pozitif karekök verdi. Fonksiyonel hesap onu her pozitif operatör için verir.

::: proposition prop:gelf-square-root (Karekökler ve kutupsal ayrışım)
1. $T \in B(H)$ pozitif olsun. $R^2 = T$ olan tek bir pozitif $R \in B(H)$ vardır; bu, $f(t) = \sqrt{t}$ için $R = f(T)$'dir. $R = \sqrt{T}$ yazarız.
2. $T \in B(H)$ ve $|T| = \sqrt{T^* T}$ olsun. O zaman her $x$ için $\lVert |T| x \rVert = \lVert T x \rVert$ olur ve $|T|$'nin görüntü kümesinin kapanışı üzerinde normu koruyan, bu kapanışın ortogonal tümleyeni üzerinde $0$ olan bir $U$ operatörü için $T = U |T|$ olur.
3. 2\. maddedeki $T$'nin $B(H)$ içinde bir tersi varsa $U = T |T|^{-1}$ üniterdir.
:::

::: proof
Madde 1 için, $f$, $\sigma(T) \subseteq [0, \infty)$ üzerinde gerçek ve süreklidir, dolayısıyla $R = f(T)$ öz-eşleniktir ve $R^2 = (f^2)(T) = u(T) = T$ olur. @prop:gelf-spectral-mapping gereğince $\sigma(R) = f(\sigma(T)) \subseteq [0, \infty)$'dur, dolayısıyla $R$ pozitiftir. $Q$ pozitif ve $Q^2 = T$ olsun. O zaman $g(s) = s^2$ için $T = g(Q)$'dur ve $f \circ g$, $\sigma(Q) \subseteq [0, \infty)$ üzerinde özdeşliktir. @prop:gelf-spectral-mapping önermesinin 2. maddesi $\sqrt{T} = f(g(Q)) = (f \circ g)(Q) = Q$ verir.

Madde 2 için, $\langle x, T^* T x \rangle = \lVert T x \rVert^2$ olduğundan $T^* T$ öz-eşlenik ve pozitiftir. O zaman şu geçerlidir:
$$ \lVert |T| x \rVert^2 = \langle |T| x, |T| x \rangle = \langle x, |T|^2 x \rangle = \langle x, T^* T x \rangle = \lVert T x \rVert^2 . $$
Demek ki $U(|T| x) = T x$, $|T|$'nin görüntü kümesi üzerinde iyi tanımlıdır ve orada normu korur. Süreklilikle görüntü kümesinin $L$ kapanışına genişler. $L^\perp$ üzerinde $U = 0$ diyelim. O zaman $U |T| = T$ olur.

Madde 3 için, $T^* T$'nin bir tersi vardır, dolayısıyla $0 \notin \sigma(T^* T)$ ve $0 \notin \sigma(|T|) = f(\sigma(T^* T))$ olur. Demek ki $|T|$'nin bir tersi vardır, $L = H$'dir ve $U = T |T|^{-1}$, $H$ üzerinde normu korur. Böylece $U^* U = I$ olur. $U$'nun bir tersi olduğundan $U^* = U^{-1}$'dir ve $U$ üniterdir.
:::

::: lean prop:gelf-square-root
:::

Bu, @thm:spec-polar teoremindeki $T = U |T|$ kutupsal ayrışımının operatörler için olan biçimidir. $T$'nin tersi yoksa $U$ üniter olmayabilir: $\ell^2$ üzerindeki (Bölüm 3'teki gibi 1'den başlayarak indislenen) $S$ sağa kaydırması için @prop:bop-shift-isometry gereğince $S^* S = I$'dır, dolayısıyla $|S| = I$ ve $U = S$ olur.

::: example ex:gelf-matrix-root (Fonksiyonel hesapla bir karekök)
$T$, satırları $(5, 2)$ ve $(2, 2)$ olan gerçek simetrik matris olsun. Özdeğerleri $6$ ve $1$, birim özvektörleri $\frac{1}{\sqrt5}(2, 1)$ ve $\frac{1}{\sqrt5}(1, -2)$'dir. Demek ki $\sigma(T) = \{1, 6\}$'dır ve $P_1 = \frac15 \begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix}$ ve $P_2 = \frac15 \begin{pmatrix} 1 & -2 \\ -2 & 4 \end{pmatrix}$ izdüşümleriyle $f(T) = f(6) P_1 + f(1) P_2$ olur. $f(t) = \sqrt{t}$ için şu elde edilir:
$$ \sqrt{T} = \frac15 \begin{pmatrix} 4 \sqrt6 + 1 & 2 \sqrt6 - 2 \\ 2 \sqrt6 - 2 & \sqrt6 + 4 \end{pmatrix} \approx \begin{pmatrix} 2.1596 & 0.5798 \\ 0.5798 & 1.2899 \end{pmatrix} . $$
:::

@fig:gelf-functional-calculus içindeki resim örneği gösteriyor. $T$ ve $\sqrt{T}$ matrislerinin özvektörleri aynıdır ve $\sqrt{T}$'nin özdeğerleri, $\sqrt{t}$'nin $\sigma(T)$ üzerindeki değerleridir.

::: figure fig:gelf-functional-calculus {fig=n7-gelf-functional-calculus width=0.95}
Solda: $\sqrt{t}$'nin grafiği; eksen üzerinde @ex:gelf-matrix-root örneğindeki $T$ matrisinin $\{1, 6\}$ spektrumu, onun üstünde $1$ ve $\sqrt6$ değerleri. Sağda: birim çember ile $T$ ve $\sqrt{T}$ altındaki görüntüleri; bunlar, eksenleri $T$'nin özvektörleri boyunca uzanan, aynı eksenli iki elipstir.
:::

Pozitif simetrik bir $2 \times 2$ matris için @ex:gelf-matrix-root örneğindeki tarif bir algoritmadır.

::: algorithm alg:gelf-sqrt (Pozitif bir $2 \times 2$ matrisin karekökü)
1. girdi: satırları $(p, b)$ ve $(b, q)$ olan gerçek simetrik bir $T$ matrisi
2. $\lambda_{1, 2} = \frac{p + q}{2} \pm \sqrt{(p - q)^2/4 + b^2}$ özdeğerlerini hesaplayın; $\lambda_2 < 0$ ise $T$'nin pozitif olmadığını bildirin
3. $\theta = \frac12 \operatorname{atan2}(2 b, p - q)$ ile, $\lambda_1$ için bir $v = (\cos \theta, \sin \theta)$ birim özvektörü hesaplayın
4. $\sqrt{\lambda_1} \, v v^{T} + \sqrt{\lambda_2} \, (I - v v^{T})$ matrisini döndürün
:::

```go file=examples/N7/gelfand/gelfand.go region=sqrt
p, q, b := t[0][0], t[1][1], t[0][1]
m, d := (p+q)/2, math.Hypot((p-q)/2, b)
l1, l2 := m+d, m-d
if l2 < 0 {
    return Mat2{}, ErrNotPositive
}
// a unit eigenvector (c, s) for l1
theta := 0.5 * math.Atan2(2*b, p-q)
c, s := math.Cos(theta), math.Sin(theta)
f1, f2 := math.Sqrt(l1), math.Sqrt(l2)
// f(T) = f(l1) P1 + f(l2) P2 with P1 = v v^T and P2 = I - P1
return Mat2{
    {f1*c*c + f2*s*s, (f1 - f2) * c * s},
    {(f1 - f2) * c * s, f1*s*s + f2*c*c},
}, nil
```

Paket $\sqrt{T}$'yi, $X = I$'dan başlayan $X \mapsto \frac12 (X + X^{-1} T)$ yinelemesiyle de hesaplar. @ex:gelf-matrix-root örneğindeki matris için $8$ adımdan sonra iki yanıt, kesin elemanlarla $10^{-14}$ yakınlıkla uyuşur.

## Spektral teorem

Bir matris için $f(T) = \sum_j f(\lambda_j) P_j$ yalnızca $f$'nin spektrum üzerindeki değerlerini ve $P_j$ izdüşümlerini kullanır. $L^2[0, 1]$ üzerindeki $M$ çarpması gibi bir operatör için $[0, 1]$ spektrumunda özdeğer yoktur ve toplam bir integrale dönüşür. Spektral teorem, sınırlı öz-eşlenik bir operatörü, $\sigma(T)$'nin Borel kümeleri üzerinde değerleri ortogonal izdüşümler olan bir $E$ ölçüsüyle $T = \int_{\sigma(T)} \lambda \, dE(\lambda)$ olarak yazar. $f(T)$'yi sınırlı Borel $f$ fonksiyonlarına genişletir. N12 onu, sonra da sınırsız öz-eşlenik operatörler için olan teoremi ispatlar.

::: check chk:gelf-functional-calculus
1. @ex:gelf-matrix-root örneğindeki $T$ matrisi için, $f(t) = 1/t$ iken $f(T)$'yi bulun ve bunun $T^{-1}$ olduğunu kontrol edin.
2. $T$ normal ve $\sigma(T) \subseteq \mathbb{R}$ olsun. @thm:gelf-functional-calculus teoremini kullanarak $T$'nin öz-eşlenik olduğunu gösterin.
3. $\ell^2$ üzerindeki $S^*$ sola kaydırması için @prop:gelf-square-root önermesinin 2. maddesindeki $|T|$ ve $U$'yu bulun.
:::
