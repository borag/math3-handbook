---
title: Topolojik manifoldlar ve haritalar
source: content/G4-manifolds/01-smooth-manifolds/02-smf-charts.md
source_hash: "72d496d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G1, $n$ boyutlu bir [[topological-manifold|topolojik manifold]] tanımlamıştı (@def:ury-manifold). Bu, üç özelliği olan bir $M$ uzayıdır:

1. $M$, [[hausdorff-space|Hausdorff]] uzayıdır: birbirinden farklı iki noktanın ayrık açık komşulukları vardır;
2. $M$, [[second-countable|ikinci sayılabilir]] uzaydır: topolojisinin sayılabilir bir tabanı vardır;
3. $M$, $n$ boyutlu yerel Öklidyendir: her $p$ noktasının, $\mathbb{R}^n$'nin bir açık kümesi üzerine bir $\varphi \colon U \to \varphi(U)$ homeomorfizması bulunan bir $U$ açık komşuluğu vardır.

Koşul 3'teki $(U, \varphi)$ ikilisi bir haritadır ve $U$ onun tanım kümesidir. Bir haritanın koordinatlarını üst indislerle $\varphi = (x^1, \dots, x^n)$ diye yazarız ve $x^i \colon U \to \mathbb{R}$ fonksiyonlarına koordinat fonksiyonları deriz. $p \in U$ olan bir harita, $p$ noktasındaki bir haritadır. $\varphi(p) = 0$ ise harita $p$ merkezlidir. $p$ noktasındaki bir harita, $\mathbb{R}^n$ içinde bir öteleme yapıldıktan sonra $p$ merkezli bir harita verir. Bu kısımda kürenin haritalarına ve koşul 1 ile koşul 2'nin nedenlerine bakıyoruz.

## Kürenin stereografik haritaları

