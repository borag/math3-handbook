---
title: "Pürüzsüz fonksiyonlar yoğundur"
source: content/N11-elliptic-equations/01-sobolev-spaces/04-esb-density.md
source_hash: "0b256fb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Açık kümenin içinde

$W^{k,p}(U)$'nun tanımı limitlerden değil, test fonksiyonlarından söz eder. Şimdi her elemanın pürüzsüz fonksiyonların bir limiti olduğunu gösteriyoruz. İki araç gerekir: @sec:esb-weak kısmındaki yumuşatma ve pürüzsüz bir fonksiyonla çarpma.

::: lemma lem:esb-leibniz (Pürüzsüz bir çarpan)
$1 \le p \le \infty$ ve $u \in W^{1,p}(U)$ olsun; $\zeta \in C^\infty(U)$ sınırlı ve birinci türevleri sınırlı olsun. O zaman $\zeta u \in W^{1,p}(U)$ ve $\partial_i (\zeta u) = \zeta \, \partial_i u + u \, \partial_i \zeta$'dır. $u \in W^{k,p}(U)$ ise ve $\zeta$'nın $k$ mertebesine kadar bütün türevleri sınırlıysa, Leibniz kuralıyla, $\zeta u \in W^{k,p}(U)$'dur.
:::

::: proof
Bir $\varphi$ test fonksiyonu için $\zeta \varphi$ çarpımı da bir test fonksiyonudur ve şu geçerlidir:
$$ \int_U \zeta u \, \partial_i \varphi \, dx = \int_U u \, \big( \partial_i (\zeta \varphi) - \varphi \, \partial_i \zeta \big) \, dx = -\int_U (\zeta \, \partial_i u + u \, \partial_i \zeta) \, \varphi \, dx . $$
Parantez içindeki fonksiyon $L^p(U)$'dadır. $k > 1$ için bunu $u$'nun türevlerine, mertebe mertebe, uygulayın.
:::

::: proposition prop:esb-local-approximation (İçeride yaklaşım)
$1 \le p < \infty$ ve $u \in W^{k,p}(U)$ olsun.

1. $V \Subset U$ ise $\varepsilon \to 0$ iken $W^{k,p}(V)$'de $u * \rho_\varepsilon \to u$'dur.
2. $U$'nun kompakt bir alt kümesinin dışında hemen her yerde $u = 0$ ise $u \in W_0^{k,p}(U)$'dur.
3. $C_c^\infty(\mathbb{R}^n)$, $W^{k,p}(\mathbb{R}^n)$'de yoğundur, dolayısıyla $W_0^{k,p}(\mathbb{R}^n) = W^{k,p}(\mathbb{R}^n)$'dir.
:::

::: proof
*Madde 1.* @lem:esb-mollify gereğince küçük $\varepsilon$'lar için $V$ üzerinde $\partial^\alpha (u * \rho_\varepsilon) = (\partial^\alpha u) * \rho_\varepsilon$'dur. @prop:lsp-mollify gereğince bu, $L^p(V)$'de $\partial^\alpha u$'ya yakınsar. Onu kullanmak için, $\bar V$'nin $U$ içindeki kompakt bir komşuluğunun dışında $\partial^\alpha u = 0$ koyun.

*Madde 2.* Küçük $\varepsilon$'lar için $u * \rho_\varepsilon$ fonksiyonları $U$'nun ortak bir kompakt alt kümesinin dışında $0$'dır, dolayısıyla test fonksiyonlarıdır. 1\. madde gereğince yakınsarlar.

*Madde 3.* $\chi$, $\bar B_1$ için, desteği $B_2$'de olan bir kesme fonksiyonu ve $\chi_R(x) = \chi(\frac xR)$ olsun. $\chi_R$'nin $j$ mertebesinden türevleri en çok $C R^{-j}$'dir. Demek ki Leibniz kuralı ve baskın yakınsaklık gereğince $R \to \infty$ iken $W^{k,p}(\mathbb{R}^n)$'de $\chi_R u \to u$'dur. $\chi_R u$ fonksiyonları 2. madde gereğince $W_0^{k,p}(\mathbb{R}^n)$'dedir.
:::

## Meyers ve Serrin teoremi

$\partial U$'nun yakınında yumuşatıcının yarıçapı küçülmelidir. Bu, $U$'nun her katmanı için birer yarıçapla olanaklıdır.

::: theorem thm:esb-meyers-serrin (Meyers-Serrin teoremi)
$U$ herhangi bir açık küme ve $1 \le p < \infty$ olsun. O zaman $C^\infty(U) \cap W^{k,p}(U)$'daki fonksiyonlar $W^{k,p}(U)$'da yoğundur. Bu, **Meyers-Serrin teoremi**dir (Meyers-Serrin theorem).
:::

::: proof
Plan: $u$'yu ince katmanlarda yaşayan parçalara ayırın, her parçayı kendine ait bir yarıçapla yumuşatın ve toplayın.

*Katmanlar.* $j \ge 1$ için $U_j$, $|x| < j$ olan ve $\mathbb{R}^n \setminus U$'ya uzaklığı $\frac1j$'den büyük olan bütün $x \in U$'ların kümesi olsun ve $U_0 = U_{-1} = \emptyset$ olsun. O zaman $\bar U_j$, $U_{j+1}$'in kompakt bir alt kümesidir ve $U$, $U_j$'lerin birleşimidir. $K_j = \bar U_j \setminus U_{j-1}$ kompakt kümesi $V_j = U_{j+1} \setminus \bar U_{j-2}$ açık kümesinin içindedir (@fig:esb-meyers-serrin). $K_j$ kümeleri $U$'yu örter ve $U_m$, $V_j$ ile yalnızca $j \le m + 1$ için kesişir.

