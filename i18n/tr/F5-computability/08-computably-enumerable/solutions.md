---
title: Çözümler
source: content/F5-computability/08-computably-enumerable/solutions.md
source_hash: "8900c964"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cenum-sets
1. Evet. Karar verilebilirdir: $e$'yi çözün ve $0$ değerli bir bileşen arayın.
2. $P_{\pi_1(z)}$ programı $\pi_1(z)$ girdisinde $\pi_2(z)$ adım içinde duruyorsa $f(z) = \pi_1(z)$, aksi durumda $f(z) = 0$ olur. Boş program $P_0$ hemen durur, bu yüzden $0 \in K$.
3. $f$ tam olmalıdır, bu yüzden tanıklı bir çift olmayan bir $z$ için de $A$ içinde bir değer almalıdır.
:::

::: answer chk:cenum-complement
1. Evet. Karar verilebilirdir ve karar verilebilir kümeler h.s. kümedir.
2. $x$ girdisindeki duran çalışma $t$ adım sürüyorsa algoritma $t$. aşamada, yani $t + 1$ aşama sonra döner.
3. Hayır. Bu küme $\overline{K}$'dır (@prop:cenum-k-ce).
:::

::: answer chk:cenum-theories
1. @thm:rice-church içindeki dil için değil. Cümleler karar verilebilir bir küme oluşturur, bu yüzden @thm:cenum-complement geçerliliği karar verilebilir yapardı.
2. Liste yalnızca kelime ekler. Kural 3 ve 4 kelimeleri kısaltır, bu yüzden daha uzun bir türetim yine de $\mathrm{MU}$'ya ulaşabilir ve hiçbir sonlu aşama bunu dışlamaz.
3. $\sigma$ için ve $\neg \sigma$ için.
:::

::: answer chk:cenum-rice-shapiro
1. Tanım kümesi $5$'i içeren sonlu fonksiyonlar, örneğin $\{ (5, 0) \}$.
2. Sabit $0$ fonksiyonu tamdır ve onun altındaki hiçbir sonlu fonksiyon sabit $0$ değildir.
3. Hayır. Tümleyeni $\{ e : W_e \text{ sonsuzdur} \}$ birim fonksiyonunu içerir, onun sonlu parçalarının tanım kümeleri ise sonludur.
:::

::: answer chk:cenum-recursion
1. Her $e$, çünkü $\varphi_{\operatorname{pad}(e)} = \varphi_e$.
2. Her girdide kendi numarası $e$'yi çıktı olarak verir.
3. Teorem sayıları değil fonksiyonları karşılaştırır; $f(e) = e + 1$ için sabit sayı yoktur.
:::

::: answer chk:cenum-quines
1. Komut metni içerir, bu yüzden metin kendisinden daha uzun olurdu.
2. Girdisini yok sayar ve $z$'yi çıktı olarak verir.
3. $s$ şablonu $P_v$ rolünü, $s$'ye kendi tırnaklı biçimini veren `Sprintf(s, s)` ise $d$ rolünü oynar.
:::

::: answer chk:cenum-inseparable
1. İkisi için de evet: $\varphi_e(e)$'nin tek bir değeri vardır ve $A$ h.s. olduğu için küme de h.s.'dir.
2. Çift sayılar.
3. @sec:rice-programs içindeki $g$ ile, $e \in K$ ise $\varphi_{g(e)}$ sabit $0$ fonksiyonudur, değilse boştur. Böylece $g(e) \in A \cup B \iff e \in K$.
:::

## Alıştırmalar

::: solution exr:cenum-evens
1. HaltsIfEven programının tanım kümesi. 2 ve 3. Tam olan $x \mapsto 2x$ fonksiyonunun görüntü kümesi. 4. $\{ x : \exists y \, x = 2y \}$.
:::

::: solution exr:cenum-squares
$x \mapsto x^2$ tamdır ve hesaplanabilirdir, bu yüzden biçim 3 uygulanır. $f$ kesin artansa, tümevarımla $f(n) \ge n$ olur. Böylece $x$, ancak ve ancak $f(0), \dots, f(x)$ değerlerinden biri ise görüntü kümesindedir ve bunu bir program hesaplar. $K$ sonsuz olduğundan, $K$'nın artan sırayla bir listesi böyle bir $f$ olurdu ve $K$ karar verilebilir olurdu.
:::

