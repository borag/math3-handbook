---
title: Notlar
source: content/F1-proofs/05-functions/notes.md
source_hash: "5dfc4dd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

“Fonksiyon” sözcüğü Gottfried Wilhelm Leibniz'den gelir. Leibniz bu sözcüğü 1673'ten başlayarak bir eğriyle bağlantılı uzunluklar, örneğin eğrinin teğetleri için kullandı. Johann Bernoulli ve Leonhard Euler onu formüller için bir sözcüğe dönüştürdü. Euler, 1748 tarihli analiz kitabında, değişken bir niceliğin fonksiyonunu, değişkenden ve sabitlerden oluşan bir analitik ifade olarak tanımladı. Titreşen tel üzerine bir tartışma, daha geniş bir bakışı zorunlu kıldı. Çekilmiş bir telin biçiminde bir köşe vardır ve o dönemin hiçbir tek formülü bunu tanımlamıyordu. Joseph Fourier 1822'de, böyle her biçimin sinüslerin ve kosinüslerin bir toplamı olduğunu ileri sürdü. Bu, “formül” ile “eğri” arasındaki eski sınırı belirsiz hâle getirdi.

1837'de Peter Gustav Lejeune Dirichlet modern fikri sözcüklerle yazdı. Ona göre, bir aralıktaki her $x$ değerine tek bir $y$ değeri karşılık geliyorsa $y$, $x$'in bir fonksiyonudur. Bu karşılığı bir formülün mü yoksa başka bir kuralın mı verdiği önemli değildir. Rasyonel sayılarda bir değere, irrasyonel sayılarda başka bir değere eşit olan fonksiyon örneğinin çizebileceğiniz bir grafiği yoktur. Israel Kleiner bu hikâyeyi kısa bir derlemede anlatır [@kleiner1989]. Yirminci yüzyılın başında, küme kuramıyla birlikte kural, bir ikililer kümesi oldu. İkililer kümesi, bugün kümeler üzerine yazılmış kitapların çoğunda tanımdır [@halmos1960, Kısım 8].

“Bire bir”, “örten” ve “bire bir örten” için kullanılan “injective”, “surjective” ve “bijective” sözcükleri daha gençtir. Bu sözcükler, Nicolas Bourbaki adı altında yazan Fransız matematikçi grubundan gelir ve 1950 dolaylarında Bourbaki'nin küme kuramı cildinde görünür. Onlardan önce kitaplar “one-to-one” fonksiyonlardan ve bir kümenin “üzerine” fonksiyonlardan söz ediyordu ve bu sözcükler hâlâ yaygındır. Bileşke için $g \circ f$ gösterimi ve birim fonksiyon için $\operatorname{id}_A$ gösterimi de yirminci yüzyılda standart oldu.

@exr:fun-right-inverse-choice alıştırmasında bir sağ ters kuran seçim aksiyomu 1904'te Ernst Zermelo tarafından ifade edildi. Bu aksiyom uzun bir tartışmaya yol açtı, çünkü bir fonksiyonun, onu tanımlayan bir kural olmadan var olduğunu ileri sürer. Kurt Gödel 1938'de, Paul Cohen 1963'te, kümelerin olağan aksiyomlarının onu ne ispatladığını ne de çürüttüğünü gösterdi.

## Buradan nereye

Fonksiyonlar sonraki her bölümde vardır. Bölüm 6 bağıntıları ele alır, fonksiyonlar onların özel bir durumudur. Bölüm 6 ayrıca sınıflar kümeleri üzerinde fonksiyonlar kurar ve burada “kural iyi tanımlanmış mı?” sorusu geri döner. Bölüm 7 dizileri özyinelemeyle tanımlar ve bir özyinelemeli kuralın tek bir fonksiyon verdiğini ispatlar. Bölüm 10 sonsuz kümeleri bire bir fonksiyonlar ve bire bir örten fonksiyonlarla karşılaştırır. $\mathbb{N}$ ile $\mathbb{Q}$ arasında bire bir örten fonksiyonlar olduğunu, $\mathbb{N}$ ile $\mathbb{R}$ arasında ise olmadığını ispatlar. Doğrusal cebir cildinde doğrusal dönüşümler, toplamayı ve ölçeklemeyi koruyan fonksiyonlardır ve bu bölümün soruları çekirdek ve görüntü hakkında sorulara dönüşür. Analizde sürekli fonksiyonlar ve ters fonksiyon teoremi, @sec:inverse-functions konusunu gerçek değişkenli fonksiyonlara genişletir.

## Başka kitaplar

Velleman'ın “How to Prove It” kitabı fonksiyonları Bölüm 5'te ele alır ve görüntüler, ters görüntüler ve tersler üzerine çok sayıda alıştırma içerir [@velleman2019]. Hammack'in ücretsiz “Book of Proof” kitabı aynı konuyu Bölüm 12'de, kısa kısımlarla ve çok sayıda çizimle işler [@hammack2018]. Halmos'un “Naive Set Theory” kitabı fonksiyonları kümelerin aksiyomlarından birkaç sayfada kurar ve klasik kısa anlatımdır [@halmos1960]. Lean için Mathlib'in `Mathlib/Logic/Function/Basic.lean` ve `Mathlib/Data/Set/Image.lean` dosyaları @sec:functions-in-lean kısmındaki lemmaları barındırır [@mathlib2026]. IMO Compendium [@djukic2006] gibi olimpiyat matematiği problem kitapları, @exr:fun-imo-1987 gibi fonksiyonel denklemler üzerine çok sayıda problem içerir.
