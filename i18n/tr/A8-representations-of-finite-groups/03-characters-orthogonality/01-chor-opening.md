---
title: "İz unutmaz"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/01-chor-opening.md
source_hash: "26bcd2c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde, tersini söylemedikçe, $G$ sonlu bir gruptur ve her temsil $\mathbb{C}$ üzerindedir ve derecesi sonludur. @fig:chor-opening ile sorulan sorudan başlıyoruz.

## İki matris takımı

@sec:rgal-opening kısmındaki gibi, üçgenin $1$ köşesini $(0, 1)$ noktasına koyun; $v_1$ ve $v_2$ de merkezden $1$ ve $2$ köşelerine giden vektörler olsun. $A(g)$, $g$ simetrisinin standart tabandaki matrisi, $B(g)$ ise $v_1, v_2$ tabanındaki matrisi olsun. $P$, sütunları $v_1$ ve $v_2$ olan matris ise altı elemanın hepsi için $B(g) = P^{-1}A(g)P$ olur. Demek ki @fig:chor-opening içindeki iki satır, iki tabanda yazılmış tek bir temsildir.

İzler bunu $P$ olmadan gösterir. Kare matrisler için $\operatorname{tr}(XY) = \operatorname{tr}(YX)$ olduğundan
$$ \operatorname{tr}(P^{-1}A(g)P) = \operatorname{tr}(A(g)PP^{-1}) = \operatorname{tr} A(g). $$
Demek ki denk temsillerin izleri aynıdır. Bunun karşıtı bu bölümün sorusudur. $S_3$'ün derecesi $2$ olan iki temsilinin izleri aynı olsun. Birini ötekine dönüştüren bir $P$ matrisi var olmak zorunda mıdır? Cevap evettir ve @cor:chor-determines bunu her sonlu grup için ispatlar.

## Karakterler

::: definition def:chor-character (Karakter)
Bir $\rho: G \to \mathrm{GL}(V)$ temsili verilsin. $\chi_\rho(g) = \operatorname{tr}\rho(g)$ olan $\chi_\rho: G \to \mathbb{C}$ fonksiyonuna **temsilin karakteri** (character of a representation) denir. $\chi_V$ de yazarız. $\chi_\rho$'nun derecesi, $\rho$'nun derecesidir. İndirgenemez bir temsilin karakterine **indirgenemez karakter** (irreducible character) denir ve $\operatorname{Irr}(G)$, $G$'nin indirgenemez karakterlerinin kümesidir.
:::

::: lean def:chor-character
:::

$f: V \to W$, $\rho$'dan $\sigma$'ya bir denklik ise $\sigma(g) = f\rho(g)f^{-1}$ olur ve yukarıdaki hesap $\chi_\sigma = \chi_\rho$ verir. Bir karakter genel olarak bir homomorfizma değildir, çünkü bir çarpımın izi izlerin çarpımı değildir.

İlk örnekler Bölüm 1'den gelir.

- Aşikâr temsilin karakteri $1$'dir. Bir doğrusal karakter (@def:rgal-linear-character) kendi karakteridir, çünkü $1 \times 1$ bir matrisin izi onun elemanıdır. Demek ki $S_n$'nin işaret temsilinin karakteri $\operatorname{sgn}$'dir.
- $G$, sonlu bir $X$ kümesi üzerinde etki etsin. Bir permütasyon matrisinin izi, sabit bıraktığı noktaların sayısıdır (@sec:rgal-examples). Demek ki permütasyon temsilinin karakteri $\pi(g) = |\{x \in X : gx = x\}|$, yani $g$'nin sabit noktalarının sayısıdır.
- Düzenli temsil, $G$'nin kendi üzerindeki permütasyon temsilidir. Yalnızca $g = 1$ bir noktayı sabit bırakır; bu yüzden karakteri $1$'de $|G|$, öteki her elemanda $0$'dır.
- $V_0 \subset \mathbb{C}^n$, $S_n$'nin standart temsili, yani koordinatlarının toplamı $0$ olan vektörler olsun. $(1, \dots, 1)$ vektörünün gerdiği $L$ doğrusu $V_0$ ile yalnızca $0$'da kesişir, dolayısıyla $\mathbb{C}^n = V_0 \oplus L$ olur. Bu toplama uyan bir tabanda her $\sigma$'nın matrisi blok köşegendir. Demek ki $V_0$'ın karakteri $\pi - 1$'dir; burada $\pi$, $S_n$'nin $n$ nokta üzerindeki permütasyon karakteridir.

A3, @thm:alt-conjugacy gereğince iki permütasyon ancak ve ancak devir tipleri aynı ise eşleniktir. $S_4$ grubunun beş sınıfı vardır: $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 2\ 3\ 4)$ elemanlarının sınıfları. Büyüklükleri $1, 6, 3, 8, 6$'dır (A3, @prop:alt-class-size). Bu sırayla $S_4$'ün dört nokta üzerindeki permütasyon karakteri $4, 2, 0, 1, 0$ (@fig:chor-fixed-points), standart karakter ise $3, 1, -1, 0, -1$'dir. $S_3$ için, $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıfları üzerinde standart karakter $2, 0, -1$'dir; bunlar @fig:chor-opening içindeki izlerdir.

::: figure fig:chor-fixed-points {fig=a8-chor-fixed-points width=0.8}
$S_4$'ün $\{1, 2, 3, 4\}$ üzerindeki permütasyon karakteri. Her çubuk bir sınıfın üstünde durur, altında sınıfın büyüklüğü yazar; çubuğun yüksekliği, sınıfın bir elemanının sabit bıraktığı noktaların sayısıdır: $4, 2, 0, 1, 0$. Her çubuğun içindeki noktalar, seçilen elemanın sabit noktalarını işaretler.
:::

