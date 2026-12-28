---
title: "Pascal üçgeni"
source: content/S21-counting-and-probability/04-pascals-triangle/index.md
source_hash: "fc8ba52b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En üste 1 sayısını yazın. Onun altına sayı satırları yazın. Her satır 1 ile başlar ve 1 ile biter, diğer her sayı da üstündeki iki sayının toplamıdır. Satırlarda hangi sayılar görünür?

::: figure fig:pas-opening {fig=s21-pas-opening width=0.75}
Üçgenin 0'dan 7'ye kadar olan satırları. 5. satırdaki iki 10 sayısı, 6. satırdaki $10 + 10 = 20$ sayısını verir.
:::

@fig:pas-opening ilk sekiz satırı gösteriyor. 5. satır $1, 5, 10, 10, 5, 1$ sayılarından oluşur. Bunlar Bölüm 3'teki $\binom{5}{0}, \binom{5}{1}, \dots, \binom{5}{5}$ sayılarıdır ve diğer her satır da binom katsayılarını verir. Bu bölüm bu özelliği ispatlar, üçgeni bir ızgara üzerindeki yolları saymak ve binom katsayılarının toplamlarını bulmak için kullanır.

::: note {for=teachers}
@sec:pas-rows üçgeni binom katsayılarıyla tanımlar ve Bölüm 3'teki sonuçları satırlarında okur. @sec:pas-rule Pascal kuralını iki yolla ispatlar. Sayma yoluyla ispat, seçimleri sabit tutulan bir nesneyi içerip içermemesine göre ayırır. Cebirle ispat iki kesri toplar. Böylece toplamlardan oluşan üçgen, binom katsayılarından oluşan üçgendir. @sec:pas-paths kısmında ızgara üzerindeki bir yol, sağa ve yukarı adımlardan oluşan bir dizgiye karşılık gelir, bu yüzden yol sayısı bir binom katsayısıdır. @sec:pas-patterns hokey sopası özdeşliğini ispatlar. Öğrencilerden, hesap makinesi kullanmadan önce satırları elle 10. satıra kadar oluşturmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. Pascal üçgeninin satırlarını toplama işlemleriyle yazmak ve bu satırlarda binom katsayılarını okumak;
2. Pascal kuralını sayma yoluyla ve cebirle ispatlamak;
3. bir ızgara üzerinde yalnızca sağa ve yukarı giden yolları saymak;
4. üçgenin bir köşegeni boyunca toplamları hokey sopası özdeşliğiyle bulmak.

## Başlamadan önce

Bölüm 3'ten [[binomial-coefficient-school|binom katsayılarını]] ve formüllerini (@thm:cmb-formula), $\binom{n}{k} = \binom{n}{n - k}$ simetrisini (@thm:cmb-symmetry) ve satır toplamlarını (@cor:cmb-sum) bilmeniz gerekir. Bölüm 2'den tekrarlı harfler içeren kelimeleri (@thm:pmn-repeats) bilmeniz gerekir. İki ispatta, S20'de olduğu gibi, tümevarım kullanılır.
