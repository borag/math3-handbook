---
title: "Weyl lemması"
source: content/N9-partial-differential-equations/03-laplace-equation/07-plp-weyl.md
source_hash: "36ac00fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $u$'nun türevlerini içermeyen bir denklem

$C_c^\infty(U)$, $U$ üzerindeki, her mertebeden sürekli türevi olan ve $U$'nun kompakt bir alt kümesinin dışında $0$ olan $\varphi$ fonksiyonlarının kümesi olsun. $u$, $U$ üzerinde $C^2$ sınıfından olsun. Her değişkende iki kısmi integrasyon türevleri taşır:
$$ \int_U \Delta u \, \varphi \, dx = \int_U u \, \Delta \varphi \, dx \qquad \text{şu fonksiyonların her biri için: } \varphi \in C_c^\infty(U) . $$ {#eq:plp-parts}
Sınır terimi yoktur, çünkü $\varphi$, $\partial U$'nun yakınında $0$'dır. ($\varphi u$'yu ve öteki çarpımları $\mathbb{R}^n$'ye $0$ ile genişletin ve doğrular üzerinden integral alın.) Demek ki harmonik bir $u$ için bütün $\varphi$'lerle $\int_U u \, \Delta\varphi \, dx = 0$'dır.

Sağ taraf $u$'nun hiçbir türevini gerektirmez. Her [[locally-integrable-function|yerel integrallenebilir]] $u$ fonksiyonu için anlamlıdır. Sıçramaları ya da kırıkları olan bir fonksiyon bu özdeşliği sağlayabilir mi? Başka denklemler için bu olur. $u_{tt} = u_{xx}$ dalga denklemi için $F(x - t)$ fonksiyonu, yerel integrallenebilir her $F$ ile, karşılık gelen özdeşliği sağlar. Laplace denkleminin böyle çözümleri yoktur.

::: theorem thm:plp-weyl (Laplace operatörü için Weyl lemması) {lean="none: Mathlib has no Weyl lemma for weakly harmonic functions or distributions"}
$u$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde yerel integrallenebilir olsun ve şu sağlansın:
$$ \int_U u \, \Delta \varphi \, dx = 0 \qquad \text{şu fonksiyonların her biri için: } \varphi \in C_c^\infty(U) . $$ {#eq:plp-weyl}
O zaman $U$ üzerinde, hemen her yerde $u = v$ olan tek bir $v$ harmonik fonksiyonu vardır.
:::

::: proof
Planın dört adımı vardır. $u$'yu kesip yumuşatın. Pürüzsüz fonksiyonların daha küçük bir küme üzerinde harmonik olduğunu gösterin. Düzgün yakınsadıklarını gösterin. Sonra limitleri birleştirin.

*Adım 1.* $V$, kapanışı kompakt ve $\bar V \subset U$ olan bir açık küme olsun. $W = \{ x : \operatorname{dist}(x, \bar V) \le \delta \}$ kompakt kümesi $U$ içinde kalacak biçimde bir $\delta > 0$ seçin. $W$ üzerinde $g = u$, başka yerlerde $g = 0$ olsun. O zaman $g \in L^1(\mathbb{R}^n)$'dir, çünkü $u$, $W$ kompakt kümesi üzerinde integrallenebilirdir. $\varphi$ bir [[mollifier|yumuşatıcı]] olsun. @prop:lsp-mollify gereğince $g_\varepsilon = g * \varphi_\varepsilon$, $\varepsilon \to 0$ iken $L^1(\mathbb{R}^n)$'de $g$'ye yakınsar. @sec:lsp-convolution kısmında bu önermeden sonra gelen metin gereğince $g_\varepsilon$'un her mertebeden sürekli türevi vardır ve türevler $\varphi_\varepsilon$'un üzerine düşer.

*Adım 2.* $x \in V$ ve $0 < \varepsilon < \delta$ olsun. $\psi(y) = \varphi_\varepsilon(x - y)$ fonksiyonu $|x - y| \ge \varepsilon$ için $0$'dır. Demek ki $W$'nin kompakt bir alt kümesinin dışında $0$'dır ve $\psi \in C_c^\infty(U)$'dur. $W$ üzerinde $g = u$'dur. $x - y$'nin bir fonksiyonu için $x$'e göre ve $y$'ye göre ikinci türevler aynıdır. Dolayısıyla şu geçerlidir:
$$ \Delta g_\varepsilon(x) = \int g(y) \, \Delta_x \varphi_\varepsilon(x - y) \, dy = \int_U u(y) \, \Delta \psi(y) \, dy = 0 . $$ {#eq:plp-weyl-mollified}
Demek ki her $\varepsilon < \delta$ için $g_\varepsilon$, $V$ üzerinde harmoniktir.

*Adım 3.* $K \subset V$ kompakt olsun ve $r > 0$, her $x \in K$ için $\bar B(x, r) \subseteq V$ olacak biçimde olsun. $x \in K$ ve $\varepsilon, \eta < \delta$ için, $g_\varepsilon - g_\eta$'nın ortalama değer özelliği şunu verir:
$$ |g_\varepsilon(x) - g_\eta(x)| \le \frac{1}{\omega_n r^n} \int_{B(x, r)} |g_\varepsilon - g_\eta| \, dy \le \frac{1}{\omega_n r^n} \, \lVert g_\varepsilon - g_\eta \rVert_1 . $$ {#eq:plp-l1-to-sup}
Sağ taraf $x$'e bağlı değildir ve $\varepsilon, \eta \to 0$ iken $0$'a yakınsar. Demek ki $\varepsilon = \frac1k$, $k \to \infty$ için fonksiyonlar $V$'nin her kompakt alt kümesi üzerinde düzgün yakınsar. @prop:plp-limits gereğince $v_V$ limiti $V$ üzerinde harmoniktir. Kompakt bir $K \subset V$ üzerinde fonksiyonlar $L^1(K)$'de $g = u$'ya da yakınsar. Dolayısıyla $\int_K |u - v_V| \, dx = 0$'dır ve $K$ üzerinde hemen her yerde $u = v_V$'dir. $V$, kompakt kümelerin sayılabilir bir birleşimi olduğundan $V$ üzerinde hemen her yerde $u = v_V$'dir.

*Adım 4.* $V_j = \{ x \in U : |x| < j, \ \operatorname{dist}(x, \mathbb{R}^n \setminus U) > \frac1j \}$ olsun; $U = \mathbb{R}^n$ ise ikinci koşul konmaz. Bu kümeler açıktır ve $U$'ya doğru artar; kapanışları $U$'nun kompakt alt kümeleridir. $v_j$, adım 3'ün $V_j$ için verdiği harmonik fonksiyon olsun. $V_j$ üzerinde $v_j$ ve $v_{j+1}$'in ikisi de hemen her yerde $u$'ya eşittir. Bunlar süreklidir ve bir noktada farklı olan iki sürekli fonksiyon, ölçüsü pozitif olan bir yuvar üzerinde farklıdır. Demek ki $V_j$ üzerinde $v_{j+1} = v_j$'dir. O zaman $x \in V_j$ için $v(x) = v_j(x)$, $U$ üzerinde bir $v$ harmonik fonksiyonu tanımlar ve hemen her yerde $u = v$'dir, çünkü sayılabilir sayıda sıfır ölçülü kümenin birleşimi sıfır ölçülüdür. Sürekli fonksiyonlar hakkındaki aynı akıl yürütme $v$'nin biricik olduğunu gösterir.
:::

Bu, **Laplace operatörü için Weyl lemması**dır (Weyl's lemma for the Laplacian). Weyl onu, sınır problemlerini ortogonal izdüşümle çözmek için kullandı [@weyl1940]. Orada önce integrallenebilir fonksiyonların bir uzayında bir fonksiyon bulunur, sonra onun pürüzsüz olduğu ispatlanır. Bölüm 7, Laplace operatörünün özfonksiyonları için bu yolu izler.

İspatın özü @eq:plp-l1-to-sup eşitsizliğidir: harmonik fonksiyonlar için integrallerin yakınsamasından düzgün yakınsama çıkar. Burada yumuşatıcının radyal olması gerekmez. Radyal bir yumuşatıcıyla @eq:plp-mollified daha fazlasını söyler. Bir harmonik fonksiyon yumuşatıldığında, @fig:plp-mollify ile gösterildiği gibi, hiç değişmez.

::: figure fig:plp-mollify {fig=n9-plp-mollify width=0.95}
Düzlemde $\varepsilon = 0.4$ yarıçaplı radyal bir yumuşatıcıyla yumuşatılmış kopyalar, $x_2 = 0$ doğrusu üzerinde. (a) $e^{x_1} \cos x_2$ harmonik fonksiyonu için kopya (noktalar) grafiğin üzerindedir. (b) $|x_1|$ için kopya (kesikli) $|x_1| < \varepsilon$ için grafikten farklıdır.
:::

::: example ex:plp-weyl-kink (Bir kırık görülür)
$\mathbb{R}^n$ üzerinde $u(x) = |x_1|$ olsun. Bu fonksiyon $x_1 \ne 0$ için harmoniktir. @eq:plp-weyl özdeşliği doğru mudur? $\varphi \in C_c^\infty(\mathbb{R}^n)$ için, $j \ge 2$ olan $|x_1| \, \partial_j^2 \varphi$ terimlerinin integrali, önce $x_j$ üzerinden alınınca, $0$'dır. $j = 1$ için, $x_1 > 0$ üzerinde ve $x_1 < 0$ üzerinde iki kısmi integrasyon şunu verir:
$$ \int_{-\infty}^\infty |x_1| \, \partial_1^2 \varphi \, dx_1 = 2 \varphi(0, x_2, \dots, x_n) . $$
Demek ki $\int u \, \Delta\varphi \, dx = 2 \int_{\mathbb{R}^{n-1}} \varphi(0, x') \, dx'$'dür ve bu, bütün $\varphi$'ler için birden $0$ değildir. Kırık, $x_1 = 0$ düzlemi üzerindeki bir yük tabakası gibi davranır.
:::

::: check chk:plp-weyl
1. $\mathbb{R}^2$ üzerinde, $x_1$ rasyonelse $u = 1$, değilse $u = x_2$ olsun. @eq:plp-weyl geçerli midir? $v$ nedir?
2. $U$ üzerindeki $u_k$ harmonik fonksiyonları, her $K \subset U$ kompakt kümesi için $L^1(K)$'de $u$'ya yakınsıyor. $u$'nun, sıfır ölçülü bir küme üzerinde değiştirildikten sonra harmonik olduğunu gösterin.
3. Adım 1'de neden $V = U$ alamayız?
:::
