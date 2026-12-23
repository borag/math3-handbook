---
title: "$L^1$ ve $L^\\infty$ uzaylarının dualleri"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/03-refl-l1-dual.md
source_hash: "ab45de9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p = 1$ için eşlenik üs $q = \infty$'dur. Ölçü $\sigma$-sonlu iken $L^1$'in duali $L^\infty$'dur. $L^\infty$'un duali, daha $[0, 1]$ üzerinde bile, $L^1$'den daha büyüktür.

::: theorem thm:refl-l1-dual ($L^1$ uzayının duali)
$\mu$ $\sigma$-sonlu bir ölçü olsun. Her $\varphi \in L^1(\mu)^*$ için $\varphi = \varphi_g$ olan tek bir $g \in L^\infty(\mu)$ vardır ve $\lVert g \rVert_\infty = \lVert \varphi \rVert$ olur. Demek ki $g \mapsto \varphi_g$, $L^\infty(\mu)$'den $L^1(\mu)^*$ üzerine bir izometrik izomorfizmadır.
:::

::: lean thm:refl-l1-dual
:::

İspat, bir adımı değiştirilmiş hâliyle @thm:refl-lp-dual teoreminin ispatıdır ve @exr:refl-l1-dual onu $[0, 1]$ üzerinde yapar. $\nu(A) = \varphi(\mathbf{1}_A)$ işaretli ölçüsü ve onun $g$ yoğunluğu önceki gibi bulunur. $g$ üzerindeki sınır, yeni türden bir test fonksiyonundan gelir. $\mu\{ |g| > c \} > 0$ ise, @prop:refl-holder-norm önermesinin ispatındaki gibi, sonlu pozitif ölçülü bir $B$ alt kümesi $f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$ verir. O zaman $c \le \varphi(f) \le \lVert \varphi \rVert$ olur. Sonra $\sigma$-sonlu bir ölçü, önceki ispatın Adım 2'sini sözcüğü sözcüğüne gerektirir.

Adım 3 genişlemez. @ex:refl-infinite-atom örneğinde $L^1(\mu)^* = \{ 0 \}$ ve $L^\infty(\mu) = \mathbb{R}$'dir, dolayısıyla orada $g \mapsto \varphi_g$ birebir değildir.

## $L^\infty[0, 1]$'in duali daha büyüktür

$L^\infty$ üzerinde $A \mapsto \varphi(\mathbf{1}_A)$ küme fonksiyonu hâlâ toplamsaldır, ama sayılabilir toplamsal olmak zorunda değildir. Bir Banach limiti (@def:hahn-banach-limit) buna örnek verir.

$f \in L^\infty[0, 1]$ ve $n \ge 1$ için
$$ a_n(f) = n \int_0^{1/n} f(t) \, dt , $$
yani $f$'nin $[0, \frac1n]$ üzerindeki ortalaması olsun. O zaman $|a_n(f)| \le \lVert f \rVert_\infty$ olur, dolayısıyla $a(f) = (a_n(f))$ dizisi $\ell^\infty$ içindedir. $L$ bir Banach limiti olsun ve şunu tanımlayın:
$$ \Lambda(f) = L \big( a(f) \big) . $$
O zaman $\Lambda$ doğrusaldır. @thm:hahn-banach-limit-exists gereğince $|\Lambda(f)| \le \lVert a(f) \rVert_\infty \le \lVert f \rVert_\infty$ olur ve limit var olduğunda $\Lambda(f) = \lim_n a_n(f)$'dir. $f$, $0$'da sürekli ise $\Lambda(f) = f(0)$ olur. Demek ki $\Lambda$, $0$'daki değer gibi görünür, ama bir noktada değeri olmayan fonksiyon sınıfları üzerinde tanımlıdır.

::: proposition prop:refl-linfty-dual ($L^\infty[0, 1]$'in duali $L^1$'den daha büyüktür)
$\Lambda$ fonksiyoneli $L^\infty[0, 1]$ üzerinde sınırlıdır ve $\lVert \Lambda \rVert = 1$'dir. Hiçbir $h \in L^1[0, 1]$ için $\varphi_h$ değildir. Demek ki $h \mapsto \varphi_h$, $L^1[0, 1]$'i $L^\infty[0, 1]^*$'ın kapalı bir has alt uzayı üzerine gönderir.
:::

