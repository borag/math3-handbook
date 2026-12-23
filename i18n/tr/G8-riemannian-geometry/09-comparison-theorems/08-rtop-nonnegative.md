---
title: "Negatif olmayan eğrilik"
source: content/G8-riemannian-geometry/09-comparison-theorems/08-rtop-nonnegative.md
source_hash: "76de717f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K \ge k > 0$ için temel grup sonludur (@thm:svar-bonnet-myers). $K \ge 0$ için, düz bir simitte olduğu gibi, sonsuz olabilir. Ama karmaşık olamaz.

## Kısa üreteçler

::: theorem thm:rtop-gromov-generators (Gromov)
$M$, boyutu $n \ge 2$ olan, $K \ge 0$ olan tam ve bağlantılı bir Riemann manifoldu olsun. O zaman $\pi_1(M)$ en çok $3^n$ elemanla üretilir.
:::

::: proof
*Plan: güverte dönüşümleri grubunun üreteçlerini, her biri olabildiğince kısa olacak biçimde, birbiri ardına seçin. Toponogov teoremi gereğince aralarındaki açılar en az $60°$'dir.*

*Seçim.* $\pi \colon \tilde{M} \to M$, $\pi$'yi bir yerel izometri yapan metrikle evrensel örtü (@thm:covr-universal) olsun. Tamdır (@cor:hori-covering-complete) ve $K \ge 0$'dır. Güverte dönüşümlerinin $\Gamma$ grubu izometrilerden oluşur ve $\pi_1(M)$'ye izomorftur (@thm:covr-deck-group). Bir $\tilde{p} \in \tilde{M}$'yi sabitleyin ve $|g| = d(\tilde{p}, g\tilde{p})$ olsun. $g\tilde{p}$ noktaları farklı $g$'ler için farklıdır ve $\pi$'nin bir lifini oluşturur; bu lif kapalı ve ayrıktır. Kapalı yuvarlar kompakttır, dolayısıyla her yuvar bunların yalnızca sonlu çokluktakini içerir. $|g_1|$ en küçük olacak biçimde bir $g_1 \ne 1$ seçin. $g_1, \dots, g_j$, $\Gamma$'yı üretmiyorsa, $g_1, \dots, g_j$ ile üretilen alt grubun dışındaki bütün elemanlar arasında $|g_{j+1}|$'i en küçük olan bir $g_{j+1}$ seçin. $g_j$'lere **kısa üreteçler** (short generators) denir.

