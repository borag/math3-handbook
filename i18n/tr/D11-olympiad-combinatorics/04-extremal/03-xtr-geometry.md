---
title: Geometride ekstremal nesneler
source: content/D11-olympiad-combinatorics/04-extremal/03-xtr-geometry.md
source_hash: "97b39413"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde sonlu bir nokta kümesi, sonlu sayıda ikili, üçgen ve doğru verir. Bu yüzden en yakın nokta çifti, alanı en büyük üçgen, en alçak nokta ve en soldaki nokta vardır. Bunların her biri ekstremal ilkenin 1. adımı için bir adaydır. Bu kısım en yakın çifti iki kez kullanır: önce bir bulmacada, sonra bölüm girişindeki teoremde.

## En yakın çift

::: example ex:xtr-pie (Pasta savaşı)
Bir tarlada tek sayıda insan duruyor ve herhangi iki kişi arasındaki uzaklıkların hepsi birbirinden farklı. Bir işaretle her kişi, kendine en yakın kişiye bir pasta atıyor. En az bir kişinin pastayla vurulmadığını gösterin.
:::

Bunu, tek sayı olan insan sayısı $n$ üzerinden tümevarımla ispatlarız. $n = 1$ için kimse pasta atmaz ve tarladaki tek kişi kuru kalır. $n \ge 3$ olsun ve $A$ ile $B$, bütün uzaklıkların en küçüğünde duran en yakın çift olsun. O zaman $B$, $A$'ya en yakındır ve $A$ da $B$'ye en yakındır. Bu yüzden $A$ ve $B$ birbirine pasta atar. İki durum vardır.

- Başka biri $A$'ya ya da $B$'ye pasta atar. O zaman $A$ ve $B$ birlikte $n$ pastadan en az üçünü alır, diğer $n - 2$ kişi en çok $n - 3$ pasta alır. Yani onlardan biri vurulmaz.
- Başka hiç kimse $A$'ya ya da $B$'ye pasta atmaz. O zaman diğer $n - 2$ kişi kendi aralarında atar ve her biri küçük grubun en yakın kişisine atar. $n - 2$ tek sayı olduğu için tümevarım hipotezi, küçük grupta vurulmayan bir kişi verir.

@fig:xtr-closest-pair yedi kişiyi gösteriyor. En yakın çift birbirine atıyor ve üç kişi kuru kalıyor.

::: figure fig:xtr-closest-pair {fig=d11-xtr-closest-pair}
Tarlada yedi kişi, bütün uzaklıklar farklı. Her ok bir kişiden ona en yakın kişiye gider. Sol altta duran en yakın çift birbirine atar. Üç içi boş nokta pasta almaz.
:::

En yakın çift doğru nesneydi, çünkü tarlanın geri kalanının bozamayacağı bir çifttir. İkisi, diğerleri ne yaparsa yapsın, birbirinin hedefidir ve problem iki kişi küçülür.

## İki noktadan geçen doğrular

Bir $P$ noktası ve bir $\ell$ doğrusu için $d(P, \ell)$ uzaklığı, $P$'den $\ell$ üzerindeki noktalara olan uzaklıkların en küçüğüdür. Bu uzaklık, $P$'den $\ell$'ye inen dikmenin ayağı $Q$'da elde edilir ve yalnızca $P$ noktası $\ell$ üzerindeyse $0$'dır. Sonlu bir $S$ nokta kümesi için, $S$'nin en az iki noktasını içeren bir doğruya $S$'nin doğrusu denir. $S$'nin tam olarak iki noktasını içeren bir $S$ doğrusuna sıradan doğru denir.

::: theorem thm:xtr-sylvester-gallai (Sylvester-Gallai teoremi)
$S$, düzlemde hepsi aynı doğru üzerinde olmayan sonlu bir nokta kümesi olsun. O zaman $S$'nin bir sıradan doğrusu vardır.
:::

İspattan önce bazı yanlış başlangıçlara bakalım. En yakın nokta çifti işe yaramaz: ondan geçen doğru, daha uzakta üçüncü bir nokta içerebilir. $S$'nin en az sayıda noktasını içeren bir doğrusu istediğimiz şeydir, ama en az sayının 2 olduğunu bize hiçbir şey söylemez. Kelly'nin seçimi bir noktayı bir doğruya göre ölçer. $\ell$ bir $S$ doğrusu ve $P$ de $S$'nin $\ell$ üzerinde olmayan bir noktası olacak biçimdeki bütün $(P, \ell)$ ikililerine bakın. Noktaların hepsi aynı doğru üzerinde olmadığı için en az bir böyle ikili vardır ve bunlar sonlu sayıdadır. $d(P, \ell)$ uzaklığı en küçük olan bir ikiliyi seçin. @fig:xtr-opening içinde bu ikili, ağırlık merkezi ile iki orta noktadan geçen doğrudur ve uzaklık $\frac56$'dır.

