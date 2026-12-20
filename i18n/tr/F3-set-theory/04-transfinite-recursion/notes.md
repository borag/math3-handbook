---
title: Notlar
source: content/F3-set-theory/04-transfinite-recursion/notes.md
source_hash: "d495b245"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sonlu ötesi yineleme, sonlu ötesi sayılardan önce başladı. Cantor, trigonometrik seriler üzerine 1872 tarihli makalesinde [@cantor1872], bir $P$ nokta kümesinin türev kümesi $P'$'yü, yani yığılma noktalarının kümesini ve onun $P^{(n)}$ yinelemelerini tanımladı. Nokta kümeleri üzerine makale dizisinin 1883 tarihli beşinci kısmında [@cantor1883], sonlu ötesi sayıları iki üretim ilkesiyle, ardıl ve limit ilkeleriyle ortaya koydu. Aynı makale mükemmel kümeleri adlandırır ve kapalı bir kümenin bir mükemmel küme ile bir sayılabilir kümenin birleşimi olduğu teoreminin ilk biçimini ifade eder. @exr:tfr-cantor-derived bu çizgiyi izler.

Hausdorff'un 1914 tarihli kitabı [@hausdorff1914], sonlu ötesi tümevarımı ve sonlu ötesi özyinelemeyi, ispatlarda ve tanımlarda kullanılacak çalışma ilkeleri olarak sundu. Friedrich Hartogs 1915'te [@hartogs1915] Zermelo'nun aksiyom sisteminde seçim aksiyomunu kullanmadan çalıştı. Her küme için, o kümenin içine bire bir dönüşümle gönderilemeyen bir iyi sıralı küme verdi ve herhangi iki kümenin karşılaştırılabilir olmasının iyi sıralama teoremini gerektirdiği sonucuna vardı. Kanamori, Hessenberg'in Hartogs'a iyi sıralamaların son dilim sistemleriyle nasıl tanımlanacağını gösterdiğini aktarır [@kanamori2012]. @exr:tfr-hartogs ispatı bu bölümün araçlarıyla verir.

John von Neumann, özyineleme teoremine 1928'de modern biçimini verdi [@vonneumann1928]. Değiştirme aksiyomunu kullanarak, her değeri öncekilerden veren bir kuralın, ordinaller üzerindeki bir fonksiyonu belirlediğini ispatladı. İspatı, @thm:tfr-recursion içindeki yaklaşımların yaptığı gibi, başlangıç dilimleri üzerinde tanımlı fonksiyonları birleştirir. Kanamori'nin değiştirme aksiyomu tarihi [@kanamori2012], ispatın limit aşamalarında değiştirme aksiyomuna ihtiyaç duyduğuna dikkat çeker, çünkü orada parçaların bir küme içinde toplanması gerekir.

Andrzej Mostowski, çöküş teoremini aritmetiğin karar verilemeyen bir önermesi üzerine 1949 tarihli bir makalenin 3. Teoremi olarak ispatladı [@mostowski1949]. Teorem, iyi temelli ve genişlemeli bir küme teorisi modelini geçişken bir modelle değiştirmek için standart araç oldu.

## Buradan nereye

Bölüm 5, ordinallerin toplamını, çarpımını ve kuvvetini, @ex:tfr-ordinal-sum içindeki gibi üç durumlu özyinelemeyle tanımlar. Bölüm 5'teki $\varepsilon$-sayıları, $\alpha \mapsto \omega^\alpha$ normal fonksiyonunun sabit noktalarıdır. Bölüm 6, $\alpha$ üzerinde bir özyinelemeyle $\omega_\alpha$ başlangıç ordinallerini kurmak için @exr:tfr-hartogs içindeki $h(X)$ ordinalini kullanır. Bölüm 7, @exr:tfr-descending içindeki bağımlı seçim aksiyomunu adlandırır ve Zorn lemmasını, her adımda bir seçim yapan sonlu ötesi bir özyinelemeyle ispatlar. Bölüm 9, kapalı sınırsız kümeler kurmak için normal fonksiyonların sabit noktalarını kullanır. Bölüm 10, @ex:tfr-stages içindeki $V_\alpha$ aşamalarını ve bir kümenin rankını, @prop:tfr-epsilon-well-founded içindeki geçişken kapanışla, $\in$ üzerinde özyineleme yoluyla tanımlar.

Lean'de `WellFounded.fix`, yapısal olmayan bir özyinelemeyle fonksiyon tanımlamanın yoludur ve Lean, böyle tanımların bir iyi temelli bağıntı sayesinde sona erdiğini kendisi ispatlar.

## Başka kitaplar

H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977], sonlu ötesi özyineleme teoremini iyi sıralamalar için yaklaşımlarla ispatlar ve çok sayıda alıştırma ekler. K. Kunen'in *Set Theory* kitabı [@kunen2011], küme benzeri iyi temelli bağıntılar üzerinde özyinelemeyi işler ve Mostowski çöküşünü bu biçimde ispatlar. T. Jech'in *Set Theory* kitabı [@jech2003], bu bölümün bütün sonuçlarını birkaç sayfada verir ve standart başvuru kaynağıdır.
