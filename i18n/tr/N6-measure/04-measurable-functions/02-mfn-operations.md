---
title: İşlemler ve limitler
source: content/N6-measure/04-measurable-functions/02-mfn-operations.md
source_hash: "b754b0ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki Riemann integrali, noktasal limitler karşısında yolunu kaybetti. $[0, 1]$ üzerindeki $x^n$ fonksiyonları süreklidir, ama limitleri $[0, 1)$ üzerinde $0$, $1$ noktasında $1$'dir ve sürekli değildir. Ölçülebilir fonksiyonlarda bu sorun yoktur. Bu kısım, her olağan işlemin ve her noktasal limitin bir fonksiyonu ölçülebilir bıraktığını gösterir.

## Genişletilmiş gerçek sayı doğrusu

Gerçek sayıların bir supremumu $\infty$ olabilir. Örneğin $\sup_n n x$, her $x > 0$ için $\infty$'dur. Bu yüzden $\pm\infty$ değerlerine izin veririz.

::: definition def:mfn-extended-reals (Genişletilmiş gerçek sayı doğrusu)
Her gerçek $x$ için $-\infty < x < \infty$ ile sıralanmış $\overline{\mathbb{R}} = [-\infty, \infty] = \mathbb{R} \cup \{-\infty, \infty\}$ kümesine **genişletilmiş gerçek sayı doğrusu** (extended real line) denir. $B \subseteq \overline{\mathbb{R}}$ kümesi, $B \cap \mathbb{R}$ kümesi $\mathbb{R}$'nin bir Borel kümesi olduğunda bir Borel kümesidir. Ölçülebilir bir uzay üzerindeki $f : X \to \overline{\mathbb{R}}$ fonksiyonu, böyle her $B$ için $f^{-1}(B)$ ölçülebilir olduğunda ölçülebilirdir.
:::

$\overline{\mathbb{R}}$'nin her alt kümesinin $\overline{\mathbb{R}}$ içinde bir supremumu ve bir infimumu vardır. Bu doğruyu bu yüzden kullanırız. Aritmetik için $x > -\infty$ olduğunda $x + \infty = \infty$ ve $x > 0$ olduğunda $x \cdot \infty = \infty$ alırız. Ayrıca $0 \cdot \infty = 0$ alırız. Bu son kural integraller için doğru olandır: sıfır ölçülü bir küme üzerinde $\infty$ olan ya da sonsuz ölçülü bir küme üzerinde $0$ olan bir fonksiyon $0$ katkı yapar. $\infty + (-\infty)$ toplamının bir değeri yoktur.

@prop:mfn-test-sets ile verilen test $f : X \to \overline{\mathbb{R}}$ için de geçerlidir: $f$ ancak ve ancak her gerçek $t$ için $\{f > t\}$ ölçülebilirse ölçülebilirdir. Gerçekten de $\pm\infty$ noktaları $\{f = \infty\} = \bigcap_n \{f > n\}$ ve $\{f = -\infty\} = \bigcap_n \{f > -n\}^c$ kümelerinden gelir.

## Toplamlar, çarpımlar, maksimumlar

Önce ana hilenin çözümlü bir örneğine bakalım. $\mathbb{R}$ üzerinde $f(x) = x$ ve $g(x) = 1 - x$ olsun, böylece $f + g = 1$ olur. $t = 0.5$ yüksekliğini alın. Bir $x$ noktası için $f(x) + g(x) > 0.5$ olsun. $0.5 - g(x)$ ile $f(x)$ arasında bir rasyonel sayı $q$ seçin. $f(x) > 0.5 - g(x)$ olduğundan bu mümkündür. O zaman $x$, $\{f > q\} \cap \{g > 0.5 - q\}$ kümesindedir. Böylece $\{f + g > t\}$ kümesi, ölçülebilir olduğunu zaten bildiğimiz kümelerin kesişimlerinin sayılabilir bir birleşimidir.

::: theorem thm:mfn-operations (Ölçülebilir fonksiyonlar üzerinde işlemler)
$f, g : X \to \mathbb{R}$ ölçülebilir ve $c \in \mathbb{R}$ olsun. O zaman $f + g$, $c f$, $f g$, $\max(f, g)$, $\min(f, g)$ ve $|f|$ ölçülebilirdir. $g$'nin sıfırı yoksa $f / g$ de ölçülebilirdir.
:::

::: proof
Toplam için, çözümlü örnekteki argüman her gerçek $t$ için şunu verir:
$$ \{f + g > t\} = \bigcup_{q \in \mathbb{Q}} \big(\{f > q\} \cap \{g > t - q\}\big) . $$
$x$ sağ taraftaysa $f(x) + g(x) > q + t - q = t$ olur. Tersine, $f(x) + g(x) > t$ ise $t - g(x) < q < f(x)$ olacak şekilde bir rasyonel $q$, $x$'i sağ tarafa koyar. Sağ taraf, ölçülebilir kümelerin sayılabilir bir birleşimidir.

