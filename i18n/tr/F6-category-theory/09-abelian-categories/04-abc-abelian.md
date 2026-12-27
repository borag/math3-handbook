---
title: "Abel kategorileri"
source: content/F6-category-theory/09-abelian-categories/04-abc-abelian.md
source_hash: "f9700579"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Abel kategorisini tanımlar: çekirdekleri ve koçekirdekleri olan, her monomorfizmanın bir çekirdek ve her epimorfizmanın bir koçekirdek olduğu bir toplamsal kategori. O zaman her morfizma koimgesi ve görüntüsü üzerinden çarpanlara ayrılır ve ana teorem, bunların arasındaki dönüşümün bir izomorfizma olduğunu söyler. Bu, elemansız yazılmış birinci izomorfizma teoremidir. Serbest Abel grupları ve topolojik değişmeli gruplar, Abel kategorisi olmayan toplamsal kategoriler verir.

## Tanım

$\mathsf{Ab}$'de birebir bir $m \colon A \to B$ homomorfizması $B \to B / m(A)$ bölüm dönüşümünün çekirdeğidir; örten bir $e \colon A \to C$ homomorfizması ise çekirdeğinin içermesinin koçekirdeğidir. $\mathsf{Grp}$'de birinci önerme geçerli değildir: normal olmayan bir alt grubun içermesi bir monomorfizmadır, ama hiçbir homomorfizmanın çekirdeği değildir.

::: definition def:abc-abelian (Abel kategorisi)
Bir **Abel kategorisi** (abelian category), şu koşulları sağlayan bir $\mathcal{A}$ toplamsal kategorisidir:

1. $\mathcal{A}$'nın her morfizmasının bir çekirdeği ve bir koçekirdeği vardır,
2. $\mathcal{A}$'nın her monomorfizması, koçekirdeğinin bir çekirdeğidir ve
3. $\mathcal{A}$'nın her epimorfizması, çekirdeğinin bir koçekirdeğidir.
:::

::: lean def:abc-abelian
:::

Bir $m$ monomorfizması bir $g$ morfizmasının çekirdeği ise kendi $c$ koçekirdeğinin de bir çekirdeğidir. Gerçekten $g m = 0$, dolayısıyla $g = v c$ olur ve $c h = 0$ olan her $h$, $g h = v c h = 0$ eşitliğini sağlar, dolayısıyla $h$, $m$ üzerinden çarpanlara ayrılır. Demek ki koşul 2, her monomorfizmanın bir morfizmanın çekirdeği olduğunu söyler. Koşul 2 ve 3 birbirinin dualidir ve bir Abel kategorisinin karşıt kategorisi de bir Abel kategorisidir (@def:cat-opposite).

Bir Abel kategorisinde hem mono hem epi olan bir morfizma bir izomorfizmadır. $f \colon X \to Y$ hem mono hem epi olsun. $c \colon Y \to C$ koçekirdeği $c f = 0 = 0 f$ eşitliğini sağlar, dolayısıyla $c = 0$ olur. Bir koçekirdek epidir ve $1_C c = 0 = 0 c$'dir, dolayısıyla $1_C = 0$ olur; $C$ bir sıfır nesnesidir ve $c$, $Y \to 0$ morfizmasıdır. Koşul 2 gereğince $f$, $Y \to 0$'ın bir çekirdeğidir. $1_Y$ birim morfizması $Y \to 0$'ın bir başka çekirdeğidir, dolayısıyla bir $u$ izomorfizması için $f = 1_Y u$ olur ve $f$ bir izomorfizmadır. $\mathsf{Ring}$'de $\mathbb{Z} \to \mathbb{Q}$ içermesi mono ve epidir ve bir izomorfizma değildir, ama $\mathsf{Ring}$ toplamsal değildir.

## Koimge ve görüntü

