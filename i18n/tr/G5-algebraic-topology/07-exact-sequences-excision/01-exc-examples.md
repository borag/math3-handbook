---
title: "Homolojiyi yapıştırmak"
source: content/G5-algebraic-topology/07-exact-sequences-excision/01-exc-examples.md
source_hash: "a5feef47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6 birkaç uzayın homolojisini simplekslerinden hesapladı. Daha büyük uzaylar için bu uzundur, simpleksleri verilmemiş uzaylar için ise olanaksızdır. Bu kısım, basit parçalardan kurulan bir uzayın homolojisini parçalardan nasıl alması gerektiğini gösterir ve bunun gerektirdiği cebiri hatırlatır.

## İki kalottan küre

$S^2$ küresini $U = \{ z > -\frac{1}{2} \}$ ve $V = \{ z < \frac{1}{2} \}$ açık kümeleriyle örtün (@fig:exc-opening). Her biri bir açık disktir, dolayısıyla büzülebilirdir ve indirgenmiş homolojisi aşikârdır (@cor:shom-contractible). $U \cap V$ örtüşmesi, ekvatorun çevresinde açık bir kuşaktır. Ekvator üzerine bir deformasyon retraksiyonu vardır, dolayısıyla @thm:shom-homotopy-invariance ve @thm:shom-hurewicz gereğince $H_1(U \cap V) \cong \mathbb{Z}$'dir.

$z$, $S^2$'nin bir tekil $2$-çevrimi olsun ve her simpleksinin $U$'da ya da $V$'de bulunduğunu varsayın. O zaman $u$ $U$'da bir zincir ve $v$ $V$'de bir zincir olmak üzere $z = u + v$'dir. $\partial z = 0$'dan $\partial u = -\partial v$ elde ederiz. Bu zincir hem $U$'da hem $V$'dedir, dolayısıyla kuşağın bir $1$-çevrimidir. Tersine, kuşağın bir $c$ $1$-çevrimi hem $U$'da hem $V$'de bir sınırdır, çünkü bunlar için $H_1 = 0$'dır. $c = \partial u = \partial v$ ise $u - v$, $S^2$'nin bir $2$-çevrimidir. Bu iki adım sınırlar farkıyla birbirinin tersidir, dolayısıyla şunu bekleriz:
$$ H_2(S^2) \cong H_1(U \cap V) \cong \mathbb{Z} . $$ {#eq:exc-sphere-guess}

İki boşluk kalır. Bir $2$-çevrim küçük simplekslerden oluşmak zorunda değildir ve Kısım 7.3 bu boşluğu, simpleksleri küçük parçalara bölerek kapatır. “Sınırlar farkıyla birbirinin tersi” sözü bir tam diziler cebiri gerektirir; Kısım 7.2 bunu kurar. Sonra Kısım 7.4 @eq:exc-sphere-guess izomorfizmasını ve bütün küreler için aynı sonucu ispatlar.

## Değişmeli grupların tam dizileri

Değişmeli grupların homomorfizmalarından oluşan bir
$$ \cdots \to A_{n+1} \xrightarrow{f_{n+1}} A_n \xrightarrow{f_n} A_{n-1} \to \cdots $$
dizisi, $\operatorname{im} f_{n+1} = \ker f_n$ ise $A_n$'de *tamdır*. Dizi, bir gelen ve bir giden dönüşümü olan her grupta tamsa tamdır. Bu, A2'nin doğrusal dönüşümler için verdiği tanımdır (@def:quo-exact-sequence) ve aynı sözler gruplara uygulanır. Tam diziler çok bilgiyi kısa bir biçimde taşır:

1. $0 \to A \xrightarrow{f} B$, ancak ve ancak $f$ birebir ise tamdır.
2. $A \xrightarrow{g} B \to 0$, ancak ve ancak $g$ örten ise tamdır.
3. $0 \to A \xrightarrow{f} B \to 0$, ancak ve ancak $f$ bir izomorfizma ise tamdır.
4. Bir $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ [[short-exact-sequence|kısa tam dizisi]], $f$'nin birebir, $g$'nin örten ve $\operatorname{im} f = \ker g$ olduğunu söyler. Demek ki birinci izomorfizma teoremi gereğince $C \cong B / f(A)$'dır (@thm:hom-first-isomorphism).

Bir uzun tam dizide, iki sıfır grubu arasındaki bir grup sıfırdır ve iki sıfır grubu arasındaki bir dönüşüm bir izomorfizmadır. $W \to X \xrightarrow{f} Y \to Z$ tamsa ve $W = Z = 0$ ise $f$, madde 1 gereğince birebir ve madde 2 gereğince örtendir. Bu bölümdeki hesapların çoğu bu kuralı kullanır.

Değişmeli grupların bir kısa tam dizisi, A2'deki vektör uzaylarının dizilerinden farklı olarak, parçalanmak zorunda değildir (@pit:quo-groups-do-not-split). Şu dizi
$$ 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0 $$ {#eq:exc-times-two}
tamdır, ama $\mathbb{Z}$'nin mertebesi $2$ olan bir elemanı olmadığından $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}/2$ değildir. Değişmeli gruplar $\mathbb{Z}$-modüllerdir ve A4'ün parçalanma lemması (@thm:modh-split) testi verir. $g$'nin bir $g'$ sağ tersi varsa $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ dizisi [[split-exact-sequence|parçalanır]] ve o zaman $B \cong A \oplus C$'dir. $C$ bir serbest Abel grubu ise böyle bir $g'$ vardır. $C$'nin bir tabanının her elemanı için $g$ altında bir ters görüntü seçin ve doğrusal olarak genişletin.

Demek ki bir serbest Abel grubunda biten bir kısa tam dizi parçalanır. Örneğin bir $0 \to \mathbb{Z} \to B \to \mathbb{Z} \to 0$ tam dizisi $B \cong \mathbb{Z}^2$ olmasını zorunlu kılar.

::: check chk:exc-examples
1. $f(1) = m \ge 1$ olmak üzere $0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \to B \to 0$ tam olsun. $B$ nedir?
2. $0 \to A \to \mathbb{Z}^3 \to \mathbb{Z} \to 0$ tam olsun. $A$'nın serbest ve rankının $2$ olduğunu gösterin.
3. @eq:exc-sphere-guess için verilen argümanda $\partial u$ neden bir çevrimdir?
:::