*Açılar.* $i < j$ olsun. O zaman $|g_i| \le |g_j|$'dir. $g_i^{-1} g_j$ elemanı da $g_1, \dots, g_{j-1}$'in alt grubunda değildir. Dolayısıyla $d(g_i\tilde{p}, g_j\tilde{p}) = |g_i^{-1} g_j| \ge |g_j|$'dir. $v_i$, $\tilde{p}$'den $g_i \tilde{p}$'ye birim hızlı bir en kısa jeodeziğin başlangıç vektörü ve $\alpha$, $v_i$ ile $v_j$ arasındaki açı olsun. $k = 0$ ile @thm:rtop-toponogov gereğince
$$ |g_j|^2 \le |g_i|^2 + |g_j|^2 - 2|g_i| |g_j| \cos\alpha . $$ {#eq:rtop-sixty}
Dolayısıyla $\cos\alpha \le \frac{|g_i|}{2|g_j|} \le \frac12$ ve $|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$'dir.

*Sayım.* $m$ eleman seçilmiş olsun. $T_{\tilde{p}}\tilde{M}$'de $v_1, \dots, v_m$ çevresindeki $\frac12$ yarıçaplı açık yuvarlar ikişer ikişer ayrıktır ve hepsi $0$ çevresindeki $\frac32$ yarıçaplı yuvarın içindedir (@fig:rtop-generators). Hacimleri karşılaştırın: $m \, (\frac12)^n \le (\frac32)^n$, dolayısıyla $m \le 3^n$'dir. Demek ki seçim durur ve o zaman $g_j$'ler $\Gamma$'yı üretir.
:::

::: figure fig:rtop-generators {fig=g8-rtop-generators width=1.0}
(a) $(1, 0)$ ve $(0.3, 1.1)$ ile üretilen kafes ve onun $g_1$ ve $g_2$ kısa üreteçleri. Üçgenin üçüncü kenarı $g_2$'den kısa değildir, dolayısıyla $0$'daki açı, yani $74.74°$, en az $60°$'dir. (b) $n = 2$ için sayım: aralarındaki açılar $60°$ olan birim vektörler çevresindeki $\frac12$ yarıçaplı çemberler örtüşmez ve hepsi $\frac32$ yarıçaplı çemberin içindedir.
:::

::: example ex:rtop-lattices (Düz simitler)
Bir $\Lambda$ kafesiyle $M = \mathbb{R}^n/\Lambda$ ve $\tilde{p} = 0$ olsun. O zaman $\Gamma = \Lambda$'dır, $|g|$ bilinen uzunluktur ve $g_1$, $\Lambda \setminus \{0\}$'ın bir en kısa vektörüdür. $\Lambda = \mathbb{Z}^n$ için, işaretler ve sıra farkıyla, standart tabanı elde ederiz. $\mathbb{R}^3$'teki on rastgele kafes için programımız her birinde üç kısa üreteç bulur; en küçük açılar $63.75°$ ile $87.69°$ arasındadır.

Kısa üreteçlerin sayısı $n$'den büyük olabilir. $\mathbb{R}^4$'te $\Lambda$, $\mathbb{Z}^4$ ve $h = \frac12(1, 1, 1, 1)$ ile üretilsin. $\Lambda \setminus \{0\}$'ın bütün vektörlerinin uzunluğu en az $1$'dir. Dolayısıyla $e_1, e_2, e_3, e_4$'ü seçebiliriz. Bunlar yalnızca $\mathbb{Z}^4$'ü üretir ve beşinci olarak $h$'yi alabiliriz. Her $e_i$ ile açısı $60°$'dir.
:::

## İspatsız üç olgu

*Ruh.* Cheeger ve Gromoll aşağıdakini ispatladı [@cheegergromoll1972]. $M$, $K \ge 0$ olan, tam, bağlantılı ve kompakt olmayan bir manifold olsun. O zaman $M$'nin sınırı olmayan, kompakt ve tamamen jeodezik bir $S$ altmanifoldu, *ruhu*, vardır ve $M$, $S$'nin normal demetine difeomorftur. Düz bir silindir üzerinde her $S^1 \times \{s\}$ kapalı jeodeziği bir ruhtur. Perelman, $M$'nin bir noktasındaki bütün düzlemler için $K > 0$ ise $S$'nin bir nokta olduğunu, dolayısıyla $M$'nin $\mathbb{R}^n$'ye difeomorf olduğunu gösterdi [@wilking2006, Kısım 3]. Teoremin ispatının ilk adımı @exr:rtop-horoball alıştırmasıdır.

*Betti sayıları.* $M$, boyutu $n$ ve $K \ge 0$ olan tam ve bağlantılı bir manifold olsun ve $F$ bir cisim olsun. Gromov, bütün $H_i(M; F)$'lerin boyutlarının toplamının en çok bir $C(n)$ sayısı olduğunu ispatladı [@gromov1981]. Demek ki $\mathbb{C}P^2$'nin çok fazla sayıda kopyasının bağlantılı toplamının $K \ge 0$ olan hiçbir metriği yoktur. İspat, uzaklık fonksiyonlarının kritik noktalarını ve Toponogov teoremini kullanır.

*Ricci eğriliği.* $M$ tam olsun ve yalnızca $\operatorname{Ric} \ge 0$ olsun. Milnor, $\pi_1(M)$'nin sonlu üretilmiş olduğunu sanı olarak öne sürdü. Bruè, Naber ve Semola, boyutu $7$ olan, $\operatorname{Ric} \ge 0$ ve $\pi_1(M) = \mathbb{Q}/\mathbb{Z}$ olan tam bir manifold buldu [@bruenabersemola2025]. Bu grup sonlu üretilmiş değildir, dolayısıyla @thm:rtop-gromov-generators, $\operatorname{Ric}$ için geçersizdir.

::: check chk:rtop-nonnegative
1. $M$ tam, bağlantılı, düz ve boyutu $2$ olsun. Düzlem, silindir ve bir simit için $\pi_1(M)$'nin kaç kısa üreteci olabilir?
2. İspat, $g_j$'lerin olabildiğince kısa seçilmesini nerede kullanır?
3. İspat neden $M$'deki ilmekleri değil de evrensel örtüyü kullanır?
:::
