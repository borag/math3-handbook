---
title: "Alıştırmalar"
source: content/C7-combinatorial-optimization/05-weighted-matchings/exercises.md
source_hash: "be92ec2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wmat-two-assignments {level=1}
a, b, c işleri için üç kişinin 2, 3, 5 saate (1 numaralı kişi), 1, 2, 4 saate (2 numaralı kişi) ve 4, 6, 2 saate (3 numaralı kişi) ihtiyacı var. Macar yöntemini çalıştırın. Sonra elinizdeki fiyatlarla bütün en ucuz atamaları bulun.
:::

::: exercise exr:wmat-four-towns {level=1}
Haritanın yalnızca A, B, C ve D kasabalarını uzaklıklarıyla birlikte alın. Bir en ucuz eşleştirme ve onu ispatlayan çemberler bulun. Aynısını A, B, E ve H için yapın.
:::

::: exercise exr:wmat-blocks {level=1}
Küçük bir mahallenin sokakları $2 \times 3$ kare bloktan oluşan bir ızgaradır. Bir bloğun her kenarı, uzunluğu 1 olan bir sokaktır; bu yüzden 17 sokak ve 12 kavşak vardır. Postacının en kısa yürüyüşü ne kadar uzundur? Daha kısa olmadığını ispatlayın.
:::

::: exercise exr:wmat-no-join {level=1}
$G$'nin köşeleri $a, b, c, d$, iki ayrıtı da $ab$ ve $cd$ olsun. $\lvert T \rvert$ çift olmasına karşın $T = \{a, c\}$ için $T$-birleşimi olmadığını gösterin. Hangi $T$ kümeleri için $T$-birleşimi vardır ve kaç tanedir?
:::

::: exercise exr:wmat-price-change {level=2}
1. Macar yöntemindeki fiyat değişiminin, ağaçtaki her $ij$ çifti için $u_i + v_j$ toplamını koruduğunu gösterin.
2. Bütün fiyatların toplamı bir turda ne kadar değişir? En küçük maliyeti ve her satırın en küçük elemanını biliyorsanız bir çalıştırmanın bütün $\varepsilon$ sayılarının toplamı nedir? Cevabınızı Kısım 5.2'nin tablosuyla kontrol edin.
:::

::: exercise exr:wmat-bottleneck {level=2}
$i$ kişisi $j$ işini $s_{ij}$ kalitesiyle yapıyor. *En küçük* kalitesi olabildiğince büyük olan bir atama arıyoruz. Böyle bir atamayı, iki parçalı bir çizgede yapılan $O(\log n)$ en büyük eşleme aramasıyla bulun.
:::

::: exercise exr:wmat-greedy-half {level=2}
Hiçbir ağırlık negatif olmasın. Açgözlü yöntem, daha önce alınan ayrıtlarla ortak köşesi olmayan en ağır ayrıtı, böyle bir ayrıt olduğu sürece alır. Eşlemesinin ağırlığının en az en büyük ağırlığın yarısı kadar olduğunu gösterin. $\frac12$'den büyük hiçbir çarpanın doğru olmadığını gösterin.
:::

::: exercise exr:wmat-concave {level=2}
$f(k)$, tam olarak $k$ ayrıtı olan bir eşlemenin en büyük ağırlığı olsun. $k + 1$ ayrıtlı bir eşleme varsa $f(k-1) + f(k+1) \le 2 f(k)$ olduğunu gösterin. Çizgenin iki parçalı olması önemli midir?
:::

::: exercise exr:wmat-undirected-path {level=2}
Yönsüz bir çizgenin maliyeti negatif olan ayrıtları var, ama maliyeti negatif olan döngüsü yok. $s \ne t$ aynı bileşende olsun. Her en ucuz $\{s, t\}$-birleşiminin $s$'den $t$'ye giden bir en ucuz yol içerdiğini gösterin. Onu nasıl hesaplarsınız?
:::

::: exercise exr:wmat-join-exists {level=2}
$G$'nin ancak ve ancak $G$'nin her bileşeninde $T$'nin çift sayıda köşesi varsa bir $T$-birleşimi olduğunu gösterin. Bir ağacın en çok bir $T$-birleşimi olduğunu gösterin ve bu birleşimin ayrıtlarını betimleyin.
:::

::: exercise exr:wmat-directed-postman {level=2}
Bir kasabanın bütün sokakları tek yönlüdür ve her kavşaktan her başka kavşağa gidilebilir. Hiçbir uzunluk negatif değildir. Her sokağı en az bir kez kullanan bir en kısa kapalı yürüyüşün bir atama problemiyle bulunabileceğini gösterin. Böyle bir yürüyüş bir sokağı üç kez kullanabilir mi?
:::

::: exercise exr:wmat-town-cover {level=2}
@prop:wmat-edge-cover önermesini kullanarak haritanın sekiz kasabasıyla bir en ucuz ayrıt örtüsünü bulun. Onu @ex:wmat-towns ile karşılaştırın.
:::

