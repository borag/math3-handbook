---
title: "Tuzaklar"
source: content/C5-data-analysis/06-model-selection/06-msel-pitfalls.md
source_hash: "d6894ac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çapraz doğrulama yalnızca, yanıtlara bakan her adım her katın içinde yinelenirse dürüsttür. Bu kısım, kolaya kaçmanın hatasının ne kadar büyük olabileceğini simüle edilmiş gürültü üzerinde gösterir; iç içe çapraz doğrulamanın bunu nasıl onardığını da gösterir.

## Katların dışında seçim

Yaygın bir analizde çok sayıda ölçüm ve az sayıda satır vardır. Analiz önce sınıflar arasında en çok farklılaşan ölçümleri tutar, sonra tutulan ölçümler üzerinde bir sınıflandırıcıya çapraz doğrulama uygular. Seçim, her katın daha sonra dışarıda tuttuğu satırlar dahil, bütün satırların etiketlerini kullanmıştır.

Hiçbir sinyal içermeyen veriler simüle ediyoruz. 1-50 tohumlarıyla üretilen 50 veri kümesinin her birinde 50 satır vardır. SplitMix64 üreteci, kümenin tohumuyla, şu sırayla üç şey çeker. Önce hilesiz bir parayla satır başına bir 0 ya da 1 etiketi, sonra satır başına 1000 standart normal öznitelik, sonra @alg:msel-kfold algoritmasındaki 10 kat gelir. Öznitelikler etiketlerden bağımsızdır, bu yüzden her sınıflandırıcının gerçek hata oranı 1/2'dir.

Sınıflandırıcı, en yakın sınıf ortalaması kuralıdır: bir satırı, tutulan özniteliklerinin ortalaması daha yakın olan sınıfa atar. İki sınıf ortalamasının farkı en büyük olan $m$ özniteliği tutar. Ona iki yolla çapraz doğrulama uygularız (@fig:msel-pitfall).

- Dışarıda: $m$ özniteliği 50 satırın hepsi üzerinde bir kez seçin, sonra kuralın bu öznitelikler üzerinde 10-katlı çapraz doğrulamasını yapın.
- İçeride: her katta $m$ özniteliği katın 45 eğitim satırı üzerinde seçin ve kuralı dışarıda tutulan 5 satır üzerinde ölçün.

::: figure fig:msel-pitfall {fig=c5-msel-pitfall width=0.85}
En yakın sınıf ortalaması kuralının simüle edilmiş gürültü üzerindeki 10-katlı çapraz doğrulama hata oranı, tutulan özniteliklerin $m$ sayısına karşı, logaritmik ölçekte. Her nokta, her biri 50 satırlı ve 1000 öznitelikli 50 veri kümesi üzerinden ortalamadır. Öznitelikler katların içinde seçildiğinde kestirim 1/2 olan gerçek hataya (noktalı) yakın kalır. Öznitelikler bütün satırlar üzerinde bir kez seçildiğinde 0'a doğru düşer.
:::

Seçim katların içindeyken ortalama hata oranı, olması gerektiği gibi, her $m$ için 0.47 ile 0.52 arasındadır. Seçim dışarıdayken $m = 1$ için 0.307, $m = 100$ için 0.010'dur. İkinci analiz, saf gürültü için neredeyse kusursuz bir sınıflandırıcı bildirirdi. 1000 gürültü özniteliğinin bazıları, verilen 50 satırın iki sınıfı arasında rastlantıyla farklıdır ve seçim onları, daha sonra öngöreceği satırların yardımıyla bulur.

::: pitfall pit:msel-select-outside (Çapraz doğrulamadan önce seçim)
Yanıtlarla yapılan her seçim katların içinde olmalıdır: ölçümlerin, derecenin, bir ağırlığın seçimi ve ayrıca veriyi kullanan standartlaştırma ya da değer atama. Bir seçim bütün satırlar üzerinde bir kez yapılırsa, çapraz doğrulama yöntemin yeni satırları ne kadar iyi öngördüğünü değil, seçimin bu satırlara ne kadar iyi uyduğunu ölçer. P2 aynı uyarıyı bir seçimden sonraki aralıklar için yaptı (@pit:ols-select-then-test).
:::

## İç içe çapraz doğrulama

Seçilen modelin hatası ikinci bir tuzaktır. @sec:msel-cv kısmında lassonun en küçük çapraz doğrulama hatası olan 0.422, 100 gürültülü değerin en küçüğüdür; bu yüzden, seçilen uyumun hatasının bir kestirimi olarak aşağıya doğru yanlıdır. Seçim ve kestirim farklı veriler gerektirir.

İkisi de aynı veri kümesinin içinde, **iç içe çapraz doğrulama** (nested cross-validation) ile yapılabilir. Dış döngü satırları $K$ kata ayırır. Her dış kat için, öteki satırlar üzerinde bir iç çapraz doğrulama modeli seçer, seçilen model bu satırlara uydurulur ve kaybı dış kat üzerinde ölçülür. Dış kayıpların ortalaması, seçim dahil, bütün işlemin hatasını kestirir. 10 dış kat, 10 iç kat ve 100 ağırlıkla $10 \cdot 10 \cdot 100$ uyum artı 10 yeniden uydurma gerekir.

Dış kestirim uydurulmuş bir modeli değil, bir işlemi ölçer. Her dış kat farklı bir ağırlık seçebilir. Son model, iç işlemin bütün satırlar üzerindeki seçimidir ve iç içe kestirim onun dürüst hatasıdır.

## Değiştirilebilir olmayan satırlar

Çapraz doğrulama, satırların bağımsız çekilişler olduğunu, dolayısıyla dışarıda tutulan bir satırın yeni bir satır gibi olduğunu varsayar. Yaygın iki durum bunu bozar.

- Zaman sırası. Satırlar zaman içindeki ölçümlerse, rastgele bir kat uyumun geçmişi öngörmek için geleceği kullanmasına izin verir. Zaman bloklarını dışarıda tutun ve yalnızca daha önceki bloklara uydurun.
- Gruplar. Birkaç satır aynı hastadan, aynı otomobil modelinden ya da aynı şarap üreticisinden geliyorsa, rastgele bir kat bir grubun satırlarını iki yana da koyar. Grupları katlara bütün olarak atayın.

İki durumda da rastgele bir ayırma fazla küçük bir kestirim verir, çünkü uyum, öngördüğü satıra yakın satırlar görmüştür.

::: check chk:msel-pitfalls
1. Bir program 1199 eğitim şarabının hepsini standartlaştırır ve sonra 10-katlı çapraz doğrulama yapar. Birinci katın standartlaştırmasına, katılmaması gerektiği hâlde hangi satırlar katılmıştır?
2. @fig:msel-pitfall içinde, seçim katların içindeyken bulunan hata, $m$ büyüdükçe neden 1/2'nin altına düşmez?
3. 5 dış kat, 10 iç kat ve 20 modellik bir ızgarayla iç içe çapraz doğrulama kaç uyum gerektirir?
:::
