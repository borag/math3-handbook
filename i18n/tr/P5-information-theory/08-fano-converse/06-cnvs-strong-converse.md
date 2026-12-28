---
title: Güçlü karşıt
source: content/P5-information-theory/08-fano-converse/06-cnvs-strong-converse.md
source_hash: "7b1d4099"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zayıf karşıt bir kapıyı açık bırakır. 0.6 oranı için, bütün blokların $\%88$'inde doğru cevap veren bir koda izin verir. Büyük bir blok uzunluğu için böyle bir kod yoktur ve kümelerin bir sayımı nedenini gösterir.

Gürültüsü 0.1 olan ikili simetrik kanalı ve $n = 1000$'i alın. Sabit bir kod kelimesi için yaklaşık 100 bit değişir ve değişen biti tam olarak 100 tane olan bir çıktı kelimesinin olasılığı $0.1^{100} \cdot 0.9^{900} = 2^{-469}$'dur. Demek ki durumların epeyce bir kısmında doğru cevap veren bir çözücü, her $D_m$ kümesinde yaklaşık $2^{469}$ kelimeye ihtiyaç duyar. Kümeler ayrıktır ve yalnızca $2^{1000}$ kelime vardır. Bu, yaklaşık $2^{531}$ mesaja yeter. Oranı 0.6 olan bir kodun $2^{600}$ mesajı vardır, dolayısıyla kümelerde ortalama en çok $2^{400}$ kelime vardır. Bu, ihtiyaç duyduklarının çok küçük bir parçasıdır.

@fig:cnvs-decoder iki durumu çiziyor. İspat bu sayımı kesinleştirir ve kelime sayısının yerine bir ağırlık koyar. Genel bir kanal için doğru ağırlık, bütün en iyi girdi dağılımlarının çıktı dağılımı olan $q^*$'ın çarpım dağılımıdır (@cor:cpty-minimax).

::: figure fig:cnvs-decoder {fig=p5-cnvs-decoder width=1.0 panels=2}
Ayrık $D_m$ kümelerine bölünmüş, bütün çıktı kelimelerinin uzayı. Diskler, kod kelimelerinin olası çıktılarıdır. Sol: az mesaj; her disk kendi kümesine sığar. Sağ: çok fazla mesaj; her küme, diskinin yalnızca küçük bir parçasını örter. Orada bir disk ve onun kümesi işaretlidir.
:::

