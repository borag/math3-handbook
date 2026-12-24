---
title: "Çözümler"
source: content/A10-homological-algebra/11-triangulated-categories/solutions.md
source_hash: "cc6a7968"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tria-opening
1. Evet. $rf = 1$ olan bir doğrusal $r$ vardır ve bu eşitlik $\mathsf{K}(\mathsf{Vect}_k)$'de de geçerlidir. Orada $fe = 0$ ise $e = rfe = 0$ olur.
2. $p\colon \mathbb{Z} \to \mathbb{Z}/2$ ve $\iota\colon \mathbb{Z}/2 \to \operatorname{cone}(p)$ olsun. O zaman $\mathsf{K}(\mathsf{Ab})$'de $\iota p = 0$'dır. $0$'dan $\iota$'ya bir homotopi, $ps = 1$ olan bir $s\colon \mathbb{Z}/2 \to \mathbb{Z}$'dir. Ama $s = 0$'dır, dolayısıyla $\iota \neq 0$ olur.
3. Çift tam sayılar için. Koşul $n = 2s$'dir.
:::

::: answer chk:tria-axioms
1. $-u[1] = 1$ olduğundan $X \xrightarrow{-1} X \to 0 \to X[1]$.
2. @prop:tria-five gereğince $Q = 0$'dır. Dolayısıyla $f$ bir izomorfizmadır ve $g = 0$'dır.
3. $v[n]$ ile bileşke alınarak, her $n$ için $\operatorname{Hom}(W, Y[n]) \cong \operatorname{Hom}(W, Z[n])$.
:::

::: answer chk:tria-homotopy-category
1. $c(x, y) = (ax, by)$. Başka her $s$, $ds + sd = 0$ eşitliğini sağlar, dolayısıyla komplekslerin bir $A[1] \to B'$ morfizmasıdır. $c$'yi $\iota' s \pi$ kadar değiştirir.
2. Burada $f(x, y) = (x, vy)$, $g(x, z) = (x, z)$ ve $h(y, z) = (0, y)$'dir. Dolayısıyla $R = Q$ ve $g = 1$'dir. $P = \operatorname{cone}(1)$ büzülebilir olduğundan $\mathsf{K}(\mathcal{A})$'da $f = 0$ ve $h = 0$ olur.
3. $u = m$ ve $v = n$ için koşul $1 = ns^0 - ms^{-1}$'dir. Bunun ancak ve ancak $m$ ve $n$'nin $\pm 1$ dışında ortak böleni yoksa çözümü vardır.
:::

::: answer chk:tria-homological
1. $F$ üçgeni seçkin bir üçgene gönderir. Nesnelerinden ikisi $0$ ise, TR2 ve @prop:tria-five önermesinin 3. maddesi gereğince üçüncüsü de öyledir.
2. Evet, çünkü $\operatorname{Hom}(\mathbb{Z}^r, X) = H^0(X)^r$'dir. $\mathbb{Z}^{(\mathbb{N})}$ grubu kompakt bir nesne değildir: birim morfizması $\mathbb{Z}$'nin kopyalarının bir direkt toplamına giden bir morfizmadır ve $\operatorname{Hom}(\mathbb{Z}^{(\mathbb{N})}, \mathbb{Z})$ gruplarının direkt toplamında değildir.
3. Sınıf $1 - 1 = 0$'dır. Ama $H^0(P_6) = \mathbb{Z}/6$ olduğundan $P_6 \not\cong 0$'dır.
:::

::: answer chk:tria-fractions
1. Tek bir nesnesi olan ve endomorfizma halkası $\mathbb{Q}$ olan kategori.
2. $Q(0)$ bir izomorfizmadır ve $0$'dır (toplamsal bir kategoride). Dolayısıyla $Q(X) = 0$ olur.
3. $3/2$ ve $5/6$'nın yerini tutarlar. Bir tamamlama $x = 2$, $f' = 1$'dir, çünkü $3 \cdot 2 = 6 \cdot 1$'dir. Bileşke $(4, 5)$ çatısıdır, bu da $5/4$'tür.
:::

