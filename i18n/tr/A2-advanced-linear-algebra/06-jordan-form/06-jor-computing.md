---
title: Jordan biçiminin hesaplanması
source: content/A2-advanced-linear-algebra/06-jordan-form/06-jor-computing.md
source_hash: "168d396d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde @alg:jor-structure, Jordan biçimini kesin olarak hesaplar: özdeğerler $\chi_A$ çarpanlarına ayrılarak bulunur ve her rank kesindir. Kayan noktalı hesapta aynı plan başarısız olur. Jordan biçimi matrisin sürekli bir fonksiyonu değildir ve tek bir elemanın son basamağındaki bir değişiklik onu değiştirebilir.

$A_\varepsilon = \begin{bmatrix} 0 & 1 \\ \varepsilon & 0 \end{bmatrix}$ matrisini alın. $\varepsilon > 0$ için özdeğerleri $\pm \sqrt{\varepsilon}$ olur. Bunlar farklıdır, bu yüzden $A_\varepsilon$ köşegenleştirilebilirdir ve Jordan biçimi $\operatorname{diag}(\sqrt{\varepsilon}, -\sqrt{\varepsilon})$ olur. $\varepsilon \to 0$ iken bu biçim sıfır matrisine yakınsar. Ama $A_0 = J_2(0)$ sıfır matrisi değildir ve ona benzer de değildir. $A_\varepsilon$ matrislerinin biçimleri $A_0$ matrisinin biçimine yakınsamaz. Özdeğerler de hızlı hareket eder: tek bir elemandaki $\varepsilon$ büyüklüğünde bir değişiklik onları $\sqrt{\varepsilon}$ kadar oynatır ve $\varepsilon$ küçükken bu çok daha büyüktür. Daha büyük bir blokta etki daha güçlüdür.

::: proposition prop:jor-perturbation (Bozulmuş bir Jordan bloğu) {lean="none: the proof is a computation of the characteristic polynomial by an expansion along the first column, and it is long"}
$n \geq 2$ olsun, $\varepsilon \neq 0$ olsun ve $E$, $(n, 1)$ elemanı $1$, diğer elemanları $0$ olan $n \times n$ matris olsun. O zaman şu eşitlik vardır:
$$ \chi_{N_n + \varepsilon E}(x) = x^n - \varepsilon. $$
Yani $N_n + \varepsilon E$ matrisinin özdeğerleri $\varepsilon$'un $n$ tane karmaşık $n$. dereceden köküdür ve her birinin mutlak değeri $|\varepsilon|^{1/n}$'dir.
:::

::: proof
$xI - N_n - \varepsilon E$ matrisinin köşegeninde $x$, hemen üstünde $-1$, $(n, 1)$ elemanı $-\varepsilon$, diğer elemanları $0$'dır. Determinantını ilk sütuna göre açalım. $(1, 1)$ konumundaki $x$ elemanının minörü, köşe elemanı olmadan aynı biçimdedir. Bu minör üst üçgendir ve determinantı $x^{n-1}$'dir. $(n, 1)$ konumundaki $-\varepsilon$ elemanının işareti $(-1)^{n+1}$'dir ve minörü alt üçgendir, köşegeninde $-1$ vardır, dolayısıyla $(-1)^{n-1}$'e eşittir. Determinant $x \cdot x^{n-1} + (-\varepsilon)(-1)^{n+1}(-1)^{n-1} = x^n - \varepsilon$ olur.
:::

$n = 10$ ve $\varepsilon = 10^{-10}$ alalım. Bir eleman $10^{-10}$ kadar değişir ve katlılığı $10$ olan $0$ özdeğeri, $|z| = 0.1$ çemberi üzerinde on farklı özdeğere dönüşür (@fig:jor-unstable). Bozulmuş matrisin özdeğerleri farklıdır, bu yüzden Jordan biçimi köşegendir: boyutu $10$ olan tek blok yerine boyutu $1$ olan on blok vardır.

::: figure fig:jor-unstable {fig=a2-jor-unstable width=0.85}
$N_{10} + \varepsilon E$ matrisinin özdeğerleri karmaşık düzlemde. $\varepsilon = 10^{-10}$ için yarıçapı $0.1$ olan çemberin üzerinde, $\varepsilon = 10^{-5}$ için yarıçapı $10^{-1/2} \approx 0.32$ olan çemberin üzerinde yer alırlar. Bozulmamış $N_{10}$ matrisinin tek özdeğeri $0$'dır.
:::