$N = (0, 0, 1)$ ve $S = (0, 0, -1)$, $S^2$'nin kutupları olsun. $N$'den yapılan stereografik izdüşüm, kürenin $p \ne N$ noktasını, $N$'den $p$'ye giden doğrunun $z = 0$ düzlemiyle kesiştiği noktaya götürür (@fig:smf-stereographic). Bu doğrunun noktaları $N + s(p - N)$ biçimindedir ve üçüncü koordinat $1 + s(z - 1)$, $s = 1/(1 - z)$ için $0$ olur. Böylece
$$ \varphi_N(x, y, z) = \frac{(x, y)}{1 - z} , \qquad \varphi_S(x, y, z) = \frac{(x, y)}{1 + z} , $$ {#eq:smf-stereographic}
olur. Burada $\varphi_S$, $S$'den yapılan izdüşümdür ve $S^2 \setminus \{ S \}$ üzerinde aynı biçimde tanımlanır.

::: figure fig:smf-stereographic {fig=g4-smf-stereographic width=1.0}
(a) Kürenin bir $p$ noktasının, kuzey kutbu $N$'den ve güney kutbu $S$'den ekvator düzlemine stereografik izdüşümleri. (b) $N$, $S$ ve $p$ noktalarından geçen düzlemin kesiti: iki görüntü, $0$'dan çıkan aynı ışın üzerinde, $r$ ve $1/r$ uzaklıklarında yer alır.
:::

::: example ex:smf-stereographic (Stereografik haritanın tersi)
$\varphi_N$ dönüşümünün $U_N = S^2 \setminus \{ N \}$ kümesinden $\mathbb{R}^2$'ye bir homeomorfizma olduğunu ve tersinin
$$ \varphi_N^{-1}(\mathbf{u}) = \frac{\big( 2u^1, \ 2u^2, \ \lVert \mathbf{u} \rVert^2 - 1 \big)}{\lVert \mathbf{u} \rVert^2 + 1} . $$ {#eq:smf-stereo-inverse}
olduğunu kontrol edelim. Sağ tarafa $\sigma(\mathbf{u})$ deyin ve $s = \lVert \mathbf{u} \rVert^2$ yazın. $4s + (s - 1)^2 = (s + 1)^2$ olduğu için $\sigma(\mathbf{u})$ noktası küre üzerindedir ve üçüncü koordinatı $(s - 1)/(s + 1)$, $1$'den küçüktür. İlk iki koordinatı $2\mathbf{u}/(s + 1)$'dir ve $1 - (s - 1)/(s + 1) = 2/(s + 1)$ olduğundan $\varphi_N(\sigma(\mathbf{u})) = \mathbf{u}$ olur.

Ters sırada, $p = (x, y, z) \in U_N$ ve $\mathbf{u} = \varphi_N(p)$ olsun. O zaman $s = (x^2 + y^2)/(1 - z)^2 = (1 - z^2)/(1 - z)^2 = (1 + z)/(1 - z)$ olur. Böylece $s + 1 = 2/(1 - z)$ ve $s - 1 = 2z/(1 - z)$ bulunur ve $\sigma(\mathbf{u}) = (x, y, z)$ olur. Her iki dönüşüm de paydaları $0$ olmayan polinomların oranı olduğu için süreklidir. Demek ki $\varphi_N$ bir homeomorfizmadır. $z$ yerine $-z$ konularak yapılan aynı hesap $\varphi_S$ için de geçerlidir. G1, çemberin durumunu @prop:tmap-stereographic içinde yapmıştı.
:::

$(U_N, \varphi_N)$ ve $(U_S, \varphi_S)$ haritaları $S^2$'yi örter. Demek ki $S^2$, $2$ boyutlu yerel Öklidyendir. $\mathbb{R}^3$'ün bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir. Böylece $S^2$, $2$ boyutlu bir topolojik manifolddur. Aynı biçimde, $S^n \subseteq \mathbb{R}^{n+1}$ küresinin iki kutbundan, $(0, \dots, 0, \pm 1)$ noktalarından, yapılan stereografik izdüşümleri, $\mathbb{R}^n$ üzerine giden haritalardır. Bunlar, $(x, y)$ yerine $(x^1, \dots, x^n)$ yazılarak aynı formüllerle verilir.

## Neden Hausdorff

$\mathbb{R}^N$'nin her alt uzayı Hausdorff'tur. Yapıştırarak kurulan uzaylar öyle olmak zorunda değildir. G1, $\mathbb{R}$'nin iki kopyasını her $x \ne 0$ noktasında yapıştırarak iki orijinli doğru $L$'yi kurmuştu (@prop:spq-two-origins). İki orijini $0_1$ ve $0_2$ ile gösterin. $U_1 = L \setminus \{ 0_2 \}$ ve $U_2 = L \setminus \{ 0_1 \}$ kümeleri açıktır ve her biri $\mathbb{R}$'nin bir kopyasıdır. Demek ki $L$, $1$ boyutlu yerel Öklidyendir ve ikinci sayılabilirdir. Ama $0_1$'in her komşuluğu $0_2$'nin her komşuluğuyla kesişir ve $1/n$ dizisi iki orijine de yakınsar (@fig:smf-two-origins).

::: figure fig:smf-two-origins {fig=g4-smf-two-origins width=0.85}
İki orijinli doğru. $1, \frac12, \frac13, \dots$ noktaları hem $0_1$'e hem $0_2$'ye yakınsar. $U_1$ ve $U_2$ haritalarının her biri bir orijin içerir ve birlikte doğruyu örterler.
:::

Tek olmayan bir limit, analizin büyük bölümünü bozar. $L$ üzerinde $0_1$'de $0$, $0_2$'de $1$ olan ve başka yerlerde sürekli olan bir fonksiyon, iki orijinde birden sürekli olamaz. Sonraki bölümlerde metrik ya da integral gibi global nesneler, yerel parçaları yapıştırarak kurulur. Bu kurulumlar limitlerin tek olmasına ve kompakt kümelerin kapalı olmasına ihtiyaç duyar. Koşul 1, G1 gereğince ikisini de sağlar.

## Neden ikinci sayılabilir

G1'in uzun doğrusu (@prop:metz-long-line) Hausdorff'tur ve her noktasının $\mathbb{R}$'nin bir açık aralığına homeomorf bir komşuluğu vardır. Sayılabilir bir tabana sahip olamayacak kadar uzundur. G1, onun metriklenebilir olmadığını ve parakompakt olmadığını göstermişti. Koşul 2'yi sağlayan bir topolojik manifold parakompakttır ve birimin ayrışımlarına sahiptir (@thm:ury-partition). Bölüm 4, her pürüzsüz manifold üzerinde pürüzsüz birimin ayrışımlarını kurar ve bu kitabın birçok kurulumu onlara ihtiyaç duyar. Uzun doğrunun böyle ayrışımları yoktur ve koşul 2 onu dışarıda bırakır.

Koşul 2'nin ikinci bir kullanımı vardır. İkinci sayılabilir bir uzayın ve her açık kümesinin en çok sayılabilir sayıda bileşeni vardır. Ayrık topolojili sayılamaz bir küme, $0$ boyutlu yerel Öklidyendir ve Hausdorff'tur ama ikinci sayılabilir değildir. Koşul 2 onu da dışarıda bırakır ve böylece sayılamaz sayıda doğrunun ayrık birleşimini de dışarıda bırakır.

## Boyut

Koşul 3'teki $n$ sayısı, $M$'nin boyutudur. Boş olmayan bir uzayın, $m \ne n$ iken hem $\mathbb{R}^n$'nin hem $\mathbb{R}^m$'nin açık kümeleri üzerine haritaları olabilir mi? $\mathbb{R}^n$'nin boş olmayan bir açık kümesi ile $\mathbb{R}^m$'nin boş olmayan bir açık kümesi, $m \ne n$ olduğunda hiçbir zaman homeomorf olmaz. Bu, boyutun değişmezliğidir ve Brouwer'in bir teoremidir [@brouwer1911b]. Açık kümeler için ispatı cebirsel topolojinin araçlarını ister ve G5 onu ispatlar. Pürüzsüz manifoldlar için soru daha kolaydır. Bölüm 2, $\mathbb{R}^n$ ve $\mathbb{R}^m$'nin açık kümeleri arasındaki bir difeomorfizmanın zincir kuralıyla $m = n$ olmasını gerektirdiğini ispatlar. Böylece bir pürüzsüz manifoldun boyutu iyi tanımlıdır ve $\dim M = n$ yazarız. $n$ boyutlu bir manifolda $n$-manifold deriz.

::: check chk:smf-charts
1. $\varphi_N(0, 0.6, 0.8)$ ve $\varphi_S(0, 0.6, 0.8)$ değerlerini bulun ve ikincinin, birincinin uzunluğunun karesine bölünmesiyle elde edildiğini kontrol edin.
2. $\varphi_N^{-1}(1, 0)$ ve $\varphi_N^{-1}(0, 0)$ değerlerini bulun.
3. $\mathbb{R}^2$ içinde iki koordinat ekseninin birleşimi, alt uzay topolojisiyle $1$ boyutlu yerel Öklidyen midir? Orijine bakın.
:::
