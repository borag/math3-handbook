---
title: Bir sayı tutun
source: content/S11-expressions-and-equations/01-letters/01-think-of-a-number.md
source_hash: "18c2006d"
translator: agent:tr-claude-2026-12
reviewed_by: "Bora Gonul"
---

@fig:let-opening ile gösterilen oyunu kendi seçtiğiniz birkaç sayıyla deneyin. 7 ile başlayın: iki katını alınca 14, 6 ekleyince 20, 2'ye bölünce 10 olur, 7 çıkarınca da 3 kalır. 100 ile başlayın: önce 200, sonra 206, sonra 103, sonra 3 elde edersiniz. @fig:let-trick-table altı başlangıç sayısını gösteriyor ve her biri 3'te bitiyor.

::: figure fig:let-trick-table {fig=s11-let-trick-table width=0.85}
Altı başlangıç sayısı için oyun. Satırlar birbirinden farklıdır ama her sütunda son satır 3'tür.
:::

Tablo, cevabın hep 3 olduğuna bizi inandırıyor. Ama bunu ispatlamıyor. Sayılar, hiçbir tablonun alamayacağı kadar çoktur ve bir tablo, içinde olmayan bir sayıya ne olduğunu bize söyleyemez. Bütün sayılardan aynı anda söz etmenin bir yoluna ihtiyacımız var.

## Her sayı için bir ad

Bunun yolu, gizli sayıya bir ad vermektir. @fig:let-opening içinde bu ad $n$ harfidir. Harf, içinde bir sayı olan kapalı bir kutu gibidir: sayıyı görmeyiz ama ona ne olduğunu yine de söyleyebiliriz.

::: definition def:let-variable (Değişken) {lean="none: a word for a use of letters in school algebra, not a statement"}
Bir sayının yerine geçen harfe **değişken** denir. Bu sayı henüz bilmediğimiz bir sayı da olabilir, seçtiğimiz bir kümeden herhangi bir sayı da olabilir.
:::

Aynı harf, @fig:let-box içindeki kutu gibi, farklı zamanlarda farklı sayıların yerine geçebilir. Oyunda $n$, arkadaşınızın gizli sayısıdır. Yarın başka bir arkadaşınızın başka bir gizli sayısı olur ve $n$ bu kez onun yerine geçer.

::: figure fig:let-box {fig=s11-let-box width=0.6}
$n$ değişkeni bir kutunun adıdır. Kutunun içinde bugün 2, yarın 5, öbür gün 13 olabilir. Ad aynı kalır.
:::

::: example ex:let-variables (Kurallarda harfler)
İşte harf içeren birkaç kural.

- Bir kutuda 6 yumurta var. O hâlde $b$ kutuda $6 \times b$ yumurta vardır. $b$ harfi kutu sayısıdır.
- Bir taksi binişte 3 lira, her kilometre için de 2 lira tutar. $k$ kilometrelik bir yolculuk $3 + 2 \times k$ lira tutar. $k$ harfi kilometre sayısıdır.
- Şu anda $a$ yaşındasınız. 5 yıl sonra $a + 5$ yaşında olursunuz.
:::

Matematikteki her harf bir değişken değildir. “İp $5$ m uzunluğunda” cümlesinde m harfi “metre”nin kısaltmasıdır. Bir birimin adıdır ve bir sayının yerine geçmez. “$a$ üçgenin bir kenarıdır” cümlesinde harf bir kenara ad verir. Kenarın uzunluğu da bir sayıdır ve ona da $a$ diyebiliriz. Bir harfle karşılaştığınızda şunu sorun: bu harf hangi sayının yerine geçiyor?

## Oyun neden işe yarar

Artık oyunun her zaman 3 verdiğini ispatlayabiliriz. @fig:let-opening içindeki kutuyu izleriz ve hiçbir zaman içine bakmayız.

::: proposition prop:let-trick (Oyun 3 verir)
Bir sayı tutun, iki katını alın, 6 ekleyin, sonucu 2'ye bölün ve tuttuğunuz sayıyı çıkarın. Her başlangıç sayısı için cevap 3'tür.
:::

::: proof
Başlangıç sayısına $n$ diyelim. İki katını almak iki kutu verir: $2n$. 6 eklemek iki kutu ve altı birim verir: $2n + 6$. 2'ye bölmek iki kutuyu bir kutuya, altı birimi üç birime indirir. Böylece elimizde $n + 3$ kalır. İçinde başlangıç sayısı olan kutuyu çıkarınca üç birim kalır. Hiçbir adımda kutuda hangi sayının olduğunu kullanmadık, bu yüzden her sayı için cevap 3'tür.
:::

::: lean prop:let-trick
:::

İspat, tablonun yapamadığını yapar. Tablo altı sayıyı denetler. İspat her sayı için bir harf kullanır, bu yüzden bütün sayıları aynı anda denetler.

::: pitfall pit:let-fruit (Harf bir sayıdır, bir nesne değil)
Bazı öğrenciler $3a + 2b$ ifadesini “3 elma ve 2 muz” diye okur. Bu okuma çabuk yanlışa götürür. “Bir kalem $a$ kuruş, bir kitap $b$ kuruş” kuralında $a$ harfi bir kalemin kuruş cinsinden fiyatıdır, yani bir sayıdır. O hâlde $3a + 2b$, 3 kalemle 2 kitabın fiyatıdır. Her zaman “$a$, ... sayısıdır” ya da “$a$, ... fiyatıdır” deyin.
:::

::: check chk:let-variable
1. Oyunu 12 başlangıç sayısıyla oynayın. 3 buluyor musunuz?
2. Bir otobüs bileti 2 lira. $t$ biletin fiyatını yazın.
3. “Kutu $4$ kg geliyor” cümlesindeki kg bir değişken midir?
4. Oyunu, cevap hep 5 olacak şekilde değiştirin. Hangi adımı değiştirirsiniz?
:::
