---
title: "Sürekli yolların uzayı"
source: content/P4-stochastic-processes/13-donsker/02-dnsk-space.md
source_hash: "0b630f6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir yol, fonksiyonlardan oluşan bir uzayın rastgele bir noktasıdır. Sürekli $x : [0, 1] \to \mathbb{R}$ fonksiyonlarının $C[0, 1]$ uzayını $\lVert x \rVert_\infty = \max_{t \le 1} \lvert x(t) \rvert$ normuyla kullanırız. İki yol, bütün anlarda birden yakınsa birbirine yakındır.

## Uzay üzerindeki dağılımlar

$C[0, 1]$ uzayı tamdır (@cor:cmpl-continuous-functions) ve ayrılabilirdir (@cor:sw-separable). Demek ki bir Polonya uzayıdır ve P3'teki zayıf yakınsaklık teorisi ona uygulanır.

Borel σ-cebirini $x \mapsto x(t)$ koordinatları üretir. İspat, @prop:bmc-borel-cylinder önermesinin ispatıdır. Süreklilik gereğince $\lVert x - y \rVert_\infty = \sup_{t \in \mathbb{Q} \cap [0, 1]} \lvert x(t) - y(t) \rvert$ olur, dolayısıyla her kapalı yuvar koordinatlar için bir olaydır. Ayrılabilirlik gereğince her açık küme, kapalı yuvarların sayılabilir bir birleşimidir. Bunun iki sonucu vardır.

- Bütün yolları sürekli olan bir $(X_t)_{0 \le t \le 1}$ süreci, $C[0, 1]$'in rastgele bir elemanıdır. Yalnızca hemen hemen bütün yollar sürekliyse sıfır olasılıklı olay üzerinde $X = 0$ alın. Özel olarak $\widetilde{W}_n$ ve $B$, $C[0, 1]$'in rastgele elemanlarıdır. $B$'nin dağılımı, $C[0, 1]$ üzerindeki [[wiener-measure|Wiener ölçüsüdür]].
- $C[0, 1]$ üzerinde sonlu boyutlu dağılımları aynı olan iki dağılım eşittir, çünkü $\{x(t_1) \in A_1, \ldots, x(t_m) \in A_m\}$ olayları σ-cebiri üreten bir π-sistemi oluşturur (@thm:pspace-law-unique).

Demek ki sonlu boyutlu dağılımlar bir yolun dağılımını belirler. Limitlerini ise denetlemezler.

::: example ex:dnsk-tent (Kaçan bir çadır)
$n \ge 2$ için $x_n$, $[0, \frac2n]$'nin dışında $0$ olsun, bu aralık üzerinde ise grafiği, $\frac1n$'deki yüksekliği $1$ olan bir çadır olsun. O zaman her $t$ için $x_n(t) \to 0$ olur. Demek ki sabit rastgele $X_n = x_n$ yolunun bütün sonlu boyutlu dağılımları $0$ yolununkilere yakınsar. Ama her $n$ için $\max_t x_n(t) = 1$'dir ve $0$ yolunun maksimumu $0$'dır. Demek ki aşağıdaki dönüşüm teoremi gereğince $X_n$'nin dağılımları $C[0, 1]$ üzerinde $0$ yolunun dağılımına zayıf yakınsamaz.
:::

## Fonksiyoneller

$\max_t \widetilde{W}_n(t)$ gibi sayıların dağılımlarını bilmek istiyoruz. $h : C[0, 1] \to \mathbb{R}$ bir Borel fonksiyonu olsun ve $D_h$, $h$'nin sürekli olmadığı yolların kümesi olsun. [[continuous-mapping-theorem|Dönüşüm teoremi]] (@thm:wconv-mapping) gereğince, $C[0, 1]$ üzerinde $X_n \Rightarrow X$ ile $\mathbb{P}(X \in D_h) = 0$ birlikte $h(X_n) \Rightarrow h(X)$ verir.

::: example ex:dnsk-functionals (Sürekli olanlar ve olmayanlar)
1. Maksimum süreklidir: $\lvert \max x - \max y \rvert \le \lVert x - y \rVert_\infty$. Aynısı $\min x$ için, $\max \lvert x \rvert$ için ve $x(1)$ için geçerlidir. $\int_0^1 f(x(t)) \, dt$ integrali her sürekli $f$ için süreklidir, çünkü $f$ sınırlı aralıklar üzerinde düzgün süreklidir.
2. $\lambda$ Lebesgue ölçüsü olmak üzere, sıfırın üstünde geçen zaman $A(x) = \lambda\{t \in [0, 1] : x(t) > 0\}$ sürekli değildir. Sabit $\frac1n$ yolları $0$ yoluna yakınsar, ama $A(\frac1n) = 1$ ve $A(0) = 0$'dır.
3. $\sup \emptyset = 0$ olmak üzere, son sıfır $g(x) = \sup\{t \in [0, 1] : x(t) = 0\}$ sürekli değildir. $x(t) = \lvert t - \frac12 \rvert$ olsun. $x + \frac1n$ yollarının sıfırı yoktur ve $g(x) = \frac12$'dir.
:::

Son ikisi için, $B$'nin kötü yollardan hemen hemen kesin olarak kaçındığını göstermeliyiz. Bu, @sec:dnsk-uses kısmında yapılır.

Birbirine yakın iki rastgele yol için de bir kurala ihtiyacımız var. P3'te bu kural gerçek değişkenler ve sabit bir limit için vardır (@thm:wconv-slutsky).

::: lemma lem:dnsk-close (Yakın rastgele elemanların limiti aynıdır)
$X_n$ ve $Y_n$, her bir $n$ için aynı olasılık uzayında, ayrılabilir bir $(M, d)$ metrik uzayının rastgele elemanları olsun. $X_n \Rightarrow X$ ise ve olasılıkta $d(X_n, Y_n) \to 0$ ise $Y_n \Rightarrow X$ olur.
:::

::: proof
Uzay ayrılabilirdir, dolayısıyla $d(X_n, Y_n)$ bir rastgele değişkendir. $f$, $c$ ile sınırlı ve $L$ sabitiyle Lipschitz olsun. Her $\varepsilon > 0$ için şu geçerlidir:
$$ \lvert \mathbb{E} f(X_n) - \mathbb{E} f(Y_n) \rvert \le L \varepsilon + 2c \, \mathbb{P}\big(d(X_n, Y_n) > \varepsilon\big) . $$
Demek ki sol tarafın üst limiti her $\varepsilon$ için en çok $L \varepsilon$'dur ve $0$'dır. Buradan her sınırlı Lipschitz $f$ için $\mathbb{E} f(Y_n) \to \mathbb{E} f(X)$ çıkar. Bu, @thm:wconv-portmanteau teoreminin 2. maddesidir.
:::

::: lean lem:dnsk-close
:::

::: check chk:dnsk-space
1. $\{x \in C[0, 1] : x(t) \le 1 \text{ şu değerlerin her biri için: } t\}$ kümesi kapalı mıdır? Zayıf yakınsaklık, bu kümenin olasılıkları için hangi eşitsizliği verir?
2. $x \mapsto \int_0^1 x(t)^2 \, dt$ fonksiyoneli $C[0, 1]$ üzerinde sürekli midir?
3. $x(0) = 0$ ve $A(x) = \frac12$ olan, $A$'nın sürekli olduğu bir $x$ yolu bulun.
:::
