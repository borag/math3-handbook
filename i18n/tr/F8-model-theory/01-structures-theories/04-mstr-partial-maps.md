---
title: Kısmi elemanter dönüşümler
source: content/F8-model-theory/01-structures-theories/04-mstr-partial-maps.md
source_hash: "0bf26d91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir elemanter gömme bütün bir yapı üzerinde tanımlıdır. Çoğu kez ise yalnızca elemanların bazılarının nereye gitmesi gerektiğini biliriz. Bu kısım, hiçbir formül engellemiyorsa ve hedef yapı büyüyebiliyorsa böyle bir dönüşümün genişletilebildiğini gösterir.

## Tanım

::: definition def:mstr-partial-elementary (Kısmi elemanter dönüşüm)
$\mathfrak{M}$ ve $\mathfrak{N}$ birer $\mathcal{L}$-yapısı ve $A \subseteq M$ olsun. Bir $f \colon A \to N$ dönüşümü, her $\varphi(x)$ $\mathcal{L}$-formülü ve $A$ içindeki her sonlu $a$ sıralısı için
$$ \mathfrak{M} \models \varphi(a) \iff \mathfrak{N} \models \varphi(f(a)) $$
koşulunu sağlıyorsa, bu dönüşüme $\mathfrak{M}$'den $\mathfrak{N}$'ye bir **kısmi elemanter dönüşüm** (partial elementary map) denir. Serbest değişkeni olmayan formüller de, boş sıralıyla, buna dâhildir.
:::

$x = y$ formülü $f$'nin birebir olduğunu gösterir. $A = M$ için dönüşüm bir elemanter gömmedir. $A = \emptyset$ için geriye yalnızca cümleler kalır, bu yüzden boş dönüşüm ancak ve ancak $\mathfrak{M} \equiv \mathfrak{N}$ ise kısmi elemanterdir. İki yapı arasında herhangi bir kısmi elemanter dönüşüm varsa bu yapılar denktir.

::: example ex:mstr-partial-maps (Üç dönüşüm)
1. $(\mathbb{Z}, <)$ içinde $0 \mapsto 0$ ve $1 \mapsto 2$ olan dönüşüm iki noktasının sırasını korur. Ama kısmi elemanter değildir, çünkü $\nu(0, 1)$ doğru, $\nu(0, 2)$ ise yanlıştır.
2. $\sigma$, $\mathfrak{M}$'nin bir otomorfizması ise $\sigma$'nın herhangi bir $A$ kümesine kısıtlaması $\mathfrak{M}$'den $\mathfrak{M}$'ye bir kısmi elemanter dönüşümdür.
3. Bir otomorfizmadan gelmeyen kısmi elemanter dönüşümler de vardır. $(\mathbb{Q}, <)$ içinde $A$, $n \geq 1$ için $-1/n$ sayılarının kümesi olsun ve limiti $\sqrt{2}$ olan $b_1 < b_2 < \cdots$ rasyonel sayılarını seçin. $-1/n \mapsto b_n$ dönüşümü sıralamayı korur. Niceleyici eleme gereğince (@thm:dfn-dlo-qe) kısmi elemanterdir. $(\mathbb{Q}, <)$'nun onu genişleten bir otomorfizması, $A$'nın $\mathbb{Q}$ içindeki en küçük üst sınırı olan $0$'ı, $b_n$'lerin $\mathbb{Q}$ içindeki bir en küçük üst sınırına gönderirdi. Böyle bir sayı yoktur.
:::

## Genişletme teoremi

::: theorem thm:mstr-extend-map (Bir kısmi elemanter dönüşümün genişletilmesi)
$\mathfrak{M}$ ve $\mathfrak{N}$ birer $\mathcal{L}$-yapısı, $A \subseteq M$ ve $f \colon A \to N$, $\mathfrak{M}$'den $\mathfrak{N}$'ye bir kısmi elemanter dönüşüm olsun. O zaman $\mathfrak{N}$'nin bir $\mathfrak{N}^*$ elemanter genişlemesi ve bütün $a \in A$ için $g(a) = f(a)$ olan bir $g \colon \mathfrak{M} \to \mathfrak{N}^*$ elemanter gömmesi vardır.
:::

@fig:mstr-extend-map durumu gösterir. İspatın dört adımı vardır ve bu ciltteki her kompaktlık ispatı aynı dört adımdan oluşur.

::: figure fig:mstr-extend-map {fig=f8-mstr-extend-map width=0.95}
$f$ dönüşümü küçük $A$ kümesi üzerinde verilmiştir ve değerleri $N$ içindedir. $g$ dönüşümü bütün $M$ üzerinde tanımlıdır. $A$ üzerinde $f$ ile uyuşur, öbür noktaları ise $N^*$'ın $N$ dışındaki yeni kısmına gönderebilir.
:::

::: proof
*Adım 1, yeni semboller.* $b \in N$ için $\mathcal{L}(N)$'nin $c_b$ sabitlerini alın. Her $m \in M \setminus A$ için bir $d_m$ sabiti daha alın. $m \in A$ için yeni bir sabit gerekmez, çünkü $g$'nin değeri bilinmektedir: $d_m$, $c_{f(m)}$ sabiti olsun.

*Adım 2, cümleler.* $\Sigma$, $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{N})$'nin bütün cümlelerinin ve $\varphi(x)$ bir $\mathcal{L}$-formülü, $m$ de $M$ içinde $\mathfrak{M} \models \varphi(m)$ olan bir sıralı olmak üzere bütün $\varphi(d_m)$ cümlelerinin kümesi olsun. Burada $d_m$, $m$'nin elemanlarına ait sabitlerin sıralısıdır.

