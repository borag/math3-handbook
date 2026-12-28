---
title: "Alıştırmalar"
source: content/A15-finite-group-theory/08-projective-special-linear/exercises.md
source_hash: "47805cda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pslq-psl33 {level=1}
$\mathrm{PSL}_3(3)$'ün mertebesini hesaplayın. Bu grubun hiçbir alterne gruba ve hiçbir $\mathrm{PSL}_2(q)$ grubuna izomorf olmadığını gösterin.
:::

::: exercise exr:pslq-center-sl45 {level=1}
$\mathrm{SL}_4(5)$'in merkezini bulun. Bu merkez hangi gruba izomorftur? $\mathrm{SL}_4(5)$ ile $\mathrm{PSL}_4(5)$'in mertebelerini karşılaştırın.
:::

::: exercise exr:pslq-transvection-inverse {level=1}
$t_{a,f}$, $\mathbb{F}_q^n$'nin bir transveksiyonu ve $q$, $p$'nin bir kuvveti olsun.

1. $t_{a,f}$'nin tersinin $t_{a,-f}$ olduğunu ve $t_{a,f}$'nin mertebesinin $p$ olduğunu gösterin.
2. Ne zaman $t_{a,f} = t_{b,g}$'dir?
:::

::: exercise exr:pslq-lines {level=1}
$\mathbb{F}_q^3$'ün bir doğrusu, 1 boyutlu bir $L$ alt uzayıyla bir $v + L$ kümesidir. 0'dan kaç doğru geçer? Toplam kaç doğru vardır? Sayıları $q = 2$ ve $q = 3$ için verin.
:::

::: exercise exr:pslq-sl23 {level=2}
$G = \mathrm{SL}_2(3)$ olsun.

1. $G$'de mertebesi 2 olan tek elemanın $-1$ olduğunu gösterin.
2. $\mathrm{PSL}_2(3) \cong A_4$'ün, mertebesi 4 olan normal alt grubunun ters görüntüsünün bir $Q_8$ kuaterniyon grubu olduğunu gösterin.
3. $G' = Q_8$ olduğunu ve $G/G'$'nün mertebesinin 3 olduğunu gösterin.
:::

::: exercise exr:pslq-transvection-classes {level=2}
$\mathrm{SL}_2(q)$'da $q^2 - 1$ transveksiyon bulunduğunu gösterin. $q$ çift sayı ise bunların bir eşlenik sınıfı, $q$ tek sayı ise her birinin $(q^2 - 1)/2$ elemanı olan iki sınıf oluşturduğunu gösterin.
:::

::: exercise exr:pslq-two-transitive {level=2}
$n \ge 2$ ve $X$, $\mathbb{F}_q^n$'nin noktalarının kümesi olsun.

1. $\mathrm{PGL}_n(q)$'nun $X$ üzerinde 2 kat geçişli, $n = 2$ için 3 kat geçişli olduğunu gösterin.
2. $n \ge 3$ olsun. $\mathrm{PGL}_n(q)$'nun, üç farklı noktadan oluşan üçlüler üzerinde tam olarak iki yörüngesi olduğunu gösterin. Bunları ayıran nedir?
:::

::: exercise exr:pslq-two-point {level=2}
$G = \mathrm{PSL}_2(q)$ ve $d = \gcd(2, q - 1)$ olsun.

1. İki noktanın sabitleyeninin, mertebesi $(q - 1)/d$ olan devirli bir grup olduğunu gösterin.
2. $G$'nin, projektif doğrunun üç farklı noktasından oluşan üçlüler üzerinde $d$ yörüngesi olduğunu gösterin. Hangi $q$ için $G$, 3 kat geçişlidir?
:::

::: exercise exr:pslq-sylow-count {level=2}
$q$, $p$'nin bir kuvveti olsun ve $U$ ile $B$, @def:pslq-flag tanımındaki gruplar olsun.

1. $U$'nun sabit bıraktığı tek tam bayrağın standart bayrak olduğunu gösterin.
2. $B$'nin, $U$'nun $\mathrm{GL}_n(q)$'daki normalleyeni olduğunu gösterin ve $\mathrm{GL}_n(q)$'nun Sylow $p$-alt gruplarının sayısını bulun.
:::

::: exercise exr:pslq-unipotent {level=2}
$g - 1$ nilpotent ise bir $g$ matrisine unipotent denir.

1. $\mathrm{GL}_3(2)$'nin 64 unipotent elemanı olduğunu gösterin.
2. Mertebesi 4 olan bir elemanın tam olarak bir, mertebesi 2 olan bir elemanın tam olarak beş Sylow 2-alt grubunda olduğunu gösterin. $P$ bir Sylow 2-alt grubu ve $g \in P$ olmak üzere $(g, P)$ ikililerini sayarak sayıları kontrol edin.
:::

::: exercise exr:pslq-a5-iwasawa {level=2}
$A_5$'in basit olduğunu ispatlamak için @lem:pslq-iwasawa lemmasını, bir noktanın $A_4$ sabitleyeni ve onun $V_4$ normal alt grubu ile kullanın. Aynısını dört nokta üzerindeki $A_4$ ile ve altı nokta üzerindeki $A_6$ ile denerseniz ne aksar?
:::

