---
title: "Tanımlanabilir fonksiyonlar"
source: content/F8-model-theory/05-algebraically-closed-fields/06-acfm-functions.md
source_hash: "e1446f3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tanımlanabilir bir küme polinomlarla verilir. Bu kısım, tanımlanabilir bir fonksiyonun, $p$ karakteristiğinde bir $p$. kuvvet farkıyla, parça parça rasyonel fonksiyonlarla verildiğini gösterir. İspat, @thm:acfm-closure üzerine kurulan bir kompaktlık argümanıdır.

Bu kısımda $K$, karakteristiği $p \geq 0$ olan cebirsel kapalı bir cisim, $k$ da $K$'nin bir alt cismidir. $0$ karakteristiğinde her $e$ için $p^e$'yi $1$ olarak okuruz. Parametreleri $k$ içinde olan bir formül bir kümeyi ya da bir fonksiyonun grafiğini tanımlıyorsa, küme ya da fonksiyon $k$ *üzerinde*dir deriz.

::: theorem thm:acfm-functions (Tanımlanabilir fonksiyonlar parçalı rasyoneldir)
$X \subseteq K^n$ ve $f \colon X \to K$, $k$ üzerinde tanımlanabilir olsun. O zaman bir $e \geq 0$ sayısı, $X_1, \dots, X_s$ kümeleri ve $g_i, h_i \in k[x_1, \dots, x_n]$ polinomları şu özelliklerle vardır.

1. $X_i$ kümeleri ayrıktır, birleşimleri $X$'tir ve her $X_i$, parametreleri $k$ içinde olan niceleyicisiz bir formülle tanımlanır.
2. Her $i$ ve her $a \in X_i$ için $h_i(a) \neq 0$ ve $f(a)^{p^e} = g_i(a) / h_i(a)$ olur.
:::

Bir $f \colon X \to K^m$ fonksiyonu, $K$'ye giden $m$ fonksiyondur, dolayısıyla teorem her koordinata uygulanır.

::: proof
$X$ boşsa ispatlanacak bir şey yoktur. O hâlde $X \neq \emptyset$ olsun. $\varphi(x)$, $X$'i, $\gamma(x, y)$ de $f$'nin grafiğini tanımlasın; ikisi de $k$ üzerinde olsun. $g, h \in k[x]$ ve $e \geq 0$ için şunu tanımlayalım:
$$ \psi_{g, h, e}(x) \ = \ h(x) \neq 0 \ \wedge \ \forall y \, \bigl( \gamma(x, y) \rightarrow h(x) \, y^{p^e} = g(x) \bigr) . $$
Kompaktlığı dört adımda kullanırız.

*Yeni semboller.* $\mathcal{L}_k$, $k$'nin her elemanı için bir sabit eklenmiş $\mathcal{L}_{\mathrm{ring}}$ dili, $K_k$ da bu sabitlerle birlikte $K$ olsun. Yeni $c = (c_1, \dots, c_n)$ sabitlerini ekleyin.

