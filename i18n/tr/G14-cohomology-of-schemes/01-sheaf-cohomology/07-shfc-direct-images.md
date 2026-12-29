---
title: "Yüksek direkt görüntüler"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/07-shfc-direct-images.md
source_hash: "0f988e79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $f : X \to Y$ morfizması, $X$'i, $Y$'nin $V$ açık kümelerinin üzerindeki $f^{-1}(V)$ kümelerine ayırır. $X$'in kohomolojisini iki adımda, önce küçük $V$'ler üzerinde, sonra $Y$ üzerinde hesaplayabilir misiniz? Bu kısım, $Y$ üzerinde birinci adımı tutan demetleri verir.

## Tanım

$f : X \to Y$ halkalı uzayların bir morfizması olsun. $f_\ast$ direkt görüntüsü, $(f_\ast\mathcal{F})(V) = \mathcal{F}(f^{-1}(V))$ ile, $\mathcal{O}_X$-modüllerini $\mathcal{O}_Y$-modüllerine gönderir ve soldan tamdır.

::: definition def:shfc-direct-image (Yüksek direkt görüntüler) {lean="none: the definition is left to a later pass, with the results that use it"}
$f_\ast$'ın $i$. sağ türetilmiş funktörüne $i$. **yüksek direkt görüntü** (higher direct image) $R^if_\ast : \mathsf{Mod}(\mathcal{O}_X) \to \mathsf{Mod}(\mathcal{O}_Y)$ denir.
:::

$Y$, halkası $\Gamma(X, \mathcal{O}_X)$ olan tek bir nokta ise $R^if_\ast\mathcal{F}$, $H^i(X, \mathcal{F})$'dir. Genel bir $Y$ için, $Y$'nin her küçük açık kümesi için bir tane olmak üzere, böyle grupların bir ailesidir.

::: proposition prop:shfc-direct-image (Yüksek direkt görüntülerin kuralları) {lean="none: Mathlib has the direct image of modules, and the statement on its derived functors is left to a later pass"}
$f : X \to Y$ halkalı uzayların bir morfizması, $\mathcal{F}$ bir $\mathcal{O}_X$-modülü ve $i \geq 0$ olsun.

1. $R^if_\ast\mathcal{F}$, $V \mapsto H^i(f^{-1}(V), \mathcal{F})$ ön demetine eşlik eden demettir. $\mathcal{F}$'nin gevşek modüllerle herhangi bir çözülümüyle hesaplanabilir. Değişmeli grup demeti olarak A10'un $R^if_\ast$'ıdır. $\mathcal{F}$ gevşek ise $i > 0$ için $R^if_\ast\mathcal{F} = 0$'dır.
2. $V \subseteq Y$ açık kümesi ve $f$'nin $g : f^{-1}(V) \to V$ kısıtlaması için $(R^if_\ast\mathcal{F})|_V = R^ig_\ast(\mathcal{F}|_{f^{-1}(V)})$'dir.
3. $f$, bir kapalı daldırma gibi, $Y$'nin bir kapalı alt kümesinin üzerine bir homeomorfizma ise $i > 0$ için $R^if_\ast\mathcal{F} = 0$'dır.
:::

::: proof

1. $\mathcal{F} \to \mathcal{G}^\bullet$ gevşek modüllerle bir çözülüm olsun. $f_\ast\mathcal{G}^\bullet$ kompleksinin $i$ derecesindeki kohomoloji demeti, $V \mapsto H^i(\mathcal{G}^\bullet(f^{-1}(V)))$ ön demetine eşlik eder ve bu grup, @thm:drvf-flasque gereğince $H^i(f^{-1}(V), \mathcal{F})$'dir. Bir injektif çözülüm bu türdendir (@lem:shfc-injective-flasque) ve $R^if_\ast\mathcal{F}$'yi hesaplar. Gevşek bir $\mathcal{F}$ için ön demet $i > 0$ derecelerinde $0$'dır. Demek ki gevşek modüller $f_\ast$ için asikliktir ve onlarla her çözülüm $R^if_\ast$'ı hesaplar (@thm:drvf-acyclic). A10'da değişmeli grup demetleri için aynı betimleme vardır (@thm:grss-leray).
2. İki yan da $V$ üzerinde aynı ön demete eşlik eder.
3. Bu durumda $f_\ast$ iki yandan tamdır: sapları, $f(X)$'in noktalarında $\mathcal{F}$'ninkiler, başka yerlerde $0$'dır.
:::

