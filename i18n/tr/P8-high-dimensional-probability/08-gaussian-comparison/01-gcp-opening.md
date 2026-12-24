---
title: Noktalar ve değişkenler
source: content/P8-high-dimensional-probability/08-gaussian-comparison/01-gcp-opening.md
source_hash: "fceafcd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g$, $\mathbb{R}^n$ içinde standart bir Gauss vektörü olsun. Her $t \in \mathbb{R}^n$ noktası, ortalaması $0$ ve varyansı $\lvert t \rvert^2$ olan bir $\langle g, t \rangle$ Gauss değişkeni verir. İki nokta için şu geçerlidir:
$$ \lVert \langle g, s \rangle - \langle g, t \rangle \rVert_{L^2} = \lvert s - t \rvert . $$ {#eq:gcp-isometry}
Demek ki iki değişkenin $L^2$ içindeki uzaklığı, iki noktanın uzaklığıdır. Noktalardan oluşan sonlu bir $T$ kümesi sonlu bir değişken ailesi verir ve biz bunların en büyüğünün ortalamasını sorarız. Ortonormal bir tabanın $N$ noktası $e_1, \ldots, e_N$ için değişkenler bağımsızdır ve $\mathbb{E} \max_{i \le N} g_i$ şudur:
$$ \frac{1}{\sqrt\pi} = 0.564 \ (N = 2), \qquad \frac{3}{2\sqrt\pi} = 0.846 \ (N = 3), \qquad 1.539 \ (N = 10) . $$ {#eq:gcp-small-maxima}

Her Gauss ailesi bu biçimdedir. $X = (X_1, \ldots, X_N)$ bir [[gaussian-random-vector|merkezlenmiş Gauss vektörü]] olsun, yani ortalaması $0$ olan bir Gauss vektörü (@def:lind-gaussian-vector) olsun. Kovaryans matrisi, $A = \Sigma^{1/2}$ olmak üzere $\Sigma = A A^{\mathsf T}$ matrisidir (@thm:spec-square-root) ve $X$'in dağılımı $Ag$'nin dağılımıdır (@prop:lind-gaussian-linear). $t_i$, $A$'nın $i$ numaralı satırı ise $X_i$, $\langle g, t_i \rangle$ değişkenine karşılık gelir.

::: definition def:gcp-canonical-metric (Kanonik metrik) {lean="none: Mathlib has Gaussian processes, but not this distance on the index set"}
$(X_t)_{t \in T}$, boş olmayan bir $T$ kümesi üzerinde merkezlenmiş bir [[gaussian-process|Gauss süreci]] (@def:brown-gaussian-process) olsun. $T \times T$ üzerindeki
$$ d(s, t) = \lVert X_s - X_t \rVert_{L^2} = \big( \mathbb{E} (X_s - X_t)^2 \big)^{1/2} $$ {#eq:gcp-canonical-metric}
fonksiyonuna **sürecin kanonik metriği** (canonical metric) denir.
:::

$L^2$'nin üçgen eşitsizliği, $d$'nin üçgen eşitsizliğini verir. İki farklı indis için $d(s, t) = 0$ olabilir ve o zaman hemen hemen kesin olarak $X_s = X_t$ olur. Yine de $d$ için metrik, yoğun küme ve örtme sayısı sözcüklerini kullanırız.

Maksimumun ortalaması yalnızca $d$'ye bağlıdır. Bir $t_0 \in T$ noktasını sabit tutalım. $\mathbb{E} X_{t_0} = 0$ olduğundan $\mathbb{E} \max_t X_t = \mathbb{E} \max_t (X_t - X_{t_0})$ olur. Farkların kovaryansları $d$'nin fonksiyonlarıdır:
$$ \mathbb{E} (X_s - X_{t_0})(X_t - X_{t_0}) = \tfrac12 \big( d(s, t_0)^2 + d(t, t_0)^2 - d(s, t)^2 \big) . $$ {#eq:gcp-polar}

::: example ex:gcp-four-points (Aynı uzaklıklar, başka bir düzende)
Köşeleri $(\pm\frac12, \pm\frac12)$ olan karede dört uzaklık $1$, iki uzaklık $\sqrt2$'dir. Burada $\max_t \langle g, t \rangle = \frac12 ( \lvert g_1 \rvert + \lvert g_2 \rvert )$ olur ve bunun ortalaması $\sqrt{2/\pi} = 0.798$'dir.

$0$, $e_1$, $\frac12 e_1 + \frac{\sqrt3}2 e_2$ ve $e_3$ noktaları, $\mathbb{R}^3$ uzayının dört noktasıdır ve onlarda da dört uzaklık $1$, iki uzaklık $\sqrt2$'dir. Ama sayısal bir integral hesabı, maksimumlarının ortalaması için $0.829$ verir. Demek ki uzaklıkların listesi yeterli değildir ve hangi ikilinin hangi uzaklığa sahip olduğunu bilmemiz gerekir.
:::

## Sonsuz ailelerin supremumları {#sec:gcp-suprema}

$T$ sonsuz ise $\mathbb{E} \sup_{t \in T} X_t$ ifadesi bir açıklama gerektirir. Rastgele değişkenlerin sayılamaz bir supremumu bir rastgele değişken olmak zorunda değildir ve her $X_t$ yalnızca olasılığı $0$ olan bir olay farkıyla belirlidir. Her merkezlenmiş Gauss süreci için şu tanımı yaparız:
$$ \mathbb{E} \sup_{t \in T} X_t = \sup \big\{ \mathbb{E} \max_{t \in F} X_t : F \subseteq T \text{ sonlu ve boş değil} \big\} \in [0, \infty] . $$ {#eq:gcp-sup-finite}
Bu değer en az $0$'dır, çünkü tek noktalı bir $F$ kümesi $0$ verir.

::: proposition prop:gcp-suprema (Supremumlar için kural) {lean="none: Mathlib has no supremum of a Gaussian process over a dense set"}
$(X_t)_{t \in T}$ merkezlenmiş bir Gauss süreci olsun ve $T$'nin $d$ için sayılabilir yoğun bir alt kümesi bulunsun.

1. $T_0$ ve $T_1$, $T$'nin sayılabilir yoğun alt kümeleri ise hemen hemen kesin olarak $\sup_{T_0} X_t = \sup_{T_1} X_t$ olur.
2. Bu rastgele değişkenin ortalaması, @eq:gcp-sup-finite içindeki sayıdır.
:::

::: proof
1. $t \in T_1$ olsun. $d(t_k, t) \to 0$ olacak şekilde $t_k \in T_0$ noktaları vardır. Böylece $L^2$ içinde $X_{t_k} \to X_t$ olur ve bir alt dizi hemen hemen kesin yakınsar (@thm:lsp-riesz-fischer). Dolayısıyla hemen hemen kesin olarak $X_t \le \sup_{T_0} X$ olur. $T_1$ kümesi sayılabilirdir, bu yüzden bu, hemen hemen kesin olarak $\sup_{T_1} X \le \sup_{T_0} X$ verir. $T_0$ ile $T_1$'in yerlerini değiştirin.
2. Sonlu bir $F \subseteq T$ kümesi için $T_0 \cup F$ kümesi sayılabilir ve yoğundur, bu yüzden madde 1 gereğince hemen hemen kesin olarak $\max_F X \le \sup_{T_0} X$ olur. Bu, eşitsizliklerden birini verir. Öbürü için $F_1 \subseteq F_2 \subseteq \cdots$, birleşimi $T_0$ olan sonlu kümeler olsun ve $t_0 \in F_1$ olsun. $\max_{F_k} X - X_{t_0} \ge 0$ değişkenleri artarak $\sup_{T_0} X - X_{t_0}$ değişkenine yakınsar. Monoton yakınsaklık (@thm:mct-monotone) $\mathbb{E} \max_{F_k} X \to \mathbb{E} \sup_{T_0} X$ verir.
:::

Bundan sonra $\sup_{t \in T} X_t$, madde 1'deki değişkendir. $T \subseteq \mathbb{R}^n$ ve $X_t = \langle g, t \rangle$ için bu, alışılmış supremumdur, çünkü $t \mapsto \langle g, t \rangle$ süreklidir. Bu süreç için $d$, @eq:gcp-isometry gereğince Öklid uzaklığıdır.

Şimdi aynı küme üzerindeki iki sürecin, $X$ ve $Y$'nin, kanonik metrikleri $d_X \le d_Y$ sağlasın. $X$'in supremumu $Y$'nin supremumundan küçük müdür?

::: check chk:gcp-opening
1. $\lVert X_1 - X_2 \rVert_{L^2} = a$ olan merkezlenmiş bir Gauss vektörü için $\mathbb{E} \max(X_1, X_2)$ nedir?
2. $T$, $\mathbb{R}^n$ uzayının bir tek $t \ne 0$ noktasından oluşsun. $\mathbb{E} \sup_T \langle g, t \rangle$ ve $\mathbb{E} \sup_T \lvert \langle g, t \rangle \rvert$ nedir?
:::
