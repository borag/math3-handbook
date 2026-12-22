---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/04-extremal/exercises.md
source_hash: "6e34dba5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:xtr-choose {level=1}
Her önerme için onu ispatlayan bir ekstremal nesne söyleyin ve ispatı verin. (a) Köşe sayısı en az iki olan her ağacın derecesi 1 olan bir köşesi vardır. (b) Düzlemde, hepsi aynı doğru üzerinde olmayan sonlu bir nokta kümesinde, üçgeninin ne içinde ne de kenarlarında kümenin başka bir noktası bulunan üç nokta vardır. (c) Pozitif tam sayılardan oluşan boş olmayan hiçbir kümede, her elemanın kendinden küçük iki elemanın toplamı olması özelliği sağlanmaz.
:::

::: exercise exr:xtr-integer-board {level=1}
@ex:xtr-board içinde karelerde doğal sayılar yerine tam sayılar olsun. (a) Her sayı en az $-10$ ise sonucun yine geçerli olduğunu gösterin. (b) Metindekinden başka, hiçbir satırın ve hiçbir sütunun sabit olmadığı, tam sayılarla bir etiketleme verin ve ispatın hangi adımının bozulduğunu söyleyin.
:::

::: exercise exr:xtr-path-length {level=1}
$G$, $\delta(G) = d \ge 1$ olan bir çizge olsun. $G$'nin en az $d$ ayrıtlı bir yolu olduğunu gösterin. $\delta(G) = d$ olan ve hiçbir yolunun $d$'den çok ayrıtı olmayan bir çizge verin.
:::

::: exercise exr:xtr-imo1988-chain {level=1}
$(240, 27)$ ikilisinin, bir $k$ tam sayısı için $a^2 + b^2 = k(ab + 1)$ eşitliğini sağladığını kontrol edin ve $k$'yı bulun. Kısım 4'teki inişi bu ikiliden başlatın ve $(0, \sqrt k)$ ya da $(\sqrt k, 0)$ ile bittiğini kontrol edin.
:::

::: exercise exr:xtr-rearrange-small {level=1}
$a = (1, 2, 3, 4)$ için, $1, 2, 3, 4$ sayılarının tüm $c$ sıralamaları üzerinde $a_1 c_1 + a_2 c_2 + a_3 c_3 + a_4 c_4$ toplamının en küçük ve en büyük değerini bulun. Kaç sıralama en küçük değeri verir?
:::

::: exercise exr:xtr-pie-even {level=1}
@ex:xtr-pie içindeki pasta savaşında kişi sayısı çift ise herkesin vurulmuş olabileceğini gösterin.
:::

::: exercise exr:xtr-descent-three {level=2}
$x^2 + y^2 = 3z^2$ denkleminin, $x = y = z = 0$ dışında tam sayılarda çözümü olmadığını gösterin. (3 modülünde karelere bakın ve $\lvert z \rvert$ değeri pozitif ve en küçük olan bir çözüm alın.)
:::

::: exercise exr:xtr-sqrt-three {level=2}
$\sqrt3$ sayısının irrasyonel olduğunu Kısım 4'teki gibi bir inişle ispatlayın: $\sqrt3 = a/b$ eşitliğinden, $\sqrt3$ için, paydası daha küçük bir pozitif sayı olan bir kesir kurun.
:::

