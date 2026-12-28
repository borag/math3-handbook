---
title: "İki oranı karşılaştırmak"
source: content/S22-statistics/09-confidence-intervals/06-cfi-difference.md
source_hash: "e16633af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok soru iki grubu karşılaştırır. Bu yıl otobüse geçen yıla göre daha çok kişi mi bindi? Kızlar arasında çalgı çalanlar, erkekler arasındakinden daha mı çok? Her grup bir örneklem oranı verir ve her örneklem oranının kendi şans hatası vardır. Bu kısımda farkın standart hatasını buluyoruz ve iki oranın farkı için bir güven aralığı kuruyoruz.

## Bir farkın yayılımı

Oranları $p_1$ ve $p_2$ olan iki evren alın. Birincisinden $n_1$ büyüklüğünde bir rastgele örneklem, ikincisinden $n_2$ büyüklüğünde bağımsız bir rastgele örneklem alın. İki örneklem oranına $\hat{p}_1$ ve $\hat{p}_2$ deyin. İstediğimiz parametre $p_1 - p_2$'dir ve doğal tahmin $\hat{p}_1 - \hat{p}_2$'dir.

::: theorem thm:cfi-difference (Bir farkın yayılımı)
Yerine koyarak çekilen bağımsız rastgele örneklemler için şu eşitlikler geçerlidir:
$$ E(\hat{p}_1 - \hat{p}_2) = p_1 - p_2 \quad \text{ve} \quad \operatorname{SE}(\hat{p}_1 - \hat{p}_2) = \sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}} . $$
:::

::: proof
Beklenen değerin doğrusallığından ve @thm:sdi-proportion teoreminden $E(\hat{p}_1 - \hat{p}_2) = E(\hat{p}_1) - E(\hat{p}_2) = p_1 - p_2$ olur. Demek ki $\hat{p}_1 - \hat{p}_2$, $p_1 - p_2$ için bir yansız tahmindir.

Yayılım için $Y = -\hat{p}_2$ yazın. O zaman $E(Y) = -p_2$ ve $Y - E(Y) = -(\hat{p}_2 - p_2)$ olur. Bunun karesi $(\hat{p}_2 - p_2)^2$'dir, bu yüzden $\operatorname{Var}(Y) = \operatorname{Var}(\hat{p}_2)$. Örneklemler bağımsızdır, bu yüzden $\hat{p}_1$ ve $Y$ bağımsızdır. @thm:sdi-variance-sum teoremi iki terimle şunu verir:
$$ \operatorname{Var}(\hat{p}_1 - \hat{p}_2) = \operatorname{Var}(\hat{p}_1) + \operatorname{Var}(\hat{p}_2) = \frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2} , $$
son adımda @thm:sdi-proportion teoremini kullandık. Standart hata, varyansın kareköküdür.
:::

Varyanslar, fark için de toplanır. Standart hatalar toplanmaz: farkın standart hatası $\operatorname{SE}(\hat{p}_1) + \operatorname{SE}(\hat{p}_2)$ toplamından küçüktür. Bu, şans hataları için Pisagor bağıntısıdır. İki hata bir dik üçgenin iki dik kenarı gibidir, farkın hatası da hipotenüs gibidir.

Fark normale yakın mıdır? İki örneklemin büyüklüğü aynı $n$ ise 1. örneklemin ilk çekilişini 2. örneklemin ilk çekilişiyle eşleyin ve böyle sürdürün. Her çift $D_i = X_i - Y_i$ değerini verir; bu değer $1$, $0$ ya da $-1$'dir. O zaman şu eşitlik geçerlidir:
$$ \hat{p}_1 - \hat{p}_2 = \frac{D_1 + D_2 + \cdots + D_n}{n} $$
Bu, aynı türden $n$ bağımsız çekilişin ortalamasıdır. Evren, 1. evrenin bir üyesi ile 2. evrenin bir üyesinden oluşan bütün çiftlerin listesidir. Bu yüzden Bölüm 8'deki merkezî limit teoremi geçerlidir ve $n$ büyük olduğunda $\hat{p}_1 - \hat{p}_2$ normale yakındır. Büyüklükler farklı olduğunda da, büyük örneklemler için fark normale yakındır, ama bu kitap o durumu ispatlamaz.

