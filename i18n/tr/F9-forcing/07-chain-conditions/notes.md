---
title: Notlar
source: content/F9-forcing/07-chain-conditions/notes.md
source_hash: "1611dd91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Cohen, zorlama üzerine ilk makalelerinde sayılabilir zincir koşulunu kullandı [@cohen1963]. 1963'te Robert Solovay, $2^{\aleph_n}$ değerlerinden sonlu tanesini aynı yolla değiştirdi ve William Easton kısa süre sonra bunu bütün düzenli kardinaller için aynı anda yaptı [@kanamori2008; @easton1970]. Kısım 7.5'teki çarpımlar, onun çalışmasında ve Solovay'ın ölçülebilir gerçek sayı kümeleri üzerine makalesinde ana araçtır [@solovay1970]. Bu makale, erişilemez bir kardinalin altındaki bütün kardinallerin çökertilmesini kullanır; bu çökertme adını Azriel Lévy'den alır.

Edward Marczewski, topolojik uzayların çarpımlarının Bronisław Knaster'in adını taşıyan özelliği koruduğunu ispatladı [@marczewski1947]. Aynı soruyu sayılabilir zincir koşulu için sordu. Đuro Kurepa, bir Suslin doğrusunun karesinin bu koşulu sağlamadığını gösterdi. Daha sonraki bir derleme bu hikâyeyi anlatır [@rinot2014]. Paul Erdős ve Alfred Tarski, 1943'te antizincirlerin olası büyüklüklerini inceledi [@erdostarski1943]. Çok sayıda dalı olan ağaçlar adını Kurepa'dan alır ve bu ağaçların bulunmadığı modeli Jack Silver buldu [@silver1971a].

James Baumgartner, Leo Harrington ve Eugene Kleinberg, iki sayfalık bir makalede durağan bir kümenin içine bir club ekledi [@baumgartnerharringtonkleinberg1976]. Saharon Shelah has zorlamayı ortaya koydu ve kitabı [@shelah1998] bu konunun hâlâ ana kaynağıdır. Matthew Foreman, Menachem Magidor ve Shelah, $\omega_1$'in durağan alt kümelerini koruyan bütün kısmi sıralı kümelerin oluşturduğu daha geniş sınıfı inceledi [@foremanmagidorshelah1988].

## Buradan nereye

Bölüm 8, $2^\kappa$ değerlerini birçok düzenli kardinalde aynı anda değiştirir. Kısmi sıralı kümeyi her kardinalde ayırmak için @thm:pcar-product kullanılır: yukarıda kapalı bir parça, aşağıda zincir koşulu olan bir parça. Kısım 9.4, Martin aksiyomu altında Knaster özelliğine geri döner ve Bölüm 9 has zorlama aksiyomunu da ifade eder. Kısım 11.8, her gerçek sayı kümesinin ölçülebilir olduğu bir model kurmak için erişilemez bir kardinalin $\omega_1$'e Lévy çökertmesini kullanır.

## Başka kitaplar

[@kunen2011, Kısım III.6, IV.7, V.1 ve V.7] kitabı, bu bölümün ana teoremlerini aynı kabullerle içerir. [@jech2003, Bölüm 15 ve 31] kitabı zincir koşullarını, çarpımları, Lévy çökertmesini ve has zorlamayı ele alır. Orada “$\kappa$-kapalı”, uzunluğu $\kappa$ olan dizilere de izin verir. Bizim sözcüklerimizle, o kitabın $\kappa$-kapalı bir kısmi sıralı kümesi $\kappa^+$-kapalıdır.

Mathlib'de, küçük kümelerin birleşimleri hakkında @thm:pcar-cc ispatında kullanılan olgular vardır, örneğin `Set.countable_iUnion`; ayrıca $\omega_1$ ordinali `Ordinal.omega 1` olarak bulunur [@mathlib2026]. ZFC'nin bir modeli üzerinde zorlama orada yoktur.