$c f$, $|f|$ ve $f^2$ fonksiyonları, sürekli bir $g$ için $g \circ f$ biçimindedir. Bu yüzden @prop:mfn-composition gereğince ölçülebilirdir. O zaman $f g = \frac14 \big((f + g)^2 - (f - g)^2\big)$ ölçülebilirdir. Maksimum için $\{\max(f, g) > t\} = \{f > t\} \cup \{g > t\}$ olur ve $\min(f, g) = -\max(-f, -g)$'dir. Son olarak $1/g$, $g$ ile $\mathbb{R} \setminus \{0\}$ üzerindeki sürekli $y \mapsto 1/y$ dönüşümünün bileşkesidir, bu yüzden $f/g = f \cdot (1/g)$ ölçülebilirdir.
:::

Özellikle $f^+ = \max(f, 0)$ pozitif kısmı ve $f^- = \max(-f, 0)$ negatif kısmı ölçülebilirdir ve $f = f^+ - f^-$, $|f| = f^+ + f^-$ olur. Bölüm 5, $f$'nin integralini bu iki kısımla tanımlar.

## Limitler

Şimdi $X \to \overline{\mathbb{R}}$ fonksiyonlarından oluşan bir $f_1, f_2, \dots$ dizisi alın. Bunların supremumu, infimumu, lim sup'ı ve lim inf'i her noktada alınır. Örneğin @def:limsup tanımındaki gibi $(\limsup_n f_n)(x) = \limsup_n f_n(x)$ olur.

::: theorem thm:mfn-limits (Ölçülebilir fonksiyonların limitleri)
$f_1, f_2, \dots : X \to \overline{\mathbb{R}}$ ölçülebilir olsun. O zaman $\sup_n f_n$, $\inf_n f_n$, $\limsup_n f_n$ ve $\liminf_n f_n$ ölçülebilirdir. Her $x$ için $f_n(x) \to f(x)$ ise $f$ ölçülebilirdir.
:::

::: proof
Supremum, $x$ noktasında ancak ve ancak bir $f_n(x)$, $t$'nin üstündeyse $t$'nin üstündedir. Bu yüzden şu eşitlik geçerlidir:
$$ \Big\{\sup_n f_n > t\Big\} = \bigcup_n \{f_n > t\} , $$
yani ölçülebilir kümelerin sayılabilir bir birleşimi elde edilir. O zaman $\inf_n f_n = -\sup_n (-f_n)$ ölçülebilirdir. Sonra $\limsup_n f_n = \inf_n g_n$ olur, burada $g_n = \sup_{k \ge n} f_k$'dır ve her $g_n$ ilk adım gereğince ölçülebilirdir. Aynı biçimde $\liminf_n f_n = \sup_n \inf_{k \ge n} f_k$ ölçülebilirdir. Her noktada $f_n \to f$ ise $f = \limsup_n f_n$ olur.
:::

@fig:mfn-envelopes, yakınsamayan bir dizi için $\limsup f_n$ ve $\liminf f_n$ fonksiyonlarını gösterir.

::: figure fig:mfn-envelopes {fig=n6-mfn-envelopes width=0.8}
$[0, 1]$ üzerinde $n = 1, \dots, 6$ için $f_n(x) = (-1)^n (1 + 1/n) \sin(\pi x)$ fonksiyonları, ince çizgilerle. Çift terimler lim sup olan $\sin(\pi x)$'e azalarak yakınsar, tek terimler lim inf olan $-\sin(\pi x)$'e artarak yakınsar. Dizi yalnızca $0$ ve $1$ noktalarında yakınsar.
:::

Demek ki ölçülebilir fonksiyonlar sınıfı noktasal limitler altında kapalıdır. $[0, 1]$ üzerinde $x^n$'nin limiti, Borel ölçülebilir bir fonksiyon olan $\{1\}$ kümesinin gösterge fonksiyonudur. Sürekli fonksiyonların limiti çok daha vahşi olabilir ve yine de ölçülebilirdir. Bir dizinin yakınsadığı küme de ölçülebilirdir (@exr:mfn-convergence-set).

Teorem, dizinin sayılabilir olmasını kullanır. Sayılamaz çoklukta ölçülebilir fonksiyonun supremumu ölçülebilir olmak zorunda değildir: Borel olmayan bir $E \subseteq \mathbb{R}$ kümesi için $\mathbf{1}_E = \sup_{a \in E} \mathbf{1}_{\{a\}}$ olur.

::: check chk:mfn-operations
1. $\mathbb{R}$ üzerinde $f_n(x) = n x$ olsun. $\sup_n f_n$ ve $\inf_n f_n$ fonksiyonlarını $\overline{\mathbb{R}}$ içine giden fonksiyonlar olarak bulun.
2. $f^+ = \frac12 (|f| + f)$ olduğunu gösterin ve $f^+$'nın ölçülebilir olduğuna ikinci bir ispat verin.
3. $f$ ölçülebilir olsun. $x \mapsto \lfloor f(x) \rfloor$ fonksiyonu ölçülebilir midir?
:::
