---
title: Birinci izomorfizma teoremi
source: content/A3-groups/03-homomorphisms-quotients/05-hom-first-isomorphism.md
source_hash: "d58d5a9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:hom-fibres içindeki resimde $\mathbb{Z}/12 \to \mathbb{Z}/4$ indirgemesi, çekirdeğinin yan kümelerini birleştirir ve her yan küme $\mathbb{Z}/4$'ün bir elemanına gider. Böylece çekirdeğin yan kümeleri ile görüntü arasında bir birebir örten dönüşüm vardır ve bu dönüşüm toplamlara uyar. Bu, her homomorfizma için doğrudur ve bölümün ana aracıdır.

## Bir bölümden çıkan dönüşümler

::: proposition prop:hom-universal (Bir bölümden çıkan dönüşümler)
$N$, $G$'nin bir normal alt grubu olsun ve $\varphi : G \to H$, $N \subseteq \ker \varphi$ koşulunu sağlayan bir homomorfizma olsun. O zaman $\bar\varphi(aN) = \varphi(a)$ eşitliği her $a$ için sağlanacak biçimde, yani $\bar\varphi \circ \pi = \varphi$ olacak biçimde tek bir $\bar\varphi : G/N \to H$ homomorfizması vardır. Bu homomorfizmanın görüntüsü $\operatorname{im} \varphi$'dir ve çekirdeği $\{aN : a \in \ker \varphi\}$ kümesidir.
:::

::: proof
$aN = bN$ ise $a^{-1}b \in N \subseteq \ker \varphi$ olur, bu yüzden @prop:hom-injective-kernel gereğince $\varphi(a) = \varphi(b)$ bulunur. @prop:well-defined-quotient-map gereğince $\bar\varphi(aN) = \varphi(a)$ koşulunu sağlayan tek bir $\bar\varphi$ fonksiyonu vardır. Bu fonksiyon bir homomorfizmadır: $\bar\varphi((aN)(bN)) = \bar\varphi(abN) = \varphi(ab) = \varphi(a)\varphi(b)$. Değerleri $\varphi$'nin değerleridir ve ancak ve ancak $a \in \ker \varphi$ ise $\bar\varphi(aN) = e$ olur.
:::

::: lean prop:hom-universal
:::

## Teorem

::: theorem thm:hom-first-isomorphism (Birinci izomorfizma teoremi)
$\varphi : G \to H$ bir homomorfizma olsun. O zaman
$$ G/\ker \varphi \cong \operatorname{im} \varphi , $$
ve bu izomorfizma $\bar\varphi(a \ker \varphi) = \varphi(a)$ ile verilir.
:::

::: proof
@prop:hom-universal önermesinde, @prop:hom-kernel-normal gereğince normal olan $N = \ker \varphi$ alt grubunu alın. $\bar\varphi$ dönüşümü $\operatorname{im} \varphi$ üzerine bir homomorfizmadır. Çekirdeği $\{aN : a \in N\} = \{N\}$ kümesidir. Bu küme yalnızca $G/N$'nin birim elemanını içerir, bu yüzden @prop:hom-injective-kernel gereğince $\bar\varphi$ birebirdir.
:::

::: lean thm:hom-first-isomorphism
:::

@fig:hom-first-isomorphism içindeki resim teoremi bir üçgen olarak çizer. $\varphi$ dönüşümü, çekirdeğin her yan kümesini bir noktaya birleştiren $\pi$ bölüm dönüşümünün ardından $\bar\varphi$ izomorfizmasının uygulanmasıdır. Sonlu $G$ için teorem @eq:hom-count eşitliğini içerir, çünkü $|G|/|\ker \varphi| = |\operatorname{im} \varphi|$ olur.

::: figure fig:hom-first-isomorphism {fig=a3-hom-first-isomorphism width=0.9}
Birinci izomorfizma teoremi. Solda: $\varphi$ homomorfizması, $\pi : G \to G/\ker \varphi$ bölüm dönüşümü ve ardından $\bar\varphi$ izomorfizması olarak ayrışır. Sağda: $\mathrm{GL}_n(\mathbb{R})$ üzerinde $\det$ örneği; çekirdek $\mathrm{SL}_n(\mathbb{R})$, görüntü $\mathbb{R}^{\times}$'tir.
:::

Bir $G/N$ bölümünün bilinen bir $H$ grubuna izomorf olduğunu ispatlamak için, $G$'den $H$ üzerine çekirdeği $N$ olan bir homomorfizma bulun. Gerisini teorem yapar ve yan kümelerle hiç hesap yapmayız.