::: answer chk:tria-verdier
1. $\mathcal{N} = 0$ için $S_{\mathcal{N}}$ sınıfında yalnızca izomorfizmalar vardır, dolayısıyla $\mathcal{T}/\mathcal{N} = \mathcal{T}$'dir. $\mathcal{N} = \mathcal{T}$ için bölüm kategorisinin bütün nesneleri $0$'dır.
2. $X \oplus N \to X$ izdüşümünün üçüncü nesnesi $N[1]$'dir, dolayısıyla bu izdüşüm $S_{\mathcal{N}}$'dedir.
3. $\mathbb{Z}$'nin endomorfizma halkası $\mathbb{Q}$ olur, dolayısıyla $\mathbb{Z}$, $0$ değildir. $P_6$ nesnesi $\mathcal{N}$'dedir ve $0$ olur.
:::

::: answer chk:tria-limits
1. Birincisi $X$'tir. İkincisinde $1 - j$ birim dönüşümdür, dolayısıyla teleskop $0$'dır.
2. $\operatorname{Hom}(C, \bigoplus X_n) = \bigoplus \operatorname{Hom}(C, X_n)$ adımı.
3. Limit, $\operatorname{Hom}(\mathbb{Z}, \mathbb{Z}[1]) = 0$'ın limitidir. Dolayısıyla $\operatorname{Hom}(T, \mathbb{Z}[1])$, $\cdots \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \mathbb{Z}$'nin $R^1\lim$'idir; bu da, $\mathbb{Z}_2$, $2$-sel tam sayılar olmak üzere, $\mathbb{Z}_2/\mathbb{Z}$'dir.
:::

## Alıştırmalar

::: solution exr:tria-rotate
Üçüncü adım $(-u[1], -v[1], -w[1])$, dördüncüsü $(-v[1], -w[1], u[2])$, beşincisi ise şunu verir:
$$ Z[1] \xrightarrow{\ -w[1]\ } X[2] \xrightarrow{\ u[2]\ } Y[2] \xrightarrow{\ v[2]\ } Z[2] . $$
:::

::: solution exr:tria-iso
$(1_X, u, 0)$ üçlüsü, $X \xrightarrow{1} X \to 0 \to X[1]$ üçgeninden bu üçgene bir izomorfizmadır. Dolayısıyla TR1 uygulanır.
:::

::: solution exr:tria-k0-shift
$[X[1]] = -[X]$ olduğunu biliyoruz. $X$ yerine $X[-1]$ konursa bu, $[X[-1]] = -[X]$ olur ve tümevarım formülü verir. $X \to X \oplus Y \to Y \xrightarrow{0} X[1]$ üçgeni, $X \xrightarrow{1} X \to 0 \to X[1]$ ile $0 \to Y \xrightarrow{1} Y \to 0$'ın toplamıdır, dolayısıyla @exr:tria-sum gereğince seçkindir. Bu, ikinci formülü verir. Grubun bir elemanı $\pm[X_i]$ terimlerinin sonlu bir toplamıdır. Bu eleman, $+$ işareti için $X_i$ ve $-$ işareti için $X_i[1]$ nesnelerinin direkt toplamının sınıfıdır.
:::