*Cümleler kümesi.* $\Sigma$, $K_k$ içinde doğru olan bütün $\mathcal{L}_k$-cümlelerinin, $\varphi(c)$'nin ve bütün $\neg \psi_{g, h, e}(c)$ cümlelerinin kümesi olsun. $\Sigma$'nın modeli olmadığını gösteririz. $\mathfrak{N} \models \Sigma$ olsun. O zaman $N$ cebirsel kapalı bir cisimdir. $k$'nin sabitleri $N$'nin bir $k'$ alt cismini adlandırır, çünkü aralarındaki eşitlikler $\Sigma$'nın cümleleridir. “$\gamma$, $\varphi$ kümesi üzerinde bir fonksiyonun grafiğidir” cümlesi $K_k$ içinde doğrudur, dolayısıyla $\mathfrak{N}$ içinde de geçerlidir. $a$, $c$'nin $N$ içindeki değeri olsun. O zaman $N \models \varphi(a)$'dır ve $N \models \gamma(a, b)$ olan tam olarak bir $b \in N$ vardır. Demek ki $N$ içinde $b \in \operatorname{dcl}(k' \cup \{a_1, \dots, a_n\})$ olur. @thm:acfm-closure teoreminin $N$ içinde uygulanan 2. maddesi gereğince bir $b^{p^e}$, $k'$ ile $a$'nın ürettiği cismin içindedir. Demek ki $g, h \in k[x]$ ve $h(a) \neq 0$ olmak üzere $b^{p^e} = g(a) / h(a)$'dır ve $N \models \psi_{g, h, e}(a)$ olur. Bu, $\Sigma$'nın bir modelinde yanlıştır.

*Sonlu bir parça.* @thm:lsk-compactness gereğince $\Sigma$'nın bir sonlu parçasının modeli yoktur. Demek ki $i = 1, \dots, s$ için sonlu sayıda $(g_i, h_i, e_i)$ üçlüsü vardır; öyle ki $K_k$ içinde doğru olan cümlelerin, $\varphi(c)$ ve $i \leq s$ için $\neg \psi_{g_i, h_i, e_i}(c)$ ile birlikte modeli yoktur.

*Onu hangi model sağlar?* Bir $a \in X$ hiçbir $\psi_{g_i, h_i, e_i}$'yi sağlamasaydı, $c$'nin $a$ olarak okunduğu $K_k$ böyle bir model olurdu. Demek ki her $a \in X$ en az bir $\psi_{g_i, h_i, e_i}(x)$'i sağlar.

Şimdi $e = \max_i e_i$ olsun. $h_i(a) f(a)^{p^{e_i}} = g_i(a)$ ise $q = p^{e - e_i}$ ile $h_i(a)^{q} f(a)^{p^e} = g_i(a)^{q}$ olur. Demek ki $g_i$ yerine $g_i^q$, $h_i$ yerine $h_i^q$ koyabilir ve $e_i = e$ olduğunu varsayabiliriz. $Y_i$, $\psi_{g_i, h_i, e}$'yi sağlayan $a \in X$ noktalarının kümesi ve $X_i = Y_i \setminus (Y_1 \cup \dots \cup Y_{i - 1})$ olsun. Bu kümeler ayrıktır, birleşimleri $X$'tir ve $k$ üzerinde tanımlanabilirler. @thm:acfm-elimination gereğince her $X_i$, parametreleri $k$ içinde olan niceleyicisiz bir formülle tanımlanır. $X_i \subseteq Y_i$ üzerinde $h_i \neq 0$ ve $f^{p^e} = g_i / h_i$ olur.
:::

İspat, sonsuz sayıda durumu sonlu sayıda duruma indirmek için kompaktlığı kullanır. Cebirin tamamı @thm:acfm-closure içindedir: $a$ noktasının tanımladığı bir $b$ elemanı $k(a)$ üzerinde saf ayrılamazdır. Teorem, tek bir noktadan bütün noktalar üzerinde düzgün bir ifadeye geçer.

::: example ex:acfm-functions (Üç tanımlanabilir fonksiyon)
1. $x \neq 0$ için $f(x) = x^{-1}$ ve $f(0) = 0$ olsun. O zaman $g_1 = 1$, $h_1 = x$ ile $X_1 = \{x \neq 0\}$ ve $g_2 = 0$, $h_2 = 1$ ile $X_2 = \{x = 0\}$ alınır. Burada $e = 0$'dır.
2. $(x, y) \mapsto (x, xy)$ dönüşümü $\{x \neq 0\}$'ı $\{u \neq 0\}$ üzerine birebir gönderir. Tersi olan $(u, v) \mapsto (u, v / u)$, $\mathbb{Q}$ üzerinde tanımlanabilirdir ve tek bir parça gerektirir.
3. $p$ karakteristiğinde $x \mapsto x^{1/p}$ dönüşümü $\mathbb{F}_p$ üzerinde $y^p = x$ ile tanımlanabilirdir ve bir fonksiyondur, çünkü $b^p = a$ ise $y^p - a = (y - b)^p$ olur. Teorem $e = 1$, $g = x$ ve $h = 1$ verir. $e = 0$ mümkün değildir. @cor:acfm-line gereğince bir $X_i$ parçası sonlu tümleyenlidir. Onun üzerinde $f = g / h$ ise sonsuz sayıda $a$ için $g(a)^p = a \, h(a)^p$'dir, dolayısıyla polinom olarak $g^p = x h^p$ olur. Sol tarafın derecesi $p$'nin bir katıdır, sağ tarafın derecesi ise değildir.
:::

Demek ki $0$ karakteristiğinde tanımlanabilir bir fonksiyon, parçaları polinomlarla verilen parçalı bir rasyonel fonksiyondur. Kısım 5.9 bu olguyu @thm:acfm-inverse ispatında kullanır. $p$ karakteristiğinde engel, Frobenius dönüşümünün tersidir ve 3. madde teoremin daha iyisini veremeyeceğini gösterir.

::: check chk:acfm-functions
1. $f \colon \mathbb{C} \to \mathbb{C}$, $\mathbb{Q}$ üzerinde tanımlanabilir olsun. $f$'nin sonlu bir kümenin dışında $\mathbb{Q}$ üzerindeki bir rasyonel fonksiyonla çakıştığını gösterin.
2. İspatta $\mathfrak{N}$'nin cebirsel kapalı olduğu nerede kullanılır?
3. $y = 0$ ise $f(x, y) = x$, $y \neq 0$ ise $f(x, y) = y^{-1}$ olan fonksiyonu teoremin biçiminde yazın.
:::
