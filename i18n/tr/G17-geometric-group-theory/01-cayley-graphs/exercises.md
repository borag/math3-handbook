---
title: Alıştırmalar
source: content/G17-geometric-group-theory/01-cayley-graphs/exercises.md
source_hash: "07118b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wmet-two-five {level=1}
$\mathbb{Z}$'de $2$ ve $5$ üreteçleri için $0$ merkezli ve $2$ yarıçaplı yuvarın elemanlarını listeleyin. $1$ bu yuvarın içinde midir?
:::

::: exercise exr:wmet-plane-sphere {level=1}
$\mathbb{Z}^2$'nin, $(1, 0)$ ve $(0, 1)$ üreteçleri için, uzunluğu $n \ge 1$ olan $4n$ elemanı olduğunu gösterin. $(1, 1)$ üretecini eklerseniz kaç elemanı olur? Her iki durum için $2$ yarıçaplı yuvarı çizin.
:::

::: exercise exr:wmet-six {level=1}
$\mathbb{Z}/2 \times \mathbb{Z}/3$'ün basit Cayley çizgesini $(1, 0), (0, 1)$ üreteçleri için ve yalnızca $(1, 1)$ üreteci için çizin.
:::

::: exercise exr:wmet-loop-eight {level=1}
$x$ ve $y$ cinsinden, uzunluğu $8$ olan, $\mathbb{Z}^2$'de $1$ olan ve $\langle x, y \mid [x, y] \rangle$ içindeki alanı $4$ olan indirgenmiş bir kelime bulun.
:::

::: exercise exr:wmet-triangle-tree {level=2}
$G = \mathbb{Z}/2 * \mathbb{Z}/3$ olsun; üreteçleri, mertebesi $2$ olan $c$ ve mertebesi $3$ olan $u$ olsun. $S = \{ c, u \}$ için basit Cayley çizgesinin, her $g\langle u \rangle$ yan kümesi için bir tane olmak üzere, tek ayrıtlarla birleştirilmiş ayrık üçgenlerden oluştuğunu gösterin. Her üçgeni bir noktaya büzerseniz çizgenin bir ağaca dönüştüğünü gösterin.
:::

::: exercise exr:wmet-more-isometries {level=2}
$\{ 1 \}$ kümesinin kelime metriğiyle $\mathbb{Z}$'nin, $0$'ı sabit bırakan ve özdeşlik olmayan bir izometrisini bulun. Buradan, bir kelime metriğinin her izometrisinin bir soldan çarpma olması gerekmediği sonucunu çıkarın. $\mathbb{Z}$'nin bütün izometrileri hangileridir?
:::

::: exercise exr:wmet-heisenberg-plane {level=2}
$H(\mathbb{Z})$'de $\langle x \rangle$'in bozulmamış olduğunu, $\langle x, z \rangle \cong \mathbb{Z}^2$'nin ise bozulmuş olduğunu gösterin.
:::

::: exercise exr:wmet-rationals {level=2}
Toplama işlemiyle $\mathbb{Q}$ grubunun rezidüel sonlu olmadığını, ama Hopf özellikli olduğunu gösterin. Bu neden @thm:wmet-malcev ile çelişmez?
:::

::: exercise exr:wmet-finite-dehn {level=3}
$G$ sonlu bir grup olsun. $G$'nin her sonlu sunumunun Dehn fonksiyonunun, bir $C$ sabiti ve bütün $n$'ler için $\delta(n) \le Cn$ eşitsizliğini sağladığını gösterin.
:::

::: exercise exr:wmet-extension {level=3}
$N$, $G$'nin bir normal alt grubu olsun ve $N$ ile $G/N$ sonlu sunumlu olsun. $G$'nin sonlu sunumlu olduğunu gösterin. @thm:wmet-finite-index ve @lem:wmet-finitely-many yardımıyla şu sonucu çıkarın: $G$'de sonlu indeksli bir alt grup sonlu sunumluysa $G$ de sonlu sunumludur.
:::

::: exercise exr:wmet-simple-group {level=3}
Sonlu sunumlu bir basit grubun kelime probleminin çözülebilir olduğunu gösterin.
:::

::: exercise exr:wmet-automorphisms {level=4 source=baumslag1963}
$G$ sonlu üreteçli ve rezidüel sonlu olsun. $G$'nin otomorfizmalarının grubu $\operatorname{Aut}(G)$'nin rezidüel sonlu olduğunu gösterin.
:::

::: exercise exr:wmet-heisenberg-spheres {level=2 compute=true}
$H(\mathbb{Z})$'de uzunluğu $0, 1, \dots, 9$ olan elemanların sayısını $x, y$ üreteçleri için ve $x, y, z$ üreteçleri için hesaplayın. İki liste karşılaştırıldığında ne görülür?
:::

::: exercise exr:wmet-lean-heisenberg {level=2 lean=true}
@sec:wmet-dehn kısmındaki $X$ ve $Y$ matrislerini Lean'de yazın ve bütün $n$ ve $m$ doğal sayıları için $X^nY^m = Z^{nm}Y^mX^n$ olduğunu ispatlayın. Buradan $X^nY^mX^{-n}Y^{-m} = Z^{nm}$ sonucunu çıkarın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Cayley çizgesi, çarpım tablosunun bir resminden ibarettir.” Bu bölümdeki hangi olguları çizgede görebilir, ama tabloda pek göremezsiniz?
2. Uzaklıkların sokaklar boyunca ölçüldüğü bir şehir haritası, kelime metriğini akla getiren bir metrik uzaydır. Üreteçlerin rolünü ne oynar? Bazı sokaklar tek yönlüyse ne kaybedilir?
3. Bir kelimenin $1$ olduğunu göstermek için bir ispat, yani bağıntı sözcüklerinden oluşan bir liste verebilirsiniz. $1$ olmadığını göstermek için sonlu bir bölüm grubu verebilirsiniz. Başka biri için bu ikisinden hangisini kontrol etmek daha kolaydır?
