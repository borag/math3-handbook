---
title: Düzenlilik ve yaklaşım
source: content/N6-measure/12-riesz-representation/05-rmk-regularity.md
source_hash: "ce7dc456"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerinde bir ölçünün düzenliliğini kontrol etmemiz gerekmez. Sayılabilir sayıda kompakt kümenin birleşimi olan bir kümeye $\sigma$-kompakt denir.

::: theorem thm:rmk-regular (Kompakt kümelerde sonlu olan ölçüler)
$X$'in her açık kümesi $\sigma$-kompakt olsun ve $\mu$, her kompakt $K$ için $\mu(K) < \infty$ olan bir Borel ölçüsü olsun. O zaman $\mu$ bir Radon ölçüsüdür ve her Borel kümesinde içten düzenlidir.
:::

::: proof
@ex:rmk-functionals örneğinin 4. maddesi gereğince $\Lambda f = \int f \, d\mu$, $C_c(X)$ üzerinde pozitif bir fonksiyoneldir. $\nu$, bu fonksiyonelin @thm:rmk-riesz teoreminden gelen Radon ölçüsü olsun.

Önce her açık $U$ için $\mu(U) = \nu(U)$ olduğunu gösterelim. $U$'yu $K_1 \subseteq K_2 \subseteq \dots$ kompakt kümelerinin birleşimi olarak yazın. Sonlu sayıda kompakt kümenin birleşimi kompakttır. @thm:rmk-urysohn-lch gereğince $K_n \cup \operatorname{supp} f_{n-1} \prec f_n \prec U$ olacak biçimde $f_n$ fonksiyonları vardır. Burada $\operatorname{supp} f_0 = \varnothing$ alınır. O zaman $f_n \le f_{n+1}$ olur ve @fig:rmk-regular içinde olduğu gibi $f_n$, $\mathbf{1}_U$'ya noktasal olarak yakınsar. $\mu$ ve $\nu$ için monoton yakınsaklık teoremi (@thm:mct-monotone) gereğince şu eşitlikler sağlanır:
$$ \mu(U) = \lim_n \int f_n \, d\mu = \lim_n \Lambda f_n = \lim_n \int f_n \, d\nu = \nu(U) . $$

Şimdi $E$ bir Borel kümesi ve $\varepsilon > 0$ olsun. $\nu(U \setminus F) < \varepsilon$ olacak biçimde bir açık $U \supseteq E$ ve bir kapalı $F \subseteq E$ buluruz. $X = \bigcup_j K_j$ yazın, burada $K_j$ kompakttır. $\nu(E \cap K_j) < \infty$ olduğundan dıştan düzenlilik, $\nu(U_j \setminus (E \cap K_j)) < \varepsilon 2^{-j-1}$ koşulunu sağlayan açık $U_j \supseteq E \cap K_j$ kümelerini verir. O zaman $U = \bigcup_j U_j$ açıktır, $U \supseteq E$ ve $\nu(U \setminus E) < \varepsilon/2$ olur. Aynısını $X \setminus E$ için yaparsak $\nu(W \cap E) < \varepsilon/2$ olan bir açık $W \supseteq X \setminus E$ buluruz. $F = X \setminus W$ olsun.

Şimdi $U \setminus F$ açıktır, dolayısıyla $\mu(U \setminus F) = \nu(U \setminus F) < \varepsilon$ olur. Bu, $\mu(E) < \infty$ iken $\mu(U) < \mu(E) + \varepsilon$ ve $\mu(F) > \mu(E) - \varepsilon$ sonucunu verir. $\mu(E) = \infty$ iken $\mu(F) = \infty$ olur. Kapalı küme $F$, $F \cap (K_1 \cup \dots \cup K_j)$ kompakt kümelerinin birleşimidir. @thm:salg-continuity gereğince bunların ölçüleri $\mu(F)$'ye yakınsar. Böylece $\mu$, $E$ üzerinde hem dıştan hem içten düzenlidir.
:::

::: figure fig:rmk-regular {fig=n6-rmk-regular width=0.95}
$U = (0, 4)$ kümesinin gösterge fonksiyonuna doğru artan fonksiyonlar ($U$ boyalı). $L_n = [2^{-n}, 4 - 2^{-n}]$ kompakt kümeleri $U$'ya doğru artar. $f_n$ fonksiyonu $L_n$ üzerinde $1$, $L_{n+1}$ dışında $0$'dır. Bu yüzden $L_n \prec f_n \prec U$ olur ve $f_n$'nin desteği üzerinde $f_{n+1} = 1$'dir. $n = 1, \dots, 4$ için çizilmiştir ve $\int f_n \, dx = 4 - 3 \cdot 2^{-n-1}$'dir.
:::

