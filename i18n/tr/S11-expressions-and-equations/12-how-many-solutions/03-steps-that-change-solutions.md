---
title: Çözümleri değiştiren adımlar
source: content/S11-expressions-and-equations/12-how-many-solutions/03-steps-that-change-solutions.md
source_hash: "420b80ae"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bölüm 5'teki adımlar çözüm kümesini korur: iki tarafa da aynı sayıyı eklemek ya da iki tarafı da $0$'dan farklı bir sayıyla çarpmak. Başka adımlar da aynı derecede güvenli görünür ama çözüm kümesini değiştirebilir. Bölüm 5'teki teoremin yasakladığı adımla başlayın. $x + 1 = 4$ denkleminin iki tarafını da $0$ ile çarpın. @fig:how-zero iki çözüm kümesini karşılaştırıyor.

::: figure fig:how-zero {fig=s11-how-zero width=0.85}
$x + 1 = 4$ denkleminin çözüm kümesi yalnızca $3$ noktasıdır. İki taraf da $0$ ile çarpıldıktan sonra elde edilen $0 \cdot (x + 1) = 0 \cdot 4$ denklemi her sayı için doğrudur, bu yüzden bütün doğru işaretlenmiştir.
:::

Bu adım, tek çözümden bütün sayılara geçti. Çözüm ekledi. Bir adım çözüm de kaybedebilir. Bu kısım, çözüm kümesini değiştiren üç adımı ve bir kontrolün hataların bazılarını nasıl bulduğunu ama hepsini bulamadığını gösterir.

## 0 ile çarpmak

$0 \cdot (x + 1) = 0 \cdot 4$ denklemi $0 = 0$ der. Her sayı bu denklemi sağlar. İleri yöndeki adım doğrudur: $x + 1 = 4$ ise $0 \cdot (x + 1) = 0 \cdot 4$ olur. Ama geri yöndeki adım mümkün değildir, çünkü hiçbir sayı $0$ ile çarpmayı geri alamaz. Bu yüzden yeni denklemin ilk denklemden daha fazla çözümü vardır.

::: pitfall pit:how-times-zero (İki tarafı da asla 0 ile çarpmayın)
İki tarafı da $0$ ile çarpmak her denklemi $0 = 0$ biçimine dönüştürür. Yeni denklem bir özdeşliktir, bu yüzden çözüm kümesi size ilk denklem hakkında hiçbir şey söylemez. Bazı sayılar için değeri $0$ olan bir ifadeyle çarptığınızda da aynı şey olur. Bunu @exr:how-times-zero ile çalışın.
:::

## Bilinmeyen içeren bir ifadeye bölmek

$x^2 = 3x$ denkleminin iki tarafını da $x$'e bölün, $x = 3$ elde edersiniz. Bu adımla Bölüm 5'te karşılaşmıştınız. @fig:how-divide iki denklemi de $x = -2$ ile $4$ arasındaki değerler için deniyor.

::: figure fig:how-divide {fig=s11-how-divide width=0.8}
$x^2 = 3x$ ve $x = 3$ denklemlerinin iki tarafı için değer tabloları. İlk denklem iki sütunda, $x = 0$ ve $x = 3$ için doğrudur. $x$'e bölmeden sonra yalnızca $x = 3$ sütunu kalır: $0$ çözümü kaybolur.
:::

$x = 0$ olduğunda $x$'e bölmek, $0$'a bölmektir. Bölüm 5'teki teorem yalnızca $0$'dan farklı bir sayıya bölmeye izin verir, bu yüzden bu adımı kapsamaz. Güvenli yol, işlemi iki duruma ayırmaktır.

::: example ex:how-two-cases (x^2 = 3x denklemini iki durumda çözün)
1\. adım: $x = 0$ durumu. İki tarafta da $x$ yerine $0$ koyun: $0^2 = 0$ ve $3 \cdot 0 = 0$. İki taraf aynı değeri verir, bu yüzden $0$ bir çözümdür.

2\. adım: $x \ne 0$ durumu. Artık $x$, $0$'dan farklı bir sayıdır, bu yüzden iki tarafı da ona bölebilirsiniz. $x = 3$ elde edersiniz. $3$, $0$'dan farklı olduğu için bu duruma aittir. Kontrol: $3^2 = 9$ ve $3 \cdot 3 = 9$.

3\. adım: durumları birleştirin. Her sayı $0$'a eşittir ya da $0$'dan farklıdır, bu yüzden çözüm kümesi $\{0, 3\}$ olur.
:::

