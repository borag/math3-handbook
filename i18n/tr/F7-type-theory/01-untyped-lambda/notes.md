---
title: Notlar
source: content/F7-type-theory/01-untyped-lambda/notes.md
source_hash: "980d1c51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Church, λ-gösterimini 1932'de, formüllerin ve fonksiyonların ikisinin de terim olduğu bir mantık sisteminin parçası olarak ortaya koydu [@church1932]. Öğrencileri Kleene ve Rosser 1935'te bu sistemin ve Curry'nin kombinatorik mantığının tutarsız olduğunu ispatladı [@kleenerosser1935]. Sistemin ayakta kalan kısmı bu bölümün hesabıdır. 1936'da Church ve Rosser, tutarlılığını @prop:ulc-unique-normal-form biçiminde ispatladı. Bunu, bugün adlarını taşıyan teoremle yaptılar [@churchrosser1936]. Aynı yıl Church, “etkin biçimde hesaplanabilir” kavramına kesin bir anlam vermek için λ-tanımlanabilirliği kullandı ve bu anlamda, bir terimin normal biçimi olup olmadığına karar veren hiçbir algoritmanın bulunmadığını ispatladı [@church1936a]. Turing, λ-tanımlanabilir fonksiyonların kendi makinelerinin hesapladığı fonksiyonlar olduğunu gösterdi [@turing1937]. Church'ün bu hesabı kendi anlattığı eser 1941 tarihli kitabıdır [@church1941]. Bu kitap, @exr:ulc-church1941 alıştırmasındaki λI-hesabını tam hesabın yanında ele alır.

Curry ve Feys, kombinatorik mantık ve λ-hesabı üzerine temel incelemeyi yazdı [@curry1958]. Onların durumlara göre yaptığı ve 5. maddedeki yeniden adlandırmayı içeren yerine koyma tanımı, @def:ulc-substitution içindeki tanımdır. @thm:ulc-normalization teoreminin arkasındaki standartlaştırma teoremini de onlar verdi. Tait ve Martin-Löf, paralel indirgemeyle konfluentlik ispatını 1970'lerin başında buldu. Takahashi ise $M^*$ tam açılımını ve üçgen özelliğini ekledi. Bunlar ispatı @sec:ulc-confluence içindeki ispata kısaltır [@takahashi1995]. De Bruijn, indislerini 1972'de, Automath ispat denetleyicisi için ortaya koydu [@debruijn1972]. Barendregt'in 1984 tarihli kitabı alanın başvuru eseri oldu [@barendregt1984]. @sec:ulc-terms kısmındaki değişken anlaşması onundur.

## Buradan nereye

Bölüm 2 her terime bir tip verir, $\lambda x.x x$ terimini dışarıda bırakır ve her tipli terimin güçlü normalleşen olduğunu ispatlar. Böylece @sec:ulc-strategies içindeki sorular, yani hangi stratejinin normal biçimi bulduğu sorusu, tipli terimler için ortadan kalkar. Bölüm 3 tipli terimleri ispatlar olarak okur ve β adımını bir ispattan bir dolambacın kaldırılması olarak görür. Bölüm 5 ve 6 çok biçimli tipleri, Bölüm 7 ile 10 arası bağımlı tipleri, tümevarımsal tipleri ve evrenleri ekler ve Lean'in tip teorisine varır. Bu hesapların her biri @def:ulc-term içindeki terimleri, @def:ulc-substitution içindeki yerine koymayı ve β kuralını korur. Sonraki konfluentlik ispatları da @sec:ulc-confluence içindeki planı izler. Bölüm 12, terimleri @sec:ulc-de-bruijn içindeki de Bruijn indisleriyle saklayan ve tanımsal eşitliğe zayıf baş normal biçime indirgeyerek karar veren Lean çekirdeğine geri döner. `examples/F7/ulc` Go paketi, sonraki bölümlerdeki denetleyicilerin temelidir.

## Başka kitaplar

[@hindley2008, Bölüm 1 ile Ek A1 ve A2], terimleri, yerine koymayı, α-çevrimini ve konfluentlik ispatlarını bu bölümün düzeyinde ele alır. Bölüm 2'si ise @exr:ulc-takahashi içindeki sistem olan kombinatorik mantığı ele alır. [@barendregt1984] başvuru eseridir: çevrim ve indirgeme için Bölüm 2 ve 3, indirgeme teorisi için Kesim III. Kesim III'te Church-Rosser teoremi, λI-hesabı için korunum teoremi ve standartlaştırma Bölüm 11'de, stratejiler ise Bölüm 13'te bulunur.

Lean 4'ü de Moura ve Ullrich anlatır [@demoura2021]. Mathlib, @sec:ulc-confluence içindeki bağıntı teorisini içerir [@mathlib2026]. `Relation.ReflTransGen r`, bir `r` bağıntısının sıfır ya da daha fazla adımıdır, `Relation.ReflGen r` en çok bir adımdır ve `Relation.Join r a b`, `a` ile `b`'nin ortak bir `r`-indirgenmiş terimi olduğunu söyler. `Relation.church_rosser` teoremi, @lem:ulc-tiling lemmasının daha güçlü bir biçimidir ve varsayımı daha zayıftır: `r`'nin bir adımı ile bir adım, her zaman bir yanda en çok bir adımla, öbür yanda istenen sayıda adımla birleştirilebiliyorsa, herhangi iki indirgeme birleştirilebilir.