*Adım 3, sonlu bir parça.* $\Sigma$'nın sonlu bir parçası sonlu sayıda $\varphi(d_m)$ cümlesi içerir. $a$, $A$'nın bunlarda geçen elemanlarının bir sıralısı, $e = (e_1, \dots, e_k)$ de $M \setminus A$'nın bunlarda geçen birbirinden farklı elemanları olsun. Bu cümlelerin tümel evetlemesi, bir $\psi(x, y)$ $\mathcal{L}$-formülü için $\psi(d_a, d_e)$ biçimindedir ve $\mathfrak{M} \models \psi(a, e)$ olur.

*Adım 4, sonlu parçanın bir modeli.* $\mathfrak{M} \models \exists y \, \psi(a, y)$ olur. $f$ dönüşümü kısmi elemanterdir, dolayısıyla $\mathfrak{N} \models \exists y \, \psi(f(a), y)$. $N$ içinde $\mathfrak{N} \models \psi(f(a), b)$ olan bir $b = (b_1, \dots, b_k)$ sıralısı seçin. $\mathfrak{N}_N$ içinde $d_{e_i}$ sabitine $b_i$ değerini, bütün öbür yeni sabitlere de herhangi bir değer verin. Bu yapı $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{N})$'nin ve $\psi(d_a, d_e)$'nin bir modelidir, dolayısıyla sonlu parçanın bir modelidir.

Kompaktlık gereğince (@thm:lsk-compactness) $\Sigma$ kümesinin bir $\mathfrak{N}'$ modeli vardır. $\mathfrak{N}$'ye uygulanan @prop:mstr-diagram gereğince $\mathfrak{N}'$'nün elemanlarını öyle yeniden adlandırabiliriz ki $\mathcal{L}$'ye indirgemesi olan $\mathfrak{N}^*$, $\mathfrak{N}$'nin bir elemanter genişlemesi olur ve her $c_b$'nin değeri $b$ olur. $g(m)$, $d_m$'nin $\mathfrak{N}'$ içindeki değeri olsun. $\mathfrak{M} \models \varphi(m)$ ise $\varphi(d_m) \in \Sigma$, dolayısıyla $\mathfrak{N}^* \models \varphi(g(m))$ olur. $\mathfrak{M} \models \neg \varphi(m)$ ise $\neg \varphi$ için aynı akıl yürütme $\mathfrak{N}^* \models \neg \varphi(g(m))$ verir. Demek ki $g$ bir elemanter gömmedir. $a \in A$ için $d_a$ sabiti $c_{f(a)}$'dır ve değeri $f(a)$'dır.
:::

Hedef yapının genel olarak büyümesi gerekir. $\mathbb{Q}$ üzerindeki birim dönüşüm, $(\mathbb{Q}, <) \preccurlyeq (\mathbb{R}, <)$ olduğundan, $(\mathbb{R}, <)$'den $(\mathbb{Q}, <)$'ya bir kısmi elemanter dönüşümdür. Hiçbir birebir dönüşüm bütün $\mathbb{R}$'yi $\mathbb{Q}$ içine göndermez, bu yüzden $\mathfrak{N}^*$, $\mathfrak{N} = (\mathbb{Q}, <)$'dan büyük olmak zorundadır. Bölüm 7 yeterince zengin $\mathfrak{N}$ yapıları bulur; bunlar için böyle dönüşümler hedef değişmeden genişler.

::: corollary cor:mstr-common-extension (Ortak elemanter genişleme)
İki $\mathcal{L}$-yapısı $\mathfrak{M}$ ve $\mathfrak{N}$, ancak ve ancak $\mathfrak{N}$'nin, içine $\mathfrak{M}$'nin bir elemanter gömmesi bulunan bir $\mathfrak{N}^*$ elemanter genişlemesi varsa elemanter denktir. $\mathfrak{M} \equiv \mathfrak{N}$ ise ve $\mathfrak{N}$ sonluysa $\mathfrak{M}$ ile $\mathfrak{N}$ izomorftur.
:::

::: proof
$\mathfrak{M} \equiv \mathfrak{N}$ ise boş dönüşüm kısmi elemanterdir ve @thm:mstr-extend-map, $A = \emptyset$ ile, $\mathfrak{N}^*$'ı ve $g$'yi verir. Tersine, bunlar varsa $\mathfrak{M} \equiv \mathfrak{N}^* \equiv \mathfrak{N}$ olur. Şimdi $\mathfrak{M} \equiv \mathfrak{N}$ olsun ve $\mathfrak{N}$'nin tam olarak $n$ elemanı bulunsun. Bunu bir cümle söyler (@prop:fol-at-least-n) ve bu cümle $\mathfrak{N}^*$ içinde ve $\mathfrak{M}$ içinde de doğrudur. Demek ki $N^* = N$ olur ve $g$, $n$ elemanlı iki küme arasında birebir bir dönüşümdür. Dolayısıyla $g$, $\mathfrak{N}$ üzerine bir elemanter gömmedir; bu da bir izomorfizmadır.
:::

::: check chk:mstr-partial-maps
1. $0 \mapsto 0$ ve $2 \mapsto 1$ olan dönüşüm $(2\mathbb{Z}, <)$'den $(\mathbb{Z}, <)$'ye bir kısmi elemanter dönüşüm müdür?
2. @thm:mstr-extend-map ispatı, $f$'nin niceleyicili formülleri koruduğunu nerede kullanır?
3. $\mathfrak{M}$ sonsuz, $\mathfrak{N}$ sonlu olsun. $\mathfrak{M}$'den $\mathfrak{N}$'ye bir kısmi elemanter dönüşüm olabilir mi?
:::