*Parçalar.* $\eta_j$, $K_j$ için, desteği $V_j$'de olan bir kesme fonksiyonu olsun. $U$'nun her noktasının yakınında yalnızca sonlu sayıda $\eta_j$, $0$'dan farklıdır, dolayısıyla $\sigma = \sum_j \eta_j$ pürüzsüzdür ve $U$ üzerinde $\sigma \ge 1$'dir. $\zeta_j = \frac{\eta_j}{\sigma}$ fonksiyonları, $U$ üzerinde $\sum_j \zeta_j = 1$ olan test fonksiyonlarıdır.

*Yumuşatma.* $u \in W^{k,p}(U)$ ve $\delta > 0$ olsun. $\zeta_j u$ fonksiyonu $V_j$'nin kompakt bir alt kümesinin dışında $0$'dır. @prop:esb-local-approximation gereğince $\varepsilon_j > 0$'ı, $w_j = (\zeta_j u) * \rho_{\varepsilon_j}$, $C_c^\infty(V_j)$'de olacak ve şu geçerli olacak biçimde seçebiliriz:
$$ \lVert w_j - \zeta_j u \rVert_{W^{k,p}(U)} \le 2^{-j} \delta . $$

*Toplama.* $v = \sum_j w_j$ olsun. Her $U_m$ üzerinde yalnızca $j \le m + 1$ olan terimler $0$'dan farklıdır, dolayısıyla $v$, $U$'da pürüzsüzdür. $U_m$ üzerinde $v - u = \sum_{j \le m+1} (w_j - \zeta_j u)$'dur, dolayısıyla $\lVert v - u \rVert_{W^{k,p}(U_m)} \le \delta$'dır. $m \to \infty$ için monoton yakınsaklık $\lVert v - u \rVert_{W^{k,p}(U)} \le \delta$ verir. Demek ki $v \in W^{k,p}(U)$'dur ve $v$, $u$'ya yakındır.
:::

::: figure fig:esb-meyers-serrin {fig=n11-esb-meyers-serrin width=0.7}
Bir $U$ açık kümesinde $U_1, U_2, \dots$ kümeleri. Bir $V_j = U_{j+1} \setminus \bar U_{j-2}$ katmanı boyalıdır; içindeki $K_j$ kompakt kümesi daha koyu bir tondadır. Küçük diskler yumuşatıcının her katmandaki $\varepsilon_j$ yarıçapını gösterir. Bu yarıçap sınırda $0$'a yakınsar.
:::

Demek ki @sec:esb-opening kısmının iki adayı aynı uzaydır: zayıf türevleri $L^p$'de olan fonksiyonlar ve pürüzsüz fonksiyonların limitleri. $U$ üzerinde hiçbir koşul gerekmez. Bedeli, pürüzsüz fonksiyonların $\partial U$'da kötü davranabilmesidir.

::: pitfall pit:esb-boundary-smooth (İçeride pürüzsüz olmak, sınıra kadar pürüzsüz olmak değildir)
$U$, $[0, 1) \times \{0\}$ doğru parçası çıkarılmış birim disk olsun; $u$ ise $\theta \in (0, 2\pi)$ açısının, $\frac14 \le r \le \frac34$ için $1$, $r = 0$ ve $r = 1$'in yakınında $0$ olan bir $\eta(r)$ kesme fonksiyonuyla çarpımı olsun. O zaman $u$, $U$'da pürüzsüzdür ve bütün $p$'ler için $W^{1,p}(U)$'dadır. Ama $u$, $\bar U$ üzerinde, yani kapalı disk üzerinde, $C^1$ sınıfından $v$ fonksiyonlarının bir limiti değildir. Böyle $v$'ler şunu sağlar:
$$ \int_{B_1} v \, \partial_2 \varphi \, dx = -\int_{B_1} \partial_2 v \, \varphi \, dx \qquad \text{şunlar için: } \varphi \in C_c^\infty(B_1) , $$
$u$ da sağlardı. Ama $u$, doğru parçası üzerinde $2\pi$ sıçrar ve kısmi integrasyon ek olarak $2\pi \int_0^1 \eta(r) \varphi(r, 0) \, dr$ verir.
:::

$p = \infty$ için teorem yanlıştır. $v_j$ pürüzsüz fonksiyonları $W^{1,\infty}(-1, 1)$'de $|x|$'e yakınsarsa $v_j'$ düzgün yakınsar ve limit süreklidir. Ama $\operatorname{sgn}$ hiçbir sürekli fonksiyonla hemen her yerde aynı değildir.

::: check chk:esb-density
1. $C_c^\infty(U)$, $L^p(U)$'da yoğun mudur? $U = (0, 1)$ için $W^{1,p}(U)$'da yoğun mudur? $u = 1$ alın.
2. @thm:esb-meyers-serrin teoreminin ispatı $p < \infty$ olduğunu nerede kullanır?
3. $u \in W^{1,p}(U)$ ve $u \ge 0$ olsun. İspattaki $v$ fonksiyonu da $\ge 0$ mıdır?
:::
