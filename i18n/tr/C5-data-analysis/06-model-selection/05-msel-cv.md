---
title: "Çapraz doğrulama"
source: content/C5-data-analysis/06-model-selection/05-msel-cv.md
source_hash: "b9dd93a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çapraz doğrulama eğitim verisinin bir parçasını dışarıda tutar, geri kalanına uydurur ve uyumu dışarıda tutulan parça üzerinde ölçer. P2 bunu her seferinde tek bir satırla yaptı (@def:ols-loocv). Bu kısım daha büyük parçaları dışarıda tutar ve @thm:ols-loocv-shortcut kısayolunu cezalı uyumlara genişletir.

## k-katlı çapraz doğrulama

::: definition def:msel-kfold (k-katlı çapraz doğrulama)
$1, \dots, n$ satırlarını büyüklükleri neredeyse eşit olan $k$ kata ayırın ve $\kappa(i)$, $i$ satırının bulunduğu kat olsun. $\hat f^{-j}$, $j$ numaralı katın dışındaki satırlara yapılan uyum olsun. **k-katlı çapraz doğrulama** (k-fold cross-validation) hatası şudur:
$$ \operatorname{CV} = \frac{1}{n} \sum_{i=1}^n L\big(y_i, \hat f^{-\kappa(i)}(x_i)\big) . $$ {#eq:msel-kfold}
:::

::: lean def:msel-kfold
:::

$k = n$ ile her kat tek bir satırdır ve CV, P2'nin birini dışarıda bırakan hatasıdır. Her uyum $n(k-1)/k$ satır kullanır; bu yüzden CV, elimizdekinden daha az satıra yapılan bir uyumun test hatasını kestirir. $k = 5$ ya da $k = 10$ ile bu yanlılık küçüktür ve $k$ uyumun maliyeti $n$ uyumunkinden azdır.

::: algorithm alg:msel-kfold (k-katlı çapraz doğrulama)
Girdi: veri, katların sayısı $k$, bir tohum ve bir uydurma kuralı.
1. üreteçten, verilen tohumla, her satır için bir düzgün dağılımlı sayı çekin
2. sıra numarası, 0'dan sayılarak, $r$ olan satırı $(r \bmod k) + 1$ numaralı kata koyun
3. $j = 1, \dots, k$ için:
4. | kuralı $j$ numaralı katın dışındaki satırlara uydurun
5. | uyumun $j$ numaralı katın her satırındaki kaybını bir toplama ekleyin ve katın ortalama kaybı $e_j$'yi saklayın
6. toplamın $n$'ye bölümünü ve $e_1, \dots, e_k$'yi döndürün
:::

`examples/C5/selection/selection.go` içindeki `KFold` fonksiyonu 3-6. satırları yapar. Uydurma kuralı eğitim satırlarını alır ve dışarıda tutulan bir satırdaki kaybı döndürür:

```go file=examples/C5/selection/selection.go region=kfold
n := len(fold)
total, errs := 0.0, make([]float64, k)
for j := range k {
    var train, held []int
    for i, f := range fold {
        if f == j {
            held = append(held, i)
        } else {
            train = append(train, i)
        }
    }
    loss := fit(train) // fit on the other folds
    for _, i := range held {
        l := loss(i)
        total += l
        errs[j] += l / float64(len(held))
    }
}
```

@sec:msel-opening kısmındaki 50 eğitim otomobili için $k = 10$ ve 6 tohumunu kullanırız, dolayısıyla her katta beş otomobil vardır (@fig:msel-folds). Birinci katta, dosyadaki sırayla sayıldığında, 2, 6, 17, 30 ve 48 numaralı eğitim otomobilleri bulunur.

::: figure fig:msel-folds {fig=c5-msel-folds width=0.85}
50 eğitim otomobili üzerindeki 10-katlı çapraz doğrulamada kullanılan on kat. Her satır bir tur, her sütun bir otomobildir; otomobiller dosyadaki sıradadır. Bir satırın beş koyu karesi o turda dışarıda tutulan otomobillerdir ve her otomobil tam olarak bir kez dışarıda tutulur.
:::

Polinomların çapraz doğrulama hatası 1. derecede 28.0'dır ve 2. derecede en küçüktür, 26.6'dır. Sonra, düzensiz biçimde, 12. derecedeki $5.5 \cdot 10^{7}$'ye yükselir. Demek ki çapraz doğrulama, test kümesi gibi, 2. dereceyi seçer ve bunu hiçbir test otomobilini kullanmadan yapar. Yine de 26.6 değeri 19.1 olan test hatasına yakın değildir. 50 eğitim otomobili eğrinin çevresine test otomobillerinden daha çok dağılır: 2. derecenin eğitim hatası bile 22.8'dir. Kat başına beş otomobil gürültülü bir kestirim verir ve @exr:msel-cars-folds seçimi başka tohumlarla yineler.

## Cezalı en küçük kareler için kısayol

Birini dışarıda bırakan çapraz doğrulama $n$ uyum ister. En küçük kareler için, @thm:ols-loocv-shortcut gereğince, bir uyum yeter. Aynısı, ridge regresyonunu ve düzleştirme spline'larını kapsayan, kuadratik cezalı en küçük kareler için de geçerlidir.

$X$, satırları $x_i^{\mathsf T}$ olan $n \times p$ boyutunda bir matris, $\Omega$ simetrik ve pozitif yarı tanımlı $p \times p$ boyutunda bir matris ve $\lambda \ge 0$ olsun. Uyum şunu minimize eder:
$$ Q(b) = \sum_{i=1}^n (y_i - x_i^{\mathsf T} b)^2 + \lambda\, b^{\mathsf T} \Omega b . $$ {#eq:msel-penalized}
$A = X^{\mathsf T} X + \lambda\Omega$ tersinirse minimum noktası $\hat b = A^{-1} X^{\mathsf T} y$'dir ve $S = X A^{-1} X^{\mathsf T}$ ile $\hat y = S y$'dir. Ridge regresyonunda $\Omega = I$'dır ya da sabit terimin yerinde 0 olan $I$'dır.

::: theorem thm:msel-smoother-loocv (Kuadratik bir ceza için birini dışarıda bırakma kısayolu)
$A$ tersinir olsun ve her $i$ için $A_{-i} = A - x_i x_i^{\mathsf T}$ tersinir olsun. $\hat b_{-i}$, @eq:msel-penalized ifadesini $i$ satırının terimi olmadan minimize etsin ve $\hat y_{-i} = x_i^{\mathsf T} \hat b_{-i}$ olsun. O zaman $S_{ii} < 1$ ve
$$ y_i - \hat y_{-i} = \frac{y_i - \hat y_i}{1 - S_{ii}} . $$ {#eq:msel-loocv-shortcut}
:::

::: proof
$A$ ve $A_{-i}$ matrisleri pozitif yarı tanımlı ve tersinirdir, dolayısıyla pozitif tanımlıdır. Matris determinant lemması gereğince $\det A_{-i} = \det A \,(1 - x_i^{\mathsf T} A^{-1} x_i)$'dir. İki determinant da pozitiftir, dolayısıyla $S_{ii} = x_i^{\mathsf T} A^{-1} x_i < 1$'dir.

$Q_{-i}$, $i$ satırının terimi olmadan @eq:msel-penalized ifadesi olsun. Hesse matrisi $2A_{-i}$'dir, dolayısıyla $\hat b_{-i}$ onun tek minimum noktasıdır. $z$, $y$'de $y_i$ yerine $\hat y_{-i}$ konarak elde edilen vektör, $Q_z$ de $y$ yerine $z$ ile @eq:msel-penalized ifadesi olsun. Her $b$ için
$$ Q_z(b) = Q_{-i}(b) + (\hat y_{-i} - x_i^{\mathsf T} b)^2 \ge Q_{-i}(b) \ge Q_{-i}(\hat b_{-i}) = Q_z(\hat b_{-i}) . $$
Demek ki $\hat b_{-i}$, $Q_z$'yi minimize eder ve $\hat b_{-i} = A^{-1} X^{\mathsf T} z$'dir. O zaman $Sz$'nin $i$ satırı şudur:
$$ \hat y_{-i} = \sum_{j \ne i} S_{ij} y_j + S_{ii} \hat y_{-i} = \hat y_i - S_{ii} y_i + S_{ii} \hat y_{-i} . $$
Dolayısıyla $\hat y_i - \hat y_{-i} = S_{ii}(y_i - \hat y_{-i})$'dir. İki yanı $y_i - \hat y_{-i}$'den çıkarın: $y_i - \hat y_i = (1 - S_{ii})(y_i - \hat y_{-i})$. $1 - S_{ii} > 0$ ile bölün.
:::

::: lean thm:msel-smoother-loocv
:::

::: algorithm alg:msel-loocv-smoother (Cezalı bir uyumun birini dışarıda bırakan hatası)
Girdi: $A = X^{\mathsf T} X + \lambda\Omega$ tersinir olmak üzere $X$, $y$, $\Omega$ ve $\lambda$.
1. $A$'yı çarpanlarına ayırın ve $A\hat b = X^{\mathsf T} y$ sistemini çözün
2. $i = 1, \dots, n$ için:
3. | $\hat y_i \leftarrow x_i^{\mathsf T} \hat b$, $Aw = x_i$ sistemini çözün ve $S_{ii} \leftarrow x_i^{\mathsf T} w$
4. | $r_i \leftarrow (y_i - \hat y_i)/(1 - S_{ii})$
5. $\frac{1}{n} \sum_i r_i^2$'yi döndürün
:::

`FitPenalized` fonksiyonu 1-3. satırları, `LOOShortcut` fonksiyonu 4. ve 5. satırları yapar. `TestLOOShortcut` testi, 392 otomobilin hepsine, $\lambda = 1$ ile ve sabit terim cezalandırılmadan, 10 dereceli ridge regresyonu uydurur. Kısayolun 392 artığı, açıkça yapılan 392 yeniden uydurmayla $10^{-9}$'a varan bir doğrulukla uyuşur.

::: pitfall pit:msel-knn-shortcut (Kısayol en yakın komşular için geçerli değildir)
Tasarım noktalarındaki k-en yakın komşu uyumu doğrusal bir düzleştiricidir. Tasarım noktaları birbirinden farklı olduğunda $i$ satırı kendisinin en yakın komşusudur, dolayısıyla $S_{ii} = 1/k$'dir. Ama uyum @eq:msel-penalized gibi bir ölçütü minimize etmez ve $i$ satırı dışarıda bırakıldığında komşu kümeleri değişir. O zaman @eq:msel-loocv-shortcut eşitliğinin sağ yanı, en yakın $k$ öteki satırın değil, en yakın $k - 1$ öteki satırın ortalamasının artığıdır (@exr:msel-knn-shortcut).
:::

## Genelleştirilmiş çapraz doğrulama

Kısayol her $S_{ii}$'yi ister. Genelleştirilmiş çapraz doğrulama yalnızca bunların toplamını ister.

::: definition def:msel-gcv (Genelleştirilmiş çapraz doğrulama)
$\operatorname{tr} S < n$ olan bir $\hat y = Sy$ doğrusal düzleştiricisi için **genelleştirilmiş çapraz doğrulama** (generalized cross-validation) hatası şudur:
$$ \operatorname{GCV} = \frac{1}{n} \sum_{i=1}^n \Big(\frac{y_i - \hat y_i}{1 - \operatorname{tr}(S)/n}\Big)^2 . $$
:::

::: lean def:msel-gcv
:::

Bu, @eq:msel-loocv-shortcut içindeki her $S_{ii}$'nin yerine onların ortalamasını koyar. Golub, Heath ve Wahba, GCV'nin, verinin $S$'nin bütün köşegen elemanlarını eşit yapan bir dönmesinden sonraki birini dışarıda bırakan hata olduğunu gösterdi [@golub1979] (@exr:msel-gcv-rotation). Ridge regresyonu için iz $1 + \operatorname{df}(\lambda)$'dır ve tekil değer ayrışımı onu her $\lambda$ için bir kerede verir. Küçük $\operatorname{tr}(S)/n$ için GCV, Cp'ye yakındır (@exr:msel-gcv-ls).

::: algorithm alg:msel-gcv (Genelleştirilmiş çapraz doğrulama)
Girdi: $y$, $\hat y = Sy$ uyum değerleri ve $\operatorname{tr} S$.
1. $\operatorname{RSS} \leftarrow \sum_i (y_i - \hat y_i)^2$
2. $(\operatorname{RSS}/n) / (1 - \operatorname{tr}(S)/n)^2$'yi döndürün
:::

50 eğitim otomobili üzerinde birini dışarıda bırakan hata 2. derecede en küçüktür, 26.4'tür; GCV de 2. derecede en küçüktür, 25.8'dir. Üç kestirimin hepsi 2. dereceyi seçer.

## Bir standart hata kuralı

Bir çapraz doğrulama hatası, $k$ kat hatası $e_j$'nin ortalamasıdır ve bunların yayılımı bir standart hata verir:
$$ \operatorname{se} = \frac{s_e}{\sqrt k} , $$
burada $s_e$, $e_1, \dots, e_k$'nin örneklem standart sapmasıdır. Bu, katların eğitim satırlarını paylaştığını göz ardı eder, dolayısıyla kaba bir kılavuzdur. Bir standart hata kuralı, en küçük çapraz doğrulama hatasını ve onun standart hatasını alır ve hatası en çok bunların toplamı olan en basit modeli seçer.

Şaraplarda lassonun ağırlığını bu yolla seçiyoruz (@fig:msel-cv-curve). Izgara, Bölüm 4'ün, $\lambda_{\max} = 0.39$'dan $\lambda_{\max}/1000$'e inen 100 ağırlığıdır. Katlar 6 tohumundan gelir. Her kat ölçümleri kendi eğitim satırlarının ortalamaları ve ölçekleriyle standartlaştırır; böylece dışarıda tutulan satırlar uyuma hiç katılmaz.

::: figure fig:msel-cv-curve {fig=c5-msel-cv-curve width=0.85}
1199 eğitim şarabında lassonun 10-katlı çapraz doğrulama hatası, ağırlığa karşı, sağa doğru azalan logaritmik bir ölçekte; her dördüncü ağırlıkta bir standart hatalık çubuklarla. Yatay noktalı çizgi en küçük hata artı onun standart hatasıdır. Düşey noktalı çizgiler, $\lambda = 0.0042$'deki en küçük hatayı ve bir standart hata kuralının, eğrinin yatay çizgiye ilk kez ulaştığı $\lambda = 0.045$'teki seçimini gösterir.
:::

Hata, bütün katsayıların 0 olduğu $\lambda_{\max}$'ta 0.66'dır. $\lambda = 0.00422$'de en küçüktür: standart hatası 0.013 ve sıfırdan farklı on katsayıyla 0.422'dir. Bir standart hata kuralı $\lambda = 0.0453$'e gider; orada yedi katsayı sıfırdan farklıdır: sabit asitlik, uçucu asitlik, klorürler, toplam kükürt dioksit, pH, sülfatlar ve alkol. 400 test şarabında iki seçimin test hataları 0.435 ve 0.434'tür. Daha basit olan model aynı derecede iyi öngörür ve bu kez test kümesi seçime hiç katılmamıştır.

::: check chk:msel-cv
1. $n = 1000$ satırla, 10-katlı çapraz doğrulamanın her uyumu kaç satır kullanır?
2. $p$ sütunlu en küçük kareler için $S_{ii}$'lerin ortalaması nedir?
3. Her kat ölçümleri neden kendi eğitim satırlarıyla standartlaştırmalıdır?
:::
