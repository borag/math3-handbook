---
title: Hikâyelerde yerine koyma
source: content/S14-linear-functions/07-substitution-method/04-sub-stories.md
source_hash: "3db8fbea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok hikâye bir niceliği başka bir niceliğe göre verir. Örnekler: “uzunluk, genişliğin üç katından 4 m eksiktir”, “bir yetişkin bileti bir çocuk biletinin iki katı tutar”, “bilyeler $3 : 5$ oranında paylaşılır”. Böyle bir cümle, bilinmeyenlerden birinin zaten yalnız olduğu bir denklem verir. Bu yüzden bir hikâye için çoğu zaman en doğal yöntem yerine koymadır. Bu kısımda hikâyeleri yerine koyma yöntemiyle çözüyoruz ve bir oranda paylaştırmak için bir kural ispatlıyoruz.

## Bir tarla

@fig:sub-field, iki kenarı tek bir cümleyle birbirine bağlanan bir tarlayı gösteriyor.

::: figure fig:sub-field {fig=s14-sub-field width=0.55}
Genişliği $x$ m ve uzunluğu $y = 3x - 4$ m olan bir tarla. Çevre uzunluğu 64 m'dir. Yerine koyma $x = 9$ ve $y = 23$ sonucunu verir.
:::

::: example ex:sub-field (Tarla)
Bir tarla dikdörtgen biçimindedir. Uzunluğu, genişliğinin üç katından 4 m eksiktir ve çevre uzunluğu 64 m'dir. Tarlanın genişliğini ve uzunluğunu bulun.

Adım 1. Genişliğe $x$ m, uzunluğa $y$ m deyin. Verilenler $y = 3x - 4$ ve $2x + 2y = 64$ denklemlerini verir. İlk denklemde $y$ zaten yalnızdır.

Adım 2. Yerine koyun: $2x + 2(3x - 4) = 64$.

Adım 3. Açın: $2x + 6x - 8 = 64$, yani $8x = 72$ ve $x = 9$.

Adım 4. O hâlde $y = 3 \times 9 - 4 = 23$.

Hikâyede kontrol edin: $3 \times 9 - 4 = 23$ ve $2 \times 9 + 2 \times 23 = 18 + 46 = 64$. Tarla 9 m genişliğinde ve 23 m uzunluğundadır.
:::

## Bir oranda paylaştırmak

S9'da bir niceliği şerit modeliyle bir [[ratio|oranda]] paylaştırdık. $s$ niceliğini $a : b$ oranında paylaştırmak, $x + y = s$ ve $x : y = a : b$ koşullarını sağlayan $x$ ile $y$'yi bulmak demektir. İkinci koşul $\frac{x}{y} = \frac{a}{b}$ olduğunu, yani $bx = ay$ olduğunu söyler. Yerine koyma, böyle her paylaşım için bir kural verir.

::: proposition prop:sub-ratio (Bir oranda paylaştırmak)
$a$ ve $b$ pozitif sayılar, $s$ de bir sayı olsun. $x + y = s$, $bx = ay$ sisteminin tam olarak bir çözümü vardır:
$$x = \frac{as}{a + b}, \qquad y = \frac{bs}{a + b}.$$
:::

::: proof
$a \neq 0$ olduğundan $bx = ay$ denklemi $y = \frac{bx}{a}$ verir. $x + y = s$ denkleminde yerine koyun: $x + \frac{bx}{a} = s$. Her iki tarafı $a$ ile çarpın: $ax + bx = as$, yani $(a + b)x = as$. $a + b$ pozitif olduğundan 0 değildir, bu yüzden tek çözüm $x = \frac{as}{a + b}$'dir. O zaman
$$y = \frac{b}{a} \times \frac{as}{a + b} = \frac{bs}{a + b}.$$
Her adım tersine çevrilebilir, bu yüzden bu ikili, @thm:sub-works gereği sistemin tek çözümüdür.
:::

Kural şunu söyler: $s$'yi $a + b$ eşit parçaya bölün, $x$'e $a$ parça, $y$'ye $b$ parça verin. Bu, @fig:sub-ratio ile gösterildiği gibi S9'daki şerit modelidir.

