---
title: Ters fonksiyon teoremi
source: content/N2-multivariable-calculus/08-inverse-implicit/03-inv-inverse.md
source_hash: "97c6f7fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık tersinir bir Jacobi matrisinin yerel bir ters verdiğini ispatlayabiliriz. İspatın fikri tek satıra sığar. $\mathbf{a}$ yakınında $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denklemini çözmek için $\mathbf{f}$ yerine onun doğrusal yaklaşımını alın, doğrusal denklemi çözün ve hatayı düzeltin. $A = D\mathbf{f}(\mathbf{a})$ olsun. $A^{-1}$ tersinir olduğu için $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denklemi şununla aynıdır:
$$ \mathbf{x} = \mathbf{x} + A^{-1}\big(\mathbf{y} - \mathbf{f}(\mathbf{x})\big) , $$
Demek ki çözümler, $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$ dönüşümünün sabit noktalarıdır. Bu dönüşümün Jacobi matrisi $I - A^{-1} D\mathbf{f}(\mathbf{x})$ olup $\mathbf{x} = \mathbf{a}$ noktasında sıfır matristir. $\mathbf{a}$ yakınında küçüktür ve $\boldsymbol{\varphi}_{\mathbf{y}}$ bir büzülme dönüşümü olur.

## Teorem

::: theorem thm:inverse-function (Ters fonksiyon teoremi)
$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{f} \colon U \to \mathbb{R}^n$ dönüşümü $C^1$ sınıfından olsun, $\mathbf{a} \in U$ olsun ve $D\mathbf{f}(\mathbf{a})$ tersinir olsun. O zaman $\mathbf{a} \in V$ olan açık bir $V \subseteq U$ kümesi ve $\mathbf{f}(\mathbf{a}) \in W$ olan açık bir $W$ kümesi vardır ve şunlar sağlanır:

1. $\mathbf{f}$ dönüşümü $V$ kümesini $W$ kümesi üzerine birebir gönderir;
2. $\mathbf{f}$ dönüşümünün $V$ üzerindeki tersi olan $\mathbf{g} \colon W \to V$ dönüşümü $C^1$ sınıfındandır ve
$$ D\mathbf{g}(\mathbf{y}) = D\mathbf{f}\big(\mathbf{g}(\mathbf{y})\big)^{-1} \quad \text{şu değerlerin her biri için: } \mathbf{y} \in W . $$ {#eq:inv-ift-derivative}

Yani $\mathbf{f}$, $\mathbf{a}$ noktasında bir yerel difeomorfizmadır (@def:local-diffeomorphism).
:::

::: proof
$A = D\mathbf{f}(\mathbf{a})$ ve $\mathbf{b} = \mathbf{f}(\mathbf{a})$ olsun. Teoremi beş adımda ispatlarız.

*Adım 1: $D\mathbf{f}$ dönüşümünün $A$ matrisine yakın kaldığı bir yuvar.* $D\mathbf{f}(\mathbf{x})$ matrisinin elemanları $\mathbf{f}$ dönüşümünün kısmi türevleridir ve bunlar süreklidir. @prop:operator-norm-bound gereğince $\lVert D\mathbf{f}(\mathbf{x}) - A \rVert$ değeri, $D\mathbf{f}(\mathbf{x}) - A$ matrisinin elemanlarının karelerinin toplamının karekökünü aşmaz ve bu kök $\mathbf{x} \to \mathbf{a}$ iken $0$'a yakınsar. $U$ açık olduğu için, $\bar B = \bar B(\mathbf{a}, r)$ kapalı yuvarı $U$ içinde kalacak ve şu koşul sağlanacak biçimde bir $r > 0$ seçebiliriz:
$$ \lVert A^{-1} \rVert \, \lVert D\mathbf{f}(\mathbf{x}) - A \rVert \le \tfrac12 \quad \text{şu değerlerin her biri için: } \mathbf{x} \in \bar B . $$ {#eq:inv-ift-ball}

*Adım 2: büzülme ile çözmek.* $\mathbb{R}^n$ içindeki $\mathbf{y}$ için $U$ üzerinde $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$ olsun. Jacobi matrisi $I - A^{-1}D\mathbf{f}(\mathbf{x}) = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)$ olduğundan, @eq:inv-ift-ball ve @prop:rn-operator-norm-rules gereğince şu eşitsizlik sağlanır:
$$ \lVert D\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) \rVert \le \lVert A^{-1} \rVert \, \lVert A - D\mathbf{f}(\mathbf{x}) \rVert \le \tfrac12 \quad \text{şu değerler için: } \mathbf{x} \in \bar B . $$
Merkez $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} = A^{-1}(\mathbf{y} - \mathbf{b})$ kadar kayar. Şunu tanımlayalım:
$$ W = \{ \mathbf{y} \in \mathbb{R}^n : \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r/2 \} . $$
$\mathbf{y} \mapsto \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert$ fonksiyonu sürekli olduğundan $W$ açıktır (@prop:top-preimages) ve $W$ kümesi $\mathbf{b}$ noktasını içerir. $W$ içindeki $\mathbf{y}$ için, $L = \tfrac12$ ile @prop:inv-derivative-contraction uygulanır: $\boldsymbol{\varphi}_{\mathbf{y}}$ dönüşümünün $\bar B$ içinde tek bir $\mathbf{x}$ sabit noktası vardır. Yani $W$ içindeki her $\mathbf{y}$ için $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denkleminin $\bar B$ içinde tek bir $\mathbf{x}$ çözümü vardır. Bu çözüm $B(\mathbf{a}, r)$ açık yuvarı içindedir, çünkü
$$ \lVert \mathbf{x} - \mathbf{a} \rVert \le \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) - \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{a} \rVert + \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert , $$
dolayısıyla $\lVert \mathbf{x} - \mathbf{a} \rVert \le 2 \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r$.