::: example ex:hom-first-isomorphism (Tanınan bölümler)
1. Karmaşık sayılarda $x \mapsto e^{2\pi i x}$ olarak yazılan $x \mapsto (\cos 2\pi x, \sin 2\pi x)$ dönüşümü, $(\mathbb{R}, +)$ grubundan çember grubu üzerine bir homomorfizmadır. Çember grubu, mutlak değeri 1 olan karmaşık sayıların çarpma altındaki grubudur. Dönüşümün çekirdeği $\mathbb{Z}$'dir. Yani @fig:hom-circle-quotient içindeki resmin düşündürdüğü gibi $\mathbb{R}/\mathbb{Z}$, çember grubuna izomorftur.
2. $\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$ örtendir ve çekirdeği $\mathrm{SL}_n(\mathbb{R})$'dir, bu yüzden $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$ olur. İki matris, ancak ve ancak determinantları aynıysa $\mathrm{SL}_n(\mathbb{R})$'nin aynı yan kümesinde bulunur. @fig:hom-det-level-sets içindeki resim bu yan kümeleri köşegen matrisler üzerinde çizer.
3. $n \geq 2$ için $\operatorname{sgn} : S_n \to \{1, -1\}$ örtendir ve çekirdeği $A_n$'dir, bu yüzden $S_n/A_n$'nin mertebesi 2'dir.
4. Mertebesi $m$ olan bir $g$ elemanı için, $\mathbb{Z}$'den $\langle g \rangle$ üzerine giden $k \mapsto g^k$ dönüşümünün çekirdeği $m\mathbb{Z}$'dir. Yani $\langle g \rangle \cong \mathbb{Z}/m$ olur. $g$'nin mertebesi sonsuzsa çekirdek $\{0\}$'dır ve $\langle g \rangle \cong \mathbb{Z}$ olur. Her devirli grup, $\mathbb{Z}$'ye ya da bir $\mathbb{Z}/m$'ye izomorftur.
5. $\mathbb{Z}/12 \to \mathbb{Z}/4$ indirgemesi örtendir ve çekirdeği $\{0, 4, 8\}$'dir, bu yüzden @ex:hom-quotients örneğindeki bölüm $\mathbb{Z}/4$'e izomorftur.
:::

::: figure fig:hom-det-level-sets {fig=a3-hom-det-level-sets width=0.55}
$\mathrm{SL}_2(\mathbb{R})$'nin yan kümelerinin, tersinir köşegen matrisler $\operatorname{diag}(a, b)$ ile kesişimi. Determinantı $c$ olan yan küme bunlarla $ab = c$ hiperbolünde kesişir. Kalın mavi çift $c = 1$ durumudur, yani $\mathrm{SL}_2(\mathbb{R})$ içindeki köşegen matrislerdir. $\operatorname{diag}(2, 1)$ ve $\operatorname{diag}(1, 2)$ noktaları aynı yan kümede bulunur.
:::

## Homomorfizmaları saymak

Teorem, sonlu gruplar arasındaki homomorfizmaları sınırlar. $\varphi : G \to H$ bir homomorfizma ise $|\operatorname{im} \varphi|$, $[G : \ker \varphi]$'ye eşit olduğu için $|G|$'yi böler ve Lagrange teoremi gereğince $|H|$'yi de böler. Örneğin $S_3$'ten $\mathbb{Z}/4$'e giden bir homomorfizmanın görüntüsünün mertebesi 1 ya da 2'dir. Mertebesi 2 olan bir görüntü için çekirdeğin mertebesi 3 olmalıdır, bu da $A_3$'tür ve o zaman dönüşüm belirlenmiş olur: $A_3$'ü $0$'a, transpozisyonları $2$'ye gönderir. Yani $S_3$'ten $\mathbb{Z}/4$'e tam olarak iki homomorfizma vardır.

::: check chk:hom-first-isomorphism
1. $\mathbb{C}^{\times}/\{z : |z| = 1\}$ grubunun, çarpma altında pozitif gerçek sayılara izomorf olduğunu göstermek için birinci izomorfizma teoremini kullanın.
2. $\mathbb{Z}/6$'dan $S_3$ üzerine bir homomorfizma var mıdır?
3. $\mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$, $(a, b) \mapsto a + b$ dönüşümünün çekirdeği nedir ve teorem ne verir?
:::
