---
title: "Sıra önemli mi?"
source: content/S21-counting-and-probability/03-choosing-subsets/01-cmb-order.md
source_hash: "3c6e8431"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki kulüplerde iki sonuç da kulübün üç kişisidir. Fark sıradadır. $\{A, B, C\}$ kurulu ile $\{C, A, B\}$ kurulu aynı kuruldur. Ama “başkan $A$, sekreter $B$, sayman $C$” sonucu, “başkan $C$, sekreter $A$, sayman $B$” sonucuyla aynı değildir.

## Test

Saymadan önce bu testi uygulayın.

1. Saydığınız nesnelerden birini yazın.
2. Aynı üyelerle, farklı bir sırada ikinci bir nesne yazın.
3. Şunu sorun: bunlar aynı nesne mi, yoksa iki farklı nesne mi?

İki farklı nesneyse sıra önemlidir ve Bölüm 2'deki gibi listeleri sayarsınız. Aynı nesneyse sıra önemli değildir ve kümeleri sayarsınız. Bu bölüm kümeleri sayar.

::: example ex:cmb-test (Altı sayım)
Testi her sayıma uygulayın.

| Sayım | Aynı üyelere sahip iki nesne | Aynı nesne mi? | Sıra önemli mi? |
| --- | --- | --- | --- |
| 5 karttan oluşan eller | aynı 5 kart, başka bir sırayla alınmış | evet | hayır |
| 4 rakamlı şifreler | 1234 ve 4321 | hayır | evet |
| 3 malzemeli pizzalar | jambon, zeytin, mantar ile mantar, jambon, zeytin | evet | hayır |
| 8 kişilik bir yarışta madalyalar | altın Ayşe'ye, gümüş Bo'ya ve bunun tersi | hayır | evet |
| 12 oyuncudan 5 kişilik takımlar | aynı 5 oyuncu, başka bir sırayla sayılmış | evet | hayır |
| 4 harfli kelimeler | STOP ve POTS | hayır | evet |
:::

Test, nesneleri sorgular, onları seçme biçiminizi değil. Bir elin kartlarını birbiri ardına alabilirsiniz ama el, sonunda yine aynı kart kümesidir.

::: example ex:cmb-pairs (El sıkışmaları)
Altı kişi buluşuyor ve her kişi diğer her kişiyle bir kez el sıkışıyor. Kaç el sıkışma olur?

Testi uygulayın. Ayşe'nin Bo ile el sıkışması, Bo'nun Ayşe ile el sıkışmasıyla aynıdır. Yani sıra önemli değildir. Önce listeleri sayın: ilk kişi için 6, ikinci kişi için 5 seçenek vardır. Bu, $6 \cdot 5 = 30$ liste verir. Her el sıkışma bunların içinde iki kez geçer, bu yüzden $\frac{30}{2} = 15$ el sıkışma vardır.
:::

::: pitfall pit:cmb-lock (Bir “kombinasyon kilidi”)
3 sayılık bir şifreyle açılan kilide İngilizcede çoğu zaman “combination lock” (kombinasyon kilidi) denir. Ama 4, 17, 25 şifresi, 25, 17, 4 girerseniz kilidi açmaz. Sıra önemlidir, bu yüzden şifreler bu bölümdeki anlamıyla kombinasyon değil, listelerdir. Testi nesnelere uygulayın, ada güvenmeyin.
:::

::: check chk:cmb-order
Testi uygulayın. Sıra önemli mi?

1. Bir sınıf, odayı temizlemek için 4 öğrenci seçiyor.
2. Bir sınıf bir başkan ve bir başkan yardımcısı seçiyor.
3. Bir öğrenci, bir sınavın 5 sorusundan 3'ünü cevaplıyor.
4. Bir aile, arkadaşlarına yapılacak 3 ziyaretin sırasını belirliyor.
:::