$V = B(\mathbf{a}, r) \cap \mathbf{f}^{-1}(W)$ olsun; bu, açık yuvarın $\mathbf{f}(\mathbf{x})$ değeri $W$ içinde olan $\mathbf{x}$ noktalarının kümesidir. $\mathbf{f}$ sürekli olduğundan $V$ açıktır ve $\mathbf{a}$ noktası $V$ içindedir. $W$ içindeki her $\mathbf{y}$, $B(\mathbf{a}, r)$ içindeki bir $\mathbf{x}$ noktası için $\mathbf{f}(\mathbf{x})$ değeridir ve bu nokta $V$ içindedir. Yani $\mathbf{f}$, $V$ kümesini $W$ kümesi üzerine gönderir. $V$ içindeki $\mathbf{x}, \mathbf{x}'$ için $\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{x}') = \mathbf{y}$ ise, iki nokta da $\boldsymbol{\varphi}_{\mathbf{y}}$ dönüşümünün $\bar B$ içindeki sabit noktalarıdır, dolayısıyla $\mathbf{x} = \mathbf{x}'$ olur. Bu, madde 1'i ispatlar. $\mathbf{g} \colon W \to V$ bu ters olsun.

*Adım 3: ters Lipschitz'tir.* $\bar B$ içindeki $\mathbf{x}, \mathbf{x}'$ için $\boldsymbol{\varphi}_{\mathbf{y}}$ dönüşümünün büzülme sınırı ($\mathbf{y}$ sadeleşir) şöyle yazılır:
$$ \big\lVert \mathbf{x} - \mathbf{x}' - A^{-1}\big(\mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}')\big) \big\rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert . $$
Üçgen eşitsizliğiyle $\lVert \mathbf{x} - \mathbf{x}' \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert + \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert$ bulunur, dolayısıyla
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le 2 \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert . $$ {#eq:inv-ift-lipschitz}
$\mathbf{x} = \mathbf{g}(\mathbf{y})$ ve $\mathbf{x}' = \mathbf{g}(\mathbf{y}')$ alınırsa bu, $\lVert \mathbf{g}(\mathbf{y}) - \mathbf{g}(\mathbf{y}') \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{y} - \mathbf{y}' \rVert$ olur. Demek ki $\mathbf{g}$ süreklidir.

*Adım 4: ters türevlenebilirdir.* Önce, $\bar B$ içindeki her $\mathbf{x}$ için $D\mathbf{f}(\mathbf{x})$ tersinirdir. Gerçekten, $D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{0}$ ise $\mathbf{h} = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)\mathbf{h}$ olur ve @eq:inv-ift-ball gereğince $\lVert \mathbf{h} \rVert \le \tfrac12 \lVert \mathbf{h} \rVert$ bulunur, yani $\mathbf{h} = \mathbf{0}$ olur. @thm:invertible-matrix gereğince matris tersinirdir.