::: exercise exr:xtr-pie-five {level=2}
@ex:xtr-pie içindeki pasta savaşında hiç kimsenin beşten çok pastayla vurulmadığını gösterin. ($A$ ve $B$ ikisi de $P$'ye atıyorsa $APB$ açısına bakın.)
:::

::: exercise exr:xtr-polygon {level=2}
Düzlemde en az üç tane olmak üzere sonlu sayıda nokta var ve hiçbir üçü bir doğru üzerinde değil. Köşeleri tam olarak bu noktalar olan ve kenarları kesişmeyen bir çokgen olduğunu gösterin. (En alttaki noktadan başlayın.)
:::

::: exercise exr:xtr-max-principle {level=2}
$m \times n$ bir tahtanın her karesinde bir gerçek sayı var. Tahtanın kenarında olmayan her sayı, dört komşusunun ortalamasıdır. Tahtadaki en büyük sayının kenarda durduğunu gösterin.
:::

::: exercise exr:xtr-rearrange-max {level=2}
@ex:xtr-rearrange içinde $a_1 c_1 + \dots + a_n c_n$ toplamının $c_1 \le c_2 \le \dots \le c_n$ iken en büyük olduğunu gösterin. Buradan, iki liste de artan olduğunda $a_1 b_1 + a_2 b_2 + \dots + a_n b_n \ge a_1 b_n + a_2 b_{n-1} + \dots + a_n b_1$ olduğunu çıkarın.
:::

::: exercise exr:xtr-matching-code {level=2 compute=true}
examples/D11/uncross programını kullanın. $n$ sayısının 3'ten 7'ye kadar olan değerleri için, rastgele $n$ kırmızı ve $n$ mavi noktadan oluşan kümeler için, rastgele bir eşlemeden başlayan kesişme giderme sürecinin ne sıklıkla uzunluğu en küçük olan eşlemede durduğunu bulun. Karşılaştığınız en büyük takas sayısını da bulun.
:::

::: exercise exr:xtr-lean {level=2 lean=true}
Mathlib'li Lean 4'te `Finset.exists_max_image` kullanarak, boş olmayan sonlu bir gerçek sayı kümesinin her elemandan büyük ya da ona eşit bir elemanı olduğunu ispatlayın. Sonra `WellFounded.min` kullanarak, doğal sayıların boş olmayan her kümesinin bir en küçük elemanı olduğunu ifade edin ve iki ifadeyi @def:xtr-extremal-principle tanımının 2. adımıyla karşılaştırın.
:::

::: exercise exr:xtr-area-four {level=3}
Düzlemde sonlu sayıda nokta var, hepsi aynı doğru üzerinde değil ve köşeleri bu noktalar arasında olan her üçgenin alanı en çok 1. Bütün noktaların alanı en çok 4 olan bir üçgenin içinde olduğunu gösterin. (Alanı en büyük olan bir üçgen alın.)
:::

::: exercise exr:xtr-de-bruijn-erdos {level=3}
$S$, düzlemde $n \ge 3$ noktalı, hepsi aynı doğru üzerinde olmayan bir küme olsun. $S$'nin en az $n$ doğrusu olduğunu gösterin. (@thm:xtr-sylvester-gallai teoremini ve $n$ üzerinden tümevarımı kullanın: sıradan bir doğrunun bir noktasını çıkarın.)
:::

::: exercise exr:xtr-empty-circle {level=3}
Düzlemde en az üç tane olmak üzere sonlu sayıda nokta var ve hepsi aynı doğru üzerinde değil. Noktalardan üçünden geçen ve içinde bu noktalardan hiçbiri bulunmayan bir çember olduğunu gösterin. (En yakın bir $A$, $B$ çifti alın, sonra $ACB$ açısını en büyük yapan bir $C$ noktası alın.)
:::

::: exercise exr:xtr-even-cycle {level=3}
$G$, $\delta(G) \ge 3$ olan bir çizge olsun. $G$'nin uzunluğu çift olan bir döngüsü olduğunu gösterin. (En uzun bir yol ve onun ilk köşesinin üç komşusunu alın.)
:::

::: exercise exr:xtr-imo2007 {level=3}
$a$ ve $b$, $4ab - 1$ sayısı $(4a^2 - 1)^2$ sayısını bölecek biçimde pozitif tam sayılar olsun. $a = b$ olduğunu gösterin. Bu, IMO 2007'nin 5. problemidir [@imo2007].
:::

::: exercise exr:xtr-hesse {level=4 source=kelly1986}
Karmaşık projektif düzlemin bir noktası, hepsi 0 olmayan karmaşık sayılardan oluşan bir $(x, y, z)$ üçlüsüdür; birbirinin katı olan üçlüler aynı noktayı verir. Üç nokta, üçlülerinin $3 \times 3$ determinantı 0 olduğunda bir doğru üzerindedir. $\omega = e^{2\pi i/3}$ olsun ve $\zeta$, $\{1, \omega, \omega^2\}$ kümesinden olmak üzere $(0, 1, -\zeta)$, $(-\zeta, 0, 1)$ ve $(1, -\zeta, 0)$ dokuz noktasını alın. Bu dokuz noktadan ikisinden geçen her doğrunun üçüncü bir nokta içerdiğini, yani Sylvester-Gallai teoreminin karmaşık sayılar üzerinde geçersiz olduğunu gösterin. Doğru sayısını bulun.
:::

## Konuşalım

- Ekstremal ilkenin üç adımı, bir nicelik seçmek, ekstremal bir nesnenin var olduğunu kontrol etmek ve onu kullanmaktır. Bu bölümden üç ispat alın ve bir arkadaşınızla her birinde hangi adımın en zor olduğunu, ilk olarak hangi yanlış nicelikleri deneyeceğinizi konuşun.
- Kısım 5 bir ispatı iki yoldan anlattı: en küçük bir eşleme ve uzunluğu azaltan bir süreç. Bu bölümde ya da Bölüm 3'te iki yoldan da anlatılabilen başka bir ispat bulun ve her yolun, diğerinin vermediği neyi verdiğini tartışın.
- Kelly'nin Sylvester-Gallai teoremi ispatını bir arkadaşınıza öğretin. Bir nokta ve bir doğru seçimini göstermeden önce ondan en yakın nokta çiftini denemesini isteyin ve bunun neden başarısız olduğunu kendisinin bulmasına izin verin.
- Küçük proje: rastgele bir nokta kümesi alan, bütün doğrularını bulan ve sıradan doğruları sayan bir program yazın. $n$ noktalı birçok küme için sayıları $n/2$ ile karşılaştırın ve iki doğru üzerindeki noktalar gibi, az sayıda sıradan doğrusu olan kümeler arayın.
