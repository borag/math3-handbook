---
title: Gromov teoremi
source: content/G17-geometric-group-theory/03-growth/08-grow-gromov.md
source_hash: "3a8199ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi parçaları birleştiriyoruz. Teoremin bildiğimiz bir yönü ve bundan önceki dört kısmı gerektiren bir yönü vardır.

::: theorem thm:grow-gromov (Gromov teoremi)
Sonlu üreteçli bir grup, ancak ve ancak sanal nilpotent ise polinom büyümelidir.
:::

Bu, **Gromov polinom büyüme teoremi**dir (Gromov's polynomial growth theorem) [@gromov1981b]. Aşağıdaki ispat Kleiner'ı izler [@kleiner2010]. Kısım 3.7'deki matrisler için verilen elemanter uslamlama Shalom ve Tao'yu izler [@shalomtao2010]. İspatın üç adımı vardır ve @fig:grow-steps bunları gösterir.

1. Grup, sonlu boyutlu ve $0$ olmayan bir $V$ uzayı üzerinde ortogonal dönüşümlerle etki eder. Bu uzayın elemanları, sabitler farkıyla, harmonik Lipschitz fonksiyonlarıdır.
2. Sonlu indeksli bir alt grubun $\mathbb{Z}$ üzerine örten bir homomorfizması vardır.
3. Bu dönüşümün çekirdeğinin büyüme derecesi daha küçüktür. Bu yüzden çekirdek tümevarımla sanal nilpotenttir ve Milnor ile Wolf'un teoremi ispatı bitirir.

::: figure fig:grow-steps {fig=g17-grow-steps width=1.0}
@thm:grow-gromov için verilen ispat. Üst satırda kullanılan sonuçlar, alt satırda her adımdan sonra $G$ hakkında bildiklerimiz vardır. Geri dönen ok, $d$ derecesi üzerine tümevarımdır.
:::

İki lemmaya ihtiyacımız var. Birincisi, çekirdeğin bir derece kaybettiğini söyler.

::: lemma lem:grow-kernel (Bir çekirdeğin büyümesi)
Bütün $n \geq 1$ için $b_G(n) \leq Cn^d$ olsun ve $\pi \colon G \to \mathbb{Z}$ örten olsun. O zaman $K$ çekirdeği sonlu üreteçlidir, $d \geq 1$ olur ve öyle bir $C'$ vardır ki bütün $n \geq 1$ için $b_K(n) \leq C' n^{d-1}$ sağlanır.
:::

::: proof
@lem:grow-milnor gereğince $K$'nin sonlu ve simetrik bir $T$ üreteç kümesi vardır. $\pi(t) = 1$ olan bir $t$ seçelim ve $G$ için $S = T \cup \{ t, t^{-1} \}$ alalım. Bu yalnızca $C$'yi değiştirir. $k \in B_K(n)$ ve $0 \leq i \leq n$ olmak üzere $kt^i$ elemanları birbirinden farklıdır ve uzunlukları en çok $2n$'dir. Bu yüzden $(n + 1) \, b_K(n) \leq b_G(2n) \leq 2^d C n^d$ olur. $b_K(n) \geq 1$ olduğundan bu, $d \geq 1$ olmasını gerektirir ve $C' = 2^d C$ ile sınırı verir.
:::

::: lemma lem:grow-invariant-product (Değişmez bir iç çarpım)
Bir $G$ grubu, sonlu boyutlu bir $V$ gerçek vektör uzayı üzerinde doğrusal dönüşümlerle etki etsin ve $\|\cdot\|$, $V$ üzerinde bütün $g \in G$ için $\|gv\| = \|v\|$ olan bir norm olsun. O zaman $V$'nin, $G$'nin koruduğu bir iç çarpımı vardır.
:::

::: proof
$\mathcal{Q}$, $V$ üzerinde bütün $v$'ler için $q(v, v) \leq \|v\|^2$ olan pozitif yarı tanımlı simetrik çift doğrusal $q$ formlarının kümesi olsun. Bu küme kompakt ve dışbükeydir. $V$ üzerindeki bütün normlar denk olduğundan pozitif tanımlı bir form da içerir. $G$, $\mathcal{Q}$ üzerinde $(gq)(v, w) = q(g^{-1}v, g^{-1}w)$ ile etki eder. $V$'nin bir tabanını sabit tutalım ve $\det q$, $q$'nun matrisinin determinantı olsun. $g$ dönüşümü normun birim yuvarını korur, bu yüzden onun hacmini de korur ve $\det g = \pm 1$ olur. Dolayısıyla $\det(gq) = \det q$ olur.

$q$, $\mathcal{Q}$ içinde determinantı en büyük olan bir form olsun. O zaman $\det q > 0$ olur, bu yüzden $q$ pozitif tanımlıdır. Böyle yalnız bir form vardır. Bunu görmek için $q' \neq q$ böyle başka bir form olsun. $q$ için ortonormal, $q'$ için ortogonal olan bir tabanda $q'$ formunun köşegen elemanları $\lambda_i$ olsun. $\lambda_i$'lerin çarpımı $1$'dir ve hepsi birden $1$ değildir. Bu yüzden şu elde edilir:
$$ \det \frac{q + q'}{2} = \det q \cdot \prod_i \frac{1 + \lambda_i}{2} > \det q \cdot \prod_i \sqrt{\lambda_i} = \det q , $$
oysa $\frac12(q + q') \in \mathcal{Q}$ olur. Bu bir çelişkidir. $gq$ formunun determinantı $q$'nunkiyle aynıdır, bu yüzden bütün $g \in G$ için $gq = q$ olur.
:::

Sözle: normun birim yuvarını içeren bütün elipsoitler arasında hacmi en küçük olan bir elipsoit vardır ve bu elipsoit biriciktir.

::: proof {of=thm:grow-gromov}
Sonlu üreteçli sanal nilpotent bir grup, @thm:grow-nilpotent ve @prop:grow-invariant gereğince polinom büyümelidir. Öbür yön için bütün $n \geq 1$ değerlerinde $b_G(n) \leq Cn^d$ olsun. $d$'yi büyütebiliriz, bu yüzden $d \geq 0$ bir tam sayı olsun. $d$ üzerine tümevarım kullanıyoruz ve şunu iddia ediyoruz: büyüme fonksiyonu en çok $n^d$'nin bir sabit katı olan her sonlu üreteçli grup sanal nilpotenttir.

$d = 0$ için $b_G$ fonksiyonu sınırlıdır, bu yüzden $G$ sonludur ve aşikâr alt grubun indeksi sonludur. $d \geq 1$ olsun ve iddia $d - 1$ için geçerli olsun. $G$'nin sonsuz olduğunu varsayabiliriz.

*Adım 1: etki.* $\mathcal{H}$, $G$ üzerindeki harmonik Lipschitz fonksiyonlarının uzayı olsun. @thm:grow-kleiner gereğince bu uzay sonlu boyutludur. Polinom büyümeli bir grubun büyümesi üstelden yavaştır, bu yüzden @thm:grow-harmonic-exists gereğince sabit olmayan bir $F \in \mathcal{H}$ vardır. $V$, $\mathcal{H}$'nin sabit fonksiyonlara göre bölümü olsun. O zaman $V \neq 0$ olur. $\operatorname{Lip}(f) = 0$ ise $f$ sabittir, bu yüzden $\operatorname{Lip}$, $V$ üzerinde bir normdur. $G$'nin $(g \cdot f)(x) = f(g^{-1}x)$ etkisi doğrusaldır ve bu normu korur. @lem:grow-invariant-product gereğince $G$, $V$ üzerinde bir iç çarpımı korur. Ortonormal bir tabanda, $G$'den $\dim V$ satırlı ortogonal matrislere giden bir $\Phi$ homomorfizması elde ederiz. Bu matrisler üniterdir.

*Adım 2: $\mathbb{Z}$ üzerine bir dönüşüm.* $G$ içinde sonlu indeksli olan ve $\mathbb{Z}$ üzerine örten bir homomorfizması bulunan bir $G'$ alt grubu arıyoruz.

Önce $\Phi(G)$ sonsuz olsun. Bu grup $G$'nin bir bölümüdür, bu yüzden polinom büyümelidir. @thm:grow-unitary gereğince sonlu indeksli değişmeli bir $Q$ alt grubu vardır. $Q$ sonlu üreteçli ve sonsuzdur, bu yüzden @thm:fab-structure gereğince $\mathbb{Z}$ üzerine örten bir homomorfizması vardır. $G' = \Phi^{-1}(Q)$ olsun.

Şimdi $\Phi(G)$ sonlu olsun. O zaman $\Phi$'nin $G'$ çekirdeği sonlu indekslidir. $g \in G'$ için $F$ ve $g^{-1} \cdot F$ fonksiyonları bir sabit kadar farklıdır. Bu yüzden şunu sağlayan bir $c(g)$ sayısı vardır:
$$ F(gx) - F(x) = c(g) \qquad \text{bütün şu değerler için: } x \in G . $$ {#eq:grow-cocycle}
$F(ghx) - F(x) = (F(ghx) - F(hx)) + (F(hx) - F(x))$ eşitliğinden $c \colon G' \to \mathbb{R}$ dönüşümünün bir homomorfizma olduğunu görürüz. $c = 0$ olduğunu varsayalım. O zaman $F$ her $G'x$ yan kümesi üzerinde sabittir. Bu yan kümeler sonlu sayıdadır, bu yüzden $F$ sonlu sayıda değer alır ve @lem:grow-maximum gereğince $F$ sabittir. Ama sabit değildir. Bu yüzden $c(G')$, $\mathbb{R}$'nin $0$ olmayan sonlu üreteçli bir alt grubudur. $0$ dışında sonlu mertebeli elemanı yoktur, bu yüzden $r \geq 1$ olmak üzere $\mathbb{Z}^r$'ye izomorftur (@cor:fab-torsion-free) ve $\mathbb{Z}$ üzerine örten bir homomorfizması vardır.

*Adım 3: çekirdek.* @prop:grow-invariant gereğince $G'$, aynı $d$ ve başka bir sabitle polinom büyümelidir. $K$, $G' \to \mathbb{Z}$ dönüşümünün çekirdeği olsun ve $t \in G'$ elemanının görüntüsü $1$ olsun. @lem:grow-kernel gereğince $K$ sonlu üreteçlidir ve $b_K(n) \leq C'n^{d-1}$ olur. $d - 1$ için iddia gereğince $K$ grubunun, sonlu bir $m$ indeksli nilpotent bir alt grubu vardır. @thm:grow-milnor-wolf için verilen ispatın Adım 2'sindeki gibi $N$, $K$ içinde $m$ indeksli bütün alt grupların kesişimi olsun. $N$ nilpotenttir, $tNt^{-1} = N$ olur ve $N\langle t \rangle$, $G'$ içinde, dolayısıyla $G$ içinde de sonlu indekslidir.

$N \langle t \rangle$ grubu sonlu üreteçlidir. $N$ çözülebilir ve $N$'ye göre bölüm devirli olduğundan bu grup çözülebilirdir (@thm:solv-closure). Polinom büyümelidir, bu yüzden @thm:grow-milnor-wolf gereğince sanal nilpotenttir. Onun içinde sonlu indeksli olan nilpotent bir alt grup, $G$ içinde de sonlu indekslidir. Bu, iddiayı $d$ için ispatlar.
:::

Her varsayımın bir yeri vardır. $G$'nin sonsuz olması $F$ fonksiyonunu verir. Üstelden yavaş büyüme, $F$ için ve Milnor lemması için yeterlidir. $n^d$ kuvveti ise sonlu boyut için, üniter grup için ve tümevarım için gereklidir.

İspat yapıcı değildir: nilpotent alt grubu bulmaz, onun indeksi için bir sınır da bulmaz. Ama söylediğinden fazlasını verir. @eq:grow-bass gereğince sanal nilpotent bir grubun derecesi bir tam sayıdır. Bu yüzden $b(n) \leq Cn^{2.5}$ olan bir grupta $b(n) \leq C'n^2$ olur.

## Katılık

::: corollary cor:grow-rigidity (Nilpotent gruplara benzeyen gruplar)
$G$ ve $H$ kuazi izometrik olan sonlu üreteçli gruplar olsun. $H$ sanal nilpotent ise $G$ de sanal nilpotenttir.
:::

::: proof
$H$ polinom büyümelidir. @prop:grow-invariant gereğince $b_G \lesssim b_H$ olur, bu yüzden $G$ polinom büyümelidir. @thm:grow-gromov sonucunu kullanın.
:::

Demek ki cebirsel bir özellik çok uzaktan görülebilir. Bu sonuç, $G$ ve $H$'nin ortak ölçülebilir olduğunu söylemez.

::: example ex:grow-rigid-plane (Küçük $k$ için $\mathbb{Z}^k$'ye benzeyen gruplar)
$G$, $k \leq 3$ olmak üzere $\mathbb{Z}^k$'ye kuazi izometrik olsun. O zaman @eq:grow-bass gereğince $G$'nin, $\sum i r_i = k$ olan sonlu indeksli nilpotent bir $N$ alt grubu vardır. @eq:grow-commutators gereğince $N/\gamma_2$'nin üreteçlerinin komütatörleri $\gamma_2/\gamma_3$'ü üretir. $r_1 \leq 1$ ise en çok bir üretecin mertebesi sonsuzdur ve $\gamma_2/\gamma_3$ sonludur. Bu yüzden $r_2 \geq 1$ olması, $r_1 \geq 2$ ve $k \geq 4$ olmasını gerektirir. Dolayısıyla $r_2 = 0$ olur ve yine @eq:grow-commutators gereğince sonraki bütün bölümler sonludur. Bu yüzden $\gamma_2$ sonludur ve $r_1 = k$ olur.

$N$ grubu, sonlu $\gamma_2$ grubu üzerinde eşlenik alma ile etki eder ve bu etkinin $M$ çekirdeği sonlu indekslidir. $M$'nin komütatörleri $\gamma_2$ içindedir ve $M$ ile değişmelidir, bu yüzden $m = |\gamma_2|$ ve $u, v \in M$ için $[u^m, v] = [u, v]^m = 1$ olur. O zaman $M$'nin merkezi bütün $u^m$'leri içerir. $M$'nin komütatörlerini de içerir. Bu yüzden $M$'nin merkezine göre bölümü değişmeli ve sonlu üreteçlidir ve bu bölümde her $u$ için $u^m = 1$ olur. Dolayısıyla bölüm sonludur ve $G$ sanal olarak $\mathbb{Z}^k$'dir.
:::

::: check chk:grow-gromov
1. İspat, $G = \mathbb{Z}^2$ için hangi $V$'yi, hangi $\Phi$'yi ve hangi $c$'yi verir?
2. $F_2$ serbest grubu için ilk olarak hangi adım başarısız olur?
3. $d < 1$ olmak üzere $b_G(n) \leq Cn^d$ olsun. @lem:grow-kernel, $G$ hakkında ne söyler?
:::
