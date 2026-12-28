---
title: Komonoidler ve kocebirler
source: content/F14-monoidal-categories/04-hopf-algebras/03-hpfm-coalgebras.md
source_hash: "4707aa95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir monoidin resimlerini baş aşağı çevirin. Kendisini ayıran bir $C \to C \otimes C$ dönüşümü ve kendisini silen bir $C \to I$ dönüşümü olan bir nesne elde edersiniz. Kümelerde böyle dönüşümler biliyoruz: $x \mapsto (x, x)$ ve bir noktaya giden dönüşüm. Bunlar vektör uzaylarında nedir?

## Komonoidler

::: definition def:hpfm-comonoid (Komonoid nesnesi)
Bir $\mathcal{C}$ monoidal kategorisinin bir $(C, \Delta, \varepsilon)$ **komonoid nesnesi** (comonoid object), bir $C$ nesnesi ile *koçarpım* denen bir $\Delta \colon C \to C \otimes C$ ve *kobirim* denen bir $\varepsilon \colon C \to I$ morfizmasından oluşur; öyle ki
$$ (\Delta \otimes 1) \circ \Delta = (1 \otimes \Delta) \circ \Delta , \qquad (\varepsilon \otimes 1) \circ \Delta = 1_C = (1 \otimes \varepsilon) \circ \Delta . $$ {#eq:hpfm-comonoid}
Bir $f \colon C \to D$ komonoid morfizması, $\Delta_D \circ f = (f \otimes f) \circ \Delta_C$ ve $\varepsilon_D \circ f = \varepsilon_C$ olan bir morfizmadır. Simetrik bir monoidal kategoride, $\sigma \circ \Delta = \Delta$ ise $C$ *kodeğişmeli*dir.
:::

Birinci yasa *kobirleşme yasası*dır. $\mathcal{C}$'deki bir komonoid, $\mathcal{C}^{\mathrm{op}}$ karşıt kategorisinde bir monoiddir. Dolayısıyla monoidler üzerine her sonuç, komonoidler üzerine bir sonuç verir. Örneğin @prop:hpfm-lax-monoid gereğince oplax bir funktör (@def:mnct-oplax) komonoidleri komonoidlere gönderir. Kümelerde tanım yeni bir şey vermez.

::: proposition prop:hpfm-set-comonoid (Tek seçim kopyalamaktır)
$\mathcal{C}$, sonlu çarpımları olan bir kategori olsun ve tensör çarpımı olarak çarpım alınsın. Her $X$ nesnesinin tam olarak bir komonoid yapısı vardır; bu yapı $\Delta = (1_X, 1_X) \colon X \to X \times X$ köşegeni ve $\varepsilon \colon X \to 1$ dönüşümüyle verilir. Yapı kodeğişmelidir ve $\mathcal{C}$'nin her morfizması bir komonoid morfizmasıdır.
:::

::: proof
Yalnız bir $\varepsilon \colon X \to 1$ dönüşümü vardır. $1 \times X \to X$ ve $X \times 1 \to X$ birim dönüşümleri izdüşümlerdir. Dolayısıyla kobirim yasaları, $\Delta \colon X \to X \times X$'in her iki bileşeninin $1_X$ olduğunu söyler ve $\Delta$ köşegen olmak zorundadır. Köşegen için kobirleşme yasasının her iki yanı, üç bileşeni de $1_X$ olan $X \to X \times X \times X$ dönüşümüdür. Eşit iki bileşenin yerlerini değiştirmek hiçbir şeyi değiştirmez, dolayısıyla $\Delta$ kodeğişmelidir. $f \colon X \to Y$ için $\Delta \circ f$ ve $(f \times f) \circ \Delta$'nın her ikisinin de bileşenleri $f$ ve $f$'dir.
:::

## Kocebirler

::: definition def:hpfm-coalgebra (Kocebir)
Bir $K$ cismi üzerinde bir **kocebir** (coalgebra), $(\mathsf{Vect}_K, \otimes, K)$'nin bir komonoid nesnesidir. Demek ki @eq:hpfm-comonoid eşitliklerini sağlayan $\Delta \colon C \to C \otimes C$ ve $\varepsilon \colon C \to K$ doğrusal dönüşümleriyle birlikte bir $C$ vektör uzayıdır.
:::

::: example ex:hpfm-coalgebras (Üç kocebir)
1. *Kümeler.* Bir $S$ kümesi için, tabanı $S$ olan $K^{(S)}$ uzayı, $\Delta(s) = s \otimes s$ ve $\varepsilon(s) = 1$ ile bir kocebirdir. Bu, $S$ komonoidinin serbest vektör uzayı funktörü altındaki görüntüsüdür.
2. *Matrisler.* Tabanı $e_{ij}$ olan $n \times n$ matrisler uzayı şunlarla bir kocebirdir:
$$ \Delta(e_{ij}) = \sum_k e_{ik} \otimes e_{kj} , \qquad \varepsilon(e_{ij}) = \delta_{ij} . $$
Kobirleşme yasasının her iki yanı $\sum_{k, l} e_{ik} \otimes e_{kl} \otimes e_{lj}$'dir. Birinci kobirim yasası $\sum_k \delta_{ik} e_{kj} = e_{ij}$'dir. $n \ge 2$ için bu kocebir kodeğişmeli değildir.
3. *Bölünmüş kuvvetler.* Tabanı $d_0, d_1, d_2, \dots$ olan uzay, $\Delta(d_n) = \sum_{i = 0}^n d_i \otimes d_{n - i}$, $\varepsilon(d_0) = 1$ ve $n \ge 1$ için $\varepsilon(d_n) = 0$ ile bir kocebirdir. @sec:hpfm-bialgebras kısmında göreceğimiz gibi, karakteristik 0'da $d_n$'yi $x^n / n!$ olarak okuyabilirsiniz.
:::

## Sweedler gösterimi

Bir kocebirde $\Delta(c)$ sonlu bir $\sum_i a_i \otimes b_i$ toplamıdır ve indisler çok geçmeden hesabı gizler. Onları yazmayan **Sweedler gösterimi** (Sweedler notation) şöyledir:
$$ \Delta(c) = \sum c_1 \otimes c_2 . $$
$c_1$ ve $c_2$ simgeleri, $c$'nin belirlediği elemanlar değildir. Yalnızca toplamın içinde ve yalnızca her birine göre doğrusal olan bir ifadede anlamları vardır. $B \colon C \times C \to V$ çift doğrusal ise $\sum B(c_1, c_2)$, $B$'ye karşılık gelen $C \otimes C \to V$ doğrusal dönüşümünün $\Delta(c)$'deki değeridir.

Kobirleşme gereğince $\sum \Delta(c_1) \otimes c_2$ ve $\sum c_1 \otimes \Delta(c_2)$'nin ortak değeri için $\sum c_1 \otimes c_2 \otimes c_3$ yazabiliriz; daha çok çarpan için de böyle devam ederiz. Kobirim yasaları şunlardır:
$$ \sum \varepsilon(c_1) c_2 = c = \sum c_1 \varepsilon(c_2) . $$ {#eq:hpfm-counit-sweedler}
Demek ki daha uzun bir toplamdaki bir $\varepsilon(c_i)$ çarpanı ortadan kalkar ve sonraki numaralar birer azalır. Örneğin $\sum c_1 \otimes \varepsilon(c_2) c_3 = \sum c_1 \otimes c_2$ olur.

## Evrişim

$C$ üzerindeki doğrusal dönüşümlerden ne elde ederiz? $f$ ve $g$ doğrusal form ise $c \mapsto \sum f(c_1) g(c_2)$ yine bir doğrusal formdur. Daha genel olarak, $\Delta$ ile ayırın, $f$ ve $g$'yi uygulayın ve çarpın.

::: proposition prop:hpfm-convolution (Evrişim)
$(C, \Delta, \varepsilon)$, bir $\mathcal{C}$ monoidal kategorisinde bir komonoid, $(M, \mu, \eta)$ de bir monoid olsun.

1. $\operatorname{Hom}(C, M)$ kümesi, $f * g = \mu \circ (f \otimes g) \circ \Delta$ çarpımı ve $\eta \circ \varepsilon$ birimiyle bir monoiddir.
2. $u \colon M \to M'$ bir monoid morfizması ve $v \colon C' \to C$ bir komonoid morfizması ise $u \circ (f * g) \circ v = (u f v) * (u g v)$ olur ve $u \circ \eta \circ \varepsilon \circ v$, $\operatorname{Hom}(C', M')$'nün birimidir.
3. $C$ bir kocebir ve $A$ bir cebir ise $\operatorname{Hom}(C, A)$ bir cebirdir. Özel olarak $C^* = \operatorname{Hom}(C, K)$, birimi $\varepsilon$ olan bir cebirdir.
:::

::: proof
1. $(f * g) * h$ ve $f * (g * h)$'nin her ikisi de, üç çarpanlı bir koçarpımdan sonra $f \otimes g \otimes h$'nin, ondan sonra da üç çarpanın çarpımının uygulanmasıdır:
$$ \mu \circ (\mu \otimes 1) \circ (f \otimes g \otimes h) \circ (\Delta \otimes 1) \circ \Delta = \mu \circ (1 \otimes \mu) \circ (f \otimes g \otimes h) \circ (1 \otimes \Delta) \circ \Delta . $$
Birim için $(\eta \varepsilon) * f = \mu \circ (\eta \otimes 1) \circ f \circ (\varepsilon \otimes 1) \circ \Delta = f$ olur ve öbür taraf aynıdır.
2. $u \circ \mu = \mu' \circ (u \otimes u)$ ve $\Delta \circ v = (v \otimes v) \circ \Delta'$ eşitlikleri vardır. Her ikisini de $u \circ \mu \circ (f \otimes g) \circ \Delta \circ v$ içinde yerine koyun. Birimler üzerine olan önerme $u \circ \eta = \eta'$ ve $\varepsilon \circ v = \varepsilon'$ demektir.
3. $(f * g)(c) = \sum f(c_1) g(c_2)$ çarpımı $f$'ye göre ve $g$'ye göre doğrusaldır.
:::

$f * g$ çarpımına **doğrusal dönüşümlerin evrişimi** (convolution of linear maps) denir. $C = K^{(S)}$ için $(f * g)(s) = f(s) g(s)$ olur, dolayısıyla $C^*$, $S$ üzerindeki bütün fonksiyonların cebiridir. Bölünmüş kuvvetler için $(f * g)(d_n) = \sum_i f(d_i) g(d_{n - i})$ olur. $f$'yi $\sum_n f(d_n) t^n$ kuvvet serisi olarak yazarsak bu, kuvvet serilerinin çarpımıdır ve $C^* \cong K[[t]]$ olur.

## Grup benzeri elemanlar

@ex:hpfm-two-groups, grubu cebirinin içinde buldu. Şimdi bunu her kocebirde yapıyoruz.

::: definition def:hpfm-grouplike (Grup benzeri eleman)
Bir $C$ kocebirinin bir $g$ elemanı için $\Delta(g) = g \otimes g$ ve $\varepsilon(g) = 1$ ise $g$'ye **grup benzeri eleman** (group-like element) denir. Bu elemanların kümesi $G(C)$'dir.
:::

$\Delta(g) = g \otimes g$ ise @eq:hpfm-counit-sweedler gereğince $g = \varepsilon(g) g$ olur. Dolayısıyla ikinci koşul $g \neq 0$ ile aynıdır.

::: proposition prop:hpfm-grouplike (Farklı grup benzeri elemanlar bağımsızdır)
$G(C)$ kümesi doğrusal bağımsızdır. Özel olarak $G(K^{(S)}) = S$ olur.
:::

::: proof
$G(C)$'nin bağımlı olduğunu varsayalım ve eleman sayısı en küçük olan bağımlı bir alt küme alalım. O zaman bu alt kümenin bir $g$ elemanı, öbürlerinin bir $g = \sum_{i = 1}^n c_i g_i$ doğrusal bileşimidir ve $g_1, \dots, g_n$ bağımsızdır. Her iki yana $\Delta$'yı uygulayın:
$$ \sum_i c_i \, g_i \otimes g_i = \Delta(g) = g \otimes g = \sum_{i, j} c_i c_j \, g_i \otimes g_j . $$
$g_1, \dots, g_n$ kümesi $C$'nin bir $B$ tabanının parçasıdır (@thm:fld-basis-exists), dolayısıyla $C = K^{(B)}$'dir. @prop:mcc-free-strong gereğince $b, b' \in B$ olmak üzere $b \otimes b'$ elemanları $C \otimes C$'nin bir tabanını oluşturur. Özel olarak $g_i \otimes g_j$'ler bağımsızdır. Demek ki $i \neq j$ için $c_i c_j = 0$ ve $c_i^2 = c_i$ olur. $c_i$'lerin hepsi 0 değildir, çünkü $g \neq 0$'dır. Buna göre bir $c_i$ 1, öbürleri 0'dır ve $g = g_i$ olur. Bu, $g$'nin $g_1, \dots, g_n$'den farklı olmasıyla çelişir.

$K^{(S)}$ içinde bütün $s \in S$ elemanları grup benzeridir ve bir taban oluşturur. Bir başka grup benzeri eleman onlardan bağımsız olurdu, bu ise olanaksızdır.
:::

::: check chk:hpfm-coalgebras
1. Bölünmüş kuvvetlerde $c = d_2$ için $\sum c_1 \otimes c_2 \otimes c_3$'ü hesaplayın.
2. $C$, $2 \times 2$ matrislerin uzayı ve bütün $i, j$'ler için $f(e_{ij}) = g(e_{ij}) = 1$ olmak üzere, $f, g \in C^*$ için $f * g$'yi bulun.
3. $e_{11}$, $2 \times 2$ matrislerin kocebirinde grup benzeri midir?
:::
