---
title: "Eşit taksitlerle biriktirmek ve borçlanmak"
source: content/S18-exponentials-and-logarithms/05-compound-interest/04-cmpd-saving.md
source_hash: "83215cc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çok az kişi bir kez para yatırıp bekler. Çoğu kişi her yıl ya da her ay biraz biriktirir. Mai her yılın sonunda bir hesaba 1000 yatırıyor ve yıllık faiz $\%5$. 10 yıl sonra ne kadar parası olur? Her yatırım farklı sayıda yıl faiz kazanır, bu yüzden birçok kuvvetin toplamına ihtiyacımız var.

## Birçok yatırım

@fig:cmpd-deposits bir zaman çizgisinde 1000'lik dört yatırımı gösteriyor. 1. yılın sonundaki yatırım 3 yıl faiz kazanır ve $1000 \cdot 1.05^3$ olur. 2. yılın yatırımı $1000 \cdot 1.05^2$ olur, 3. yılın yatırımı $1000 \cdot 1.05$ olur ve son yatırımın faiz kazanmak için zamanı yoktur.

::: figure fig:cmpd-deposits {fig=s18-cmpd-deposits width=0.95}
Yıllık $\%5$ faizle, 1. ile 4. yılların sonlarında yatırılan 1000'lik dört yatırım. Her ok bir yatırımı 4. yılın sonuna taşır. Orada değeri $1000 \cdot 1.05^k$ olur ve $k$ kalan yıl sayısıdır. Dört değerin toplamı 4310.13 eder.
:::

Demek ki 4 yıl sonraki tutar $1000\left(1 + 1.05 + 1.05^2 + 1.05^3\right)$ olur. Bölüm 1'de 2'nin kuvvetlerini, toplamı iki katına çıkararak toplamıştınız (@prop:dbl-sum). Aynı fikir her çarpan için işe yarar.

::: proposition prop:cmpd-sum (Kuvvetlerin toplamı)
$m \ne 1$ olsun ve $n \ge 1$ bir doğal sayı olsun. O zaman şu eşitlik vardır:
$$ 1 + m + m^2 + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}. $$
:::

::: proof
Toplama $S$ diyelim. O zaman $mS = m + m^2 + \dots + m^{n-1} + m^n$ olur. İki toplamda $m, m^2, \dots, m^{n-1}$ terimleri ortaktır, bu yüzden çıkarınca bu terimler birbirini götürür:
$$ mS - S = m^n - 1. $$
Böylece $(m - 1)S = m^n - 1$ olur. $m \ne 1$ olduğu için $m - 1$'e bölebiliriz.
:::

$m = 2$ için bu, Bölüm 1'deki ikiye katlama toplamıdır: $1 + 2 + \dots + 2^{n-1} = 2^n - 1$.

::: proposition prop:cmpd-savings (Bir birikim planı)
Her yılın sonunda $n$ yıl boyunca $D$ tutarında bir yatırım yapılıyor ve yıllık faiz oranı $r > 0$. Son yatırımdan hemen sonra hesaptaki para şudur:
$$ S = D \cdot \frac{(1 + r)^n - 1}{r}. $$
:::

::: proof
Her $k$ için $k$. yılın yatırımı $n - k$ yıl faiz kazanır, bu yüzden sonunda değeri, @prop:cmpd-yearly gereğince, $D(1 + r)^{n-k}$ olur. $k$, $n$'den 1'e doğru inerken üs 0'dan $n - 1$'e çıkar. Böylece $m = 1 + r$ için $S = D\left(1 + m + \dots + m^{n-1}\right)$ olur. @prop:cmpd-sum gereğince $S = D \cdot \frac{m^n - 1}{m - 1}$ ve $m - 1 = r$'dir.
:::

Mai için $S = 1000 \cdot \frac{1.05^{10} - 1}{0.05} \approx 12\,577.89$. Hesaba 10 000 yatırdı, yani 2577.89 faizdir. 20 yıl sonra 20 000 yatırmış olur ve yaklaşık 33 065.95 parası olur. @fig:cmpd-savings faizin her yıl daha büyük bir pay aldığını gösteriyor.

