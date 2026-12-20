---
title: Notlar
source: content/N3-real-analysis/01-metric-spaces/notes.md
source_hash: "cd1c8d99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Soyut kümeler üzerindeki uzaklıklar, fonksiyonlar kalkülüsünden doğdu. Maurice Fréchet 1906 tarihli tezinde, noktaları fonksiyon ya da eğri olan kümeler için limit ve sürekliliği inceledi [@frechet1906]. Böyle bir kümede her iki nokta için bir $(x, y)$ sayısı verdi, buna écart dedi ve yalnızca @def:ms-metric-space içindeki üç kuralı istedi. Bu kümelere (E) sınıfları adını verdi ve doğru üzerindeki analizin büyük kısmının bunlarda da geçerli olduğunu ispatladı. Felix Hausdorff, 1914 tarihli kümeler teorisi kitabında bunlara metrik uzay adını verdi [@hausdorff1914]. Kitap, G1'in incelediği topolojik uzayları da tanımladı ve metrik uzayları standart bir nesne hâline getirdi.

Kelimeler arasındaki uzaklıklar mühendislikten geldi. Richard Hamming, Bell Telephone Laboratories'te çalışıyordu. Orada röleli bilgisayarlar, kontrollerin yakaladığı her hatada duruyordu. 1950'de bir hatayı yalnızca saptamakla kalmayıp düzelten kodları yayımladı [@hamming1950]. Makale iki kelime arasındaki uzaklığı, kelimelerin farklı olduğu yerlerin sayısıyla ölçer, @prop:ms-code-corrects içindeki gibi üçgen eşitsizliğini kullanır ve @thm:ms-packing-bound içindeki gibi ayrık yuvarları sayar. Vladimir Levenshtein 1965'te bit silmelerini ve eklemelerini düzelten ikili kodları inceledi ve bu tür düzenlemelerin en az sayısını bir uzaklık olarak kullandı [@levenshtein1966]. @alg:ms-edit-distance içindeki tablo, 1970 dolaylarında konuşma ve protein çalışmalarında birkaç grup tarafından bulundu. Robert Wagner ve Michael Fischer bunu 1974'te dizgilerin düzenleme uzaklığı için ifade ettiler [@wagner1974].

$p$-adik sayılar metrik uzaylardan önce geldi. Kurt Hensel 1897'de, bir rasyonel sayının bir $p$ asalının kuvvetleri cinsinden açılabileceğini yazdı. Bu, bir fonksiyonun bir noktanın yakınında kuvvet serisine açılmasına benzer [@hensel1897]. Bu bakışta @ex:ms-2-adic-series örneğindeki $1 + 2 + 4 + \cdots$ serisi yakınsar ve $p$-adik uzaklık iki açılımın birbirine ne kadar yakın olduğunu ölçer. Alexander Ostrowski 1916'da, olağan mutlak değerin ve $p$-adik mutlak değerlerin, bir kuvvet farkıyla, $\mathbb{Q}$ üzerindeki tek mutlak değerler olduğunu ispatladı [@ostrowski1916]; @exr:ms-ostrowski alıştırması onun ispatını izler. Kazimierz Kuratowski 1935'te, her metrik uzayın bir izometriyle sınırlı fonksiyonlar uzayının içine oturduğunu gösterdi [@kuratowski1935]. Bu, @exr:ms-kuratowski alıştırmasındaki sonuçtur.

## Buradan nereye

Bölüm 2, her metrik uzayda açık kümeleri, kapalı kümeleri ve limitleri tanımlamak için @sec:ms-balls kısmındaki yuvarları kullanır; @sec:ms-isometries kısmındaki bir konu da orada yeniden ele alınır: çarpanlarla karşılaştırılabilen metrikler aynı açık kümelere sahiptir. Bölüm 3, bu bölümdeki uzaylardan hangilerinin tam olduğunu sorar ve gerçek sayıları, olağan uzaklıkla $\mathbb{Q}$'nun tamlaması olarak yeniden kurar. Aynı kuruluş $p$-adik uzaklıkla yapılırsa $p$-adik sayıların $\mathbb{Q}_p$ cismi elde edilir. Bölüm 3 ayrıca $B(X)$'in tam olduğunu ispatlar. Bölüm 7, onun sürekli fonksiyonlardan oluşan $C(K)$ alt uzayını inceler. Orada düzgün uzaklık, düzgün yakınsaklığı bir metrik uzaydaki yakınsamaya çevirir. Kümeye uzaklık Bölüm 5'te yeniden karşımıza çıkar ve iki kapalı kümeyi ayıran sürekli fonksiyonlar kurmakta kullanılır. $\ell^p$ uzayları ve $L^1$ uzaklığı, Bölüm 13'teki Lebesgue integraline ve fonksiyonel analiz konulu N7'ye götürür. Hamming ve düzenleme uzaklıkları, kodlama teorisine ve dizgiler üzerindeki algoritmaların incelenmesine aittir.

## Başka kitaplar

[@rudin1976, Bölüm 2], metrik uzayları birkaç satırda tanımlar ve hemen açık kümelere ve kompaktlığa geçer. [@pugh2015, Bölüm 2], metrik uzaylara dair çok sayıda resim ve örnek ile iyi alıştırmalar içerir. [@tao2016b, Bölüm 1], her adımı özenle ispatlar ve ayrık metrik ilk örnekleri arasındadır. [@searcoid2006], pek çok örnekli, baştan sona metrik uzaylara ayrılmış bir kitaptır. [@gouvea1997, Bölüm 2 ve 3], biraz analiz bilen okurlar için $p$-adik sayıları tanıtır ve Ostrowski teoremini ispatlar. Mathlib bu bölümün sonuçlarını `MetricSpace` sınıfına sahip bir tip için `Metric.ball`, `Metric.diam`, `Metric.infDist`, `Isometry`, `hammingDist` ve `padicNorm` ile ifade eder [@mathlib2026].