::: solution exr:cenum-injective
$A$, tam ve hesaplanabilir bir $f$'nin görüntü kümesi olsun. $h(n) = f(m)$ olsun; burada $m$, $f(m)$'in $h(0), \dots, h(n - 1)$ arasında olmadığı en küçük sayıdır. $A$ sonsuz olduğundan böyle bir $m$ vardır, bu yüzden $h$ tamdır, bire birdir ve $A$ üzerine örtendir. Sonlu h.s. kümeler bu biçimde değildir, çünkü $\mathbb{N}$ üzerinde bire bir bir fonksiyonun görüntü kümesi sonsuzdur.
:::

::: solution exr:cenum-dlo
$\mathrm{DLO}$, sonlu $\{ < \}$ dilinde altı aksiyona sahiptir ve @prop:dfn-dlo-complete gereğince tamdır. @prop:cenum-complete-decidable uygulanır.
:::

::: solution exr:cenum-uniform
$(a, b, x)$ girdisinde $P_c$ programı, $P_a$ ve $P_b$ programlarını $x$ üzerinde sırayla birer adım çalıştırsın ve biri durunca dursun. $u(a, b) = s^2_1(c, a, b)$ olsun. $i$ için program önce $P_a$'yı $x$ üzerinde, sonra $P_b$'yi $x$ üzerinde çalıştırsın.
:::

::: solution exr:cenum-decidable-subset
$A$, tam ve hesaplanabilir bir $f$'nin görüntü kümesi olsun. $g(0) = f(0)$ olsun ve $g(n + 1) = f(m)$ olsun; burada $m$, $f(m) > g(n)$ olan en küçük sayıdır. $A$ sonsuz olduğundan $m$ vardır ve $g$ tamdır, hesaplanabilirdir ve kesin artandır. Görüntü kümesi $A$'nın sonsuz bir alt kümesidir ve @exr:cenum-squares gereğince karar verilebilirdir.
:::

::: solution exr:cenum-tot-diagonal
$\mathrm{Tot} \ne \emptyset$ olduğundan, h.s. ise tam ve hesaplanabilir bir $h$'nin görüntü kümesidir. Her $\varphi_{h(x)}$ tamdır, bu yüzden $g(x) = \Phi(h(x), x) + 1$ tamdır ve hesaplanabilirdir. $g$'nin bir indisi $\mathrm{Tot}$ içindedir, bu yüzden bir $x_0$ için $h(x_0)$'a eşittir. O zaman $g(x_0) = \varphi_{h(x_0)}(x_0) + 1 = g(x_0) + 1$ olur.
:::

::: solution exr:cenum-graph
$f = \varphi_e$ ise grafiği, @exr:murec-graph gereğince, biçim 4 olan $\{ (x, y) : \exists s \, [T(e, x, s) \wedge U(s) = y] \}$ kümesidir. Tersine, grafik karar verilebilir bir $Q$ ile $\{ (x, y) : \exists s \, Q(x, y, s) \}$ olsun. $x$ girdisinde $z = 0, 1, \dots$ için $Q(x, \pi_1(z), \pi_2(z))$ koşulunu arayın ve $\pi_1(z)$'yi çıktı olarak verin. Arama ancak ve ancak $f(x)$ tanımlı ise biter ve grafikte her $x$ için tek bir $y$ olduğundan $f(x)$ ile biter.
:::

::: solution exr:cenum-cofinite
Özdeşlik fonksiyonu sınıftadır ve hiçbir sonlu fonksiyon sınıfta değildir, çünkü sonlu bir tanım kümesinin tümleyeni sonsuzdur. @thm:cenum-rice-shapiro gereğince indis kümesi h.s. değildir. Tümleyeninin sınıfı boş fonksiyonu içerir ama birim fonksiyonunu içermez, bu yüzden o da h.s. değildir.
:::

::: solution exr:cenum-self-domain
$P_b$ programı $(z, x)$ girdisinde $x = z$ ise dursun, değilse sonsuza dek döngüde kalsın ve $f(z) = s^1_1(b, z)$ olsun. O zaman $W_{f(z)} = \{ z \}$ olur ve $f$'nin bir sabit noktası $e$ için $W_e = \{ e \}$ olur. $f(x) = x + 1$ fonksiyonunun bir sabit noktası ikinci $e$'yi verir.
:::

::: solution exr:cenum-finite-codes
$P_b$ programı $(u, x)$ girdisinde $u$'yu çözsün, $x$ tanım kümesindeyse $\theta_u(x)$'i çıktı olarak versin, değilse döngüde kalsın ve $t(u) = s^1_1(b, u)$ olsun. İstenen küme, $A$, $\mathcal{C}$'nin indis kümesi olmak üzere, $\{ u : u \text{ sonlu bir fonksiyonu kodlar} \} \cap t^{-1}(A)$ kümesidir. Birinci küme karar verilebilirdir, ikincisi ise @prop:cenum-union gereğince h.s.'dir.
:::

