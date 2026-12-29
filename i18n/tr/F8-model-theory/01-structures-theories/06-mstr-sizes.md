---
title: Her büyüklükte bir model
source: content/F8-model-theory/01-structures-theories/06-mstr-sizes.md
source_hash: "b1c1e0d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(\mathbb{Q}, <)$ sıralaması $(\mathbb{R}, <)$'nin sayılabilir bir elemanter alt yapısıdır. F2, sayılabilir bir dildeki her yapının sayılabilir bir elemanter alt yapısı olduğunu ispatlar (@thm:lsk-downward). Bu kısım “sayılabilir” sözcüğünü kaldırır: dilin izin verdiği her büyüklükte elemanter alt yapılar bulur.

## Bir kümeyi tanıklar altında kapatmak

$X \subseteq M$ olsun. Tarski-Vaught testi (@thm:lsk-tarski-vaught) bir alt yapının ne zaman elemanter olduğunu söyler: $a$ alt yapı içinde olmak üzere bir $\exists y \, \varphi(a, y)$ formülü $\mathfrak{M}$ içinde doğruysa, tanıklarından en az biri alt yapının içinde olmalıdır. Bu yüzden $X$'e tanıklar ekleriz. Yeni elemanlar yeni formüller üretir, bunların da yeni tanıklara ihtiyacı vardır; bu yüzden adımı yineleriz. $\aleph_0$ adımdan sonra hiçbir şey eksik kalmaz.

::: theorem thm:mstr-downward (Verilen büyüklükte elemanter alt yapılar)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $X \subseteq M$ ve $\kappa$ şu koşulu sağlayan bir kardinal olsun:
$$ \lvert X \rvert + \lvert \mathcal{L} \rvert \leq \kappa \leq \lvert M \rvert . $$
O zaman $\mathfrak{M}$'nin, $X \subseteq N$ ve $\lvert N \rvert = \kappa$ olan bir $\mathfrak{N}$ elemanter alt yapısı vardır.
:::

$\lvert \mathcal{L} \rvert \geq \aleph_0$ olduğundan $\kappa$ kardinali sonsuzdur; böyle bir $\kappa$'nın var olduğu bir yapı da sonsuzdur.

::: proof
$x$, $n$ değişkenli bir sıralı, $y$ de bir değişken olmak üzere her $\varphi(x, y)$ $\mathcal{L}$-formülü için bir $f_\varphi \colon M^n \to M$ Skolem fonksiyonu seçin (@def:lsk-skolem-function): $\mathfrak{M} \models \exists y \, \varphi(a, y)$ ise $\mathfrak{M} \models \varphi(a, f_\varphi(a))$ olur. Öbür $a$ sıralıları için değer herhangi bir elemandır. $n = 0$ için fonksiyon $M$'nin bir elemanıdır. Bütün $\varphi$ ve $a$ için aynı anda yapılan bu seçim, seçim aksiyomunu kullanır.

$X \subseteq X_0 \subseteq M$ ve $\lvert X_0 \rvert = \kappa$ olan bir $X_0$ kümesi seçin. Özyinelemeyle şunları tanımlayın:
$$ X_{i + 1} = X_i \cup \{ f_\varphi(a) : \varphi(x, y) \text{ bir } \mathcal{L}\text{-formülü ve } a \text{ şu kümede bir sıralı: } X_i \} , \qquad N = \bigcup_{i \in \mathbb{N}} X_i . $$

*Büyüklük.* @thm:crd-hessenberg gereğince $\kappa$ büyüklüğündeki bir kümenin $\kappa + \kappa^2 + \kappa^3 + \cdots = \kappa$ tane sonlu sıralısı vardır. Demek ki $\lvert X_i \rvert = \kappa$ ise $\lvert X_{i + 1} \rvert \leq \kappa + \lvert \mathcal{L} \rvert \cdot \kappa = \kappa$ olur. Tümevarımla her $X_i$'nin büyüklüğü $\kappa$'dır ve $\lvert N \rvert \leq \aleph_0 \cdot \kappa = \kappa$ olur.

*Bir alt yapı.* $f$, $\mathcal{L}$'nin bir fonksiyon sembolü, $a$ da $N$ içinde bir sıralı olsun. O zaman $a$ bir $X_i$ içinde yer alır. $\exists y \, (f(a) = y)$ için tek tanık $f(a)$'dır, dolayısıyla $f(a) \in X_{i + 1}$. Bir $c$ sabiti için $c = y$ formülünü kullanın. Demek ki $N$ bir $\mathfrak{N}$ alt yapısının evrenidir.

*Elemanter.* $a$, $N$ içinde $\mathfrak{M} \models \exists y \, \varphi(a, y)$ olan bir sıralı olsun. $a$ yine bir $X_i$ içinde yer alır ve $f_\varphi(a) \in X_{i + 1} \subseteq N$ bir tanıktır. Tarski-Vaught testi gereğince $\mathfrak{N} \preccurlyeq \mathfrak{M}$ olur.
:::

@fig:mstr-skolem, sonsuz sayıda adımın neden yettiğini gösterir: bir sıralı sonludur, bu yüzden adımların birinde tamamlanır; tanıkları da bir adım sonra gelir.