::: exercise exr:wmat-laminar {level=3}
1. $G$, $1, \dots, 6$ üzerindeki tam çizge olsun. Bir ayrıtın maliyeti, $\{1,2,3\}$ ve $\{3,4,5\}$ kümelerinden, onun tam olarak bir ucunu içerenlerin sayısıdır. Bu iki kümenin değişkenlerinin pozitif olduğu bir optimal dual çözüm bulun.
2. $G$, mükemmel eşlemesi olan herhangi bir çizge olsun. Şu özelliği olan bir optimal dual çözümün var olduğunu gösterin: $y_S > 0$ olan iki kümeden biri öbürünü içerir ya da ikisinin ortak köşesi yoktur. Algoritmayı kullanmayın. Hepsi sabit bir köşeyi dışarıda bırakan kümeler seçin ve sonra $\sum_S y_S \lvert S \rvert \lvert V \setminus S \rvert$ toplamını olabildiğince küçük yapın.
:::

::: exercise exr:wmat-negative-join {level=3}
Maliyetler her işaretten olabilir.

1. @eq:wmat-join-negative eşitliğini ve metindeki yöntemin bir en ucuz $T$-birleşimi bulduğunu ispatlayın.
2. Bir $J$ $T$-birleşiminin, ancak ve ancak her $C$ döngüsü için $c(C \cap J) \le c(C \setminus J)$ ise en ucuz olduğunu gösterin.
:::

::: exercise exr:wmat-triangle-inequality {level=3}
$G$, köşe sayısı $n \ge 4$ çift olan ve maliyetleri bütün $u, v, w$ için $c_{uv} \le c_{uw} + c_{wv}$ koşulunu sağlayan bir tam çizge olsun. Hiçbir maliyetin negatif olmadığını gösterin. Sonra @alg:wmat-weighted-blossom algoritmasının hiçbir $y_v$ değişkenini negatif yapmadığını gösterin. Demek ki alışılmış anlamdaki çemberler ve hendekler yeter.
:::

::: exercise exr:wmat-planar-cut {level=4 source=hadlock1975}
$G = (V, E)$, $w$ ağırlıklarının işareti ne olursa olsun, bağlantılı bir düzlem çizgesi olsun. Bir kesim, $U \subseteq V$ olmak üzere bir $\delta(U)$ kümesidir. $G^*$ dual çizgesinde köşeler $G$'nin yüzleridir ve $G$'nin her $e$ ayrıtı, iki yanındaki yüzler arasında bir $e^*$ ayrıtı verir. İki yanı aynı yüzse bu bir ilmektir.

1. $F \subseteq E$ kümesinin, ancak ve ancak $G$'nin her döngüsünün $F$'de çift sayıda ayrıtı varsa bir kesim olduğunu gösterin.
2. Bunun, ancak ve ancak $\{ e^* : e \in F \}$ kümesinin her yüzdeki derecesi çiftse geçerli olduğunu gösterin; burada bir ilmek iki kez sayılır.
3. $T$, $G^*$'da derecesi tek sayı olan yüzlerin kümesi olsun. $\max_U w(\delta(U)) = w(E) - \min \{ w(J) : J^* \text{ bir } T\text{-birleşimi, çizge: } G^* \}$ olduğunu gösterin. Demek ki ağırlığı en büyük olan bir kesim polinom zamanda bulunabilir.
4. Haritada toplam uzunluğu en büyük olan bir kesim bulun.
:::

::: exercise exr:wmat-thirty-points {level=2 compute=true}
Kenarı 1000 olan bir karede 30 rastgele nokta seçin ve tam sayılara yukarı yuvarlanmış uzaklıkları maliyet olarak kullanın. Bir en ucuz mükemmel eşleme ve bir optimal dual çözüm bulun ve ikisini de kontrol edin. Kaç hendek var? Noktaları çemberleri ve hendekleriyle çizin. Testleri başka noktalarla yapın ve en küçük yarıçapa bakın.
:::

::: exercise exr:wmat-lean-duality {level=3 lean=true}
Sonlu bir $V$ kümesi üzerinde bir mükemmel eşleme, her $v$ için $f(f(v)) = v$ ve $f(v) \ne v$ olan bir $f : V \to V$ dönüşümüdür. $y_v$ sayıları ve eleman sayısı tek olan bazı $S$ kümeleri için $z_S \ge 0$ sayıları, eşlemenin her ayrıtı için @eq:wmat-dual kısıtını sağlasın. Lean'de $2\bigl(\sum_v y_v + \sum_S z_S\bigr) \le \sum_v c(v, f(v))$ olduğunu ispatlayın.
:::

## Konuşalım

- *Öğretin.* Kâğıda, her yanda üçü birbirine yakın olmak üzere altı nokta çizin. Bir arkadaşınız, en iyi eşleştirmeyi ispatlayan çemberler arasın. Sonra hendeği gösterin.
- Fiyatlar, çemberler ve hendeklerin hepsi sertifikadır. Hayatınızın hangi durumlarında bir cevapla birlikte böyle bir ispatınız olsun isterdiniz?
- Macar yöntemi bütün saatleri eşit sayar. Bütün uzun işleri bir kişinin alması haksızlıksa neyi değiştirirdiniz?
- Proje: Evinizin yakınındaki sokakların bir haritasını alın. Tek sayıda sokağı olan kavşakları bulun ve bütün sokaklardan geçen bir en kısa yürüyüş planlayın.