Bir bilgisayar, çift duyarlıkta her elemanı yaklaşık $10^{-16}$ bağıl hatayla saklar. Önerme gereğince, boyutu $n$ olan bir Jordan bloğundaki bir özdeğer yaklaşık $(10^{-16})^{1/n}$ kadar oynayabilir. Bu değer $n = 2$ için $10^{-8}$, $n = 16$ için $0.1$ olur. Bu yüzden büyük bir Jordan bloğu olan bir matrisin hesaplanan özdeğerleri, tekrarlanan tek bir değer olarak değil, bir küme olarak çıkar. @ex:jor-four örneğindeki $A$ matrisinin boyutu $3$ olan bir bloğu ve boyutu $1$ olan bir bloğu vardır, bu yüzden hesaplanan özdeğerlerinden üçü yaklaşık $(10^{-16})^{1/3} \approx 5 \cdot 10^{-6}$ kadar oynayabilir. Bir bilgisayarda NumPy, $2$ değerini ve $2$'ye uzaklığı $1.3 \cdot 10^{-5}$ olan üç farklı sayı verdi. Sayılar kullanılan sayısal kütüphaneye bağlıdır: başka bir bilgisayarda en büyük uzaklık $2.2 \cdot 10^{-8}$ idi. Hesaplanan rankların da aynı sorunu vardır: rank, sıfırdan farklı pivotların sayısıdır ve $10^{-12}$ büyüklüğündeki bir pivot, yuvarlanmış bir $0$ da olabilir, gerçek bir küçük sayı da.

::: remark rem:jor-generic (Tipik bir matris köşegenleştirilebilirdir)
Önerme öbür yüzü de gösterir. Her karmaşık matrisin yakınında farklı özdeğerli bir matris vardır ve böyle bir matris köşegenleştirilebilirdir (@cor:jor-complex ve @thm:jor-existence, madde 2). Yani köşegenleştirilebilir matrisler, karmaşık $n \times n$ matrisler uzayında yoğundur ve elemanları rastgele olan bir matris $1$ olasılıkla köşegenleştirilebilirdir. Jordan biçimi, rastgele matrisler için değil, yapılı matrisler için önem taşır: eşlik matrisleri, diferansiyel operatörlerin matrisleri ve tekrarlanan özdeğerli Markov zincirlerinin matrisleri gibi.
:::

Bu nedenlerle sayısal yazılımlar Jordan biçimini hesaplamaz. Golub ve Wilkinson problemi 1976'da incelediler [@golubwilkinson1976]. Vardıkları sonuç şuydu: sayısal bir algoritma, hangi özdeğerlerin eşit sayılacağına bir toleransla karar vermek zorundadır ve cevap bu toleransa bağlıdır. Uygulamada programlar başka iki araç kullanır. Bölüm 9'daki Schur biçimi, üniter bir taban değişimiyle ulaşılan üçgen bir biçimdir ve kayan noktalı hesapta kararlıdır. A1'in tekil değerleri, bir matrisin daha düşük ranklı bir matristen ne kadar uzak olduğunu ölçer. Jordan biçimi, kesin veriler için ve ispatlar için doğru araç olmaya devam eder.

::: pitfall pit:jor-numerical (Hesaplanmış bir Jordan biçimi)
Özdeğerleri kayan noktalı hesapla bulan ve hangilerinin eşit olduğuna karar vermek için onları yuvarlayan bir program yanlış bir Jordan biçimi verebilir. Kesin bir girdi için, örneğin tam sayılardan oluşan bir matris için, kesin aritmetikle hesaplayın: $\chi_A$ polinomunu $\mathbb{Q}$ üzerinde çarpanlarına ayırın ve $(A - \lambda I)^k$ matrislerinin ranklarını $\mathbb{Q}$ üzerinde ya da $\lambda$'nın ürettiği cisim üzerinde hesaplayın.
:::

::: check chk:jor-computing
$n = 4$ ve $\varepsilon = 10^{-8}$ olsun. $N_4 + \varepsilon E$ matrisinin özdeğerlerinin mutlak değerini bulun ve bunu $N_4$ matrisine yapılan değişikliğin büyüklüğüyle karşılaştırın.
:::
