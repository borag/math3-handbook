---
title: Süreklilik hipotezi ve seçim aksiyomu
source: content/F1-proofs/10-cardinality/08-continuum-choice.md
source_hash: "8360fc14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölüm iki sonsuz büyüklük buldu: $\mathbb{N}$'nin büyüklüğü ile $\mathbb{R}$ ve $\mathcal{P}(\mathbb{N})$'nin daha büyük olan büyüklüğü. Cantor teoremi, bunların üstünde giderek daha büyük büyüklükler verir. Bu bölümde iki soru açık kalıyor. İkisinin arasında bir büyüklük var mı? Ve herhangi iki küme her zaman karşılaştırılabilir mi? İki soru da bu cildin dışına, küme teorisinin aksiyomlarına çıkar. Bu kısım soruları ortaya koyar ve bilinenleri anlatır. İspatlar, küme teorisi cildi olan F3'e aittir.

## Kardinal sayılar

Sonlu kümelerde $\lvert A \rvert$ sayısı büyüklüğü ölçer. Cantor sonsuz kümelere de büyüklükler verdi ve bunlara kardinal sayı dedi. $\mathbb{N}$'nin büyüklüğü, İbrani alfabesinin ilk harfinden dolayı $\aleph_0$ diye yazılır ve “alef sıfır” diye okunur. Demek ki bir kümenin büyüklüğü, ancak ve ancak küme sayılabilir sonsuz ise $\aleph_0$'dır. $\mathbb{R}$'nin büyüklüğüne sürekliliğin büyüklüğü denir. “Süreklilik”, doğru için kullanılan eski sözcüktür. F3, kardinal sayıları küme olarak tanımlar. Böylece her kümenin bir kardinal sayısı olur ve iki küme, ancak ve ancak eşgüçlü ise kardinal sayıları aynıdır. Bu bölümde yalnızca kümeler arasındaki $\approx$, $\preceq$ ve $\prec$ bağıntılarına ihtiyacımız var.

## Süreklilik hipotezi

::: remark rem:card-continuum-hypothesis (Süreklilik hipotezi)
Cantor'un tanımlayabildiği her sonsuz $\mathbb{R}$ alt kümesi ya sayılabilirdi ya da $\mathbb{R}$ ile eşgüçlüydü. Cantor 1878'de bunun her zaman böyle olduğunu sanı olarak ortaya attı [@cantor1878]. Bu, süreklilik hipotezidir: $\mathbb{N} \prec S \prec \mathbb{R}$ olacak biçimde bir $S$ kümesi yoktur. Cantor ömrünün geri kalanında bunu ispatlamaya çalıştı. David Hilbert 1900'de, yeni yüzyıl için hazırladığı 23 problemlik listenin başına bunu koydu. Kurt Gödel 1938'de, kümelerin olağan aksiyomlarının, yani seçim aksiyomlu Zermelo ve Fraenkel aksiyomlarının hipotezi çürütemeyeceğini gösterdi [@godel1938]. Paul Cohen 1963'te bu aksiyomların hipotezi ispatlayamayacağını da gösterdi [@cohen1963]. Demek ki süreklilik hipotezi olağan aksiyomlardan bağımsızdır. Cohen'in zorlama (forcing) adı verilen yöntemi, o tarihten beri pek çok başka önermenin de bağımsız olduğunu göstermiştir.
:::

Bağımsızlık, aksiyomlardan yapılan ispatlar hakkında bir önermedir. İspatın ne olduğunu Bölüm 1 ve Bölüm 3 anlatır. Bağımsızlık, aksiyomların bazı modellerinde, yani bütün aksiyomların geçerli olduğu küme dünyalarında, $\mathbb{N}$ ile $\mathbb{R}$ arasında bir küme bulunduğu, bazılarında bulunmadığı anlamına gelir. Küme teorisyenleri hâlâ hangi yeni aksiyomların bu soruyu çözeceğini araştırır.

## Seçim aksiyomu

Seçim aksiyomu der ki: boş olmayan kümelerden oluşan her aile için, ailenin her kümesinden bir eleman seçen bir fonksiyon vardır. Bölüm 5 bunu örten fonksiyonların sağ terslerini kurmak için kullandı. @rem:card-countable-choice ise bunun zayıf bir biçimini kullandı.

::: remark rem:card-axiom-of-choice (Seçim aksiyomu ve büyüklüklerin karşılaştırılması)
Ernst Zermelo seçim aksiyomunu 1904'te ortaya koydu ve onu, her kümenin iyi sıralanabileceğini ispatlamak için kullandı [@zermelo1904]. Bu, kümenin elemanlarının, $\mathbb{N}$'deki gibi, boş olmayan her alt kümenin bir en küçük elemanı olacak biçimde sıralanabileceği anlamına gelir. Aksiyom yıllarca tartışıldı, çünkü bir fonksiyonun varlığını, onun için bir kural vermeden öne sürer. Gödel'in 1938 tarihli çalışması aksiyomun öbür aksiyomlardan çürütülemeyeceğini, Cohen'in 1963 tarihli çalışması ise onlardan ispatlanamayacağını gösterdi. Seçim aksiyomuyla, herhangi iki kümenin karşılaştırılabildiği ispatlanabilir: her $A$ ve $B$ kümesi için $A \preceq B$ veya $B \preceq A$. Friedrich Hartogs 1915'te bunun karşıtını ispatladı: herhangi iki küme karşılaştırılabiliyorsa seçim aksiyomu geçerlidir. Demek ki “büyüklükler her zaman karşılaştırılır” önermesi, aksiyomun bir başka biçimidir.
:::

Bugün matematik seçim aksiyomunu rahatça kullanır. Bu kitap da, Lean'in Mathlib'i de öyle yapar. Lean ona `Classical.choice` adını verir. Cantor teoremi ve Schröder-Bernstein teoremi gibi bazı sonuçlar seçime ihtiyaç duymaz. Bir ispatın, kural vermeden sonsuz sayıda seçim yaptığını fark etmek iyi bir alışkanlıktır. Aksiyomun garip sonuçları da vardır. Örneğin bir topu beş parçaya bölmenize, parçaları dönmeler ve taşımalarla yeniden birleştirip ilk topla aynı büyüklükte iki top elde etmenize izin verir. Bu, Banach-Tarski paradoksudur ve parçalar hacmi olmayan kümelerdir. F3, seçim aksiyomunun iyi sıralama teoremiyle ve Zorn lemmasıyla denkliğini ispatlar.

::: pitfall pit:card-ch-open
Süreklilik hipotezi, akıllıca bir ispat bekleyen, olağan anlamda açık bir problem değildir. Olağan aksiyomların onu ispatlayamadığı da çürütemediği de bilinmektedir. Bu aksiyomlardan yapıldığı öne sürülen bir ispatta hata vardır.
:::

::: check chk:card-ch
1. Süreklilik hipotezi hangi iki büyüklükle ilgilidir?
2. Bu bölümün hangi sonucu seçim aksiyomunun zayıf bir biçimini kullandı, hangisi hiç seçim gerektirmedi?
:::
