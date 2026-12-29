---
title: Bu nereye kadar gider?
source: content/F13-proof-theory/06-indp-unprovable/08-indp-outlook.md
source_hash: "029c7b9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu nesneler hakkında, doğru olan ve $\mathsf{PA}$'nın ispatlamadığı üç ifade gördük. Bu kısım ortak örüntüye, onun sınırlarına ve daha ileri giden iki teoreme bakar. Bu ikisi ispatsız olarak ifade edilir.

## Örneklerin ortak yanı

Üçü de “her $x$ için $R(x, y)$ olan bir $y$ vardır” biçimindedir ve bir program $R$'yi kontrol edebilir. $y$ sayısı bir dizinin uzunluğu, bir savaşın uzunluğu ya da bir aralığın sonudur. Her durumda en küçük $y$, uygun $x$'ler için, $\mathsf{PA}$'nın tam olduğunu ispatladığı her fonksiyondan daha hızlı büyür. Bölüm 5 gereğince bu yeter.

Örüntü, yöntemin nerede *işlemediğini* de söyler. “Bütün $x$ için $R(x)$” biçiminde, $R$ koşulunu bir programın kontrol edebildiği bir cümle alın. Goldbach sanısı bu biçimdedir: 4'ten başlayarak her çift sayı iki asal sayının toplamıdır. Burada aranacak bir şey, dolayısıyla büyüyebilecek bir fonksiyon yoktur. Böyle bir cümle doğruysa ve $\mathsf{PA}$ onu ispatlamıyorsa neden, $\mathsf{PA}$'nın tutarlılığında olduğu gibi, başka bir şey olmalıdır. Demek ki bu bölümün sonuçları, bu biçimdeki açık bir problemin $\mathsf{PA}$ içinde ispatı olmadığına ilişkin bir ipucu değildir.

Örüntü bize $\mathsf{PA}$'nın ötesine nasıl geçileceğini de söyler. İlk iki ifade için yalnızca, $\varepsilon_0$'ın altında sonsuz bir iniş olmamasına ihtiyacımız vardı. $\varepsilon_0$'a kadar bu tümevarımı ispatlayan bir teori onları da ispatlar. Paris-Harrington ilkesi için Ramsey teoremine bütün $k$ için birden ihtiyacımız vardı. Bölüm 10'un $\mathsf{ATR}_0$ teorisinde ikisi de vardır. @fig:indp-map ifadeleri yerlerine koyar.

::: figure fig:indp-map {fig=f13-indp-map width=0.95}
Sonlu nesneler hakkındaki doğru ifadeler için üç bölge. İlk bölgede $\mathsf{PA}$'nın ispatladığı ifadeler vardır: sonlu Ramsey teoremi, tek tek her Goodstein dizisinin ve tek tek her hidrayla savaşların bitmesi. İkinci bölgede bu bölümün, $\mathsf{PA}$'dan fazlasını gerektiren ve $\mathsf{ATR}_0$'ın ispatladığı üç cümlesi vardır. Üçüncü bölgede $\mathsf{ATR}_0$'ın ispatlamadığı, ağaçlar hakkındaki teorem vardır.
:::

## Birbirinin içine sığan ağaçlar

Çok daha güçlü teorilerin ispatlamadığı, aynı türden ifadeler vardır. En çok bilineni köklü sonlu ağaçlarla ilgilidir. Köklü bir ağacın iki $x$ ve $y$ düğümü için $x \wedge y$, kökten $x$'e ve $y$'ye giden yolların son ortak düğümü olsun. $S$'nin düğümlerinden $T$'nin düğümlerine, bütün $x$ ve $y$ için $f(x \wedge y) = f(x) \wedge f(y)$ olan birebir bir $f$ fonksiyonu varsa, $S$ ağacı $T$ ağacına *gömülebilir* deriz. Demek ki $S$'nin dallanması $T$'de bulunabilir, ama $S$'nin bir ayrıtı daha uzun bir yol olabilir.