::: proof
$(P, \ell)$, bütün bu ikililer arasında uzaklığı en küçük olan ikili olsun ve $Q$, $P$'den $\ell$'ye inen dikmenin ayağı olsun. $\ell$ doğrusunun $S$'nin en az üç noktasını içerdiğini varsayalım. $Q$ noktası $\ell$'yi iki kapalı yarı doğruya ayırır ve üç noktanın her biri bunlardan birinde yer alır, dolayısıyla iki nokta aynı yarı doğrudadır. Bunlara $A$ ve $B$ diyelim ve $B$, $Q$'ya daha yakın olsun; $B = Q$ olması da mümkündür. $m$, $P$ ile $A$'dan geçen doğru olsun. Bu doğru bir $S$ doğrusudur ve $B$ onun üzerinde değildir, çünkü $m$, $\ell$ ile yalnızca $A$'da kesişir.

$Q$'dan $A$'ya giden doğru parçasının noktaları, uzaklığın 0 olduğu $A$'ya doğru ilerledikçe $m$ doğrusuna yaklaşır. Böylece $d(B, m) \le d(Q, m)$ olur. $PQA$ üçgeninin $Q$'da bir dik açısı vardır ve $d(Q, m)$, bu üçgenin $PA$ kenarına ait yüksekliğidir. Üçgenin alanının iki katı $|PQ| \cdot |QA| = |PA| \cdot d(Q, m)$ olduğundan şunu buluruz:
$$ d(Q, m) = |PQ| \cdot \frac{|QA|}{|PA|} < |PQ| , $$
Buradaki eşitsizlik $|QA| < |PA|$ olmasından gelir. Sonuç olarak $d(B, m) < |PQ| = d(P, \ell)$ olur ve $(B, m)$ ikilisi $(P, \ell)$ ikilisinden daha yakındır. Bu, $(P, \ell)$ seçimiyle çelişir. Demek ki $\ell$ doğrusu $S$'nin tam olarak iki noktasını içerir.
:::

@fig:xtr-kelly ispatın iki durumunu da çiziyor. Solda $B$, $Q$ ile $A$ arasında kesin olarak yer alıyor; sağda $B$, ayak $Q$'dur. İkisinde de $B$'den $m$'ye giden kısa kalın doğru parçası $PQ$'dan kısadır.

::: figure fig:xtr-kelly {fig=d11-xtr-kelly}
Kelly ispatının adımı. Solda: $\ell$ doğrusu $C$, $B$, $A$ olmak üzere üç nokta içeriyor ve $B$, ayak $Q$ ile $A$ arasında. Sağda: $B$, ayak $Q$'dur. İki panelde de $B$'den $m = PA$ doğrusuna olan uzaklık $|PQ|$'dan küçüktür.
:::

İspat gerçek düzlemin iki olgusunu kullandı: uzaklık ve bir doğru üzerindeki noktaların sırası. İkinci olgu, $Q$'nun bir yanında iki nokta bulmamızı sağladı. İkisi de gereklidir. Karmaşık sayılar düzleminde dokuz nokta vardır ve bunlardan ikisinden geçen her doğru bir üçüncüsünü de içerir, @exr:xtr-hesse. Yani teorem gerçek sayılara ait bir olgudur ve hiçbir ispat gerçek sayılardan kaçamaz.

Teoremin de Bruijn ve Erdős'e ait bir sayma biçimi vardır. Hepsi aynı doğru üzerinde olmayan $n \ge 3$ noktalı bir küme en az $n$ doğru belirler. İspat tümevarımladır ve adım, bir sıradan doğrunun bir noktasını kaldırır, @exr:xtr-de-bruijn-erdos.

## Başka ekstremal seçimler

Alanı en büyük üçgen, alanlarla ilgili birçok soru için doğru nesnedir, @exr:xtr-area-four içindeki gibi. Bir kümenin en alçak noktası ya da en soldaki noktası, kümeyi içeren en küçük dışbükey çokgenin sınırı üzerindedir. Bu noktadan bakınca diğer bütün noktalar bir yarı düzlemde yer alır, bu yüzden @exr:xtr-polygon içindeki gibi açıya göre sıralanabilir.

::: check chk:xtr-geometry
1. Uzun ince bir dikdörtgenin köşelerinde dört kişi varken bütün uzaklıklar farklı değildir. İnsanları biraz kaydırarak uzaklıkları farklı yapın ve herkesin vurulabildiğini kontrol edin.
2. Bir karenin dört köşesi ile merkezinden oluşan kümenin sıradan doğrularını bulun.
3. @thm:xtr-sylvester-gallai ispatında $(B, m)$ neden seçimin yapıldığı ikililerden biridir?
:::
