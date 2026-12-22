---
title: Gauss dönüşümü
source: content/G3-curves-and-surfaces/05-gauss-map/01-gmap-gauss-map.md
source_hash: "fdebfe75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir düzlemin her noktasında birim normal aynıdır. Eğri bir yüzeyde ise nokta hareket ettikçe normal döner ve dönme hızı yüzeyin ne kadar büküldüğünü ölçer. Gauss, teorinin başlangıç noktası olarak bu hızı seçti: her normali orijine taşıdı, böylece normalin ucu birim küre üzerinde kalır.

## Tanım

$S$, birim normal alanı $\mathbf{N}$ olan yönlendirilmiş bir regüler yüzey olsun (@def:rsf-unit-normal-field, @def:rsf-orientable). Her $\mathbf{N}(\mathbf{p})$ bir birim vektördür, bu yüzden $S^2 = \{ \mathbf{y} \in \mathbb{R}^3 : \lVert \mathbf{y} \rVert = 1 \}$ birim küresinin bir noktasıdır.

::: definition def:gmap-gauss-map (Gauss dönüşümü)
Yönlendirilmiş $S$ yüzeyinin **Gauss dönüşümü** (Gauss map), her $\mathbf{p}$ noktasını birim normali $\mathbf{N}(\mathbf{p})$'ye götüren $\mathbf{N} \colon S \to S^2$ dönüşümüdür.
:::

::: lean def:gmap-gauss-map
:::

Gauss dönüşümü pürüzsüzdür. Yönlendirmeyle uyumlu bir $\mathbf{x}$ haritasında, @eq:rsf-chart-normal gereğince $\mathbf{N} \circ \mathbf{x} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ olur. Pay pürüzsüzdür, payda ise pürüzsüz ve pozitiftir. Yönlendirilemeyen bir yüzeyin de her haritada, işaret farkıyla tanımlı bir Gauss dönüşümü vardır ve bu bölümün bütün sonuçları yereldir. Bu yüzden tek bir haritanın görüntüsü üzerinde, $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ normaliyle çalışırız ve ona harita normali deriz. Bir haritada $\mathbf{N}(\mathbf{x}(u, v))$ yerine $\mathbf{N}(u, v)$, kısmi türevleri için de $\mathbf{N}_u$, $\mathbf{N}_v$ yazarız.

## Beş örnek

1. $\mathbf{p}_0$ noktasından geçen ve birim normali $\mathbf{a}$ olan bir düzlemde her noktada $\mathbf{N} = \mathbf{a}$ olur. Gauss dönüşümünün görüntüsü tek bir noktadır.
2. $\mathbf{0}$ merkezli $r$ yarıçaplı kürenin birim normalleri $\pm\mathbf{p}/r$'dir. Dışa doğru $\mathbf{N}(\mathbf{p}) = \mathbf{p}/r$ normaliyle Gauss dönüşümü, $S^2$ üzerine $1/r$ ile bir ölçeklemedir. İçe doğru normalle bu ölçeklemeyi antipodal dönüşüm izler.
3. $x^2 + y^2 = 1$ silindirinin dışa doğru normali $\mathbf{N}(x, y, z) = (x, y, 0)$'dır. Bütün silindir $S^2$'nin ekvatoru üzerine gider ve silindirin her ana doğrusu tek bir noktaya gider.
4. $z = (x^2 + y^2)/2$ paraboloidinde, $(x, y) \mapsto (x, y, (x^2 + y^2)/2)$ haritasıyla $\mathbf{x}_x \times \mathbf{x}_y = (-x, -y, 1)$ olur. Böylece $\mathbf{N} = (-x, -y, 1)/\sqrt{1 + x^2 + y^2}$ ve görüntü, $S^2$'nin açık üst yarım küresi $z > 0$'dır.
5. $z = xy$ eyerinde $\mathbf{x}_x \times \mathbf{x}_y = (-y, -x, 1)$ olduğundan $\mathbf{N} = (-y, -x, 1)/\sqrt{1 + x^2 + y^2}$ olur. Görüntü yine açık üst yarım küredir.

