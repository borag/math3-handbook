---
title: "Tablo ve noktalar olarak diziler"
source: content/S24-precalculus/08-sequence-limits/01-sql-tables.md
source_hash: "b0dd7cee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_1, a_2, a_3, \dots$ dizisi, S20'deki gibi, her $n \ge 1$ doğal sayısı için bir $a_n$ sayısı verir. Bazen hesap makinesindeki tuşa basışlarda olduğu gibi $n = 0$'dan başlarız. Bir dizi, $a_n = \frac{n + 1}{n}$ gibi bir formülle ya da $x_0 = 1$ ve $x_{n+1} = \cos x_n$ gibi bir indirgeme bağıntısıyla verilebilir. Bir dizinin nereye gittiğini tanımlamadan önce birçok diziye bakarız ve ne yaptıklarını anlatırız.

## Nokta olarak diziler

Bir dizinin tablosu $a_1, a_2, a_3, \dots$ terimlerini sıralar. Bir resim aynı anda daha çoğunu gösterir. Her $n$ için $(n, a_n)$ noktasını çizeriz: $n$ yatay, $a_n$ düşey eksendedir. Noktalar, aralarına çizeceğimiz bir eğri üzerinde durmaz, çünkü bir dizinin doğal sayılar arasında değeri yoktur.

@fig:sql-kinds dört davranış türünü gösteriyor. (a) ve (b) durumlarında noktalar, 1 yüksekliğindeki kesikli doğruya yaklaşır: (a) durumunda bir yandan, (b) durumunda iki yandan. (c) durumunda noktalar hiç yerleşmez: iki yükseklik arasında sıçrayıp durur. (d) durumunda noktalar yavaş yavaş yükselir ama hiçbir yüksekliğin altında kalmaz: $n > 10\,000$ olur olmaz $\sqrt{n} > 100$ olur. (a) ve (b) dizilerinin limitinin 1 olduğunu, (c) dizisinin limitinin olmadığını ve (d) dizisinin sonsuza ıraksadığını söyleyeceğiz.

::: figure fig:sql-kinds {fig=s24-sql-kinds width=0.95}
$n = 1, \dots, 20$ için dört dizi. (a) $\frac{n+1}{n} = 1 + \frac1n$ terimleri 1'e doğru düşer. (b) $1 + \frac{(-1)^n}{n}$ terimleri 1'in iki yanına sıçrar ve ona yaklaşır. (c) $(-1)^n$ terimleri sonsuza kadar $-1$ ile 1 arasında sıçrar. (d) $\sqrt{n}$ terimleri her sınırı aşarak yükselir.
:::

::: example ex:sql-describe (Bir diziyi okumak)
$a_n = \left(\frac12\right)^n$, $b_n = \frac{(-1)^n}{n}$ ve $c_n = \frac{n^2}{n + 1}$ dizilerini anlatın.

$a_n$ terimleri $\frac12, \frac14, \frac18, \dots$ biçimindedir. Pozitiftirler, her biri öncekinin yarısıdır ve 0'a yaklaşırlar. $b_n$ terimleri $-1, \frac12, -\frac13, \frac14, \dots$ biçimindedir. Her adımda işaret değiştirirler ve 0'a iki yandan yaklaşırlar. $c_n$ terimleri $\frac12, \frac43, \frac94, \frac{16}{5}, \dots$ biçimindedir. $\frac{n^2}{n + 1} = n - 1 + \frac{1}{n + 1}$ olduğu için, $n - 1$'in biraz üstünde dururlar ve her sınırı aşarak yükselirler.
:::

## İndirgeme bağıntıları ve örümcek ağları

Hesap makinesi oyunu şu biçimde bir kural kullanır:
$$ x_{n+1} = g(x_n), $$
burada $g$ bir fonksiyon, $x_0$ ilk terimdir. S20'de sayı dizileri için böyle kurallarla karşılaşmıştık. Burada $g$ fonksiyonlarımızdan biridir ve bir resim terimlerin nereye gittiğini gösterir.

::: definition def:sql-cobweb (Bir indirgeme bağıntısının örümcek ağı)
$y = g(x)$ fonksiyonunun grafiğini ve $y = x$ doğrusunu çizin. $(x_0, 0)$ noktasından başlayın. Grafiğe kadar yukarı ya da aşağı gidin: $(x_0, x_1)$ noktasına varırsınız. $y = x$ doğrusuna kadar yatay gidin: $(x_1, x_1)$ noktasına varırsınız. Yineleyin: grafiğe kadar yukarı ya da aşağı, doğruya kadar yatay. Bu yola kuralın *örümcek ağı* denir. Yolun doğru üzerindeki köşeleri $(x_n, x_n)$ noktalarıdır.
:::