$\mathcal{A}$, çekirdekleri ve koçekirdekleri olan bir toplamsal kategori olsun; $f \colon X \to Y$'nin çekirdeği $k \colon \ker f \to X$, koçekirdeği $c \colon Y \to \operatorname{coker} f$ olsun. $f$'nin **koimge**si (coimage), $k$'nin $q \colon X \to \operatorname{coim} f$ koçekirdeğidir. $f$'nin görüntüsü, $c$'nin $i \colon \operatorname{im} f \to Y$ çekirdeğidir. $f k = 0$ olduğundan $f = f' q$ olan tek bir $f' \colon \operatorname{coim} f \to Y$ vardır. O zaman $c f' q = c f = 0$ olur ve $q$ epi olduğundan $c f' = 0$ bulunur. Demek ki tek bir $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ için $f' = i \bar f$ olur ve şu elde edilir:
$$ f = i \, \bar f \, q . $$
@fig:abc-coimage-image içindeki resim, bu çarpanlara ayrılışı ve sonlu devirli gruplar arasındaki bir dönüşümü gösterir.

::: figure fig:abc-coimage-image {fig=f6-abc-coimage-image width=0.95}
Her morfizma koimgesi ve görüntüsü üzerinden çarpanlara ayrılır ve bir Abel kategorisinde bunların arasındaki dönüşüm bir izomorfizmadır. Solda: $f \colon A \to B$ için koimge, $\ker f \to A$ çekirdeğinin koçekirdeğidir; görüntü de $B \to \operatorname{coker} f$ koçekirdeğinin çekirdeğidir. Kesikli $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ dönüşümü, diyagramı değişmeli yapan tek dönüşümdür. Sağda: $f(x) = 2x$ olan $f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$ dönüşümü. $\langle 4 \rangle = \{0, 4, 8\}$ çekirdeğinin $3$ elemanı vardır, koimgesinin ve $\langle 2 \rangle = \{0, 2, 4, 6\}$ görüntüsünün $4$'er elemanı, koçekirdeğinin $2$ elemanı vardır. Program $f$'nin iyi tanımlı olduğunu kontrol eder, dört grubu listeler ve $\bar f$'nin, $\langle 4 \rangle$'ün $4$ yan kümesini $\langle 2 \rangle$'nin $4$ elemanına birebir gönderdiğini kontrol eder.
:::

::: theorem thm:abc-coimage-image (Koimge ve görüntü)
$\mathcal{A}$, her morfizmasının bir çekirdeği ve bir koçekirdeği olan bir toplamsal kategori olsun. O zaman $\mathcal{A}$, ancak ve ancak her $f$ morfizması için $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ dönüşümü bir izomorfizma ise bir Abel kategorisidir.
:::

::: proof
$\mathcal{A}$ bir Abel kategorisi olsun ve yukarıdaki gösterimi kullanalım. Önce $f' = i \bar f$'nin mono olduğunu gösterelim. @prop:abc-mono-kernel gereğince, $f' g = 0$ olan her $g \colon W \to \operatorname{coim} f$'nin $0$ olduğunu göstermek yeter. $e \colon \operatorname{coim} f \to E$, $g$'nin bir koçekirdeği olsun. $f' g = 0$ olduğundan bir $h \colon E \to Y$ için $f' = h e$ elde ederiz. $e q$ bileşkesi epidir, dolayısıyla koşul 3 gereğince kendi $m \colon M \to X$ çekirdeğinin bir koçekirdeğidir. Şimdi $f m = h e q m = 0$, dolayısıyla bir $u$ için $m = k u$ ve $q m = q k u = 0$ olur. Demek ki $q$, $m$'nin $e q$ koçekirdeği üzerinden çarpanlara ayrılır: bir $v \colon E \to \operatorname{coim} f$ için $q = v e q$. $q$ epi olduğundan $v e = 1$ olur. O zaman $e v e = e$ ve $e$ epi olduğundan $e v = 1$ olur. Demek ki $e$ bir izomorfizmadır ve $e g = 0$, $g = 0$ verir.

Dual argüman $\bar f q$'nun epi olduğunu gösterir. $i \bar f$ mono olduğundan $\bar f$ monodur ve $\bar f q$ epi olduğundan $\bar f$ epidir. @def:abc-abelian ardındaki açıklama gereğince $\bar f$ bir izomorfizmadır.

