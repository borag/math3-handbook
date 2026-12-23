---
title: "Calderón-Zygmund eşitsizliği"
source: content/N11-elliptic-equations/07-lp-estimates/04-ecz-inequality.md
source_hash: "d0c4cdcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ile iki arasında

$p = 1$ için zayıf bir sınırımız ve $p = 2$ için bir sınırımız var. Aralarındaki bütün üsler bundan çıkar. Fikir, bir kesme daha yapmaktır: her $t$ yüksekliğinde $f$'nin büyük değerleri $p = 1$'e, küçük olanları $p = 2$'ye gider.

::: lemma lem:ecz-interpolation (Zayıf bir sınırdan interpolasyon)
$S$, $L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$'den $L^2(\mathbb{R}^n)$'ye, şunu sağlayan doğrusal bir dönüşüm olsun:
$$ \big| \{ |Sf| > t \} \big| \le \frac{C_1}{t} \lVert f \rVert_1 , \qquad \lVert Sf \rVert_2 \le C_2 \lVert f \rVert_2 \qquad \text{şunların hepsi için: } f \text{ ve } t > 0 . $$
$1 < p < 2$ olsun. O zaman
$$ \lVert Sf \rVert_p^p \le \Big( \frac{2 C_1 \, p}{p - 1} + \frac{4 C_2^2 \, p}{2 - p} \Big) \lVert f \rVert_p^p \qquad \text{şunların hepsi için: } f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) . $$ {#eq:ecz-interpolation}
:::

::: proof
$t > 0$ için $f = f_1 + f_2$ olsun; burada $|f| > t$ olan yerde $f_1 = f$, başka yerlerde $f_1 = 0$'dır. İki parça da $L^1 \cap L^2$'dedir. $|Sf| > t$ olan yerde $|S f_1|$ ve $|S f_2|$'den en az biri $\frac t2$'nin üstündedir. Demek ki
$$ \big| \{ |Sf| > t \} \big| \le \frac{2 C_1}{t} \int_{\{ |f| > t \}} |f| \, dx + \frac{4 C_2^2}{t^2} \int_{\{ |f| \le t \}} f^2 \, dx . $$
$p t^{p-1}$ ile çarpın ve $t > 0$ üzerinden integral alın. $|Sf|^p$ için @prop:fub-layer-cake ve bir değişken değiştirme gereğince sol taraf $\lVert Sf \rVert_p^p$ olur. Sağda integrallerin sırasını değiştirin:
$$ \lVert Sf \rVert_p^p \le 2 C_1 p \int |f| \int_0^{|f(x)|} t^{p-2} \, dt \, dx + 4 C_2^2 \, p \int f^2 \int_{|f(x)|}^\infty t^{p-3} \, dt \, dx . $$
$1 < p < 2$ olduğundan iç integraller $\frac{|f|^{p-1}}{p-1}$ ve $\frac{|f|^{p-2}}{2-p}$'dir.
:::

İki integral, uç noktaların neden dışarıda kaldığını gösterir. $p = 1$'de birincisi $t = 0$'da ıraksar. $p = 2$'de ikincisi, oradaki sınır doğru olduğu hâlde, sonsuzda ıraksar.

## İkinin öteki yanı

$p > 2$ için dualiteyi kullanırız. $T$ operatörü bir integralin bir çarpanından ötekine taşınabilir. Demek ki $L^{p'}$'de bir sınır, aynı sabitle $L^p$'de bir sınır verir. @fig:ecz-interpolation bütün yolu gösteriyor.

::: figure fig:ecz-interpolation {fig=n11-ecz-interpolation width=0.85}
$\frac1p$ doğrusu üzerinde üsler boyunca yol. $\frac1p = \frac12$ noktası Plancherel teoremidir, $\frac1p = 1$ için ise yalnızca zayıf sınır vardır (içi boş daire). İnterpolasyon aralarındaki açık aralığı verir. $\frac1p \mapsto 1 - \frac1p$ yansıtması dualitedir. $\frac1p = 0$'da sınır yoktur.
:::

::: theorem thm:ecz-inequality (Calderón-Zygmund eşitsizliği)
$1 < p < \infty$ olsun. Yalnızca $n$ ve $p$'ye bağlı, şunu sağlayan bir $C$ sabiti vardır:
$$ \lVert Tf \rVert_p \le C \lVert f \rVert_p \qquad \text{şunların hepsi için: } f \in L^p(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) . $$ {#eq:ecz-operator-lp}
Demek ki $T$'nin $L^p(\mathbb{R}^n)$'ye sürekli bir genişletmesi vardır. Bütün $u \in W^{2,p}(\mathbb{R}^n)$ için **Calderón-Zygmund eşitsizliği** (Calderón-Zygmund inequality) geçerlidir:
$$ \lVert D^2 u \rVert_p \le C \, \lVert \Delta u \rVert_p . $$ {#eq:ecz-inequality}
:::

::: proof
*$1 < p < 2$.* $f \in L^1 \cap L^2$ için bu, @thm:ecz-weak-bound ve @prop:ecz-operator ile @lem:ecz-interpolation lemmasıdır. $f \in L^p \cap L^2$ için $B_k$ üzerinde $f_k = f$, dışında $f_k = 0$ olsun. O zaman $f_k \in L^1 \cap L^2$'dir ve hem $L^p$'de hem $L^2$'de $f_k \to f$'dir. $T f_k$'nin bir alt dizisi hemen her yerde $Tf$'ye yakınsar ve Fatou lemması @eq:ecz-operator-lp eşitsizliğini verir.

*$p > 2$.* $f \in L^p \cap L^2$ olsun. $g \in L^{p'} \cap L^2$ için
$$ \Big| \int (Tf) \, g \, dx \Big| = \Big| \int f \, (Tg) \, dx \Big| \le \lVert f \rVert_p \, \lVert Tg \rVert_{p'} \le C \lVert f \rVert_p \, \lVert g \rVert_{p'} . $$
Demek ki $g \mapsto \int (Tf) g \, dx$, $L^{p'}(\mathbb{R}^n)$ üzerinde, normu en çok $C \lVert f \rVert_p$ olan bir fonksiyonele genişler. @thm:refl-lp-dual gereğince onu, $\lVert h \rVert_p \le C \lVert f \rVert_p$ olan bir $h \in L^p$ fonksiyonu verir. Kompakt destekli bütün sınırlı $g$'ler için $\int (Tf - h) g \, dx = 0$ olduğundan hemen her yerde $Tf = h$'dir.

*$u$ için eşitsizlik.* $u \in C_c^\infty(\mathbb{R}^n)$ olsun. @prop:ecz-operator gereğince $\partial_{ij} u = -T_{ij}(\Delta u)$'dur. $i$ ve $j$ üzerinden toplayın. @prop:esb-local-approximation gereğince bu fonksiyonlar $W^{2,p}(\mathbb{R}^n)$'de yoğundur ve @eq:ecz-inequality eşitsizliğinin iki tarafı da bu uzayda süreklidir.
:::

Sabit, @prop:ecz-endpoint nedeniyle, iki uçta da büyümek zorundadır. $n = 2$ ve $T_{12}$ için en küçük sabit bilinmektedir (@sec:ecz-computing).

::: example ex:ecz-disc (Sınırlı bir sağ taraf)
$n = 2$ olsun ve $\zeta \in C_c^\infty(B_1)$ ve $B_{1/2}$ üzerinde $\zeta = 1$ ile $u = \zeta \, xy \log r$ olsun. O zaman $\Delta u$ sınırlıdır, dolayısıyla her $p$ için $\Delta u \in L^p$'dir. $u$ fonksiyonu $H^2(\mathbb{R}^2)$'dedir, dolayısıyla $\partial_{ij} u = -T_{ij}(\Delta u)$'dur. @eq:ecz-operator-lp gereğince bütün ikinci türevler $2 \le p < \infty$ için, $u$'nun desteği kompakt olduğundan da her $p < \infty$ için, $L^p$'dedir. Bu, $\partial_{12} u = \log r + O(1)$ ile uyuşur, çünkü
$$ \int_{B_{1/2}} |\log r|^p \, dx = 2\pi \int_{\log 2}^\infty s^p e^{-2s} \, ds < \infty . $$
Büyük $p$ için sağ tarafın $p$'inci kökü, Stirling formülü gereğince, $\frac{p}{2e}$'ye yakındır. Demek ki $\lVert \partial_{12} u \rVert_p$, $p$'nin bir katı gibi büyür ve $C$ de öyle büyümelidir.
:::

## Sabit katsayılar

$A_0$, @eq:ewk-elliptic koşulunu $a_0$ ve $a_1$ sabitleriyle sağlayan sabit ve simetrik bir matris olsun. $A_0 : D^2 u = \sum_{i,j} (A_0)_{ij} \, \partial_{ij} u$ yazarız. Doğrusal bir değişken değiştirme bunu Laplasyene dönüştürür. $R$, $A_0$'ın pozitif karekökü ve $v(x) = u(Rx)$ olsun. O zaman $D^2 v(x) = R \, D^2 u(Rx) \, R$'dir ve bu matrisin izi $(A_0 : D^2 u)(Rx)$'tir. Demek ki $v$ için @eq:ecz-inequality şunu verir:
$$ \lVert D^2 u \rVert_p \le C_0 \, \lVert A_0 : D^2 u \rVert_p \qquad \text{şunlar için: } u \in W^{2,p}(\mathbb{R}^n) , $$ {#eq:ecz-constant}
burada $C_0$ yalnızca $n$, $p$, $a_0$ ve $a_1$'e bağlıdır. Değişken değiştirmeden gelen $\det R$ çarpanı iki tarafta da vardır.

Bunun bir yarı uzay biçimi vardır. $\mathbb{R}^n_+ = \{ x_n > 0 \}$ olsun ve $u \in W^{2,p}(\mathbb{R}^n_+)$'nın izi $0$ olsun.

::: lemma lem:ecz-half-space (Yarı uzay)
$1 < p < \infty$ olsun. $u \in W^{2,p}(\mathbb{R}^n_+)$ sınırlı bir kümenin dışında $0$ olsun ve $\{ x_n = 0 \}$ üzerindeki izi $0$ olsun. O zaman
$$ \lVert D^2 u \rVert_{L^p(\mathbb{R}^n_+)} \le C_0 \, \lVert A_0 : D^2 u \rVert_{L^p(\mathbb{R}^n_+)} , $$ {#eq:ecz-half-space}
burada $C_0$ yalnızca $n$, $p$, $a_0$ ve $a_1$'e bağlıdır.
:::

::: proof
*Laplace operatörü.* $x_n > 0$ için $\tilde u(x', x_n) = u(x', x_n)$ ve $x_n < 0$ için $\tilde u(x', x_n) = -u(x', -x_n)$ olsun. $\tilde u \in W^{2,p}(\mathbb{R}^n)$ olduğunu ve $\Delta \tilde u$'nun, $\Delta u$'nun tek fonksiyon olarak genişletilmişi olduğunu gösteriyoruz. O zaman $\tilde u$ için @eq:ecz-inequality iddiayı verir ve $\mathbb{R}^n$ üzerindeki bütün normlar, $\mathbb{R}^n_+$ üzerindeki normların $2^{1/p}$ katıdır.

$w \in W^{1,p}(\mathbb{R}^n_+)$'nın izi $0$ ise tek fonksiyon olarak genişletilmişi olan $\tilde w$, $W^{1,p}(\mathbb{R}^n)$'dedir. $\varphi \in C_c^\infty(\mathbb{R}^n)$ için, düzlemin iki yanında, @cor:esb-green ile, $\varphi$'nin $\mathbb{R}^n_\pm$'daki ve onun sınırındaki desteğini içeren yarım yuvarlar üzerinde kısmi integrasyon uygulayın. Düzlem üzerindeki integraller $w$'nin izini içerir, dolayısıyla $0$'dır. $i < n$ için $\partial_i \tilde w$ türevi $\partial_i w$'nin tek fonksiyon olarak genişletilmişidir ve $\partial_n \tilde w$, $\partial_n w$'nin çift fonksiyon olarak genişletilmişidir. $W^{1,p}(\mathbb{R}^n_+)$'daki bir fonksiyonun çift fonksiyon olarak genişletilmişi her zaman $W^{1,p}(\mathbb{R}^n)$'dedir, çünkü düzlem üzerindeki iki integral birbirini götürür.

Bunu $w = u$ için kullanın. $i < n$ için $\partial_i u$ türevinin izi $0$'dır: $D_i^h u$ fark bölümlerinin izi $0$'dır ve bunlar $W^{1,p}(\mathbb{R}^n_+)$'da $\partial_i u$'ya yakınsar. Demek ki onun tek fonksiyon olarak genişletilmişi $W^{1,p}(\mathbb{R}^n)$'dedir. $\partial_n u$'nun çift fonksiyon olarak genişletilmişi de oradadır. Buradan $\tilde u \in W^{2,p}(\mathbb{R}^n)$ çıkar. $i < n$ olan $\partial_{ii} \tilde u$ ikinci türevleri tek fonksiyondur. $\partial_{nn} \tilde u$ fonksiyonu bir çift fonksiyonun türevidir, dolayısıyla o da tek fonksiyondur.

*Genel bir matris.* @lem:esc-half-decay lemmasının ispatındaki, $S A_0 S^T = I$ olan ve yarı uzayı kendisine gönderen $S$ doğrusal dönüşümünü alın. $u(x) = v(Sx)$ olan $v$ için $D^2 u(x) = S^T D^2 v(Sx) \, S$ ve $(A_0 : D^2 u)(x) = \Delta v(Sx)$'tir. Şimdi birinci parçayı $v$ için kullanın.
:::

::: check chk:ecz-inequality
1. $S$, @lem:ecz-interpolation lemmasının varsayımlarını $C_1 = C_2 = 1$ ile sağlasın. $p = \frac32$ için hangi sınırı elde edersiniz?
2. $\lVert \Delta u \rVert_p \le C(n) \lVert D^2 u \rVert_p$ olduğunu ispatlayın. $p = 2$ için hangi sabiti elde edersiniz?
3. Bir $u \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için $\Delta u \in L^p$ olsun. $D^2 u \in L^p$ çıkar mı? Harmonik polinomları deneyin.
4. @lem:ecz-half-space lemmasının ispatı, $0$'ın yakınında izi $1$ olan bir $u$ fonksiyonu için neden bozulur?
:::
