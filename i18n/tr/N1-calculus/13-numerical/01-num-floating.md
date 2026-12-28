---
title: Kayan noktalı sayılar
source: content/N1-calculus/13-numerical/01-num-floating.md
source_hash: "04600d5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Go'ya, Python'a ya da bütün basamakları gösteren bir hesap tablosuna `0.1 + 0.2` yazın. Cevap `0.30000000000000004` çıkar ve `0.1 + 0.2 == 0.3` testi “yanlış” (false) değerini verir. Bilgisayar gerçek sayıların çoğunu küçük bir hatayla saklar ve her işlem bir küçük hata daha ekler. Bu kısım bu hatalar için bir sınır ispatlar ve bölümün geri kalanı yalnızca bu sınırı kullanır.

Go'da bir program, bir gerçek sayıyı `float64` tipinde saklar. Bu tip, IEEE 754 standardının binary64 biçimidir. Biçim 64 bitten oluşur: biri işaret için, 11'i 2'nin bir kuvveti için, 52'si basamaklar için.

::: definition def:num-float (Kayan noktalı sayı)
`float64` türünden bir **kayan noktalı sayı** (floating point number), $0$ ya da $x = \pm m \cdot 2^{e}$ biçiminde bir sayıdır. Burada $m$ ve $e$ tam sayılardır, $2^{52} \le m < 2^{53}$ ve $-1074 \le e \le 971$ koşulları sağlanır. $m$ tam sayısının 53 ikili basamağı vardır. Bunlar $x$'in anlamlı basamaklarıdır.
:::

::: lean def:num-float
:::

2'nin her kuvveti bir kayan noktalı sayıdır, $3$ de öyledir. $0.1$ ise değildir: ikili açılımı $0.000110011001100\ldots$ sona ermez, oysa $m$ ve $e$ tam sayılarıyla yazılan $m \cdot 2^e$ sayısının açılımı her zaman sonludur. En büyük kayan noktalı sayı $(2^{53} - 1) \cdot 2^{971} \approx 1.8 \cdot 10^{308}$'dir. Tanımdaki en küçük pozitif sayı $2^{52} \cdot 2^{-1074} = 2^{-1022}$'dir. Biçimde ayrıca daha az basamaklı daha küçük sayılar, iki sonsuz ve NaN (“sayı değil”) değeri vardır. Bu bölüm bunlara ihtiyaç duymaz.

$2^E$ ile $2^{E+1}$ arasındaki kayan noktalı sayılar, $k = 0, 1, \dots, 2^{52}$ için $2^E + k \cdot 2^{E - 52}$ sayılarıdır. Bunlar eşit aralıklıdır ve aralık $2^{E - 52}$'dir. 1 ile 2 arasında aralık $2^{-52} \approx 2.22 \cdot 10^{-16}$'dır. $2^{53}$ ile $2^{54}$ arasında aralık 2'dir. Yani aralık sayıyla birlikte büyür, ama aralığın sayıya bölümü $2^{-53}$ ile $2^{-52}$ arasında kalır. “53 anlamlı ikili basamak” sözünün anlamı budur. Bu, yaklaşık 16 ondalık basamaktır.

En küçük ve en büyük kayan noktalı sayı arasında kalan bir $x$ gerçek sayısı, $x$'e en yakın kayan noktalı sayı olan $\operatorname{fl}(x)$ olarak saklanır. $x$ iki kayan noktalı sayının tam ortasında kalırsa kural, $m$'si çift olanı seçer.

