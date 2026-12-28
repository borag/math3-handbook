---
title: Bir problemin koşulu
source: content/C3-numerical-linear-algebra/01-norms-conditioning/04-cond-problems.md
source_hash: "22671be6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, $f$ probleminin $x$ verisindeki [[relative-condition-number|bağıl koşul sayısı]] $\kappa_f(x)$ değerini tanımladı (@def:flp-condition-number). Bu sayı, verideki küçük bir bağıl değişimin sonuçta ne kadar büyüyebileceğini gösteren en büyük çarpandır; değişimler küçüldükçe limiti alınır. Veri ve sonuçlar vektör ya da matris olduğunda değişimleri normlarla ölçeriz. Bu kısım, doğrusal cebirin üç temel probleminin koşul sayılarını bulur: $Ax$ çarpımı, $Ax = b$ çözümü ve ters.

Bu kısım boyunca $A$, $n$ mertebesinden kare ve tersinir bir matristir. $F^n$ üzerindeki norm sabittir ve matrisler üzerindeki norm onun operatör normudur. $A$'nın koşul sayısı şudur:
$$ \kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert , $$ {#eq:cond-kappa}
Bu tanım, A1'deki (@def:condition-number) ve A2'deki tanımla aynıdır. $p$-norm için $\kappa_p(A)$ yazarız. Her zaman $\kappa(A) \ge \lVert A A^{-1} \rVert = 1$ ve $c \ne 0$ için $\kappa(cA) = \kappa(A)$ olur. Örnek: satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $A^{-1}$'in satırları $(-2, 1)$ ve $(1.5, -0.5)$'tir. Böylece $\lVert A \rVert_\infty = 7$, $\lVert A^{-1} \rVert_\infty = 3$ ve $\kappa_\infty(A) = 21$ bulunur. `mat` paketinin `TestInverse` testi bunu, kısmi pivotlamanın LU çarpanlarıyla çözen `mat.Inverse` ile kontrol eder.

## Çarpımlar ve çözümler

::: proposition prop:cond-matvec (Bir çarpımın ve bir çözümün koşulu)
$A$ tersinir olsun.

1. $x \mapsto Ax$ dönüşümünün $x \ne 0$ noktasındaki koşul sayısı $\lVert A \rVert \, \lVert x \rVert / \lVert Ax \rVert$ değeridir ve en çok $\kappa(A)$ kadardır.
2. $b \mapsto A^{-1} b$ dönüşümünün $b \ne 0$ noktasındaki koşul sayısı $\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert A^{-1} b \rVert$ değeridir ve en çok $\kappa(A)$ kadardır.

Her iki durumda da $\kappa(A)$ sınırına bazı veriler için ulaşılır.
:::

::: proof
$f(x) = Ax$ dönüşümü doğrusaldır, bu yüzden $f(x + \Delta x) - f(x) = A \Delta x$ olur ve @eq:flp-kappa içindeki oran şudur:
$$ \frac{\lVert A \Delta x \rVert / \lVert Ax \rVert}{\lVert \Delta x \rVert / \lVert x \rVert} . $$
$\Delta x \ne 0$ üzerinden supremumu, her büyüklükteki değişim için $\lVert A \rVert \, \lVert x \rVert / \lVert Ax \rVert$ olur; dolayısıyla @eq:flp-kappa içindeki limit bu değerdir. $\lVert x \rVert = \lVert A^{-1} A x \rVert \le \lVert A^{-1} \rVert \, \lVert Ax \rVert$ olduğundan değer en çok $\kappa(A)$ kadardır. $w = Ax$ için $\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert \, \lVert w \rVert$ olduğunda eşitlik sağlanır. @eq:cond-operator-norm içindeki maksimuma ulaşıldığı için böyle bir $w \ne 0$ vardır. 2. madde, $A^{-1}$ matrisi için 1. maddedir, çünkü $\kappa(A^{-1}) = \kappa(A)$.
:::

::: lean prop:cond-matvec
:::

Demek ki aynı $\kappa(A)$ sayısı hem çarpımın hem de çözümün koşulunu sınırlar. Ancak verilen bir $x$ ya da $b$ için problem çok daha iyi koşullu olabilir. @fig:cond-opening içindeki matris ve $b = (1, 1)$ için çözüm $x = (1, 0)$'dır ve 2. maddenin koşul sayısı $\lVert A^{-1} \rVert_\infty = (2 + \delta)/\delta$ olur; orada bulduğumuz gibi bu, $\kappa_\infty(A)$'nın yarısıdır.

## Ters

$A \mapsto A^{-1}$ dönüşümü doğrusal değildir ama koşul sayısı aynıdır.

::: proposition prop:cond-inverse-condition (Tersin koşulu) {lean="none: Mathlib has no relative condition number of a map, and the norm of the derivative of inversion needs the rank one maps of the text in every operator norm"}
$A \mapsto A^{-1}$ dönüşümünün, $A$ ve $A^{-1}$ değişimleri operatör normuyla ölçülerek bulunan bağıl koşul sayısı $\kappa(A)$ değeridir.
:::

::: proof
$E$, $\lVert A^{-1} \rVert \, \lVert E \rVert < 1$ koşulunu sağlayan bir matris olsun. @lem:man-near-invertible gereğince $A + E$ tersinirdir ve $(A + E)^{-1} - A^{-1} = -(A + E)^{-1} E A^{-1}$ eşitliğinden şu çıkar:
$$ \lVert (A + E)^{-1} - A^{-1} \rVert \le \frac{\lVert A^{-1} \rVert^2 \, \lVert E \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} . $$
$\lVert A^{-1} \rVert$ ile ve $\lVert E \rVert / \lVert A \rVert$ ile bölün. Bağıl değişimlerin oranı en çok $\kappa(A) / (1 - \lVert A^{-1} \rVert \, \lVert E \rVert)$ kadardır ve bu, $E \to 0$ iken $\kappa(A)$'ya yakınsar.

Alt sınır için $\lVert A^{-1} v \rVert = \lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$ olan $v$ ve $w$ birim vektörlerini seçin. $z$, $A^{-1} v$ vektörünün bir dual vektörü olsun (@prop:cond-dual-dual); böylece $z^* A^{-1} v = \lVert A^{-1} \rVert$ ve $\lVert z \rVert_D = 1$ olur. $t > 0$ için $E = t \, w z^*$ alın. @lem:cond-rank-one gereğince $\lVert E \rVert = t$ olur. Şimdi şunu buluruz:
$$ A^{-1} E A^{-1} v = t \, A^{-1} w \, (z^* A^{-1} v) = t \lVert A^{-1} \rVert \, A^{-1} w , $$
Bunun normu $t \lVert A^{-1} \rVert^2$'dir. $(A + E)^{-1} E A^{-1} = A^{-1} E A^{-1} - (A + E)^{-1} E A^{-1} E A^{-1}$ olduğundan ve son terimin normu $t^2$ mertebesinde olduğundan $\lVert (A + E)^{-1} - A^{-1} \rVert \ge t \lVert A^{-1} \rVert^2 - O(t^2)$ olur. Böylece bağıl değişimlerin oranı, $t \to 0$ iken en az $\kappa(A)$ olan bir değere yakınsar.
:::

## Pertürbasyon teoremi

$Ax = b$ sisteminin hesaplanmış bir çözümü, en iyi durumda, $A$ ve $b$'si değiştirilmiş bir sistemin kesin çözümüdür. A2'nin pertürbasyon teoremi (@thm:man-perturbation) bu çözümün hatasını sınırlar. Onu, iki değişimin büyüklüğü için tek bir $\varepsilon$ parametresi içeren bir biçimde yeniden ispatlıyoruz ve iyileştirilemeyeceğini gösteriyoruz.

::: theorem thm:cond-perturbation (Bir doğrusal denklem sisteminin pertürbasyonu)
$A$ tersinir, $Ax = b$ ve $b \ne 0$ olsun. Şunlar sağlansın:
$$ (A + \Delta A)(x + \Delta x) = b + \Delta b , \qquad \lVert \Delta A \rVert \le \varepsilon \lVert A \rVert , \qquad \lVert \Delta b \rVert \le \varepsilon \lVert b \rVert , $$
Ayrıca $\varepsilon \kappa(A) < 1$ olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \frac{\lVert \Delta x \rVert}{\lVert x \rVert} \le \frac{\varepsilon}{1 - \varepsilon \kappa(A)} \Big( \kappa(A) + \frac{\lVert A^{-1} \rVert \, \lVert b \rVert}{\lVert x \rVert} \Big) \le \frac{2 \varepsilon \kappa(A)}{1 - \varepsilon \kappa(A)} . $$ {#eq:cond-perturbation}
$\varepsilon \kappa(A) < 1$ olan her $A$ ve $\varepsilon$ için, birinci eşitsizliğin eşitlik olduğu $b$, $\Delta A$ ve $\Delta b$ vardır.
:::

::: proof
$\lVert A^{-1} \rVert \, \lVert \Delta A \rVert \le \varepsilon \kappa(A) < 1$ olduğundan @lem:man-near-invertible gereğince $A + \Delta A$ tersinirdir ve $\Delta x$ iyi tanımlıdır. Değiştirilmiş sistemden $Ax = b$'yi çıkarın: $A \Delta x = \Delta b - \Delta A \, x - \Delta A \, \Delta x$. $A^{-1}$ ile çarpın ve norm alın:
$$ \lVert \Delta x \rVert \le \lVert A^{-1} \rVert \big( \varepsilon \lVert b \rVert + \varepsilon \lVert A \rVert \, \lVert x \rVert + \varepsilon \lVert A \rVert \, \lVert \Delta x \rVert \big) . $$
Son terimi sola alın: $(1 - \varepsilon \kappa(A)) \lVert \Delta x \rVert \le \varepsilon ( \lVert A^{-1} \rVert \, \lVert b \rVert + \kappa(A) \lVert x \rVert )$. $\lVert x \rVert$ ile ve $1 - \varepsilon \kappa(A)$ ile bölün. İkinci eşitsizlik, $\lVert b \rVert = \lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$ olduğu için geçerlidir.

Eşitlik için $\lVert w \rVert = 1$ ve $\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$ olan bir $w$ seçin ve $b = w$, $x = A^{-1} w$ alın. $y$, $x$'in bir dual vektörü olsun; böylece $y^* x = \lVert x \rVert = \lVert A^{-1} \rVert$ ve $\lVert y \rVert_D = 1$ olur. Şunları alın:
$$ \Delta A = -\varepsilon \lVert A \rVert \, w y^* , \qquad \Delta b = \varepsilon w . $$
@lem:cond-rank-one gereğince $\lVert \Delta A \rVert = \varepsilon \lVert A \rVert$ ve $\lVert \Delta b \rVert = \varepsilon \lVert b \rVert$ olur. Bir $c$ sayısı için şu eşitlik geçerlidir:
$$ (A + \Delta A)(cx) = c \big( w - \varepsilon \lVert A \rVert \, w \, y^* x \big) = c \big( 1 - \varepsilon \kappa(A) \big) w . $$
Bu, $c = (1 + \varepsilon)/(1 - \varepsilon \kappa(A))$ için $b + \Delta b = (1 + \varepsilon) w$ değerine eşittir. Böylece $\Delta x = (c - 1) x$ olur ve şunu buluruz:
$$ \frac{\lVert \Delta x \rVert}{\lVert x \rVert} = c - 1 = \frac{\varepsilon (\kappa(A) + 1)}{1 - \varepsilon \kappa(A)} . $$
Burada $\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert x \rVert = 1$ olduğundan bu, @eq:cond-perturbation içindeki ilk sınırdır.
:::

::: lean thm:cond-perturbation
:::

İkinci sınır, $\lVert E \rVert / \lVert A \rVert$ ve $\lVert e \rVert / \lVert b \rVert$ değerlerinin ikisinin de en çok $\varepsilon$ olduğu durumda A2'nin sınırıdır. Birinci sınır daha keskindir. İki terimi iki hata kaynağını ayırır: $\kappa(A)$, $A$'nın değişiminden gelir; @prop:cond-matvec içindeki 2. maddenin koşul sayısı olan $\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert x \rVert$ ise $b$'nin değişiminden gelir. Yalnızca $b$ değiştiğinde birinci terim yoktur.

`norms` paketinin `WorstPerturbation` fonksiyonu, ispattaki değişimleri $\infty$-normu için kurar. Burada $w$, $A^{-1}$'in 1-normu en büyük olan satırının işaretlerinden oluşan vektördür ve $y$, $x$'in $\infty$-normu için dual vektörüdür. Satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $A^{-1}$'in ilk satırının 1-normu en büyüktür, bu yüzden $w = (-1, 1)$, $x = A^{-1} w = (3, -2)$ ve $y = (1, 0)$ olur. $\varepsilon = 10^{-3}$ ile $x$'in bağıl değişimi $0.022/0.979 \approx 0.02247$ bulunur. `TestWorstPerturbation` testi, mertebesi 4 olan on rastgele matris için eşitliği altı basamağa kadar kontrol eder.

@fig:cond-perturbation, sınırı rastgele değişimlerle karşılaştırır; bu değişimlerin hataları genellikle sınırın epey altında kalır. Ama tek güvenli tahmin sınırdır ve büyüklüğünü $\kappa(A)$ belirler.

::: figure fig:cond-perturbation {fig=c3-cond-perturbation width=0.8}
$\kappa_2(A) = 1, 10, \dots, 10^7$ olan 8. mertebeden matrisler ve rastgele sağ taraflar, $\infty$-normunda $\varepsilon = 10^{-8}$ kadar değiştirilmiştir. Grafik, $\lVert \Delta x \rVert_\infty / (\varepsilon \lVert x \rVert_\infty)$ değerini $\kappa_\infty(A)$'ya karşı gösterir. @thm:cond-perturbation ispatındaki değişimler (noktalar), sınırları $\kappa + 1$ olduğu için $\kappa$ düz çizgisi üzerinde durur. Her matris için 20 rastgele değişim (daireler) bunun altında kalır, çoğu 3 ile 100 arasında bir çarpanla. Kesikli çizgi $2\kappa$'dır; yani @eq:cond-perturbation içindeki ikinci sınırdır.
:::

::: check chk:cond-problems
1. Satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $\kappa_1(A)$ değerini bulun.
2. $A = \operatorname{diag}(1, 10^{-6})$ olsun. $b \mapsto A^{-1} b$ dönüşümünün $b = (1, 0)$ ve $b = (0, 1)$ noktalarındaki koşul sayısını $\infty$-normunda bulun.
3. $\kappa(A) = 10^4$ ve $\varepsilon = 10^{-8}$ iken @eq:cond-perturbation, $\lVert \Delta x \rVert / \lVert x \rVert$ için ne verir?
:::
