---
title: Web sayfalarını sıralamak
source: content/A1-linear-algebra/09-markov-graphs-odes/02-pagerank.md
source_hash: "1ac19e04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arama motoru bir sorgu için binlerce sayfa bulur ve hangilerini önce göstereceğine karar vermek zorundadır. 1998'de Sergey Brin ve Lawrence Page, sayfaları aralarındaki bağlantılara göre sıralamayı önerdi [@brin1998]. $j$ sayfasından $i$ sayfasına giden bir bağlantı, $j$'nin $i$ için verdiği bir oydur. Ama önemli bir sayfanın oyu, bilinmeyen bir sayfanın oyundan daha çok sayılmalıdır. Bu yüzden bir sayfanın sırası, ona bağlantı veren sayfaların sırasına bağlıdır ve sıralar bir denklem sistemiyle tanımlanır. Bu kısım, sistemin bir Markov zincirinin durağan durumunu istediğini ve kuvvet yönteminin onu bulduğunu gösteriyor.

## Bağlantı matrisi

Sayfaları $1, \dots, n$ diye numaralayın ve $j$ sayfasının başka sayfalara $d_j$ bağlantısı olsun. $j$ sayfası sırasını, bağlantı verdiği sayfalar arasında eşit paylaştırır. O zaman $r_1, \dots, r_n$ sıraları şunu sağlamalıdır:
$$ r_i = \sum_{j \text{ şuna bağlantı verir: } i} \frac{r_j}{d_j} \qquad \text{şu değerlerin her biri için: } i . $$
Matris biçiminde bu $\mathbf{r} = M\mathbf{r}$ olur. Burada $M$ [bağlantı matrisi]{.idx}nin elemanı, $j$ sayfası $i$ sayfasına bağlantı veriyorsa $m_{ij} = 1/d_j$, vermiyorsa 0'dır. $M$'nin $j$. sütununda $1/d_j$ değerinde $d_j$ eleman vardır, yani sütunun toplamı 1'dir. Her sayfanın en az bir bağlantısı varsa $M$ bir stokastik matristir ve toplamı 1 olan bir sıra vektörü $M$'nin bir durağan durumudur.

$M$'nin zincirinin bir resmi vardır. Bir [rastgele gezgin]{.idx} bir sayfadan başlar ve her adımda, bulunduğu sayfanın bağlantılarından birini rastgele izler. $M^k\mathbf{x}_0$ vektörünün $i$. elemanı, gezginin $k$ tıklamadan sonra $i$ sayfasında olma olasılığıdır. Durağan durum, uzun süre tıklayan bir gezginin her sayfada geçirdiği zaman payını verir.

::: example ex:mk-four-pages (Dört sayfalık bir web)
1\. sayfa 2. ve 3. sayfalara, 2. sayfa 3. sayfaya, 3. sayfa 1. sayfaya, 4. sayfa da 1. ve 3. sayfalara bağlantı veriyor. O zaman
$$ M = \begin{bmatrix} 0 & 0 & 1 & \tfrac12 \\ \tfrac12 & 0 & 0 & 0 \\ \tfrac12 & 1 & 0 & \tfrac12 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
$M\mathbf{r} = \mathbf{r}$ denklemleri $r_4 = 0$, $r_2 = r_1/2$, $r_1 = r_3 + r_4/2$ ve $r_3 = r_1/2 + r_2 + r_4/2$ olarak okunur. Böylece $r_4 = 0$, $r_3 = r_1$ ve $\mathbf{r} = (0.4, 0.2, 0.4, 0)$ bulunur. 1. ve 3. sayfalar birincilikte berabere kalır, hiçbir sayfanın bağlantı vermediği 4. sayfa ise hiçbir şey almaz.
:::

Gerçek bir webin bağlantı matrisinin üç kusuru vardır. Birincisi, hiç bağlantısı olmayan bir sayfa sıfır sütun verir ve $M$ stokastik olmaz. İkincisi, yalnızca kendi aralarında bağlantı veren bir sayfa grubu gezgini tuzağa düşürür ve öbür sayfalar, 4. sayfanın aldığı gibi, 0 sıra alır. Webde böyle iki grup varsa durağan durum tek değildir, tıpkı @ex:mk-non-convergent içindeki birim matriste olduğu gibi. Üçüncüsü, gezgin bir döngü içinde dönebilir ve o zaman $M^k\mathbf{x}_0$ yakınsamayabilir. Brin ve Page üç kusuru da tek bir değişiklikle giderdi.

## Sönümleme

