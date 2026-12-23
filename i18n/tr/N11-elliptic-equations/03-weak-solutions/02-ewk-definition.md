---
title: "Operatörler ve zayıf çözümler"
source: content/N11-elliptic-equations/03-weak-solutions/02-ewk-definition.md
source_hash: "b7b20cdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Diverjans biçimindeki operatörler

::: definition def:ewk-elliptic (Diverjans biçiminde düzgün eliptik operatörler)
$A \colon U \to \mathbb{R}^{n \times n}$, $b \colon U \to \mathbb{R}^n$ ve $c \colon U \to \mathbb{R}$ ölçülebilir ve sınırlı olsun. Şu operatör, $A$, $b$, $c$ katsayılarıyla **diverjans biçimi**ndedir (divergence form):
$$ Lu = -\operatorname{div}(A \nabla u) + b \cdot \nabla u + c u $$ {#eq:ewk-operator}
Şunları hemen her $x \in U$ ve her $\xi \in \mathbb{R}^n$ için sağlayan $0 < a_0 \le a_1$ sabitleri varsa bu operatöre **düzgün eliptik** (uniformly elliptic) denir:
$$ A(x) \xi \cdot \xi \ge a_0 |\xi|^2 , \qquad |A(x) \xi| \le a_1 |\xi| . $$ {#eq:ewk-elliptic}
:::

$A$ matrisi simetrik olmak zorunda değildir. $A = I$, $b = 0$, $c = 0$ için $L = -\Delta$ elde ederiz. Bu bölümdeki $L$ operatörleri diverjans biçiminde ve düzgün eliptiktir; $a_0$ ve $a_1$ sınırları $A$'ya aittir.

Ahşap bir kirişte ısı, lifler boyunca, liflere dik yönde olduğundan daha kolay akar. O zaman $A(x)$ simetrik bir matristir ve özvektörleri, lifler boyunca olan ve liflere dik olan yönlerdir. Simetrik $A$ için @eq:ewk-elliptic koşulu, bütün özdeğerlerin $[a_0, a_1]$ içinde olduğunu söyler. Resimle söylersek: $\{ \xi : A(x) \xi \cdot \xi = 1 \}$ kümesi, $x$'e bağlı olmayan iki küre arasında bir elips ya da elipsoittir (@fig:ewk-ellipse).

::: figure fig:ewk-ellipse {fig=n11-ewk-ellipse width=0.95}
Özdeğerleri $a_0 = 1$ ile $a_1 = 4$ arasında olan simetrik bir $A$ için, çeşitli $x$ noktalarındaki $A(x) \xi \cdot \xi = 1$ elipsleri. Her biri, yarıçapları $a_1^{-1/2} = \frac12$ ve $a_0^{-1/2} = 1$ olan, kesikli çizilmiş çemberlerin arasındadır. (a) $A$ yavaş değişir. (b) $A$, bileşik bir malzemede olduğu gibi, iki değer alır.
:::

Test fonksiyonları için $Lu \cdot v$'nin integrali şu çift doğrusal forma dönüşür:
$$ a(u, v) = \int_U \big( A \nabla u \cdot \nabla v + (b \cdot \nabla u) \, v + c \, u v \big) \, dx , \qquad u, v \in H^1(U) . $$ {#eq:ewk-form}
Bu form sınırlıdır: Cauchy-Schwarz eşitsizliği gereğince
$$ |a(u, v)| \le M \, \lVert u \rVert_{H^1(U)} \lVert v \rVert_{H^1(U)} , \qquad M = a_1 + \lVert b \rVert_{L^\infty(U)} + \lVert c \rVert_{L^\infty(U)} . $$ {#eq:ewk-bounded}

::: definition def:ewk-weak-solution (Zayıf çözüm)
$\ell$, $H_0^1(U)$ üzerinde sınırlı bir doğrusal fonksiyonel olsun; örneğin $f \in L^2(U)$ ile $\ell(v) = \int_U f v \, dx$. Bir $u \in H^1(U)$ fonksiyonu şunu sağlıyorsa ona $U$'da $Lu = \ell$'nin bir **zayıf çözüm**ü (weak solution) denir:
$$ a(u, v) = \ell(v) \qquad \text{şu fonksiyonların her biri için: } v \in H_0^1(U) . $$ {#eq:ewk-weak}
$u$ ayrıca $H_0^1(U)$'daysa, $U$'da $Lu = \ell$, $\partial U$ üzerinde $u = 0$ olan *Dirichlet probleminin* bir zayıf çözümüdür.
:::

$v \in C_c^\infty(U)$ ile test etmek yeterlidir, çünkü iki taraf da $v$'ye göre süreklidir. $\ell(v) = \int_U fv \, dx$ için $Lu = f$ yazarız.

::: proposition prop:ewk-classical (Klasik çözümler zayıf çözümlerdir)
$A$, $C^1$ sınıfından olsun ve $f \in L^2(U)$ sürekli olsun. $u \in H^1(U)$, $C^2$ sınıfındansa ve $U$'nun her noktasında $Lu = f$'yi sağlıyorsa $u$, $Lu = f$'nin bir zayıf çözümüdür.
:::

::: proof
$v \in C_c^\infty(U)$ olsun. $v A \nabla u$ alanı, $0$ ile genişletildiğinde, $C^1$ sınıfındandır ve kompakt desteklidir, dolayısıyla diverjansının integrali $0$'dır. Yani $\int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx$'tir. $b$'li ve $c$'li terimleri ekleyin.
:::

$C^2$ sınıfından $u$ için karşıtı @exr:ewk-classical alıştırmasıdır. Demek ki yeni sözcük, pürüzsüz fonksiyonlar için hiçbir şeyi değiştirmez.

## Bir yüzeyde ne olur

Zayıf denklem, $A$'nın sıçradığı bir yüzeyde ne olması gerektiğini bilir.

::: proposition prop:ewk-transmission (Bir ara yüzdeki koşul)
$U_1$ ve $U_2$, $U$ içinde ayrık Lipschitz bölgeleri olsun ve $\Gamma = U \setminus (U_1 \cup U_2)$'nin ölçüsü $0$ olsun. $U_i$ üzerinde $A = A_i$ olsun; $A_i$, $\bar U_i$ üzerinde $C^1$ sınıfından olsun. $U_i$ üzerinde $u = u_i$ olsun; $u_i$, $\bar U_i$ üzerinde $C^2$ sınıfından olsun ve $f \in L^2(U)$ olsun. O zaman $u$, ancak ve ancak şu üç koşul sağlanıyorsa $H^1(U)$'dadır ve $U$'da $-\operatorname{div}(A \nabla u) = f$'nin bir zayıf çözümüdür.

1. $i = 1, 2$ için $U_i$'de hemen her yerde $-\operatorname{div}(A_i \nabla u_i) = f$'dir.
2. $\Gamma$ üzerinde $u_1 = u_2$'dir.
3. $\nu$, $U_1$'in dışa doğru normali olmak üzere, $\Gamma$ üzerinde hemen her yerde $A_1 \nabla u_1 \cdot \nu = A_2 \nabla u_2 \cdot \nu$'dür.
:::

::: proof
$\Gamma$'nın bir noktasının yakınında, diyelim $U_1$ bölgesi, bir Lipschitz grafiğinin üstünde kalır. Grafiğin altındaki açık küme, sıfır ölçülü bir küme dışında, $U_2$'ye aittir. Bir Lipschitz bölgesi sınırının bir yanında kalır, dolayısıyla $U_2$ orada bu kümeye eşittir. Demek ki $\Gamma = U \cap \partial U_1 = U \cap \partial U_2$'dir ve $U_2$'nin $\Gamma$ üzerindeki dışa doğru normali $-\nu$'dür.

*Fonksiyon.* $\varphi \in C_c^\infty(U)$ olsun. $U_1$'de ve $U_2$'de @eq:esb-divergence gereğince
$$ \int_U u \, \partial_j \varphi \, dx = -\sum_i \int_{U_i} \varphi \, \partial_j u_i \, dx + \int_\Gamma (u_1 - u_2) \, \varphi \, \nu_j \, dS . $$
2\. koşul sağlanıyorsa $U_i$ üzerinde $\partial_j u_i$ olan fonksiyon, $\partial_j u$ zayıf türevidir. Bu türev sınırlıdır, dolayısıyla $u \in H^1(U)$'dur. Tersine, $u \in H^1(U)$ olsun. $U_i$'deki test fonksiyonları, orada $\partial_j u = \partial_j u_i$ olduğunu gösterir. Demek ki $\Gamma$ üzerindeki integral her $\varphi$ ve $j$ için $0$'dır. Buradan $\Gamma$ üzerinde hemen her yerde $(u_1 - u_2) \nu = 0$ ve süreklilik gereğince $\Gamma$ üzerinde $u_1 = u_2$ çıkar.

*Denklem.* Aynı yolla
$$ \int_U A \nabla u \cdot \nabla \varphi \, dx = -\sum_i \int_{U_i} \operatorname{div}(A_i \nabla u_i) \, \varphi \, dx + \int_\Gamma (A_1 \nabla u_1 - A_2 \nabla u_2) \cdot \nu \, \varphi \, dS . $$ {#eq:ewk-jump}
1\. ve 3. koşullar sağlanıyorsa sağ taraf $\int_U f \varphi \, dx$'tir. Tersine, $u$ bir zayıf çözüm olsun. $U_i$'deki test fonksiyonları 1. koşulu verir. O zaman $\Gamma$ üzerindeki integral her $\varphi \in C_c^\infty(U)$ için $0$'dır ve bu, 3. koşulu verir.
:::

2\. ve 3. koşullara birlikte **geçiş koşulu** (transmission condition) denir: fonksiyon ve yüzeyden geçen akı süreklidir. Gradyan sürekli değildir.

::: example ex:ewk-angles (Bir kırılma yasası)
Bir yanda $A = k_1 I$, öteki yanda $A = k_2 I$ olsun. 2. koşul gereğince $\nabla u_1$ ve $\nabla u_2$'nin $\Gamma$ boyunca olan kısımları eşittir. Uzunluklarına $t$ deyin. 3. koşul gereğince $\nu$ boyunca olan kısımlar, aynı $q$ ile, $\frac{q}{k_1}$ ve $\frac{q}{k_2}$'dir. Demek ki akı ile normal arasındaki $\theta_i$ açıları şunu sağlar:
$$ \frac{\tan \theta_1}{\tan \theta_2} = \frac{k_1 t / q}{k_2 t / q} = \frac{k_1}{k_2} . $$ {#eq:ewk-angles}
Daha iyi iletkende akı, normalle daha büyük açı yapar. @fig:ewk-interface bunu düzgün bir alandaki bir disk için gösteriyor.
:::

::: figure fig:ewk-interface {fig=n11-ewk-interface width=0.85}
İletkenliği, çevresindeki düzlemin $1$ olan iletkenliğinden farklı olan bir diskin yakınında ısı akısının çizgileri. (a) Diskte iletkenlik $4$'tür. Çizgiler diskin içine yönelir. (b) Diskte iletkenlik $\frac14$'tür. Çizgiler diskten kaçınır. İki durumda da diskteki akı sabittir ve çizgiler @eq:ewk-angles kuralına göre kırılır.
:::

::: pitfall pit:ewk-nondivergence (Diverjansı açmayın)
Pürüzsüz $A$ için $\operatorname{div}(A \nabla u) = \sum a_{ij} \, \partial_{ij} u + \sum (\partial_i a_{ij}) \, \partial_j u$ yazabiliriz. Sıçrayan bir $A$ için sağ tarafın bir anlamı yoktur: ilk terim $n = 1$ için bir sıçrama çarpı bir nokta kütlesi, $n \ge 2$ için ise bir sıçrama çarpı ara yüz üzerinde bir ölçüdür. $-\operatorname{div}(A \nabla u) = f$ ve $-\sum a_{ij} \, \partial_{ij} u = f$ denklemleri farklı problemlerdir. Birincisinin teorisi bu bölümdedir. Bölüm 5-8 ikincisini, çoğunlukla daha iyi katsayılar için ele alır; Bölüm 10 onu yalnızca ölçülebilir olan katsayılar için ele alır.
:::

::: check chk:ewk-definition
1. $A = \begin{pmatrix} 1 & -3 \\ 3 & 1 \end{pmatrix}$ için en iyi $a_0$ ve $a_1$ sabitlerini bulun.
2. $Lu = -(|x| \, u')'$, $(-1, 1)$ üzerinde düzgün eliptik midir?
3. $b = 0$ ve $c = 0$ olsun. Bir sabit fonksiyon, $U$'da $Lu = 0$'ın bir zayıf çözümü müdür? Sınırlı bir $U$ için Dirichlet probleminin bir çözümü müdür?
4. @prop:ewk-transmission önermesinin ispatındaki akıl yürütme, $\partial U$'nun yakınında $\varphi = 0$ olmasını nerede gerektirir?
:::
