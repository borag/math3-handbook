---
title: Komodüller
source: content/F14-monoidal-categories/09-representation-categories/03-rphf-comodules.md
source_hash: "ee0db0ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $G$ grubunun, tabanı $e_1, \dots, e_n$ olan bir $V$ uzayı üzerindeki bir temsili, elemanları $g \in G$'ye bağlı olan bir matristir. Demek ki aynı zamanda $G$ üzerinde $n^2$ tane $c_{ij}$ fonksiyonunun bir listesidir ve şunlar geçerlidir:
$$ g e_j = \sum_i c_{ij}(g) \, e_i , \qquad c_{ij}(gh) = \sum_k c_{ik}(g) \, c_{kj}(h) . $$
Grup cebiri ortadan kalkmıştır. Yalnızca, $G$ üzerindeki fonksiyonların, bütün $c_{ij}$'leri içeren bir uzayı gerekir. İkinci eşitlik böyle fonksiyonların koçarpımıdır: $\Delta(c_{ij}) = \sum_k c_{ik} \otimes c_{kj}$. Bunu hangi kocebirler için yapabiliriz?

## Tanım

::: definition def:rphf-comodule (Komodül ve alt kocebir)
$C$, $K$ üzerinde bir [[coalgebra|kocebir]] olsun. $C$ üzerinde bir sağ **komodül** (comodule), *koetki* denen ve aşağıdaki eşitlikleri sağlayan bir $\rho \colon V \to V \otimes C$ doğrusal dönüşümü olan bir $V$ vektör uzayıdır:
$$ (\rho \otimes 1) \circ \rho = (1 \otimes \Delta) \circ \rho , \qquad (1 \otimes \varepsilon) \circ \rho = 1_V . $$ {#eq:rphf-comodule}
Bir komodül dönüşümü, $\rho_W \circ f = (f \otimes 1) \circ \rho_V$ olan bir $f \colon V \to W$ doğrusal dönüşümüdür. Bir *alt komodül*, $V$'nin $\rho(U) \subseteq U \otimes C$ olan bir $U$ alt uzayıdır. $C$'nin bir **alt kocebir**i (subcoalgebra), $\Delta(D) \subseteq D \otimes D$ olan bir $D$ alt uzayıdır.
:::

Bir sol komodülün ise bir $V \to C \otimes V$ dönüşümü vardır. Bu bölümde “komodül”, sağ komodül demektir. Koçarpımlardaki gibi, $v_0 \in V$ ve $v_1 \in C$ olmak üzere $\rho(v) = \sum v_0 \otimes v_1$ yazarız. Birinci yasa $\sum v_0 \otimes v_1 \otimes v_2$'nin tek bir anlamı olduğunu söyler, ikincisi ise $\sum v_0 \, \varepsilon(v_1) = v$'dir. @fig:rphf-coaction her ikisini de gösterir.

::: figure fig:rphf-coaction {fig=f14-rphf-coaction width=0.95}
Bir komodülün iki yasası. $V$'nin ipi dümdüz aşağı iner ve her koetki, $C$'nin bir ipini sağa doğru çıkarır. Solda: art arda iki koetki, bir koetki ve ardından gelen $\Delta$'dır. Sağda: $C$ ipi $\varepsilon$'da biten bir koetki kaldırılabilir.
:::

$V$'nin sonlu bir $e_1, \dots, e_n$ tabanı olsun. O zaman bir $\rho$ doğrusal dönüşümü, $\rho(e_j) = \sum_i e_i \otimes c_{ij}$ olan $c_{ij} \in C$ elemanlarıyla verilir. Bunlar $V$'nin bu tabandaki *matris katsayıları*dır. @eq:rphf-comodule yasaları şu biçimi alır:
$$ \Delta(c_{ij}) = \sum_k c_{ik} \otimes c_{kj} , \qquad \varepsilon(c_{ij}) = \delta_{ij} . $$ {#eq:rphf-coefficients}
Demek ki $c_{ij}$'lerin gerdiği uzay $C$'nin bir alt kocebiridir. $n = 1$ için, $\Delta(c) = c \otimes c$ ve $\varepsilon(c) = 1$ olan bir tek $c$ katsayısı vardır. Dolayısıyla $K$ üzerindeki komodül yapıları, $C$'nin [[grouplike-element|grup benzeri elemanlarıdır]].

::: example ex:rphf-comodules (Dört tür komodül)
1. *Sonlu bir grubun temsilleri.* $V$, $G$'nin bir temsili olsun ve $\delta_g \in K^G$, $g$'de 1, başka yerde 0 olsun. O zaman $\rho(v) = \sum_g gv \otimes \delta_g$, $K^G$'nin bir koetkisidir. Birinci yasanın her iki yanı $\sum_{g, h} ghv \otimes \delta_g \otimes \delta_h$'dir. Demek ki $G$'nin sol temsilleri, $K^G$ üzerindeki sağ komodüllerdir.
2. *Dereceli uzaylar.* $G$ herhangi bir grup ve $V$, $K[G]$ üzerinde bir komodül olsun. $\rho(v) = \sum_g v_g \otimes g$ yazın. Birinci yasa $\rho(v_g) = v_g \otimes g$, ikincisi ise $v = \sum_g v_g$ olduğunu söyler. Demek ki $V$, $V_g = \{ v : \rho(v) = v \otimes g \}$ uzaylarının direkt toplamıdır ve $K[G]$ üzerindeki komodüller $G$-dereceli uzaylardır.
3. *Düzenli komodül.* $\rho = \Delta$ ile $V = C$ uzayı bir komodüldür. Yasalar kocebirinkilerdir.
4. *$\mathbb{Z}/3$ üzerindeki fonksiyonlar.* $C$, $\mathbb{Z}/3$ üzerindeki fonksiyonlar olsun. Düzenli komodül için $\Delta(\delta_k) = \sum_a \delta_a \otimes \delta_{k - a}$'dır, dolayısıyla $c_{ak}$ katsayısı $\delta_{k - a}$'dır. Madde 1 gereğince bu, $m \cdot \delta_k = \delta_{k - m}$ olan temsildir. $K$, mertebesi 3 olan bir $\zeta$ birim kökü içeriyorsa $\chi_j(k) = \zeta^{jk}$ fonksiyonları $\Delta(\chi_j) = \chi_j \otimes \chi_j$ eşitliğini sağlar ve $C$ üç doğrunun toplamıdır. $\mathbb{Q}$ üzerinde ise $C$, sabitlerin doğrusu ile 0 dışında daha küçük bir alt komodül içermeyen bir düzlemin toplamıdır.
:::

Madde 1 ve 2 bir tablonun iki yanıdır. $K[G]$ üzerindeki modüller $K^G$ üzerindeki komodüllerdir ve $K^G$ üzerindeki modüller $K[G]$ üzerindeki komodüllerdir. Bu genel olarak geçerlidir.

::: proposition prop:rphf-dual-modules (Komodüller dual üzerinde modüllerdir)
$C$ bir kocebir, $C^*$ da $(f f')(c) = \sum f(c_1) f'(c_2)$ [[convolution-of-linear-maps|evrişimiyle]] onun dual cebiri olsun. $C$ üzerindeki her $V$ sağ komodülü, aşağıdaki etkiyle $C^*$ üzerinde bir sol modüldür:
$$ f v = \sum v_0 \, f(v_1) . $$ {#eq:rphf-dual-action}
Bir komodül dönüşümü bir modül dönüşümüdür. $C$'nin boyutu sonlu ise bu, sağ $C$-komodülleri kategorisinden sol $C^*$-modülleri kategorisine bir izomorfizmadır ve alt komodüller alt modüllere karşılık gelir.
:::

::: proof
$f (f' v) = \sum f(v_1) f'(v_2) v_0 = (f f') v$ ve, ikinci yasa gereğince, $\varepsilon v = v$ olur. Şimdi $c_1, \dots, c_n$, $C$'nin dual tabanı $c^1, \dots, c^n$ olan bir tabanı olsun. $V$ bir komodül ise
$$ \rho(v) = \sum_i c^i v \otimes c_i . $$ {#eq:rphf-coaction-basis}
Demek ki etki $\rho$'yu belirler. Tersine, $V$ bir sol $C^*$-modülü olsun ve $\rho$'yu @eq:rphf-coaction-basis ile tanımlayın. Birinci yasanın iki yanına $1 \otimes f \otimes f'$ uygulayın. $f = \sum_k f(c_k) c^k$ olduğundan sol yan $\sum_{i, k} f(c_k) f'(c_i) \, c^k c^i v = f (f' v)$ olur. Sağ yan $\sum_i (f f')(c_i) c^i v = (f f') v$ olur. Bütün $f$ ve $f'$ için ikisi aynıdır, dolayısıyla birinci yasa geçerlidir. İkincisi $\varepsilon v = v$'dir. Dönüşümler ve alt uzaylar hakkındaki iddia @eq:rphf-dual-action ve @eq:rphf-coaction-basis eşitliklerinden çıkar.
:::

## Her şey sonludur

$K[x]$'in düzenli modülü, sonlu boyutlu modüllerin bir birleşimi değildir, çünkü $1$ bile tek başına bütün uzayı üretir. Komodüller için bu olamaz. Bunun nedeni, $\rho(v)$'nin $V \otimes C$'nin bir tek elemanı, dolayısıyla sonlu bir toplam olmasıdır.

::: theorem thm:rphf-finiteness (Kocebirlerin temel teoremi)
$C$, bir $K$ cismi üzerinde bir kocebir olsun.

1. $C$ üzerindeki bir $V$ komodülünün her elemanı sonlu boyutlu bir alt komodülün içindedir.
2. $C$'nin her elemanı sonlu boyutlu bir alt kocebirin içindedir.

Demek ki her komodül, sonlu boyutlu alt komodüllerinin birleşimidir ve $C$, sonlu boyutlu alt kocebirlerinin birleşimidir. Buna **kocebirlerin temel teoremi** (fundamental theorem of coalgebras) denir.
:::

::: proof
*Madde 1.* $(c_i)$, $C$'nin bir tabanı olsun. $\rho(v) = \sum_i v_i \otimes c_i$ yazın. Yalnızca sonlu sayıda $v_i$ sıfırdan farklıdır; $U$, bunların gerdiği uzay olsun. İkinci yasa gereğince $v = \sum_i \varepsilon(c_i) v_i \in U$ olur. $\rho(U) \subseteq U \otimes C$ olduğunu gösteririz. $a_{ijk}$ sayılarıyla $\Delta(c_i) = \sum_{j, k} a_{ijk} \, c_j \otimes c_k$ yazın. $v$ için birinci yasa şudur:
$$ \sum_k \rho(v_k) \otimes c_k = \sum_i v_i \otimes \Delta(c_i) = \sum_k \Bigl( \sum_{i, j} a_{ijk} \, v_i \otimes c_j \Bigr) \otimes c_k . $$
$c_k$'ler bağımsızdır, dolayısıyla her $c_k$'nin önündeki çarpanları karşılaştırabiliriz. Buradan $\rho(v_k) = \sum_{i, j} a_{ijk} \, v_i \otimes c_j \in U \otimes C$ elde edilir.

*Madde 2.* $c \in C$ olsun. Madde 1 gereğince $c$, düzenli komodülün sonlu boyutlu bir $U$ alt komodülünün içindedir. $e_1, \dots, e_n$, $U$'nun, katsayıları $c_{ij}$ olan bir tabanı olsun. @eq:rphf-coefficients gereğince bunların gerdiği $D$ uzayı sonlu boyutlu bir alt kocebirdir. $\Delta(e_j) = \sum_i e_i \otimes c_{ij}$ eşitliğine $\varepsilon \otimes 1$'i uygulayın. Bu, $e_j = \sum_i \varepsilon(e_i) c_{ij} \in D$ verir. Demek ki $c \in U \subseteq D$ olur.
:::

::: pitfall pit:rphf-infinite-group (Sonsuz bir grup üzerindeki fonksiyonlar)
Sonsuz bir $G$ grubu için bütün fonksiyonların uzayı, $\Delta(f)(g, h) = f(gh)$ ile bir kocebir değildir. $(g, h) \mapsto f(gh)$ fonksiyonu $f'(g) f''(h)$ çarpımlarının sonlu bir toplamı olmayabilir. Böyle bir toplam olduğu fonksiyonlar, sonlu boyutlu temsillerin katsayılarıdır ve bir kocebir oluştururlar. Örneğin sonsuz bir $K$ cismi için $(K, +)$ üzerindeki polinomlar böyle fonksiyonlardır ve $\Delta(x) = x \otimes 1 + 1 \otimes x$ ile bir kocebir oluştururlar.
:::

## Komodüllerin çarpımları ve dualleri

Komodüller için bir Hopf cebirinin parçaları rollerini değiştirir. Şimdi tensör çarpımını çarpım verir.

::: proposition prop:rphf-comodule-tensor (Bir Hopf cebiri üzerinde komodüller)
$A$ bir bicebir olsun. $A$ üzerindeki sağ komodüller, şunlarla bir monoidal kategori oluşturur:
$$ \rho(v \otimes w) = \sum v_0 \otimes w_0 \otimes v_1 w_1 , \qquad \rho(1_K) = 1_K \otimes 1 . $$ {#eq:rphf-comodule-tensor}
$A$ değişmeli ise takas bir simetridir. $A$ bir Hopf cebiri ise ve $V$'nin, katsayıları $c_{ij}$ olan bir $e_1, \dots, e_n$ tabanı varsa $\rho(e^i) = \sum_j e^j \otimes S(c_{ij})$ ile $V^*$, $V$'nin bir sol dualidir.
:::

::: proof
$V \otimes W$ için @eq:rphf-comodule yasaları, toplamların içinde $\Delta(v_1 w_1) = \Delta(v_1) \Delta(w_1)$ ve $\varepsilon(v_1 w_1) = \varepsilon(v_1) \varepsilon(w_1)$ olduğunu söyler ve bu bir bicebirde geçerlidir. Vektör uzaylarının birleştiricisi ve birim dönüşümleri komodül dönüşümleridir, çünkü $A$'nın çarpımı, birimi $1$ olan birleşmeli bir çarpımdır. Takas için $v_1 w_1 = w_1 v_1$ gerekir.

Dual için $d_{ji} = S(c_{ij})$ olsun. @thm:hpfm-antipode gereğince $\Delta(d_{ji}) = \sum_k S(c_{kj}) \otimes S(c_{ik}) = \sum_k d_{jk} \otimes d_{ki}$ ve $\varepsilon(d_{ji}) = \delta_{ij}$ olur. Demek ki $V^*$ bir komodüldür. $\operatorname{ev}$ ve $\operatorname{coev}$ dönüşümleri vektör uzaylarınınkilerdir ve zikzak denklemleri @prop:rphf-dual içindeki gibi geçerlidir. Her ikisinin de komodül dönüşümü olması yeterlidir. Koetki $e^i \otimes e_j$'yi $\sum_{k, l} e^k \otimes e_l \otimes S(c_{ik}) c_{lj}$'ye gönderir. Değerlendirirsek yalnızca $k = l$ kalır ve $\sum_k S(c_{ik}) c_{kj} = \varepsilon(c_{ij}) 1 = \delta_{ij} 1$ olur. Demek ki $\operatorname{ev}$ bir komodül dönüşümüdür. $\operatorname{coev}$ için koetki $\sum_i e_i \otimes e^i$'yi $\sum_{i, k, l} e_k \otimes e^l \otimes c_{ki} S(c_{il})$'ye gönderir ve bu $\sum_k e_k \otimes e^k \otimes 1$'dir.
:::

$A = K^G$ için $v_1 w_1$ fonksiyonu değerlerin bir çarpımıdır, dolayısıyla @eq:rphf-comodule-tensor yine $g (v \otimes w) = gv \otimes gw$'dir. $A = K[G]$ için ise dereceli uzayların tensör çarpımıdır.

::: check chk:rphf-comodules
1. $x$ ilkel olmak üzere, $K[x]$ üzerindeki hangi komodülün katsayıları $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$'dir? @eq:rphf-coefficients eşitliklerini kontrol edin.
2. $K[x]$'in, $x^2$'nin ürettiği alt kocebirini bulun.
3. @thm:rphf-finiteness ispatı, $K$'nin bir cisim olmasını nerede kullanır?
:::
