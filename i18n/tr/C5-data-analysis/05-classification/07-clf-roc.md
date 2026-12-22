---
title: "Bir sınıflandırıcıyı ölçmek"
source: content/C5-data-analysis/05-classification/07-clf-roc.md
source_hash: "dfa5eab2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hata oranı iki hata türünü eşit sayar ve tek bir eşiğe bağlıdır. Sınıflandırıcılarımızın çoğu bir $s(x)$ skoru verir ve $s(x) > c$ olduğunda sınıf 1 der: LDA'nın sonsalı, $x^T \hat\beta$ doğrusal öngörücüsü, kötü huylu komşuların oranı. Bu kısım skorların kendilerini ölçer.

## Duyarlılık, özgüllük ve ROC eğrisi

Kötü huylu tümörlere pozitif deyin. Bir $c$ eşiği için [[test-sensitivity|duyarlılık]], $s > c$ olan pozitiflerin bütün pozitiflere oranıdır; [[test-specificity|özgüllük]] ise $s \le c$ olan negatiflerin bütün negatiflere oranıdır. Daha düşük bir $c$ duyarlılığı yükseltir, özgüllüğü düşürür. ROC eğrisi bütün eşikleri birden gösterir.

::: definition def:clf-roc (ROC eğrisi)
$s_1, \dots, s_n$, sınıfları $y_i \in \{0, 1\}$ olan noktaların skorları olsun; sınıf 1'den $n_1 \ge 1$, sınıf 0'dan $n_0 \ge 1$ nokta olsun. Bir $c$ eşiği için şunları alın:
$$ F(c) = \frac{\#\{i : y_i = 0, \ s_i > c\}}{n_0} , \qquad T(c) = \frac{\#\{i : y_i = 1, \ s_i > c\}}{n_1} . $$
$(F(c), T(c))$ noktalarından azalan $c$ sırasıyla geçen, $(0, 0)$'dan $(1, 1)$'e giden kırık çizgiye **ROC eğrisi** (ROC curve) denir. Eşit skorlardan oluşan bir grup, tek bir doğru parçası verir. Bu çizgi ile yatay eksen arasındaki alana **ROC eğrisinin altındaki alan** (area under the ROC curve, **AUC**) denir.
:::

::: lean def:clf-roc
:::

$F(c)$, bir eksi özgüllüktür, yani [[false-positive|yanlış pozitiflerin]] oranıdır; $T(c)$ ise duyarlılıktır. Ad radardan gelir; orada bir algılayıcının alıcı işletim karakteristiğini (receiver operating characteristic) anlatıyordu.

::: algorithm alg:clf-roc (ROC eğrisi ve AUC)
Girdi: sınıfları $y_i \in \{0, 1\}$ olan $s_i$ skorları; iki sınıf da vardır.
1. İndisleri azalan skora göre sıralayın.
2. $(x, y) = (0, 0)$ ve $A = 0$ alın.
3. Sıralanmış düzende, eşit skorlardan oluşan her grup için $a$ gruptaki sınıf 1 noktalarının, $b$ sınıf 0 noktalarının sayısı olsun. $A$'ya $\frac{b}{n_0} \big( y + \frac{a}{2 n_1} \big)$ ekleyin, sonra $(x + b / n_0, \, y + a / n_1)$ noktasına gidin ve noktayı kaydedin.
4. Kaydedilen noktaları ve $A$'yı döndürün.
:::

Maliyet, sıralama için $O(n \log n)$'dir. `classify` paketinin `ROC` ve `Trapezoid` fonksiyonları bu adımları izler.

## Bir olasılık olarak alan

::: theorem thm:clf-auc (AUC ikilileri sayar)
AUC şuna eşittir:
$$ \frac{1}{n_0 n_1} \sum_{i : y_i = 1} \ \sum_{j : y_j = 0} \Big( \mathbf{1}\{s_i > s_j\} + \tfrac12 \mathbf{1}\{s_i = s_j\} \Big) . $$ {#eq:clf-auc}
Demek ki AUC, eşitlikler yarım sayılmak üzere, rastgele bir pozitifin rastgele bir negatiften yüksek skor alma olasılığıdır.
:::

::: proof
Eşit skor gruplarını azalan skor sırasıyla $g = 1, 2, \dots$ diye numaralayın; $g$ grubunda $a_g$ pozitif ve $b_g$ negatif olsun. $P_g$, $g$'den önceki gruplardaki pozitiflerin sayısı olsun. $g$ grubunun doğru parçası $P_g / n_1$ yüksekliğinde başlar ve $(P_g + a_g) / n_1$ yüksekliğinde biter; genişliği $b_g / n_0$'dır. Altındaki alan bir yamuktur:
$$ \frac{b_g}{n_0} \cdot \frac{P_g + a_g / 2}{n_1} = \frac{1}{n_0 n_1} \Big( b_g P_g + \tfrac12 a_g b_g \Big) . $$
Burada $b_g P_g$, $g$ grubundaki bir negatif ile daha yüksek skorlu bir pozitiften oluşan ikililerin sayısıdır. $a_g b_g$ ise ikisi de $g$ grubunda olan bir negatif ile bir pozitiften oluşan ikililerin sayısıdır. Bir pozitif ile bir negatiften oluşan her ikili, negatifinin grubunda, bir kez sayılır. $g$ üzerinden toplamak @eq:clf-auc eşitliğini verir.
:::

::: lean thm:clf-auc
:::

@eq:clf-auc içindeki toplam, Mann-Whitney istatistiğinin $n_0 n_1$'e bölümüdür. AUC'nin 1 olması, her pozitifin her negatiften yüksek skor aldığı anlamına gelir; 1/2 ise bilgi taşımayan bir skorun değeridir. Skorlara kesin artan bir fonksiyon uygulandığında AUC değişmez; dolayısıyla AUC olasılıkları değil, sıralamayı ölçer.

## Test tümörleri üzerinde dört sınıflandırıcı

LDA'yı, QDA'yı, lojistik modeli ve 15-NN'yi 400 eğitim tümörünün 10 ortalama ölçümüne uydurur ve 59'u kötü huylu, 110'u iyi huylu 169 test tümörüne skor veririz. Skorlar LDA ve QDA için $\hat p(x)$ sonsalı, lojistik model için doğrusal öngörücü, 15-NN için kötü huyluların oranıdır. Her kural, olasılığı üzerinde $1/2$ eşiğini kullanır. Tablo bu eşikteki hataları verir, @fig:clf-roc içindeki resim ise bütün eşikleri çizer.

| Sınıflandırıcı | Hatalar | Duyarlılık | Özgüllük | AUC |
|---|---|---|---|---|
| LDA | 9 | 0.898 | 0.973 | 0.9844 |
| QDA | 10 | 0.915 | 0.955 | 0.9895 |
| lojistik | 12 | 0.949 | 0.918 | 0.9881 |
| 15-NN | 10 | 0.949 | 0.936 | 0.9865 |

::: figure fig:clf-roc {fig=c5-clf-roc width=0.95}
LDA'nın, QDA'nın, lojistik modelin ve 15-NN'nin, 10 ortalama ölçümle, 59'u kötü huylu ve 110'u iyi huylu 169 test tümörü üzerindeki ROC eğrileri. Yalnızca yanlış pozitif oranının en çok 0.4, duyarlılığın en az 0.6 olduğu köşe çizilmiştir. Noktalar tablodaki eşikleri gösterir. AUC değerleri 0.9844, 0.9895, 0.9881 ve 0.9865'tir.
:::

En az hatayı LDA yapar, en büyük AUC ise QDA'nındır. Farklar bir ya da iki tümörden ibarettir. 169 tümörde 0.06'ya yakın bir hata oranıyla, oranın standart hatası yaklaşık $\sqrt{0.06 \cdot 0.94 / 169} = 0.018$, yani üç tümördür. Test kümesi bu dört sınıflandırıcıyı sıralayamaz.

Eğriler taramayla ilgili iki soruyu cevaplar. 59 kötü huylu test tümörünün hepsini yakalamak için LDA ve lojistik model 110 iyi huylu tümörün 31'ini, QDA 28'ini, 15-NN 48'ini de işaretlemek zorundadır. En çok 5 iyi huylu tümör işaretlenebiliyorsa LDA ve QDA 59 kötü huylu tümörün 56'sını, lojistik model 55'ini, 15-NN 53'ünü yakalar. Bu eşikler test kümesinden okunmuştur; bu yüzden sayılar, @sec:clf-knn kısmındaki $k$ seçimi gibi, iyimserdir.

Tarama için bir doktor, @prop:clf-cost-threshold önermesinin eşit olmayan maliyetler için söylediği gibi, eğri boyunca daha yüksek bir duyarlılığa doğru ilerlerdi. O önerme yalnızca iyi bir sıralama değil, iyi olasılıklar gerektirir. Bir sınıflandırıcının $0.8$ olasılığını verdiği noktaların yaklaşık $\%80$'i pozitifse, sınıflandırıcı kalibredir. AUC kalibrasyonu görmez ve olasılıkları yalnızca 16 değer alan 15-NN bu konuda kötü bir kılavuzdur.

## Neleri ele almadık

Karar ağaçları, rastgele ormanlar ve boosting uzayı kutulara böler ve oylama yapar. Sinir ağları öznitelikleri öğrenir ve @def:clf-softmax tanımındaki softmax ile biter. Öteki başlıca doğrusal sınıflandırıcı olan destek vektör makineleri Bölüm 11'dedir (@sec:krn-svm). Naif Bayes her $f_k$'yi tek boyutlu yoğunlukların bir çarpımı olarak kestirir. Test hatasını eğitim hatasıyla sınırlayan teori C12 Makine Öğreniminin Matematiği'ne aittir. Notlardaki kitaplar bunların hepsini ele alır.

::: check chk:clf-roc
1. Skorları her pozitifi her negatifin üstüne koyan bir sınıflandırıcının ROC eğrisi ve AUC'si nedir?
2. $s$ yerine $e^s$ koymak ROC eğrisini neden değiştirmez?
3. $c$ eşiği her skorun altındaysa duyarlılık ve özgüllük nedir?
:::