2\. madde gereğince $R^if_\ast\mathcal{F}$'yi $Y$'nin bir açık örtüsünün her kümesi üzerinde hesaplayabilirsiniz. Sonraki bölümler onu böyle inceler: önce $Y$'yi afin alırlar.

## Hedeften kaynağa geri

$R^qf_\ast\mathcal{F}$ demetleri ile $H^n(X, \mathcal{F})$ grubunu $E_2^{p,q} = H^p(Y, R^qf_\ast\mathcal{F}) \Rightarrow H^{p+q}(X, \mathcal{F})$ Leray spektral dizisi (@thm:grss-leray) birbirine bağlar. Bu bölüm için iki sonuç yeter.

::: corollary cor:shfc-leray (Leray dizisinin iki ucu) {lean="none: the statement uses higher direct images, which this library has not stated yet"}
$f : X \to Y$ halkalı uzayların bir morfizması ve $\mathcal{F}$ bir $\mathcal{O}_X$-modülü olsun.

1. Her $q > 0$ için $R^qf_\ast\mathcal{F} = 0$ ise her $i \geq 0$ için $H^i(X, \mathcal{F}) \cong H^i(Y, f_\ast\mathcal{F})$'dir. İzomorfizma $\Gamma(Y, \mathcal{O}_Y)$ üzerinde doğrusaldır.
2. Hiçbir hipotez olmadan şu tam dizi vardır:
$$ 0 \to H^1(Y, f_\ast\mathcal{F}) \to H^1(X, \mathcal{F}) \to H^0(Y, R^1f_\ast\mathcal{F}) \to H^2(Y, f_\ast\mathcal{F}) \to H^2(X, \mathcal{F}) . $$ {#eq:shfc-low-corner}
:::

::: proof

1. Spektral dizide yalnızca $q = 0$ satırı sıfırdan farklıdır (@fig:shfc-leray). Her diferansiyel bir sıfırda başlar ya da bir sıfırda biter, dolayısıyla $E_2^{i,0} = E_\infty^{i,0} = H^i(X, \mathcal{F})$'dir. Bunu bir çözülüm üzerinde de görebilirsiniz ve bu, doğrusal yapıyı verir. $\mathcal{F} \to \mathcal{G}^\bullet$ gevşek modüllerle bir çözülüm olsun. $f_\ast\mathcal{G}^\bullet$ kompleksinin kohomoloji demetleri $R^qf_\ast\mathcal{F}$'lerdir, dolayısıyla $f_\ast\mathcal{F}$'nin bir çözülümüdür ve terimleri gevşektir. İki grup da $\Gamma(Y, f_\ast\mathcal{G}^\bullet) = \Gamma(X, \mathcal{G}^\bullet)$'nin kohomolojisidir.
2. Bu, $f_\ast$ ve $\Gamma(Y, -)$ funktörleri için @eq:grss-five-term dizisidir.
:::

::: figure fig:shfc-leray {fig=g14-shfc-leray width=0.95}
Leray spektral dizisinin $E_2$ sayfası. Solda: alt köşe ve $H^0(Y, R^1f_\ast\mathcal{F})$'nin bir sınıfının $H^1(X, \mathcal{F})$'den gelip gelmediğini belirleyen biricik diferansiyel. Sağda: yalnızca $q = 0$ satırı sıfırdan farklıdır. Demek ki bu satır $X$'in kohomolojisidir.
:::

::: example ex:shfc-double-cover (Doğrunun bir çift örtüsü)
$k$, karakteristiği $2$'den farklı bir cisim ve $f : X \to Y$, $\mathbb{A}^1_k \to \mathbb{A}^1_k$, $t \mapsto s = t^2$ morfizması olsun. $t$'ye göre bir polinom, tam olarak bir biçimde $a(s) + b(s)t$'dir. Demek ki $f_\ast\mathcal{O}_X = \mathcal{O}_Y \oplus \mathcal{O}_Y t$'dir. Rankı $2$ olan bir serbest demettir ve $f$'nin her lifinin derecesi $2$'dir.

Lifler sonludur, ama bir değişmeli grup demeti için $R^1f_\ast$ sıfır olmak zorunda değildir. $U = X \setminus \{1, -1\}$ olmak üzere $\mathcal{F} = j_!\underline{\mathbb{Z}}_U$ olsun. O zaman @ex:shfc-sharp gereğince $H^1(X, \mathcal{F}) = \mathbb{Z}$'dir. $Y$'nin boş olmayan bir $V$ açık kümesi, $f^{-1}(V)$ üzerinde aynı sayımı verir. $1 \in V$ ise $f^{-1}(V)$ iki noktayı da içerir ve $H^1(f^{-1}(V), \mathcal{F}) = \mathbb{Z}$'dir. $1 \notin V$ ise $\mathcal{F}$, $f^{-1}(V)$ üzerinde sabit demettir ve grup $0$'dır. Demek ki $R^1f_\ast\mathcal{F}$, $Y$'nin $1$ noktasındaki $\mathbb{Z}$ gökdelen demetidir.

$f_\ast\mathcal{F}$'nin boş olmayan bir $V$ açık kümesi üzerindeki kesitleri $1 \in V$ ise $0$, değilse $\mathbb{Z}$'dir. Bu, $\underline{\mathbb{Z}}$'nin $Y \setminus \{1\}$'den sıfırla genişletmesidir. Bir noktada hiçbir şey eksik kalmaz, dolayısıyla $H^1(Y, f_\ast\mathcal{F}) = 0$'dır. @eq:shfc-low-corner dizisi $0 \to 0 \to \mathbb{Z} \to \mathbb{Z} \to 0$'dır: $X$ üzerindeki sınıf, $Y$'nin bir noktası üzerinde görülür.
:::

## Henüz bilmediklerimiz

Bir afin şema üzerindeki bir kuazi koherent demet için $H^i(X, \mathcal{F}) = 0$ olup olmadığını bilmiyoruz. $H^1(\mathbb{P}^1_k, \mathcal{O}(-r))$'nin alt uzaylarını bulduk, ama grupların kendilerini bulmadık. Bölüm 2, afin şemaların yüksek kohomolojisi olmadığını ispatlar. O zaman sonlu sayıda afin açık kümeden oluşan bir açık örtü, hesap için yeterince küçük bir kompleks verir.

::: check chk:shfc-direct-images

1. $j : U \to X$, @ex:shfc-two-point örneğinin uzayındaki açık noktanın içermesi olsun. $j_\ast\mathcal{F}$'yi ve her $i > 0$ için $R^ij_\ast\mathcal{F}$'yi hesaplayın.
2. $f : X \to Y$ ve $g : Y \to W$, $i > 0$ için $R^if_\ast\mathcal{F} = 0$ olan halkalı uzay morfizmaları olsun. $R^i(gf)_\ast\mathcal{F} \cong R^ig_\ast(f_\ast\mathcal{F})$ olduğunu gösterin.
3. @ex:shfc-double-cover örneğinde $U = X \setminus \{0\}$ alın. $R^1f_\ast(j_!\underline{\mathbb{Z}}_U)$'yu ve $H^1(X, j_!\underline{\mathbb{Z}}_U)$'yu hesaplayın.
:::
