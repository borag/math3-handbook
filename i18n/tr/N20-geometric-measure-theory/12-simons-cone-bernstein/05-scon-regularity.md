---
title: Düzgünlük teoremi
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/05-scon-regularity.md
source_hash: "7ddfb4a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin ana teoremine geliyoruz. Bölüm 11'in iki sonucu, bütün en küçükleyenlerin düzgünlüğünü koniler hakkında bir soruya indirger. Kısım 12.4 bu soruyu cevaplar.

Bölüm 11'deki konileri hatırlayın. $\mathbb{R}^k$ içinde bir *tekil en küçükleyen koni*, $\mathbb{R}^k$ içinde çevreyi en küçükleyen, tepe noktası $0$ olan bir koni olan ve $0 \in \operatorname{sing} C$ koşulunu sağlayan bir $C$ kümesidir.

::: proposition prop:scon-no-cone (Sekizinci boyutun altında tekil koni yoktur) {lean="none: Mathlib has no sets of finite perimeter"}
$2 \le k \le 7$ için $\mathbb{R}^k$ içinde tekil en küçükleyen koni yoktur.
:::

::: proof
Böyle bir koninin var olduğunu varsayalım ve $k$, bir $C$ tekil en küçükleyen konisinin bulunduğu en küçük boyut olsun. @prop:mnsr-cones-low gereğince $k \ge 4$ olur.

*Tepe noktasından başka tekil nokta yoktur.* $2 \le j < k$ olan hiçbir $\mathbb{R}^j$ içinde tekil en küçükleyen koni yoktur. Bu yüzden @thm:mnsr-dimension-reduction, $N = k$ ile $\mathbb{R}^k$ içindeki $C$ en küçükleyenine uygulanır: $\operatorname{sing} C$ kümesi ayrıktır. Bu küme aynı zamanda bir konidir. Bir $x \ne 0$ noktası içerseydi $x$'ten geçen ışını da içerirdi ve bu ışın ayrık değildir. Demek ki $\operatorname{sing} C = \{0\}$ olur.

*Geri kalanı düzdür.* $M = \operatorname{reg} C$, yani $C$'nin sınırının $0$ dışında kalan kısmı olsun. Bu küme boş değildir, çünkü aksi hâlde $1_C$ hemen her yerde sabit olurdu ve sınır boş olurdu. $\Sigma = M \cap S^{k-1}$ kümesi kompakttır. $M$'nin bir $x$ noktasındaki normali $x$'e ortogonaldir, bu yüzden $\Sigma$ kürenin pürüzsüz bir hiperyüzeyidir ve $M$ onun üzerindeki konidir. @prop:scon-minimizer-stable gereğince $M$ kararlı bir minimal hiperyüzeydir. $4 \le k \le 7$ olduğundan @thm:scon-stable-cones, bir $P$ hiperdüzlemi ile $M = P \setminus \{0\}$ eşitliğini verir.

*Çelişki.* $C$'nin sınırı $P$'dir. $P$'nin iki açık tarafının her birinde $1_C$ fonksiyonu hemen her yerde sabittir. Bu iki sabit farklıdır, çünkü aksi hâlde sınır boş olurdu. Demek ki $C$, bir sıfır kümesi farkıyla, bir yarı uzaydır ve $0$ regüler bir noktadır. Bu, $0 \in \operatorname{sing} C$ ile çelişir.
:::

::: theorem thm:scon-regularity (Çevreyi en küçükleyen kümelerin düzgünlüğü) {lean="none: Mathlib has no sets of finite perimeter"}
$n \ge 2$ olsun ve $E$, bir $U \subset \mathbb{R}^n$ açık kümesinde çevreyi en küçükleyen bir küme olsun. $E$'nin temsilcisi, sınırı $\lvert D 1_E \rvert$ ölçüsünün desteği olacak şekilde seçilir.

