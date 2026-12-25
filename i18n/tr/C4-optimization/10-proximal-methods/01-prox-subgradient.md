---
title: Alt gradyan yöntemi
source: content/C4-optimization/10-proximal-methods/01-prox-subgradient.md
source_hash: "21ff13ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey ve her yerde sonlu olsun, ama türevlenebilir olmayabilir. Her $x$ noktasında bir $g \in \partial f(x)$ alt gradyanı vardır (@thm:cvxf-subgradient-exists), yani $f(y) \ge f(x) + \langle g, y - x \rangle$ eşitsizliğini her $y$ için sağlayan bir vektör (@def:cvxf-subgradient). En basit yöntem, gradyanın yerine bir alt gradyan kullanır.

## Yöntem

**Alt gradyan yöntemi** (subgradient method) $x_0$ noktasından başlar. $k = 1, 2, \dots$ adımında bir $g_{k-1} \in \partial f(x_{k-1})$ alt gradyanı ve bir $\alpha_k > 0$ adım uzunluğu seçer ve şunu alır:
$$ x_k = x_{k-1} - \alpha_k g_{k-1} . $$ {#eq:prox-subgradient-step}
Yöntemi 1960'larda N. Shor, büyük planlama problemleri için önerdi [@shor1985].

::: algorithm alg:prox-subgradient (Alt gradyan yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve her noktada bir alt gradyan döndüren bir kural, bir $x_0$ başlangıç noktası, $R$ ve $G$ sabitleri ve bir adım sayısı $n$.
1. $x = x_0$ ve $f_{\mathrm{best}} = f(x_0)$ olsun
2. $k = 1, 2, \dots, n$ için:
3. | $g \in \partial f(x)$ seçin; $g = 0$ ise: $x$ döndürün
4. | $x = x - \frac{R}{G \sqrt{k}} \, g$ olsun
5. | $f_{\mathrm{best}} = \min(f_{\mathrm{best}}, f(x))$ olsun
6. $f_{\mathrm{best}}$ değerini ve bu değerin elde edildiği noktayı döndürün
:::

Yöntem bir iniş yöntemi değildir. $f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$ olsun ve $(1, 0)$ noktasını alalım. @prop:cvxf-subdifferential-rules önermesindeki kurallar gereğince $\partial f(1, 0)$, $\lvert s \rvert \le 2$ olan $(1, s)$ vektörlerinin doğru parçasıdır ve $g = (1, 2)$ bunlardan biridir. $-g$ boyunca $0 \le t \le 1$ için $f(1 - t, -2t) = 1 + 3t$ olur. Yani bu yöndeki her adım değeri yükseltir. Bu yüzden yöntem doğru araması kullanamaz. $\alpha_k$ adımlarını önceden sabitler ve şimdiye kadar bulunan en iyi değeri tutar.

Yöntemin azalttığı şey, bir minimum noktasına olan uzaklıktır. $x^*$ bir minimum noktası ve $f^* = f(x^*)$ olsun. O zaman şu eşitlik geçerlidir:
$$ \lVert x_k - x^* \rVert^2 = \lVert x_{k-1} - x^* \rVert^2 - 2 \alpha_k \langle g_{k-1}, x_{k-1} - x^* \rangle + \alpha_k^2 \lVert g_{k-1} \rVert^2 , $$
Alt gradyan eşitsizliği $x_{k-1}$ noktasında ve $y = x^*$ için $\langle g_{k-1}, x_{k-1} - x^* \rangle \ge f(x_{k-1}) - f^*$ verir. Dolayısıyla şu eşitsizlik elde edilir:
$$ \lVert x_k - x^* \rVert^2 \le \lVert x_{k-1} - x^* \rVert^2 - 2 \alpha_k \big( f(x_{k-1}) - f^* \big) + \alpha_k^2 \lVert g_{k-1} \rVert^2 . $$ {#eq:prox-subgradient-one-step}
$\alpha_k$ yeterince küçük olduğunda ortadaki terim ağır basar ve adım her minimum noktasına doğru ilerler.

## Hız

::: theorem thm:prox-subgradient-rate (Alt gradyan yönteminin hızı) {lean="none: Mathlib has no convergence rates for the subgradient method"}
$f$, $\mathbb{R}^n$ üzerinde dışbükey olsun ve bir $x^*$ minimum noktası olsun. $\lVert x_0 - x^* \rVert \le R$ olsun ve yöntemin kullandığı her alt gradyan için $\lVert g_{k-1} \rVert \le G$ olsun. O zaman her $k \ge 1$ için şu eşitsizlik geçerlidir:
$$ \min_{0 \le j \le k} f(x_j) - f^* \le \frac{R^2 + G^2 \sum_{j=1}^k \alpha_j^2}{2 \sum_{j=1}^k \alpha_j} . $$ {#eq:prox-subgradient-rate}
$j = 1, \dots, k$ için $\alpha_j = R/(G \sqrt{k})$ sabit adımıyla sınır $RG/\sqrt{k}$ olur. $\alpha_j = R/(G \sqrt{j})$ ile sınır en çok $RG (2 + \ln k)/(2 \sqrt{k})$ olur.
:::

İspatın planı iki adımdan oluşur. Ayrıntılar için @exr:prox-subgradient-rate-proof alıştırmasına bakın.

1. @eq:prox-subgradient-one-step eşitsizliğini $1, \dots, k$ adımları üzerinden toplayın. Uzaklıklar teleskopik olarak sadeleşir ve $\lVert x_k - x^* \rVert^2 \ge 0$ eşitsizliği $2 \sum_j \alpha_j (f(x_{j-1}) - f^*) \le R^2 + G^2 \sum_j \alpha_j^2$ verir.
2. Her $f(x_{j-1}) - f^*$ farkını alttan en iyi farkla sınırlayın ve $2 \sum_j \alpha_j$ ile bölün. İki adım kuralı için $\sum_j 1/j \le 1 + \ln k$ ve $\sum_j 1/\sqrt{j} \ge \sqrt{k}$ sınırlarını kullanın.

Sabit adım için $k$ önceden bilinmelidir. $R/(G\sqrt{j})$ adımları bunu gerektirmez, ama bir $\ln k$ çarpanı kaybeder. Sonsuza dek sabit bir $\alpha$ adımıyla sınır $0$'a değil, $G^2 \alpha / 2$'ye yakınsar.

$\varepsilon$ büyüklüğünde bir fark yaklaşık $(RG/\varepsilon)^2$ adıma mal olur, yani her yeni basamak için adım sayısı yüz katına çıkar. L-pürüzsüz bir fonksiyonda gradyan inişi $LR^2/(2\varepsilon)$ adım ister (@thm:gdes-convex-rate), Nesterov yöntemi ise $\sqrt{L/\varepsilon} R$ mertebesinde adım ister. Alt gradyan yöntemi kendi sınıfında bundan daha iyisini yapamaz. Her $k$ için $x_k$, @def:nest-first-order-model modelindeki gibi $x_0 + \operatorname{span}(g_0, \dots, g_{k-1})$ içinde olsun. O zaman her $k < n$ için $\mathbb{R}^n$ üzerinde şöyle bir dışbükey $f$ fonksiyonu vardır: minimum noktası $x_0$'a $R$ uzaklıktadır, alt gradyanlarının normları $\lVert x - x_0 \rVert \le 2R$ yuvarında en çok $G$'dir ve şu eşitsizlik geçerlidir:
$$ \min_{0 \le j \le k} f(x_j) - f^* \ge \frac{RG}{2 (2 + \sqrt{k + 1})} . $$
Fonksiyon, $k + 1$ koordinatın maksimumu artı kuadratik bir terimdir [@nesterov2018, Kısım 3.2.1]. Yani $1/\sqrt{k}$ hızı, bu fonksiyon sınıfı için sabit bir çarpan farkıyla mümkün olan en iyi hızdır ve daha hızlı bir yöntem her adımda birden çok alt gradyan kullanmalıdır. Bu bölümdeki proksimal yöntemler bunun yerine $f$'nin yapısını kullanır.

## Bir çalıştırma

@fig:prox-subgradient, @alg:prox-subgradient algoritmasını $f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$ üzerinde $x_0 = (2, 1)$ noktasından çalıştırır. Alt gradyan olarak $(\operatorname{sign} x, 2 \operatorname{sign} y)$ ve $\operatorname{sign} 0 = 0$ alınır. Minimum noktası $x^* = 0$ olduğundan $R = \lVert x_0 \rVert = \sqrt5$ olur ve alt gradyanların normları en çok $G = \sqrt5$'tir. Adımlar $\alpha_k = R/(G\sqrt{k}) = 1/\sqrt{k}$ biçimindedir. `examples/C4/proximal/` içindeki `Subgradient` fonksiyonunun döngü gövdesi şudur:

```go file=examples/C4/proximal/proximal.go region=subgradient
g := sub(x)
a := R / (G * math.Sqrt(float64(k+1))) // the step does not depend on f(x_k)
for i := range x {
    x[i] -= a * g[i]
}
```

Döngü $k = 0$'dan saydığı için $k + 1$, @alg:prox-subgradient algoritmasındaki adım numarasıdır.

::: figure fig:prox-subgradient {fig=c4-prox-subgradient width=1}
$f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$ üzerinde $(2, 1)$ noktasından, $\alpha_k = 1/\sqrt{k}$ adımlarıyla alt gradyan yöntemi. (a) $f = 1, 2, 3, 4$ düzey kümeleri ve $x_0, \dots, x_{24}$ yinelemeleri. Yinelemeler, $f$'nin kırıldığı $y = 0$ ekseninin bir yanından öbür yanına sıçrar ve $0$ minimum noktasına yaklaşır. (b) $k$'ye karşı logaritmik ölçeklerde $f(x_k)$ değerleri (noktalar), şimdiye kadarki en iyi değer (düz çizgi) ve @eq:prox-subgradient-rate sınırı (kesikli çizgi). Değerler ilk $1000$ adımın $499$ tanesinde yükselir. En iyi değer $k = 10$'da $0.332$, $k = 100$'de $0.0313$ ve $k = 1000$'de $1.6 \cdot 10^{-5}$'tir. Sınır $k = 1000$'de $0.343$'tür.
:::

İlk adım $g_0 = (1, 2)$ ve $\alpha_1 = 1$ kullanır ve $f(x_1) = 3$ olan $x_1 = (1, -1)$ noktasına varır. Sınır burada sıkı olmaktan uzaktır, çünkü sınıfın en kötü fonksiyonu için geçerli olmak zorundadır.

::: check chk:prox-subgradient
@fig:prox-subgradient içindeki çalıştırmada $x_2$ ve $x_3$ noktalarını ve $f(x_2)$ ile $f(x_3)$ değerlerini hesaplayın. İlk üç adımın hangisinde $f$ yükselir? Bu adımların her birinde $\lVert x_k - x^* \rVert^2$ azalır mı? $f(x_{k-1}) - f^*$ farkını, @eq:prox-subgradient-one-step eşitsizliğinin kesin bir azalma için gerek duyduğu büyüklükle, yani $\alpha_k G^2/2$ ile karşılaştırın.
:::
