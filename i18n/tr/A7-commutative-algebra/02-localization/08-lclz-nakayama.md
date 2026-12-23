---
title: "Yerel halkalar ve Nakayama lemması"
source: content/A7-commutative-algebra/02-localization/08-lclz-nakayama.md
source_hash: "86f54d23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yerel bir halka üzerinde Nakayama lemması, üreteçler hakkındaki soruları kalan sınıfı cismi üzerinde doğrusal cebire dönüştürür. A6 onu her halka için ispatladı (A6, @thm:jrad-nakayama): $M$ sonlu üreteçli ise ve $J$ Jacobson radikali için $JM = M$ ise $M = 0$'dır. Yerel bir halka üzerinde $J$, $\mathfrak{m}$ maksimal idealidir. Yerelleştirme her asalı bir yerel halkanın maksimal ideali yapar, dolayısıyla lemma artık $\operatorname{Spec} A$'nın her noktasının yakınında uygulanır.

::: proposition prop:lclz-generators (Bir asaldaki üreteçler)
$M$ sonlu üreteçli bir $A$-modül ve $\mathfrak{p}$ bir asal olsun. $M_{\mathfrak{p}}$'yi $A_{\mathfrak{p}}$ üzerinde üreten elemanların en küçük sayısı $\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$'dir. $M_{\mathfrak{p}}$'nin elemanları, ancak ve ancak görüntüleri bu vektör uzayını geriyorsa onu üretir.
:::

::: proof
@prop:lclz-local gereğince $A_{\mathfrak{p}}$ halkası, maksimal ideali $\mathfrak{p}A_{\mathfrak{p}}$ ve kalan sınıfı cismi $k(\mathfrak{p})$ olan bir yerel halkadır. $M_{\mathfrak{p}}$ modülü, $M$'nin üreteçlerinin görüntüleriyle üretilir. A6, @prop:jrad-minimal-generators önermesini ve A6, @cor:jrad-lift-generators sonucunu $A_{\mathfrak{p}}$ üzerinde $M_{\mathfrak{p}}$'ye uygulayın.
:::

::: lean prop:lclz-generators
:::

Bu vektör uzayı aynı zamanda $M \otimes_A k(\mathfrak{p})$'dir. Gerçekten, bir $R$ halkası üzerindeki bir $N$ modülü için $N \otimes_R R/I \cong N/IN$'dir ve A6, @thm:injf-localization-tensor gereğince $M \otimes_A k(\mathfrak{p}) \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k(\mathfrak{p})$'dir. Dolayısıyla sayım için yalnızca $k(\mathfrak{p})$'ye indirgenmiş bir sunum matrisi gerekir. $M$'nin $n$ üreteci varsa ve $P$'nin sütunları bunların bağıntılarını üretiyorsa $M \otimes_A k(\mathfrak{p})$, $\bar P$'nin, boyutu $n - \operatorname{rank}\bar P$ olan koçekirdeğidir. A6'nın Fitting idealleri (@def:talg-fitting-ideal) bu rankları bütün asallar için aynı anda kaydeder.

::: proposition prop:lclz-fitting-generators (Fitting idealleri yerel üreteçleri sayar)
$M$ sonlu üreteçli bir $A$-modül, $\mathfrak{p}$ bir asal ve $j \ge 0$ olsun. O zaman $M_{\mathfrak{p}}$, ancak ve ancak $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$ ise $j$ elemanla üretilir.
:::

::: lean prop:lclz-fitting-generators
:::

İspat @exr:lclz-fitting-generators alıştırmasındadır. İki adımı vardır. Yerelleştirme bir sunumu korur, dolayısıyla $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$'dir ve @lem:lclz-ideals gereğince bu, ancak ve ancak $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$ ise $A_{\mathfrak{p}}$'dir. Yerel bir halka üzerinde $M$'yi minimal bir üreteç kümesi üzerinde sunun. O zaman her bağıntının katsayıları $\mathfrak{m}$'nin içindedir, dolayısıyla en küçük üreteç sayısının altındaki Fitting idealleri $\mathfrak{m}$'nin içindedir.

$j = 0$ için bu, ancak ve ancak $\operatorname{Fitt}_0(M) \not\subseteq \mathfrak{p}$ ise $M_{\mathfrak{p}} = 0$ olduğunu söyler. Dolayısıyla $\operatorname{Supp} M = V(\operatorname{Fitt}_0(M))$'dir; bu, @thm:lclz-support içindeki $V(\operatorname{Ann}(M))$ ile aynı kapalı kümedir. İki ideal farklı olabilir: A6, @prop:talg-fitting-annihilator yalnızca $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$ verir.

::: example ex:lclz-fitting ($\mathbb{Z}$ üzerindeki bir modülün üreteçleri, asal asal)
$M$, şu matrisin koçekirdeği olsun:
$$ P = \begin{bmatrix} 2 & 4 & 0 \\ 2 & 14 & 10 \end{bmatrix} , $$
bu, iki üreteci ve üç bağıntısı olan bir modüldür. $2 \times 2$ minörler $20$, $20$ ve $40$'tır, dolayısıyla $\operatorname{Fitt}_0(M) = (20)$'dir. Matrisin elemanları $\operatorname{Fitt}_1(M) = (2)$ verir. $\operatorname{Fitt}_2(M) = \mathbb{Z}$ olduğundan $M_{(p)}$ modülü için $p = 2$'de $2$ üreteç, $p = 5$'te bir üreteç gerekir, öteki her asalda ise üreteç gerekmez. Gerçekten, $\operatorname{Ann}(M) = (10)$ olmak üzere $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$'dur. $2$ modülünde matris $0$'dır, $5$ modülünde rankı $1$'dir. `examples/A7/localize/` içindeki `Generators` fonksiyonu $n - \operatorname{rank}\bar P$'yi hesaplar ve testi bu sayıları kontrol eder (@fig:lclz-nakayama).
:::