Tersine, her $\bar f$'nin bir izomorfizma olduğunu varsayalım ve $m \colon X \to Y$ mono olsun. @prop:abc-mono-kernel gereğince çekirdeği $0 \to X$'tir. $1_X$ birim morfizması $0 \to X$'in bir koçekirdeğidir, dolayısıyla $q = 1_X$ alabiliriz. O zaman $\bar m$ bir izomorfizma olmak üzere $m = i \bar m$ olur. $i$, $m$'nin $c$ koçekirdeğinin bir çekirdeği olduğundan $m = i \bar m$ de öyledir. Demek ki koşul 2 geçerlidir ve koşul 3 bunun dualidir.
:::

::: lean thm:abc-coimage-image
:::

Üç örnek verelim.

1. *Modüller.* $\mathsf{Mod}_R$ kategorisi bir Abel kategorisidir, $\mathsf{Ab}$ ve $\mathsf{Vect}_K$ da öyledir. $f$'nin koimgesi $M / \ker f$, görüntüsü $f(M)$ alt modülüdür ve $\bar f$, birinci izomorfizma teoreminin izomorfizmasıdır (@thm:modh-isomorphism-theorems). @exr:abc-prove-coimage bu özdeşleştirmeleri kontrol eder.
2. *Sonlu değişmeli gruplar.* Sonlu değişmeli gruplar bir Abel kategorisi oluşturur. Sonlu gruplar arasındaki dönüşümlerin $\mathsf{Ab}$'deki çekirdekleri ve koçekirdekleri sonludur, dolayısıyla tam alt kategori $\mathsf{Ab}$'nin çekirdeklerini ve koçekirdeklerini taşır ve $\bar f$ dönüşümleri $\mathsf{Ab}$'dekilerdir. Sonlu üreteçli değişmeli gruplar ve sonlu boyutlu vektör uzayları da aynı biçimde Abel kategorileri oluşturur.
3. *Funktör kategorileri.* Aşağıdaki @prop:abc-functor-category gereğince, küçük bir kategoriden bir Abel kategorisine giden funktörler bir Abel kategorisi oluşturur.

## Abel kategorisi olmayan toplamsal kategoriler

Çekirdekleri ve koçekirdekleri olan bir toplamsal kategori Abel kategorisi olmayabilir. @fig:abc-not-abelian içindeki resim bunun nedenini sonlu ranklı serbest Abel gruplarında gösterir.

::: figure fig:abc-not-abelian {fig=f6-abc-not-abelian width=0.9}
$\mathbb{Z}$ üzerinde $2$ ile çarpma, sonlu ranklı serbest Abel grupları kategorisinde bir monomorfizma ve bir epimorfizmadır, ama bir izomorfizma değildir. Solda: $2 \colon \mathbb{Z} \to \mathbb{Z}$ dönüşümünün çekirdeği $0$'dır. $\mathsf{Ab}$'deki koçekirdeği serbest olmayan $\mathbb{Z}/2$'dir, serbest gruplar arasındaki koçekirdeği ise $0$'dır. Sağda: $g, h \colon \mathbb{Z} \to \mathbb{Z}^n$, $g \circ 2 = h \circ 2$ eşitliğini sağlıyorsa $\mathbb{Z}^n$'de $2(g(1) - h(1)) = 0$ olur, dolayısıyla $g = h$'dir. Program, elemanları $-3$ ile $3$ arasında olan, $\mathbb{Z}$ ile $\mathbb{Z}^2$ arasındaki bütün dönüşümler üzerinde mono ve epi testlerini kontrol eder. $q \circ 2 = 0$ olan böyle her $q$ dönüşümünün $0$ olduğunu ve her $k$ tam sayısı için $2k$'nin çift olduğunu, dolayısıyla $2k = 1$'in çözümü olmadığını kontrol eder.
:::