::: figure fig:cmpd-savings {fig=s18-cmpd-savings width=0.9}
Mai'nin hesabı, 20 yıl boyunca her yılın sonunda; her yıl 1000 yatırılıyor ve faiz $\%5$. Her sütunun açık renkli kısmı yatırımların toplamı, koyu renkli kısmı faizdir. 20 yıl sonra faiz 13 065.95 olur ve yatırımların neredeyse üçte ikisi kadardır.
:::

## Bir krediyi geri ödemek

Kredi ters yönde işler. Leo yıllık $\%8$ faizle 10 000 kredi alıyor. 5 yıl boyunca her yılın sonunda aynı $R$ tutarını geri ödüyor. Her yıl borç önce $\%8$ büyür, sonra ödemesi onu azaltır. Hangi $R$ ödemesi borcu beşinci ödemeden sonra bitirir?

::: proposition prop:cmpd-loan (Bir kredinin kalan borcu)
Yıllık faiz oranı $r > 0$ olan bir $L$ kredisi, her yılın sonunda $R$ ödenerek geri ödeniyor. $m = 1 + r$ olsun. $k$. ödemeden hemen sonra kalan borç şudur:
$$ B_k = L m^k - R \cdot \frac{m^k - 1}{m - 1}. $$
$R = \dfrac{L r m^n}{m^n - 1}$ olduğunda borç $n$ ödemeden sonra sıfır olur.
:::

::: proof
$k + 1$. yılda borç $m B_k$ olur, sonra ödeme $R$ kadarını götürür, yani $B_{k+1} = m B_k - R$. Formül $k = 0$ için doğrudur, çünkü $B_0 = L$ ve kesir 0'dır. Formülün bir $k$ için doğru olduğunu varsayalım. O zaman şu eşitlik vardır:
$$ B_{k+1} = m\left(L m^k - R \cdot \frac{m^k - 1}{m - 1}\right) - R = L m^{k+1} - R \cdot \frac{m^{k+1} - m + (m - 1)}{m - 1}, $$
bu da $k + 1$ için formüldür. Demek ki formül her $k$ için doğrudur. Son olarak, $B_n = 0$ demek $L m^n = R \cdot \frac{m^n - 1}{r}$ demektir ve buradan $R$'yi buluruz.
:::

Leo için $R = \frac{10\,000 \cdot 0.08 \cdot 1.08^5}{1.08^5 - 1} \approx 2504.56$. 5 yılda $5 \cdot 2504.56 = 12\,522.80$ öder, yani kredi ona 2522.80 faize mal olur. @fig:cmpd-loan borcu gösteriyor. Borç faizle yükselir, her ödemeyle düşer ve ödemeler kazanır.

::: figure fig:cmpd-loan {fig=s18-cmpd-loan width=0.9}
Leo'nun 5 yıl boyunca borcu. Her yıl faiz borcu $\%8$ yükseltir ve 2504.56'lık ödeme onu azaltır. Ödemelerden hemen sonra borç 8295.44, 6454.51, 4466.30, 2319.04 ve 0 olur.
:::

::: example ex:cmpd-target (Bir hedef için biriktirmek)
Kim 8 yıl sonra 20 000'i olsun istiyor. Her yılın sonunda yıllık $\%4$ faizle aynı tutarı biriktirebiliyor. Her yıl ne kadar biriktirmelidir?

@prop:cmpd-savings gereğince $D \cdot \frac{1.04^8 - 1}{0.04} = 20\,000$ olur. Kesir yaklaşık 9.2142'dir, bu yüzden $D \approx \frac{20\,000}{9.2142} \approx 2170.56$ olur.
:::

::: check chk:cmpd-saving
1. $1 + 3 + 9 + \dots + 3^7$ toplamını @prop:cmpd-sum önermesiyle hesaplayın.
2. Her yılın sonunda 500 yatırılan, 6 yıllık ve yıllık $\%3$ faizli bir planın değerini bulun.
3. Yıllık $\%6$ faizli 4000'lik bir kredi, 3 eşit yıllık ödemeyle geri ödeniyor. Ödemeyi bulun.
4. @fig:cmpd-loan içindeki resimde ödeme aynı kalmasına rağmen borç neden her yıl daha fazla azalıyor?
:::