::: pitfall pit:how-divide-by-x (x'e bölmek bir çözümü kaybettirebilir)
İki tarafı da bilinmeyen içeren bir ifadeye böldüğünüzde, ifadeyi $0$ yapan sayılardan çözüm olanların hepsini kaybedersiniz. Bölmeden önce şunu sorun: ifade hangi sayılar için $0$ olur? Bu sayıları ilk denklemde deneyin. Bunu @exr:how-lost-zero ile çalışın.
:::

::: example ex:how-safe-divide (Örnek olmayan durum: güvenli bir bölme)
$(x^2 + 1) \cdot x = (x^2 + 1) \cdot 5$ denklemini çözün. $x^2 + 1$ ifadesi hiçbir zaman $0$ olmaz, çünkü $x^2$, $0$'a eşit ya da daha büyüktür. Bu yüzden $x^2 + 1$, $1$'e eşit ya da daha büyüktür. Demek ki her $x$ sayısı için iki tarafı da $x^2 + 1$ ifadesine bölebilirsiniz. $x = 5$ elde edersiniz ve hiçbir çözüm kaybolmaz. Çözüm kümesi $\{5\}$ olur.
:::

## Her iki tarafın karesini almak

$x = 3$ denkleminin iki tarafının da karesini alınca $x^2 = 9$ elde edersiniz. Bölüm 5'te $x^2 = 9$ denkleminin çözüm kümesini bulmuştunuz: $\{-3, 3\}$. @fig:how-square iki çözüm kümesini de işaretliyor. Bu adım $-3$ çözümünü ekledi.

::: figure fig:how-square {fig=s11-how-square width=0.85}
$x = 3$ denkleminin tek bir çözümü vardır. İki tarafın da karesi alındıktan sonra $x^2 = 9$ denkleminin iki çözümü olur. Daire içine alınan $-3$ noktası yenidir.
:::

Kare almak bütün eski çözümleri korur. Sonraki önerme bunu söyler. Burada $A$ ve $B$ bir denklemin iki tarafıdır.

::: proposition prop:how-square-keeps (Kare almak eski çözümleri korur)
$A = B$ bir denklem olsun. $A = B$ denkleminin her çözümü aynı zamanda $A^2 = B^2$ denkleminin de çözümüdür.
:::

::: proof
$A = B$ denkleminin bir çözümünü alın. Bu sayı için $A$ ve $B$ aynı değeri alır. Eşit iki sayının kareleri eşittir. Bu yüzden $A^2$ ve $B^2$ de bu sayı için aynı değeri alır, yani bu sayı $A^2 = B^2$ denklemini sağlar.
:::

::: lean prop:how-square-keeps
:::

Geri dönüş işe yaramaz. $A^2 = B^2$ eşitliğinden yalnızca $A = B$ ya da $A = -B$ olduğunu bilirsiniz, çünkü bir sayı ile onun ters işaretlisinin kareleri aynıdır. $A = -B$ eşitliğini sağlayan sayılar yeni çözümlerdir. @fig:how-parabola bunu grafikler üzerinde gösteriyor.

::: figure fig:how-parabola {fig=s11-how-parabola width=0.8}
(a) $y = x$ doğrusu $y = 3$ doğrusunu tek noktada keser, bu yüzden $x = 3$ denkleminin yalnız bir çözümü vardır. (b) $y = x^2$ eğrisi $y = 9$ doğrusunu iki noktada keser, bu yüzden $x^2 = 9$ denkleminin iki çözümü vardır.
:::

::: example ex:how-square-check (Kare alma, sonra kontrol)
Bir öğrenci $x - 2 = 3$ denkleminin iki tarafının da karesini alıyor.

1\. adım: kare alın. Yeni denklem $(x - 2)^2 = 9$ olur.

2\. adım: çözün. $x - 2$ sayısının karesi $9$ olduğuna göre $x - 2 = 3$ ya da $x - 2 = -3$ olur. Buradan $x = 5$ ya da $x = -1$ çıkar.

3\. adım: ilk denklemde kontrol edin. $x = 5$ için: $5 - 2 = 3$, doğru. $x = -1$ için: $-1 - 2 = -3$ ve $-3 \ne 3$, yanlış.

Demek ki $-1$, kare almanın eklediği yeni bir çözümdür. $x - 2 = 3$ denkleminin çözüm kümesi $\{5\}$ olur.
:::

::: pitfall pit:how-square-adds (Kare almak çözüm ekleyebilir)
İki tarafın da karesini aldıktan sonra bulduğunuz bazı cevaplar ilk denklemi sağlamayabilir. Her cevabı her zaman karesi alınmış denkleme değil, ilk denkleme koyarak kontrol edin. Bunu @exr:how-square-adds ile çalışın.
:::

## Kontrol neyi bulabilir

Kontrolde her cevap ilk denklemde yerine konur. Adımların eklediği bir cevap ilk denklemi yanlış yaptığı için kontrol onu bulur; $x - 2 = 3$ denkleminde $-1$ için olduğu gibi. Kontrol, adımların kaybettiği bir çözümü bulamaz. Kaybedilen çözüm listenizde olmadığı için onu hiç denemezsiniz. $x^2 = 3x$ denkleminde $3$ cevabı kontrolden geçer ve $0$'ın eksik olduğunu size hiçbir şey söylemez.

Bu yüzden iki hata için iki farklı önlem gerekir:

- eklenen çözümlere karşı: her cevabı ilk denklemde kontrol edin;
- kaybedilen çözümlere karşı: $0$ olabilen bir ifadeye bölmeyin ya da ifadeyi $0$ yapan sayıları ayrı bir durum olarak ele alın.

::: check chk:how-steps
1. $x - 5 = 1$ denkleminin çözüm kümesini hangi adım değiştirir: iki tarafa da $5$ eklemek, iki tarafı da $0$ ile çarpmak ya da iki tarafı da $2$'ye bölmek?
2. $x^2 = 7x$ denklemini iki durum kullanarak çözün.
3. $x = -4$ denkleminin iki tarafının da karesini alın. Hangi yeni çözüm ortaya çıkar?
4. Bir öğrenci $x$'e bölüyor ve kontrolden geçen tek bir cevap buluyor. Yine de bir çözüm eksik olabilir mi? Açıklayın.
:::