::: proposition prop:abc-free-not-abelian (Serbest Abel grupları bir Abel kategorisi oluşturmaz)
$\mathsf{Ab}$'nin, sonlu ranklı serbest Abel gruplarından oluşan $\mathcal{F}$ tam alt kategorisi toplamsaldır, çekirdekleri ve koçekirdekleri vardır, ama bir Abel kategorisi değildir.
:::

::: proof
$\mathcal{F}$ kategorisi $0$'ı içerir ve direkt toplamlar altında kapalıdır, dolayısıyla toplamsaldır. $f \colon \mathbb{Z}^k \to \mathbb{Z}^n$ olsun. $\mathsf{Ab}$'deki çekirdeği $\mathbb{Z}^k$'nin bir alt grubudur, dolayısıyla sonlu ranklı bir serbest gruptur (@thm:snf-submodule-free). $\mathcal{F}$'nin içindedir, dolayısıyla $\mathcal{F}$'de bir çekirdektir. Koçekirdek için $S$, bir $a \ne 0$ tam sayısı için $a y \in \operatorname{im} f$ olan $y \in \mathbb{Z}^n$'lerin kümesi olsun. O zaman $S$ bir alt gruptur ve $\mathbb{Z}^n / S$ burulmasızdır, dolayısıyla serbesttir (@cor:snf-torsion-free). $F$ serbest olmak üzere $h \colon \mathbb{Z}^n \to F$ ve $h f = 0$ olsun. $a y \in \operatorname{im} f$ olan $y \in S$ için $a h(y) = 0$ elde ederiz, dolayısıyla $F$ burulmasız olduğundan $h(y) = 0$ olur. Demek ki $h$, $S$ üzerinde sıfırdır ve $\mathbb{Z}^n \to \mathbb{Z}^n / S$ üzerinden tek bir biçimde çarpanlara ayrılır. Demek ki bu dönüşüm $f$'nin $\mathcal{F}$'deki bir koçekirdeğidir.

Şimdi $f = 2 \colon \mathbb{Z} \to \mathbb{Z}$ olsun. Çekirdeği $0$'dır, dolayısıyla @prop:abc-mono-kernel gereğince $f$ monodur. Burada $S = \mathbb{Z}$'dir, dolayısıyla $\mathcal{F}$'deki koçekirdeği $\mathbb{Z} \to 0$'dır ve dual önerme gereğince $f$ epidir. Ama $1 \notin 2 \mathbb{Z}$ olduğundan $f$ bir izomorfizma değildir. @def:abc-abelian ardındaki açıklama gereğince $\mathcal{F}$ bir Abel kategorisi değildir.
:::

::: lean prop:abc-free-not-abelian
:::

@thm:abc-coimage-image diliyle, $2$ dönüşümünün koimgesi $\mathbb{Z} / 0 = \mathbb{Z}$, görüntüsü $\ker(\mathbb{Z} \to 0) = \mathbb{Z}$'dir ve $\bar f = 2$ bir izomorfizma değildir. İki kategori türü daha, başka nedenlerle Abel kategorisi değildir.

1. *Topolojik değişmeli gruplar.* Bunlar çekirdekleri ve koçekirdekleri olan bir toplamsal kategori oluşturur. $\mathbb{R}$'nin ayrık topolojiden alışılmış topolojiye birim dönüşümü sürekli, mono ve epidir. Koimgesi ayrık topolojili $\mathbb{R}$, görüntüsü alışılmış topolojili $\mathbb{R}$'dir ve $\bar f$ bir homeomorfizma değildir.
2. *Gruplar ve noktalı kümeler.* $\mathsf{Grp}$ ve $\mathsf{Set}_\ast$'ın sıfır nesneleri, çekirdekleri ve koçekirdekleri vardır, ama bunlar toplamsal değildir. $\mathsf{Grp}$'de normal olmayan bir alt grup bir monomorfizmadır ve bir çekirdek değildir.

## Funktör kategorileri