$W(y \mid x) > 0$ olan bir $x$ harfi ve bir $y$ çıktısı için şöyle tanımlayın:
$$ i(x; y) = \log \frac{W(y \mid x)}{q^*(y)} . $$ {#eq:cnvs-density}
Burada $q^*(y) > 0$'dır, çünkü en iyi bir dağılım, ulaşılabilir olan her çıktıya ulaşır (@sec:cpty-kkt). $Y$'nin dağılımı $W_x$ ise $i(x; Y)$'nin ortalaması $D(W_x \,\Vert\, q^*)$'dır ve @cor:cpty-minimax gereğince bu en çok $C$'dir. $V$, bütün $x$ harfleri üzerinden, $i(x; Y)$'nin $W_x$ altındaki en büyük varyansı olsun. 0.1 gürültüsü için $q^*$ dağılımı düzgündür. $i$'nin değeri doğru bir bit için $\log 1.8 = 0.848$, yanlış bir bit için $\log 0.2 = -2.322$'dir. Demek ki iki harf için de ortalama 0.531 ve $V = 0.09 \cdot (\log 9)^2 = 0.904$'tür.

::: theorem thm:cnvs-strong-converse (Güçlü karşıt) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun ve $V$ yukarıdaki gibi olsun. Oranı $R$ olan her geri beslemesiz $(n, M)$ kodunun ortalama başarı olasılığı, her $\delta > 0$ için, en çok şudur:
$$ 2^{-n (R - C - \delta)} + \frac V{n \delta^2} . $$ {#eq:cnvs-strong}
Demek ki sabit bir $R > C$ oranı için bütün kodların ortalama hatası $n \to \infty$ iken 1'e yakınsar.
:::

::: proof
$Q(y^n) = \prod_i q^*(y_i)$ olsun. $m$ mesajı için $B_m$, şunu sağlayan bütün çıktı kelimelerinin kümesi olsun:
$$ W^n(y^n \mid x^n(m)) > 2^{n (C + \delta)} Q(y^n) . $$ {#eq:cnvs-bad-set}

*$B_m$ kümesi seyrektir.* $m$'yi gönderin ve $x_i$'ler $x^n(m)$'nin harfleri olsun. $Y_1, \ldots, Y_n$ çıktıları bağımsızdır ve $Y_i$'nin dağılımı $W_{x_i}$'dir. Yalnızca olasılığı pozitif olan kelimeler ortaya çıkar ve onlar için @eq:cnvs-bad-set, $\sum_i i(x_i; Y_i) > n (C + \delta)$ der. Toplamın ortalaması en çok $nC$, varyansı en çok $nV$'dir. Demek ki toplam, ortalamasının $n \delta$'dan daha fazla üstündedir ve @thm:chebyshev-inequality gereğince
$$ W^n(B_m \mid x^n(m)) \le \frac{nV}{(n \delta)^2} = \frac V{n \delta^2} . $$

*$B_m$'nin dışında.* Orada $W^n(y^n \mid x^n(m)) \le 2^{n (C + \delta)} Q(y^n)$'dir. Bunu $D_m$'nin, $B_m$'de olmayan kelimeleri üzerinden toplarız:
$$ W^n(D_m \mid x^n(m)) \le \frac V{n \delta^2} + 2^{n (C + \delta)} Q(D_m) . $$
$D_m$ kümeleri ayrıktır, bu yüzden $Q(D_m)$ sayılarının toplamı en çok 1'dir. $M = 2^{nR}$ mesaj üzerinden ortalama en çok @eq:cnvs-strong kadardır.

*Limit.* $R > C$ ve $\delta = \frac12 (R - C)$ olsun. Sınır $2^{-n (R - C)/2} + \frac{4V}{n (R - C)^2}$'dir ve 0'a yakınsar.
:::

@prop:cnvs-ml gereğince ek rastgelelik kullanan bir çözücü daha iyi değildir, bu yüzden sınır onun için de geçerlidir. “Kapasitenin üstünde hata 1'e yakınsar” türünden bir teoreme **güçlü karşıt** (strong converse) denir. Demek ki bu kanallar için kapasite keskin bir sınırdır. Bölüm 9'un gösterdiği gibi onun altında en iyi hata 0'a, üstünde ise en iyi hata 1'e yakınsar.

::: example ex:cnvs-strong-numbers (Uzun ne kadar uzundur?)
0.1 gürültüsünü alın. Her $n$ için en iyi $\delta$'yı bir programla seçeriz. Sayılar yukarı yuvarlanmıştır.

| $n$ | $R = 0.6$ | $R = 0.75$ |
| --- | --- | --- |
| 100 | sınır yok | 0.343 |
| 1000 | 0.243 | 0.0214 |
| 10000 | 0.0199 | 0.0020 |
| 100000 | 0.0020 | 0.0002 |

$R = 0.6$ ve $n = 100$ için formül her $\delta$'da 1'den büyüktür, bu yüzden hiçbir şey söylemez. $n = 1000$ için en iyi $\delta$ 0.0625'tir ve $R - C = 0.069$ aralığına yakındır. O zaman birinci terim 0.011'dir ve sınırın büyük kısmı Chebyshev eşitsizliğinden gelir.
:::

@fig:cnvs-strong sınırı üç uzunluk için gösteriyor. Daha uzun kodlarda düşüş kapasiteye daha yakındır.

::: figure fig:cnvs-strong {fig=p5-cnvs-strong width=1.0}
Gürültüsü 0.1 olan ikili simetrik kanalda ortalama başarı olasılığı için, her oranda en iyi $\delta$ ile @eq:cnvs-strong üst sınırı. İnce çizgi $n = 1000$, orta çizgi $n = 10\,000$, kalın çizgi $n = 100\,000$ içindir. Kesikli çizgi kapasitedir. Formülün 1'in üstünde olduğu yerde sınır hiçbir şey söylemez ve resim 1'i gösterir.
:::

Bütün varyanslar 0 ise ikinci terim yok olur ve $\delta$'yı 0'a götürebiliriz. 26 tuşlu daktilo için $q^*$ düzgündür ve her zaman $i(x; Y) = \log 13$'tür. Demek ki $M$ mesajlı her kod için başarı en çok $\frac{13^n}M$'dir.

## Nerede geçersiz kalır?

Güçlü karşıtın, uzun vadede aynı davranan bir kanala ihtiyacı vardır. Doğanın bir kez, 0.1 olasılıkla, bağlantının bütün blok için ölü olduğuna karar verdiğini ve o zaman her çıktının “?” işareti olduğunu varsayalım. Aksi durumda her bit ulaşır. Hiç kod kullanmayan bir gönderici $n$ kullanımda $n$ bit gönderir ve oranı 1'dir. Mesaj hakkındaki bilgi $0.9 \, n$ bittir, dolayısıyla bu oran kullanım başına bilginin üstündedir. Ama hata her büyük $n$ için yaklaşık 0.1'dir. Ne 0'a ne de 1'e yakınsar. @def:cnvs-achievable anlamında burada hiçbir pozitif oran ulaşılabilir değildir, çünkü $M \ge 2$ mesajlı her kodun hatası en az $0.1 \cdot \frac12$'dir. Demek ki 0.9 sayısı bir kapasite değildir. Böyle bir kanalın belleği vardır ve @sec:cnvs-opening kısmındaki listenin birinci durumu onun için gerçektir.

::: remark rem:cnvs-lists (Cevap listeleri) {lean="none: not in Mathlib"}
Çözücü en çok $L$ mesajlık bir listeyle cevap versin ve gönderilen mesaj listedeyse buna başarı deyin. Şimdi $D_m$, listesi $m$'yi içeren kelimelerin kümesidir ve her kelime bu kümelerin en çok $L$ tanesindedir. Demek ki $Q(D_m)$ sayılarının toplamı en çok $L$'dir ve ispatın geri kalanı aynıdır. @eq:cnvs-strong sınırı, $R$ yerine $R - \frac1n \log L$ ile geçerlidir. Uzunluğu $n$'ye göre üstel olarak büyümeyen bir liste en büyük oranı artırmaz. D5 (Kodlama Teorisi), en çok $\varrho n$ hatalı her desene karşı listeler için aynı biçimde bir sınır bulur: $1 - h(\varrho)$.
:::

::: remark rem:cnvs-exponent (Ne kadar hızlı?) {lean="none: not in Mathlib"}
Chebyshev eşitsizliği $\frac1n$ mertebesinde bir sınır verir. @exr:cnvs-exponent alıştırmasının Hoeffding eşitsizliğiyle gösterdiği gibi, gerçekte azalma üsteldir. Suguru Arimoto 1973'te $E > 0$ üssü için bir formülle birlikte $2^{-nE}$ biçiminde bir sınır verdi [@arimoto1973]. Karşıt, geri beslemeyle de geçerlidir ve @exr:cnvs-strong-feedback bunu ispatlamanızı ister.
:::

::: check chk:cnvs-strong-converse
1. 26 tuşlu daktilo için bir kodda $n = 10$ ve oran $\log 13 + 0.5$'tir. Başarı olasılığı ne kadar büyük olabilir?
2. $D_m$ kümeleri örtüşseydi ispatın hangi adımı bozulurdu?
3. Bir kanal için $C = 0.4$ ve $V = 1$'dir. $R = 0.6$ ve $n = 10\,000$ olan kodların başarısı için bir sınır verin. $\delta = 0.1$ kullanın.
4. Teorem, kapasitenin üstünde her bir mesajın başarı olasılığının küçük olduğunu söyler mi?
:::
