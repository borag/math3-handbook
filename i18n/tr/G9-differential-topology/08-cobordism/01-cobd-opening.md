---
title: Bir pantolon
source: content/G9-differential-topology/08-cobordism/01-cobd-opening.md
source_hash: "d4f47098"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:cobd-opening içindeki $M$ çemberi ile $M'$'nün iki çemberi farklı manifoldlardır ve hiçbir homotopi denkliği onları birbirine bağlamaz. Ama $W$ yüzeyi birinden öbürüne götürür. Aynı boyutlu iki kapalı manifold birlikte kompakt bir manifoldun sınırı ise bunlara *kobordant* deriz. Bu bağıntı ne kadarını unutur, neyi korur?

## Neyi unutur

Pantolonun gösterdiği gibi, bileşenlerin sayısını unutur. Temel grubu da unutur. Bir simidi, onu ayırmayan bir çember boyunca kesin ve iki deliği disklerle kapatın. Sonuç bir küredir. Bunu yavaşça yaparsak simit ile küre, kompakt bir 3-manifoldun iki ucu olur. Bunu görmek için, sınırı simit olan kulplu yuvarı alın ve içinden küçük bir açık yuvar çıkarın.

Çemberin orada olduğunu bile unutur. Bir çember bir diskin sınırıdır. Demek ki bir çember, hiç noktası olmayan boş manifolda kobordanttır. Aynısı her küre için ve kompakt bir manifoldun sınırı olan her kapalı manifold için geçerlidir.

## Neyi korur

Tek bir nokta kompakt bir 1-manifoldun sınırı değildir, çünkü her kompakt 1-manifoldun sınır noktalarının sayısı çifttir (@prop:pou-one-manifolds). Demek ki bir nokta ile hiç nokta olmaması kobordant değildir. Bu, Bölüm 3'teki mod 2 sayımdır. Her noktaya bir işaret konunca Bölüm 4'teki sayım bir tam sayı olarak korunur.

Boyut 2'de ilk örnek projektif düzlemdir. Bu düzlem kompakt bir 3-manifoldun sınırı değildir: @thm:hndl-duality sonrasında gördüğümüz gibi bir sınırın [[euler-characteristic-of-manifold|Euler karakteristiği]] çifttir ve $\chi(\mathbb{R}P^2) = 1$'dir. Boyut 4'te $\mathbb{C}P^2$ düzlemi de bir sınır değildir. Boyutu $4k$ olan kapalı yönlendirilmiş bir manifoldun ikinci bir sayısı, kesişim formunun imzası vardır. Bu sayının her sınır için $0$ olduğunu göreceğiz.

Demek ki bağıntı kabadır, ama bütün manifoldları eşit kılmaz. Kazancımız, onunla hesap yapabilmemizdir, çünkü her boyuttaki sınıflar değişmeli bir grup oluşturur. Yönlendirmeleri unutursak bu gruplar sonludur ve hepsi bilinmektedir.

## Onu kullanmanın iki yolu

Böyle kaba bir bağıntıyı incelemenin iki nedeni vardır. Birincisi değişmezlere bakar. Toplamsal olan ve kobordizm altında değişmeyen bir sayının yalnızca grubun üreteçleri üzerinde hesaplanması gerekir. Hirzebruch imza teoremini bu yolla ispatladı ve Bölüm 10'da bu teoreme boyut 8'de ihtiyaç duyulur.

İkinci neden bir çeviridir. Bir küreye giden dönüşümlerin homotopi sınıfları, çatılı altmanifoldların kobordizm sınıflarıdır (Kısım 8.4). Thom bunu öbür yönde okudu ve kobordizm gruplarını, özel bir uzaya giden dönüşümlerin homotopi sınıflarından hesapladı (Kısım 8.5).

::: check chk:cobd-opening
1. Sınırının üstte iki, altta iki çemberi olan kompakt bir yüzey betimleyin. Bu yüzeyin iki bileşeni olabilir mi? Yüzey bağlantılı olabilir mi?
2. Üç nokta ile bir nokta kobordanttır. Bunu gösteren kompakt bir 1-manifold çizin. Kaç bileşeni vardır?
3. Möbius şeridi neden iki çember arasında bir kobordizm değildir? Hangi kapalı 1-manifoldlar arasında bir kobordizmdir?
:::