J. Kruskal 1960'ta, köklü sonlu ağaçların her sonsuz dizisinde, sonraki bir ağaca gömülebilen en az bir ağaç olduğunu ispatladı [@kruskal1960]. Bu, sonsuz diziler hakkında bir ifadedir. H. Friedman onun sonlu bir biçimini buldu.

::: theorem thm:indp-friedman (Ağaç teoreminin Friedman tarafından bulunan sonlu biçimi, yalnızca ifade) {lean="none: Mathlib does not have the theorem of Kruskal"}
Her $k$ sayısı için şu özelliği taşıyan bir $n$ sayısı vardır. $T_1, \dots, T_n$ köklü sonlu ağaçlarsa ve her $i$ için $T_i$'nin en çok $k + i$ düğümü varsa, $T_i$'nin $T_j$'ye gömülebildiği $i < j$ sayıları vardır.

Bu ifade doğrudur ve ikinci mertebeden aritmetiğin $\mathsf{ATR}_0$ teorisi onu ispatlamaz.
:::

Teorem Friedman'a aittir. İspatı S. Simpson yayımladı [@simpson1985]. $\mathsf{ATR}_0$, $\mathsf{PA}$'nın ispatladığı her şeyi ve çok daha fazlasını ispatlar. Demek ki $\mathsf{PA}$ da ifadeyi ispatlamaz.

Neden doğrudur? Kruskal teoremini bilinen kabul eder ve @thm:indp-paris-harrington-true içindeki gibi akıl yürütürüz. En az bir $k$ için böyle bir $n$ olmadığını varsayalım. O zaman her $n$ için, hiçbir ağacın sonraki bir ağaca gömülemediği, $n$ ağaçlı kötü bir dizi vardır. En çok $k + i$ düğümlü yalnızca sonlu sayıda ağaç vardır. Demek ki König lemması, Kruskal teoremine aykırı olarak, sonsuz bir kötü dizi verir.

Hidra, bu $n$ sayılarının neden büyük olduğu hakkında bir fikir verir. Bir $S$ ağacı $T$'ye gömülebiliyorsa $S$'nin ordinali en çok $T$'nin ordinalidir (@exr:indp-embedding). Bir savaşta ordinaller düşer. Demek ki bir savaşın hiçbir hidrası sonraki bir hidraya gömülemez ve bir savaş kötü bir dizidir. Ağaçları $k + i$'nin izin verdiğinden daha hızlı büyüyebilir. Ama hidra yalnızca $\varepsilon_0$'dan küçük ordinalleri kullanır ve ağaçlar çok daha büyüklerinin yerine geçebilir. Kısım 11.8, Kruskal teoremini ispatlar ve bu konuyu ele alır.

## Sınır nerededir?

İkinci bir soru ters yöne gider. $\mathsf{PA}$'nın bir diziyi elinden kaçırması için dizinin ne kadar büyümesine izin verilmelidir? $\varepsilon_0$'dan küçük ordinallerin, $N(\alpha_i)$ normu, yani $\omega$ işaretlerinin sayısı için bir sınırı olan azalan $\alpha_0 > \alpha_1 > \dots > \alpha_n$ dizilerini düşünün. Normlar sabit bir $K$ sayısının altında kalıyorsa kullanılacak yalnızca sonlu sayıda kod vardır ve uzunluk basit bir nedenle sınırlıdır. Normlar $K + i$ gibi büyüyebiliyorsa diziler @def:ptot-controlled anlamında denetimlidir. O zaman $\mathsf{PA}$ uzunluklarının sınırlı olduğunu ispatlamaz. Bu, bütün $i$ için $|i| \cdot |i| \le i + 9$ olduğundan, sonraki teoremin $h = 1$ ile 1. maddesinden çıkar. Arada bir yerde ifadenin niteliği değişir.

