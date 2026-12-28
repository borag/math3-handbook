---
title: "Assouad lemması"
source: content/P7-mathematical-statistics/08-minimax-bounds/06-mnlb-assouad.md
source_hash: "430aad75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hipotezler $2^m$ kelimenin hepsi olduğunda bazı çiftler birbirine yakındır. Ama bu yakın çiftleri kullanabiliriz. Bir kelimeyi bulmak $m$ bit bulmak demektir ve her bit, iki hipotezli bir problemdir (@fig:mnlb-cube).

::: figure fig:mnlb-cube {fig=p7-mnlb-cube width=0.55}
$\{0, 1\}^3$ küpü. Her köşe bir parametredir. Her ayrıt, bir bitte farklı olan iki komşuyu birleştirir ve iki dağılım arasında bir testtir. Dört kalın ayrıt, birinci bit için testlerdir.
:::

::: theorem thm:mnlb-assouad (Assouad lemması) {lean="none: planned with hammingDist"}
Her $w \in \{0, 1\}^m$ kelimesi için $P_w$ örneklemin bir dağılımı ve $q(w)$ aşağıdaki koşulu sağlayan bir nokta olsun:
$$ d \big( q(w), q(w') \big)^2 \ge 4 s^2 \, d_H(w, w') \quad \text{şunların hepsi için: } w, w' . $$ {#eq:mnlb-cube-distance}
$\delta$, bütün komşular, yani $d_H(w, w') = 1$ olan kelimeler üzerinden en büyük $d_{TV}(P_w, P_{w'})$ olsun. O zaman her $T$ kestiricisi için şu sağlanır:
$$ \frac{1}{2^m} \sum_w E_w \, d \big( T, q(w) \big)^2 \ge \frac m2 \, s^2 (1 - \delta) . $$ {#eq:mnlb-assouad}
:::

::: proof
$\hat w$, sabit bir sırada, $d(T, q(\hat w))$'nin en küçük olduğu ilk kelime olsun. O zaman her $w$ için $d(q(\hat w), q(w)) \le 2 \, d(T, q(w))$'dir. @eq:mnlb-cube-distance gereğince şu sağlanır:
$$ d \big( T, q(w) \big)^2 \ge s^2 d_H(\hat w, w) = s^2 \sum_{k=1}^m \mathbf{1}_{\hat w_k \ne w_k} . $$
$k$'yi sabit tutun. $2^m$ kelime, yalnızca $k$ bitinde farklı olan $2^{m-1}$ tane $(w, w')$ çifti oluşturur. Her çift için $\hat w_k$, $P_w$ ile $P_{w'}$ arasında bir testtir, dolayısıyla @prop:umpt-error-sum gereğince $P_w(\hat w_k \ne w_k) + P_{w'}(\hat w_k \ne w'_k) \ge 1 - \delta$'dır. Bu yüzden $k$ bitinde bir hata olasılığının bütün $w$'ler üzerinden ortalaması en az $\frac12 (1 - \delta)$'dır. $k$ üzerinden toplam iddiayı verir.
:::

Buna **Assouad lemması** (Assouad's lemma) denir. En kötü risk en az ortalama kadardır, dolayısıyla sağ taraf küp üzerindeki maksimum için de bir alt sınırdır.

## İkinci bir ispat

@eq:mnlb-many-bumps içindeki bütün $f_w$ fonksiyonlarını alın. @eq:mnlb-hamming-loss gereğince koşul $4 s^2 = L_1^2 \kappa \, m^{-2\beta - 1}$ ile sağlanır. Komşular için örneklemlerin göreli entropisi en çok $\frac{2n}{b} L_1^2 \kappa \, m^{-2\beta - 1}$'dir. $m$, $m^{2\beta + 1} \ge \frac4b L_1^2 \kappa \, n$ olan en küçük tam sayı olsun. O zaman göreli entropi en çok $\frac12$'dir, dolayısıyla Pinsker eşitsizliği gereğince $\delta \le \frac12$ olur. Lemma şu alt sınırı verir:
$$ \frac m2 \cdot \frac{L_1^2 \kappa}{4} m^{-2\beta - 1} \cdot \frac12 = \frac{L_1^2 \kappa}{16} \, m^{-2\beta} $$ {#eq:mnlb-second-proof}
Bu, en kötü integralli hata için bir alt sınırdır.

::: example ex:mnlb-constants (Lipschitz sınırı olan fonksiyonlar için sabitler)
Hataları $N(0, \sigma^2)$'den gelen regresyon modelinde $\beta = 1$ olsun. $[0, 1]$ üzerindeki integralli hata için sınırları, $n \to \infty$ iken, $L^{2/3} (\sigma^2/n)^{2/3}$'ün katları olarak veriyoruz.

Alt sınırlar için her hücrede, $t(u) = \min(u, 1 - u)$ olmak üzere, bir $\pm \frac Lm t(mx - k + 1)$ çadırı olsun. Sınıf için eğim üzerinde bir sınır yeterlidir, dolayısıyla çadırlar birbirine değebilir. $\int_0^1 t^2 = \frac{1}{12}$'dir ve komşular için farkın karesinin integrali $4 s^2 = \frac{L^2}{3 m^3}$'tür. İki dağılım normaldir, dolayısıyla $v^2 = \frac{n s^2}{\sigma^2}$ ile $1 - \delta \approx 2 \Phi(-v)$'dir. @thm:mnlb-assouad teoreminin $m s^2 \Phi(-v)$ sınırı, birimimizin $12^{-1/3} v^{4/3} \Phi(-v)$ katıdır. En iyi seçim olan $v = 0.915$, $0.0699$ verir.

Aynı çadırlar ve @lem:mnlb-varshamov-gilbert lemmasındaki kelimelerle Fano sınırı en az $s^2 \cdot \frac m8 \big( 1 - \frac{16 v^2}{\ln 2} \big)$'dir. $v$'nin en iyi seçimi $0.0022$ verir.

Üst sınır için $1 - \lvert u \rvert$ çekirdeğini alın. $(0, 1)$'in içindeki bir noktada, $1$'e giden çarpanlar farkıyla, yanlılığın karesi en çok $\frac{L^2 h^2}{9}$, varyans $\frac{2 \sigma^2}{3 n h}$'dir. En iyi $h$ ile toplam $0.693$'tür. Uçlardaki, uzunluğu $h$ olan iki parça limitte önemli değildir.
:::

Demek ki bu problem için üst sınır, Assouad lemmasının verdiği sınırın $10$ katı ve bizim kelimelerimizle Fano lemmasının verdiği sınırın $316$ katıdır. Hepsinin hızı aynıdır.

| Yöntem | Hipotezler | Neye uygun | Zayıf yanı |
| --- | --- | --- | --- |
| Le Cam (@thm:mnlb-le-cam) | iki dağılım | tek bir sayı, örneğin $f(x_0)$ | bilinmeyen sayılar çoksa fazla küçük |
| Fano (@lem:mnlb-fano) | uzaklıkları büyük olan $M$ dağılım | her uzaklık; yalnızca çok sayıda nokta gerektirir | küçük sabitler |
| Assouad (@thm:mnlb-assouad) | $2^m$ dağılımlı bir küp | $m$ parça üzerinden toplam olan bir kayıp | bir küp biçimi gerektirir |

::: check chk:mnlb-assouad
1. @thm:mnlb-assouad $m = 1$ için ne der? @thm:mnlb-le-cam ile karşılaştırın.
2. $m = 10$ olan bir küpte komşular arasında kaç test vardır?
3. Assouad lemmasındaki kestiricinin bir kelimeden gelmesi gerekmez. İspat bunu nerede kullanır?
:::