::: figure fig:lclz-nakayama {fig=a7-lclz-nakayama width=0.9}
@ex:lclz-fitting örneğindeki modül için $M_{(p)}$'nin üreteçlerinin sayısı; her asal için noktalardan oluşan bir sütun. $V(\operatorname{Fitt}_1)$'in noktası olan $2$ üzerinde iki üreteç gerekir. $V(\operatorname{Fitt}_0)$'ın öteki noktası olan $5$ üzerinde bir üreteç gerekir. Başka yerlerde üreteç gerekmez.
:::

Fitting idealleri, bir idealin bir noktada nasıl daha çok üretece ihtiyaç duyabildiğini de gösterir. $A = k[x, y]$ ve $M = \mathfrak{m} = (x, y)$ olsun. $x$ ve $y$ üreteçlerinin $y \cdot x - x \cdot y = 0$ bağıntısı vardır ve $k[x, y]$ bir tek türlü çarpanlama bölgesi olduğundan bağıntılar $(y, -x)$'in katlarıdır. Dolayısıyla $\operatorname{Fitt}_0(\mathfrak{m}) = 0$ ve $\operatorname{Fitt}_1(\mathfrak{m}) = (x, y)$'dir. @prop:lclz-fitting-generators gereğince $\mathfrak{m}_{\mathfrak{p}}$, her $\mathfrak{p} \neq \mathfrak{m}$ asalında bir elemanla üretilir ve $\mathfrak{m}$'de iki elemana ihtiyaç duyar. Hiçbir zaman $0$ değildir, çünkü $\operatorname{Fitt}_0 = 0$ her asalın içindedir.

Nakayama lemması bir tensör çarpımının desteğini de hesaplar.

::: corollary cor:lclz-support-tensor (Bir tensör çarpımının desteği)
$M$ ve $N$ sonlu üreteçli $A$-modülleri için $\operatorname{Supp}(M \otimes_A N) = \operatorname{Supp} M \cap \operatorname{Supp} N$'dir.
:::

::: proof
A6, @thm:injf-localization-tensor gereğince $(M \otimes_A N)_{\mathfrak{p}} \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$'dir. $k = k(\mathfrak{p})$ diyelim. $k$ ile tensör çarpımı almak ve tensör çarpımının birleşme özelliğini kullanmak, iki vektör uzayının bir tensör çarpımı olan $(M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k) \otimes_k (N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k)$'yi verir. Bu, ancak ve ancak her iki çarpan da sıfırdan farklıysa sıfırdan farklıdır. @prop:lclz-generators gereğince bir çarpan, ancak ve ancak modül $\mathfrak{p}$'de $0$ ise $0$'dır ve aynısı, sonlu üreteçli olan $M_{\mathfrak{p}} \otimes N_{\mathfrak{p}}$ için de geçerlidir.
:::

::: lean cor:lclz-support-tensor
:::

Örneğin $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$'dir ve desteği $\{(2)\} = V(4) \cap V(6)$'dır. Sonlu üreteçlilik olmadan bu geçersizdir: her iki destek de $(2)$'yi içerdiği hâlde $\mathbb{Q} \otimes \mathbb{Z}/2 = 0$'dır.

Aynı sayım bu bölümün son olgusunu ispatlar. Yerel bir halka üzerinde sonlu üreteçli bir projektif modül serbesttir (A6, @prop:jrad-local-free). Dolayısıyla sonlu üreteçli bir $P$ projektif $A$-modülü için her $P_{\mathfrak{p}}$, rankı $\dim_{k(\mathfrak{p})} P \otimes_A k(\mathfrak{p})$ olan bir serbest modüldür. Projektif modüller yerel serbesttir ve @sec:lclz-local kısmındaki uyarı, yerel serbestin serbest demek olmak zorunda olmadığını gösterir.

::: pitfall
Bir modül her asalda $j$ üretece, bütünüyle ise $j$'den fazla üretece ihtiyaç duyabilir. $\mathbb{Z}[\sqrt{-5}]$'in $(2, 1 + \sqrt{-5})$ ideali, @sec:lclz-local kısmındaki uyarı gereğince her asalda bir elemanla üretilir, ama esas ideal değildir. Dolayısıyla yerel sayımlar, modülün üreteç sayısı için yalnızca bir alt sınır verir.
:::

::: check chk:lclz-nakayama
1. $M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$ olsun. $M_{(2)}$, $M_{(3)}$ ve $M_{(5)}$'in en küçük üreteç sayılarını bulun.
2. $M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$'nın $\operatorname{Fitt}_0$ ve $\operatorname{Fitt}_1$'ini bulun ve 1. soruyla karşılaştırın.
3. $A = k[x, y]$ içinde $\mathfrak{m} = (x, y)$ olsun. $\mathfrak{m}A_{\mathfrak{m}}$ kaç üretece ihtiyaç duyar?
:::