::: figure fig:mstr-skolem {fig=f8-mstr-skolem width=0.95}
İspattaki $X_0 \subseteq X_1 \subseteq X_2 \subseteq \cdots$ kümeleri, $M$'nin içinde. Bir kümedeki bir sıralının Skolem fonksiyonları altındaki değerleri bir sonraki kümededir. $N$ birleşimi bütün bu fonksiyonlar altında kapalıdır. Resim, sonsuz dizinin üç kümesini ve her adım için bir değeri gösterir.
:::

## Her büyüklük

F2'nin yukarı doğru teoremi büyük elemanter genişlemeler verir, yukarıdaki teorem ise yeniden aşağı iner. İkisi birlikte $\lvert \mathcal{L} \rvert$'den başlayarak her büyüklüğe ulaşır.

::: corollary cor:mstr-each-size (Her büyüklükte bir model)
$\mathfrak{M}$ sonsuz bir $\mathcal{L}$-yapısı ve $\kappa \geq \lvert \mathcal{L} \rvert$ bir kardinal olsun. O zaman $\mathfrak{N} \equiv \mathfrak{M}$ ve $\lvert N \rvert = \kappa$ olan bir $\mathfrak{N}$ yapısı vardır. Demek ki sonsuz bir modeli olan bir $\mathcal{L}$-cümleleri kümesinin her $\kappa \geq \lvert \mathcal{L} \rvert$ için $\kappa$ büyüklüğünde bir modeli vardır.
:::

::: proof
$\mu = \max(\kappa, \lvert M \rvert)$ olsun. @thm:lsk-upward gereğince $\mu$ büyüklüğünde bir $\mathfrak{M}_1$ yapısı ve $\mathfrak{M}$'nin $\mathfrak{M}_1$ içine bir elemanter gömmesi vardır, dolayısıyla $\mathfrak{M}_1 \equiv \mathfrak{M}$. $\lvert \mathcal{L} \rvert \leq \kappa \leq \mu$ olduğundan @thm:mstr-downward, $X = \emptyset$ ile, $\kappa$ büyüklüğünde bir $\mathfrak{N} \preccurlyeq \mathfrak{M}_1$ verir. İkinci iddia buradan çıkar, çünkü denk yapılar aynı cümlelerin modelleridir.
:::

$\lvert \mathcal{L} \rvert$'nin altında sonuç geçerli olmayabilir. Her gerçek sayı için bir sabiti olan bir dilde, sonsuz modelleri olan ve sayılabilir modeli olmayan bir teori vardır (@exr:mstr-uncountable-language).

## Küçük bir model neyi içermek zorundadır

$X$'i seçebiliriz, ama bazı elemanlar her durumda $\mathfrak{N}$ içindedir.

::: example ex:mstr-countable-reals (Gerçek sayılar cisminin sayılabilir bir parçası)
$\mathfrak{M} = (\mathbb{R}, +, \cdot, <)$ olsun. @thm:mstr-downward gereğince sayılabilir bir $\mathfrak{K} \preccurlyeq \mathfrak{M}$ vardır; $\pi$'yi ya da gerçek sayıların herhangi bir sayılabilir kümesini de onun içine koyabilirdik. Her gerçek cebirsel sayının $K$ içinde olduğunu öne sürüyoruz.

Önce, $x + x = x$ olan tek $x$, $0$'dır; $x \cdot x = x$ olan, ondan başka tek $x$ de $1$'dir. Demek ki tam sayı katsayılı polinomlar arasındaki denklemler parametresiz formüllerle yazılabilir: katsayısı negatif olan terimleri öbür tarafa geçirin ve katsayıları birlerin toplamı olarak yazın. Şimdi $r$, tam sayı katsayılı bir $p \neq 0$ polinomunun gerçek bir kökü olsun ve $p$'nin gerçek köklerinin tam olarak $i$ tanesi $r$'den küçük olsun. $\rho(y)$ şunu söyleyen bir formül olsun: $p(y) = 0$ ve $p(z) = 0$ olan birbirinden farklı tam olarak $i$ tane $z < y$ elemanı vardır. O zaman $\mathfrak{M} \models \rho(r)$ olur ve $\mathbb{R}$'nin başka hiçbir elemanı bu formülü sağlamaz.

$\mathfrak{M} \models \exists y \, \rho(y)$ olduğundan bir $b \in K$ için $\mathfrak{K} \models \rho(b)$ olur. $\mathfrak{K} \preccurlyeq \mathfrak{M}$ olduğundan $\mathfrak{M} \models \rho(b)$ de geçerlidir. Demek ki $b = r$ ve $r \in K$ olur.
:::

Örneğin $\sqrt{2}$, $y^2 - 2$'nin, kendisinden küçük tam olarak bir kök bulunan köküdür. Örneğin son adımı genel olarak işler: $\mathfrak{M}$'nin bir elemanı parametresiz tanımlanabilirse $\mathfrak{M}$'nin her elemanter alt yapısının içindedir. Kısım 1.8 böyle elemanları inceler. Gerçek cebirsel sayılar sayılabilir bir cisim oluşturur ve Bölüm 6 bu cismin kendisinin de $\mathfrak{M}$'nin bir elemanter alt yapısı olduğunu gösterir. Örnek gereğince bu, en küçük olanıdır.

::: check chk:mstr-sizes
1. @thm:mstr-downward ispatı $\lvert \mathcal{L} \rvert \leq \kappa$ olduğunu nerede kullanır?
2. $(\mathbb{R}, <)$'nin $\aleph_1$ büyüklüğünde bir elemanter alt yapısı var mıdır?
3. @thm:mstr-downward, $X = M$ için ne söyler?
:::
