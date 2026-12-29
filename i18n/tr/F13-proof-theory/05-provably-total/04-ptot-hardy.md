---
title: Her seferinde bir adım
source: content/F13-proof-theory/05-provably-total/04-ptot-hardy.md
source_hash: "19f65227"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F_3(2)$'yi hesaplamak için, bir fonksiyonu yineleyen bir fonksiyonu yineleyen bir fonksiyonu yinelememiz gerekir. Özyineleme kâğıt üzerinde kısadır, ama bir makinenin çalışırken ne yaptığını görmek zordur. Bu kısım hiyerarşiyi olabildiğince küçük adımlara ayırır. Makinenin durumu, bir $\alpha$ kodu ile bir $n$ sayısından oluşan bir ikilidir ve iki tür adım vardır:
$$ (\alpha + 1, \; n) \; \longrightarrow \; (\alpha, \; n + 1) , \qquad (\lambda, \; n) \; \longrightarrow \; (\lambda[n], \; n) \; \text{ şu limitler için: } \lambda . $$ {#eq:ptot-hardy-step}
İki durumda da kod, @def:onot-fundamental-sequence tanımındaki yürüyüşlerde olduğu gibi bir adım aşağı iner. Orada $n$ sayısı sabitti. Burada her ardıl adımında 1 artar. Makine, kod 0 olunca durur ve o anda tuttuğu sayı sonuçtur.

::: definition def:ptot-hardy (Hardy hiyerarşisi) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$H_\alpha \colon \mathbb{N} \to \mathbb{N}$ fonksiyonlarından oluşan ve $\varepsilon_0$'dan küçük her $\alpha$ kodu için bir fonksiyon içeren şu aileye **Hardy hiyerarşisi** (Hardy hierarchy) denir:
$$ H_0(n) = n , \qquad H_{\alpha + 1}(n) = H_\alpha(n + 1) , \qquad H_\lambda(n) = H_{\lambda[n]}(n) \; \text{ şu limitler için: } \lambda . $$ {#eq:ptot-hardy}
:::

İlk fonksiyonlar yavaştır. Sonlu bir $k$ için $H_k(n) = n + k$ ve $H_\omega(n) = H_{n + 1}(n) = 2n + 1$'dir.

::: example ex:ptot-hardy-walk (Küçük bir değerin bütün adımları)
$H_{\omega^2}(1)$'i hesaplıyoruz. İlk adım $\omega^2[1] = \omega \cdot 2$, ikincisi $(\omega \cdot 2)[1] = \omega + 2$ eşitliğini kullanır.

| Adım | Kod | Sayı | Sonraki adımın türü |
| --- | --- | --- | --- |
| 0 | $\omega^2$ | 1 | limit |
| 1 | $\omega \cdot 2$ | 1 | limit |
| 2 | $\omega + 2$ | 1 | ardıl |
| 3 | $\omega + 1$ | 2 | ardıl |
| 4 | $\omega$ | 3 | limit |
| 5 | $4$ | 3 | ardıl |
| 6 | $3$ | 4 | ardıl |
| 7 | $2$ | 5 | ardıl |
| 8 | $1$ | 6 | ardıl |
| 9 | $0$ | 7 | yok |

Demek ki $H_{\omega^2}(1) = 7$. 4 numaralı adıma bakın. Makine $\omega$'ya 3 sayısıyla varır ve bu yüzden $\omega[3] = 4$'e geçer. $\omega + 2$'den sonraki iki adım bu sayıyı büyütmüştür. @fig:ptot-hardy yürüyüşün tümünü gösterir. Sonuç aynı zamanda $F_2(1)$'dir ve bu bir rastlantı değildir.
:::

::: figure fig:ptot-hardy {fig=f13-ptot-hardy width=0.95}
$H_{\omega^2}(1)$ yürüyüşü, on durumla. Her durumun üst satırında kod, alt satırında sayı bulunur. Bir limitte kod düşer, sayı aynı kalır. Bir ardılda kod bir azalır, sayı bir artar.
:::

::: theorem thm:ptot-hardy (Hardy ve hızlı büyüyen hiyerarşi) {lean="none: planned in math3-lean on the codes of Chapter 3"}

1. $\gamma + \xi$ normalse bütün $n$ için $H_{\gamma + \xi}(n) = H_\gamma(H_\xi(n))$ olur.
2. Bütün $\alpha$ kodları ve bütün $n$ için $H_{\omega^\alpha}(n) = F_\alpha(n)$.
3. $H_\alpha(n)$, $n$ ile $(\alpha, n)$'den 0 koduna yapılan yürüyüşteki ardıl adımlarının sayısının toplamıdır.
:::

::: proof

1. $\xi$ üzerinde tümevarım kullanırız. $\xi = 0$ için iki taraf da $H_\gamma(n)$'dir. $\xi = \eta + 1$ ise $\gamma + \eta$ normaldir ve
$$ H_{\gamma + \eta + 1}(n) = H_{\gamma + \eta}(n + 1) = H_\gamma(H_\eta(n + 1)) = H_\gamma(H_{\eta + 1}(n)) . $$
$\xi$ bir limit olsun. $\gamma + \xi$'nin son terimi $\xi$'nin son terimidir, bu yüzden $(\gamma + \xi)[n] = \gamma + \xi[n]$. Bu toplam da normaldir, çünkü $\xi[n]$ ya 0'dır ya da ilk üssü en çok $\xi$'nin ilk üssü kadardır. Demek ki $H_{\gamma + \xi}(n) = H_{\gamma + \xi[n]}(n) = H_\gamma(H_{\xi[n]}(n)) = H_\gamma(H_\xi(n))$.

2. $\alpha$ üzerinde tümevarım kullanırız. Önce $H_{\omega^0}(n) = H_1(n) = H_0(n + 1) = n + 1 = F_0(n)$. Sonra, $\omega^{\alpha + 1}[n] = \omega^\alpha \cdot (n + 1)$, $n + 1$ eşit terimin toplamıdır. 1. madde terimleri birbiri ardına ayırır, bu yüzden
$$ H_{\omega^{\alpha + 1}}(n) = H_{\omega^\alpha \cdot (n + 1)}(n) = H_{\omega^\alpha}^{(n + 1)}(n) = F_\alpha^{(n + 1)}(n) = F_{\alpha + 1}(n) . $$
Limit olan bir $\alpha$ için $\omega^\alpha[n] = \omega^{\alpha[n]}$'dir. Demek ki $H_{\omega^\alpha}(n) = H_{\omega^{\alpha[n]}}(n) = F_{\alpha[n]}(n) = F_\alpha(n)$.

3. $H_\alpha(n)$ değeri yürüyüş boyunca değişmez ve yürüyüşün sonunda, tutulan sayıya eşittir. Sayı $n$ ile başlar ve her ardıl adımında 1 artar.
:::

Demek ki $F_\alpha(n) - n$, $\omega^\alpha$'dan aşağı inen bir yürüyüşteki ardıl adımlarının sayısıdır. Bu anlamda $F_\alpha$ sayar. Hesaplaması zor olan fonksiyon, bir yürüyüşün uzunluğundan başka bir şey değildir ve yürüyüşün nasıl ilerlediğini ordinal söyler.

::: pitfall pit:ptot-normal-sum (Yalnızca normal toplamlar için)
1\. madde, hiçbir şeyin soğurulmamasını gerektirir. $1 + \omega$ toplamı normal değildir ve $\omega$'ya eşittir. Bu yüzden $H_{1 + \omega}(3) = H_\omega(3) = 7$, ama $H_1(H_\omega(3)) = 8$'dir.
:::

Hiyerarşinin $\omega$ ile $\omega^2$ arasındaki parçasının basit formülleri vardır. 1. madde gereğince $H_{\omega \cdot k}$, $n \mapsto 2n + 1$ fonksiyonunu $k$ kez yineler ve bu $H_{\omega \cdot k}(n) = 2^k (n + 1) - 1$ verir. $k = n + 1$ ile bu $H_{\omega^2}(n) = 2^{n + 1}(n + 1) - 1$ olur, yani $F_2$'nin formülüdür.

$H_\alpha$ fonksiyonları $F_\alpha$ fonksiyonları gibi davranır, ama eşitsizlikler daha zayıftır.

::: lemma lem:ptot-hardy-monotone (Hardy hiyerarşisinin sırası) {lean="none: planned in math3-lean on the codes of Chapter 3"}
Bütün $\alpha$, $\beta$ kodları ve bütün $n$ için:

1. $H_\alpha(n) \ge n$ ve $H_\alpha(n) < H_\alpha(n + 1)$;
2. $\alpha \to_n \beta$ ise $H_\beta(n) \le H_\alpha(n)$;
3. $\beta \le \alpha$ ve $N(\beta) \le n$ ise $H_\beta(n) \le H_\alpha(n)$.
:::

::: proof
Madde 1 ve 2, $\alpha$ üzerinde tümevarımla birlikte ispatlanır ve $\alpha = 0$ durumu açıktır. $\alpha = \gamma + 1$ olsun. O zaman $H_\alpha(n) = H_\gamma(n + 1) > H_\gamma(n) \ge n$ ve $H_\alpha(n) = H_\gamma(n + 1) < H_\gamma(n + 2) = H_\alpha(n + 1)$ olur. $\alpha \to_n \beta$ ve $\beta \ne \alpha$ ise $\gamma \to_n \beta$ olur, bu yüzden $H_\beta(n) \le H_\gamma(n) < H_\alpha(n)$. Limit olan bir $\alpha$ için ispat, @eq:ptot-limit-step içinde $F$ yerine $H$ konularak @thm:ptot-domination teoreminin ispatıdır. Madde 3, 2. maddeden ve @lem:onot-norm-step lemmasından çıkar.
:::

3\. maddede norm üzerindeki koşul gereklidir. $H_5(0) = 5$, $H_\omega(0) = 1$'den büyüktür. @exr:ptot-hardy-increasing alıştırması ispatı bütün adımlarıyla ve $H_\omega$'nın $H_5$'i geçtiği ilk yeri sorar.

::: check chk:ptot-hardy

1. $H_{\omega + 2}(1)$ yürüyüşünün kaç adımı vardır ve bunların kaçı ardıl adımıdır? Bunu tablodan okuyun.
2. $H_{\omega^2 + \omega}(1)$'i $F_2$'nin bir değeri olarak yazın.
3. @thm:ptot-hardy teoreminin 1. maddesinin ispatındaki hangi adım $\gamma = 1$ ve $\xi = \omega$ için geçersizdir?
:::