::: proposition prop:num-rounding (Yuvarlama hatası bağıldır)
$u = 2^{-53}$ olsun. $2^{-1022} \le \lvert x \rvert \le (2^{53} - 1) \cdot 2^{971}$ koşulunu sağlayan her gerçek $x$ için $\lvert \delta \rvert \le u$ olan ve şunu sağlayan bir $\delta$ vardır:
$$ \operatorname{fl}(x) = x (1 + \delta) . $$ {#eq:num-rounding}
:::

::: proof
$x > 0$ olsun; $x < 0$ için $-x$ kullanın. $2^E \le x < 2^{E+1}$ olacak şekilde $E$ tam sayısını seçin. $[2^E, 2^{E+1}]$ içindeki kayan noktalı sayılar birbirinden $2^{E - 52}$ uzaklıktadır (üst uçta $x$ en büyük kayan noktalı sayıdan büyük değildir ve bu sayı üst komşu olarak görev yapar). Böylece $x$, aralarındaki uzaklık $2^{E - 52}$ olan iki komşunun arasında yer alır ve yakın olan komşu bu uzaklığın en çok yarısı kadar uzaktadır:
$$ \lvert \operatorname{fl}(x) - x \rvert \le 2^{E - 53} \le 2^{-53} x . $$
$\delta = (\operatorname{fl}(x) - x)/x$ alın. O zaman $\lvert \delta \rvert \le 2^{-53} = u$ olur ve $\operatorname{fl}(x) = x(1 + \delta)$ elde edilir.
:::

::: lean prop:num-rounding
:::

$u$ sayısı `float64` için birim yuvarlama (unit roundoff) değeridir. Sınır bağıldır: $10^{20}$ civarındaki bir sayı yaklaşık $10^{4}$ hatayla, $10^{-20}$ civarındaki bir sayı yaklaşık $10^{-36}$ hatayla saklanır. İki hata da sayının yaklaşık $u$ katıdır.

::: remark rem:num-ieee (Her işlem bir kez yuvarlanır)
IEEE 754 standardı @prop:num-rounding sonucundan daha fazlasını ister [@goldberg1991; @higham2002, Bölüm 2]. İki kayan noktalı sayı $x$ ve $y$ için hesaplanan toplam, kesin toplamın bir kez yuvarlanmış hâli olan $\operatorname{fl}(x + y)$'dir. Aynısı $x - y$, $xy$, $x/y$ ve $\sqrt{x}$ için de geçerlidir. Böylece sonuç @prop:num-rounding içindeki aralıkta kaldığı sürece her işlemin bağıl hatası en çok $u$'dur.
:::

$0.1$ ve $0.2$'nin saklanan değerleri biraz büyüktür ve kesin toplamları, $0.3$ yakınındaki iki komşusundan üsttekine yuvarlanır. Bu da `0.30000000000000004` olarak yazdırılır. $1 + 2^{-53}$ sayısı $1$ ile $1 + 2^{-52}$ arasının tam ortasındadır ve $m = 2^{52}$ değeri çift olan $1$'e yuvarlanır. Bu yüzden toplama birleşmeli değildir:
$$ (1 + 2^{-53}) + 2^{-53} = 1 , \qquad 1 + (2^{-53} + 2^{-53}) = 1 + 2^{-52} . $$

Bir yuvarlama hatası küçüktür. Ama birbirine çok yakın iki sayının farkı, onların mutlak hatasını korur ve büyüklüklerinin çoğunu kaybeder. $f(x) = x^3$ için
$$ q(h) = \frac{(1 + h)^3 - 1}{h} = 3 + 3h + h^2 $$
fark bölümü, $h \to 0$ iken $f'(1) = 3$'e yakınsar. $3h + h^2$ kesme hatası, $h$ azaldıkça azalır. `float64` içinde $(1 + h)^3$ sayısı yaklaşık $u$ kadar bir hata taşır, çıkarma bu hatayı korur ve $h$'ye bölme onu yaklaşık $u/h$ büyüklüğünde bir yuvarlama hatasına çevirir. Bu hata $h$ azaldıkça büyür (@fig:num-float-difference).

::: figure fig:num-float-difference {fig=n1-float-difference width=0.75}
`float64` içinde hesaplanan $q(h) = ((1 + h)^3 - 1)/h$ fark bölümünün $\lvert q(h) - 3 \rvert$ hatası; $h$ değeri $1$'den $10^{-15}$'e kadar, iki eksen de 10'un kuvvetleri ölçeğinde. Sağda hata $3h$ kesme hatasını izler. Solda $2u/h$ yuvarlama hatasını izler. En küçük hata olan $4.0 \cdot 10^{-9}$, $\sqrt{u}$ yakınındaki $h = 10^{-8}$ noktasındadır. $h = 10^{-15}$ noktasında hata $0.33$'tür.
:::

En iyi adım iki hatayı dengeler: $3h \approx u/h$ eşitliği $h \approx \sqrt{u/3} \approx 6 \cdot 10^{-9}$ verir ve hata $\sqrt{u} \approx 10^{-8}$ civarındadır. Yani `float64` içinde bir fark bölümü, $h$ ne kadar küçük alınırsa alınsın, 16 değil yaklaşık 8 doğru basamak verir.

Her sayısal yöntemde bu iki tür hata vardır. Bu bölümün teoremleri yöntem hatasını sınırlar; bu, kesin gerçek sayılar hakkında bir ifadedir. Bu bölümdeki yöntemlerin çoğunun yuvarlama hataları sayıların büyüklüğünün $u$ katı civarında kalır. Kalmadıkları yerde metin bunu belirtir.

::: pitfall pit:num-equality
Hesaplanan iki sayının eşitliğini test etmeyin. `x == 0.3` testi `x = 0.1 + 0.2` için başarısız olur ve 0'dan başlayan bir `for x != 1 { x += 0.1 }` döngüsü hiç durmaz. Sayıların büyüklüğüne uygun bir toleransla karşılaştırın: $\tau$, $u \lvert y \rvert$ değerinin birkaç katı ya da daha fazlası olmak üzere $\lvert x - y \rvert \le \tau$ koşulunu kullanın. Döngüleri bir sayaçla ya da bir eşitsizlikle durdurun.
:::

::: check chk:num-floating
1. $10^6$ yakınında kayan noktalı sayıların aralığı nedir? $10^{-3}$ yakınında?
2. $1 + 2^{-52}$ bir kayan noktalı sayı mıdır? $\operatorname{fl}(1 + 3 \cdot 2^{-54})$ nedir?
3. @fig:num-float-difference içinde $h = 10^{-12}$ için hata $2.7 \cdot 10^{-4}$'tür. Bunu $2u/h$ ile karşılaştırın.
:::