1. $n \le 7$ ise $E$'nin $U$ içindeki sınırı $C^\infty$ sınıfından bir hiperyüzeydir ve $E$ her noktanın yakınında bu hiperyüzeyin bir tarafında kalır.
2. $n = 8$ ise $\operatorname{sing} E$ tekil kümesi $U$ içinde kapalıdır ve $U$ içinde yığılma noktası yoktur. Bu yüzden $U$'nun her kompakt alt kümesi en çok sonlu sayıda tekil nokta içerir.
3. $n \ge 9$ ise $\operatorname{sing} E$ kümesinin Hausdorff boyutu en çok $n - 8$'dir.

Bütün durumlarda sınırın $U$ içindeki geri kalanı $C^\infty$ sınıfından kararlı bir minimal hiperyüzeydir ya da boştur.
:::

::: proof
@prop:scon-no-cone gereğince @thm:mnsr-dimension-reduction teoreminin varsayımı $N = 8$ ile sağlanır. O teoremin $n < N$, $n = N$ ve $n > N$ biçimindeki üç durumu, buradaki üç iddiadır. $n \le 7$ için tekil küme boştur, bu yüzden $U$ içindeki her sınır noktası regülerdir ve bu, iddia 1'dir. Son cümle @prop:scon-minimizer-stable önermesidir.
:::

@fig:scon-singular boyut için sınırı gösteriyor.

::: figure fig:scon-singular {fig=n20-scon-singular width=0.8}
$\mathbb{R}^n$ içinde çevreyi en küçükleyen bir kümenin tekil kümesinin boyutu için sınır. $n \le 7$ için küme boştur. $n = 8$'den başlayarak sınır $n - 8$'dir. Kümenin sınırının kendisi $n - 1$ boyutludur, bu yüzden fark her zaman $7$'dir.
:::

Teoremin uzun bir yazar listesi vardır: ilk düzgünlük sonuçları için De Giorgi ve Reifenberg, koniler için Fleming, De Giorgi, Almgren ve Simons, tekil kümenin boyutu için Federer [@dephilippispaolini2009; @fleming1962; @degiorgi1965; @almgren1966; @simons1968; @federer1970]. İspatın hangi parçasının ne yaptığını toplayalım.

- Küçük fazlalık teoremi (@thm:mnsr-epsilon), bir yuvarda neredeyse düz olan bir sınırın daha küçük bir yuvarda pürüzsüz olduğunu söyler. Demek ki tekil nokta, hiçbir büyütmenin düz görünmediği bir noktadır.
- Monotonluk ve kompaktlık (@thm:mnsr-cones), bir noktadaki büyütmeleri en küçükleyen konilere dönüştürür.
- Boyut indirgemesi, koninin tepe noktası dışındaki bütün tekil noktalarını ortadan kaldırır.
- Kararlılık ve Simons özdeşliği, $n \le 7$ için tepe noktasını ortadan kaldırır.

::: example ex:scon-soap (Teoremin kapsamadığı durumlar)
Bir doğru boyunca $120°$ açılarla birleşen üç yarı düzlem, sabun zarlarının bir modelidir. Bunlar $\mathbb{R}^3$ içinde bir doğru boyunca tekildir. Bu, @thm:scon-regularity ile çelişmez: üç yarı düzlem *tek bir* $E$ kümesinin sınırı değildir, çünkü doğruda üç bölge buluşur. Ayrıca teorem, bütün kümeler arasında en küçük alandan söz eder, yalnızca durağan olan yüzeylerden söz etmez. $\mathbb{R}^4$ içinde $S^1 \times S^1$ üzerindeki koni durağandır ve tekildir.
:::

$n = 8$ için olan iddia, “boyut en çok $0$'dır” ifadesinden daha güçlüdür, çünkü boyutu $0$ olan bir küme sayılamaz ya da yoğun olabilir. Bir sonraki kısım, $8$ sayısının iyileştirilemeyeceğini gösterir.

::: check chk:scon-regularity
1. İspat neden tekil bir koninin bulunduğu en küçük boyutu alır?
2. Teorem, $n \ge 9$ için $\mathcal{H}^{n-7}(\operatorname{sing} E)$ ölçüsü hakkında ne söyler?
3. $E$, $\mathbb{R}^8$ içinde bir en küçükleyen ve tepe noktası $0$ olan bir koni olsun. $\operatorname{sing} E \subset \{0\}$ olduğunu gösterin.
:::