::: proof
$\lVert \Lambda \rVert \le 1$ ve $\Lambda(\mathbf{1}) = 1$'dir. $h \in L^1$ için $\Lambda = \varphi_h$ olduğunu varsayın. $0 < c < 1$ olsun. $n > 1/c$ için $[0, \frac1n]$ aralığı $[c, 1]$ ile kesişmez, dolayısıyla $a_n(\mathbf{1}_{[c, 1]}) = 0$ ve $\Lambda(\mathbf{1}_{[c, 1]}) = 0$ olur. Buradan her $c \in (0, 1)$ için $\int_c^1 h = 0$ çıkar. $c \to 0$ iken baskın yakınsaklık $\int_0^1 h = 0$ verir. Ama $\int_0^1 h = \varphi_h(\mathbf{1}) = \Lambda(\mathbf{1}) = 1$'dir; bu bir çelişkidir. $h \mapsto \varphi_h$ normları koruduğundan ve $L^1$ tam olduğundan $L^1$'in görüntüsü kapalıdır.
:::

::: lean prop:refl-linfty-dual
:::

@exr:refl-linfty-dual-hb son iddiayı, Hahn-Banach teoremiyle ve Banach limiti olmadan yeniden ispatlar ve $\Lambda$'nın $L^1$'in görüntüsüne uzaklığını bulur.

## Sonlu toplamsal ölçüler

Lebesgue ölçülebilir her $A \subseteq [0, 1]$ için $\rho(A) = \Lambda(\mathbf{1}_A)$ olsun. O zaman $\rho \ge 0$ ve $\rho([0, 1]) = 1$'dir ve $\rho$ ayrık kümeler üzerinde toplamsaldır. Sıfır kümelerinde ve $c > 0$ olan her $[c, 1]$ kümesinde sıfırdır. Ama $[0, 1]$, $\{ 0 \}$ ile $k \ge 1$ için $(\frac1{k + 1}, \frac1k]$ aralıklarının birleşimidir ve bu kümelerin her birinde $\rho = 0$'dır. Demek ki $\rho$ sayılabilir toplamsal değildir.

$L^\infty$ üzerindeki her fonksiyonel böyle bir küme fonksiyonundan gelir. $\operatorname{ba}(\mu)$, $\mu$-sıfır kümelerinde sıfır olan sınırlı ve toplamsal $\lambda \colon \mathcal{A} \to \mathbb{R}$ küme fonksiyonlarının uzayı olsun. Normu toplam değişimdir, yani $\Omega$'nın $\mathcal{A}$ kümelerine sonlu bölüntüleri üzerinden $\sum_i |\lambda(A_i)|$'nin supremumudur. Bir $s = \sum_i c_i \mathbf{1}_{A_i}$ basit fonksiyonu için $\int s \, d\lambda = \sum_i c_i \lambda(A_i)$ olsun. Bu integral, düzgün limitlerle $L^\infty$'a genişler. Aşağıdaki teoremi 1934'te Hildebrandt ve ayrıca Fichtenholz ile Kantorovich buldu, Yosida ve Hewitt ise daha ayrıntılı inceledi. Onu ispatsız veriyoruz [@hildebrandt1934; @fichtenholzkantorovich1934; @yosidahewitt1952].

::: theorem thm:refl-ba ($L^\infty$ uzayının duali)
$\mu$ bir ölçü olsun. $\lambda \mapsto \big( f \mapsto \int f \, d\lambda \big)$ dönüşümü, $\operatorname{ba}(\mu)$'den $L^\infty(\mu)^*$ üzerine bir izometrik izomorfizmadır. $\mu$ $\sigma$-sonlu ise fonksiyonel, ancak ve ancak $\lambda$ sayılabilir toplamsal ise, bir $h \in L^1(\mu)$ için $\varphi_h$'dir.
:::

::: lean thm:refl-ba
:::

Sayılabilir toplamsal bir $\lambda$, $\lambda \ll \mu$ olan işaretli bir ölçü olduğundan, son kısım @thm:radn-radon-nikodym teoreminden çıkar. $\mathbb{N}$ üzerindeki sayma ölçüsü için $L^\infty$ uzayı $\ell^\infty$'dur. Duali, $\mathbb{N}$'nin alt kümeleri üzerindeki sınırlı toplamsal fonksiyonlardan oluşur ve $\ell^1$ sayılabilir toplamsal olanları verir. Bir Banach limiti, her sonlu kümede sıfır olan toplamsal bir fonksiyon verir.

::: check chk:refl-l1-dual
1. $f(t) = t$ için, $f = \mathbf{1}_{[0, 1/2]}$ için ve $f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ için $\Lambda(f)$ değerini bulun.
2. $\mu$, $\mathbb{N}$ üzerindeki sayma ölçüsü olsun. @thm:refl-lp-dual ve @thm:refl-l1-dual, $\ell^p$ ve $\ell^1$ hakkında ne söyler?
3. Bir $c > 0$ için $[0, c]$ üzerinde hemen her yerde $f = g$ olsun. $\Lambda(f) = \Lambda(g)$ olduğunu gösterin.
:::
