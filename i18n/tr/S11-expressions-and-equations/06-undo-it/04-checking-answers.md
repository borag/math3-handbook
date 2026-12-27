---
title: Cevapları kontrol etmek
source: content/S11-expressions-and-equations/06-undo-it/04-checking-answers.md
source_hash: "93a61978"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir denklemin çözümü, denklemi doğru yapan bir sayıdır. Bu yüzden bir cevap için kesin bir test vardır: cevabı ilk denklemde [[substitution|yerine koyun]] ve iki tarafı da hesaplayın. İki tarafın değeri aynıysa cevap bir çözümdür. Değerler farklıysa cevap yanlıştır. @fig:und-check, $2x + 7 = 19$ denkleminin iki cevabını bir teraziyle kontrol eder. Bu kez her kutuda cevap vardır.

::: figure fig:und-check {fig=s11-und-check width=0.8}
(a) Her kutuda 6 varken sol kefede $2 \cdot 6 + 7 = 19$ vardır ve terazi dengededir. (b) Her kutuda 13 varken sol kefede $33$ vardır ve terazi bir yana yatar.
:::

13 cevabı bir hatadan gelir: öğrenci 19'dan 7 çıkarmak yerine 19'a 7 eklemiş ve $2x = 26$ bulmuştur. Kontrol hatayı hemen bulur.

## Kontrolü iki parçada yazın

Sol tarafı ve sağ tarafı iki ayrı hesap olarak yazın. Henüz doğru olduğunu göstermediğiniz bir denklemle başlamayın.

::: example ex:und-check (İki cevabı kontrol edin)
$x = 6$, $2x + 7 = 19$ denkleminin bir çözümü müdür? Peki $x = 13$?

$x = 6$ için: sol taraf $2 \cdot 6 + 7 = 12 + 7 = 19$ olur. Sağ taraf $19$'dur. İki taraf eşittir, bu yüzden $6$ bir çözümdür.

$x = 13$ için: sol taraf $2 \cdot 13 + 7 = 26 + 7 = 33$ olur. Sağ taraf $19$'dur. $33 \ne 19$ olduğundan $13$ sayısı bir çözüm değildir.
:::

Kontrol yalnızca hataları bulmakla kalmaz. Kontrol başarılı olduğunda, sayıyı hangi adımlarla bulmuş olursanız olun onun bir çözüm olduğunu bilirsiniz. Terazi yönteminin her adımı [[solution-set|çözüm kümesini]] korur, bu yüzden yöntem bütün çözümleri bulur. Kontrol, adımları hatasız yaptığınızı doğrular.

::: example ex:und-check-fraction (Bir kesri kontrol edin)
$x = \frac{3}{2}$ değerinin $4x + 1 = 7$ denklemini sağladığını kontrol edin. Sol taraf $4 \cdot \frac{3}{2} + 1 = 6 + 1 = 7$ olur. Sağ taraf $7$'dir. Böylece $\frac{3}{2}$ bir çözümdür.
:::

## Tahmin edin, deneyin ve tahmini aynı oranda büyütün

Kontrol, bazı denklemleri bir tahminle çözmenizi de sağlar. Mısırlı kâtipler bu yöntemi 3500 yıldan daha uzun bir süre önce kullanıyordu. Rhind papirüsündeki 24. problem, kendisiyle dörtte birinin toplamı 15 olan bir miktarı sorar (Notlar'a bakın). Bizim sembollerimizle problem $x + \frac{x}{4} = 15$ biçimindedir.

::: example ex:und-false-position (Tahmin edin ve tahmini aynı oranda büyütün)
$x + \frac{x}{4} = 15$ denklemini bir tahminle çözün.

1. 4'e bölünmesi kolay bir sayı tahmin edin: tahmininiz $4$ olsun.
2. Deneyin: $4 + \frac{4}{4} = 4 + 1 = 5$. Bulmak istediğimiz $15$, $5$'in $3$ katıdır.
3. Tahmini $3$ katına çıkarın: $x = 3 \cdot 4 = 12$.
4. İlk denklemde kontrol edin: $12 + \frac{12}{4} = 12 + 3 = 15$.

Tahmini aynı oranda büyütmek işe yarar, çünkü $x + \frac{x}{4}$ ifadesinin her terimi $x$'in bir sayıyla çarpımıdır. $x$'i 3 ile çarparsanız sol tarafın tamamı 3 ile çarpılmış olur. Bu yönteme “yanlış konum yöntemi” ya da “yanlış yolu ile çözüm” denir, çünkü ilk tahmin bilerek yanlış seçilir.
:::

Yanlış yolu ile çözüm yöntemi, her terimi bir sayı çarpı $x$ olan bir sol taraf gerektirir. Bu yöntem $2x + 7 = 19$ için işe yaramaz: $x = 1$ tahmini $9$ verir, ama $x = 2$ tahmini $11$ verir, $18$ değil. $7$ terimi $x$ ile birlikte büyümez.

::: pitfall pit:und-check-last (Son satırda kontrol etmek)
Bazı öğrenciler cevabı çalışmalarının son satırında kontrol eder. Hata o satırdan önce yapılmışsa kontrol başarılı olur ve hata kalır. Yukarıdaki hatada $2x = 26$ denklemi $x = 13$ verir ve $2 \cdot 13 = 26$ doğrudur. $13$'ün yanlış olduğunu yalnızca ilk denklem gösterir. Her zaman ilk denklemde kontrol edin.
:::

::: example ex:und-check-nonexample (Hiçbir şeyi ispatlamayan bir kontrol)
Bir öğrenci $x = 13$ değerini $2x + 7 = 19$ denkleminde kontrol eder, önce $2 \cdot 13 + 7 = 19$, sonra $33 = 19$ yazar ve orada durur. İlk satır doğru bir cümle değildir, bu yüzden bir kontrol değildir. Yukarıdaki örnekteki gibi iki tarafı ayrı ayrı yazın ve değerlerini karşılaştırın.
:::

::: check chk:und-check
1. $x = 4$, $5x - 6 = 14$ denkleminin bir çözümü müdür? Peki $x = 2$?
2. Bir öğrenci $3x - 4 = 11$ denklemini çözüyor ve $x = \frac{7}{3}$ buluyor. Cevabı kontrol edin ve hatayı bulun.
3. $x + \frac{x}{2} = 12$ denklemini bir tahmin yapıp tahmini aynı oranda büyüterek çözün. $2$ tahminiyle başlayın.
:::
