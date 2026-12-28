---
title: Markov zincirleri
source: content/A1-linear-algebra/09-markov-graphs-odes/01-markov-chains.md
source_hash: "5320d095"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bölgede bir şehir ve onun banliyöleri var. Her yıl şehir halkının $\%10$'u banliyölere taşınıyor, banliyö halkının $\%20$'si de şehre taşınıyor. Diğerleri yerinde kalıyor. $c_k$ ve $s_k$, $k$ yılında nüfusun şehirdeki ve banliyölerdeki payları ise
$$ \begin{bmatrix} c_{k+1} \\ s_{k+1} \end{bmatrix} = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix} \begin{bmatrix} c_k \\ s_k \end{bmatrix} . $$ {#eq:mk-city}
Matrisin 1. sütunu şehir halkının nereye gittiğini söyler: $\%90$'ı kalır, $\%10$'u dışarı taşınır. 2. sütun aynısını banliyöler için söyler. Herkesin şehirde olduğu duruma, yani $(c_0, s_0) = (1, 0)$ durumuna başlayın. O zaman paylar $(0.9, 0.1)$, $(0.83, 0.17)$, $(0.781, 0.219)$ olur ve $(\tfrac23, \tfrac13)$ değerine yaklaşır. Neden bu sayılar ve her başlangıçtan bu sayılara mı varılır? Bu kısım soruyu matrisin özdeğerleriyle yanıtlıyor.

## Stokastik matrisler

@eq:mk-city içindeki matrisin her sütunundaki elemanlar en az 0'dır ve toplamları 1'dir, çünkü her insan bir yere gider. Bir pay vektörü de aynı iki özelliğe sahiptir.

::: definition def:stochastic-matrix (Stokastik matris)
[Olasılık vektörü]{.idx}, elemanları en az 0 olan ve toplamı 1 eden bir $\mathbb{R}^n$ vektörüdür. **Stokastik matris** (stochastic matrix) ya da Markov matrisi, sütunları olasılık vektörü olan $n \times n$ boyutlu bir $P$ matrisidir: her $i, j$ için $p_{ij} \ge 0$ ve her $j$ için $p_{1j} + \dots + p_{nj} = 1$.
:::

::: lean def:stochastic-matrix
:::

$1, \dots, n$ diye numaralanmış $n$ durum düşünün: yerler, hava durumları, web sayfaları. $p_{ij}$ elemanı, tek adımda $j$ durumundan $i$ durumuna geçme olasılığıdır. **Markov zinciri** (Markov chain), şu koşulu sağlayan $\mathbf{x}_0, \mathbf{x}_1, \mathbf{x}_2, \dots$ olasılık vektörleri dizisidir:
$$ \mathbf{x}_{k+1} = P\mathbf{x}_k , \qquad \text{dolayısıyla} \qquad \mathbf{x}_k = P^k\mathbf{x}_0 . $$ {#eq:mk-chain}
$\mathbf{x}_k$ vektörünün $i$. elemanı, sürecin $k$ adım sonra $i$ durumunda olma olasılığıdır. Büyük bir nüfusun her üyesi $P$ olasılıklarıyla kendi başına hareket ediyorsa, bu eleman aynı zamanda nüfusun $i$ durumundaki payıdır.

$\mathbf{1} = (1, 1, \dots, 1)$ olsun. $\mathbf{x}$ vektörünün elemanlarının toplamı $\mathbf{1} \cdot \mathbf{x}$ değeridir ve $P$ matrisinin her sütununun toplamı ancak ve ancak $\mathbf{1}^{\mathsf T}P = \mathbf{1}^{\mathsf T}$ ise 1 olur. Olasılık üzerine yazılmış birçok kitap devriği kullanır: $i$ durumundan geçişlerin olasılıklarını $i$. satıra yazar ve satır vektörlerini sağdan çarpar. İki biçim de aynı zincirleri tanımlar. Bu kitap sütunları kullanır, böylece bu ciltteki her matris gibi $P$ de soldan etki eder.

::: proposition prop:mk-probability (Bir zincir olasılık vektörü olarak kalır)
$P$ bir stokastik matris ve $\mathbf{x}$ bir olasılık vektörü ise $P\mathbf{x}$ de bir olasılık vektörüdür. İki stokastik matrisin çarpımı stokastiktir, dolayısıyla her $P^k$ kuvveti stokastiktir.
:::

::: proof
$P\mathbf{x}$ vektörünün elemanları, en az 0 olan sayıların çarpımlarının toplamlarıdır, dolayısıyla en az 0'dır. Toplamları $\mathbf{1}^{\mathsf T}P\mathbf{x} = \mathbf{1}^{\mathsf T}\mathbf{x} = 1$ olur. $P$ ve $Q$ iki stokastik matris ise $PQ$ matrisinin her sütunu, $P$ ile $Q$'nun bir sütununun çarpımıdır ve ilk iddiaya göre bir olasılık vektörüdür. $k$ üzerinden tümevarım, $P^k$ için iddiayı verir.
:::

::: lean prop:mk-probability
:::

::: example ex:mk-city (Şehir ve banliyöler)
@eq:mk-city içindeki $P$ matrisinin izi 1.7, determinantı $0.72 - 0.02 = 0.7$'dir. Karakteristik polinomu $\lambda^2 - 1.7\lambda + 0.7 = (\lambda - 1)(\lambda - 0.7)$ olur. $\lambda = 1$ için $P - I = \begin{bmatrix} -0.1 & 0.2 \\ 0.1 & -0.2 \end{bmatrix}$ matrisinin sıfır uzayını $(2, 1)$ gerer, $\lambda = 0.7$ için $P - 0.7I$ matrisinin sıfır uzayını $(1, -1)$ gerer. Başlangıç vektöründen şunu buluruz:
$$ \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac13 \begin{bmatrix} 2 \\ 1 \end{bmatrix} + \frac13 \begin{bmatrix} 1 \\ -1 \end{bmatrix}, \qquad \text{yani} \qquad \mathbf{x}_k = \begin{bmatrix} 2/3 \\ 1/3 \end{bmatrix} + \frac{0.7^k}{3} \begin{bmatrix} 1 \\ -1 \end{bmatrix} $$
Son eşitlik @eq:eig-recurrence ile gelir. İkinci terim her yıl 0.7 çarpanıyla küçülür. 10 yıl sonra $0.028 \cdot (1, -1)/3$ olur ve şehir nüfusun $\%67.6$'sını barındırır. $(\tfrac23, \tfrac13)$ limiti başlangıca bağlı değildir: her olasılık vektörü, $\tfrac13(2, 1)$ ile $(1, -1)$'in bir katının toplamıdır, çünkü $(1, -1)$ vektörünün elemanlarının toplamı 0'dır.
:::

## 1 özdeğeri

@ex:mk-city içinde bir özdeğer 1'dir, diğeri büyüklükçe daha küçüktür. Bu, her stokastik matris için geçerli kuraldır.

::: theorem thm:stochastic-eigenvalue (Bir stokastik matrisin özdeğerleri)
$P$, $n \times n$ boyutlu bir stokastik matris olsun. O zaman 1, $P$'nin bir özdeğeridir ve $P$'nin gerçek ya da karmaşık her $\lambda$ özdeğeri için $|\lambda| \le 1$ olur.
:::

::: proof
$P - I$ matrisinin satırlarının toplamı sıfır satırdır, çünkü $\mathbf{1}^{\mathsf T}(P - I) = \mathbf{1}^{\mathsf T} - \mathbf{1}^{\mathsf T}$. Böylece $P - I$ matrisinin satırları bağımlıdır, $P - I$ tekildir ve @thm:eigenvalue-root gereğince 1 bir özdeğerdir.

$P\mathbf{v} = \lambda\mathbf{v}$ ve $\mathbf{v} \ne \mathbf{0}$ olsun; $\lambda$ gerçek değilse elemanlar karmaşıktır. Her $i$ için karmaşık sayılarda üçgen eşitsizliği şunu verir:
$$ |\lambda|\,|v_i| = \Bigl| \sum_j p_{ij}v_j \Bigr| \le \sum_j p_{ij}|v_j| . $$
Bu eşitsizlikleri $i$ üzerinden toplayın. $\sum_i p_{ij}$ sütun toplamları 1'dir, dolayısıyla sağ tarafların toplamı $\sum_j |v_j|$ olur ve $|\lambda| \sum_i |v_i| \le \sum_j |v_j|$ olur. $\sum_j |v_j|$ toplamı pozitiftir, dolayısıyla $|\lambda| \le 1$.
:::

::: lean thm:stochastic-eigenvalue
:::

İlk iddianın ispatı, 1 özdeğerini özvektörünü bulmadan bulur. $P^{\mathsf T}$ matrisinin özvektörü kolaydır: $P^{\mathsf T}\mathbf{1} = \mathbf{1}$. İlginç olan, $P$'nin kendi özvektörüdür.

::: definition def:steady-state (Durağan durum)
Bir $P$ stokastik matrisinin **durağan durum**u (steady state), $P\mathbf{q} = \mathbf{q}$ olan bir $\mathbf{q}$ olasılık vektörüdür.
:::

::: lean def:steady-state
:::

Durağan durum, 1 özdeğerine ait, elemanlarının toplamı 1 olacak biçimde ölçeklenmiş bir özvektördür. Zincir $\mathbf{q}$ ile başlarsa orada kalır. $\mathbf{q}$'yu bulmak için $(P - I)\mathbf{q} = \mathbf{0}$ denklemini çözün ve çözümü elemanlarının toplamına bölün. Bu, çözümün elemanları aynı işaretliyse işe yarar ve aşağıdaki Perron teoremi bunun ne zaman olduğunu söyler. Her stokastik matrisin en az bir durağan durumu vardır, ama ispat bu bölümde bulunandan fazlasını ister ve A2 cildi onu verir.

::: example ex:mk-weather (Güneş, bulut ve yağmur)
Havanın basit bir modelinde üç durum var: güneşli, bulutlu ve yağmurlu. Güneşli bir günden sonra ertesi gün güneşli, bulutlu ya da yağmurlu olma olasılıkları 0.7, 0.2 ve 0.1'dir. Bulutlu bir günden sonra olasılıklar 0.3, 0.6 ve 0.1, yağmurlu bir günden sonra 0.3, 0.2 ve 0.5'tir. Bunlar şu matrisin sütunlarıdır:
$$ P = \begin{bmatrix} 0.7 & 0.3 & 0.3 \\ 0.2 & 0.6 & 0.2 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
@fig:markov-weather zinciri çiziyor. $P - I$ matrisinin satır indirgemesi, sıfır uzayını $(3, 2, 1)$'in gerdiğini verir, dolayısıyla durağan durum $\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$ olur. Uzun vadede günlerin yarısı güneşli, altı günden biri yağmurludur. Burada $P - 0.4I$ matrisinin üç sütunu da eşittir: $(0.3, 0.2, 0.1) = 0.6\mathbf{q}$. Böylece $P = 0.4I + 0.6\,\mathbf{q}\mathbf{1}^{\mathsf T}$ olur. Bir $\mathbf{x}$ olasılık vektörü için bu, $P\mathbf{x} = 0.4\mathbf{x} + 0.6\mathbf{q}$ verir ve dolayısıyla $P\mathbf{x} - \mathbf{q} = 0.4(\mathbf{x} - \mathbf{q})$ olur. Durağan duruma uzaklık her gün 0.4 çarpanıyla küçülür. 0.4, $P$'nin çift katlı bir özdeğeridir. @fig:markov-convergence durumları gösteriyor.
:::

::: figure fig:markov-weather {fig=a1-markov-weather width=0.6}
@ex:mk-weather içindeki hava zinciri. $j$ durumundan $i$ durumuna giden her ok $p_{ij}$ olasılığını taşır, her döngü ise ertesi gün aynı havanın olma olasılığını taşır. Bir durumdan çıkan oklardaki olasılıkların toplamı 1'dir.
:::

::: figure fig:markov-convergence {fig=a1-markov-convergence width=0.6}
$\mathbb{R}^3$ içindeki olasılık vektörleri, köşeleri $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ olan bir üçgeni doldurur; burada düz çizilmiştir. Her köşeden başlayarak hava zincirinin $\mathbf{x}_k = P^k\mathbf{x}_0$ durumları, durağan durum $\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$ noktasına doğru bir doğru üzerinde ilerler ve her adım kalan yolun $\%60$'ını alır.
:::

## Yakınsama

@ex:mk-weather içindeki zincir her başlangıçtan $\mathbf{q}$'ya yakınsar, @ex:mk-city içindeki zincir de öyle. Her zincir böyle değildir.

::: example ex:mk-non-convergent (Durulmayan iki zincir)
$P = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisi iki durumu birbiriyle değiştirir. Stokastiktir ve özdeğerleri 1 ile $-1$'dir. $(1, 0)$ durumundan zincir $(0, 1)$ durumuna atlar, sonra $(1, 0)$ durumuna döner ve hiç yakınsamaz, oysa $(\tfrac12, \tfrac12)$ bir durağan durumdur. $I$ birim matrisi de stokastiktir. Her olasılık vektörü $I$ için bir durağan durumdur, dolayısıyla durağan durum tek değildir. İlk zincirde 1'den farklı bir özdeğerin büyüklüğü 1'dir. İkincisinde 1 özdeğerinin özuzayının boyutu 2'dir.
:::

İki zincirde de hiç kaybolmayan sıfırlar vardır: iki matrisin hiçbir kuvvetinin tüm elemanları pozitif değildir. Pozitif elemanlar iki başarısızlığı da dışarıda bırakır.

::: definition def:regular-chain (Düzenli zincir)
Bir $P$ stokastik matrisinin bir $P^m$ kuvvetinin tüm elemanları pozitifse $P$ düzenlidir. O zaman onun Markov zinciri bir **düzenli zincir**dir (regular chain).
:::

::: lean def:regular-chain
:::

Düzenli bir zincirde her durum, her duruma tam olarak $m$ adımda pozitif bir olasılıkla ulaşabilir. Hava zinciri $m = 1$ ile düzenlidir. $\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$ matrisinin zinciri $m = 2$ ile düzenlidir, çünkü karesi $\begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$ pozitiftir.

::: theorem thm:perron-positive (Stokastik matrisler için Perron teoremi)
$P$, tüm elemanları pozitif olan bir stokastik matris olsun. O zaman:

1. $P$'nin tek bir durağan durumu $\mathbf{q}$ vardır ve $\mathbf{q}$'nun tüm elemanları pozitiftir;
2. $P$'nin 1'den farklı her $\lambda$ özdeğeri için $|\lambda| < 1$ olur ve 1 özdeğerinin cebirsel katlılığı 1'dir;
3. her $\mathbf{x}$ olasılık vektörü için $P^k\mathbf{x}$ vektörleri $k \to \infty$ iken $\mathbf{q}$'ya yakınsar.
:::

::: lean thm:perron-positive
:::

Oskar Perron, elemanları pozitif her matris için daha güçlü bir teorem ispatladı [@perron1907]. Teoremi burada ifade eder ve kullanırız, A2 cildi onu negatif olmayan matrisler bölümünde ispatlar. Teorem düzenli bir zincir için de geçerlidir: onu elemanları pozitif olan $P^m$ matrisine uygulayın. 3. maddeyi, köşegenleştirilebilir bir $P$ için 2. maddeden @ex:mk-city içindeki gibi ispatlayabiliriz. Bir özvektör tabanında $\mathbf{x} = c_1\mathbf{q} + c_2\mathbf{v}_2 + \dots + c_n\mathbf{v}_n$ yazın. O zaman
$$ P^k\mathbf{x} = c_1\mathbf{q} + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n , $$ {#eq:mk-expansion}
olur ve $|\lambda_i| < 1$ olduğundan $i \ge 2$ için her $\lambda_i^k \to 0$ olur. $c_1\mathbf{q}$ limiti bir olasılık vektörüdür, çünkü her $P^k\mathbf{x}$ bir olasılık vektörüdür, dolayısıyla $c_1 = 1$. @eq:mk-expansion daha fazlasını gösterir: hata $|\lambda_2|^k$ gibi küçülür; burada $\lambda_2$, büyüklükçe ikinci en büyük özdeğerdir.

::: example ex:mk-two-state (Her $2 \times 2$ zincir)
Her $2 \times 2$ stokastik matris, $0 \le a, b \le 1$ için $P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$ biçimindedir. İzi $2 - a - b$, determinantı $1 - a - b$ olduğundan özdeğerleri 1 ve $1 - a - b$'dir. $a + b > 0$ ise durağan durum $\mathbf{q} = (b, a)/(a + b)$ olur ve $\mathbf{x}_k - \mathbf{q} = (1 - a - b)^k(\mathbf{x}_0 - \mathbf{q})$ elde edilir. Zincir her başlangıçtan ancak ve ancak $|1 - a - b| < 1$ ise yakınsar, yani $a = b = 0$ (birim matris) ya da $a = b = 1$ (@ex:mk-non-convergent içindeki değiş tokuş) olmadıkça.
:::

## Durağan durumu hesaplamak

Küçük bir matris için $(P - I)\mathbf{q} = \mathbf{0}$ denklemini yok etme ile çözeriz. Büyük bir matris için zincirin kendisini yineleriz. Bu, @sec:power-method kısmındaki kuvvet yöntemidir ve ölçekleme gerekmez, çünkü her $\mathbf{x}_k$ zaten bir olasılık vektörüdür.

::: algorithm alg:markov-iterate (Bir Markov zincirini yinelemek)
1. bir $\mathbf{x}$ olasılık vektörüyle başlayın, örneğin $\mathbf{x} = \mathbf{1}/n$
2. yineleyin:
3. $\quad \mathbf{y} \gets P\mathbf{x}$
4. $\quad$ $\sum_i |y_i - x_i| \le \varepsilon$ ise $\mathbf{y}$ vektörünü döndürün
5. $\quad \mathbf{x} \gets \mathbf{y}$
:::

```go file=examples/A1/markov/markov.go region=iterate
for k := 1; k <= max; k++ {
    y := Step(p, x) // the state of the next step
    if Distance(x, y) <= tol {
        return y, k
    }
    x = y
}
return x, max
```

Düzenli bir zincirde @eq:mk-expansion, hatanın her adımda yaklaşık $|\lambda_2|$ katına indiğini gösterir. Yöntem yaklaşık $\log \varepsilon / \log |\lambda_2|$ adım ister. Hava zinciri için $\varepsilon = 10^{-10}$ ve $|\lambda_2| = 0.4$ ile bu 26 adımdır. Her adım $P$ ile bir çarpıma mal olur ve seyrek bir $P$ için bu ucuzdur.

::: pitfall pit:mk-rows (Satırlar mı sütunlar mı)
Bu kitapta $P$'nin sütunlarının toplamı 1'dir ve $P$ sütun vektörlerine etki eder. Bir tablo her durumdan çıkan geçişlerin olasılıklarını satırlarında veriyorsa, bu kısmın formüllerini kullanmadan önce tablonun devriğini alın. $\begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$ gibi hem satırlarının hem sütunlarının toplamı 1 olan bir matris farkı gizler.
:::

::: pitfall pit:mk-scale (Özvektörü ölçekleyin)
Bir program 1 özdeğeri için uzunluğu 1 olan ya da işareti negatif bir özvektör döndürür. İkisi de durağan durum değildir. Onu elemanlarının toplamına bölün.
:::

::: check chk:mk-chains
1. $\begin{bmatrix} 0.5 & 0.4 \\ 0.5 & 0.4 \end{bmatrix}$ matrisi stokastik mi? $\begin{bmatrix} 0.6 & 0.3 \\ 0.4 & 0.7 \end{bmatrix}$ matrisi stokastik mi? Stokastik olanın durağan durumunu bulun.
2. Stokastik bir $3 \times 3$ matrisin özdeğerleri 1, 0.5 ve $-0.9$'dur. Zincirin durağan durumuna uzaklığının $10^{-6}$'ya inmesi için yaklaşık kaç adım gerekir?
3. Bir stokastik matris neden 2 özdeğerine sahip olamaz?
:::