::: solution exr:tria-sum
$(u, v, w)$ ve $(u', v', w')$ seçkin olsun ve seçkin bir $X \oplus X' \xrightarrow{u \oplus u'} Y \oplus Y' \to C \to (X \oplus X')[1]$ üçgeni alın. TR3, izdüşümlerle, $C \to Z$ ve $C \to Z'$ verir. Bunlar birlikte bir $c\colon C \to Z \oplus Z'$ morfizmasıdır ve $(1, 1, c)$, iki üçgenin toplamına bir morfizmadır. $\operatorname{Hom}(W, -)$ funktörü iki satırdan da tam diziler yapar. Beş lemması gereğince $\operatorname{Hom}(W, c)$ her $W$ için birebir örtendir, dolayısıyla $c$ bir izomorfizmadır ve TR1 uygulanır.

$0\colon X' \to X$ morfizması $X' \to 0$ ile $0 \to X$'in toplamıdır. Bunların üçüncü nesneleri $X'[1]$ ve $X$'tir. Dolayısıyla yanıt $X \oplus X'[1]$'dir.
:::

::: solution exr:tria-composites
İlk iki nesne üzerinde $1_X$ ve $u$ olan kare, $X \xrightarrow{1} X \to 0 \to X[1]$'den $(u, v, w)$'ye gider ve değişmelidir. TR3 gereğince $vu = c \circ 0 = 0$ olan bir $c\colon 0 \to Z$ vardır. $(v, w, -u[1])$ için bu $wv = 0$ olduğunu, bir sonraki döndürme için de $-u[1]w = 0$ olduğunu söyler.
:::

::: solution exr:tria-mono-splits
$u$ mono olsun. $-1$ kadar kaydırılan @prop:tria-composites gereğince $u \circ w[-1] = 0$'dır. Dolayısıyla $w[-1] = 0$ ve $w = 0$ olur.

$w = 0$ olsun. $W = X$ ile @eq:tria-hom-into dizisinde $1_X$ elemanı $\pm w[-1] = 0$'a gider. Dolayısıyla bir $r\colon Y \to X$'ten gelir ve $ru = 1$ olur. $W = Z$ ile @eq:tria-hom-out dizisinde $1_Z$ elemanı $w = 0$'a gider. Dolayısıyla bir $s\colon Z \to Y$'den gelir ve $vs = 1$ olur.

$ru = 1$ ise $u$ monodur. $vs = 1$ ise $w = wvs = 0$'dır.
:::

::: solution exr:tria-two-of-three
@prop:tria-five önermesinin 1. maddesi $a$ ve $b$ durumunu ele alır. $(b, c, a[1])$ üçlüsü döndürülmüş üçgenlerin bir morfizmasıdır. Dolayısıyla $b$ ve $c$ izomorfizma ise $a[1]$ de öyledir, $a$ da öyledir. Bir döndürme daha, $c$ ve $a$ durumunu ele alır.

İkinci sorunun yanıtı hayırdır. $V$, $\mathsf{K}(\mathsf{Vect}_k)$'de, her $n$ için $k[n]$'nin sayılabilir sonsuzluktaki kopyasının toplamı olsun. O zaman $V \cong V \oplus V \cong V \oplus V[1]$ olur. $0\colon V \to V$'nin üçüncü nesnesi $V \oplus V[1] \cong V$'dir. Birinci $V \to V \oplus V \cong V$ içermesinin üçüncü nesnesi de $V$'dir. Demek ki iki üçgenin bütün nesneleri $V$'ye izomorftur, ama birinci morfizma yalnızca birinde $0$'dır.
:::

::: solution exr:tria-split
@prop:tria-mono-splits gereğince $ru = 1$ olan bir $r$ vardır. $(1_X, (r, v), 1_Z)$ üçlüsü parçalanan üçgene bir morfizmadır: $(r, v)u = (1, 0)$'dır, $(r, v)$'nin $Z$'ye izdüşümü $v$'dir ve üçüncü morfizmaların ikisi de $0$'dır. Parçalanan üçgen seçkindir (@exr:tria-k0-shift). @exr:tria-two-of-three gereğince ortadaki morfizma bir izomorfizmadır.
:::

::: solution exr:tria-graded
Bir cisim üzerinde her $C$ kompleksi, diferansiyeli $0$ olan $H(C)$ ile büzülebilir bir kompleksin toplamıdır. Diferansiyeli $0$ olan komplekslerin homotop morfizmaları eşittir. Dolayısıyla $H$, $\mathsf{K}(\mathsf{Vect}_k)$'den $\mathcal{T}$'ye bir denkliktir ve kaydırmaları korur.

@prop:lexh-cone-sequence gereğince seçkin üçgenleri tam üçgenlere gönderir. Tersine, $(u, v, w)$ tam olsun. O zaman $Z$, $(\ker u)[1]$'in $\operatorname{coker} u$ ile bir genişlemesidir. Bir parçalanma seçeriz ve üçgen, $\operatorname{coker} u$ üzerine izdüşüm ve $\ker u$'nun içermesiyle birlikte, $X \to Y \to \operatorname{coker} u \oplus (\ker u)[1] \to X[1]$'e izomorf olur. Demek ki $u$'su aynı olan iki tam üçgen izomorftur ve bunlardan biri $\operatorname{cone}(u)$'dan gelir. Dolayısıyla tam üçgenler seçkin üçgenlerin görüntüleridir ve aksiyomlar $\mathsf{K}(\mathsf{Vect}_k)$'den $\mathcal{T}$'ye taşınır.
:::

::: solution exr:tria-kernel
@eq:tria-homological gereğince $H$, $X$ ve $Y$'nin bütün kaydırmalarında $0$ ise $Z$'nin bütün kaydırmalarında da $0$'dır. Sınıf kaydırmalar ve izomorfizmalar altında kapalıdır ve $H(X \oplus Y) = H(X) \oplus H(Y)$ onun kalın olduğunu gösterir. Aynı dizi gereğince bir $s$ morfizması ancak ve ancak $H(s[n])$ her $n$ için bir izomorfizma ise $S_{\mathcal{N}}$'dedir.
:::

::: solution exr:tria-semisimple
$0 \to A \xrightarrow{i} B \to C \to 0$, $\mathcal{T}$'de tam olsun. O zaman $i$ monodur. @prop:tria-mono-splits gereğince $ri = 1$ olan bir $r$ vardır, dolayısıyla dizi parçalanır.

$f$, $\mathcal{T}$'de bir morfizma olsun. $p$ epi ve $i$ mono olmak üzere $f = ip$'dir. Birinci iddia gereğince $ri = 1$ ve $ps = 1$ olan $r$ ve $s$ vardır. Dolayısıyla $f(sr)f = i(ps)(ri)p = f$ olur. $\mathsf{K}(\mathsf{Ab})$'de $f = 2\colon \mathbb{Z} \to \mathbb{Z}$ alın. $\mathbb{Z}$'nin bütün $h$ endomorfizmaları tam sayılardır ve $2h2 = 2$'nin çözümü yoktur. Demek ki $\mathsf{K}(\mathsf{Ab})$ bir Abel kategorisi değildir.
:::

::: solution exr:tria-cone-not-functor
$a$ ve $b$'li karenin seçilen morfizması için $C(a, b)$ yazarız. $(u, v, w)$, $C = C(u)$ ile $u$'nun seçilen üçgeni olsun. $0 \to C$'nin seçilen üçgeninin bir $v_0\colon C \to C(0 \to C)$ izomorfizması vardır. $C[-1] \to 0$'ın seçilen üçgeninin bir $w_0\colon C(C[-1] \to 0) \to C$ izomorfizması vardır. Şöyle koyun:
$$ e = v_0^{-1}C(0, v), \qquad c = C(w[-1], 0)\,w_0^{-1} . $$
$vu = 0$ ve $u \circ w[-1] = 0$ olduğundan kareler değişmelidir. TR3'teki eşitlikler $ev = v$ ve $wc = w$ olduğunu söyler. $C(0, v)C(w[-1], 0)$ bileşkesi, $C[-1] \to 0$'dan $0 \to C$'ye giden, sıfır morfizmalarından oluşan kareye aittir. Bu kare, üçüncü nesnesi $0$ olan $0 \to 0$ üzerinden geçer. Dolayısıyla $ec = 0$ olur.

$w(c - 1) = 0$'dan, bir $k\colon C \to Y$ için $c = 1 + vk$ elde ederiz. $(e - 1)v = 0$'dan, bir $l\colon X[1] \to C$ için $e = 1 + lw$ elde ederiz. Dolayısıyla
$$ 0 = ec = c + lwc = 1 + vk + lw . $$
olur. Soldan $w$ ile bileşke alırız ve $wv = 0$'ı kullanırız. Dolayısıyla $w = -wlw$ olur.

$g\colon A \to B$ herhangi bir morfizma olsun. TR1 ve TR2 gereğince $g$, $B = X[1]$ ile seçkin bir $(u, v', g)$ üçgeninin üçüncü morfizmasıdır. @prop:tria-five gereğince $g = wa$ olan bir $a\colon A \to C(u)$ izomorfizması vardır. $h = -a^{-1}l$ için $ghg = -wlwa = wa = g$ elde ederiz.
:::

::: solution exr:tria-nine
$d = bu = u'a$ koyun. Üçüncü nesneleri $Z$, $Z'$, $X''$, $Y''$ ve $D$ olan seçkin $(u, v, w)$, $(u', v', w')$, $(a, a_1, a_2)$, $(b, b_1, b_2)$ ve $(d, d_1, d_2)$ üçgenlerini seçin.

$d = bu$'nun sekizyüzlüsü, şunları sağlayan $f_1\colon Z \to D$ ve $g_1\colon D \to Y''$ verir:
$$ f_1v = d_1b, \qquad d_2f_1 = w, \qquad g_1d_1 = b_1, \qquad b_2g_1 = u[1]d_2 , $$
ve $(f_1, g_1, v[1]b_2)$ seçkindir. $d = u'a$'nın sekizyüzlüsü, şunları sağlayan $f_2\colon X'' \to D$ ve $g_2\colon D \to Z'$ verir:
$$ f_2a_1 = d_1u', \qquad d_2f_2 = a_2, \qquad g_2d_1 = v', \qquad w'g_2 = a[1]d_2 , $$
ve $(f_2, g_2, a_1[1]w')$ seçkindir. $u'' = g_1f_2\colon X'' \to Y''$ ve $c = g_2f_1\colon Z \to Z'$ koyun; $(u'', v'', w'')$ üçüncü nesnesi $Z''$ olan seçkin bir üçgen olsun. TR2 gereğince $(g_1, v[1]b_2, -f_1[1])$ seçkindir. $u'' = g_1f_2$'nin sekizyüzlüsü, şunları sağlayan $f_3\colon Z' \to Z''$ ve $g_3\colon Z'' \to Z[1]$ verir:
$$ f_3g_2 = v''g_1, \qquad w''f_3 = a_1[1]w', \qquad g_3v'' = v[1]b_2, \qquad -f_1[1]g_3 = f_2[1]w'' , $$
ve $(f_3, g_3, -g_2[1]f_1[1]) = (f_3, g_3, -c[1])$ seçkindir. Dolayısıyla $(c, f_3, g_3)$, TR2 gereğince seçkindir. Bu, üçüncü sütundur; $(u'', v'', w'')$ ise üçüncü satırdır.

Kareler değişmelidir:
$$ \begin{aligned} cv &= g_2d_1b = v'b, & w'c &= a[1]d_2f_1 = a[1]w, & b_1u' &= g_1f_2a_1 = u''a_1, \\ v''b_1 &= f_3g_2d_1 = f_3v', & w''f_3 &= a_1[1]w', & b_2u'' &= u[1]d_2f_2 = u[1]a_2, \\ g_3v'' &= v[1]b_2 . \end{aligned} $$
Sonuncusu için $w[1]g_3 = d_2[1]f_1[1]g_3 = -d_2[1]f_2[1]w'' = -a_2[1]w''$ olur.
:::

::: solution exr:tria-idempotent
$X_1$, $X \xrightarrow{e} X \xrightarrow{e} \cdots$'nin, $X_2$ de $X \xrightarrow{1-e} X \to \cdots$'nin teleskopu olsun. Şu matris,
$$ \varphi = \begin{pmatrix} e & 1 - e \\ 1 - e & e \end{pmatrix} $$
$\varphi^2 = 1$ ve $\varphi \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \varphi = \begin{pmatrix} e & 0 \\ 0 & 1 - e \end{pmatrix}$ eşitliklerini sağlar. Dolayısıyla her derecede $\varphi$, $X \oplus X$'in $1 \oplus 0$ dönüşümlü dizisinden $e \oplus (1 - e)$ dönüşümlü dizisine bir izomorfizmadır. Teleskopların bir toplamı, toplamın bir teleskopudur (@exr:tria-sum). Dolayısıyla $X \cong X \oplus 0 \cong X_1 \oplus X_2$ olur.

İzomorfizmaya bakalım. $q_n\colon X \to X_1$, $n$ numaralı toplam teriminden gelsin, dolayısıyla $q_{n+1}e = q_n$ olur. O zaman $q_ne = q_{n+1}e^2 = q_n$'dir ve bütün $q_n$'ler, $qe = q$ olan aynı $q$'ya eşittir. Aynı biçimde $q'(1 - e) = q'$ olan $q'\colon X \to X_2$ elde ederiz. İzomorfizma, $x \mapsto \varphi(x, 0)$ ile $(q, q')$'nün bileşkesidir, dolayısıyla $\theta = (qe, q'(1 - e)) = (q, q')$'dür. Bütün toplam terimleri üzerindeki $e\colon X \to X$ dönüşümleri diziyle uyumludur, dolayısıyla $pq = e$ olan bir $p\colon X_1 \to X$ vardır. Aynı biçimde $p'q' = 1 - e$ olan bir $p'$ vardır. Dolayısıyla $(p, p')\theta = 1$ ve $(p, p') = \theta^{-1}$ olur. Demek ki $e = pq$, $\theta$ aracılığıyla görüldüğünde, $X_1$'e izdüşümdür.
:::

::: solution exr:tria-no-model
Bir sonraki üçgen $(2, 2, -2)$'dir ve $\mathbb{Z}/4$'te $-2 = 2$'dir. Dolayısıyla TR2 yine aynı üçgeni verir.

$2\colon X \to X$'in $\mathsf{K}(\mathcal{A})$'daki konisinin elemanları, $d(x, y) = (-dx, 2x + dy)$ ile $(x, y)$'dir. $H(x, y) = (y, 0)$ koyun. O zaman
$$ (dH + Hd)(x, y) = (-dy, 2y) + (2x + dy, 0) = (2x, 2y) . $$
Dolayısıyla koni üzerinde $2 = 0$'dır.

$\Phi$, $\mathcal{T}$'den $\mathsf{K}(\mathcal{A})$'nın üçgenlenmiş bir alt kategorisine, üçgenlenmiş kategorilerin bir denkliği olsun. Verilen üçgen gereğince $\Phi(\mathbb{Z}/4)$, $\Phi(\mathbb{Z}/4)$ üzerindeki $2$'nin bir üçüncü nesnesidir. Dolayısıyla koniye izomorftur ve onun üzerinde $2 = 0$'dır. Ama $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/4) = \mathbb{Z}/4$'te $2 \neq 0$'dır. Bu bir çelişkidir. Makale daha fazlasını ispatlar: bu kategori, kararlı bir model kategorisinin homotopi kategorisinin üçgenlenmiş bir alt kategorisi de değildir.
:::

::: solution exr:tria-k-theory
$\pi = p$ ya da $\pi = x$ olsun. O zaman $\pi^2 = 0$ ve $R/\pi R = \mathbb{F}_p$'dir. $R$ halkası bir esas ideal bölgesinin bir bölüm halkasıdır, dolayısıyla her sonlu üreteçli modül, $R$'nin ve $\mathbb{F}_p$'nin kopyalarının bir toplamıdır. Serbest toplam terimleri $\mathcal{T}_R$'de $0$'dır.

$R$-doğrusal bir $\mathbb{F}_p \to \mathbb{F}_p$ dönüşümü $\mathbb{F}_p$'de bir sayıdır. Bir dönüşüm $\mathbb{F}_p$'den $R^n$ üzerinden $\mathbb{F}_p$'ye giderse birinci parçasının değerleri $\pi R^n$'dedir, çünkü $\pi$ kaynağı sıfırlar. İkinci parçası $\pi R^n$'yi sıfırlar. Dolayısıyla bileşke $0$'dır. Demek ki $\mathcal{T}_R$'deki $\mathbb{F}_p^a \to \mathbb{F}_p^b$ morfizmaları $\mathbb{F}_p$ üzerindeki matrislerdir ve $\mathcal{T}_R$ sonlu boyutlu vektör uzaylarına denktir.

$\mathcal{T}_R$ yalnızca kalan cismini bilir. Halkaların biri için $p^2$, öteki için $p$ olan karakteristiği ve $R$'nin toplamsal grubunu unutur.
:::

::: solution exr:tria-search
`examples/A10/tria/tria_test.go` içindeki `TestSearch` fonksiyonu $2000$ çift alır. Kohomolojideki dönüşümlerin rankları her derecede bir tam dizinin koşullarını sağlar. $h$ dönüşümü, çiftlerin $1126$'sı için kohomolojide $0$ değildir. $h$, $H^i(Q) \to H^{i+1}(Y) \to H^{i+1}(P)$ dönüşümüdür, dolayısıyla örneğin $v$ kohomolojide birebir ise $0$'dır.
:::

::: solution exr:tria-lean
```lean
import Mathlib

open CategoryTheory Limits Pretriangulated

variable {C : Type*} [Category C] [Preadditive C] [HasZeroObject C] [HasShift C ℤ]
  [∀ n : ℤ, (shiftFunctor C n).Additive] [Pretriangulated C]

theorem comp_first_two (T : Triangle C) (hT : T ∈ distinguishedTriangles) :
    T.mor₁ ≫ T.mor₂ = 0 := by
  have h := contractible_distinguished T.obj₁
  obtain ⟨c, hc, _⟩ := complete_distinguished_triangle_morphism _ _ h hT (𝟙 _) T.mor₁ rfl
  exact hc.symm.trans zero_comp
```
İspat @exr:tria-composites çözümündeki ispattır. Mathlib'de iddia `comp_distTriang_mor_zero₁₂` olarak vardır.
:::