A. Weiermann bu yeri buldu. $|i|$, $i$'nin ikili yazımdaki uzunluğu olsun. $|i|_h$, ikili uzunluğu $h$ kez almanın sonucu olsun, demek ki $|i|_1 = |i|$ ve $|i|_2 = \bigl| |i| \bigr|$. $\operatorname{inv}(i)$ de $|i|_h \le 2$ olan en küçük $h$ olsun. Bu sayı son derece yavaş büyür: $i = 2^{65\,536}$ için 5'tir.

::: theorem thm:indp-weiermann (Bir eşik, yalnızca ifade) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Bir $b(i)$ fonksiyonu için şu ifadeyi düşünün: her $K$ için öyle bir $M$ vardır ki, $\varepsilon_0$'dan küçük ordinallerin her $\alpha_0 > \alpha_1 > \dots > \alpha_n$ dizisi
$$ N(\alpha_i) \le K + b(i) \quad \text{şunlar için: } i = 0, \dots, n $$
koşulunu sağlıyorsa uzunluğu için $n \le M$ olur.

1. Her sabit $h \ge 1$ ve $b(i) = |i| \cdot |i|_h$ için $\mathsf{PA}$ ifadeyi ispatlamaz.
2. $b(i) = |i| \cdot \operatorname{inv}(i)$ için $\mathsf{PRA}$ ifadeyi ispatlar.
:::

Bu, [@weiermann2003] kaynağındandır. İfade iki durumda da doğrudur: ordinaller iyi sıralıdır, her sınır için sonlu sayıda kod vardır ve König lemması bir kez daha uygulanır. İki sınır arasında az yer vardır. Birinde herhangi bir sabit $h$ ile $|i|_h$, öbüründe ise büyük $i$ için $|i|_h$'den küçük olan $\operatorname{inv}(i)$ vardır. Sınırdaki çok küçük bir değişiklik, zayıf $\mathsf{PRA}$ teorisinin ispatladığı bir ifadeden $\mathsf{PA}$'nın ispatlamadığı bir ifadeye götürür. İspat, normu $n$ olan kodları, yani $n + 1$ düğümlü köklü ağaçları (@prop:onot-trees) sayar ve bunların sayısının ne kadar hızlı büyüdüğünü kullanır.

## Neyi iddia etmiyoruz?

“İspatlanamaz” sözcüğü bir teori gerektirir. Bu bölümün her cümlesinin bir ispatı vardır ve bunların üçü için ispatı okudunuz. Olmayan, $\mathsf{PA}$ içinde, yani sayılar ve aritmetiğin formülleri için tümevarımla bir ispattır. Bu teoremler bir ifadenin kuşkulu olduğunu söylemez, onun için sonsuz kümeler gerektiğini de söylemez. @sec:indp-goodstein ve @sec:indp-hydra-unprovable kısımlarının ispatları, sonlu kodların belirli bir sıralaması boyunca bir tümevarım kullanır.

Ama bir ölçü verirler. Goodstein dizilerinin bitmesinin bedeli $\varepsilon_0$'a kadar bir tümevarımdır ve daha azı yetmez. Bölüm 12'de, teorileri ve teoremleri ordinallerle ölçmenin bu yolu başlı başına bir konu olur.

::: check chk:indp-outlook

1. Üç düğümlü ve kökü bir ucunda olan bir yol alın. Kökü merkezde olan üç yapraklı bir yıldıza gömülebilir mi? Beş düğümlü ve kökü bir ucunda olan bir yola gömülebilir mi?
2. $h = 1, 2, 3$ için $|1000|_h$'yi ve $\operatorname{inv}(1000)$'i hesaplayın.
3. Bu cümlelerin hangilerinde bir program, aramadan önce bilinen bir sınır olmadan bir $y$ aramak zorundadır: Goldbach sanısı, “sonsuz sayıda ikiz asal vardır”, @eq:indp-goodstein?
:::