Gezgin her adımda $\alpha$ olasılığıyla rastgele bir bağlantıyı izler, $1 - \alpha$ olasılığıyla da bütün $n$ sayfa arasından rastgele seçtiği bir sayfaya sıçrar. Brin ve Page $\alpha = 0.85$ aldı. Hiç bağlantısı olmayan bir sayfada gezgin her zaman sıçrar, bu yüzden önce $M$'nin her sıfır sütununu $\mathbf{1}/n$ sütunuyla değiştiririz. O zaman $M$ stokastiktir ve gezginin zincirinin matrisi şudur:
$$ G = \alpha M + \frac{1 - \alpha}{n} J , $$ {#eq:mk-google}
burada $J = \mathbf{1}\mathbf{1}^{\mathsf T}$, 1'lerden oluşan $n \times n$ matristir. $\alpha$ sayısı [sönümleme çarpanı]{.idx}dır. Webin **PageRank**'i $G$'nin durağan durumudur.

$G$'nin her sütunu, bir olasılık vektörünün $\alpha$ katı ile $\mathbf{1}/n$ olasılık vektörünün $(1 - \alpha)$ katının toplamıdır. Bu yüzden $G$ stokastiktir ve $G$'nin her elemanı en az $(1 - \alpha)/n > 0$ değerindedir. @thm:perron-positive gereğince $G$'nin tek bir durağan durumu $\mathbf{r}$ vardır, elemanlarının hepsi pozitiftir ve $G$'nin zinciri her başlangıçtan $\mathbf{r}$'ye yakınsar. Sönümleme üç kusuru birden giderir. Hızı da denetler.

::: proposition prop:mk-pagerank-rate ($G$'nin ikinci özdeğeri)
$M$ bir stokastik matris olsun, $0 \le \alpha < 1$ olsun ve $G$ @eq:mk-google ile verilsin. $G$'nin $1$'den farklı her $\lambda$ özdeğeri için $|\lambda| \le \alpha$ olur.
:::

::: proof
$\mathbf{v} \ne \mathbf{0}$ ve $\lambda \ne 1$ için $G\mathbf{v} = \lambda\mathbf{v}$ olsun. $\mathbf{1}^{\mathsf T}G = \mathbf{1}^{\mathsf T}$ olduğundan $\lambda\,\mathbf{1}^{\mathsf T}\mathbf{v} = \mathbf{1}^{\mathsf T}G\mathbf{v} = \mathbf{1}^{\mathsf T}\mathbf{v}$ elde ederiz ve böylece $\mathbf{1}^{\mathsf T}\mathbf{v} = 0$ olur. O zaman $J\mathbf{v} = \mathbf{1}(\mathbf{1}^{\mathsf T}\mathbf{v}) = \mathbf{0}$ ve $\lambda\mathbf{v} = G\mathbf{v} = \alpha M\mathbf{v}$ olur. $\lambda = 0$ ise ispatlanacak bir şey yoktur. Değilse $\alpha \ne 0$ olur ve $\mathbf{v}$, $M$'nin $\lambda/\alpha$ özdeğerine ait bir özvektörüdür. @thm:stochastic-eigenvalue gereğince $|\lambda/\alpha| \le 1$ olur.
:::

::: lean prop:mk-pagerank-rate
:::

@eq:mk-expansion gereğince $G$ üzerinde kuvvet yöntemi, web ne olursa olsun, her adımda hatayı en çok $\alpha$ katına indirir. $\alpha = 0.85$ ile elli adım hatayı $0.85^{50} \approx 3 \cdot 10^{-4}$ katına, 142 adım ise $10^{-10}$ katına indirir. Bu, sekiz sayfalık bir web için de milyarlarca sayfalık bir web için de geçerlidir.

::: example ex:mk-four-damped (Sönümlemeli dört sayfa)
@ex:mk-four-pages içindeki web ve $\alpha = 0.85$ için $G$'nin her elemanı $0.85\,m_{ij} + 0.0375$ olur. $\mathbf{1}/4$ vektöründen başlayan kuvvet yöntemi şunu verir:
$$ \mathbf{r} = (0.3797,\ 0.1989,\ 0.3839,\ 0.0375) . $$
4\. sayfanın sırası artık $0.0375 = 0.15/4$ olur: hiçbir sayfa ona bağlantı vermez, bu yüzden gezgin ona yalnızca bir sıçrayışla ulaşır. 3. sayfa artık 1. sayfanın biraz üstünde yer alır, çünkü üç sayfanın bağlantılarını toplar.
:::

## Algoritma

::: algorithm alg:pagerank (PageRank)
1. $G$ matrisini bağlantılardan kurun: her eleman $(1 - \alpha)/n$ olsun; $j$ sayfasının her bağlantısı için $j$. sütuna $\alpha/d_j$ ekleyin, $j$ sayfasının hiç bağlantısı yoksa $j$. sütunun her yerine $\alpha/n$ ekleyin
2. $\mathbf{x} = \mathbf{1}/n$ ile başlayın
3. iki adım uyuşana kadar $\mathbf{x} \gets G\mathbf{x}$ zincirini @alg:markov-iterate ile yineleyin
:::

```go file=examples/A1/markov/pagerank.go region=matrix
g := make(Matrix, n)
for i := range g {
    g[i] = make([]float64, n)
}
for j := range n {
    for i := range n {
        g[i][j] = (1 - alpha) / float64(n) // the jump to a random page
    }
    if len(links[j]) == 0 { // a page with no links: jump anywhere
        for i := range n {
            g[i][j] += alpha / float64(n)
        }
        continue
    }
    for _, i := range links[j] {
        g[i][j] += alpha / float64(len(links[j]))
    }
}
return g
```

```go file=examples/A1/markov/pagerank.go region=power
n := len(g)
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n) // start with the uniform vector
}
return Iterate(g, x, tol, max) // the entries stay positive and add up to 1
```

@fig:pagerank-web sekiz sayfalık bir webi ve sıralarını gösteriyor. @fig:pagerank-convergence yöntemin hızını üç sönümleme çarpanı için ölçüyor. Bu web için $G$'nin ikinci özdeğerinin büyüklüğü tam olarak $\alpha$'dır, çünkü 5 ile 8 arasındaki sayfalar yalnızca kendi aralarında bağlantı verir ve aralarındaki gezgin 5. sayfa ile diğerleri arasında gidip gelir. Böylece @prop:mk-pagerank-rate içindeki sınır keskindir.

::: figure fig:pagerank-web {fig=a1-pagerank-web width=0.75}
Sekiz sayfalık bir web. Her ok bir bağlantıdır ve her diskin alanı, $\alpha = 0.85$ için sayfasının PageRank'iyle orantılıdır. 5 ile 8 arasındaki sayfalar yalnızca kendi aralarında bağlantı verir. 5. sayfa 4, 6, 7 ve 8. sayfaların bağlantılarını toplar ve 0.31 ile en büyük sıraya sahiptir.
:::

::: figure fig:pagerank-convergence {fig=a1-pagerank-convergence width=0.7}
@fig:pagerank-web içindeki webin $G$ matrisi üzerinde kuvvet yönteminin $\sum_i |x_i - r_i|$ hatası, 10'un kuvvetleri ölçeğinde, 0.85, 0.95 ve 0.99 sönümleme çarpanları için. Her çizgi $\log_{10} \alpha$ eğimiyle düşer: 100 adımdan sonra hata $\alpha = 0.85$ için $10^{-7}$'nin altındadır, ama $\alpha = 0.99$ için hâlâ yaklaşık $0.1$'dir.
:::

Gerçek bir webin milyarlarca sayfası vardır ve $G$'nin hiç sıfır elemanı yoktur, bu yüzden hiçbir bilgisayar onu saklayamaz. Ama $G\mathbf{x}$ çarpımı $G$'ye ihtiyaç duymaz. Bir olasılık vektörü $\mathbf{x}$ için $J\mathbf{x} = \mathbf{1}$ olduğundan
$$ G\mathbf{x} = \alpha M\mathbf{x} + \frac{1 - \alpha}{n}\mathbf{1} . $$
$M$'nin her bağlantı için bir elemanı vardır ve $M\mathbf{x}$ çarpımı her bağlantı için bir çarpmaya mal olur. Bağlantısı olmayan sayfalar her elemana aynı miktarı ekler ve bir program bunu tek geçişte ekler.

::: pitfall pit:mk-damping (Daha büyük $\alpha$ daha iyi değildir)
$\alpha$ 1'e yakınken $G$ webin bağlantılarına daha yakındır, ama yöntem daha yavaştır ve $\alpha$ değişince sıralar çok değişir. @fig:pagerank-web içindeki web için 1. sayfanın sırası $\alpha = 0.85$ için $0.12$, $\alpha = 0.99$ için $0.03$'tür. 5 ile 8 arasındaki sayfalardan oluşan grup, sönümlenmemiş zincirin @ex:mk-four-pages içinde sırayı 4. sayfadan uzakta tutması gibi, neredeyse bütün sırayı tuzağa düşürür.
:::

::: check chk:mk-pagerank
1. Her sayfanın diğer ikisine bağlantı verdiği üç sayfalık bir webin $M$ bağlantı matrisini yazın. Her $\alpha$ için PageRank'i nedir?
2. @eq:mk-google içinde $\alpha = 0$ için $G$ nedir ve durağan durumu nedir?
3. @thm:perron-positive neden yöntemin $\alpha = 1$ için yakınsadığını göstermeye yetmez?
:::