Şimdi $W$ içinde bir $\mathbf{y}$ sabitleyelim, $\mathbf{x} = \mathbf{g}(\mathbf{y})$ ve $M = D\mathbf{f}(\mathbf{x})$ olsun. $\mathbf{y} + \mathbf{k}$ noktası $W$ içinde olan $\mathbf{k} \ne \mathbf{0}$ için $\mathbf{h} = \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{x}$ olsun. $\mathbf{g}$ birebir olduğu için $\mathbf{h} \ne \mathbf{0}$ olur ve $\mathbf{f}(\mathbf{x} + \mathbf{h}) = \mathbf{y} + \mathbf{k}$ sağlanır. $\mathbf{f}$, $\mathbf{x}$ noktasında türevlenebilir olduğundan
$$ \mathbf{k} = \mathbf{f}(\mathbf{x} + \mathbf{h}) - \mathbf{f}(\mathbf{x}) = M\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , $$
burada $\mathbf{h} \to \mathbf{0}$ iken $\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$ olur (@def:total-derivative). $M^{-1}$ ile çarpalım:
$$ \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} = \mathbf{h} - M^{-1}\mathbf{k} = -\lVert \mathbf{h} \rVert \, M^{-1}\boldsymbol{\varepsilon}(\mathbf{h}) . $$
Adım 3 gereğince $\lVert \mathbf{h} \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{k} \rVert$ olur. Böylece
$$ \frac{\lVert \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} \rVert}{\lVert \mathbf{k} \rVert} \le 2 \lVert A^{-1} \rVert \, \lVert M^{-1} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert . $$
$\mathbf{k} \to \mathbf{0}$ iken Adım 3 gereğince $\mathbf{h} \to \mathbf{0}$ olur ve sağ taraf $0$'a yakınsar. Demek ki $\mathbf{g}$, $\mathbf{y}$ noktasında türevlenebilirdir ve $D\mathbf{g}(\mathbf{y}) = M^{-1} = D\mathbf{f}(\mathbf{g}(\mathbf{y}))^{-1}$ olur. Bu, @eq:inv-ift-derivative eşitliğidir.

*Adım 5: ters $C^1$ sınıfındandır.* Tersin ek matrisle verilen formülüne (@prop:adjugate) göre $M^{-1}$ matrisinin her elemanı, $M$'nin elemanlarına göre bir polinomun $\det M$'ye bölünmesiyle elde edilir. $D\mathbf{f}(\mathbf{g}(\mathbf{y}))$ matrisinin elemanları $\mathbf{y}$ değişkeninin sürekli fonksiyonlarıdır, çünkü bunlar $\mathbf{f}$ dönüşümünün sürekli kısmi türevlerinin sürekli $\mathbf{g}$ dönüşümüyle bileşkesidir. Determinant $W$ üzerinde sıfır değildir. Böylece $D\mathbf{g}(\mathbf{y})$ matrisinin elemanları, yani $\mathbf{g}$ dönüşümünün kısmi türevleri $W$ üzerinde süreklidir ve $\mathbf{g}$, $C^1$ sınıfındandır (@def:class-c1-rn).
:::

::: lean thm:inverse-function
:::

İspat, teoremin söylediğinden fazlasını verir. @eq:inv-ift-ball eşitsizliğindeki $r$ sayısı cinsinden $W$ için bir büyüklük verir. Ayrıca $\mathbf{g}(\mathbf{y})$ değerini hesaplamak için bir yöntem verir: $\boldsymbol{\varphi}_{\mathbf{y}}$ dönüşümünü $\mathbf{a}$ noktasından başlayarak yineleyin; her adım hatayı en az yarıya indirir. Yöntem bütün adımlarda tek bir $A^{-1}$ matrisini kullanır. @sec:inv-newton kısmındaki Newton yöntemi matrisi her adımda günceller ve çok daha hızlı yakınsar.

$\mathbf{f}$ dönüşümünün $C^1$ sınıfından olması koşulu gereklidir. @exr:inv-not-c1 alıştırmasında tek değişkenli bir fonksiyon her yerde türevlenebilir ve $f'(0) = 1$ olur, ama $0$ çevresindeki hiçbir aralıkta birebir değildir. Türevi $0$ noktasında sürekli değildir, bu yüzden Adım 1 bozulur.