## Özdeğerler

Bir karakter, tek bir matrisin izinin düşündürdüğünden çok daha fazlasını saklar, çünkü her $\rho(g)$'nin mertebesi sonludur.

::: proposition prop:chor-basic (Karakterlerin temel özellikleri)
$\chi$, derecesi $n$ olan bir $\rho: G \to \mathrm{GL}(V)$ temsilinin karakteri ve $g, h \in G$ olsun.

1. $\chi(1) = n$ ve $\chi(hgh^{-1}) = \chi(g)$.
2. $g$'nin mertebesi $m$ ise $\rho(g)$ köşegenleştirilebilir ve $\lambda_1, \dots, \lambda_n$ özdeğerleri $\lambda_i^m = 1$ eşitliğini sağlar. Demek ki $\chi(g) = \lambda_1 + \dots + \lambda_n$, $m$. birim köklerinin bir toplamıdır.
3. $\chi(g^{-1}) = \overline{\chi(g)}$.
4. $|\chi(g)| \le \chi(1)$ olur; eşitlik ancak ve ancak $\rho(g)$ bir $cI$ skaleri ise geçerlidir.
:::

::: proof
1. $\rho(1) = I$ dönüşümünün izi $n$'dir. $\rho(hgh^{-1}) = \rho(h)\rho(g)\rho(h)^{-1}$ ile $\rho(g)$ matrisleri benzerdir, bu yüzden izleri aynıdır.
2. $\rho(g)^m = \rho(g^m) = I$ olduğundan $\rho(g)$'nin minimal polinomu $x^m - 1$'i böler. Bu polinomun $m$ farklı kökü, $e^{2\pi ik/m}$, vardır; bu yüzden A2, @thm:minp-diagonalizable gereğince $\rho(g)$ köşegenleştirilebilir ve her özdeğer $x^m - 1$'in bir köküdür. İz, özdeğerlerin toplamıdır.
3. Özvektörlerden oluşan bir tabanda $\rho(g^{-1}) = \rho(g)^{-1}$, elemanları $\lambda_i^{-1}$ olan köşegen matristir. $|\lambda_i| = 1$ olduğundan $\lambda_i^{-1} = \overline{\lambda_i}$ olur ve toplam $\overline{\chi(g)}$'dir.
4. Üçgen eşitsizliği $|\chi(g)| \le \sum |\lambda_i| = n$ verir. Ayrıca $|\chi(g)|^2 = \sum_{i,j} \lambda_i\overline{\lambda_j}$ olur ve $n^2$ terimin her birinin gerçek kısmı en çok $1$'dir; eşitlik yalnızca $\lambda_i = \lambda_j$ iken geçerlidir. Demek ki $|\chi(g)| = n$ ancak ve ancak bütün $\lambda_i$'ler tek bir $\lambda$'ya eşit ise geçerlidir. O zaman köşegenleştirilebilir $\rho(g)$ dönüşümünün tek özdeğeri $\lambda$'dır, dolayısıyla $\rho(g)$, $\lambda I$'dır. Tersine, $c^m = 1$ olmak üzere $\rho(g) = cI$ ise $|\chi(g)| = n|c| = n$ olur.
:::

::: lean prop:chor-basic
:::

Demek ki bir karakter, eşlenik sınıfları üzerinde bir fonksiyondur ve değerleri birim köklerinin toplamlarıdır. @fig:chor-eigenvalues, $S_4$'ün standart temsili için 2. maddeyi gösterir. Uzunluğu $\ell$ olan bir devir, kendi $\ell$ koordinatına $1, \zeta, \dots, \zeta^{\ell - 1}$ özdeğerleriyle etki eder; burada $\zeta = e^{2\pi i/\ell}$. Demek ki bir permütasyonun $\mathbb{C}^4$ üzerindeki özdeğerleri bütün devirlerinin birim kökleridir; $V_0$ üzerindekiler ise bir $1$ özdeğeri çıkarılmış aynı listedir. $(1\ 2\ 3\ 4)$ için geriye $i, -1, -i$ kalır ve toplamları $-1$'dir.

::: figure fig:chor-eigenvalues {fig=a8-chor-eigenvalues width=0.95}
$S_4$'ün standart temsilinin özdeğerleri, her sınıf için bir birim çember. Noktalar, sınıfın bir elemanının üç özdeğeridir; bir özdeğerin her yinelenişi fazladan bir halkayla gösterilir. Her çemberin altında özdeğerlerin toplamı, yani $3, 1, -1, 0, -1$ karakter değeri durur.
:::

4\. madde, skalerlerle etki eden elemanları bulur. $Q_8$'in derecesi $2$ olan temsilinde (@sec:rgal-examples) $\rho(-1) = -I$ olur ve karakter $1$'de $2$, $-1$'de $-2$, öteki altı elemanda $0$'dır. Burada $|\chi(-1)| = \chi(1)$'dir. 3. madde ayrıca, $g$ elemanı $g^{-1}$ ile eşlenik ise $\chi(g)$'nin gerçek olduğunu gösterir; her simetrik grupta durum böyledir.

::: check chk:chor-opening
1. $D_4$'ün, karenin düzlemi üzerindeki temsilinin karakterini bulun.
2. Derecesi $3$ olan bir temsil için $\chi(g) = -3$ olsun. $\rho(g)$ nedir?
3. $S_3$'ün bir karakteri $\tfrac{1}{2}$ değerini alabilir mi?
:::
