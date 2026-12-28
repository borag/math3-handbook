---
title: Drinfeld merkezi
source: content/F14-monoidal-categories/05-braided-categories/08-brcr-center.md
source_hash: "3573bc72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir monoidal kategorinin örgüsü olmayabilir; örneğin değişmeli olmayan bir grup üzerindeki dereceli uzayların yoktur. Bir $G$ grubunun merkezi, bütün öbürleriyle değişmeli olan elemanlardan oluşur. Aynısını bir monoidal kategoriyle yapabilir miyiz? Bir $Z$ nesnesi için $Z \otimes X \cong X \otimes Z$ demek yeterli değildir. Hangi izomorfizmayı kastettiğimizi söylemeliyiz ve bir nesnenin birkaç iyi seçimi olabilir.

::: definition def:brcr-center (Yarı örgü, Drinfeld merkezi)
$\mathcal{C}$ bir monoidal kategori olsun. Bir $Z$ nesnesi üzerindeki bir *yarı örgü*, $\mathcal{C}$'nin bütün $X$ nesneleri için olan ve bütün $X$ ve $Y$ için
$$ \gamma_{X \otimes Y} = (1_X \otimes \gamma_Y) \circ (\gamma_X \otimes 1_Y) $$ {#eq:brcr-half}
sağlayan bir $\gamma_X \colon Z \otimes X \to X \otimes Z$ doğal izomorfizmasıdır. $\mathcal{Z}(\mathcal{C})$ **Drinfeld merkezi**nin (Drinfeld center) nesneleri, bir nesne ve bir yarı örgüden oluşan $(Z, \gamma)$ ikilileridir. Bir $(Z, \gamma) \to (Z', \gamma')$ morfizması, $\mathcal{C}$'nin şu koşulu sağlayan bir $f \colon Z \to Z'$ morfizmasıdır:
$$ (1_X \otimes f) \circ \gamma_X = \gamma'_X \circ (f \otimes 1_X) \qquad \text{bütün nesneler için: } X . $$ {#eq:brcr-center-morphism}
:::

@fig:brcr-half-braiding, @eq:brcr-half kuralını gösterir.

::: figure fig:brcr-half-braiding {fig=f14-brcr-half-braiding width=0.9}
Bir yarı örgünün kuralı. Kalın ip $Z$'dir. Solda: $Z$, $X \otimes Y$'nin üzerinden tek adımda geçer. Sağda: önce $X$'in, sonra $Y$'nin üzerinden geçer. $X$ ile $Y$'nin bir çaprazlaması yoktur, çünkü $\mathcal{C}$'nin bir örgüsü olması gerekmez.
:::

Kural, sabit bir nesne için birinci altıgendir. İkinci altıgen, tensör çarpımının tanımı olarak geri gelir. @prop:brcr-unit içindeki gibi, $X = Y = I$ için @eq:brcr-half kuralı, birimler yazılmadığında, $\gamma_I = 1_Z$ verir.

::: theorem thm:brcr-center (Merkez örgülüdür)
$\mathcal{C}$ bir monoidal kategori olsun. $\mathcal{Z}(\mathcal{C})$ merkezi,
$$ (Z, \gamma) \otimes (Z', \gamma') = (Z \otimes Z', \delta) , \qquad \delta_X = (\gamma_X \otimes 1_{Z'}) \circ (1_Z \otimes \gamma'_X) , $$ {#eq:brcr-center-tensor}
ile, birim dönüşümleri farkıyla $\gamma_X = 1_X$ olan $I$ birim nesnesiyle ve $\sigma_{(Z, \gamma), (Z', \gamma')} = \gamma_{Z'} \colon Z \otimes Z' \to Z' \otimes Z$ örgüsüyle bir örgülü monoidal kategoridir.
:::

::: proof
*Nesnelerin tensör çarpımı.* $\delta_X$ dönüşümleri $X$'e göre doğaldır ve tersinirdir. @eq:brcr-half için şunu hesaplarız:
$$ \begin{aligned} \delta_{X \otimes Y} &= (1_X \otimes \gamma_Y \otimes 1_{Z'}) (\gamma_X \otimes 1_Y \otimes 1_{Z'}) (1_Z \otimes 1_X \otimes \gamma'_Y) (1_Z \otimes \gamma'_X \otimes 1_Y) \\ &= (1_X \otimes \gamma_Y \otimes 1_{Z'}) (1_X \otimes 1_Z \otimes \gamma'_Y) (\gamma_X \otimes 1_{Z'} \otimes 1_Y) (1_Z \otimes \gamma'_X \otimes 1_Y) = (1_X \otimes \delta_Y) (\delta_X \otimes 1_Y) . \end{aligned} $$
Ortadaki iki çarpan farklı ipler üzerinde etki eder ve yer değiştirme yasası onların yerini değiştirir.

*Morfizmaların tensör çarpımı.* $f$ ve $f'$, @eq:brcr-center-morphism koşulunu sağlasın. $(1_X \otimes f \otimes f') \circ \delta_X$ içinde $f$'yi $\gamma_X$'in, $f'$'yü de $\gamma'_X$'in içinden geçiririz. Demek ki $f \otimes f'$ merkezin bir morfizmasıdır. Üç nesne için parantez koymanın iki yolu da $(\gamma_X \otimes 1 \otimes 1)(1 \otimes \gamma'_X \otimes 1)(1 \otimes 1 \otimes \gamma''_X)$ yarı örgüsünü verir. Demek ki $\alpha$ merkezin bir morfizmasıdır; $\lambda$ ve $\rho$ da öyledir. Beşgen ve üçgen, $\mathcal{C}$ içinde geçerli oldukları için geçerlidir.

*Örgü, merkezin bir morfizmasıdır.* $(Z, \gamma) \otimes (Z', \gamma')$ kaynağının yarı örgüsü $\delta_X = (\gamma_X \otimes 1_{Z'})(1_Z \otimes \gamma'_X)$, hedefin yarı örgüsü $(\gamma'_X \otimes 1_Z)(1_{Z'} \otimes \gamma_X)$'tir. Şunu göstermeliyiz:
$$ (1_X \otimes \gamma_{Z'}) (\gamma_X \otimes 1_{Z'}) (1_Z \otimes \gamma'_X) = (\gamma'_X \otimes 1_Z) (1_{Z'} \otimes \gamma_X) (\gamma_{Z'} \otimes 1_X) . $$
@eq:brcr-half gereğince sol taraf $\gamma_{X \otimes Z'} \circ (1_Z \otimes \gamma'_X)$, sağ taraf $(\gamma'_X \otimes 1_Z) \circ \gamma_{Z' \otimes X}$'tir. Bunlar $\gamma$'nın $\gamma'_X \colon Z' \otimes X \to X \otimes Z'$ morfizması için doğallığı gereğince eşittir.

*Tersinirdir.* Tanım gereğince $\gamma_{Z'}$'nün $\mathcal{C}$ içinde bir tersi vardır. $f$, @eq:brcr-center-morphism koşulunu sağlayan bir izomorfizma ise $f^{-1}$ de bu koşulu sağlar. Demek ki ters, merkezin bir morfizmasıdır.

*Doğaldır.* İkinci değişkendeki morfizmalar için bu, $\gamma$'nın doğallığıdır. Birinci değişkendeki bir $f \colon (Z, \gamma) \to (W, \kappa)$ morfizması için bu, $X = Z'$ için @eq:brcr-center-morphism eşitliğidir.

*Altıgenler.* $(Z, \gamma)$, $(Z', \gamma')$, $(Z'', \gamma'')$ için birincisi $\gamma_{Z' \otimes Z''} = (1 \otimes \gamma_{Z''})(\gamma_{Z'} \otimes 1)$'dir, yani @eq:brcr-half kuralıdır. İkincisi $\delta_{Z''} = (\gamma_{Z''} \otimes 1)(1 \otimes \gamma'_{Z''})$'dir, yani $\delta$'nın tanımıdır.
:::

## Dereceli uzayların merkezi

$G$ bir grup olsun. $\mathsf{Vect}_K(G)$ içinde, $gh \neq hg$ ise derecesi $g$ olan bir uzay $K_h$ ile değişmeli olamaz. Ama birkaç derecenin bir toplamı olabilir.

::: proposition prop:brcr-center-graded (Etkisi olan dereceli uzaylar)
1. $\mathsf{Vect}_K(G)$'nin merkezi şu kategoriye izomorftur. Bir nesne, $G$'nin aşağıdaki koşulu sağlayan bir doğrusal sol etkisi olan $G$-dereceli bir $V$ uzayıdır:
$$ h \cdot V_g \subseteq V_{h g h^{-1}} \qquad (g, h \in G) . $$ {#eq:brcr-crossed}
Bir morfizma, dereceleri koruyan ve $G$ ile değişmeli olan bir doğrusal dönüşümdür. Yarı örgü, $x \in X_h$ için $\gamma_X(v \otimes x) = x \otimes h^{-1} v$'dir.
2. Merkezin tensör çarpımının etkisi $h \cdot (v \otimes w) = hv \otimes hw$'dir ve örgü, derecesi $g$ olan $w$ için $\sigma(v \otimes w) = w \otimes g^{-1} v$'dir.
3. $G$ sonlu ve $K = \mathbb{C}$ olsun. Sonlu boyutlu basit nesneler, izomorfizma farkıyla, $(C, M)$ ikililerine karşılık gelir. Burada $C$, $G$'nin bir eşlenik sınıfı, $M$ ise seçilmiş bir $g \in C$ elemanının $C_G(g)$ merkezleyeninin bir indirgenemez temsilidir. Nesnenin boyutu $\lvert C \rvert \cdot \dim M$'dir.
:::

::: proof
1. $\gamma$, $V$ üzerinde bir yarı örgü olsun. $h \in G$ için $\gamma_{K_h} \colon V \otimes K_h \to K_h \otimes V$ dönüşümü, birebir örten bir $\tau_h \colon V \to V$ doğrusal dönüşümüyle, $v \otimes 1 \mapsto 1 \otimes \tau_h(v)$ biçimindedir. $x \in X_h$ için $1 \mapsto x$ ile verilen $K_h \to X$ dönüşümü bir morfizmadır, dolayısıyla doğallık şunu verir:
$$ \gamma_X(v \otimes x) = x \otimes \tau_h(v) \qquad (x \in X_h) . $$ {#eq:brcr-tau}
$v \in V_g$ için sol tarafın derecesi $gh$'dir. Demek ki $\tau_h(v)$'nin derecesi $h^{-1} g h$'dir. $x \otimes y$'nin derecesi $hk$ olduğundan, $x \in X_h$ ve $y \in Y_k$ için @eq:brcr-half kuralı $\tau_{hk} = \tau_k \circ \tau_h$ der. $h \cdot v = \tau_h^{-1}(v)$ alın. O zaman $(hk) \cdot v = \tau_h^{-1}(\tau_k^{-1}(v)) = h \cdot (k \cdot v)$ olur. Özel olarak $\tau_1 \circ \tau_1 = \tau_1$ olur ve $\tau_1$ birebir örtendir, dolayısıyla $\tau_1 = 1$ olur. Bu, @eq:brcr-crossed koşulunu sağlayan bir etkidir. Tersine, böyle her etki, $\tau_h(v) = h^{-1} v$ ile @eq:brcr-tau gereğince, aynı hesapla @eq:brcr-half kuralını sağlayan bir doğal izomorfizma verir. @eq:brcr-center-morphism koşulu $X = K_h$ için $f \circ \tau_h = \tau'_h \circ f$ der ve @eq:brcr-tau gereğince bu, bütün $X$'ler için yeterlidir.

2. @eq:brcr-center-tensor gereğince $x \in X_h$ için $\delta_X(v \otimes w \otimes x) = x \otimes h^{-1} v \otimes h^{-1} w$ olur. Örgü $\gamma_W$'dir.

3. $V \neq 0$ bir nesne olsun. Bir $C$ sınıfı için $V_C = \bigoplus_{g \in C} V_g$ toplamı @eq:brcr-crossed gereğince bir alt nesnedir ve $V$, $V_C$'lerin doğrudan toplamıdır. Demek ki $V$ basitse bir sınıf için $V = V_C$ olur. $g \in C$'yi sabitleyin. $C_G(g)$ merkezleyeni $V_g$ üzerinde etki eder. $g' = t g t^{-1}$ için $V_{g'} = t \cdot V_g$ olur. Demek ki $V_C$'nin bir $U$ alt nesnesi $U_g$ ile belirlenir. Tersine, $N \subseteq V_g$, $C_G(g)$'nin bir alt temsili olsun. O zaman $t \cdot N$ uzaylarının toplamı, derecesi $g$ olan kısmı $N$ olan bir alt nesnedir, çünkü $t \cdot V_g = V_g$ yalnızca $t \in C_G(g)$ için geçerlidir. Buradan $V_C$ ancak ve ancak $V_g$ indirgenemez ise basittir. Boyutu $\lvert C \rvert \cdot \dim V_g$'dir.

Nesnelerin bir izomorfizması, $V_g$ temsillerinin bir izomorfizmasını verir. Tersine, $\varphi \colon V_g \to V'_g$, $C_G(g)$ temsillerinin bir izomorfizması olsun. O zaman $t \cdot v \mapsto t \cdot \varphi(v)$ iyi tanımlıdır, çünkü derece $t$'yi sağdaki bir $C_G(g)$ çarpanı farkıyla belirler. Bu bir $V_C \to V'_C$ izomorfizmasıdır. Her indirgenemez $M$ ortaya çıkar: $C$'nin her elemanı için bir tane olmak üzere, $C = \{ t_i g t_i^{-1} \}$ olan $t_i$ elemanları seçin. $V$, $M$'nin $t_i M$ kopyalarının doğrudan toplamı olsun; burada $t_i M$'nin derecesi $t_i g t_i^{-1}$'dir. $h \in G$ için $h t_i = t_k z$ ve $z \in C_G(g)$ olan tam olarak bir $k$ vardır ve $h \cdot t_i m = t_k (z m)$ alırız. $t_k g t_k^{-1} = h t_i g t_i^{-1} h^{-1}$ olduğundan @eq:brcr-crossed geçerlidir. $h' t_k = t_l z'$ ise $h' h t_i = t_l z' z$ olur, dolayısıyla bu bir etkidir.
:::

::: example ex:brcr-center-s3 ($S_3$ için merkez)
$S_3$ grubunun üç sınıfı vardır.

- $1$'in sınıfının merkezleyeni $S_3$'tür ve indirgenemez temsillerinin boyutları 1, 1, 2'dir. Bu, boyutları bunlar olan üç basit nesne verir.
- $(1\ 2)$'nin sınıfının 3 elemanı vardır ve merkezleyenin mertebesi 2'dir. Bu, boyutu 3 olan iki basit nesne verir.
- $(1\ 2\ 3)$'ün sınıfının 2 elemanı vardır ve merkezleyenin mertebesi 3'tür. Bu, boyutu 2 olan üç basit nesne verir.

Demek ki boyutları $1, 1, 2, 3, 3, 2, 2, 2$ olan 8 basit nesne vardır. Karelerin toplamı $1 + 1 + 4 + 9 + 9 + 4 + 4 + 4 = 36 = \lvert S_3 \rvert^2$'dir.
:::

Sonlu bir grubun $\mathbb{C}$ üzerindeki indirgenemez temsillerinin sayısı, sınıflarının sayısıdır (@cor:chor-sum-squares). Demek ki bir program, basit nesneleri `g` çarpım tablosundan sayabilir:

```go file=examples/F14/braids/center.go region=center
for _, class := range g.classes(all) {
    a := class[0]
    var z []int // the centralizer of a
    for x := range g {
        if g[a][x] == g[x][a] {
            z = append(z, x)
        }
    }
    out = append(out, Pair{len(class), len(z), len(g.classes(z))})
}
```

::: check chk:brcr-center
1. @thm:brcr-center ispatı, örgünün doğallığı dışında, $\gamma$'nın doğal olmasını nerede kullanır?
2. $V$, $\mathsf{Vect}_K(G)$'nin merkezinin, bütün vektörlerinin derecesi 1 olan bir nesnesi olsun. Bu nedir?
3. $G$ değişmeli ise merkezde, derecesi $g$ olan $v$ ve derecesi $h$ olan $w$ için $\sigma \circ \sigma$'yı $v \otimes w$ üzerinde hesaplayın.
:::
