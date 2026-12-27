---
title: İspat
source: content/S12-geometry-and-transformations/08-root-two/03-irr-proof.md
source_hash: "8f875a11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İspat, çift ve tek sayıları kullanır. Bir doğal sayı, bir $k$ doğal sayısı için $2k$ biçimindeyse çifttir, $2k + 1$ biçimindeyse tektir. Her doğal sayı ya çifttir ya tektir, ikisi birden olamaz.

::: proposition prop:irr-odd-square (Tek sayının karesi)
Tek sayının karesi tek sayıdır. Yani $p^2$ çiftse $p$ de çifttir.
:::

::: proof
$p = 2k + 1$ tek sayı olsun. O zaman
$$
p^2 = (2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1,
$$
ve bu sayı tektir. Şimdi $p^2$ çift olsun. $p$ tek olsaydı, ilk kısmın gösterdiği gibi $p^2$ de tek olurdu. Bu yüzden $p$ tek değildir, $p$ çifttir.
:::

@fig:irr-odd-square ilk kısmı noktalarla gösteriyor. Her satırında $2k + 1$ nokta olan $2k + 1$ satırlık bir kare, $k \times k$ noktalık dört bloktan, $k$ noktalık dört şeritten ve ortadaki bir noktadan oluşur. Ortadaki nokta olmazsa noktalar çiftler oluşturur.

::: figure fig:irr-odd-square {fig=s12-irr-odd-square width=0.4}
$k = 3$ için $7 \times 7$ noktalık bir kare. $3 \times 3$ noktalık dört blok, 3 noktalık dört şerit ve ortada bir nokta. Yani $7^2 = 4 \cdot 9 + 4 \cdot 3 + 1$ tek sayıdır.
:::

## Olmayana ergi yoluyla ispat

Sıradaki teoremin ispatı, sık karşılaşmadığınız bir biçimdedir. Bir cümlenin doğru olduğunu ispatlamak için onun yanlış olduğunu varsayın. Sonra adım adım akıl yürütün ve “bu sayı hem çift hem tek” gibi imkânsız bir cümleye ulaşın. Doğru bir akıl yürütme, doğru bir cümleden başlayıp imkânsız bir cümleye varamaz. Demek ki ilk varsayım yanlıştı ve cümle doğrudur. Bu biçime olmayana ergi yoluyla ispat denir.

::: theorem thm:irr-root-two ($\sqrt{2}$ bir kesir değildir)
$\left(\frac{p}{q}\right)^2 = 2$ olacak biçimde $p$ ve $q \ge 1$ doğal sayıları yoktur. Yani $\sqrt{2}$ bir kesir değildir.
:::

::: proof
Böyle sayılar olduğunu varsayın. Her kesrin bir en sade biçimi vardır, bu yüzden $\frac{p}{q}$'yü en sade biçimde seçebiliriz: $p$ ve $q$'nün 1'den büyük ortak bir böleni yoktur. @sec:irr-search içindeki gibi $p^2 = 2q^2$ olur. Yani $p^2$ çifttir ve @prop:irr-odd-square gereği $p$ çifttir. $p = 2m$ yazın. O zaman $4m^2 = 2q^2$ olur, yani $q^2 = 2m^2$. Şimdi $q^2$ çifttir, bu yüzden $q$ de çifttir. O zaman $p$ ve $q$'nün ortak böleni 2 olur. Bu, en sade biçimdeki bir kesir için imkânsızdır. Demek ki varsayım yanlıştır ve böyle bir kesir yoktur.
:::

@fig:irr-proof-chain ispatın adımlarını art arda gösteriyor. İlk kutu varsayımdır, son kutu ona ters düşer.

::: figure fig:irr-proof-chain {fig=s12-irr-proof-chain width=0.95}
@thm:irr-root-two ispatının adımları. Varsayım ilk kutudadır. Her ok bir adımdır. Son kutu kesrin en sade biçimde olmadığını söyler ve bu, ilk kutuyla çelişir.
:::

En sade biçimi neden isteriz? Onsuz, ispat yalnızca $p$ ve $q$'nün çift olduğunu gösterir. O zaman $\frac{p}{q} = \frac{p/2}{q/2}$ olur ve bu kesrin paydası daha küçüktür, bu yüzden aynı adımları yeniden yapabiliriz. Paydalar gittikçe küçülür ama $q \ge 1$ doğal sayısı sonsuza kadar küçülemez. En sade biçim, bütün bu adımları tek bir adımda toplar.

::: definition def:irr-irrational (İrrasyonel sayı)
Sayı doğrusu üzerinde olup rasyonel olmayan bir sayıya **irrasyonel sayı** denir.
:::

$\sqrt{2}$ pozitif bir sayıdır, bu yüzden rasyonel olsaydı bir $\frac{p}{q}$ kesri olurdu. @thm:irr-root-two gereği değildir. Demek ki $\sqrt{2}$ irrasyoneldir. Bu, kitap dizisindeki ilk irrasyonel sayıdır.

## Karelerle bir ispat

Resimlerle de bir ispat vardır. $p > q \ge 1$ doğal sayıları için $p^2 = 2q^2$ olduğunu varsayın ve bu özellikteki en küçük $p$ değerini alın. Kenarı $p$ olan bir kare çizin ve @fig:irr-squares-proof içindeki gibi köşelerinden ikisine kenarı $q$ olan iki kare yerleştirin.

::: figure fig:irr-squares-proof {fig=s12-irr-squares-proof width=0.45}
Kenarı $p$ olan bir kare ve karşılıklı köşelerinde kenarı $q$ olan iki kare. Bunlar kenarı $2q - p$ olan bir karede çakışır ve kenarı $p - q$ olan iki köşe karesini açıkta bırakır.
:::

Kenarı $q$ olan iki karenin toplam alanı $2q^2 = p^2$'dir, yani büyük karenin alanıdır. Bu yüzden iki kez kapladıkları alan, yani ortadaki karenin alanı, kaplamadıkları alana, yani iki köşe karesinin toplam alanına eşittir:
$$
(2q - p)^2 = 2(p - q)^2 .
$$
$2q - p$ ve $p - q$ doğal sayılardır. $q^2 < p^2 < 4q^2$ olduğundan $q < p < 2q$ olur, bu yüzden ikisi de 0 değildir. Ayrıca $2q - p < p$'dir. Böylece daha küçük bir çözümümüz olur ve bu, $p$'nin seçimiyle çelişir.

::: check chk:irr-proof
1. $15^2$ çift mi tek mi? Hesaplamadan cevaplayın.
2. @thm:irr-root-two ispatında kesrin en sade biçimde olduğunu neden varsayabiliriz?
3. @fig:irr-squares-proof içinde $p = 17$ ve $q = 12$ alın. $2q - p$ ve $p - q$ değerlerini hesaplayın ve $(2q - p)^2$ ile $2(p - q)^2$'yi karşılaştırın.
:::
