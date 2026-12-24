---
title: Sayma
source: content/G9-differential-topology/06-morse-theory/06-mrse-inequalities.md
source_hash: "734a033e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her kritik nokta bir hücredir ve doğrusal cebir, bir kompleksin hücrelerini homolojisiyle karşılaştırır. Sonuç, kritik noktaların $c_\lambda$ sayıları ile Betti sayıları arasında bir eşitsizlikler zinciridir.

## Eşitsizlikler

Bir $F$ cismini sabit tutalım. Bu kısımda $b_k = \dim_F H_k(M; F)$, @sec:coh-coefficients kısmındaki homolojiyle, $M$'nin $F$ üzerindeki $k$'ninci Betti sayısıdır. $F = \mathbb{Q}$ için bu, alışılmış [[betti-number|Betti sayısı]]dır.

::: theorem thm:mrse-inequalities (Morse eşitsizlikleri) {lean="none: Mathlib has no Morse functions"}
$M$ ve $f$, @thm:mrse-cw içindeki gibi olsun, örneğin kapalı bir $M$ manifoldu üzerinde bir Morse fonksiyonu. $c_k$ da onun $k$ indeksli kritik noktalarının sayısı olsun. O zaman her $F$ cismi ve her $k \geq 0$ için şunlar geçerlidir:
$$ c_k \geq b_k , $$ {#eq:mrse-weak}
$$ c_k - c_{k-1} + c_{k-2} - \dots \pm c_0 \ \geq \ b_k - b_{k-1} + b_{k-2} - \dots \pm b_0 , $$ {#eq:mrse-strong}
$$ \chi(M) = \sum_\lambda (-1)^\lambda c_\lambda . $$ {#eq:mrse-euler}
Ayrıca öyle $r_k \geq 0$ tam sayıları vardır ki
$$ \sum_k c_k t^k - \sum_k b_k t^k = (1 + t) \sum_k r_k t^k . $$ {#eq:mrse-polynomial}
:::

Bunlara **Morse eşitsizlikleri** (Morse inequalities) denir: @eq:mrse-weak *zayıf* olanlar, @eq:mrse-strong ise *güçlü* olanlardır.

::: proof
$K$, @thm:mrse-cw ile verilen sonlu CW kompleksi olsun ve $C_k$ onun $F$ katsayılı hücresel zincir grubu olsun. Buna göre $\dim C_k = c_k$ olur ve @thm:cell-cellular-singular ile @thm:coh-uct-homology gereğince $C$ kompleksinin homolojisi $H_k(K; F) \cong H_k(M; F)$'dir. $r_k$, $\partial_{k+1} \colon C_{k+1} \to C_k$ dönüşümünün rankı olsun ve $r_{-1} = 0$ alalım. $\partial_k$'nin çekirdeğinin boyutu $c_k - r_{k-1}$'dir, dolayısıyla şu elde edilir:
$$ b_k = c_k - r_{k-1} - r_k . $$
Bu, @eq:mrse-weak eşitsizliğini verir. @eq:mrse-polynomial eşitliğini elde etmek için $t^k$ ile çarpın ve bütün bu eşitlikleri toplayın. $c_i - b_i = r_i + r_{i-1}$ ifadelerinin $i \leq k$ üzerinden alterne toplamında $r_k$ dışındaki bütün terimler sadeleşir, dolayısıyla @eq:mrse-strong eşitsizliğinin iki tarafının farkı $r_k \geq 0$'dır. $t = -1$ için @eq:mrse-polynomial, $\sum (-1)^k c_k = \sum (-1)^k b_k$ olduğunu söyler. Sol taraf, $K$'nin hücrelerinden hesaplanan Euler karakteristiğidir ve @thm:cell-euler-invariance gereğince $\chi(M)$'ye eşittir.
:::

Kapalı bir manifold için @eq:mrse-euler, Bölüm 4'ten de çıkar. $\xi$ gradyan benzeri bir alan olsun. Bu alanın her kritik noktada bir sıfırı vardır ve alan orada, determinantı $(-1)^\lambda$ olan $(-\mathbf{x}, \mathbf{y})$'dir. @lem:oint-index-diffeo gereğince bu, sıfırın indisidir ve @thm:oint-poincare-hopf bu indislerin toplamının $\chi(M)$ olduğunu verir.

Güçlü eşitsizlikler, zayıf eşitsizliklerin ve $\chi$ formülünün birlikte söylediğinden fazlasını söyler. $S^3$ üzerinde bir Morse fonksiyonunun sayıları $2, 0, 0, 2$ olabilir mi? Zayıf eşitsizlikler sağlanır ve alterne toplam $\chi(S^3) = 0$'dır. Ama $k = 1$ için güçlü eşitsizlik $0 - 2 \geq 0 - 1$ olmasını gerektirir ve bu yanlıştır. Bunun nedeni görülebilir: bağlantılı bir manifold üzerindeki iki minimum, vadilerini birbirine bağlayan $1$ indeksli bir nokta gerektirir.

::: example ex:mrse-dent (Çukuru olan bir küre)
$S^2$ üzerinde bir minimumu, iki maksimumu ve bir eyer noktası olan bir Morse fonksiyonunun sayıları $1, 1, 2$'dir. Betti sayılarıyla farkı $(1 + t + 2t^2) - (1 + t^2) = (1 + t)\, t$'dir. Buna göre $r_1 = 1$ olur: maksimumlardan birinin sınırı eyer noktasının hücresine çarpar ve bu ikisine birlikte gerek yoktur. Bölüm 7, böyle bir çiftin nasıl kaldırılabileceğini gösterir.
:::

Eşitsizlikleri iki yönde de kullanabiliriz. Az sayıda kritik noktası olan bir fonksiyon homolojiyi üstten sınırlar. Bilinen homoloji ise bütün Morse fonksiyonlarının kritik nokta sayısını alttan sınırlar: her cisim için en az $\sum_k b_k$ kritik nokta vardır. Simit üzerinde en az dört tane vardır.

## Mükemmel fonksiyonlar

::: definition def:mrse-perfect (Mükemmel Morse fonksiyonu) {lean="none: Mathlib has no Morse functions"}
@thm:mrse-cw içindeki gibi bir Morse fonksiyonuna, bütün $k$'ler için $c_k = \dim_F H_k(M; F)$ ise, $F$ cismi üzerinde **mükemmel Morse fonksiyonu** (perfect Morse function) denir.
:::

Yukarıdaki ispata göre bu, $F$ üzerindeki bütün sınır dönüşümlerinin $0$ olması demektir. Bunun hiçbir hesap gerektirmediği bir durum vardır.

::: corollary cor:mrse-lacunary (Boşluk ilkesi) {lean="none: Mathlib has no Morse functions"}
$M$ ve $f$, @thm:mrse-cw içindeki gibi olsun ve indeksleri arasındaki fark tam olarak $1$ olan iki kritik nokta bulunmasın. O zaman her $k$ için $H_k(M; \mathbb{Z})$ serbesttir ve rankı $c_k$'dir; $f$ de her cisim üzerinde mükemmeldir.
:::

::: proof
$K$'nin hücresel zincir kompleksinde, $\mathbb{Z}$ üzerinde ya da $F$ üzerinde, her $\partial_k$ dönüşümünün kaynağı $0$ ya da hedefi $0$'dır. Dolayısıyla bütün dönüşümler $0$'dır ve homoloji, kompleksin kendisidir.
:::

Örneğin sonraki kısımdaki projektif uzaylarda olduğu gibi bütün indeksler çift olabilir. Simidin her cisim üzerinde, sayıları $1, 2, 1$ olan mükemmel fonksiyonları vardır, ama orada sonuç hiçbir şey söylemez.

Mükemmel bir fonksiyonu olmayan kapalı manifoldlar vardır. Rasyonel homolojisi $S^3$'ünkiyle aynı olan bir $3$-manifold üzerinde, $\mathbb{Q}$ üzerinde mükemmel olan bir fonksiyonun iki kritik noktası olurdu ve @thm:mrse-reeb gereğince manifold $S^3$'e homeomorf olurdu. $\mathbb{R}P^3$ manifoldunun rasyonel homolojisi budur, çünkü $0 \leq k \leq 3$ için $H_k(\mathbb{R}P^3)$ sırasıyla $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$'dir. Ama temel grubu aşikâr değildir.

## Akış çizgilerini sayma

$r_k$ sayıları sınır dönüşümlerine bağlıdır ve @thm:mrse-cw bunların ne olduğunu söylemez. Bunlar akıştan bulunabilir. Sonucu ispatsız olarak ifade ediyoruz.

$M$ kapalı olsun; inen ve çıkan diskleri akış boyunca olabildiğince uzağa sürdürelim. Gradyan benzeri bir alana, sürdürülmüş her inen disk sürdürülmüş her çıkan diske transversal ise *Morse-Smale alanı* deriz. Gradyan benzeri herhangi bir alanda yapılan küçük bir değişiklik böyle bir alan verir. $p$'nin indeksi $q$'nun indeksinden bir fazlaysa, $q$'dan $p$'ye yalnızca sonlu sayıda akış çizgisi vardır. $n(p, q) \in \mathbb{Z}/2$, bunların mod $2$ sayısı olsun. $C_k$, tabanı $k$ indeksli kritik noktaların kümesi olan $\mathbb{Z}/2$ üzerindeki vektör uzayı olsun. O zaman
$$ \partial p = \sum_{q} n(p, q) \, q , \qquad p \text{'nin indeksi } k, \ q \text{'nun indeksi } k - 1 , $$ {#eq:mrse-flow-complex}
bir zincir kompleksi tanımlar ve bu kompleksin homolojisi $H_k(M; \mathbb{Z}/2)$'dir [@nicolaescu2011]. İnen disklerin yönlendirmeleriyle her akış çizgisi bir işaret alır ve işaretli sayımlar $H_k(M; \mathbb{Z})$'yi verir.

Kısım 7.5 bu sonucun bir biçimini ispatlar. Orada diskler kalınlaştırılır ve akış çizgilerinin sayısı, bir seviyedeki iki kürenin kesişim sayısına dönüşür.

::: check chk:mrse-inequalities
1. Kapalı bir $4$-manifold üzerindeki bir Morse fonksiyonunun sayıları $1, 0, 3, 0, 1$'dir. Bütün $k$'ler için $H_k(M; \mathbb{Z})$'yi ve $\chi(M)$'yi bulun.
2. Simit üzerindeki bir Morse fonksiyonunun tam olarak üç kritik noktası olabilir mi? Tam olarak beş kritik noktası olabilir mi?
3. $n \geq 2$ olmak üzere kapalı ve bağlantılı bir $n$-manifoldun iki minimumu olan bir Morse fonksiyonu var. $1$ indeksli kritik noktaların sayısı en az kaçtır?
4. Kapalı bir manifold üzerindeki bir Morse fonksiyonunun $k$ indeksli kritik noktası yoktur. Bu, $H_k(M; F)$ hakkında ne söyler?
:::
