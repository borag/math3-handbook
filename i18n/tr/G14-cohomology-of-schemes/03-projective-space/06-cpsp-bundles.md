---
title: "Projektif doğru üzerindeki vektör demetleri"
source: content/G14-cohomology-of-schemes/03-projective-space/06-cpsp-bundles.md
source_hash: "e1ee8519"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Geçiş matrisleri

$k$ bir cisim ve $\mathcal{E}$, $\mathbb{P}^1_k$ üzerinde sonlu bir $r$ rankı olan bir yerel serbest demet olsun. $\mathcal{E}$'nin bir *vektör demeti* olduğunu da söyleriz. $t = x_1/x_0$ koyun; demek ki $U_0 = \operatorname{Spec} k[t]$ ve $U_1 = \operatorname{Spec} k[t^{-1}]$'dir. İki halka da esas ideal bölgesidir, dolayısıyla $\mathcal{E}$'nin $U_0$ üzerinde bir $e_1, \dots, e_r$ tabanı ve $U_1$ üzerinde bir $f_1, \dots, f_r$ tabanı vardır (@cor:snf-torsion-free). $U_0 \cap U_1$ üzerinde, şu eşitliği sağlayan bir $M$ matrisi elde ederiz:
$$ (f_1, \dots, f_r) = (e_1, \dots, e_r)\,M , \qquad M \in \operatorname{GL}_r(k[t, t^{-1}]) . $$ {#eq:cpsp-transition}
$x_0^d$ ve $x_1^d$ tabanlarıyla $\mathcal{O}(d)$ için $M = (t^d)$'dir. Başka tabanlar $M$'yi, $P \in \operatorname{GL}_r(k[t])$ ve $Q \in \operatorname{GL}_r(k[t^{-1}])$ ile, $PMQ$'ya dönüştürür. Demek ki $t$'nin polinomlarıyla satır işlemleri ve $t^{-1}$'in polinomlarıyla sütun işlemleri yapabiliriz. Şu matrislere hangi vektör demetleri aittir:
$$ \begin{pmatrix} t^{-1} & 1 \\ 0 & t \end{pmatrix} \qquad \text{ve} \qquad \begin{pmatrix} t & 1 \\ 0 & t^{-1} \end{pmatrix} \, ? $$ {#eq:cpsp-two-matrices}
İkincisinde ikinci sütundan birinci sütunun $t^{-1}$ katını çıkarın. Sonuç $\operatorname{diag}(t, t^{-1})$'dir, dolayısıyla vektör demeti $\mathcal{O}(1) \oplus \mathcal{O}(-1)$'dir. Birincisinde bu adım $t$ çarpanını gerektirirdi ve sütun işlemleri buna izin vermez. Ona aşağıda döneriz.

## Her vektör demeti doğru demetlerinin bir toplamıdır

::: theorem thm:cpsp-splitting (Projektif doğru üzerindeki vektör demetleri) {lean="none: the statement uses locally free sheaves on the projective line over a field, which Mathlib does not have"}
$k$ bir cisim ve $\mathcal{E}$, $\mathbb{P}^1_k$ üzerinde rankı $r$ olan bir yerel serbest demet olsun. Şu eşitliği sağlayan $a_1 \geq a_2 \geq \dots \geq a_r$ tam sayıları vardır:
$$ \mathcal{E} \cong \mathcal{O}(a_1) \oplus \dots \oplus \mathcal{O}(a_r) , $$ {#eq:cpsp-splitting}
ve $\mathcal{E}$ onları belirler.
:::

::: proof
$r$ üzerinden tümevarım kullanırız. $r = 0$ durumunda ispatlanacak bir şey yoktur. $r \geq 1$ olsun.

*En büyük bir burgu.* @thm:qcoh-serre gereğince örten bir $\mathcal{O}^N \to \mathcal{E}^\vee(m)$ dönüşümü olan $m$ ve $N$ vardır. Çekirdeği yerel olarak bir direkt toplam terimidir, dolayısıyla $\mathcal{E}(-m) \to \mathcal{O}^N$ dual dönüşümü birebirdir. Bu yüzden $a > m$ için $H^0(\mathcal{E}(-a)) \subseteq H^0(\mathcal{O}(m - a))^N = 0$'dır. Aynı teorem gereğince $H^0(\mathcal{E}(-a)) \neq 0$ olan bir $a$ vardır. Demek ki $H^0(\mathcal{E}(-a)) \neq 0$ olan en büyük bir $a$ vardır. $s \neq 0$, $\mathcal{E}(-a)$'nın bir kesiti olsun.

*Kesitin sıfırı yoktur.* $s$'nin, bir $x$ kapalı noktasındaki lifte $0$ olduğunu varsayın. $k[t]$, $k[t^{-1}]$ halkalarının birinde $x$'in ideali bir indirgenemez polinomla üretilir. Demek ki derecesi bir $d \geq 1$ olan bir $F$ formuyla çarpma, $\mathcal{O}(-d)$'den $x$'in ideal demetine bir izomorfizmadır. $x$'in yakınında $s$'nin bir tabandaki katsayıları $x$'in denklemiyle bölünür. Demek ki $s$, $\mathcal{E}(-a-d)$'nin sıfırdan farklı bir kesitinden gelir. Bu, $a$'nın seçimiyle çelişir.

*Bölüm demeti.* $s$ kesiti bir $\mathcal{O}(a) \to \mathcal{E}$ dönüşümüdür. $x$ bir kapalı nokta olsun. $s(x) \neq 0$ değeri, lifin bir tabanının parçasıdır. Tabanın öteki elemanlarını $x$'in yakınında kesitlere kaldırın. @prop:qcoh-nakayama gereğince bu $r$ kesit $x$'in yakınında $\mathcal{E}$'yi üretir ve rankı $r$ olan bir serbest modülün $r$ üreteci bir tabandır (@prop:talg-surjective-injective). Demek ki $x$'in yakınında dönüşüm birebirdir ve $\mathcal{Q}$ koçekirdeği, rankı $r - 1$ olan bir serbest demettir. $\mathbb{P}^1_k$'nin boş olmayan her kapalı alt kümesinin bir kapalı noktası vardır, dolayısıyla bu her yerde geçerlidir. Tümevarım gereğince $\mathcal{Q} \cong \bigoplus_i \mathcal{O}(b_i)$'dir.

*Bütün $b_i$'ler $\leq a$'dır.* $0 \to \mathcal{O}(a) \to \mathcal{E} \to \mathcal{Q} \to 0$ dizisini $-a-1$ ile burgulayın. $H^0(\mathcal{E}(-a-1)) = 0$ ve $H^1(\mathcal{O}(-1)) = 0$'dır. Demek ki $H^0(\mathcal{Q}(-a-1)) = 0$'dır ve bu, $b_i - a - 1 < 0$ demektir.

*Dizi parçalanır.* Dizinin, yerel serbest olan $\mathcal{Q}^\vee$ ile tensör çarpımını alın. $a - b_i \geq 0$ olduğundan $H^1(\mathcal{Q}^\vee(a)) = \bigoplus_i H^1(\mathcal{O}(a - b_i))$ grubu $0$'dır. Demek ki $H^0(\mathcal{Q}^\vee \otimes \mathcal{E}) \to H^0(\mathcal{Q}^\vee \otimes \mathcal{Q})$ örtendir. $\mathcal{Q}$'nun birim dönüşümü üzerindeki bir kesit, diziyi parçalayan bir $\mathcal{Q} \to \mathcal{E}$ dönüşümüdür. Demek ki $\mathcal{E} \cong \mathcal{O}(a) \oplus \mathcal{Q}$'dur.

*Teklik.* @cor:cpsp-numbers gereğince şu fonksiyon
$$ h(m) = h^0(\mathcal{E}(m)) = \sum_i \max(0, a_i + m + 1) $$ {#eq:cpsp-section-function}
$h(m) - 2h(m - 1) + h(m - 2) = \#\{i : a_i = -m\}$ eşitliğini sağlar. Demek ki $\mathcal{E}$, $a_i$ sayılarını belirler.
:::

::: definition def:cpsp-splitting-type (Parçalanma tipi) {lean="none: the statement uses locally free sheaves on the projective line over a field, which Mathlib does not have"}
@thm:cpsp-splitting teoreminin, $a_1 \geq \dots \geq a_r$ olan $(a_1, \dots, a_r)$ dizisi, $\mathcal{E}$'nin **parçalanma tipi**dir (splitting type). $a_1 + \dots + a_r$ toplamı $\mathcal{E}$'nin *derecesidir*. Bu, $\det\mathcal{E} \cong \mathcal{O}(d)$ olan $d$ sayısıdır.
:::

Rankı ve derecesi aynı olan iki vektör demetinin tipleri farklı olabilir. Kesitler onları birbirinden ayırır (@fig:cpsp-splitting).

::: figure fig:cpsp-splitting {fig=g14-cpsp-splitting width=0.85}
$(0, 0)$ ve $(2, -2)$ parçalanma tipleri için $m \mapsto h^0(\mathcal{E}(m))$ fonksiyonu. İki vektör demetinin de rankı $2$, derecesi $0$'dır. Fonksiyonlar $m \leq -3$ için ve $m \geq 1$ için uyuşur. @eq:cpsp-section-function gereğince $m - 1$'den $m$'ye adım, kendisinden önceki adımdan, $a_i = -m$ olan $i$'lerin sayısı kadar büyüktür. Birinci tip için bu adım $m = 0$'da $2$ büyür, ikincisi için $m = -2$'de ve $m = 2$'de $1$ büyür.
:::

Sonraki sonuç, teoremle aynı şeyi matrislerle söyler ve bir algoritmayla ispatı vardır.

::: corollary cor:cpsp-matrix (Bir geçiş matrisinin indirgenmesi) {lean="none: a statement on matrices that needs a new definition of the degrees of the rows"}
$M \in \operatorname{GL}_r(k[t, t^{-1}])$ olsun. $a_1 \geq \dots \geq a_r$ ile $PMQ = \operatorname{diag}(t^{a_1}, \dots, t^{a_r})$ olan $P \in \operatorname{GL}_r(k[t])$ ve $Q \in \operatorname{GL}_r(k[t^{-1}])$ vardır. $a_i$ sayıları yalnızca $M$'ye bağlıdır.
:::

::: proof
$M$'nin vektör demetinin bir parçalanma tipi vardır. Bu vektör demetinin tabanları $P$ ve $Q$'yu verir. Varlığın ikinci bir ispatı şöyledir. $d_i$, $i$ numaralı satırda $t$'nin en büyük üssü, $v_i \in k^r$ de bu satırdaki $t^{d_i}$ katsayılarının vektörü, yani satırın baş vektörü olsun.

$c \neq 0$ ile $\sum c_iv_i = 0$ ise, $c_j \neq 0$ olan ve $d_j$'si olabildiğince büyük olan bir $j$ seçin. $j$ numaralı satırın yerine, $c_i \neq 0$ olan bütün $i$'ler üzerinden, $i$ numaralı satırların $c_it^{d_j - d_i}$ katlarının toplamını koyun. Bu, $k[t]$ üzerinde bir satır işlemidir ve $d_j$'yi küçültür. $u \in k^\times$ ile $\det M = ut^e$'dir. İşlem $\det M$'yi $c_j$ ile çarpar, dolayısıyla $e$ aynı kalır. Her zaman $e \leq \sum d_i$'dir. Demek ki süreç durur.

O zaman $v_i$'ler bağımsızdır. $M = \operatorname{diag}(t^{d_1}, \dots, t^{d_r})\,R$ yazın. $R$'nin elemanları $k[t^{-1}]$'dedir ve $t^{-1} = 0$'da $R$'nin satırları $v_i$'lerdir. Demek ki $t^{e - \sum d_i}$'nin sabit bir katı olan $\det R$, $t^{-1} = 0$'da $0$ değildir. Bu yüzden bir sabittir ve $R \in \operatorname{GL}_r(k[t^{-1}])$'dir. $Q = R^{-1}$ alın ve satırlarla sütunları aynı biçimde sıralayın.
:::

Program bu adımları $\mathbb{F}_p$ üzerinde yapar. Burada `top`, $d_i$ ve $v_i$'yi, `relation` ise $c$'yi döndürür:

```go file=examples/G14/projective/projective.go region=split
// Split returns the splitting type of the bundle on P^1 over F_p with the given transition matrix over F_p[t, 1/t]. The
// matrix must be invertible. Column j holds the coordinates of the basis vector f_j over U_1 in the basis over U_0.
func Split(p int, matrix [][]Laurent) []int {
    m := slices.Clone(matrix)
    for {
        degrees := make([]int, len(m))
        leading := make([][]int, len(m))
        for i, row := range m {
            degrees[i], leading[i] = top(row)
        }
        c := relation(p, leading)
        if c == nil { // the leading rows are independent
            slices.Sort(degrees)
            slices.Reverse(degrees)
            return degrees
        }
        big := -1
        for i := range m {
            if c[i] != 0 && (big < 0 || degrees[i] > degrees[big]) {
                big = i
            }
        }
        sum := make([]Laurent, len(m))
        for i, row := range m {
            addMultiple(p, sum, row, c[i], degrees[big]-degrees[i])
        }
        m[big] = sum // its degree is less than degrees[big]
    }
}
```

::: example ex:cpsp-extension (Birinci matris)
@eq:cpsp-two-matrices içindeki birinci matris için $d_1 = 0$, $d_2 = 1$ ve $v_1 = v_2 = (0, 1)$'dir. İkinci satırdan birinci satırın $t$ katını çıkarın. Satırlar artık $(t^{-1}, 1)$ ve $(-1, 0)$'dır; $d_1 = d_2 = 0$'dır ve $(0, 1)$, $(-1, 0)$ vektörleri bağımsızdır. Demek ki vektör demeti $\mathcal{O} \oplus \mathcal{O}$'dur. Öte yandan $f_1 = t^{-1}e_1$ ve, $e_1$ modülünde, $f_2 = te_2$'dir. Demek ki bir tam dizi vardır:
$$ 0 \to \mathcal{O}(-1) \to \mathcal{O} \oplus \mathcal{O} \to \mathcal{O}(1) \to 0 . $$
Bu dizi, teklik gereğince, parçalanmaz. $H^1(\mathcal{O}(-2)) = k$'deki sıfırdan farklı bir sınıfa aittir (@prop:shfc-ext-one).
:::

::: example ex:cpsp-tangent-line (Projektif düzlemin teğet demeti bir doğru üzerinde)
$L \subseteq \mathbb{P}^2_k$ bir doğru ve $\mathcal{T}$, $\mathbb{P}^2_k$'nin teğet demeti olsun. @eq:smo-conormal-exact konormal dizisinin duali şudur:
$$ 0 \to \mathcal{T}_L \to \mathcal{T}|_L \to \mathcal{O}_L(1) \to 0 , \qquad \mathcal{T}_L = \mathcal{O}_L(2) . $$
$H^1(\mathcal{O}_L(2 - 1)) = 0$ olduğundan parçalanır. Demek ki her $L$ doğrusu için $\mathcal{T}|_L \cong \mathcal{O}_L(2) \oplus \mathcal{O}_L(1)$'dir. Ama $\mathcal{T}$, $\mathbb{P}^2_k$ üzerindeki $\mathcal{O}(a)$ demetlerinin bir toplamı değildir (@cor:cpsp-tangent).
:::

::: example ex:cpsp-thickening (Dual sayılar üzerindeki doğru demetleri)
$\varepsilon^2 = 0$ ile $X = \mathbb{P}^1_{k[\varepsilon]}$ olsun. $\varepsilon\mathcal{O}_X$ ideal demeti, $\mathbb{P}^1_k$ üzerinde $\mathcal{O}$'dur. Onun $H^1$ ve $H^2$ grupları $0$'dır. @prop:shfc-thickening-picard gereğince $\operatorname{Pic} X \to \operatorname{Pic} \mathbb{P}^1_k = \mathbb{Z}$ kısıtlaması bir izomorfizmadır. Kısım 1.6'da ideal $\mathcal{O}(-2)$, çekirdek de $H^1(\mathcal{O}(-2)) = k$ idi.
:::

## Horrocks ölçütü

$\mathbb{P}^2$ üzerinde $\Omega^1$ demeti doğru demetlerinin bir toplamı değildir ve bunu $H^1(\Omega^1) \neq 0$ gösterir. Sonraki teorem, tek engelin ortadaki gruplar olduğunu söyler.

::: theorem thm:cpsp-horrocks (Horrocks ölçütü) {lean="none: the statement uses the cohomology of locally free sheaves on projective space, which this library has not stated yet"}
$k$ bir cisim, $n \geq 1$ ve $\mathcal{E}$, $\mathbb{P}^n_k$ üzerinde rankı $r$ olan bir yerel serbest demet olsun. O zaman $\mathcal{E}$, ancak ve ancak bütün $0 < i < n$ ve bütün $m \in \mathbb{Z}$ için $H^i(\mathcal{E}(m)) = 0$ ise $\mathcal{O}(a_i)$ demetlerinin bir direkt toplamına izomorftur.
:::

Bu, **Horrocks ölçütü**dür (Horrocks' criterion). @fig:cpsp-lift, bir hiperdüzlemden bütün uzaya geçiş adımını gösterir.

::: figure fig:cpsp-lift {fig=g14-cpsp-lift width=0.8}
$\mathbb{P}^n$'de $H$ hiperdüzlemi, üzerindeki $\mathcal{F}|_H$ ve $\mathcal{E}|_H$ demetleriyle, ve $\mathbb{P}^n$ üzerindeki $\mathcal{F}$ ve $\mathcal{E}$ demetleri. Aşağı giden oklar kısıtlamalardır. $\varphi_H$ izomorfizması verilmiştir ve kesikli $\varphi$ oku onun kaldırmasıdır. $H^1(\mathcal{E}(-a_i - 1))$ grupları $0$ olduğu için vardır.
:::

::: proof
Doğru demetlerinin bir toplamı için gruplar @thm:cpsp-cohomology gereğince $0$'dır. Karşıtı için $n$ üzerinden tümevarım kullanırız. $n = 1$ için koşul yoktur ve iddiayı @thm:cpsp-splitting verir. $n \geq 2$ ve $H = V_+(x_n) \cong \mathbb{P}^{n-1}_k$ olsun.

*Kısıtlama.* $x_n$ ile çarpma bir yerel serbest demet üzerinde birebirdir. Demek ki şu tam dizileri elde ederiz:
$$ 0 \to \mathcal{E}(m - 1) \xrightarrow{\ x_n\ } \mathcal{E}(m) \to \mathcal{E}|_H(m) \to 0 . $$ {#eq:cpsp-restriction}
$0 < i < n - 1$ olsun. O zaman $H^i(\mathcal{E}|_H(m))$, $H^i(\mathcal{E}(m)) = 0$ ile $H^{i+1}(\mathcal{E}(m - 1)) = 0$'ın arasında durur. Demek ki $0$'dır. Tümevarım gereğince, $\mathbb{P}^n_k$ üzerinde bir $\mathcal{F} = \bigoplus_{i=1}^r \mathcal{O}(a_i)$ ile bir $\varphi_H : \mathcal{F}|_H \to \mathcal{E}|_H$ izomorfizması vardır.

*Kaldırma.* Bir $\mathcal{F} \to \mathcal{E}$ dönüşümü, $\mathcal{E}(-a_i)$'lerin kesitlerinden bir ailedir ve bir $\mathcal{F}|_H \to \mathcal{E}|_H$ dönüşümü, $\mathcal{E}|_H(-a_i)$'lerin kesitlerinden bir ailedir. $m = -a_i$ ile @eq:cpsp-restriction gereğince, $H^1(\mathcal{E}(-a_i - 1)) = 0$ olduğundan, $H^0(\mathcal{E}(-a_i)) \to H^0(\mathcal{E}|_H(-a_i))$ kısıtlaması örtendir. Demek ki $\varphi_H$, bir $\varphi : \mathcal{F} \to \mathcal{E}$ dönüşümünün kısıtlamasıdır.

*Determinant.* $\det\mathcal{F} \cong \mathcal{O}(a)$ ve $\det\mathcal{E} \cong \mathcal{O}(b)$ olsun (@cor:lbd-pic-pn). $H$'ye kısıtlamaları izomorftur, dolayısıyla $\mathcal{O}_H(a) \cong \mathcal{O}_H(b)$'dir ve $\dim H \geq 1$ olduğundan $a = b$'dir. Demek ki $\det\varphi$, $\mathcal{O}(b - a) = \mathcal{O}$'nun bir kesiti, yani $k$'de bir sabittir. $H$ üzerinde bu $\det\varphi_H \neq 0$'dır. Demek ki tersinir bir elemandır ve $\varphi$ bir izomorfizmadır.
:::

$n = 2$ için koşul, bütün $m$'ler için $H^1(\mathcal{E}(m)) = 0$'dır. $0 < p < n$ olan $\Omega^p$ demetleri bu koşulu tek bir yerde, $i = p$ ve $m = 0$'da bozar (@thm:cpsp-bott). @exr:cpsp-null-correlation alıştırmasında $\mathbb{P}^3$ üzerinde rankı $2$ olan bir vektör demeti de onu bozar.

::: check chk:cpsp-bundles

1. Matrisi $\begin{pmatrix} t^{-2} & t \\ 0 & t^2 \end{pmatrix}$ olan vektör demetinin parçalanma tipini bulun.
2. $\mathbb{P}^1$ üzerinde rankı $3$ olan bir vektör demeti için $m = -2, -1, 0, 1, 2$'de sırasıyla $h^0(\mathcal{E}(m)) = 0, 1, 2, 5, 8$'dir. Parçalanma tipini bulun.
3. @thm:cpsp-horrocks teoreminin ispatı $n \geq 2$ koşulunu nerede kullanır?
4. Derecesi $0$ olan hangi $(a_1, a_2)$ tipleri için $H^1(\mathbb{P}^1, \mathcal{E}) = 0$'dır?
:::