Doğruya doğru atılan yatay adım, çıktı $x_{n+1}$'i bir sonraki girdiye çevirir. Terimler bir $L$ sayısına yaklaşıyorsa, yol $(L, L)$ noktasına yaklaşır. Bu nokta hem grafiğin hem doğrunun üzerindedir, dolayısıyla $g(L) = L$ olur.

@fig:sql-cobweb (a) içinde $\cos x$ grafiği doğruyu kestiği yerde düşer ve yol, kesişimin çevresinde kare biçimli bir sarmal çizer. Hesap makinesindeki terimlerin $0.739$'un bir üstüne bir altına sıçramasının nedeni budur. (b) içinde grafik kesişimde yükselir ve yol ona bir merdiven gibi tek yandan yaklaşır.

::: figure fig:sql-cobweb {fig=s24-sql-cobweb width=0.95}
(a) $x_0 = 1$ ile $x_{n+1} = \cos x_n$ kuralının örümcek ağı, $0.739$'daki kesişimin çevresinde içe doğru sarılır. (b) $x_0 = 3$ ile Heron kuralı $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$ örümcek ağı, $\sqrt2$'deki kesişime bir merdiven gibi iner.
:::

## Karekökler için Heron yöntemi

İskenderiyeli Heron, birinci yüzyılda, hesap makinelerinde hâlâ kullanılan bir kuralla karekökleri hesapladı. $\sqrt2$'yi bulmak için $x > 0$ olacak şekilde bir tahmin alın. $x$ çok büyükse $\frac{2}{x}$ çok küçüktür, çünkü çarpımları 2'dir. Ortalamaları daha iyi bir tahmindir.

::: example ex:sql-heron (2'nin karekökü için Heron kuralı)
$x_0 = 1$ ve $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$ olsun. O zaman
$$ x_1 = 1.5, \quad x_2 = 1.416\,666\,7, \quad x_3 = 1.414\,215\,7, \quad x_4 = 1.414\,213\,562\,4. $$
$\sqrt2 = 1.414\,213\,562\,37\ldots$ olduğundan $x_4$ tahmini, dört adımdan sonra ondalık noktadan sonra 11 basamağa kadar doğrudur.
:::

Hata bu kadar hızlı nasıl küçülüyor? Her $x > 0$ için
$$ \frac12\left(x + \frac{2}{x}\right) - \sqrt2 = \frac{x^2 - 2\sqrt2\,x + 2}{2x} = \frac{\left(x - \sqrt2\right)^2}{2x}. $$
Böylece
$$ x_{n+1} - \sqrt2 = \frac{\left(x_n - \sqrt2\right)^2}{2x_n}. $$
Sağ taraf hiçbir zaman negatif değildir, bu yüzden $x_1$'den itibaren her tahmin en az $\sqrt2$ kadardır ve o zaman $2x_n > 2$ olur. Yeni hata, eski hatanın karesinin yarısından azdır. $0.002$'lik bir hata $0.000\,002$'den küçük olur, $10^{-6}$'lık bir hata $10^{-12}$'den küçük olur. Doğru rakamların sayısı her adımda yaklaşık iki katına çıkar.

::: pitfall pit:sql-table (İlk terimler yanıltabilir)
İlk terimlerin tablosu bir dizinin nereye gittiğini düşündürür ama hiçbir şeyi ispatlamaz. $a_n = \frac{1000^n}{n!}$ terimleri $1000$, $500\,000$, yaklaşık $1.7 \cdot 10^8$ biçimindedir ve $n = 999$'a kadar büyümeyi sürdürür. Orada terimler 430'dan fazla basamaklıdır. Ama $n = 1000$'den itibaren her terim öncekinden küçüktür ve @sec:sql-growth kısmında bunların 0'a yaklaştığını göreceğiz. Soruyu yalnızca her $n$ için geçerli bir gerekçe çözer.
:::

::: check chk:sql-tables
1. $a_n = \frac{2n - 1}{n}$ dizisinin ilk beş terimini yazın ve noktaları anlatın.
2. $x_0 = 0$, $x_{n+1} = \sqrt{2 + x_n}$ dizisinin ilk beş terimini yazın. Terimler hangi sayıya yaklaşıyor gibi görünüyor?
3. $x_0 = 2$ ile Heron kuralı $x_{n+1} = \frac12\left(x_n + \frac{3}{x_n}\right)$ ile $x_1$ ve $x_2$'yi hesaplayın. Bunlar hangi sayının yaklaşık değerleridir?
4. Bir örümcek ağında terimler $L$'ye yaklaşırken yol hangi noktaya yaklaşır ve neden $g(L) = L$ olur?
:::
