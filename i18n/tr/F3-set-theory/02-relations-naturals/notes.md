---
title: Notlar
source: content/F3-set-theory/02-relations-naturals/notes.md
source_hash: "a5419ede"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind'in 1888 tarihli denemesi [@dedekind1888] doğal sayıları kümelerden ve dönüşümlerden kurdu. Bir $\varphi$ dönüşümü için zincir, $\varphi[K] \subseteq K$ olan bir $K$ kümesidir (§37). Bir $A$ kümesinin zinciri ise $A$'yı içeren zincirlerin kesişimidir (§44). Dedekind'in *einfach unendlich* dediği sistem, bir elemanı değer olarak almayan birebir bir dönüşüm altında o elemanın zinciridir (§71). Bu bir Peano sistemidir ve @def:zrel-omega içindeki $\omega$ tanımı da aynı biçimdedir. Dedekind tümevarımla tanım teoremini, yani @thm:zrel-recursion sonucunu ispatladı (§126) ve bu türden herhangi iki sistemin izomorf olduğunu ispatladı (§132). Sonsuz bir sistem elde etmek için düşüncesinin nesnesi olabilecek her şeyin bütününü kullandı (§66). Bölüm 1'in aksiyomları bu argümanın yerini alır (@exr:zrel-dedekind-chains). Rasyonel sayıların, onun 1872 tarihli denemesindeki [@dedekind1872] kesimleri, Kısım 2.7'deki kesimlerdir.

Zermelo'nun 1908 tarihli sonsuzluk aksiyomu [@zermelo1908], boş kümeyi içeren ve her $a$ elemanı için $\{a\}$ kümesini de içeren bir küme istedi. Yani onun doğal sayıları $\emptyset$, $\{\emptyset\}$, $\{\{\emptyset\}\}$ ve böyle devam eden kümelerdi. Bu bölümdeki $x \cup \{x\}$ ardılı von Neumann'a aittir ve Bölüm 3, onun ordinallerinin tarihçesini verir.

Hausdorff'un 1914 tarihli kitabı [@hausdorff1914], $a$ ile $b$'nin sıralı ikilisini, birbirinden ve $a$ ile $b$'den farklı iki ek nesne olan $1$ ve $2$ yardımıyla tanımladı. Kuratowski'nin sıralama üzerine 1921 tarihli makalesi [@kuratowski1921], Hessenberg ve Hartogs çizgisinde, bir küme üzerindeki sıralamayı alt kümelerinden oluşan bir aileyle tanımlar. Birinci elemanı $a$ olan sıralı ikiliyi, $\{a, b\}$ ve $\{a\}$ kümelerinin sınıfı olarak alır. Bu, @def:zrel-kuratowski-pair içindeki ikilidir. Bir dipnotta bunu Hausdorff'un tanımıyla karşılaştırır ve Hausdorff'un tanımını daha az elverişli bulur. @exr:zrel-kuratowski-order onun fikrini izler.

## Buradan nereye

Bölüm 3, ordinalleri $\in$ ile iyi sıralanmış geçişken kümeler olarak tanımlar. Kısım 2.4'teki doğal sayılar sonlu ordinallerdir ve $\omega$ ilk sonsuz ordinaldir. Bölüm 4, tümevarımı ve özyinelemeyi $\omega$'dan bütün ordinallere ve bütün iyi temelli bağıntılara genişletir, @fig:zrel-recursion-approx içindeki yaklaşımlarla birlikte. Bölüm 5, sonlu ötesi özyinelemeyle ordinal aritmetiğini tanımlar ve Kısım 2.6'daki kuralları sonlu durum olarak alır. Bölüm 7, boş olmayan kümelerin çarpımının boş olmadığının ancak seçim aksiyomuyla elde edilebildiğini ispatlar. Bölüm 11, Lean'de `ZFSet.funs` ve `Ordinal.toZFSet` konusuna döner.

## Başka kitaplar

H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977], ikilileri, bağıntıları, fonksiyonları, $\omega$'yı ve sayı sistemlerini Bölüm 3-5'te bu bölümden daha ayrıntılı kurar. P. Halmos'un *Naive Set Theory* kitabı [@halmos1960], ikilileri, bağıntıları, fonksiyonları ve doğal sayıları kısa kısımlarda, resmî olmayan bir üslupla ele alır. Dedekind'in denemesi [@dedekind1888] kısadır ve İngilizce çevirisi ücretsizdir.