::: solution exr:cenum-converse
$\psi(x)$, $\overline{K}$ içindeki bir $x$ için tanımlıysa, $\psi$'nin $\{ x \}$ kümesine kısıtlaması $\mathcal{C}$ içinde bir sonlu parçadır. Tersine, $\mathcal{C}$ üyesinin üstündeki bir fonksiyon $\mathcal{C}$ içindedir. Şimdi s-m-n teoremiyle, yalnızca $x$'te tanımlı fonksiyonun bir indisi $t(x)$ olsun. O zaman $x \in \overline{K} \iff t(x) \in \{ e : \varphi_e \in \mathcal{C} \}$ olur, bu yüzden bu küme h.s. değildir.
:::

::: solution exr:cenum-index-inseparable
$C$ karar verilebilir olsun ve ikisini ayırsın. $z_0$ ve $z_1$, sabit $0$ ve sabit $1$ fonksiyonlarının indisleri olsun. $x \in C$ için $f(x) = z_1$, aksi durumda $f(x) = z_0$ olsun ve sabit noktası $e$ olsun. $e \in C$ ise $\varphi_e(0) = 1$ olur, bu yüzden $e$, $C$'den kaçınan ikinci kümededir. $e \notin C$ ise $\varphi_e(0) = 0$ olur, bu yüzden $e$, $C$'nin içinde kalan birinci kümededir.
:::

::: solution exr:cenum-simple
$S$ h.s.'dir, çünkü program onu listeler. Her $e$ en çok bir sayı ekler ve bu sayı $2e$'den büyüktür. Böylece $S$'nin en çok $n$ üyesi $2n + 1$'in altındadır ve $\overline{S}$ bu sayılardan en az $n + 1$ tanesini içerir. $W_e$ sonsuzsa $2e$'nin üstünde bir üyesi vardır, bu yüzden $S$, $W_e$ ile kesişir ve $W_e \not\subseteq \overline{S}$ olur. $S$ karar verilebilir olsaydı, $\overline{S}$, $\overline{S}$ içinde sonsuz bir h.s. küme olurdu.
:::

::: solution exr:cenum-kleene1938
$\psi$ verilsin. $P_b$ programı $(z, x)$ girdisinde $\psi(z, x)$'i hesaplasın ve $f(z) = s^1_1(b, z)$ olsun. $f$'nin bir sabit noktası $e$ için $\varphi_e(x) \simeq \varphi_{f(e)}(x) \simeq \psi(e, x)$ olur. Tersine, $f$ verilsin ve Kleene biçimini $\psi(z, x) \simeq \Phi(f(z), x)$ üzerine uygulayın.
:::

::: solution exr:cenum-thompson1984
$\psi(z, x)$; $x = L$ ise $L'$, $x = s$ ise $z$, aksi durumda $h(x)$ olsun. Bu fonksiyon hesaplanabilirdir, bu yüzden @exr:cenum-kleene1938 bize $\varphi_e(x) = \psi(e, x)$ olan bir $e$ verir. $e$ ile derlenince temiz kaynak $s$, $e$'nin kendisine dönüşür ve bu da $L$'yi yine $L'$'ye çevirir. Arka kapının kaynağına bir daha hiç ihtiyaç olmaz.
:::

::: solution exr:cenum-compute
1. $56$ üye. Eksik sayılar $22$, $30$, $39$, $49$ ve $60$'tır ve bunların programları $\mathrm{dec}(0, 1)$ döngüsüyle başlar.
2. `TestComputeExercise` testinin kontrol ettiği gibi $6765$ döndürür. $1000$ birim yakıtla başarısız olur, çünkü sabit nokta küçük değerleri çok kez yeniden hesaplar.
3. Bir cevap, hiçbir satırın sekme istememesi için şablonu en üst düzeyde tutar:

```text
package main

import "fmt"

var s = "package main\n\nimport \"fmt\"\n\nvar s = %q\n\nfunc main() { fmt.Printf(s, s) }\n"

func main() { fmt.Printf(s, s) }
```

`go run main.go` çıktısı dosyanın kendisidir, bayt bayt aynıdır ve `gofmt` onu olduğu gibi bırakır. Bir test programı çalıştırıp çıktısını `os.ReadFile("main.go")` ile karşılaştırabilir.
:::

::: solution exr:cenum-lean
```lean
theorem ce_and_co_ce {p : ℕ → Prop} [DecidablePred p] (h1 : REPred p)
    (h2 : REPred fun n => ¬p n) : ComputablePred p :=
  ComputablePred.computable_iff_re_compl_re.2 ⟨h1, h2⟩
```

Bu, @thm:cenum-complement teoreminin bir yönüdür.
:::