::: proposition prop:abc-functor-category (Funktör kategorileri Abel kategorisidir)
$\mathcal{C}$ küçük bir kategori ve $\mathcal{A}$ bir Abel kategorisi olsun. O zaman $[\mathcal{C}, \mathcal{A}]$ [[functor-category|funktör kategorisi]] bir Abel kategorisidir. Toplamları, sıfır nesnesi, biçarpımları, çekirdekleri ve koçekirdekleri $\mathcal{C}$'nin her $X$ nesnesinde hesaplanır ve bir $\alpha$ doğal dönüşümü, ancak ve ancak her $\alpha_X$ öyle ise mono, epi ya da bir izomorfizmadır.
:::

::: proof
$\alpha, \beta \colon F \Rightarrow G$ doğal dönüşümleri için $(\alpha_X + \beta_X)_X$ ailesi doğaldır, çünkü bilineerlik gereğince $G(g) \circ (\alpha_X + \beta_X) = (\alpha_{X'} + \beta_{X'}) \circ F(g)$ olur. Demek ki $[\mathcal{C}, \mathcal{A}]$ ön toplamsaldır. Biçarpımlar, çekirdekler ve koçekirdekler sonlu limitler ve kolimitlerdir ve @thm:lim-pointwise ile onun duali gereğince $[\mathcal{C}, \mathcal{A}]$'da vardırlar ve her $X$'te hesaplanırlar. Sabit $0$ funktörü bir sıfır nesnesidir. Bir $\alpha$ dönüşümü ancak ve ancak çekirdeği $0$ ise (@prop:abc-mono-kernel), yani ancak ve ancak her $\ker \alpha_X$, $0$ ise, yani ancak ve ancak her $\alpha_X$ mono ise monodur. $\alpha$ mono ise her $\alpha_X$, koçekirdeğinin bir çekirdeğidir, dolayısıyla ikisi de her $X$'te hesaplandığından $\alpha$ da koçekirdeğinin bir çekirdeğidir. Epimorfizmalar için dual olarak aynısı geçerlidir. Her $\alpha_X$'i bir izomorfizma olan bir dönüşüm, tersi $(\alpha_X^{-1})_X$ olan bir izomorfizmadır.
:::

::: lean prop:abc-functor-category
:::

Üç örnek verelim.

1. *Temsiller.* Bir $G$ grubu ve bir $K$ cismi için $\mathsf{B}G \to \mathsf{Vect}_K$ funktörleri, $G$'nin vektör uzayları üzerindeki temsilleridir ve bir Abel kategorisi oluştururlar. Temsillerin bir dönüşümünün çekirdeği, $G$'nin etkisi kısıtlanmış olarak, doğrusal dönüşümün çekirdeğidir.
2. *Dönüşüm zincirleri.* $\{0 < 1 < 2\}$ kısmi sıralı kümesi için $\mathsf{Ab}$'ye giden funktörler, değişmeli grupların $A_0 \to A_1 \to A_2$ diyagramlarıdır. Bir morfizma, üç dönüşümden oluşan değişmeli bir merdivendir ve çekirdeği, üç çekirdeğin diyagramıdır.
3. *Ön demetler.* Bir $T$ uzayı için, $T$ üzerindeki değişmeli grup [[presheaf|ön demetleri]], açık kümelerin kısmi sıralı kümesinin karşıtından $\mathsf{Ab}$'ye giden funktörlerdir ve bir Abel kategorisi oluştururlar. Bölüm 12, demetlerin de bir Abel kategorisi oluşturduğunu, ama koçekirdeklerinin her açık kümede hesaplanmadığını gösterir.

::: check chk:abc-abelian
1. $f(x) = 2x$ olan $f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$ için $\bar f$'yi yan kümelerin bir dönüşümü olarak yazın.
2. $\mathsf{Ab}$'de $\mathbb{Z} \to \mathbb{Q}$ içermesi bir epimorfizma mıdır? Koimgesini, görüntüsünü ve koçekirdeğini bulun.
3. Sonlu ranklı serbest Abel grupları kategorisinde $\left(\begin{smallmatrix} 2 \\ 4 \end{smallmatrix}\right) \colon \mathbb{Z} \to \mathbb{Z}^2$'nin koçekirdeğini bulun.
:::