::: exercise exr:pslq-involutions {level=2}
$\mathrm{PSL}_2(q)$'nun bütün involüsyonlarının eşlenik olduğunu gösterin. Kaç involüsyon vardır? $q$ çift sayı iken ve $q$, 4 modülünde kalanı 1 ve 3 olan bir tek sayı iken birer formül verin.
:::

::: exercise exr:pslq-sylow-dihedral {level=3}
$q$ tek sayı olsun. $\mathrm{PSL}_2(q)$'nun Sylow 2-alt gruplarının, mertebesi en az 4 olan dihedral gruplar olduğunu gösterin; burada $V_4$, mertebesi 4 olan dihedral grup sayılır. *İpucu:* $\varepsilon = \pm 1$ olmak üzere 4'ün katı olanı $q - \varepsilon$ diye yazın ve mertebesi $q - \varepsilon$ olan bir dihedral alt grup bulun.
:::

::: exercise exr:pslq-inverse-transpose {level=3}
$\alpha$, $\mathrm{PSL}_n(q)$ grubunun $g \mapsto (g^T)^{-1}$'den gelen otomorfizması olsun.

1. @eq:pslq-inverse-transpose eşitliğini ispatlayın.
2. $n \ge 3$ olsun. Noktaların, bütün $g$'ler için $\alpha(g) = \tau g\tau^{-1}$ olan hiçbir $\tau$ permütasyonu olmadığını gösterin. Demek ki $\alpha$; iç, köşegen ve cisim otomorfizmalarının bir çarpımı değildir.
:::

::: exercise exr:pslq-m10 {level=3}
@ex:pslq-ten-points örneğindeki, mertebesi 720 olan üç grubu ele alın.

1. $\mathrm{PGL}_2(9)$'da mertebesi 10 olan elemanlar olduğunu gösterin.
2. $M_{10}$'un, $\mathrm{PSL}_2(9)$'un dışında mertebesi 2 olan elemanı olmadığını gösterin.
3. Üç gruptan hiçbir ikisinin izomorf olmadığını gösterin.
:::

::: exercise exr:pslq-subgroups-seven {level=3}
Mertebesi 168 olan $G$ basit grubunun bütün alt gruplarını eşleme farkıyla ve her sınıftaki alt grupların sayısını bulun. *İpucu:* $G = \mathrm{GL}_3(2)$'yi kullanın. Mertebesi 7'ye bölünmeyen bir alt grubun sıfırdan farklı bir vektörü ya da bir düzlemi sabit bıraktığını gösterin.
:::

::: exercise exr:pslq-generating {level=4 compute=true}
$\mathrm{PSL}_2(p)$'yi üreten $(g, h)$ ikililerinin $m(p)$ sayısını bulan bir program yazın.

1. Bütün $p \le 31$ asalları için $m(p)$'yi ve $\pi(p) = m(p)/|G|^2$ oranını hesaplayın. Programı hızlandırmak için eşlenikliği nasıl kullanabilirsiniz?
2. Her $p$ asalı için $m(p)$'nin $p(p^2 - 1)$'e bölündüğünü gösterin. Bunu programın bir testi olarak kullanın.
3. Grubun bir otomorfizması iki ikiliden birini ötekine gönderiyorsa bu ikililer denktir. $A_5$'in üreten ikililerinin kaç sınıfı vardır?
:::

::: exercise exr:pslq-lean-card {level=2 lean=true}
$\mathrm{SL}_2(3)$'ün 24 elemanı olduğunu Lean'de ispatlayın. Mathlib'de bu grup `Matrix.SpecialLinearGroup (Fin 2) (ZMod 3)`'tür. Bu, eşitliği karar verilebilir olan sonlu bir tiptir, dolayısıyla bir karar yordamı elemanları sayabilir.
:::

## Konuşalım

- *Öğretin.* $\mathbb{F}_5$ üzerindeki düzlemin noktalarını $5 \times 5$ boyutunda bir kare olarak çizin. Birinden $y$ yüksekliğindeki sırayı $y$ adım sağa, sonra da her sütunu aynı biçimde yukarıya kaydırmasını isteyin. Çarpım hangi matristir? Bunu tekrarlarsanız noktalar nereye gider?
- Iwasawa lemması üç koşul gerektirir. Bunların her biri için, öteki ikisini sağlayan ve çekirdek modülünde basit olmayan bir grup söyleyin. Örnekleriniz küçük mü?
- Tam bayrakların sayısının formülü $q = 1$ için anlamlıdır ve $n!$ verir. “Bir elemanlı bir cisim üzerindeki bir uzay”da bayrak ne olabilir? Bu bölümün başka hangi formüllerinin $q = 1$ için bir anlamı vardır?
- Proje: $\mathbb{F}_{11}$ üzerindeki projektif doğrunun 12 noktasını, @ex:pslq-eleven içindeki gibi, bir yirmiyüzlünün köşeleri olarak çizin. $r$ ve $t$ hangi dönmelerdir? $\mathrm{PSL}_2(11)$'de birincisine eşlenik olmayan ikinci bir $A_5$ alt grubu bulun.