## Bir fark için aralık

Kısım 2'deki gibi, standart hatada $p_1$ ve $p_2$ yerine $\hat{p}_1$ ve $\hat{p}_2$ koyarız.

::: definition def:cfi-difference-interval (Oranların farkı için aralık)
Büyüklükleri $n_1$ ve $n_2$ olan bağımsız rastgele örneklemler için $p_1 - p_2$'nin %95 güven aralığı şudur:
$$ (\hat{p}_1 - \hat{p}_2) \pm 1.96\sqrt{\frac{\hat{p}_1(1 - \hat{p}_1)}{n_1} + \frac{\hat{p}_2(1 - \hat{p}_2)}{n_2}} . $$
:::

İki örneklemin her birinde en az 10 başarı ve 10 başarısızlık olduğunda bu aralığı kullanın. Başka düzeyler için 1.96 yerine Kısım 3'teki kritik değer $z^{*}$ değerini koyun.

::: example ex:cfi-bus (Otobüs)
Bir şehir, rastgele seçilmiş 500 yetişkine her hafta otobüse binip binmediğini soruyor. Birinci yıl yetişkinlerin %52'si “evet” diyor. İkinci yıl, 500 yetişkinden oluşan bağımsız bir rastgele örneklem %60 veriyor. İki standart hata şunlardır:
$$ \sqrt{\frac{0.52 \cdot 0.48}{500}} \approx 0.0223 \quad \text{ve} \quad \sqrt{\frac{0.60 \cdot 0.40}{500}} \approx 0.0219 . $$
Farkın standart hatası $\sqrt{0.0223^2 + 0.0219^2} \approx 0.0313$ ve hata payı $1.96 \cdot 0.0313 \approx 0.061$'dir. $p_2 - p_1$ için %95'lik aralık $0.08 - 0.061 = 0.019$ ile $0.08 + 0.061 = 0.141$ arasındadır. Aralığın tamamı 0'ın üstündedir, bu yüzden veriler otobüs kullanımının arttığını gösterir. Artış yaklaşık 2 ile 14 yüzde puan arasındadır.
:::

@fig:cfi-two içindeki resim aynı verileri iki biçimde gösteriyor. Solda iki yılın %95'lik aralıkları vardır. Sağda farkın %95'lik aralığı vardır.

::: figure fig:cfi-two {fig=s22-cfi-two width=1}
@ex:cfi-bus örneğindeki otobüs anketleri. (a) 1. yıl için %95'lik aralık 0.476 ile 0.564 arasında, 2. yıl için 0.557 ile 0.643 arasındadır; gri şeritte üst üste binerler. (b) Farkın %95'lik aralığı 0.019 ile 0.141 arasındadır ve 0'ı içermez.
:::

::: pitfall
İki oranı, aralıklarının üst üste binip binmediğine bakarak karşılaştırmayın. @fig:cfi-two içindeki resimde iki aralık üst üste biner ama farkın aralığı 0'ı içermez. Farkın hata payı yaklaşık 0.061'dir, iki hata payının toplamı ise yaklaşık 0.087'dir. İki aralığın üst üste binmesi, oranların eşit olabileceğini göstermez.
:::

Yöntem iki bağımsız örneklem ister. Aynı 500 yetişkin her iki yılda da cevap verirse iki oran bağımsız değildir ve @thm:cfi-difference geçerli olmaz.

::: check chk:cfi-difference
1. Rastgele seçilmiş 400 kızın %30'u bir çalgı çalıyor, bağımsız rastgele seçilmiş 400 erkeğin ise %20'si çalıyor. Fark için %95 aralığını bulun.
2. Birinci sorudaki aralık 0'ı içeriyor mu? Bu size ne söylüyor?
3. Farkın standart hatası neden iki standart hatanın toplamı değildir?
:::
