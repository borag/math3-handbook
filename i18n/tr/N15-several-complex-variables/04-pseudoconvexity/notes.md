---
title: "Notlar"
source: content/N15-several-complex-variables/04-pseudoconvexity/notes.md
source_hash: "725ba375"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Her değişkene göre holomorf olan fonksiyonlar üzerine teorem Hartogs'un 1906 tarihli makalesindedir [@hartogs1906]. Sonraki adımlar için Noguchi'nin kronolojisini izliyoruz [@noguchi2018]. E. E. Levi 1910 ve 1911'de, sınırının iki türevi olan bölgeler üzerine yazdı ve onun adını taşıyan koşulu buldu [@levi1910]. Bu koşulun yeterli olup olmadığı sorusu Levi problemi oldu.

Oka 1941'de bir çözüm duyurdu ve $\mathbb{C}^2$ için tam makale 1942'de çıktı. Sınıra hiçbir koşul koymadı. Bu çalışmada, @def:plsh-psh tanımındaki fonksiyonları *fonctions pseudoconvexes* adıyla ortaya koydu. Aynı sıralarda Lelong onlara *fonctions plurisousharmoniques* dedi ve bu ad kaldı. Kronoloji, Oka'nın 1943'te yazdığı ve yayımlamadığı raporları da anlatır. Bunlar problemi bütün boyutlarda çözer. Bütün boyutlarda yayımlanmış ilk çözümler 1953'te Oka'nın, 1954'te Bremermann'ın ve Norguet'nindir.

@eq:plsh-kohn-nirenberg örneği 1973 yılındandır [@kohnnirenberg1973]. Kolář bu özelliği taşıyan model bölgeleri inceler [@kolar2007] ve @prop:plsh-narasimhan önermesini Narasimhan'ın bir lemması olarak verir. @exr:plsh-worm alıştırmasının solucan bölgesi Diederich ve Fornaess'in bir makalesindendir [@diederichfornaess1977a]. Pürüzsüz sınırlıdır ve sözde dışbükeydir. Ama büyük $\mu$ için kapanışı, pürüzsüz sınırlı daha büyük sözde dışbükey bölgelerin küçülen bir dizisinin kesişimi değildir. Krantz ve Peloso'nun derlemesi, onun üzerinde başka nelerin ters gidebileceğini anlatır [@krantzpeloso2007].

## Buradan nereye

Bölüm 5, $\bar\partial u = f$ denklemini sözde dışbükey bir bölge üzerinde, ağırlıklı uzaylarda çözer. Ağırlık @thm:plsh-exhaustion teoremindeki fonksiyondan kurulur ve Levi formu ana kestirimi verir. Bölüm 6, @thm:plsh-holomorphy teoreminin karşıtını çıkarır.

Bir sınırın Levi formu Kısım 6.7'de ve Bölüm 11'de geri döner; orada konu, holomorf fonksiyonların gerçek bir hiperyüzeye kısıtlamalarıdır. Hartogs lemması ve $-\log d_\Omega$ fonksiyonu, $\log \lvert f \rvert$ ile ve $-\infty$ değerini alan ağırlıklarla yapılan daha sonraki ispatlar için birer modeldir.

## Bağlantı: gerçek analizde alt harmonik fonksiyonlar

$\mathbb{R}^n$'de çember ortalamasının yerini bir küre üzerindeki ortalama alır ve $C^2$ sınıfından bir fonksiyon, Laplasyeni $\ge 0$ ise alt harmoniktir. N9 cildinde bu teori, Laplasyenli denklemler için, aynı maksimum ilkesiyle bulunur. G6 cildi Riemann yüzeyleri üzerinde alt harmonik fonksiyonları kullanır ve harmonik fonksiyonları, Perron yöntemiyle, supremumlar olarak bulur. $n \ge 2$ için $\mathbb{C}^n$ üzerindeki her çoklu alt harmonik fonksiyon $\mathbb{R}^{2n}$ üzerinde alt harmoniktir, çünkü Laplasyen, Levi matrisinin izinin 4 katıdır. Karşıtı yanlıştır: $2 \lvert z \rvert^2 - \lvert w \rvert^2$'yi alın. Büyük olan sınıf biholomorf dönüşümler altında değişmez değildir.

## Başka kitaplar

Hörmander'in [@hormander1990], Range'in [@range1986] ve Krantz'ın [@krantz2001] kitaplarında bu konu üzerine bölümler vardır ve Demailly'nin açık kitabı bununla başlar [@demailly2012]. Tüpler için Bochner'in daha güçlü bir teoremi vardır: bağlantılı bir $\omega$ açık kümesi üzerindeki tüpte holomorf olan her fonksiyon, $\omega$'nın dışbükey örtüsü üzerindeki tüpe genişler [@bochner1938]. Bu, @thm:plsh-tube içinde (2)'den (1)'e olan adımı hemen verir.

## Lean

Mathlib'de `UpperSemicontinuousOn`, `Real.circleAverage` çember ortalaması, `InnerProductSpace.HarmonicOnNhd` olarak harmonik fonksiyonlar, bunların ortalama değer özelliğiyle birlikte, ve dışbükey fonksiyonlar için `ConvexOn` vardır [@mathlib2026]. @eq:plsh-log-mean formülü orada, @exr:plsh-lean alıştırmasının kullandığı biçimdedir. Alt harmonik fonksiyonları, çoklu alt harmonik fonksiyonları, Levi formunu ya da sözde dışbükey bölgeleri orada bulamadık. İlk adım, alt harmonik bir fonksiyonun bu parçalarla tanımı ve @prop:plsh-subharmonic önermesinin 1. maddesinin ilk iddiası olurdu.
