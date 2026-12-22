---
title: Etiketli sınıflar
source: content/D2-combinatorics/08-labelled-structures/01-lbl-classes.md
source_hash: "ad49b462"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'de bir nesnenin atomlarının hepsi birbirinin aynısıydı: etiketsiz bir ağacın düğümleri, bir tam sayının birimleri. D1'in birçok nesnesinde ise atomların adları vardır. $[n]$ üzerindeki bir çizgenin köşeleri, bir permütasyonun yerini değiştirdiği noktalar ve bir küme bölüntüsünün ayırdığı elemanlar birbirinden farklıdır. Biçimleri aynı, adları farklı iki nesne iki kez sayılır. Bu kısım, bu tür nesnelerin dilini kurar.

## Etiketler üzerindeki nesneler

::: definition def:lbl-labelled-class (Etiketli sınıf)
$n$ büyüklüğünde bir etiketli nesne, $[n] = \{1, \dots, n\}$ kümesi üzerinde, her etiket bir kez kullanılarak kurulmuş bir nesnedir. $n$ büyüklüğündeki nesneleri $n$ büyüklüğünde etiketli nesneler olan bir kombinatoryal sınıfa **etiketli sınıf** (labelled class) denir. Bu sınıfın üstel üreteç fonksiyonu şudur:
$$ A(x) = \sum_{\alpha \in \mathcal{A}} \frac{x^{\lvert \alpha \rvert}}{\lvert \alpha \rvert !} = \sum_{n \ge 0} a_n \frac{x^n}{n!} . $$ {#eq:lbl-class-egf}
:::

::: lean def:lbl-labelled-class
:::

Burada “$[n]$ üzerinde kurulmuş” sözü örneklerdeki anlamdadır: köşe kümesi $[n]$ olan bir çizge, $1, \dots, n$ sayılarının her birini bir kez kullanan bir kelime, $[n]$ kümesinin bir bölüntüsü. Bu bölümde her sınıf etiketli ve her seri üsteldir, bu yüzden şapka koymadan $A(x)$ yazarız. [[exponential-generating-function|Üstel üreteç fonksiyon]] D1'dekinin aynısıdır; yeni olan yalnızca bakış açısıdır. Bölüm 7'deki gibi bu, nesneler üzerinden bir toplamdır ve $n$ büyüklüğündeki her nesne $x^n/n!$ terimini verir.

İlk etiketli sınıflar şunlardır.

1. $\mathcal{Z}$ atomunun tek bir nesnesi vardır: büyüklüğü 1 olan 1 etiketi. Yani $Z(x) = x$.
2. [Kavanoz]{.idx}ların $\mathcal{U}$ sınıfının her $n \ge 0$ büyüklüğünde tek bir nesnesi vardır: $[n]$ kümesinin kendisi. Yani $U(x) = \sum_n x^n/n! = \exp x$.
3. Permütasyonların $\mathcal{P}$ sınıfının $n$ büyüklüğündeki nesneleri $[n]$ kümesinin $n!$ permütasyonudur, bu yüzden $P(x) = \sum_n x^n = 1/(1 - x)$.
4. Devirli permütasyonların $\mathcal{K}$ sınıfının nesneleri, $[n]$ kümesinin tek devirli permütasyonlarıdır. $n \ge 1$ için bunlardan $(n - 1)!$ tane vardır, bu yüzden $K(x) = \sum_{n \ge 1} x^n/n = \log \frac{1}{1 - x}$.
5. Çizgelerin $\mathcal{G}$ sınıfının nesneleri, @prop:graph-count-labelled içindeki, $[n]$ üzerindeki $2^{\binom{n}{2}}$ çizgedir, bu yüzden $G(x) = \sum_n 2^{\binom{n}{2}} x^n/n!$.
6. Küme bölüntülerinin $\mathcal{S}$ sınıfının nesneleri, $[n]$ kümesinin boş olmayan bloklara bölüntüleridir, bu yüzden [[bell-number|Bell sayıları]] $B_n$ ile $S(x) = \sum_n B_n x^n/n!$.

$\exp$ ve $\log$, Bölüm 7'deki @eq:smb-exp-log formal serileridir. $G(x)$ serisi yalnızca formal bir seridir. Terimleri o kadar hızlı büyür ki sıfırdan farklı hiçbir $x$ için yakınsamaz; bu seri için doğru bakış açısı formal olanıdır.

## Faktöriyel neden var

$n$ büyüklüğünde etiketsiz bir nesnenin en çok $n!$ etiketlemesi vardır: atomlarına $1, \dots, n$ sayılarını yazmanın her yolu için bir tane. Atomların biçimi koruyan bir yeniden etiketlemesi bir etiketlemeyi ötekine taşıyorsa, bu iki etiketleme aynı etiketli nesneyi verir. Dolayısıyla bir biçimin böyle $s$ tane [simetri]{.idx}si varsa, bu biçim $n!/s$ etiketli nesne verir ve
$$ \frac{a_n}{n!} = \sum_{\text{şu büyüklükteki biçimler: } n} \frac{1}{s} . $$ {#eq:lbl-shapes}
3 köşeli çizgelerin dört biçimi vardır: ayrıtsız, tek ayrıtlı, yol ve üçgen; bunlar için $s = 6, 2, 2, 6$. Böylece @eq:lbl-shapes eşitliği $\frac16 + \frac12 + \frac12 + \frac16 = \frac{8}{6}$ verir ve gerçekten $2^3 = 8$. Üstel serinin katsayısı biçimleri, her birini $1/s$ ağırlığıyla sayar. Bölüm 7'de bir biçim, simetrileri ne olursa olsun bir kez sayılıyordu ve çoklu küme ile devir yapıları bunu düzeltmek için $B(x^k)$ serilerine gerek duyuyordu. Etiketler simetrileri ortadan kaldırır ve bir sonraki kısmın etiketli yapıları hiçbir düzeltme gerektirmez.

## Yeniden etiketleme

Bu bölümün her yapısı bir nesneyi $[n]$'den başka bir etiket kümesine koyar ve sonra geri getirir. $S$, $n$ tane pozitif tam sayıdan oluşan bir küme olsun ve $\iota_S \colon [n] \to S$ sırayı koruyan eşleme olsun; böylece $\iota_S(1)$, $S$'nin en küçük elemanıdır. $[n]$ üzerindeki bir $\alpha$ nesnesi için $S$ üzerindeki $\iota_S(\alpha)$ nesnesi, her $i$ etiketinin yerinde $\iota_S(i)$ etiketini taşır. Tersine, $S$ üzerindeki bir $\beta$ nesnesinin $[n]$ üzerindeki indirgenmiş nesnesi $\iota_S^{-1}(\beta)$'dır.

Örneğin $S = \{2, 5, 7\}$ kümesini ve $[3]$ kümesinin tek satırlı gösterimle $\alpha = 3 1 2$ permütasyonunu alın. O zaman $\iota_S$, $1, 2, 3$ sayılarını $2, 5, 7$ sayılarına gönderir ve $\iota_S(\alpha)$, $7 2 5$ kelimesidir. Bunun indirgemesi yine $3 1 2$'dir. Yeniden etiketleme ile indirgeme birbirinin tersidir ve ikisi de bir nesnenin biçimini ve etiketlerinin göreli sırasını korur.

Aralarında büyüklüğü koruyan bir eşleme varsa iki etiketli sınıf izomorftur. Bölüm 7'deki gibi izomorf sınıfların serileri aynıdır. İki etiketli sınıfın $\mathcal{A} + \mathcal{B}$ toplamı, Bölüm 7'deki toplamdır. Nesneleri önceki etiketler üzerinde durur, bu yüzden bu toplam, serisi $A(x) + B(x)$ olan bir etiketli sınıftır.

::: check chk:lbl-classes
1. İnvolüsyonlar sınıfının, yani her $i$ için $\sigma(\sigma(i)) = i$ olan $\sigma$ permütasyonlarının sınıfının üstel üreteç fonksiyonunun ilk dört terimini yazın.
2. 4 köşeli ve tek bir ayrıtı olan çizgeler tek bir biçim oluşturur. Bu biçimin simetri sayısı $s$ kaçtır ve kaç etiketli çizge verir?
3. $S = \{3, 4, 8, 9\}$ olsun. $2 4 1 3$ permütasyonunu $S$ üzerine yeniden etiketleyin ve $9 3 8 4$ kelimesini indirgeyin.
:::