Paraboloidin ve eyerin görüntüsü aynıdır ama aynı biçimde eşlenmezler. Orijin çevresinde küçük bir $t \mapsto (\varepsilon\cos t, \varepsilon\sin t)$ ilmeği alın. Paraboloitte $\mathbf{N}$'nin ilk iki koordinatı $(-\cos t, -\sin t)$'nin pozitif bir katıdır. Bu, $\pi$ açısı kadar döndürülmüş ilmektir ve kuzey kutbu çevresinde, ilmeğin kendisi gibi, saat yönünün tersine dolanır. Eyerde ise $(-\sin t, -\cos t)$'nin pozitif bir katıdır ve saat yönünde dolanır. Demek ki paraboloidin Gauss dönüşümü küçük ilmeklerin dönme yönünü korur, eyerinki ise ters çevirir. @fig:gmap-images içindeki resim üç görüntüyü gösterir.

::: figure fig:gmap-images {fig=g3-gmap-images width=1.0}
Üstte: bir paralel ve bir ana doğrusu işaretli bir silindir, bir paraboloit ve bir eyer. Her birinde orijin çevresinde küçük bir ilmek var. Altta: Gauss görüntüleri. Silindir ekvatorun üzerine, ana doğru ise tek bir noktaya gider. Paraboloidin ve eyerin $x^2 + y^2 \le 1$ diski bir kalotun üzerine gider. Görüntü ilmeği paraboloit için aynı yönde, eyer için ters yönde döner.
:::

## Gauss dönüşümünün diferansiyeli

@def:rsf-differential içindeki $d\mathbf{N}_{\mathbf{p}}$ diferansiyeli, $T_{\mathbf{p}}S$'yi $S^2$'nin $\mathbf{N}(\mathbf{p})$ noktasındaki teğet düzlemine götürür. Bu teğet düzlem, $\mathbf{0}$'dan geçen ve $\mathbf{N}(\mathbf{p})$'ye dik olan düzlemdir, yani yine $T_{\mathbf{p}}S$'dir. Bunu küreye başvurmadan da görebiliriz. $\boldsymbol{\alpha}$, $S$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ ve $\boldsymbol{\alpha}'(0) = \mathbf{w}$ olan bir eğri olsun. O zaman her $t$ için $\langle \mathbf{N}(\boldsymbol{\alpha}(t)), \mathbf{N}(\boldsymbol{\alpha}(t)) \rangle = 1$ olur ve $t = 0$'daki türev şunu verir:
$$ 2 \, \langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{N}(\mathbf{p}) \rangle = 0 . $$
Demek ki $d\mathbf{N}_{\mathbf{p}}(\mathbf{w})$, $\mathbf{N}(\mathbf{p})$'ye diktir ve $d\mathbf{N}_{\mathbf{p}}$, $T_{\mathbf{p}}S$ düzlemini kendi içine götüren doğrusal bir dönüşümdür. Bir haritada, koordinat eğrileri boyunca zincir kuralı gereğince $d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_u) = \mathbf{N}_u$ ve $d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_v) = \mathbf{N}_v$ olur.

Örneklerde düzlemde $d\mathbf{N} = 0$'dır, dışa doğru normalli kürede $d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$'dir. Silindirde $d\mathbf{N}$, $\mathbf{N}$ ana doğrular boyunca sabit olduğundan, düşey $(0, 0, 1)$ yönünü $\mathbf{0}$'a götürür. Yatay birim teğet $(-y, x, 0)$'ı kendisine götürür, çünkü $t \mapsto (\cos t, \sin t, z_0)$ paraleli boyunca normal $(\cos t, \sin t, 0)$'dır ve hızı noktanın hızıyla aynıdır. Düzlem bükülmez, küre her doğrultuda aynı biçimde bükülür, silindir ise yalnızca bir doğrultuda bükülür. $d\mathbf{N}_{\mathbf{p}}$ doğrusal dönüşümü bunların hepsini kaydeder.

::: check chk:gmap-gauss-map
1. $z = 2x - y + 3$ düzleminin, $z$ koordinatı pozitif olan normale göre Gauss dönüşümünü bulun.
2. Örnek 4'teki paraboloitte $x^2 + y^2 = 3$ çemberinin Gauss dönüşümü altındaki görüntüsünü bulun.
:::
