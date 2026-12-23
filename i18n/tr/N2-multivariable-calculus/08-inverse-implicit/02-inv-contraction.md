---
title: $\mathbb{R}^n$ içinde büzülme ilkesi
source: content/N2-multivariable-calculus/08-inverse-implicit/02-inv-contraction.md
source_hash: "3387fe21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönüşümü bir noktanın yakınında tersine çevirmek için, $\mathbf{y}$, $\mathbf{f}(\mathbf{a})$'ya yakınken $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denklemini $\mathbf{x}$ için çözmemiz gerekir. Genel olarak çözüm için bir formül yoktur. Denklemi $\mathbf{x} = \mathbf{g}(\mathbf{x})$ biçiminde bir sabit nokta problemi olarak yazarız ve N1'deki büzülme ilkesini (@thm:contraction-fixed-point) kullanırız. N1'de ilke kapalı bir aralık üzerinde çalışır. Burada onu $\mathbb{R}^n$ içindeki kapalı bir küme üzerinde ispatlıyoruz. İspat aynıdır, yalnızca mutlak değerin yerine norm kullanılır.

## Teorem

$E \subseteq \mathbb{R}^n$ olsun. $0 \le L < 1$ olan ve şu koşulu sağlayan bir $L$ sayısı varsa, bir $\mathbf{g} \colon E \to \mathbb{R}^n$ dönüşümüne büzülme dönüşümü denir:
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{şu değerlerin her biri için: } \mathbf{x}, \mathbf{y} \in E . $$ {#eq:inv-contraction}
Bu, @def:contraction tanımının $\mathbb{R}^n$ normuyla yazılmış hâlidir. $L$ sayısı $\mathbf{g}$'nin bir büzülme sabitidir. Büzülme dönüşümü süreklidir: $\mathbf{x}_k \to \mathbf{x}$ ise $\lVert \mathbf{g}(\mathbf{x}_k) - \mathbf{g}(\mathbf{x}) \rVert \le L \lVert \mathbf{x}_k - \mathbf{x} \rVert \to 0$ olur.

::: theorem thm:contraction-rn ($\mathbb{R}^n$ içinde büzülme dönüşümü teoremi)
$E$, $\mathbb{R}^n$ içinde boş olmayan kapalı bir küme olsun ve $\mathbf{g} \colon E \to E$, $L < 1$ sabitli bir büzülme dönüşümü olsun. O zaman:

1. $\mathbf{g}$ dönüşümünün $E$ içinde tek bir $\mathbf{p}$ sabit noktası vardır;
2. $E$ içindeki her $\mathbf{x}_0$ için $\mathbf{x}_{k+1} = \mathbf{g}(\mathbf{x}_k)$ dizisi $\mathbf{p}$'ye yakınsar;
3. hata şu eşitsizliği sağlar:
$$ \lVert \mathbf{x}_k - \mathbf{p} \rVert \le \frac{L^k}{1 - L} \, \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert \quad \text{şu değerlerin her biri için: } k \ge 0 . $$ {#eq:inv-contraction-error}
:::

::: proof
$\mathbf{g}$ dönüşümü $E$'yi $E$'ye gönderir, bu yüzden bütün $\mathbf{x}_k$ noktaları $E$ içindedir. @eq:inv-contraction gereğince $\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L \lVert \mathbf{x}_j - \mathbf{x}_{j-1} \rVert$ olur ve tümevarımla $d = \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$ için $\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L^j d$ bulunur. $m > k$ için üçgen eşitsizliği şunu verir:
$$ \lVert \mathbf{x}_m - \mathbf{x}_k \rVert \le \sum_{j=k}^{m-1} \lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le d \, (L^k + L^{k+1} + \dots + L^{m-1}) \le \frac{L^k}{1 - L} \, d . $$
Sağ taraf $k \to \infty$ iken $0$'a yakınsar, bu yüzden $(\mathbf{x}_k)$ bir Cauchy dizisidir. @prop:top-cauchy-complete gereğince dizi $\mathbb{R}^n$ içindeki bir $\mathbf{p}$ noktasına yakınsar ve $E$ kapalı olduğu için $\mathbf{p}$, $E$ içindedir (@prop:top-closed-sequences). $\mathbf{g}$ sürekli olduğundan
$$ \mathbf{g}(\mathbf{p}) = \lim_{k \to \infty} \mathbf{g}(\mathbf{x}_k) = \lim_{k \to \infty} \mathbf{x}_{k+1} = \mathbf{p} . $$
Yani $\mathbf{p}$ bir sabit noktadır. $E$ içindeki $\mathbf{q}$ başka bir sabit nokta ise $\lVert \mathbf{p} - \mathbf{q} \rVert = \lVert \mathbf{g}(\mathbf{p}) - \mathbf{g}(\mathbf{q}) \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$ olur. $L < 1$ olduğundan bu, $\lVert \mathbf{p} - \mathbf{q} \rVert = 0$ olmasını gerektirir. Bu, madde 1 ve 2'yi ispatlar. Madde 3 için $\lVert \mathbf{x}_m - \mathbf{x}_k \rVert$ sınırında $m \to \infty$ alın. Norm sürekli olduğundan $\lVert \mathbf{p} - \mathbf{x}_k \rVert \le L^k d/(1 - L)$ olur.
:::

::: lean thm:contraction-rn
:::

@eq:inv-contraction-error sınırı yalnızca ilk adımı ve $L$ sabitini kullanır. Bu yüzden hesaplamadan önce, verilen bir doğruluk için kaç adım gerektiğini bilirsiniz. Teoremin iki koşulu da önemlidir. $E$ kümesi kapalı olmalıdır: $\mathbf{x} \mapsto \mathbf{x}/2$ dönüşümü $\{\mathbf{x} : 0 < \lVert \mathbf{x} \rVert \le 1\}$ kümesini kendi içine götüren bir büzülme dönüşümüdür ve bu kümede sabit noktası yoktur, çünkü yinelemelerinin limiti olan $\mathbf{0}$ kümede değildir. Ayrıca $\mathbf{g}$, $E$'yi $E$'ye göndermelidir, yoksa yinelemeler sınırın geçerli olduğu kümeyi terk edebilir.

## Türev üzerinde bir sınır

Bir büzülme sabitini nasıl buluruz? N1'de bir aralıkta $|g'| \le L$ sınırı bunu verdi (@prop:num-derivative-contraction). $\mathbb{R}^n$ içinde $|g'|$ yerine Jacobi matrisinin operatör normu, ortalama değer teoreminin yerine de Bölüm 5'teki ortalama değer eşitsizliği (@thm:mean-value-inequality) geçer. Bu eşitsizlik dışbükey bir küme ister ve kapalı bir yuvar dışbükeydir.

::: proposition prop:inv-derivative-contraction (Türev sınırı bir büzülme dönüşümü verir)
$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{g} \colon U \to \mathbb{R}^n$ türevlenebilir olsun ve $\bar B = \bar B(\mathbf{c}, r)$ kapalı yuvarı $U$ içinde bulunsun. $L < 1$ olan ve şu koşulları sağlayan bir $L$ sayısı olduğunu varsayalım:
$$ \lVert D\mathbf{g}(\mathbf{x}) \rVert \le L \quad \text{şu değerlerin her biri için: } \mathbf{x} \in \bar B, \qquad \text{ve} \qquad \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le (1 - L) \, r . $$
O zaman $\mathbf{g}$, $\bar B$'yi $\bar B$'ye gönderir ve $\bar B$ üzerinde $L$ sabitli bir büzülme dönüşümüdür. Dolayısıyla $\mathbf{g}$'nin $\bar B$ içinde tek bir sabit noktası vardır.
:::

::: proof
$\bar B$ içindeki $\mathbf{x}, \mathbf{y}$ için $[\mathbf{x}, \mathbf{y}]$ doğru parçası $\bar B$ içindedir, çünkü yuvar dışbükeydir. Ortalama değer eşitsizliği $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ verir. $\bar B$ içindeki $\mathbf{x}$ için
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{c} \rVert \le \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{c}) \rVert + \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le L r + (1 - L) r = r . $$
Yani $\mathbf{g}(\mathbf{x})$, $\bar B$ içindedir. Kapalı bir yuvar kapalı bir kümedir ve @thm:contraction-rn sabit noktayı verir.
:::

::: lean prop:inv-derivative-contraction
:::

İkinci koşul, $\mathbf{g}$'nin merkezi çok uzağa taşımadığını söyler. $\mathbf{g}$ merkezi $(1 - L)r$'den fazla kaydırırsa yuvar, sabit noktayı içine alamayacak kadar küçük kalabilir.

::: example ex:inv-contraction-system (Yinelemeyle çözülen bir sistem)
Şu sistemi çözüyoruz:
$$ x = \tfrac12 \sin(x + y), \qquad y = \tfrac12 \cos(x - y) . $$
Bu sistem, $\mathbf{g}(x, y) = \big(\tfrac12 \sin(x + y), \ \tfrac12 \cos(x - y)\big)$ için $\mathbf{x} = \mathbf{g}(\mathbf{x})$ demektir. Jacobi matrisi şudur:
$$ D\mathbf{g}(x, y) = \frac12 \begin{bmatrix} c & c \\ s & -s \end{bmatrix}, \qquad c = \cos(x + y), \quad s = \sin(x - y) . $$
$\mathbf{h} = (h_1, h_2)$ vektörü için
$$ \lVert D\mathbf{g}(x, y)\mathbf{h} \rVert^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 \lVert \mathbf{h} \rVert^2 . $$
Yani her noktada $\lVert D\mathbf{g}(x, y) \rVert \le 1/\sqrt{2}$ olur. @prop:operator-norm-bound önermesindeki, elemanların karelerinin toplamının karekökü ile verilen sınır ise yalnızca $\big(\tfrac14(2c^2 + 2s^2)\big)^{1/2} \le 1/\sqrt2 \cdot \sqrt2 = 1$ verir ve bu $1$'den küçük değildir. Burada operatör normunun kendisi gerekir.

$\mathbb{R}^2$ düzlemi kapalı ve dışbükeydir, bu yüzden ortalama değer eşitsizliği $\mathbf{g}$'yi $L = 1/\sqrt2 \approx 0.7071$ ile $\mathbb{R}^2$ üzerinde bir büzülme dönüşümü yapar. @thm:contraction-rn gereğince sistemin tek bir $\mathbf{p}$ çözümü vardır. $\mathbf{x}_0 = (0, 0)$ noktasından başlayan yinelemeler şunlardır:

| $k$ | $x_k$ | $y_k$ |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0.5 |
| 2 | 0.23971 | 0.43879 |
| 3 | 0.31381 | 0.49012 |
| 4 | 0.36005 | 0.49225 |
| 5 | 0.37640 | 0.49564 |

Bunlar $\mathbf{p} \approx (0.386451, 0.496951)$ noktasına yakınsar. Burada $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 0.5$ olduğundan @eq:inv-contraction-error, $\lVert \mathbf{x}_k - \mathbf{p} \rVert \le 1.7071 \cdot 0.7071^k$ verir. Bu sınır, $10^{-6}$'dan küçük bir hata için $k \ge 42$ ister. Gerçek hata $k = 15$'ten itibaren $10^{-6}$'nın altındadır: sınır güvenlidir ama keskin değildir. @fig:inv-contraction-balls içindeki resim sınırın yuvarlarını gösterir. Her biri sonraki bütün yinelemeleri ve sabit noktayı içerir.
:::

::: figure fig:inv-contraction-balls {fig=n2-contraction-balls width=0.6}
$\mathbf{x}_0 = (0, 0)$ noktasından başlayan $\mathbf{g}(x, y) = \big(\tfrac12\sin(x + y), \tfrac12\cos(x - y)\big)$ büzülme dönüşümünün yinelemeleri ve $k = 0, \dots, 4$ için $\mathbf{x}_k$ çevresinde, $L = 1/\sqrt2$ ile $L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert/(1 - L)$ yarıçaplı kapalı yuvar. Yuvarlar iç içedir ve sabit nokta $\mathbf{p}$'ye doğru daralır.
:::

::: check chk:inv-contraction
1. $A = \begin{bmatrix} 0.3 & 0.4 \\ 0 & 0.3 \end{bmatrix}$ ve $\mathbf{b} = (1, 1)$ olmak üzere $\mathbf{g}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ olsun. $\lVert A \rVert < 1$ olduğunu gösterin ve $\mathbf{g}$'nin sabit noktasını bulun.
2. $\mathbb{R}^n$ üzerinde bir büzülme dönüşümünün $L = 0.5$ ve ilk adımının uzunluğu $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 2$ olsun. @eq:inv-contraction-error, $10^{-3}$'ten küçük bir hata için kaç adım ister?
:::
