---
title: "Koherent demetlerle hesap"
source: content/N15-several-complex-variables/09-coherent-sheaves/04-ochr-calculus.md
source_hash: "1812b80f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Oka koherentlik teoremi gereğince $\mathcal{O}_X^p$ demetleri koherenttir. Sıradaki teorem bunlardan daha birçok koherent demet üretir. Her değişmeli halka demeti için geçerlidir ve ispatı yalnızca sonlu listeleri taşır.

::: theorem thm:ochr-serre (Üçten ikisi) {lean="none: rests on def:ochr-coherent"}
$\mathcal{A}$, bir $X$ topolojik uzayı üzerinde bir değişmeli halka demeti olsun ve
$$ 0 \longrightarrow \mathcal{F} \longrightarrow \mathcal{G} \xrightarrow{\ \beta\ } \mathcal{H} \longrightarrow 0 $$ {#eq:ochr-exact}
$\mathcal{A}$-modülleri demetlerinin bir tam dizisi olsun. Üç demetten ikisi koherentse üçüncüsü de koherenttir.
:::

::: proof
$\mathcal{F}$'ye $\beta$'nın çekirdeği olarak bakarız. $a \in X$ olsun. $a$'nın açık komşulukları üzerinde çalışırız ve bunları sonlu sayıda kez küçültürüz.

*(a) $\mathcal{G}$ ve $\mathcal{H}$ koherent olsun.* $g_1, \dots, g_p$, $\mathcal{G}$'yi $a$ yakınında üretsin. $\mathcal{H}$ koherent olduğundan $a$ yakınında $\mathcal{R}(\beta g_1, \dots, \beta g_p)$'nin $c_1, \dots, c_s$ üreteçleri vardır. $c_l = (c_{l1}, \dots, c_{lp})$ yazar ve şunu koyarız:

$$ f_l = \sum_i c_{li}g_i \qquad (l = 1, \dots, s) . $$ {#eq:ochr-transfer}

O zaman $\beta f_l = 0$'dır, dolayısıyla $f_l$, $\mathcal{F}$'nin bir kesitidir. $\mathcal{F}_x$'in bir elemanı, $\sum_i a_i \, \beta g_i = 0$ olan bir $\sum_i a_ig_i$ toplamıdır. Demek ki, $b_l \in \mathcal{A}_x$ ile, $(a_1, \dots, a_p) = \sum_l b_lc_l$'dir ve eleman $\sum_l b_lf_l$'dir. Buna göre $\mathcal{F}$ sonlu tiplidir. $\mathcal{F}$'nin $U$ üzerindeki kesitleri, aynı bağıntılarla, $\mathcal{G}$'nin de kesitleridir. Demek ki bağıntılar demetleri sonlu tiplidir.

*(b) $\mathcal{F}$ ve $\mathcal{G}$ koherent olsun.* $\mathcal{G}$'nin üreteçlerinin görüntüleri $\mathcal{H}$'yi üretir. $h_1, \dots, h_p$, $\mathcal{H}$'nin $a$ yakınında kesitleri olsun. Daha küçük bir komşuluk üzerinde, $\mathcal{G}$'nin $g_i$ kesitleriyle, $h_i = \beta g_i$'dir. $f_1, \dots, f_q$, $\mathcal{F}$'yi $a$ yakınında üretsin. $a_i \in \mathcal{A}_x$ için ancak ve ancak $\sum_i a_ig_i \in \mathcal{F}_x$ ise, yani ancak ve ancak $\sum_i a_ig_i + \sum_j b_jf_j = 0$ olan $b_j \in \mathcal{A}_x$'ler varsa $\sum_i a_ih_i = 0$'dır.

Demek ki $\mathcal{R}(h_1, \dots, h_p)$, $\mathcal{R}(g_1, \dots, g_p, f_1, \dots, f_q)$'nun ilk $p$ bileşene izdüşüm altındaki görüntüsüdür. İkinci demet sonlu tiplidir, görüntüsü de öyledir.

*(c) $\mathcal{F}$ ve $\mathcal{H}$ koherent olsun.* $a$ yakınında $\mathcal{F}$'nin üreteçlerini ve $\mathcal{G}$'nin, görüntüleri $\mathcal{H}$'yi üreten kesitlerini alın. Bunlar birlikte $\mathcal{G}$'yi üretir. Şimdi $g_1, \dots, g_p$, $\mathcal{G}$'nin $a$ yakınında herhangi kesitleri olsun. $c_1, \dots, c_s$, $\mathcal{R}(\beta g_1, \dots, \beta g_p)$'yi $a$ yakınında üretsin ve $f_l \in \mathcal{F}$, @eq:ochr-transfer içindeki gibi olsun. $d_1, \dots, d_t$, $\mathcal{R}(f_1, \dots, f_s)$'yi $a$ yakınında üretsin. $x$'te $\sum_i a_ig_i = 0$ ise (a)'daki gibi $(a_1, \dots, a_p) = \sum_l b_lc_l$'dir ve $0 = \sum_l b_lf_l$'dir. Demek ki $b$, $d_1, \dots, d_t$'nin bir bileşimidir. Buna göre $t$ tane $\sum_l d_{ml}c_l$ vektörü $\mathcal{R}(g_1, \dots, g_p)$'yi $a$ yakınında üretir.
:::

@fig:ochr-three üç durumu gösteriyor. (a)'da $\mathcal{H}$'nin bağıntıları $\mathcal{F}$'nin üreteçleri olur. (b)'de $\mathcal{F}$'nin üreteçleri $\mathcal{H}$'nin bağıntıları olur.

::: figure fig:ochr-three {fig=n15-ochr-three width=1.0}
@thm:ochr-serre teoreminin üç durumu. Dolu bir kutu, koherent olduğu bilinen bir demettir. Bir kutunun ikinci satırı, ispatın bu demetten aldığı ya da onun için bulduğu listeyi adlandırır.
:::

Bundan sonra $X$ bir karmaşık manifold ve $\mathcal{A} = \mathcal{O} = \mathcal{O}_X$'tir. $\mathcal{F}$ ve $\mathcal{G}$, $\mathcal{O}$-modülleri demetleri olsun. $\mathcal{F} \otimes \mathcal{G}$ *modül demetlerinin tensör çarpımı*, $U \mapsto \mathcal{F}(U) \otimes_{\mathcal{O}(U)} \mathcal{G}(U)$'ya eşlik eden demettir. Sapları $\mathcal{F}_x \otimes_{\mathcal{O}_x} \mathcal{G}_x$'tir. $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ *homomorfizma demeti*nin $U$ üzerindeki kesitleri $\mathcal{F}|_U \to \mathcal{G}|_U$ homomorfizmalarıdır. $\operatorname{Ann}(\mathcal{F}) \subseteq \mathcal{O}$ *sıfırlayanı*, $h\mathcal{F} = 0$ olan $h$ fonksiyonlarından oluşur. Bir $\mathcal{F} \subseteq \mathcal{G}$ alt demeti ve $g \in \mathcal{O}(X)$ için $(\mathcal{F} : g) \subseteq \mathcal{G}$, $\mathcal{G}$'nin $gs \in \mathcal{F}$ olan $s$ kesitlerinin demeti olsun.

::: corollary cor:ochr-calculus (Koherent demetler için kurallar) {lean="none: rests on thm:ochr-serre and thm:ochr-oka"}
$\mathcal{F}$ ve $\mathcal{G}$, $X$ üzerinde koherent demetler olsun.

1. $\mathcal{G}$'nin sonlu tipli her alt demeti koherenttir.
2. Her $\mathcal{F} \to \mathcal{G}$ homomorfizmasının çekirdeği, görüntüsü ve koçekirdeği koherenttir.
3. $\mathcal{F} \oplus \mathcal{G}$ koherenttir. $\mathcal{F}$ ve $\mathcal{F}'$, $\mathcal{G}$'nin koherent alt demetleriyse $\mathcal{F} + \mathcal{F}'$ ve $\mathcal{F} \cap \mathcal{F}'$ koherenttir.
4. Bir $\mathcal{F}$ $\mathcal{O}$-modülleri demeti ancak ve ancak her noktanın yakınında bir $\mathcal{O}^q \to \mathcal{O}^p \to \mathcal{F} \to 0$ tam dizisi varsa koherenttir.
5. $\mathcal{F} \otimes \mathcal{G}$ ve $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ koherenttir. $\mathcal{H}om(\mathcal{F}, \mathcal{G})$'nin $x$'teki sapı $\operatorname{Hom}(\mathcal{F}_x, \mathcal{G}_x)$'tir.
6. $\operatorname{Ann}(\mathcal{F})$ koherenttir ve $x$'teki sapı $\operatorname{Ann}(\mathcal{F}_x)$'tir. Koherent bir $\mathcal{F} \subseteq \mathcal{G}$ alt demeti ve $g \in \mathcal{O}(X)$ için $(\mathcal{F} : g)$ demeti koherenttir.
7. 6\. maddedeki durumda her $a \in X$ noktasının, bütün $N \ge N_0$'lar için $U$ üzerinde $(\mathcal{F} : g^N) = (\mathcal{F} : g^{N_0})$ olacak biçimde, bir $U$ komşuluğu ve bir $N_0$ sayısı vardır.
:::

::: proof
1. Alt demetin kesitleri, aynı bağıntılarla, $\mathcal{G}$'nin kesitleridir.
2. $\mathcal{F}$'nin görüntüsü $\mathcal{G}$'nin sonlu tipli bir alt demetidir, dolayısıyla 1. madde gereğince koherenttir. Şimdi @thm:ochr-serre teoremini $0 \to \ker \to \mathcal{F} \to \operatorname{im} \to 0$ ve $0 \to \operatorname{im} \to \mathcal{G} \to \operatorname{coker} \to 0$ için kullanın.
3. $0 \to \mathcal{F} \to \mathcal{F} \oplus \mathcal{G} \to \mathcal{G} \to 0$ dizisini ve @thm:ochr-serre teoremini kullanın. $\mathcal{F} + \mathcal{F}'$ toplamı $\mathcal{F} \oplus \mathcal{F}' \to \mathcal{G}$'nin görüntüsüdür, $\mathcal{F} \cap \mathcal{F}'$ ise $\mathcal{F} \to \mathcal{G}/\mathcal{F}'$'nin çekirdeğidir.
4. Koherent bir demetin @eq:ochr-presentation gereğince böyle dizileri vardır. Tersine, $\mathcal{O}^q$ ve $\mathcal{O}^p$, @thm:ochr-oka gereğince koherenttir ve 2. madde koçekirdeğe uygulanır.
5. Verilen bir noktanın yakınında $\mathcal{F}$, $s_1, \dots, s_p$ üreteçleriyle, $M = (M_{ij}) : \mathcal{O}^q \to \mathcal{O}^p$'nin koçekirdeği olsun. Modüllerin tensör çarpımı sağdan tamdır, dolayısıyla $\mathcal{F} \otimes \mathcal{G}$, $M : \mathcal{G}^q \to \mathcal{G}^p$'nin koçekirdeğidir. $V$ açık olsun. Bir $\mathcal{F}|_V \to \mathcal{G}|_V$ homomorfizmasını, $s_i$'lerin $g_i \in \mathcal{G}(V)$ görüntüleri belirler. Bir $(g_i)$ sıralı listesi ancak ve ancak bütün $j$'ler için $\sum_i M_{ij}g_i = 0$ ise bir homomorfizmaya aittir. Demek ki $\mathcal{H}om(\mathcal{F}, \mathcal{G})$, devrik $M^T : \mathcal{G}^p \to \mathcal{G}^q$'nun çekirdeğidir. Modüller için aynı akıl yürütme, $M^T : \mathcal{G}_x^p \to \mathcal{G}_x^q$'nun çekirdeğinin $\operatorname{Hom}(\mathcal{F}_x, \mathcal{G}_x)$ olduğunu gösterir.
6. Bir noktanın yakınındaki $s_1, \dots, s_p$ üreteçleriyle $\operatorname{Ann}(\mathcal{F})$, $h \mapsto (hs_1, \dots, hs_p)$ olan $\mathcal{O} \to \mathcal{F}^p$'nin çekirdeğidir. Sapı, $\mathcal{F}_x$'in üreteçlerini sıfırlayan filizlerden oluşur. $(\mathcal{F} : g)$ demeti, $s \mapsto gs$ olan $\mathcal{G} \to \mathcal{G}/\mathcal{F}$'nin çekirdeğidir.
7. $(\mathcal{F} : g^N)$ demetleri $N$ ile artar. $\mathcal{G}_a$ modülü $\mathcal{O}_a$ Noether halkası üzerinde sonlu üreteçlidir, dolayısıyla $a$'daki sapların zinciri, diyelim $N_0$'dan başlayarak, sabit olur. @lem:ochr-near lemmasının 3. maddesi gereğince $a$'nın bir $U$ komşuluğu üzerinde $(\mathcal{F} : g^{N_0}) = (\mathcal{F} : g^{N_0 + 1})$'dir. $(\mathcal{F} : g^{N + 1}) = \bigl((\mathcal{F} : g^N) : g\bigr)$ olduğundan zincir, $U$ üzerinde, $N_0$'dan başlayarak sabittir.
:::

Koherent bir demetin her noktada bir sayısı vardır. $\mathcal{F}$'nin $x$'teki *lifi*, $\mathcal{F}(x) = \mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x$ vektör uzayıdır. Nakayama lemması (@thm:jrad-nakayama, @cor:jrad-lift-generators) gereğince bunun boyutu, $\mathcal{F}_x$'in en küçük üreteç sayısıdır. $\mathcal{F}$'nin *desteği*, $\mathcal{F}_x \ne 0$ olan $x$ noktalarının kümesidir.

::: proposition prop:ochr-support (Destek analitiktir) {lean="none: rests on cor:ochr-calculus"}
$\mathcal{F}$, $X$ üzerinde koherent bir demet olsun. Verilen bir noktanın yakınında bir $M : \mathcal{O}^q \to \mathcal{O}^p$ matrisinin koçekirdeği olsun.

1. Bu noktanın yakınında $\dim \mathcal{F}(x) = p - \operatorname{rank} M(x)$'tir. Her $s$ için $\{x \in X : \dim \mathcal{F}(x) \ge s\}$ kümesi $X$'te analitik bir kümedir.
2. $\mathcal{F}$'nin desteği $\{x : \dim \mathcal{F}(x) \ge 1\}$ kümesidir. Aynı zamanda $\operatorname{Ann}(\mathcal{F})$'deki fonksiyonların ortak sıfırlarının kümesidir. $p = q$ için, noktanın yakınında, $\{\det M = 0\}$ kümesidir.
:::

::: proof
1. $M$'nin sütunları $x$'te $M$'nin görüntüsünü üretir. Demek ki $\mathcal{F}(x)$, $\mathbb{C}^p = \mathcal{O}_x^p/\mathfrak{m}_x\mathcal{O}_x^p$'nin, $M(x)$'in sütunlarının gerdiği uzaya göre bölüm uzayıdır. Boyutu $p - \operatorname{rank} M(x)$'tir. Bu, ancak ve ancak $\operatorname{rank} M(x) \le p - s$ ise en az $s$'dir. $1 \le s \le p$ için bunun anlamı, $M$'nin $p - s + 1$ boyutlu bütün minörlerinin $x$'te sıfır olmasıdır. $s \le 0$ için küme bütün uzaydır, $s > p$ için boştur. Demek ki küme her noktanın yakınında sonlu sayıda holomorf denklemle verilir.
2. Nakayama lemması gereğince ancak ve ancak $\mathcal{F}(x) = 0$ ise $\mathcal{F}_x = 0$'dır. $\operatorname{Ann}(\mathcal{F})_x = \operatorname{Ann}(\mathcal{F}_x)$'teki bütün fonksiyonlar ancak ve ancak bu ideal $\mathcal{O}_x$ değilse, yani ancak ve ancak $\mathcal{F}_x \ne 0$ ise $x$'te sıfırdır. $p = q$ için ancak ve ancak $\det M(x) = 0$ ise $\operatorname{rank} M(x) < p$'dir.
:::

::: example ex:ochr-support (Sivri uçlu eğri üzerinde bir demet)
$\mathcal{F}$ şunun koçekirdeği olsun:
$$ M = \begin{pmatrix} w & z^2 \\ z & w \end{pmatrix} : \mathcal{O}^2 \to \mathcal{O}^2 , \qquad \det M = w^2 - z^3 . $$ {#eq:ochr-cusp-matrix}
Demek ki desteği $w^2 = z^3$ sivri noktalı eğrisidir. $M(x)$'in rankı eğrinin dışında 2'dir. Eğri üzerinde, $M(0, 0) = 0$ olan $(0, 0)$ dışında, 1'dir. Demek ki, @fig:ochr-support içindeki gibi, $\dim \mathcal{F}(x)$ üç durumda $0$, $1$ ya da $2$'dir.

Demetin başka bir betimlemesi vardır. $t \mapsto (t^2, t^3)$, eğrinin parametrelemesi olsun. $e_1$'i $1$'e, $e_2$'yi $-t$'ye göndeririz. $M$'nin sütunları $t^3 - t^2 \cdot t = 0$'a ve $(t^2)^2 - t^3 \cdot t = 0$'a gider. Demek ki $\mathcal{F}$, $t$'nin fonksiyonlarını, $z = t^2$ ve $w = t^3$'ün fonksiyonları üzerinde bir modül olarak betimler. Sivri noktada iki üreteç gereklidir: $1$ ve $t$. Bunun bir izomorfizma olduğunu bir alıştırma gösterir (@exr:ochr-normalization).
:::

::: figure fig:ochr-support {fig=n15-ochr-support width=0.7}
$w^2 = z^3$ sivri noktalı eğrisinin gerçek noktaları ile @ex:ochr-support içindeki demetin $\dim \mathcal{F}(x)$ sayıları.
:::

$\dim \mathcal{F}(x)$ sayısı özel noktalarda yalnızca yukarı çıkabilir: $a$ yakınında en çok $\dim \mathcal{F}(a)$'dır. Bir $r \ge 0$ için, $x$'in bir $U$ komşuluğu üzerinde, $\mathcal{F}|_U \cong \mathcal{O}_U^r$ ise demet $x$'te *yerel serbesttir*.

::: proposition prop:ochr-free (Bir demetin yerel serbest olduğu noktalar) {lean="none: rests on prop:ochr-support"}
$X$ bağlantılı olsun, $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun ve $r$, $x \in X$ için $\dim \mathcal{F}(x)$'in en küçük değeri olsun. Bir $x$ noktası için şu koşullar denktir:

1. $\mathcal{F}$, $x$'te yerel serbesttir;
2. $\mathcal{F}_x$ modülü $\mathcal{O}_x$ üzerinde serbesttir;
3. $\dim \mathcal{F}(x) = r$'dir.

Öteki noktalar $X$'te iç noktası olmayan analitik bir küme oluşturur.
:::

::: proof
*$B = \{x : \dim \mathcal{F}(x) \ge r + 1\}$ kümesi.* Bu küme @prop:ochr-support gereğince analitiktir ve $B \ne X$'tir. $B$'nin iç noktaları olduğunu varsayalım. $x$, iç noktaların $B^{\circ}$ kümesinin kapanışında olsun ve $V$, $x$'in, bir haritada yuvar olan bir komşuluğu olsun. O zaman $B$, $V$'nin boş olmayan açık bir alt kümesini içerir. @lem:aset-identity gereğince $V \subseteq B$'dir, dolayısıyla $x \in B^{\circ}$'dir. Buna göre $B^{\circ}$ hem açık hem kapalıdır. $X$ bağlantılı olduğundan $B = X$'tir ve bu bir çelişkidir.

*1'den 2'ye.* $\mathcal{O}_U^r$'nin $x$'teki sapı $\mathcal{O}_x^r$'dir.

*2'den 3'e.* $\mathcal{F}_x \cong \mathcal{O}_x^m$ olsun. $e_i$'lerin görüntüleri $x$ yakınında kesitlerdir. Bunlar $x$ yakınında bir $\mathcal{O}^m \to \mathcal{F}$ homomorfizması verir; bunun çekirdeği ve koçekirdeği koherenttir ve $x$'teki sapları $0$'dır. @lem:ochr-near lemmasının 2. maddesi gereğince ikisi de $x$ yakınında $0$'dır, dolayısıyla $x$ yakınında $\mathcal{F} \cong \mathcal{O}^m$'dir. Buna göre $x$ yakınındaki bütün $y$'ler için $\dim \mathcal{F}(y) = m$'dir. $B$'nin iç noktası olmadığından bu $y$'lerin bazıları $B$'de değildir. Demek ki $m = r$'dir.

*3'ten 1'e.* $s_1, \dots, s_r$, $x$ yakınında, filizleri $\mathcal{F}_x$'i üreten kesitler olsun. @lem:ochr-near gereğince $x$'in bir $U$ komşuluğu üzerinde $\mathcal{F}$'yi üretirler. $(a_1, \dots, a_r)$, bir $y \in U$ noktasında bunların arasındaki bir bağıntı olsun ve $a_i \ne 0$ olduğunu varsayalım. O zaman $y$ yakınında, $a_i(y') \ne 0$ olan bir $y' \in U$ noktası vardır. Orada $a_i$ tersinirdir, dolayısıyla $s_i$'nin filizi ötekilerin bir bileşimidir ve $\dim \mathcal{F}(y') \le r - 1$'dir. Bu, $r$'nin seçimiyle çelişir. Demek ki $0$'dan başka bağıntı yoktur ve $\mathcal{O}_U^r \cong \mathcal{F}|_U$'dur.
:::

@ex:ochr-support içinde $r = 0$'dır ve $\mathcal{F}$, sivri noktalı eğrinin dışında yerel serbesttir. $\mathbb{C}^2$ üzerinde $f(0) = 0$ olan fonksiyonların $\mathcal{I}$ ideal demeti $z$ ve $w$ ile üretilir; bunların bağıntılarını yalnızca $(w, -z)$ üretir. Demek ki $\dim \mathcal{I}(x) = 2 - \operatorname{rank}(w, -z)$'dir ve bu, $x \ne 0$ için $1$, $0$'da $2$'dir. Demet orijinin dışında serbesttir, orijinde serbest değildir.

::: check chk:ochr-calculus
1. $\mathbb{C}^2$ üzerinde $\mathcal{F} = (z^2w) \subseteq \mathcal{O}$ ve $g = w$ olsun. Bütün $N \ge 0$'lar için $(\mathcal{F} : g^N)$'yi, ayrıca $0$ yakınında ve $(0, 1)$ yakınında @cor:ochr-calculus sonucunun 7. maddesindeki en küçük $N_0$'ı bulun.
2. $\mathcal{F}$, $\mathbb{C}^2$ üzerinde, elemanları $z$ ve $w$ olan köşegen matrisin koçekirdeği olsun. Her noktada $\dim \mathcal{F}(x)$'i, desteği ve sıfırlayanı bulun.
:::
