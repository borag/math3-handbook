---
title: Alıştırmalar
source: content/F5-computability/08-computably-enumerable/exercises.md
source_hash: "7fedb55e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cenum-evens {level=1}
Çift sayılar kümesini @thm:cenum-equivalent-forms içindeki dört biçimin her birinde tanımlayın.
:::

::: exercise exr:cenum-squares {level=1}
$x \mapsto x^2$ fonksiyonunun görüntü kümesinin h.s. olduğunu gösterin. Sonra kesin artan her tam hesaplanabilir fonksiyonun görüntü kümesinin karar verilebilir olduğunu gösterin. Hiçbir programın $K$ kümesinin elemanlarını artan sırayla yazdıramayacağı sonucunu çıkarın.
:::

::: exercise exr:cenum-injective {level=1}
Her sonsuz h.s. kümenin, birebir bir tam hesaplanabilir fonksiyonun görüntü kümesi olduğunu gösterin. Hangi h.s. kümeler böyle değildir?
:::

::: exercise exr:cenum-dlo {level=1}
Uç noktasız yoğun doğrusal sıralamaların $\mathrm{DLO}$ teorisinin karar verilebilir olduğunu gösterin. @prop:dfn-dlo-complete önermesini kullanın.
:::

::: exercise exr:cenum-uniform {level=2}
Her $a$ ve $b$ için $W_{u(a, b)} = W_a \cup W_b$ ve $W_{i(a, b)} = W_a \cap W_b$ olacak şekilde, iki argümanlı $u$ ve $i$ tam hesaplanabilir fonksiyonlarını bulun.
:::

::: exercise exr:cenum-decidable-subset {level=2}
Her sonsuz h.s. kümenin sonsuz bir karar verilebilir alt kümesi olduğunu gösterin.
:::

::: exercise exr:cenum-tot-diagonal {level=2}
$\mathrm{Tot}$ kümesinin h.s. olmadığını @thm:cenum-rice-shapiro kullanmadan gösterin. $\mathrm{Tot}$ kümesinin tam hesaplanabilir bir $h$ fonksiyonunun görüntü kümesi olduğunu varsayın ve $x \mapsto \varphi_{h(x)}(x) + 1$ fonksiyonuna bakın.
:::

::: exercise exr:cenum-graph {level=2}
Bir $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ kısmi fonksiyonunun ancak ve ancak $\{ (x, y) : f(x) = y \}$ grafiği h.s. ise hesaplanabilir olduğunu gösterin.
:::

::: exercise exr:cenum-cofinite {level=2}
$\{ e : \mathbb{N} \setminus W_e \text{ sonlu} \}$ kümesinin ne h.s. ne de ko-h.s. olduğunu gösterin.
:::

::: exercise exr:cenum-self-domain {level=2}
$W_e = \{ e \}$ olacak şekilde bir $e$ bulunduğunu ve $P_e$ ile $P_{e + 1}$ programlarının aynı fonksiyonu hesapladığı bir $e$ bulunduğunu gösterin.
:::

::: exercise exr:cenum-finite-codes {level=3}
Tanım kümesi $x_1 < \dots < x_k$ olan sonlu bir $\theta$ fonksiyonunu $\operatorname{code}(\pi(x_1, \theta(x_1)), \dots, \pi(x_k, \theta(x_k)))$ ile kodlayın. $\mathcal{C}$ bir h.s. sınıf olsun. $\mathcal{C}$ içindeki sonlu fonksiyonların kodlarının kümesinin h.s. olduğunu gösterin.
:::

::: exercise exr:cenum-converse {level=3}
$\mathcal{C}$, $\overline{K}$ kümesinin bir noktasında tanımlı olan kısmi hesaplanabilir $\psi$ fonksiyonlarının sınıfı olsun. $\mathcal{C}$ sınıfının @thm:cenum-rice-shapiro içindeki özelliğe sahip olduğunu ama h.s. olmadığını gösterin.
:::

::: exercise exr:cenum-index-inseparable {level=3}
@thm:cenum-recursion kullanarak $\{ e : \varphi_e(0) = 0 \}$ ve $\{ e : \varphi_e(0) = 1 \}$ kümelerinin özyinelemeli ayrılamaz olduğunu gösterin.
:::

::: exercise exr:cenum-simple {level=3}
Post, $\overline{S}$ kümesi sonsuz olan ve hiçbir sonsuz h.s. küme içermeyen bir h.s. $S$ kümesine *basit* dedi [@post1944]. Bir program bütün $e$, $x$ ve $t$ değerleri üzerinde dönüşümlü yürütme yapsın ve her $e$ için $W_e$ içinde bulduğu ilk $x > 2e$ sayısını $S$ kümesine koysun. $S$ kümesinin basit olduğunu ve karar verilebilir olmadığını gösterin.
:::

::: exercise exr:cenum-kleene1938 {level=4 source=kleene1938}
Kleene özyineleme teoremini şu biçimde ifade etti: her kısmi hesaplanabilir $\psi(z, x)$ için, öyle bir $e$ vardır ki her $x$ için $\varphi_e(x) \simeq \psi(e, x)$ olur. Bunu @thm:cenum-recursion teoreminden çıkarın ve @thm:cenum-recursion teoremini bundan çıkarın.
:::

::: exercise exr:cenum-thompson1984 {level=4 source=thompson1984}
Thompson'ın derleyicisini modelleyin. $h$ tam ve hesaplanabilir olsun, yani dürüst derleyici. $L \ne s$ ve $L'$ birer sayı olsun: oturum açma programı, bir derleyicinin kaynağı ve arka kapısı olan bir oturum açma programı. $\varphi_e(L) = L'$, $\varphi_e(s) = e$ ve diğer bütün $x$ için $\varphi_e(x) = h(x)$ olacak şekilde bir $e$ bulunduğunu gösterin. Temiz kaynak $s$ verildiğinde $e$'nin neden kendini yeniden ürettiğini açıklayın.
:::

::: exercise exr:cenum-compute {level=2 compute=true}
`examples/F5/ce` Go paketini kullanın.

1. `EnumerateK(60)` çağrısını çalıştırın. $K$ kümesinin kaç elemanını listeliyor ve $60$'a kadar hangi sayılar eksik?
2. Testlerde `fact` faktöriyel için nasıl bir dönüştürücüyse, Fibonacci sayıları için bir dönüştürücü yazın ve sabit noktasını $20$ üzerinde çalıştırın. $1000$ birim yakıtla bitiyor mu?
3. `main` paketinde, kendi metnini `fmt.Printf` ile yazdıran bir Go programı yazın. `TestQuine` testinin yaptığı gibi, çıktısını dosyayla bayt bayt karşılaştıran bir test de yazın.
:::

::: exercise exr:cenum-lean {level=2 lean=true}
Lean ve Mathlib ile, `DecidablePred` örneği olan bir `p : ℕ → Prop` yüklemi için `REPred p` ve `REPred fun n => ¬p n` koşullarının yüklemin hesaplanabilir olduğunu gerektirdiğini ispatlayın. `ComputablePred.computable_iff_re_compl_re` kullanın ve bunun bu bölümün hangi teoremi olduğunu söyleyin.
:::

::: lean exr:cenum-lean
:::
