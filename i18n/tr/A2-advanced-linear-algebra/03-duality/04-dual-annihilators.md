---
title: Sıfırlayanlar
source: content/A2-advanced-linear-algebra/03-duality/04-dual-annihilators.md
source_hash: "98bcce0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$'nin bir $W$ alt uzayı içeriden, onu geren vektörlerle ya da dışarıdan, onun üzerinde sıfır olan fonksiyonellerle anlatılabilir. $\mathbb{R}^3$ içindeki $x + y + z = 0$ düzlemi dışarıdan verilmiştir: tek bir fonksiyonelin sıfır olduğu kümedir. Bu kısım dıştan anlatımı inceler.

## Bir alt uzayın sıfırlayanı

::: definition def:dual-annihilator (Sıfırlayan)
$W$, $V$'nin bir alt uzayı olsun. $W$ üzerinde sıfır olan fonksiyonellerin kümesine $W$'nin **sıfırlayan**ı (annihilator) denir:
$$ W^0 = \{ \varphi \in V^{*} : \varphi(w) = 0 \text{ şu değerlerin her biri için: } w \in W \} . $$
:::

::: lean def:dual-annihilator
:::

$W^0$, $V^{*}$'nin bir alt uzayıdır: $\varphi$ ve $\psi$ fonksiyonelleri $W$ üzerinde sıfırsa $\varphi + \psi$ ve $c\varphi$ da sıfırdır. İki durum açıktır: $\{0\}^0 = V^{*}$ ve $V^0 = \{0\}$. Alt uzay büyüdükçe bir fonksiyonelin sağlaması gereken koşullar artar, bu yüzden sıfırlayan küçülür: $W_1 \subseteq W_2$ ise $W_2^0 \subseteq W_1^0$.

::: example ex:dual-annihilator-line (R^3 içindeki bir doğrunun sıfırlayanı)
$L$, $\mathbb{R}^3$ içinde $w = (1, 1, 1)$ vektörünün gerdiği doğru olsun. $\varphi(x, y, z) = ax + by + cz$ fonksiyoneli, ancak ve ancak $\varphi(w) = a + b + c = 0$ olduğunda $L$ üzerinde sıfırdır. Yani $L^0$, $(a, b, c)$ satırlarının uzayındaki $a + b + c = 0$ düzlemidir. Boyutu 2'dir ve tabanı $\varphi_1 = x - y$ ile $\varphi_2 = y - z$'dir. $\varphi_1$ ve $\varphi_2$'nin çekirdekleri $L$'den geçen iki düzlemdir ve $L$ bunların kesişimidir.
:::

@fig:dual-annihilator içindeki resim örneğin iki yanını gösteriyor. Solda doğru ve onu içeren iki düzlem var. Sağda fonksiyonellerin $L^0$ düzlemi var. $L^0$'ın her noktası, çekirdeği $L$'den geçen bir düzlem olan bir fonksiyoneldir.

::: figure fig:dual-annihilator {fig=a2-dual-annihilator width=1}
Bir doğru ve onun sıfırlayanı. (a) $V = \mathbb{R}^3$ içinde $(1, 1, 1)$ vektörünün gerdiği $L$ doğrusu ve $L$'yi içeren iki düzlem olan $\varphi_1 = x - y$ ile $\varphi_2 = y - z$'nin çekirdekleri. (b) $V^{*}$'nin $(a, b, c)$ koordinatlarında çizilmiş, $a + b + c = 0$ olan $ax + by + cz$ fonksiyonellerinin $L^0$ düzlemi ve $\varphi_1$ ile $\varphi_2$ noktaları.
:::

## Sıfırlayanın boyutu

Örnekte $\dim L + \dim L^0 = 1 + 2 = 3$ olur. Bu, sonlu boyutlu bir uzayın her alt uzayı için geçerlidir. En temiz ispat $V/W$ bölüm uzayı üzerinden gider.