::: remark rem:inv-ck (Daha pürüzsüz dönüşümlerin tersleri de daha pürüzsüzdür)
$\mathbf{f}$ bir $k \ge 1$ için $C^k$ sınıfındansa, yerel ters $\mathbf{g}$ de $C^k$ sınıfındandır. $k = 1$ için bu, teoremdir. $k - 1 \ge 1$ için doğru olduğunu varsayalım ve $\mathbf{f}$, $C^k$ sınıfından olsun. O zaman $\mathbf{g}$, $C^{k-1}$ sınıfındandır. @eq:inv-ift-derivative gereğince $D\mathbf{g}$, üç dönüşümün bileşkesidir. Birincisi $C^{k-1}$ sınıfından olan $\mathbf{g}$'dir. İkincisi, elemanları $C^{k-1}$ sınıfından olan $\mathbf{x} \mapsto D\mathbf{f}(\mathbf{x})$ dönüşümüdür. Üçüncüsü, elemanları $M$'nin elemanlarına göre polinomların oranları olan ve $\det M \ne 0$ olan yerde $C^\infty$ sınıfından olan $M \mapsto M^{-1}$ ters alma dönüşümüdür. @prop:hder-ck-rules gereğince $D\mathbf{g}$ matrisinin elemanları $C^{k-1}$ sınıfındandır, dolayısıyla $\mathbf{g}$, $C^k$ sınıfındandır (@def:class-ck-rn). Aynı akıl yürütme $k = \infty$ için de geçerlidir.
:::

## Kare dönüşümü sayılarla

::: example ex:inv-square-numbers (Bir noktanın yakınında karekökler)
@ex:inv-square-map örneğindeki $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ kare dönüşümünü $\mathbf{a} = (1, 0.5)$ noktasında alın; $\mathbf{b} = \mathbf{f}(\mathbf{a}) = (0.75, 1)$ ve
$$ A = D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}, \qquad \det A = 5, \qquad A^{-1} = \frac15 \begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix} . $$
Teoreme göre $\mathbf{b}$ yakınında bir yerel ters $\mathbf{g}$ vardır ve $D\mathbf{g}(\mathbf{b}) = A^{-1}$ olur. Doğrusal yaklaşım, $\mathbf{f}(\mathbf{x}) = (0.8, 1.1)$ denkleminin çözümünü şöyle verir:
$$ \mathbf{g}(0.8, 1.1) \approx \mathbf{a} + A^{-1} \begin{bmatrix} 0.05 \\ 0.1 \end{bmatrix} = (1, 0.5) + (0.04, 0.03) = (1.04, 0.53) . $$
Gerçekten $\mathbf{f}(1.04, 0.53) = (0.8007, 1.1024)$ olur ve gerçek çözüm $(1.0393, 0.5292)$'dir; bu, $0.8 + 1.1i$ karmaşık sayısının gerçek kısmı pozitif olan kareköküdür.

İspattaki $W$ ne kadar büyüktür? $A$ matrisi bir dönmenin $\sqrt5$ katıdır, yani $\lVert A\mathbf{h} \rVert = \sqrt5 \lVert \mathbf{h} \rVert$ ve $\lVert A^{-1} \rVert = 1/\sqrt5$ olur. $(s, t) = \mathbf{x} - \mathbf{a}$ ile $D\mathbf{f}(\mathbf{x}) - A$ matrisi $\begin{bmatrix} 2s & -2t \\ 2t & 2s \end{bmatrix}$ olur ve bu, bir dönmenin $2\lVert (s, t) \rVert$ katıdır. Böylece @eq:inv-ift-ball koşulu $2\lVert \mathbf{x} - \mathbf{a} \rVert/\sqrt5 \le \tfrac12$ ister ve $r = \sqrt5/4 \approx 0.559$ işe yarar. O zaman $W$, $\lVert \mathbf{y} - \mathbf{b} \rVert/\sqrt5 < r/2$ olan $\mathbf{y}$ noktalarının kümesidir; bu, $\mathbf{b}$ merkezli $5/8$ yarıçaplı disktir. $r$ yarıçapı, $\mathbf{a}$ noktasının $\det D\mathbf{f} = 0$ olan orijine uzaklığı $\lVert \mathbf{a} \rVert \approx 1.118$ değerinin yarısıdır.
:::

::: check chk:inv-inverse
1. $\mathbf{f}(x, y) = (x + y^2, \ y + x^2)$ dönüşümünün $\mathbf{f}(0, 0) = (0, 0)$ yakınında bir $\mathbf{g}$ yerel tersi olduğunu gösterin ve $D\mathbf{g}(0, 0)$ matrisini bulun. Bunu kullanarak orijin yakınında $\mathbf{f}(x, y) = (0.01, 0.02)$ denkleminin çözümünü tahmin edin.
2. İspatın 2. adımında, $\mathbf{x}$ çözümünün yalnızca kapalı yuvarda değil, $B(\mathbf{a}, r)$ açık yuvarında olmasına neden ihtiyaç duyarız?
:::