$\mathbb{R}^n$ içinde, $\mathbb{R}^n$'den farklı her açık küme $U$, $|x| \le k$ ve $d(x, \mathbb{R}^n \setminus U) \ge 1/k$ koşullarını sağlayan $x \in U$ noktalarından oluşan kompakt kümelerin birleşimidir. Bu yüzden kompakt kümelerde sonlu olan $\mathbb{R}^n$ üzerindeki her Borel ölçüsü bir Radon ölçüsüdür. Bu, Lebesgue ölçüsü için, @def:omeas-stieltjes tanımındaki Lebesgue-Stieltjes ölçüleri için ve her sınırlı kümede integrallenebilir $g \ge 0$ ile $\mu(E) = \int_E g \, dm_n$ ölçüleri için geçerlidir. $\mathbb{R}^n$'nin her açık ya da kapalı alt kümesinde de geçerlidir.

## Sürekli fonksiyonlarla yaklaşım

::: theorem thm:rmk-cc-dense (Sürekli fonksiyonların yoğunluğu)
$\mu$, $X$ üzerinde bir Radon ölçüsü olsun ve $1 \le p < \infty$ olsun. O zaman $C_c(X)$, $L^p(\mu)$ içinde yoğundur.
:::

::: proof
$f \in C_c(X)$ için $|f|^p \le \lVert f \rVert_X^p \mathbf{1}_{\operatorname{supp} f}$ olur, dolayısıyla $f \in L^p(\mu)$ olur. @thm:lsp-dense teoreminin 1. maddesi ve Minkowski eşitsizliği gereğince, $\mu(E) < \infty$ olan bir Borel kümesi $E$ için $\mathbf{1}_E$'yi yaklaştırmak yeterlidir. $\varepsilon > 0$ olsun. @prop:rmk-inner-finite, $\mu(E \setminus K) < \varepsilon$ olan bir kompakt $K \subseteq E$ verir. Dıştan düzenlilik de $\mu(U \setminus E) < \varepsilon$ olan bir açık $U \supseteq E$ verir. $K \prec g \prec U$ olan $g$'yi alın. O zaman $|g - \mathbf{1}_E| \le \mathbf{1}_{U \setminus K}$ olur, dolayısıyla $\lVert g - \mathbf{1}_E \rVert_p^p \le \mu(U \setminus K) < 2 \varepsilon$ bulunur.
:::

$p = \infty$ için teorem geçerli değildir (@exr:rmk-cc-not-dense-linf). $L^p$ içindeki bir fonksiyon, norm anlamında sürekli bir fonksiyona yakındır. Lusin teoremi daha fazlasını söyler: ölçülebilir bir fonksiyon, ölçüsü küçük bir küme çıkarılınca sürekli olur.

::: proposition prop:rmk-lusin (Lusin teoremi)
$\mu$, $X$ üzerinde bir Radon ölçüsü olsun ve $f : X \to \mathbb{R}$, sonlu ölçülü bir kümenin dışında $f = 0$ olan Borel ölçülebilir bir fonksiyon olsun. Her $\varepsilon > 0$ için $\mu(\{f \ne g\}) < \varepsilon$ olan bir $g \in C_c(X)$ vardır.
:::

İspat @exr:rmk-lusin alıştırmasıdır. $[0, 1]$ üzerinde Lebesgue ölçüsüyle, rasyonel sayıların gösterge fonksiyonu bir sıfır ölçülü kümenin dışında $g = 0$ ile çakışır, ama hiçbir noktada sürekli değildir.

::: check chk:rmk-regularity
1. $U = (0, 1)$ kümesini artan kompakt kümelerin birleşimi olarak yazın.
2. $\mathbb{R}$'nin her açık kümesi $\sigma$-kompakttır. $\mu = \sum_{k \ge 1} \delta_{1/k}$ neden $\mathbb{R}$ üzerinde bir Radon ölçüsü değildir?
3. @thm:rmk-cc-dense teoreminin ispatı $p = \infty$ için nerede bozulur?
:::