::: theorem thm:dual-annihilator-dimension (Sıfırlayanın boyutu)
$W$, $V$'nin bir alt uzayı olsun ve $q \colon V \to V/W$ bölüm dönüşümü olsun. O zaman $\psi \mapsto \psi \circ q$ bir izomorfizmadır:
$$ (V/W)^{*} \cong W^0 . $$
$V$ sonlu boyutluysa
$$ \dim W + \dim W^0 = \dim V . $$ {#eq:dual-annihilator-dimension}
:::

::: proof
$(V/W)^{*}$ içindeki bir $\psi$ için $\psi \circ q$ fonksiyoneli $W$ üzerinde sıfırdır, çünkü $q$ öyledir. Yani $\psi \mapsto \psi \circ q$ dönüşümü $W^0$'a gider ve doğrusaldır. Birebirdir: $\psi \circ q = 0$ ise $\psi$, her $q(v)$ yan kümesinde sıfırdır, dolayısıyla $\psi = 0$. Örtendir: $W$ üzerinde sıfır olan bir $\varphi$ fonksiyoneli, @thm:quo-universal gereğince $\varphi = \bar{\varphi} \circ q$ biçiminde çarpanlara ayrılır. Sonlu boyutta @thm:dual-basis ve @thm:quo-dimension, $\dim W^0 = \dim (V/W)^{*} = \dim V/W = \dim V - \dim W$ sonucunu verir.
:::

::: lean thm:dual-annihilator-dimension
:::

$V$'nin uygun bir tabanından yola çıkarak $W^0$'ın bir tabanını yazmak kolaydır. $W$'nin $b_1, \dots, b_k$ tabanını $V$'nin $b_1, \dots, b_n$ tabanına genişletin ve $\varphi_1, \dots, \varphi_n$ dual taban olsun. O zaman $\varphi_{k+1}, \dots, \varphi_n$, $W^0$'ın bir tabanıdır. İspat, düzeyi 3 olan bir alıştırmada istenir. @ex:dual-annihilator-line örneğinde $\mathbb{R}^3$'ün $(1, 1, 1)$, $(0, 1, 1)$, $(0, 0, 1)$ tabanının dual tabanı $x$, $y - x$, $z - y$'dir ve son ikisi $L^0$'ı gerer.

## V'nin ve dualinin alt uzayları

Sıfırlayan, $V$'nin alt uzaylarını $V^{*}$'nin alt uzaylarına dönüştürür. Ters yönde, bir $S$ fonksiyoneller kümesinin ortak sıfır kümesi
$$ Z(S) = \{ v \in V : \varphi(v) = 0 \text{ şu değerlerin her biri için: } \varphi \in S \} , $$
$V$'nin bir alt uzayıdır. Bir satırlar kümesi için $Z(S)$, bu satırlarla kurulan homojen sistemin çözüm kümesidir. Sonlu boyutta bu iki işlem birbirini geri alır.

::: proposition prop:dual-annihilator-match (V'nin ve dualinin alt uzayları eşleşir)
$V$'nin boyutu $n$ olsun. O zaman $W \mapsto W^0$, $V$'nin alt uzaylarının $V^{*}$'nin alt uzaylarıyla birebir eşleşmesidir. Tersi $U \mapsto Z(U)$'dur. İçermeyi tersine çevirir, $k$ boyutunu $n - k$ boyutuna götürür ve
$$ (W_1 + W_2)^0 = W_1^0 \cap W_2^0 , \qquad (W_1 \cap W_2)^0 = W_1^0 + W_2^0 . $$
:::

::: proof
Önce $Z(W^0) = W$ olduğunu gösterelim. $W$'nin her vektörü $W^0$'ın ortak sıfırıdır, yani $W \subseteq Z(W^0)$. $v \notin W$ ise $V/W$ içinde $v + W \neq 0$ olur. @prop:dual-evaluation-injective, $V/W$'ye uygulanırsa $(V/W)^{*}$ içinde $\psi(v + W) \neq 0$ olan bir $\psi$ bulunur. O zaman $\psi \circ q$, $W^0$'a aittir ve $v$'de sıfır değildir, dolayısıyla $v \notin Z(W^0)$.

Sonra, $V^{*}$'nin her $U$ alt uzayı için $Z(U)^0 = U$ olduğunu gösterelim. $U$'nun her fonksiyoneli $Z(U)$ üzerinde sıfırdır, yani $U \subseteq Z(U)^0$. Boyutlar için @thm:dual-annihilator-dimension teoremini $V^{*}$ içindeki $U$'ya uygulayın: $\dim U^0 = n - \dim U$ olur ve burada $U^0$, $V^{**}$ içindedir. @thm:dual-double-dual içindeki $E$ değerlendirme dönüşümü bir izomorfizmadır ve $E(v)$, ancak ve ancak $v$, $Z(U)$ içindeyse $U^0$ içindedir. Böylece $\dim Z(U) = n - \dim U$ olur ve @eq:dual-annihilator-dimension gereğince $\dim Z(U)^0 = \dim U$ bulunur. $Z(U)^0$'ın aynı boyutlu bir alt uzayı, onun tamamıdır.

Demek ki iki dönüşüm birbirinin tersidir. Bir fonksiyonel, ancak ve ancak $W_1$ üzerinde ve $W_2$ üzerinde sıfır olduğunda $W_1 + W_2$ üzerinde sıfırdır. Bu, birinci formülü verir. İkincisi, düzeyi 3 olan bir alıştırmadır.
:::

::: lean prop:dual-annihilator-match
:::

Önerme bir sözlük gibidir. $V$ içindeki $k$ boyutlu bir alt uzay, $V^{*}$ içindeki $n - k$ boyutlu bir alt uzayla aynı şeydir: onu belirleyen denklemlerin uzayı. $\mathbb{R}^3$ içindeki doğrular fonksiyonellerin düzlemleriyle, düzlemler de fonksiyonellerin doğrularıyla eşleşir. $V$'nin büyük alt uzayları için az sayıda denklem yeter.

::: pitfall pit:dual-annihilator-not-complement (Sıfırlayan, ortogonal tümleyen değildir)
Standart iç çarpımla donatılmış $\mathbb{R}^n$ içinde $W^0$'ın satırlarının elemanları, A1'deki $W^{\perp}$ ortogonal tümleyeninin vektörlerinin elemanlarıyla aynıdır. Yine de $W^0$, $V^{*}$ içinde, $W^{\perp}$ ise $V$ içinde yaşar. $\mathbb{F}_2$ üzerinde $(1, 1)$'in gerdiği $W$ doğrusu için $W^{\perp} = W$ olur, çünkü $(1, 1) \cdot (1, 1) = 0$; yani $W \cap W^{\perp} \neq 0$. Sıfırlayanda böyle bir sorun yoktur. $W^0$, $V^{*}$ içinde $x + y$ fonksiyonelinin doğrusudur ve boyut formülü her cisim üzerinde geçerlidir. $W \cap W^0$ sorusu ortaya çıkmaz, çünkü ikisi farklı uzaylarda yaşar.
:::

::: check chk:dual-annihilators
1. $\mathbb{R}^3$ içindeki $W = \{(x, y, z) : x - 2y + z = 0\}$ düzleminin sıfırlayanının bir tabanını bulun.
2. $W$, $\mathbb{R}^4$ içinde $(1, 0, 1, 0)$ ve $(0, 1, 0, 1)$ vektörlerinin gerdiği alt uzay olsun. $\dim W^0$ kaçtır?
3. $\{0\}^0$ ve $V^0$ nedir ve boyut formülü bunlar için nasıl okunur?
:::