::: figure fig:sub-ratio {fig=s14-sub-ratio width=0.75}
40'ı $3 : 5$ oranında paylaştırmak. Şeritte $3 + 5 = 8$ eşit parça vardır ve her parça $40 \div 8 = 5$'tir. Bu yüzden paylar $3 \times 5 = 15$ ve $5 \times 5 = 25$'tir.
:::

::: example ex:sub-ratio (Bilyeler)
Canan ile Bao 40 bilyeyi $3 : 5$ oranında paylaşıyor. Her biri kaç bilye alır?

Adım 1. Canan'ın aldığına $x$, Bao'nun aldığına $y$ deyin. O zaman $x + y = 40$ ve $5x = 3y$ olur, yani $y = \frac{5x}{3}$.

Adım 2. Yerine koyun: $x + \frac{5x}{3} = 40$.

Adım 3. 3 ile çarpın: $3x + 5x = 120$, yani $8x = 120$ ve $x = 15$.

Adım 4. O hâlde $y = \frac{5 \times 15}{3} = 25$.

Kontrol edin: $15 + 25 = 40$ ve $15 : 25 = 3 : 5$, çünkü $5 \times 15 = 3 \times 25$ eşitliğinin iki tarafı da 75'tir. Bu, @prop:sub-ratio ile uyuşur: $x = \frac{3 \times 40}{8} = 15$.
:::

::: example ex:sub-tickets (Biletler)
Bir yetişkin bileti, bir çocuk biletinin iki katı tutar. Üç yetişkin bileti ile dört çocuk bileti toplam 60 lira tutar. Her biletin fiyatını bulun.

Adım 1. Bir çocuk biletinin fiyatına $c$, bir yetişkin biletinin fiyatına $a$ deyin. O zaman $a = 2c$ ve $3a + 4c = 60$ olur.

Adım 2. Yerine koyun: $3(2c) + 4c = 60$.

Adım 3. Böylece $10c = 60$ ve $c = 6$.

Adım 4. O hâlde $a = 2 \times 6 = 12$.

Kontrol edin: $12 = 2 \times 6$ ve $36 + 24 = 60$. Bir çocuk bileti 6 lira, bir yetişkin bileti 12 lira tutar.
:::

::: example ex:sub-no-share (Örnek olmayan bir durum: doğal sayı olmayan bir pay)
40 bilye $3 : 4$ oranında paylaştırılabilir mi? $x + y = 40$, $4x = 3y$ sisteminin, @prop:sub-ratio gereği bir çözümü vardır: $x = \frac{120}{7}$ ve $y = \frac{160}{7}$. Ama bir bilye kesilemez. Bu yüzden sistemin bir çözümü olsa da hikâyenin cevabı yoktur. Sistemin bir çözümü, ancak hikâyede anlam taşıyorsa hikâyenin cevabıdır.
:::

::: pitfall pit:sub-answer (Soruyu cevaplayın)
@ex:sub-field örneğinde Bao $x = 9$ bulur ve durur. Ama soru genişliği ve uzunluğu soruyor. Cevabı birimle birlikte bir cümle olarak yazın: “Tarla 9 m genişliğinde ve 23 m uzunluğundadır.” Cevabı yalnızca denklemlerinizde değil, hikâyenin sözlerinde de kontrol edin. Yanlış bir denklem yazdıysanız ikili, denklemlerinizdeki kontrolden geçip hikâyede yine de tutmayabilir.
:::

::: check chk:sub-stories
1. 36'yı $4 : 5$ oranında paylaştırın.
2. Bir dikdörtgenin çevre uzunluğu 50 cm'dir. Uzunluğu genişliğinden 5 cm fazladır. Genişliğini ve uzunluğunu bulun.
3. Bir tükenmez kalem, bir kurşun kalemin üç katı tutar. İki tükenmez kalem ile beş kurşun kalem toplam 33 lira tutar. Her birinin fiyatını bulun.
4. Bir sayı, başka bir sayının üç katından 2 fazladır ve toplamları 22'dir. İki sayıyı bulun.
:::
